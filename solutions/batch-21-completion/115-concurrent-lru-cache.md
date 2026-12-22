# System Design: Concurrent LRU Cache

## 1. Problem Understanding

### Problem Statement
Design a distributed LRU (Least Recently Used) cache that provides consistent O(1) get/put operations across multiple nodes, supports cache eviction based on LRU policy, handles node failures gracefully, and can scale horizontally. The system must provide read-your-writes consistency for cached values and handle cache stampede scenarios.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Cache size per node** | 1M entries typical, configurable per deployment |
| **Consistency model** | Read-your-writes for recently written keys; eventual consistency for eviction order |
| **Failure handling** | Node failover with minimal data loss; stale reads tolerated briefly |
| **Eviction policy** | Strict LRU or approximations (e.g., LRU-K) for performance |
| **Deployment scale** | 1-100 nodes, 10K-1M QPS per cluster |

### Scope & Assumptions
- **In scope**: Distributed LRU enforcement, node membership, metrics, basic HA
- **Out of scope**: Cache-aside/write-through integration details, client-specific policies, encryption-at-rest (managed by underlying store)

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Cache Client** | Application service; reads/writes cached values |
| **Cache Node** | Distributed cache instance; enforces LRU, handles requests |
| **Cluster Admin** | Configures node count, eviction policies, monitors metrics |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | O(1) get and put operations | P0 |
| FR2 | LRU eviction when cache exceeds capacity | P0 |
| FR3 | Horizontal scaling — add/remove nodes without full rebalance | P1 |
| FR4 | Stale detection — flag keys evicted on other nodes | P1 |
| FR5 | Node join/leave with consistent hashing | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Latency**: get/put ≤ 2ms p99 | ≤ 2ms p99 |
| NFR2 | **Throughput**: 100K QPS per cluster | 100K QPS |
| NFR3 | **Availability**: 99.9% (node failure → rebalance) | 99.9% |
| NFR4 | **Scalability**: Linear with shard count | N × single-node |
| NFR5 | **Memory efficiency**: ≤ 100 bytes per entry | ~100 bytes |

### Out of Scope
- Client-specific cache policies
- Integration with persistence layer (write-through/write-behind)
- Encryption/decryption of cached values
- Advanced eviction algorithms (LRU-K, ARC, etc.)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Daily active clients** | 10M | Given |
| **Peak QPS** | 100,000 | Given |
| **Average QPS** | 20,000 | 5:1 peak:avg ratio |
| **Concurrent cached entries** | 1M per node | Typical deployment |
| **Cache entries/day** | 86.4M | QPS × 86400 seconds |

### Read / Write Ratio
- **Read (get)**: 80% of operations — every request reads cache
- **Write (put)**: 20% of operations — cache updates, inserts
- **Ratio**: 4:1 read-heavy

### Storage Estimation
| Entity | Count | Size/Entry | Total |
|--------|-------|------------|-------|
| **Cache entries (hot)** | 1M per node | 200 bytes (key + value + metadata) | ~200 MB per node |
| **Metadata (access time, ref count)** | 1M per node | 32 bytes | ~32 MB per node |
| **Total per node** | | | **~232 MB** |
| **Cluster (10 nodes)** | | | **~2.3 GB** |

**Key observation**: Working set fits in a single Redis node memory (232 MB < 16 GB typical). Use Redis Cluster for scaling beyond single node.

### Bandwidth Estimation
- **Inbound (client → cache)**: 100K RPS × 200 bytes (get request) = **20 MB/s** (160 Mbps)
- **Outbound (cache → client)**: 100K RPS × 500 bytes (value response) = **50 MB/s** (400 Mbps)

**Key observation**: Latency budget of 2ms means co-located cache (same AZ, same rack) preferred; Redis Cluster with 3 replicas for HA.

---

## 4. API Design

### API Endpoints
```
GET /cache/{key}           — Retrieve cached value
PUT /cache/{key}           — Store value with TTL
DELETE /cache/{key}        — Remove key from cache
POST /cache/evict          — Evict specific key (pattern matching supported)
GET /cache/stats           — Return hit/miss counters, memory usage
```

### Request / Response
```
GET /cache/user:123
Response: { key: "user:123", value: "{...}", ttl: 300, created_at: "2024-01-15T10:00:00Z" }

PUT /cache/user:123
Request: { key: "user:123", value: "{...}", ttl: 300 }
Response: { key: "user:123", ttl: 300, evicted: false }
```

