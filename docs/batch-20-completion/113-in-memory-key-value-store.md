# System Design: In-Memory Key-Value Store

## 1. Problem Understanding

### Problem Statement
Design a high-performance, distributed in-memory key-value store (like Redis or Memcached) that supports sub-millisecond latency for GET/SET/DELETE operations, horizontal scaling via sharding, configurable persistence, replication for high availability, and optional data structures beyond simple strings (hashes, lists, sets, sorted sets). The system must handle millions of operations per second while providing durability guarantees and graceful failure recovery.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| Is this a library or a standalone server? | **Standalone server** — network-accessible via RESP/Redis protocol or Memcached binary protocol; clients connect over TCP/TLS. |
| Single-node or distributed? | **Distributed by default** — sharding across nodes via consistent hashing or hash slots; single-node mode for development. |
| Data structures required? | **Core**: Strings (GET/SET/DEL). **Extended**: Hashes, Lists, Sets, Sorted Sets, Streams (Redis-compatible). |
| Persistence model? | **Dual**: RDB snapshots (point-in-time) + AOF (append-only log); configurable durability (every write, every second, never). |
| Replication / HA? | **Primary-replica** with async replication; automatic failover via Sentinel or built-in consensus (Raft-based for metadata). |
| Consistency model? | **Eventual** for replicated reads; **strong** (linearizable) for primary writes; **read-your-writes** via sticky routing to primary. |
| Eviction policies? | **LRU** (default), **LFU**, **Random**, **TTL-only**, **No-eviction** (OOM on memory pressure). |
| TTL / Expiry? | Per-key TTL with millisecond precision; lazy + active expiry (random sampling). |
| Transactions? | **MULTI/EXEC** (optimistic locking via WATCH); Lua scripting for atomic multi-key operations. |
| Pub/Sub? | **Required** — channels + pattern subscriptions; optional Redis Streams for consumer groups. |

### Scope & Assumptions
- **In-scope**: Distributed KV server with sharding, replication, persistence, pub/sub, Lua scripting, cluster management, client protocol (RESP3).
- **Out-of-scope**: SQL queries, secondary indexes, full-text search, graph queries, ACID transactions across shards, cross-region active-active (handled by Global Datastore equivalent).
- **Assumptions**:
  - Working set fits in aggregate RAM across cluster (if not, tier to disk or reduce scope).
  - Read-heavy workloads typical (95:5 to 99:1 read:write).
  - Keys are strings (max 512 MB per key, practical limit ~100 KB).
  - Values are binary-safe strings; serialization (JSON, msgpack, protobuf) is client responsibility.
  - Network partitions are rare but handled via quorum writes for metadata; data plane favors availability.

### Actors / User Roles
| Actor | Interaction |
|-------|-------------|
| **Application Developer** | Connects via client library (redis-py, go-redis, Lettuce, StackExchange.Redis); issues GET/SET/DEL, uses Lua scripts, subscribes to channels. |
| **Platform/Infra Engineer** | Deploys cluster (Kubernetes Operator, EC2, ElastiCache); configures shards, replicas, persistence, memory limits, TLS, ACLs. |
| **SRE/On-call** | Monitors latency, hit ratio, memory, replication lag, failover events; runs manual failover, resharding, backup/restore. |
| **Security Engineer** | Configures ACL users, TLS certificates, network policies, audit logging, encryption at rest. |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | `GET key` — retrieve value by key; return nil if not found | P0 |
| FR2 | `SET key value [EX seconds] [PX milliseconds] [NX|XX]` — store value with optional TTL and conditionals | P0 |
| FR3 | `DEL key [key ...]` — delete one or more keys | P0 |
| FR4 | `EXISTS key [key ...]` — check key existence | P0 |
| FR5 | `EXPIRE key seconds` / `PEXPIRE key milliseconds` / `TTL key` / `PTTL key` — TTL management | P0 |
| FR6 | Hash operations: `HSET`, `HGET`, `HGETALL`, `HDEL`, `HEXISTS`, `HINCRBY` | P1 |
| FR7 | List operations: `LPUSH`, `RPUSH`, `LPOP`, `RPOP`, `LRANGE`, `LLEN` | P1 |
| FR8 | Set operations: `SADD`, `SREM`, `SMEMBERS`, `SISMEMBER`, `SCARD`, `SINTER` | P1 |
| FR9 | Sorted Set operations: `ZADD`, `ZRANGE`, `ZRANK`, `ZSCORE`, `ZINCRBY`, `ZREM` | P1 |
| FR10 | Stream operations: `XADD`, `XREAD`, `XRANGE`, `XGROUP`, `XACK` (consumer groups) | P2 |
| FR11 | `MGET` / `MSET` / `MSETNX` — atomic multi-key operations (same shard only) | P1 |
| FR12 | `INCR` / `DECR` / `INCRBY` / `DECRBY` / `INCRBYFLOAT` — atomic counters | P0 |
| FR13 | `MULTI` / `EXEC` / `DISCARD` / `WATCH` — optimistic transaction block | P1 |
| FR14 | `EVAL` / `EVALSHA` / `SCRIPT LOAD` / `SCRIPT FLUSH` — Lua scripting (atomic execution) | P1 |
| FR15 | Pub/Sub: `SUBSCRIBE`, `PUBLISH`, `PSUBSCRIBE`, `PUNSUBSCRIBE` | P1 |
| FR16 | Cluster management: `CLUSTER MEET`, `CLUSTER ADDSLOTS`, `CLUSTER DELSLOTS`, `CLUSTER REBALANCE` | P1 |
| FR17 | Persistence: `BGSAVE` (RDB), `BGREWRITEAOF`, `LASTSAVE` | P1 |
| FR18 | Replication: `REPLICAOF`, `ROLE`, `PSYNC` / `SYNC` | P1 |
| FR19 | Admin: `INFO`, `CONFIG GET/SET`, `MEMORY USAGE`, `CLIENT LIST`, `ACL LIST/SETUSER` | P1 |
| FR20 | `SCAN` / `SSCAN` / `HSCAN` / `ZSCAN` — cursor-based iteration (non-blocking) | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target | Rationale |
|----|-------------|--------|-----------|
| NFR1 | **Read latency (p99)** | < 1 ms (local), < 2 ms (cross-AZ) | In-memory + single-threaded event loop; network RTT dominant. |
| NFR2 | **Write latency (p99)** | < 2 ms (local), < 4 ms (cross-AZ) | Includes AOF fsync (everysec) + replication ack (WAIT). |
| NFR3 | **Throughput (per shard)** | 100k ops/sec (read), 50k ops/sec (write) | Single-threaded command loop; I/O threads offload network. |
| NFR4 | **Cluster throughput** | 10M+ ops/sec (100 shards) | Linear scaling via hash slots; no cross-shard coordination for single-key ops. |
| NFR5 | **Memory efficiency** | < 20% overhead vs raw data | Efficient encodings (intset, ziplist/listpack, dict); shared strings. |
| NFR6 | **Availability (single AZ)** | 99.95% | Primary-replica failover < 30s; Sentinel/consensus detection. |
| NFR7 | **Availability (multi-AZ)** | 99.99% | Multi-AZ replicas; automatic failover; client-side routing. |
| NFR8 | **Durability (AOF everysec)** | < 1 sec data loss | AOF fsync every second; replicas lag typically < 100ms. |
| NFR9 | **Durability (AOF always)** | Zero data loss (on primary) | `fsync` on every write; latency impact ~2-3x. |
| NFR10 | **RPO (multi-AZ)** | < 1 second | Async replication; typical lag < 100ms. |
| NFR11 | **RTO (failover)** | < 30 seconds | Sentinel detection + DNS/client reroute; replica promotion. |
| NFR12 | **Scalability** | 1000+ nodes, 16384 hash slots | Redis Cluster architecture; online resharding. |

### Out of Scope
- Cross-shard transactions (use Lua only for same-slot keys).
- Geo-replication / active-active (handled by separate Global Datastore layer).
- SQL/secondary index queries (use Elasticsearch/OpenSearch alongside).
- Embedded mode (this is a network server).
- Custom data types beyond Redis 7.x core types.
- Built-in ML/AI inference (use Redis Stack modules separately).

---

## 3. Capacity Estimation

