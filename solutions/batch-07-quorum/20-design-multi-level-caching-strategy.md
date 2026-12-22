# System Design: Multi-Level Caching Strategy

## 1. Problem Understanding

### Problem Statement
Design a multi-level caching strategy that provides sub-millisecond to low-millisecond read latency across diverse workloads by layering caches at different proximity tiers: L1 (in-process), L2 (distributed Redis/ElastiCache), and L3 (CDN/edge). The system must handle cache invalidation, stampede protection, hot key mitigation, and consistency guarantees while operating within defined memory and latency budgets.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What data types are cached? | Serialized objects (JSON/protobuf), rendered HTML fragments, computed aggregates, database query results |
| What is the read/write ratio? | Read-heavy: 95% reads, 5% writes (typical for product catalogs, user profiles, feeds) |
| What staleness is acceptable? | Varies by data: user profile ≤ 60s, product price ≤ 5s, rendered HTML ≤ 300s, analytics aggregates ≤ 300s |
| Is multi-region required? | Yes — active-active with eventual consistency; L3 (CDN) is inherently geo-distributed |
| What is the scale? | 100K QPS peak, 10M DAU, 1TB hot working set, 99.9% availability target |
| Do we need write-through? | Only for critical-path data (inventory, pricing); default is cache-aside with delete-on-write |

### Scope & Assumptions
**In Scope:**
- Three-tier cache hierarchy (L1/L2/L3) with explicit promotion/demotion policies
- Cache-aside as default strategy; write-through for designated critical keys
- TTL-based expiry + event-driven invalidation (hybrid)
- Stampede protection via leases/request coalescing
- Hot key detection and replication (L1/L2)
- Observability: hit rates, latency percentiles, memory pressure, eviction rates

**Out of Scope:**
- Client-side browser caching (handled by HTTP headers)
- Database query cache / buffer pool (internal to DB)
- Write-behind / write-back caching (unacceptable data loss risk for this domain)
- Cross-cache transactions (cache is not source of truth)

### Actors / User Roles
| Actor | Interaction |
|-------|-------------|
| API Gateway / Service Mesh | Routes requests; injects cache headers; enforces rate limits |
| Application Services (Lambda/ECS) | Read/write L1/L2; publish invalidation events |
| Cache Tier L1 (In-Process) | Thread-local LRU; per-instance; ~10-100MB |
| Cache Tier L2 (ElastiCache Redis) | Clustered; 50-200 nodes; 1-10TB; sub-ms latency |
| Cache Tier L3 (CloudFront CDN) | Edge locations; static/semi-static assets; 100s of PoPs |
| Invalidation Publisher | Consumes DB commit log / outbox; emits invalidation events |
| Observability Stack | CloudWatch, X-Ray, custom dashboards |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | `GET key` — retrieve value from nearest cache tier; populate upper tiers on miss | P0 |
| FR2 | `SET key, value, ttl, tier_hint` — write to designated tier(s); support write-through for critical keys | P0 |
| FR3 | `DELETE key` — invalidate across all tiers; support prefix/pattern invalidation | P0 |
| FR4 | `INVALIDATE pattern` — event-driven invalidation from DB commit log / outbox | P0 |
| FR5 | `WARM keys[]` — pre-populate cache for predictable traffic spikes (launches, sales) | P1 |
| FR6 | `PROMOTE key` — copy hot key from L2→L1; `DEMOTE key` — evict from L1 under memory pressure | P1 |
| FR7 | `GET_STATS tier` — return hit rate, latency p50/p99, memory usage, eviction count | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target | Rationale |
|----|-------------|--------|-----------|
| NFR1 | L1 read latency | < 100 µs (p99) | In-process memory access |
| NFR2 | L2 read latency | < 1 ms (p99) | ElastiCache Redis within same AZ |
| NFR3 | L3 read latency | < 50 ms (p99) | CloudFront edge; varies by geography |
| NFR4 | Overall cache hit rate (L1+L2) | ≥ 99% | Derived from working set vs capacity |
| NFR5 | L1 hit rate | ≥ 80% of L2 hits | Hot keys replicated to L1 |
| NFR6 | Staleness bound (cache-aside) | ≤ TTL (configurable per key) | Product: 5s; Profile: 60s; HTML: 300s |
| NFR7 | Staleness bound (write-through) | < 10 ms | Critical keys: inventory, pricing |
| NFR8 | Availability | 99.9% (multi-AZ L2; multi-region L3) | Cache failure → graceful degradation to DB |
| NFR9 | Scale | 100K QPS peak; 1TB hot set | Horizontal scaling at L2; L3 auto-scales |
| NFR10 | Cold start recovery | < 5 min to 90% hit rate | Warmup from L2→L1; L3 pre-warmed |

### Out of Scope
- Client-side caching (browser, mobile app)
- Database internal caches (buffer pool, query cache)
- Write-behind / write-back patterns
- Cross-tier transactions or strong consistency across tiers
- Cache encryption at rest (handled by ElastiCache/CloudFront defaults)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| DAU | 10M | Given |
| MAU | 50M | Industry ratio ~5x DAU |
| Peak QPS | 100K | DAU × 10 req/day ÷ 86400 × 3 (peak factor) |
| Read QPS | 95K | 95% reads |
| Write QPS | 5K | 5% writes |
| Avg object size | 2 KB | Serialized JSON/protobuf (profile, product, feed item) |
| Hot working set | 1 TB | 500M hot keys × 2 KB |
| Total keys (including cold) | 10B | Long tail of content |

### Read / Write Ratio
- **Reads**: 95% (product views, profile loads, feed fetches, search results)
- **Writes**: 5% (profile updates, price changes, inventory decrements, new content)

### Storage Estimation
| Tier | Capacity | Nodes | Memory/Node | Eviction Policy |
|------|----------|-------|-------------|-----------------|
| L1 (per instance) | 100 MB | N (auto-scaled) | Heap-allocated | LRU + TTL |
| L2 (ElastiCache) | 2 TB (with 2x replica) | 100 r6g.xlarge (32 GB) | 20 GB usable | allkeys-lfu + TTL |
| L3 (CloudFront) | Effectively unlimited | 400+ PoPs | Edge SSD | TTL + LRU per PoP |

**L2 Sizing Math:**
- Hot set: 1 TB → with 2x replication = 2 TB
- r6g.xlarge: 32 GB RAM, ~20 GB usable for data (overhead: replication, Lua, connections)
- Nodes needed: 2 TB ÷ 20 GB = 100 nodes
- Throughput per node: ~100K ops/sec → 100 nodes = 10M ops/sec (100x headroom)
- **Memory bounds node count, not throughput** (consistent with grokking-system-design estimation)

