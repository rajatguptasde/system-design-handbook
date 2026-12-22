# System Design: Global Multi-Region Feed Service

## 1. Problem Understanding

### Problem Statement
Design a global multi-region feed service that distributes content (articles, posts, updates) to millions of users across geographical regions, ensuring low-latency feed generation (≤ 2s), handling celebrity vs. normal user thresholds, supporting follower/following relationships, and providing both fan-out-on-write and fan-out-on-read patterns. Must support 10B+ daily feed impressions, 100M+ active users, and multi-region active-active deployment with regional autonomy and global fallback.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Feed type** | Mixed: text posts, images, short videos; each with metadata (author, timestamp, tags) |
| **Follower graph scale** | 1B+ edges; power-law distribution (few celebrities with millions of followers, long tail of normal users with dozens) |
| **Latency target** | Feed generation ≤ 2s p99; ≤ 200ms for normal users, ≤ 2s for celebrity fans |
| **Consistency model** | Eventual consistency for feed items; read-your-writes for recently followed/unfollowed |
| **Multi-region deployment** | Per-region active-active; global coordination for cross-region followers; eventual sync |

### Scope & Assumptions
- **In scope**: Feed generation (fan-out + ranking), follower graph, regional latency optimization, metrics, admin API for threshold configuration
- **Out of scope**: Content storage (S3), ranking/ML pipeline (separate service), comment/thread tree, multimedia transcoding, A/B testing framework

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Publisher** | User who creates content; post appears in their followers' feeds |
| **Follower** | User who subscribes to another user's feed; receives posts in chronological/ranked order |
| **Feed Consumer** | Reads feed via mobile/web client; infinite scroll, pull-to-refresh |
| **Operations Center** | Monitors feed KPIs, configures celebrity thresholds, handles edge cases |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Generate personalized feed for a user within ≤ 2s p99 | P0 |
| FR2 | Support fan-out-on-write (publishers → followers) and fan-out-on-read (computed on read) | P1 |
| FR3 | Handle celebrity threshold: > 1M followers → special routing | P1 |
| FR4 | Support follow/unfollow operations with real-time graph update | P1 |
| FR5 | Multi-region deployment: per-region autonomy, global follower graph sync | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Latency**: Feed generation ≤ 2s p99 (celebrity ≤ 5s) | ≤ 2s p99 |
| NFR2 | **Availability**: 99.9% (region failure → global fallback) | 99.9% |
| NFR3 | **Scalability**: 10B daily feed impressions, 100M active users | Massive scale |
| NFR4 | ** Consistency**: Eventual; read-your-writes for follow/unfollow < 5s | Eventual/Strong hybrid |
| NFR5 | **Storage**: 10B feed items/day, 3650B/year | Durable storage |

### Out of Scope
- Content storage and CDN delivery (S3 + CloudFront)
- Ranking/ML pipeline (separate service, may batch-import ranked items)
- Comment/thread tree within feed items
- A/B testing framework (feature flag service)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Daily active users** | 100M | Given |
| **Posts per day** | 10M | Given |
| **Feed impressions per day** | 10B | 100 impressions/user average |
| **Follower graph edges** | 1B | Power-law: few celebrities, long tail |
| **Celebrity accounts** | 10K | > 1M followers each |
| **Average followers per user** | 500 | 1B edges / 100M users / 2 (follow + followee) |
| **Peak QPS (feed requests)** | 50,000 | 10B impressions / 24h / 3600s, p99 burst |

### Read / Write Ratio
- **Write (fan-out)**: 10M posts/day × varying factors → ~5K writes/sec average; ~20K writes/sec peak (celebrity posts)
- **Read (feed generation)**: 50K QPS (p99 burst) — every feed request
- **Ratio**: ~10:1 read-heavy (feed reads far outnumber publisher posts)

### Storage Estimation
| Entity | Count | Size/Entry | Total |
|--------|-------|------------|-------|
| **Feed items (daily)** | 10M | 1 KB (post ID + author + timestamp + tags) | ~10 GB/day |
| **Feed items (yearly)** | 3.65B | 1 KB | ~3.65 TB/year |
| **Follower graph edges** | 1B | 128 bytes (follower_id, followee_id, created_at) | ~128 GB |
| **Celebrity feed cache** | 10K accounts × 1000 recent posts | 2 KB each | ~20 GB |
| **Total hot storage** | | | **~150 GB** (Redis/Memcached) |
| **Cold storage (S3/yearly)** | 3.65B items | — | ~3.65 TB/year |