### Traffic & Usage Estimates
| Parameter | Value | Derivation |
|-----------|-------|------------|
| **DAU** | 50M | Large consumer platform (social, e-commerce). |
| **Peak QPS (read)** | 5,000,000 | DAU × 100 req/day ÷ 86,400 × 10 (peak factor) ≈ 5.8M → rounded. |
| **Peak QPS (write)** | 100,000 | 2% write ratio (read-heavy caching + counters). |
| **Read:Write ratio** | 98:2 | Typical for caching, session store, leaderboards. |
| **Unique keys (working set)** | 500M | 50M users × ~10 keys/user + system keys. |
| **Avg value size** | 2 KB | JSON session, user profile, cached HTML fragment. |
| **Hot key concentration** | Top 0.1% keys = 30% traffic | Zipfian (α ≈ 1.2); celebrity keys, config flags. |
| **Pub/Sub messages/sec** | 50,000 | Notifications, cache invalidation, real-time updates. |
| **Lua script executions/sec** | 10,000 | Rate limiting, atomic check-and-set, aggregation. |

### Storage Estimation
| Metric | Calculation | Result |
|--------|-------------|--------|
| **Raw data size** | 500M keys × 2 KB | **1 TB** |
| **Metadata overhead** | ~72 bytes/entry (dict entry, expiry, refcount, LRU/LFU) | **36 GB** |
| **AOF buffer (1 sec)** | 100k writes × 2 KB | **200 MB** |
| **RDB snapshot (compressed)** | ~40% of raw (LZF) | **400 GB** |
| **Replication buffer** | 100 MB per replica | **100 MB × replica count** |
| **Total memory (per shard, 100 shards)** | (1 TB + 36 GB) / 100 × 1.2 (overhead) | **~12.4 GB/shard** |
| **Node sizing (primary + 1 replica)** | 12.4 GB × 2 | **~25 GB/node** → **r6g.xlarge (32 GB)** |
| **Cluster total (100 shards, 2 replicas)** | 100 × 3 × 32 GB | **9.6 TB RAM** → **300 r6g.xlarge nodes** |

### Bandwidth Estimation
| Direction | Calculation | Result |
|-----------|-------------|--------|
| **Read egress (client ← server)** | 5M QPS × 2 KB | **10 GB/s** (aggregate) |
| **Write ingress (client → server)** | 100k QPS × 2 KB | **200 MB/s** |
| **Replication traffic (primary → replica)** | 100k writes × 2 KB × 2 replicas | **400 MB/s** per primary |
| **Cluster bus gossip** | 1000 nodes × 1 KB/msg × 10/sec | **10 MB/s** (negligible) |
| **AOF rewrite (periodic)** | 1 TB / 3600s (1hr) | **280 MB/s** burst during rewrite |

### Key Observations
1. **Shard count drives node count** — 16,384 hash slots across 100 shards = 164 slots/shard; each node ~12 GB data + overhead fits in r6g.xlarge.
2. **Hot keys dominate** — 0.1% keys (500k) serve 30% traffic (1.5M QPS); requires **hot key replication** (READONLY replicas, local L2 cache in client) or **key splitting**.
3. **Memory is primary cost** — 9.6 TB RAM ≈ $2.4M/month (on-demand); reserved instances ~40% less.
4. **AOF rewrite is I/O intensive** — Schedule during low traffic; use `BGREWRITEAOF` auto-trigger (AOF size > 2× base).
5. **Pub/Sub fan-out** — 50k msg/sec × 100 subscribers = 5M deliveries/sec; use sharded channels or Redis Streams for consumer groups.

---

## 4. API Design

### Protocol
- **Primary**: **RESP3** (Redis Serialization Protocol v3) — binary-safe, typed, supports client-side caching, push notifications.
- **Legacy**: **RESP2** — backward compatible; **Memcached binary/text** — optional compatibility mode.

### Core Endpoints (RESP3 Commands)
| Command | Arity | Flags | Description |
|---------|-------|-------|-------------|
| `GET` | 2 | readonly, fast | Get string value |
| `SET` | 3+ | write, denyoom | Set string with options (EX, PX, NX, XX, KEEPTTL, GET) |
| `DEL` | 2+ | write | Delete keys |
| `MGET` | 2+ | readonly | Multi-get (same slot only in cluster) |
| `MSET` | 3+ | write, denyoom | Multi-set (same slot only) |
| `INCR` | 2 | write, denyoom, fast | Atomic increment |
| `EXPIRE` | 3 | write, fast | Set TTL in seconds |
| `TTL` | 2 | readonly, fast | Get remaining TTL |
| `EXISTS` | 2+ | readonly, fast | Key existence count |
| `SCAN` | 2+ | readonly, random | Cursor-based iteration |
| `HSET` | 4+ | write, denyoom, fast | Hash field set |
| `HGET` | 3 | readonly, fast | Hash field get |
| `HGETALL` | 2 | readonly | All hash fields |
| `LPUSH`/`RPUSH` | 3+ | write, denyoom, fast | List push |
| `LPOP`/`RPOP` | 2+ | write, fast | List pop |
| `LRANGE` | 4 | readonly | List range |
| `SADD` | 3+ | write, denyoom, fast | Set add |
| `SMEMBERS` | 2 | readonly | Set members |
| `ZADD` | 4+ | write, denyoom, fast | Sorted set add |
| `ZRANGE` | 4+ | readonly | Sorted set range |
| `XADD` | 4+ | write, denyoom, fast | Stream append |
| `XREAD` | 4+ | readonly, blocking | Stream read |
| `PUBLISH` | 3 | write, fast | Pub/Sub publish |
| `SUBSCRIBE` | 2+ | pubsub, noscript | Subscribe to channels |
| `EVAL` | 3+ | write, denyoom | Execute Lua script |
| `MULTI` | 1 | no-script | Start transaction |
| `EXEC` | 1 | no-script | Execute transaction |

### Request / Response Examples

**GET (Hit)**
```
> GET user:12345
$34
{"name":"John","email":"john@example.com"}
```

**GET (Miss)**
```
> GET user:99999
$-1
```

**SET with TTL and NX**
```
> SET user:12345 "data" EX 3600 NX
+OK
```

**MGET (Pipeline)**
```
> MGET user:1 user:2 user:3
*3
$5
data1
$-1
$5
data3
```

**Lua Script (Atomic Rate Limit)**
```
> EVAL "local c=redis.call('INCR',KEYS[1]) if c>tonumber(ARGV[1]) then redis.call('DECR',KEYS[1]) return 0 else return 1 end" 1 ratelimit:user:123 100
:1
```

**Pub/Sub**
```
> SUBSCRIBE notifications
*3
$9
subscribe
$13
notifications
:1

# Publisher in another connection:
> PUBLISH notifications "hello"
:1

# Subscriber receives:
*3
$7
message
$13
notifications
$5
hello
```

### Authentication / Authorization
- **ACL Users** (Redis 6+): `ACL SETUSER alice on >password ~cached:* +@read +@write`
- **Permissions**: Category-based (`@read`, `@write`, `@admin`, `@dangerous`) + key patterns + command allow/deny.
- **TLS**: Mutual TLS (mTLS) for client-server; certificates managed via cert-manager / ACM.
- **Network**: Private subnets; security groups restrict to application SGs; VPC endpoints for ElastiCache.

### Pagination / Filtering
- **SCAN cursor**: `SCAN 0 MATCH user:* COUNT 100` → returns cursor + keys.
- **SSCAN/HSCAN/ZSCAN**: Same pattern for sets, hashes, sorted sets.
- **XRANGE/XREVRANGE**: Stream range by ID (timestamp-based).

### Idempotency
- `SET` with `XX` (only update existing) or `NX` (only set if not exists) — idempotent by design.
- `DEL` — idempotent (deleting non-existent key returns 0).
- `INCR` — **not idempotent**; use Lua script with `GET` check for idempotent increment.
- Lua scripts — **idempotent if written correctly** (no side effects on retry); `EVALSHA` ensures script hasn't changed.

### Error Handling
| Error Code | Meaning | Retryable |
|------------|---------|-----------|
| `-ERR unknown command` | Command not recognized | No |
| `-WRONGTYPE` | Operation against wrong data type | No |
| `-NOPERM` | ACL permission denied | No |
| `-OOM` | Out of memory (eviction failed) | No (backpressure) |
| `-LOADING` | Server loading RDB/AOF | Yes (short) |
| `-BUSY` | Script timeout (slow script) | Yes (kill script first) |
| `-READONLY` | Read sent to replica without READONLY | Yes (redirect) |
| `-CLUSTERDOWN` | Cluster not operational | Yes (failover) |
| `-MOVED` / `-ASK` | Key moved to different slot | Yes (client reroute) |
| `ECONNRESET` / `ETIMEDOUT` | Network error | Yes (with backoff) |

---

## 5. Data Model & Database Design

### Core Entities