### Bandwidth Estimation
| Direction | Calculation | Result |
|-----------|-------------|--------|
| L1→L2 (miss traffic) | 95K QPS × (1 - 0.80) × 2 KB | ~38 MB/s |
| L2→DB (miss traffic) | 95K QPS × (1 - 0.99) × 2 KB | ~1.9 MB/s |
| Invalidation events | 5K writes × 10 keys/write × 200 B | ~1 MB/s |
| L3 egress (CDN) | 95K QPS × 0.5 (cacheable) × 2 KB | ~95 MB/s |

### Key Observations
1. **L2 memory drives cluster size** — 100 nodes for 1 TB hot set; throughput is over-provisioned
2. **Miss rate amplification** — 99% hit rate at L2 means 1% of 95K = 950 QPS to DB; if hit rate drops to 95%, DB sees 4,750 QPS (5×). *This is the "miss rate, not hit rate" principle from grokking caching.md*
3. **L1 absorbs 80% of L2 hits** — reduces network hops and L2 CPU; critical for hot keys (celebrity profiles, flash sale items)
4. **L3 offloads 50% of cacheable reads** — static/semi-static assets (images, rendered HTML, config) never reach origin
5. **Invalidation traffic is small** — 1 MB/s; can use EventBridge + Lambda fan-out

---

## 4. API Design

### API Endpoints
All APIs are internal (service-to-service); external clients hit API Gateway which routes to services.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/cache/v1/{key}` | Retrieve value; returns `X-Cache-Tier` header (L1/L2/L3/MISS) |
| `PUT` | `/cache/v1/{key}` | Set value with TTL, tier hint, write-through flag |
| `DELETE` | `/cache/v1/{key}` | Invalidate key across all tiers |
| `POST` | `/cache/v1/invalidate` | Bulk invalidate by prefix/pattern |
| `POST` | `/cache/v1/warm` | Pre-populate keys for anticipated traffic |
| `POST` | `/cache/v1/promote` | Promote hot key to L1 |
| `GET` | `/cache/v1/stats/{tier}` | Tier statistics (hit rate, latency, memory, evictions) |

### Request / Response

**GET /cache/v1/{key}**
```http
GET /cache/v1/user:profile:12345 HTTP/1.1
Accept: application/json
X-Request-ID: req-abc123
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
X-Cache-Tier: L1
X-Cache-Version: 42
ETag: "v42"
Cache-Control: max-age=60, stale-while-revalidate=30

{
  "user_id": "12345",
  "name": "Alice",
  "avatar_url": "https://cdn.example.com/avatars/12345.jpg",
  "tier": "premium"
}
```

**PUT /cache/v1/{key}**
```http
PUT /cache/v1/product:price:sku-789 HTTP/1.1
Content-Type: application/json
X-Request-ID: req-def456
Idempotency-Key: idem-789

{
  "value": {"sku": "sku-789", "price_usd": 29.99, "currency": "USD"},
  "ttl_seconds": 5,
  "tier_hint": "L2",
  "write_through": true,
  "tags": ["pricing", "sku-789"]
}
```

```http
HTTP/1.1 201 Created
X-Cache-Version: 17
```

**POST /cache/v1/invalidate**
```http
POST /cache/v1/invalidate HTTP/1.1
Content-Type: application/json

