# System Design: Design a News Feed

## 1. Problem Understanding

### Problem Statement
Design a scalable, low-latency news feed system (similar to Facebook, Twitter/X, Instagram, LinkedIn) where users can post content (text, images, videos), follow other users, and view a personalized, ranked feed of posts from accounts they follow. The system must handle billions of users, millions of posts per day, and serve feeds with sub-200ms latency.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What content types are supported? | Text, images, videos, links, polls. Media stored in object storage; feed contains metadata + thumbnails. |
| Is the feed chronological or ranked? | **Ranked** (algorithmic) — relevance score based on recency, engagement, affinity, content type. Pure chronological is a special case. |
| What is the follow model? | Asymmetric (Twitter/Instagram style): User A follows User B without requiring reciprocation. |
| Are there groups/pages/communities? | Out of scope for MVP. Focus on user-to-user follows. |
| Real-time updates? | Near-real-time (seconds to minutes). WebSocket/SSE for live feed updates is a stretch goal. |
| Global or regional? | Global, multi-region active-active for latency and availability. |
| Ads/promoted content? | Out of scope — separate ad-serving pipeline. |

### Scope & Assumptions
- **In Scope**: Post creation, follow/unfollow, home feed (ranked), user timeline (own posts), like/comment/share interactions, pagination, feed refresh.
- **Out of Scope**: Stories/Reels (ephemeral content), Groups/Pages, Marketplace, Ads, Search, Notifications (separate system), Direct Messages, Live streaming, Content moderation pipeline (assumed async).
- **Assumptions**: 
  - Read-heavy workload (100:1 to 1000:1 read:write ratio).
  - Eventual consistency acceptable for feed (seconds of staleness OK).
  - Celebrity problem exists: power-law follower distribution (Pareto: 1% users have 99% followers).
  - Feed length capped at ~1000 most recent ranked items per user (trimmed periodically).

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Regular User** | Creates posts, follows others, views home feed, engages (like/comment/share). |
| **High-Profile User (Celebrity/Influencer)** | Millions of followers; posts fan-out differently (pull model). |
| **System/Background Workers** | Fan-out workers, ranking workers, cache warmers, analytics pipelines. |
| **Content Moderation** | Async review of flagged content (out of band). |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | User creates a post (text, image, video, link) | P0 |
| FR2 | User follows/unfollows another user | P0 |
| FR3 | User views personalized home feed (ranked, paginated) | P0 |
| FR4 | User views own profile timeline (chronological) | P1 |
| FR5 | User likes, comments, shares, bookmarks a post | P1 |
| FR6 | Feed supports infinite scroll / cursor-based pagination | P0 |
| FR7 | Feed refresh pulls new content (pull-to-refresh) | P1 |
| FR8 | Post deletion / edit (soft delete, tombstone) | P2 |
| FR9 | Block/mute user (filter from feed) | P2 |
| FR10 | Feed ranking: recency + engagement + affinity + content type | P0 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Feed latency (p99)** | < 200 ms (cached), < 500 ms (cold) |
| NFR2 | **Post write latency (p99)** | < 500 ms (ack), fan-out async |
| NFR3 | **Availability** | 99.99% (multi-region active-active) |
| NFR4 | **Consistency** | Eventual for feed (seconds); strong for follow graph, post metadata |
| NFR5 | **Durability** | 99.999999999% (11 nines) for post data |
| NFR6 | **Scalability** | 2B MAU, 500M DAU, 1B posts/day, 100B feed reads/day |
| NFR7 | **Fan-out latency** | < 5 min for 99th percentile follower count; < 30 min for celebrities |
| NFR8 | **Data retention** | Feed: 1000 items/user; Posts: 7 years; Interactions: 3 years |

### Out of Scope
- Ad serving, Stories/Reels, Groups/Pages, Search, Notifications, DMs, Live video, Content moderation UI, Analytics dashboards.

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Monthly Active Users (MAU)** | 2 billion | Facebook-scale |
| **Daily Active Users (DAU)** | 500 million | 25% of MAU |
| **Peak Concurrent Users** | 100 million | ~20% DAU at peak hour |
| **Posts per Day** | 1 billion | 2 posts/DAU/day (includes shares) |
| **Feed Reads per Day** | 100 billion | 200 reads/DAU/day (scroll + refresh) |
| **Follows per Day** | 50 million | 0.1 follows/DAU/day |
| **Interactions (like/comment/share) per Day** | 10 billion | 20 interactions/DAU/day |

### Read / Write Ratio
| Operation | QPS (Average) | QPS (Peak 3x) | Ratio |
|-----------|---------------|---------------|-------|
| **Feed Read (GET /feed)** | ~1.16M | ~3.5M | **Read** |
| **Post Write (POST /posts)** | ~11.6K | ~35K | Write |
| **Follow/Unfollow** | ~580 | ~1.7K | Write |
| **Interactions** | ~116K | ~350K | Write |
| **Total Write QPS** | ~128K | ~385K | |
| **Read:Write Ratio** | **~9:1** (feed reads dominate) | **~9:1** | |

> **Key Observation**: Feed reads dominate by 2-3 orders of magnitude. Architecture must optimize for read path (caching, pre-computation, pull-model for celebrities).

### Storage Estimation
| Entity | Daily Volume | Avg Size | Daily Storage | 7-Year Storage |
|--------|--------------|----------|---------------|----------------|
| **Posts (metadata)** | 1B | 500 bytes | 500 GB | ~1.3 PB |
| **Post Media (images/videos)** | 1B | 500 KB (avg) | 500 TB | ~1.3 EB |
| **Feed Entries (precomputed)** | 100B entries/day | 40 bytes | 4 TB | ~10 PB (rolling 1000/user) |
| **Follow Graph** | 50M edges/day | 24 bytes | 1.2 GB | ~3 TB |
| **Interactions** | 10B | 100 bytes | 1 TB | ~2.7 PB |
| **Total (excl. media)** | | | **~5.5 TB/day** | **~14 PB** |
| **Total (incl. media)** | | | **~500 TB/day** | **~1.3 EB** |

> **Key Observation**: Media dominates storage (object storage + CDN). Feed precomputation storage is manageable with 1000-item cap per user.

### Bandwidth Estimation
| Direction | Calculation | Estimate |
|-----------|-------------|----------|
| **Ingress (writes)** | 1B posts × 500 KB media + metadata | ~500 TB/day (~58 GB/s peak) |
| **Egress (feed reads)** | 100B reads × 20 posts × 2 KB (metadata + thumbnail URL) | ~4 PB/day (~460 GB/s peak) |
| **CDN Egress (media)** | 100B reads × 5 media × 100 KB | ~50 PB/day (~5.8 TB/s peak) |

> **Key Observation**: CDN is mandatory for media. Feed metadata egress is significant but cacheable.

### Key Observations Influencing Architecture
1. **Read-heavy (100:1+)** → Precompute feeds, cache aggressively, use pull for celebrities.
2. **Power-law followers** → Hybrid fan-out (push for normal, pull for >100K followers).
3. **Feed latency < 200ms** → Precomputed feeds in Redis sorted sets; merge at read time.
4. **Media storage** → Object storage (S3) + CDN (CloudFront); not in database.
5. **Global scale** → Multi-region active-active; geo-sharding by user region.
6. **Ranking complexity** → Offline/nearline scoring; feed stores ranked post IDs.

---

## 4. API Design

