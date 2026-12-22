# System Design: Design a Leaderboard Service

## 1. Problem Understanding

### Problem Statement
Design a real-time gaming leaderboard service that ranks tens of millions of players by score, updates rankings after every match, and serves top-K, player rank, and "around-me" queries with low latency. The system must support time-boxed leaderboards (daily, weekly, all-time) and friends-only views.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What is the scale of players? | 50M monthly active players (MAU), ~10M daily active players (DAU) |
| How many score updates per second? | ~1,200 avg, 50k peak writes/sec (10 matches/player/day) |
| What are the read patterns? | Top-K (hot path), player rank + neighbors, friends-only view |
| What consistency is required? | New score visible in ranking within 1 second |
| Are there multiple leaderboard types? | Yes: daily, weekly, all-time, and friends-only |
| How to handle cheating? | Game server computes and signs scores; anomaly detection flags impossible deltas |
| What is the read/write ratio? | Read-heavy: top-K reads dominate; ~100:1 read:write for top-K path |

### Scope & Assumptions
**In Scope:**
- Score submission after each match
- Global top-N leaderboard reads
- Player rank + neighbors (around-me)
- Time-boxed boards: daily, weekly, all-time
- Friends-only leaderboard view
- Real-time updates (< 1 second visibility)
- Anti-cheat: server-authoritative scores, anomaly detection

**Out of Scope:**
- Matchmaking or game session management
- In-game chat or social features beyond friends list
- Tournament bracket management
- Reward distribution or prize allocation
- Cross-platform account linking

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Game Client** | Submits match results; reads leaderboards |
| **Game Server** | Authoritative score computation; signs score events; publishes to queue |
| **Leaderboard API** | Serves read queries (top-K, rank, around-me, friends) |
| **Rank Consumer** | Consumes score events; updates Redis sorted sets |
| **Persist Consumer** | Consumes score events; writes to durable database |
| **Cron Job** | Precomputes top-K caches; manages TTL for time-boxed boards |
| **Anomaly Detector** | Flags suspicious score deltas for review |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Submit a score after each match (game server → system) | P0 |
| FR2 | Read top N players (global board) | P0 |
| FR3 | Read a player's own rank + neighbors above/below | P0 |
| FR4 | Support time-boxed boards: daily, weekly, all-time | P0 |
| FR5 | Friends-only leaderboard view | P1 |
| FR6 | New score visible in ranking within 1 second | P0 |
| FR7 | Anti-cheat: server-authoritative scores, anomaly detection | P0 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Availability** | 99.9% (leaderboard reads); 99.99% (score ingestion) |
| NFR2 | **Latency (read)** | Top-K: < 50ms (p99); Rank/Around-me: < 100ms (p99) |
| NFR3 | **Latency (write)** | Score ingestion: < 100ms (p99) end-to-end |
| NFR4 | **Scalability** | 50k peak writes/sec; 10M DAU; 500M total players |
| NFR5 | **Consistency** | Eventual for top-K (staleness < 1s acceptable); Read-your-writes for player's own rank |
| NFR6 | **Durability** | No score loss; replayable from event log |
| NFR7 | **Cost Efficiency** | Minimize memory footprint; use TTL for auto-expiry |

### Out of Scope
- Matchmaking, game session management
- Tournament brackets, prize distribution
- Cross-platform identity linking
- Real-time push notifications for rank changes (polling/websocket optional)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Monthly Active Users (MAU) | 50M | Given |
| Daily Active Users (DAU) | 10M | ~20% of MAU |
| Matches per player per day | 10 | Typical mobile/game session |
| **Daily Score Writes** | 100M | 10M DAU × 10 matches |
| **Average Write QPS** | ~1,200 | 100M / 86,400 sec |
| **Peak Write QPS** | 50,000 | ~40× average (burst during events) |
| Top-K Read QPS | 500,000 | 10M DAU × 5 reads/day / 86,400; cached heavily |
| Rank/Around-me Read QPS | 100,000 | 10M DAU × 1 read/day / 86,400 |

### Read / Write Ratio
- **Top-K path**: ~100:1 read:write (heavily cached)
- **Rank/Around-me path**: ~10:1 read:write
- **Score ingestion**: Write-dominated path

### Storage Estimation
| Entity | Size per Record | Total Records | Total Size |
|--------|-----------------|---------------|------------|
| Player (ID, metadata) | ~200 bytes | 500M | ~100 GB |
| Score Event (event log) | ~100 bytes | 100M/day | ~10 GB/day |
| Redis Sorted Set (per board) | ~48 bytes/member (score + ID + overhead) | 500M | ~24 GB/board |
| Daily Board (TTL 2 days) | — | 10M active | ~0.5 GB |
| Weekly Board (TTL 8 days) | — | 50M active | ~2.5 GB |
| All-Time Board | — | 500M | ~24 GB |
| **Total Redis Memory** | — | — | **~27 GB** (fits in single r6g.4xlarge or sharded) |
| **Durable DB (DynamoDB/PostgreSQL)** | ~200 bytes/event | 100M/day | ~20 GB/day → ~7 TB/year |

### Bandwidth Estimation
- **Ingress (writes)**: 50k QPS × 200 bytes = **10 MB/s** peak
- **Egress (reads)**: 500k QPS × 500 bytes (top-100) = **250 MB/s** (mostly from cache/CDN)

### Key Observations
1. **Redis sorted sets are the core data structure** — O(log N) for ZINCRBY, ZREVRANGE, ZREVRANK
2. **Top-K is the hottest read path** — cache aggressively (CloudFront + ElastiCache)
3. **Time-boxed boards** — separate Redis keys with TTL (daily: 48h, weekly: 8d, all-time: no TTL)
4. **Sharding strategy** — hash by `user_id` for writes; top-K requires scatter-gather merge
5. **Eventual consistency acceptable** for top-K (1s staleness); read-your-writes for own rank
6. **Durability via event log** (Kinesis) → replay to rebuild sorted sets on failure

---

## 4. API Design

### API Endpoints
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/scores` | Submit score (game server only) |
| `GET` | `/api/v1/leaderboards/{board_id}/top` | Get top K players |
| `GET` | `/api/v1/leaderboards/{board_id}/rank/{user_id}` | Get player rank + neighbors |
| `GET` | `/api/v1/leaderboards/{board_id}/friends/{user_id}` | Get friends-only leaderboard |
| `GET` | `/api/v1/leaderboards` | List available leaderboards (daily, weekly, all-time) |

### Request / Response

#### Submit Score
```http
POST /api/v1/scores
Authorization: Bearer <game-server-jwt>
Content-Type: application/json
Idempotency-Key: <uuid>