**Key observation**: Follower graph (128 GB) fits in Redis cluster; recent feed items (150 GB hot) fit in tiered cache (Redis + S3); old items in S3 only.

### Bandwidth Estimation
- **Inbound (new posts)**: 10M posts/day × 1 KB = **116 MB/s** sustained; peaks at 5K writes/sec (celebrity posts)
- **Outbound (feed egress)**: 10B impressions/day × 5 KB (post metadata + thumbnail URL) = **579 MB/s** sustained; peaks at 50K QPS
- **Graph sync traffic**: 1B edges × 128 bytes × 1/sync/day ≈ **15 MB/s** daily batch (eventual consistency)

### Key Observations Influencing Architecture
1. **Fan-out strategy choice** — celebrity fans (1M+) need fan-out-on-read; normal users can use fan-out-on-write to reduce celebrity load
2. **Celebrity threshold** — > 1M followers → special routing; limits fan-out fan-out cost; trade-off between freshness and cost
3. **Regional latency** — per-region active-active; follower graph partitioned by user location; cross-region fans handled via global sync
4. **Hot/cold data split** — recent feed items (24h) in Redis; old items in S3; tiered storage strategy

---

## 4. API Design

### API Endpoints

#### Publish Post
```
POST /posts
Content-Type: application/json

{
  "author_id": "user:12345",
  "content": "Hello world",     # text (max 280 chars) or reference to image/video
  "tags": ["tech", "startup"],  # optional
  "visibility": "public"        # public | followers-only
}
```

Response:
```json
{
  "post_id": "post:abc123",
  "author_id": "user:12345",
  "created_at": "2024-01-15T10:00:00Z",
  "feed_generation": "fan_out_written"  # or "fan_out_computed_on_read"
}
```

#### Follow/Unfollow
```
POST /follow
Content-Type: application/json

{
  "follower_id": "user:67890",
  "followee_id": "user:12345"
}
```

Response:
```json
{ "status": "ok", "follower_count": 1500, "following_count": 42 }
```

```
POST /unfollow
Content-Type: application/json

{
  "follower_id": "user:67890",
  "followee_id": "user:12345"
}
```

Response: `{ "status": "ok", "unfollowed": true }`

#### Get Feed
```
GET /feed?cursor=post:last_seen&limit=20&region=us-east-1
```
Response:
```json
{
  "feed_items": [
    { "post_id": "post:def456", "author_id": "user:111", "created_at": "2024-01-15T09:55:00Z", "content_summary": "..." },
    { "post_id": "post:ghi789", "author_id": "user:222", "created_at": "2024-01-15T09:50:00Z", "content_summary": "..." }
  ],
  "next_cursor": "post:ghi789",
  "has_more": true
}
```

### Read-Through / Fan-Out (Internal — not public API)
Triggered by Get Feed when fan-out-on-read is configured.

### Authentication / Authorization
- **Poster**: JWT with scope `posts:create`
- **Follower**: JWT with scope `feed:read` — identifies follower, limits to authorized followees
- **Admin**: API key with scope `feed:admin` (configure thresholds, view KPIs)

### Pagination / Filtering
- **Cursor-based**: `cursor=post_id` of last seen item; `limit=20` per page
- **Region filter**: `region=us-east-1` / `eu-west-1` — for multi-region deployments

### Idempotency
- Follow/Unfollow is idempotent — repeated calls produce same state (toggle: follow if unfollowed, unfollow if followed)
- Post publication is idempotent for same (author_id, content) — dedup at source; duplicate post IDs rejected

### Error Handling
| Error Code | Meaning | Retryable |
|------------|---------|-----------|
| 200 | OK | N/A |
| 400 | Invalid post content, invalid follower/followee IDs | No |
| 403 | Cannot follow yourself; blocked by privacy settings | No |
| 429 | Rate limit exceeded (follow/unfollow: 10/min per user) | Yes (back off 1-2s) |
| 429 | Feed generation rate-limited (p99 latency exceeded) | Yes (back off 2-5s) |
| 500 | Internal feed service error | Yes (with exponential backoff) |
| 503 | Feed service unavailable — fallback to cached feed | Yes (use last known good feed) |