### API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/posts` | Create a new post |
| `GET` | `/api/v1/feed` | Get home feed (ranked, paginated) |
| `GET` | `/api/v1/users/{userId}/posts` | Get user timeline (own posts, chronological) |
| `POST` | `/api/v1/users/{userId}/follow` | Follow a user |
| `DELETE` | `/api/v1/users/{userId}/follow/{targetId}` | Unfollow a user |
| `POST` | `/api/v1/posts/{postId}/like` | Like a post |
| `DELETE` | `/api/v1/posts/{postId}/like` | Unlike a post |
| `POST` | `/api/v1/posts/{postId}/comments` | Add comment |
| `GET` | `/api/v1/posts/{postId}/comments` | Get comments (paginated) |
| `POST` | `/api/v1/posts/{postId}/share` | Share/repost |
| `POST` | `/api/v1/posts/{postId}/bookmark` | Bookmark post |
| `DELETE` | `/api/v1/posts/{postId}` | Delete post (soft) |
| `PATCH` | `/api/v1/posts/{postId}` | Edit post (text only) |

### Request / Response Examples

#### Create Post
```http
POST /api/v1/posts
Authorization: Bearer <JWT>
Content-Type: application/json

{
  "content": "Hello world! 🌍",
  "media_ids": ["media_abc123", "media_def456"],
  "visibility": "public",  // public, followers, only_me
  "location_id": "loc_nyc",
  "tags": ["user_123", "user_456"]
}
```

```json
// Response 201 Created
{
  "post_id": "post_xyz789",
  "user_id": "user_001",
  "content": "Hello world! 🌍",
  "media": [
    {"media_id": "media_abc123", "type": "image", "url": "https://cdn.example.com/media_abc123.jpg", "thumbnail_url": "https://cdn.example.com/media_abc123_thumb.jpg"},
    {"media_id": "media_def456", "type": "video", "url": "https://cdn.example.com/media_def456.mp4", "thumbnail_url": "https://cdn.example.com/media_def456_thumb.jpg"}
  ],
  "visibility": "public",
  "location": {"location_id": "loc_nyc", "name": "New York, NY"},
  "tags": ["user_123", "user_456"],
  "created_at": "2025-01-15T10:30:00Z",
  "rank_score": 0.95
}
```

#### Get Home Feed
```http
GET /api/v1/feed?limit=20&cursor=post_abc123&ranking_version=v2
Authorization: Bearer <JWT>
```

```json
// Response 200 OK
{
  "feed": [
    {
      "post_id": "post_xyz789",
      "author": {"user_id": "user_001", "username": "johndoe", "display_name": "John Doe", "avatar_url": "https://cdn.example.com/avatar_user_001.jpg", "verified": true},
      "content": "Hello world! 🌍",
      "media": [{"media_id": "media_abc123", "type": "image", "url": "https://cdn.example.com/media_abc123.jpg", "thumbnail_url": "https://cdn.example.com/media_abc123_thumb.jpg"}],
      "stats": {"like_count": 1250, "comment_count": 89, "share_count": 45, "view_count": 12000},
      "user_interaction": {"liked": false, "bookmarked": false, "shared": false},
      "created_at": "2025-01-15T10:30:00Z",
      "rank_score": 0.95
    }
  ],
  "next_cursor": "post_def456",
  "has_more": true,
  "ranking_version": "v2",
  "request_id": "req_abc123"
}
```

#### Follow User
```http
POST /api/v1/users/user_001/follow
Authorization: Bearer <JWT>
Content-Type: application/json

{"target_user_id": "user_002"}
```

```json
// Response 200 OK
{
  "follow_id": "follow_abc123",
  "follower_id": "user_001",
  "followee_id": "user_002",
  "status": "following",
  "created_at": "2025-01-15T10:30:00Z"
}
```

### Authentication / Authorization
- **Authentication**: JWT (access token) + refresh token rotation. Issued by Auth Service (OIDC/OAuth2).
- **Authorization**: 
  - Post visibility: `public` (anyone), `followers` (followers only), `only_me` (private).
  - Feed: Only shows posts user is authorized to see (respects blocks, mutes, visibility).
  - Rate limiting: Per-user token bucket (100 req/min for feed, 10 req/min for writes).

### Pagination / Filtering
- **Cursor-based pagination**: `cursor` = last seen `post_id` (ULID, monotonically increasing). 
- **Why not timestamp?**: Multiple posts can share same timestamp → missed items. ULID encodes time + entropy.
- **Parameters**: `limit` (max 50, default 20), `cursor` (opaque string), `ranking_version` (client specifies for A/B testing).
- **Filtering**: `content_type` (text, image, video), `time_range` (last_hour, today, week).

### Idempotency
- **Post creation**: Client generates `idempotency_key` (UUID v4). Server deduplicates on key + user_id (24hr TTL in Redis).
- **Like/Unlike/Share/Bookmark**: Idempotent by design (upsert on unique constraint: user_id + post_id + action_type).
- **Follow/Unfollow**: Idempotent (upsert on unique constraint: follower_id + followee_id).

### Error Handling
| HTTP Code | Error Code | Scenario | Retryable |
|-----------|------------|----------|-----------|
| 400 | `INVALID_REQUEST` | Malformed JSON, missing fields | No |
| 401 | `UNAUTHORIZED` | Invalid/expired token | No (refresh token) |
| 403 | `FORBIDDEN` | Blocked, private account, muted | No |
| 404 | `NOT_FOUND` | Post/user not found | No |
| 409 | `CONFLICT` | Duplicate idempotency key, already following | No |
| 429 | `RATE_LIMITED` | Exceeded quota | Yes (backoff) |
| 500 | `INTERNAL_ERROR` | Unexpected failure | Yes |
| 503 | `SERVICE_UNAVAILABLE` | Downstream dependency down | Yes |

---

## 5. Data Model & Database Design

### Core Entities & Relationships
```
User 1 ─────< Follow >───── 1 User
User 1 ─────< Post >─────── 1 User (author)
Post 1 ─────< Interaction > 1 User (like/comment/share/bookmark)
Post 1 ─────< Media >─────── 1 Post
Post 1 ─────< Comment >───── 1 User
User 1 ─────< Block >─────── 1 User
```

### Database Selection & Justification
| Data | Store | Justification |
|------|-------|---------------|
| **User Profile, Auth** | **PostgreSQL (Aurora)** | Strong consistency, ACID, relational, low write volume |
| **Follow Graph** | **DynamoDB** (or Cassandra) | High write/read, simple key-value (follower_id → followee_id set), massive scale, TTL for inactive |
| **Post Metadata** | **DynamoDB** (partition: user_id, sort: created_at) | High write throughput, time-series access pattern, single-digit ms latency |
| **Feed (Precomputed)** | **ElastiCache Redis (Sorted Sets)** | Sub-ms reads, ranked ordering (score = rank_score), TTL, pipelining |
| **Interactions (Like/Comment/Share)** | **DynamoDB** (partition: post_id, sort: created_at) | High write, append-only, time-series |
| **Comments** | **DynamoDB** (partition: post_id, sort: created_at) | Threaded reads, pagination |
| **Media Metadata** | **PostgreSQL (Aurora)** | Relational, joins with posts, moderate volume |
| **Media Blobs** | **S3** | Cost-effective, durable, CDN origin |
| **Search Index** | **OpenSearch** | Full-text search, ranking signals, analytics |
| **Analytics / ML Features** | **Kinesis → S3 (Iceberg) → Athena/Redshift** | Columnar, cheap analytics, ML feature store |

### Schema Design

#### User (PostgreSQL / Aurora)
```sql
CREATE TABLE users (
    user_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username      VARCHAR(50) UNIQUE NOT NULL,
    display_name  VARCHAR(100),
    bio           TEXT,
    avatar_url    VARCHAR(500),
    verified      BOOLEAN DEFAULT FALSE,
    follower_count BIGINT DEFAULT 0,
    following_count BIGINT DEFAULT 0,
    post_count    BIGINT DEFAULT 0,
    created_at    TIMESTAMPTZ DEFAULT NOW(),
    updated_at    TIMESTAMPTZ DEFAULT NOW(),
    is_active     BOOLEAN DEFAULT TRUE,
    region        VARCHAR(20)  -- for geo-sharding: us-east, eu-west, ap-southeast
);
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_region ON users(region);
```

