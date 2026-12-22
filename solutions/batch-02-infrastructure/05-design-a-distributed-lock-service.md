# System Design: Distributed Lock Service

## 1. Problem Understanding

### Problem Statement
Design a distributed lock service that provides mutual exclusion across a fleet of machines. The service must allow clients to acquire, renew, and release locks on arbitrary resources (identified by string keys) with configurable TTLs, while preventing split-brain scenarios and providing fencing tokens for correctness-critical use cases.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **What is the lock used for?** | Both efficiency (preventing duplicate work) and correctness (preventing data corruption). The service must support both modes. |
| **What is the expected scale?** | 10,000–100,000 lock requests/second peak; 1,000–10,000 concurrent lock holders; global deployment. |
| **What consistency is required?** | Linearizable for lock acquisition/release; fencing tokens for correctness mode. |
| **What happens on network partition?** | Majority quorum required for lock operations; minority partition cannot acquire locks. |
| **Do locks need to be reentrant?** | Optional per-lock; default non-reentrant for simplicity. |
| **What is the maximum lock duration?** | Configurable TTL (default 30s, max 24h); long-running jobs renew via heartbeat. |
| **Is lock metadata needed?** | Yes: owner ID, acquisition time, TTL, version/fencing token, custom metadata (JSON). |

### Scope & Assumptions
**In Scope:**
- Lock acquire/release/renew/force-release operations
- TTL-based leases with automatic expiration
- Fencing tokens for correctness-critical locks
- Lock metadata storage and querying
- High availability via multi-AZ deployment
- Client SDKs with automatic renewal

**Out of Scope:**
- Distributed transactions / saga orchestration
- Lock queues / fair queuing (FIFO not guaranteed)
- Cross-region lock synchronization (single-region per lock namespace)
- Application-level deadlock detection

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Application Services** | Microservices needing mutual exclusion (e.g., seat reservation, leader election, cache warm-up) |
| **Batch/Job Workers** | Long-running jobs needing exclusive access to resources |
| **Infrastructure Operators** | Force-release stuck locks, monitor lock contention |
| **Client SDK** | Embedded library handling acquisition, renewal, fencing token management |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Acquire lock on a key with TTL; return success/failure + fencing token | P0 |
| FR2 | Release lock only if caller is current holder (compare-and-delete) | P0 |
| FR3 | Renew/extend lock TTL before expiration (heartbeat) | P0 |
| FR4 | Force-release lock (admin operation with audit) | P1 |
| FR5 | Get lock status (holder, TTL remaining, version, metadata) | P1 |
| FR6 | List locks by prefix / owner / status | P2 |
| FR7 | Attach arbitrary JSON metadata to lock (max 4 KB) | P2 |
| FR8 | Support both "efficiency" mode (Redis) and "correctness" mode (etcd) | P0 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Latency (p99)** | < 10 ms for acquire/release/renew (same region) |
| NFR2 | **Availability** | 99.99% (multi-AZ, tolerate 1 AZ failure) |
| NFR3 | **Consistency** | Linearizable for lock state; fencing tokens monotonic |
| NFR4 | **Durability** | Lock state survives single-node failure; etcd mode: majority quorum |
| NFR5 | **Scalability** | 100K req/s peak; horizontal scaling via partitioning |
| NFR6 | **TTL Precision** | Expiration within ±100 ms of configured TTL |
| NFR7 | **Fencing Token Monotonicity** | Strictly increasing per lock key across all acquisitions |

### Out of Scope
- Cross-region lock coordination (use separate lock namespaces per region)
- Lock queues with FIFO ordering
- Application-level deadlock detection
- Integration with specific message queues (Kafka, SQS) — generic event emission only

---

## 3. Capacity Estimation

### Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Peak Lock Requests/sec** | 50,000 | 10K services × 5 req/s avg; burst to 50K |
| **Concurrent Lock Holders** | 10,000 | 100 services × 100 concurrent locks each |
| **Lock Acquire Rate** | 5,000/sec | 10% of requests are new acquisitions |
| **Lock Renewal Rate** | 45,000/sec | 90% are renewals (heartbeat every TTL/3) |
| **Force-Release Rate** | < 10/sec | Admin operations, rare |

### Read / Write Ratio
- **Writes (acquire, release, renew, force-release)**: ~95% (renewals dominate)
- **Reads (get status, list)**: ~5%

### Storage Estimation
| Entity | Count | Size/Record | Total |
|--------|-------|-------------|-------|
| **Active Locks** | 10,000 | ~500 bytes (key, holder, TTL, version, metadata) | ~5 MB |
| **Lock History (7 days)** | 50M | ~300 bytes | ~15 GB |
| **Fencing Token Counter** | 10,000 keys | 8 bytes | ~80 KB |

**Total Storage**: ~20 GB (including indexes, replication)

### Bandwidth Estimation
- **Ingress**: 50K req/s × 200 bytes = **10 MB/s**
- **Egress**: 50K resp/s × 300 bytes = **15 MB/s**
- **Inter-node (etcd replication)**: 5K writes/s × 1 KB = **5 MB/s**

### Key Observations
1. **Renewals dominate traffic** (90%) — optimize heartbeat path (async, batched)
2. **Lock state is tiny** — fits entirely in memory; persistence for durability only
3. **Fencing token counter** is per-key, not global — no contention hotspot
4. **TTL expiration** requires efficient timer wheel / sorted set scanning

---

## 4. API Design

### API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/v1/locks/acquire` | Acquire a lock |
| `POST` | `/v1/locks/release` | Release a lock |
| `POST` | `/v1/locks/renew` | Renew/extend lock TTL |
| `POST` | `/v1/locks/force-release` | Force-release (admin) |
| `GET` | `/v1/locks/{key}` | Get lock status |
| `GET` | `/v1/locks` | List locks (with filters) |
| `GET` | `/v1/locks/{key}/history` | Get lock acquisition history |

### Request / Response Payloads

