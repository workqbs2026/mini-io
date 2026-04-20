# MinIO - Complete Go Patterns & Concurrency Analysis

## Table of Contents
1. [Concurrency Primitives Overview](#concurrency-primitives-overview)
2. [Goroutines Usage Patterns](#goroutines-usage-patterns)
3. [Channels in MinIO](#channels-in-minio)
4. [Mutex & Synchronization](#mutex--synchronization)
5. [Context Usage](#context-usage)
6. [Atomic Operations](#atomic-operations)
7. [Go Design Patterns](#go-design-patterns)
8. [Cross-File References & Imports](#cross-file-references--imports)
9. [Global State Management](#global-state-management)
10. [Error Handling Patterns](#error-handling-patterns)

---

## Concurrency Primitives Overview

MinIO is heavily concurrent with multiple layers of concurrency management:

| Primitive | Purpose | Locations | Examples |
|-----------|---------|-----------|----------|
| **Goroutines** | Async execution | Server startup, handlers, workers | `go func()`, `go handleSignals()` |
| **Channels** | Inter-goroutine communication | Signaling, queues, pub/sub | `chan struct{}`, `chan error` |
| **Mutexes** | Mutual exclusion | Local locking | `sync.Mutex`, `sync.RWMutex` |
| **Distributed Locks** | Cluster-wide exclusion | Object operations | `dsync.DRWMutex` |
| **WaitGroups** | Synchronization | Batch operations | `sync.WaitGroup` |
| **Atomics** | Lock-free counters | Metrics, statistics | `atomic.AddInt64`, `atomic.LoadUint64` |
| **Context** | Cancellation & deadlines | All operations | `context.Context`, `context.WithTimeout` |
| **Conditions** | Wait/notify | Connection management | `sync.Cond` |

---

## Goroutines Usage Patterns

### Pattern 1: Server Startup Goroutines

**Location:** `cmd/server-main.go`

```go
// Line 753: Signal handler goroutine
go handleSignals()

// Life: Entire server lifetime
// Purpose: Graceful shutdown on OS signals
// Channel: os.signal package
```

**Detailed Pattern:**
```go
func handleSignals() {
    sigCh := make(chan os.Signal, 1)
    signal.Notify(sigCh, os.Interrupt, syscall.SIGTERM)
    
    // Blocks until signal received
    sig := <-sigCh
    
    // Initiate graceful shutdown
    gracefulStop()
}
```

### Pattern 2: Background Worker Goroutines

**Location:** `cmd/server-main.go` (Lines 855-1040)

```go
// Multiple background workers launched at server start
go func() {
    // Healing operations
}()

go bootstrapTrace("startResourceMetricsCollection", func() {
    // Metrics collection
})

go globalBatchJobsMetrics.init(GlobalContext, newObject)
go globalBatchJobsMetrics.purgeJobMetrics()

go initFederatorBackend(buckets, newObject)
```

**Lifetime Management:**
- Each goroutine monitored via context
- Coordinated shutdown via `GlobalContext`
- Error handling through channels

### Pattern 3: Batch Processing Goroutines

**Location:** `cmd/batch-expire.go`

```go
// Line 424: Batch expiration with worker pool
go func(toExpire []expireObjInfo) {
    // Process batch of objects
    for _, obj := range toExpire {
        expire(ctx, obj)
    }
}(batch)

// Line 565: Periodic save goroutine
go func() {
    for {
        select {
        case <-time.After(saveInterval):
            saveState()
        case <-ctx.Done():
            return
        }
    }
}()
```

### Pattern 4: Deformation/Rebalancing Goroutines

**Location:** `cmd/erasure-server-pool-decom.go`

```go
// Line 1008: Per-set decommission worker
go func(setIdx int) {
    // Each pool gets dedicated goroutine
    for entry := range workChannel {
        go decommissionEntry(entry)  // nested goroutine for parallelism
    }
}(setIdx)
```

### Pattern 5: Event Handler Goroutines

**Location:** `cmd/object-handlers.go` (Line 3516)

```go
go func() {
    // Async event processing
    // Does not block request
}()
```

### Summary of Goroutine Locations

| File | Purpose | Count | Lifetime |
|------|---------|-------|----------|
| `cmd/server-main.go` | Server initialization | 15+ | Server lifetime |
| `cmd/batch-expire.go` | Batch job processing | 4+ | Job lifetime |
| `cmd/erasure-server-pool-decom.go` | Decommissioning | 5+ | Decom lifetime |
| `cmd/erasure-server-pool-rebalance.go` | Rebalancing | 5+ | Rebalance lifetime |
| `cmd/object-handlers.go` | Request async tasks | 3+ | Request lifetime |
| `cmd/metrics-resource.go` | Metrics collection | 2+ | Server lifetime |
| `cmd/mrf.go` | MRF tracking | 1+ | Background |
| `cmd/common-main.go` | Signal handling | 1+ | Server lifetime |

---

## Channels in MinIO

### Channel Category 1: Signal Channels (Empty Struct)

**Location:** `cmd/service.go`, `cmd/grid.go`

```go
// Line 43 (service.go): Global service signal channel
var globalServiceSignalCh = make(chan serviceSignal)

// Line 89 (service.go): Freeze channel
globalServiceFreeze.Store(make(chan struct{}))

// Line 38 (grid.go): Grid startup signal
var globalGridStart = make(chan struct{})

// Line 41 (grid.go): Lock grid startup signal
var globalLockGridStart = make(chan struct{})
```

**Usage Pattern:**
- Signal readiness/completion
- No data transfer (struct{}{})
- Used for synchronization

**Code Example:**
```go
// Sending signal
case <-globalGridStart:
    startGrid()

// Receiving signal
globalGridStart <- struct{}{}
```

### Channel Category 2: Error Channels

**Location:** `cmd/server-main.go`, `cmd/erasure-server-pool-rebalance.go`

```go
// Line 918-921 (server-main.go): HTTP server error channel
globalHTTPServerErrorCh <- err
globalHTTPServerErrorCh <- serveFn()

// Line 375 (erasure-server-pool-rebalance.go): Rebalance error
doneCh := make(chan error, 1)
doneCh <- ctx.Err()
doneCh <- err
```

**Usage Pattern:**
- Buffer size of 1 (non-blocking)
- Collects errors from goroutines
- Select statement to handle multiple channels

### Channel Category 3: Data Queues

**Location:** `cmd/handler-api.go`

```go
// Line 43 & 162: Request pool semaphore
requestsPool chan struct{}  // Size: apiRequestsMaxPerNode
t.requestsPool = make(chan struct{}, apiRequestsMaxPerNode)

// Usage:
pool <- struct{}{}  // Acquire permit
defer func() { <-pool }()  // Release permit after request

// Line 298: Get requests pool
func (t *apiConfig) getRequestsPool() chan struct{}
```

**Pattern: Semaphore for Rate Limiting**
```go
// Limits concurrent requests to bounded pool size
for {
    select {
    case pool <- struct{}{}:
        // Got permit, process request
        processRequest()
        <-pool  // Release
    case <-ctx.Done():
        return
    }
}
```

### Channel Category 4: Network Result Channels

**Location:** `cmd/metacache-entries.go`

```go
// Line 672: Merge multiple input channels
func mergeEntryChannels(ctx context.Context, 
    in []chan metaCacheEntry, 
    out chan<- metaCacheEntry, 
    readQuorum int) error

// Line 691: Send on output
case out <- v:

// Line 834: Send best result
case out <- *best:
```

**Pattern: Fan-in/Fan-out**
- Multiple inputs → one output
- Read quorum merging
- Context-aware cancellation

### Channel Category 5: Status/Monitoring Channels

**Location:** `cmd/listen-notification-handlers.go`

```go
// Line 122: Merge notification listeners
mergeCh := make(chan []byte, 
    globalAPIConfig.getRequestsPoolCapacity()*
    len(globalEndpoints.Hostnames()))
```

**Pattern: Event collection from distributed nodes**

### Channel Category 6: Replication Workers

**Location:** `cmd/bucket-replication-utils.go`

```go
// Lines 645-646: Replication control channels
resyncCancelCh chan struct{}  // Cancel signal
workerCh       chan struct{}  // Worker control
```

### Channel Category 7: Erasure Verification

**Location:** `cmd/erasure-object.go`

```go
// Line 714: Verification done signals
done := make(chan bool, er.setDriveCount)

// Line 723: MRF check results
mrfCheck := make(chan FileInfo)

// Lines 736, 740, 769: Send results
done <- false
done <- err == nil

// Line 966: Queue for MRF
case mrfCheck <- fi.ShallowCopy():
```

**Pattern: Parallel verification with quorum**

### Summary of Channel Usage

| Type | Purpose | Buffer | Pattern | Files |
|------|---------|--------|---------|-------|
| **Signal** | Sync points | 0 | `<-ch`, `chan send` | grid.go, service.go |
| **Error** | Error collection | 1 | Error handling | server-main.go |
| **Queue** | Rate limiting | N | Semaphore pattern | handler-api.go |
| **Result** | Data collection | 0-N | Fan-in/out | erasure-object.go |
| **Control** | Worker control | 0 | Cancellation | bucket-replication-utils.go |
| **Stream** | Event stream | N | Pub-sub | listen-notification-handlers.go |

---

## Mutex & Synchronization

### Mutex Category 1: Local Locks (sync.Mutex)

**Location:** Multiple files

```go
// internal/logger/logonce.go (Line 38)
type LogOnce struct {
    sync.Mutex
    // Once-per-key logging
}

// internal/lock/lock.go (Line 36)
type lockMap struct {
    mutex sync.Mutex
    // Prevent multiple simultaneous locks
}

// internal/logger/target/http/http.go (Line 65)
logChLock = sync.Mutex{}

// cmd/namespace-lock.go (Line 158)
type NSLock struct {
    rwMutex *dsync.DRWMutex  // For distributed locking
}
```

**Usage Pattern:**
```go
lock.Lock()
defer lock.Unlock()
// Critical section
```

**Location Details:**
| File | Struct | Purpose |
|------|--------|---------|
| `internal/logger/logonce.go` | LogOnce | Once-per-key logging |
| `internal/lock/lock.go` | lockMap | Local lock IDs |
| `internal/dsync/locked_rand.go` | - | Randomness seed protection |
| `internal/deadlineconn/deadlineconn.go` | - | Connection deadline safety |

### Mutex Category 2: RWMutex (Read-Write Locks)

**Location:** Multiple files

```go
// internal/logger/reqinfo.go (Line 63)
type TraceInfo struct {
    sync.RWMutex
    // Allows concurrent reads
}

// internal/logger/targets.go (Line 48)
type Targets struct {
    mu sync.RWMutex
}

// internal/pubsub/pubsub.go (Line 49)
type PubSub struct {
    sync.RWMutex
    // Heavy read, occasional writes
}

// internal/event/targetlist.go (Line 82)
type TargetList struct {
    sync.RWMutex
    statLock sync.RWMutex
}

// internal/rest/client.go (Line 103)
type Client struct {
    sync.RWMutex  // Mutex for lastErr
    errorStatusOnce sync.Once
}
```

**Usage Pattern:**
```go
// Multiple readers
lock.RLock()
defer lock.RUnlock()
value := data

// Single writer
lock.Lock()
defer lock.Unlock()
data = newValue
```

**Performance Benefit:**
- Multiple concurrent readers
- Exclusive writer access
- Better than Mutex for read-heavy workloads

### Mutex Category 3: Condition Variables (sync.Cond)

**Location:** `internal/grid/connection.go`

```go
// Line 110: Connection condition variable
connChange *sync.Cond

// Line 230: Initialization with embedded mutex
connChange: &sync.Cond{L: &sync.Mutex{}}

// Usage: (Lines 1852+ in connection.go)
// Wait for condition
connChange.Wait()

// Signal condition change
connChange.Broadcast()
connChange.Signal()
```

**Pattern: Efficient Wait/Notify**
```go
connChange.L.Lock()
defer connChange.L.Unlock()

for !someCondition {
    connChange.Wait()  // Release lock, wait for signal
}
// Process with lock held
```

**Location Details:**
| File | Usage | Pattern |
|------|-------|---------|
| `internal/grid/connection.go` | Connection state changes | Wait/Signal pattern |

---

## Distributed Locking (dsync.DRWMutex)

### Location: `internal/dsync/drwmutex.go`

MinIO implements **cluster-wide distributed locking** for:
- Object modifications
- Multipart uploads
- Bucket operations
- State consistency

### DRWMutex Structure

```go
// internal/dsync/drwmutex.go (Lines 80-150)
type DRWMutex struct {
    m              sync.Mutex  // Mutex to prevent multiple simultaneous locks
    
    // Distributed state
    clk            *memberlist.Memberlist  // Cluster members
    lockServers    []net.Addr             // Nodes where lock servers run
    
    // Configuration
    retries        int
    timeout        time.Duration
}

// Constructor (Line 235, cmd/namespace-lock.go)
drwmutex := dsync.NewDRWMutex(
    &dsync.Dsync{
        // Configuration details
    },
    "resource-name",
)
```

### DRWMutex Operations

**Pattern 1: Read Lock**
```go
// Line 321-340 (drwmutex.go)
var wg sync.WaitGroup
// Quorum-based RLock across cluster
// Requires majority of nodes to grant lock
wg.Wait()  // Wait for all nodes
```

**Pattern 2: Write Lock**
```go
// Line 345-360
var wg sync.WaitGroup
// Exclusive lock across cluster
// All data replicas must agree
wg.Wait()
```

**Pattern 3: Unlock**
```go
// Line 430-445
var wg sync.WaitGroup
// Release distributed lock
// All nodes notified
wg.Wait()
```

**Pattern 4: Force Unlock**
```go
// For recovery/cleanup
// Timeout-based release
```

### Usage in MinIO

**Location:** `cmd/namespace-lock.go`

```go
// Object-level locking
type NSLock struct {
    rwMutex *dsync.DRWMutex
}

// Usage:
lock.TryLock(ctx, timeout)
defer lock.Unlock()
// Modify object safely across cluster
```

### Quorum Configuration

```go
// Default configuration (internal/dsync/drwmutex.go)
const (
    drwMutexAcquireTimeout      = 1 * time.Second
    drwMutexRefreshTimeout      = 5 * time.Second
    drwMutexUnlockTimeout       = 30 * time.Second
    drwMutexForceUnlockTimeout  = ...
)
```

### Key Characteristics

1. **Quorum-Based:** Requires majority of nodes
2. **Timeout-Aware:** If nodes unresponsive, waits configured time
3. **Reusable:** Locks can be acquired/released multiple times
4. **Scalable:** Handles arbitrary cluster sizes

---

## Context Usage

### Pattern 1: Context Propagation

**Location:** All handlers and operations

```go
// cmd/server-main.go (throughout)
// Global context for server lifetime
GlobalContext context.Context

// Internal/cmd/common-main.go (Line 1040+)
type bgCtx struct{}
func (a bgCtx) Done() <-chan struct{}

// Usage pattern
func (h *Handler) handleRequest(ctx context.Context, ...) {
    // Pass ctx to all downstream calls
    data, err := api.GetObject(ctx, bucket, key)
}
```

### Pattern 2: Context Timeouts

**Location:** `cmd/data-usage-cache.go`

```go
// Line 887: Custom timeout wrapper
ctx, cancel := context.WithTimeout(ctx, timeout)
defer cancel()

// Line 968: Another timeout example
ctx, cancel := context.WithTimeout(ctx, timeout)
defer cancel()

// cmd/callhome.go (Line 119)
healthCtx, healthCancel := context.WithTimeout(ctx, deadline)
defer healthCancel()
```

**Pattern:**
```go
// Always use defer to cancel
ctx, cancel := context.WithTimeout(parent, 30*time.Second)
defer cancel()

select {
case result := <-operation(ctx):
    return result
case <-ctx.Done():
    return errors.New("timeout")
}
```

### Pattern 3: Context Cancellation

**Location:** `cmd/benchmark-utils_test.go`

```go
// Line 133: Test with cancel context
ctx, cancel := context.WithCancel(b.Context())
defer cancel()

// Line 149, 165: Other examples
ctx, cancel := context.WithCancel(...)
```

### Pattern 4: Context Values

**Location:** `cmd/metrics.go`, `cmd/handler-utils.go`

```go
// Line 496 (metrics.go): Extract custom value
tc, ok := r.Context().Value(mcontext.ContextTraceKey).(*mcontext.TraceCtxt)

// Line 307 (handler-utils.go): Another example
tc, ok := r.Context().Value(mcontext.ContextTraceKey).(*mcontext.TraceCtxt)

// Line 437 (handler-utils.go): More usage
tc, ok := r.Context().Value(mcontext.ContextTraceKey).(*mcontext.TraceCtxt)
```

**Pattern: Request-scoped data**
```go
// Create context with value
ctx = context.WithValue(ctx, traceKey, traceInfo)

// Retrieve in handler
traceInfo := r.Context().Value(traceKey).(TraceCtxt)
```

### Pattern 5: Context Pipeline

**Location:** All request handlers

```go
// Flow:
1. HTTP request arrives
2. Context created from *http.Request (r.Context())
3. Context passed through layers:
   - Authentication layer (ctx)
   - Authorization layer (ctx)
   - Object handler (ctx)
   - Storage engine (ctx)
   - Disk I/O (ctx)
4. If any layer cancels, all downstream operations see Done()
```

### Context Usage Summary

| Pattern | Locations | Purpose |
|---------|-----------|---------|
| **Propagation** | All handlers | Pass through call chain |
| **Timeout** | data-usage-cache.go, callhome.go | Limit operation time |
| **Cancellation** | Background operations | Stop long-running ops |
| **Values** | metrics.go, handler-utils.go | Request-scoped data |
| **Server lifetime** | server-main.go | Global coordination |

---

## Atomic Operations

### Atomic Category 1: Counters (atomic.Int64)

**Location:** `cmd/bucket-replication-stats.go`

```go
// Line 167-168: Atomic increments
atomic.AddInt64(&r.srStats.ReplicaSize, sz)
atomic.AddInt64(&r.srStats.ReplicaCount, 1)

// Line 313-314: Atomic reads
ReplicaSize:  atomic.LoadInt64(&r.srStats.ReplicaSize),
ReplicaCount: atomic.LoadInt64(&r.srStats.ReplicaCount),

// Lines 482-486: Queue statistics
atomic.AddInt64(&v.nowBytes, sz)
atomic.AddInt64(&v.nowCount, 1)
atomic.AddInt64(&r.qCache.srQueueStats.nowBytes, sz)
atomic.AddInt64(&r.qCache.srQueueStats.nowCount, 1)

// Lines 496-501: Decrement statistics
atomic.AddInt64(&v.nowBytes, -1*sz)
atomic.AddInt64(&v.nowCount, -1)
```

**Pattern: Lock-free counters**
```go
// Increment
atomic.AddInt64(&counter, increment)

// Decrement
atomic.AddInt64(&counter, -decrement)

// Read
value := atomic.LoadInt64(&counter)

// Swap (atomic write)
oldValue := atomic.SwapInt64(&counter, newValue)
```

### Atomic Category 2: Uint64 Counters

**Location:** `cmd/bucket-replication-metrics.go`

```go
// Lines 55: Increment
atomic.AddUint64(&m.bytesSinceLastWindow, bytes)

// Line 77: Swap (reset)
bytesSinceLastWindow := atomic.SwapUint64(&m.bytesSinceLastWindow, 0)

// Complex metrics (Lines 405-425)
atomic.AddUint64(&v.PutTagTotal, 1)
atomic.AddUint64(&p.srProxyStats.PutTagTotal, 1)

atomic.AddUint64(&v.PutTagFailedTotal, 1)
atomic.AddUint64(&p.srProxyStats.PutTagFailedTotal, 1)

// Line 458+: Bulk reads for reporting
PutTagTotal: atomic.LoadUint64(&v.PutTagTotal),
GetTagTotal: atomic.LoadUint64(&v.GetTagTotal),
```

### Atomic Category 3: Pointer Exchange

**Location:** `internal/grid/connection.go`

```go
// Lines 100+: Atomic pointer operations
lastConnect   atomic.Pointer[time.Time]
blockMessages atomic.Pointer[<-chan struct{}]

// Usage:
atomic.Pointer[T].Store(ptr)
atomic.Pointer[T].Load()
```

### Atomic Category 4: Event Flags

**Location:** `cmd/object-handlers.go`

```go
// Line 1091: Transport cache
var remoteInstanceTransport atomic.Value

// Usage pattern:
// Store
remoteInstanceTransport.Store(httpClient)

// Load
if client, ok := remoteInstanceTransport.Load().(*http.Client); ok {
    // use client
}
```

### Atomic Category 5: IAM Metrics

**Location:** `cmd/metrics-v3-cluster-iam.go`

```go
// Line 54: Last sync duration
m.Set(lastSyncDurationMillis, 
    float64(atomic.LoadUint64(&globalIAMSys.LastRefreshDurationMilliseconds)))

// Line 62: Last sync time
lastSyncTime := atomic.LoadUint64(&globalIAMSys.LastRefreshTimeUnixNano)

// Line 66-67: Refresh statistics
m.Set(syncFailures, float64(atomic.LoadUint64(&globalIAMSys.TotalRefreshFailures)))
m.Set(syncSuccesses, float64(atomic.LoadUint64(&globalIAMSys.TotalRefreshSuccesses)))
```

### Atomic Operations Summary

| Operation | Used For | Performance |
|-----------|----------|-------------|
| `AddInt64/AddUint64` | Counters/stats | No locks, very fast |
| `LoadInt64/LoadUint64` | Read stats | No locks, atomic read |
| `StoreInt64/StoreUint64` | Write stats | No locks, atomic write |
| `SwapInt64/SwapUint64` | Swap & reset | No locks, atomic exchange |
| `Pointer.Store/Load` | Cache references | Type-safe atomic pointers |
| `Value.Store/Load` | Any type cache | Generic type-erased atomics |

---

## Go Design Patterns

### Pattern 1: Interface Segregation

**Location:** Multiple interface definitions

```go
// cmd/object-api-interface.go (Line 246)
type ObjectLayer interface {
    // Core object storage interface
    // Implemented by multiple backends
}

// cmd/storage-interface.go (Line 29)
type StorageAPI interface {
    // Low-level disk/storage interface
    // Implemented by xlStorage, remote storage
}

// internal/event/targetlist.go (Line 41)
type Target interface {
    // Event notification target
    // Implemented by webhook, kafka, amqp, etc.
}

// internal/crypto/sse.go (Line 48)
type Type interface {
    // Encryption type interface
    // Implemented by S3, SSE-C variants
}

// internal/logger/console.go (Line 38)
type Logger interface {
    // Logging interface
    // Implemented by console, file, json loggers
}

// cmd/namespace-lock.go (Line 40)
type RWLocker interface {
    RLock()
    RUnlock()
    Lock()
    Unlock()
}
```

**Benefits:**
- Swappable implementations
- Testing with mocks
- Clear contracts

### Pattern 2: Receiver Methods (Pointer Receivers)

**Location:** Throughout codebase

```go
// cmd/erasure-multipart.go

// Value receiver (Line 376)
func (er erasureObjects) newMultipartUpload(...) error

// Pointer receiver (Line 527)
func (er erasureObjects) NewMultipartUpload(...) error

// Pattern: HTTP handlers
// cmd/http-tracer.go (Lines 70, 177)
func (handler *apiConfig) serveRequest(w http.ResponseWriter, r *http.Request)

// Mutex holders need pointer receivers
// internal/logger/logonce.go (Line 38)
type LogOnce struct {
    sync.Mutex  // Mutex must be on pointer receiver
}

func (l *LogOnce) LogOnce(msg string)  // Pointer receiver
```

**When to use Pointer Receivers:**
- Modifying receiver state
- Large structs (efficiency)
- Embedding mutex/sync primitives
- HTTP handlers
- Interface implementations that modify state

### Pattern 3: Error Handling with Is/As

**Location:** Throughout error handling

```go
// Standard pattern
if err != nil {
    return fmt.Errorf("operation failed: %w", err)
}

// Type assertion for specific errors
if errors.Is(err, context.Canceled) {
    // Handle cancellation
}

// Get error details
var netErr net.Error
if errors.As(err, &netErr) {
    if netErr.Timeout() {
        // Handle timeout
    }
}
```

### Pattern 4: Functional Options (Builder Pattern)

**Location:** Configuration and initialization

```go
// cmd/object-api-interface.go
type ObjectOptions struct {
    // Configurable options for operations
    UserDefined  map[string]string
    Versioned    bool
    // ... many fields
}

// Usage:
opts := ObjectOptions{
    UserDefined: metadata,
    Versioned: true,
}
api.GetObject(ctx, bucket, key, opts)
```

**Benefits:**
- Extensible without breaking API
- Optional parameters
- Clear intent

### Pattern 5: Embedding for Composition

**Location:** Multiple structs

```go
// internal/logger/reqinfo.go (Line 63)
type TraceInfo struct {
    sync.RWMutex
    // Other fields...
}

// internal/pubsub/pubsub.go (Line 49)
type PubSub struct {
    sync.RWMutex
    // Other fields...
}

// Pattern: Automatic method inheritance
// Can call Lock/Unlock/RLock/RUnlock directly on struct
```

### Pattern 6: Interface{} for Generic Data

**Location:** Configuration and metadata

```go
// Internal data structures
response := make(map[string]interface{})
response["data"] = data
response["error"] = nil

// Type assertion when retrieving
if val, ok := response["data"].(string); ok {
    // Use val as string
}
```

### Pattern 7: Goroutine Worker Pool

**Location:** `cmd/erasure-server-pool-decom.go`

```go
// Line 1008: Worker goroutines
go func(setIdx int) {
    // Each worker processes items from channel
    for entry := range workChannel {
        // Process entry
    }
}(setIdx)

// Pattern:
// 1. Create work channel
// 2. Launch N goroutines
// 3. Send work to channel
// 4. Goroutines process in parallel
// 5. Close channel when done
// 6. Wait for goroutines to finish
```

### Pattern 8: Once (Single Initialization)

**Location:** `internal/kms/config.go`

```go
// Line 78: Single initialization
var replicateKeyID = sync.OnceValue(func() bool {
    // Computed once, cached
    // Thread-safe
})

// Usage:
value := replicateKeyID()  // First call: computes, subsequent: cached
```

---

## Cross-File References & Imports

### Import Pattern 1: Internal Package Imports

**Location:** `cmd/server-main.go` (Lines 20-60)

```go
import (
    // Standard library
    "context"
    "encoding/hex"
    "fmt"
    "io"
    
    // External packages
    "github.com/coreos/go-systemd/v22/daemon"
    "github.com/minio/cli"
    "github.com/minio/madmin-go/v3"
    
    // Internal packages (most important for understanding)
    "github.com/minio/minio/internal/auth"
    "github.com/minio/minio/internal/bucket/bandwidth"
    "github.com/minio/minio/internal/config"
    "github.com/minio/minio/internal/config/api"
    "github.com/minio/minio/internal/handlers"
    "github.com/minio/minio/internal/hash/sha256"
    xhttp "github.com/minio/minio/internal/http"
    xioutil "github.com/minio/minio/internal/ioutil"
    "github.com/minio/minio/internal/logger"
)
```

### Import Pattern 2: Aliased Imports (x prefix)

**Convention:** `x` prefix for internal utility packages

```go
xhttp "github.com/minio/minio/internal/http"
xioutil "github.com/minio/minio/internal/ioutil"
xnet "github.com/minio/pkg/v3/net"
```

**Reason:** Distinguish internal utilities from standard library

### Import Pattern 3: Package Organization

**Dependency Layer:**

```
Reference Chain:
├── cmd/ (Application layer)
│   └─ Depends on: internal/, config/, handlers/
│
├── internal/ (Core libraries)
│   ├─ auth/        (Authentication)
│   ├─ bucket/      (Storage operations)
│   ├─ dsync/       (Distributed locking)
│   ├─ grid/        (Inter-node communication)
│   ├─ config/      (Configuration)
│   ├─ logger/      (Logging)
│   ├─ event/       (Event system)
│   ├─ crypto/      (Encryption)
│   ├─ store/       (Object storage)
│   └─ ... (20+ more)
│
└── Circular dependencies: None (clean DAG)
```

### Reference Pattern 1: Global Variables

**Location:** Multiple files

```go
// cmd/server-main.go
var GlobalContext context.Context

// cmd/common-main.go (Line 1050)
func (a bgCtx) Done() <-chan struct{}

// cmd/service.go (Line 43)
var globalServiceSignalCh = make(chan serviceSignal)

// cmd/grid.go (Line 38)
var globalGridStart = make(chan struct{})

// cmd/object-handlers.go (Line 1091)
var remoteInstanceTransport atomic.Value
```

**Global State Components:**
1. **Server context** - Lifetime control
2. **Service channels** - Coordination
3. **Thread-safe caches** - Connection pooling
4. **Metrics** - Statistics collection

### Reference Pattern 2: Interface Implementations

**Location:** Distributed across files

```go
// ObjectLayer interface implementations:
// - erasureObjects (cmd/erasure*.go)
// - errsErasureObjects (cmd/erasure-errors.go)

// StorageAPI interface implementations:
// - xlStorage (cmd/xl-storage*.go)
// - storageRESTClient (cmd/storage-rest-client.go)

// Logger interface implementations:
// - ConsoleLogger (cmd/consolelogger.go)
// - FileLogger (internal/logger/file.go)

// Target interface implementations (events):
// - Webhook target
// - Kafka target
// - MQTT target
// - AMQP target
```

### Reference Pattern 3: Dependency Injection

**Location:** Handler initialization

```go
// cmd/server-main.go
// Inject objectAPI into handlers
objectAPI := newObjectLayer()

// Handlers receive objectAPI
handler := newObjectHandler(objectAPI)

// All operations use injected dependency
objectAPI.GetObject(ctx, bucket, key)
objectAPI.PutObject(ctx, bucket, key, data)
```

**Benefits:**
- Testable (inject mocks)
- Decoupled (swap implementations)
- Explicit dependencies

### Reference Pattern 4: Messaging Between Goroutines

**Location:** Various background operations

```go
// Event notification system
// cmd/bucket-notification-handlers.go
globalNotificationSys.Notify(event)  // Send event

// Listen for events
func (t *Target) Listen(events chan Event) {
    for event := range events {
        // Process event
    }
}

// Batch job triggers
// cmd/batch-handlers.go
globalBatchJobsMetrics.init(ctx, objectAPI)

// Replication system
// cmd/bucket-replication-utils.go
replicationChan <- ReplicationTask
```

### Reference Pattern 5: State Sharing

**Location:** Admin operations

```go
// cmd/admin-handlers.go
globalIAMSys          // IAM system state
globalNotificationSys // Event notification state
globalConfigSys       // Configuration state
globalBucketMetadata  // Bucket metadata cache

// These are singletons initialized at startup
// and accessed from multiple handlers
```

### Cross-File Reference Summary

| Pattern | Examples | Purpose |
|---------|----------|---------|
| **Global state** | GlobalContext, globalServiceSignalCh | Server coordination |
| **Interfaces** | ObjectLayer, StorageAPI | Abstraction, testing |
| **Dependency injection** | newObjectHandler(api) | Loose coupling |
| **Channels** | notification channels | Inter-goroutine comm |
| **Singletons** | globalIAMSys, globalNotificationSys | Shared state |

---

## Global State Management

### Global Category 1: Server Lifetime

```go
// cmd/server-main.go
var GlobalContext context.Context  // Server-wide context
var globalObjectAPI ObjectLayer    // Main object API
var globalServerCtxt serverCtxt    // Server state
```

### Global Category 2: System Components

```go
// cmd/globals.go (conceptual)
var globalIAMSys *IAMSystem              // Identity & access
var globalNotificationSys *NotificationSys  // Event notifications
var globalBucketMetadata *BucketMetadata    // Bucket cache
var globalConfigSys *ConfigSys              // Configuration
var globalServiceSignalCh chan serviceSignal // Service signals
```

### Global Category 3: Background Services

```go
// cmd/background-*.go
var globalBatchJobsMetrics *BatchJobMetrics
var globalHealState *healState
var globalTransitionState *transitionState
```

### Initialization Order

```go
1. Parse flags
2. Load configuration
3. Initialize logger
4. Create ObjectAPI
5. Start background operations
6. Start HTTP server
   └─ All handlers use globals (thread-safe)
7. Wait for signals
8. Graceful shutdown
```

### Thread Safety Guarantees

| Component | Protection | Mechanism |
|-----------|-----------|-----------|
| **Context** | Immutable | Pass-by-reference |
| **ObjectAPI** | Read-only | Initialized once |
| **Channels** | Goroutine-safe | Channel semantics |
| **Metrics** | Lock-free | Atomic operations |
| **Config** | Read-locked | sync.RWMutex |
| **IAM** | Locked | sync.RWMutex |

---

## Error Handling Patterns

### Pattern 1: Error Wrapping

**Location:** Throughout codebase

```go
// Standard error wrapping with context
if err != nil {
    return fmt.Errorf("operation failed: %w", err)
}

// S3 compatible error codes
if err != nil {
    return WriteErrorResponse(w, err, bucket, key)
}
```

### Pattern 2: Error Type Checking

```go
// Context errors
if errors.Is(err, context.Canceled) {
    return  // Graceful cancellation
}

if errors.Is(err, context.DeadlineExceeded) {
    return errors.New("timeout")
}

// Network errors
var netErr net.Error
if errors.As(err, &netErr) && netErr.Timeout() {
    retry()
}
```

### Pattern 3: Batch Error Collection

**Location:** `cmd/batch-*.go`

```go
errs := make([]error, len(items))
for i, item := range items {
    if err := processItem(item); err != nil {
        errs[i] = err
    }
}

// Return accumulated errors
return errs
```

### Pattern 4: Error Logging

```go
// Log with context
logger.LogIf(ctx, "operation", err)

// Log once per key
logger.LogOnceIf(ctx, "operation", "key", err)

// Conditional logging
if err != nil && !isIgnored(err) {
    logger.LogIf(ctx, "operation", err)
}
```

---

## Concurrency Safety Checklist

When reading/writing code involving concurrency in MinIO:

### ✓ Goroutine Safety
- [ ] All goroutines have context
- [ ] Context passed through call chain
- [ ] Goroutine cleanup on context done
- [ ] No goroutine leaks

### ✓ Channel Safety
- [ ] Channels only sent by one goroutine (rule)
- [ ] No send on closed channel
- [ ] Channel receiver checks for closed (ok flag)
- [ ] Buffered channels sized appropriately

### ✓ Mutex Safety
- [ ] Always defer unlock
- [ ] No nested lock acquisitions (deadlock risk)
- [ ] RWMutex used for read-heavy workloads
- [ ] Lock held minimum time

### ✓ Atomic Safety
- [ ] Atomics used for simple counters
- [ ] No complex operations under atomics
- [ ] Consistent read/write patterns
- [ ] No partial updates

### ✓ Context Safety
- [ ] Context never nil
- [ ] Context propagated to all async ops
- [ ] Timeouts handled gracefully
- [ ] Cancellation coordinated

### ✓ Distributed Lock Safety
- [ ] Lock/unlock paired
- [ ] Timeout for lock acquisition
- [ ] Error handling for lock failures
- [ ] No nested distributed locks

---

## Quick Reference: Finding Concurrency Code

### Find Goroutines:
```bash
grep -r "go " cmd/ internal/ | grep -v "// go" | grep -v "golang"
```

### Find Channels:
```bash
grep -r "chan " cmd/ internal/ | head -20
```

### Find Mutexes:
```bash
grep -r "Mutex\|RWMutex" cmd/ internal/
```

### Find Atomic Ops:
```bash
grep -r "atomic\." cmd/ internal/
```

### Find Context Usage:
```bash
grep -r "context\." cmd/ internal/
```

---

## Summary

MinIO uses sophisticated concurrency patterns:

1. **Layers of Concurrency:**
   - HTTP concurrency (requests)
   - Goroutine concurrency (background tasks)
   - Channel communication (coordination)
   - Mutex protection (shared state)
   - Atomic counters (metrics)
   - Distributed locking (cluster coordination)

2. **Key Design Principles:**
   - All operations context-aware
   - Graceful shutdown coordination
   - Per-request isolation
   - Atomic metrics
   - Quorum-based distributed consensus

3. **Safe Patterns:**
   - Never block request handler
   - Use async goroutines for I/O
   - Channels for signaling
   - Mutexes for state protection
   - Atomics for counters
   - Context for cancellation

This makes MinIO highly concurrent while remaining safe and maintainable.

