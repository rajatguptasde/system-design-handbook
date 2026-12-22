# System Design: Multi-Level Caching Strategy

## 1. Problem Understanding

### Problem Statement
Design a multi-level caching strategy that provides sub-millisecond to low-millisecond read latency across diverse workloads by layering caches at different proximity levels: L1 (in-process), L2 (distributed Redis), and L3 (CDN/edge). The system must handle cache invalidation, stampede protection, hot key mitigation, and consistency guarantees while operating within defined memory and cost budgets.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What data types are cached? | User profiles, product catalogs, rendered HTML fragments, API responses, computed aggregates |
| What are the read/write ratios? | Read-heavy: 95/5 for profiles/catalogs; 80/20 for personalized feeds; 50/50 for counters |
| What staleness is acceptable? | Profiles: 60s; Product prices: 5s (write-through); Feed items: 300s; Counters: eventual |
| What is the scale? | 10M DAU, 500K QPS peak, 1TB hot data, 100GB/day new writes |
| Multi-region? | Yes, active-active in 3 regions (us-east-1, eu-west-1, ap-southeast-1) |
| Consistency requirements? | Read-your-writes for user-owned data; eventual for shared data |

### Scope & Assumptions
**In Scope:**
- Three-tier cache hierarchy (L1/L2/L3) with promotion/demotion policies
- Cache-aside as default strategy; write-through for critical data; write-behind for counters
- Invalidation via TTL + event-based (CDC) + explicit API
- Stampede protection via leases, jittered TTLs, and early recomputation
- Hot key detection and replication (L1 pinning, L2 suffix sharding)
- Cross-region cache coherence via async replication + invalidation events

**Out of Scope:**
- Database sharding design (assumed pre-sharded)
- Full CDN configuration (CloudFront behaviors assumed)
- Client-side browser caching (handled via Cache-Control headers)
- ML-based predictive warming (future enhancement)

### Actors / User Roles
| Actor | Interaction |
|-------|-------------|
| API Gateway / Backend Services | Primary cache consumers (read/write) |
| Cache Invalidation Service | Publishes invalidation events on data mutations |
| Cache Warmers | Background jobs for predictive pre-population |
| Operations Team | Monitors hit rates, latency, memory; tunes TTLs |
| End Users | Beneficiaries of low-latency responses |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Get/Set/Delete key-value pairs with optional TTL | P0 |
| FR2 | Tier-aware operations: read from L1→L2→L3→DB; write to L1+L2 (async L3) | P0 |
| FR3 | Explicit invalidation by key, prefix, or tag | P0 |
| FR4 | Cache warming API for bulk pre-population | P1 |
| FR5 | Hot key detection and automatic replication | P1 |
| FR6 | Stampede protection (leases, coalescing, early refresh) | P0 |
| FR7 | Tier promotion/demotion based on access frequency | P1 |
| FR8 | Cross-region invalidation propagation (< 500ms) | P1 |
| FR9 | Metrics: hit rate per tier, latency percentiles, memory pressure | P0 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | L1 read latency (hit) | < 100 µs (p99) |
| NFR2 | L2 read latency (hit) | < 2 ms (p99) |
| NFR3 | L3 read latency (hit) | < 10 ms (p99) |
| NFR4 | Overall cache hit rate (L1+L2+L3) | > 99% |
| NFR5 | L1 memory per instance | ≤ 512 MB |
| NFR6 | L2 cluster memory | ≤ 2 TB (64 nodes × 32 GB) |
| NFR7 | Availability | 99.99% (cache degradation ≠ outage) |
| NFR8 | Invalidation propagation latency | < 500 ms cross-region |
| NFR9 | Stampede DB load amplification | ≤ 2× baseline on hot key expiry |

### Out of Scope
- Cache admission policies (ML-based)
- Encrypted cache entries (handled at application layer)
- Cache-as-a-service multi-tenancy
- Offline/edge device caching

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| DAU | 10M | Given |
| Peak QPS | 500K | DAU × 50 req/day ÷ 86400 × 3 (peak factor) |
| Read QPS | 475K | 95% reads |
| Write QPS | 25K | 5% writes |
| Concurrent users | 500K | Peak QPS × 1s think time |

### Read / Write Ratio by Data Type
| Data Type | Read % | Write % | QPS (Read) | QPS (Write) |
|-----------|--------|---------|------------|-------------|
| User Profiles | 98% | 2% | 150K | 3K |
| Product Catalog | 99% | 1% | 200K | 2K |
| Personalized Feeds | 90% | 10% | 80K | 9K |
| Counters/Metrics | 50% | 50% | 25K | 25K |
| Rendered Fragments | 95% | 5% | 20K | 1K |

### Storage Estimation
| Tier | Hot Data Size | Entry Count | Avg Entry Size | Memory Budget | Nodes |
|------|---------------|-------------|----------------|---------------|-------|
| L1 (per instance) | 500 MB | 500K | 1 KB | 512 MB | N (per service instance) |
| L2 (Redis cluster) | 1.5 TB | 1.5B | 1 KB | 2 TB | 64 (32 shards × 2 replicas) |
| L3 (CloudFront) | 500 GB | 500M | 1 KB | Managed | Edge locations |

**L2 Sizing Detail:**
- 1.5 TB hot data ÷ 32 GB/node = 47 nodes → 64 nodes with 1 replica (32 shards)
- Each shard: 32 GB primary + 32 GB replica = 64 GB per shard pair
- Headroom: 30% for overhead, replication buffer, key metadata

### Bandwidth Estimation
| Direction | Volume | Calculation |
|-----------|--------|-------------|
| L1→L2 (misses) | 5 GB/s | 500K QPS × 5% L1 miss × 2 KB |
| L2→L3 (misses) | 500 MB/s | 500K QPS × 0.5% L2 miss × 2 KB |
| L3→Origin (misses) | 50 MB/s | 500K QPS × 0.05% L3 miss × 2 KB |
| Invalidation events | 100 MB/s | 25K writes × 4 KB event × 3 regions |

