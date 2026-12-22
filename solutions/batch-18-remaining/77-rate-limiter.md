# System Design: Rate Limiter

## 1. Problem Understanding

### Problem Statement
Design a distributed rate limiter that enforces configurable request limits per client (identified by user ID, API key, or IP address) across a fleet of API servers. The system must handle 1M requests per second with sub-10ms latency per check, return standard rate limit headers (429 with `Retry-After`, `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`), and support dynamic rule updates without service restart.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Client identification** | Support multiple identifiers: user ID (authenticated), API key (programmatic), IP address (anonymous). Hybrid approach: prefer user ID > API key > IP. |
| **Rate limit granularity** | Per-client, per-endpoint, per-time-window. Rules configurable at runtime. |
| **Algorithm choice** | Token bucket (allows controlled bursts, memory-efficient: 2 numbers per client). Sliding window counter as alternative for stricter limits. |
| **Deployment model** | Embedded in API Gateway (sidecar or middleware) — not a separate service, to avoid extra network hop. |
| **Consistency vs availability** | Availability > consistency. Fail-open for most endpoints (allow traffic if Redis down), fail-closed for auth-sensitive endpoints (login, password reset). |
| **Rule propagation** | Rules stored in etcd/Consul, pushed to gateways via watch mechanism. |
| **Scale targets** | 100M DAU, 1M RPS peak, 50K RPS per Redis instance → 20 Redis shards. |

### Scope & Assumptions
- **In scope**: Distributed token bucket rate limiting, rule management, metrics, admin API, multi-region deployment.
- **Out of scope**: Client-side rate limiting, DDoS protection at network layer (WAF), billing/quota enforcement (separate system), WebSocket rate limiting (different protocol).

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **API Client** | Mobile app, web frontend, third-party integrations — sends requests, receives 429 when limited. |
| **API Gateway** | Entry point; hosts rate limiter middleware; enforces limits before forwarding to backend. |
| **Platform Admin** | Configures rate limit rules, views dashboards, manages tiered quotas. |
| **Backend Services** | Receive only allowed requests; unaware of rate limiting logic. |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Identify client by user ID, API key, or IP address (with precedence) | P0 |
| FR2 | Enforce configurable limits: requests per time window (e.g., 1000 req/min) | P0 |
| FR3 | Support burst allowance via token bucket (bucket size + refill rate) | P0 |
| FR4 | Return HTTP 429 with standard headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, `Retry-After` | P0 |
| FR5 | Dynamic rule updates without gateway restart (push from config store) | P1 |
| FR6 | Per-endpoint and per-client-tier rule differentiation | P1 |
| FR7 | Admin API for rule CRUD, metrics query, manual reset | P1 |
| FR8 | Distributed enforcement across multiple gateway instances | P0 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Latency**: Rate limit check adds ≤ 10ms p99 to request path | ≤ 10ms p99 |
| NFR2 | **Throughput**: Support 1M RPS globally | 1M RPS |
| NFR3 | **Availability**: 99.99% (fail-open for non-auth endpoints) | 99.99% |
| NFR4 | **Scalability**: Horizontal scaling of gateway + Redis shards | Linear |
| NFR5 | **Consistency**: Eventual consistency for rule propagation (< 1s); strong consistency for counter updates (atomic Lua) | Eventual/Strong |
| NFR6 | **Fault tolerance**: Redis node failure → rebalance via consistent hashing; gateway failure → LB removes from pool | Auto-recover |
| NFR7 | **Memory efficiency**: ≤ 200 bytes per active client in Redis | ~200 bytes |

### Out of Scope
- Client-side rate limiting libraries
- Network-layer DDoS mitigation (AWS Shield, Cloudflare)
- Billing/quota management for paid tiers (separate entitlement service)
- WebSocket/gRPC streaming rate limiting (different semantics)
- Machine learning-based anomaly detection

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **DAU** | 100M | Given |
| **MAU** | 300M | ~3x DAU typical |
| **Peak RPS** | 1,000,000 | Given |
| **Average RPS** | 100,000 | 10:1 peak:avg ratio |
| **Concurrent clients** | 10M | 10% of DAU active at peak |
| **Rules in system** | 10,000 | Per-tier + per-endpoint + custom |

### Read / Write Ratio
- **Read (check)**: 1M RPS — every request checks rate limit
- **Write (counter update)**: ~1M RPS — every allowed request updates bucket
- **Rule reads**: 10K RPS — gateways poll/watch config (cached locally)
- **Admin writes**: < 100/day — rule changes are rare
- **Ratio**: ~10,000:1 read-heavy for counters; rule config is read-mostly

### Storage Estimation
| Entity | Count | Size/Entry | Total |
|--------|-------|------------|-------|
| **Active token buckets** | 10M (concurrent clients) | 200 bytes (key + tokens + last_refill + TTL) | ~2 GB |
| **Rate limit rules** | 10K | 1 KB (JSON config) | ~10 MB |
| **Metrics (1hr granularity)** | 1M clients × 24 × 30 | 100 bytes | ~72 GB/month |
| **Audit logs** | 1M events/day | 500 bytes | ~15 GB/month |
| **Total (hot)** | | | **~2.5 GB** (Redis) |
| **Total (cold)** | | | **~100 GB/month** (S3/ClickHouse) |

**Key observation**: Hot working set fits in Redis memory (2.5 GB << typical 64-128 GB instance). Use Redis Cluster with 20 shards.

### Bandwidth Estimation
- **Inbound (client → gateway)**: 1M RPS × 1 KB avg request = **1 GB/s** (8 Gbps)
- **Outbound (gateway → Redis)**: 1M RPS × 200 bytes (Lua script + response) = **200 MB/s** (1.6 Gbps)
- **Rule propagation**: 10K rules × 1 KB × 20 gateways = **200 MB** per config change (negligible)
- **Metrics egress**: 1M RPS × 100 bytes = **100 MB/s** to monitoring pipeline