#### Follow Graph (DynamoDB)
```
Table: follows
PK: follower_id (UUID)
SK: followee_id (UUID)
Attributes: created_at, status (following/blocked/muted)
GSI1: PK=followee_id, SK=follower_id  -- for "who follows me" (follower count)
TTL: 2 years for inactive follows (cleanup)
```
> **Partition Strategy**: Hash on `follower_id` → even distribution. Celebrity followees are hot on GSI1 but read-only (count).

#### Post Metadata (DynamoDB)
```
Table: posts
PK: user_id (UUID)          -- author
SK: created_at (ISO8601) + post_id (ULID)  -- chronological per user
Attributes: 
  post_id (ULID), content, media_ids[], visibility, location_id, tags[],
  like_count, comment_count, share_count, view_count,
  rank_score (float, updated by ranking pipeline),
  status (active/deleted/hidden), created_at, updated_at
GSI1: PK=post_id, SK=user_id  -- lookup by post_id
GSI2: PK=status, SK=created_at  -- moderation queue
TTL: 7 years (auto-archive to S3 Glacier)
```
> **Partition Strategy**: Hash on `user_id` → author's posts co-located. Write-heavy but per-user rate is low.

#### Feed - Precomputed (Redis Sorted Set)
```
Key: feed:{user_id}  (per user)
Type: Sorted Set (ZSET)
Member: post_id (ULID)
Score: rank_score * 1e12 + timestamp_ms  -- composite: primary rank, secondary recency
TTL: 30 days (auto-trim to 1000 entries via background job)
Max Cardinality: 1000 (trim on write via ZREMRANGEBYRANK)
```
> **Why Redis ZSET**: O(log N) insert, O(log N + M) range query by score, native ranking. 1000 entries ≈ 40 KB/user → 500M users = 20 TB (fits in Redis Cluster with sharding).

#### Interactions (DynamoDB)
```
Table: interactions
PK: post_id (ULID)
SK: interaction_id (ULID)  -- user_id#action_type#timestamp
Attributes: user_id, action_type (like/comment/share/bookmark), created_at
GSI1: PK=user_id, SK=created_at  -- user's activity log
TTL: 3 years
```
> **Deduplication**: Unique constraint on (post_id, user_id, action_type) via conditional write.

#### Comments (DynamoDB)
```
Table: comments
PK: post_id (ULID)
SK: comment_id (ULID)  -- parent_comment_id#timestamp for threading
Attributes: user_id, content, parent_comment_id (NULL for top-level), like_count, reply_count, status, created_at
GSI1: PK=user_id, SK=created_at  -- user's comments
TTL: 3 years
```

#### Media Metadata (PostgreSQL / Aurora)
```sql
CREATE TABLE media (
    media_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    post_id       UUID REFERENCES posts(post_id),
    user_id       UUID REFERENCES users(user_id),
    type          VARCHAR(20) NOT NULL,  -- image, video, gif
    s3_key        VARCHAR(500) NOT NULL,
    cdn_url       VARCHAR(500) NOT NULL,
    thumbnail_url VARCHAR(500),
    width         INT,
    height        INT,
    duration_ms   INT,  -- for video
    size_bytes    BIGINT,
    status        VARCHAR(20) DEFAULT 'processing',  -- processing, ready, failed
    created_at    TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_media_post ON media(post_id);
CREATE INDEX idx_media_user ON media(user_id);
```

### Indexing Strategy
| Table | Index | Query Pattern |
|-------|-------|---------------|
| `users` | `(username)` | Login, profile lookup |
| `users` | `(region)` | Geo-sharding, regional queries |
| `follows` | PK `(follower_id, followee_id)` | Get followees for fan-out |
| `follows` | GSI1 `(followee_id, follower_id)` | Follower count, "who follows me" |
| `posts` | PK `(user_id, created_at)` | User timeline (chronological) |
| `posts` | GSI1 `(post_id)` | Post lookup by ID |
| `posts` | GSI2 `(status, created_at)` | Moderation queue |
| `interactions` | PK `(post_id, interaction_id)` | Post interactions (counts, recent) |
| `interactions` | GSI1 `(user_id, created_at)` | User activity log |
| `comments` | PK `(post_id, comment_id)` | Post comments (threaded) |
| `comments` | GSI1 `(user_id, created_at)` | User's comments |

### Partitioning / Sharding
| Layer | Strategy |
|-------|----------|
| **User/Post/Feed** | **Geo-sharding by `user.region`** (us-east, eu-west, ap-southeast, etc.). Each region has independent stack. Cross-region follows handled by async replication. |
| **DynamoDB** | Automatic partitioning by PK hash. `user_id` ensures even distribution (except celebrity reads on GSI1). |
| **Redis Cluster** | Hash slots (16384) distributed across shards. Key = `feed:{user_id}` → hash slot by user_id. |
| **PostgreSQL (Aurora)** | Read replicas per region. Writer in primary region. Global Database for cross-region reads. |
| **OpenSearch** | Index per region + global alias. Shards by `post_id` hash. |

### Data Lifecycle
| Data | Retention | Archival / Deletion |
|------|-----------|---------------------|
| **Feed (Redis)** | Rolling 1000 items / 30 days | Auto-trim on write (ZREMRANGEBYRANK); TTL expiry |
| **Posts (DynamoDB)** | 7 years | TTL → S3 Glacier (Iceberg) for analytics |
| **Interactions** | 3 years | TTL → S3 (Iceberg) |
| **Comments** | 3 years | TTL → S3 (Iceberg) |
| **Follow Graph** | Indefinite | Soft delete (status=blocked); hard delete after 2yr inactivity |
| **Media (S3)** | Indefinite | Lifecycle: Standard → IA (30d) → Glacier (90d) → Deep Archive (365d) |
| **Search Index (OpenSearch)** | 7 years | ILM policy: hot (7d) → warm (90d) → cold (1yr) → delete |

---

## 6. High-Level Architecture

### Architecture Diagram: Generic (Technology-Agnostic)

```mermaid
graph TB
    subgraph Client["Client Layer"]
        Mobile[Mobile App]
        Web[Web Browser]
        API_Client[3rd Party API Clients]
    end

    subgraph Edge["Edge / Ingress"]
        DNS[DNS / Geo-DNS]
        CDN[CDN]
        LB[Load Balancer L7]
        WAF[WAF / Rate Limiter]
        Auth[Auth Gateway JWT Validation]
    end

    subgraph API["API Layer"]
        API_GW[API Gateway]
        Feed_Svc[Feed Service]
        Post_Svc[Post Service]
        Social_Svc[Social Graph Service]
        Interaction_Svc[Interaction Service]
        Media_Svc[Media Service]
    end

    subgraph Async["Async / Event Layer"]
        Kafka[Event Bus Kafka]
        Fanout_W[Fan-out Workers]
        Rank_W[Ranking Workers]
        Media_W[Media Processing Workers]
        Notif_W[Notification Workers]
        Analytics_W[Analytics Workers]
    end

    subgraph Storage["Storage Layer"]
        Redis[(Redis Cluster<br/>Feed Cache ZSET)]
        DynamoDB[(DynamoDB<br/>Posts, Follows, Interactions)]
        PG[(PostgreSQL Aurora<br/>Users, Media Metadata)]
        S3[(Object Storage S3<br/>Media Blobs)]
        OS[(OpenSearch<br/>Search Index)]
        Iceberg[(S3 Iceberg<br/>Data Lake)]
    end

    subgraph ML["ML / Ranking"]
        Feature_Store[Feature Store]
        Rank_Model[Ranking Model v2]
        Candidate_Gen[Candidate Generation]
    end

    %% Client to Edge
    Mobile --> DNS
    Web --> DNS
    API_Client --> DNS
    DNS --> CDN
    CDN --> LB
    LB --> WAF
    WAF --> Auth
    Auth --> API_GW

    %% API Gateway to Services
    API_GW --> Feed_Svc
    API_GW --> Post_Svc
    API_GW --> Social_Svc
    API_GW --> Interaction_Svc
    API_GW --> Media_Svc

    %% Sync flows
    Feed_Svc --> Redis
    Feed_Svc --> DynamoDB
    Feed_Svc --> PG
    Post_Svc --> DynamoDB
    Post_Svc --> Kafka
    Social_Svc --> DynamoDB
    Social_Svc --> Kafka
    Interaction_Svc --> DynamoDB
    Interaction_Svc --> Kafka
    Media_Svc --> PG
    Media_Svc --> S3
    Media_Svc --> Kafka

    %% Async flows
    Kafka --> Fanout_W
    Kafka --> Rank_W
    Kafka --> Media_W
    Kafka --> Notif_W
    Kafka --> Analytics_W

    Fanout_W --> Redis
    Fanout_W --> DynamoDB
    Rank_W --> Redis
    Rank_W --> Feature_Store
    Media_W --> S3
    Media_W --> PG
    Media_W --> CDN
    Analytics_W --> Iceberg
    Analytics_W --> OS

    %% ML
    Feature_Store --> Rank_Model
    Candidate_Gen --> Rank_Model
    Rank_Model --> Rank_W

    %% CDN for media
    CDN --> S3
    Mobile -.-> CDN
    Web -.-> CDN
```

