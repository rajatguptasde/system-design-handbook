# System Design: Thread-Safe In-Memory Cache

## 1. Problem Understanding

### Problem Statement
Design a thread-safe, in-memory cache library that supports high-throughput get/set/delete operations with configurable eviction policies (LRU, LFU, TTL), optional distributed mode via Redis/ElastiCache, and built-in protection against cache stampedes. The cache must be usable as an embedded library within a single process (in-process) and optionally as a distributed cache tier.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| Is this a library (embedded) or a standalone service? | **Embedded library** first; optional distributed mode via Redis/ElastiCache for multi-instance deployments. |
| What languages/runtimes? | Primary: Go (for concurrency primitives); principles apply to Java, Rust, C#. |
| Single-node or multi-node? | **Single-node in-process** is the core; sharding + consistent hashing for multi-node. |
| Eviction policies required? | **LRU (default), LFU, TTL-based**; pluggable interface for custom policies. |
| Consistency model? | **Eventual consistency** for distributed mode; **strong consistency** within a single process (linearizable get/set). |
| Cache stampede protection? | **Required**: request coalescing (single-flight), jittered TTL, optional stale-while-revalidate. |
| Persistence? | **No** — in-memory only. Optional async write-behind to Redis for warm restarts. |
| Metrics/observability? | **Required**: hit/miss/eviction counters, latency histograms, memory usage. |

### Scope & Assumptions
- **In-scope**: In-process thread-safe cache with LRU/LFU/TTL eviction, single-flight request coalescing, sharding for CPU scalability, optional Redis/ElastiCache backend, metrics, warmup API.
- **Out-of-scope**: Persistent storage (disk), SQL/NoSQL query caching, CDN/edge caching, cross-region replication, cluster membership/consensus (handled by Redis Cluster/ElastiCache).
- **Assumptions**: 
  - Working set fits in RAM (if not, use Redis/ElastiCache with larger nodes).
  - Read-heavy workload (typical 95:5 to 99:1 read:write ratio).
  - Keys are strings; values are `[]byte` or serializable objects (JSON, msgpack, protobuf).
  - TTL precision: seconds (sub-second via `time.Time` expiry field).

### Actors / User Roles
| Actor | Interaction |
|-------|-------------|
| **Application Developer** | Embeds library; calls `Get`, `Set`, `Delete`, `GetOrLoad`; configures eviction, shards, TTL. |
| **Platform/Infra Engineer** | Deploys Redis/ElastiCache cluster; configures connection pool, TLS, IAM; monitors CloudWatch metrics. |
| **SRE/On-call** | Observes hit ratio, eviction rate, latency p99; triggers cache warmup on deploy; investigates stampede alerts. |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | `Get(key) (value, found)` — thread-safe read with hit/miss reporting | P0 |
| FR2 | `Set(key, value, ttl)` — thread-safe write with optional TTL | P0 |
| FR3 | `Delete(key)` — thread-safe removal | P0 |
| FR4 | `GetOrLoad(key, loaderFn) (value, error)` — **single-flight** request coalescing: only one caller executes `loaderFn` on miss; others wait for result | P0 |
| FR5 | `SetWithTTL(key, value, ttl)` — explicit TTL per entry | P0 |
| FR6 | `Stats() CacheStats` — returns hits, misses, evictions, current size, memory estimate | P1 |
| FR7 | `Warmup(entries []Entry)` — bulk load for cold-start (e.g., after deploy) | P1 |
| FR8 | `Close()` — graceful shutdown: stop janitor, flush write-behind queue, close Redis connections | P1 |
| FR9 | Configurable eviction policy: **LRU (default), LFU, TTL-only** | P1 |
| FR10 | Optional **distributed mode**: read-through/write-through to Redis/ElastiCache | P2 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target | Rationale |
|----|-------------|--------|-----------|
| NFR1 | **Read latency (p99)** | < 100 µs (in-process), < 2 ms (Redis) | In-process avoids network RTT; Redis adds ~1-2 ms. |
| NFR2 | **Write latency (p99)** | < 200 µs (in-process), < 3 ms (Redis) | Write includes eviction bookkeeping. |
| NFR3 | **Throughput** | 1M ops/sec (in-process, 8 shards), 100k ops/sec (Redis) | Sharding eliminates lock contention; Redis limited by network/CPU. |
| NFR4 | **Memory overhead** | < 15% above raw data size | Hash map + doubly-linked list + shard metadata. |
| NFR5 | **Availability (in-process)** | 99.99% (process lifetime) | No external dependencies in standalone mode. |
| NFR6 | **Availability (distributed)** | 99.95% (ElastiCache Multi-AZ) | Redis replication + failover. |
| NFR6 | **Consistency (in-process)** | Linearizable | Single-writer per shard via mutex/RWMutex. |
| NFR7 | **Consistency (distributed)** | Eventual (cache-aside) / Read-your-writes (write-through) | Cache-aside: delete-on-write; write-through: synchronous Redis write. |
| NFR8 | **Stampede protection** | Zero thundering herd on hot-key expiry | Single-flight + jittered TTL + optional stale-while-revalidate. |

### Out of Scope
- Disk persistence (use Redis AOF/RDB or external DB).
- Cross-region active-active (handled by ElastiCache Global Datastore).
- Cluster membership/consensus (handled by Redis Cluster).
- Query caching / SQL result caching (different abstraction).
- Distributed locking (separate library; cache can *be used* for locks via `SET NX`).

---

## 3. Capacity Estimation

### Traffic & Usage Estimates
| Parameter | Value | Derivation |
|-----------|-------|------------|
| **DAU** | 10M | Typical mid-scale consumer app. |
| **Peak QPS (read)** | 500,000 | DAU × 50 req/day ÷ 86,400 × 10 (peak factor) ≈ 500k. |
| **Peak QPS (write)** | 5,000 | 1% write ratio (read-heavy). |
| **Read:Write ratio** | 99:1 | Typical for caching layers (product catalog, user profiles, config). |
| **Unique keys (working set)** | 50M | 10M users × ~5 hot keys/user. |
| **Avg value size** | 2 KB | JSON-serialized object (user profile, product, config). |
| **Hot key concentration** | Top 1% keys = 50% traffic | Zipfian distribution (α ≈ 1.2). |

