# System Design: Idempotency Middleware

## 1. Problem Understanding

### Problem Statement
Design a reusable **idempotency middleware** that sits between API clients and downstream services, ensuring that retrying a request (due to network timeouts, client-side retries, or infrastructure failures) produces the same effect as a single successful execution. The middleware must intercept incoming requests, deduplicate them using a client-supplied idempotency key, store the response of the first execution, and replay that stored response for subsequent duplicate requests.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Who uses this middleware?** | Internal microservices, external API consumers, and platform teams building payment, booking, or order systems where duplicate side effects (double charges, duplicate orders) are unacceptable. |
| **What protocols does it support?** | HTTP/REST primarily; gRPC support via metadata headers. WebSocket and async message consumers are out of scope for the middleware itself (they implement idempotency at the consumer level). |
| **Where does it deploy?** | As a library (sidecar/middleware) in each service, or centrally at the API Gateway layer. Both deployment models are supported. |
| **What is the deduplication window?** | Configurable TTL, default 24 hours (aligned with Stripe's documented window). Must exceed the longest client retry schedule. |
| **Does it handle exactly-once semantics?** | The middleware provides **at-least-once delivery + deduplication = exactly-once effect** within its boundary. Downstream external systems (payment providers, email services) must also support idempotency keys passed through. |
| **What happens on hash collision?** | Request body hash is stored alongside the key. A duplicate key with a different body hash returns `409 Conflict` (client bug). |
| **What if the first request fails?** | Two modes: (a) **Save failure** — store the error response and replay it (simple, predictable); (b) **Allow retry** — only store success, let retries re-execute (useful for transient failures). Configurable per endpoint. |

### Scope & Assumptions
- **In scope**: Middleware library, idempotency key store, response replay, TTL-based cleanup, metrics, AWS deployment reference.
- **Out of scope**: Client-side key generation (clients generate UUIDv7/ULID), downstream service business logic, distributed tracing integration (observability section covers correlation IDs), multi-region active-active replication (single-region primary with async DR).
- **Assumptions**:
  - Clients are trusted to generate unique keys per logical operation (not per attempt).
  - Request bodies are deterministic for the same logical operation (same key → same body).
  - Downstream services are either idempotent themselves or accept the idempotency key as a pass-through header.
  - The middleware runs in the same process as the service (library) or as a sidecar/proxy (gateway), adding <5ms latency at p99.

### Actors / User Roles
| Actor | Interaction |
|-------|-------------|
| **API Client** | Generates `Idempotency-Key` header, sends request, retries on timeout/5xx. |
| **Middleware** | Intercepts request, checks store, executes or replays, returns response. |
| **Downstream Service** | Executes business logic once per unique key; receives pass-through key. |
| **Platform Operator** | Configures TTL, storage backend, cleanup schedules, monitors metrics. |
| **External Provider** (e.g., Stripe) | Receives pass-through idempotency key for its own deduplication. |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | Accept `Idempotency-Key` header (UUIDv7/ULID, max 256 chars) on mutating requests (POST, PUT, PATCH, DELETE). | P0 |
| FR-2 | Compute SHA-256 hash of request body (canonicalized: sorted keys, no whitespace) for collision detection. | P0 |
| FR-3 | On first request: store key + body hash + status=`IN_PROGRESS`, execute downstream, store response (status, headers, body), mark status=`COMPLETED` or `FAILED`. | P0 |
| FR-4 | On duplicate key with matching hash: return stored response with `Idempotency-Replay: true` header. | P0 |
| FR-5 | On duplicate key with **mismatched** hash: return `409 Conflict` with error body explaining key reuse violation. | P0 |
| FR-6 | On duplicate key while first request is `IN_PROGRESS`: return `409 Conflict` with `Retry-After` header (configurable, default 1s). | P0 |
| FR-7 | Support configurable TTL per key (default 24h, min 1h, max 30d). Expired keys are eligible for cleanup. | P0 |
| FR-8 | Pass `Idempotency-Key` header downstream for external provider deduplication. | P0 |
| FR-9 | Support two failure modes: `REPLAY_FAILURE` (store and replay errors) vs `RETRY_ON_FAILURE` (only store success). | P1 |
| FR-10 | Provide middleware interface for Go, Java, Python, Node.js (library) and Envoy/NGINX Lua (gateway). | P1 |
| FR-11 | Emit structured logs and metrics for every request (hit, miss, collision, error). | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR-1 | **Latency overhead**: p50 < 2ms, p99 < 5ms added per request (local store). | P0 |
| NFR-2 | **Availability**: 99.99% (four 9s) for the middleware itself; store must be highly available. | P0 |
| NFR-3 | **Consistency**: Strong consistency for key check-and-set (linearizable). No duplicate executions. | P0 |
| NFR-4 | **Durability**: Once `COMPLETED`, response must survive process crash. | P0 |
| NFR-5 | **Throughput**: Support 100k RPS per service instance (horizontal scaling). | P0 |
| NFR-6 | **Storage efficiency**: < 1 KB per key record (key, hash, response, metadata). | P1 |
| NFR-7 | **Cleanup**: Background job removes expired keys; < 1% storage overhead from expired records. | P1 |
| NFR-8 | **Observability**: 100% request sampling for metrics; 10% for full request/response logging. | P1 |

### Out of Scope
- Client-side key generation libraries (clients use standard UUID libraries).
- Multi-region active-active key synchronization (async replication for DR only).
- Request/response encryption (handled by TLS at transport layer).
- gRPC native interceptor (future extension; HTTP metadata mapping works today).
- WebSocket / Server-Sent Events idempotency (different pattern: message-level deduplication).

---

## 3. Capacity Estimation

### Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Peak RPS** | 100,000 | Target for a large payment/order service (e.g., Stripe-scale). |
| **Average RPS** | 25,000 | Typical diurnal pattern (4x peak-to-average). |
| **Write ratio (new keys)** | 95% | Most requests are first attempts; retries ~5%. |
| **Read ratio (replays)** | 5% | Duplicate requests from retries. |
| **Collision rate** | < 0.001% | Client bugs; negligible. |

### Storage Estimation
| Component | Size | Calculation |
|-----------|------|-------------|
| **Key record (avg)** | 800 bytes | Key (36B) + hash (32B) + response (500B avg, compressed) + metadata (status, timestamps, TTL ~ 100B) + overhead. |
| **Daily new keys** | 2.16B | 25,000 RPS × 86,400s = 2.16B keys/day. |
| **Daily storage growth** | ~1.7 TB | 2.16B × 800B = 1.73 TB/day. |
| **Retention (24h TTL)** | ~1.7 TB steady state | Daily growth ≈ daily expiry (steady state). |
| **Retention (30d max TTL)** | ~52 TB | 1.7 TB × 30 days (upper bound for long-running operations). |
| **Index overhead** | ~20% | Primary key + TTL index + status index. |

### Bandwidth Estimation
| Direction | Volume | Notes |
|-----------|--------|-------|
| **Ingress (key checks)** | ~2.5 GB/s | 100k RPS × 250B (key + hash + metadata) = 25 MB/s avg; 100 MB/s peak. |
| **Egress (response replay)** | ~1.25 GB/s | 5k RPS × 250KB avg response = 1.25 GB/s peak. |
| **Store replication** | ~3 GB/s | Cross-AZ replication (3x factor for quorum writes). |

### Key Observations
1. **Storage is the primary cost driver** — 1.7 TB/day at 24h TTL requires a database with efficient TTL expiration (DynamoDB TTL, Redis EXPIRE, PostgreSQL partitioning).
2. **Write-heavy workload** — 95% writes (new keys) favors LSM-tree stores (DynamoDB, Cassandra, ScyllaDB) over B-tree (PostgreSQL) for write throughput.
3. **Hot keys are rare** — Idempotency keys are unique per operation; no "celebrity key" problem. Uniform distribution across partition keys.
4. **Response size varies** — Payment responses are small (~500B); file upload confirmations can be larger. Compression (zstd) on response body keeps avg < 1KB.
5. **Cleanup must be efficient** — TTL-based automatic expiry (DynamoDB TTL, Redis) avoids scan-and-delete jobs.

---

## 4. API Design

### Middleware Interface (Library Mode)
```go
// Go example — similar interfaces exist for Java, Python, Node.js
type IdempotencyMiddleware struct {
    Store         IdempotencyStore
    Config        Config
    Downstream    http.Handler
}

type Config struct {
    HeaderName          string        // "Idempotency-Key"
    ReplayHeaderName    string        // "Idempotency-Replay"
    TTL                 time.Duration // 24h default
    FailureMode         FailureMode   // REPLAY_FAILURE | RETRY_ON_FAILURE
    InProgressRetryAfter time.Duration // 1s default
    HashAlgorithm       string        // "sha256"
    ExcludedMethods     []string      // ["GET", "HEAD", "OPTIONS"]
    ExcludedPaths       []string      // ["/health", "/metrics"]
}

func (m *IdempotencyMiddleware) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    // 1. Skip if method/path excluded
    // 2. Extract key from header
    // 3. Compute body hash
    // 4. Check store
    // 5. Execute or replay
}
```

### HTTP Headers
| Header | Direction | Description |
|--------|-----------|-------------|
| `Idempotency-Key` | Request | Client-generated UUIDv7/ULID (max 256 chars). Required for mutating endpoints. |
| `Idempotency-Replay` | Response | `true` if response was replayed from store; absent on first execution. |
| `Retry-After` | Response | Seconds to wait before retrying (returned with `409 Conflict` on `IN_PROGRESS`). |

### Request / Response Examples

**First Request (Success)**
```http
POST /api/v1/payments HTTP/1.1
Idempotency-Key: 01H8X7Y9Z2K4M6N8P0Q2R4S6T8
Content-Type: application/json

{"amount_cents": 5000, "currency": "USD", "payment_method_id": "pm_123"}

HTTP/1.1 201 Created
Idempotency-Replay: false
Content-Type: application/json

{"payment_id": "pay_abc", "status": "succeeded", "amount_cents": 5000}
```

**Duplicate Request (Replay)**
```http
POST /api/v1/payments HTTP/1.1
Idempotency-Key: 01H8X7Y9Z2K4M6N8P0Q2R4S6T8
Content-Type: application/json

{"amount_cents": 5000, "currency": "USD", "payment_method_id": "pm_123"}

HTTP/1.1 201 Created
Idempotency-Replay: true
Content-Type: application/json

{"payment_id": "pay_abc", "status": "succeeded", "amount_cents": 5000}
```

**Collision (Same Key, Different Body)**
```http
POST /api/v1/payments HTTP/1.1
Idempotency-Key: 01H8X7Y9Z2K4M6N8P0Q2R4S6T8
Content-Type: application/json

{"amount_cents": 10000, "currency": "USD", "payment_method_id": "pm_123"}

HTTP/1.1 409 Conflict
Content-Type: application/json

{"error": "idempotency_key_reused", "message": "Idempotency key used with different request body"}
```

**In-Progress (Concurrent Retry)**
```http
POST /api/v1/payments HTTP/1.1
Idempotency-Key: 01H8X7Y9Z2K4M6N8P0Q2R4S6T8
Content-Type: application/json

{"amount_cents": 5000, "currency": "USD", "payment_method_id": "pm_123"}

HTTP/1.1 409 Conflict
Retry-After: 1
Content-Type: application/json

{"error": "idempotency_key_in_progress", "message": "Request with this key is still processing"}
```

### Error Codes
| Code | HTTP Status | Scenario |
|------|-------------|----------|
| `idempotency_key_missing` | 400 | Mutating request without key (configurable: reject or pass through). |
| `idempotency_key_invalid` | 400 | Key format invalid (not UUID/ULID, >256 chars). |
| `idempotency_key_in_progress` | 409 | Duplicate request while first is executing. |
| `idempotency_key_reused` | 409 | Same key, different body hash. |
| `idempotency_store_unavailable` | 503 | Store unreachable; fail-open or fail-closed configurable. |

### Authentication / Authorization
- Middleware is **agnostic to auth** — runs after authentication, before business logic.
- Keys are **scoped to authenticated principal** (user ID, merchant ID, API key) to prevent cross-tenant collisions: `store_key = principal_id + ":" + idempotency_key`.

### Idempotency (Meta)
- The middleware **itself is idempotent** — its core guarantee.
- Downstream services **must also be idempotent** or accept the pass-through key.

---

## 5. Data Model & Database Design

### Core Entity: IdempotencyRecord
| Field | Type | Description |
|-------|------|-------------|
| `pk` (partition key) | String | `principal_id#idempotency_key` (composite, scoped per principal). |
| `sk` (sort key) | String | Fixed: `record` (single item per key). |
| `body_hash` | Binary(32) | SHA-256 of canonicalized request body. |
| `request_headers` | Map<String, String> | Relevant request headers (Content-Type, Accept, etc.) for replay. |
| `response_status` | Int | HTTP status code (200, 201, 400, 500, etc.). |
| `response_headers` | Map<String, String> | Response headers to replay (Content-Type, etc.). |
| `response_body` | Blob | Compressed (zstd) response body. |
| `status` | Enum | `IN_PROGRESS` \| `COMPLETED` \| `FAILED`. |
| `created_at` | Timestamp | RFC3339 / Unix ms. |
| `completed_at` | Timestamp | Null if `IN_PROGRESS`. |
| `ttl` | Timestamp | Unix epoch seconds for TTL expiry (DynamoDB TTL attribute). |
| `failure_mode` | Enum | `REPLAY_FAILURE` \| `RETRY_ON_FAILURE` (copied from config for audit). |

### Database Selection: **Amazon DynamoDB** (Primary) / **Redis Cluster** (Hot-tier Cache)

| Criterion | DynamoDB | Redis Cluster | PostgreSQL | Cassandra |
|-----------|----------|---------------|------------|-----------|
| **Write throughput** | ✅ 100k+ RPS native | ✅ Sub-ms, but memory-bound | ❌ ~10k RPS/write | ✅ High, but operational complexity |
| **Strong consistency** | ✅ Linearizable reads/writes | ⚠️ Async replication (WAIT) | ✅ ACID | ⚠️ Tunable (QUORUM) |
| **TTL expiry** | ✅ Native, free, automatic | ✅ Native EXPIRE | ❌ Manual cron/partitioning | ✅ TTL support |
| **Cost at 1.7TB** | ~$450/mo (on-demand) | ~$2,000/mo (memory) | ~$300/mo (storage) + compute | ~$800/mo |
| **Operational burden** | ✅ Fully managed | ⚠️ Self-managed or ElastiCache | ⚠️ Self-managed/RDS | ❌ High |
| **Item size limit** | 400 KB (fits) | 512 MB (fits) | 1 GB (fits) | 2 GB (fits) |
| **Conditional writes** | ✅ `ConditionExpression` | ✅ `SET NX` / Lua | ✅ `WHERE` / `FOR UPDATE` | ✅ LWT |

**Decision: DynamoDB** for primary store.
- **Rationale**: Native TTL (zero-cost cleanup), linearizable conditional writes (`attribute_not_exists(pk)`), on-demand scaling to 100k+ RPS, pay-per-request pricing matches variable traffic, integrated with AWS Lambda for serverless middleware deployment. 400 KB item limit comfortably fits compressed responses.
- **Redis (ElastiCache)** as **L2 cache** for hot keys (recently created keys with high replay probability). Reduces DynamoDB read latency from ~5ms to ~0.5ms for replays. Cache-aside pattern with 5-min TTL.

### Schema (DynamoDB)
```json
{
  "TableName": "IdempotencyKeys",
  "KeySchema": [
    { "AttributeName": "pk", "KeyType": "HASH" }
  ],
  "AttributeDefinitions": [
    { "AttributeName": "pk", "AttributeType": "S" },
    { "AttributeName": "ttl", "AttributeType": "N" }
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "TTLIndex",
      "KeySchema": [{ "AttributeName": "ttl", "KeyType": "HASH" }],
      "Projection": { "ProjectionType": "KEYS_ONLY" }
    }
  ],
  "TimeToLiveSpecification": {
    "AttributeName": "ttl",
    "Enabled": true
  },
  "BillingMode": "PAY_PER_REQUEST"
}
```

### Indexing Strategy
| Index | Purpose |
|-------|---------|
| **Primary Key (pk)** | `principal_id#idempotency_key` — direct lookup for deduplication. |
| **GSI: TTLIndex (ttl)** | Optional: enables scanning expired items for audit/debug (DynamoDB TTL handles actual deletion). |

### Partitioning / Sharding
- **Partition key = `principal_id#idempotency_key`** — naturally distributes across principals and keys.
- No hot partitions: UUIDv7 keys are time-ordered but high-entropy; principal_id adds prefix diversity.
- For **extreme scale** (single principal > 10k RPS), add random suffix: `principal_id#random_shard#idempotency_key` (shard count = 10-100).

### Data Lifecycle
1. **Create**: `PutItem` with `ConditionExpression: attribute_not_exists(pk)` + `status=IN_PROGRESS` + `ttl=now+24h`.
2. **Complete**: `UpdateItem` with `ConditionExpression: pk = :pk AND status = IN_PROGRESS` → set `status=COMPLETED`, `response_*`, `completed_at`, keep same `ttl`.
3. **Failure (REPLAY_FAILURE)**: Same as complete, but `status=FAILED`, store error response.
4. **Failure (RETRY_ON_FAILURE)**: `DeleteItem` on failure (key removed, retry re-executes).
5. **Expiry**: DynamoDB TTL automatically deletes items ~24h after `ttl` (background, free).
6. **Cleanup verification**: Daily CloudWatch metric on `TTLDeletedItemCount`; alert if backlog > 1M items.

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["API Client"]
        C[Client Application]
    end

    subgraph Middleware["Idempotency Middleware"]
        MW[Middleware Library / Sidecar]
        Cache[(L2 Cache: Redis)]
        Store[(Primary Store: DynamoDB)]
    end

    subgraph Downstream["Downstream Service"]
        DS[Business Logic Service]
        Ext[External Provider<br/>(Stripe, Email, etc.)]
    end

    C -->|1. Request + Idempotency-Key| MW
    MW -->|2. Check Cache| Cache
    Cache -.->|Miss| MW
    MW -->|3. Check Store| Store
    Store -.->|Miss| MW
    MW -->|4. Store IN_PROGRESS| Store
    MW -->|5. Forward Request + Key| DS
    DS -->|6. Execute Business Logic| Ext
    Ext -->|7. Response| DS
    DS -->|8. Response| MW
    MW -->|9. Store COMPLETED + Response| Store
    MW -->|10. Populate Cache| Cache
    MW -->|11. Return Response| C

    style MW fill:#e1f5fe,stroke:#01579b
    style Cache fill:#fff3e0,stroke:#e65100
    style Store fill:#e8f5e9,stroke:#1b5e20
    style DS fill:#f3e5f5,stroke:#4a148c
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph Edge["Edge Layer"]
        Route53[Route 53<br/>DNS]
        CloudFront[CloudFront CDN<br/>WAF + DDoS Protection]
        ALB[Application Load Balancer<br/>TLS Termination]
    end

    subgraph API["API Layer"]
        APIGW[API Gateway<br/>REST/HTTP/WebSocket]
        Auth[Lambda Authorizer<br/>JWT Validation]
    end

    subgraph Middleware["Idempotency Middleware"]
        MWLambda[Lambda Function<br/>Middleware Logic<br/>(Node.js/Python/Go)]
        MWLayer[Lambda Layer<br/>Shared Idempotency Library]
    end

    subgraph Cache["Cache Layer"]
        ElastiCache[ElastiCache Redis Cluster<br/>Multi-AZ, Cluster Mode<br/>L2 Cache: 5-min TTL]
    end

    subgraph Store["Primary Store"]
        DynamoDB[(DynamoDB On-Demand<br/>PK: principal#key<br/>TTL: 24h native<br/>GSI: TTLIndex)]
        DDBGlobal[DynamoDB Global Tables<br/>Multi-Region DR<br/>Active-Passive]
    end

    subgraph Compute["Downstream Services"]
        ECS[ECS Fargate Services<br/>Business Logic]
        LambdaDS[Lambda Functions<br/>Event Handlers]
        StepFn[Step Functions<br/>Saga Orchestration]
    end

    subgraph External["External Providers"]
        Stripe[Stripe / Payment Providers<br/>Idempotency-Key Pass-through]
        Email[Email / SMS Providers<br/>SES, SNS, Twilio]
    end

    subgraph Observability["Observability"]
        CW[CloudWatch<br/>Metrics + Logs + Alarms]
        XRay[AWS X-Ray<br/>Distributed Tracing]
        S3Audit[S3 Audit Logs<br/>Firehose → Athena]
    end

    %% Flow
    Client[Client] --> Route53
    Route53 --> CloudFront
    CloudFront --> ALB
    ALB --> APIGW
    APIGW --> Auth
    Auth --> MWLambda
    MWLambda -.->|Cache Check| ElastiCache
    MWLambda -.->|Store Check/Write| DynamoDB
    DynamoDB -.->|Async Replication| DDBGlobal
    MWLambda -->|Forward + Key| ECS
    MWLambda -->|Forward + Key| LambdaDS
    MWLambda -->|Forward + Key| StepFn
    ECS --> Stripe
    ECS --> Email
    LambdaDS --> Stripe
    StepFn --> Stripe
    
    %% Observability connections
    MWLambda --> CW
    MWLambda --> XRay
    ECS --> CW
    ECS --> XRay
    DynamoDB --> CW
    ElastiCache --> CW
    CW --> S3Audit

    %% Styling
    style Route53 fill:#ff9900,stroke:#cc7700,color:#fff
    style CloudFront fill:#ff9900,stroke:#cc7700,color:#fff
    style ALB fill:#ff9900,stroke:#cc7700,color:#fff
    style APIGW fill:#ff9900,stroke:#cc7700,color:#fff
    style Auth fill:#ff9900,stroke:#cc7700,color:#fff
    style MWLambda fill:#3f8624,stroke:#2d6b1c,color:#fff
    style MWLayer fill:#3f8624,stroke:#2d6b1c,color:#fff
    style ElastiCache fill:#d42d2d,stroke:#a32020,color:#fff
    style DynamoDB fill:#4053d6,stroke:#303fa3,color:#fff
    style DDBGlobal fill:#4053d6,stroke:#303fa3,color:#fff
    style ECS fill:#ff4b4b,stroke:#cc3b3b,color:#fff
    style LambdaDS fill:#ff4b4b,stroke:#cc3b3b,color:#fff
    style StepFn fill:#ff4b4b,stroke:#cc3b3b,color:#fff
    style Stripe fill:#635bff,stroke:#4d45cc,color:#fff
    style Email fill:#635bff,stroke:#4d45cc,color:#fff
    style CW fill:#8c4fff,stroke:#6b3ad9,color:#fff
    style XRay fill:#8c4fff,stroke:#6b3ad9,color:#fff
    style S3Audit fill:#567a30,stroke:#436126,color:#fff
```

### Component Responsibilities
| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Client** | Generate unique key per logical operation; retry on timeout/5xx with same key. | Any HTTP client. |
| **Middleware (Library)** | Intercept request; compute hash; check cache/store; execute or replay; store result; return response. | Go/Java/Python/Node library; <5ms overhead. |
| **Middleware (Gateway)** | Same logic deployed at API Gateway (Envoy Lua / NGINX / AWS API Gateway Lambda Authorizer). | Envoy/NGINX/Lambda@Edge. |
| **L2 Cache (Redis)** | Fast path for replay hits (recent keys); cache-aside, 5-min TTL. | ElastiCache Redis Cluster. |
| **Primary Store (DynamoDB)** | Source of truth; linearizable conditional writes; native TTL expiry. | DynamoDB On-Demand. |
| **Downstream Service** | Execute business logic once per key; accept pass-through key for external calls. | Service-specific (Lambda, ECS, EC2). |
| **External Provider** | Deduplicate using pass-through key (Stripe Idempotency-Key, etc.). | Provider-specific. |

### Communication Patterns
| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Client → Middleware | Synchronous request/response | HTTP/1.1, HTTP/2, gRPC |
| Middleware → Cache | Synchronous lookup | Redis RESP3 |
| Middleware → Store | Synchronous conditional write | DynamoDB HTTPS API |
| Middleware → Downstream | Synchronous forward | HTTP/gRPC (same process or network) |
| Downstream → External | Synchronous call | HTTPS (provider API) |
| Cleanup | Asynchronous background | DynamoDB TTL (managed) |

### Request / Data Flow (First Request)
1. Client sends `POST /payments` with `Idempotency-Key: abc-123`.
2. Middleware extracts key, scopes to principal: `pk = "merchant_42#abc-123"`.
3. Middleware computes SHA-256 of canonicalized request body.
4. **Cache check**: `GET pk` → miss (first request).
5. **Store check**: `GetItem(pk)` → not found.
6. **Reserve**: `PutItem(pk, status=IN_PROGRESS, body_hash, ttl=now+24h, ConditionExpression=attribute_not_exists(pk))`.
   - If **condition fails** (concurrent first request): return `409 Conflict` + `Retry-After: 1`.
7. **Forward**: Call downstream handler with request + pass-through `Idempotency-Key` header.
8. Downstream executes, calls external provider (also passing key), returns response.
9. **Persist**: `UpdateItem(pk, status=COMPLETED, response_*, completed_at=now, ConditionExpression=status=IN_PROGRESS)`.
10. **Cache populate**: `SETEX pk 300s {response}` (5-min TTL for replay fast-path).
11. Return response to client with `Idempotency-Replay: false`.

### Request / Data Flow (Duplicate Request - Replay)
1. Client retries with same `Idempotency-Key: abc-123`.
2. Middleware computes same `body_hash`.
3. **Cache check**: `GET pk` → **hit** (within 5 min of completion).
4. Return cached response with `Idempotency-Replay: true` (no store access).
5. If cache miss (expired or evicted): **Store check** → `GetItem(pk)` → found `COMPLETED`.
6. Verify `body_hash` matches → return stored response with `Idempotency-Replay: true`.
7. **Async cache repopulate**: `SETEX pk 300s {response}` (fire-and-forget).

### Technology Choices Justification
| Choice | Justification |
|--------|---------------|
| **DynamoDB** | Native TTL, conditional writes, on-demand scaling, managed, cost-effective at TB scale. |
| **Redis (ElastiCache)** | Sub-ms latency for replay hot path; cache-aside avoids cache invalidation complexity. |
| **SHA-256** | Collision resistance (2^128 birthday bound); hardware-accelerated on modern CPUs. |
| **UUIDv7/ULID** | Time-ordered + entropy; client-generated; no coordination needed. |
| **zstd compression** | 3-4x compression on JSON responses; fast (500MB/s+); low CPU. |
| **Library + Gateway** | Library for low-latency in-process; Gateway for polyglot/legacy services. |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: First Request Execution (Step-by-Step)
```mermaid
sequenceDiagram
    participant Client
    participant MW as Middleware
    participant Cache as Redis
    participant Store as DynamoDB
    participant DS as Downstream Service
    participant Ext as External Provider

    Client->>MW: POST /payments (Key: K, Body: B)
    MW->>MW: hash = SHA256(canonicalize(B))
    MW->>Cache: GET principal#K
    Cache-->>MW: MISS
    MW->>Store: GetItem(principal#K)
    Store-->>MW: NOT_FOUND
    MW->>Store: PutItem(principal#K, IN_PROGRESS, hash, ttl) [Condition: not_exists]
    alt Condition Failed (Concurrent First Request)
        Store-->>MW: ConditionalCheckFailedException
        MW-->>Client: 409 Conflict, Retry-After: 1
    else Success
        MW->>DS: Forward Request (Key: K)
        DS->>Ext: Call Provider (Key: K)
        Ext-->>DS: Provider Response
        DS-->>MW: Response (Status, Headers, Body)
        MW->>MW: Compress Body (zstd)
        MW->>Store: UpdateItem(principal#K, COMPLETED, Response, completed_at) [Condition: status=IN_PROGRESS]
        MW->>Cache: SETEX principal#K 300s Response
        MW-->>Client: 200 OK (Replay: false)
    end
```

### Concurrency Handling
| Scenario | Mechanism | Outcome |
|----------|-----------|---------|
| **Two first requests simultaneously** | DynamoDB `ConditionExpression: attribute_not_exists(pk)` | One succeeds (writes `IN_PROGRESS`); other gets `ConditionalCheckFailedException` → returns `409 Conflict` + `Retry-After`. |
| **Retry arrives while first is IN_PROGRESS** | Store read returns `status=IN_PROGRESS` | Middleware returns `409 Conflict` + `Retry-After: 1` (configurable). Client backs off and retries. |
| **Retry arrives after completion** | Store read returns `status=COMPLETED` + matching hash | Middleware returns stored response with `Idempotency-Replay: true`. |
| **Retry with different body (client bug)** | Store read returns `COMPLETED` but `body_hash` mismatch | Middleware returns `409 Conflict` with `idempotency_key_reused` error. |

### Consistency Model
- **Strong consistency (linearizable)** for the **key check-and-set** operation. DynamoDB conditional writes provide this natively.
- **Read-after-write consistency** for the same key: `GetItem` after successful `PutItem`/`UpdateItem` sees the latest version (DynamoDB strongly consistent reads).
- **Eventual consistency** for **cache (Redis)**: 5-min TTL means a replay *might* hit cache with stale data if the store update hasn't propagated — but since the store is the source of truth and cache is only populated *after* store write, this window is <10ms (network RTT). Cache miss falls back to store.
- **Cross-region**: Single-region primary. Async replication to secondary region for DR (RPO ~1s via DynamoDB Global Tables or CDC). Not active-active (would require distributed consensus on key reservation).

### Caching Strategy
| Layer | Purpose | TTL | Invalidation |
|-------|---------|-----|--------------|
| **L2 Cache (Redis)** | Fast replay for recent keys (high temporal locality: retries happen within seconds). | 5 min (300s) | Passive (TTL expiry). No active invalidation needed — store is source of truth. |
| **DynamoDB** | Source of truth; durable, linearizable. | 24h (configurable) | Native TTL (automatic, free). |

**Why not write-through cache?** Write-through adds latency to the critical path (first request). Cache-aside on replay (read-heavy) is optimal: first request writes to store only; replays read from cache (95%+ hit rate for retries within 5 min).

### Asynchronous Processing
- **No async queue in the middleware critical path** — the middleware is synchronous by design (client waits for response).
- **Downstream service** may use async patterns internally (Saga, outbox, event streaming) — the middleware is agnostic.
- **Cleanup** is the only async operation: DynamoDB TTL runs as a managed background process (no Lambda/cron needed).
- **Metrics emission**: Fire-and-forget to CloudWatch / DataDog (non-blocking, buffered).

### Failure Scenarios & Recovery

| Failure Point | Detection | Recovery | Data Loss Risk |
|---------------|-----------|----------|----------------|
| **Client timeout before request reaches middleware** | Client retries with same key | Middleware processes as first request (key not found) | None |
| **Middleware crashes after downstream call, before store update** | Client retries; store has `IN_PROGRESS` | Retry gets `409 Conflict` (IN_PROGRESS); original request completes in background? **No** — process crashed. **Gap!** | **Yes** — downstream executed, key stuck `IN_PROGRESS`. |
| **Middleware crashes after store update (COMPLETED), before client response** | Client retries; store has `COMPLETED` | Replay returns stored response | None |
| **Downstream service crashes mid-execution** | Middleware gets error/timeout | Depends on `FailureMode`: `REPLAY_FAILURE` stores error; `RETRY_ON_FAILURE` deletes key for retry. | None (if `RETRY_ON_FAILURE`) or error replayed (if `REPLAY_FAILURE`). |
| **External provider (Stripe) succeeds, middleware crashes before store update** | Client retries; store has `IN_PROGRESS` | **Gap!** Same as middleware crash after downstream. | **Yes** — double charge risk if provider not idempotent. |
| **DynamoDB unavailable** | Middleware gets `ServiceUnavailable` | **Fail-open** (pass through, log warning) or **Fail-closed** (return 503) — configurable. | Fail-open: duplicates possible. Fail-closed: availability hit. |
| **Redis unavailable** | Middleware gets connection error | Bypass cache; read/write directly to DynamoDB. | None (cache is optimization only). |

#### Critical Gap: "Effect Before Record" (The Idempotency Pattern's Hard Problem)
From the grokking-system-design idempotency pattern: *If the effect (charge card) happens before the key is recorded, a crash causes double-execution on retry.*

**Three Fixes (per source material):**
1. **One Transaction** — Effect + key in same DB transaction. *Not possible here: downstream/external is separate.*
2. **Record First** — Write `IN_PROGRESS` key **before** calling downstream. **This is our design.** On retry, `IN_PROGRESS` is found → return `409` → client retries later. When original completes, it updates to `COMPLETED`.
3. **Pass Key Downstream** — Send same key to external provider (Stripe). **This is also our design.** Provider deduplicates independently.

**Residual Risk**: Middleware crashes *after* downstream returns success but *before* `UpdateItem(COMPLETED)`.
- **Mitigation**: Downstream **must be idempotent** or accept the pass-through key. If downstream uses the key for its own deduplication (e.g., writes to its own DB with unique constraint on key), the effect is protected.
- **Recovery Job**: Periodic scan for `IN_PROGRESS` keys older than `max_execution_time` (e.g., 30s). For each: call downstream *status check* API (if available) or external provider to determine actual outcome, then update key to `COMPLETED`/`FAILED`. This is the "reconciliation" pattern from the payment system design.

### Bottleneck Analysis
| Bottleneck | Cause | Mitigation |
|------------|-------|------------|
| **DynamoDB write latency (p99 ~10-20ms)** | Conditional `PutItem` on first request. | Acceptable (adds <20ms). Use DynamoDB Accelerator (DAX) for read-heavy replays if needed. |
| **Hot partition on single principal** | One merchant > 10k RPS. | Add random shard suffix to partition key: `merchant_42#shard_7#key`. |
| **Redis memory pressure** | Too many hot keys cached. | 5-min TTL auto-evicts; `maxmemory-policy allkeys-lru` as safety. |
| **Large response bodies** | File upload confirmations, bulk API responses. | zstd compression; enforce max response size (configurable, default 100KB); truncate/store in S3 for huge responses. |
| **Cleanup backlog** | TTL deletion lag (DynamoDB TTL is best-effort, can lag hours). | Monitor `TTLDeletedItemCount`; if backlog > 1M, run manual `Scan + Delete` job (rare). |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
| Layer | Scaling Mechanism |
|-------|-------------------|
| **Middleware (Library)** | Stateless; scales with service replicas (ECS tasks, Lambda concurrency, Kubernetes pods). No coordination needed. |
| **Middleware (Gateway)** | Envoy/NGINX replicas behind ALB; Lua filter is stateless. |
| **Redis (ElastiCache)** | Cluster mode: hash slots across shards; add shards for throughput. Read replicas for read scaling. |
| **DynamoDB** | On-demand: automatic partitioning; no manual scaling. Provisioned: auto-scaling policies on `ConsumedWriteCapacityUnits`. |
| **Downstream Service** | Independent scaling; middleware adds no coupling. |

### Load Balancing
- **Client → Middleware**: Standard ALB / NLB / Service Mesh (Envoy sidecar).
- **Middleware → Redis**: Client-side sharding (Redis Cluster) or proxy (Twemproxy/Envoy).
- **Middleware → DynamoDB**: AWS SDK handles endpoint routing; adaptive retry with exponential backoff.

### Fault Tolerance
| Component | Redundancy | Failover |
|-----------|------------|----------|
| **Middleware** | Multiple replicas (stateless) | Immediate (LB health checks). |
| **Redis** | ElastiCache Cluster: primary + 1-2 replicas per shard; Multi-AZ. | Automatic (DNS flip, <30s). |
| **DynamoDB** | 3-AZ synchronous replication (managed). | Automatic (single-digit ms). |
| **Downstream** | Service-specific (multi-AZ deployment). | Service-specific. |

### Availability & Disaster Recovery
| Metric | Target | Strategy |
|--------|--------|----------|
| **RTO (Recovery Time Objective)** | < 5 min | Multi-AZ deployment; stateless middleware; DynamoDB multi-AZ; Redis Multi-AZ. |
| **RPO (Recovery Point Objective)** | < 1 s | DynamoDB synchronous 3-AZ replication; Redis synchronous replica (WAIT not used — async replica lag <100ms typical). |
| **DR Region** | Warm standby | DynamoDB Global Tables (active-active) or Point-in-Time Recovery (PITR) + cross-region replica. Middleware deployed in DR region (passive). |

### Performance Optimization
| Optimization | Impact |
|--------------|--------|
| **Connection pooling** | Reuse HTTP/Redis/DynamoDB connections; avoid handshake overhead. |
| **Request coalescing** | If multiple identical requests arrive simultaneously (rare), only one executes; others wait on `IN_PROGRESS` and get replayed response. |
| **Response compression (zstd)** | Reduces store size 3-4x; faster network transfer. |
| **Async cache populate** | Fire-and-forget `SETEX` after store write; doesn't block response. |
| **Fail-fast on missing key** | Return 400 immediately for mutating endpoints without key (configurable). |
| **DAX (DynamoDB Accelerator)** | Optional: microsecond reads for replay-heavy workloads; adds cost/complexity. |

---

## 9. Security & Data Protection

### Authentication & Authorization
- Middleware runs **after** authentication (API Gateway authorizer, JWT validation, mTLS).
- **Key scoping**: `pk = principal_id + "#" + idempotency_key` prevents cross-tenant key collisions.
- No authorization logic in middleware — downstream service enforces permissions.

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.2+ for all connections: Client→Middleware, Middleware→Redis, Middleware→DynamoDB, Middleware→Downstream. |
| **At Rest (DynamoDB)** | AWS-managed KMS key (SSE-KMS) — default encryption. |
| **At Rest (Redis)** | ElastiCache encryption at rest (KMS) + in-transit (TLS). |
| **Response Body** | Stored compressed; no additional encryption (TLS + SSE sufficient). PII in responses follows downstream service's data classification. |

### PII / Sensitive Data
- **Idempotency keys** are not PII (random UUIDs).
- **Request/response bodies** may contain PII (payment details, addresses). 
  - **Mitigation**: Configurable field-level redaction before storage (e.g., mask `card_number`, `ssn`). 
  - **Alternative**: Store only response *metadata* (status, headers, body hash) and fetch full response from downstream on replay (adds latency). Default: store full compressed response; document PII handling.

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **Key exhaustion (DoS)** | Rate limit key creation per principal (separate rate limiter middleware). |
| **Large response storage** | Max response size limit (default 100KB); truncate or reject. |
| **Long-running IN_PROGRESS** | Max execution timeout (configurable, default 30s); reconciliation job cleans stuck keys. |
| **Key enumeration** | Keys are UUIDv7 (unguessable); no list API. |

### Audit Logging
- **Every key operation** logged to structured log (JSON): `key_created`, `key_replayed`, `key_collision`, `key_failed`, `key_expired`.
- Fields: `principal_id`, `idempotency_key` (hashed in logs), `status`, `latency_ms`, `cache_hit`, `error_code`.
- **Immutable audit trail**: CloudWatch Logs → S3 (via Firehose) → Athena/Glue for compliance queries.
- **Retention**: 90 days hot, 7 years cold (compliance).

---

## 10. Observability & Operations

### Metrics (Prometheus / CloudWatch)
| Metric | Type | Labels | Alert Threshold |
|--------|------|--------|-----------------|
| `idempotency_requests_total` | Counter | `result` (hit, miss, collision, error), `principal_id` | — |
| `idempotency_latency_ms` | Histogram | `phase` (cache, store, downstream), `result` | p99 > 100ms |
| `idempotency_store_errors_total` | Counter | `operation` (get, put, update), `error_code` | > 1% of requests |
| `idempotency_cache_hit_ratio` | Gauge | — | < 90% (for replays) |
| `idempotency_in_progress_count` | Gauge | `principal_id` | > 1000 (stuck requests) |
| `idempotency_ttl_deleted_total` | Counter | — | Backlog > 1M items |
| `idempotency_response_size_bytes` | Histogram | — | p99 > 100KB |

### Logging
- **Structured JSON logs** with correlation ID (`x-request-id` passed through).
- **Sample rate**: 100% for errors/collisions; 10% for successful replays; 1% for first-request success (high volume).
- **Log fields**: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `principal_id`, `key_hash` (SHA-256 of key, not raw), `result`, `latency_ms`, `cache_hit`, `response_size`.

### Distributed Tracing
- **W3C TraceContext** propagation: `traceparent`, `tracestate` headers passed through middleware.
- **Spans**: `middleware.check_cache`, `middleware.check_store`, `middleware.reserve_key`, `middleware.call_downstream`, `middleware.persist_result`, `middleware.populate_cache`.
- **Attributes**: `idempotency.key_hash`, `idempotency.result`, `idempotency.cache_hit`.
- **Backend**: AWS X-Ray / Jaeger / Tempo.

### Alerting
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `IdempotencyStoreHighErrorRate` | `rate(errors[5m]) > 0.01` | Critical | Check DynamoDB throttling, capacity, network. |
| `IdempotencyCacheHitRatioLow` | `hit_ratio < 0.9` for 10m | Warning | Check Redis memory, eviction, TTL. |
| `IdempotencyStuckInProgress` | `in_progress_count > 1000` for 5m | Critical | Run reconciliation job; check downstream health. |
| `IdempotencyTTLBacklog` | `ttl_deleted_backlog > 1M` | Warning | Manual cleanup scan; check DynamoDB TTL health. |
| `IdempotencyLatencyP99High` | `p99_latency > 200ms` for 5m | Warning | Check downstream latency, DynamoDB hot partitions. |

### Operational Recovery
| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **DynamoDB throttling** | `ConsumedWriteCapacityUnits` near limit; `ThrottledRequests` metric. | Switch to on-demand; add partition key entropy; retry with backoff. |
| **Redis OOM / eviction** | `EvictedKeys` spike; `UsedMemory` > 90%. | Increase node size; reduce cache TTL; enable `allkeys-lru`. |
| **Stuck IN_PROGRESS keys** | `in_progress_count` alert; reconciliation job finds keys > 30s old. | Run reconciliation: query downstream/external for status; update key. |
| **Key collision spike** | `collision` errors > baseline. | Client bug — notify client team; add client-side validation. |
| **Fail-open mode activated** | `store_unavailable` errors; middleware bypassing store. | Investigate DynamoDB health; fail-open is temporary safety valve. |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions
| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **DynamoDB as primary store** | Native TTL, conditional writes, on-demand scaling, managed, cost-effective at TB scale. | PostgreSQL (no native TTL, write throughput limit), Cassandra (operational complexity), Redis only (memory cost, no durability guarantee). |
| **Record-first (IN_PROGRESS) pattern** | Prevents "effect before record" gap; aligns with grokking-system-design idempotency pattern. | Optimistic (execute first, record after) — risks double-execution on crash. |
| **Pass key downstream** | External providers (Stripe) deduplicate independently; closes gap if middleware crashes after downstream. | Not passing key — relies solely on middleware durability (risky). |
| **Cache-aside Redis (5-min TTL)** | Optimizes replay latency; no invalidation complexity; retries cluster in time. | Write-through (adds latency to first request), no cache (higher DynamoDB read cost). |
| **FailureMode: REPLAY_FAILURE default** | Predictable: client sees same error on retry; simpler mental model. | RETRY_ON_FAILURE — useful for transient downstream errors; configurable per endpoint. |
| **Key scoped to principal** | Prevents cross-tenant collisions; no global key namespace needed. | Global keys — requires longer keys, coordination. |
| **SHA-256 body hash** | Collision-resistant; detects client bugs (key reuse with different body). | No hash (risk silent corruption), MD5 (broken), SHA-1 (deprecated). |
| **zstd compression** | 3-4x size reduction; fast; low CPU. | gzip (slower), snappy (less compression), none (higher storage cost). |
| **Library + Gateway deployment** | Library for performance-critical services; Gateway for polyglot/legacy. | Library only (excludes non-supported languages), Gateway only (adds network hop). |

### Alternatives Considered & Rejected
| Alternative | Why Rejected |
|-------------|--------------|
| **PostgreSQL with `pg_cron` cleanup** | Write throughput ~10k RPS insufficient; TTL cleanup requires partitioning or cron jobs; operational burden. |
| **Redis only (no DynamoDB)** | Memory cost ~$2K/mo for 1.7TB; no durability guarantee (AOF/RDB can lose data); not suitable for financial audit trail. |
| **Cassandra/ScyllaDB** | Operational complexity; no native TTL as convenient as DynamoDB; overkill for key-value workload. |
| **Kafka as store** | Not a key-value store; retention by time only; no conditional writes; high latency for point lookups. |
| **Client-side only (no middleware)** | Clients cannot coordinate; no enforcement; each service reimplements. |
| **Service mesh (Envoy) filter only** | Adds network hop for every request; Lua/Wasmtime latency higher than in-process library. |
| **Optimistic concurrency (version vectors)** | Overkill; single-writer per key (client) makes conditional write simpler. |

### Bottlenecks & Limitations
1. **DynamoDB conditional write latency** — adds 5-20ms to first request. Acceptable for most APIs; use DAX if sub-ms needed.
2. **Single-region primary** — cross-region latency for global deployments. Mitigation: deploy middleware + store per region; keys scoped to region + principal.
3. **Large response storage** — 100KB limit may truncate bulk responses. Mitigation: store large bodies in S3, keep reference in DynamoDB.
4. **Reconciliation job complexity** — requires downstream status API or external provider query. Not all downstreams support this.
5. **Clock skew** — TTL expiry depends on server time. DynamoDB TTL uses server time; NTP sync required (AWS managed).

### Future Improvements
| Improvement | Effort | Value |
|-------------|--------|-------|
| **Multi-region active-active** | High | Global low-latency; requires CRDT or consensus for key reservation. |
| **gRPC native interceptor** | Medium | First-class gRPC support; metadata-based key passing. |
| **Adaptive TTL** | Medium | Extend TTL for keys with recent replays; shorten for one-shot keys. |
| **Response streaming support** | High | Handle streaming responses (SSE, gRPC streaming) — store chunks or replay via proxy. |
| **Key hierarchy (batch idempotency)** | Medium | Support `Idempotency-Key: batch_123:item_456` for bulk operations. |
| **WASM plugin for Gateway** | Medium | Portable gateway filter (Envoy, NGINX, API Gateway) without Lua. |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **DynamoDB + Redis two-tier storage** — DynamoDB for durability, linearizable conditional writes, native TTL; Redis for sub-ms replay latency on hot keys.
2. **Record-first (`IN_PROGRESS`) pattern** — Write key before downstream call to eliminate "effect before record" gap; aligns with idempotency pattern best practice.
3. **Pass-through key to downstream/external** — Defense in depth: external providers (Stripe) deduplicate independently; survives middleware crash after downstream success.
4. **Principal-scoped keys + SHA-256 body hash** — Prevents cross-tenant collisions; detects client bugs (key reuse with different payload).
5. **Configurable failure modes (`REPLAY_FAILURE` vs `RETRY_ON_FAILURE`)** — Covers both "predictable replay" and "transient error recovery" use cases.

### Biggest Technical Challenges
1. **The "effect before record" gap** — Solved by record-first + pass-through key + reconciliation job for stuck `IN_PROGRESS` keys.
2. **Exactly-once semantics across process boundaries** — Achieved by at-least-once delivery + idempotent processing (middleware + downstream + external provider all deduplicate on same key).
3. **Storage cost at scale** — 1.7 TB/day at 24h TTL; solved by DynamoDB on-demand + TTL + zstd compression (3-4x reduction).
4. **Hot partition risk for large principals** — Solved by adding random shard suffix to partition key.
5. **Cache consistency without invalidation** — Solved by short TTL (5 min) cache-aside; store is source of truth; cache miss falls back to store.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Latency** | Strong consistency (linearizable conditional writes) | ~10-20ms added latency on first request |
| **Durability vs Cost** | DynamoDB (managed, durable) | Higher cost than self-managed Redis/PostgreSQL |
| **Simplicity vs Flexibility** | Two failure modes (configurable) | More config surface; `RETRY_ON_FAILURE` adds complexity |
| **Generality vs Optimization** | Library + Gateway deployment | Two codebases to maintain; Gateway adds network hop |

### Potential Follow-up Questions
1. **How would you handle multi-region active-active?** — DynamoDB Global Tables with last-writer-wins on `IN_PROGRESS` reservation; or per-region key namespace with async reconciliation.
2. **What if the downstream service doesn't support idempotency keys?** — Middleware must guarantee at-most-once to downstream: use distributed lock (Redis SET NX) around downstream call, or make downstream call idempotent via its own DB unique constraint.
3. **How do you handle very large responses (e.g., file download)?** — Store response in S3; keep S3 reference + metadata in DynamoDB; replay returns presigned URL.
4. **What if the client sends a key but the request is read-only (GET)?** — Middleware skips idempotency for safe methods (configurable `ExcludedMethods`); GET is naturally idempotent.
5. **How do you test the middleware?** — Chaos testing: kill middleware process at each step (after downstream, before store update); verify reconciliation recovers. Load test: 100k RPS with 5% retry rate; verify no double-execution.
6. **Can this work for async message consumers (Kafka/SQS)?** — Different pattern: consumer stores `message_id` (or `idempotency_key` in message header) in same store; processes message; commits offset only after store write. Middleware library can be reused; deployment differs.

---

*Generated following Generic_format.md template. Sources: Generic_format.md, system-design-explainer/docs/NOTES.md (idempotency keys pattern), grokking-system-design/patterns/idempotency.md, grokking-system-design/patterns/distributed-transactions.md, awesome-system-design/solutions/payment-system.md, awesome-system-design/patterns/contention.md, system-design-primer/README.md (Database, Cache, Asynchronism, CAP, Consistency patterns).*