### Architecture Diagram: AWS-Specific

```mermaid
graph TB
    subgraph Client["Client Layer"]
        Mobile[Mobile App iOS/Android]
        Web[Web React/Next.js]
        API_Client[3rd Party Clients]
    end

    subgraph Edge["AWS Edge Network"]
        Route53[Route 53<br/>Latency-based Routing]
        CloudFront[CloudFront CDN<br/>Media + Static Assets]
        WAF[AWS WAF<br/>Rate Rules + Bot Control]
        Shield[AWS Shield Advanced<br/>DDoS Protection]
    end

    subgraph Ingress["Ingress Layer"]
        ALB[Application Load Balancer<br/>Multi-AZ, TLS Termination]
        APIGW[API Gateway REST/HTTP<br/>Auth, Throttling, Caching]
        Cognito[Cognito User Pools<br/>OIDC/JWT + MFA]
    end

    subgraph Compute["Compute Layer (ECS Fargate / Lambda)"]
        Feed_Svc[Feed Service<br/>ECS Fargate Service]
        Post_Svc[Post Service<br/>ECS Fargate Service]
        Social_Svc[Social Graph Service<br/>ECS Fargate Service]
        Interaction_Svc[Interaction Service<br/>ECS Fargate Service]
        Media_Svc[Media Service<br/>Lambda + ECS]
        Fanout_W[Fan-out Workers<br/>Lambda (SQS Trigger)]
        Rank_W[Ranking Workers<br/>ECS Fargate Tasks]
        Media_W[Media Workers<br/>Lambda (S3 Trigger) + ECS]
        Notif_W[Notification Workers<br/>Lambda (EventBridge)]
    end

    subgraph Messaging["Event & Queue Layer"]
        MSK[MSK Kafka<br/>3-AZ, IAM Auth]
        SQS_Fanout[SQS Fan-out Queue<br/>FIFO for ordering]
        SQS_Rank[SQS Ranking Queue]
        SQS_Media[SQS Media Queue]
        EventBridge[EventBridge<br/>Custom Bus]
        SNS[SNS Topics<br/>Push Notifications]
    end

    subgraph Cache["Cache Layer"]
        ElastiCache[ElastiCache Redis Cluster<br/>Cluster Mode, 3-AZ, Multi-AZ]
    end

    subgraph Database["Database Layer"]
        DynamoDB[DynamoDB Global Tables<br/>Multi-Region Active-Active]
        Aurora[Aurora PostgreSQL<br/>Global Database, Read Replicas]
        S3_Data[S3 Standard/IA/Glacier<br/>Media + Data Lake]
        OpenSearch[OpenSearch Service<br/>Multi-AZ, UltraWarm]
    end

    subgraph Analytics["Analytics & ML"]
        Kinesis[Kinesis Data Streams<br/>Real-time Events]
        Firehose[Kinesis Firehose<br/>→ S3 Iceberg]
        Glue[AWS Glue<br/>ETL / Catalog]
        Athena[Athena / Redshift<br/>Query Engine]
        SageMaker[SageMaker<br/>Ranking Model Training]
        FeatureStore[SageMaker Feature Store]
    end

    subgraph Observability["Observability"]
        CloudWatch[CloudWatch Metrics/Logs]
        XRay[X-Ray Distributed Tracing]
        Grafana[Grafana Workspace]
        AlertManager[AlertManager / SNS]
    end

    %% Connections
    Mobile --> Route53
    Web --> Route53
    API_Client --> Route53
    Route53 --> CloudFront
    Route53 --> ALB
    CloudFront --> S3_Data
    ALB --> WAF
    WAF --> Shield
    Shield --> APIGW
    APIGW --> Cognito
    Cognito --> Feed_Svc
    Cognito --> Post_Svc
    Cognito --> Social_Svc
    Cognito --> Interaction_Svc
    Cognito --> Media_Svc

    Feed_Svc --> ElastiCache
    Feed_Svc --> DynamoDB
    Feed_Svc --> Aurora
    Feed_Svc --> OpenSearch

    Post_Svc --> DynamoDB
    Post_Svc --> MSK
    Post_Svc --> S3_Data

    Social_Svc --> DynamoDB
    Social_Svc --> MSK

    Interaction_Svc --> DynamoDB
    Interaction_Svc --> MSK

    Media_Svc --> Aurora
    Media_Svc --> S3_Data
    Media_Svc --> MSK

    MSK --> Fanout_W
    MSK --> Rank_W
    MSK --> Media_W
    MSK --> Notif_W
    MSK --> Kinesis

    Fanout_W --> ElastiCache
    Fanout_W --> DynamoDB
    Fanout_W --> SQS_Fanout

    Rank_W --> ElastiCache
    Rank_W --> FeatureStore
    Rank_W --> SQS_Rank

    Media_W --> S3_Data
    Media_W --> Aurora
    Media_W --> CloudFront

    Notif_W --> SNS
    Notif_W --> EventBridge

    Kinesis --> Firehose
    Firehose --> S3_Data
    S3_Data --> Glue
    Glue --> Athena
    Athena --> SageMaker
    SageMaker --> FeatureStore

    Feed_Svc --> CloudWatch
    Post_Svc --> CloudWatch
    Fanout_W --> CloudWatch
    Rank_W --> CloudWatch
    All_Services -.-> XRay
    CloudWatch --> AlertManager
    AlertManager --> SNS
```

### Component Responsibilities