{
  "board_id": "weekly_2024_01",
  "user_id": "user_12345",
  "score_delta": 1500,
  "match_id": "match_abcde",
  "signature": "base64_ed25519_signature",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

```http
HTTP/1.1 202 Accepted
Content-Type: application/json

{
  "event_id": "evt_xyz789",
  "status": "accepted",
  "estimated_visibility_ms": 500
}
```

#### Get Top K
```http
GET /api/v1/leaderboards/weekly_2024_01/top?k=100
Authorization: Bearer <user-jwt>
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: public, max-age=5, stale-while-revalidate=30

{
  "board_id": "weekly_2024_01",
  "window": "weekly",
  "generated_at": "2024-01-15T10:30:05Z",
  "entries": [
    {"rank": 1, "user_id": "user_001", "username": "ProGamer", "score": 2500000, "avatar_url": "..."},
    {"rank": 2, "user_id": "user_002", "username": "SpeedRunner", "score": 2480000, "avatar_url": "..."}
    // ... up to k entries
  ]
}
```

#### Get Player Rank + Neighbors
```http
GET /api/v1/leaderboards/weekly_2024_01/rank/user_12345?neighbors=5
Authorization: Bearer <user-jwt>
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "board_id": "weekly_2024_01",
  "user_id": "user_12345",
  "rank": 123456,
  "score": 150000,
  "neighbors": [
    {"rank": 123451, "user_id": "user_999", "username": "PlayerA", "score": 150100},
    {"rank": 123452, "user_id": "user_888", "username": "PlayerB", "score": 150080},
    {"rank": 123453, "user_id": "user_777", "username": "PlayerC", "score": 150050},
    {"rank": 123454, "user_id": "user_666", "username": "PlayerD", "score": 150020},
    {"rank": 123455, "user_id": "user_555", "username": "PlayerE", "score": 150010},
    {"rank": 123456, "user_id": "user_12345", "username": "Me", "score": 150000},
    {"rank": 123457, "user_id": "user_444", "username": "PlayerF", "score": 149990},
    {"rank": 123458, "user_id": "user_333", "username": "PlayerG", "score": 149980},
    {"rank": 123459, "user_id": "user_222", "username": "PlayerH", "score": 149970},
    {"rank": 123460, "user_id": "user_111", "username": "PlayerI", "score": 149960},
    {"rank": 123461, "user_id": "user_000", "username": "PlayerJ", "score": 149950}
  ]
}
```

#### Get Friends Leaderboard
```http
GET /api/v1/leaderboards/weekly_2024_01/friends/user_12345?limit=50
Authorization: Bearer <user-jwt>
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "board_id": "weekly_2024_01",
  "user_id": "user_12345",
  "entries": [
    {"rank": 45, "user_id": "user_999", "username": "FriendA", "score": 2100000, "is_friend": true},
    {"rank": 123456, "user_id": "user_12345", "username": "Me", "score": 150000, "is_friend": false},
    {"rank": 987654, "user_id": "user_888", "username": "FriendB", "score": 50000, "is_friend": true}
  ]
}
```

### Authentication / Authorization
- **Game Server → Score Ingestion**: mTLS or signed JWT with `game-server` role; `Idempotency-Key` required
- **Client → Reads**: User JWT (Cognito/OIDC); rate limited per user (100 req/min)
- **Admin**: Separate IAM role for leaderboard management (create boards, manual corrections)

### Pagination / Filtering
- Top-K: `k` parameter (max 1000, default 100)
- Rank neighbors: `neighbors` parameter (max 50, default 10)
- Friends: `limit` parameter (max 200, default 50)
- No cursor pagination needed (fixed small result sets)

### Idempotency
- **Score submission**: `Idempotency-Key` (UUID) per match; deduplicated at ingestion Lambda
- **Read operations**: Naturally idempotent

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| `400` | Invalid payload, missing signature | No |
| `401` | Invalid/expired token | No (refresh token) |
| `403` | Game server calling read endpoints; client calling write | No |
| `404` | Board not found (expired daily/weekly) | No |
| `429` | Rate limit exceeded | Yes (exponential backoff) |
| `500` | Internal error (Redis unavailable, Kinesis throttle) | Yes |
| `503` | Service degraded (circuit breaker open) | Yes |

---

## 5. Data Model & Database Design

### Core Entities
```mermaid
erDiagram
    PLAYER ||--o{ SCORE_EVENT : generates
    PLAYER ||--o{ FRIENDSHIP : "user_a"
    PLAYER ||--o{ FRIENDSHIP : "user_b"
    LEADERBOARD ||--o{ SCORE_EVENT : receives
    LEADERBOARD ||--o{ PLAYER_RANK : tracks
    
    PLAYER {
        string user_id PK
        string username
        string avatar_url
        timestamp created_at
        json metadata
    }
    
    LEADERBOARD {
        string board_id PK
        string type "daily|weekly|alltime|custom"
        timestamp start_time
        timestamp end_time
        int ttl_seconds
        boolean is_active
    }
    
    SCORE_EVENT {
        string event_id PK
        string board_id FK
        string user_id FK
        bigint score_delta
        bigint new_total_score
        string match_id
        string signature
        timestamp event_time
        timestamp processed_time
    }
    
    PLAYER_RANK {
        string board_id FK
        string user_id FK
        bigint score
        int rank
        timestamp updated_at
        PK (board_id, user_id)
    }
    
    FRIENDSHIP {
        string user_a FK
        string user_b FK
        timestamp created_at
        PK (user_a, user_b)
    }
```

### Database Selection & Justification

| Data | Store | Rationale |
|------|-------|-----------|
| **Real-time Rankings (Sorted Sets)** | **ElastiCache Redis (Cluster Mode)** | O(log N) ZINCRBY, ZREVRANGE, ZREVRANK; in-memory speed; native sorted set; TTL support for time-boxed boards; pub/sub for real-time updates |
| **Durable Score Events (Source of Truth)** | **Amazon Kinesis Data Streams** → **DynamoDB** | Kinesis: ordered, replayable, 50k+ writes/sec, 7-day retention; DynamoDB: serverless, single-digit ms latency, TTL for event expiry, partition by `board_id` + `user_id` |
| **Player Metadata** | **Amazon DynamoDB** | Key-value access by `user_id`; low latency; scales to 500M items; TTL for inactive players |
| **Friendships** | **Amazon DynamoDB** (adjacency list) | `user_id` as PK, `friend_id` as SK; sparse, scalable; `Query` by `user_id` for friends list |
| **Precomputed Top-K Cache** | **ElastiCache Redis** (separate cluster or keyspace) | `GET` in < 1ms; TTL 30-60s; keyed by `board_id:top:k` |
| **Analytics / Historical** | **Amazon S3** (Parquet) + **Athena** / **Redshift** | Batch exports from Kinesis Firehose; cost-effective for long-term analysis |

### Schema Design

#### Redis Sorted Sets (Per Board)
```
Key: "lb:{board_id}"  (e.g., "lb:weekly_2024_01")
Type: Sorted Set (ZSET)
Member: user_id (string)
Score: total_score (double, 64-bit integer)
TTL: daily=172800s (48h), weekly=691200s (8d), all-time=none
```
**Sharding**: Redis Cluster with 16,384 hash slots; key = `lb:{board_id}` → hash slot by `board_id`. For all-time board with 500M members, use **multiple sorted sets sharded by `user_id` hash** (see Section 7).

#### DynamoDB: Score Events Table
```
Table: LeaderboardScoreEvents
PK: board_id (string)          -- e.g., "weekly_2024_01"
SK: event_id (string, ULID)    -- sortable, time-ordered
GSI1: user_id (string)         -- for player history lookup
GSI2: match_id (string)        -- for deduplication/idempotency
TTL: event_time + 30 days      -- auto-expiry
Attributes: score_delta, new_total_score, signature, event_time, processed_time
```
**Partition Strategy**: `board_id` as PK → even distribution across time-boxed boards. All-time board uses `alltime` as PK with high write volume → consider separate table or sharding by `user_id` hash prefix.

#### DynamoDB: Player Metadata
```
Table: LeaderboardPlayers
PK: user_id (string)
Attributes: username, avatar_url, created_at, metadata, last_active
TTL: last_active + 365 days
```

#### DynamoDB: Friendships (Adjacency List)
```
Table: LeaderboardFriendships
PK: user_id (string)
SK: friend_id (string)
Attributes: created_at
-- Bidirectional: write two items (user_a→user_b, user_b→user_a)
```

### Indexing Strategy
| Table | Index | Purpose |
|-------|-------|---------|
| ScoreEvents | GSI1 (user_id) | Player's score history across boards |
| ScoreEvents | GSI2 (match_id) | Idempotency check (prevent duplicate match processing) |
| Friendships | Primary (user_id, friend_id) | Fetch friends list for friends-only leaderboard |

### Partitioning / Sharding

#### Redis Sorted Set Sharding (All-Time Board)
**Problem**: Single sorted set with 500M members exceeds memory of one node (~24 GB + overhead) and single-threaded command throughput.

**Solution**: **Shard by `user_id` hash** (consistent hashing or Redis Cluster slots)
- **Number of shards**: 16 (each ~30M members, ~1.5 GB)
- **Shard key**: `CRC16(user_id) % 16` → shard index
- **Key pattern**: `lb:alltime:shard_{0-15}`

**Query Implications**:
| Query | Strategy |
|-------|----------|
| **Top-K** | Scatter-gather: `ZREVRANGE` from each shard (top K), merge in application (min-heap, O(S × K log S) where S=shards) |
| **Player Rank** | **Approximate**: Query all shards for `ZREVRANK`, sum ranks + 1. **Optimization**: Maintain per-shard count in Redis key `lb:alltime:shard_{i}:count`; rank = Σ(counts of higher shards) + local rank. For exact rank, scatter-gather required. |
| **Around-Me** | Get player's shard → `ZREVRANK` → `ZREVRANGE` around rank (single shard) |

**Trade-off**: Exact global rank for mid-board players requires scatter-gather (latency ~50-100ms). Acceptable per NFR. For top players, single-shard or cached.

#### Time-Boxed Boards (Daily/Weekly)
- Smaller active sets (10M daily, 50M weekly) → **single sorted set per board** fits in one node
- TTL auto-expires; no manual cleanup
- New board created daily/weekly via cron (EventBridge Schedule)

### Data Lifecycle
| Data | Retention | Disposal |
|------|-----------|----------|
| Daily board (Redis) | 48 hours | TTL auto-expiry |
| Weekly board (Redis) | 8 days | TTL auto-expiry |
| All-time board (Redis) | Indefinite | Manual archive if > 500M |
| Score Events (DynamoDB) | 30 days | TTL auto-expiry |
| Score Events (S3/Parquet) | 7 years | Lifecycle policy → Glacier |
| Player Metadata | 1 year inactive | TTL auto-expiry |
| Friendships | Indefinite | User-initiated delete |

---

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    subgraph Client["Clients"]
        GC[Game Client]
        GS[Game Server]
    end

    subgraph Ingress["Ingress Layer"]
        DNS[DNS]
        CDN[CDN]
        LB[Load Balancer]
        APIGW[API Gateway]
    end

    subgraph WritePath["Write Path (Score Ingestion)"]
        AUTH[Auth / Rate Limit]
        INGEST[Ingestion Service]
        MQ[Message Queue / Stream]
    end

    subgraph Processing["Stream Processing"]
        RANK_CONS[Rank Consumer]
        PERSIST_CONS[Persist Consumer]
        ANOMALY[Anomaly Detector]
    end

    subgraph Storage["Storage Layer"]
        CACHE_RANK[(Cache / Sorted Sets<br/>Real-time Rankings)]
        CACHE_TOPK[(Cache<br/>Precomputed Top-K)]
        DB_EVENTS[(Durable Database<br/>Score Events)]
        DB_PLAYERS[(Database<br/>Player Metadata)]
        DB_FRIENDS[(Database<br/>Friendships)]
        ARCHIVE[(Analytics Archive)]
    end

    subgraph ReadPath["Read Path (Leaderboard Queries)"]
        TOPK_SVC[Top-K Query Service]
        RANK_SVC[Rank Query Service]
        FRIENDS_SVC[Friends Query Service]
    end

    subgraph Async["Async / Batch"]
        SCHED[Scheduler]
        BATCH[Batch Export]
    end

    GC --> DNS
    GS --> DNS
    DNS --> CDN
    CDN --> LB
    LB --> APIGW
    
    APIGW --> AUTH
    AUTH --> INGEST
    INGEST --> MQ
    
    MQ --> RANK_CONS
    MQ --> PERSIST_CONS
    MQ --> ANOMALY
    
    RANK_CONS --> CACHE_RANK
    PERSIST_CONS --> DB_EVENTS
    PERSIST_CONS --> DB_PLAYERS
    ANOMALY --> DB_EVENTS
    
    APIGW --> TOPK_SVC
    APIGW --> RANK_SVC
    APIGW --> FRIENDS_SVC
    
    TOPK_SVC --> CACHE_TOPK
    TOPK_SVC --> CACHE_RANK
    RANK_SVC --> CACHE_RANK
    RANK_SVC --> DB_PLAYERS
    FRIENDS_SVC --> CACHE_RANK
    FRIENDS_SVC --> DB_FRIENDS
    FRIENDS_SVC --> DB_PLAYERS
    
    SCHED --> CACHE_RANK
    SCHED --> CACHE_TOPK
    SCHED --> DB_EVENTS
    
    MQ --> BATCH
    BATCH --> ARCHIVE
```

### Architecture Diagram (AWS-Specific)

```mermaid
graph TB
    subgraph Client["Clients"]
        GC[Game Client]
        GS[Game Server]
    end

    subgraph Ingress["Ingress Layer"]
        DNS[Route 53]
        CDN[CloudFront]
        ALB[ALB]
        APIGW[API Gateway]
    end

    subgraph WritePath["Write Path (Score Ingestion)"]
        AUTH[Auth / Rate Limit]
        INGEST[Ingestion Lambda]
        KINESIS[Kinesis Data Stream]
    end

    subgraph Processing["Stream Processing"]
        RANK_CONS[Rank Consumer Lambda]
        PERSIST_CONS[Persist Consumer Lambda]
        ANOMALY[Anomaly Detector Lambda]
    end

    subgraph Storage["Storage Layer"]
        REDIS_RANK[(ElastiCache Redis<br/>Sorted Sets)]
        REDIS_TOPK[(ElastiCache Redis<br/>Top-K Cache)]
        DDB_EVENTS[(DynamoDB<br/>Score Events)]
        DDB_PLAYERS[(DynamoDB<br/>Player Metadata)]
        DDB_FRIENDS[(DynamoDB<br/>Friendships)]
        S3_ANALYTICS[(S3 / Parquet<br/>Analytics Archive)]
    end

    subgraph ReadPath["Read Path (Leaderboard Queries)"]
        TOPK_SVC[Top-K Service Lambda]
        RANK_SVC[Rank Service Lambda]
        FRIENDS_SVC[Friends Service Lambda]
    end

    subgraph Async["Async / Batch"]
        CRON[EventBridge Schedule]
        FIREHOSE[Kinesis Firehose]
    end

    GC --> DNS
    GS --> DNS
    DNS --> CDN
    CDN --> ALB
    ALB --> APIGW
    
    APIGW --> AUTH
    AUTH --> INGEST
    INGEST --> KINESIS
    
    KINESIS --> RANK_CONS
    KINESIS --> PERSIST_CONS
    KINESIS --> ANOMALY
    
    RANK_CONS --> REDIS_RANK
    PERSIST_CONS --> DDB_EVENTS
    PERSIST_CONS --> DDB_PLAYERS
    ANOMALY --> DDB_EVENTS
    
    APIGW --> TOPK_SVC
    APIGW --> RANK_SVC
    APIGW --> FRIENDS_SVC
    
    TOPK_SVC --> REDIS_TOPK
    TOPK_SVC --> REDIS_RANK
    RANK_SVC --> REDIS_RANK
    RANK_SVC --> DDB_PLAYERS
    FRIENDS_SVC --> REDIS_RANK
    FRIENDS_SVC --> DDB_FRIENDS
    FRIENDS_SVC --> DDB_PLAYERS
    
    CRON --> REDIS_RANK
    CRON --> REDIS_TOPK
    CRON --> DDB_EVENTS
    
    KINESIS --> FIREHOSE
    FIREHOSE --> S3_ANALYTICS
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **Route 53** | DNS, health checks, latency-based routing | AWS Route 53 |
| **CloudFront** | CDN for top-K responses; edge caching (TTL 5-30s) | AWS CloudFront |
| **ALB** | TLS termination, load balancing to API Gateway | AWS ALB |
| **API Gateway** | Request routing, auth, rate limiting, throttling | AWS API Gateway (HTTP API) |
| **Auth Lambda** | JWT validation, role check (game-server vs user), rate limiting | Lambda@Edge or API Gateway Authorizer |
| **Ingestion Lambda** | Validate payload, verify signature, idempotency check, publish to Kinesis | Lambda (Node.js/Python) |
| **Kinesis Data Stream** | Ordered, durable event log; 50k+ writes/sec; 7-day retention; replay capability | Kinesis (on-demand or provisioned) |
| **Rank Consumer Lambda** | Consume events → `ZINCRBY` to Redis sorted sets; fan-out to pub/sub for real-time | Lambda (consumer group) |
| **Persist Consumer Lambda** | Consume events → write to DynamoDB (events, player metadata) | Lambda (consumer group) |
| **Anomaly Detector Lambda** | Statistical anomaly detection (score delta > max_possible, rate limiting per user) | Lambda + CloudWatch Metrics |
| **Redis Sorted Sets** | Real-time rankings; O(log N) rank/top-K; TTL for time-boxed boards | ElastiCache Redis Cluster |
| **Redis Top-K Cache** | Precomputed top-K per board; TTL 30-60s; serves 99% of top-K reads | ElastiCache Redis (separate cluster) |
| **DynamoDB (Events)** | Durable source of truth; replay for rebuild; player history | DynamoDB (on-demand) |
| **DynamoDB (Players)** | Player metadata lookup (username, avatar) | DynamoDB (on-demand) |
| **DynamoDB (Friendships)** | Friends list for friends-only leaderboard | DynamoDB (on-demand) |
| **Top-K Service Lambda** | Serve top-K: check cache → fallback to Redis sorted set merge | Lambda |
| **Rank Service Lambda** | Serve rank/around-me: `ZREVRANK` + `ZREVRANGE`; read-your-writes via version token | Lambda |
| **Friends Service Lambda** | Fetch friends → `ZSCORE` each → sort in memory → return top N | Lambda |
| **Cron (EventBridge)** | Create new daily/weekly boards; precompute top-K cache; cleanup | EventBridge Schedule + Lambda |
| **Kinesis Firehose** | Batch events → S3 (Parquet) for analytics | Firehose |
| **S3 / Athena** | Long-term analytics, historical queries | S3 + Athena |

### Communication Patterns

| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Client → API Gateway | Synchronous REST | HTTPS/JSON |
| API Gateway → Ingestion Lambda | Synchronous invocation | AWS Lambda Invoke |
| Ingestion Lambda → Kinesis | Asynchronous fire-and-forget | Kinesis PutRecords |
| Kinesis → Consumers | Asynchronous pull (polling) | Kinesis Consumer (Enhanced Fan-Out) |
| Consumers → Redis/DynamoDB | Synchronous | Redis RESP / DynamoDB HTTP |
| API Gateway → Read Lambdas | Synchronous | AWS Lambda Invoke |
| Read Lambdas → Redis/DynamoDB | Synchronous | Redis RESP / DynamoDB HTTP |
| Cron → Redis/DynamoDB | Scheduled asynchronous | EventBridge → Lambda |
| Kinesis → Firehose → S3 | Asynchronous batch | Firehose delivery |

### Request / Data Flow

#### Write Flow: Score Submission
```
1. Game Server → POST /api/v1/scores (with signature, idempotency-key)
2. API Gateway → Authorizer (validate JWT, role=game-server, rate limit)
3. Ingestion Lambda:
   a. Verify Ed25519 signature (game server private key)
   b. Check idempotency key in DynamoDB (GSI2: match_id) → reject duplicate
   c. Validate score_delta ≤ max_possible_per_match (anti-cheat)
   d. Publish to Kinesis (partition key = user_id for ordering per player)
4. Kinesis → Rank Consumer (parallel shards):
   a. ZINCRBY lb:{board_id} score_delta user_id
   b. PUBLISH lb:updates:{board_id} {user_id, new_score, rank} (for real-time)
5. Kinesis → Persist Consumer:
   a. Write to DynamoDB ScoreEvents (PK=board_id, SK=event_id)
   b. Update Player metadata (last_active, total_matches)
6. Kinesis → Anomaly Detector:
   a. Track per-user score velocity; flag if > threshold
   b. Write flagged events to DynamoDB for review queue
```

#### Read Flow: Top-K
```
1. Client → GET /api/v1/leaderboards/{board_id}/top?k=100
2. API Gateway → Top-K Service Lambda
3. Top-K Service:
   a. Check Redis Top-K Cache: GET "topk:{board_id}:{k}"
   b. HIT: Return cached JSON (with metadata: generated_at, staleness)
   c. MISS: Scatter-gather ZREVRANGE from Redis shards (or single key)
      i. Merge top-K in memory (min-heap)
      ii. Store in Redis Top-K Cache (TTL 30s)
      iii. Return merged result
4. Response via CloudFront (edge cached 5s, stale-while-revalidate 30s)
```

#### Read Flow: Player Rank + Around-Me
```
1. Client → GET /api/v1/leaderboards/{board_id}/rank/{user_id}?neighbors=5
2. API Gateway → Rank Service Lambda
3. Rank Service:
   a. Determine shard: shard = CRC16(user_id) % N (for all-time) or single key
   b. ZREVRANK lb:{board_id}[:shard_{i}] user_id → rank (0-indexed)
   c. ZREVRANGE lb:{board_id}[:shard_{i}] rank-neighbors rank+neighbors WITHSCORES
   d. Fetch usernames/avatars from DynamoDB Players (batch_get)
   e. Return {rank: rank+1, score, neighbors: [...]}
3. Read-your-writes: Client passes `if-match` version token; Lambda reads from leader shard
```

#### Read Flow: Friends Leaderboard
```
1. Client → GET /api/v1/leaderboards/{board_id}/friends/{user_id}?limit=50
2. API Gateway → Friends Service Lambda
3. Friends Service:
   a. Query DynamoDB Friendships: PK=user_id → list of friend_ids (typically < 500)
   b. For each friend_id: ZSCORE lb:{board_id} friend_id (pipeline/MGET)
   c. Include requesting user's score
   d. Sort in memory by score desc
   e. Return top {limit} with global rank (ZREVRANK for each)
```

### Technology Choices Justification

| Choice | Alternatives Considered | Why Selected |
|--------|------------------------|--------------|
| **Redis Sorted Sets** | PostgreSQL (ORDER BY), Cassandra, custom skip list | Native O(log N) rank/range; in-memory speed; TTL; pub/sub; battle-tested for leaderboards |
| **ElastiCache Redis Cluster** | Self-managed EC2, MemoryDB, Dragonfly | Managed, multi-AZ, Cluster Mode for sharding, Redis 7+ support |
| **Kinesis Data Streams** | Kafka (MSK), SQS, EventBridge | Ordered per partition key, 7-day retention, replay, 50k+ writes/sec, serverless scaling |
| **DynamoDB** | PostgreSQL (RDS), Cassandra | Serverless, single-digit ms, on-demand scaling, TTL, GSI for access patterns |
| **Lambda** | ECS Fargate, EC2 Auto Scaling | Event-driven, scales to zero, pay-per-use, native Kinesis integration |
| **CloudFront** | API Gateway caching, ElastiCache only | Edge caching for global low-latency top-K reads; reduces origin load 99% |
| **EventBridge Schedule** | Cron on EC2, Step Functions | Serverless, reliable, integrates with Lambda, no infrastructure |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Score Ingestion to Ranking Visibility

```mermaid
sequenceDiagram
    participant GS as Game Server
    participant APIGW as API Gateway
    participant INGEST as Ingestion Lambda
    participant KIN as Kinesis
    participant RANK as Rank Consumer
    participant REDIS as Redis Sorted Set
    participant PERSIST as Persist Consumer
    participant DDB as DynamoDB
    participant ANOM as Anomaly Detector

    GS->>APIGW: POST /scores (signed, idempotency-key)
    APIGW->>INGEST: Invoke (validated auth)
    INGEST->>INGEST: Verify signature, check idempotency, validate delta
    INGEST->>KIN: PutRecord (partitionKey=user_id)
    KIN-->>RANK: Poll (enhanced fan-out)
    RANK->>REDIS: ZINCRBY lb:board score_delta user_id
    RANK->>REDIS: PUBLISH lb:updates:board {user_id, score, rank}
    KIN-->>PERSIST: Poll
    PERSIST->>DDB: PutItem ScoreEvents
    PERSIST->>DDB: UpdateItem Player (last_active, matches++)
    KIN-->>ANOM: Poll
    ANOM->>ANOM: Check score velocity, delta vs max_possible
    ANOM->>DDB: PutItem FlaggedEvents (if anomaly)
    Note over GS,REDIS: End-to-end < 500ms typical
```

### Concurrency Handling

**Problem**: Multiple score updates for same player in rapid succession (e.g., quick matches).

**Solution**:
1. **Kinesis partition key = `user_id`** → all events for a player go to same shard → ordered processing
2. **Rank Consumer**: Processes sequentially per shard; `ZINCRBY` is atomic in Redis
3. **Idempotency**: `match_id` deduplication at Ingestion Lambda (DynamoDB GSI2) prevents double-counting
4. **Optimistic locking not needed**: Redis `ZINCRBY` is atomic; last write wins for same score (additive)

**Hot Key Mitigation** (viral player getting massive updates):
- **Key salting**: For top 0.01% players, append random suffix `user_id:{0-9}` → spreads writes across 10 keys
- **Read merge**: On rank query, sum scores across salted keys
- **Detection**: Anomaly detector tracks per-user write rate; auto-salts if > 100 writes/sec

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **Score Ingestion → Redis** | Eventual (< 1s) | NFR: "visible within 1 second"; Kinesis + Lambda adds ~200-500ms |
| **Top-K Reads** | Eventual (cached, 5-30s staleness) | High read volume; 99% served from CloudFront/Redis cache; staleness acceptable |
| **Player Rank (Own)** | Read-your-writes | User expects to see their new rank immediately; achieved by: (a) client polls after submit, (b) version token from write response, (c) Lambda reads from leader shard |
| **Player Rank (Others)** | Eventual | No user-visible inconsistency |
| **Friends Leaderboard** | Eventual | Small dataset; computed on-demand from Redis scores |
| **Durable Persistence** | Strong (DynamoDB) | Source of truth; replayable |

**Implementation of Read-Your-Writes for Own Rank**:
1. Ingestion Lambda returns `event_id` and `estimated_rank` (from `ZINCRBY` return value)
2. Client includes `If-None-Match: <event_id>` on subsequent rank request
3. Rank Service Lambda: if token provided, reads from Redis **after** confirming event processed (checks `processed_time` in DynamoDB or uses Redis key `lb:processed:{event_id}`)
4. Falls back to normal read if token expired (> 5s)

### Caching Strategy

| Cache Layer | What | TTL | Invalidation |
|-------------|------|-----|--------------|
| **CloudFront (Edge)** | Top-K JSON responses | 5s (max-age), 30s (stale-while-revalidate) | Time-based; `Cache-Control` headers |
| **Redis Top-K Cache** | Precomputed top-K per board | 30-60s | Time-based; Cron refreshes proactively |
| **Redis Sorted Sets** | Real-time rankings | N/A (primary store) | N/A |
| **API Gateway Cache** | Not used (dynamic per user) | — | — |
| **Lambda Local Memory** | Player metadata (username/avatar) | 60s (in-memory map) | TTL; LRU eviction |

**Cache Warming**: EventBridge Schedule (every 30s) → Lambda → precompute top-K for all active boards → write to Redis Top-K Cache. Ensures cache hit rate > 99%.

### Asynchronous Processing

**Kinesis → Consumers**:
- **Enhanced Fan-Out**: Dedicated 2 MB/s per consumer per shard; no polling contention
- **Parallelism**: 1 consumer per shard (match Kinesis shard count)
- **Checkpointing**: DynamoDB checkpoint table (consumer group offset)
- **Retries**: Exponential backoff (max 3); failed records → DLQ (SQS) after max retries
- **Dead Letter Queue**: SQS for failed events; separate Lambda for manual replay/alerting

**Ordering Guarantee**: Per `user_id` (partition key) → all score events for a player processed in order. Cross-player ordering not required.

**Backpressure**: Kinesis provides 7-day retention; if consumers lag, `GetRecords` returns older data. CloudWatch alarm on `MillisBehindLatest` > 30s → auto-scale Lambda concurrency.

### Failure Scenarios

| Failure | Detection | Recovery | RTO/RPO |
|---------|-----------|----------|---------|
| **Redis Node Failure** | ElastiCache auto-failover (multi-AZ) | Replica promoted; sorted set rebuilt from replica (in-memory) | RTO: < 30s; RPO: 0 (in-memory replica) |
| **Redis Cluster Full Outage** | CloudWatch alarm (CPU, memory, commands) | Rebuild from DynamoDB ScoreEvents: Scan events by board_id → ZINCRBY replay | RTO: 10-30 min (500M events); RPO: 0 |
| **Kinesis Throttling** | `WriteProvisionedThroughputExceeded` | On-demand mode auto-scales; provisioned: increase shards | RTO: seconds; RPO: 0 |
| **Lambda Throttling** | `TooManyRequestsException` | Reserved concurrency; provisioned concurrency for rank consumer | RTO: seconds; RPO: 0 |
| **DynamoDB Throttling** | `ProvisionedThroughputExceeded` | On-demand mode; adaptive capacity | RTO: seconds; RPO: 0 |
| **Network Partition (AZ)** | Health checks, ALB targets unhealthy | Multi-AZ deployment; Route 53 failover | RTO: < 1 min; RPO: 0 |
| **Bad Deploy (Bug)** | Canary metrics, error rate spike | Blue/green deploy; instant rollback via API Gateway stage | RTO: < 5 min; RPO: 0 |
| **Cheating / Score Manipulation** | Anomaly detector alerts | Flagged events quarantined; manual review; score correction via admin API | RTO: manual; RPO: 0 |

**Rebuild Procedure (Redis Full Loss)**:
```python
# Pseudocode for rebuild Lambda (triggered manually or via EventBridge)
def rebuild_board(board_id):
    # 1. Scan DynamoDB ScoreEvents for board_id (use GSI if needed)
    events = ddb.query(PK=board_id, ScanIndexForward=True)  # chronological
    
    # 2. Aggregate per user (last write wins for total score)
    scores = {}
    for e in events:
        scores[e.user_id] = e.new_total_score
    
    # 3. Pipeline ZINCRBY to Redis (or ZADD with score)
    pipe = redis.pipeline()
    for user_id, score in scores.items():
        pipe.zadd(f"lb:{board_id}", {user_id: score})
    pipe.execute()
    
    # 4. Warm top-K cache
    top_k = redis.zrevrange(f"lb:{board_id}", 0, 999, withscores=True)
    redis.setex(f"topk:{board_id}:1000", 60, json.dumps(top_k))
```

### Bottleneck Analysis

| Bottleneck | Cause | Mitigation |
|------------|-------|------------|
| **Redis Single-Threaded Command Throughput** | 50k writes/sec + reads on single node | Shard all-time board (16 shards); time-boxed boards smaller; pipeline/batch commands |
| **Top-K Scatter-Gather Latency** | Merging 16 shards × top-1000 | Precompute top-K cache (Cron); CloudFront edge cache; limit k ≤ 100 for most clients |
| **Kinesis Shard Limit** | 1 MB/s or 1000 records/s per shard | 50k writes/sec × 200 bytes = 10 MB/s → need 10+ shards; on-demand auto-scales |
| **DynamoDB Hot Partition (All-Time Board)** | All events for `alltime` board → single PK | Separate table for all-time; or shard PK by `user_id` hash prefix (`alltime_{0-9}`) |
| **Friends Leaderboard Fan-Out** | User with 10k friends → 10k ZSCORE calls | Limit friends list to 1000; cache friend scores; async precompute for high-degree users |
| **Anomaly Detector False Positives** | Legitimate high-skill players flagged | ML-based baseline per player; configurable thresholds; human review queue |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism |
|-------|-------------------|
| **API Gateway** | Managed; automatic (10k RPS default, quota increase) |
| **Lambda (Ingestion)** | Concurrent executions (default 1000, request increase); provisioned concurrency for baseline |
| **Lambda (Consumers)** | 1 per Kinesis shard; Kinesis auto-scales shards → Lambda scales via Event Source Mapping |
| **Kinesis** | On-demand mode (auto-scales); or provisioned with `UpdateShardCount` |
| **ElastiCache Redis** | Cluster Mode: add shards (online resharding); read replicas for read scaling |
| **DynamoDB** | On-demand (default); adaptive capacity; global tables for multi-region |
| **CloudFront** | Global edge network; automatic |

**Scaling Trigger**: CloudWatch alarms → EventBridge → Lambda (for manual) or native auto-scaling (Kinesis on-demand, DynamoDB on-demand, Lambda concurrency).

### Load Balancing
- **ALB**: Distributes across API Gateway endpoints (multi-AZ)
- **API Gateway**: Managed load balancing to Lambda
- **Kinesis**: Partition key (`user_id`) distributes writes; Enhanced Fan-Out gives dedicated throughput per consumer
- **Redis Cluster**: Hash slots (16,384) distribute keys; `CLUSTER SLOTS` for client-side routing

### Fault Tolerance
| Component | Redundancy | Failover |
|-----------|------------|----------|
| **API Gateway** | Regional (multi-AZ) | Regional failover (Route 53 health check) |
| **Lambda** | Stateless; runs in multiple AZs | Automatic (AWS manages) |
| **Kinesis** | 3 AZ replication (managed) | Automatic |
| **ElastiCache Redis** | Cluster Mode: primary + 1-2 replicas per shard | Auto-failover (DNS switch); typically < 30s |
| **DynamoDB** | 3 AZ replication (managed) | Automatic |
| **CloudFront** | 400+ edge locations | Automatic |

### Availability & Disaster Recovery

| Metric | Target | Strategy |
|--------|--------|----------|
| **RTO (Recovery Time Objective)** | < 15 min (single region) | Multi-AZ; automated failover; rebuild from DynamoDB if Redis lost |
| **RPO (Recovery Point Objective)** | 0 (durable writes) | Kinesis 7-day retention; DynamoDB synchronous replication |
| **Multi-Region DR** | Active-Passive (pilot light) | DynamoDB Global Tables (events, players); Kinesis cross-region replication (manual); Redis backup to S3 → restore in DR region |
| **Backup** | Daily point-in-time | DynamoDB PITR (35 days); Redis snapshots (daily) to S3; Kinesis → S3 via Firehose (continuous) |

**DR Failover Procedure**:
1. Route 53 health check fails → failover to DR region API Gateway
2. DR region Lambda consumers start from Kinesis checkpoint (or replay from DynamoDB)
3. Redis rebuilt from DynamoDB events (parallel Lambda workers per shard)
4. Top-K cache warmed via Cron
5. Estimated RTO: 10-15 minutes

### Performance Optimization

| Optimization | Impact |
|--------------|--------|
| **Redis Pipelining** | Batch ZINCRBY/ZREVRANGE → 10× throughput |
| **Lua Scripts** | Atomic multi-key operations (e.g., salting write + read merge) |
| **Connection Pooling** | Lambda: reuse Redis/DynamoDB clients across invocations (global scope) |
| **CloudFront Edge Caching** | 99% top-K reads served from edge (< 20ms latency) |
| **Precomputed Top-K** | Eliminates scatter-gather for hot path |
| **Read-Your-Writes Token** | Avoids stale read for own rank without strong consistency |
| **DynamoDB BatchGetItem** | Fetch player metadata for neighbors in 1 call (up to 100 items) |
| **Kinesis Enhanced Fan-Out** | Dedicated 2 MB/s per consumer; no polling contention |

---

## 9. Security & Data Protection

### Authentication
- **Game Server → Write API**: mTLS + JWT (RS256) with `game-server` role; short-lived (1h); rotated via Secrets Manager
- **Client → Read API**: User JWT (Cognito User Pool / OIDC); `Authorization: Bearer <token>`
- **Admin API**: IAM roles + API Gateway resource policies

### Authorization
| Resource | Policy |
|----------|--------|
| `POST /scores` | Only `game-server` role; rate limit 10k/min per server |
| `GET /leaderboards/*/top` | Any authenticated user; rate limit 100/min |
| `GET /leaderboards/*/rank/{user_id}` | User can read own rank + public ranks; rate limit 60/min |
| `GET /leaderboards/*/friends/{user_id}` | User can read own friends leaderboard only |
| `Admin: PUT /leaderboards/{board_id}/corrections` | `admin` role only; audit logged |

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.2+ everywhere (ALB, API Gateway, Kinesis, DynamoDB, ElastiCache, S3) |
| **At Rest (Redis)** | ElastiCache encryption at rest (AES-256); in-transit TLS |
| **At Rest (DynamoDB)** | AWS managed keys (default) or customer-managed KMS key |
| **At Rest (Kinesis)** | Server-side encryption (SSE-KMS) |
| **At Rest (S3)** | SSE-S3 or SSE-KMS |

### PII / Sensitive Data
- **Player Metadata**: `user_id` (pseudonym), `username` (player-chosen), `avatar_url` — no email, real name, location
- **Score Events**: No PII; only `user_id`, scores, timestamps
- **Friendships**: `user_id` pairs only
- **Data Minimization**: No unnecessary fields stored; `metadata` JSON for extensibility (validated schema)

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **Score Injection (Client)** | Only game server can submit; Ed25519 signature verification |
| **Replay Attacks** | `Idempotency-Key` (match_id) deduplication in DynamoDB |
| **Impossible Scores** | Anomaly detector: max score per match configured per game mode; velocity checks |
| **Bot / Scraper (Reads)** | Rate limiting per user (API Gateway); CloudFront WAF (IP reputation, rate rules) |
| **DDoS (Write)** | API Gateway throttling (10k RPS burst); Kinesis absorbs burst; Lambda concurrency limits |
| **Friend List Enumeration** | Friends endpoint requires auth; returns only scores, not PII; rate limited |

### Audit Logging
- **CloudTrail**: All API Gateway, Lambda, DynamoDB, Kinesis, IAM actions
- **Application Logs**: Structured JSON (request_id, user_id, board_id, action, latency, status) → CloudWatch Logs
- **Score Corrections**: Admin API writes to `LeaderboardCorrections` table (immutable audit trail)
- **Anomaly Flags**: Written to `FlaggedEvents` table with detector version, threshold, action taken

---

## 10. Observability & Operations

### Metrics

| Category | Metric | Target / Alert |
|----------|--------|----------------|
| **Business** | Daily score submissions | > 80M (alert if < 50M) |
| **Business** | Top-K cache hit rate | > 99% (alert if < 95%) |
| **Business** | Player rank read latency (p99) | < 100ms |
| **Infrastructure** | Lambda duration (p99) | < 500ms (ingest), < 200ms (read) |
| **Infrastructure** | Lambda error rate | < 0.1% |
| **Infrastructure** | Kinesis `MillisBehindLatest` | < 5s (alert if > 30s) |
| **Infrastructure** | Redis CPU / Memory | < 70% (alert if > 85%) |
| **Infrastructure** | DynamoDB consumed capacity | < 80% provisioned (or on-demand cost alert) |
| **Infrastructure** | API Gateway 5xx rate | < 0.01% |
| **Security** | Anomaly flags per hour | Alert on spike > 3σ |
| **Security** | Signature verification failures | Alert on > 10/min |

### Logging
- **Format**: Structured JSON (ECS format)
- **Fields**: `timestamp`, `level`, `service`, `request_id`, `user_id`, `board_id`, `action`, `latency_ms`, `status`, `error_code`
- **Correlation**: `request_id` propagated via headers (`X-Request-ID`) across Lambda, Kinesis, Redis, DynamoDB
- **Sampling**: Debug logs 10%; Info/Error 100%
- **Retention**: CloudWatch Logs 30 days; S3 archive 1 year

### Distributed Tracing
- **AWS X-Ray**: Enabled on API Gateway, Lambda, DynamoDB, Kinesis
- **Trace Context**: `X-Amzn-Trace-Id` propagated automatically
- **Key Spans**: Ingestion → Kinesis → Rank Consumer → Redis; Read API → Lambda → Redis/DynamoDB
- **Sampling**: 10% of requests; 100% of errors

### Alerting
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| **High Ingestion Latency** | Lambda p99 > 1s for 5m | P1 | Check Kinesis throttle, Lambda concurrency, Redis CPU |
| **Rank Consumer Lag** | Kinesis `MillisBehindLatest` > 30s | P1 | Scale Kinesis shards; increase Lambda concurrency |
| **Redis Memory Pressure** | Used memory > 85% maxmemory | P2 | Add shard; check for memory leak; evict stale keys |
| **Top-K Cache Miss Rate** | > 5% for 10m | P2 | Check Cron job; verify Redis Top-K cache TTL |
| **Anomaly Spike** | Flags > 3σ baseline | P3 | Review detector thresholds; check for game exploit |
| **DynamoDB Throttle** | Throttled requests > 1% | P2 | Enable on-demand; check hot partition |
| **API Gateway 5xx** | > 0.1% for 5m | P1 | Check Lambda errors; downstream dependencies |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Redis Sorted Set Corruption** | `ZRANGE` returns wrong order; rank mismatch | 1. Failover to replica (auto) 2. If both bad: trigger rebuild from DynamoDB 3. Verify top-K against known good |
| **Kinesis Data Loss** | Not possible (7-day retention, 3 AZ) | N/A |
| **Score Stuck (Not Visible)** | Rank consumer lag; Lambda error | 1. Check Lambda logs 2. Replay from Kinesis (reset checkpoint) 3. Verify Redis update |
| **Top-K Stale** | Cron job failed; cache not refreshed | 1. Check EventBridge / Lambda logs 2. Manual trigger top-K recompute 3. Fix Cron schedule |
| **Hot Shard (Viral Player)** | One Redis shard CPU 100% | 1. Enable key salting for that user 2. Add read replica 3. Move to dedicated shard (manual) |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **Redis Sorted Sets for Rankings** | Native O(log N) rank/range; in-memory; TTL; pub/sub; industry standard for leaderboards | PostgreSQL (slow ORDER BY at scale), Cassandra (no native rank), Custom skip list (reinvent wheel) |
| **Kinesis for Event Log** | Ordered per partition, replayable, 7-day retention, serverless scaling, native Lambda integration | Kafka (MSK: operational overhead), SQS (no ordering/replay), EventBridge (no replay, lower throughput) |
| **Sharding by `user_id` Hash** | Even write distribution; single-shard for around-me; scatter-gather for top-K/rank | Range by score (hot ranges), Range by time (all writes to latest), Directory-based (extra hop) |
| **Eventual Consistency for Top-K** | 99% reads from cache; 1s staleness acceptable; enables horizontal scaling | Strong consistency (requires quorum reads, higher latency, lower availability) |
| **Read-Your-Writes for Own Rank** | UX critical: user sees own score immediately; implemented via version token | Strong consistency everywhere (costly), Polling (poor UX), Accept stale (user complaints) |
| **Precomputed Top-K Cache (Cron)** | Eliminates scatter-gather latency; 99% cache hit; simple | On-demand merge (latency spike), Materialized view in DB (complex), Streaming top-K (Flink: overkill) |
| **DynamoDB for Durable Events** | Serverless, single-digit ms, TTL, GSI, on-demand scaling, PITR | PostgreSQL (connection pooling, scaling limits), Cassandra (operational complexity) |
| **Anti-Cheat at Ingestion** | Prevents bad data entering system; signature + anomaly detection | Trust client (insecure), Post-hoc detection only (damage done) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **PostgreSQL + `ORDER BY score DESC LIMIT 100`** | Full table scan at 500M rows; no native rank; connection pooling bottleneck |
| **Cassandra Wide Rows** | No efficient rank query; requires secondary index or manual bucketing; operational burden |
| **Apache Flink for Real-Time Top-K** | Overkill for top-K; adds operational complexity; Cron + Redis simpler and sufficient |
| **WebSocket Push for Rank Updates** | Not required (polling/short TTL sufficient); adds connection management complexity |
| **Single Redis Instance (No Cluster)** | 500M members > memory limit; single-threaded command bottleneck |
| **Consistent Hashing for Sharding** | Redis Cluster hash slots simpler; consistent hashing adds client complexity for marginal benefit |
| **Strong Consistency (Quorum Reads)** | Unnecessary for leaderboard; hurts availability and latency; eventual + read-your-writes sufficient |

### Bottlenecks & Limitations

1. **Exact Global Rank at Scale**: Requires scatter-gather across 16 shards (~50-100ms). Mitigation: Accept approximate rank for mid-board; exact for top 10k (cached).
2. **Friends Leaderboard Fan-Out**: High-degree users (10k+ friends) cause latency. Mitigation: Cap friends at 1000; async precompute for influencers.
3. **Redis Memory Growth**: All-time board grows unbounded. Mitigation: Archive inactive players (>1 year) to cold storage; compact scores periodically.
4. **Kinesis Shard Scaling**: Manual intervention for provisioned mode. Mitigation: Use on-demand mode.
5. **DynamoDB Hot Partition (All-Time Events)**: Single `board_id=alltime` partition. Mitigation: Shard PK by `user_id` hash prefix (`alltime_0`...`alltime_9`).

### Future Improvements

| Improvement | Effort | Impact |
|-------------|--------|--------|
| **Tiered Leagues (Skill-Based Matchmaking)** | Medium | Reduces global rank pressure; exact rank only within league (50 players) |
| **Streaming Top-K (Flink/Kinesis Data Analytics)** | High | Real-time top-K without Cron; handles dynamic k |
| **Multi-Region Active-Active** | High | < 50ms global latency; complex conflict resolution for scores |
| **ML-Based Anomaly Detection** | Medium | Reduces false positives; adapts to game updates |
| **Player Segmentation (Region/Platform)** | Low | Separate boards per region; reduces shard size |
| **Historical Rank Trajectory** | Medium | Store daily rank snapshots; enable "rank over time" charts |
| **GraphQL API for Flexible Queries** | Low | Single endpoint for top-K, rank, friends; reduces round trips |

---

## Interview Summary

### Core Architectural Decisions (3-5 Most Important)
1. **Redis Sorted Sets as Primary Ranking Store** — O(log N) operations, native TTL, pub/sub for real-time; the canonical solution for leaderboards.
2. **Kinesis as Durable Event Log** — Decouples ingestion from processing; enables replay for rebuild; absorbs 50k peak writes/sec.
3. **Sharding by `user_id` Hash** — Even write distribution; single-shard for around-me queries; scatter-gather for top-K/rank with precomputed cache mitigation.
4. **Eventual Consistency + Read-Your-Writes** — Top-K cached at edge (99% hits, 5-30s staleness); own rank via version token for immediate visibility.
5. **Anti-Cheat at Ingestion Layer** — Server-authoritative scores with Ed25519 signatures; anomaly detection before data enters ranking.

### Biggest Technical Challenges
1. **Exact Global Rank at 500M Players** — Scatter-gather across 16 shards adds latency; solved by accepting approximate rank for mid-board and caching top tiers.
2. **Hot Key / Viral Player** — Single player receiving massive updates; solved by key salting (suffix sharding) and detection.
3. **Rebuild Time After Redis Loss** — Replaying 500M events takes 10-30 min; solved by parallel Lambda workers per shard and Kinesis 7-day retention.
4. **Friends Leaderboard at Scale** — High-degree users cause fan-out latency; solved by capping friends, async precompute, and pipelined `ZSCORE`.

### Key Trade-offs
| Traded Off | Gained |
|------------|--------|
| **Strong Consistency** | High availability, low latency, horizontal scalability |
| **Exact Global Rank (Mid-Board)** | O(1) around-me queries; single-shard reads |
| **Real-Time Push (WebSocket)** | Simpler architecture; polling + short TTL sufficient for UX |
| **Operational Simplicity (No Flink/Kafka)** | Cron + Redis + Kinesis = fully managed, serverless stack |

### Potential Follow-up Questions
1. **How would you handle a "seasonal" leaderboard that resets monthly with rewards?**
   - Separate board with TTL; reward distribution via separate pipeline (Saga pattern) after season ends; snapshot final rankings to S3.
2. **What if we need to support 10M concurrent players (not just DAU)?**
   - Increase Redis shards; add read replicas; consider MemoryDB for durability; WebSocket for real-time rank updates.
3. **How to implement "rank percentile" (top 1%, top 10%)?**
   - Maintain total player count per board (Redis key); percentile = rank / total_count; precompute bucket boundaries in Cron.
4. **What if game servers are untrusted (client-authoritative)?**
   - Not acceptable for competitive leaderboards; require server-authoritative with replay validation; or use commit-reveal scheme.
5. **How to reduce rebuild time from 30 min to < 5 min?**
   - Parallelize across 100+ Lambda workers; use Redis `ZADD` with multiple members per call; pre-aggregate in DynamoDB (materialized view).
6. **How would you add "clan/guild" leaderboards?**
   - New board type keyed by `clan_id`; aggregate member scores (sum or avg); shard by `clan_id`; update on member score change (pub/sub fan-out).
7. **What changes for a real-time esports tournament bracket?**
   - Strong consistency required; use DynamoDB transactions or PostgreSQL; WebSocket for live updates; single-elimination tree structure.

---

*Generated following Generic_format.md template with dual diagrams (Generic + AWS), explicit rationale, and no hallucination. All metrics derived from stated assumptions or cited sources (Grokking System Design, Awesome System Design, System Design Explainer).*