### Key Observations Influencing Architecture
1. **Latency budget is tight (10ms)** → Rate limiter must run in API Gateway (same process or sidecar), not as separate service. Redis round-trip must be < 2ms (local AZ).
2. **1M RPS / 50K per Redis** → 20 shards minimum; use consistent hashing for client affinity.
3. **Race conditions at scale** → Atomic Lua scripts in Redis for check-and-update.
4. **Fail-open default** → If Redis unavailable, allow request (except auth endpoints) to avoid cascading failure.
5. **Rule changes are rare** → Push-based config (etcd watch) with local cache in gateway.

---

## 4. API Design

### API Endpoints

#### Internal (Gateway-internal) Interface
```
POST /_internal/rate-limit/check
```
**Request:**
```json
{
  "client_id": "user:12345",
  "identifier_type": "USER_ID",  // USER_ID | API_KEY | IP
  "endpoint": "/api/v1/posts",
  "method": "POST",
  "cost": 1  // tokens to consume (default 1)
}
```

**Response (Allowed):**
```json
{
  "allowed": true,
  "remaining": 999,
  "reset_time": 1704067200,
  "limit": 1000,
  "retry_after": null
}
```

**Response (Rate Limited):**
```json
{
  "allowed": false,
  "remaining": 0,
  "reset_time": 1704067200,
  "limit": 1000,
  "retry_after": 45
}
```

#### Admin API (External)
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/admin/v1/rules` | Create rate limit rule |
| `GET` | `/admin/v1/rules` | List rules (paginated, filterable) |
| `GET` | `/admin/v1/rules/{rule_id}` | Get rule details |
| `PUT` | `/admin/v1/rules/{rule_id}` | Update rule |
| `DELETE` | `/admin/v1/rules/{rule_id}` | Delete rule |
| `POST` | `/admin/v1/rules/{rule_id}/reset` | Reset counters for a rule |
| `GET` | `/admin/v1/metrics/client/{client_id}` | Get client's current usage |
| `GET` | `/admin/v1/metrics/rule/{rule_id}` | Get rule-level aggregates |
| `GET` | `/admin/v1/health` | Health check (Redis connectivity, config sync) |

#### Rule Configuration Schema
```json
{
  "rule_id": "rl_posts_create",
  "name": "Posts Create Limit",
  "matcher": {
    "endpoint": "/api/v1/posts",
    "methods": ["POST"],
    "client_tiers": ["free", "pro", "enterprise"]
  },
  "limits": [
    { "tier": "free", "max_requests": 100, "window_seconds": 60, "burst": 20 },
    { "tier": "pro", "max_requests": 1000, "window_seconds": 60, "burst": 200 },
    { "tier": "enterprise", "max_requests": 10000, "window_seconds": 60, "burst": 2000 }
  ],
  "algorithm": "TOKEN_BUCKET",
  "fail_open": true,
  "enabled": true,
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T10:30:00Z"
}
```

### Authentication / Authorization
- **Admin API**: mTLS + JWT with `admin:rate-limiter` scope
- **Internal API**: Mutual TLS between gateway instances; no auth needed (trusted network)
- **Client identification**: Extracted from JWT `sub` claim, `X-API-Key` header, or `X-Forwarded-For` (validated by gateway auth layer)

### Pagination / Filtering
- `GET /admin/v1/rules?page=1&page_size=50&tier=free&enabled=true`
- Cursor-based pagination for large rule sets

### Idempotency
- Rule creation: Client provides `idempotency_key`; server deduplicates for 24hrs
- Counter reset: Idempotent by design (set to zero)

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| `400` | Invalid rule schema, missing required fields | No |
| `401` | Invalid/missing admin token | No |
| `403` | Insufficient scope | No |
| `404` | Rule not found | No |
| `409` | Rule ID conflict (idempotency key reuse with different payload) | No |
| `429` | Admin API rate limited | Yes (Retry-After) |
| `500` | Internal error (Redis, etcd) | Yes |
| `503` | Rate limiter degraded (fail-open active) | Yes |

---

## 5. Data Model & Database Design

### Core Entities

#### 1. Token Bucket (Hot Path — Redis)
| Field | Type | Description |
|-------|------|-------------|
| `key` | String | `rl:{rule_id}:{client_id}` (e.g., `rl:rl_posts_create:user:12345`) |
| `tokens` | Integer | Current tokens available (0 to bucket_size) |
| `last_refill_ts` | Integer (Unix ms) | Last time tokens were refilled |
| `bucket_size` | Integer | Max tokens (burst allowance) |
| `refill_rate` | Integer | Tokens added per second |
| `ttl` | Integer | Auto-expiry (window_seconds × 2) |

#### 2. Rate Limit Rule (Config — etcd + Gateway Cache)
| Field | Type | Description |
|-------|------|-------------|
| `rule_id` | String | Unique identifier (PK) |
| `name` | String | Human-readable name |
| `matcher` | JSON | Endpoint, methods, client tiers, custom conditions |
| `limits` | Array | Per-tier limit configs (max_requests, window_seconds, burst) |
| `algorithm` | Enum | `TOKEN_BUCKET` \| `SLIDING_WINDOW_COUNTER` |
| `fail_open` | Boolean | Allow on Redis failure (default: true) |
| `enabled` | Boolean | Toggle without deletion |
| `version` | Integer | Optimistic locking for updates |
| `created_at` | Timestamp | |
| `updated_at` | Timestamp | |

#### 3. Client Tier Mapping (Config — PostgreSQL + Redis Cache)
| Field | Type | Description |
|-------|------|-------------|
| `client_id` | String | User ID, API key hash, or IP |
| `tier` | Enum | `free` \| `pro` \| `enterprise` \| `custom` |
| `custom_limits` | JSON | Optional override (nullable) |
| `updated_at` | Timestamp | |

#### 4. Metrics / Analytics (Cold Path — ClickHouse / S3 + Athena)
| Field | Type | Description |
|-------|------|-------------|
| `timestamp` | DateTime | Hour bucket |
| `rule_id` | String | |
| `client_id` | String | Hashed for privacy |
| `tier` | String | |
| `allowed_count` | UInt64 | |
| `rejected_count` | UInt64 | |
| `p50_latency_ms` | Float | |
| `p99_latency_ms` | Float | |

#### 5. Audit Log (Append-only — S3 / CloudWatch Logs)
| Field | Type | Description |
|-------|------|-------------|
| `event_id` | UUID | |
| `timestamp` | DateTime | |
| `event_type` | Enum | `RULE_CREATED` \| `RULE_UPDATED` \| `RULE_DELETED` \| `COUNTER_RESET` \| `FAIL_OPEN_TRIGGERED` |
| `actor` | String | Admin user / system |
| `details` | JSON | Rule diff, affected clients, etc. |

### Database Selection Justification

| Data Type | Store | Rationale |
|-----------|-------|-----------|
| **Token buckets (counters)** | **Redis Cluster** | Sub-ms latency, atomic Lua scripts, TTL auto-expiry, 50K RPS/node, consistent hashing sharding |
| **Rate limit rules** | **etcd** (source of truth) + **Gateway in-memory cache** | Strong consistency for config, watch-based push, < 1s propagation, small data size |
| **Client tier mapping** | **PostgreSQL** (source) + **Redis cache** | Relational, ACID for tier changes, low write volume, cache for hot lookups |
| **Metrics / Analytics** | **ClickHouse** (or S3 + Athena) | Columnar, compression, fast aggregations, time-series optimized |
| **Audit logs** | **S3** (via Firehose) + **CloudWatch Logs** | Immutable, cheap, queryable, compliance-ready |

### Schema Design (Redis Keys)
```
# Token bucket (Hash)
rl:{rule_id}:{client_id} → {
  "tokens": 950,
  "last_refill_ts": 1704067200000,
  "bucket_size": 1000,
  "refill_rate": 16  # tokens/sec for 1000/min
}