### Authentication / Authorization (Optional)
- mTLS for intra-cluster communication
- API key or JWT for client authentication (read/write permissions per tenant)

### Pagination / Filtering (Optional)
- Not applicable for direct key lookup

### Idempotency
- PUT/GET operations are idempotent for same key (same value returned on repeated calls)

### Error Handling
| Error Code | Meaning | Retryable |
|------------|---------|-----------|
| 200 | OK | N/A |
| 400 | Invalid key format | No |
| 404 | Key not found in cache | No |
| 429 | Rate limited — retry with backoff | Yes |
| 500 | Internal cache error | Yes (with exponential backoff) |
| 503 | Cache cluster unavailable — fail-open | Yes |

---

## 5. Data Model & Database Design

### Core Entities
| Entity | Fields | Type |
|--------|--------|------|
| **Cache Entry** | key, value, creation_time, last_access_time, access_count, ttl, version | Document |
| **Node Membership** | node_id, ip_port, status, join_time, last_heartbeat | Document |
| **Eviction Queue** | key, last_access_time, node_id | Sorted Set |

### Database Selection
- **Primary store**: Redis (in-memory, native LRU support, cluster mode)
- **Alternative**: Memcached (no built-in clustering, simpler but less features)
- **Why Redis over alternatives**: Native LRU eviction, cluster mode with consistent hashing, TTL support, pub/sub for invalidation, monitoring via Redis-cli, proven at scale

### Schema Design (Redis Hash per key)
```
Cache Entry (Redis Hash, key=cache:{entry_key}):
  - value: STRING (JSON-serialized)
  - created_at: INTEGER (unix timestamp)
  - last_accessed: INTEGER (unix timestamp, auto-updated on GET)
  - access_count: INTEGER (incremented on GET)
  - ttl: INTEGER (seconds remaining, auto-set by EX command)
  - version: INTEGER (optimistic concurrency)
```

### Indexing Strategy
- **Primary key**: Redis key space `cache:{entry_key}` — native O(1) access
- **Secondary**: Global sorted set `cache:lru_rank {score=last_accessed}` — for LRU tracking
  - ZADD cache:lru_rank {last_accessed} {key}
  - ZREMRANGEBYRANK to trim when exceeding max size
- **Partitioning**: Consistent hashing on entry_key → maps to specific Redis shard

### Partitioning / Sharding
- **Consistent hashing** on `CRC32(entry_key)` → maps to one of N Redis shards
- **Virtual nodes** (100-200 per physical node) for even distribution
- **Rebalancing**: When nodes added/removed, only ~1/N of keys need to move (vs. full rebalance)

### Data Lifecycle
- **TTL**: Per-entry TTL supported via Redis EX command; auto-eviction when TTL expires
- **Stale entry policy**: Read-through; if value expired, caller responsible for re-fetching from source
- **Garbage collection**: Node heartbeat removes dead nodes; their entries redistributed

---

## 6. High-Level Architecture

```mermaid
graph TB
    Client[Client] -->|HTTPS/REST| LB[Load Balancer]
    LB -->|Consistent Hash| SRV[Redis Cluster Nodes]
    SRV -->|Get/Put| LRU[LRU Engine]
    LRU -->|Eviction| Cache[(Redis Cluster)]
    Cache -->|Metrics| Prom[Prometheus]
    Prom -->|Alerts| Alert[Alertmanager]
    
    style LRU fill:#ff69b4,stroke:#333,stroke-width:2px
    style Cache fill:#90ee90,stroke:#333,stroke-width:2px
```

### Architecture Diagram (AWS-Specific)