### Key Observations
1. **L1 absorbs 95% of reads** — critical for latency; small memory, high hit rate due to temporal locality
2. **L2 handles 99.5% of remaining** — the workhorse; sized by memory not throughput
3. **L3 offloads origin** — CDN absorbs static/semi-static fragments; 99.95% hit rate target
4. **Miss rate amplification** — 5% L1 miss → 0.5% L2 miss → 0.05% L3 miss = 0.000125% DB hit rate
5. **Write path** — 25K writes/s invalidate L1 (local) + L2 (pub/sub) + L3 (async tag invalidation)

---

## 4. API Design

### API Endpoints
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/cache/v1/{namespace}/{key}` | Read with tier fallback (L1→L2→L3→DB) |
| `PUT` | `/cache/v1/{namespace}/{key}` | Write to L1+L2; async invalidate L3 |
| `DELETE` | `/cache/v1/{namespace}/{key}` | Invalidate across all tiers |
| `POST` | `/cache/v1/{namespace}/invalidate` | Bulk invalidate by prefix/tags |
| `POST` | `/cache/v1/{namespace}/warm` | Bulk pre-populate (warming) |
| `GET` | `/cache/v1/{namespace}/{key}/meta` | Get tier location, TTL, access stats |
| `POST` | `/cache/v1/admin/hotkeys/detect` | Trigger hot key analysis |

### Request / Response

**GET Request:**
```http
GET /cache/v1/user/profile:12345
Accept: application/json
X-Request-ID: req-abc123
X-Consistency: read-your-writes  # optional: strong | eventual
```

**GET Response (Hit):**
```json
{
  "value": { "id": 12345, "name": "Alice", "tier": "premium" },
  "meta": {
    "tier": "L1",
    "ttl_remaining_ms": 45000,
    "version": 42,
    "last_accessed": "2026-01-15T10:30:00.123Z"
  }
}
```

**GET Response (Miss - from DB):**
```json
{
  "value": { "id": 12345, "name": "Alice", "tier": "premium" },
  "meta": {
    "tier": "DB",
    "ttl_remaining_ms": 60000,
    "version": 42,
    "populated_tiers": ["L1", "L2"]
  }
}
```

**PUT Request:**
```http
PUT /cache/v1/user/profile:12345
Content-Type: application/json
X-Request-ID: req-def456
X-Write-Strategy: write-through  # cache-aside | write-through | write-behind

{
  "value": { "id": 12345, "name": "Alice Updated", "tier": "premium" },
  "ttl_seconds": 60,
  "tags": ["user:12345", "profile"]
}
```

**Invalidate Request:**
```http
POST /cache/v1/user/invalidate
Content-Type: application/json

{
  "keys": ["profile:12345", "settings:12345"],
  "prefixes": ["feed:12345:"],
  "tags": ["user:12345"],
  "propagate_cross_region": true
}
```

### Authentication / Authorization
- Service-to-service: mTLS + SPIFFE identities
- API Gateway validates JWT with `cache:read` / `cache:write` scopes
- Namespace isolation: each service owns its namespace (e.g., `user:`, `product:`, `feed:`)

### Idempotency
- PUT with `If-Match: <version>` for optimistic concurrency
- Invalidate is idempotent (delete semantics)
- Warming uses `PUT` with `If-None-Match: *` to avoid overwrites

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| 404 | Key not found in any tier | No (cache miss is valid) |
| 409 | Version mismatch (CAS) | Yes (with backoff) |
| 429 | Rate limited (per namespace) | Yes (exponential backoff) |
| 503 | L2/L3 unavailable (degraded mode) | Yes (serve from L1/DB) |
| 504 | L2 timeout (> 100ms) | Yes (fallback to L3/DB) |

---

## 5. Data Model & Database Design

### Core Entities

#### CacheEntry (Logical — exists in all tiers)
| Field | Type | Description |
|-------|------|-------------|
| `key` | string | Composite: `namespace:entity:id` (e.g., `user:profile:12345`) |
| `value` | bytes | Serialized payload (JSON, msgpack, protobuf) |
| `version` | uint64 | Monotonic version for CAS and invalidation ordering |
| `ttl_ms` | int64 | Time-to-live in milliseconds (0 = no expiry) |
| `created_at` | timestamp | Entry creation time |
| `last_accessed` | timestamp | Last read time (for LRU/LFU) |
| `access_count` | uint64 | Access frequency (for hot key detection) |
| `tier` | enum | Current highest tier: L1, L2, L3, DB |
| `tags` | string[] | Invalidation tags (e.g., `["user:12345", "profile"]`) |

#### TierConfig (Per-namespace configuration)
| Field | Type | Description |
|-------|------|-------------|
| `namespace` | string | e.g., `user`, `product`, `feed` |
| `l1_enabled` | bool | Enable in-process cache |
| `l1_max_entries` | int | Max entries per instance (default: 500K) |
| `l1_ttl_default_ms` | int | Default TTL for L1 (default: 30s) |
| `l2_ttl_default_ms` | int | Default TTL for L2 (default: 300s) |
| `l3_ttl_default_ms` | int | Default TTL for L3 (default: 3600s) |
| `write_strategy` | enum | `cache-aside` | `write-through` | `write-behind` |
| `invalidation_mode` | enum | `ttl-only` | `event-based` | `hybrid` |
| `hot_key_threshold_qps` | int | QPS per key to trigger replication (default: 1000) |
| `stampede_protection` | enum | `lease` | `coalesce` | `early-refresh` | `all` |

#### InvalidationEvent (Published to EventBridge/Kafka)
| Field | Type | Description |
|-------|------|-------------|
| `event_id` | uuid | Unique event identifier |
| `event_type` | enum | `key_delete` | `prefix_delete` | `tag_delete` | `version_bump` |
| `namespace` | string | Affected namespace |
| `keys` | string[] | Specific keys (for key_delete) |
| `prefixes` | string[] | Prefixes (for prefix_delete) |
| `tags` | string[] | Tags (for tag_delete) |
| `new_version` | uint64 | For version_bump |
| `source_region` | string | Origin region |
| `timestamp` | timestamp | Event creation time |
| `causation_id` | uuid | Request ID that triggered this |

### Database Selection

| Tier | Technology | Justification |
|------|------------|---------------|
| **L1 (In-Process)** | Go `sync.Map` / Java `Caffeine` / Python `cachetools` | Sub-µs latency, no network hop, per-instance isolation, automatic GC |
| **L2 (Distributed)** | **Amazon ElastiCache (Redis Cluster)** | Sub-ms latency, built-in clustering (16K slots), replication, pub/sub for invalidation, Lua scripting for atomic ops, TTL support, sorted sets for hot key tracking |
| **L3 (Edge/CDN)** | **Amazon CloudFront** + **S3** (for objects) | Global edge network, 400+ PoPs, cache-tag invalidation, `Cache-Control` headers, shielded origin |
| **Source of Truth** | **Amazon Aurora (PostgreSQL)** / **DynamoDB** | ACID for user data; high-write for counters; CDC via DMS → EventBridge |

**Why not Memcached for L2?** Redis provides: pub/sub for real-time invalidation, data structures (sorted sets for hot key ranking, streams for write-behind), Lua for atomic check-and-set, persistence for warm restarts. Memcached is simpler but lacks invalidation primitives critical for multi-tier coherence.

**Why not DynamoDB for L2?** Latency (1-2ms p99 vs <1ms for Redis), cost at 500K QPS, no native pub/sub for invalidation. DynamoDB Accelerator (DAX) is an option but adds another layer; Redis is purpose-built for caching.

### Schema Design (Redis L2)

```
# Primary entry (Hash for memory efficiency)
HSET cache:user:profile:12345 value "<msgpack>" version 42 ttl_ms 60000 created_at 1705312200000 tags "user:12345,profile"