# Rule config (String, cached in gateway memory)
config:rule:{rule_id} → JSON

# Client tier (String, cached)
client:tier:{client_id} → "pro"
```

### Indexing Strategy
- **Redis**: Key-based access only (O(1)). No secondary indexes needed.
- **PostgreSQL (client tiers)**: Primary key on `client_id`; index on `tier` for admin queries.
- **ClickHouse (metrics)**: Primary key `(timestamp, rule_id, tier)`; partition by month.

### Partitioning / Sharding
- **Redis Cluster**: 20 shards (1M RPS / 50K per shard). Consistent hashing on `client_id` for affinity.
  - Hash: `CRC32(client_id) % 16384` → slot → shard
  - Authenticated users: hash `user:{id}`
  - API keys: hash `apikey:{hash}`
  - Anonymous: hash `ip:{ip}`
- **etcd**: Single cluster (small data, strong consistency). Not sharded.
- **PostgreSQL**: Single primary + read replicas. Client tier table < 100M rows.
- **ClickHouse**: Partition by month; shard by `rule_id` hash for parallel queries.

### Data Lifecycle
| Data | Retention | Policy |
|------|-----------|--------|
| **Token buckets** | TTL = 2 × window_seconds | Auto-expiry in Redis (e.g., 120s for 60s window) |
| **Rules** | Indefinite | Soft delete (enabled=false); hard delete after 90 days |
| **Client tiers** | Indefinite | Updated on plan change |
| **Metrics (ClickHouse)** | 13 months | Monthly partitions; drop oldest |
| **Audit logs (S3)** | 7 years | Compliance; Glacier after 90 days |

---

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    subgraph Client["Clients"]
        Mobile[Mobile App]
        Web[Web Frontend]
        ThirdParty[3rd Party Integrations]
    end

    subgraph Edge["Edge Layer"]
        DNS[DNS / Route 53]
        CDN[CDN / CloudFront]
        WAF[WAF / Shield]
    end

    subgraph Gateway["API Gateway Layer"]
        GW1[Gateway Instance 1<br/>Rate Limiter Middleware]
        GW2[Gateway Instance 2<br/>Rate Limiter Middleware]
        GWN[Gateway Instance N<br/>Rate Limiter Middleware]
    end

    subgraph Config["Configuration"]
        Etcd[(etcd Cluster<br/>Rate Limit Rules)]
    end

    subgraph Cache["Distributed Cache"]
        Redis1[(Redis Shard 1)]
        Redis2[(Redis Shard 2)]
        RedisN[(Redis Shard N)]
    end

    subgraph Backend["Backend Services"]
        SVC1[Service A]
        SVC2[Service B]
        SVC3[Service C]
    end

    subgraph Data["Data & Analytics"]
        PG[(PostgreSQL<br/>Client Tiers)]
        CH[(ClickHouse<br/>Metrics)]
        S3[(S3<br/>Audit Logs)]
        CW[CloudWatch<br/>Logs/Metrics]
    end

    subgraph Admin["Admin Plane"]
        AdminAPI[Admin API]
        Dashboard[Admin Dashboard]
    end

    Mobile --> DNS
    Web --> DNS
    ThirdParty --> DNS
    DNS --> CDN
    CDN --> WAF
    WAF --> GW1
    WAF --> GW2
    WAF --> GWN

    GW1 --> Redis1
    GW1 --> Redis2
    GW1 --> RedisN
    GW2 --> Redis1
    GW2 --> Redis2
    GW2 --> RedisN
    GWN --> Redis1
    GWN --> Redis2
    GWN --> RedisN

    GW1 --> Etcd
    GW2 --> Etcd
    GWN --> Etcd

    GW1 --> SVC1
    GW1 --> SVC2
    GW1 --> SVC3
    GW2 --> SVC1
    GW2 --> SVC2
    GW2 --> SVC3
    GWN --> SVC1
    GWN --> SVC2
    GWN --> SVC3

    GW1 --> PG
    GW2 --> PG
    GWN --> PG

    AdminAPI --> Etcd
    AdminAPI --> PG
    AdminAPI --> Redis1
    Dashboard --> AdminAPI

    GW1 --> CH
    GW2 --> CH
    GWN --> CH
    GW1 --> S3
    GW2 --> S3
    GWN --> S3
    GW1 --> CW
    GW2 --> CW
    GWN --> CW
```