#### RedisObject (Internal Representation)
```c
typedef struct redisObject {
    unsigned type:4;        // REDIS_STRING, REDIS_LIST, REDIS_SET, REDIS_ZSET, REDIS_HASH, REDIS_STREAM
    unsigned encoding:4;    // RAW, INT, EMBSTR, LISTPACK, INTSET, HT, ZIPLIST (legacy), QUICKLIST
    unsigned lru:LRU_BITS;  // LRU clock (24 bits) or LFU frequency (8 bits) + decay time
    int refcount;           // Reference counting for shared objects
    void *ptr;              // Pointer to actual data structure
} robj;
```

#### Encodings by Type (Memory Optimization)
| Type | Small Encoding | Large Encoding | Transition Threshold |
|------|----------------|----------------|---------------------|
| **String** | `INT` (64-bit int), `EMBSTR` (≤44 bytes) | `RAW` (SDS) | > 44 bytes or not integer |
| **Hash** | `LISTPACK` (ziplist successor) | `HASHTABLE` (dict) | > 512 entries OR field/value > 64 bytes |
| **List** | `LISTPACK` (single pack) | `QUICKLIST` (linked list of listpacks) | > 512 entries OR entry > 64 bytes |
| **Set** | `INTSET` (integers only) | `HASHTABLE` | > 512 entries OR non-integer member |
| **Sorted Set** | `LISTPACK` | `ZSET` (skiplist + dict) | > 128 entries OR member > 64 bytes |
| **Stream** | `LISTPACK` (single macro-node) | `STREAM` (radix tree of listpacks) | Always radix tree; listpack per node |

#### Key Metadata (In-Memory)
```c
typedef struct keyMetadata {
    robj *key;              // Key string object (shared if possible)
    robj *value;            // Value object (one of the types above)
    long long expire;       // Unix ms expiry; 0 = no expiry
    uint8_t lru;            // LRU clock (8 bits, 24-bit in robj)
    // For LFU: 8-bit counter + 16-bit decay time in robj->lru
} keyMetadata;
```

### Database Selection Justification
| Requirement | Choice | Rationale |
|-------------|--------|-----------|
| **Sub-ms latency, in-memory** | **Custom in-memory engine** (not SQLite/LevelDB) | Disk-based engines add 100µs+ latency; in-memory is mandatory. |
| **Rich data structures** | **Native implementations** (skiplist, dict, listpack, radix tree) | Each structure optimized for its access pattern; no ORM overhead. |
| **Persistence** | **RDB + AOF** (dual) | RDB for fast restart; AOF for durability; both battle-tested. |
| **Replication** | **Primary-replica async + PSYNC** | Low latency; replica can serve reads; partial resync after disconnect. |
| **Sharding** | **Hash slots (16,384)** | Fixed keyspace; deterministic; enables online resharding. |
| **Why not Cassandra/DynamoDB?** | — | Higher latency (ms vs µs); no native data structures; costlier for cache workloads. |
| **Why not Memcached?** | — | No persistence, no replication, no data structures, no pub/sub, no Lua. |

### Schema Design (Logical)
| Entity | Key Pattern | Value Type | TTL | Access Pattern |
|--------|-------------|------------|-----|----------------|
| **User Session** | `session:{userId}` | String (JSON) | 24h | GET/SET (high freq) |
| **User Profile Cache** | `profile:{userId}` | Hash | 1h | HGET/HSET (partial updates) |
| **Rate Limit Counter** | `ratelimit:{key}:{window}` | String (INT) | 1m | INCR/GET (atomic) |
| **Leaderboard** | `leaderboard:{gameId}` | Sorted Set | None | ZADD/ZRANGE (range queries) |
| **Feed/Activity** | `feed:{userId}` | Stream | 7d | XADD/XREAD (consumer groups) |
| **Pub/Sub Channel** | `channel:{topic}` | N/A (Pub/Sub) | N/A | PUBLISH/SUBSCRIBE |
| **Distributed Lock** | `lock:{resource}` | String (owner token) | 30s | SET NX EX / DEL (Lua) |
| **Idempotency Key** | `idempotency:{key}` | String (result) | 24h | SET NX EX / GET |
| **Config/Feature Flag** | `config:{name}` | String / Hash | None | GET/HGET (read-heavy) |
| **Shopping Cart** | `cart:{userId}` | Hash | 30d | HSET/HGET/HDEL |

### Indexing Strategy
- **Primary index**: Hash slot = `CRC16(key) % 16384` → deterministic shard ownership.
- **Secondary indexes**: **None built-in** — application maintains external indexes (e.g., Elasticsearch for search, Redis Sets for inverted index).
- **Pattern-based lookup**: `SCAN` with `MATCH` — O(N) but non-blocking; use sparingly.

### Partitioning / Sharding
- **Hash slots**: 16,384 slots (fixed); each master owns a contiguous range.
- **Slot → Node**: Cluster config epoch + slot map; gossiped via cluster bus.
- **Client routing**: 
  - Smart clients cache slot map; send direct to owning node.
  - On `-MOVED`/`-ASK`, update map and retry.
  - `READONLY` mode allows replica reads (stale data acceptable).
- **Resharding**: `CLUSTER SETSLOT` + `MIGRATE` (atomic key move); online, no downtime.
- **Multi-key ops**: Only allowed if all keys hash to same slot (use `{hash-tag}` syntax: `user:{123}:profile` + `user:{123}:session`).