### Storage Estimation
| Metric | Calculation | Result |
|--------|-------------|--------|
| **Raw data size** | 50M keys × 2 KB | **100 GB** |
| **Metadata overhead** | ~72 bytes/entry (hash map ptr, list nodes, TTL, freq counter) | **3.6 GB** |
| **Shard overhead** | 16 shards × 64 KB | **~1 MB** |
| **Total memory (in-process)** | 100 + 3.6 + 0.001 | **~104 GB** |
| **Redis/ElastiCache (with replication)** | 104 GB × 2 (primary + replica) | **~208 GB** → **r6g.4xlarge (128 GB) × 2 nodes per AZ** |

### Bandwidth Estimation
| Direction | Calculation | Result |
|-----------|-------------|--------|
| **Read egress (in-process)** | 500k QPS × 2 KB | **1 GB/s** (within process, negligible) |
| **Read egress (Redis)** | 50k QPS × 2 KB (10% miss rate) | **100 MB/s** |
| **Write ingress (Redis)** | 5k QPS × 2 KB | **10 MB/s** |

### Eviction Rate Estimation
| Policy | Eviction Trigger | Estimated Rate |
|--------|------------------|----------------|
| **LRU** | Memory pressure (maxmemory reached) | 5,000 evictions/sec at steady state (5k writes/sec fill 104 GB in ~6 hrs; continuous churn). |
| **LFU** | Frequency decay + memory pressure | Lower than LRU for stable hot sets; higher during traffic shifts. |
| **TTL** | Expiry (janitor runs every 1 min) | 50M keys / 86,400 sec ≈ **578 expirations/sec** (if uniform 24h TTL). |

### Key Observations
1. **In-process cache fits in a single large instance** (r6g.4xlarge = 128 GB) but **sharding is essential** to scale CPU (Go mutex contention > 4 cores).
2. **Hot keys dominate traffic** — single-flight coalescing + key suffixing (hot key replication) critical.
3. **Miss rate drives DB load** — at 99% hit ratio, 500k reads → 5k DB QPS; at 99.9%, only 500 DB QPS. **Hit ratio is the primary scaling lever.**
4. **Eviction rate ≈ write rate** at steady state — every `Set` may evict one entry.

---

## 4. API Design

### Core API (Go Interface)
```go
// Cache is a thread-safe in-memory cache with optional distributed backend.
type Cache interface {
    // Get retrieves a value by key. Returns (value, true) on hit; (nil, false) on miss.
    Get(key string) ([]byte, bool)

    // Set stores a value with optional TTL (0 = no expiry).
    Set(key string, value []byte, ttl time.Duration) error

    // Delete removes a key. Returns true if key existed.
    Delete(key string) bool

    // GetOrLoad executes loaderFn at most once per key (single-flight).
    // On miss: one caller runs loaderFn; others block until it returns.
    // On hit: returns cached value immediately.
    GetOrLoad(key string, loaderFn func() ([]byte, error), ttl time.Duration) ([]byte, error)

    // Stats returns current cache statistics.
    Stats() Stats

    // Warmup bulk-loads entries (used at startup).
    Warmup(entries []Entry) error

    // Close gracefully shuts down the cache.
    Close() error
}

// Entry represents a cache entry for Warmup.
type Entry struct {
    Key   string
    Value []byte
    TTL   time.Duration
}

// Stats holds cache metrics.
type Stats struct {
    Hits         uint64
    Misses       uint64
    Evictions    uint64
    Entries      int64
    MemoryBytes  int64
    AvgGetLatencyUs   float64
    AvgSetLatencyUs   float64
}
```

### Configuration Options
```go
type Config struct {
    // MaxMemoryBytes: hard limit; 0 = unlimited (bounded by GOMEMLIMIT).
    MaxMemoryBytes int64

    // NumShards: number of shards for lock striping. Default: runtime.NumCPU().
    NumShards int

    // EvictionPolicy: "lru" (default), "lfu", "ttl".
    EvictionPolicy string

    // JanitorInterval: how often to scan for expired keys. Default: 1 minute.
    JanitorInterval time.Duration

    // SingleFlight: enable request coalescing for GetOrLoad. Default: true.
    SingleFlight bool

    // JitterTTL: add random jitter (±10%) to TTL to desynchronize expiries. Default: true.
    JitterTTL bool

    // StaleWhileRevalidate: serve stale value while background refresh runs. Default: false.
    StaleWhileRevalidate bool

    // Distributed backend (optional).
    Redis *RedisConfig
}

type RedisConfig struct {
    Addrs        []string      // ElastiCache cluster endpoints
    Username     string
    Password     string
    TLSConfig    *tls.Config
    PoolSize     int           // Default: 10 × NumShards
    ReadTimeout  time.Duration // Default: 500ms
    WriteTimeout time.Duration // Default: 500ms
    // Mode: "cache-aside" (default) or "write-through"
    Mode string
}
```

### Request/Response Examples

**Get (Hit)**
```http
GET /cache/user:12345
```
```json
// Response (200 OK)
{
  "value": "eyJuYW1lIjoiSm9obiIsImVtYWlsIjoiam9obi5leGFtcGxlLmNvbSJ9",
  "found": true,
  "ttl_remaining_sec": 345
}
```

**Get (Miss)**
```http
GET /cache/user:99999
```
```json
// Response (404 Not Found)
{
  "found": false,
  "error": "key not found"
}
```

**Set**
```http
POST /cache/user:12345
Content-Type: application/json
{
  "value": "eyJuYW1lIjoiSm9obiIsImVtYWlsIjoiam9obi5leGFtcGxlLmNvbSJ9",
  "ttl_sec": 3600
}
```
```json
// Response (201 Created)
{ "status": "stored" }
```

**GetOrLoad (Single-Flight)**
```go
// Client code
val, err := cache.GetOrLoad("user:12345", func() ([]byte, error) {
    return db.GetUser(ctx, 12345) // Only ONE caller executes this
}, 1*time.Hour)
```

### Authentication / Authorization
- **In-process**: No auth (library runs in same trust domain as app).
- **Distributed (Redis/ElastiCache)**: 
  - **IAM authentication** (ElastiCache with IAM) or **Redis AUTH** (username/password in AWS Secrets Manager).
  - **TLS in transit** (ElastiCache in-transit encryption).
  - **Network isolation**: Cache in private subnets; security group allows only app SG.

### Idempotency
- `Set` is idempotent (overwrites same key).
- `Delete` is idempotent (deleting non-existent key succeeds).
- `GetOrLoad` loader function **must be idempotent** (caller responsibility); cache guarantees single execution per key per miss.