# Expiry index (Sorted Set for TTL scanning)
ZADD cache:expiry:user:profile 1705312260000 "user:profile:12345"

# Access tracking for hot key detection (Sorted Set, windowed)
ZINCRBY cache:hotkeys:user:profile 1 "user:profile:12345"  # per-minute window
EXPIRE cache:hotkeys:user:profile 120  # 2-min rolling window

# Version index for CAS
SET cache:version:user:profile:12345 42 EX 86400

# L1 invalidation channel (Redis Pub/Sub)
PUBLISH cache:invalidate:user "{\"keys\":[\"profile:12345\"],\"version\":43}"
```

### Indexing Strategy
| Query Pattern | Index |
|---------------|-------|
| Get by key | Primary hash key (O(1)) |
| TTL expiry scan | Sorted set by `expiry_ts` (range query) |
| Hot key detection | Sorted set by access count (top-K per namespace) |
| Version check | Separate key `cache:version:{key}` (O(1)) |
| Tag-based invalidation | Redis Set per tag: `cache:tag:user:12345` → members = keys |

### Partitioning / Sharding
- **L2 (Redis Cluster):** 16,384 hash slots → 32 primary shards (512 slots each)
- **Key hashing:** CRC16(key) mod 16384 → slot → shard
- **Hot key mitigation:** Suffix sharding for detected hot keys (e.g., `key#1`, `key#2` → different slots)
- **Cross-region:** Separate Redis clusters per region; async replication via EventBridge → Lambda → Redis `REPLICAOF` / `MIGRATE` or custom sync

### Data Lifecycle
| Phase | Action | Trigger |
|-------|--------|---------|
| Creation | Write to L1 + L2 (async L3) | PUT API / DB write-through |
| Access | Update `last_accessed`, `access_count` | GET hit |
| Promotion | L2→L1 on repeated access (>3 in 10s) | Background analyzer |
| Demotion | L1→L2 on memory pressure (LRU) | L1 eviction |
| Invalidation | Delete from L1 (local), L2 (pub/sub), L3 (tag API) | DB write / explicit API |
| Expiry | Janitor removes from L2; L1/L3 TTL auto-evict | TTL reached |
| Cold eviction | LRU eviction when memory > 90% | Memory pressure |

---

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    subgraph Client["Client Layer"]
        App[Application Services]
        GW[API Gateway]
    end

    subgraph L1["L1: In-Process Cache (per instance)"]
        L1Cache[(In-Memory Map\nCaffeine / sync.Map)]
        L1Janitor[Janitor: LRU/TTL]
    end

    subgraph L2["L2: Distributed Cache (Redis Cluster)"]
        L2Proxy[Redis Client\n(Smart Routing)]
        L2Primary1[Shard 1 Primary]
        L2Replica1[Shard 1 Replica]
        L2PrimaryN[Shard N Primary]
        L2ReplicaN[Shard N Replica]
        L2PubSub[Pub/Sub:\nInvalidation Channel]
        L2HotKeys[Hot Key Tracker\nSorted Sets]
    end

    subgraph L3["L3: Edge Cache (CDN)"]
        CF[CloudFront\n400+ PoPs]
        S3[(S3: Large Objects)]
        CFTags[Cache-Tag\nInvalidation API]
    end

    subgraph Data["Data Layer"]
        DB[(Aurora / DynamoDB)]
        CDC[Change Data Capture\nDMS / Logical Replication]
    end

    subgraph Async["Async / Control Plane"]
        EB[EventBridge\nInvalidation Events]
        LambdaInv[Lambda:\nInvalidation Processor]
        LambdaWarm[Lambda:\nCache Warmer]
        LambdaHot[Lambda:\nHot Key Analyzer]
        CW[CloudWatch\nMetrics/Alerts]
        XRay[X-Ray\nTracing]
    end

    App --> L1Cache
    App --> L2Proxy
    GW --> CF
    CF --> S3
    CF -->|Origin Shield| L2Proxy
    L1Cache -.->|Miss| L2Proxy
    L2Proxy -.->|Miss| CF
    CF -.->|Miss| DB
    App -->|Write| DB
    DB --> CDC
    CDC --> EB
    EB --> LambdaInv
    LambdaInv --> L1Cache
    LambdaInv --> L2PubSub
    LambdaInv --> CFTags
    EB --> LambdaWarm
    LambdaWarm --> L2Proxy
    L2HotKeys --> LambdaHot
    LambdaHot --> L2Proxy
    App -.->|Metrics| CW
    App -.->|Traces| XRay
    L2Proxy -.->|Metrics| CW
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **Application Services** | Business logic; cache-aside read; write-through/write-behind writes; emit invalidation events | Go/Java/Python + cache client library |
| **L1 In-Process Cache** | Ultra-fast reads (<100µs); per-instance LRU/TTL; local invalidation via pub/sub | Caffeine (Java), sync.Map + janitor (Go), cachetools (Python) |
| **L2 Redis Cluster** | Shared cache tier; sub-ms latency; clustering, replication, pub/sub, Lua scripting | ElastiCache Redis Cluster (32 shards, 2 replicas) |
| **L3 CloudFront** | Global edge caching; static/semi-static objects; cache-tag invalidation | CloudFront + S3 (for objects > 100KB) |
| **Invalidation Processor (Lambda)** | Consumes CDC events; fans out to L1 (pub/sub), L2 (pub/sub), L3 (tag API) | Lambda + EventBridge |
| **Cache Warmer (Lambda)** | Predictive pre-population; scheduled + event-driven | Lambda + EventBridge Scheduler |
| **Hot Key Analyzer (Lambda)** | Detects hot keys from L2 access stats; triggers suffix replication | Lambda + CloudWatch Metrics |
| **Source DB (Aurora/DynamoDB)** | System of record; CDC for invalidation | Aurora PostgreSQL / DynamoDB |
| **Observability** | Metrics, logs, traces, alerts | CloudWatch, X-Ray, Prometheus/Grafana |