---

## 5. Data Model & Database Design

### Core Entities
| Entity | Fields | Type | Store |
|--------|--------|------|-------|
| **Post** | post_id, author_id, content, tags, created_at, visibility, likes, comments | Document | S3 (cold), Redis Hash (recent 24h) |
| **Follow Relationship** | follower_id, followee_id, created_at, is_mutual | Sorted Set | Redis Sorted Set (per user) |
| **Follower Count** | user_id, follower_count, following_count, last_updated | Hash | Redis Hash (with TTL) |
| **Feed Cache** | user_id, post_ids (ordered), last_generated_at, version | List/Set | Redis List (per user; recent 200) |
| **Celebrity Threshold** | user_id, follower_count_threshold, routing_style | Hash | Redis Hash (global) |

### Database Selection
- **Follower graph**: Redis (sub-ms lookups, Sorted Sets for ranking, TTL, pub/sub for real-time updates)
- **Feed cache**: Redis List (per user; recent 200 items) + S3 (old items, > 24h)
- **Post storage**: S3 (durable, cost-effective) + Redis Hash (recent 24h for fast access)
- **Why Redis over alternatives**: Sub-ms follower graph lookups, Sorted Sets for ranking/fan-out, TTL for automatic cleanup, pub/sub for real-time graph changes, proven at scale (Twitter, Instagram)

### Schema Design (Redis Sorted Set, key=followers:{user_id})
```
Follower Graph:
  - Sorted Set: `followers:{user_id}`
  - Members: `followee_id` (the user being followed)
  - Scores: `created_at` (unix epoch, when follow relationship was created)
  - Operations: ZCARD → follower count; ZRANGE → list followers (sorted by join date); ZREM → unfollow
```

### Schema Design (Redis Hash, key=user:{user_id})
```
User Metadata:
  - follower_count: INTEGER (auto-updated via ZCARD on follower graph)
  - following_count: INTEGER (auto-updated via ZCARD on following graph)
  - is_celebrity: BOOLEAN (follower_count > 1M threshold)
  - celebrity_threshold: INTEGER (1000000; configurable per deployment)
  - feed_generation: STRING ("fan_out_written" | "fan_out_on_read")
  - last_feed_gen: INTEGER (unix epoch, when feed last generated)
```

### Schema Design (Redis List, key=feed:{user_id})
```
Feed Cache (recent 200 items):
  - List: `feed:{user_id}`
  - Members: `post_id` values (ordered by generation time, newest first)
  - LPUSH new post_id on fan-out-write; LTrim keep last 200 (or configurable)
  - TTL: 24h (auto-expire old entries; re-generated from source on read-through)
```

### Indexing Strategy
- **Primary key**: Redis key `followers:{user_id}` — native O(1) follower count via ZCARD
- **Secondary**: Redis Hash `user:{user_id}` — follower_count, following_count, is_celebrity flag
- **Feed index**: Redis List `feed:{user_id}` — ordered by generation time; LTrim maintains fixed size (e.g., 200)
- **Post index**: S3 key prefix `posts/2024/01/15/` — chronological listing; Redis Hash for recent 24h

### Partitioning / Sharding
- **Per-region follower graph** — each region owns its follower graphs for users in that region
- **Cross-region followers** — small set; stored in global Redis cluster; fan-out handles via regional primary + global fallback
- **User sharding**: `HASH(user_id) % N` → maps to regional Redis cluster; consistent with follower graph partitioning

### Data Lifecycle
- **Follow relationship**: Permanent until unfollow; no TTL; stored in Redis Sorted Set (persistent with AOF)
- **Feed cache**: TTL 24h (auto-expire; re-generated from source on next read if fan-out-on-read) or kept indefinitely if fan-out-on-written
- **Post storage**: S3 durable (30-day hot, 7-year cold via Glacier); Redis Hash retains recent 24h for fast access
- **Celebrity threshold**: Configurable (default 1M); auto-updated via admin API; triggers routing change

---

## 6. High-Level Architecture