#### Acquire Lock
```http
POST /v1/locks/acquire
Content-Type: application/json
Idempotency-Key: <uuid>  # Optional, for retry safety

{
  "key": "seat:flight-123:seat-4A",
  "owner_id": "booking-service-7",
  "ttl_seconds": 30,
  "mode": "correctness",  // "efficiency" | "correctness"
  "metadata": { "user_id": "user-456", "booking_id": "booking-789" },
  "reentrant": false
}
```

**Response (200 OK):**
```json
{
  "acquired": true,
  "lock": {
    "key": "seat:flight-123:seat-4A",
    "owner_id": "booking-service-7",
    "acquired_at": "2026-01-15T10:30:00.123Z",
    "expires_at": "2026-01-15T10:30:30.123Z",
    "ttl_seconds": 30,
    "version": 42,
    "fencing_token": "eyJrZXkiOiJzZWF0OmZsaWdodC0xMjM6c2VhdC00QSIsInZlcnNpb24iOjQyLCJlcG9jaCI6MTcwNTMxMjYwMDEyM30=",
    "mode": "correctness",
    "metadata": { "user_id": "user-456", "booking_id": "booking-789" }
  }
}
```

**Response (409 Conflict):**
```json
{
  "acquired": false,
  "error": "LOCK_HELD",
  "current_holder": "booking-service-3",
  "expires_at": "2026-01-15T10:30:25.000Z",
  "retry_after_ms": 5000
}
```

#### Release Lock
```http
POST /v1/locks/release
Content-Type: application/json

{
  "key": "seat:flight-123:seat-4A",
  "owner_id": "booking-service-7",
  "fencing_token": "eyJrZXkiOiJzZWF0OmZsaWdodC0xMjM6c2VhdC00QSIsInZlcnNpb24iOjQyLCJlcG9jaCI6MTcwNTMxMjYwMDEyM30="
}
```

**Response (200 OK):**
```json
{ "released": true, "version": 42 }
```

**Response (409 Conflict):**
```json
{ "released": false, "error": "NOT_HOLDER", "current_holder": "booking-service-3", "current_version": 43 }
```

#### Renew Lock
```http
POST /v1/locks/renew
Content-Type: application/json

{
  "key": "seat:flight-123:seat-4A",
  "owner_id": "booking-service-7",
  "fencing_token": "eyJrZXkiOiJzZWF0OmZsaWdodC0xMjM6c2VhdC00QSIsInZlcnNpb24iOjQyLCJlcG9jaCI6MTcwNTMxMjYwMDEyM30=",
  "ttl_seconds": 30
}
```

#### Get Lock Status
```http
GET /v1/locks/seat:flight-123:seat-4A
```

**Response (200 OK):**
```json
{
  "key": "seat:flight-123:seat-4A",
  "owner_id": "booking-service-7",
  "acquired_at": "2026-01-15T10:30:00.123Z",
  "expires_at": "2026-01-15T10:30:30.123Z",
  "ttl_remaining_ms": 15234,
  "version": 42,
  "fencing_token": "eyJrZXkiOiJzZWF0OmZsaWdodC0xMjM6c2VhdC00QSIsInZlcnNpb24iOjQyLCJlcG9jaCI6MTcwNTMxMjYwMDEyM30=",
  "mode": "correctness",
  "metadata": { "user_id": "user-456" }
}
```

#### Force Release (Admin)
```http
POST /v1/locks/force-release
Content-Type: application/json
Authorization: Bearer <admin-token>

{
  "key": "seat:flight-123:seat-4A",
  "reason": "holder-crashed-no-heartbeat-5min"
}
```

### Authentication / Authorization
- **Service-to-service**: mTLS + SPIFFE identities; each service has a unique `owner_id`
- **Admin operations**: Separate IAM role (`lock-admin`) with audit logging
- **Rate limiting**: Per-`owner_id` token bucket (1000 req/s default)

### Idempotency
- **Acquire**: Idempotency key supported; duplicate acquire with same key + owner + idempotency key returns existing lock
- **Release/Renew**: Naturally idempotent (compare-and-delete / compare-and-set on version)
- **Force-release**: Idempotent by key

### Error Handling
| Code | Error | Retryable | Description |
|------|-------|-----------|-------------|
| 409 | `LOCK_HELD` | Yes (backoff) | Lock held by another owner |
| 409 | `NOT_HOLDER` | No | Caller is not current holder |
| 409 | `VERSION_MISMATCH` | Yes (re-read) | Fencing token stale |
| 404 | `LOCK_NOT_FOUND` | No | Lock doesn't exist |
| 400 | `INVALID_TTL` | No | TTL out of range (1s–24h) |
| 429 | `RATE_LIMITED` | Yes (backoff) | Per-owner rate limit exceeded |
| 503 | `QUORUM_LOST` | Yes (backoff) | etcd cluster unavailable |
| 500 | `INTERNAL_ERROR` | Yes (backoff) | Unexpected failure |

---

## 5. Data Model & Database Design

### Core Entities

#### Lock (Active)
| Field | Type | Description |
|-------|------|-------------|
| `key` | string (PK) | Lock resource identifier (e.g., `seat:flight-123:seat-4A`) |
| `owner_id` | string | Unique holder identity (service instance ID) |
| `acquired_at` | timestamp | Acquisition time (RFC3339) |
| `expires_at` | timestamp | Expiration time (TTL from acquisition) |
| `version` | uint64 | Monotonically increasing fencing token version |
| `mode` | enum | `efficiency` \| `correctness` |
| `metadata` | JSON (≤4 KB) | Arbitrary application metadata |
| `reentrant` | boolean | Whether same owner can re-acquire |

#### Lock History (Append-only)
| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID (PK) | Unique event ID |
| `key` | string | Lock key |
| `owner_id` | string | Holder at time of event |
| `event_type` | enum | `acquired` \| `released` \| `renewed` \| `force_released` \| `expired` |
| `version` | uint64 | Fencing token version |
| `timestamp` | timestamp | Event time |
| `metadata` | JSON | Snapshot of lock metadata |