{
  "patterns": ["user:profile:12345*", "product:price:sku-789"],
  "source": "db-commit-log",
  "event_id": "evt-xyz789"
}
```

```http
HTTP/1.1 202 Accepted
X-Invalidation-ID: inv-abc123
```

### Authentication / Authorization
- **Service-to-service**: mTLS via AWS PrivateLink / VPC endpoints; IAM roles for Lambda/ECS
- **API Gateway**: JWT validation for any external cache admin APIs
- **Cache data**: No auth at cache layer; data partitioned by tenant/namespace in key prefix

### Pagination / Filtering
- Not applicable for key-value cache APIs
- Stats endpoint supports `?window=1h|24h|7d` for time-windowed metrics

### Idempotency
- `PUT` and `DELETE` support `Idempotency-Key` header (stored in DynamoDB with 24h TTL)
- Invalidation events are idempotent by `event_id` (deduplication via DynamoDB)

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| `404` | Key not found in any tier | No (cache miss is valid) |
| `409` | Version mismatch (CAS) | Yes (with backoff) |
| `429` | Rate limited (per-tenant quota) | Yes (exponential backoff) |
| `503` | L2/L3 unavailable; fallback to DB | Yes |
| `504` | L2 timeout (> 5 ms) | Yes |

---

## 5. Data Model & Database Design

### Core Entities

#### CacheEntry (L1/L2 in-memory representation)
```go
type CacheEntry struct {
    Key         string        // e.g., "user:profile:12345"
    Value       []byte        // Serialized (JSON/protobuf/msgpack)
    Version     uint64        // Monotonic; from DB commit log sequence or CAS
    TTL         time.Duration // Remaining TTL; 0 = no expiry
    Tags        []string      // For pattern invalidation: ["pricing", "sku-789"]
    Tier        Tier          // L1, L2, L3
    CreatedAt   time.Time     // For LRU/LFU ordering
    AccessCount uint64        // For LFU (L2)
    LastAccess  time.Time     // For LRU (L1)
    LeaseToken  string        // For stampede protection (L2)
}
```

#### TierConfig (per-tier configuration, stored in DynamoDB / Parameter Store)
```go
type TierConfig struct {
    Tier            Tier      // L1, L2, L3
    MaxMemoryMB     int       // L1: per-instance; L2: per-node; L3: N/A
    EvictionPolicy  string    // "lru", "lfu", "ttl"
    DefaultTTL      time.Duration
    MaxTTL          time.Duration
    HotKeyThreshold int       // Accesses/sec to trigger promotion
    ReplicaCount    int       // L2: 2; L3: N/A
    WriteThroughKeys []string // Key prefixes requiring write-through
}
```

#### InvalidationEvent (published to EventBridge / Kafka)
```go
type InvalidationEvent struct {
    EventID       string    // UUID; idempotency key
    Source        string    // "db-commit-log", "admin-api", "cdc-pipeline"
    Timestamp     time.Time
    Keys          []string  // Exact keys to delete
    Patterns      []string  // Prefix patterns: "user:profile:12345*"
    Tags          []string  // Tag-based: ["pricing"]
    Consistency   string    // "eventual" | "strong" (write-through paths)
}
```

### Database Selection
| Data | Store | Justification |
|------|-------|---------------|
| L1 Cache | In-process memory (Go map + LRU list / Caffeine / Guava) | Sub-µs latency; no network; per-instance |
| L2 Cache | **ElastiCache Redis Cluster** (cluster mode enabled) | Sub-ms latency; data structures (sorted sets for leaderboards, streams for invalidation); built-in replication, failover, Lua scripting for atomic ops |
| L3 Cache | **CloudFront** (with S3 origin for static; Lambda@Edge for dynamic) | Global edge network; 400+ PoPs; automatic scaling; cache-key normalization |
| TierConfig | **DynamoDB** (single-digit ms; strongly consistent reads) | Small config items; infrequent updates; TTL for ephemeral overrides |
| Invalidation Log | **EventBridge** (or MSK Kafka for high throughput) | Fan-out to multiple consumers; replay; dead-letter queue; schema registry |
| Idempotency Keys | **DynamoDB** (TTL 24h) | Low latency; auto-expiry; conditional writes for deduplication |
| Metrics/Observability | **CloudWatch** + **X-Ray** + **Prometheus/Grafana** (sidecar) | Native AWS integration; distributed tracing; custom dashboards |

### Schema Design (DynamoDB Tables)

**TierConfig Table**
| PK | SK | Attributes |
|----|----|------------|
| `TIER_CONFIG` | `L1` | `max_memory_mb`, `eviction_policy`, `default_ttl`, `hot_key_threshold` |
| `TIER_CONFIG` | `L2` | `max_memory_mb`, `eviction_policy`, `replica_count`, `write_through_prefixes` |
| `TIER_CONFIG` | `L3` | `default_ttl`, `cache_key_policy`, `lambda_edge_arns` |

**IdempotencyKeys Table**
| PK | SK | Attributes |
|----|----|------------|
| `IDEMPOTENCY` | `{idempotency_key}` | `request_hash`, `response_body`, `created_at`, `ttl` (24h) |

**InvalidationEvents Table** (for audit/replay; TTL 7d)
| PK | SK | Attributes |
|----|----|------------|
| `INVALIDATION` | `{event_id}` | `source`, `keys`, `patterns`, `tags`, `status`, `processed_at` |

### Indexing Strategy
- **TierConfig**: Single-item reads by PK/SK — no GSI needed
- **IdempotencyKeys**: PK only — conditional `PutItem` for deduplication
- **InvalidationEvents**: GSI on `source` + `timestamp` for audit queries

### Partitioning / Sharding
- **L2 (ElastiCache Redis Cluster)**: 16,384 hash slots across 100 nodes (~164 slots/node). Keys hashed via CRC16. *Consistent hashing via fixed slots (Redis Cluster) — per grokking consistent-hashing.md and redis-internals.md*
- **L3 (CloudFront)**: Automatic per-PoP; cache key includes normalized query string, headers, cookies
- **DynamoDB**: Single partition for config (tiny); idempotency keys partitioned by hash of key

### Data Lifecycle
| Tier | Eviction | Expiry | Invalidation |
|------|----------|--------|--------------|
| L1 | LRU (memory pressure) + TTL | Per-entry TTL | Event-driven (sub-ms via local pub/sub) |
| L2 | LFU (allkeys-lfu) + TTL | Per-entry TTL | Event-driven (EventBridge → Lambda → Redis DEL) |
| L3 | LRU per PoP + TTL | `Cache-Control: max-age` + `stale-while-revalidate` | `Invalidation` API (CloudFront) or versioned cache keys |

---

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    subgraph Client["Client Layer"]
        LB[Load Balancer]
        GW[API Gateway]
        App[Application Services]
    end

    subgraph L1["L1 Cache (In-Process)"]
        L1A[Instance A\nLRU Map]
        L1B[Instance B\nLRU Map]
        L1C[Instance N\nLRU Map]
    end

    subgraph L2["L2 Cache (Distributed Cache Cluster)"]
        direction TB
        Router[Smart Client /\nConsistent Hashing]
        Shard1[Shard 1 Primary\n+ Replicas]
        Shard2[Shard 2 Primary\n+ Replicas]
        ShardN[Shard N Primary\n+ Replicas]
        Router --> Shard1
        Router --> Shard2
        Router --> ShardN
    end

    subgraph L3["L3 Cache (CDN / Edge Cache)"]
        Edge1[Edge PoP 1]
        Edge2[Edge PoP 2]
        EdgeN[Edge PoP N]
    end

    subgraph Origin["Origin / Source of Truth"]
        DB[(Primary Database\nSQL)]
        CDC[CDC Pipeline]
        Outbox[Outbox Table]
    end

    subgraph Control["Control Plane"]
        Config[Config Store]
        Invalidator[Invalidation Processor\nMessage Queue / Event Bus]
        Warmer[Cache Warmer\nBatch Jobs]
        Monitor[Observability Stack]
    end

    LB --> GW
    GW --> App
    App --> L1A
    App --> L1B
    App --> L1C
    App --> Router
    App --> Edge1
    App --> Edge2
    App --> EdgeN

    L1A -.->|Miss| Router
    L1B -.->|Miss| Router
    L1C -.->|Miss| Router

    Router -.->|Miss| DB
    Edge1 -.->|Miss| App
    Edge2 -.->|Miss| App
    EdgeN -.->|Miss| App

    DB --> Outbox
    Outbox --> CDC
    CDC --> Invalidator
    Invalidator --> L1A
    Invalidator --> L1B
    Invalidator --> L1C
    Invalidator --> Router
    Invalidator --> Edge1
    Invalidator --> Edge2
    Invalidator --> EdgeN

    Config --> App
    Config --> Router
    Warmer --> Router
    Warmer --> Edge1
    Monitor --> App
    Monitor --> Router
    Monitor --> Edge1
```

### Architecture Diagram (AWS-Specific)

