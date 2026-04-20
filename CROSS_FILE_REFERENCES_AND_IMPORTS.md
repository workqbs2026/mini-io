# MinIO - Complete Cross-File References & Import Structure

## Table of Contents
1. [Import Dependency Map](#import-dependency-map)
2. [Major File Groups & Their Interactions](#major-file-groups--their-interactions)
3. [Critical Cross-File References](#critical-cross-file-references)
4. [How to Navigate Between Files](#how-to-navigate-between-files)
5. [Interface Implementation Map](#interface-implementation-map)
6. [Global State & Who Accesses It](#global-state--who-accesses-it)
7. [Package Dependency Chains](#package-dependency-chains)

---

## Import Dependency Map

### Core Dependency Layers

```
┌─────────────────────────────────────────────────────────┐
│                    HTTP Layer                            │
│  net/http (standard library)                            │
│  All handlers: (*http.ResponseWriter, *http.Request)   │
└────────────────┬────────────────────────────────────────┘
                 │
┌────────────────┴────────────────────────────────────────┐
│              cmd/ Package (Application)                  │
│  • *-handlers.go: HTTP handlers                         │
│  • api-router.go: Request routing                       │
│  • object-api-interface.go: ObjectLayer interface      │
│  • storage-interface.go: StorageAPI interface          │
│                                                         │
│  Imports:                                              │
│  └─ internal/auth/        (authentication)             │
│  └─ internal/config/      (configuration)              │
│  └─ internal/bucket/      (storage)                    │
│  └─ internal/disk/        (I/O)                        │
│  └─ internal/dsync/       (distributed locking)        │
│  └─ internal/logger/      (logging)                    │
│  └─ internal/event/       (notifications)              │
└────────────────┬────────────────────────────────────────┘
                 │
┌────────────────┴────────────────────────────────────────┐
│           internal/ Package (Core Libraries)            │
│                                                         │
│  Level 1 - Direct implementations:                     │
│  ├─ internal/bucket/object/  (storage engine)          │
│  ├─ internal/disk/           (file I/O)                │
│  ├─ internal/auth/           (authentication)          │
│  ├─ internal/crypto/         (encryption)              │
│  └─ internal/logger/         (logging)                 │
│                                                         │
│  Level 2 - Coordination:                               │
│  ├─ internal/dsync/          (distributed locking)     │
│  ├─ internal/grid/           (RPC communication)       │
│  ├─ internal/event/          (pub-sub)                 │
│  └─ internal/rest/           (HTTP client)             │
│                                                         │
│  Level 3 - Utilities:                                  │
│  ├─ internal/config/         (configuration)           │
│  ├─ internal/ioutil/         (I/O utilities)           │
│  ├─ internal/hash/           (hashing)                 │
│  └─ internal/etag/           (entity tags)             │
└─────────────────────────────────────────────────────────┘
```

---

## Major File Groups & Their Interactions

### Group 1: HTTP Request Handling

**Key Files:**
- `cmd/api-router.go` - Route dispatcher
- `cmd/object-handlers.go` - Object operations
- `cmd/bucket-handlers.go` - Bucket operations
- `cmd/admin-handlers.go` - Admin operations
- `cmd/auth-handler.go` - Authentication

**Interaction Flow:**
```
HTTP Request
    ↓
api-router.go:                 (Route to handler)
    ├─ Match URL pattern
    ├─ Call appropriate handler
    └─ Pass *http.ResponseWriter, *http.Request
          ↓
auth-handler.go:               (Verify signature)
    ├─ Extract AWS Signature V4
    ├─ Validate with secret key
    └─ Check IAM policies
          ↓
*-handlers.go:                 (Business logic)
    ├─ Call ObjectLayer methods
    ├─ Handle versioning
    ├─ Manage replication
    └─ Send response
```

**Cross-File References:**
```go
// In cmd/api-router.go:
import "github.com/minio/minio/internal/auth"

// Call object handler
Router.HandleFunc("/", objectHandler.ServeHTTP)

// In cmd/object-handlers.go:
func (o *ObjectHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    cred := auth.GetCredential(r)  // References auth package
    
    // Call object API
    info, err := o.objectAPI.GetObject(ctx, bucket, key, opts)
}
```

### Group 2: Storage Engine

**Key Files:**
- `internal/bucket/object/` - Core storage
- `cmd/erasure-*.go` - Erasure codec
- `internal/disk/` - Disk I/O
- `cmd/xl-storage.go` - Storage implementation

**Interaction Flow:**
```
Object Operation (PUT/GET)
    ↓
erasureObjects:                (Erasure set handler)
    ├─ Call bucket/object methods
    ├─ Handle versioning
    ├─ Manage encryption
    └─ Coordinate across drives
          ↓
bucket/object/:                (Storage logic)
    ├─ Erasure encode/decode
    ├─ Version management
    ├─ Encryption handling
    └─ Calculate hashes
          ↓
xl-storage:                    (Disk layer)
    ├─ Read/write files
    ├─ Manage directories
    ├─ Handle disk errors
    └─ Hardware I/O
```

**Cross-File References:**
```go
// In cmd/erasure-multipart.go:
func (er erasureObjects) completeMultipartUpload(...) error {
    // Calls internal/bucket/object methods
    return er.putObject(ctx, bucket, object, data)
}

// In internal/bucket/object/put.go:
func (o *ObjectLayer) Put(ctx context.Context, ...) error {
    // Calls disk layer
    return o.xl.Write(ctx, volume, path, data)
}
```

### Group 3: Replication System

**Key Files:**
- `cmd/bucket-replication-*.go` - Replication logic
- `cmd/bucket-replication-utils.go` - Helper functions
- `internal/bucket/replication/` - Core implementation
- `internal/grid/` - Inter-node coordination

**Interaction Flow:**
```
Object Write with Replication Enabled
    ↓
bucket-replication-utils.go:   (Track replicas)
    └─ Get replication config
          ↓
internal/bucket/replication/:  (Replication engine)
    ├─ Queue replication task
    ├─ Connect to peer clusters
    └─ Send object data
          ↓
internal/grid/:                (RPC calls)
    ├─ Establish connection
    ├─ Serialize data
    └─ Send to remote node
```

**Cross-File References:**
```go
// In cmd/bucket-replication-utils.go:
func (r *ReplicationManager) queue(task ReplicationTask) {
    r.tasks <- task  // Send to replication worker
}

// In internal/bucket/replication/replicator.go:
func (rep *Replicator) Start() {
    for task := range r.tasks {
        // Call internal/grid to send to peer
        conn := grid.GetConnection(peer)
        conn.Replicate(ctx, task)
    }
}
```

### Group 4: Distributed Locking

**Key Files:**
- `cmd/namespace-lock.go` - Object locking
- `internal/dsync/drwmutex.go` - Distributed RWMutex
- `internal/grid/` - Lock coordination
- `cmd/erasure-object.go` - Uses locking

**Interaction Flow:**
```
Write Operation on Object
    ↓
namespace-lock.go:             (Get lock)
    ├─ Create DRWMutex for (bucket/key)
    ├─ Call TryLock() or Lock()
    └─ Blocks until all nodes agree
          ↓
internal/dsync/drwmutex.go:    (Coordinate locks)
    ├─ Build quorum
    ├─ Send lock request to all nodes
    ├─ Count votes
    └─ Return when majority grants
          ↓
internal/grid/:                (Network layer)
    ├─ Connect to peer nodes
    ├─ Send lock RPC
    └─ Receive lock grant/deny
          ↓
After Operation Completes:
    ├─ Call Unlock()
    └─ Release all locks
```

**Cross-File References:**
```go
// In cmd/namespace-lock.go:
func (l *NSLock) Lock(ctx context.Context) bool {
    // Uses DRWMutex
    return l.rwMutex.Lock(ctx, 1*time.Second)
}

// In internal/dsync/drwmutex.go:
func (dm *DRWMutex) Lock(ctx context.Context, timeout time.Duration) bool {
    // Uses internal/grid to coordinate
    return dm.acquireLock(ctx, timeout)
}

// In internal/grid/handlers.go:
func handleLockRequest(lock string) {
    // Process lock request from remote node
}
```

---

## Critical Cross-File References

### Reference Type 1: Interface Usage

**ObjectLayer Interface**
- **Defined in:** `cmd/object-api-interface.go` (Line 246)
- **Implemented by:** `cmd/erasure-*.go`, `cmd/erasure-objects.go`
- **Used by:** All handlers in `cmd/*-handlers.go`

```go
// cmd/object-api-interface.go
type ObjectLayer interface {
    GetObject(ctx context.Context, bucket, object string, ...) (*GetObjectReader, error)
    PutObject(ctx context.Context, bucket, object string, ...) (ObjectInfo, error)
    DeleteObject(ctx context.Context, bucket, object string, ...) (DeleteResp, error)
    // 50+ methods...
}

// cmd/erasure-objects.go
type erasureObjects struct {
    // Implementation
}

func (er erasureObjects) GetObject(ctx context.Context, ...) {...}
func (er erasureObjects) PutObject(ctx context.Context, ...) {...}

// cmd/object-handlers.go (in all handlers)
func objectGetHandler(w http.ResponseWriter, r *http.Request) {
    objectAPI := getObjectAPI()  // Get interface
    objectAPI.GetObject(ctx, bucket, key, opts)  // Call method
}
```

**StorageAPI Interface**
- **Defined in:** `cmd/storage-interface.go` (Line 29)
- **Implemented by:** `cmd/xl-storage.go`, `cmd/storage-rest-client.go`
- **Used by:** Storage layer operations

```go
// cmd/storage-interface.go
type StorageAPI interface {
    WriteAll(ctx context.Context, volume, path string, data []byte) error
    ReadAll(ctx context.Context, volume, path string) ([]byte, error)
    // 30+ methods...
}

// cmd/xl-storage.go implements StorageAPI
func (s *xlStorage) WriteAll(ctx context.Context, ...) error {
    // Write to disk
}
```

### Reference Type 2: Configuration Access

**How Configuration Flows:**

```go
// 1. Loaded at startup
// cmd/server-main.go
config, err := config.Load(ctx)

// 2. Stored in global system
// var globalConfigSys *ConfigSystem

// 3. Accessed from anywhere
// cmd/bucket-handlers.go
func bucketHandler(w, r) {
    cfg := globalConfigSys.Get("section")  // Thread-safe read
}

// 4. Updated by admin
// cmd/admin-handlers.go
func adminUpdateConfig(w, r) {
    globalConfigSys.Set("section", value)  // Thread-safe write
}
```

**Key File Interactions:**
```
config/config.go
    ├─ config/api/api.go
    ├─ config/batch/batch.go
    ├─ config/compress/compress.go
    ├─ config/notify/notify.go
    └─ ... (20+ config types)

All read/written via:
    cmd/admin-handlers-config-kv.go
```

### Reference Type 3: Event System

**How Events Flow:**

```go
// 1. Event triggered
// cmd/object-handlers.go (after PUT object)
globalNotificationSys.Send(Event{
    Bucket: "mybucket",
    Object: "mykey",
    Operation: "PUT",
})

// 2. Event system processes
// internal/event/event.go
func (e *EventSystem) Send(event Event) {
    for _, target := range e.targets {
        target.Send(event)  // Async send to each target
    }
}

// 3. Target sends to external system
// internal/event/target/webhook.go
func (w *WebhookTarget) Send(event Event) {
    httpClient.Post(w.url, event)  // HTTP to webhook
}

// internal/event/target/kafka.go
func (k *KafkaTarget) Send(event Event) {
    producer.Send(k.topic, event)  // Send to Kafka
}
```

**Cross-File References:**
```go
// cmd/bucket-notification-handlers.go
// Read/write event configuration
globalNotificationSys.UpdateConfig()

// cmd/object-handlers.go
// Trigger events on operations
globalNotificationSys.Send(ObjectEvent)

// internal/event/targetlist.go
// Manage notification targets
targetlist.Add(httpTarget)
targetlist.Remove(kafkaTarget)
```

---

## How to Navigate Between Files

### Navigation Pattern 1: Following an Operation

**Goal:** Understand what happens during `PUT /bucket/key`

**Steps:**

1. Start at router:
   ```
   cmd/api-router.go
   └─ Routes PUT / to objectPutHandler
   ```

2. Find handler:
   ```
   cmd/object-handlers.go
   └─ func objectPutHandler(w, r)
   └─ Calls objectAPI.PutObject()
   ```

3. Find interface:
   ```
   cmd/object-api-interface.go
   └─ type ObjectLayer interface
   └─ func (ol ObjectLayer) PutObject(...) ObjectInfo, error
   ```

4. Find implementation:
   ```
   cmd/erasure-multipart.go or cmd/erasure.go
   └─ func (er erasureObjects) PutObject(...)
   └─ Calls internal/bucket/object methods
   ```

5. Find storage engine:
   ```
   internal/bucket/object/put.go
   └─ func Put(ctx context.Context, ...)
   └─ Calls storage layer
   ```

6. Find disk I/O:
   ```
   internal/disk/disk.go
   └─ func WriteAll(ctx context.Context, ...)
   └─ File system write
   ```

### Navigation Pattern 2: Finding Where Type is Used

**Example:** Find all uses of `ObjectOptions`

**Steps:**

1. Find definition:
   ```bash
   grep -n "type ObjectOptions" cmd/api-datatypes.go
   ```

2. Find all usages:
   ```bash
   grep -r "ObjectOptions" cmd/
   grep -r "ObjectOptions" internal/
   ```

3. Check each usage to understand parameter flow

### Navigation Pattern 3: Following an Interface Implementation

**Example:** Find all implementations of `Target` interface

**Steps:**

1. Find interface:
   ```bash
   grep -n "^type Target interface" internal/event/targetlist.go
   ```

2. Find implementations:
   ```bash
   grep -r "func.*Target.*Send" internal/event/target/
   # Output shows:
   # - internal/event/target/webhook.go
   # - internal/event/target/kafka.go
   # - internal/event/target/amqp.go
   # - etc.
   ```

3. Each file is independent implementation

### Navigation Pattern 4: Tracing a Global Reference

**Example:** Follow `globalNotificationSys` usage

**Steps:**

1. Find declaration:
   ```bash
   grep -n "var globalNotificationSys" cmd/*.go
   ```

2. Find initialization:
   ```bash
   grep -n "globalNotificationSys =" cmd/server-main.go
   ```

3. Find all uses:
   ```bash
   grep -r "globalNotificationSys\." cmd/
   grep -r "globalNotificationSys\." internal/
   ```

4. Understand pattern:
   - Declared in one file
   - Initialized in server-main.go
   - Used in: handlers, background ops, admin commands

---

## Interface Implementation Map

### Complete Interface Implementations

| Interface | Location | Implementations | File Count |
|-----------|----------|-----------------|-----------|
| **ObjectLayer** | `cmd/object-api-interface.go` | erasureObjects | 8+ files |
| **StorageAPI** | `cmd/storage-interface.go` | xlStorage, REST client | 3+ files |
| **Target** | `internal/event/targetlist.go` | Webhook, Kafka, MQTT, AMQP, Redis | 5+ files |
| **Logger** | `internal/logger/console.go` | ConsoleLogger, FileLogger, JSONLogger | 4+ files |
| **SSE Type** | `internal/crypto/sse.go` | S3, KMS, S3C variants | 3+ files |
| **IAMStorageAPI** | `cmd/iam-store.go` | IAMStorageFileAPI | 1+ files |
| **RWLocker** | `cmd/namespace-lock.go` | sync.RWMutex, dsync.DRWMutex | Embedded |

### Where to Find Implementations

```
Interface Definition
    ↓
cmd/object-api-interface.go
    └─ type ObjectLayer interface {
        GetObject(...)
        PutObject(...)
        DeleteObject(...)
        ...
    }
    ↓
Find All Implementations
    ↓
cmd/erasure.go                    func (er erasureObjects) GetObject(...)
cmd/erasure-multipart.go          func (er erasureObjects) PutObject(...)
cmd/erasure-object.go             func (er erasureObjects) DeleteObject(...)
...

All Implementations Must Have:
├─ Same receiver type (or pointer to)
├─ Same method names
├─ Same signatures
└─ Same error types
```

---

## Global State & Who Accesses It

### Global State Registry

| Global Variable | Type | Declaration | Accessed By | Thread Safety |
|-----------------|------|-------------|-------------|---------------|
| `GlobalContext` | context.Context | server-main.go | All goroutines | Immutable/safe |
| `globalObjectAPI` | ObjectLayer | server-main.go | All handlers | Read-only |
| `globalIAMSys` | *IAMSystem | server-main.go | Admin/Auth handlers | sync.RWMutex |
| `globalNotificationSys` | *NotificationSys | server-main.go | Handlers/events | Thread-safe methods |
| `globalBucketMetadata` | *BucketMetadata | server-main.go | All handlers | sync locks |
| `globalServerCtxt` | serverCtxt | server-main.go | Signal handlers | Atomic fields |
| `globalConfigSys` | *ConfigSystem | server-main.go | Admin/handlers | Locked access |
| `globalBatchJobsMetrics` | *BatchMetrics | server-main.go | Background jobs | Atomic stats |

### Access Patterns

**Read-Only Access (Safe):**
```go
// All handlers can read these safely
objectAPI := globalObjectAPI
ctx := GlobalContext
```

**Protected Write Access:**
```go
// Requires synchronization
globalIAMSys.Lock()
defer globalIAMSys.Unlock()
globalIAMSys.Update(policies)

// Or via method that locks internally
globalNotificationSys.Notify(event)  // Thread-safe
globalConfigSys.Set(key, value)      // Thread-safe
```

**Atomic Access:**
```go
// Lock-free atomic operations
globalBatchJobsMetrics.AddBytes(n)  // Atomic counter
```

---

## Package Dependency Chains

### Chain 1: HTTP Request ↔ Storage

```
net/http
    ↓
cmd/api-router.go (routing)
    ↓
cmd/*-handlers.go (request handling)
    ├─ Calls: cmd/object-api-interface.go (ObjectLayer)
    │
    ├─ Implements: cmd/erasure-*.go (erasureObjects)
    │   ├─ Calls: internal/bucket/object/ (storage engine)
    │   ├─ Calls: internal/bucket/versioning/ (version mgmt)
    │   ├─ Calls: internal/bucket/encryption/ (encryption)
    │   ├─ Calls: internal/bucket/replication/ (replication)
    │   └─ Calls: cmd/xl-storage.go (local storage)
    │
    └─ Calls: cmd/storage-interface.go (StorageAPI)
        ├─ Implements: cmd/xl-storage.go (local)
        └─ Implements: cmd/storage-rest-client.go (remote)
```

### Chain 2: Event Notification

```
Object Write Operation
    ↓
cmd/object-handlers.go
    ↓
Register event with globalNotificationSys
    ↓
cmd/admin-bucket-notification-handlers.go
    ├─ Loaded configs into memory
    └─ Targets stored in: internal/event/targetlist.go

Asynchronous Event Sending:
    ↓
internal/event/event.go (system)
    ├─ Gets event
    └─ For each target:
        ↓
    internal/event/target/*.go
    ├─ webhook.go (HTTP POST)
    ├─ kafka.go (Kafka producer)
    ├─ mqtt.go (MQTT broker)
    ├─ amqp.go (AMQP queue)
    └─ redis.go (Redis pubsub)
```

### Chain 3: Replication

```
Object Write (PUT)
    ↓
cmd/bucket-replication-utils.go
    ├─ Checks if replication enabled
    └─ Queues replication task

Async Replication Worker:
    ↓
internal/bucket/replication/
    ├─ Dequeues task
    ├─ Reads object data
    └─ Calls internal/grid/

Network Layer:
    ↓
internal/grid/connection.go
    ├─ Establishes connection to peer
    ├─ Serializes object
    └─ Sends over WebSocket

Remote MinIO:
    ↓
Receives and processes same as local write
```

### Chain 4: Distributed Locking

```
Write Operation
    ↓
cmd/namespace-lock.go
    ├─ Creates DSyncLock for (bucket/key)
    └─ Calls Lock()

Distributed Sync:
    ↓
internal/dsync/drwmutex.go
    ├─ Builds list of lock servers
    ├─ Sends lock request to all
    └─ Waits for majority response

Network Communication:
    ↓
internal/grid/handlers.go
    ├─ Serializes lock request
    └─ Sends to remote lock manager

All Locked:
    ↓
Write proceeds
    ↓
Unlock called
    ↓
internal/dsync/drwmutex.go
    ├─ Sends unlock to all nodes
    └─ Locks released
```

---

## Import Patterns & Conventions

### Internal Package Imports

**Alias Pattern:**
```go
import (
    // Standard lib
    "encoding/json"
    "context"
    
    // External
    "github.com/minio/cli"
    
    // Internal - with 'x' prefix for utilities
    xhttp "github.com/minio/minio/internal/http"
    xioutil "github.com/minio/minio/internal/ioutil"
    xnet "github.com/minio/pkg/v3/net"
    
    // Internal - no prefix for domain packages
    "github.com/minio/minio/internal/auth"
    "github.com/minio/minio/internal/bucket"
    "github.com/minio/minio/internal/config"
)
```

**Reason for 'x' prefix:**
- Distinguish from standard library
- Make imports more readable
- Avoid naming conflicts


### Typical Handler File Imports

```go
// cmd/object-handlers.go (typical example)
package cmd

import (
    "context"
    "net/http"
    
    "github.com/minio/minio/internal/auth"
    "github.com/minio/minio/internal/bucket"
    "github.com/minio/minio/internal/logger"
    xioutil "github.com/minio/minio/internal/ioutil"
)

func objectGetHandler(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    
    // Get credentials
    creds := auth.GetCredentials(r.Header)
    
    // Get object from API
    reader, err := objectAPI.GetObject(ctx, bucket, key, opts)
    
    // Use logger
    logger.LogIf(ctx, err)
    
    // Use I/O utilities
    xioutil.WriteAll(w, reader)
}
```

---

## Navigation Flowchart

```
┌─ Want to understand an operation (e.g., PutObject)?
│  └─ cmd/api-router.go → cmd/*-handlers.go → cmd/object-api-interface.go
│     └─ cmd/erasure-*.go → internal/bucket/object/ → internal/disk/
│
├─ Want to find where an interface is used?
│  └─ grep "type InterfaceName interface" → grep "InterfaceName" throughout
│
├─ Want to find what calls a function?
│  └─ grep "functionName" → grep "\.functionName" → grep "API\.functionName"
│
├─ Want to trace a global variable?
│  └─ grep "var globalVarName" → grep "globalVarName =" → grep "globalVarName\."
│
├─ Want to understand error handling?
│  └─ cmd/api-errors.go → Specific error type → Where returned → Handler response
│
├─ Want to see concurrency?
│  └─ grep "go func" → grep "chan " → grep "Mutex" → Context propagation
│
└─ Want to add a new feature?
   └─ Identify layer → Find similar code → Copy pattern → Update interfaces
```

---

## Summary

**Remember:**
1. All HTTP requests flow through `api-router.go` → `*-handlers.go`
2. All handlers depend on `ObjectLayer` interface
3. `ObjectLayer` is implemented by `erasureObjects`
4. Storage operations delegate to `internal/bucket/object/`
5. I/O operations delegate to `cmd/xl-storage.go` or REST client
6. Events are collected and asynchronously sent
7. Replication happens via `internal/grid/` communication
8. Distributed locking happens via `dsync.DRWMutex`
9. All operations are context-aware for cancellation
10. Global state is protected by mutexes or is immutable/read-only

With this guide, you can navigate between any two files and understand how they interact!

