# MinIO - Deep Dive Architecture & Data Flow

## Table of Contents
1. [System Architecture](#system-architecture)
2. [Request Processing Lifecycle](#request-processing-lifecycle)
3. [Storage Architecture](#storage-architecture)
4. [Distributed System Design](#distributed-system-design)
5. [Data Consistency Model](#data-consistency-model)
6. [Component Interaction Guide](#component-interaction-guide)

---

## System Architecture

### Multi-Tier Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                              │
│  • S3 API Clients (wget, mc, boto3, AWS SDK)                     │
│  • Web Console (http://localhost:9000)                           │
└─────────────────────────┬──────────────────────────────────────┘
                          │
┌─────────────────────────┴──────────────────────────────────────┐
│                    HTTP/HTTPS SERVER                             │
│  • net/http based server                                         │
│  • Support for virtual-hosted style and path-style addressing   │
│  • TLS/SSL support                                              │
└─────────────────────────┬──────────────────────────────────────┘
                          │
┌─────────────────────────┴──────────────────────────────────────┐
│                   REQUEST ROUTER                                 │
│  File: cmd/api-router.go                                        │
│  • Matches HTTP path to handler function                        │
│  • Dispatches to appropriate handler                            │
│  • Handles preflight requests                                   │
└─────────────────────────┬──────────────────────────────────────┘
                          │
        ┌─────────────────┼─────────────────┬──────────────┐
        │                 │                 │              │
        ▼                 ▼                 ▼              ▼
   ┌─────────┐      ┌────────┐       ┌────────┐     ┌────────┐
   │ Object  │      │ Bucket │       │ Admin  │     │  Auth  │
   │Handlers │      │Handlers│       │Handlers│     │Handlers│
   └─────────┘      └────────┘       └────────┘     └────────┘
        │                 │                 │              │
        └─────────────────┼─────────────────┴──────────────┘
                          ▼
        ┌────────────────────────────────────────────┐
        │  AUTHENTICATION & AUTHORIZATION LAYER      │
        │                                            │
        │  Authentication (cmd/auth-handler.go):    │
        │    - V4 signature verification            │
        │    - Token validation                     │
        │    - LDAP/OpenID integration              │
        │                                            │
        │  Authorization (cmd/acl-handlers.go):     │
        │    - IAM policy evaluation                │
        │    - Bucket ACLs                          │
        │    - Object ACLs                          │
        └────────────────────────────────────────────┘
                          │
        ┌─────────────────┼────────────────────────────┐
        │                 │                            │
        ▼                 ▼                            ▼
   ┌──────────┐    ┌──────────────┐         ┌─────────────────┐
   │ Storage  │    │ Metadata &   │         │  Replication &  │
   │  Engine  │    │ Configuration│         │  Notification   │
   └──────────┘    └──────────────┘         └─────────────────┘
        │                 │                            │
        └─────────────────┼────────────────────────────┘
                          ▼
        ┌────────────────────────────────────────────┐
        │  CONSISTENCY & COORDINATION                │
        │                                            │
        │  • Distributed Locking (internal/dsync/)  │
        │  • Healing Operations                      │
        │  • Layout Configuration                    │
        │  • Erasure Coding Management              │
        └────────────────────────────────────────────┘
                          │
        ┌─────────────────┼──────────────────────┐
        │                 │                      │
        ▼                 ▼                      ▼
   ┌──────────┐    ┌───────────┐         ┌───────────┐
   │ Object   │    │ Metadata  │         │ Encryption│
   │ Storage  │    │ Storage   │         │ & Versioning
   │(Erasure) │    │(DiskRoot) │         │           │
   └──────────┘    └───────────┘         └───────────┘
        │                 │                      │
        └─────────────────┼──────────────────────┘
                          ▼
        ┌────────────────────────────────────────────┐
        │      PHYSICAL STORAGE LAYER                │
        │                                            │
        │  • File system (XFS, ext4, etc.)          │
        │  • Object files (data + metadata)         │
        │  • Bucket directories                     │
        │  • Disk pool management                   │
        └────────────────────────────────────────────┘
```

### Package Dependency Graph

```
cmd/                 (Application Layer)
  ├── Depends on: auth, config, bucket operations
  └── Routes requests to specific handlers
        │
        ├──► internal/auth/           (Authentication)
        ├──► internal/config/         (Configuration)
        ├──► internal/bucket/         (Storage Engine)
        ├──► internal/disk/           (I/O Operations)
        ├──► internal/dsync/          (Locking)
        ├──► internal/event/          (Notifications)
        └──► internal/grid/           (Inter-node comm)
              │
              ├──► internal/rest/     (Remote calls)
              ├──► internal/http/     (HTTP utils)
              └──► internal/lock/     (Concurrency)
                    │
                    ├──► internal/store/   (Queuing)
                    ├──► internal/crypto/  (Security)
                    └──► internal/etag/    (Hashing)
```

---

## Request Processing Lifecycle

### Three Main Request Types

#### 1. Object Upload (PUT /bucket/key)

```
CLIENT REQUEST: PUT /bucket/key
        │ HTTP Request with body (object data)
        │
        ▼
┌─────────────────────────────────────┐
│ Router (api-router.go)              │
│ Matches: PUT /bucket/{key:.*}       │
│ Dispatches to: objectPutHandler     │
└─────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────┐
│ Authentication Layer                │
│ (cmd/auth-handler.go)               │
│                                     │
│ 1. Extract AWS Signature V4         │
│ 2. Verify signature with secret     │
│ 3. Authenticate request             │
│    ✓ Signature valid                │
│    ✗ Return 403 Forbidden           │
└─────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────┐
│ Authorization Layer                 │
│ (cmd/acl-handlers.go)               │
│                                     │
│ 1. Get IAM policy for user          │
│ 2. Check bucket policy              │
│ 3. Verify permissions               │
│    ✓ Allowed                        │
│    ✗ Return 403 Access Denied       │
└─────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────┐
│ Pre-upload Checks                   │
│                                     │
│ 1. Check bucket exists              │
│ 2. Validate object metadata         │
│ 3. Parse multipart upload (if any)  │
│ 4. Get/create multipart ID          │
└─────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────┐
│ Acquire Distributed Lock            │
│ (internal/dsync/)                   │
│                                     │
│ Lock: bucket/key path               │
│ Protects: Against concurrent writes │
│ Duration: Until write completes     │
└─────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────┐
│ Encryption Processing               │
│ (internal/bucket/encryption/)       │
│                                     │
│ 1. Check if bucket has encryption  │
│ 2. Get encryption key (KMS if used)│
│ 3. Setup encryption cipher          │
└─────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────┐
│ Versioning Check                    │
│ (internal/bucket/versioning/)       │
│                                     │
│ 1. Is versioning enabled?           │
│ 2. If yes: Create version ID        │
│ 3. If no: Replace existing object   │
└─────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────┐
│ Erasure Encoding                    │
│ (internal/bucket/object/)           │
│                                     │
│ 1. Read input stream                │
│ 2. Encrypt if necessary             │
│ 3. Split into M data + N parity    │
│ 4. Calculate part hashes            │
└─────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────┐
│ Write to Disk                       │
│ (internal/disk/)                    │
│                                     │
│ 1. For each encoded part:           │
│    a. Write to appropriate drive    │
│    b. Verify write (checksum)       │
│    c. Update metadata               │
│                                     │
│ 2. Write object metadata            │
│    a. Size, hash, timestamp         │
│    b. User metadata                 │
│    c. Version ID (if versioned)     │
└─────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────┐
│ Release Distributed Lock            │
│                                     │
│ Allow other requests to proceed     │
└─────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────┐
│ Trigger Async Tasks                 │
│                                     │
│ 1. Send event notification          │
│ 2. Enqueue replication task         │
│ 3. Update metrics                   │
└─────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────┐
│ Build Response (cmd/api-response.go)│
│                                     │
│ • ETag (entity tag)                 │
│ • Version ID                        │
│ • Upload ID (if multipart)          │
│ • Status 200 OK                     │
└─────────────────────────────────────┘
        │
        ▼
CLIENT RESPONSE: 200 OK with ETag
```

#### 2. Object Download (GET /bucket/key)

```
CLIENT REQUEST: GET /bucket/key
        │
        ▼
├─ Router → objectGetHandler
├─ Authentication & Authorization
├─ Distributed Lock (read-lock)
│
├─ Retrieve object metadata
│   └─ Size, version, encryption key, etc.
│
├─ Fetch encrypted data parts
│   └─ internal/disk/: Read from appropriate drives
│
├─ Reconstruct object (if needed)
│   └─ If some parts missing: Use parity shards
│
├─ Decrypt (if encrypted)
│   └─ internal/crypto/: Decrypt with key
│
├─ Stream to client
│   └─ Send data in chunks
│
├─ Release read-lock
│
└─ Return: 200 OK with object data
```

#### 3. Bucket Operations (PUT / for bucket creation)

```
CLIENT REQUEST: PUT / (bucket creation)
        │
        ▼
├─ Router → bucketPutHandler
├─ Authentication & Authorization
├─ Validate bucket name
├─ Acquire distributed lock
│
├─ Create bucket directories
│   ├─ Create on each drive in pool
│   ├─ Create metadata directory
│   └─ Initialize versioning index (if enabled)
│
├─ Store bucket configuration
│   ├─ Policy
│   ├─ ACL
│   ├─ Lifecycle rules
│   ├─ Replication config
│   └─ Encryption settings
│
├─ Release distributed lock
│
└─ Return: 200 OK
```

---

## Storage Architecture

### Disk Pool Organization

```
MinIO Server
└─ Storage Pool 0
   ├─ Disk 0
   │  ├─ Erasure Set 0
   │  │  ├─ bucket-1/
   │  │  │  ├─ object-1 (part 0,0)  [8 data shards]
   │  │  │  ├─ object-2 (part 1,1)
   │  │  │  └─ .minio.sys/           [metadata]
   │  │  │     ├─ buckets/
   │  │  │     ├─ policies/
   │  │  │     ├─ iam/
   │  │  │     └─ config/
   │  │  │
   │  │  └─ Erasure Set 1
   │  │     └─ (Another set of 8 disks)
   │  │
   │  └─ Disk 1, 2, 3... (7 data + 4 parity within set)
   │
   └─ Storage Pool 1
      └─ Disk 8, 9, 10... (another erasure set)
```

### Erasure Coding Distribution

```
Single Object Storage Pattern (8+4 configuration):

Original Object: 1GB
        │
        ▼ Split into 8 parts (125MB each)
        │
        ├─ Data Shard 0 → Drive 0
        ├─ Data Shard 1 → Drive 1
        ├─ Data Shard 2 → Drive 2
        ├─ Data Shard 3 → Drive 3
        ├─ Data Shard 4 → Drive 4
        ├─ Data Shard 5 → Drive 5
        ├─ Data Shard 6 → Drive 6
        ├─ Data Shard 7 → Drive 7
        ├─ Parity 0 → Drive 8
        ├─ Parity 1 → Drive 9
        ├─ Parity 2 → Drive 10
        └─ Parity 3 → Drive 11

Recovery Capability:
- Can recover from loss of ANY 4 drives out of 12
- 33% overhead for fault tolerance
- Faster than replication (uses less space)
```

### Metadata Organization

```
.minio.sys/ (System metadata directory)
├─ buckets/
│  └─ bucket-name/
│     ├─ object.json         (object metadata)
│     ├─ versions/
│     │  ├─ version-id-1.json
│     │  └─ version-id-2.json
│     └─ .trash/             (deleted objects)
│
├─ policies/
│  ├─ user-policy.json
│  └─ group-policy.json
│
├─ iam/
│  ├─ users/
│  │  └─ username.json
│  ├─ groups/
│  │  └─ groupname.json
│  └─ service-accounts/
│     └─ serviceaccount.json
│
├─ config/
│  ├─ config.json            (server config - KV store)
│  ├─ encrypt/              (encryption config)
│  ├─ notification/         (event config)
│  └─ lambda/               (lambda config)
│
├─ site-replication/
│  └─ cluster-info/         (peer info)
│
└─ webhooks/
   └─ webhook-endpoints.json
```

---

## Distributed System Design

### Distributed Locking Mechanism

```
Problem: Ensure only one operation modifies an object at a time
Solution: Distributed locks via internal/dsync/

Lock Request Flow:
┌─────────────────────────────────┐
│ Node A wants to lock object-1   │
└──────────────┬──────────────────┘
               │
    ┌──────────┼──────────┬─────────┐
    │          │          │         │
    ▼          ▼          ▼         ▼
  Node A    Node B    Node C    Node D
  (Local)   (Remote)  (Remote)  (Remote)
    │          │          │         │
    │ Acquire distributed lock on (bucket-name, object-name)
    │
    ├─ Majority quorum required
    ├─ If 3+ out of 4 grant lock → Success
    ├─ Timeout if quorum not reached
    └─ Automatically released after operation

Implementation Details:
• Each node maintains lock table
• Locks stored in memory with timeout
• Coordinated via internal/grid/ RPC
• Used for: multipart uploads, deletions, overwrites
```

### Inter-Node Communication (internal/grid/)

```
Grid RPC System:

Node A (Client)
    │
    ├─ Establish persistent connection to Node B
    │
    ├─ Send RPC call: HealObject(bucket, object)
    │
    ├─ Wait for response
    │              │
    │              ▼
    │  Network: TCP connection via internal/grid/
    │              │
    │              ▼
    │          Node B (Server)
    │          Process request
    │          Return result
    │              │
    ▼◄─────────────┘
    Response received
    
Used for:
- Healing operations
- Replication checkins
- Distributed locking
- Metadata replication
- Cluster membership updates
```

---

## Data Consistency Model

### Write Consistency

```
MinIO guarantees: STRONG CONSISTENCY

1. Write:
   ┌─────────────────────────────────────┐
   │ Client PUT request                  │
   │ MinIO acknowledges write            │
   └─────────────────────────────────────┘
   ↓
   Data is immediately readable from any node

2. Read after write:
   Any subsequent read sees the written data
   (within same transaction or after)

3. Immediate consistency:
   • No eventual consistency windows
   • Data available across cluster immediately
   • Exception: replication to remote clusters (async)
```

### Quorum-Based Operations

```
Write Operation Quorum:

Object split into M (data) + N (parity) parts
Default: 8 data + 4 parity = 12 parts

For successful write:
┌──────────────────────────────────────┐
│ Require: M/2 + 1 parts written       │
│ (majority of data parts)             │
│ Example: Need at least 5 of 8 parts  │
└──────────────────────────────────────┘

If quorum achieved:
├─ Write considered successful
├─ Client gets 200 OK
└─ Remaining parts written in background

If quorum NOT achieved:
├─ Write fails
├─ Operation rolled back
└─ Client gets error

Benefit: Tolerance for up to N drive failures
```

---

## Component Interaction Guide

### Storage Operation Sequence

```
Operation: Overwrite object with new content
Timeline:

T1: Client sends PUT request
    └─> Router identifies object handler

T2: Auth handler verifies signature
    └─> Handler: cmd/auth-handler.go

T3: ACL handler checks permissions
    └─> Handler: cmd/acl-handlers.go

T4: Versioning system invoked
    ├─> Old version kept (if versioning enabled)
    ├─> New version ID generated
    └─> Module: internal/bucket/versioning/

T5: Encryption system prepares cipher
    └─> Module: internal/bucket/encryption/

T6: Distributed lock acquired
    └─> Module: internal/dsync/
    └─> Blocks other write attempts

T7: Data erasure-coded
    ├─> Split into M data + N parity parts
    ├─> Calculate hashes
    └─> Module: internal/bucket/object/

T8: Metadata encoded
    ├─> Size, hash, timestamp
    ├─> User metadata
    └─> Version information

T9: Parts written to disks
    ├─> Write to M/2+1 drives (quorum)
    ├─> Remaining writes in background
    └─> Module: internal/disk/

T10: Distributed lock released
    └─> Other operations can proceed

T11: Event generated
    ├─> If event notification configured
    ├─> Send to targets (webhook, AMQP, etc.)
    └─> Module: internal/event/

T12: Replication enqueued
    ├─> If bucket replication enabled
    ├─> Send to peer clusters
    └─> Module: internal/bucket/replication/

T13: Response generated
    ├─> ETag calculated
    ├─> Version ID included
    └─> Handler: cmd/api-response.go

T14: Response sent to client
    └─> 200 OK with metadata
```

### Healing Operation Flow

```
Automatic Healing (Background):
Location: cmd/background-heal-ops.go

Loop every N seconds:
├─ Scan disk pool for inconsistencies
├─ Check object replicas
├─ Verify erasure code integrity
└─ For each problem found:
   │
   ├─ Reconstruct object
   │  └─ Module: internal/bucket/object/
   │
   ├─ Compare versions across nodes
   │  └─ Via internal/grid/ RPC
   │
   ├─ Replace damaged parts
   │  └─ Module: internal/disk/
   │
   └─ Update metadata

Admin-Triggered Healing:
Command: minio admin heal <target>
Location: cmd/admin-heal-ops.go

├─ Explicit healing of specific path
├─ More aggressive than automatic
└─ Used for recovery operations
```

### Replication Flow

```
Bucket Replication Enabled:

Local Object Write
        │
        ▼ Generate replication event
        │
Module: internal/bucket/replication/
        │
        ├─ Create replication task
        ├─ Queue in replication queue
        └─ Asynchronous processing
                │
                ▼
        Connect to remote MinIO cluster
                │
                ├─ Authenticate
                ├─ Check if object exists
                ├─ Compare metadata/version
                └─ Replicate if needed
                        │
                        ▼
                Remote cluster:
                ├─ Object received
                ├─ Stored with version marker
                └─ Marked as replicated

Note: Replication is ASYNCHRONOUS
• Write confirmed before replication completes
• Replication happens in background
• Can be configured with priorities
```

---

## Key Design Patterns

### 1. Handler Pattern (cmd/)

```go
// Pattern used throughout cmd package
func (objectHandler) MethodHandler(w http.ResponseWriter, r *http.Request) {
    // 1. Authenticate
    // 2. Get object info
    // 3. Apply business logic
    // 4. Send response
}
```

### 2. Distributed Locking Pattern

```go
// Used for operations requiring mutual exclusion
lock := dsync.NewDRWMutex("bucket/key", ...)
if lock.TryLock(ctx, timeout) {
    defer lock.Unlock()
    // Perform operation
}
```

### 3. Streaming Pattern

```go
// Used for large object operations
// Avoid loading entire object in memory
for chunk := range dataStream {
    encoder.Write(chunk)  // Encode/encrypt chunk
    diskWriter.Write(chunk)  // Write to disk
    hashCalculator.Write(chunk)  // Calculate hash
}
```

### 4. Configuration Pattern

```go
// Internal/config provides:
cfg := config.Config()
value := cfg.Get("section", "key")
// Type-safe access to configuration
```

### 5. Error Handling Pattern

```go
// Use S3-compatible error codes
if err := operation() {
    return minio.ErrorResponse(
        http.StatusInternalServerError,
        minio.ErrInternalServerError)
}
```

---

## Performance Considerations

### Optimization Points

1. **Erasure Coding Performance**
   - 8+4 configuration balances performance and reliability
   - Can be adjusted per pool
   - More parity = slower writes, better reliability

2. **Caching Strategy**
   - internal/cachevalue/ - TTL-based caching
   - Metadata cached in memory
   - Configuration cache with periodic refresh

3. **Connection Pooling**
   - HTTP client connection reuse
   - RPC connection persistence
   - Reduces connection overhead

4. **Disk I/O Optimization**
   - Write-ahead logging
   - Batch writes where possible
   - Drive read load balancing

### Bottleneck Analysis

```
Typical bottlenecks in order of impact:
1. Disk I/O speed (most critical)
   └─ Use fast NVMe SSDs or fast HDDs
   
2. Network bandwidth (in distributed setup)
   └─ Use fast cluster interconnect
   
3. CPU (erasure coding operations)
   └─ Modern CPUs have hardware acceleration
   
4. Memory (metadata caching)
   └─ Larger memory = more cached metadata
```