### Architecture Diagram (AWS-Specific)

```mermaid
graph TB
    subgraph Client["Clients"]
        Mobile[Mobile App]
        Web[Web Frontend]
        ThirdParty[3rd Party Integrations]
    end

    subgraph Edge["AWS Edge"]
        Route53[Route 53<br/>Latency-based Routing]
        CloudFront[CloudFront CDN<br/>Edge Caching + WAF]
        Shield[AWS Shield<br/>DDoS Protection]
    end

    subgraph Gateway["API Gateway Layer (EKS)"]
        ALB[Application Load Balancer<br/>Cross-zone LB]
        GW1[Gateway Pod 1<br/>Envoy + Rate Limiter Filter]
        GW2[Gateway Pod 2<br/>Envoy + Rate Limiter Filter]
        GWN[Gateway Pod N<br/>Envoy + Rate Limiter Filter]
        HPA[Horizontal Pod Autoscaler<br/>CPU + Custom RPS Metric]
    end

    subgraph Config["Configuration (Managed)"]
        Etcd[etcd on EKS<br/>or AWS AppConfig]
        Secrets[Secrets Manager<br/>Redis Auth, TLS Certs]
    end

    subgraph Cache["ElastiCache Redis Cluster"]
        RedisPrimary[Primary Shard 1-20<br/>Cluster Mode Enabled]
        RedisReplica[Read Replicas<br/>Multi-AZ]
    end

    subgraph Backend["Backend Services (EKS/ECS)"]
        SVC1[Service A]
        SVC2[Service B]
        SVC3[Service C]
    end

    subgraph Data["Data & Analytics"]
        RDS[(RDS PostgreSQL<br/>Multi-AZ<br/>Client Tiers)]
        Redshift[(Redshift / Athena<br/>Metrics Analytics)]
        S3Analytics[S3<br/>Metrics Parquet + Audit Logs]
        CW[CloudWatch<br/>Metrics, Logs, Alarms]
        XRay[X-Ray<br/>Distributed Tracing]
    end

    subgraph Admin["Admin Plane"]
        AdminAPI[Admin API<br/>Lambda + API Gateway]
        Dashboard[Admin Dashboard<br/>Amplify + CloudFront]
        EventBridge[EventBridge<br/>Rule Change Events]
    end

    Mobile --> Route53
    Web --> Route53
    ThirdParty --> Route53
    Route53 --> CloudFront
    CloudFront --> Shield
    Shield --> ALB
    ALB --> GW1
    ALB --> GW2
    ALB --> GWN

    GW1 --> RedisPrimary
    GW2 --> RedisPrimary
    GWN --> RedisPrimary

    GW1 --> Etcd
    GW2 --> Etcd
    GWN --> Etcd

    GW1 --> SVC1
    GW1 --> SVC2
    GW1 --> SVC3
    GW2 --> SVC1
    GW2 --> SVC2
    GW2 --> SVC3
    GWN --> SVC1
    GWN --> SVC2
    GWN --> SVC3

    GW1 --> RDS
    GW2 --> RDS
    GWN --> RDS

    AdminAPI --> Etcd
    AdminAPI --> RDS
    AdminAPI --> RedisPrimary
    Dashboard --> AdminAPI

    GW1 --> S3Analytics
    GW2 --> S3Analytics
    GWN --> S3Analytics
    GW1 --> CW
    GW2 --> CW
    GWN --> CW
    GW1 --> XRay
    GW2 --> XRay
    GWN --> XRay

    Etcd --> EventBridge
    EventBridge --> AdminAPI
    EventBridge --> GW1
    EventBridge --> GW2
    EventBridge --> GWN

    HPA --> GW1
    HPA --> GW2
    HPA --> GWN
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **Route 53** | DNS, latency-based routing, health checks | AWS Route 53 |
| **CloudFront** | TLS termination, edge caching, WAF integration | AWS CloudFront |
| **AWS Shield** | L3/L4 DDoS protection | AWS Shield Standard/Advanced |
| **ALB** | L7 load balancing, TLS, request routing | AWS ALB |
| **Gateway Pods** | Rate limiting enforcement, auth, routing | Envoy + Custom Lua/Go filter on EKS |
| **Rate Limiter Filter** | Token bucket check, header injection, fail-open logic | Embedded in Envoy (Go/Lua) |
| **ElastiCache Redis** | Token bucket storage, atomic ops via Lua | Redis Cluster (20 shards, Multi-AZ) |
| **etcd / AppConfig** | Rule configuration, watch-based push | etcd on EKS or AWS AppConfig |
| **RDS PostgreSQL** | Client tier mappings, rule metadata | RDS Multi-AZ |
| **Backend Services** | Business logic (unaware of rate limiting) | EKS/ECS/Fargate |
| **Admin API** | Rule CRUD, metrics, counter reset | Lambda + API Gateway |
| **EventBridge** | Rule change propagation to gateways | EventBridge |
| **CloudWatch / X-Ray** | Metrics, logs, traces, alarms | CloudWatch, X-Ray |
| **S3 / Redshift** | Long-term metrics storage, analytics | S3 + Athena/Redshift |

### Communication Patterns

| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| Client → Gateway | Synchronous | HTTPS/HTTP2 | < 100ms total |
| Gateway → Redis | Synchronous (pool) | Redis RESP3 (TCP) | < 2ms p99 |
| Gateway → etcd | Asynchronous (watch) | gRPC | < 1s propagation |
| Gateway → Backend | Synchronous | gRPC/HTTP | Service-dependent |
| Gateway → Metrics | Asynchronous (batch) | OTLP/HTTP | Fire-and-forget |
| Admin → etcd | Synchronous | gRPC | < 100ms |
| Rule change → Gateways | Event-driven | EventBridge → HTTP | < 1s |

### Request / Data Flow (Rate Limit Check)

```mermaid
sequenceDiagram
    participant Client
    participant ALB
    participant Gateway
    participant Redis
    participant Backend
    participant Metrics

    Client->>ALB: HTTPS Request
    ALB->>Gateway: Forward (with client identity headers)
    Gateway->>Gateway: Extract client_id, tier, rule_id
    Gateway->>Gateway: Check local rule cache (hit)
    alt Rule not in cache
        Gateway->>etcd: Fetch rule (rare)
        etcd-->>Gateway: Rule config
    end
    Gateway->>Redis: EVALSHA lua_script(key, cost, now)
    Note over Redis: Atomic: refill tokens, check, decrement
    Redis-->>Gateway: {allowed, remaining, reset_ts}
    alt Allowed
        Gateway->>Backend: Forward request
        Backend-->>Gateway: Response
        Gateway->>Client: 200 + RateLimit headers
    else Rate Limited
        Gateway->>Client: 429 + RateLimit headers + Retry-After
    end
    Gateway->>Metrics: Async emit (allowed/rejected, latency)