### Error Handling
| Error Code | HTTP Status | Meaning | Retryable |
|------------|-------------|---------|-----------|
| `ErrKeyNotFound` | 404 | Key not in cache | No |
| `ErrLoaderFailed` | 502 | `GetOrLoad` loader returned error | Yes (with backoff) |
| `ErrRedisUnavailable` | 503 | Distributed backend unreachable | Yes |
| `ErrMemoryLimit` | 507 | In-process memory limit reached (eviction failed) | No (backpressure) |
| `ErrClosed` | 503 | Cache closed | No |

---

## 5. Data Model & Database Design

### Core Entities

#### CacheEntry (In-Process)
```go
type CacheEntry struct {
    Key         string
    Value       []byte
    ExpiresAt   int64        // Unix nano; 0 = no expiry
    AccessTime  int64        // Unix nano (LRU)
    AccessCount uint64       // LFU frequency counter
    // Linked list pointers (for LRU/LFU O(1) moves)
    prev *CacheEntry
    next *CacheEntry
}
```
- **Memory per entry**: ~72 bytes metadata + value size.
- **LRU**: Doubly-linked list per shard; `AccessTime` updated on `Get`; head = MRU, tail = LRU victim.
- **LFU**: `AccessCount` incremented on `Get`; periodic decay (divide by 2 every N minutes) to handle traffic shifts.
- **TTL**: `ExpiresAt` checked on access + janitor scan.

#### Shard
```go
type Shard struct {
    mu           sync.RWMutex        // or sync.Mutex for simpler reasoning
    entries      map[string]*CacheEntry
    lruHead      *CacheEntry         // Most recently used
    lruTail      *CacheEntry         // Least recently used
    lfuMinHeap   *lfuHeap            // For LFU policy (optional)
    stats        ShardStats
    janitorStop  chan struct{}
}
```
- **Shard count**: `NumShards` (default: `GOMAXPROCS`).
- **Key → Shard**: `hash(key) % NumShards` (xxHash64 for speed + quality).
- **Lock granularity**: One `RWMutex` per shard. `Get` = `RLock`; `Set`/`Delete` = `Lock`.

#### EvictionPolicy (Interface)
```go
type EvictionPolicy interface {
    OnGet(entry *CacheEntry)
    OnSet(entry *CacheEntry)
    OnDelete(entry *CacheEntry)
    Victim() *CacheEntry  // Returns entry to evict, or nil
    Name() string
}
```
- **LRU**: `Victim()` returns `lruTail`.
- **LFU**: `Victim()` returns min-heap root (lowest `AccessCount`).
- **TTL-only**: `Victim()` returns nil (janitor handles expiry).

### Store Choice Justification

| Mode | Store | Rationale |
|------|-------|-----------|
| **In-process (primary)** | Go `map` + doubly-linked list | Sub-µs latency, no network, linearizable, zero ops overhead. |
| **Distributed (optional)** | **Amazon ElastiCache (Redis OSS / Valkey)** | Managed, Multi-AZ, TLS, IAM auth, Cluster mode for sharding, Global Datastore for multi-region. |
| **Why not Memcached?** | — | No data structures (need sorted sets for LFU, streams for write-behind), no persistence, no replication. |
| **Why not DynamoDB?** | — | Higher latency (ms vs µs), costlier for high-throughput cache, no native TTL scan efficiency. |
| **Why not in-process only?** | — | Multi-instance deployments need shared cache; cold-start warmup from Redis avoids DB stampede. |

### Partitioning / Sharding Strategy
- **In-process**: Fixed `NumShards` at startup (power of 2 for fast modulo via bitmask). Key → shard via `xxHash64(key) & (NumShards-1)`.
- **Distributed (Redis Cluster)**: 16,384 hash slots; keys mapped via `CRC16(key) % 16384`. Client (go-redis) caches slot map.
- **Hot key mitigation**: 
  - **Key suffixing**: For detected hot keys (access count > threshold), create `key#1`, `key#2`, `key#3` across shards. Reads pick random suffix; writes update all.
  - **Local L2 cache**: Tiny in-process LRU (1,000 entries) for hottest keys per instance.