```mermaid
graph TB
    subgraph Client["Client Layer"]
        Route53[Route 53]
        CloudFront[CloudFront CDN]
        ALB[Application Load Balancer]
        APIGW[API Gateway]
    end

    subgraph Compute["Compute Layer"]
        Lambda[Lambda Functions]
        ECS[ECS Fargate Services]
    end

    subgraph L1["L1 Cache (In-Process)"]
        L1A[Instance A\nIn-Process LRU]
        L1B[Instance B\nIn-Process LRU]
        L1C[Instance N\nIn-Process LRU]
    end

    subgraph L2["L2 Cache (ElastiCache Redis Cluster)"]
        direction TB
        Router[Smart Client /\nRedis Cluster Slots]
        Shard1[Shard 1 Primary\n+ 2 Replicas\nr6g.xlarge]
        Shard2[Shard 2 Primary\n+ 2 Replicas\nr6g.xlarge]
        ShardN[Shard N Primary\n+ 2 Replicas\nr6g.xlarge]
        Router --> Shard1
        Router --> Shard2
        Router --> ShardN
    end

    subgraph L3["L3 Cache (CloudFront Edge)"]
        Edge1[PoP us-east-1]
        Edge2[PoP eu-west-1]
        EdgeN[PoP ap-southeast-1]
    end

    subgraph Data["Data Layer"]
        Aurora[(Aurora PostgreSQL\nMulti-AZ)]
        CDC[DMS / Debezium\nCDC Pipeline]
        Outbox[Outbox Table]
    end

    subgraph Control["Control Plane"]
        ParamStore[Parameter Store /\nDynamoDB]
        EventBridge[EventBridge]
        InvalidatorLambda[Invalidation Lambda]
        WarmerSF[Step Functions\nCache Warmer]
        CW[CloudWatch]
        XRay[X-Ray]
    end

    Route53 --> CloudFront
    CloudFront --> ALB
    ALB --> APIGW
    APIGW --> Lambda
    APIGW --> ECS
    Lambda --> L1A
    Lambda --> L1B
    Lambda --> L1C
    ECS --> L1A
    ECS --> L1B
    ECS --> L1C
    Lambda --> Router
    ECS --> Router
    Lambda --> Edge1
    Lambda --> Edge2
    Lambda --> EdgeN
    ECS --> Edge1
    ECS --> Edge2
    ECS --> EdgeN

    L1A -.->|Miss| Router
    L1B -.->|Miss| Router
    L1C -.->|Miss| Router

    Router -.->|Miss| Aurora
    Edge1 -.->|Miss| APIGW
    Edge2 -.->|Miss| APIGW
    EdgeN -.->|Miss| APIGW

    Aurora --> Outbox
    Outbox --> CDC
    CDC --> EventBridge
    EventBridge --> InvalidatorLambda
    InvalidatorLambda --> L1A
    InvalidatorLambda --> L1B
    InvalidatorLambda --> L1C
    InvalidatorLambda --> Router
    InvalidatorLambda --> Edge1
    InvalidatorLambda --> Edge2
    InvalidatorLambda --> EdgeN

    ParamStore --> Lambda
    ParamStore --> ECS
    ParamStore --> Router
    WarmerSF --> Router
    WarmerSF --> Edge1
    CW --> Lambda
    CW --> ECS
    CW --> Router
    CW --> Edge1
    XRay --> Lambda
    XRay --> ECS
    XRay --> Router
    XRay --> Edge1
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **Application Service** | Business logic; cache-aside read; write-through for critical keys; emits invalidation on write | Lambda / ECS Fargate / EC2 ASG |
| **L1 Cache** | Thread-local hot key cache; absorbs 80% of L2 hits; LRU eviction; lease token for stampede | In-process (Go `sync.Map` + LRU list / Java Caffeine / Python `cachetools`) |
| **L2 Cache (ElastiCache Redis Cluster)** | Primary distributed cache; 100 nodes; cluster mode; LFU eviction; Lua scripts for atomic ops | Redis 7.x cluster mode; r6g.xlarge; multi-AZ |
| **L3 Cache (CloudFront)** | Global edge caching for static/semi-static assets; Lambda@Edge for dynamic personalization | CloudFront + S3 (static) + Lambda@Edge (dynamic) |
| **Smart Client / Router** | Client-side slot map; routes directly to shard primary; redirects on `MOVED`/`ASK` | Redis client library (go-redis, Lettuce, redis-py) with cluster support |
| **Invalidation Processor** | Consumes CDC/outbox events; fans out DELETE to L1 (local pub/sub), L2 (Redis), L3 (CloudFront API) | Lambda (EventBridge target) + Redis Pub/Sub for L1 |
| **Cache Warmer** | Pre-populates L2/L3 for predictable spikes (launches, sales); reads from DB, writes to cache | Batch Lambda / Step Functions |
| **Config Service** | Central tier configuration; hot key thresholds; write-through prefixes; feature flags | DynamoDB + Parameter Store |
| **Observability** | Metrics (hit rate, latency, memory, evictions), logs, traces, alerts | CloudWatch, X-Ray, Prometheus sidecar, Grafana |

### Communication Patterns

| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| App → L1 | In-process function call | Direct memory | < 100 µs |
| App → L2 | Request-response | Redis RESP3 (TCP) | < 1 ms (p99) |
| App → L3 | HTTP GET (cache hit) | HTTPS / HTTP/2 | < 50 ms (p99) |
| App → DB (miss) | Request-response | PostgreSQL wire / Aurora | < 10 ms (p99) |
| Invalidation → L1 | Pub/Sub (fan-out) | In-process channel / Redis Pub/Sub | < 1 ms |
| Invalidation → L2 | Request-response | Redis DEL / UNLINK | < 1 ms |
| Invalidation → L3 | Async API call | CloudFront Invalidation API | < 5 min (eventual) |
| CDC → Invalidator | Event streaming | EventBridge / Kafka | < 100 ms end-to-end |

### Request / Data Flow

**Read Path (Cache Hit at L1):**
```
Client → API Gateway → App Service → L1 (hit) → Return value
Latency: ~200 µs total
```

**Read Path (L1 Miss → L2 Hit):**
```
Client → API Gateway → App Service → L1 (miss) → L2 (hit) → Promote to L1 (async) → Return value
Latency: ~1.5 ms total
```

**Read Path (L1/L2 Miss → L3 Hit):**
```
Client → API Gateway → App Service → L1 (miss) → L2 (miss) → L3 (hit) → Populate L2 → Promote to L1 → Return value
Latency: ~50 ms total
```

**Read Path (Full Miss → DB):**
```
Client → API Gateway → App Service → L1/L2/L3 (miss) → DB → Populate L2 → Promote to L1 → Return value
Latency: ~15 ms total (DB query + network)
```

**Write Path (Cache-Aside + Delete-on-Write):**
```
Client → API Gateway → App Service → DB (write) → Outbox → CDC → Invalidation Event → L1/L2/L3 DELETE
App Service returns success after DB commit (before invalidation completes)
Staleness window: CDC lag + invalidation fan-out (~100-500 ms)
```

**Write Path (Write-Through for Critical Keys):**
```
Client → API Gateway → App Service → L2 (SET) + DB (write) → Outbox → CDC → Invalidation (L1/L3 only)
L2 updated synchronously; L1/L3 invalidated asynchronously
Staleness window: < 10 ms (L2 consistent; L1/L3 eventual)
```

### Technology Choices Justification

| Choice | Alternatives Considered | Why Selected |
|--------|------------------------|--------------|
| **L1: In-process** | Shared Memcached sidecar | No network hop; sub-µs; per-instance isolation; no extra infrastructure |
| **L2: ElastiCache Redis Cluster** | Self-managed Redis on EC2; Memcached; DynamoDB DAX | Managed HA/failover; data structures (sorted sets, streams); Lua atomicity; Cluster mode = horizontal scale |
| **L3: CloudFront** | Fastly; Cloudflare; self-managed nginx edge | Native AWS integration; 400+ PoPs; Lambda@Edge for dynamic; S3 origin for static; pay-per-request |
| **Invalidation: EventBridge + Lambda** | Kafka + consumer group; SNS + SQS | Serverless; schema registry; replay; DLQ; fan-out to 10+ targets; pay-per-event |
| **Config: DynamoDB** | Parameter Store; etcd; Consul | Strong consistency; single-digit ms; TTL support; IAM integration |
| **Observability: CloudWatch + X-Ray** | Datadog; New Relic; Prometheus/Grafana only | Native; zero-instrumentation for AWS services; distributed tracing across Lambda/ECS/ALB |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Cache-Aside Read with Tier Promotion

```mermaid
sequenceDiagram
    participant Client
    participant App as App Service
    participant L1 as L1 Cache
    participant L2 as L2 Redis
    participant L3 as CloudFront
    participant DB as Database

    Client->>App: GET /api/resource/123
    App->>L1: Check L1 (in-process map)
    alt L1 Hit
        L1-->>App: Value + Version
        App-->>Client: 200 OK (X-Cache-Tier: L1)
    else L1 Miss
        App->>L2: GET key (smart client routes to shard)
        alt L2 Hit
            L2-->>App: Value + Version
            App->>L1: Async SET (promote hot key)
            App-->>Client: 200 OK (X-Cache-Tier: L2)
        else L2 Miss
            App->>L3: Check CloudFront (via signed URL / Lambda@Edge)
            alt L3 Hit
                L3-->>App: Value
                App->>L2: Async SET (populate L2)
                App->>L1: Async SET (promote)
                App-->>Client: 200 OK (X-Cache-Tier: L3)
            else L3 Miss
                App->>DB: SELECT * FROM resource WHERE id=123
                DB-->>App: Row
                App->>L2: SET key, value, TTL
                App->>L1: Async SET (promote)
                App-->>Client: 200 OK (X-Cache-Tier: MISS)
            end
        end
    end