### Communication Patterns

| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| App → L1 | In-process call | Function call | < 100 µs |
| App → L2 | Request/Response | Redis RESP3 (TCP) | < 2 ms (p99) |
| App → L3 | HTTP GET | HTTPS (TLS 1.3) | < 10 ms (p99) |
| App → DB | Request/Response | PostgreSQL wire / DynamoDB HTTP | < 50 ms (p99) |
| DB → CDC → EventBridge | Async event | DMS / Logical replication → EventBridge | < 500 ms |
| EventBridge → Lambda (Invalidation) | Async event | EventBridge → Lambda | < 100 ms |
| Lambda → L1/L2/L3 Invalidation | Fan-out | Redis Pub/Sub, CloudFront API | < 200 ms |
| L2 Replication (cross-region) | Async replication | Custom / Redis GEO | < 5 s (eventual) |

### Request / Data Flow

**Read Path (Cache Hit L1):**
```
1. App calls cache.Get(key)
2. L1: Check in-process map → HIT
3. Return value, update access stats (async)
4. Latency: ~50 µs
```

**Read Path (L1 Miss → L2 Hit):**
```
1. App calls cache.Get(key)
2. L1: Miss → call L2 client
3. L2: Smart client routes to shard → GET key
4. L2: HIT → return value
5. App: Populate L1 (async, fire-and-forget)
6. Return value
7. Latency: ~1.5 ms
```

**Read Path (Full Miss → DB):**
```
1. App: L1 miss → L2 miss → L3 miss (if applicable)
2. App: Query DB
3. DB: Return row
4. App: Write to L1 + L2 (async L3 via origin shield)
5. Return value
6. Latency: ~50 ms (DB-bound)
```

**Write Path (Write-Through):**
```
1. App: DB transaction (commit)
2. DB: CDC captures change → EventBridge
3. App: cache.Set(key, value, strategy=write-through)
4. L1: Set local
5. L2: SET key + PUBLISH invalidation (version bump)
6. L3: Async CloudFront tag invalidation (via Lambda)
6. Return success
```

**Invalidation Flow:**
```
1. DB write → CDC → EventBridge event: {keys, prefixes, tags, version}
2. Lambda Invalidator (per region):
   a. L1: PUBLISH to Redis channel → local subscribers evict
   b. L2: PUBLISH to Redis channel → all cluster nodes evict
   c. L3: CloudFront InvalidateCacheTag API (async, batched)
3. Cross-region: EventBridge global endpoint → same in each region
```

### Technology Choices Justification

| Choice | Alternatives Considered | Rationale |
|--------|------------------------|-----------|
| **ElastiCache Redis Cluster** | Self-managed EC2 Redis, Memcached, DAX | Managed ops, Cluster mode (auto-sharding), Multi-AZ, Pub/Sub, Lua, persistence |
| **CloudFront for L3** | Fastly, Cloudflare, Akamai | AWS native, cache-tag invalidation, Origin Shield, integrated with S3/ALB/Lambda@Edge |
| **EventBridge for Invalidation** | Kafka (MSK), SNS, Kinesis | Serverless, cross-region, schema registry, replay, dead-letter, cost-effective at scale |
| **Lambda for Processors** | ECS Fargate, EC2, Step Functions | Event-driven, auto-scale to zero, <100ms cold start, pay-per-invocation |
| **Aurora + DMS for CDC** | DynamoDB Streams, Debezium on EKS | Aurora: SQL + CDC; DMS: managed, multi-target; Debezium: more control but ops burden |
| **In-Process L1 (Caffeine/sync.Map)** | No L1, shared L2 only | 10-100x latency improvement for hot keys; negligible memory cost |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Tiered Read with Promotion

```mermaid
sequenceDiagram
    participant App
    participant L1
    participant L2
    participant L3
    participant DB
    participant Promoter

    App->>L1: Get(key)
    alt L1 Hit
        L1-->>App: Value (tier=L1)
        L1->>Promoter: Record access (async)
    else L1 Miss
        App->>L2: Get(key)
        alt L2 Hit
            L2-->>App: Value (tier=L2)
            App->>L1: Set(key, value)  # Promote to L1
            L1->>Promoter: Record access (async)
        else L2 Miss
            App->>L3: Get(key)  # Via CloudFront
            alt L3 Hit
                L3-->>App: Value (tier=L3)
                App->>L2: Set(key, value)  # Promote to L2
                App->>L1: Set(key, value)  # Promote to L1
            else L3 Miss
                App->>DB: Query(key)
                DB-->>App: Value
                App->>L3: Set(key, value)  # Populate L3 (if cacheable)
                App->>L2: Set(key, value)
                App->>L1: Set(key, value)
            end
        end
    end
```