### Data Lifecycle
| Event | Action |
|-------|--------|
| `Set` with TTL | Insert entry; schedule expiry in janitor (or rely on lazy expiry). |
| `Get` hit | Update LRU position / LFU counter; return value. |
| `Get` miss | Return miss; `GetOrLoad` triggers single-flight load. |
| Janitor scan (every 1 min) | Iterate entries with `ExpiresAt > 0 && ExpiresAt < now`; delete. |
| Eviction (memory pressure) | Policy.Victim() → Delete victim; increment eviction counter. |
| `Close()` | Stop janitor; flush write-behind queue (if enabled); close Redis pool. |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph App["Application Process"]
        Client[Client Code]
        CacheLib[Cache Library]
        subgraph Shards["Sharded In-Process Cache (N shards)"]
            Shard1[Shard 0\nRWMutex + Map + LRU/LFU]
            Shard2[Shard 1\nRWMutex + Map + LRU/LFU]
            ShardN[Shard N-1\nRWMutex + Map + LRU/LFU]
        end
        SingleFlight[Single-Flight\nGroup (sync.Map)]
        Janitor[Janitor Goroutine\nTTL Expiry Scan]
        Metrics[Metrics Collector\nPrometheus/Expvar]
    end

    subgraph Distributed["Distributed Tier (Optional)"]
        Redis[(ElastiCache Redis\nCluster Mode)]
        WriteBehind[Write-Behind\nQueue (optional)]
    end

    Client -->|Get/Set/Delete| CacheLib
    CacheLib -->|hash(key) % N| Shards
    CacheLib -->|GetOrLoad miss| SingleFlight
    SingleFlight -->|loaderFn| Client
    SingleFlight -->|result| Shards
    Shards -->|eviction/expiry| Janitor
    Shards -->|stats| Metrics
    
    CacheLib -.->|Cache-Aside:\nRead miss → Get\nWrite → Set + Del| Redis
    CacheLib -.->|Write-Through:\nSet → Redis + Local| Redis
    WriteBehind -.->|Async flush| Redis
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Application (ECS Fargate / EC2 / Lambda)"]
        App[Application Code]
        CacheLib[Cache Library\n(Embedded)]
    end

    subgraph VPC["VPC (Private Subnets)"]
        subgraph CacheTier["ElastiCache Redis Cluster (Cluster Mode Enabled)"]
            Primary1[Primary Shard 0\nr6g.xlarge]
            Replica1[Replica Shard 0\nr6g.xlarge]
            Primary2[Primary Shard 1\nr6g.xlarge]
            Replica2[Replica Shard 1\nr6g.xlarge]
            PrimaryN[Primary Shard N\nr6g.xlarge]
            ReplicaN[Replica Shard N\nr6g.xlarge]
        end
        
        subgraph Observability["Observability Stack"]
            CW[CloudWatch Metrics\nCacheHitRatio, Evictions, CPU, Network]
            XRay[AWS X-Ray\nDistributed Tracing]
            Logs[CloudWatch Logs\nStructured JSON Logs]
        end
    end

    subgraph Mgmt["Management & Config"]
        ParamStore[Parameter Store\nCache Config (TTL, Shards, Policy)]
        Secrets[Secrets Manager\nRedis AUTH / TLS Certs]
        IAM[IAM Roles\nElastiCache Access]
    end

    App -->|Get/Set/Delete\n(in-process)| CacheLib
    CacheLib -->|Read/Write\n(go-redis client)| CacheTier
    CacheLib -->|Metrics| CW
    CacheLib -->|Traces| XRay
    CacheLib -->|Logs| Logs
    CacheLib -->|Config| ParamStore
    CacheLib -->|Auth| Secrets
    App -->|IAM| IAM

    classDef aws fill:#FF9900,color:#fff;
    classDef cache fill:#3F48CC,color:#fff;
    classDef obs fill:#232F3E,color:#fff;
    classDef mgmt fill:#FF4B4B,color:#fff;
    
    class Primary1,Replica1,Primary2,Replica2,PrimaryN,ReplicaN cache;
    class CW,XRay,Logs obs;
    class ParamStore,Secrets,IAM mgmt;
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **Cache Library (In-Process)** | Core get/set/delete, sharding, eviction, single-flight, metrics | Go: `sync.RWMutex`, `xxhash`, `prometheus/client_golang` |
| **Shard** | Owns subset of keys; linearizable ops via mutex; LRU/LFU list management | In-process memory |
| **Single-Flight Group** | Coalesces concurrent `GetOrLoad` calls for same key | `sync.Map[key]*singleflight.Call` (like `golang.org/x/sync/singleflight`) |
| **Janitor** | Background TTL expiry scan (runs every `JanitorInterval`) | Goroutine + ticker |
| **Metrics Collector** | Exposes hits, misses, evictions, latency histograms, memory | Prometheus `/metrics` endpoint or `expvar` |
| **ElastiCache Redis (Cluster Mode)** | Distributed cache tier; sharding via hash slots; Multi-AZ replication | Redis OSS 7.x / Valkey 7.x |
| **Write-Behind Queue (Optional)** | Buffers writes to Redis for throughput; flushes async | In-memory ring buffer + goroutine |
| **CloudWatch** | Infrastructure metrics (CPU, memory, network, replication lag) | AWS managed |
| **X-Ray** | Distributed traces for `GetOrLoad` → DB → Cache populate | AWS X-Ray SDK |
| **Parameter Store** | Dynamic config (TTL, eviction policy, shard count) without redeploy | AWS Systems Manager |
| **Secrets Manager** | Redis AUTH password, TLS certificates | AWS Secrets Manager |

### Communication Patterns
| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| App → In-Process Cache | **Synchronous, in-memory** | Function call (nanoseconds) |
| App → ElastiCache | **Synchronous, network** | RESP3 (Redis protocol) over TLS |
| Janitor → Shards | **Async, internal** | Goroutine + mutex |
| Metrics → Prometheus/CloudWatch | **Async, push/pull** | HTTP (Prometheus) / CloudWatch API |
| Config → Parameter Store | **Async, poll** | Long-poll (5 min TTL) or watcher |

### Request / Data Flow

#### Read Path (Cache Hit - In-Process)
```
1. Client calls cache.Get("user:123")
2. Library computes shard = hash("user:123") % N
3. Shard.RLock()
4. Lookup key in map → entry found
5. Update LRU: move entry to head (O(1))
6. Increment LFU counter (if LFU policy)
7. Shard.RUnlock()
8. Return value, hit=true
9. Metrics: hits++, latency recorded
```
**Latency**: ~50-100 ns (lock) + ~20 ns (map lookup) + ~10 ns (list move) ≈ **< 200 ns p99**.

#### Read Path (Cache Miss → GetOrLoad)
```
1. Client calls cache.GetOrLoad("user:123", loaderFn, 1h)
2. Shard.RLock() → miss → Shard.RUnlock()
3. SingleFlight.Do(key, loaderFn):
   a. Check sync.Map for existing call → none
   b. Create call struct, store in map
   c. Execute loaderFn() (DB query)
   d. On return: store result, broadcast to waiters, delete from map
4. Waiters receive result
5. Shard.Lock() → Set(key, value, TTL) → Shard.Unlock()
6. Return value
```
**Latency**: DB latency + ~2 µs (single-flight overhead). **Only ONE DB query** for concurrent callers.

#### Write Path (Cache-Aside with Redis)
```
1. Client calls cache.Set("user:123", value, 1h)
2. Shard.Lock()
3. Insert/update entry in local map + LRU list
4. Shard.Unlock()
5. Async: RedisClient.Set(key, value, TTL) (fire-and-forget or awaited)
6. Metrics: sets++, latency recorded
```
**Consistency**: Eventual. Local write visible immediately; Redis write may lag ms. On read miss, local cache populated from Redis (read-through) or DB (cache-aside).

#### Write Path (Write-Through)
```
1. Client calls cache.Set("user:123", value, 1h)
2. RedisClient.Set(key, value, TTL) → await
3. On success: Shard.Lock() → insert local → Shard.Unlock()
4. On failure: return error (local cache NOT updated)
```
**Consistency**: Read-your-writes guaranteed. Higher latency (~2-3 ms).

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: GetOrLoad with Single-Flight Coalescing
```mermaid
sequenceDiagram
    participant C1 as Caller 1
    participant C2 as Caller 2
    participant C3 as Caller 3
    participant SF as SingleFlight Group
    participant DB as Database
    participant SH as Shard (Local Cache)

    C1->>SF: Do("user:123", loaderFn)
    C2->>SF: Do("user:123", loaderFn)
    C3->>SF: Do("user:123", loaderFn)
    
    SF->>SF: Check map: no existing call
    SF->>SF: Create call, store in map
    SF->>DB: Execute loaderFn() (SELECT * FROM users WHERE id=123)
    DB-->>SF: Return user data
    SF->>SH: Set("user:123", data, 1h)
    SF->>C1: Return data
    SF->>C2: Return data (waiters unblocked)
    SF->>C3: Return data (waiters unblocked)
    SF->>SF: Delete call from map
```
**Why this works**: `sync.Map` + `sync.Cond` (or channel) ensures exactly one `loaderFn` execution. All waiters share the same result or error.