```

**Key Design Decisions in Flow:**
1. **Async promotion** — L1 population is fire-and-forget; doesn't block response
2. **Version propagation** — Each tier returns version; client can use `If-None-Match` for conditional GET
3. **Lease token on L2 miss** — See Stampede Protection below
4. **L3 checked only for cacheable paths** — API responses with `Cache-Control: private` skip L3

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent L1 reads** | Lock-free read (Go `sync.Map` / Java `ConcurrentHashMap`); LRU update uses atomic compare-and-swap on access timestamp |
| **Concurrent L2 writes (same key)** | Redis is single-threaded per shard → natural serialization; Lua scripts for read-modify-write (CAS, INCR) |
| **Concurrent invalidation + read** | Invalidation uses `DEL` (idempotent); reader may see stale value until next miss; bounded by TTL |
| **Write-through race (L2 SET + DB write)** | DB write first, then L2 SET; if L2 SET fails, invalidation event will clean up; staleness < 10 ms |
| **Hot key concurrent access** | L1 absorbs; L2 uses lease token (see Stampede Protection); L3 serves from edge |

### Consistency Model

| Tier | Consistency | Staleness Bound | Mechanism |
|------|-------------|-----------------|-----------|
| **L1** | Eventual (per-instance) | ≤ TTL + invalidation lag (typically < 500 ms) | Local pub/sub invalidation; LRU eviction |
| **L2** | Eventual (async replication) | ≤ TTL + invalidation lag (typically < 200 ms) | Primary serves reads; async replica; `DEL` on write |
| **L3** | Eventual (per-PoP) | ≤ `max-age` + invalidation API latency (minutes) | Versioned cache keys for strong invalidation; `stale-while-revalidate` |
| **Write-Through Keys** | Read-after-write (L2) | < 10 ms | Synchronous L2 SET + DB write; L1/L3 invalidated async |

**Rationale:** Cache is not source of truth (per grokking caching.md). Eventual consistency is acceptable for 95% of data. Write-through reserved for inventory/pricing where staleness causes business harm. *Delete-on-write, not update-on-write* — deletes are idempotent; updates can race (per grokking caching-strategies.md and memcached-at-facebook.md).

### Caching Strategy (Per-Tier)

| Tier | Strategy | Eviction | Invalidation | Stampede Protection |
|------|----------|----------|--------------|---------------------|
| **L1** | Cache-aside (read) | LRU (memory) + TTL | Event-driven (local pub/sub) | In-process mutex per key (single-flight) |
| **L2** | Cache-aside (default) / Write-through (critical) | LFU (allkeys-lfu) + TTL | Event-driven (EventBridge → Lambda → Redis DEL) | Lease token (Redis SET NX + TTL 10s) + jittered TTL |
| **L3** | Read-through (CloudFront fetches origin) | LRU per PoP + `max-age` | CloudFront Invalidation API / Versioned keys | N/A (edge absorbs; origin protected by L2) |

**Why LFU at L2?** (per grokking caching.md and redis-internals.md)
- LRU vulnerable to scan pollution (one large query evicts hot keys)
- LFU resists scans; adapts slower to popularity shifts — acceptable for stable hot set
- Redis `allkeys-lfu` uses approximated LFU with aging (counter decay)

**Why Cache-Aside Default?** (per grokking caching-strategies.md)
- Simpler; cache never talks to DB; application controls loading logic
- Write-through only for small, hot, correctness-sensitive data (feature flags, pricing)
- Write-behind rejected — data loss on node crash unacceptable

### Asynchronous Processing: Invalidation Pipeline

```mermaid
flowchart TD
    DB[(Database)] -->|Commit| Outbox[Outbox Table]
    Outbox -->|CDC| CDC[Debezium / DMS]
    CDC -->|Events| EventBridge[EventBridge]
    EventBridge -->|Rule: cache.invalidate| Lambda[Invalidation Lambda]
    Lambda -->|Fan-out| L1Pub[L1 Pub/Sub\nRedis Channel]
    Lambda -->|Fan-out| L2Del[L2 Redis DEL/UNLINK]
    Lambda -->|Fan-out| L3Inv[CloudFront Invalidation API]
    Lambda -->|Fan-out| Audit[Audit Log\nDynamoDB]
    
    L1Pub -->|Local Sub| L1A[Instance A]
    L1Pub -->|Local Sub| L1B[Instance B]
    L1Pub -->|Local Sub| L1N[Instance N]