| Component | Responsibility | Scaling Strategy |
|-----------|----------------|------------------|
| **Route 53** | Geo-DNS, latency-based routing, health checks | Managed |
| **CloudFront** | CDN for media, static assets, edge caching | Managed, 400+ PoPs |
| **WAF/Shield** | Rate limiting, bot control, DDoS protection | Managed |
| **ALB** | L7 load balancing, TLS termination, target groups | Auto-scaling |
| **API Gateway** | Request routing, auth validation, throttling, caching | Managed, 10K RPS default |
| **Cognito** | User auth, JWT issuance, MFA, social login | Managed |
| **Feed Service** | Read path: merge push feed + pull celebrities, paginate, hydrate | ECS Fargate, HPA on CPU/RPS |
| **Post Service** | Write path: validate, persist post, emit event | ECS Fargate, HPA |
| **Social Graph Service** | Follow/unfollow, follower/followee counts, block/mute | ECS Fargate, HPA |
| **Interaction Service** | Like/comment/share/bookmark, counters | ECS Fargate, HPA |
| **Media Service** | Presigned URLs, metadata, processing orchestration | Lambda + ECS |
| **Fan-out Workers** | Push post IDs to follower feeds (normal users) | Lambda (SQS), concurrency 1000+ |
| **Ranking Workers** | Re-score feeds, merge pull candidates, update Redis | ECS Fargate Tasks (batch) |
| **Media Workers** | Transcode, thumbnail, moderation, CDN invalidation | Lambda (S3 trigger) |
| **Notification Workers** | Push (FCM/APNs), email, in-app | Lambda (EventBridge) |
| **ElastiCache Redis** | Feed cache (ZSET), session cache, counters | Cluster mode, 90 shards, read replicas |
| **DynamoDB Global Tables** | Posts, follows, interactions, comments | On-demand, multi-region active-active |
| **Aurora Global DB** | Users, media metadata, relational queries | Writer in primary, readers per region |
| **S3** | Media blobs, data lake (Iceberg), backups | Multi-region replication (CRR) |
| **OpenSearch** | Full-text search, hashtag search, analytics | Multi-AZ, UltraWarm for cold data |
| **MSK Kafka** | Event backbone: post.created, follow.created, interaction.created | 3-AZ, tiered storage, IAM auth |
| **SQS** | Decouple fan-out, ranking, media processing | FIFO for ordering, DLQ |
| **EventBridge** | Event routing, scheduling, SaaS integration | Managed |
| **SageMaker** | Ranking model training, feature store, inference | Managed, async/batch inference |

### Communication Patterns
| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| Client → API | Sync | HTTPS/REST (HTTP/2) | < 100ms |
| Feed Service → Redis | Sync | Redis Protocol (RESP3) | < 5ms |
| Feed Service → DynamoDB | Sync | AWS SDK (HTTP/2) | < 20ms |
| Post Service → Kafka | Async (fire-and-forget) | Kafka Producer | < 10ms ack |
| Fan-out Worker → Redis | Async (batch) | Redis Pipeline | < 50ms/batch |
| Ranking Worker → Redis | Async (batch) | Redis Pipeline | < 100ms/batch |
| Media Worker → S3 | Async | S3 SDK | N/A |
| Inter-service (internal) | Async | Kafka / EventBridge | N/A |
| ML Inference → Ranking | Async (batch) | SageMaker Batch Transform | Minutes |

### Request / Data Flow: Key Workflows

#### 1. Create Post (Write Path)
```
Client → API GW → Post Service → DynamoDB (post metadata) → MSK (post.created)
                                                      ↓
                                              Media Service → S3 (presigned URL)
                                                      ↓
                                              Kafka → Fan-out Workers → Redis (push feeds)
                                                      ↓
                                              Kafka → Ranking Workers → Redis (re-rank)
                                                      ↓
                                              Kafka → Notification Workers → SNS/FCM
                                                      ↓
                                              Kafka → Kinesis → S3 Iceberg (analytics)
```

#### 2. Get Home Feed (Read Path)
```
Client → API GW → Feed Service → Redis ZSET (feed:{user_id}) → Top N by score
                                                      ↓
                                              If celebrity followees: Pull latest from DynamoDB (posts by followee_id)
                                                      ↓
                                              Merge push + pull → Sort by rank_score → Paginate
                                                      ↓
                                              Hydrate: Batch get post metadata (DynamoDB), author info (Aurora), media URLs (S3/CDN)
                                                      ↓
                                              Return JSON
```

#### 3. Follow User
```
Client → API GW → Social Service → DynamoDB (follow edge) → MSK (follow.created)
                                                      ↓
                                              Fan-out Worker: Backfill feed for new follower (last 1000 posts)
                                                      ↓
                                              Update follower/followee counts (DynamoDB atomic counter)
```

#### 4. Like/Comment/Share
```
Client → API GW → Interaction Service → DynamoDB (interaction) → MSK (interaction.created)
                                                      ↓
                                              Update counters on post (DynamoDB atomic increment)
                                                      ↓
                                              Ranking Worker: Boost rank_score for engaged posts
                                                      ↓
                                              Notification Worker: Notify post author
```

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Hybrid Fan-out (Push + Pull)

#### The Celebrity Problem
- **Power-law distribution**: 1% of users have >100K followers; 0.01% have >1M.
- **Push cost**: 1M followers × 1 post = 1M Redis ZADD ops. At 100K ops/sec → 10 seconds. 10 posts/min → queue never drains.
- **Solution**: **Hybrid fan-out** with threshold **T = 100,000 followers** (tunable).

#### Push Path (Followers < T)
1. Post created → `post.created` event to Kafka.
2. Fan-out Worker consumes event, queries `follows` table for followers (paginated).
3. For each follower batch (1000), pipeline `ZADD feed:{follower_id} score post_id`.
4. Trim: `ZREMRANGEBYRANK feed:{follower_id} 0 -1001` (keep top 1000).
5. **Optimization**: Skip inactive users (no feed read in 30 days) — track `last_feed_read_at` in Redis.

#### Pull Path (Followees ≥ T)
1. At read time, Feed Service identifies "celebrity followees" for the requesting user.
2. Queries `posts` table (GSI on `user_id`) for latest 50 posts from each celebrity.
3. Merges with push feed (already in Redis).
4. Re-ranks merged list using ranking model.
5. Caches merged result for 30 seconds (Redis key: `feed_merged:{user_id}:{version}`).

#### Threshold Tuning
| Metric | Value | Action |
|--------|-------|--------|
| Write capacity (Redis ZADD/sec) | 500K | Measure via load test |
| Max acceptable fan-out latency | 5 min | SLA |
| Threshold T | 100K followers | `T = write_capacity * max_latency / safety_factor` |
| Re-evaluation | Daily | Adjust based on p99 fan-out lag |

#### Backfill on Follow
- When user A follows user B:
  - If B is **push** (followers < T): Fan-out worker pushes B's last 100 posts to A's feed.
  - If B is **pull** (followers ≥ T): No backfill needed; pulled at read time.
  - Async via `follow.created` Kafka event → Fan-out Worker.

#### Unfollow / Block / Mute
- **Unfollow**: Remove follow edge. Mark feed entries from followee as "stale" (lazy cleanup on read or background job).
- **Block**: Add block edge. Feed Service filters at read time (check block set in Redis).
- **Mute**: Add mute edge. Feed Service excludes at read time (no notification).

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent post creates** | ULID (time-sortable) ensures unique ordering. DynamoDB conditional write on idempotency key. |
| **Concurrent follow/unfollow** | DynamoDB conditional write (attribute_not_exists / attribute_exists). |
| **Concurrent like/unlike** | DynamoDB atomic counter + conditional write on unique (user_id, post_id, action). |
| **Feed read during fan-out** | Redis ZSET is lock-free. Read sees eventual state. Stale reads acceptable (seconds). |
| **Ranking update during read** | Read uses cached merged feed (30s TTL). Ranking worker updates base push feed; merge refreshes on next read. |

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **Post create** | **Strong** (DynamoDB) | User must see own post immediately. |
| **Follow/Unfollow** | **Strong** (DynamoDB) | Counts must be accurate; block/mute immediate. |
| **Feed read** | **Eventual** (seconds) | Stale feed acceptable; merge pulls latest celebrity posts. |
| **Like/Comment counters** | **Eventual** (async increment) | Approximate counts OK; exact on detail view. |
| **Rank score updates** | **Eventual** (batch, minutes) | Ranking is approximate; refreshed periodically. |
| **Media upload** | **Strong** (S3 + DynamoDB) | Presigned URL → upload → metadata commit. |

### Caching Strategy