### Concurrency Handling

#### In-Process: RWMutex per Shard
```go
func (s *Shard) Get(key string) ([]byte, bool) {
    s.mu.RLock()
    defer s.mu.RUnlock()
    entry, ok := s.entries[key]
    if !ok { return nil, false }
    s.policy.OnGet(entry) // Update LRU/LFU
    return entry.Value, true
}

func (s *Shard) Set(key string, value []byte, ttl time.Duration) {
    s.mu.Lock()
    defer s.mu.Unlock()
    // ... insert/update entry, evict if needed
    s.policy.OnSet(entry)
}
```
- **Read-heavy optimization**: `RLock` allows concurrent readers. Writers exclusive.
- **Lock striping**: `NumShards = GOMAXPROCS` (e.g., 16) → 16 independent locks.
- **Contention**: At 500k QPS, 16 shards → ~31k QPS/shard. `RWMutex` handles ~1M ops/sec/core. **No bottleneck.**

#### Lock-Free Alternative (Considered & Rejected)
- **Approach**: `sync/atomic` + immutable map (copy-on-write) or `dashmap` (Rust-style sharded map).
- **Why rejected**: 
  - Go's `RWMutex` is highly optimized (runtime support, no spinning).
  - Copy-on-write map allocation pressure at high write rates.
  - `dashmap` adds dependency; stdlib `RWMutex` + sharding is simpler and fast enough.
  - **Benchmark**: 16-shard `RWMutex` achieves 2.5M ops/sec on 16-core; lock-free ~3M ops/sec — not worth complexity.

#### Distributed: Redis Atomic Operations
- **Get**: `GET key` (single-threaded Redis, atomic).
- **Set**: `SET key value EX ttl` (atomic).
- **Delete**: `DEL key` (atomic).
- **GetOrLoad equivalent**: Lua script for atomic check-and-set (not needed; single-flight in client).
- **Hot key**: `SET key value EX ttl` + `PFADD` for tracking (or client-side suffixing).

### Consistency Model

| Mode | Consistency | Staleness Window | Use Case |
|------|-------------|------------------|----------|
| **In-Process Only** | **Linearizable** (strong) | 0 | Single instance, config, session data. |
| **Cache-Aside (Redis)** | **Eventual** | TTL + replication lag (ms) | Product catalog, user profiles, feeds. |
| **Write-Through (Redis)** | **Read-your-writes** | 0 (local) / ms (other instances) | Inventory, pricing, feature flags. |
| **Write-Behind (Async)** | **Eventual + potential loss** | Seconds (flush interval) | Counters, analytics, view counts. |

**Rationale for Cache-Aside Default**: 
- Simpler: app controls DB read.
- Delete-on-write (not update) avoids stale-value races (per Facebook Memcached paper).
- TTL bounds staleness; product tolerates 60s stale profile.

### Caching Strategy

| Layer | Strategy | TTL | Invalidation |
|-------|----------|-----|--------------|
| **In-Process (L1)** | Cache-Aside + Single-Flight | 60s - 1h (config) | Delete on write (local + Redis pub/sub) |
| **ElastiCache (L2)** | Cache-Aside (read-through) | Same as L1 | Delete on write (from app) |
| **CDN (Static Assets)** | Pull CDN (CloudFront) | 1y (immutable) | Cache key includes hash |

**Stampede Protection (Multi-Layer)**:
1. **Single-Flight (L1)**: Coalesces within process.
2. **Jittered TTL**: `actualTTL = baseTTL + random(-10%, +10%)` → desynchronizes expiry.
3. **Stale-While-Revalidate (Optional)**: On TTL expiry, serve stale value (max 30s) while background refresh runs.
4. **Redis Lease (Advanced)**: Redis `SET key value EX ttl NX` — only one client gets lock to recompute (per Facebook paper).

### Asynchronous Processing

#### Write-Behind Queue (Optional, for High Write Throughput)
```go
type WriteBehindQueue struct {
    buf     []WriteOp
    mu      sync.Mutex
    cond    *sync.Cond
    flushInterval time.Duration
    redis   *RedisClient
}

type WriteOp struct {
    Key   string
    Value []byte
    TTL   time.Duration
    Op    string // "set" or "del"
}
```
- **Flush policy**: Batch size ≥ 100 OR interval ≥ 100ms.
- **Failure handling**: Retry with exponential backoff (max 3); on persistent failure, log alert + drop (metrics: `write_behind_dropped_total`).
- **Consistency trade-off**: Writes acknowledged locally before Redis; potential loss on crash. **Only for non-critical data** (counters, metrics).

#### Janitor (TTL Expiry)
```go
func (s *Shard) runJanitor(interval time.Duration) {
    ticker := time.NewTicker(interval)
    defer ticker.Stop()
    for {
        select {
        case <-ticker.C:
            s.evictExpired()
        case <-s.janitorStop:
            return
        }
    }
}

func (s *Shard) evictExpired() {
    now := time.Now().UnixNano()
    s.mu.Lock()
    defer s.mu.Unlock()
    for key, entry := range s.entries {
        if entry.ExpiresAt > 0 && entry.ExpiresAt < now {
            delete(s.entries, key)
            s.removeFromLRU(entry)
            s.stats.Evictions++
        }
    }
}
```
- **Frequency**: Every 60s (configurable).
- **Cost**: Scans all entries in shard. At 3M entries/shard, ~10ms scan. Acceptable.
- **Optimization**: Maintain a **min-heap of (expiresAt, key)** for O(log n) expiry pop (only for TTL-heavy workloads).

### Failure Scenarios