### Database Selection

| Mode | Store | Justification |
|------|-------|---------------|
| **Efficiency** | **Redis Cluster** (ElastiCache) | Sub-ms latency, built-in TTL expiration, `SET NX` atomicity, horizontal scaling via hash slots. Acceptable for "wasted work" scenarios. |
| **Correctness** | **etcd** (Raft-backed) | Linearizable reads/writes, majority quorum, lease primitives, watch notifications, fencing token via revision. Required for "data corruption" scenarios. |
| **History/Audit** | **DynamoDB** (or PostgreSQL) | Time-series append pattern, TTL for auto-expiry, scalable reads for history queries. |

**Rationale for Dual-Store Architecture:**
- **Redis** excels at high-throughput, low-latency lease management with automatic TTL cleanup. The trade-off: no consensus, single-threaded per shard, potential split-brain on failover.
- **etcd** provides consensus (Raft), linearizability, and revision-based fencing tokens. The trade-off: higher latency (~5-10ms), lower throughput (~10K writes/s), operational complexity.
- **Application chooses per-lock** via `mode` parameter. Most locks are efficiency; correctness mode for payments, inventory, leader election.

### Schema Design

#### Redis (Efficiency Mode)
```
Key: lock:{key}
Value: JSON {
  "owner_id": "...",
  "acquired_at": "...",
  "expires_at": "...",
  "version": 42,
  "mode": "efficiency",
  "metadata": {...}
}
TTL: {ttl_seconds}  // Redis native expiration

// Fencing token counter (separate key)
Key: lock:fencing:{key}
Value: uint64 (INCR on each acquire)
```

#### etcd (Correctness Mode)
```
/locks/{key} → JSON (same structure as Redis)
// etcd lease ID attached for TTL management
// Revision = fencing token (monotonic per key)
```

#### DynamoDB (History)
```
PK: key (string)
SK: timestamp#event_id (string)  // Sort by time
GSI1: owner_id (PK) + timestamp (SK)  // Query by owner
TTL: timestamp + 7 days
```

### Indexing Strategy
| Store | Index | Purpose |
|-------|-------|---------|
| Redis | Native key lookup | O(1) lock access |
| Redis | `SCAN` pattern `lock:*` | Admin listing (slow, rare) |
| etcd | Prefix range `/locks/` | List all locks |
| etcd | Revision watch | Notification on change |
| DynamoDB | PK=key, SK=time | Lock history timeline |
| DynamoDB | GSI1: owner_id + time | Per-owner lock history |

### Partitioning / Sharding
- **Redis Cluster**: 16,384 hash slots; key = `lock:{key}` → slot = CRC16(key) % 16384. Even distribution.
- **etcd**: Single logical keyspace; not sharded (max ~100K keys). For larger scale, run multiple etcd clusters per namespace.
- **DynamoDB**: Partition by `key` (PK); automatic scaling.