### Data Lifecycle
| Event | Action |
|-------|--------|
| `SET` with TTL | Store expiry in key metadata; add to expires dict (per DB). |
| `GET` hit | Check expiry (lazy); if expired, delete and return miss. Update LRU/LFU. |
| `EXPIRE` / `PEXPIRE` | Update expiry time; move in expires dict. |
| **Active expiry** | Cron job (10×/sec): sample 20 random keys with expiry; delete expired; if >25% expired, repeat. |
| **Eviction (maxmemory)** | On write when memory > limit: run eviction policy (LRU/LFU/random/TTL) to free space. |
| **RDB snapshot** | Fork child; child writes point-in-time dump (copy-on-write); parent continues serving. |
| **AOF write** | Append command to buffer; fsync per policy (always/everysec/no); rewrite when AOF > 2× base size. |
| **Replication** | Primary sends write commands to replicas; replicas apply and acknowledge; PSYNC for partial resync. |
| **Failover** | Sentinel/consensus detects primary down; promotes replica; clients reconnect to new primary. |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Applications"]
        App1[App Instance 1]
        App2[App Instance 2]
        AppN[App Instance N]
        CLI[Smart Client Lib<br/>Slot Cache + Pipeline]
    end

    subgraph Cluster["KV Cluster (N Shards)"]
        subgraph Shard0["Shard 0 (Slots 0-163)"]
            M0[Master 0<br/>Event Loop + Dict + Structures]
            R01[Replica 0-1]
            R02[Replica 0-2]
        end
        subgraph Shard1["Shard 1 (Slots 164-327)"]
            M1[Master 1]
            R11[Replica 1-1]
            R12[Replica 1-2]
        end
        subgraph ShardN["Shard N (Slots ...)"]
            MN[Master N]
            RN1[Replica N-1]
            RN2[Replica N-2]
        end
    end

    subgraph Persistence["Persistence Layer"]
        RDB[(RDB Snapshots<br/>Point-in-time)]
        AOF[(AOF Log<br/>Append-only)]
        REPL[Replication Stream<br/>Primary → Replica]
    end

    subgraph Mgmt["Cluster Management"]
        SENT[Sentinel / Consensus<br/>Failover + Config]
        GOSSIP[Cluster Bus<br/>Gossip Protocol]
        SLOTS[Slot Map<br/>16,384 slots]
    end

    App1 -->|RESP3/TLS| CLI
    App2 -->|RESP3/TLS| CLI
    AppN -->|RESP3/TLS| CLI
    CLI -->|CRC16(key)%16384| M0
    CLI -->|CRC16(key)%16384| M1
    CLI -->|CRC16(key)%16384| MN
    
    M0 -->|Async Replication| R01
    M0 -->|Async Replication| R02
    M1 -->|Async Replication| R11
    M1 -->|Async Replication| R12
    MN -->|Async Replication| RN1
    MN -->|Async Replication| RN2

    M0 -.->|BGSAVE| RDB
    M0 -.->|AOF Write| AOF
    M0 -.->|Replication| REPL

    M0 <-->|Gossip| GOSSIP
    M1 <-->|Gossip| GOSSIP
    MN <-->|Gossip| GOSSIP
    GOSSIP --> SLOTS
    SENT -.->|Monitor + Failover| M0
    SENT -.->|Monitor + Failover| M1
    SENT -.->|Monitor + Failover| MN
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph ClientTier["Client Tier (ECS Fargate / EC2 / Lambda)"]
        App[Application Services]
        Lib[Redis Client<br/>(go-redis, Lettuce,<br/>StackExchange.Redis)]
    end

    subgraph VPC["VPC (Private Subnets, Multi-AZ)"]
        subgraph ElastiCache["ElastiCache Redis Cluster (Cluster Mode Enabled)"]
            subgraph AZ1["AZ-1"]
                P1[Primary Shard 0<br/>r6g.xlarge]
                R11[Replica Shard 0<br/>r6g.xlarge]
                P2[Primary Shard 1<br/>r6g.xlarge]
                R21[Replica Shard 1<br/>r6g.xlarge]
            end
            subgraph AZ2["AZ-2"]
                R12[Replica Shard 0<br/>r6g.xlarge]
                R22[Replica Shard 1<br/>r6g.xlarge]
                P3[Primary Shard 2<br/>r6g.xlarge]
                R31[Replica Shard 2<br/>r6g.xlarge]
            end
            subgraph AZ3["AZ-3"]
                R32[Replica Shard 2<br/>r6g.xlarge]
                P4[Primary Shard 3<br/>r6g.xlarge]
                R41[Replica Shard 3<br/>r6g.xlarge]
            end
        end

        subgraph ClusterBus["Cluster Bus (Port 16379+10000)"]
            GOSSIP[Gossip Protocol<br/>Slot Map + Failover]
        end

        subgraph Persistence["Persistence & Backup"]
            S3RDB[(S3: RDB Snapshots<br/>Automated Daily + Manual)]
            S3AOF[(S3: AOF Archives<br/>Point-in-time Recovery)]
        end
    end

    subgraph Network["Network & Security"]
        SG[Security Group<br/>Port 6379/16379]
        TLS[TLS 1.2+ In-Transit<br/>ACM Certificates]
        IAM[IAM Authentication<br/>ElastiCache IAM Auth]
        KMS[KMS Encryption<br/>At-Rest + Snapshots]
    end

    subgraph Observability["Observability"]
        CW[CloudWatch Metrics<br/>CPU, Memory, Network,<br/>ReplicationLag, CurrConnections]
        XRAY[AWS X-Ray<br/>Distributed Tracing]
        LOGS[CloudWatch Logs<br/>Slowlog, Audit Logs]
        ALERTS[CloudWatch Alarms<br/>+ SNS → PagerDuty]
    end

    subgraph Mgmt["Management & Config"]
        PARAM[Parameter Store<br/>Cluster Config, TTL Defaults]
        SECRETS[Secrets Manager<br/>Auth Tokens, TLS Certs]
        BACKUP[AWS Backup<br/>Cross-Region Copy]
    end

    App -->|RESP3/TLS| Lib
    Lib -->|Smart Routing<br/>Slot Cache| P1
    Lib -->|READONLY| R11
    Lib -->|READONLY| R12
    Lib -.->|MOVED/ASK| P2
    Lib -.->|MOVED/ASK| P3
    Lib -.->|MOVED/ASK| P4

    P1 -->|Async Replication| R11
    P1 -->|Async Replication| R12
    P2 -->|Async Replication| R21
    P2 -->|Async Replication| R22
    P3 -->|Async Replication| R31
    P3 -->|Async Replication| R32
    P4 -->|Async Replication| R41

    P1 <-->|Gossip| GOSSIP
    P2 <-->|Gossip| GOSSIP
    P3 <-->|Gossip| GOSSIP
    P4 <-->|Gossip| GOSSIP

    P1 -.->|Automated Backup| S3RDB
    P1 -.->|AOF Archive| S3AOF

    Lib -->|Metrics| CW
    Lib -->|Traces| XRAY
    Lib -->|Logs| LOGS
    CW --> ALERTS
    Lib -->|Config| PARAM
    Lib -->|Auth| SECRETS
    Lib -->|IAM| IAM
    VPC --> SG
    VPC --> TLS
    VPC --> KMS

    classDef aws fill:#FF9900,color:#fff;
    classDef node fill:#3F48CC,color:#fff;
    classDef replica fill:#232F3E,color:#fff;
    classDef storage fill:#FF4B4B,color:#fff;
    classDef obs fill:#FF4B4B,color:#fff;
    classDef mgmt fill:#FF4B4B,color:#fff;

    class P1,P2,P3,P4 node;
    class R11,R12,R21,R22,R31,R32,R41 replica;
    class S3RDB,S3AOF storage;
    class CW,XRAY,LOGS,ALERTS obs;
    class PARAM,SECRETS,BACKUP mgmt;
```

### Component Responsibilities
| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **Event Loop (Master)** | Single-threaded command execution; non-blocking I/O; atomic operations | `ae` event loop (epoll/kqueue/IOCP); I/O threads for network read/write |
| **Dict (Key Space)** | Hash table mapping key → RedisObject; per-DB (0-15) | `dict` (hash table with rehashing); `expires` dict for TTL |
| **Data Structures** | Strings (SDS), Hashes (dict/listpack), Lists (quicklist), Sets (dict/intset), Sorted Sets (skiplist+dict), Streams (radix tree) | Custom C implementations; encoding transitions |
| **Replication** | Async primary→replica; PSYNC (partial resync); replica reads (READONLY) | `replication.c`; replication backlog (circular buffer) |
| **Persistence (RDB)** | Fork + copy-on-write snapshot; LZF compression; checksum | `rdb.c`; `BGSAVE`/`SAVE`; `rdbSaveRio` |
| **Persistence (AOF)** | Append every write; fsync policies; rewrite (BGREWRITEAOF) | `aof.c`; `aofWrite`; `aofRewrite` |
| **Cluster Bus** | Gossip protocol (port + 10000); slot map, config epoch, failover detection | `cluster.c`; `clusterSendGossip` |
| **Lua Engine** | Embedded Lua 5.1; sandboxed; script cache (SHA1); atomic execution | `scripting.c`; `luaCreateState`; `luaLoadScript` |
| **Pub/Sub** | Channel + pattern subscriptions; global + shard-local | `pubsub.c`; `pubsubSubscribeChannel` |
| **Client Library** | Slot caching, pipelining, connection pooling, READONLY, automatic failover | `go-redis`, `lettuce`, `StackExchange.Redis`, `redis-py-cluster` |

### Communication Patterns
| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Client → Master | **Synchronous request-response** | RESP3 over TCP/TLS |
| Client → Replica | **Synchronous (READONLY)** | RESP3 over TCP/TLS |
| Master → Replica | **Async replication stream** | RESP3 (replication protocol) |
| Node ↔ Node (Cluster Bus) | **Async gossip** | Binary gossip protocol (port + 10000) |
| Master → Disk (RDB) | **Async fork + write** | Custom RDB format (binary) |
| Master → Disk (AOF) | **Async append + periodic fsync** | Text-based command log |
| Client → Client (Pub/Sub) | **Async fan-out** | RESP3 push messages |

### Request / Data Flow

#### Read Path (Cache Hit — Local Master)
```
1. Client computes slot = CRC16(key) % 16384
2. Client checks local slot cache → target node IP
3. Client sends: GET key (pipelined with other commands)
4. Master I/O thread reads request; parses RESP3
5. Event loop picks up command; executes GET:
   a. dictFind(key) → robj*
   b. Check expire (lazy): if expired → delete, return nil
   c. Update LRU/LFU metadata
   d. Encode response (bulk string)
6. I/O thread writes response to socket
7. Client receives; parses; returns to application
Latency: ~200-500 µs p99 (local AZ)
```

#### Write Path (SET with Replication)
```
1. Client sends: SET key value EX 3600
2. Master parses; event loop executes SET:
   a. dictFind(key) → existing? (overwrite or new)
   b. Create/reuse robj for value (encoding: INT/EMBSTR/RAW)
   c. dictAdd/Replace key → robj*
   d. Set expire in expires dict (ms precision)
   e. Update LRU/LFU
   f. Propagate to AOF buffer (if enabled)
   g. Propagate to replication buffer (for replicas)
   h. Return +OK