```

**EventBridge Rule Pattern:**
```json
{
  "source": ["db.cdc"],
  "detail-type": ["Cache Invalidation"],
  "detail": {
    "keys": [{ "prefix": "" }],
    "patterns": [{ "prefix": "" }],
    "tags": [{ "prefix": "" }]
  }
}
```

**Lambda Fan-out Logic:**
1. Parse event; extract keys, patterns, tags
2. **L1**: Publish to Redis Pub/Sub channel `cache:invalidate:{namespace}` (all instances subscribed)
3. **L2**: Pipeline `DEL` for exact keys; `SCAN` + `DEL` for patterns (batched, async)
4. **L3**: Call CloudFront `CreateInvalidation` with paths (batched, max 3000 paths/request)
5. **Audit**: Write to DynamoDB with `event_id` (idempotency), status, timestamp

**Failure Handling:**
- Lambda retries (max 3) with exponential backoff
- Failed L2/L3 invalidations → DLQ (SQS) → manual replay / alert
- L1 pub/sub is best-effort; instances re-sync on next miss (TTL bounds staleness)

### Failure Scenarios

| Failure | Impact | Detection | Recovery |
|---------|--------|-----------|----------|
| **L1 instance OOM / crash** | Cold L1 on restart; traffic shifts to L2 | Process health check; L1 hit rate drop | Auto-restart; L1 warms from L2 on demand |
| **L2 Redis node failure** | ~1% keys miss (1/100 nodes); failover to replica | ElastiCloud health check; CloudWatch `ReplicationLag` | Auto-failover (< 30s); client library redirects via `MOVED` |
| **L2 AZ outage** | 33% nodes down; cross-AZ replica promotion | Multi-AZ CloudWatch alarms | Auto-failover; read from surviving AZ; L1 absorbs |
| **L3 PoP outage** | Regional latency increase; traffic routes to next PoP | CloudFront health checks | Automatic; no action needed |
| **Invalidation pipeline lag** | Stale reads up to lag duration | CloudWatch `EventBridgeRuleInvocations` lag metric | Alert at > 30s; manual `FLUSHALL` last resort |
| **Cache stampede (hot key expiry)** | DB overload; latency spike | L2 `keyspace_misses` spike; DB CPU spike | Lease token activates; jittered TTL prevents sync expiry |
| **Network partition (App ↔ L2)** | App falls back to DB; L1 serves stale | Client library timeout; circuit breaker | Circuit breaker opens; fallback to DB; half-open probe |

**Circuit Breaker Pattern (per grokking circuit-breaker.md):**
- Track L2 error rate over 10s window
- Open at > 50% errors or > 10 ms p99 latency
- Half-open after 30s; probe with single request
- Fallback: serve from L1 (stale) or DB (fresh)

### Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **L2 hot key (single shard)** | One shard CPU 100%; latency p99 > 10 ms | Detect via `INFO commandstats`; replicate key with suffixes (`key#1`..`key#N`) across shards; L1 absorbs |
| **L2 memory pressure** | Eviction rate > 1000/s; hit rate dropping | Scale cluster (add shards); increase `maxmemory`; tune LFU decay |
| **Invalidation fan-out latency** | Stale reads > 1s | Parallel Lambda fan-out; batch L2 `DEL`; versioned keys for L3 (instant) |
| **L1 memory pressure** | Frequent evictions; L1 hit rate < 50% | Increase L1 memory; tune hot key threshold; demote cold keys |
| **CDC lag** | Invalidation delayed > 1 min | Monitor `ReplicationLag`; provision DMS/Debezium capacity; parallel apply |
| **CloudFront invalidation quota** | `TooManyInvalidationsInProgress` | Use versioned cache keys (`/v42/resource`) instead of API invalidation |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Tier | Scaling Mechanism | Trigger |
|------|-------------------|---------|
| **L1** | Add app instances (ECS/ASG/Lambda concurrency) | CPU / memory / request count |
| **L2** | Add Redis shards (online resharding) | Memory > 70% OR CPU > 60% OR hit rate < 98% |
| **L3** | Automatic (CloudFront adds PoP capacity) | N/A — managed |
| **Invalidation** | Lambda concurrency (auto) | EventBridge invocation rate |
| **Warmer** | Step Functions parallelism | Batch size |

**L2 Resharding (Redis Cluster):**
- Move slots one at a time (`CLUSTER SETSLOT <slot> MIGRATING <node>`)
- During migration: source serves keys it owns; redirects `ASK` for migrating keys
- Hit ratio maintained; no full-cluster rebalance spike
- *Per grokking consistent-hashing.md and redis-internals.md*

### Load Balancing
- **App → L2**: Client-side smart routing (slot map cached locally); no proxy hop
- **App → L3**: DNS-based (CloudFront Anycast); client connects to nearest PoP
- **Invalidation Lambda**: EventBridge manages concurrency; no load balancer needed

### Fault Tolerance
| Layer | Redundancy | Failover Time | Data Loss Risk |
|-------|------------|---------------|----------------|
| **L1** | Per-instance; no replication | Instant (new instance) | None (rebuilt from L2) |
| **L2** | 2 replicas per shard (multi-AZ) | < 30s (ElastiCache auto) | Last few async writes (acceptable for cache) |
| **L3** | 400+ PoPs; anycast routing | Seconds (DNS TTL) | None (re-fetched from origin) |
| **Invalidation** | EventBridge retry + DLQ | Minutes (replay) | None (idempotent events) |

### Availability & Disaster Recovery
| Metric | Target | Strategy |
|--------|--------|----------|
| **RTO (Recovery Time Objective)** | < 5 min | Multi-AZ L2; multi-region L3; L1 stateless |
| **RPO (Recovery Point Objective)** | < 1 min (invalidation) | EventBridge replay; CDC catch-up |
| **Multi-Region** | Active-active | L2: Global Datastore (Redis Enterprise) or cross-region replication; L3: CloudFront global; App: multi-region deployment |
| **Backup** | N/A for cache | Source of truth is DB; cache rebuilds from DB |

### Performance Optimization
| Optimization | Implementation | Impact |
|--------------|----------------|--------|
| **Connection pooling** | Redis client pool (size = 2× CPU cores) | Reduces connection overhead; ~30% latency improvement |
| **Pipelining** | Batch `GET`/`SET` for multi-key ops | Reduces RTT; 2-5× throughput for batch workloads |
| **Lua scripting** | Atomic `GET+DEL`, `CAS`, `INCR+TTL` | Eliminates round-trips; prevents races |
| **Compression** | Snappy/Zstd for values > 1 KB | 2-3× memory savings; < 50 µs CPU overhead |
| **L1 warmup** | Background goroutine pre-loads top-N keys on startup | Reduces cold-start miss storm |
| **Jittered TTL** | `TTL = base + random(0, base*0.1)` | Desynchronizes expiry; prevents stampede |
| **Versioned cache keys** | `/v{version}/resource` for L3 | Instant invalidation; no API call latency |

---

## 9. Security & Data Protection

### Authentication
- **Service-to-service**: mTLS via AWS PrivateLink; IAM roles for Lambda/ECS tasks
- **Cache admin API**: JWT validated at API Gateway; scopes: `cache:read`, `cache:write`, `cache:admin`