```mermaid
graph TB
    Publisher[Publisher App] -->|POST /posts| LB[Load Balancer]
    LB -->|HTTPS| FeedSvc[Feed Service Instances]
    FeedSvc -->|Write| Redis[Redis Cluster (follower graph + feed cache)]
    FeedSvc -->|Store| S3[S3 (durable post storage)]
    FeedSvc -->|Kafka| EventBus[Event Bus: post events, follow/unfollow]
    Client[Mobile/Web Client] -->|GET /feed| LB
    LB -->|HTTPS| FeedSvc
    Admin[Admin API] -->|Configure thresholds| FeedSvc
    
    style FeedSvc fill:#ff69b4,stroke:#333,stroke-width:2px
    style Redis fill:#90ee90,stroke:#333,stroke-width:2px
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
Rate Limiter Middleware]
        GW2[Gateway Node 2
Rate Limiter Middleware]
        GWN[Gateway Node N
Rate Limiter Middleware]
        HPA[Horizontal Pod Autoscaler
CPU + RPS Metric]
    end

    subgraph RateLimit["Rate Storage (Redis Cluster)"]
        Redis[Redis Cluster
Token Buckets]
    end

    subgraph Config["Rule Management (etcd)"]
        Etcd[etcd/Consul
Rate Limit Rules]
    end

    subgraph Monitoring["Monitoring (AWS)"]
        CW[CloudWatch
Metrics]
        XRay[X-Ray
Tracing]
        Alert[PagerDuty
Alerting]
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

    GW1 --> Redis
    GW2 --> Redis
    GWN --> Redis

    Redis -->|Config| Etcd

    GW1 -->|Metrics| CW
    GW2 -->|Metrics| CW
    GWN -->|Metrics| CW

    CW -->|Alarms| Alert

### Component Responsibilities
- **Feed Service**: Core feed generation (fan-out + ranking), follower graph management, feed cache maintenance, multi-region coordination
- **Redis Cluster**: Stores follower graph (Sorted Sets), feed cache (Lists), user metadata (Hashes), celebrity thresholds
- **S3**: Durable post storage; lifecycle policy: 30-day hot, 7-year cold via Glacier
- **Kafka Event Bus**: Post publication events → fan-out workers; follow/unfollow events → graph update; cross-region sync
- **Load Balancer**: Routes feed requests across service instances; health checks

### Communication Patterns
- **Synchronous**: Client → LB → Feed Service → Redis → Feed response (≤ 2s p99)
- **Asynchronous**: Feed Service → Kafka → Fan-out workers → Redis graph update → feed cache update; Cross-region graph sync (periodic batch); S3 upload → CDN invalidation

### Technology Choices
- **Redis Sorted Sets**: Follower graph with O(log N) add/remove/lookup; ZCARD for follower count; ZRANGE for follower list
- **Kafka**: Topic `feed-events` (partition by user_id region) → fan-out workers consume; at-least-once delivery; consumer groups per region
- **Fan-out strategy**: Fan-out-on-write for normal users (≤ 5K followers); fan-out-on-read for celebrity users (> 1M followers); hybrid approach based on threshold
- **Lua scripting**: Atomic follow/unfollow (update both follower + following graphs, increment counts) in single EVAL

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Publish Post → Fan-Out
1. Publisher sends `POST /posts` → Feed Service stores post in S3 → returns `post_id`
2. Feed Service determines fan-out strategy based on followee's `is_celebrity` flag:
   - **Normal user** (≤ 1M followers): **Fan-out-on-write** — immediately fan-out to all followers' feed caches
   - **Celebrity** (> 1M followers): **Fan-out-on-read** — do NOT update follower feeds immediately; compute on read
3. **Fan-out-on-write** (normal users):
   a. Redis `ZRANGE followers:{followee_id}` → get all follower user IDs
   b. Pipeline: `LPUSH post_id feed:{follower_id}` + `LTrim feed:{follower_id} 0 200` for each follower
   c. Publish Kafka `feed-event` → fan-out workers update follower counts; optional cross-region sync
4. **Fan-out-on-read** (celebrities):
   a. Do NOT update follower feeds immediately (save ~1M writes per celebrity post)
   b. On `GET /feed`, compute feed dynamically:
      - Retrieve follower list from Redis
      - Intersect with user's followee set
      - Fetch recent posts from S3 (last 24h)
      - Apply ranking/ML pipeline (separate service)
      - Return assembled feed (may be slightly slower, ≤ 5s p99 for celebs)
5. **Follow/Unfollow** (real-time graph update):
   a. Lua script atomically: (a) ZADD followers:{followee_id} follower_id, (b) ZADD following:{follower_id} followee_id, (c) HINCR user:{followee_id} follower_count, (d) HINCR user:{follower_id} following_count
   b. Publish Kafka `follow-event` → graph consistency check; cross-region sync

### Concurrency Handling
- **Atomic follow/unfollow** — Lua script ensures all four updates (follower graph both directions, count increments) happen in single Redis EVAL → no partial state
- **Fan-out parallelism** — each follower's feed LPUSH executed in parallel (pipeline); 1000 followers → ~1000 × 0.5ms = 0.5s within 2s budget
- **Celebrity feed computation** — read-on-demand; no write lock; multiple concurrent reads OK (Redis single-threaded)
- **Feed cache TTL collision** — LPUSH + LTrim may race; Redis single-threaded → no corruption; LPUSH newest, LTrim keep 200

### Consistency Model
- **Follow graph** — strong within same Redis cluster (Lua script atomic); eventual across regions (replication lag ~5s)
- **Feed cache** — eventual: fan-out-on-write updates cache within seconds; fan-out-on-read computes on read (always fresh but slower); read-your-writes for follow/unfollow (< 5s via strong graph update)
- **Post visibility** — strong: post written to S3 (durable); cache update best-effort (via Kafka); readers may see delay of 0-5s depending on strategy

### Caching Strategy
- **Feed cache** — Redis List per user (recent 200 items, TTL 24h); auto-expire; re-generated from S3 on read-through if fan-out-on-read
- **Follower graph** — Redis Sorted Sets (persistent, no TTL); auto-update via follow/unfollow API
- **Celebrity threshold** — Redis Hash (global, configurable via admin API, propagated to all instances via Kafka config change)

### Asynchronous Processing
- **Fan-out → cache** — Kafka `feed-events` → fan-out workers → Redis LPUSH → feed cache update (not on critical path for feed read)
- **Graph sync (cross-region)** — periodic batch (every 30s) → reconcile follower graphs across regions; small deltas only
- **Post storage → CDN** — S3 → CloudFront invalidation; not on critical path for feed generation
- **Metrics → monitoring** — Redis → exporter → Pushgateway → Prometheus → Grafana (buffered)

### Failure Scenarios
| Failure | Detection | Recovery |
|---------|-----------|----------|
| **Node crash** | Heartbeat timeout (3× interval = 3s) | Remaining nodes rebalance; fan-out workers re-queue; feed cache eventually consistent |
| **Kafka lag** | Consumer lag > 10s | Scale out consumer groups; increase partition count; backpressure to producer |
| **Redis memory full** | `maxmemory` warning → aggressive LRU eviction; alert admin | Scale out (add shards); increase TTL exemptions; adjust eviction policy |
| **Celebrity fan-out storm** | 1 celebrity post → 1M+ fan-out writes → timeout | Fan-out-on-read for celebrities (default); if fan-out-on-write forced, rate-limit per-second; fallback to read-compute |
| **Cross-region graph drift** | Drift > 5s between regions | Periodic sync job (every 30s) → reconcile deltas; manual override via admin API |

### Bottleneck Analysis
1. **Celebrity fan-out** — 1M+ followers → fan-out-on-write cost prohibitive; chosen fan-out-on-read as default (saves ~1M writes/post); if forced, rate-limit and shard across workers
2. **Feed cache size** — 200 items per user → 20 GB for 100M users; fits in Redis cluster (with eviction); older items in S3 only
3. **Follower graph lookup** — ZRANGE for all followers of celebrity → 1M members → O(log N) per operation; acceptable within 2s; optimize with pageable results (ZRANGE page)
4. **Cross-region sync** — graph drift between regions → periodic batch sync (every 30s); acceptable eventual consistency; manual override for urgent sync

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
| Metric | Single Region | 10-Region Global | Scaling Factor |
|--------|--------------|-----------------|----------------|
| **Daily posts** | 1M | 10M | 10× |
| **Daily feed impressions** | 10B | 100B | 10× |
| **Follower graph edges** | 100M | 1B | 10× |
| **QPS (feed requests)** | 50K | 500K | 10× |
| **Memory per region** | 50 GB | 500 GB | 10× |

**Scaling procedure**: Add new Redis shard → consistent hashing auto-distributes follower graphs; add Feed Service instance → LB redistributes; new region adds independent cluster + Kafka topic partition; global sync job handles inter-region graph reconciliation.

### Load Balancing
- **Client-side**: Consistent hashing on user_id → regional Feed Service instance; or DNS round-robin per region
- **Fan-out parallelism** — each follower's feed LPUSH executed in parallel (pipeline); no central coordinator needed beyond Kafka consumer groups
- **Cross-region request routing** — DNS-based: `feed.us-east-1.example.com` → US East instance; `feed.eu-west-1.example.com` → EU instance

### Fault Tolerance
- **Feed Service instance failure** — LB routes to remaining instances; in-flight feed requests continue on other instances; partial cache inconsistency tolerated (eventual consistency)
- **Redis node failure** — replica promotes; follower graph rebalanced; feed cache eventually consistent (may miss recent items until re-synced)
- **Kafka partition loss** — replic factor 3 → elect new leader; brief unavailability (≤ 30s); fan-out workers re-queue; no data loss
- **Cross-region graph drift** — eventual; periodic sync (every 30s) reconciles; manual override via admin API for urgent sync

### Availability & DR
- **RTO (Recovery Time Objective)** — < 60s (new Feed Service reads Redis state; no data loss; consumer groups resume from offsets)
- **RPO (Recovery Point Objective)** — 
  - Follower graph: ~5s (replication lag); periodic sync ensures drift < 30s
  - Feed cache: ~24h TTL; items lost within window re-generated on read
  - Post storage: 0 (S3 + Kafka replay)
- **Multi-region** — each region independent; inter-region drift expected (≤ 30s); global fallback: if region down, users routed to healthy region; cross-region follower graph available (small set)

### Performance Optimization
- **Lua scripting** — Atomic follow/unfollow (4 Redis HSET/ZADD operations) in single EVAL → 1 round-trip instead of 4
- **Fan-out pipeline** — LPUSH + LTrim for each follower in parallel via Redis pipeline (MULTI/EXEC or multiple async calls); 1000 followers → ~0.5s total
- **Feed cache TTL** — 24h auto-expire; re-generated from S3 on read-through if fan-out-on-read; no manual cleanup needed
- **Follower graph pageable** — ZRANGE with offset/page (e.g., ZRANGE followers:user 0 99) → return 100 followers at a time; avoid full 1M listing
- **Regional sharding** — user_id hash → regional cluster; cross-region followers (small set) → global cluster; reduces per-region load

---

## 9. Security & Data Protection

### Authentication (Optional)
- **Publisher**: JWT with scope `posts:create`
- **Follower**: JWT with scope `feed:read` — identifies user, limits to authorized followees
- **Admin**: API key with scope `feed:admin` (configure thresholds, view KPIs, override routing)

### Authorization (Optional)
- **Follow**: Cannot follow self; cannot follow if blocked by privacy settings; per-user control (private account)
- **Feed**: Authenticated users see their own feed; unauthorized → login wall; no public feed without auth (privacy-first design)
- **Admin**: Can view aggregate KPIs; can override celebrity threshold globally; cannot view individual user feeds without audit

### Data Encryption (Optional)
- **In-transit**: TLS 1.2+ between all parties
- **At-rest**: Redis `ACTIVE EXPIRE` + encrypted volumes on nodes; S3 default encryption; Kafka at-rest encryption
- **Content**: User-generated content (posts) moderated separately; no PII in feed metadata; usernames displayed as display name (not raw handle)

### PII / Sensitive Data
- **No PII in feed metadata** — only user_id, post_id, timestamps, follower counts; display names separate
- **Follower graph** — user_id only; no email, phone, location stored in graph
- **Post content** — moderated separately; filter profanity, hate speech; no personal details in public feed

### Abuse Prevention
- **Follow spam** — max 5K follow/unfollow per day per user; excess throttled with 429; permanent ban for botting
- **Feed manipulation** — rate limit feed requests (50 QPS per user); excess queued or rejected; anomaly detection on feed generation patterns
- **Celebrity threshold gaming** — admin must manually adjust threshold; changes audited; sudden changes flagged (e.g., from 1M to 10K triggers alert)
- **DoS on feed generation** — rate limit per user (10 feed requests/min); CAPTCHA for suspicious patterns; IP temporary ban (1h) for exceeders

### Audit Logging
- **Logged events**: Post publication, follow/unfollow, feed generation, celebrity threshold changes, cross-region graph sync
- **Storage**: Feed Service → Kafka → S3 (immutable, 7-year retention with Glacier deep archive)
- **Access**: Read-only via Athena; alerts on unusual patterns (e.g., sudden spike in follow/unfollow, threshold changes, feed generation anomalies)

---

## 10. Observability & Operations

### Metrics (Prometheus)
| Metric | Type | Description |
|--------|------|-------------|
| `posts_published_total` | Counter | Total posts published (per celebrity/normal) |
| `feed_generations_total` | Counter | Total feed generations (fan-out-written vs fan-out-read) |
| `feed_latency_seconds` | Histogram | Feed generation latency p99 (target ≤ 2s normal, ≤ 5s celebrity) |
| `follower_count` | Gauge | Current follower count per user (per region) |
| `celebrity_status` | Gauge | is_celebrity flag per user (1=celebrity, 0=normal) |
| `fan_out_written_total` | Counter | Fan-out-on-write operations count |
| `fan_out_read_total` | Counter | Fan-out-on-read operations count (on-fee generation) |
| `cross_region_sync_lag` | Gauge | Lag between regional follower graphs (seconds) |
| `kafka_consumer_lag` | Gauge | Consumer lag per partition |

### Logging (Structured JSON)
```json
{"time":"2024-01-15T10:00:00Z","level":"INFO","event":"feed_generated","user_id":"user:123","method":"fan_out_written","latency_seconds":1.2,"post_count":7,"celebrity":false}
```

### Distributed Tracing (OpenTelemetry)
- **Trace context**: W3C TraceContext from client → LB → Feed Service → Redis → S3 → Response
- **Spans**: Post publish span (10-50ms), Fan-out span (100-500ms per follower), Feed generation span (1-3s), Redis lookup span (0.5-2ms), S3 fetch span (5-50ms)
- **Sampling**: 100% for celebrity posts (investigation); 20% for normal posts

### Alerting
| Alert | Condition | Severity |
|-------|-----------|----------|
| `feed_latency_high` | p99 latency > 3s normal / > 5s celebrity for 5 min | warning |
| `celebrity_fanout_storm` | 1 celebrity post triggers > 500K fan-out writes in 1 min | critical |
| `cross_region_drift` | graph lag > 10s between regions for 5 min | warning |
| `kafka_consumer_lag` | lag > 10s per partition for 5 min | warning |
| `follow_spam_detected` | > 5K follow/unfollow per day per user | critical |

### Operational Recovery
1. **Feed Service crash** — LB redistributes → remaining instances handle load; in-flight feed requests continue on other instances; partial cache inconsistency tolerated (eventual consistency; re-generates on next read)
2. **Redis node failure** — replica promotes → follower graph + feed cache available with minor lag (≤ 5s); consumer groups resume from offsets
3. **Kafka lag** — scale out consumer groups; increase partition count; backpressure to producer; fan-out workers re-queue; no data loss (at-least-once)
4. **Cross-region graph drift** — periodic sync job (every 30s) reconciles; manual override via admin API for urgent sync; users see slightly different feeds per region (expected, within 30s lag)

---

## 11. Trade-offs & Design Decisions

| Decision | Chosen | Rejected | Rationale |
|----------|--------|----------|-----------|
| **Fan-out strategy** | Hybrid: fan-out-on-write (normal), fan-out-on-read (celebrity) | Pure fan-out-on-write, pure fan-out-on-read | Hybrid: balances cost (avoid 1M+ writes/celebrity post) with freshness (celebrity feeds computed on read, ≤ 5s latency). Pure write: cost-prohibitive for celebrities. Pure read: too slow for normal users (no pre-computed feed). |
| **Celebrity threshold** | 1M followers (configurable) | 500K, 2M, dynamic per-user | 1M: industry standard (Twitter, Instagram); configurable for per-deployment tuning; 500K too low (over-fan-out), 2M too high (under-fan-out). |
| **Feed cache size** | 200 items per user (TTL 24h) | 50 items, 500 items, no TTL | 200: fits ~150 GB hot storage for 100M users; 50: too few (frequent re-computation); 500: larger memory footprint, diminishing returns. |
| **Consistency model** | Eventual + read-your-writes for follow | Strong consistency everywhere | Eventual + RYW: fits 95% use cases, lower latency; strong everywhere: 2-3× latency, over-engineered for feed use case. |
| **Storage tiering** | Redis (24h hot) + S3 (old) | All in Redis, all in S3, all in specialized KV | Tiered: cost-effective (Redis expensive at scale); all-Redis: cost-prohibitive at 10B impressions; all-S3: too slow for feed generation (disk I/O). |

**Bottlenecks & Limitations**:
- **Celebrity fan-out** — 1M+ followers → fan-out-on-write cost prohibitive; mitigated with fan-out-on-read default; if write path needed, rate-limit and shard across workers
- **Feed cache eviction** — 200 items/user → for power users with > 200 daily posts, older items evicted; re-generated on next read; acceptable trade-off
- **Cross-region graph drift** — eventual consistency; regional graphs may differ by up to 30s; small set of cross-region followers handled via global sync; users in border regions may see slightly different feeds

**Future Improvements**:
- **Adaptive cache size** — ML-predicted cache size based on user's posting frequency; power users get 500 items, casual users get 50
- **Predictive feed pre-warming** — predict which users will read next; pre-compute their feeds during low-traffic periods
- **Dynamic celebrity threshold** — per-user threshold based on engagement patterns; auto-adjust based on follower growth rate
- **Edge-computed feeds** — push feed computation to edge locations (Cloudflare Workers) for < 50ms latency; trade-off: increased complexity, consistency challenges

---

## Interview Summary

### Core Architectural Decisions
1. **Hybrid fan-out strategy** — fan-out-on-write for normal users (≤ 1M followers), fan-out-on-read for celebrities (> 1M followers); balances cost and freshness
2. **Redis Sorted Sets for follower graph** — O(log N) add/remove/lookup; ZCARD for follower count; ZRANGE for follower list; persistent with AOF
3. **Hybrid consistency** — eventual consistency for feed cache; read-your-writes for follow/unfollow (< 5s via strong graph update); strong for post durability (S3)
4. **Redis + S3 tiered storage** — recent 24h feed items in Redis (fast access); old items in S3 (cost-effective); TTL-based auto-transition
5. **1M follower celebrity threshold** — industry standard; configurable; triggers routing change from fan-out-on-write to fan-out-on-read

### Biggest Technical Challenges
1. **Celebrity fan-out storm** — 1M+ followers → fan-out-on-write cost prohibitive; mitigated with fan-out-on-read default; if forced, rate-limit and shard across workers
2. **Cross-region graph drift** — eventual consistency; regional follower graphs may differ by up to 30s; periodic sync job reconciles; acceptable for global product
3. **Feed cache size vs. post volume** — 200 items/user → power users with > 200 daily posts see older items evicted; re-generated on read; trade-off between memory cost and recency

### Key Trade-offs
- **Fan-out strategy** — Hybrid (write for normal, read for celebs) vs. pure write (costly for celebs) or pure read (slow for normals); hybrid chosen for balance
- **Cache size** — 200 items/user vs. 50/500 — 200 chosen as sweet spot fitting ~150 GB hot storage; smaller → frequent re-computation; larger → diminishing memory returns
- **Consistency** — Eventual + RYW vs. strong everywhere — eventual + RYW chosen for latency; strong everywhere 2-3× slower, over-engineered for feed use case

### Potential Follow-up Questions
1. "How would you handle a viral post that suddenly makes a normal user act like a celebrity (follower count spikes overnight)?"
2. "What if the client needs real-time feed (≤ 500ms) — would you pre-compute or optimize the read path?"
3. "How do you handle follow/unfollow consistency when a user deactivates their account?"
4. "Can this design support post filtering (e.g., hide content from specific followers) or is it key-value only?"
5. "What would you change if you were designing for a decentralized / federated social network instead of centralized?"

### Design Rationale
The design prioritizes scalability (10B daily impressions), latency (≤ 2s p99), and operational simplicity (Redis + S3 tiered storage, hybrid fan-out). The hybrid fan-out strategy is the key differentiator: normal users get pre-computed feeds for instant delivery, while celebrities pay the compute cost of on-read generation (acceptable since celebrity posts are fewer and the ~5s latency is tolerable). Redis Sorted Sets provide the right balance of performance and functionality for the follower graph. Tiered storage (Redis + S3) cost-effectively handles the 10B daily impressions without prohibitively expensive all-in-memory deployment. The 1M follower threshold is an industry-standard boundary that triggers the routing change; it's configurable per deployment.