3. I/O thread writes +OK to client
4. Async: AOF thread fsync (per policy)
5. Async: Replication thread sends to replicas
6. Replicas receive; execute; send ACK (for WAIT)
Latency: ~500 µs - 2 ms p99 (local AZ, everysec fsync)
```

#### Failover Path (Sentinel / Consensus)
```
1. Sentinel monitors masters (ping every 1s)
2. Quorum of Sentinels agree master is down (subjective + objective)
3. Sentinel selects best replica (replication offset, priority)
4. Sentinel sends SLAVEOF NO ONE to promoted replica
5. Promoted replica becomes master; updates config epoch
6. Sentinel publishes +switch-master event
7. Clients receive event (pub/sub) or detect on next command (-MOVED)
8. Clients update slot map; redirect traffic to new master
9. Old master (if recovers) becomes replica of new master
RTO: 10-30 seconds typical
```

#### Resharding Path (Online)
```
1. Admin: CLUSTER ADDSLOTS <slots> on target master
2. Admin: CLUSTER SETSLOT <slot> IMPORTING <target> on target
3. Admin: CLUSTER SETSLOT <slot> MIGRATING <source> on source
4. Client requests key in migrating slot:
   a. Source returns -ASK <target-ip> <port> <slot>
   b. Client sends ASKING + command to target
   c. Target executes if key exists; else returns -TRYAGAIN
5. Background: MIGRATE key from source to target (atomic, with timeout)
6. Once all keys migrated: CLUSTER SETSLOT <slot> NODE <target> on all nodes
7. Gossip propagates new slot map
No downtime; keys moved one at a time
```

### Technology Choices
| Area | Choice | Justification |
|------|--------|---------------|
| **Language** | C (core), Lua (scripting) | C for zero-overhead memory management, single-threaded speed; Lua for atomic scripts. |
| **Event Loop** | `ae` (epoll/kqueue/IOCP) | Cross-platform; battle-tested; minimal overhead. |
| **Memory Allocator** | `jemalloc` (default) / `glibc` / `mimalloc` | Low fragmentation; scalable; configurable. |
| **Hash Table** | Custom `dict` (incremental rehash) | O(1) avg; safe rehash during operation; expires dict separate. |
| **Sorted Set** | Skiplist + dict | O(log N) range/rank; O(1) score lookup; simpler than B-tree. |
| **List** | Quicklist (linked list of listpacks) | Memory efficient for small/large; O(1) push/pop both ends. |
| **Stream** | Radix tree of listpacks | O(log N) seek; consumer groups; efficient range queries. |
| **Protocol** | RESP3 | Typed; client caching; push; backward compatible. |
| **Cluster** | Hash slots (16,384) + gossip | Deterministic; online resharding; no central coordinator. |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: GET/SET Command Execution
```mermaid
sequenceDiagram
    participant C as Client
    participant IO as I/O Thread
    participant EL as Event Loop<br/>(Main Thread)
    participant D as Dict + Structures
    participant AOF as AOF Buffer
    participant REP as Replication Buffer

    C->>IO: GET key
    IO->>EL: Queue command
    EL->>D: dictFind(key)
    alt Hit
        D-->>EL: robj*
        EL->>EL: checkExpire() → valid
        EL->>EL: updateLRU()
        EL->>IO: Encode bulk string
    else Miss
        D-->>EL: NULL
        EL->>IO: Encode nil
    end
    IO->>C: Response

    C->>IO: SET key val EX 60
    IO->>EL: Queue command
    EL->>D: dictAdd/Replace(key, val)
    EL->>EL: setExpire(key, now+60s)
    EL->>AOF: Append "SET key val EX 60"
    EL->>REP: Append "SET key val EX 60"
    EL->>IO: Encode +OK
    IO->>C: +OK
    
    Note over AOF: Background thread fsyncs per policy
    Note over REP: Background thread sends to replicas
```

### Concurrency Handling

#### Single-Threaded Command Execution (Core Design)
- **One command at a time** — start to finish; no locks needed for data structures.
- **Atomicity by construction** — `INCR`, `MULTI/EXEC`, Lua scripts all run without interleaving.
- **I/O Threads (Redis 6+)** — Separate threads for socket read/write parsing; command execution remains single-threaded.
- **Why not multi-threaded?** 
  - Lock contention on shared structures (dict, skiplist) would negate gains.
  - Complexity of lock-free data structures not worth it for typical workloads.
  - Horizontal scaling via sharding (Cluster) is the intended scaling path.

#### Lua Scripting (Atomic Multi-Operation)
```lua
-- Atomic rate limiter with sliding window
local key = KEYS[1]
local limit = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local now = tonumber(ARGV[3])

redis.call('ZREMRANGEBYSCORE', key, 0, now - window)
local count = redis.call('ZCARD', key)

if count >= limit then
    return 0
end

redis.call('ZADD', key, now, now .. '-' .. math.random())
redis.call('EXPIRE', key, math.ceil(window / 1000))
return 1
```
- **Guarantees**: Script executes atomically (no other command interleaves); `EVALSHA` ensures script hasn't changed.
- **Limitations**: No access to keys outside script's declared `KEYS`; long scripts block event loop (max 5s default).

#### Cluster: Multi-Key Operations
- **Allowed**: Only if all keys hash to same slot (`{hash-tag}` syntax).
- **MGET/MSET**: Client must route to correct shard; cluster client handles this.
- **Lua/EVAL**: All keys must be in `KEYS` array and hash to same slot; else `-CROSSSLOT` error.

### Consistency Model
| Operation | Consistency | Staleness Window | Notes |
|-----------|-------------|------------------|-------|
| **Write to Primary** | **Linearizable** (strong) | 0 | Single-threaded; acknowledged after execution. |
| **Read from Primary** | **Linearizable** | 0 | Always sees latest write. |
| **Read from Replica (READONLY)** | **Eventual** | < 100ms typical | Replication lag; `WAIT` can block for ack. |
| **Replica Promotion** | **Eventual** | Last replication offset | Async replication = potential loss of last writes. |
| **AOF everysec** | **Eventual (durability)** | < 1 second | `fsync` every second; crash loses last second. |
| **AOF always** | **Strong (durability)** | 0 | `fsync` on every write; ~2-3x write latency. |
| **MULTI/EXEC** | **Atomic (not isolated)** | N/A | Commands queued; executed sequentially; no rollback on error (DISCARD only). |
| **Lua Script** | **Atomic + Isolated** | N/A | Runs to completion; no other command interleaves. |

**Rationale for Defaults**: 
- Cache workloads tolerate eventual consistency (TTL bounds staleness).
- Primary writes are linearizable — critical for counters, locks, inventory.
- `WAIT` command provides tunable durability for critical writes.

### Caching Strategy (For the KV Store Itself)
| Layer | Strategy | Configuration |
|-------|----------|---------------|
| **Client-Side (L1)** | **Embedded cache** (optional) | Small LRU (10k entries) for hottest keys; invalidated via Pub/Sub or TTL. |
| **Replica Reads (L2)** | **READONLY mode** | Stale reads acceptable for feeds, profiles; reduces primary load. |
| **Primary (L3)** | **In-memory** | All data; eviction via `maxmemory-policy`. |
| **Persistence (L4)** | **RDB + AOF** | Recovery; not a cache tier. |

**Hot Key Mitigation**:
1. **Key Splitting**: `hotkey` → `hotkey#1`, `hotkey#2`, `hotkey#3` across slots; client reads randomly, writes to all.
2. **Replica Fan-out**: Multiple replicas per shard; `READONLY` distributes read load.
3. **Client L1 Cache**: In-process LRU for top keys; TTL 1-5s; invalidated via `PUBSUB` on write.
4. **Proxy Layer**: `twemproxy` / `redis-cluster-proxy` for connection pooling + hot key routing.

### Asynchronous Processing

#### Replication Pipeline
```
Primary Event Loop
    │
    ├─→ Replication Buffer (circular, configurable size, default 1MB)
    │       │
    │       └─→ Replication Thread per Replica
    │               │
    │               ├─→ Send commands (RESP3)
    │               ├─→ Receive ACK (offset)
    │               └─→ Update replica offset
    │
    └─→ AOF Buffer
            │
            └─→ AOF Thread (fsync per policy)
```

#### Pub/Sub Fan-out
```
PUBLISH channel msg
    │
    ├─→ Local subscribers (same shard) → immediate delivery
    │
    └─→ Cluster Bus → broadcast to all nodes
            │
            └─→ Each node delivers to local subscribers
```
- **Scalability**: O(N) fan-out where N = nodes; for high fan-out, use **Redis Streams** with consumer groups instead.

#### AOF Rewrite (BGREWRITEAOF)
```
1. Master forks child process (copy-on-write)
2. Child iterates entire dataset; writes minimal commands to rebuild
3. Child writes to temp file; fsync; rename atomically
4. Master appends new writes during rewrite to rewrite buffer
5. On completion: master swaps AOF file; applies rewrite buffer
```
- **Trigger**: Auto when AOF size > 2× base size (after last rewrite) + 64MB.
- **Impact**: Fork cost (copy-on-write page faults); memory pressure during rewrite.