### Authorization
- **Namespace isolation**: Key prefix includes tenant/env (`prod:tenantA:user:123`)
- **IAM policies**: Lambda execution role scoped to specific ElastiCache cluster ARN
- **CloudFront**: Signed URLs/cookies for private content; Lambda@Edge validates JWT

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In transit (App ↔ L2)** | TLS 1.3 (ElastiCache in-transit encryption) |
| **In transit (App ↔ L3)** | HTTPS (CloudFront managed certs) |
| **At rest (L2)** | AES-256 (ElastiCache at-rest encryption; KMS key) |
| **At rest (L3)** | SSE-S3 (S3 origin) / CloudFront edge encryption |
| **At rest (Config/Idempotency)** | DynamoDB encryption at rest (AWS managed key) |

### PII / Sensitive Data
- **No PII in cache keys** — keys are opaque identifiers
- **PII in values** — encrypted at application layer before `SET` (envelope encryption with KMS DEK)
- **TTL enforcement** — sensitive data (tokens, PII) uses short TTL (≤ 60s); no L3 caching
- **Audit logging** — all `GET`/`SET`/`DELETE` for sensitive prefixes logged to CloudWatch (data access audit)

### Abuse Prevention
- **Per-tenant rate limits** at API Gateway (token bucket; 10K RPM default)
- **L2 connection limits** per client IP (ElastiCache security group + client-side pool sizing)
- **Key size limit** — 512 KB max; reject larger with `413 Payload Too Large`
- **Scan protection** — `SCAN` only via admin API; blocked in client library

### Audit Logging
- **CloudTrail**: All ElastiCache/CloudFront/DynamoDB/EventBridge control-plane actions
- **Data-plane**: Custom structured logs (JSON) for cache operations on sensitive keys
- **Retention**: 90 days hot (CloudWatch Logs); 7 years cold (S3 Glacier)

---

## 10. Observability & Operations

### Metrics (CloudWatch + Custom Prometheus)

| Metric | Tier | Target | Alert Threshold |
|--------|------|--------|-----------------|
| `CacheHitRate` | L1 | ≥ 80% of L2 hits | < 50% for 5m |
| `CacheHitRate` | L2 | ≥ 99% | < 98% for 5m |
| `CacheHitRate` | L3 | ≥ 90% (cacheable) | < 80% for 15m |
| `GetLatency.p50` | L1 | < 50 µs | > 200 µs |
| `GetLatency.p99` | L1 | < 100 µs | > 500 µs |
| `GetLatency.p50` | L2 | < 300 µs | > 1 ms |
| `GetLatency.p99` | L2 | < 1 ms | > 5 ms |
| `MemoryUtilization` | L2 | < 70% | > 85% for 10m |
| `EvictionRate` | L2 | < 100/s | > 1000/s for 5m |
| `InvalidationLag` | Pipeline | < 100 ms | > 30s for 5m |
| `ReplicationLag` | L2 | < 100 ms | > 1s for 5m |
| `CircuitBreakerOpen` | L2 | 0 | > 0 for 1m |
| `StampedeDetected` | L2 | 0 | > 0 (any) |

### Logging
- **Structured JSON** with fields: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `operation`, `tier`, `key_hash`, `latency_ms`, `hit_miss`, `error`
- **Sampling**: 100% errors; 1% successes (adaptive via X-Ray)
- **Correlation**: `X-Request-ID` propagated through all tiers; X-Ray trace ID in logs

### Distributed Tracing (X-Ray)
- **Annotations**: `cache.tier`, `cache.hit`, `cache.key_prefix`, `cache.latency_ms`
- **Subsegments**: L1 check, L2 GET, L3 check, DB query, invalidation publish
- **Sampling rule**: 100% for errors/latency > p99; 5% baseline

### Alerting (CloudWatch Alarms → SNS → PagerDuty/Slack)

| Alarm | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `L2HitRateLow` | `< 98%` for 5m | Critical | Check eviction rate; scale cluster; investigate cold keys |
| `L2LatencyHigh` | `p99 > 5ms` for 5m | Critical | Check CPU/memory; hot key; slow Lua script; failover? |
| `L2MemoryHigh` | `> 85%` for 10m | Warning | Add shards; increase node size; tune LFU |
| `InvalidationLagHigh` | `> 30s` for 5m | Warning | Check Lambda errors; DLQ depth; CDC lag |
| `CircuitBreakerOpen` | `> 0` for 1m | Critical | Check L2 health; failover; fallback to DB |
| `StampedeDetected` | `> 0` | Critical | Verify lease token working; check TTL jitter |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **L2 hit rate drop** | `CloudWatch` → `EvictionRate`, `MemoryUtilization`, `KeyspaceMisses` | 1. Scale cluster (add shards) 2. Identify cold keys (SCAN + TTL) 3. Warm L2 from DB |
| **L2 node failover** | ElastiCache event → `FailoverComplete` | 1. Verify replica promoted 2. Client library auto-redirects 3. Monitor hit rate recovery |
| **Invalidation pipeline stuck** | DLQ depth > 0; Lambda errors | 1. Inspect DLQ messages 2. Fix root cause (schema, permissions) 3. Replay DLQ |
| **Hot key overload** | Single shard CPU > 90%; `commandstats` shows key | 1. Create suffixed copies (`key#1`..`key#N`) 2. Update app to read random suffix 3. Monitor shard balance |
| **L3 stale content** | User reports; `CacheHitRate` high but version old | 1. Invalidate via versioned key (deploy new version) 2. Or CloudFront API invalidation 3. Audit TTL config |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|------------------------|
| **Three-tier hierarchy (L1/L2/L3)** | L1 absorbs hot keys (sub-µs); L2 provides shared capacity (sub-ms); L3 offloads origin globally | Two-tier (L2 only) — higher latency for hot keys; L1 only — no sharing, memory waste |
| **Cache-aside default** | Simplicity; cache never talks to DB; app controls loading; delete-on-write is idempotent | Read-through — hides logic in cache lib; Write-through — slower writes for all keys |
| **Write-through only for critical keys** | Inventory/pricing need read-after-write; most data tolerates seconds of staleness | Write-through for all — 5K writes × 2 RTT = 10K extra ops/sec; unnecessary cost |
| **LFU eviction at L2** | Resists scan pollution; stable hot set; Redis `allkeys-lfu` is production-hardened | LRU — vulnerable to one-off scans evicting hot keys; TTL-only — no memory pressure relief |
| **Lease token + jittered TTL for stampede** | Lease serializes reload (one client); jitter desynchronizes expiry; both from Facebook memcache paper | Mutex only — doesn't help distributed clients; probabilistic early expiry — complex |
| **Event-driven invalidation (CDC → EventBridge → Lambda)** | Guarantees every committed write produces invalidation; replayable; decoupled from app | App-driven invalidation — missed on crash; TTL-only — staleness unbounded |
| **Versioned cache keys for L3** | Instant invalidation (new URL); no CloudFront API latency/quota | CloudFront Invalidation API — minutes to propagate; 3000 paths/request limit |
| **Smart client routing (no proxy)** | Saves 1 network hop; sub-ms latency; client caches slot map | Proxy (Twemproxy/Envoy) — adds hop; single point of failure; extra infra |
| **In-process L1 (not sidecar)** | Zero network latency; no extra container; per-instance isolation | Sidecar Memcached — adds ~500 µs; extra resource; shared nothing benefit lost |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Write-behind (write-back)** | Data loss on node crash unacceptable; cache not source of truth |
| **Memcached for L2** | No data structures (sorted sets for leaderboards, streams for invalidation); no built-in HA/replication; no Lua atomicity |
| **DynamoDB DAX for L2** | Only works with DynamoDB; we use Aurora/PostgreSQL; no sorted sets/streams |
| **Single global Redis (no cluster)** | Memory limited to one node (32 GB); 1 TB requires cluster |
| **Proxy-based routing (Twemproxy)** | Extra hop (~500 µs); proxy becomes bottleneck; slot map stale during resharding |
| **Synchronous invalidation (wait for all tiers)** | Adds 100-500 ms to write path; L3 invalidation takes minutes |
| **No L1 (direct to L2)** | Hot keys (celebrity, flash sale) saturate L2 shard; L1 absorbs 80% of hits |
| **LRU at L2** | Scan pollution evicts hot keys; LFU better for stable working set |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **L1 inconsistency window** | Stale reads up to invalidation lag (~500 ms) | Short TTL for sensitive data; versioned reads for critical paths |
| **L3 invalidation latency** | Minutes via API; instant via versioned keys | Use versioned keys for deployments; API for emergency |
| **L2 async replication** | Failover can lose last few writes | Acceptable for cache; DB is source of truth |
| **Hot key single-shard limit** | One key can saturate a shard | Suffix replication (`key#1`..`key#N`); L1 absorption |
| **Cold start miss storm** | New instances/regions hit DB hard | Warmup jobs; L1 pre-load; staggered deployment |
| **Pattern invalidation at L2** | `SCAN` + `DEL` is slow for large patterns | Tag-based invalidation (Redis sets per tag); limit pattern scope |