**Promotion Logic (Background):**
- L2→L1: Key accessed ≥3 times in 10s window → replicate to L1 of requesting instances
- L3→L2: Key requested from >5 edge locations in 1min → pre-populate L2
- Implemented via Lambda Hot Key Analyzer reading L2 sorted sets

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent writes to same key** | Optimistic locking via `version` field; `PUT` with `If-Match: <version>` → 409 on conflict; client retries with backoff |
| **Concurrent read + write** | Write-through: DB commit → invalidate → cache set (atomic via Lua in L2); Read-your-writes: client reads from L1/L2 after write |
| **Cache stampede (hot key expiry)** | **Lease-based**: On L2 miss, `SET key:lease <token> NX EX 10` → only lease holder loads from DB; others `WAIT` or serve stale (if `stale-while-revalidate`) |
| **Hot key write contention** | Write-behind for counters: batch increments in L1 → flush to L2 every 100ms via Lua `INCRBY`; sharded counters (10 shards) for extreme write volume |

### Consistency Model

| Data Type | Consistency | Mechanism |
|-----------|-------------|-----------|
| **User-owned data** (profile, settings) | **Read-your-writes** | Write-through + synchronous L1/L2 invalidate; client polls L1 after write |
| **Shared reference data** (catalog, config) | **Eventual (≤ 500ms)** | TTL (60s) + CDC invalidation; cross-region async |
| **Counters/Metrics** | **Eventual (≤ 1s)** | Write-behind (batch flush); sharded counters; read aggregates across shards |
| **Rendered fragments** | **Eventual (≤ 5s)** | Cache-tag invalidation; CloudFront TTL + tag purge |
| **Session/Auth tokens** | **Strong** | Write-through + immediate invalidate on revoke; short TTL (5min) |

**Staleness Budget Explicit:**
- Profile: 60s (TTL) + 500ms (invalidation) = **60.5s max staleness**
- Price: 5s (TTL) + 200ms (write-through) = **5.2s max staleness**
- Feed: 300s (TTL) + 500ms (invalidation) = **300.5s max staleness**
- Counter: 1s (flush interval) + 500ms (replication) = **1.5s max staleness**

### Caching Strategy by Tier

| Tier | Strategy | TTL | Invalidation | Eviction |
|------|----------|-----|--------------|----------|
| **L1** | Cache-aside (read); Write-through (write) | 30s default | Pub/Sub (local) + TTL | LRU (Caffeine) / size-based |
| **L2** | Cache-aside (read); Write-through/Write-behind (write) | 300s default | Pub/Sub (cluster) + TTL + Version | LRU (Redis maxmemory) |
| **L3** | Read-through (CDN pull) | 3600s default | Cache-Tag API + TTL | LRU (CloudFront managed) |

**Why Cache-Aside Default?**
- Simplicity: app controls population logic
- Failure isolation: cache down → DB serves (degraded, not broken)
- Flexibility: different serialization per tier (L1: native objects; L2: msgpack; L3: compressed JSON)

**Why Write-Through for Critical Data?**
- Read-after-write consistency without client complexity
- Version bump + pub/sub invalidate ensures no stale reads
- Cost: 2 writes (DB + cache) but only for <5% of keys

**Why Write-Behind for Counters?**
- 25K writes/s would overwhelm L2 if synchronous
- Batch flush (100ms window) reduces L2 writes by 100x
- Acceptable loss: few seconds of counts on crash

### Asynchronous Processing

| Pipeline | Trigger | Processor | Guarantees |
|----------|---------|-----------|------------|
| **Invalidation** | DB CDC → EventBridge | Lambda (fan-out to L1/L2/L3) | At-least-once; idempotent deletes; DLQ for failures |
| **Cache Warming** | Scheduled (cron) + Event (new deployment) | Lambda (bulk load from DB → L2) | Idempotent PUT; checkpoint progress in DynamoDB |
| **Hot Key Replication** | L2 access stats (sorted set) | Lambda (detect → create suffix copies) | Eventually consistent; max 10 copies per hot key |
| **Cross-Region Sync** | EventBridge global endpoint | Lambda (replicate L2 invalidation) | < 500ms; best-effort; conflict resolution via version |

**Dead Letter Handling:**
- Invalidation failures → SQS DLQ → retry with exponential backoff (max 3) → alert on persistent failure
- Warming failures → checkpoint resume; partial warm acceptable

### Failure Scenarios

| Failure | Detection | Mitigation | Recovery |
|---------|-----------|------------|----------|
| **L1 instance OOM** | Process metrics (memory > 90%) | Evict LRU; disable L1 temporarily; serve from L2 | Restart instance; L1 repopulates on demand |
| **L2 Redis node failure** | ElastiCloud health check / client timeouts | Auto-failover to replica (DNS switch); client retries | Replica promoted; new replica provisioned |
| **L2 Cluster partition** | Cross-slot timeouts | Read from available shards; reject writes to affected slots | Manual intervention; rebuild from DB if needed |
| **L3 CloudFront outage** | Health checks / error rates | Origin Shield bypass; serve from L2/DB | AWS recovers; cache repopulates naturally |
| **Invalidation pipeline lag** | EventBridge → Lambda latency > 1s | Alert; fallback to TTL expiry; serve stale with `stale-while-revalidate` | Scale Lambda concurrency; investigate CDC lag |
| **Cache stampede on hot key** | L2 QPS spike + DB QPS spike | Lease mechanism activates; stagger TTLs (jitter ±10%) | Auto-resolves; monitor lease contention metric |
| **Cross-region inconsistency** | Version mismatch on read | Read-repair: on version mismatch, fetch from primary region | Async reconciliation job (hourly) |

### Bottleneck Analysis