### Data Lifecycle
- **Active locks**: TTL-driven expiration (Redis native; etcd lease)
- **History**: 7-day retention, then auto-delete via DynamoDB TTL
- **Fencing counter**: Persists indefinitely (small, ~10K keys)

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Applications"]
        SDK[Client SDK<br/>Auto-renewal, Fencing]
        SVC1[Service A]
        SVC2[Service B]
        SVC3[Service C]
    end

    subgraph API["API Layer"]
        LB[Load Balancer]
        GW[API Gateway<br/>Auth, Rate Limit, Routing]
    end

    subgraph Core["Lock Service Core"]
        ACQ[Acquire Handler]
        REL[Release Handler]
        REN[Renew Handler]
        FR[Force-Release Handler]
        QR[Query Handler]
    end

    subgraph Efficiency["Efficiency Mode (Redis)"]
        RC[(Redis Cluster<br/>16K Slots, 3+ Shards)]
        RC_TTL[TTL Expiration<br/>Native Redis]
    end

    subgraph Correctness["Correctness Mode (etcd)"]
        EC[(etcd Cluster<br/>3-5 Nodes, Raft)]
        EC_LEASE[Lease Keep-Alive]
        EC_WATCH[Watch Notifications]
    end

    subgraph Persistence["Durability & Audit"]
        DDB[(DynamoDB<br/>Lock History)]
        S3[(S3<br/>Audit Logs)]
    end

    subgraph Observability["Observability"]
        CW[CloudWatch Metrics]
        XRAY[X-Ray Tracing]
        CL[CloudWatch Logs]
        AL[Alerting]
    end

    SVC1 --> SDK
    SVC2 --> SDK
    SVC3 --> SDK
    SDK --> LB
    LB --> GW
    GW --> ACQ
    GW --> REL
    GW --> REN
    GW --> FR
    GW --> QR

    ACQ --> RC
    ACQ --> EC
    REL --> RC
    REL --> EC
    REN --> RC
    REN --> EC
    FR --> RC
    FR --> EC
    QR --> RC
    QR --> EC
    QR --> DDB

    RC --> RC_TTL
    EC --> EC_LEASE
    EC --> EC_WATCH

    ACQ --> DDB
    REL --> DDB
    REN --> DDB
    FR --> DDB

    ACQ --> CW
    REL --> CW
    REN --> CW
    GW --> XRAY
    GW --> CL
    CW --> AL
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Applications (ECS/EKS/EC2)"]
        SDK[Client SDK<br/>Sidecar or Library]
        SVC[Microservices]
    end

    subgraph Edge["Edge & Ingress"]
        RT53[Route 53<br/>Latency Routing]
        CF[CloudFront<br/>Optional: Cache GET /locks]
        ALB[Application Load Balancer<br/>WAF, TLS Termination]
    end

    subgraph API["API Layer (API Gateway + Lambda)"]
        APIGW[API Gateway<br/>REST + WebSocket]
        AUTH[Lambda Authorizer<br/>mTLS, SPIFFE, JWT]
        RATE[Lambda@Edge / Usage Plan<br/>Rate Limiting]
        ACQ_FN[Acquire Lambda<br/>Node.js/Python/Go]
        REL_FN[Release Lambda]
        REN_FN[Renew Lambda]
        FR_FN[Force-Release Lambda]
        QR_FN[Query Lambda]
    end

    subgraph Efficiency["Efficiency Mode: ElastiCache Redis"]
        ECACHE[ElastiCache Redis Cluster<br/>Cluster Mode Enabled<br/>Multi-AZ, 3+ Shards]
        ECACHE_RO[Read Replicas<br/>For Query Scaling]
        ECACHE_TTL[Native TTL Expiration]
    end

    subgraph Correctness["Correctness Mode: etcd on EKS"]
        EKS[EKS Cluster<br/>Managed Node Groups]
        ETCD[etcd StatefulSet<br/>3-5 Replicas, Raft]
        ETCD_LB[NLB for etcd<br/>Client Access]
        ETCD_LEASE[Lease Keep-Alive<br/>Sidecar per Client]
    end

    subgraph Persistence["Durability & Audit"]
        DDB[DynamoDB<br/>On-Demand, TTL 7d<br/>GSI: owner_id + time]
        DDB_STR[DynamoDB Streams<br/>→ EventBridge]
        S3_AUDIT[S3<br/>Audit Logs, Parquet]
        EB[EventBridge<br/>Lock Events]
    end

    subgraph Observability["Observability"]
        CW_MET[CloudWatch Metrics<br/>Custom: LockLatency, ContentionRate]
        CW_LOG[CloudWatch Logs<br/>Structured JSON]
        XRAY[AWS X-Ray<br/>Distributed Tracing]
        ALARM[CloudWatch Alarms<br/>SNS → PagerDuty]
        DASH[CloudWatch Dashboards]
    end

    subgraph Admin["Admin & Operations"]
        SSM[Systems Manager<br/>Parameter Store: Config]
        SM[Secrets Manager<br/>TLS Certs, API Keys]
        CFN[CloudFormation / CDK<br/>IaC]
    end

    SVC --> SDK
    SDK --> RT53
    RT53 --> CF
    CF --> ALB
    ALB --> APIGW
    APIGW --> AUTH
    APIGW --> RATE
    AUTH --> ACQ_FN
    AUTH --> REL_FN
    AUTH --> REN_FN
    AUTH --> FR_FN
    AUTH --> QR_FN

    ACQ_FN --> ECACHE
    ACQ_FN --> ETCD_LB
    REL_FN --> ECACHE
    REL_FN --> ETCD_LB
    REN_FN --> ECACHE
    REN_FN --> ETCD_LB
    FR_FN --> ECACHE
    FR_FN --> ETCD_LB
    QR_FN --> ECACHE_RO
    QR_FN --> ETCD_LB
    QR_FN --> DDB

    ACQ_FN --> DDB
    REL_FN --> DDB
    REN_FN --> DDB
    FR_FN --> DDB

    DDB --> DDB_STR
    DDB_STR --> EB
    EB --> S3_AUDIT
    EB --> CW_MET

    ACQ_FN --> CW_MET
    ACQ_FN --> CW_LOG
    ACQ_FN --> XRAY
    REL_FN --> CW_MET
    REL_FN --> CW_LOG
    REL_FN --> XRAY
    REN_FN --> CW_MET
    REN_FN --> CW_LOG
    REN_FN --> XRAY

    CW_MET --> ALARM
    CW_LOG --> ALARM
    ALARM --> DASH

    SSM --> ACQ_FN
    SSM --> REL_FN
    SM --> APIGW
    CFN --> ALL
```

### Component Responsibilities

| Component | Responsibility |
|-----------|----------------|
| **Client SDK** | Local lock state cache, automatic renewal (heartbeat every TTL/3), fencing token management, retry/backoff, metrics emission |
| **API Gateway** | TLS termination, request routing, auth validation, rate limiting, request/response transformation |
| **Lambda Authorizer** | Validates mTLS/SPIFFE identity, extracts `owner_id`, enforces per-owner rate limits |
| **Acquire Handler** | Validates request, selects store (Redis/etcd), executes atomic acquire, emits history event, returns fencing token |
| **Release Handler** | Verifies ownership + fencing token, executes compare-and-delete, emits history event |
| **Renew Handler** | Verifies ownership + fencing token, extends TTL (Redis: `EXPIRE`; etcd: lease keep-alive), emits history event |
| **Force-Release Handler** | Admin-only; bypasses ownership check, logs audit trail, emits `force_released` event |
| **Query Handler** | Reads from Redis/etcd (active locks) or DynamoDB (history); supports prefix/owner filters |
| **ElastiCache Redis** | Efficiency-mode lock storage; native TTL expiration; cluster mode for horizontal scaling |
| **etcd on EKS** | Correctness-mode lock storage; Raft consensus; leases + revisions for fencing; watch for notifications |
| **DynamoDB** | Append-only lock history; TTL-based retention; GSI for owner-based queries |
| **EventBridge** | Event bus for lock lifecycle events (acquired, released, expired, force-released); drives audit, metrics, alerts |
| **CloudWatch/X-Ray** | Metrics (latency, contention, errors), structured logs, distributed traces, alarms |

### Communication Patterns
| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Client → API | Synchronous | HTTPS (REST) |
| SDK → Lock Service | Synchronous (acquire/release/renew) | HTTPS + mTLS |
| SDK → Lock Service | Asynchronous (renewal heartbeats) | Background goroutine/thread |
| Lock Service → Redis | Synchronous | Redis RESP3 (pipelined) |
| Lock Service → etcd | Synchronous | gRPC (etcd client) |
| Lock Service → DynamoDB | Asynchronous (fire-and-forget) | AWS SDK (batch write) |
| Lock Service → EventBridge | Asynchronous | AWS SDK (PutEvents) |
| etcd → Clients | Asynchronous (watch) | gRPC streaming |

### Request / Data Flow: Acquire Lock (Correctness Mode)
```mermaid
sequenceDiagram
    participant Client
    participant SDK
    participant APIGW
    participant Lambda
    participant etcd
    participant DDB
    participant EB

    Client->>SDK: acquire(key, owner, ttl, mode=correctness)
    SDK->>APIGW: POST /locks/acquire (mTLS)
    APIGW->>Lambda: Invoke AcquireFn
    Lambda->>etcd: Txn: If(key not exists) Then Put(key, lease=TTL)
    etcd-->>Lambda: Success + Revision (fencing_token)
    Lambda->>DDB: PutItem(history: acquired, revision)
    Lambda->>EB: PutEvent(LockAcquired)
    Lambda-->>APIGW: 200 OK {lock, fencing_token}
    APIGW-->>SDK: Response
    SDK-->>Client: Lock acquired + fencing_token
    
    Note over SDK: Start renewal goroutine<br/>(every TTL/3)
    loop Renewal Heartbeat
        SDK->>APIGW: POST /locks/renew (fencing_token)
        APIGW->>Lambda: Invoke RenewFn
        Lambda->>etcd: LeaseKeepAlive(leaseID)
        etcd-->>Lambda: Success
        Lambda->>DDB: PutItem(history: renewed)
    end