### Future Improvements

| Improvement | Description | Effort |
|-------------|-------------|--------|
| **Predictive warming** | ML model predicts hot keys from access logs; pre-populates L1/L2 | Medium |
| **Adaptive TTL** | TTL adjusted based on write frequency (hot keys → shorter TTL) | Medium |
| **L2 → L3 direct write** | Lambda@Edge writes to L2 on L3 miss (reverse cache-aside) | High |
| **Cross-region L2 active-active** | Redis Enterprise Active-Active or custom CRDT | High |
| **Cache admission policy** | Only cache values with estimated reuse (frequency/size) | Low |
| **Compressed L1** | In-process compression for large values (> 10 KB) | Low |

---

## Interview Summary

### Core Architectural Decisions
1. **Three-tier cache hierarchy** — L1 (in-process, sub-µs) absorbs hot keys; L2 (ElastiCache Redis Cluster, sub-ms) provides shared capacity with LFU eviction; L3 (CloudFront, global edge) offloads 50%+ of cacheable traffic.
2. **Cache-aside with delete-on-write** — Default strategy; write-through reserved for critical keys (pricing, inventory) requiring read-after-write consistency. Deletes are idempotent; updates race.
3. **Hybrid invalidation** — TTL bounds staleness; event-driven (CDC → EventBridge → Lambda) provides sub-second invalidation for L1/L2; versioned cache keys enable instant L3 invalidation.
4. **Stampede protection via leases + jittered TTL** — Redis `SET NX` lease token (10s) serializes reload; random TTL offset (±10%) desynchronizes mass expiry. Based on Facebook memcache paper.
5. **Smart client routing + hot key suffix replication** — Client-side slot map eliminates proxy hop; hot keys replicated across shards via suffixed copies (`key#1`..`key#N`) with random read selection.

### Biggest Technical Challenges
1. **Hot key mitigation** — Single key can saturate a Redis shard. Solution: L1 absorption + L2 suffix replication + L3 edge caching.
2. **Cache stampede on expiry** — Thousands of concurrent misses on hot key. Solution: Lease token (single-flight) + jittered TTL + stale-while-revalidate.
3. **Invalidation consistency vs latency** — Synchronous invalidation adds write latency; async risks stale reads. Solution: Hybrid — write-through for critical keys (L2 sync, L1/L3 async); cache-aside for rest (TTL + event-driven).
4. **Cold start / deployment miss storms** — New instances/regions have empty caches. Solution: Background warmup jobs; L1 pre-load top-N; staggered rollouts; L3 pre-warmed via versioned keys.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Latency** | Eventual (≤ TTL) for 95% data | Strong consistency for non-critical data |
| **Memory vs Hit Rate** | 2 TB L2 for 99% hit rate | Cost of 100 r6g.xlarge nodes (~$200K/mo) |
| **Invalidation Speed vs Complexity** | Event-driven pipeline (CDC + EventBridge) | Operational complexity vs TTL-only simplicity |
| **L1 Isolation vs Sharing** | Per-instance (no sharing) | Memory duplication for hot keys (mitigated by small L1) |

### Potential Follow-up Questions
1. **How would you handle a flash sale where one product key gets 100K QPS?**
   - L1 absorbs on each instance; L2 suffix replication (`sku#1`..`sku#10`) spreads across shards; L3 caches product page HTML; write-through for inventory decrement with Lua atomic `DECR` + TTL.
2. **What if the CDC pipeline lags 10 minutes?**
   - Alert fires; TTL bounds staleness (max 60s for profiles, 5s for pricing); manual invalidation API for emergency; investigate DMS/Debezium capacity.
3. **How do you prevent a bad deployment from poisoning the cache?**
   - Versioned cache keys (`/v42/...`); blue/green deployment warms new version before cutover; canary with cache hit rate comparison; instant rollback via version switch.
4. **Why not use DynamoDB DAX instead of ElastiCache?**
   - DAX only caches DynamoDB; our source of truth is Aurora/PostgreSQL. Also DAX lacks sorted sets, streams, Lua scripting needed for leaderboards, rate limiting, atomic ops.
5. **How does L1 know to evict a key invalidated in L2?**
   - Invalidation Lambda publishes to Redis Pub/Sub channel `cache:invalidate:{namespace}`; all app instances subscribe locally and evict matching keys in-process. Best-effort; TTL is safety net.

---

*Document generated following Generic_format.md template. All claims trace to: grokking-system-design (caching.md, caching-strategies.md, redis-vs-memcached.md, memcached-at-facebook.md, redis-internals.md, consistent-hashing.md, circuit-breaker.md), awesome-system-design (fundamentals/caching.md, solutions/distributed-cache.md, case-studies/distributed-cache.md, patterns/scaling-reads.md), system-design-primer (query_cache, cache topics), system-design-explainer (NOTES.md cross-cutting patterns).*