### Failure Scenarios

| Failure | Detection | Mitigation |
|---------|-----------|------------|
| **Primary Crash** | Sentinel/consensus (ping timeout × quorum) | Promote replica; clients reroute via `-MOVED` or Sentinel pub/sub. |
| **Replica Crash** | Primary detects (no ACK, connection drop) | Replica reconnects; PSYNC partial resync from offset; full sync if gap > backlog. |
| **Network Partition** | Sentinel quorum lost; gossip failure | Minority partition: masters step down (if `cluster-require-full-coverage=yes`). Majority continues. |
| **OOM (maxmemory reached)** | `INFO memory` > limit; eviction rate spikes | Eviction policy runs; if `noeviction` → `-OOM` errors; alert; scale up or increase limit. |
| **Slow Command (KEYS, huge SMEMBERS)** | `SLOWLOG` > threshold; event loop blocked | Block command; use `SCAN`/`SSCAN`; configure `slowlog-log-slower-than`. |
| **AOF Corruption** | Checksum mismatch on load | `redis-check-aof --fix`; restore from RDB + replay valid AOF suffix. |
| **RDB Corruption** | Checksum mismatch; `redis-check-rdb` | Restore from replica or earlier RDB; replay AOF. |
| **Split Brain (dual primary)** | Sentinel detects two masters for same slots | Config epoch comparison; higher epoch wins; demote lower. |
| **Disk Full (AOF/RDB)** | `ENOSPC` on write | Alert; stop writes (`maxmemory` pressure); emergency cleanup; add disk. |

### Bottleneck Analysis
| Bottleneck | Symptom | Solution |
|------------|---------|----------|
| **Single-threaded CPU** | One core 100%; latency spikes | Add shards (Cluster); use I/O threads; avoid slow commands (`KEYS`, `FLUSHALL`). |
| **Hot Key** | One shard 10× CPU; replication lag on that shard | Key splitting; client L1 cache; more replicas; move to dedicated shard. |
| **Network Bandwidth** | `NetworkBytesOut` > 10 Gbps | Enable compression (client-side); reduce value size; read from replicas. |
| **Replication Lag** | `replica_offset` far behind master | Reduce write batch size; increase replica count; check network; `repl-diskless-sync`. |
| **AOF Rewrite Stall** | Fork time > 100ms; latency spike | Use `jemalloc`; reduce dataset size; schedule rewrite off-peak; `aof-use-rdb-preamble`. |
| **Large Key Deletion** | `DEL` blocks event loop for ms | `UNLINK` (async delete); `FLUSHDB ASYNC`; lazy free (`lazyfree-lazy-eviction`). |
| **Lua Script Timeout** | `BUSY` errors; blocked event loop | Kill script (`SCRIPT KILL`); optimize script; increase `lua-time-limit`. |
| **Cluster Bus Overload** | Gossip traffic high; failover delays | Reduce `cluster-node-timeout`; limit cluster size (< 1000 nodes recommended). |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
| Dimension | Mechanism | Limits |
|-----------|-----------|--------|
| **Shards (Data)** | Add masters; `CLUSTER ADDSLOTS` + `RESHARD` | 16,384 slots; practical max ~1000 masters. |
| **Replicas (Read)** | Add replicas per master (`REPLICAOF`) | 5 replicas per master (ElastiCache); more increases failover time. |
| **Throughput** | Linear with shards (single-key ops) | 100k ops/sec/shard → 1M ops/sec (10 shards) → 10M (100 shards). |
| **Memory** | Larger node types (r6g.large → r6g.4xlarge) | 128 GB/node max; tier to disk (Redis on Flash) for larger. |
| **Connections** | Connection pooling; proxy (twemproxy) | 10k-50k connections/node; proxy reduces to ~100. |
| **Auto-scaling** | ElastiCache: online resharding; K8s Operator: custom controller | Resharding moves slots online; no downtime. |

### Load Balancing
- **Client-Side**: Smart client caches slot map; sends directly to owning master.
- **READONLY Replicas**: Client randomly selects replica for reads; reduces primary load.
- **Proxy (Optional)**: `twemproxy`, `redis-cluster-proxy`, `Envoy` — for non-smart clients; adds 1 hop (~200µs).
- **DNS**: Not used for data routing (slot map is source of truth); only for bootstrap.

### Fault Tolerance
| Component | Redundancy | Failover Time | Data Loss |
|-----------|------------|---------------|-----------|
| **Master** | 1-5 replicas per shard | 10-30s (Sentinel) | Async: last ~100ms; Sync (WAIT): 0 |
| **Replica** | Promoted to master | Automatic | None (has replicated data) |
| **Cluster Metadata** | Gossip across all nodes | N/A (distributed) | Config epoch ensures consistency |
| **Persistence (RDB)** | Daily snapshots + on-demand | Restore: minutes-hours | Since last snapshot |
| **Persistence (AOF)** | Everysec fsync (default) | Replay: seconds-minutes | < 1 second |
| **Cross-AZ** | Replicas in different AZs | < 30s (DNS + client reroute) | < 100ms typical lag |

### Availability & Disaster Recovery
| Metric | Target | Mechanism |
|--------|--------|-----------|
| **RTO (Single AZ)** | < 30 seconds | Sentinel failover; replica promotion. |
| **RTO (Multi-AZ)** | < 60 seconds | Cross-AZ replica promotion; client reroute. |
| **RPO (Async Replication)** | < 1 second | AOF everysec + replica lag typically < 100ms. |
| **RPO (AOF Always)** | 0 (on primary) | `fsync` every write; replica still async. |
| **Backup Frequency** | Daily (RDB) + Continuous (AOF) | ElastiCache automated backup; manual `BGSAVE`. |
| **Point-in-Time Recovery** | Any second (last 5 days) | AOF archives in S3; replay to timestamp. |
| **Cross-Region DR** | RPO < 5 min, RTO < 1 hr | Global Datastore (active-active) or manual cross-region replica. |

### Performance Optimization
| Technique | Impact | Implementation |
|-----------|--------|----------------|
| **Pipelining** | 10-100× throughput | Client batches commands; single RTT for many ops. |
| **Connection Pooling** | Avoid TLS handshake; reuse | 10× shard count connections; `go-redis` default pool. |
| **Value Compression** | 50-70% size reduction | Client-side Snappy/Zstd for JSON; transparent to server. |
| **Client-Side Caching (L1)** | Eliminate RTT for hot keys | `CLIENT CACHING YES` (RESP3); invalidation via Pub/Sub. |
| **Read Replicas** | Offload primary reads | `READONLY`; scale replicas independently. |
| **Lazy Free** | Non-blocking `DEL` | `UNLINK`, `FLUSHDB ASYNC`, `lazyfree-lazy-eviction yes`. |
| **I/O Threads** | Offload network parsing | `io-threads 4` (Redis 6+); `io-threads-do-reads yes`. |
| **Jemalloc** | Lower fragmentation | Default allocator; `MALLOC_CONF` tuning. |
| **RDB Preamble in AOF** | Faster restart | `aof-use-rdb-preamble yes`; hybrid RDB+AOF. |

---

## 9. Security & Data Protection

### Authentication
| Method | Description | Use Case |
|--------|-------------|----------|
| **Redis AUTH (Legacy)** | Single password via `requirepass` | Simple setups; no user granularity. |
| **ACL Users (Redis 6+)** | `ACL SETUSER alice on >pass ~pattern +@cmd` | Production; per-user permissions; key patterns. |
| **IAM Authentication (ElastiCache)** | `elasticache:GetAuthToken` → short-lived token | AWS-native; no password rotation; IAM policies. |
| **Mutual TLS** | Client + server certificates | Highest security; cert rotation via ACM/cert-manager. |

### Authorization (ACL)
```redis
# Read-only user for cache consumers
ACL SETUSER cache-reader on >secret ~cached:* +@read -@dangerous

# Read-write for application writers
ACL SETUSER app-writer on >secret ~session:* ~profile:* +@read +@write -@admin -@dangerous

# Admin user (restricted)
ACL SETUSER admin on >secret ~* +@all
```
- **Categories**: `@keyspace`, `@read`, `@write`, `@set`, `@sortedset`, `@list`, `@hash`, `@stream`, `@pubsub`, `@admin`, `@dangerous`, `@connection`, `@transaction`, `@scripting`.
- **Key Patterns**: `~prefix:*` (allow), `~*` (all), `~` (no keys).