| Cache Layer | Key Pattern | TTL | Invalidation | Strategy |
|-------------|-------------|-----|--------------|----------|
| **Feed (Redis ZSET)** | `feed:{user_id}` | 30 days (trim to 1000) | On new post (push), rank update | Write-through (fan-out worker) |
| **Merged Feed** | `feed_merged:{user_id}:v{ranking_version}` | 30 seconds | Auto-expiry | Read-through (Feed Service) |
| **Post Metadata** | `post:{post_id}` | 1 hour | On edit/delete | Cache-aside (Feed Service) |
| **User Profile** | `user:{user_id}` | 1 hour | On profile update | Cache-aside (Feed Service, Social Service) |
| **Followee Set (Celebrities)** | `celebs:{user_id}` | 1 hour | On follow/unfollow celebrity | Cache-aside (Feed Service) |
| **Counters (Like/Comment)** | `counters:{post_id}` | 5 min | On interaction | Write-through (Interaction Service) |
| **Media URLs** | `media:{media_id}` | 24 hours | On reprocess | Cache-aside (Media Service) |
| **CDN (CloudFront)** | `/media/*` | 1 year (immutable) | Cache key includes version | Origin: S3 |

> **Cache Stampede Prevention**: 
> - Use **randomized TTL** (base + random 0-30s).
> - **Single-flight** via Redis SETNX for cache rebuild.
> - **Probabilistic early expiration** (10% requests refresh at 90% TTL).

### Asynchronous Processing

#### Kafka Topics
| Topic | Partitions | Retention | Consumers | Purpose |
|-------|------------|-----------|-----------|---------|
| `post.created` | 100 (by user_id hash) | 7 days | Fan-out, Ranking, Media, Notif, Analytics | Core event |
| `post.updated` | 100 | 7 days | Ranking, Search, Analytics | Edit/delete |
| `follow.created` | 50 (by follower_id) | 7 days | Fan-out (backfill), Counters | Social graph |
| `follow.deleted` | 50 | 7 days | Fan-out (cleanup), Counters | Unfollow/block |
| `interaction.created` | 100 (by post_id) | 7 days | Counters, Ranking, Notif, Analytics | Engagement |
| `media.uploaded` | 20 | 7 days | Media Workers, CDN | Processing |

#### SQS Queues (Decoupling)
| Queue | Type | Trigger | Consumer | DLQ |
|-------|------|---------|----------|-----|
| `fanout-queue` | FIFO | Kafka `post.created` | Lambda Fan-out | `fanout-dlq` |
| `ranking-queue` | Standard | Kafka `post.created`, `interaction.created` | ECS Ranking Tasks | `ranking-dlq` |
| `media-queue` | Standard | S3 `ObjectCreated` | Lambda Media Workers | `media-dlq` |
| `notification-queue` | FIFO | Kafka `interaction.created`, `follow.created` | Lambda Notif | `notif-dlq` |

#### Retry / Dead Letter Policy
- **Max retries**: 3 (exponential backoff: 1s, 5s, 30s).
- **DLQ**: After 3 failures → SQS DLQ → CloudWatch Alarm → PagerDuty.
- **Ordering**: FIFO queues for fan-out (per follower_id) and notifications (per user_id).

### Failure Scenarios & Recovery

| Failure | Detection | Mitigation | Recovery |
|---------|-----------|------------|----------|
| **Redis node failure** | CloudWatch (CPU, memory, replication lag) | ElastiCache Multi-AZ + read replicas; auto-failover | Client retries with exponential backoff; cluster rebalances slots |
| **DynamoDB throttle** | CloudWatch (ThrottledRequests) | On-demand capacity; adaptive retry (SDK built-in) | Backoff + jitter; circuit breaker in service |
| **Kafka broker down** | MSK monitoring (UnderReplicatedPartitions) | ISR (In-Sync Replicas) ≥ 2; acks=all | Producer retries; consumer lag alert |
| **Fan-out worker lag** | Consumer lag metric (CloudWatch) | Scale Lambda concurrency; increase partitions | Catch-up via consumer group rebalance |
| **Celebrity post storm** | Fan-out queue depth > threshold | Priority queue for normal users; rate-limit celebrity posts | Manual intervention: temp increase threshold T |
| **Ranking model bad deploy** | Feed quality metrics (CTR, dwell time) drop | Canary deploy; shadow mode; feature flag rollback | Rollback to previous model version |
| **Region outage** | Route 53 health checks fail | Global Tables (DynamoDB), Aurora Global DB, S3 CRR | DNS failover to healthy region (< 60s) |
| **S3 upload failure** | Media Service error rate | Presigned URL retry (client-side); multipart upload | Client retries; incomplete multipart cleanup (lifecycle) |

### Bottleneck Analysis

| Bottleneck | Cause | Solution |
|------------|-------|----------|
| **Fan-out write amplification** | Celebrity posts → millions of ZADDs | Hybrid model (pull for celebs); batch pipeline (1000 ZADD/pipeline); skip inactive users |
| **Redis memory** | 500M users × 1000 entries × 40 bytes = 20 TB | Cluster mode (90 shards); compression (LZ4 on values); tiered memory (Redis on Flash) |
| **DynamoDB hot partitions** | Celebrity followees (GSI1), viral posts | Global Tables; adaptive capacity; split PK by adding random suffix for ultra-hot keys |
| **Feed read latency (cold)** | Cache miss → DynamoDB + Aurora + merge | Warm cache via predictive pre-fill (ML); read replicas; async hydration |
| **Ranking compute** | Re-scoring 100B feed entries/day | Batch scoring (Spark/Flink); incremental updates; model distillation for speed |
| **Media processing** | Video transcoding CPU | GPU workers (EC2 G5); prioritize by post rank; async pipeline |
| **Search index lag** | OpenSearch indexing throughput | Bulk indexing; dedicated indexing nodes; async CDC from DynamoDB |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
| Layer | Scaling Mechanism |
|-------|-------------------|
| **API Gateway** | Managed, 10K RPS default → request quota increase |
| **ECS Fargate Services** | Target tracking: CPU > 70%, RPS > 1000/task; min/max tasks |
| **Lambda** | Reserved concurrency; provisioned concurrency for latency-critical |
| **ElastiCache Redis** | Cluster mode: add shards (online resharding); read replicas per shard |
| **DynamoDB** | On-demand (pay-per-request) or provisioned with auto-scaling; Global Tables |
| **Aurora** | Read replicas (up to 15); Aurora Serverless v2 for variable load |
| **MSK Kafka** | Add partitions (online); add brokers; tiered storage for retention |
| **OpenSearch** | Add data nodes; UltraWarm for cold indices; ISM policies |
| **S3** | Unlimited; multi-part upload for large files; CRR for multi-region |

### Load Balancing
- **ALB**: Round-robin with least outstanding requests; target group per service.
- **API Gateway**: Regional endpoints; custom domain + CloudFront for edge caching.
- **Client-side**: Retry with jitter; circuit breaker (Hystrix/Resilience4j).
- **Global**: Route 53 latency-based routing + health checks → failover in < 60s.

### Fault Tolerance
| Component | Redundancy | Failover Time | Data Loss |
|-----------|------------|---------------|-----------|
| **API Gateway** | Multi-AZ | < 30s | None (stateless) |
| **ECS Fargate** | Multi-AZ tasks | < 60s (task restart) | None (stateless) |
| **ElastiCache** | Multi-AZ + replicas | < 30s (auto-failover) | None (AOF + replica) |
| **DynamoDB Global Tables** | Multi-region active-active | < 1s (client retry) | None (synchronous replication) |
| **Aurora Global DB** | Primary + 5 secondary regions | < 60s (promote) | < 1s (RPO) |
| **MSK Kafka** | 3-AZ, ISR ≥ 2 | < 30s (leader election) | None (acks=all) |
| **S3** | 3-AZ + CRR | Immediate | None (11 nines) |

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 5 min | Multi-region active-active; automated failover |
| **RPO (Recovery Point Objective)** | < 1 sec | DynamoDB Global Tables, Aurora Global DB, S3 CRR |
| **Backup** | Daily + PITR | DynamoDB PITR (35 days), Aurora snapshots, S3 versioning |
| **Chaos Engineering** | Monthly | AWS Fault Injection Simulator (FIS) |