| Bottleneck | Symptom | Solution |
|------------|---------|----------|
| **L2 Hot Key** | Single shard CPU > 80%, p99 latency > 10ms | Suffix sharding (key#1..key#N); L1 pinning; read replicas |
| **L2 Memory Pressure** | Eviction rate > 1000/s, hit rate drop | Increase nodes; tune TTL; enable LFU for scan-resistant workloads |
| **Invalidation Storm** | Lambda throttling, EventBridge backlog | Batch invalidations (accumulate 100ms); increase Lambda concurrency; priority queue |
| **Cross-Region Replication Lag** | Version drift > 1000 | Dedicated replication pipeline; conflict-free replicated data types (CRDTs) for counters |
| **L1 Cold Start** | New deployment → L1 empty → L2 spike | Pre-warm L1 via warming Lambda; stagger deployments; connection pooling |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Tier | Scaling Mechanism | Trigger |
|------|-------------------|---------|
| **L1** | Add service instances (auto-scaling group) | CPU > 70% or custom metric (L1 miss rate) |
| **L2** | Add Redis shards (online resharding) | Memory > 70% or slots/node > 600 | 
| **L3** | Automatic (CloudFront scales globally) | N/A |
| **Invalidation Lambda** | Concurrency auto-scale | EventBridge queue depth |
| **Warming Lambda** | Parallel workers per namespace | Schedule / event volume |

**L2 Resharding (Online):**
- Redis Cluster `RESHARD` moves slots incrementally
- During migration: `ASK` redirection for moved slots
- Client library caches slot map; refreshes on `MOVED`/`ASK`
- Zero-downtime; ~100 slots/sec migration rate

### Load Balancing
- **L1:** No load balancing (in-process)
- **L2:** Client-side consistent hashing (CRC16) + slot map cache; no proxy hop
- **L3:** CloudFront DNS-based geo-routing + latency-based routing
- **Invalidation Lambda:** EventBridge distributes events across partitions

### Fault Tolerance

| Layer | Redundancy | Failover Time | Data Loss Risk |
|-------|------------|---------------|----------------|
| **L1** | Per-instance; no replication | N/A (stateless) | None (repopulate from L2) |
| **L2** | 2 replicas per shard (Multi-AZ) | < 30s (DNS failover) | Last few async writes (acceptable) |
| **L3** | 400+ PoPs; Origin Shield | Seconds (DNS) | None (origin authoritative) |
| **Invalidation** | Lambda retries + DLQ | Minutes (replay) | None (idempotent) |
| **DB** | Aurora Multi-AZ / DynamoDB Global Tables | < 60s | Zero (synchronous replication) |

### Availability & Disaster Recovery

| Metric | Target | Strategy |
|--------|--------|----------|
| **Cache Availability** | 99.99% | Degraded mode: L1/L2 down → serve from L3/DB with circuit breaker |
| **RTO (Recovery Time Objective)** | < 5 min | Automated failover; pre-warmed standby in secondary region |
| **RPO (Recovery Point Objective)** | < 1 s (DB) / < 5 min (Cache) | Aurora synchronous replication; Cache rebuild from DB |
| **Multi-Region** | Active-active (3 regions) | EventBridge global endpoint; per-region L2 clusters; async invalidation |

**DR Procedure:**
1. Region failure detected (health checks)
2. Route53 failover → redirect traffic to healthy regions
3. Remaining regions absorb traffic (L2 scaled to 150% capacity)
4. Invalidation events replayed from EventBridge archive
5. Cache warms naturally + targeted warming for critical keys

### Performance Optimization

| Optimization | Impact | Implementation |
|--------------|--------|----------------|
| **Connection Pooling** | -50% L2 latency | Hiredis/Go-Redis pool (100 connections/instance) |
| **Pipeline/Batch** | -80% RTT for multi-get | `MGET` / `MSET` / Lua batch scripts |
| **Compression** | -60% bandwidth (L2/L3) | Snappy for L2 values > 1KB; Brotli for L3 |
| **Serialization** | -30% CPU | msgpack (L2) vs JSON (L3); zero-copy where possible |
| **L1 Pinning** | -90% L2 load for top 100 keys | Background promoter copies hot keys to L1 |
| **Stale-While-Revalidate** | -99% stampede impact | Serve stale L1/L2 value while async refresh runs |
| **Origin Shield** | -90% L3→Origin traffic | CloudFront Origin Shield (single PoP per region) |

---

## 9. Security & Data Protection

### Authentication
- **Service-to-Service:** mTLS via AWS Private CA + SPIFFE (SPIRE agent per node)
- **API Gateway:** JWT validation (RS256) with `cache:read`/`cache:write` scopes
- **Redis AUTH:** ElastiCache in-transit encryption + Redis ACLs (user per namespace)

### Authorization
- **Namespace Isolation:** Each service owns `namespace:*` keys; enforced by client library + Redis ACL
- **Admin Operations:** Separate `cache:admin` scope; requires MFA
- **Cross-Region:** EventBridge resource policies restrict to cache invalidation roles

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In-Transit (L1→L2)** | TLS 1.3 (ElastiCache in-transit encryption) |
| **In-Transit (L2→L3)** | TLS 1.3 (CloudFront HTTPS) |
| **At-Rest (L2)** | AES-256 (ElastiCache at-rest encryption, KMS key) |
| **At-Rest (L3/S3)** | AES-256 (S3 SSE-S3 or SSE-KMS) |
| **At-Rest (DB)** | AES-256 (Aurora/KMS) |

### PII / Sensitive Data
- **No PII in Cache Keys:** Keys are opaque IDs (`user:profile:12345` not `user:email:alice@example.com`)
- **PII in Values:** Encrypted at application layer before cache write (envelope encryption with KMS)
- **Tokenization:** Auth tokens stored as hashed references; actual tokens in secure store
- **Retention:** Cache TTL acts as automatic expiration; no long-term cache retention

### Abuse Prevention
- **Rate Limiting:** Token bucket per namespace (Redis `INCR` + Lua); 10K req/s default
- **Key Size Limit:** Max 1 MB per entry (enforced at client + L2 Lua script)
- **Namespace Quotas:** Max entries/memory per namespace (tracked in L2)
- **DDoS Protection:** CloudFront WAF + Shield Advanced; L2 connection limits

### Audit Logging
- **Data Access:** CloudTrail for CloudFront/ElastiCache API calls
- **Invalidation Events:** EventBridge archive (90 days) + CloudWatch Logs
- **Admin Actions:** Separate audit log (DynamoDB) for cache flush, config changes
- **Correlation:** `X-Request-ID` propagated through all tiers for tracing

---

## 10. Observability & Operations

### Metrics

| Metric | Tier | Target | Alert Threshold |
|--------|------|--------|-----------------|
| **Hit Rate** | L1 | > 95% | < 90% for 5m |
| **Hit Rate** | L2 | > 99.5% | < 99% for 5m |
| **Hit Rate** | L3 | > 99.95% | < 99.9% for 5m |
| **Overall Hit Rate** | All | > 99.99% | < 99.95% for 5m |
| **Read Latency (p50/p99)** | L1 | < 50µs / < 100µs | p99 > 500µs |
| **Read Latency (p50/p99)** | L2 | < 500µs / < 2ms | p99 > 5ms |
| **Read Latency (p50/p99)** | L3 | < 5ms / < 10ms | p99 > 50ms |
| **Write Latency (p99)** | L2 | < 3ms | > 10ms |
| **Memory Utilization** | L2 | < 70% | > 85% |
| **Eviction Rate** | L2 | < 100/s | > 1000/s |
| **Invalidation Lag** | Pipeline | < 200ms | > 1s |
| **Stampede Lease Contention** | L2 | < 1% | > 5% |
| **Hot Key Count** | L2 | < 100 | > 500 |
| **Cross-Region Version Drift** | L2 | < 10 | > 100 |

### Logging
- **Structured JSON:** All components emit JSON logs with fields: `timestamp`, `level`, `service`, `namespace`, `key`, `tier`, `latency_ms`, `hit_miss`, `version`, `request_id`
- **Correlation ID:** `X-Request-ID` propagated from API Gateway through all tiers
- **Sampling:** Debug logs at 1% for high-volume paths; errors at 100%
- **Retention:** 30 days hot (CloudWatch), 1 year cold (S3)

### Distributed Tracing
- **X-Ray Integration:** AWS SDK auto-instrumentation for DynamoDB, Lambda, EventBridge
- **Custom Segments:** Cache client library adds subsegments for L1/L2/L3 operations
- **Trace Context:** W3C TraceContext headers propagated to Redis (via `CLIENT SETINFO`) and CloudFront
- **Key Spans:** `Cache.Get` → `L1.Check` → `L2.Get` → `L3.Get` → `DB.Query`

### Alerting

| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| **CacheHitRateLow** | Overall hit rate < 99.95% for 5m | Critical | Check L2 memory, eviction rate, hot keys; trigger warming |
| **L2MemoryHigh** | L2 memory > 85% | Critical | Scale shards; reduce TTL; investigate memory leak |
| **L2LatencyHigh** | L2 p99 > 5ms for 5m | Warning | Check CPU, hot keys, network; enable read replicas |
| **InvalidationLagHigh** | Invalidation lag > 1s | Warning | Scale Lambda; check EventBridge throttle; batch invalidations |
| **StampedeDetected** | Lease contention > 5% | Critical | Increase lease TTL; add jitter; check DB load |
| **CrossRegionDrift** | Version drift > 100 | Warning | Trigger reconciliation; check replication pipeline |
| **L1Disabled** | L1 disabled on > 10% instances | Warning | Check instance memory; restart affected instances |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **L2 Hit Rate Drop** | 1. Check eviction rate<br>2. Check memory %<br>3. Check hot keys<br>4. Check TTL distribution | 1. Scale L2 nodes<br>2. Reduce TTL for cold namespaces<br>3. Enable LFU for scan-heavy workloads<br>4. Trigger targeted warming |
| **Invalidation Storm** | 1. EventBridge backlog<br>2. Lambda throttling<br>3. L2 pub/sub queue depth | 1. Increase Lambda concurrency<br>2. Batch invalidations (100ms window)<br>3. Priority queue for critical keys |
| **Cross-Region Staleness** | 1. Version drift metric<br>2. Replication lag<br>3. EventBridge delivery failures | 1. Manual reconciliation job<br>2. Fix replication pipeline<br>3. Increase EventBridge retry |
| **Cache Stampede** | 1. DB QPS spike<br>2. Lease contention metric<br>3. L2 miss rate spike | 1. Enable stale-while-revalidate<br>2. Increase lease TTL + jitter<br>3. Pre-warm hot keys |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Rejected |
|----------|-----------|----------------------|
| **Three-tier hierarchy (L1/L2/L3)** | Latency spectrum: µs (L1) → ms (L2) → 10ms (L3) → 50ms (DB); each tier absorbs 90%+ of remaining traffic | Two-tier (L2 only): L1 adds complexity but 10-100x latency win for hot keys; L3 offloads origin significantly |
| **Cache-aside default, write-through for critical** | Simplicity + failure isolation for most data; strong consistency where needed | Write-through everywhere: 2x write latency for all data; Write-behind everywhere: data loss risk |
| **Redis Cluster for L2** | Native clustering, pub/sub, Lua, persistence, sorted sets | Memcached: no pub/sub, no data structures, no persistence; DAX: higher latency, no invalidation pub/sub |
| **EventBridge for invalidation** | Serverless, cross-region, schema registry, replay, DLQ | Kafka (MSK): ops burden, no native cross-region; SNS: no ordering, no replay |
| **Lease-based stampede protection** | Proven at Facebook scale; simple; effective for single hot key | Request coalescing only: doesn't help if lease holder crashes; Staggered TTL only: doesn't help single hot key |
| **Suffix sharding for hot keys** | Distributes load across shards without changing client logic | Read replicas: adds storage/network overhead; Dedicated hot cache: consistency complexity |
| **Async cross-region invalidation** | < 500ms acceptable for eventual consistency; avoids synchronous cross-region writes | Synchronous cross-region: 50-100ms added write latency; complex failure handling |
| **Version field for CAS + invalidation ordering** | Enables read-your-writes, detects stale reads, orders invalidations | Timestamp: clock skew issues; Vector clocks: overkill for cache |

### Alternatives Considered

| Alternative | Why Rejected |
|-------------|--------------|
| **Single large Redis cluster (no L1/L3)** | Latency: 1-2ms vs 50µs for hot keys; no edge offload; all traffic hits Redis |
| **Client-side only caching (no L2)** | No sharing across instances; cold start problem; memory waste (duplicate copies) |
| **Write-behind for all data** | Data loss unacceptable for user data, payments, inventory; only safe for counters |
| **Synchronous invalidation (RPC to all tiers)** | Tight coupling; cascade failures; write latency = slowest tier |
| **No version field (TTL-only invalidation)** | Staleness window = TTL (60-300s); no read-your-writes; no CAS |
| **CloudFront Functions for L3 logic** | Limited CPU/time; can't do complex invalidation; Lambda@Edge better for auth/transform |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **L1 Memory per Instance** | 512 MB limits hot set size | Promote only top-N keys; use LFU admission |
| **L2 Slot Migration** | Resharding causes temporary `ASK` redirects | Plan capacity 2x; migrate during low traffic |
| **Cross-Region Eventual Consistency** | 500ms staleness window | Version vectors for conflict detection; read-repair |
| **CloudFront Invalidation Latency** | Tag invalidation ~1-2 min globally | Use short TTL (60s) for dynamic fragments; L2 as source of truth |
| **Lambda Cold Starts** | 100-500ms for invalidation/warming | Provisioned concurrency for critical paths; keep warm |
| **Redis Single-Threaded** | Slow commands (KEYS, large SMEMBERS) block all | Ban KEYS; use SCAN; limit value size; Lua for atomic ops |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **ML-based Admission/Promotion** | High | Better L1/L2 utilization; predictive warming |
| **CRDTs for Counters** | Medium | Strong eventual consistency without coordination |
| **Tiered Storage (Redis on Flash)** | Medium | 10x memory cost reduction for warm data |
| **Cache Mesh (Service Mesh Integration)** | High | Transparent caching, mutual TLS, observability |
| **WebAssembly Filters (L2)** | High | Custom eviction, transformation at cache layer |
| **Federated Cache (Multi-Cluster)** | High | Single logical cache across Kubernetes clusters |

---

## Interview Summary

### Core Architectural Decisions
1. **Three-tier cache hierarchy** (L1 in-process → L2 Redis Cluster → L3 CloudFront) matching latency spectrum from µs to 10ms, each absorbing 90%+ of remaining traffic
2. **Cache-aside default with write-through for critical data** — balances simplicity, failure isolation, and consistency where it matters
3. **Event-driven invalidation via EventBridge + Lambda** — decouples writers from cache tiers, enables cross-region propagation, provides replay/DLQ
4. **Lease-based stampede protection + suffix sharding for hot keys** — proven patterns (Facebook Memcached) for the two hardest cache failure modes
5. **Version field on every entry** — enables CAS, read-your-writes, invalidation ordering, and cross-region drift detection

### Biggest Technical Challenges
1. **Cache coherence across three tiers and three regions** — solved by versioned entries + async invalidation pipeline with <500ms SLA
2. **Hot key handling at 500K QPS** — L1 pinning for reads, suffix sharding + write-behind batching for writes
3. **Stampede prevention without adding latency** — lease mechanism only activates on miss; stale-while-revalidate serves stale data during refresh
4. **Cross-region consistency without synchronous writes** — version vectors + read-repair + hourly reconciliation job

### Key Trade-offs
| Sacrificed | Gained |
|------------|--------|
| **Strong consistency for shared data** (eventual ≤500ms) | Write latency < 5ms; availability during region failures |
| **L1 memory (512MB/instance)** | Sub-100µs latency for 95% of reads |
| **Operational complexity (3 tiers + invalidation pipeline)** | 99.99% cache availability; 99.99% overall hit rate; graceful degradation |
| **Cache-aside complexity in app code** | Failure isolation: cache down ≠ outage; DB absorbs misses |

### Potential Follow-up Questions
1. **How would you handle a "celebrity" key with 100K QPS reads and 10K QPS writes?**
   - L1: Pin in all instances (broadcast invalidation)
   - L2: 10 suffix shards (`key#1`..`key#10`) across shards; reads fan-out to random shard; writes go to all shards via Lua batch
   - L3: Cache at edge with 1s TTL + tag invalidation
   - Write-behind: Batch counter increments in L1, flush every 50ms

2. **What happens if the invalidation pipeline falls behind by 10 minutes?**
   - Alert fires at 1s lag; at 10min, TTL expiry becomes primary invalidation mechanism
   - Stale reads bounded by TTL (60s for profiles, 5s for prices)
   - Reconciliation job compares versions across regions; repairs drift
   - Scale Lambda concurrency; batch invalidations; priority queue for critical namespaces

3. **How do you prevent cache pollution from one-time scans (e.g., analytics queries)?**
   - LFU eviction policy in L2 (resists scan pollution)
   - L1 admission filter: only promote after 3 accesses in 10s
   - Separate namespace for scan-heavy workloads with shorter TTL
   - Bloom filter in client to avoid caching keys that don't exist

4. **How would you implement cache warming for a new region deployment?**
   - Pre-deployment: Run warming Lambda to populate L2 from DB (parallel per namespace)
   - Staggered deployment: Warm 1 AZ at a time; monitor L2 hit rate
   - L1: Warm on first request (cache-aside) + background promoter for hot keys
   - L3: CloudFront Origin Shield pre-warms edge from L2

5. **What metrics would you put on a dashboard for cache health?**
   - **Golden Signals:** Hit rate (per tier + overall), Latency (p50/p99 per tier), Error rate, Saturation (memory %, CPU %)
   - **Cache-Specific:** Eviction rate, Invalidation lag, Stampede lease contention, Hot key count, Cross-region version drift, TTL distribution
   - **Business:** Cache-attributable latency reduction, DB load reduction, Cost per million requests