| Failure | Detection | Mitigation |
|---------|-----------|------------|
| **In-process OOM** | `MaxMemoryBytes` exceeded; eviction can't keep up | Return `ErrMemoryLimit`; apply backpressure; alert on `cache_memory_pressure` metric. |
| **Hot key overload** | Single shard CPU > 80%; latency p99 > 1ms | Key suffixing (auto-detect via access count); local L2 cache; move to dedicated shard. |
| **Redis primary failover** | ElastiCache events + client reconnect errors | `go-redis` auto-reconnect; retry with backoff; read from replica during failover (if `ReadFromReplicas=true`). |
| **Redis network partition** | Client timeouts; CloudWatch `ReplicationLag` spike | Circuit breaker (stop sending to Redis after 5 errors/10s); serve from local cache only; alert. |
| **Cache stampede (missed)** | Sudden DB QPS spike; `cache_miss_total` spike | Single-flight + jittered TTL prevent; if occurs, emergency TTL extension via Parameter Store. |
| **Janitor goroutine leak** | `janitor_stop` channel not closed on `Close()` | `Close()` waits for janitor to exit; test with `runtime.NumGoroutine()`. |
| **Config drift** | Parameter Store value ≠ running config | Periodic poll (5 min) + on-change notification (SNS); log drift. |

### Bottleneck Analysis

| Bottleneck | Symptom | Solution |
|------------|---------|----------|
| **Shard lock contention** | High `sync.RWMutex` wait time (pprof) | Increase `NumShards` (power of 2); use `sync.Map` for read-heavy (Go 1.20+). |
| **Hot key single-shard** | One shard 10× CPU of others | Key suffixing (auto); local L2 cache; dedicated "hot shard" with more CPU. |
| **Redis network bandwidth** | `NetworkBytesOut` > 1 Gbps | Enable compression (Snappy); reduce value size; read from local L1. |
| **Janitor scan latency** | Stop-the-world > 10ms | Min-heap for TTL; incremental scan (process 1000 entries/tick). |
| **Single-flight map growth** | `sync.Map` size unbounded | Auto-cleanup: delete entry after call completes; max 10k concurrent calls. |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Dimension | In-Process | Distributed (ElastiCache) |
|-----------|------------|---------------------------|
| **Compute** | Add shards (up to 64); scale vertically (larger instance) | Add shards (Cluster mode: up to 500); scale node type (r6g.large → r6g.4xlarge). |
| **Memory** | Bounded by instance RAM (max 128 GB r6g.4xlarge) | Add nodes; each shard gets own primary+replica. |
| **Throughput** | ~1M ops/sec (16 shards, 16 cores) | ~500k ops/sec per shard (Redis single-threaded); 500 shards = 250M ops/sec. |
| **Auto-scaling** | Manual (restart with new `NumShards`) | ElastiCache Cluster: online resharding (slot migration). |

**In-Process Scaling Limit**: Single process. For multi-instance, **must use distributed tier**. In-process cache becomes L1; ElastiCache L2.

### Load Balancing
- **In-Process**: No load balancer (library is local).
- **Distributed**: Client-side sharding via `go-redis` cluster client. Slot map cached locally; updated on `MOVED`/`ASK` redirects.

### Fault Tolerance

| Component | Redundancy | Failover Time | Data Loss |
|-----------|------------|---------------|-----------|
| **In-Process Cache** | None (single process) | N/A (process restart = cold cache) | All (unless write-behind to Redis) |
| **ElastiCache Primary** | 1-5 replicas per shard (Multi-AZ) | < 30s (DNS failover) | Async replication: last few ms |
| **ElastiCache Replica** | Promoted to primary | Automatic | None (has replicated data) |
| **Write-Behind Queue** | In-memory only | Lost on crash | Unflushed writes (by design) |

### Availability & Disaster Recovery

| Metric | Target | Mechanism |
|--------|--------|-----------|
| **RTO (Recovery Time Objective)** | < 5 min (distributed) | ElastiCache Multi-AZ auto-failover; warm cache from replica. |
| **RPO (Recovery Point Objective)** | < 1 sec (distributed) | Async replication (typically < 100ms lag). |
| **Cold Start Warmup** | < 2 min for 10M keys | `Warmup()` from Redis (parallel, 100 workers); or background refresh on first miss. |
| **Multi-Region** | ElastiCache Global Datastore | Active-active (primary in each region); conflict resolution: last-write-wins. |

### Performance Optimization

| Technique | Impact |
|-----------|--------|
| **xxHash64** for sharding | 2× faster than `fnv`, better distribution. |
| **Pre-allocated entry pool** | Reduces GC pressure (reuse `CacheEntry` structs). |
| **Value compression (Snappy)** | 50-70% size reduction for JSON; ~50 ns compress/decompress. |
| **Local L2 cache (1k entries)** | 99% hit rate for top 0.1% keys; eliminates Redis RTT. |
| **Connection pooling** | 10× shard count connections; reuse avoids TLS handshake. |
| **Pipelining (Redis)** | Batch `MGET`/`MSET` for bulk warmup; 10× throughput. |
| **Read replicas** | Offload read traffic from primary; `ReadFromReplicas=true`. |

---

## 9. Security & Data Protection

### Authentication
- **In-Process**: N/A (same trust boundary).
- **ElastiCache**: 
  - **IAM Authentication** (preferred): IAM role → `AuthToken` via `elasticache:GetAuthToken`; no passwords.
  - **Redis AUTH**: Username/password stored in **AWS Secrets Manager**; rotated every 90 days.

### Authorization
- **Network**: Security groups allow only application SG → ElastiCache SG on port 6379.
- **IAM Policies**: Least privilege — `elasticache:Connect` only for app role.

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In-Transit** | TLS 1.2+ (ElastiCache in-transit encryption); `go-redis` `TLSConfig`. |
| **At-Rest** | ElastiCache encryption at rest (AWS KMS key); automatic for snapshots/backups. |
| **In-Memory (In-Process)** | Not encrypted (same process); if required, use `memguard` or encrypt values before `Set`. |

### PII / Sensitive Data
- **Data Minimization**: Cache only non-PII or tokenized references (e.g., `user:123` → `{name: "John", emailHash: "sha256..."}`).
- **TTL Enforcement**: Short TTL (5-15 min) for PII; auto-expiry limits exposure.
- **Audit Logging**: Log cache `Set`/`Delete` for PII keys (CloudTrail + custom structured logs).