### Data Encryption
| State | Mechanism | Details |
|-------|-----------|---------|
| **In-Transit** | TLS 1.2+ | ElastiCache in-transit encryption; `redis-cli --tls`; client libraries auto-TLS. |
| **At-Rest** | AWS KMS (ElastiCache) / LUKS (self-managed) | Encrypted snapshots; encrypted replication traffic; key rotation annually. |
| **In-Memory** | Not encrypted (performance) | If required: encrypt values client-side (envelope encryption with KMS). |

### PII / Sensitive Data
- **Data Minimization**: Store tokens/references, not raw PII (e.g., `user:123` → `{emailHash: "sha256...", name: "John"}`).
- **TTL Enforcement**: Short TTL (5-15 min) for PII caches; auto-expiry limits exposure.
- **Field-Level Encryption**: Encrypt sensitive hash fields client-side before `HSET`.
- **Audit Logging**: `SLOWLOG` + `MONITOR` + custom audit module; log `SET`/`DEL` for PII keys to CloudWatch/OpenSearch.

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **Connection Exhaustion** | `maxclients` limit (default 10k); connection pooling; proxy. |
| **Large Key/Value DoS** | `proto-max-bulk-len` (default 512MB); reject oversized; `client-output-buffer-limit`. |
| **Slow Command DoS** | `slowlog-log-slower-than`; `lua-time-limit` (5000ms); disable `KEYS`/`FLUSHALL` via ACL. |
| **Memory Exhaustion** | `maxmemory` + eviction policy; `maxmemory-policy allkeys-lru`. |
| **Unauthorized Access** | ACL + TLS + SG + IAM; network isolation (private subnets only). |

### Audit Logging
```json
{
  "timestamp": "2024-01-15T10:30:00.123Z",
  "event": "COMMAND",
  "user": "app-writer",
  "command": "SET",
  "key": "session:abc123",
  "key_pattern": "session:*",
  "args_count": 3,
  "db": 0,
  "client_addr": "10.0.1.42:54321",
  "latency_us": 245,
  "result": "OK"
}
```
- Shipped to CloudWatch Logs → OpenSearch/S3 for compliance (SOC2, PCI-DSS).
- `CONFIG SET slowlog-log-slower-than 1000` (log commands > 1ms).

---

## 10. Observability & Operations

### Metrics (CloudWatch / Prometheus)
| Metric | Type | Description | Alert Threshold |
|--------|------|-------------|-----------------|
| `curr_connections` | Gauge | Active client connections | > 80% `maxclients` |
| `cache_hits` / `cache_misses` | Counter | Hit/Miss counts | Hit ratio < 0.95 (warn), < 0.90 (crit) |
| `keyspace_hits` / `keyspace_misses` | Counter | Per-DB hit/miss | — |
| `used_memory` / `maxmemory` | Gauge | Memory usage | > 85% (warn), > 95% (crit) |
| `used_memory_rss` | Gauge | RSS memory (includes fragmentation) | `rss / used_memory` > 1.5 (fragmentation) |
| `total_commands_processed` | Counter | Throughput | Sudden drop = stall |
| `instantaneous_ops_per_sec` | Gauge | Current QPS | > 80% capacity |
| `replication_lag` | Gauge | Replica offset behind master (bytes) | > 100 MB (warn), > 1 GB (crit) |
| `replica_connected` | Gauge | Number of connected replicas | < configured count |
| `aof_rewrite_in_progress` | Gauge | AOF rewrite running | > 30 min (stall) |
| `rdb_bgsave_in_progress` | Gauge | RDB save running | > 30 min |
| `connected_slaves` | Gauge | Replica count | < expected |
| `master_link_status` | Gauge | Replication link up/down | `down` = critical |
| `cpu_user` / `cpu_sys` | Gauge | CPU usage | > 80% sustained |
| `network_bytes_in` / `out` | Counter | Bandwidth | > 80% NIC capacity |
| `blocked_clients` | Gauge | Clients blocked (BLPOP, WAIT) | > 100 (warn) |
| `slowlog_length` | Gauge | Slowlog entries | > 1000 (investigate) |

### Logging
- **Structured JSON** (Redis 7+ `log-format json`).
- **Levels**: `DEBUG` (verbose), `NOTICE` (default), `WARNING`, `VERBOSE`.
- **Key Logs**:
  - Startup/config: `* Ready to accept connections`
  - Replication: `* Replica replica_ip:port connected`, `* Full resync requested`
  - Failover: `+switch-master mymaster 127.0.0.1 6379 127.0.0.1 6380`
  - Persistence: `* Background saving started/terminated`, `* AOF rewrite started/complete`
  - Memory: `* Memory usage exceeded maxmemory`, `* Evicted N keys`
  - Slowlog: Auto-logged commands > threshold (default 10ms).

### Distributed Tracing (AWS X-Ray / OpenTelemetry)
```go
// Client-side tracing (go-redis + X-Ray)
ctx, seg := xray.BeginSubsegment(ctx, "Redis.GET")
seg.AddAnnotation("redis.key", key)
seg.AddAnnotation("redis.slot", slot)
val, err := client.Get(ctx, key).Result()
if err == redis.Nil {
    seg.AddMetadata("cache", "miss")
} else {
    seg.AddMetadata("cache", "hit")
}
seg.Close()
```
- **Annotations**: `redis.command`, `redis.key`, `redis.slot`, `redis.shard`, `cache.hit=true/false`.
- **Metadata**: `latency_ms`, `value_size_bytes`, `pipeline_length`.
- **Propagation**: Trace context via `CLIENT TRACKING` (RESP3) for server-side correlation.

### Alerting
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `RedisHighMemory` | `used_memory > 0.9 * maxmemory` | Critical | Scale node type; increase `maxmemory`; check fragmentation; enable lazyfree. |
| `RedisReplicationLag` | `replication_lag > 1 GB` | Critical | Check replica CPU/network; pause writes; `repl-diskless-sync`; add replicas. |
| `RedisReplicaDown` | `connected_slaves < expected` | Critical | Check replica health; restart; verify SG/NACL; check `master_link_status`. |
| `RedisFailover` | `master_link_status` flip + `+switch-master` event | Warning | Verify new master healthy; check client reroute; monitor hit ratio. |
| `RedisHighCPU` | `cpu_user > 80%` for 5m | Warning | Check slowlog; hot keys; add shards; enable I/O threads. |
| `RedisLowHitRatio` | `hit_ratio < 0.90` for 5m | Warning | Check TTL; eviction rate; working set size; cold start? |
| `RedisAOFRewriteStuck` | `aof_rewrite_in_progress=1` > 30 min | Warning | Check disk I/O; `BGREWRITEAOF` manually; reduce dataset. |
| `RedisOOMErrors` | `rejected_connections` or `OOM` errors > 0 | Critical | Immediate scale-up; check `maxmemory`; emergency eviction. |

### Operational Recovery
| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **Primary Down** | `master_link_status=down`; Sentinel alerts | Verify failover completed; check new master `INFO replication`; monitor client errors. |
| **Replica Lag Spikes** | `replication_lag` growing; `master_link_status=up` | Check replica CPU/disk/network; `CLIENT PAUSE` writes briefly; consider `repl-diskless-sync`. |
| **Memory Pressure** | `used_memory` near `maxmemory`; evictions rising | Increase `maxmemory`; scale node; enable `lazyfree`; check for memory leak (large keys accumulating). |
| **Slow Commands** | `slowlog` shows `KEYS`, `SMEMBERS`, large `LRANGE` | Rewrite to `SCAN`/`SSCAN`; add indexes; move large structures to separate keys. |
| **AOF Corruption** | Startup fails; `redis-check-aof` reports errors | `redis-check-aof --fix`; if unrecoverable, restore from RDB + replica. |
| **Split Brain** | Two masters for same slots | Higher `configEpoch` wins; demote lower; clients reroute via gossip. |
| **Cold Start (Empty Cluster)** | All caches empty after maintenance | `BGSAVE` from warm cluster → restore; or staged warmup via `MIGRATE` / client warmup. |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions
| Decision | Choice | Rationale | Alternatives Considered |
|----------|--------|-----------|-------------------------|
| **Single-Threaded Event Loop** | Yes (with I/O threads) | Atomicity by default; no locks; simple reasoning; horizontal scale via sharding. | Multi-threaded (Memcached); per-core sharding (Dragonfly/Valkey). |
| **Hash Slots (16,384)** | Fixed keyspace partitioning | Deterministic; online resharding; no consistent hashing ring overhead. | Consistent hashing (ketama); range partitioning. |
| **Async Replication** | Default (WAIT for sync) | Low latency; high throughput; replica reads scale reads. | Synchronous (strong durability, high latency); semi-sync (MySQL-style). |
| **RDB + AOF Dual Persistence** | Both enabled | RDB: fast restart; AOF: durability; RDB preamble speeds AOF rewrite. | RDB only (data loss); AOF only (slow restart). |
| **Lua for Atomicity** | Embedded Lua 5.1 | Atomic multi-op; server-side logic; no network RTT. | Redis Functions (7.2+); client-side transactions (not atomic). |
| **Eviction: LRU Default** | Approximate LRU (random sampling) | O(1); good hit ratio for most workloads; configurable. | True LRU (too much memory); LFU (better for stable hot sets); Random. |
| **Cluster: No Proxy Required** | Smart clients | No extra hop; direct routing; client handles `-MOVED`/`-ASK`. | Proxy (twemproxy, Envoy) for non-smart clients. |
| **Pub/Sub vs Streams** | Both | Pub/Sub: fire-and-forget, low latency; Streams: consumer groups, persistence, replay. | Kafka (external); NATS (external). |
| **ACL over Simple AUTH** | ACL users (Redis 6+) | Granular permissions; key patterns; command categories; audit. | Single password; no auth (dev only). |

