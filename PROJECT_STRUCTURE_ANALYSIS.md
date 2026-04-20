# MinIO Project - Complete Reverse Engineering & Architecture Guide

## Table of Contents
1. [Project Overview](#project-overview)
2. [Root-Level File Structure](#root-level-file-structure)
3. [Source Code Organization](#source-code-organization)
4. [Internal Packages (34 Modules)](#internal-packages)
5. [Command Package Structure](#command-package-structure)
6. [Documentation Structure](#documentation-structure)
7. [Build & Deployment Infrastructure](#build--deployment-infrastructure)
8. [Testing & Quality Assurance](#testing--quality-assurance)
9. [Third-Party Dependencies](#third-party-dependencies)
10. [Architecture & Data Flow](#architecture--data-flow)

---

## Project Overview

**Project Name:** MinIO  
**Type:** S3-Compatible Object Storage Solution  
**Language:** Go (1.24.0+)  
**License:** GNU AGPL v3.0  
**Repository:** github.com/minio/minio  

### What is MinIO?

MinIO is a high-performance, distributed object storage system that is:
- **S3-Compatible** - Works with S3-compatible tools and SDKs  
- **Open Source** - Released under AGPL v3.0  
- **AI/ML Optimized** - Built for data-intensive workloads  
- **High Performance** - Designed for speed and scalability  

### Codebase Statistics
- **Total Lines of Code:** ~305,000+ lines
- **Go Files:** ~876+ files
  - cmd/ package: 453 files
  - internal/ package: 423 files
- **Primary Packages:** 34+ internal modules
- **Main Dependencies:** 60+ external packages

---

## Root-Level File Structure

### Configuration & Build Files

```
├── go.mod                     # Go module definition & dependencies
├── go.sum                     # Integrity hashes for dependencies
├── main.go                    # Entry point to start MinIO server
├── Makefile                   # Build recipes
└── docker-buildx.sh           # Docker buildx cross-compilation script
```

### Documentation Files

```
├── README.md                  # Main project documentation
├── CONTRIBUTING.md            # Contribution guidelines
├── LICENSE                    # AGPL v3.0 license
├── SECURITY.md               # Security policies & reporting
├── COMPLIANCE.md             # Compliance information
├── NOTICE                    # Legal notices
├── VULNERABILITY_REPORT.md   # Vulnerability reporting
├── PULL_REQUESTS_ETIQUETTE.md # PR guidelines
├── CODE_OF_CONDUCT.md        # Community code of conduct
└── CREDITS                   # Project credits
```

### Configuration Files

```
├── _config.yml               # Jekyll/documentation config
├── CNAME                     # DNS CNAME for documentation
├── index.yaml                # Helm chart index
└── helm-reindex.sh           # Helm chart reindexing script
```

### Container & Deployment

```
├── Dockerfile                # Standard Docker image
├── Dockerfile.cicd           # CI/CD optimized image
├── Dockerfile.hotfix         # Hotfix deployment image
├── Dockerfile.release        # Release build image
├── Dockerfile.release.old_cpu # Legacy CPU support image
├── Dockerfile.scratch        # Minimal scratch image
└── docker-buildx.sh          # Docker buildx wrapper script
```

### Main Entry Point

```go
// main.go
package main

import (
    _ "github.com/minio/minio/internal/init"  // Init package MUST be first
    minio "github.com/minio/minio/cmd"
)

func main() {
    minio.Main(os.Args)  // Delegates to cmd package
}
```

---

## Source Code Organization

### Root Directory Statistics

| Directory | Type | Purpose |
|-----------|------|---------|
| `cmd/` | Package | Main application logic (HTTP handlers, routers, business logic) |
| `internal/` | Package | Internal utility/core libraries (not exported) |
| `docs/` | Documentation | Markdown guides and configuration examples |
| `buildscripts/` | Build Tools | Custom build and test scripts |
| `helm/` | Config | Kubernetes Helm charts for deployment |
| `dockerscripts/` | Scripts | Docker-related utility scripts |
| `.github/` | CI/CD | GitHub Actions workflows and issue templates |

### Codebase Breakdown

```
Total ~305,000 Lines of Go Code
│
├─ cmd/                    (~150,000 lines)
│   └─ HTTP handlers, API routing, business logic
│
└─ internal/               (~155,000 lines)
    └─ Core libraries & utilities
```

---

## Internal Packages (34 Modules)

The `internal/` directory contains 34 specialized packages, each handling specific functionality:

### Core Infrastructure

| Package | Purpose | Key Components |
|---------|---------|-----------------|
| `init/` | Initialization | Bootstrap and startup routines |
| `config/` | Configuration | Config file parsing, management, and defaults |
| `logger/` | Logging | Structured logging with multiple targets |
| `color/` | UI/Output | Console color formatting |

### Storage & Data Management

| Package | Purpose | Key Components |
|---------|---------|-----------------|
| `bucket/` | Bucket Operations | Bucket management, versioning, replication, encryption, lifecycle policies |
| `disk/` | Disk I/O | Direct disk access, filesystem operations |
| `store/` | Object Store | Queue-based object storage, data persistence |
| `etag/` | ETag Management | Content hashing and verification |
| `mountinfo/` | Mount Points | Filesystem mount detection and management |

### Distributed Systems

| Package | Purpose | Key Components |
|---------|---------|-----------------|
| `dsync/` | Distributed Sync | Distributed locking mechanism |
| `lock/` | Locking | Multi-level lock management |
| `lsync/` | Local Sync | Local synchronization primitives |
| `grid/` | Networking | Grid-based RPC communication |
| `rest/` | REST Client | REST API client for distributed ops |

### Authentication & Security

| Package | Purpose | Key Components |
|---------|---------|-----------------|
| `auth/` | Authentication | Secret key handling, signature verification |
| `jwt/` | JWT Tokens | JWT creation and validation |
| `crypto/` | Encryption | Object encryption/decryption |
| `kms/` | Key Management | KMS integration for key management |

### HTTP & Networking

| Package | Purpose | Key Components |
|---------|---------|-----------------|
| `http/` | HTTP Utilities | HTTP client/server helpers |
| `net/` | Network Utilities | Network operations and helpers |
| `handlers/` | HTTP Handlers | Base HTTP handlers and middleware |
| `deadlineconn/` | Connection Handling | Connection timeout management |

### Data Processing & Formats

| Package | Purpose | Key Components |
|---------|---------|-----------------|
| `s3select/` | S3 Select | SQL queries on objects (CSV, JSON, Parquet, etc.) |
| `hash/` | Hashing | Various hashing algorithms (SHA256, etc.) |
| `arn/` | ARN Parsing | Amazon Resource Name parsing |
| `amztime/` | Time Utilities | AWS time format handling |

### Utilities & Helpers

| Package | Purpose | Key Components |
|---------|---------|-----------------|
| `ioutil/` | I/O Utilities | File and stream operations |
| `ringbuffer/` | Ring Buffer | Circular buffer data structure |
| `bpool/` | Buffer Pool | Memory buffer pooling |
| `once/` | Once Primitives | One-time initialization |
| `cachevalue/` | Caching | Value caching with TTL |
| `mcontext/` | Context | Custom context utilities |
| `pubsub/` | Pub/Sub | Event publishing/subscribing |
| `event/` | Events | Event system with targets |

### Specialized Features

| Package | Purpose | Key Components |
|---------|---------|-----------------|
| `api-errors/` | Error Handling | S3-compatible error responses |
| `api-resources/` | API Resources | API resource definitions |

---

## Command Package Structure (cmd/)

The `cmd/` package (~800KB, 150K+ lines) contains the main server logic. It's organized into specialized handlers:

### Core Server Components

#### Server Initialization & Management
```
server.go              - Main server structure
server-main.go         - Server startup logic
server-startup-notify.go - Startup completion notification
```

#### HTTP Routing & Dispatching
```
api-router.go          - Main API router setup
admin-router.go        - Admin API router
api-resources.go       - S3 resource definitions
```

### API Handlers (Categorized)

#### Standard S3 Operations
```
object-handlers.go     - Get, Put, Delete objects
bucket-handlers.go     - Create, Delete, List buckets
api-head-object.go     - HEAD object operations
api-get-object*.go     - GET variations
api-put-object*.go     - PUT variations
api-delete-object*.go  - DELETE variations
```

#### Object Operations
```
object-api*.go         - Internal object API interface
object-multipart.go    - Multipart upload handling
object-acl.go          - Object ACL (Access Control List)
object-tags.go         - Object tagging
object-retention.go    - Object retention policies
object-legal-hold.go   - Legal hold implementation
```

#### Bucket Management
```
bucket-notification*.go - Notification configuration
bucket-policy.go        - Bucket policy (IAM policies)
bucket-acl.go          - Bucket ACL management
bucket-lifecycle*.go   - Lifecycle policy management
bucket-compression.go   - Compression configuration
bucket-encryption.go    - Encryption at rest
bucket-replication*.go - Replication configuration
bucket-versioning.go   - Versioning management
bucket-tagging.go      - Bucket tagging
bucket-quota.go        - Quota management
bucket-lock.go         - Object lock (WORM)
bucket-cors.go         - CORS configuration
bucket-metrics.go      - Metrics configuration
```

#### Administrative Operations
```
admin-handlers*.go     - Admin API endpoints
admin-users*.go        - User management
admin-policies*.go     - Policy management
admin-heal*.go         - Healing operations
admin-config*.go       - Configuration management (KV store)
admin-idp-*.go         - Identity provider config (LDAP, OpenID)
batch-*.go             - Batch job processing
```

#### Authentication & Authorization
```
auth-handler.go        - Request authentication
acl-handlers.go        - ACL processing
policy-enforcement.go  - Policy verification
```

### API Response & Error Handling
```
api-response.go        - Response formatting
api-errors.go          - Error definitions & messages
api-headers.go         - HTTP header processing
api-datatypes.go       - Data type definitions
```

### Specialized Features

#### Batch Operations
```
batch-handlers.go      - Batch job API
batch-expire.go        - Batch expiration
batch-job-common-types.go - Common batch types
```

#### Healing & Maintenance
```
background-heal-ops.go - Background healing
admin-heal-ops.go      - Admin healing commands
background-newdisks-heal-ops.go - New disk healing
```

#### Configuration & Metadata
```
config-*.go            - Configuration management
metadata-*.go          - Metadata handling
```

### Utils & Helpers
```
api-utils.go          - API utility functions
admin-handler-utils.go - Admin utility functions
auth-utils.go         - Auth utility functions
```

### Testing
```
*_test.go             - Unit tests (scattered throughout)
*_gen*.go             - Generated code (msgp serialization)
testdata/             - Test fixtures
```

---

## Documentation Structure (docs/)

The `docs/` directory contains deployment guides, configuration examples, and feature documentation:

### Major Categories

#### Storage Features
```
docs/
├── bucket/                 - Bucket operations & management
│   ├── lifecycle/          - Lifecycle policies
│   ├── notifications/      - Event notifications
│   ├── quota/              - Quota management
│   ├── replication/        - Replication setup
│   ├── retention/          - Retention policies
│   └── versioning/         - Version control
├── compression/            - Compression configuration
├── erasure/                - Erasure coding details
├── select/                 - S3 Select features
└── site-replication/       - Cross-site replication
```

#### Security & Access Control
```
├── iam/                    - Identity & Access Management
│   └── policies/           - Policy definitions
├── security/               - Security best practices
├── tls/                    - TLS/SSL configuration
├── sts/                    - Security Token Service
│   └── client_grants/      - Client grant configuration
└── kms/                    - Key Management Service
```

#### Operations & Deployment
```
├── orchestration/          - Container orchestration
│   ├── docker-compose/     - Docker Compose examples
│   └── kubernetes/         - Kubernetes deployment
├── docker/                 - Docker image information
├── distributed/            - Distributed setup guide
├── federation/             - Federation setup
│   └── lookup/             - Lookup service config
├── multi-tenancy/          - Multi-tenant setup
├── multi-user/             - Multi-user configuration
└── chroot/                 - Chroot jail setup
```

#### System & Monitoring
```
├── auditlog/               - Audit logging
├── debugging/              - Debugging guide
├── logging/                - Logging configuration
├── metrics/                - Metrics collection
├── resiliency/             - High availability
├── lambda/                 - Lambda/event handlers
├── ftp/                    - FTP gateway
└── throttle/               - Rate limiting
```

#### Advanced Topics
```
├── bigdata/                - Big data integration
├── config/                 - Configuration details
├── extensions/             - Extensions & plugins
├── integrations/           - Third-party integrations
├── tuning/                 - Performance tuning
└── screenshots/            - UI screenshots
```

---

## Build & Deployment Infrastructure

### Build Scripts (buildscripts/)

```
buildscripts/
├── checkdeps.sh                        - Dependency verification
├── cross-compile.sh                    - Cross-platform compilation
├── disable-root.sh                     - Non-root deployment
├── gen-ldflags.go                      - Build flag generation
├── heal-inconsistent-versions.sh       - Healing script
├── heal-manual.go                      - Manual healing utility
├── minio-iam-ldap-upgrade-import-test.sh - LDAP upgrade testing
├── minio-upgrade.sh                    - Upgrade procedure
├── multipart-quorum-test.sh            - Multipart testing
├── race.sh                             - Race condition detector
├── resolve-right-versions.sh           - Version resolution
├── rewrite-old-new.sh                  - Version migration
├── test-timeout.sh                     - Timeout testing
├── verify-build.sh                     - Build verification
├── verify-healing*.sh                  - Healing verification (multiple)
├── cicd-corpus/                        - CI/CD test corpus
└── upgrade-tests/                      - Upgrade test suite
```

### Helm Charts (helm/)

```
helm/
├── minio/                              - Helm chart for MinIO
│   ├── Chart.yaml                      - Chart metadata
│   ├── values.yaml                     - Default values
│   ├── templates/                      - K8s templates
│   ├── README.md                       - Chart documentation
│   └── ...                             - K8s resource templates
└── helm-releases/                      - Released chart versions
```

### Docker Images

```
Dockerfile                 - Standard multi-stage build
Dockerfile.cicd            - CI/CD pipeline image
Dockerfile.hotfix          - Hotfix deployment
Dockerfile.release         - Release build
Dockerfile.release.old_cpu - Legacy CPU support
Dockerfile.scratch         - Minimal scratch image
docker-buildx.sh          - Build cross-platform images
```

### CI/CD Infrastructure (.github/)

```
.github/
├── workflows/              - GitHub Actions
│   ├── mint/              - Mint test suite
│   ├── multipart/         - Multipart tests
│   └── ...                - Other CI workflows
├── ISSUE_TEMPLATE/        - Issue templates
└── ... (GH configs)
```

### Makefile

```makefile
# Contains targets for:
- build              # Compile binary
- test               # Run tests
- race               # Check for race conditions
- clean              # Clean build artifacts
- install            # Install binary
- lint               # Code linting
```

---

## Testing & Quality Assurance

### Test Coverage

#### Unit Tests
- Located throughout source with `*_test.go` naming
- Organized by functionality
- Located in both `cmd/` and `internal/` packages

#### Integration Test Suite
- **buildscripts/upgrade-tests/** - Upgrade path testing
- **buildscripts/cicd-corpus/** - CI/CD test data

#### Test Infrastructure
- **docker-buildx.sh** - Build test environments
- **buildscripts/test-timeout.sh** - Timeout handling
- **buildscripts/race.sh** - Race condition detection

#### Mint Test Suite
- `.github/workflows/mint/` - MinIO Integration Tests
- Comprehensive S3 API compatibility testing

### Code Generation

Several files are auto-generated:
```
*_gen.go              - Generated code
apierrorcode_string.go - Stringer generated file
authtype_string.go    - Stringer generated file
```

Generated using tools like:
- `msgp` - MessagePack serialization
- `stringer` - String representation generation

---

## Third-Party Dependencies

### Major Dependencies (from go.mod)

### Cloud Storage Backends
```go
cloud.google.com/go/storage              - Google Cloud Storage
github.com/Azure/azure-sdk-for-go        - Azure Blob Storage
```

### Authentication & Security
```go
github.com/coreos/go-oidc/v3            - OpenID Connect
aead.dev/mtls                           - mTLS support
```

### Message Queues & Events
```go
github.com/IBM/sarama                   - Kafka support
github.com/eclipse/paho.mqtt.golang     - MQTT support
```

### Data Processing
```go
github.com/cespare/xxhash/v2            - Fast hashing
github.com/buger/jsonparser             - JSON parsing
```

### Utilities
```go
github.com/dustin/go-humanize           - Human-friendly sizes
github.com/beevik/ntp                   - NTP time sync
```

### System Integration
```go
github.com/coreos/go-systemd/v22        - systemd integration
github.com/cosnicolaou/pbzip2           - Parallel bzip2
```

---

## Architecture & Data Flow

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Client (S3 API)                       │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│              HTTP Server (net/http)                      │
│              Router (cmd/api-router.go)                 │
└──────────────────────┬──────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
    ┌────────┐    ┌────────┐    ┌────────┐
    │ Object │    │ Bucket │    │ Admin  │
    │Handler │    │Handler │    │Handler │
    └────────┘    └────────┘    └────────┘
        │              │              │
        └──────────────┼──────────────┘
                       ▼
┌─────────────────────────────────────────────────────────┐
│        Authentication & Authorization Layer             │
│        (cmd/auth-handler.go, cmd/acl-handlers.go)      │
└──────────────────────┬──────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
    ┌─────────┐   ┌─────────┐   ┌──────────┐
    │ Storage │   │ Metadata│   │Replication│
    │ Engine  │   │& Config │   │Management │
    └─────────┘   └─────────┘   └──────────┘
        │              │              │
        └──────────────┼──────────────┘
                       ▼
┌─────────────────────────────────────────────────────────┐
│              Object Storage Layer                        │
│         (internal/bucket, internal/disk)               │
│     - Erasure Coding                                   │
│     - Encryption                                       │
│     - Versioning                                       │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│              Filesystem / Disk I/O                       │
│          (internal/disk, internal/mountinfo)           │
└─────────────────────────────────────────────────────────┘
```

### Request Processing Flow

```
1. Client sends S3 API request (e.g., PUT /bucket/key)
                    ↓
2. HTTP Server receives request
                    ↓
3. Router (api-router.go) matches route
                    ↓
4. Authentication (auth-handler.go) validates signature
                    ↓
5. Authorization (acl-handlers.go) checks permissions
                    ↓
6. Handler processes request
   - Object handlers (object-handlers.go)
   - Bucket handlers (bucket-handlers.go)
   - Admin handlers (admin-handlers.go)
                    ↓
7. Data is stored/retrieved
   - Encryption (internal/crypto)
   - Versioning (internal/bucket/versioning)
   - Replication (internal/bucket/replication)
                    ↓
8. Disk I/O (internal/disk)
                    ↓
9. Response formatted (api-response.go)
                    ↓
10. Response sent to client
```

### Key Components Interaction

#### Configuration Management
```
cmd/config-*.go
       ↓
internal/config/
       ↓
Config values propagated to:
  - Storage engine
  - Auth system
  - Logger
  - Replication
```

#### Distributed Locking
```
internal/dsync/ (Distributed Sync)
       ↓
Ensures atomic operations across:
  - Multipart uploads
  - Bucket operations
  - Object deletions
```

#### Event Handling
```
Object operations → Events → internal/event/target/
       ↓
Targets:
  - Webhooks
  - AMQP
  - Kafka
  - MQTT
  - Redis
```

#### Healing System
```
background-heal-ops.go (continuous)
admin-heal-ops.go (triggered)
       ↓
Maintains data integrity:
  - Validates replicas
  - Fixes corrupted data
  - Rebalances across drives
```

### Storage Architecture

#### Erasure Coding Strategy
```
internal/bucket/object/ (erasure coding implementation)
       ↓
Splits object into M data + N parity shards
       ↓
Can recover from N drive failures
       ↓
Typical: 8+4 (8 data, 4 parity)
```

#### Metadata Storage
- Object metadata stored separately from data
- Versioning tracked via internal/bucket/versioning
- Replication status tracked per object

#### Distributed Architecture
```
internal/grid/      - Inter-node communication
internal/rest/      - Distributed REST calls
internal/dsync/     - Distributed locks
       ↓
Multiple MinIO nodes coordinate:
  - Write consistency
  - Read availability
  - Healing
```

---

## Startup & Initialization Sequence

```
main.go
  ↓
minio.Main(os.Args [cmd/main.go entry]
  ↓
1. internal/init/ - Bootstrap initialization
  ↓
2. config/        - Load configuration
  ↓
3. disk/          - Initialize storage pools
  ↓
4. auth/          - Setup authentication
  ↓
5. logger/        - Initialize logging
  ↓
6. api-router/    - Setup HTTP router
  ↓
7. Start HTTP server on port 9000 (default)
  ↓
8. Begin accepting S3 API requests
```

---

## Key Files to Understand

### Most Important Core Files

| File | Lines | Purpose |
|------|-------|---------|
| `cmd/server-main.go` | ~500+ | Server initialization and startup |
| `cmd/api-router.go` | ~800+ | HTTP request routing |
| `cmd/object-handlers.go` | ~800+ | Object GET/PUT operations |
| `cmd/bucket-handlers.go` | ~500+ | Bucket operations |
| `cmd/auth-handler.go` | ~600+ | Request authentication |
| `internal/bucket/object/` | ~2000+ | Storage engine core |
| `internal/disk/disk.go` | ~500+ | Disk I/O operations |
| `internal/config/config.go` | ~800+ | Configuration management |

### Configuration Files

- `go.mod` - Dependency management
- `Makefile` - Build targets
- `.github/workflows/` - CI/CD pipelines
- `helm/minio/values.yaml` - Kubernetes defaults

---

## Common Operations Code Locations

### Uploading an Object
```
1. Client → PUT /bucket/key
2. cmd/api-router.go routes to object handler
3. cmd/object-handlers.go::objectPutHandler()
4. Validate signature → cmd/auth-handler.go
5. Check permissions → cmd/acl-handlers.go
6. Encrypt if needed → internal/crypto/
7. Store with versioning → internal/bucket/versioning/
8. Apply  replication → internal/bucket/replication/
9. Write to disk → internal/disk/
10. Send response → cmd/api-response.go
```

### Reading an Object
```
1. Client → GET /bucket/key
2. cmd/object-handlers.go::objectGetHandler()
3. Verify authentication & permissions
4. Retrieve from storage → internal/bucket/object/
5. Handle versioning → internal/bucket/versioning/
6. Decrypt if needed → internal/crypto/
7. Stream to client
```

### Listing Buckets/Objects
```
1. Client → GET /
2. cmd/object-handlers.go::objectListHandler()
3. Query metadata storage
4. Format response (XML or JSON)
5. Return paginated results
```

---

## Development Workflow

### To Build MinIO
```bash
go build -o minio .
```

### To Run MinIO
```bash
./minio server /path/to/data
```

### To Run Tests
```bash
make test
# or specific test
go test ./cmd/...
go test ./internal/...
```

### To Check for Race Conditions
```bash
make race
```

### To Build Docker Image
```bash
docker build -t minio:latest .
```

---

## Summary

MinIO is a sophisticated, modular Go application with:

1. **Clear Separation of Concerns**
   - `cmd/` - API handlers and business logic
   - `internal/` - Core functionality and utilities

2. **Comprehensive Feature Set**
   - S3 API compatibility
   - Distributed storage with erasure coding
   - Replication and versioning
   - Advanced security (encryption, IAM, LDAP/OpenID)
   - Event notifications
   - Batch operations

3. **Production-Ready**
   - Extensive testing infrastructure
   - Kubernetes support via Helm
   - Multiple deployment options (Docker, binary, clustered)
   - Enterprise features (Site replication, federation)

4. **Scalable Architecture**
   - Distributed locking via `dsync`
   - Inter-node communication via `grid`
   - Healing and consistency mechanisms
   - Support for multi-tenant deployments

The project is well-organized with clear module boundaries, making it easy to understand specific features by navigating to their corresponding packages.