### Abuse Prevention
- **Rate Limiting**: Per-client `GetOrLoad` concurrency limit (max 100 in-flight per key).
- **Key Validation**: Reject keys > 256 bytes; reject values > 1 MB (configurable).
- **Memory Quotas**: Per-tenant shard allocation (multi-tenant mode).

### Audit Logging
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "operation": "SET",
  "key": "user:12345",
  "tenant": "acme-corp",
  "size_bytes": 2048,
  "ttl_sec": 3600,
  "source_ip": "10.0.1.42",
  "trace_id": "abc123"
}
```
- Shipped to CloudWatch Logs → OpenSearch/S3 for compliance.

---

## 10. Observability & Operations

### Metrics (Prometheus / CloudWatch)
| Metric | Type | Description | Alert Threshold |
|--------|------|-------------|-----------------|
| `cache_hits_total` | Counter | Total cache hits | — |
| `cache_misses_total` | Counter | Total cache misses | — |
| `cache_hit_ratio` | Gauge | `hits / (hits + misses)` | < 0.95 (warning), < 0.90 (critical) |
| `cache_evictions_total` | Counter | Entries evicted (memory pressure) | > 1000/s (warning) |
| `cache_entries` | Gauge | Current entry count | > 90% max (warning) |
| `cache_memory_bytes` | Gauge | Estimated memory usage | > 85% `MaxMemoryBytes` (warning) |
| `cache_get_latency_us` | Histogram | Get latency (µs) | p99 > 500 µs (warning) |
| `cache_set_latency_us` | Histogram | Set latency (µs) | p99 > 1000 µs (warning) |
| `cache_getorload_duration_us` | Histogram | GetOrLoad total time (incl. loader) | p99 > 500 ms (warning) |
| `cache_singleflight_active` | Gauge | Concurrent single-flight calls | > 10,000 (warning) |
| `cache_write_behind_queue_size` | Gauge | Pending async writes to Redis | > 10,000 (warning) |
| `cache_redis_errors_total` | Counter | Redis client errors | > 10/min (warning) |

### Logging
- **Structured JSON** (zerolog / zap).
- **Correlation ID**: `trace_id` from X-Ray / W3C TraceContext propagated through `GetOrLoad` → DB → Cache.
- **Log Levels**:
  - `DEBUG`: Cache hit/miss, eviction details.
  - `INFO`: Warmup start/end, config changes, janitor cycles.
  - `WARN`: Memory pressure, Redis errors, single-flight queue buildup.
  - `ERROR`: OOM, Redis connection failure, loader panic recovered.

### Distributed Tracing (AWS X-Ray)
```go
// In GetOrLoad
ctx, seg := xray.BeginSubsegment(ctx, "Cache.GetOrLoad")
defer seg.Close()