### Alternatives Considered & Rejected
| Alternative | Why Rejected |
|-------------|--------------|
| **Memcached** | No persistence, no replication, no data structures, no pub/sub, no Lua, no cluster management. |
| **Dragonfly / Valkey (Multi-threaded)** | Newer; Redis compatibility risk; single-threaded Redis is proven at massive scale. |
| **Cassandra / DynamoDB** | Higher latency (ms vs µs); no native data structures; costlier for cache workloads. |
| **Hazelcast / Ignite** | JVM-based; higher memory overhead; more complex ops; Redis protocol is lingua franca. |
| **etcd / Consul (for KV)** | Designed for metadata/config (small values, strong consistency); not for high-throughput caching. |
| **Custom Consistent Hashing** | Hash slots simpler; deterministic; no virtual nodes needed; built-in resharding. |
| **Synchronous Replication** | Latency impact unacceptable for cache; async + WAIT covers critical writes. |
| **Single-Node with Vertical Scaling** | RAM limit (128 GB); single point of failure; no horizontal read scaling. |

### Bottlenecks & Limitations
| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Single-Threaded per Shard** | CPU ceiling ~100k ops/sec | Add shards; use I/O threads; avoid slow commands; pipeline. |
| **No Cross-Shard Transactions** | Cannot atomically update keys in different slots | Design keys with hash tags; use Lua only for same-slot; Saga pattern for business logic. |
| **Async Replication Data Loss** | Last ~100ms lost on failover | `WAIT` for critical writes; accept for cache; use RDB/AOF for recovery. |
| **Memory-Bound** | Dataset must fit in RAM | Tier to disk (Redis on Flash / Valkey); reduce value size; compress; evict. |
| **Large Key Deletion Blocks** | `DEL` on huge key blocks event loop | `UNLINK` (async); `lazyfree-lazy-eviction`; split large keys. |
| **Pub/Sub Fan-out O(N)** | Broadcast to all nodes | Use Streams with consumer groups for high-fan-out; shard channels. |
| **Cluster Size Limit** | ~1000 nodes practical | Gossip overhead; slot map size; use multiple clusters for larger scale. |
| **No Secondary Indexes** | Cannot query by value | Maintain external index (Elasticsearch); use Sets/Sorted Sets as inverted index. |

### Future Improvements
| Improvement | Description | Effort |
|-------------|-------------|--------|
| **Redis Functions (7.2+)** | Replace Lua with typed, versioned, clustered functions | Medium (migration) |
| **Redis on Flash (Tiered Storage)** | Hot keys in RAM, cold on NVMe; 10× capacity per $ | High (Valkey/Redis Enterprise) |
| **Vector Similarity Search** | Native `HNSW` index for embeddings (Redis Stack) | Medium (module) |
| **Active-Active Geo-Replication** | CRDT-based multi-master (Redis Enterprise) | High (Enterprise) |
| **ACL v2 / Fine-Grained** | Per-command, per-subcommand, per-argument ACLs | Medium |
| **Observability: Native OpenTelemetry** | Built-in metrics/traces without sidecar | Medium |
| **QUIC / HTTP/3 Transport** | Lower latency, better multiplexing | High (protocol change) |
| **WASM Script Engine** | Polyglot scripts (Rust, Go, JS) sandboxed | High |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Single-Threaded Event Loop + Hash Slot Sharding** — Atomicity by construction; linear horizontal scaling via 16,384 fixed slots; no locks, no consensus for data plane.
2. **Dual Persistence (RDB + AOF)** — RDB for fast point-in-time recovery; AOF for durability; RDB preamble in AOF combines best of both.
3. **Async Primary-Replica Replication with READONLY** — Sub-ms write latency; horizontal read scaling via replicas; `WAIT` for tunable durability.
4. **Lua Scripting for Atomic Multi-Operations** — Server-side atomicity for rate limiting, check-and-set, aggregations; no client-side locking needed.
5. **Rich Native Data Structures (Strings, Hashes, Lists, Sets, Sorted Sets, Streams)** — Each optimized for its access pattern; encoding transitions keep memory efficient.

### Biggest Technical Challenges
1. **Hot Key Skew** — Zipfian distribution concentrates traffic; solved by key splitting (suffixes), client L1 caching, replica fan-out, and dedicated shards.
2. **Single-Threaded CPU Ceiling** — One core per shard; scaling requires adding shards (operational complexity) or moving to multi-threaded forks (compatibility risk).
3. **Memory Pressure & Eviction Latency** — Large key deletion blocks event loop; mitigated by `UNLINK`, lazy free, incremental eviction, and jemalloc.
4. **Failover Correctness** — Split-brain prevention via config epoch + Sentinel quorum; ensuring clients reroute fast enough (slot cache + pub/sub).
5. **Cold Start / Cluster Warmup** — Empty cache after deploy/maintenance sends all reads to DB; solved by cross-cluster replication warmup, staged rollout, `WARMUP` command.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Latency** | Async replication (eventual) | Strong durability on failover (mitigated by `WAIT`) |
| **Simplicity vs Features** | Single-threaded + sharding | No cross-shard transactions; no secondary indexes |
| **Durability vs Throughput** | AOF everysec (default) | Up to 1 second data loss on crash |
| **Generality vs Optimization** | Rich data structures | More complex codebase vs pure cache (Memcached) |
| **Client Intelligence** | Smart clients (slot cache) | Client library complexity; proxy option for legacy |

### Potential Follow-up Questions
1. **"How would you handle a cache stampede on a hot key expiry across 100 app instances?"** → Key splitting (suffixes), client L1 cache with short TTL, jittered TTL, Redis Streams for serialized recompute, or Redis lease pattern (`SET NX`).
2. **"What if the working set grows beyond RAM?"** → Enable Redis on Flash (tiered storage); switch to LFU eviction; compress values; add shards; reduce TTL.
3. **"How do you invalidate cache on DB update without distributed transactions?"** → Delete-on-write (idempotent); publish invalidation via Pub/Sub or Stream; TTL bounds staleness; application-level cache-aside.
4. **"Why not use a single global hash table with fine-grained locking?"** — Lock contention at scale; single-threaded avoids all locking overhead; sharding is the horizontal scaling primitive.
5. **"How would you implement a distributed lock correctly?"** → `SET lock:resource owner NX EX 30` + Lua script for safe release (check owner + DEL); use Redlock algorithm for multi-master safety (controversial); prefer single primary.
6. **"What happens during a network partition?"** → Minority partition masters step down (if `cluster-require-full-coverage=yes`); majority continues; clients reroute via `-MOVED`; data on minority may be stale.
7. **"How do you measure cache effectiveness in production?"** → Hit ratio (target >99%), miss rate → DB QPS, eviction rate, p99 latency, memory utilization, replication lag. Alert on hit ratio <95%.
8. **"Can this KV store be used as a message queue?"** → Yes, via Lists (`LPUSH`/`RPOP`), Streams (`XADD`/`XREADGROUP`), or Pub/Sub; Streams preferred for consumer groups, persistence, replay.

---

*Document Version: 1.0*  
*Generated following Generic_format.md template*  
*Sources: grokking-system-design (redis-internals, memcached-at-facebook, redis-vs-memcached, caching-strategies), system-design-explainer (NOTES.md), awesome-system-design (distributed cache solutions), system-design-primer (cache, Redis)*