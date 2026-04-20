# MinIO - Quick Reference & Navigation Guide

## Quick File Tree Structure

```
minio/
│
├── main.go                                 Entry point
├── go.mod & go.sum                        Dependencies
├── Makefile                               Build targets
│
├── LICENSE                                AGPL v3.0 license
├── README.md                              Main documentation
├── CONTRIBUTING.md                        Contribution guide
├── COMPLIANCE.md                          Compliance info
├── SECURITY.md                            Security policies
│
├── Dockerfile                             Docker image
├── Dockerfile.*                           Variant images
├── docker-buildx.sh                       Build script
│
├── cmd/                                   ★ MAIN APPLICATION LOGIC (453 Go files, ~150K lines)
│   ├── server-main.go                    Server startup
│   ├── api-router.go                     HTTP routing
│   ├── server.go                         Server structure
│   │
│   ├── ★ Object Operations
│   │   ├── object-handlers.go            GET/PUT/DELETE objects
│   │   ├── object-multipart.go           Multipart uploads
│   │   ├── object-acl.go                 Object ACLs
│   │   ├── object-tags.go                Tagging
│   │   ├── object-retention.go           Retention policies
│   │   ├── object-legal-hold.go          Legal hold
│   │   └── api-*.go                      API variations
│   │
│   ├── ★ Bucket Operations
│   │   ├── bucket-handlers.go            Create/List/Delete
│   │   ├── bucket-policy.go              IAM policies
│   │   ├── bucket-lifecycle*.go          Lifecycle policies
│   │   ├── bucket-encryption.go          Encryption config
│   │   ├── bucket-versioning.go          Versioning
│   │   ├── bucket-replication*.go        Replication config
│   │   ├── bucket-notification*.go       Event config
│   │   ├── bucket-cors.go                CORS config
│   │   ├── bucket-tagging.go             Tagging
│   │   ├── bucket-quota.go               Quota management
│   │   ├── bucket-lock.go                Object lock (WORM)
│   │   ├── bucket-acl.go                 Bucket ACL
│   │   └── bucket-compression.go         Compression
│   │
│   ├── ★ Admin Operations
│   │   ├── admin-handlers.go             Admin endpoints
│   │   ├── admin-handlers-users.go       User management
│   │   ├── admin-handlers-idp-*.go       IDP config
│   │   ├── admin-heal-ops.go             Healing commands
│   │   ├── admin-*-handlers*.go          Config management
│   │   └── batch-handlers.go             Batch jobs
│   │
│   ├── ★ Authentication & Security
│   │   ├── auth-handler.go               Request signing
│   │   ├── acl-handlers.go               ACL enforcement
│   │   └── policy-enforcement.go         Policy checks
│   │
│   ├── ★ API & Response
│   │   ├── api-response.go               Response formatting
│   │   ├── api-errors.go                 Error definitions
│   │   ├── api-headers.go                Header handling
│   │   ├── api-datatypes.go              Data types
│   │   └── api-utils.go                  Utilities
│   │
│   ├── ★ Background Operations
│   │   ├── background-heal-ops.go        Healing loop
│   │   ├── background-newdisks-heal-ops.go  New disk healing
│   │   ├── batch-expire.go               Expiration processing
│   │   └── *_test.go                     Tests
│   │
│   └── testdata/                         Test fixtures
│
├── internal/                              ★ CORE LIBRARIES (423 Go files, ~155K lines)
│   │                                      [Internal packages - not exported]
│   │
│   ├── ★ Storage & Persistence
│   │   ├── bucket/                       Bucket operations
│   │   │   ├── object/                  Object storage engine
│   │   │   ├── versioning/              Version management
│   │   │   ├── replication/             Replication logic
│   │   │   ├── encryption/              Encryption handling
│   │   │   ├── lifecycle/               Lifecycle execution
│   │   │   └── bandwidth/               Bandwidth tracking
│   │   ├── disk/                         Disk I/O operations
│   │   ├── store/                        Queue-based storage
│   │   └── etag/                         Content hashing
│   │
│   ├── ★ Distributed Systems
│   │   ├── dsync/                        Distributed locking
│   │   ├── lock/                         Multi-level locks
│   │   ├── lsync/                        Local sync primitives
│   │   ├── grid/                         Node communication (RPC)
│   │   └── rest/                         REST client for remote ops
│   │
│   ├── ★ Configuration & Management
│   │   ├── config/                       Configuration system
│   │   │   ├── api/                     API settings
│   │   │   ├── batch/                   Batch job config
│   │   │   ├── browser/                 Web UI settings
│   │   │   ├── identity/                Identity settings
│   │   │   ├── notify/                  Notification targets
│   │   │   ├── policy/                  Policy settings
│   │   │   └── ... (15+ sub-configs)
│   │   ├── init/                         Initialization bootstrap
│   │   └── logger/                       Logging system
│   │
│   ├── ★ Security & Authentication
│   │   ├── auth/                         Secret key management
│   │   ├── jwt/                          JWT token handling
│   │   ├── crypto/                       Encryption/decryption
│   │   └── kms/                          Key management service
│   │
│   ├── ★ Data Processing
│   │   ├── s3select/                     SQL queries on objects
│   │   │   ├── csv/                     CSV parser
│   │   │   ├── json/                    JSON handling
│   │   │   ├── parquet/                 Parquet support
│   │   │   ├── simdj/                   SIMD JSON
│   │   │   └── sql/                     SQL parser
│   │   ├── hash/                         Hashing algorithms
│   │   ├── arn/                          ARN parsing
│   │   └── amztime/                      AWS time formats
│   │
│   ├── ★ Networking & HTTP
│   │   ├── http/                         HTTP utilities
│   │   ├── net/                          Network operations
│   │   ├── handlers/                     HTTP handlers
│   │   ├── rest/                         REST client
│   │   └── deadlineconn/                 Connection management
│   │
│   ├── ★ Events & Messaging
│   │   ├── event/                        Event system
│   │   │   └── target/                  Event targets (webhooks, AMQP, Kafka, MQTT, etc.)
│   │   └── pubsub/                       Pub/sub messaging
│   │
│   ├── ★ Utilities & Helpers
│   │   ├── ioutil/                       I/O utilities
│   │   ├── ringbuffer/                   Circular buffer
│   │   ├── bpool/                        Buffer pooling
│   │   ├── cachevalue/                   Value caching
│   │   ├── color/                        Console colors
│   │   ├── mcontext/                     Context utilities
│   │   ├── once/                         One-time init
│   │   ├── mountinfo/                    Filesystem mounts
│   │   └── ... (additional utilities)
│   │
│   └── ... (additional packages)
│
├── docs/                                  ★ DOCUMENTATION (50+ markdown files)
│   ├── README.md
│   ├── auditlog/                         Audit logging guide
│   ├── batch-jobs/                       Batch job docs
│   ├── bucket/                           Bucket operations
│   │   ├── lifecycle/                    Lifecycle policies
│   │   ├── notifications/                Event config
│   │   ├── quota/                        Quota setup
│   │   ├── replication/                  Replication guide
│   │   ├── retention/                    Retention policies
│   │   └── versioning/                   Version control
│   ├── compression/                      Compression guide
│   ├── config/                           Configuration options
│   ├── iam/                              Authentication
│   │   └── policies/                     Policy examples
│   ├── kms/                              Key management
│   ├── orchestration/                    Deployment guides
│   │   ├── docker-compose/               Docker Compose examples
│   │   └── kubernetes/                   Kubernetes setup
│   ├── security/                         Security practices
│   ├── select/                           S3 Select features
│   ├── sts/                              Token service
│   ├── site-replication/                 Multi-site setup
│   ├── tls/                              SSL/TLS configuration
│   └── ... (more docs)
│
├── buildscripts/                         ★ BUILD & TEST UTILITIES
│   ├── checkdeps.sh                      Dependency check
│   ├── cross-compile.sh                  Multi-arch build
│   ├── race.sh                           Race detector
│   ├── verify-build.sh                   Build validation
│   ├── verify-healing*.sh                Healing verification
│   ├── upgrade-tests/                    Upgrade testing
│   └── cicd-corpus/                      CI/CD test data
│
├── helm/                                  ★ KUBERNETES DEPLOYMENT
│   ├── minio/                            Helm chart
│   │   ├── Chart.yaml                    Chart metadata
│   │   ├── values.yaml                   Default values
│   │   └── templates/                    K8s templates
│   └── helm-releases/                    Released versions
│
├── dockerscripts/                        Docker utility scripts
│
├── .github/                              GitHub configuration
│   ├── workflows/                        CI/CD pipelines
│   │   ├── mint/                         S3 API tests
│   │   └── multipart/                    Multipart tests
│   └── ISSUE_TEMPLATE/                   Issue templates
│
└── index.yaml                            Helm chart index
```