val, err := cache.GetOrLoad(key, func() ([]byte, error) {
    ctx, dbSeg := xray.BeginSubsegment(ctx, "DB.Query")
    defer dbSeg.Close()
    return db.GetUser(ctx, id)
}, ttl)
```
- **Annotations**: `cache.hit=true/false`, `cache.key=user:123`, `cache.shard=3`.
- **Metadata**: `loader_duration_ms`, `value_size_bytes`.

### Alerting
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `CacheHitRatioLow` | `cache_hit_ratio < 0.90` for 5m | Critical | Check TTL, eviction rate, working set size; increase memory or TTL. |
| `CacheMemoryPressure` | `cache_memory_bytes > 0.9 * MaxMemoryBytes` | Warning | Scale instance; increase `MaxMemoryBytes`; check for memory leak. |
| `CacheRedisUnavailable` | `cache_redis_errors_total > 10/min` | Critical | Check ElastiCache health; failover; circuit breaker status. |
| `CacheStampedeDetected` | `cache_misses_total` rate > 10× baseline | Critical | Enable emergency TTL extension; check single-flight functioning. |
| `CacheEvictionRateHigh` | `cache_evictions_total > 1000/s` | Warning | Working set > memory; scale or increase eviction efficiency. |

### Operational Recovery
| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **Hit ratio drop** | Check `cache_misses_total` + `cache_evictions_total`; inspect TTL config. | Increase TTL; warmup hot keys; scale memory. |
| **Redis failover** | CloudWatch `PrimaryNodeReplaced` event; client reconnect logs. | Verify `go-redis` reconnected; check replication lag; monitor hit ratio. |
| **OOM / Process restart** | `cache_entries` → 0; `cache_memory_bytes` → 0; uptime reset. | Trigger `Warmup()` from Redis; alert on-call if warmup > 5 min. |
| **Hot key overload** | One shard CPU 100%; `cache_get_latency_us` p99 spike on one shard. | Enable key suffixing for that key; add local L2 cache; consider dedicated shard. |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale | Alternatives Considered |
|----------|--------|-----------|-------------------------|
| **Concurrency Primitive** | `sync.RWMutex` per shard (16-64 shards) | Stdlib, well-optimized, linearizable, simple. Lock-free adds complexity for marginal gain. | Lock-free (atomic + immutable map), `dashmap`, channel-based actor model. |
| **Eviction Policy Default** | **LRU** | Best general-purpose; O(1) with doubly-linked list; predictable. | LFU (better for stable hot sets), ARC (adaptive, complex), FIFO (poor hit ratio). |
| **Sharding Strategy** | Fixed `NumShards` at startup (power of 2) | No rebalancing needed; deterministic; fast bitmask modulo. | Consistent hashing (needed for dynamic nodes), rendezvous hashing. |
| **Cache-Aside vs Write-Through** | **Cache-Aside (default)** | App controls DB read; delete-on-write avoids stale-value race; simpler. | Write-through (stronger consistency, higher write latency), write-behind (throughput, data loss risk). |
| **Stampede Protection** | **Single-Flight + Jittered TTL** | Single-flight eliminates thundering herd within process; jitter desynchronizes expiry across instances. | Redis leases (distributed, complex), probabilistic early expiry, external lock service. |
| **Distributed Backend** | **ElastiCache Redis (Cluster Mode)** | Managed, Multi-AZ, TLS, IAM, horizontal scaling, Global Datastore. | Self-managed Redis (ops burden), Memcached (no structures/persistence), DynamoDB (latency/cost). |
| **TTL Expiry** | **Lazy + Janitor (1 min)** | Lazy on access (zero cost for cold keys); janitor bounds memory for never-accessed expired keys. | Per-key timer (millions of timers = overhead), Redis native expiry (only for distributed). |
| **Hot Key Handling** | **Key Suffixing + Local L2** | Suffixing spreads load across shards; L2 eliminates network for hottest keys. | Dedicated hot shard (complex), request coalescing only (doesn't spread CPU). |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Single global `sync.Map`** | No ordered eviction (LRU/LFU impossible); no TTL scan; contention at high write rates. |
| **Channel-based actor per shard** | Higher latency (channel send/recv); more goroutines; no benefit over `RWMutex`. |
| **ARC (Adaptive Replacement Cache)** | Complex implementation; LRU/LFU sufficient for 95% cases; ARC shines only in specific workloads. |
| **Write-Behind as Default** | Data loss on crash unacceptable for most cache use cases; opt-in only for counters/metrics. |
| **Consistent Hashing for In-Process** | Overhead of ring maintenance; fixed shards simpler and faster for static node count. |
| **Badger/RocksDB Embedded** | Disk-based; latency ~100µs vs <1µs; overkill for in-memory cache. |
| **Custom Hash Map (e.g., `phmap` port)** | Go map is highly optimized; custom adds dependency and unsafe code. |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Single-Process Bound** | In-process cache cannot share across instances. | Use ElastiCache as L2; in-process = L1 only. |
| **No Persistence** | Cold restart = empty cache → DB stampede. | Warmup from Redis; `Warmup()` API; staggered deploy. |
| **Fixed Shard Count** | Cannot reshard without restart. | Choose high initial count (64); restart on config change (rare). |
| **LFU Decay Heuristic** | Fixed decay interval may not match traffic shifts. | Configurable decay period; monitor `lfu_decay_events_total`. |
| **Write-Behind Data Loss** | Unflushed writes lost on crash. | Document clearly; only for non-critical data; flush interval ≤ 100ms. |

### Future Improvements

| Improvement | Description | Effort |
|-------------|-------------|--------|
| **Dynamic Resharding** | Online shard split/merge without restart (like Redis Cluster). | High (requires consistent hashing + state transfer). |
| **Tiered Storage (RAM + SSD)** | Offload cold entries to local NVMe (like Redis on Flash). | High (new storage engine). |
| **Adaptive Eviction (ARC/ML)** | Learn access patterns; auto-switch LRU/LFU. | Medium (policy plugin + telemetry). |
| **WASM/Plugin Loader** | Custom eviction policies via WebAssembly. | Medium (wasmtime integration). |
| **Multi-Tenant Quotas** | Per-tenant memory/ops limits with fair sharing. | Medium (shard allocation + token bucket). |
| **Cache Mesh (Sidecar)** | Deploy as sidecar (Envoy-style) for polyglot support. | High (gRPC API + protocol). |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Sharded In-Process Cache with RWMutex** — 16-64 shards eliminate lock contention; linearizable reads/writes; sub-µs latency.
2. **Single-Flight Request Coalescing** — `GetOrLoad` guarantees exactly one DB call per key per miss; eliminates thundering herd within process.
3. **LRU Default with Pluggable Policies** — Doubly-linked list gives O(1) eviction; LFU/TTL available for specialized workloads.
4. **Cache-Aside with Delete-on-Write + Optional ElastiCache L2** — Simplicity + eventual consistency; delete-on-write avoids stale-value races (per Facebook Memcached).
5. **Jittered TTL + Stale-While-Revalidate** — Desynchronizes expiry across instances; serves stale data during refresh to prevent stampedes.

### Biggest Technical Challenges
1. **Hot Key Skew** — Zipfian access concentrates 50% traffic on 1% keys. Solved by key suffixing (spread across shards) + local L2 cache (eliminate network).
2. **Cache Stampede at Scale** — Single-flight works within process; across instances needs jittered TTL + optional Redis leases. Hard to test realistically.
3. **Memory Pressure & Eviction Latency** — Janitor scan can pause shard. Mitigated by incremental scan + min-heap for TTL-heavy workloads.
4. **Distributed Consistency vs Latency** — Cache-aside (fast, eventual) vs write-through (slow, strong). Choice depends on data semantics (profile vs inventory).
5. **Cold Start Warmup** — Empty cache after deploy → DB overload. Solved by `Warmup()` from Redis + staggered rollout.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Latency** | Eventual (cache-aside) | Read-your-writes for cross-instance (mitigated by write-through option). |
| **Simplicity vs Features** | Fixed shards, no dynamic resharding | Operational flexibility (restart to reshard). |
| **Durability vs Throughput** | In-memory only (no persistence) | Cold-start penalty (mitigated by L2 warmup). |
| **Generality vs Optimization** | Pluggable policies, single-flight | Code complexity (but encapsulated in library). |

### Potential Follow-up Questions
1. **"How would you handle a cache stampede across 100 app instances?"** → Jittered TTL + Redis lease (SET NX) + stale-while-revalidate; single-flight only helps within one process.
2. **"What if the working set grows beyond RAM?"** → Tier to ElastiCache (larger nodes); enable LFU to keep hottest in RAM; consider SSD tier (Redis on Flash).
3. **"How do you invalidate cache on DB update without distributed transactions?"** → Delete-on-write (idempotent); publish invalidation event via Redis Pub/Sub or EventBridge; TTL bounds staleness.
4. **"Why not use a single global `sync.Map`?"** — No LRU/LFU ordering; no TTL scan; contention at high write rates; sharding is essential for CPU scaling.
5. **"How would you implement LFU efficiently?"** — Min-heap of (frequency, key) + periodic decay (divide all counts by 2); or approximate LFU (Redis-style) with Morris counter.
6. **"What happens during ElastiCache failover?"** → Client reconnects (go-redis auto-retry); reads may hit replica (stale by <100ms); writes block until new primary elected (~30s).
7. **"How do you measure cache effectiveness in production?"** → Hit ratio (target >99%), miss rate → DB QPS, eviction rate, p99 latency, memory utilization. Alert on hit ratio <95%.
8. **"Can this cache be used for distributed locking?"** — Yes, via `SET key value NX EX ttl` in Redis; but use dedicated lock library (Redlock) for correctness. In-process cache cannot coordinate across instances.

---

*Document Version: 1.0*  
*Generated following Generic_format.md template*  
*Sources: grokking-system-design (caching, redis-internals, memcached-at-facebook, caching-strategies, redis-vs-memcached), awesome-system-design (caching, distributed-cache), system-design-primer (cache, query_cache), system-design-explainer (NOTES.md)*