### Performance Optimization
| Technique | Application |
|-----------|-------------|
| **Connection pooling** | RDS Proxy for Aurora; SDK connection reuse for DynamoDB/Redis |
| **Batch operations** | DynamoDB BatchWriteItem (25 items), Redis Pipeline (1000 cmds) |
| **Async hydration** | Feed Service returns post IDs first; client fetches metadata in parallel |
| **Predictive cache warm** | ML predicts next feed items; pre-populate Redis |
| **Compression** | gzip/br for API responses; LZ4 for Redis values; WebP/AVIF for images |
| **Edge compute** | CloudFront Functions for auth validation, A/B routing |
| **Database indexing** | Covering indexes for common queries; avoid scans |

---

## 9. Security & Data Protection

### Authentication
- **OIDC/OAuth 2.0** via **Amazon Cognito User Pools**.
- **Access Tokens**: JWT (RS256), 15 min expiry, JWKS rotation.
- **Refresh Tokens**: Rotating, 30 day expiry, stored HttpOnly Secure cookie.
- **MFA**: TOTP (authenticator app), SMS (backup), WebAuthn (passkeys).
- **Social Login**: Google, Apple, Facebook (federated identities).

### Authorization
- **Resource-based**: Post visibility (public/followers/only_me) enforced at read time.
- **Relationship-based**: Follow graph, block list, mute list checked at feed assembly.
- **Role-based**: Admin, Moderator, Verified (for API rate limits, features).
- **Attribute-based**: Region, age-gating (COPPA/GDPR), content labels.

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.3 everywhere (ALB, API GW, MSK, ElastiCache, DynamoDB, Aurora, S3) |
| **At Rest (DynamoDB)** | AWS KMS managed keys (SSE-KMS), customer-managed CMK option |
| **At Rest (Aurora)** | AWS KMS, transparent encryption |
| **At Rest (S3)** | SSE-S3 (default) + SSE-KMS for sensitive metadata |
| **At Rest (ElastiCache)** | In-transit TLS + at-rest encryption (KMS) |
| **At Rest (OpenSearch)** | KMS encryption + HTTPS |

### PII / Sensitive Data
| Data | Classification | Handling |
|------|----------------|----------|
| **User PII** (email, phone, IP) | High | Encrypted at rest; access logged; DSR API for deletion |
| **Location** | Medium | Fuzzed for analytics; precise only for features |
| **Messages/DMs** | High | Out of scope (separate system) |
| **Payment** | Critical | Out of scope (separate PCI system) |
| **Biometric (FaceID)** | Critical | Never stored; device-only (WebAuthn) |

### Abuse Prevention
| Vector | Mitigation |
|--------|------------|
| **Bot signups** | reCAPTCHA v3 / hCaptcha; device fingerprinting; rate limit /ip |
| **Spam posts** | Content classifier (ML) at write time; shadow ban; user reporting |
| **Feed scraping** | Rate limiting (100 req/min); cursor pagination (no offset); signed URLs |
| **Follow spam** | Rate limit follows (50/day); reciprocal follow detection; graph analysis |
| **DDoS** | AWS Shield Advanced; WAF rate rules; CloudFront absorption |
| **Credential stuffing** | Breached password detection; MFA enforcement; adaptive auth |

### Audit Logging
- **CloudTrail**: All AWS API calls (management + data events for S3/DynamoDB).
- **Application Logs**: Structured JSON (request_id, user_id, action, resource, outcome) → CloudWatch → OpenSearch.
- **Sensitive Operations**: Post delete, account delete, privacy settings change, admin actions → immutable log (Qldb or S3 Object Lock).
- **Retention**: 7 years (compliance).

---

## 10. Observability & Operations

### Metrics (CloudWatch + Prometheus/Grafana)
| Category | Key Metrics | Alert Threshold |
|----------|-------------|-----------------|
| **Feed Latency** | p50, p95, p99 (GET /feed) | p99 > 500ms for 5m |
| **Feed Availability** | Success rate (2xx / total) | < 99.9% for 5m |
| **Fan-out Lag** | Kafka consumer lag (post.created) | > 100K messages for 10m |
| **Fan-out Latency** | Time from post.created to feed ZADD | p99 > 5 min |
| **Redis Health** | Memory %, CPU, replication lag, evictions | Memory > 80%, lag > 1s |
| **DynamoDB** | ThrottledRequests, ConsumedCapacity, Latency | Throttles > 0 for 5m |
| **Aurora** | CPU, connections, replication lag, storage | CPU > 80%, lag > 30s |
| **Kafka** | UnderReplicatedPartitions, OfflinePartitions, Lag | Any > 0 for 5m |
| **Error Rates** | 5xx by service, 4xx by type | 5xx > 1% for 5m |
| **Business** | DAU, posts/day, engagement rate, CTR | Anomaly detection (ML) |

### Logging
- **Format**: Structured JSON (ECS log driver → CloudWatch Logs).
- **Fields**: `timestamp`, `level`, `service`, `request_id`, `user_id`, `trace_id`, `span_id`, `action`, `duration_ms`, `outcome`, `error_code`.
- **Correlation**: `request_id` (API Gateway) → `trace_id` (X-Ray) → logs.
- **Sampling**: 100% errors/warn; 10% info/debug (tail-based via X-Ray).
- **Retention**: 30 days hot (CloudWatch), 1 year cold (S3).

### Distributed Tracing
- **AWS X-Ray**: Enabled on all services (ECS, Lambda, API GW, DynamoDB, MSK).
- **Propagation**: W3C TraceContext headers (`traceparent`, `tracestate`).
- **Sampling**: 5% requests + 100% errors + 100% high-latency (>1s).
- **Key Spans**: API GW → Feed Service → Redis → DynamoDB → Aurora.

### Alerting
| Alert | Severity | Channel | Runbook |
|-------|----------|---------|---------|
| Feed p99 > 500ms | Critical | PagerDuty + Slack | `runbook-feed-latency` |
| Fan-out lag > 100K | Critical | PagerDuty | `runbook-fanout-lag` |
| Redis memory > 85% | Warning | Slack | `runbook-redis-memory` |
| DynamoDB throttles | Warning | Slack | `runbook-dynamodb-throttle` |
| Kafka under-replicated | Critical | PagerDuty | `runbook-kafka-ur` |
| Region health check fail | Critical | PagerDuty | `runbook-region-failover` |
| Error rate > 1% | Critical | PagerDuty | `runbook-error-spike` |
| DAU drop > 10% | Warning | Slack | `runbook-dau-drop` |