```

### Technology Choices Justification

| Choice | Alternatives Considered | Why Selected |
|--------|------------------------|--------------|
| **Token Bucket** | Fixed window, Sliding window log, Sliding window counter, Leaky bucket | Allows controlled bursts (real-world traffic), O(1) memory (2 ints), atomic Lua implementation, industry standard (Stripe, GitHub, Cloudflare) |
| **Redis Cluster** | Single Redis, Memcached, DynamoDB, Cassandra | Sub-ms latency, atomic Lua, TTL auto-expiry, 50K RPS/node, consistent hashing built-in, mature |
| **etcd for Config** | Consul, ZooKeeper, DynamoDB, S3+Polling | Strong consistency, watch mechanism for push, small data fits in memory, Kubernetes-native |
| **Gateway-embedded** | Sidecar (Envoy), Separate service, Library per service | Zero network hop, shared connection pool, consistent enforcement, single point of config |
| **Fail-open default** | Fail-closed, Circuit breaker | Availability > consistency for most endpoints; fail-closed only for auth-sensitive |
| **ElastiCache Redis** | Self-managed EC2, MemoryDB, DynamoDB | Managed, Multi-AZ, Cluster mode, Redis OSS compatible, cost-effective |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Token Bucket Check (Lua Script)

```lua
-- KEYS[1] = bucket key (e.g., "rl:rl_posts_create:user:12345")
-- ARGV[1] = cost (tokens to consume, default 1)
-- ARGV[2] = current_time_ms
-- ARGV[3] = bucket_size (max tokens)
-- ARGV[4] = refill_rate_per_sec (tokens/second)
-- ARGV[5] = ttl_seconds (auto-expiry)

local key = KEYS[1]
local cost = tonumber(ARGV[1])
local now = tonumber(ARGV[2])
local bucket_size = tonumber(ARGV[3])
local refill_rate = tonumber(ARGV[4])
local ttl = tonumber(ARGV[5])

-- Fetch current state
local bucket = redis.call('HMGET', key, 'tokens', 'last_refill_ts')
local tokens = tonumber(bucket[1])
local last_refill = tonumber(bucket[2])

-- Initialize if new
if tokens == nil then
    tokens = bucket_size
    last_refill = now
end

-- Calculate token refill
local elapsed_sec = (now - last_refill) / 1000.0
local refill = elapsed_sec * refill_rate
tokens = math.min(bucket_size, tokens + refill)

local allowed = false
local remaining = 0
local reset_time = 0

if tokens >= cost then
    allowed = true
    tokens = tokens - cost
    remaining = math.floor(tokens)
    -- Reset time: when bucket will be full again
    reset_time = now + math.ceil((bucket_size - tokens) / refill_rate * 1000)
else
    allowed = false
    remaining = 0
    -- Reset time: when enough tokens for one request
    reset_time = now + math.ceil((cost - tokens) / refill_rate * 1000)
end

-- Save updated state
redis.call('HMSET', key, 'tokens', tokens, 'last_refill_ts', now)
redis.call('EXPIRE', key, ttl)

return {allowed and 1 or 0, remaining, reset_time}
```

**Why Lua?** Executes atomically in Redis — no race condition between GET and SET. Single round-trip.

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Multiple gateways same client** | Redis atomic Lua script — single writer per key (Redis is single-threaded per shard) |
| **Hot key (viral client)** | Consistent hashing routes to same shard; Redis single-threaded processes sequentially. Mitigation: local token batching (gateway pre-fetches 10-100 tokens), or separate "celebrity" shard. |
| **Rule update during request** | Gateway uses cached rule version; Lua script reads bucket_size/refill_rate from ARGV (passed by gateway), not from Redis. Rule change takes effect on next request. |
| **Clock skew** | Use server-side timestamp (Gateway) passed to Lua; NTP-synced clocks. |

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **Counter check/update** | **Strong** (linearizable per key) | Atomic Lua in Redis; single-threaded per shard |
| **Rule propagation** | **Eventual** (< 1s) | etcd watch → EventBridge → Gateway cache refresh; brief window where gateways have stale rules (safe: over-enforcement only) |
| **Client tier lookup** | **Eventual** (cached, TTL 5min) | Tier changes rare; 5min staleness acceptable |
| **Metrics aggregation** | **Eventual** (async, batched) | Analytics tolerance for delay |

### Caching Strategy

| Cache | Location | TTL | Invalidation |
|-------|----------|-----|--------------|
| **Rate limit rules** | Gateway in-memory (LRU, 10K entries) | Until etcd watch event | Push via EventBridge (invalidate on change) |
| **Client tier** | Gateway in-memory + Redis | 5 min | TTL + explicit invalidate on tier change |
| **Lua script SHA** | Gateway memory | Process lifetime | Reload on script change (rare) |
| **Redis connections** | Gateway connection pool | Persistent | Pool manages lifecycle |

### Asynchronous Processing

```mermaid
graph LR
    Gateway[Gateway] -->|Batch every 1s / 10K events| Firehose[Kinesis Firehose]
    Firehose -->|Buffer / Compress / Partition| S3[S3 Raw Events<br/>Parquet / JSON]
    S3 -->|Glue Crawler| Athena[Athena / Redshift<br/>Analytics]
    S3 -->|Lambda| CW[CloudWatch Metrics<br/>Custom Dashboards]
    Gateway -->|OTLP| XRay[X-Ray Traces]
    Gateway -->|StatsD| CW2[CloudWatch<br/>Rate Limit Metrics]