```mermaid
graph TB
    subgraph Client["Clients"]
        Mobile[Mobile App]
        Web[Web Application]
        Desktop[Desktop Application]
    end

    subgraph Edge["AWS Edge"]
        Route53[Route 53
Latency-based Routing]
        CloudFront[CloudFront CDN
Edge Caching]
        WAF[WAF
DDoS Protection]
    end

    subgraph Gateway["API Gateway Layer (EKS)"]
        ALB[Application Load Balancer
Cross-zone LB]
        GW1[Gateway Node 1
Envoy + LRU Filter]
        GW2[Gateway Node 2
Envoy + LRU Filter]
        GWN[Gateway Node N
Envoy + LRU Filter]
        HPA[Horizontal Pod Autoscaler
CPU + RPS Metric]
    end

    subgraph Cache["ElastiCache Redis Cluster"]
        RedisPrimary[Primary Shard 1-20
Cluster Mode Enabled]
        RedisReplica[Read Replicas
Multi-AZ]
    end

    subgraph Metrics["Monitoring (AWS)"]
        CW[CloudWatch
Metrics]
        XRay[X-Ray
Tracing]
        Alert[PagerDuty
Alerting]
    end

    subgraph Services["Application Services (ECS/Fargate)"]
        CacheService[LRU Cache Service
Fargate Tasks]
    end

    Mobile --> Route53
    Web --> Route53
    Desktop --> Route53
    Route53 --> CloudFront
    CloudFront --> WAF
    CloudFront --> ALB
    ALB --> GW1
    ALB --> GW2
    ALB --> GWN
    GW1 --> HPA
    GW2 --> HPA
    GWN --> HPA

    GW1 --> RedisPrimary
    GW2 --> RedisPrimary
    GWN --> RedisPrimary
    RedisPrimary --> RedisReplica

    RedisPrimary -->|Metrics| CW
    RedisPrimary -->|Traces| XRay

    CacheService -->|Read/Write| RedisPrimary
    CacheService -->|Metrics| CW

    CW -->|Alarms| Alert

### Component Responsibilities
- **Load Balancer**: Distributes requests across Redis Cluster nodes using consistent hashing
- **Redis Cluster**: Provides sharded in-memory storage with native clustering
- **LRU Engine**: Within each Redis node, maintains access-ordering for eviction
- **Monitoring**: Exporters push metrics to Prometheus; Alertmanager handles alerts

### Communication Patterns
- **Synchronous**: Client → LB → Redis Node → Response (get/put)
- **Asynchronous**: Node heartbeat → Cluster membership; Eviction events → pub/sub

### Technology Choices
- **Redis 7+ Cluster mode**: Native sharding, Redis Cluster wire protocol
- **Consistent hashing**: minimac package or CRC32 modulo shard count
- **Eviction**: Redis allkeys-lru or allkeys-lru approximative mode

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Cache Get
1. Client sends GET {key} to LB
2. LB hashes key → identifies target Redis shard
3. Request routed to specific Redis node
4. Node performs `GET cache:{key}` from memory
5. If found: increment `access_count`, update `last_accessed`, return value
6. If not found: cache miss → source fetch (read-through)
7. If LRU quota exceeded: evict least recently used entry (lowest access_count/oldest last_accessed)
8. Response returned to client

### Concurrency Handling
- **Atomic operations**: INCR atomically increments access_count; EXPIRE sets TTL in single command
- **Lock-free reads**: Redis single-threaded model eliminates read-write locks for get operations
- **Write serialization**: Single writer per key via Redis SET NX for distributed lock-like behavior
- **Hot key mitigation**: Local LRU promotion; frequently accessed keys get boosted access_count

### Consistency Model
- **Read-your-writes**: Guaranteed within same Redis cluster (single-threaded)
- **Eventual consistency**: Across cluster nodes — eviction on one node propagated via gossip after TTL/expiry
- **Read stale window**: ≤ 1 heartbeat interval (typically ≤ 1s)

### Caching Strategy
- **Cache-aside**: Application reads/writes through cache interface; source of truth external
- **Write-through**: Optional — application writes to both cache and DB simultaneously (configurable per tenant)
- **Eviction**: `allkeys-lru` mode; when memory limit reached, evicts least recently used keys

### Asynchronous Processing
- **Node heartbeats**: Every 1s, nodes broadcast status to cluster via Pub/Sub
- **Eviction events**: When key evicted, publish to `cache:eviction` channel for listeners
- **Metrics pipeline**: Redis EXPORTER → Pushgateway → Prometheus → Grafana

### Failure Scenarios
| Failure | Detection | Recovery |
|---------|-----------|----------|
| **Node crash** | Heartbeat timeout (3× interval = 3s) | Remaining nodes rebalance hash slots; clients redirect |
| **Network partition** | Split-brain detection via quorum | Minority partition stops accepting writes; majority continues |
| **Memory pressure** | Redis memory > maxmemory warning | Aggressive LRU eviction; alert admin |
| **Cache stampede** | Sudden spike in miss rate | Rate-limit misses; use mutex per hot key; fallback to source |
| **Data corruption** | CRC64 on values | Node marked unhealthy; data re-replicated from replicas |

### Bottleneck Analysis
1. **Single-threaded Redis**: Throughput limited to ~1M ops/s per node; mitigate with clustering
2. **Network round-trip**: 0.5-2ms LAN latency; co-locate clients and cache in same AZ
3. **Key hashing hotspot**: Skewed keys → use key prefix randomization or modulo remapping
4. **Eviction scan**: `KEYS *` blocks; use `SCAN` with cursor instead; set `maxmemory-policy allkeys-lru`

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
| Metric | Single Node | 10-Node Cluster | Scaling Factor |
|--------|-------------|-----------------|----------------|
| **QPS** | 10K | 100K | 10× |
| **Entries** | 1M | 10M | 10× |
| **Memory** | 232 MB | 2.3 GB | 10× |
| **Storage cost** | $0.10/GB/mo | $1.00/GB/mo | 10× |

**Scaling procedure**: Add new Redis node → assign virtual nodes → ~1/10 of keys migrate incrementally (no downtime)

### Load Balancing
- **Client-side**: Consistent hashing library (e.g., AWS SDK's default)
- **Server-side**: DNS round-robin per shard; Envoy sidecar for request routing
- **Request redistribution**: Re-hash on cluster resize; incremental migration minimizes disruption

### Fault Tolerance
- **Redis Cluster replication**: Each shard has 1-2 replicas (replication factor 2-3)
- **Failover**: Replica promotes to primary if primary fails (manual or auto viaentinel)
- **Graceful degradation**: If N-1 nodes down, cluster operates at 1/N capacity; clients experience higher latency but no data loss

### Availability & DR
- **RTO (Recovery Time Objective)**: < 30s (heartbeat + rebalance)
- **RPO (Recovery Point Objective)**: 0 (replicas have same data; only lost if all replicas of shard fail)
- **Multi-region**: Cross-region Redis replication via Redis Labs Multi-AZ or self-managed

### Performance Optimization
- **Pipeline mode**: Batch multiple commands in single TCP connection → reduces round-trips by 10×
- **Lua scripting**: Atomic check-and-update (e.g., "if not exists, set with TTL") in single round-trip
- **Key prefix grouping**: Related keys on same shard reduce cross-shard operations
- **Cold start**: Populate cache during deployment via bulk load; warmup scripts

---

## 9. Security & Data Protection

### Authentication (Optional)
- **Inter-cluster**: mTLS between Redis nodes; certificates rotated every 90 days
- **Client-facing**: API key or JWT with scope `cache:read` / `cache:write`
- **Anonymous access**: Allowed for public caches (no auth); rate-limited heavily

### Authorization (Optional)
- **Role-based**: Tenant IDs mapped to Redis ACL groups
- **Key-level**: Prefix-based permissions (e.g., `cache:user:*` readable only by user service)

### Data Encryption (Optional)
- **In-transit**: TLS 1.3 between all clients and Redis nodes
- **At-rest**: Redis `ACTIVE EXPIRE` + OS-level encryption; encrypted volumes on EC2/AKS nodes
- **Sensitive data**: Do not cache PII; if needed, encrypt value client-side before storing

### PII / Sensitive Data
- **Data minimization**: Cache only non-sensitive metadata
- **Masking**: If PII must cached, hash before storage (one-way) or encrypt with per-key key
- **Retention**: TTL enforcement; no manual purge needed beyond TTL

### Abuse Prevention
- **Rate limiting**: Per-client token bucket (100 req/s per API key); reject excess with 429
- **Key space limits**: Max 10K unique keys per client ID; excess rejected
- **Dos protection**: WAF in front of LB; limit burst size; CAPTCHA for suspicious patterns

### Audit Logging
- **Logged events**: GET/PUT/DELETE per key, client IP, timestamp, hit/miss, TTL set/expired
- **Storage**: Redis → Kafka → S3 (immutable, 7-year retention)
- **Access**: Read-only via Athena; alerts on unusual access patterns (e.g., mass eviction)

---

## 10. Observability & Operations

### Metrics (Prometheus)
| Metric | Type | Description |
|--------|------|-------------|
| `cache_gets_total` | Counter | Total get operations |
| `cache_misses_total` | Counter | Total cache misses |
| `cache_hits_total` | Counter | Total cache hits |
| `cache_put_latency_ms` | Histogram | Put operation latency p99 |
| `cache_get_latency_ms` | Histogram | Get operation latency p99 |
| `cache_memory_bytes` | Gauge | Current memory usage per node |
| `cache_evictions_total` | Counter | Total evictions |
| `cluster_nodes_up` | Gauge | 1 if node healthy, 0 if down |
| `rebalance_keys_migrated_total` | Counter | Keys migrated during rebalance |

### Logging (Structured JSON)
```json
{"time":"2024-01-15T10:00:00Z","level":"INFO","event":"cache_get","key":"user:123","hit":true,"client_ip":"10.0.1.5","node_id":"redis-01"}
```

### Distributed Tracing (OpenTelemetry)
- **Trace context**: W3C TraceContext propagates across HTTP calls
- **Spans**: Get span (0.5-2ms), Put span (1-3ms), Eviction span (0.5ms)
- **Sampling**: 10% for high-throughput paths; 100% for error paths

### Alerting
| Alert | Condition | Severity |
|-------|-----------|----------|
| `cache_eviction_spike` | evictions > 10K in 1 min | warning |
| `cache_miss_rate` | miss_rate > 20% for 5 min | warning |
| `cache_node_down` | heartbeat missed 3 times | critical |
| `cache_memory_pressure` | used > 90% maxmemory | critical |
| `get_latency_p99` | > 5ms for 5 min | warning |

### Operational Recovery
1. **Node failure**: `redis-cli --cluster meet <new_node>]` → rebalance via `redis-cli --cluster del`
2. **Memory full**: `redis-cli config set maxmemory <new_limit>` → restart with updated config
3. **Stampede**: `redis-cli ratelimit <key> 100 1` → add client-side caching
4. **Network partition**: `redis-cli cluster failover <shard>` → manual promotion

---

## 11. Trade-offs & Design Decisions

| Decision | Chosen | Rejected | Rationale |
|----------|--------|----------|-----------|
| **LRU algorithm** | Redis native allkeys-lru | LRU-K, ARC | Native LRU is O(1); LRU-K O(K) per access; ARC requires 2 queues. LRU sufficient for most workloads. |
| **Consistency model** | Eventual + read-your-writes | Strong consistency (2PC) | Strong adds 2-round-trip latency; eventual + RYW fits 95% use cases. |
| **Sharding strategy** | Consistent hashing | Fixed modulo, IP hash | Consistent hashing minimizes rebalance keys (1/N vs 100%). Fixed modulo causes hot spots. |
| **Eviction policy** | allkeys-lru | allkeys-random, no eviction | LRU preserves popular keys; random may evict hot keys; no eviction → OOM. |
| **Cluster mode** | Redis Cluster | Codis, Twemproxy | Redis Cluster: native, fewer moving parts. Twemproxy: extra hop, config overhead. |
| **Monitoring approach** | Prometheus + Grafana | Datadog, New Relic | Open-source stack, no per-metric cost. Datadog: powerful but $/metric. |

**Bottlenecks & Limitations**:
- Single Redis node max ~1M QPS → cluster for scale
- Eviction accuracy degrades with high concurrency → use Lua scripts for precise control
- Cross-region replication lag → read-from-closest-region with stale-acceptable window

**Future Improvements**:
- LRU-K implementation for better hit rates
- Automated rebalance with zero-downtime key migration
- Integration with tiered storage (Redis Flash) for > memory working set
- ML-predicted eviction for workload-adaptive policies

---

## Interview Summary

### Core Architectural Decisions
1. **Redis Cluster mode** — native sharding + LRU eliminates need for separate eviction service
2. **Consistent hashing** — minimal rebalance overhead when adding/removing nodes
3. **allkeys-lru eviction** — preserves popular keys over random or no eviction
4. **Read-your-writes consistency** — within-cluster single-threaded model, no distributed consensus needed
5. **Lua scripting for atomic operations** — avoids race conditions without distributed locks

### Biggest Technical Challenges
1. **Cache stampede mitigation** — hot key contention causes cascading DB load; solved with per-key mutexes and rate limiting
2. **Hot key distribution** — skewed access patterns → consistent hashing with virtual nodes + key prefix randomization
3. **Eviction accuracy at scale** — approximate LRU acceptable; exact tracking too expensive

### Key Trade-offs
- **LRU accuracy vs. overhead**: Exact O(1) LRU vs. approximate; chosen approximate for performance
- **Consistency vs. latency**: Strong consistency adds 2-3× latency; eventual + RYW chosen for 95% of use cases
- **Single-node simplicity vs. cluster complexity**: Standalone Redis for < 10K QPS; cluster for scale adds operational complexity

### Potential Follow-up Questions
1. "How would you handle a hot key that receives 50% of all reads?"
2. "What happens to in-flight requests during a 3-node rebalance?"
3. "Can this design support geo-replication with < 100ms RPO?"
4. "What eviction policy would you choose for a write-heavy workload?"
5. "How do you test cache eviction correctness under concurrent access?"