```

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Lock Acquisition (Dual-Mode)

#### Efficiency Mode (Redis)
```lua
-- Atomic Lua script for acquire (EVALSHA)
-- KEYS[1] = lock:{key}, KEYS[2] = lock:fencing:{key}
-- ARGV[1] = owner_id, ARGV[2] = ttl_seconds, ARGV[3] = metadata_json, ARGV[4] = version
local lock_key = KEYS[1]
local fencing_key = KEYS[2]
local owner = ARGV[1]
local ttl = tonumber(ARGV[2])
local metadata = ARGV[3]
local version = tonumber(ARGV[4])

-- Check if lock exists and not expired
local existing = redis.call('GET', lock_key)
if existing then
  local data = cjson.decode(existing)
  if data.owner_id == owner and data.reentrant then
    -- Reentrant: extend TTL, increment version
    data.version = data.version + 1
    data.expires_at = os.time() + ttl
    redis.call('SET', lock_key, cjson.encode(data), 'EX', ttl)
    redis.call('INCR', fencing_key)
    return {1, data.version, data.fencing_token}
  end
  return {0, data.owner_id, data.expires_at}  -- Held by another
end

-- Acquire new lock
local new_version = redis.call('INCR', fencing_key)
local lock_data = {
  owner_id = owner,
  acquired_at = os.time(),
  expires_at = os.time() + ttl,
  version = new_version,
  mode = "efficiency",
  metadata = cjson.decode(metadata),
  reentrant = false
}
local fencing_token = encode_base64(cjson.encode({key=lock_key, version=new_version, epoch=os.time()}))
lock_data.fencing_token = fencing_token
redis.call('SET', lock_key, cjson.encode(lock_data), 'EX', ttl)
return {1, new_version, fencing_token}
```

#### Correctness Mode (etcd)
```go
// Acquire with etcd transaction (compare-and-swap)
func (s *LockService) AcquireCorrectness(ctx context.Context, req AcquireRequest) (*Lock, error) {
    leaseID, err := s.etcd.Grant(ctx, req.TTLSeconds)
    if err != nil { return nil, err }

    key := fmt.Sprintf("/locks/%s", req.Key)
    fencingKey := fmt.Sprintf("/locks/fencing/%s", req.Key)

    // Transaction: if key doesn't exist, create it with lease
    txnResp, err := s.etcd.Txn(ctx).If(
        clientv3.Compare(clientv3.Version(key), "=", 0),
    ).Then(
        clientv3.OpPut(key, lockJSON, clientv3.WithLease(leaseID)),
        clientv3.OpPut(fencingKey, "", clientv3.WithLease(leaseID)), // placeholder
    ).Commit()
    if err != nil { return nil, err }
    if !txnResp.Succeeded {
        // Lock held by another - get current holder
        resp, _ := s.etcd.Get(ctx, key)
        return nil, ErrLockHeld{Holder: string(resp.Kvs[0].Value)}
    }

    // Increment fencing counter (separate key, no lease)
    // Use etcd's revision as fencing token (monotonic per key)
    // Actually: revision of the lock key IS the fencing token
    lockRev := txnResp.Responses[0].GetResponsePut().Header.Revision
    fencingToken := encodeFencingToken(req.Key, lockRev)

    // Update lock with fencing token
    lockData.FencingToken = fencingToken
    lockData.Version = lockRev
    _, err = s.etcd.Put(ctx, key, lockDataJSON, clientv3.WithLease(leaseID))
    return lockData, err
}
```

### Concurrency Handling

| Scenario | Efficiency Mode (Redis) | Correctness Mode (etcd) |
|----------|------------------------|------------------------|
| **Two clients acquire simultaneously** | Lua script executes atomically; one wins | etcd Txn with `Version(key)=="0"`; one wins via Raft |
| **Client crashes mid-operation** | TTL expires automatically; lock released | Lease expires; etcd deletes key automatically |
| **Network partition (client ↔ store)** | Client cannot renew; TTL expires | Client cannot keep-alive; lease expires |
| **Split-brain (Redis failover)** | Possible: replica promoted, old master still accepts writes | Impossible: Raft requires majority; minority partition read-only |

**Fencing Token Generation:**
- **Redis**: `base64({key, version, epoch})` where `version` = INCR counter, `epoch` = Unix time at acquire
- **etcd**: `base64({key, revision, epoch})` where `revision` = etcd global revision (monotonic)

**Resource-Side Fencing Check (Application Responsibility):**
```go
// Example: Seat reservation service checks fencing token
func (s *SeatService) ReserveSeat(ctx context.Context, req ReserveRequest) error {
    // Read current highest token from seat record
    currentToken, err := s.db.GetFencingToken(ctx, req.SeatKey)
    if err != nil { return err }

    // Reject if incoming token is stale
    if req.FencingToken != "" && compareFencingTokens(req.FencingToken, currentToken) <= 0 {
        return ErrStaleFencingToken
    }

    // Write with new token
    return s.db.UpdateSeat(ctx, req.SeatKey, req.UserID, req.FencingToken)
}
```

### Consistency Model

| Operation | Efficiency Mode | Correctness Mode |
|-----------|-----------------|------------------|
| **Acquire** | Eventual (single Redis shard) | Linearizable (Raft quorum) |
| **Release** | Eventual | Linearizable |
| **Renew** | Eventual | Linearizable (lease keep-alive) |
| **Get Status** | Eventual (read from replica) | Linearizable (quorum read) or Eventual (local read) |
| **Fencing Token** | Monotonic per key (INCR) | Strictly monotonic (etcd revision) |

**Read Your Writes**: Guaranteed in both modes (client reads from same shard/leader).

### Caching Strategy

| Layer | What | TTL | Invalidation |
|-------|------|-----|--------------|
| **Client SDK** | Lock metadata (for renewal) | TTL/3 | Explicit on acquire/release/renew |
| **API Gateway** | GET /locks/{key} responses | 100 ms | Cache-Control: max-age=100, must-revalidate |
| **ElastiCache** | N/A (is the store) | N/A | Native TTL |
| **etcd** | N/A (is the store) | N/A | Lease expiration |

**No caching of lock state** in API layer for correctness mode — linearizability requires quorum read.

### Asynchronous Processing

| Event | Producer | Consumer | Queue/Topic |
|-------|----------|----------|-------------|
| `LockAcquired` | Acquire Lambda | Audit Logger, Metrics, Notifications | EventBridge |
| `LockReleased` | Release Lambda | Audit Logger, Metrics | EventBridge |
| `LockRenewed` | Renew Lambda | Metrics (sampled 1%) | EventBridge |
| `LockForceReleased` | Force-Release Lambda | Audit Logger, Alerting, Notifications | EventBridge |
| `LockExpired` | TTL Monitor (Lambda) | Audit Logger, Metrics, Notifications | EventBridge |

**Dead Letter Queue**: EventBridge → SQS DLQ for failed event processing; retry with exponential backoff (max 3).

### Failure Scenarios

| Failure | Detection | Mitigation | Recovery |
|---------|-----------|------------|----------|
| **Redis node failure** | ElastiCache auto-failover (30-60s) | Multi-AZ replicas; client SDK retries with backoff | Automatic; in-flight acquires may fail (retry) |
| **etcd leader failure** | Raft election (100-500ms) | 5-node cluster; majority quorum | Automatic; brief unavailability during election |
| **etcd quorum lost** | Health checks fail | 5 nodes across 3 AZs; tolerate 2 AZ loss | Manual intervention; restore from snapshot |
| **Client GC pause > TTL** | Lock expires, new holder acquires | Fencing token rejects stale writes | Application handles `VERSION_MISMATCH` |
| **Network partition (client)** | SDK heartbeat fails | SDK stops renewal; lock expires per TTL | Client re-acquires after partition heals |
| **API Gateway/Lambda failure** | CloudWatch alarms | Multi-AZ Lambda; API Gateway regional | Automatic failover; client retries |
| **DynamoDB throttling** | Throttle metrics | On-demand capacity; exponential backoff | Automatic; history writes buffered locally |

### Bottleneck Analysis

| Bottleneck | Cause | Solution |
|------------|-------|----------|
| **Redis single-threaded per shard** | High renewal rate (45K/s) | Pipeline renewals; batch `EXPIRE`; increase shards |
| **etcd write throughput** | Raft consensus (~10K writes/s) | Partition lock keyspaces across multiple etcd clusters; use efficiency mode where possible |
| **Fencing token counter contention** | Single INCR key per lock | Not a bottleneck (one INCR per acquire, not per renewal) |
| **DynamoDB history writes** | Burst of acquisitions | BatchWriteItem (25 items); on-demand capacity |
| **Client SDK renewal storm** | All clients renew at TTL/3 simultaneously | Jitter: renew at `TTL/3 ± 10%` |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Component | Scaling Mechanism |
|-----------|-------------------|
| **API Gateway + Lambda** | Automatic (Lambda concurrency); API Gateway regional endpoints |
| **ElastiCache Redis** | Add shards (rebalance slots online); add read replicas for query scaling |
| **etcd** | Vertical (larger nodes); multiple clusters per namespace (not sharded) |
| **DynamoDB** | Automatic (on-demand); partition by lock key |
| **Client SDK** | Stateless; scale with application |

**Partitioning Strategy**: Lock key space hashed to Redis slots (CRC16). For etcd, use separate clusters for different namespaces (e.g., `payments/`, `inventory/`, `leader-election/`).

### Load Balancing
- **API Gateway**: Round-robin across Lambda instances
- **Redis**: Client-side slot mapping (Redis Cluster client)
- **etcd**: Client connects to all members; round-robin for reads, leader for writes

### Fault Tolerance
| Layer | Redundancy | Failover Time |
|-------|------------|---------------|
| **API Gateway** | Regional (multi-AZ) | < 30s (DNS failover) |
| **Lambda** | Multi-AZ execution | Immediate (stateless) |
| **Redis** | Multi-AZ replica per shard | 30-60s (ElastiCache auto-failover) |
| **etcd** | 5 nodes across 3 AZs | 100-500ms (Raft election) |
| **DynamoDB** | 3 AZs synchronous | Immediate (managed) |

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 5 min | Multi-AZ; automated failover |
| **RPO (Recovery Point Objective)** | < 1s (correctness) / < 1min (efficiency) | etcd: synchronous quorum; Redis: async replica |
| **Backup** | Daily snapshots | etcd: automated snapshots to S3; Redis: RDB/AOF to S3 |
| **Cross-Region DR** | Pilot light | etcd snapshot replication to secondary region; Redis Global Datastore |

### Performance Optimization
1. **Connection Pooling**: SDK maintains persistent HTTP/2 + Redis/etcd connections
2. **Request Pipelining**: Batch renewals in single Redis pipeline
3. **Local Read Cache**: SDK caches lock metadata for renewal (TTL/3)
4. **Jittered Renewal**: Prevent thundering herd at TTL/3 boundary
5. **Async History Writes**: Fire-and-forget to DynamoDB; local buffer on failure
6. **Compression**: gzip for metadata > 1 KB

---

## 9. Security & Data Protection

### Authentication
- **Service-to-Service**: mTLS with SPIFFE IDs (AWS Private CA or SPIRE)
- **Client SDK**: Presents X.509 certificate; Lambda Authorizer validates SAN = `owner_id`
- **Admin API**: Separate IAM role + mTLS; CloudTrail logging

### Authorization
| Operation | Required Permission |
|-----------|---------------------|
| Acquire/Release/Renew | `locks:acquire` on resource prefix (IAM policy) |
| Force-Release | `locks:force-release` (admin role) |
| List/Query | `locks:read` |
| History | `locks:history:read` |

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.3 (mTLS for service-to-service) |
| **At Rest (Redis)** | ElastiCache encryption at rest (AWS KMS) |
| **At Rest (etcd)** | etcd encryption at rest (KMS) + EBS encryption |
| **At Rest (DynamoDB)** | AWS managed encryption (KMS) |
| **At Rest (S3 Audit)** | SSE-KMS |

### PII / Sensitive Data
- **Lock metadata**: May contain user IDs, booking refs — treated as PII
- **Minimization**: Metadata limited to 4 KB; no free-form text
- **Retention**: History 7 days; audit logs 90 days in S3 (Glacier after 30)
- **Access**: Audit logs require `security-audit` role

### Abuse Prevention
- **Rate Limiting**: Per-`owner_id` token bucket (1000 req/s burst, 100 sustained)
- **TTL Bounds**: Min 1s, Max 24h (configurable per namespace)
- **Key Length**: Max 256 bytes; prefix validation
- **Metadata Size**: Max 4 KB
- **Concurrent Locks**: Soft limit 1000 per `owner_id` (configurable)

### Audit Logging
| Event | Logged Fields |
|-------|---------------|
| All lock operations | `timestamp`, `operation`, `key`, `owner_id`, `version`, `fencing_token`, `source_ip`, `user_agent`, `result` |
| Admin operations | + `admin_user`, `reason` |
| Auth failures | + `auth_method`, `failure_reason` |

Logs → CloudWatch Logs → S3 (Parquet) → Athena for queries.

---

## 10. Observability & Operations

### Metrics
| Metric | Type | Dimensions | Alert Threshold |
|--------|------|------------|-----------------|
| `LockAcquireLatency` | Histogram (ms) | mode, result | p99 > 50ms |
| `LockRenewLatency` | Histogram (ms) | mode | p99 > 20ms |
| `LockContentionRate` | Counter | key_prefix | > 10% of acquires |
| `LockActiveCount` | Gauge | mode | > 80% capacity |
| `LockExpiredCount` | Counter | mode | Spike > 2x baseline |
| `EtcdQuorumHealth` | Gauge | cluster | < 3 healthy |
| `RedisReplicaLag` | Gauge | shard | > 1s |
| `LambdaErrors` | Counter | function, error_type | > 1% |
| `DynamoDBThrottles` | Counter | table | > 0 |

### Logging
- **Format**: Structured JSON (ECS format)
- **Correlation ID**: `x-request-id` propagated through all services
- **Sampling**: Debug logs 1%; Info/Error 100%
- **Key Fields**: `timestamp`, `level`, `service`, `operation`, `lock_key`, `owner_id`, `version`, `latency_ms`, `error`

### Distributed Tracing
- **AWS X-Ray**: Enabled on API Gateway, Lambda, SDK
- **Trace Context**: `traceparent` header propagated
- **Segments**: HTTP → Lambda → Redis/etcd/DynamoDB
- **Annotations**: `lock_key`, `mode`, `result`, `version`

### Alerting
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `HighLockLatency` | p99 acquire > 100ms for 5m | P1 | Check Redis/etcd CPU, Lambda concurrency |
| `EtcdQuorumLost` | Healthy members < 3 | P0 | Check node health, network, restart follower |
| `RedisFailover` | ElastiCache failover event | P1 | Verify replica promotion, client reconnect |
| `LockContentionSpike` | Contention rate > 20% | P2 | Identify hot keys; consider sharding |
| `DynamoDBThrottling` | Throttles > 0 for 5m | P2 | Increase capacity; check hot partitions |
| `LambdaErrorRate` | Errors > 5% for 5m | P1 | Check logs; rollback if deploy-related |

### Operational Recovery
| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **Stuck lock (holder crashed)** | `GET /locks/{key}` shows expired TTL | `POST /locks/force-release` with reason |
| **etcd quorum lost** | `etcdctl endpoint health` shows < 3 | Restart failed nodes; restore from snapshot if needed |
| **Redis OOM** | `INFO memory` > maxmemory | Increase node size; evict expired keys; check TTL config |
| **Thundering herd on renewal** | Spike in `LockRenewLatency` at TTL/3 | Add jitter; increase TTL; batch renewals |
| **Fencing token mismatch** | `VERSION_MISMATCH` errors spike | Check client SDK version; verify resource-side token check |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **Dual-store (Redis + etcd)** | Efficiency mode for 90% of locks (high throughput, low latency); correctness mode for critical sections (linearizability, fencing) | Single Redis with Redlock (rejected: timing assumptions, no true consensus); Single etcd (rejected: throughput ceiling, latency) |
| **TTL-based leases (not indefinite)** | Prevents deadlocks from crashed holders; forces renewal heartbeat | Indefinite locks with explicit release (rejected: crash = permanent block) |
| **Fencing tokens via version/revision** | Monotonic per key; resource-side validation prevents split-brain corruption | Timestamp-based (rejected: clock skew); UUID (rejected: no ordering) |
| **Client-side renewal (not server push)** | Simpler server; client controls backoff/jitter; works across partitions | Server-side cron (rejected: coupling, scaling) |
| **EventBridge for lock events** | Decouples audit/metrics/alerting from core path; replayable | Direct DynamoDB Streams → Lambda (rejected: tighter coupling) |
| **Per-lock mode selection** | Application knows correctness requirements; avoids over-engineering | Global mode (rejected: forces all locks to pay correctness cost) |
| **Lua script for Redis acquire** | Atomic check-and-set; avoids race between GET and SET | WATCH/MULTI/EXEC (rejected: optimistic, retries under contention) |
| **etcd revision as fencing token** | Built-in monotonicity; no separate counter needed | Separate counter key (rejected: extra write, complexity) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Redlock (Redis distributed lock)** | Safety debated; requires synchronized clocks; no fencing; complexity not justified |
| **ZooKeeper** | Operational burden; Java stack; etcd provides same guarantees with simpler ops |
| **Consul** | Higher latency; larger resource footprint; etcd more focused on coordination |
| **Database row locks (SELECT FOR UPDATE)** | Doesn't work across services sharing no DB; connection pooling limits |
| **Custom Raft implementation** | Reinventing wheel; etcd/Redis are battle-tested |
| **Global lock service (single namespace)** | Cross-region latency; partition tolerance issues; prefer per-region namespaces |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **etcd write throughput ~10K/s** | Limits correctness-mode acquisition rate | Partition namespaces; use efficiency mode where safe |
| **Redis single-threaded per shard** | Renewal storms can saturate CPU | Pipeline renewals; increase shards; jitter |
| **No FIFO fairness** | Starvation possible under high contention | Acceptable for most use cases; add queue if needed |
| **Single-region per lock** | Cross-region coordination not supported | Design services to be region-local; use separate namespaces |
| **Metadata size limit (4 KB)** | Cannot store large payloads | Store reference to S3/object store in metadata |

### Future Improvements

1. **Lock Queues / Fairness**: Add optional FIFO queue per key (Redis sorted set by timestamp)
2. **Cross-Region Replication**: Async replication for DR; conflict resolution via fencing tokens
3. **Lock Groups / Hierarchies**: Parent-child locks (e.g., lock entire flight, then seat)
4. **Metrics-Driven Autoscaling**: Scale Redis shards/etcd nodes based on contention metrics
5. **WebSocket Notifications**: Push lock release/expiry to waiters (reduce polling)
6. **Integration with Step Functions**: Native state machine lock steps
7. **Policy Engine**: OPA-based authorization for lock operations (attribute-based)

---

## Interview Summary

### Core Architectural Decisions
1. **Dual-store architecture**: Redis for efficiency (high throughput, sub-ms latency, native TTL) + etcd for correctness (linearizability, Raft consensus, revision-based fencing). Application chooses per lock.
2. **TTL-based leases with client-side renewal**: Prevents permanent lock hold on crash; renewal at TTL/3 with jitter avoids thundering herd.
3. **Fencing tokens as monotonic version/revision**: Redis uses INCR counter; etcd uses global revision. Resource must validate on every write to prevent split-brain corruption.
4. **Event-driven audit/history**: EventBridge decouples core lock path from observability; DynamoDB stores 7-day history with TTL.
5. **API Gateway + Lambda + ElastiCache/etcd on EKS**: Serverless API layer for scaling; managed Redis; self-managed etcd for consensus control.

### Biggest Technical Challenges
1. **Split-brain prevention**: The fundamental tension between TTL expiration (liveness) and mutual exclusion (safety). Solved by fencing tokens validated by the protected resource, not the lock service.
2. **Renewal storm at TTL/3**: All clients renew simultaneously. Solved by jitter (±10%), pipelined batch renewals, and connection pooling.
3. **etcd throughput ceiling**: Raft limits writes to ~10K/s. Solved by namespace partitioning and steering 90% of locks to Redis efficiency mode.
4. **Redis failover safety**: ElastiCache failover can briefly allow two primaries. Accepted for efficiency mode; correctness mode uses etcd.

### Key Trade-offs
| Chosen | Sacrificed |
|--------|------------|
| High throughput (Redis) | Strong consistency (linearizability) for efficiency locks |
| Low latency (sub-ms) | Cross-region coordination |
| Simple TTL leases | Indefinite lock holding (requires renewal) |
| Client-side renewal | Server-side lock state awareness |
| Per-lock mode selection | Operational complexity (two stores) |

### Potential Follow-up Questions
1. **How would you implement lock queues with FIFO ordering?**
   - Redis sorted set with timestamp as score; watch for predecessor release; etcd sequential ephemeral nodes.
2. **What if the resource cannot check fencing tokens (legacy system)?**
   - Use lock delay (Chubby-style): after expiry, wait 10-60s before granting to new holder; not foolproof.
3. **How to handle cross-region lock coordination?**
   - Separate namespaces per region; application-level coordination; or use global consensus (Spanner/CockroachDB) — different architecture.
4. **How does this compare to Chubby/ZooKeeper?**
   - Chubby: coarse-grained, long-held locks, master lease, client cache invalidation. This design: fine-grained, TTL-based, dual-mode, serverless API.
5. **What happens during etcd leader election?**
   - ~100-500ms unavailability; clients retry with backoff; linearizability preserved via Raft.
6. **How to debug a "stuck lock" in production?**
   - Check lock status API → if expired but not released, force-release with audit; check holder logs for GC pauses; verify fencing token validation on resource.
7. **Can you reduce renewal traffic further?**
   - Longer TTL (trade-off: longer wait on crash); adaptive TTL based on holder health; push-based notification (WebSocket) instead of polling.
8. **How to migrate from Redis-only to dual-mode?**
   - Add `mode` parameter defaulting to `efficiency`; migrate critical locks to `correctness` incrementally; no downtime.

---

*Document Version: 1.0*  
*Generated: 2026-01-15*  
*Template: Generic_format.md v1.0*