```

- **Metrics emitted per request**: `rate_limit.check.duration`, `rate_limit.allowed`, `rate_limit.rejected`, `rate_limit.redis.latency`
- **Batch size**: 10K events or 1 second (whichever first)
- **Failure handling**: Local disk buffer (100MB) → retry with exponential backoff

### Failure Scenarios & Recovery

| Failure | Detection | Mitigation | Recovery |
|---------|-----------|------------|----------|
| **Redis node down** | Health check (pings), ALB target health | Cluster mode: automatic failover to replica; consistent hashing rebalances slots | ElastiCache auto-replaces node; slots rebalance |
| **Redis all shards down** | Circuit breaker (5 failures in 10s) | **Fail-open**: allow all requests (except auth endpoints); emit alert | Auto-recover when Redis healthy; circuit breaker half-open test |
| **etcd unavailable** | Watch disconnect, health endpoint | Gateways use cached rules (stale but functional); admin API returns 503 | etcd cluster self-heals; watch reconnects |
| **Gateway pod OOM/killed** | K8s liveness probe, ALB health check | ALB removes from pool; HPA spins replacement | Pod restarts, fetches rules from etcd, warms cache |
| **Network partition (AZ)** | ALB cross-zone health, Redis Multi-AZ | Traffic routed to healthy AZ; Redis replica promoted | AWS handles AZ recovery |
| **Rule config corruption** | Schema validation on write, version check | Reject invalid config; previous version remains active | Admin rolls back via version history |
| **Clock drift > 1s** | NTP offset monitoring | Use monotonic clock for elapsed; wall clock only for reset_time | Alert on drift; NTP sync |

### Bottleneck Analysis

| Bottleneck | Cause | Solution |
|------------|-------|----------|
| **Redis CPU (Lua execution)** | 1M RPS × Lua script = high CPU | Optimize script (minimize calls), use `EVALSHA`, pipeline non-rate-limit ops, scale shards |
| **Redis Network** | 1M RPS × 200 bytes = 200 MB/s per gateway | Connection pooling (100 conns/gateway), pipeline, keep-alive, colocate in same AZ |
| **Hot Key (single client)** | All requests to one Redis shard | Local token batching (gateway takes 100 tokens, spends locally), or dedicated shard for top clients |
| **Rule Propagation Latency** | etcd → EventBridge → Gateway | Direct etcd watch from gateway (bypass EventBridge for critical rules) |
| **Gateway CPU (Lua parsing)** | Parsing script per request | `EVALSHA` (cached script), compile once at startup |
| **Metrics Backpressure** | Traffic spike overwhelms Firehose | Local buffer, drop non-critical metrics (sample 10%) under pressure |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **Gateway Pods** | HPA: CPU > 70%, custom metric `rps_per_pod > 5000` | RPS, latency |
| **Redis Shards** | Add shards (rebalance slots); max 500 shards | RPS per shard > 40K, memory > 70% |
| **etcd** | Vertical (larger instances); 3-5 nodes fixed | Not a bottleneck (small data) |
| **RDS** | Read replicas for tier lookups; vertical for primary | CPU, connections |
| **Admin API** | Lambda auto-scales | Request volume |

### Load Balancing
- **ALB**: Round-robin with least outstanding requests; cross-zone enabled
- **Gateway → Redis**: Client-side consistent hashing (CRC32) — each gateway computes shard locally, no proxy
- **Sticky sessions**: Not needed (stateless gateway); Redis affinity via key hashing

### Fault Tolerance
- **Gateway**: Multi-AZ deployment (min 3 AZs); pod disruption budget (max 25% unavailable)
- **Redis**: ElastiCache Cluster Mode + Multi-AZ (auto-failover < 30s)
- **etcd**: 5-node cluster across 3 AZs; quorum = 3
- **RDS**: Multi-AZ (synchronous standby); read replicas in 2 AZs
- **Circuit Breaker**: Gateway → Redis (fail-open after 5 errors/10s); Gateway → etcd (serve stale cache)

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 5 min | Multi-AZ, auto-failover, pre-warmed capacity |
| **RPO (Recovery Point Objective)** | < 1 sec (counters) | Redis AOF every 1 sec; rules in etcd (strong consistency) |
| **Multi-Region** | Active-active | Global Redis (Redis Enterprise) or per-region clusters with async replication; Route 53 latency routing |
| **Backup** | Daily snapshots | ElastiCache snapshots, RDS automated backups, etcd snapshots |

### Performance Optimization
| Technique | Impact |
|-----------|--------|
| **Connection Pooling** | 100 persistent TCP conns/gateway to Redis; avoids handshake overhead |
| **Lua Script Caching** | `EVALSHA` — script loaded once, referenced by SHA |
| **Pipeline Non-Critical Ops** | Metrics, logs batched separately |
| **Local Token Batching** | Gateway fetches 100 tokens, serves 100 requests locally (reduces Redis RPS 100x for hot clients) |
| **Rule Cache Warmup** | On startup, fetch all rules from etcd before serving traffic |
| **JIT Compilation** | LuaJIT in Redis (default) |
| **Compression** | Snappy for metrics batches to Firehose |

---

## 9. Security & Data Protection

### Authentication
- **Client → Gateway**: JWT (RS256) validated at gateway; `sub` claim → user ID
- **API Key**: `X-API-Key` header; hashed (SHA-256) for lookup; prefix `sk_live_` for identification
- **Anonymous**: `X-Forwarded-For` (validated by ALB/WAF); rate limited by IP

### Authorization
- **Admin API**: JWT with `admin:rate-limiter` scope; RBAC (viewer, editor, admin)
- **Gateway Internal**: mTLS between gateway pods; no external access

### Data Encryption
| State | Method |
|-------|--------|
| **In Transit (Client ↔ Gateway)** | TLS 1.3 (CloudFront/ALB managed certs) |
| **In Transit (Gateway ↔ Redis)** | TLS 1.3 (ElastiCache in-transit encryption) |
| **In Transit (Gateway ↔ etcd)** | mTLS |
| **At Rest (Redis)** | AES-256 (ElastiCache encryption at rest) |
| **At Rest (RDS/etcd/S3)** | AWS KMS managed keys (SSE-KMS) |

### PII / Sensitive Data
- **Client IDs**: Hashed (SHA-256) in metrics/analytics; full ID only in Redis (ephemeral, TTL)
- **IP Addresses**: Truncated to /24 in logs; full IP only in Redis key (TTL)
- **API Keys**: Never logged; only hashed prefix in metrics
- **Audit Logs**: Admin actions only; no request payloads

### Abuse Prevention
- **Rate Limiter Itself**: Protects against API abuse
- **WAF Rules**: Block known malicious IPs, SQLi, XSS patterns at CloudFront
- **Shield Advanced**: L3/L4 DDoS protection
- **Adaptive Limits**: ML-based anomaly detection (future) → dynamic rule adjustment

### Audit Logging
| Event | Logged Fields |
|-------|---------------|
| Rule CRUD | `rule_id`, `actor`, `diff`, `timestamp`, `version` |
| Counter Reset | `rule_id`, `client_id` (hashed), `actor`, `timestamp` |
| Fail-Open Trigger | `gateway_id`, `redis_endpoint`, `duration`, `timestamp` |
| Config Sync Failure | `gateway_id`, `etcd_endpoint`, `error`, `timestamp` |

---

## 10. Observability & Operations

### Metrics (Business + Infrastructure)

| Metric | Type | Description | Alert Threshold |
|--------|------|-------------|-----------------|
| `rate_limit.check.latency.p99` | Histogram | End-to-end check latency | > 10ms |
| `rate_limit.redis.latency.p99` | Histogram | Redis round-trip | > 2ms |
| `rate_limit.allowed.total` | Counter | Requests allowed | — |
| `rate_limit.rejected.total` | Counter | Requests rejected (429) | Spike > 3x baseline |
| `rate_limit.fail_open.active` | Gauge | 1 if fail-open mode | = 1 for > 1min |
| `rate_limit.rule_cache.staleness` | Gauge | Seconds since last rule update | > 5s |
| `rate_limit.hot_key.rps` | Gauge | Top client RPS | > 10K (investigate) |
| `redis.cpu.utilization` | Gauge | Per shard | > 80% |
| `redis.memory.used` | Gauge | Per shard | > 75% |
| `gateway.pods.ready` | Gauge | Healthy pods | < desired - 1 |

### Logging
- **Structured JSON**: `timestamp`, `level`, `trace_id`, `span_id`, `client_id_hash`, `rule_id`, `allowed`, `latency_ms`, `remaining`, `reset_time`
- **Correlation**: `trace_id` propagated via `X-B3-TraceId` / W3C `traceparent`
- **Sampling**: 100% errors, 10% success (adjustable)
- **Redaction**: No API keys, full IPs, PII in logs

### Distributed Tracing
- **X-Ray / OpenTelemetry**: Trace `rate_limit.check` span (parent: HTTP request)
- **Span Attributes**: `client_id_hash`, `rule_id`, `algorithm`, `allowed`, `redis_shard`, `cache_hit`
- **Sampling**: 1% requests + 100% errors + 100% rate-limited

### Alerting
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `RateLimitHighLatency` | p99 > 10ms for 5min | P1 | Check Redis CPU, network, hot keys |
| `RateLimitFailOpen` | fail_open_active = 1 for 1min | P0 | Check Redis health, circuit breaker |
| `RateLimitRejectionSpike` | rejections > 3x baseline | P2 | Check rule config, attack? |
| `RedisShardDown` | Shard unreachable | P0 | ElastiCache auto-failover; verify |
| `RulePropagationDelay` | staleness > 5s | P2 | Check etcd, EventBridge, gateway logs |
| `GatewayPodsUnhealthy` | ready < desired - 1 | P1 | Check HPA, node capacity, OOM |

### Operational Recovery
| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **High 429 rate** | Check `rate_limit.rejected` spike; identify top rejected clients/rules | 1. Verify rule config correct 2. Check for attack (WAF) 3. Adjust limits if legitimate spike 4. Communicate to affected clients |
| **Redis OOM** | `redis.memory.used` > 90%; evictions rising | 1. Add shards 2. Reduce TTL 3. Enable LFU eviction 4. Check for key leak (missing TTL) |
| **Rule not propagating** | `rule_cache.staleness` high; gateway logs show watch error | 1. Restart gateway pod (re-fetches) 2. Check etcd health 3. Verify EventBridge rule |
| **Fail-open stuck** | `fail_open_active` = 1 but Redis healthy | 1. Check circuit breaker state 2. Manual reset via admin API 3. Investigate false positive |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Rejected |
|----------|-----------|----------------------|
| **Token Bucket Algorithm** | Allows bursts (real traffic), O(1) memory, atomic Lua, industry-proven | Fixed window (boundary burst), Sliding window log (memory), Leaky bucket (adds latency) |
| **Gateway-Embedded Limiter** | Zero network hop, shared conn pool, single config source | Sidecar (extra hop, complexity), Separate service (latency, failure domain), Per-service library (inconsistent) |
| **Redis Cluster + Lua** | Sub-ms, atomic, TTL, horizontal scale, mature | DynamoDB (latency, cost), Cassandra (no atomic RMW), Memcached (no Lua, no persistence) |
| **etcd for Config + Push** | Strong consistency, watch-based push, < 1s propagation | Polling (delay, load), S3 (no push), Consul (heavier) |
| **Fail-Open Default** | Availability > consistency; rejecting all = outage | Fail-closed (safe for auth, but catastrophic for general API) |
| **Consistent Hashing (Client Affinity)** | Even distribution, minimal reshuffle on scale | Modulo (reshuffle), Random (no affinity, hot keys) |
| **Local Token Batching** | Reduces Redis RPS 10-100x for hot clients | Pure Redis (bottleneck at scale) |
| **Multi-AZ Active-Active** | RTO < 30s, no manual failover | Active-passive (RTO minutes, failover complexity) |

### Alternatives Considered

| Alternative | Why Not Selected |
|-------------|------------------|
| **Sliding Window Log (Redis Sorted Set)** | Exact but O(N) memory per client; 100 req/min → 100 timestamps; 10M clients = 1B entries |
| **Fixed Window Counter** | Simple but allows 2x burst at boundaries; unacceptable for billing/quotas |
| **Separate Rate Limiter Service** | Adds 2-5ms latency per request; extra failure domain; scaling complexity |
| **DynamoDB for Counters** | 1M RPS = $1.25/hr + latency variance; no atomic multi-field update without transactions |
| **API Gateway Managed Rate Limiting** | Limited algorithms, no token bucket burst, no custom headers, vendor lock-in |
| **Client-Side Only** | Untrustworthy; bypassable; no server enforcement |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Redis Single-Threaded per Shard** | Hot key serializes all requests | Local batching, dedicated shard for top 0.1% clients |
| **Rule Propagation Delay (≤1s)** | Brief over/under enforcement | Acceptable; rules change rarely; over-enforcement safer |
| **Fail-Open Safety** | Abuse possible during Redis outage | Short circuit (30s), alerting, auth endpoints fail-closed |
| **Clock Skew** | Incorrect refill calculation | NTP monitoring, monotonic clock for elapsed |
| **Memory for 10M Active Clients** | ~2 GB hot; fits but grows with DAU | TTL auto-expiry, LRU eviction (LFU), shard scaling |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **Adaptive Rate Limiting** | Medium | ML-based anomaly detection → dynamic limits per client |
| **Hierarchical Limits** | Medium | Org-level + user-level + endpoint-level quotas |
| **Cost-Based Limiting** | High | Token cost per endpoint (compute-heavy = more tokens) |
| **Global Multi-Region Sync** | High | Active-active with CRDT counters or async replication |
| **gRPC/GraphQL Support** | Medium | Per-field / per-operation limiting |
| **WebSocket Rate Limiting** | Medium | Connection + message rate limits |
| **Distributed Tracing Integration** | Low | Native OpenTelemetry metrics export |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Token Bucket in Redis with Atomic Lua** — Strong consistency for counters, allows bursts, O(1) memory, single round-trip.
2. **Gateway-Embedded Enforcement** — Eliminates network hop, shares connection pool, single source of truth for config.
3. **etcd + Push-Based Config** — Sub-second rule propagation, strong consistency for config, Kubernetes-native.
4. **Consistent Hashing + Local Token Batching** — Horizontal scale to 1M RPS, handles hot keys via gateway-local token reserves.
5. **Fail-Open by Default (Fail-Closed for Auth)** — Availability prioritized; auth endpoints protected separately.

### Biggest Technical Challenges
1. **Race Conditions at Scale** — Solved by atomic Lua scripts in Redis (single-threaded per shard).
2. **Hot Key Problem** — Viral client concentrates load on one shard; mitigated by local token batching (gateway pre-fetches 100 tokens).
3. **Sub-10ms Latency Budget** — Requires gateway-local execution, connection pooling, `EVALSHA`, same-AZ Redis.
4. **Config Propagation vs Consistency** — Eventual consistency for rules (safe), strong for counters (required).
5. **Failure Domain Isolation** — Circuit breaker + fail-open prevents Redis outage from becoming API outage.

### Key Trade-offs
| Sacrificed | Gained |
|------------|--------|
| **Exact Global Limit** (allow ~1% overage during rule propagation) | **Sub-second Config Updates** + **Availability** |
| **Strict Per-Window Accuracy** (token bucket allows burst up to bucket_size) | **Burst Tolerance** + **O(1) Memory** + **Simplicity** |
| **Strong Consistency for Rules** (eventual, <1s) | **Push-Based Propagation** + **etcd Simplicity** |
| **Memory for Exact Sliding Window** | **Scalability to 10M+ Clients** |

### Potential Follow-up Questions
1. **How would you handle a "celebrity" client generating 100K RPS alone?**
   - Dedicated Redis shard, or local token batching with larger reserve (1000 tokens), or separate tier with higher limits.
2. **What if Redis Lua script takes too long (CPU spike)?**
   - Optimize script (fewer calls), use `EVALSHA`, move to compiled C module (Redis Functions), or offload to gateway-local with async sync.
3. **How to implement tiered limits (org + user + endpoint)?**
   - Hierarchical keys: `rl:org:123:endpoint:/api`, `rl:user:456:endpoint:/api`; check both, most restrictive wins.
4. **How to migrate from fixed window to token bucket without downtime?**
   - Dual-write period: run both algorithms, compare results, switch traffic via feature flag.
5. **What changes for GraphQL rate limiting (cost per field)?**
   - Static analysis of query cost → token cost per request; same token bucket, variable `cost` argument.
6. **How to implement rate limiting for WebSocket connections?**
   - Connection limit (concurrent) + message rate limit (token bucket per connection); track in Redis with connection ID.
7. **What if etcd is down and a critical rule change is needed?**
   - Admin API can push directly to gateway `/admin/config/reload` endpoint (bypasses etcd); or use AWS AppConfig as backup.
8. **How to test rate limiter correctness under load?**
   - Chaos testing: kill Redis nodes, inject latency, verify fail-open; load test with `vegeta`/`k6` measuring 429 accuracy.

---

*Generated following Generic_format.md template. Sources: grokking-system-design (patterns/rate-limiting.md, cheat-sheets/rate-limiting-algorithms.md), awesome-system-design (solutions/rate-limiter.md, case-studies/rate-limiter-1.md, rate-limiter-2.md), system-design-explainer/docs/NOTES.md.*