## Key Statistics

| Metric | Count |
|--------|-------|
| Total Go Files | ~876 |
| cmd/ Go Files | 453 |
| internal/ Go Files | 423 |
| Internal Packages | 34 |
| Lines of Code | ~305,000+ |
| Documentation Files | 50+ |
| Dockerfile Variants | 6 |
| External Dependencies | 60+ |

---

## How to Navigate by Feature

### Looking for Object Operations?
```
cmd/object-handlers.go          - Main object handler
cmd/object-multipart.go         - Multipart uploads
internal/bucket/object/         - Storage engine
internal/bucket/versioning/     - Version management
internal/bucket/encryption/     - Encryption
```

### Looking for Bucket Management?
```
cmd/bucket-handlers.go          - Main bucket operations
cmd/bucket-lifecycle*.go        - Lifecycle policies
cmd/bucket-replication*.go      - Replication
cmd/bucket-notification*.go     - Event notifications
internal/bucket/                - Bucket data structures
```

### Looking for Authentication?
```
cmd/auth-handler.go             - Request signing
cmd/acl-handlers.go             - ACL enforcement
internal/auth/                  - Auth utilities
internal/jwt/                   - JWT handling
internal/crypto/                - Encryption
```

### Looking for Configuration?
```
cmd/admin-handlers*.go          - Config endpoints
internal/config/                - Config system
docs/config/                    - Config documentation
```