### Operational Recovery
| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **Feed latency spike** | X-Ray trace → identify slow span (Redis? DynamoDB? Hydration?) | Scale service; clear hot keys; failover region |
| **Fan-out stuck** | Kafka consumer lag → check Lambda errors / concurrency | Increase concurrency; reprocess DLQ; manual backfill |
| **Celebrity post storm** | Fan-out queue depth + Redis CPU | Rate-limit celebrity posts; increase threshold T; add shards |
| **Bad ranking deploy** | CTR/dwell time drop in Grafana | Feature flag rollback; canary analysis |
| **Region outage** | Route 53 health check fail → CloudWatch alarms | DNS failover (auto); verify Global Tables sync; monitor lag |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| # | Decision | Rationale | Alternatives Considered |
|---|----------|-----------|-------------------------|
| **1** | **Hybrid fan-out (push + pull)** with threshold T=100K | Balances write amplification (push) vs read latency (pull). Handles celebrity problem. | Pure push (fails at scale), Pure pull (high read latency for normal users), Fan-out on write to Cassandra (still write amplification) |
| **2** | **Redis Sorted Sets for feed cache** | Native ranking (score), O(log N) insert/range, sub-ms latency, TTL, pipelining. | Cassandra (no native ranking, higher latency), DynamoDB (no sorted sets, expensive scans), In-memory heap (not distributed) |
| **3** | **DynamoDB for posts/follows/interactions** | On-demand scaling, single-digit ms, Global Tables for multi-region, TTL, streams for CDC. | Cassandra (operational burden), Aurora (write throughput limit), MongoDB (no Global Tables) |
| **4** | **Geo-sharding by user.region** | Data locality → low latency; blast radius isolation; compliance (GDPR). | Single global cluster (high latency, single blast radius), Sharding by user_id hash (no locality) |
| **5** | **Event-driven async (Kafka + SQS + Lambda)** | Decouples write path from fan-out/ranking; handles bursts; replayability. | Synchronous fan-out (blocks write), Direct service calls (tight coupling), SNS only (no ordering/replay) |
| **6** | **Ranking as async batch + nearline merge** | Heavy ML inference offline; read path merges pre-scored push + fresh pull. | Real-time ranking per request (too slow), Pure chronological (poor engagement) |
| **7** | **ULID for post IDs** | Time-sortable, globally unique, no coordination, encodes timestamp for pagination. | UUID v4 (not sortable), Snowflake (requires coordinator), Auto-increment (sharding issues) |
| **8** | **Cursor pagination with ULID** | No missed/duplicate items; stable sort; works with hybrid merge. | Offset pagination (O(N) scan, unstable), Timestamp cursor (collisions) |
| **9** | **Multi-region active-active (DynamoDB Global Tables, Aurora Global DB)** | < 60s failover; local reads/writes; disaster recovery. | Active-passive (higher RTO/RPO), Single region (no DR) |
| **10** | **Media in S3 + CloudFront, not database** | Cost (100x cheaper), scale, CDN integration, lifecycle policies. | Database BLOBs (expensive, no CDN), EFS (no CDN, latency) |

### Bottlenecks & Limitations
1. **Fan-out write amplification** — Even with hybrid, a viral post from a 500K-follower account (below threshold) causes 500K ZADDs. Mitigation: dynamic threshold, priority queue, rate limiting.
2. **Redis memory at scale** — 20 TB+ for feeds. Mitigation: Redis on Flash (tiered), compression, reduce feed cap, TTL tuning.
3. **Ranking freshness** — Batch scoring means rank_score lags by minutes/hours. Mitigation: nearline scoring (Flink), lightweight online features.
4. **Cross-region consistency** — DynamoDB Global Tables eventual consistency (typically < 1s). Follow graph may briefly diverge. Mitigation: accept for feed; strong consistency for blocks/mutes via local region.
5. **Cold start latency** — Lambda fan-out workers cold start adds ~100ms. Mitigation: Provisioned Concurrency for critical paths.

### Future Improvements
| Area | Improvement |
|------|-------------|
| **Ranking** | Real-time feature store (Feast); online learning; multi-objective (engagement + diversity + fairness). |
| **Feed Diversity** | MMR (Maximal Marginal Relevance) re-ranking; content type balancing; source diversity. |
| **Real-time Updates** | WebSocket/SSE for live feed (new posts push without refresh). |
| **Ephemeral Content** | Stories/Reels pipeline (TTL-based, separate feed). |
| **Federated Feed** | ActivityPub / AT Protocol integration for decentralized social. |
| **Cost Optimization** | S3 Intelligent-Tiering; Graviton-based ECS; Spot instances for batch ranking; Redis tiered memory. |
| **Privacy** | Local differential privacy for analytics; confidential computing (Nitro Enclaves) for ranking. |
| **Accessibility** | Alt-text generation (ML); feed reader optimization; high-contrast media. |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Hybrid Fan-out (Push + Pull)** — Push for normal users (fast reads), pull for celebrities (avoids write storm). Threshold ~100K followers, tuned to write capacity.
2. **Redis Sorted Sets for Precomputed Feeds** — Native ranking via score, O(log N) operations, sub-millisecond latency, supports pagination and trimming.
3. **Event-Driven Async Architecture (Kafka + SQS + Lambda)** — Decouples write path from fan-out, ranking, notifications; enables replay, backpressure handling, independent scaling.
4. **Geo-Sharding + Multi-Region Active-Active** — Data locality for latency, blast radius isolation, < 60s failover via DynamoDB Global Tables and Aurora Global DB.
5. **Ranking as Async Batch + Nearline Merge** — Heavy ML offline; read path merges pre-scored push feed with fresh pull candidates from celebrities.

### Biggest Technical Challenges
1. **Celebrity Fan-out Storm** — Solved by hybrid model + dynamic threshold + priority queues + inactive user skipping.
2. **Feed Freshness vs. Cost** — Eventual consistency (seconds) accepted; ranking updated in batches; pull path fetches latest celebrity posts at read time.
3. **Global Scale with Low Latency** — Geo-sharding + edge caching (CloudFront) + regional stacks + active-active databases.
4. **Ranking at Scale** — Offline batch scoring (Spark/SageMaker) + nearline feature updates (Flink) + lightweight online merge.
5. **Cache Consistency at Scale** — Write-through for push feeds; short TTL (30s) for merged feeds; cache stampede prevention via single-flight + randomized TTL.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Write latency vs. Read latency** | Fast reads (precomputed) | Write path async, eventual feed consistency |
| **Strong vs. Eventual consistency** | Eventual for feed | User may see stale feed for seconds |
| **Storage cost vs. Feed length** | Cap at 1000 items | Older posts not in feed (accessible via profile) |
| **Ranking accuracy vs. Latency** | Batch + nearline | Not real-time personalized ranking |
| **Operational simplicity vs. Control** | Managed services (DynamoDB, MSK, ElastiCache) | Less tuning knobs, vendor lock-in |

### Potential Follow-up Questions
1. **How would you handle "shadow banning" or content demotion?** → Add `visibility_score` to post; ranking worker multiplies rank_score; feed merge respects it.
2. **How to support "Following" tab (chronological) vs "For You" (ranked)?** → Two feed keys: `feed_chrono:{user_id}` (push only, score = timestamp) and `feed_ranked:{user_id}` (hybrid).
3. **How to implement "Close Friends" list?** → Separate follow edge type; fan-out worker pushes to both main feed and close-friends feed (different Redis key).
4. **How to handle feed for new users (cold start)?** → Onboarding: suggest follows → backfill feed from followed accounts; ML-based content-based recommendations until graph builds.
5. **How to migrate from push-only to hybrid?** → Dual-write period: new posts go to both; backfill pull candidates for existing celebrities; switch read path; monitor metrics.
6. **What if Redis fails entirely?** → Fallback: read from DynamoDB (posts by followee_id) + merge in Feed Service; degraded latency but available. Pre-warm on recovery.
7. **How to shard the follow graph for celebrities?** → Celebrity followees are read-heavy on GSI1. Use **read replicas** (DynamoDB Global Tables) + **caching** (Redis `celebs:{user_id}`) + **denormalized follower count** on user table.
8. **How to implement "Why am I seeing this?" transparency?** → Store ranking features per post per user (sampled); expose via API; feature store (SageMaker) for explanation.

---

*Document Version: 1.0*  
*Generated: 2025-01-15*  
*Template: Generic_format.md v1.0*  
*Sources: grokking-system-design (Instagram, Twitter, push-vs-pull-feeds, Kafka), awesome-system-design (news-aggregator, scaling-reads, caching), system-design-primer (Twitter), system-design-explainer (NOTES.md)*