### Looking for Replication?
```
cmd/bucket-replication*.go      - Replication setup
internal/bucket/replication/    - Replication engine
cmd/admin-handlers-site-replication.go - Site replication
```

### Looking for Network Communication?
```
internal/grid/                  - Inter-node RPC
internal/rest/                  - Remote REST calls
internal/dsync/                 - Distributed locking
internal/http/                  - HTTP utilities
```

### Looking for Storage Details?
```
internal/bucket/object/         - Object storage
internal/disk/                  - Disk I/O
internal/store/                 - Queue storage
docs/erasure/                   - Erasure coding info
```

### Looking for Events?
```
cmd/bucket-notification*.go     - Notification setup
internal/event/                 - Event system
internal/event/target/          - Event targets
```

### Looking for Admin Features?
```
cmd/admin-handlers.go           - All admin endpoints
cmd/admin-heal-ops.go           - Healing operations
cmd/batch-handlers.go           - Batch jobs
docs/                           - Feature documentation
```

### Looking for Security?
```
cmd/auth-handler.go             - Authentication
cmd/acl-handlers.go             - Authorization
internal/auth/                  - Secret handling
internal/jwt/                   - JWT tokens
internal/crypto/                - Encryption
internal/kms/                   - Key management
docs/iam/policies               - Policy examples
```

### Looking for Deployment?
```
helm/                           - Kubernetes
Dockerfile*                     - Container images
buildscripts/                   - Build tools
docs/orchestration/             - Deployment guides
```

---

## Common Code Patterns

### Adding a New Bucket Operation
1. Add handler in `cmd/bucket-handlers.go`
2. Add route in `cmd/api-router.go`
3. Add implementation in bucket handler
4. Write tests in `cmd/*_test.go`

### Adding a New Object Property
1. Update `internal/bucket/object/` structures
2. Add handler in `cmd/object-handlers.go`
3. Update API response in `cmd/api-response.go`
4. Add error handling if needed in `cmd/api-errors.go`

### Adding a New Configuration Option
1. Define in `internal/config/*/`
2. Add admin handler in `cmd/admin-handlers-config-kv.go`
3. Add documentation in `docs/config/`

### Adding a New Event Target
1. Create implementation in `internal/event/target/`
2. Add registry entry in `internal/event/`
3. Add configuration in `cmd/bucket-notification*.go`

### Adding a New Authentication Method
1. Implement in `internal/auth/`
2. Add handler in `cmd/auth-handler.go`
3. Add IDP config in `cmd/admin-handlers-idp-*.go`

---

## Testing Locations

| Test Type | Location |
|-----------|----------|
| Unit Tests | `*_test.go` files throughout |
| API Compliance | `.github/workflows/mint/` |
| Multipart | `.github/workflows/multipart/` |
| Build Verification | `buildscripts/verify-build.sh` |
| Race Conditions | `buildscripts/race.sh` |
| Healing | `buildscripts/verify-healing*.sh` |
| Upgrade Path | `buildscripts/upgrade-tests/` |
| Integration | `.github/workflows/` combined |

---

## Development Quick Start

### System Requirements
- Go 1.24.0 or later
- bash/sh for build scripts

### Build from Source
```bash
# Install dependencies
go mod download

# Build binary
go build -o minio .

# Run local test server
./minio server /tmp/miniodata
```

### Run Tests
```bash
# Run all tests
go test ./...

# Run specific package tests
go test ./cmd/...
go test ./internal/bucket/...

# Run with race detector
go test -race ./...

# Or use build script
bash buildscripts/race.sh
```

### Build Docker Image
```bash
docker build -t localminio:latest .
```

### Deploy via Helm
```bash
helm install minio helm/minio -n minio-system
```

---

## Important Concepts

### Erasure Coding
MinIO uses erasure coding to store objects across multiple drives safely.
- **Location**: `internal/bucket/object/`
- **Docs**: `docs/erasure/`
- **Typical Setup**: 8 data + 4 parity shards

### Distributed Locking
Ensures atomicity in multi-node deployments.
- **Location**: `internal/dsync/`
- **Used For**: Multipart uploads, bucket ops, deletions

### Replication
Keeps multiple MinIO clusters in sync.
- **Config**: `cmd/bucket-replication*.go`
- **Engine**: `internal/bucket/replication/`

### Versioning
Maintains object history.
- **Location**: `internal/bucket/versioning/`
- **Per-Bucket**: Configured via `cmd/bucket-handlers.go`

### Lifecycle
Automatically expires or transitions objects.
- **Config**: `cmd/bucket-lifecycle*.go`
- **Engine**: `internal/bucket/lifecycle/`

### Encryption
Objects encrypted at rest by default.
- **Location**: `internal/bucket/encryption/`
- **Key Management**: `internal/kms/`

