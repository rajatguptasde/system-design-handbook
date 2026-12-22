# System Design: Design Instagram

## 1. Problem Understanding

### Problem Statement
Design a photo and video sharing social media platform (Instagram) where users can upload media, follow other users, view a chronological feed of posts from followed users, view ephemeral stories (24-hour expiry), like and comment on posts, explore content, and send direct messages. The system must handle 500M+ daily active users with low-latency feed loading (<500ms) and media delivery.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What media types are supported? | Photos (JPEG, HEIC) and videos (MP4, MOV) up to 100MB for posts, 50MB for stories |
| Is the feed strictly chronological or ranked? | Chronological for MVP; ranked (ML-based) for Explore and future feed iterations |
| What is the follower graph scale? | Average 300 followers/user; power-law distribution with celebrities having 10M-500M followers |
| Are stories separate from posts? | Yes — stories are ephemeral (24h TTL), full-screen vertical format, separate pipeline |
| Do we support direct messaging? | Yes — 1:1 and group DMs with text, media, and reactions |
| What about live streaming / Reels? | Reels (short-form video) in scope; live streaming out of scope for MVP |
| Multi-region requirements? | Global deployment with <100ms p99 latency for feed/media in major regions |
| Data residency / compliance? | GDPR, CCPA compliance; user data stored in region of origin |

### Scope & Assumptions
**In Scope:**
- User registration, profile management
- Photo/video upload with transcoding (multiple resolutions)
- Follow/unfollow social graph
- Chronological feed with hybrid fan-out (push for normal users, pull for celebrities)
- Stories with 24-hour TTL and viewer tracking
- Likes, comments, saves, shares on posts
- Explore page with recommendation engine
- Direct messaging (text, media, reactions)
- Search (users, hashtags, places)
- Push notifications for interactions
- Media delivery via global CDN

**Out of Scope:**
- Live streaming / IGTV long-form video
- Shopping / commerce features
- AR filters / effects processing
- Ads platform / monetization
- Content moderation pipeline (assumed separate)
- Analytics / insights for creators (separate system)

### Actors / User Roles
| Role | Description |
|------|-------------|
| Regular User | Creates posts, stories; follows others; views feed, explore; likes/comments; DMs |
| Creator / Influencer | High-volume posting; large follower counts; needs analytics (out of scope) |
| Celebrity / Verified Account | Millions of followers; pull-based feed integration; priority support |
| Admin / Moderator | Content review, account actions (out of scope) |
| System Services | Transcoding workers, feed fan-out workers, recommendation batch jobs, notification dispatchers |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | User registration, login, profile management (bio, avatar, privacy settings) | P0 |
| FR2 | Upload photos/videos with caption, location, tags; generate pre-signed URLs for direct-to-S3 upload | P0 |
| FR3 | Media transcoding pipeline: generate multiple resolutions (1080p, 720p, 480p, thumbnail) | P0 |
| FR4 | Follow/unfollow users; maintain social graph | P0 |
| FR5 | Chronological feed of posts from followed users (hybrid fan-out) | P0 |
| FR6 | Stories: upload, 24h TTL, viewer list, chronological/relevance ordering | P0 |
| FR7 | Like, unlike, comment, reply, save, share posts | P0 |
| FR8 | Explore page: personalized content recommendations | P1 |
| FR9 | Search: users, hashtags, places, content | P1 |
| FR10 | Direct messaging: 1:1, groups, text, media, reactions, read receipts | P1 |
| FR11 | Push notifications for likes, comments, follows, mentions, DMs | P1 |
| FR12 | User blocking, reporting, privacy controls (private account, close friends) | P1 |
| FR13 | Hashtag and location pages with recent/top media | P2 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | Feed load latency (p99) | < 500ms |
| NFR2 | Media delivery latency (p99, via CDN) | < 300ms |
| NFR3 | Feed availability | 99.99% |
| NFR4 | Media upload success rate | 99.9% |
| NFR5 | Write availability (post creation) | 99.95% (eventual consistency acceptable) |
| NFR6 | Read scalability | 500M DAU, 100:1 read:write ratio |
| NFR7 | Storage durability | 99.999999999% (11 9's) for media |
| NFR8 | Story TTL enforcement | Automatic expiry within 1 hour of 24h mark |
| NFR9 | Multi-region latency | < 100ms p99 in home region |
| NFR10 | RPO / RTO for user data | RPO < 1min, RTO < 15min |
| NFR11 | GDPR/CCPA compliance | Right to deletion, data portability |

### Out of Scope
- Live streaming, IGTV, Reels remix/collab features
- Ads serving, bidding, attribution
- AR filters, face effects, real-time video processing
- Creator monetization (badges, gifts, subscriptions)
- Advanced analytics dashboard for creators
- Content moderation ML pipeline (assumed separate service)
- Cross-posting to Facebook/Threads

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Total Registered Users | 2.5B | Public MAU ~2B; registered higher |
| Daily Active Users (DAU) | 500M | Industry reports |
| Peak DAU (events, holidays) | 750M | 1.5x average |
| Average Followers per User | 300 | Power-law: median ~150, mean ~300 |
| Celebrity Threshold | 100K followers | Above this: pull-based feed |
| Celebrities (>100K followers) | ~2M users | ~0.4% of DAU |
| Mega-celebrities (>10M followers) | ~50K users | Top 0.01% |

### Read / Write Ratio
| Operation | Daily Volume | QPS (avg) | QPS (peak 2x) | Ratio |
|-----------|-------------|-----------|---------------|-------|
| Feed reads (home) | 500M users × 20 sessions = 10B | 115,740 | 231,480 | 100:1 |
| Explore reads | 500M × 5 = 2.5B | 28,935 | 57,870 | |
| Story views | 500M × 50 = 25B | 289,350 | 578,700 | |
| Post creates | 2M posts/day | 23 | 46 | |
| Story creates | 100M stories/day | 1,157 | 2,314 | |
| Likes | 2B likes/day | 23,148 | 46,296 | |
| Comments | 200M comments/day | 2,315 | 4,630 | |
| Follows | 50M follows/day | 579 | 1,158 | |
| DMs sent | 1B messages/day | 11,574 | 23,148 | |
| Search queries | 500M × 3 = 1.5B | 17,361 | 34,722 | |

**Key Observation:** Read-heavy system (100:1+). Feed and stories dominate read traffic. Write path must handle celebrity fan-out spikes.

### Storage Estimation
| Data Type | Daily Growth | 1-Year Total | 5-Year Total | Notes |
|-----------|-------------|--------------|--------------|-------|
| Post metadata (PostgreSQL) | 2M × 1KB = 2 GB | 730 GB | 3.6 TB | Sharded by user_id |
| Story metadata (Cassandra) | 100M × 500B = 50 GB | 18 TB | 90 TB | TTL 24h; actual steady-state ~50 GB |
| Media files — Photos (S3) | 1.5M × 5MB (avg 3 renditions) = 7.5 TB | 2.7 PB | 13.5 PB | Original + 3 renditions + thumbnail |
| Media files — Videos (S3) | 0.5M × 50MB (avg 4 renditions) = 25 TB | 9 PB | 45 PB | 1080p, 720p, 480p, 360p |
| **Total Media (S3)** | **~32.5 TB/day** | **~12 PB/yr** | **~58 PB** | Dominates storage cost |
| Feed cache (Redis) | 500M users × 500 posts × 100B = 25 TB | — | — | Hot 20% = 5 TB in memory |
| Social graph (Cassandra) | 50M follows/day × 200B = 10 GB | 3.6 TB | 18 TB | Bidirectional edges |
| Likes/Comments (Cassandra) | 2.2B × 200B = 440 GB | 160 TB | 800 TB | Partitioned by post_id |
| Search index (OpenSearch) | 2M posts × 2KB = 4 GB | 1.4 TB | 7 TB | Incremental updates |
| DM messages (Cassandra) | 1B × 500B = 500 GB | 180 TB | 900 TB | Partitioned by conversation_id |

**Key Observations:**
- Media storage (S3) is the dominant cost (~$1.5M/month at $0.023/GB for 58 PB)
- Feed cache must hold ~500 post IDs per user; 500M users × 500 × 8 bytes = 2 TB raw, ~5 TB with overhead
- Story metadata is ephemeral; steady-state storage bounded by 24h window
- Social graph grows quadratically but sparse; Cassandra wide rows efficient

### Bandwidth Estimation
| Direction | Calculation | Avg Bandwidth | Peak (2x) |
|-----------|-------------|---------------|-----------|
| **Ingress (Uploads)** | 32.5 TB/day | 3.0 Gbps | 6.0 Gbps |
| **Egress (Feed/Stories)** | 500M users × 20 feeds × 500 posts × 50KB (thumbnails) = 250 TB/day | 23 Gbps | 46 Gbps |
| **Egress (Media CDN)** | 500M × 50 stories × 2MB + 10B feed media × 200KB = 2.1 PB/day | 194 Gbps | 388 Gbps |
| **Inter-service** | Fan-out, transcoding, indexing | 50 Gbps | 100 Gbps |

**Key Observations:**
- CDN egress dominates bandwidth cost (~$15M/month at $0.02/GB for 2 PB)
- Upload bandwidth manageable with pre-signed URLs direct to S3
- Feed thumbnail delivery can use WebP/AVIF for 30-50% savings

---

## 4. API Design

### API Endpoints

#### Authentication & Profile
```
POST   /api/v1/auth/register           # Register new user
POST   /api/v1/auth/login              # Login, returns JWT + refresh token
POST   /api/v1/auth/refresh            # Refresh access token
GET    /api/v1/users/me                # Get current user profile
PATCH  /api/v1/users/me                # Update profile (bio, avatar, privacy)
GET    /api/v1/users/{user_id}         # Get public profile
```

#### Posts
```
POST   /api/v1/posts                   # Create post (returns post_id + upload_urls[])
PUT    /api/v1/posts/{post_id}/media   # Direct upload to pre-signed S3 URL (multipart)
GET    /api/v1/posts/{post_id}         # Get post details
DELETE /api/v1/posts/{post_id}         # Delete own post
GET    /api/v1/posts/{post_id}/likes   # Paginated likers
GET    /api/v1/posts/{post_id}/comments # Paginated comments
POST   /api/v1/posts/{post_id}/like    # Like a post
DELETE /api/v1/posts/{post_id}/like    # Unlike a post
POST   /api/v1/posts/{post_id}/save    # Save post to collections
DELETE /api/v1/posts/{post_id}/save    # Unsave post
POST   /api/v1/posts/{post_id}/share   # Share to DM or story
```

#### Feed
```
GET    /api/v1/feed                    # Home feed (paginated, cursor-based)
GET    /api/v1/feed/reels              # Reels feed (separate ranking)
GET    /api/v1/explore                 # Explore page (personalized)
GET    /api/v1/explore/topics/{topic}  # Topic-based explore
```

#### Stories
```
POST   /api/v1/stories                 # Create story (returns upload_urls[])
PUT    /api/v1/stories/{story_id}/media # Direct upload to pre-signed S3 URL
GET    /api/v1/stories/tray            # Story tray: stories from followed users
GET    /api/v1/stories/{story_id}      # View single story
GET    /api/v1/stories/{story_id}/viewers # List viewers (owner only)
DELETE /api/v1/stories/{story_id}      # Delete own story
POST   /api/v1/stories/{story_id}/reactions # React to story (emoji)
```

#### Social Graph
```
POST   /api/v1/follows                 # Follow user (body: {target_user_id})
DELETE /api/v1/follows/{target_user_id} # Unfollow user
GET    /api/v1/users/{user_id}/followers # Paginated followers
GET    /api/v1/users/{user_id}/following # Paginated following
GET    /api/v1/users/{user_id}/close-friends # Close friends list
POST   /api/v1/users/{user_id}/close-friends # Add to close friends
DELETE /api/v1/users/{user_id}/close-friends/{target_id} # Remove from close friends
POST   /api/v1/blocks                  # Block user
DELETE /api/v1/blocks/{target_user_id} # Unblock user
```

#### Comments
```
POST   /api/v1/comments                # Create comment (body: {post_id, text, reply_to_id?})
GET    /api/v1/comments/{comment_id}/replies # Paginated replies
PATCH  /api/v1/comments/{comment_id}   # Edit comment
DELETE /api/v1/comments/{comment_id}   # Delete comment
POST   /api/v1/comments/{comment_id}/like # Like comment
```

#### Direct Messages
```
GET    /api/v1/conversations           # List conversations (paginated)
POST   /api/v1/conversations           # Create conversation (body: {participant_ids[], name?})
GET    /api/v1/conversations/{conv_id}/messages # Paginated messages
POST   /api/v1/conversations/{conv_id}/messages # Send message
PATCH  /api/v1/messages/{msg_id}       # Edit message (short window)
DELETE /api/v1/messages/{msg_id}       # Delete message (unsend)
POST   /api/v1/messages/{msg_id}/reactions # React to message
POST   /api/v1/conversations/{conv_id}/read # Mark as read
```

#### Search
```
GET    /api/v1/search/users?q={query}  # User search
GET    /api/v1/search/hashtags?q={query} # Hashtag search
GET    /api/v1/search/places?q={query} # Place search
GET    /api/v1/search/posts?q={query}  # Content search (Explore integration)
```

#### Notifications
```
GET    /api/v1/notifications           # Paginated notifications
PATCH  /api/v1/notifications/{notif_id}/read # Mark read
POST   /api/v1/push/token              # Register push token (FCM/APNs)
```

### Request / Response Examples

**Create Post:**
```json
// POST /api/v1/posts
Request:
{
  "caption": "Sunset at the beach 🌅",
  "location_id": "place_12345",
  "tagged_user_ids": ["user_678", "user_901"],
  "media": [
    {"type": "photo", "mime_type": "image/jpeg", "size_bytes": 2048576},
    {"type": "video", "mime_type": "video/mp4", "size_bytes": 15728640}
  ],
  "is_reel": false,
  "close_friends_only": false
}

Response (201):
{
  "post_id": "post_abc123",
  "upload_urls": [
    {"media_index": 0, "url": "https://s3.amazonaws.com/bucket/...", "fields": {...}},
    {"media_index": 1, "url": "https://s3.amazonaws.com/bucket/...", "fields": {...}}
  ],
  "expires_in": 3600
}
```

**Get Feed:**
```json
// GET /api/v1/feed?limit=20&cursor=eyJvZmZzZXQiOjIwfQ==
Response (200):
{
  "posts": [
    {
      "post_id": "post_abc123",
      "user": {"user_id": "user_678", "username": "johndoe", "avatar_url": "..."},
      "media": [
        {"type": "photo", "urls": {"thumbnail": "...", "standard": "...", "original": "..."}, "width": 1080, "height": 1350}
      ],
      "caption": "Sunset at the beach 🌅",
      "location": {"id": "place_12345", "name": "Santa Monica Beach"},
      "likes_count": 1245,
      "comments_count": 89,
      "has_liked": false,
      "has_saved": false,
      "created_at": "2024-01-15T18:30:00Z"
    }
  ],
  "next_cursor": "eyJvZmZzZXQiOjQwfQ=="
}
```

**Story Tray:**
```json
// GET /api/v1/stories/tray
Response (200):
{
  "tray": [
    {
      "user_id": "user_678",
      "username": "johndoe",
      "avatar_url": "...",
      "has_unviewed": true,
      "stories": [
        {"story_id": "story_xyz", "media_url": "...", "type": "photo", "created_at": "..."},
        {"story_id": "story_xyz2", "media_url": "...", "type": "video", "created_at": "..."}
      ]
    }
  ]
}
```

### Authentication / Authorization
- **Authentication:** JWT access tokens (15min TTL) + refresh tokens (30 days) stored in HttpOnly cookies
- **Authorization:** Resource-based (post owner can delete; private account requires follow approval)
- **Rate Limiting:** Token bucket per user (API Gateway): 100 req/min for reads, 20 req/min for writes
- **Scopes:** `profile:read`, `profile:write`, `posts:read`, `posts:write`, `stories:read`, `stories:write`, `dm:read`, `dm:write`, `graph:read`, `graph:write`

### Pagination / Filtering
- **Cursor-based pagination** for all list endpoints (opaque base64-encoded cursor)
- **Feed:** `limit` (max 50), `cursor`, `since_id` (for pull-to-refresh)
- **Comments:** `limit` (max 50), `cursor`, `order=chronological|top`
- **Search:** `q` (query), `limit` (max 20), `cursor`, `type=users|hashtags|places|posts`

### Idempotency
- **Post creation:** Client generates `idempotency_key` (UUID); server deduplicates within 24h
- **Like/Unlike:** Idempotent by design (upsert on unique (user_id, post_id))
- **Follow/Unfollow:** Idempotent (upsert on unique (follower_id, followed_id))
- **DM send:** Client-generated `client_message_id`; server deduplicates per conversation
- **Media upload:** Pre-signed URLs are single-use; multipart upload supports resume

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| 400 | Invalid request body, missing fields | No |
| 401 | Invalid/expired token | No (refresh token) |
| 403 | Private account, blocked, unauthorized | No |
| 404 | Resource not found | No |
| 409 | Conflict (duplicate follow, already liked) | No |
| 413 | Media too large | No |
| 429 | Rate limited | Yes (exponential backoff) |
| 500 | Internal server error | Yes |
| 503 | Service unavailable (transcoding queue full) | Yes |
| 504 | Gateway timeout (feed fan-out slow) | Yes |

---

## 5. Data Model & Database Design

### Core Entities & Relationships
```
User 1───∞ Post ∞───1 Media (1 post = 1-N media items)
User ∞───∞ User (Follow: follower_id, followed_id)
User 1───∞ Story (TTL 24h)
Post 1───∞ Comment (threaded: reply_to_comment_id)
User 1───∞ Like (on Post, Comment, Story)
User 1───∞ Save (post collections)
User ∞───∞ Conversation (DM participants)
Conversation 1───∞ Message
User 1───∞ Notification
Hashtag 1───∞ Post (many-to-many via PostHashtag)
Place 1───∞ Post (location tag)
```

### Database Selection & Justification

| Data Type | Store | Justification |
|-----------|-------|---------------|
| **User profiles, auth, settings** | **PostgreSQL (Aurora)** | ACID for account integrity; relational for profile metadata; low write volume |
| **Post metadata** | **PostgreSQL (Aurora, sharded by user_id)** | Structured metadata; transactional create; joins with user; sharding by owner |
| **Social graph (follows)** | **Cassandra** | High write throughput; wide rows for follower/following lists; partition by user_id; eventual consistency acceptable |
| **Feed (precomputed timelines)** | **Redis Cluster (sorted sets)** | Sub-millisecond reads; ZSET by score=timestamp; TTL for trimming; sharded by user_id |
| **Stories metadata + viewer tracking** | **Cassandra** | High write volume (100M/day); TTL support; partition by user_id; wide rows for viewer list |
| **Likes, Comments, Saves** | **Cassandra** | High write volume; partition by post_id (comments/likes) or user_id (saves); counter support |
| **Direct Messages** | **Cassandra** | Partition by conversation_id; clustering by timestamp; high write/read; TTL for ephemeral mode |
| **Media metadata (S3 pointers, renditions)** | **PostgreSQL (Aurora)** | Relational link to posts/stories; transactional updates after transcoding |
| **Search index (users, hashtags, places, posts)** | **OpenSearch** | Full-text, fuzzy, geo search; near-real-time indexing via CDC |
| **Recommendation features / embeddings** | **Redis + S3 (Parquet)** | Feature store for ML; offline batch writes, online low-latency reads |
| **Analytics / Data Warehouse** | **Redshift / Snowflake** | Batch ETL from Kafka; not serving path |
| **Blob storage (photos, videos)** | **S3 (Standard + Intelligent-Tiering)** | Durability, cost, CDN integration; lifecycle to Glacier for old originals |

### Schema Design

#### PostgreSQL: Users & Posts (Sharded by user_id)
```sql
-- users table (per shard)
CREATE TABLE users (
    user_id       BIGINT PRIMARY KEY,        -- Snowflake ID
    username      VARCHAR(30) UNIQUE NOT NULL,
    email         VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    full_name     VARCHAR(100),
    bio           TEXT,
    avatar_url    VARCHAR(500),
    is_private    BOOLEAN DEFAULT FALSE,
    is_verified   BOOLEAN DEFAULT FALSE,
    follower_count    BIGINT DEFAULT 0,
    following_count   BIGINT DEFAULT 0,
    post_count        BIGINT DEFAULT 0,
    created_at    TIMESTAMPTZ DEFAULT NOW(),
    updated_at    TIMESTAMPTZ DEFAULT NOW()
);

-- posts table (per shard, partitioned by user_id)
CREATE TABLE posts (
    post_id       BIGINT PRIMARY KEY,        -- Snowflake ID
    user_id       BIGINT NOT NULL,           -- Shard key
    caption       TEXT,
    location_id   BIGINT,                    -- FK to places
    is_reel       BOOLEAN DEFAULT FALSE,
    close_friends_only BOOLEAN DEFAULT FALSE,
    like_count    BIGINT DEFAULT 0,
    comment_count BIGINT DEFAULT 0,
    save_count    BIGINT DEFAULT 0,
    share_count   BIGINT DEFAULT 0,
    created_at    TIMESTAMPTZ DEFAULT NOW(),
    updated_at    TIMESTAMPTZ DEFAULT NOW()
) PARTITION BY HASH (user_id);

-- post_media table
CREATE TABLE post_media (
    media_id      BIGINT PRIMARY KEY,
    post_id       BIGINT NOT NULL REFERENCES posts(post_id),
    media_index   SMALLINT NOT NULL,         -- 0, 1, 2... for carousel
    media_type    VARCHAR(10) NOT NULL,      -- 'photo' | 'video'
    mime_type     VARCHAR(50) NOT NULL,
    width         INT NOT NULL,
    height        INT NOT NULL,
    duration_ms   INT,                       -- for video
    s3_key_original   VARCHAR(500) NOT NULL,
    s3_key_1080p    VARCHAR(500),
    s3_key_720p     VARCHAR(500),
    s3_key_480p     VARCHAR(500),
    s3_key_thumb    VARCHAR(500) NOT NULL,
    transcoding_status VARCHAR(20) DEFAULT 'pending', -- pending, processing, done, failed
    created_at    TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_posts_user_created ON posts (user_id, created_at DESC);
CREATE INDEX idx_post_media_post ON post_media (post_id, media_index);
```

#### Cassandra: Social Graph, Feed, Stories, Interactions
```cql
-- Followers: partition by followed_id, clustering by followed_at
CREATE TABLE followers (
    followed_id   BIGINT,
    follower_id   BIGINT,
    followed_at   TIMESTAMP,
    PRIMARY KEY (followed_id, followed_at, follower_id)
) WITH CLUSTERING ORDER BY (followed_at DESC)
  AND default_time_to_live = 0
  AND compaction = {'class': 'TimeWindowCompactionStrategy'};

-- Following: partition by follower_id
CREATE TABLE following (
    follower_id   BIGINT,
    followed_id   BIGINT,
    followed_at   TIMESTAMP,
    PRIMARY KEY (follower_id, followed_at, followed_id)
) WITH CLUSTERING ORDER BY (followed_at DESC);

-- Feed (precomputed timeline): Redis sorted set, but backup in Cassandra for recovery
CREATE TABLE user_feed (
    user_id       BIGINT,
    post_id       BIGINT,
    posted_at     TIMESTAMP,
    source_type   TEXT,           -- 'push' | 'pull' | 'ad'
    source_user_id BIGINT,        -- for pull: celebrity user_id
    PRIMARY KEY (user_id, posted_at, post_id)
) WITH CLUSTERING ORDER BY (posted_at DESC)
  AND compaction = {'class': 'TimeWindowCompactionStrategy'}
  AND default_time_to_live = 2592000;  -- 30 days TTL

-- Stories metadata
CREATE TABLE stories (
    user_id       BIGINT,
    story_id      BIGINT,
    media_type    TEXT,           -- 'photo' | 'video'
    media_urls    MAP<TEXT, TEXT>, -- rendition -> s3_key
    caption       TEXT,
    location_id   BIGINT,
    is_close_friends BOOLEAN DEFAULT FALSE,
    viewer_count  COUNTER,
    created_at    TIMESTAMP,
    expires_at    TIMESTAMP,
    PRIMARY KEY (user_id, created_at, story_id)
) WITH CLUSTERING ORDER BY (created_at DESC)
  AND default_time_to_live = 86400;  -- 24h TTL

-- Story viewers (wide row per story)
CREATE TABLE story_viewers (
    story_id      BIGINT,
    viewer_id     BIGINT,
    viewed_at     TIMESTAMP,
    PRIMARY KEY (story_id, viewed_at, viewer_id)
) WITH CLUSTERING ORDER BY (viewed_at DESC)
  AND default_time_to_live = 86400;

-- Likes on posts (counter + user list for "who liked")
CREATE TABLE post_likes (
    post_id       BIGINT,
    user_id       BIGINT,
    liked_at      TIMESTAMP,
    PRIMARY KEY (post_id, user_id)
) WITH CLUSTERING ORDER BY (liked_at DESC);

CREATE TABLE post_like_counts (
    post_id       BIGINT PRIMARY KEY,
    count         COUNTER
);

-- Comments (partition by post_id, cluster by time)
CREATE TABLE comments (
    post_id       BIGINT,
    comment_id    TIMEUUID,        -- time-based UUID for ordering
    user_id       BIGINT,
    text          TEXT,
    reply_to_comment_id TIMEUUID,  -- null for top-level
    like_count    COUNTER,
    created_at    TIMESTAMP,
    PRIMARY KEY (post_id, created_at, comment_id)
) WITH CLUSTERING ORDER BY (created_at ASC);

-- Saves (user's saved posts)
CREATE TABLE user_saves (
    user_id       BIGINT,
    post_id       BIGINT,
    collection_id BIGINT,          -- 0 = default collection
    saved_at      TIMESTAMP,
    PRIMARY KEY (user_id, saved_at, post_id)
) WITH CLUSTERING ORDER BY (saved_at DESC);

-- Direct Messages
CREATE TABLE conversations (
    conversation_id BIGINT PRIMARY KEY,
    type            TEXT,          -- 'dm' | 'group'
    name            TEXT,          -- for groups
    created_by      BIGINT,
    created_at      TIMESTAMP,
    updated_at      TIMESTAMP
);

CREATE TABLE conversation_participants (
    conversation_id BIGINT,
    user_id         BIGINT,
    joined_at       TIMESTAMP,
    left_at         TIMESTAMP,
    PRIMARY KEY (conversation_id, user_id)
);

CREATE TABLE messages (
    conversation_id BIGINT,
    message_id      TIMEUUID,
    sender_id       BIGINT,
    content_type    TEXT,          -- 'text' | 'photo' | 'video' | 'voice' | 'reaction'
    content         TEXT,          -- text or media reference
    reply_to_message_id TIMEUUID,
    created_at      TIMESTAMP,
    PRIMARY KEY (conversation_id, created_at, message_id)
) WITH CLUSTERING ORDER BY (created_at ASC)
  AND default_time_to_live = 0;  -- or 24h for vanish mode

CREATE TABLE message_read_receipts (
    conversation_id BIGINT,
    user_id         BIGINT,
    last_read_message_id TIMEUUID,
    read_at         TIMESTAMP,
    PRIMARY KEY (conversation_id, user_id)
);
```

#### Redis: Feed Cache, Session, Rate Limiting, Counters
```redis
# Feed: Sorted Set per user (key: feed:{user_id})
# ZADD feed:{user_id} {posted_at_timestamp} {post_id}
# ZRANGE feed:{user_id} 0 19 REV  -- latest 20
# LTRIM via ZREMRANGEBYRANK to keep last 1000

# Story Tray: Sorted Set per user (key: story_tray:{user_id})
# ZADD story_tray:{user_id} {story_created_at} "{story_user_id}:{story_id}"
# TTL: 24h

# Hot counters (like counts, view counts) for write-back
# INCR like_count:{post_id}  -- async flush to Cassandra

# Rate limiting: Token bucket per user per endpoint
# KEY: ratelimit:{user_id}:{endpoint}
# VALUE: {tokens, last_refill}

# Session store: session:{session_id} -> {user_id, scopes, expiry}
# TTL: 30 days

# Push notification tokens: push_tokens:{user_id} -> SET of {platform:token}
```

#### OpenSearch: Search Index
```json
// Users index
PUT /users
{
  "mappings": {
    "properties": {
      "user_id": {"type": "long"},
      "username": {"type": "keyword"},
      "full_name": {"type": "text", "analyzer": "standard"},
      "bio": {"type": "text"},
      "follower_count": {"type": "long"},
      "is_verified": {"type": "boolean"},
      "created_at": {"type": "date"}
    }
  }
}

// Posts index (for Explore/content search)
PUT /posts
{
  "mappings": {
    "properties": {
      "post_id": {"type": "long"},
      "user_id": {"type": "long"},
      "caption": {"type": "text", "analyzer": "standard"},
      "hashtags": {"type": "keyword"},
      "location_id": {"type": "long"},
      "media_type": {"type": "keyword"},
      "like_count": {"type": "long"},
      "comment_count": {"type": "long"},
      "is_reel": {"type": "boolean"},
      "created_at": {"type": "date"}
    }
  }
}

// Hashtags index
PUT /hashtags
{
  "mappings": {
    "properties": {
      "tag": {"type": "keyword"},
      "post_count": {"type": "long"},
      "recent_post_ids": {"type": "long"}
    }
  }
}

// Places index (geo)
PUT /places
{
  "mappings": {
    "properties": {
      "place_id": {"type": "long"},
      "name": {"type": "text"},
      "address": {"type": "text"},
      "location": {"type": "geo_point"},
      "post_count": {"type": "long"}
    }
  }
}
```

### Indexing Strategy
| Table / Index | Index | Query Pattern |
|---------------|-------|---------------|
| `posts` (PG) | `(user_id, created_at DESC)` | User's posts, profile grid |
| `posts` (PG) | `(created_at DESC)` | Admin/recent (rare) |
| `post_media` (PG) | `(post_id, media_index)` | Fetch media for post |
| `followers` (C*) | PK `(followed_id, followed_at DESC)` | Get followers, paginate |
| `following` (C*) | PK `(follower_id, followed_at DESC)` | Get following, paginate |
| `user_feed` (C*) | PK `(user_id, posted_at DESC)` | Feed recovery, debug |
| `stories` (C*) | PK `(user_id, created_at DESC)` | User's active stories |
| `story_viewers` (C*) | PK `(story_id, viewed_at DESC)` | Viewer list |
| `comments` (C*) | PK `(post_id, created_at ASC)` | Paginated comments |
| `messages` (C*) | PK `(conversation_id, created_at ASC)` | Paginated DM history |
| `users` (OS) | `username` (keyword), `full_name` (text) | User search |
| `posts` (OS) | `caption` (text), `hashtags` (keyword), `location_id` | Content search |
| `hashtags` (OS) | `tag` (keyword) | Hashtag autocomplete |
| `places` (OS) | `location` (geo_point) | Nearby places |

### Partitioning / Sharding
| Store | Strategy | Details |
|-------|----------|---------|
| **PostgreSQL (Users, Posts)** | **Hash sharding by user_id** | 64 shards (2 per AZ × 16 AZs); consistent hashing; shard map in etcd/ZooKeeper |
| **Cassandra** | **Native partitioning by PK** | `user_id` for social graph, feed, stories, saves; `post_id` for likes/comments; `conversation_id` for DMs. Virtual nodes (256 per DC) for even distribution |
| **Redis Cluster** | **Hash slots (16384) by user_id** | `feed:{user_id}`, `story_tray:{user_id}` → same slot for co-location; 6 shards × 3 replicas |
| **OpenSearch** | **Shard by user_id (users) / post_id (posts)** | 32 primary shards per index; 1 replica; ILM for time-based post indices (monthly) |
| **S3** | **Prefix by date + user_id hash** | `media/{YYYY}/{MM}/{DD}/{user_id_hash}/{media_id}.{ext}`; enables lifecycle policies |

### Data Lifecycle
| Data | Retention | Archival / Deletion |
|------|-----------|---------------------|
| Posts metadata | Indefinite | Soft delete (is_deleted flag); GDPR hard delete on request |
| Media files (S3) | Indefinite | Original → Intelligent-Tiering → Glacier Deep Archive after 1 year |
| Stories metadata | 24h + 1h grace | TTL auto-delete; viewer data same |
| Feed (Redis) | 30 days (1000 items max) | LRU eviction; Cassandra backup for recovery |
| Likes/Comments | Indefinite | Soft delete; GDPR hard delete |
| DMs | Indefinite (vanish mode: 24h) | User delete → tombstone; GDPR hard delete |
| Search index | Indefinite | Near-real-time sync; delete on post/user deletion |
| Analytics events | 13 months | Rollup to daily aggregates after 30 days |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Layer"]
        Mobile[iOS / Android App]
        Web[Web Browser]
    end

    subgraph Edge["Edge / Ingress"]
        DNS[DNS / Route 53]
        CDN[CDN / CloudFront]
        LB[Load Balancer / ALB]
        GW[API Gateway]
        Auth[Auth Service / JWT Validation]
        RateLimit[Rate Limiter]
    end

    subgraph Core["Core Services"]
        UserSvc[User Service]
        PostSvc[Post Service]
        FeedSvc[Feed Service]
        StorySvc[Story Service]
        GraphSvc[Social Graph Service]
        InteractionSvc[Interaction Service<br/>Likes, Comments, Saves]
        DMSvc[Direct Message Service]
        SearchSvc[Search Service]
        NotifSvc[Notification Service]
        RecoSvc[Recommendation Service]
    end

    subgraph Async["Async Processing"]
        MQ[Message Queue / Kafka]
        FanoutW[Feed Fan-out Workers]
        TranscodeW[Transcoding Workers]
        IndexW[Search Index Workers]
        NotifW[Notification Dispatch Workers]
        RecoW[Recommendation Batch Workers]
        StoryExpW[Story Expiry Workers]
    end

    subgraph Data["Data Layer"]
        PG[(PostgreSQL / Aurora<br/>Users, Posts, Media Meta)]
        CStar[(Cassandra<br/>Graph, Feed Backup, Stories,<br/>Interactions, DMs)]
        Redis[(Redis Cluster<br/>Feed Cache, Story Tray,<br/>Counters, Sessions)]
        OS[(OpenSearch<br/>Search Index)]
        S3[(S3<br/>Media Blobs)]
        DW[(Data Warehouse<br/>Analytics)]
    end

    Mobile --> DNS
    Web --> DNS
    DNS --> CDN
    CDN --> LB
    LB --> GW
    GW --> Auth
    GW --> RateLimit
    Auth --> Core
    RateLimit --> Core

    GW --> UserSvc
    GW --> PostSvc
    GW --> FeedSvc
    GW --> StorySvc
    GW --> GraphSvc
    GW --> InteractionSvc
    GW --> DMSvc
    GW --> SearchSvc
    GW --> NotifSvc

    PostSvc --> PG
    PostSvc --> S3
    PostSvc --> MQ
    StorySvc --> CStar
    StorySvc --> S3
    StorySvc --> MQ
    FeedSvc --> Redis
    FeedSvc --> CStar
    GraphSvc --> CStar
    GraphSvc --> MQ
    InteractionSvc --> CStar
    InteractionSvc --> Redis
    InteractionSvc --> MQ
    DMSvc --> CStar
    DMSvc --> MQ
    SearchSvc --> OS
    NotifSvc --> MQ
    RecoSvc --> Redis
    RecoSvc --> OS

    MQ --> FanoutW
    MQ --> TranscodeW
    MQ --> IndexW
    MQ --> NotifW
    MQ --> RecoW
    MQ --> StoryExpW

    FanoutW --> Redis
    FanoutW --> CStar
    FanoutW --> PG
    TranscodeW --> S3
    TranscodeW --> PG
    IndexW --> OS
    NotifW --> Mobile
    NotifW --> Web
    RecoW --> Redis
    RecoW --> OS
    StoryExpW --> CStar
    StoryExpW --> S3

    CDN --> S3
    Mobile -.-> CDN
    Web -.-> CDN
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Layer"]
        Mobile[iOS / Android App]
        Web[Web Browser / PWA]
    end

    subgraph Edge["AWS Edge & Ingress"]
        Route53[Route 53<br/>Latency-based Routing]
        CloudFront[CloudFront CDN<br/>300+ PoPs, Signed URLs]
        WAF[AWS WAF<br/>Bot Protection, Rate Rules]
        ALB[Application Load Balancer<br/>Multi-AZ, TLS Termination]
        APIGW[API Gateway REST/HTTP<br/>Auth, Throttling, Caching]
        Cognito[Cognito / Custom Auth<br/>JWT, Social Login, MFA]
    end

    subgraph Compute["Compute Layer (ECS Fargate / Lambda)"]
        UserSvc[User Service<br/>Fargate Service]
        PostSvc[Post Service<br/>Fargate Service]
        FeedSvc[Feed Service<br/>Fargate Service]
        StorySvc[Story Service<br/>Fargate Service]
        GraphSvc[Graph Service<br/>Fargate Service]
        InteractionSvc[Interaction Service<br/>Fargate Service]
        DMSvc[DM Service<br/>Fargate Service]
        SearchSvc[Search Service<br/>Fargate Service]
        NotifSvc[Notification Service<br/>Fargate Service]
        RecoSvc[Reco Service<br/>Fargate Service]
        
        TranscodeFn[Transcoding Lambda<br/>FFmpeg, GPU via Lambda Layers]
        FanoutFn[Fan-out Lambda<br/>Batch Write to ElastiCache/Cassandra]
        IndexFn[Indexing Lambda<br/>OpenSearch Bulk API]
        NotifFn[Push Dispatch Lambda<br/>SNS/FCM/APNs]
        StoryExpFn[Story Expiry Lambda<br/>EventBridge Schedule]
        RecoBatch[Reco Batch Job<br/>EMR Serverless / SageMaker]
    end

    subgraph Messaging["Event Backbone"]
        MSK[MSK (Kafka)<br/>Multi-AZ, 3x Replication]
        EventBridge[EventBridge<br/>Scheduled, SaaS Events]
        SNS[SNS Topics<br/>Fan-out to Lambda/SQS]
        SQS[SQS Queues<br/>DLQ, Retry Policies]
    end

    subgraph Data["Data Layer"]
        Aurora[Aurora PostgreSQL<br/>Global DB, 2 Regions<br/>Users, Posts, Media Meta]
        ElastiCache[ElastiCache Redis<br/>Cluster Mode, 6 Shards<br/>Feed Cache, Story Tray, Counters]
        Cassandra[Amazon Keyspaces<br/>or Self-managed EC2<br/>Graph, Feed Backup, Stories, DMs]
        OpenSearch[OpenSearch Service<br/>Multi-AZ, 32 Shards<br/>Search & Explore]
        S3[S3 Standard + Intelligent-Tiering<br/>Media Blobs, Parquet for ML]
        S3Glacier[S3 Glacier Deep Archive<br/>Cold Media Originals]
        DynamoDB[DynamoDB<br/>Session, Rate Limit, Push Tokens]
        Redshift[Redshift Serverless<br/>Analytics Warehouse]
    end

    subgraph ML["ML / AI"]
        SageMaker[SageMaker<br/>Training, Hosting, Feature Store]
        FeatStore[SageMaker Feature Store<br/>User/Item Embeddings]
    end

    subgraph Observability["Observability"]
        CW[CloudWatch Metrics/Logs]
        XRay[X-Ray Distributed Tracing]
        Grafana[Grafana / Prometheus<br/>Custom Dashboards]
        AlertMgr[Alertmanager / PagerDuty]
    end

    Mobile --> Route53
    Web --> Route53
    Route53 --> CloudFront
    CloudFront --> WAF
    WAF --> ALB
    ALB --> APIGW
    APIGW --> Cognito
    Cognito --> Compute

    APIGW --> UserSvc
    APIGW --> PostSvc
    APIGW --> FeedSvc
    APIGW --> StorySvc
    APIGW --> GraphSvc
    APIGW --> InteractionSvc
    APIGW --> DMSvc
    APIGW --> SearchSvc
    APIGW --> NotifSvc

    PostSvc --> Aurora
    PostSvc --> S3
    PostSvc --> MSK
    StorySvc --> Cassandra
    StorySvc --> S3
    StorySvc --> MSK
    FeedSvc --> ElastiCache
    FeedSvc --> Cassandra
    GraphSvc --> Cassandra
    GraphSvc --> MSK
    InteractionSvc --> Cassandra
    InteractionSvc --> ElastiCache
    InteractionSvc --> MSK
    DMSvc --> Cassandra
    DMSvc --> MSK
    SearchSvc --> OpenSearch
    NotifSvc --> MSK
    RecoSvc --> ElastiCache
    RecoSvc --> OpenSearch
    RecoSvc --> FeatStore

    MSK --> FanoutFn
    MSK --> TranscodeFn
    MSK --> IndexFn
    MSK --> NotifFn
    MSK --> RecoBatch
    EventBridge --> StoryExpFn

    FanoutFn --> ElastiCache
    FanoutFn --> Cassandra
    FanoutFn --> Aurora
    TranscodeFn --> S3
    TranscodeFn --> Aurora
    IndexFn --> OpenSearch
    NotifFn --> SNS
    SNS --> Mobile
    SNS --> Web
    RecoBatch --> ElastiCache
    RecoBatch --> OpenSearch
    RecoBatch --> FeatStore
    StoryExpFn --> Cassandra
    StoryExpFn --> S3

    CloudFront --> S3
    Mobile -.-> CloudFront
    Web -.-> CloudFront

    Compute --> CW
    Compute --> XRay
    Data --> CW
    CW --> Grafana
    Grafana --> AlertMgr
```

### Component Responsibilities

| Component | Responsibility | Technology | Scaling |
|-----------|---------------|------------|---------|
| **API Gateway** | Request routing, auth validation, rate limiting, request/response transformation, caching | API Gateway (HTTP API) | Managed, auto-scales |
| **Auth Service** | JWT issuance/validation, token refresh, OAuth2/OIDC, MFA, session management | Cognito + Custom Lambda triggers | Managed |
| **User Service** | Profile CRUD, privacy settings, avatar upload, verification, search | Fargate, Aurora | Horizontal (stateless) |
| **Post Service** | Post creation, pre-signed URL generation, media metadata, post deletion, carousel support | Fargate, Aurora, S3 | Horizontal |
| **Feed Service** | Feed retrieval (Redis), feed recovery (Cassandra), pull-path for celebrities, pagination | Fargate, ElastiCache, Cassandra | Horizontal; read replicas for Cassandra |
| **Story Service** | Story upload, tray generation, viewer tracking, expiry scheduling, close friends | Fargate, Cassandra, S3, EventBridge | Horizontal |
| **Graph Service** | Follow/unfollow, follower/following lists, close friends, blocks, recommendations | Fargate, Cassandra, MSK | Horizontal; write-heavy |
| **Interaction Service** | Likes, comments, saves, shares, counters, notifications trigger | Fargate, Cassandra, Redis, MSK | Horizontal |
| **DM Service** | Conversation management, message send/receive, read receipts, reactions, vanish mode | Fargate, Cassandra, MSK | Horizontal |
| **Search Service** | User/hashtag/place/post search, autocomplete, Explore content retrieval | Fargate, OpenSearch | Horizontal; read replicas |
| **Notification Service** | In-app notifications, push dispatch (FCM/APNs), preferences, batching | Fargate, MSK, SNS | Horizontal |
| **Recommendation Service** | Explore ranking, candidate generation, feature lookup, model inference | Fargate, SageMaker, Redis, OpenSearch | Horizontal; GPU for inference |
| **Transcoding Workers** | Media transcoding (FFmpeg), thumbnail generation, perceptual hashing for dedupe | Lambda (GPU) / Fargate + GPU | Event-driven, auto-scale |
| **Feed Fan-out Workers** | Hybrid fan-out: push to Redis/Cassandra for normal users; skip celebrities | Lambda / Fargate | Partitioned by post_id; batch writes |
| **Indexing Workers** | OpenSearch bulk indexing for posts, users, hashtags, places | Lambda | Event-driven |
| **Story Expiry Workers** | Delete expired stories from Cassandra, S3, remove from trays | Lambda (EventBridge schedule) | Scheduled, batch |
| **Recommendation Batch** | Daily candidate generation, embedding training, model retraining | EMR Serverless / SageMaker | Scheduled, spot instances |

### Communication Patterns
| Interaction | Pattern | Protocol | Reason |
|-------------|---------|----------|--------|
| Client → API Gateway | Synchronous | HTTPS/REST (HTTP/2) | Low latency, standard |
| Client → S3 (Upload) | Direct | HTTPS (Pre-signed URL) | Offload bandwidth, resumable |
| Client → CloudFront (Media) | Direct | HTTPS/HTTP/3 | CDN caching, low latency |
| API Gateway → Services | Synchronous | gRPC (internal) / REST | Service mesh, observability |
| Services → Data Stores | Synchronous | Native drivers (pgx, gocql, redis) | Low latency, connection pooling |
| Services → MSK | Asynchronous | Kafka Producer (async, acks=1) | Decouple, durability, replay |
| MSK → Workers | Asynchronous | Kafka Consumer Groups | Parallel processing, backpressure |
| Workers → Data Stores | Synchronous/Batch | Native drivers / Bulk APIs | Throughput optimization |
| Services ↔ Services (internal) | Async preferred | MSK Events | Loose coupling, eventual consistency |
| Push Notifications | Async | SNS → FCM/APNs | Fire-and-forget, platform abstraction |

### Request / Data Flows

#### 1. Photo/Video Upload & Post Creation
```
1. Client → POST /api/v1/posts (metadata only: caption, tags, media specs)
2. API Gateway → Auth → Rate Limit → Post Service
3. Post Service:
   a. Validate user, generate Snowflake post_id
   b. Create post row in Aurora (status=pending_media)
   c. Generate pre-signed S3 PUT URLs (multipart, 1hr expiry) per media item
   d. Return {post_id, upload_urls[]}
4. Client → PUT media bytes directly to S3 (multipart, parallel)
5. S3 Event Notification → MSK topic "media.uploaded"
6. Transcoding Lambda (triggered by MSK):
   a. Download original from S3
   b. FFmpeg: generate 1080p, 720p, 480p, thumbnail (WebP/AVIF)
   c. Upload renditions to S3
   d. Update post_media in Aurora (status=done, s3_keys)
   e. Emit "post.ready" to MSK
7. Feed Fan-out Lambda (triggered by "post.ready"):
   a. Load post metadata
   b. Get follower count from Graph Service (cached)
   c. If followers < 100K: PUSH — write post_id to each follower's Redis ZSET + Cassandra backup
   d. If followers ≥ 100K: PULL — write to celebrity_posts table; feed service merges at read time
   e. For close_friends_only: push only to close friends list
8. Indexing Lambda: Index post to OpenSearch (caption, hashtags, location)
9. Notification Lambda: Notify tagged users, followers (batched)
10. Client polls or WebSocket for post status → shows in feed
```

#### 2. Home Feed Retrieval (Hybrid Fan-out)
```
1. Client → GET /api/v1/feed?limit=20&cursor=...
2. API Gateway → Feed Service
3. Feed Service:
   a. Check Redis: ZREVRANGE feed:{user_id} 0 19 (with cursor offset)
   b. If cache miss or stale: rebuild from Cassandra user_feed table
   c. Get user's followed celebrities (cached set, ~10-50 typically)
   d. For each celebrity: query latest posts from Cassandra (posted_at > last_seen)
   e. Merge push-feed posts + pull-feed posts, sort by posted_at DESC
   f. Take top N, return to client
   g. Async: warm Redis with merged result (TTL 30s)
4. Client renders posts; media URLs point to CloudFront
```

#### 3. Story Creation & Viewing
```
CREATE:
1. Client → POST /api/v1/stories (metadata)
2. Story Service → Pre-signed S3 URLs → Client uploads
3. S3 Event → MSK → Transcoding Lambda (faster: single resolution + thumb)
4. Story Service: Write to Cassandra stories table (TTL 24h)
5. Story Service: Fan-out to followers' story_tray Redis ZSET (score=created_at)
   - Optimization: Only push to active users (opened app in 7 days)
6. EventBridge: Schedule expiry at created_at + 24h

VIEW:
1. Client → GET /api/v1/stories/tray
2. Story Service: ZRANGE story_tray:{user_id} (latest per followed user)
3. Group by followed_user_id, return tray
4. Client → GET /api/v1/stories/{story_id} (media from CloudFront)
5. Story Service: Record viewer in story_viewers (Cassandra), increment counter
6. Owner → GET /api/v1/stories/{story_id}/viewers (paginated)
```

#### 4. Direct Message Send
```
1. Client → POST /api/v1/conversations/{conv_id}/messages
2. DM Service: Validate participants, generate TIMEUUID message_id
3. Write to Cassandra messages table (partition=conv_id, cluster=created_at)
4. Update conversation updated_at, last_message preview
5. Emit "message.sent" to MSK
6. Notification Lambda: Push to offline recipients via SNS/FCM/APNs
7. Indexing Lambda: Update conversation search index (optional)
8. Return message_id to sender; WebSocket push to online recipients
```

#### 5. Explore / Recommendation
```
OFFLINE (Daily Batch - EMR/SageMaker):
1. Spark job: Generate candidates per user (collaborative filtering, graph-based, content-based)
2. Compute features: user embeddings, post embeddings, interaction history
3. SageMaker: Rank candidates with LightGBM/DeepFM model
4. Write top 500 candidates per user to Redis (explore:{user_id} ZSET) + OpenSearch

ONLINE (Request-time):
1. Client → GET /api/v1/explore
2. Reco Service: Read candidates from Redis (ZREVRANGE)
3. Filter: Remove seen, reported, policy-violating
4. Re-rank with lightweight model (TensorFlow Lite) for freshness/diversity
5. Return top 20 with media URLs (CloudFront)
6. Log impression to MSK for training feedback loop
```

### Technology Choices Justification

| Choice | Alternatives Considered | Rationale |
|--------|------------------------|-----------|
| **Aurora PostgreSQL** | MySQL, Spanner, DynamoDB | ACID for user/posts; Global DB for multi-region; read replicas; familiar SQL |
| **Cassandra/Keyspaces** | DynamoDB, Bigtable, ScyllaDB | Wide rows for social graph; TTL for stories; counter support; linear scalability; cost-effective at TB scale |
| **ElastiCache Redis Cluster** | Memcached, Dragonfly, Valkey | Sorted sets for feeds; Lua scripting for atomic ops; Cluster mode for sharding; persistence not needed |
| **OpenSearch** | Elasticsearch (self-managed), Algolia, Meilisearch | Managed service; geo search; near-real-time; cost-effective at scale |
| **S3 + CloudFront** | GCS+Cloud CDN, Azure Blob+Front Door | Best durability, pricing, ecosystem integration; signed URLs for private media |
| **MSK (Kafka)** | Kinesis, Pulsar, RabbitMQ | High throughput, replay, exactly-once semantics, ecosystem, multi-AZ |
| **Lambda for Transcoding** | Fargate+GPU, EC2 Spot Fleet, MediaConvert | Event-driven, per-second billing, auto-scale to zero, FFmpeg flexibility |
| **EventBridge for Story Expiry** | Cron on EC2, Airflow, Temporal | Serverless, reliable, integrates with Lambda, pay-per-invocation |
| **SageMaker for ML** | Vertex AI, Databricks, Custom EKS | Feature Store, managed training/hosting, experiment tracking, cost optimization |
| **Fargate for Services** | EKS (EC2), EKS (Fargate), Lambda | Serverless containers, no node management, per-pod networking, consistent deployment |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Post Creation to Feed Appearance (End-to-End)

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Client    │────▶│ API Gateway │────▶│ Post Service│────▶│   Aurora    │
│  (Upload)   │     │  (Auth/RL)  │     │  (Create)   │     │  (Metadata) │
└─────────────┘     └─────────────┘     └──────┬──────┘     └─────────────┘
                                                │
                                                ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  CloudFront │◀───▶│     S3      │◀───▶│ Transcoding │────▶│   Aurora    │
│   (Media)   │     │  (Original) │     │   Lambda    │     │  (Renditions)│
└─────────────┘     └─────────────┘     └──────┬──────┘     └─────────────┘
                                                │
                                                ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Feed      │◀───▶│   Redis     │◀───▶│ Fan-out     │◀───▶│    MSK      │
│  Service    │     │  (Feed)     │     │  Lambda     │     │  (Events)   │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
       │                                       │
       ▼                                       ▼
┌─────────────┐                         ┌─────────────┐
│  Client     │                         │  Cassandra  │
│  (Feed)     │                         │  (Backup)   │
└─────────────┘                         └─────────────┘
```

**Step-by-step with Timing:**
| Step | Operation | Latency Budget | Failure Handling |
|------|-----------|----------------|------------------|
| 1 | Client POST /posts | 50ms | Retry with idempotency key |
| 2 | Post Service: validate, create row, gen URLs | 100ms | Rollback on failure; return 500 |
| 3 | Client multipart upload to S3 | 2-30s (client-dependent) | Resumable via multipart; pre-signed URL expiry 1hr |
| 4 | S3 → MSK event | <1s | S3 Event Notifications guaranteed |
| 5 | Transcoding Lambda (parallel per rendition) | 10-60s/video | Retry 3x; DLQ on failure; alert on repeated failure |
| 6 | Transcoding → Aurora update | 50ms | Idempotent update; status=failed if error |
| 7 | "post.ready" → MSK | <100ms | Guaranteed delivery |
| 8 | Fan-out Lambda: get followers, push to Redis | 100ms-5min (celebrity) | Batch writes (1000 followers/batch); checkpoint progress in DynamoDB |
| 9 | Fan-out → Cassandra backup | Async | Best-effort; reconciliation job daily |
| 10 | Indexing → OpenSearch | <500ms | Retry with backoff; DLQ |
| 11 | Notification dispatch | Async | Batched per 100 users; FCM/APNs retry logic |
| **Total (P99)** | **Post visible in feed** | **< 2 min (normal), < 10 min (celebrity)** | |

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent post creates by same user** | Aurora: serializable via PK; idempotency key prevents duplicate |
| **Concurrent likes on same post** | Cassandra: lightweight transaction (LWT) for counter + user list; or Redis INCR + async flush |
| **Concurrent comments on same post** | Cassandra: TIMEUUID ensures ordering; partition by post_id serializes |
| **Concurrent follow/unfollow** | Cassandra: LWT on followers/following tables; application-level idempotency |
| **Concurrent DM sends in same conversation** | Cassandra: TIMEUUID clustering key provides total order |
| **Feed fan-out vs. feed read** | Redis: ZSET operations atomic; read sees consistent snapshot; write uses pipeline |
| **Story view recording** | Cassandra: counter increment (async) + viewer row insert (async); eventual consistency acceptable |

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| User registration, profile update | **Strong** (Aurora) | Account integrity, uniqueness |
| Post creation (metadata) | **Strong** (Aurora) | Single writer (owner); immediate visibility |
| Media upload → transcoding → post ready | **Eventual** (MSK → Lambda → Aurora) | Async pipeline; client polls for status |
| Feed fan-out (push) | **Eventual** (Redis + Cassandra) | Followers see post within seconds; acceptable |
| Feed fan-out (pull - celebrities) | **Eventual** (Celebrity posts table) | Merged at read time; no write amplification |
| Story creation | **Eventual** (Cassandra TTL + Redis) | 24h TTL; slight delay in tray appearance OK |
| Story view | **Eventual** (Cassandra counter) | Viewer count approximate; exact list on demand |
| Like/Unlike | **Eventual** (Redis counter + Cassandra) | Counter may lag <1s; user sees own action immediately via optimistic UI |
| Comment | **Strong per partition** (Cassandra) | TIMEUUID ordering; read-your-writes via client cache |
| DM send | **Strong per conversation** (Cassandra) | Single partition; read-your-writes critical |
| Follow/Unfollow | **Eventual** (Cassandra) | Follower count may lag; follow action immediate for requester |
| Search indexing | **Eventual** (MSK → OpenSearch) | Near-real-time (~1-2s); acceptable for Explore |

### Caching Strategy

| Cache | Key Pattern | TTL | Invalidation | Consistency |
|-------|-------------|-----|--------------|-------------|
| **Feed (Redis ZSET)** | `feed:{user_id}` | 30 days (trim to 1000) | On new post (fan-out writes directly); on delete (remove from ZSET) | Write-through via fan-out; read-through on miss |
| **Story Tray (Redis ZSET)** | `story_tray:{user_id}` | 24h | On new story (push); on expiry (TTL) | Write-through |
| **User Profile** | `user:{user_id}` | 1h | On profile update (pub/sub invalidation) | Cache-aside |
| **Follower Count** | `followers_count:{user_id}` | 5min | On follow/unfollow (async decrement/increment) | Eventual; counter in Redis |
| **Like Count** | `like_count:{post_id}` | 1min | On like/unlike (Redis INCR/DECR) | Eventual; async flush to Cassandra |
| **Comment Count** | `comment_count:{post_id}` | 1min | On comment add/delete | Eventual |
| **Celebrity Post IDs** | `celebrity_posts:{celeb_id}` | 1h | On new celebrity post | Write-through |
| **Search Suggestions** | `search:suggest:{prefix}` | 24h | Daily rebuild from query logs | Stale acceptable |
| **Recommendation Candidates** | `explore:{user_id}` | 6h | Daily batch rebuild | Stale acceptable |
| **Session / Auth** | `session:{session_id}` | 30 days | On logout, password change | Cache-aside |
| **Rate Limit Counters** | `ratelimit:{user_id}:{endpoint}` | 1min | Sliding window reset | Exact (Redis Lua) |

**Hot Key Mitigation:**
- Celebrity feed reads: Cache merged feed for 30s; use read replicas
- Viral post like counter: Redis INCR + local buffer flush every 100ms; sharded counters
- Story tray for users following celebrities: Pre-compute tray entries for top celebrities

### Asynchronous Processing

| Pipeline | Queue/Topic | Consumer | Ordering | Retry / DLQ |
|----------|-------------|----------|----------|-------------|
| **Media Transcoding** | MSK `media.uploaded` (partition=media_id) | Lambda (concurrency=1000) | Per-media | 3 retries, exponential backoff; DLQ → S3 + alert |
| **Feed Fan-out** | MSK `post.ready` (partition=post_id) | Lambda (batch=1000 followers) | Per-post | Checkpoint in DynamoDB; resume on failure; DLQ for manual replay |
| **Search Indexing** | MSK `post.ready`, `user.updated`, `hashtag.updated` | Lambda (bulk=500) | Per-entity | Retry with backoff; DLQ → reindex job |
| **Notifications** | MSK `notification.events` (partition=user_id) | Lambda (batch=100) | Per-user | FCM/APNs handles retry; DLQ for failed tokens |
| **Recommendation Batch** | EventBridge (daily) → EMR/SageMaker | Spark / Training Job | N/A | Checkpointed; retry from last stage |
| **Story Expiry** | EventBridge (schedule=created_at+24h) | Lambda (batch=1000 stories) | Per-story | Idempotent delete; retry on failure |
| **Analytics ETL** | MSK `analytics.events` | Flink / Redshift COPY | Event-time | Exactly-once via transactional outbox |

**Backpressure Handling:**
- MSK consumer lag > 100k: Auto-scale Lambda concurrency; alert on-call
- Fan-out worker lag: Priority queue for normal users; celebrity posts deferred to pull-path
- Transcoding queue: Priority by media type (photo < video); GPU autoscaling

### Failure Scenarios & Recovery

| Failure | Detection | Mitigation | Recovery |
|---------|-----------|------------|----------|
| **Aurora primary down** | CloudWatch alarm, health checks | Aurora Global DB: promote secondary (<30s RTO) | Automatic failover; DNS update via Route 53 |
| **Cassandra node down** | Repair service, nodetool | RF=3, QUORUM reads/writes; hinted handoff | Node replacement; repair streaming |
| **Redis shard down** | ElastiCache events | Multi-AZ replicas; automatic failover | Rebuild from Cassandra backup (feed) or recompute (tray) |
| **MSK broker down** | CloudWatch, Cruise Control | ISR reassignment; min.insync.replicas=2 | Auto-rebalance; producer acks=1 continues |
| **Transcoding Lambda OOM/Timeout** | CloudWatch Logs, DLQ | Memory=10GB, Timeout=15min; chunk large videos | DLQ → manual retry with higher memory; alert |
| **Fan-out Lambda timeout (celebrity)** | CloudWatch, DynamoDB checkpoint | Skip celebrity in push; rely on pull-path | Checkpoint resume; monitoring dashboard |
| **OpenSearch indexing lag** | Cluster health, indexing latency | Scale data nodes; reduce replica count temporarily | Catch-up reindex from MSK |
| **S3 upload failure** | Client-side retry, S3 error codes | Multipart upload resume; pre-signed URL retry | Client exponential backoff; new pre-signed URL |
| **Push notification delivery failure** | SNS delivery status, FCM/APNs feedback | Token invalidation on 404/410; retry with backoff | Clean invalid tokens daily |
| **Region-wide outage** | Route 53 health checks, Global Accelerator | Active-active: read from local region; writes to primary | Failover to secondary region; RPO < 1min (Aurora Global DB) |

### Bottleneck Analysis

| Bottleneck | Cause | Solution |
|------------|-------|----------|
| **Celebrity fan-out write storm** | 100M followers × 1 post = 100M Redis writes | Hybrid: pull-path for >100K followers; pre-compute celebrity posts table |
| **Feed read latency at scale** | 500M DAU × 20 feeds/day = 115K QPS | Redis Cluster (6 shards); read replicas; 30s merged feed cache |
| **Story tray fan-out** | 100M stories/day × 300 followers = 30B pushes | Push only to active users (7-day); batch writes; TTL auto-cleanup |
| **Media transcoding CPU** | 500K videos/day × 4 renditions = 2M FFmpeg jobs | Lambda GPU; MediaConvert for premium; priority queue |
| **Search index write throughput** | 2M posts/day + updates | OpenSearch bulk API; monthly indices; dedicated coordinating nodes |
| **DM message ordering** | High conversation message rate | TIMEUUID clustering; single partition per conversation |
| **Recommendation freshness** | Daily batch = stale candidates | Hourly incremental candidate update via stream; lightweight re-rank online |
| **Counter contention (viral post)** | Millions of likes/minute on single post | Sharded counters (Redis); async flush; client-side optimistic UI |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **API Gateway** | Managed (per-account limits) | Request count, latency |
| **Fargate Services** | Service Auto Scaling (target tracking) | CPU > 70%, Memory > 70%, Request latency > 200ms |
| **Lambda (Transcoding, Fan-out)** | Concurrent execution limit (account/region) | Queue depth (MSK consumer lag) |
| **Aurora** | Read replicas (up to 15); Global DB (2 regions) | Read replica lag > 1s; CPU > 80% |
| **Cassandra/Keyspaces** | Add nodes; increase vnodes | Disk > 70%; CPU > 70%; latency p99 > 10ms |
| **ElastiCache Redis** | Add shards (online resharding); replica nodes | Memory > 80%; CPU > 70%; command latency > 5ms |
| **OpenSearch** | Add data nodes; UltraWarm for cold indices | Disk > 75%; JVM heap > 75%; search latency > 500ms |
| **MSK** | Add brokers; increase partitions (pre-plan) | Consumer lag > 10k; broker disk > 70% |
| **S3** | Automatic (unlimited) | N/A |

### Load Balancing
- **External:** Route 53 latency-based routing → CloudFront → ALB (cross-zone enabled)
- **Internal:** ALB → API Gateway → Service Discovery (Cloud Map) → Fargate tasks (gRPC/HTTP)
- **gRPC:** Client-side load balancing with round-robin + locality awareness
- **Kafka:** Consumer group rebalance; partition assignment by sticky assignor

### Fault Tolerance
| Component | Redundancy | Failover Time | Data Loss Risk |
|-----------|------------|---------------|----------------|
| **API Gateway** | Multi-AZ, managed | < 1s | None |
| **Fargate Services** | Min 3 tasks/AZ, 3 AZs | < 30s (health check) | None (stateless) |
| **Aurora** | Writer + 2 readers/AZ; Global DB | < 30s (promotion) | < 1s (RPO) |
| **Cassandra** | RF=3, 3 AZs, QUORUM | Immediate (client retry) | None (QUORUM) |
| **Redis** | Primary + 2 replicas/AZ | < 15s (automatic) | Last few writes (async replication) |
| **OpenSearch** | 3 dedicated masters; data nodes multi-AZ | < 60s | None (replica shards) |
| **MSK** | 3 AZs, RF=3, min.insync.replicas=2 | < 30s (ISR) | None (acks=all) |
| **S3** | 3 AZs, 99.999999999% durability | N/A | None |

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RPO (User Data)** | < 1 minute | Aurora Global DB (async replication < 1s); MSK replication |
| **RTO (Core Services)** | < 15 minutes | Multi-AZ deployment; automated failover; runbooks |
| **RTO (Full Region)** | < 1 hour | Active-active for reads; write failover to secondary region |
| **Backup Frequency** | Daily (Aurora), Continuous (Cassandra), Hourly (OpenSearch snapshots) | Automated; cross-region copy |
| **Point-in-Time Recovery** | Yes (Aurora: 35 days; OpenSearch: 14 days) | Tested quarterly |
| **Chaos Engineering** | Monthly (Gremlin/AWS FIS) | Dependency failure, latency injection, AZ loss |

### Performance Optimization
| Area | Optimization | Impact |
|------|--------------|--------|
| **Feed Read** | Redis ZSET + 30s merged cache; pipeline commands | p99 < 100ms |
| **Media Delivery** | CloudFront (300+ PoPs); WebP/AVIF; adaptive bitrate (HLS) | p99 < 200ms; 40% bandwidth savings |
| **Upload** | Pre-signed multipart; client-side compression; resumable | 99.9% success; 50% faster large uploads |
| **Transcoding** | GPU Lambda; parallel renditions; perceptual hash dedupe | 60% cost reduction; 3x throughput |
| **Fan-out** | Batch writes (1000 followers); async; celebrity pull-path | 10x write throughput; no celebrity bottleneck |
| **Search** | Monthly indices; shard by post_id; warmers | p99 < 300ms |
| **DM** | Conversation partition; WebSocket for real-time | p99 < 50ms |
| **Recommendation** | Daily batch + hourly stream; feature store; TF Lite | < 50ms inference; fresh candidates |

---

## 9. Security & Data Protection

### Authentication
- **Primary:** JWT access tokens (RS256, 15min) + Refresh tokens (rotating, 30 days, HttpOnly Secure cookies)
- **Social Login:** OAuth2/OIDC (Google, Apple, Facebook) via Cognito
- **MFA:** TOTP (authenticator app), SMS backup (deprecated), WebAuthn (passkeys)
- **Session Management:** Server-side session store (DynamoDB) with revocation list for logout/compromise
- **Device Trust:** Device fingerprinting; trusted device list; suspicious login alerts

### Authorization
- **Resource-Based:** Post owner = delete/edit; Private account = follow required for feed/stories
- **Role-Based:** User, Verified, Admin (internal), Moderator (internal)
- **Scope-Based:** OAuth scopes for third-party apps (Instagram Graph API)
- **Close Friends:** Separate ACL list; story/post visibility check at read time
- **Blocking:** Bidirectional block; blocked user cannot view profile, feed, stories, DM

### Data Encryption
| State | Mechanism | Key Management |
|-------|-----------|----------------|
| **In Transit (External)** | TLS 1.3 (CloudFront, ALB, API Gateway) | ACM managed certificates |
| **In Transit (Internal)** | mTLS (Service Mesh / ALB) + TLS 1.3 | Private CA (AWS Private CA) |
| **At Rest (Aurora)** | AES-256 (AWS managed) | AWS KMS (CMK per region) |
| **At Rest (Cassandra)** | AES-256 (EBS encryption) | AWS KMS |
| **At Rest (Redis)** | AES-256 (in-transit + at-rest) | AWS KMS |
| **At Rest (OpenSearch)** | AES-256 (EBS) | AWS KMS |
| **At Rest (S3)** | SSE-S3 (default) / SSE-KMS (sensitive) | AWS KMS (CMK) |
| **At Rest (DynamoDB)** | AES-256 | AWS KMS |

### PII / Sensitive Data
| Data Type | Classification | Handling |
|-----------|----------------|----------|
| Email, Phone | PII | Encrypted at rest; hashed for lookup (bcrypt); access logged |
| Password Hash | Secret | bcrypt (cost=12); never logged |
| JWT Secrets | Secret | KMS; rotated quarterly |
| DM Content | PII (User) | Encrypted at rest; not indexed in search; GDPR export/delete |
| Location (Precise) | PII | Optional; fuzzy for search (geohash precision 5); user-controlled |
| Contacts (Synced) | PII | Hashed (SHA-256 + salt); used only for friend suggestions; deleted on disconnect |
| Biometric (Face ID) | Special Category | Never stored server-side; device-only (WebAuthn) |

**Data Minimization:** Collect only required fields; purpose limitation in privacy policy; retention schedules enforced.

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **Bot Registration** | reCAPTCHA v3 / hCaptcha; device fingerprinting; rate limit /ip |
| **Spam Posts/Comments** | Content classifier (ML); user reputation; shadowban; rate limits |
| **Follow/Like Spam** | Rate limits (follows: 200/hr); graph analysis (sudden spikes); CAPTCHA challenge |
| **Scraping** | Signed media URLs (short TTL); rate limits; bot detection (behavioral); CloudFront geo-block |
| **Account Takeover** | MFA; suspicious login detection; password breach check (HIBP); session revocation |
| **DDoS** | AWS Shield Advanced; WAF rate rules; CloudFront absorption; ALB connection limits |
| **Media Abuse (CSAM, Violence)** | Perceptual hashing (PDQ/MD5) at upload; NCMEC hash matching; human review queue |

### Audit Logging
| Event | Logged Fields | Retention |
|-------|---------------|-----------|
| Auth (login, logout, MFA, token refresh) | user_id, ip, device, location, result | 13 months |
| Profile changes (email, phone, password, privacy) | user_id, field, old_hash, new_hash, actor | 13 months |
| Content moderation actions | content_id, action, moderator_id, reason | 7 years |
| Data access (GDPR export, admin view) | requestor, target, fields, purpose | 7 years |
| Admin actions (ban, delete, config change) | admin_id, action, target, reason | 7 years |
| Security incidents | timeline, indicators, response, outcome | 7 years |

**Log Format:** Structured JSON; correlation_id propagated via headers; shipped to CloudWatch → OpenSearch (security index) → SIEM.

---

## 10. Observability & Operations

### Metrics (Key SLIs/SLOs)

| SLI | SLO | Measurement |
|-----|-----|-------------|
| **Feed Load Latency (p99)** | < 500ms | API Gateway + Feed Service latency histogram |
| **Media Delivery Latency (p99)** | < 300ms | CloudFront response time (edge) |
| **Feed Availability** | 99.99% | Successful feed responses / total requests (5min windows) |
| **Post Creation Success** | 99.95% | 2xx / total POST /posts |
| **Media Upload Success** | 99.9% | S3 multipart complete / initiated |
| **Story View Latency (p99)** | < 400ms | Story Service latency |
| **DM Send Latency (p99)** | < 200ms | DM Service latency |
| **Search Latency (p99)** | < 500ms | OpenSearch took_ms |
| **Push Notification Delivery** | > 99% | SNS delivery status / published |
| **Transcoding Completion** | < 5 min (photo), < 30 min (video) | MSK lag + Lambda duration |

**Infrastructure Metrics:**
- CPU, Memory, Disk, Network per service (CloudWatch Container Insights)
- Aurora: CPU, Connections, Replica Lag, Deadlocks
- Cassandra: Read/Write Latency, Pending Compactions, Hint Queue
- Redis: Memory %, Evictions, Command Latency, Connections
- OpenSearch: JVM Heap, Search/Index Latency, Queue Size
- MSK: Consumer Lag, Bytes In/Out, UnderReplicatedPartitions
- Lambda: Duration, Errors, Throttles, Concurrent Executions

### Logging
- **Format:** Structured JSON (ECS pattern)
- **Fields:** `timestamp`, `level`, `service`, `trace_id`, `span_id`, `user_id`, `request_id`, `message`, `context`
- **Correlation:** `trace_id` propagated via `x-amzn-trace-id` (X-Ray) and `x-request-id` headers
- **Sampling:** 100% errors/warn; 10% info/debug (tail-based via X-Ray)
- **Destinations:** CloudWatch Logs → OpenSearch (application logs) → S3 (archive, 1yr)
- **PII Redaction:** Automatic field filtering (email, phone, token, password) in log pipeline

### Distributed Tracing
- **Platform:** AWS X-Ray + OpenTelemetry SDK (Go, Java, Python)
- **Coverage:** 100% API Gateway → Services → Data Stores → MSK → Lambda
- **Sampling:** 10% default; 100% errors; adaptive for high-throughput
- **Annotations:** `user_id`, `post_id`, `conversation_id`, `operation_type`
- **Use Cases:** Feed latency breakdown; fan-out pipeline tracing; transcoding pipeline; DM flow

### Alerting
| Alert | Condition | Severity | Notification | Runbook |
|-------|-----------|----------|--------------|---------|
| **Feed p99 > 500ms** | 5min avg > 500ms | Critical | PagerDuty (page) | Check Redis CPU, Cassandra latency, fan-out lag |
| **Feed Availability < 99.9%** | 5min window | Critical | PagerDuty (page) | Check ALB, API Gateway, Feed Service health |
| **Aurora Replica Lag > 10s** | 1min avg | Warning | Slack | Check writer load, long-running queries |
| **Cassandra Read Latency p99 > 50ms** | 5min avg | Warning | Slack | Check compaction, disk, hot partitions |
| **Redis Memory > 85%** | 1min avg | Warning | Slack | Check eviction rate, add shard |
| **MSK Consumer Lag > 100k** | 5min avg | Critical | PagerDuty (page) | Scale Lambda concurrency; check DLQ |
| **Transcoding DLQ > 100** | Count | Warning | Slack | Inspect DLQ; retry with higher memory |
| **OpenSearch Index Latency p99 > 1s** | 5min avg | Warning | Slack | Check bulk queue, add data nodes |
| **S3 5xx Errors > 0.1%** | 5min avg | Warning | Slack | Check AWS status; retry logic |
| **Push Delivery Rate < 95%** | 1hr window | Warning | Slack | Check FCM/APNs status; token hygiene |

### Operational Recovery
| Incident Type | Diagnosis Steps | Recovery Actions |
|---------------|-----------------|------------------|
| **Feed Service High Latency** | 1. Check Redis CPU/Memory<br>2. Check Cassandra read latency<br>3. Check fan-out consumer lag<br>4. Check recent deployments | - Scale Redis/Fargate<br>- Failover Cassandra node<br>- Pause fan-out for celebrities<br>- Rollback deployment |
| **Media Upload Failures** | 1. Check S3 error rates<br>2. Check pre-signed URL generation<br>3. Check transcoding DLQ | - Regenerate pre-signed URLs<br>- Retry DLQ items<br>- Switch to MediaConvert fallback |
| **Cassandra Node Down** | 1. Check nodetool status<br>2. Check disk/CPU<br>3. Check hinted handoff queue | - Replace node (Keyspaces: automatic)<br>- Run repair<br>- Monitor read repair |
| **Region Outage** | 1. Route 53 health check fail<br>2. Global Accelerator reroute<br>3. Aurora Global DB promotion | - Promote secondary Aurora<br>- Update DNS weights<br>- Verify write path<br>- Communicate status |
| **Viral Post Overload** | 1. Identify hot post_id<br>2. Check like counter sharding<br>3. Check feed fan-out queue | - Enable aggressive caching<br>- Throttle non-critical writes<br>- Manual fan-out prioritization |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **Hybrid Feed Fan-out (Push + Pull)** | Push for 99.6% users (fast reads); Pull for celebrities (avoids write storm). Threshold 100K followers tuned to write capacity. | Pure push (fails at celebrity scale); Pure pull (high read latency for normal users); Fan-out on write with batching only (still O(followers)) |
| **Pre-signed S3 Upload (Direct-to-S3)** | Offloads upload bandwidth from app servers; resumable multipart; client-side compression. | Proxy through app server (bandwidth cost, latency); TUS protocol (complexity) |
| **Cassandra for Social Graph & Interactions** | Linear scalability; wide rows for follower lists; TTL for stories; counters for likes; multi-region. | DynamoDB (cost at TB scale, no TTL on items); PostgreSQL (sharding complexity, no wide rows); ScyllaDB (operational burden) |
| **Redis Sorted Sets for Feed** | O(log N) insert, O(1) range read; native score ordering; atomic trim; cluster mode sharding. | Cassandra feed table (read latency); Kafka consumer per user (resource cost); Custom inverted index (complexity) |
| **Event-Driven Async (MSK) for All Mutations** | Decouples services; enables replay; backpressure; audit log; exactly-once semantics. | Synchronous RPC (coupling, cascade failures); HTTP webhooks (reliability); Kinesis (less ecosystem) |
| **Lambda for Transcoding** | Per-second billing; auto-scale to zero; no GPU fleet management; FFmpeg flexibility. | MediaConvert (cost, less control); Fargate GPU (idle cost); EC2 Spot (management) |
| **OpenSearch for Search/Explore** | Managed; geo search; near-real-time; SQL interface; cost-effective at scale. | Elasticsearch self-managed (ops burden); Algolia (cost at scale); Meilisearch (maturity) |
| **Aurora Global DB for Multi-Region** | <1s replication; managed failover; read scaling in secondary; PostgreSQL compatibility. | Custom multi-master (complexity); DynamoDB Global Tables (NoSQL only); Spanner (cost, lock-in) |
| **Story TTL via Cassandra + EventBridge** | Native TTL handles 99%; EventBridge catches edge cases; no custom cleanup workers. | Redis TTL only (no durability); Cron jobs (reliability); TTL + background scan (complexity) |
| **SageMaker Feature Store for ML** | Managed feature store; online/offline consistency; integration with training/hosting. | Custom Redis + S3 (ops burden); Feast (self-managed); Vertex AI (multi-cloud) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Pure Fan-out on Write** | Celebrity with 300M followers: 300M Redis writes/post; at 100K writes/sec = 50 min delay; queue never drains |
| **Pure Fan-out on Read** | Normal user follows 300: 300 DB reads/feed load; at 100K QPS = 30M reads/sec on post DB; unsustainable |
| **DynamoDB for Feed** | No sorted set; would need composite key + query + sort in app; higher latency, more RCU |
| **Kinesis instead of MSK** | No replay from arbitrary offset; no compacted topics; less ecosystem; partition reshuffling complexity |
| **Self-managed Kafka on EC2** | Operational burden (broker tuning, ISR, disk, upgrades); MSK provides 99.9% SLA with less ops |
| **MediaConvert for All Transcoding** | Cost ~$0.01/min vs Lambda ~$0.000016/GB-s; Lambda 10x cheaper for variable workloads |
| **GraphQL for API** | Over-fetching/under-fetching not major issue; REST + sparse fieldsets simpler; caching easier |
| **WebSocket for Feed Updates** | Polling + short cache TTL sufficient; WebSocket adds connection management complexity at 500M scale |
| **Single-Region Deployment** | Violates <100ms latency for global users; no DR for region loss |

### Bottlenecks & Limitations

| Bottleneck | Current Mitigation | Future Risk |
|------------|-------------------|-------------|
| **Celebrity Pull-Path Merge Latency** | Cache merged feed 30s; limit celebrities followed to 50 | If user follows 500 celebrities, merge cost grows |
| **Story Tray Fan-out to Inactive Users** | Push only to 7-day active; but "active" definition may miss intermittent users | Re-engagement notifications may miss story tray |
| **Transcoding Queue Backlog** | GPU Lambda autoscaling; priority queue | Viral event (Super Bowl) = 10x video uploads; cold start latency |
| **OpenSearch Write Throughput** | Monthly indices; bulk API; dedicated coordinating nodes | Explore ranking requires real-time indexing; may need dedicated write cluster |
| **DM Conversation Partition Hotspot** | Group chats with 1000+ participants; single partition | Consider sub-partitioning by time buckets for massive groups |
| **Recommendation Freshness** | Daily batch + hourly stream; but new posts take hours to appear in Explore | Real-time candidate generation via stream processing (Flink) |

### Future Improvements

| Improvement | Description | Effort |
|-------------|-------------|--------|
| **Real-time Explore Ranking** | Flink stream job: update candidate scores on every interaction; sub-minute freshness | High |
| **Reels-Specific Architecture** | Separate feed service for Reels (TikTok-style); video-first CDN; watch-time optimization | Medium |
| **Live Streaming** | MediaLive + IVS; WebRTC for low-latency; separate chat pipeline | High |
| **AR Filters / Effects** | Client-side (CoreML/ML Kit) + server-side effect registry; CDN for assets | Medium |
| **Federated Learning for Recommendations** | On-device training; aggregate model updates; privacy-preserving | High |
| **Edge Compute for Feed** | CloudFront Functions / Lambda@Edge for feed assembly; reduce origin latency | Medium |
| **Cost Optimization: Tiered Media** | Auto-migrate unwatched media to Glacier after 90 days; predictive prefetch | Low |
| **Multi-Modal Search** | CLIP embeddings for image+text search; vector search in OpenSearch k-NN | Medium |
| **Creator Analytics Platform** | Separate read-optimized warehouse; real-time dashboards; data sharing | Medium |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Hybrid Feed Fan-out:** Push to Redis/Cassandra for users <100K followers; pull at read time for celebrities. Eliminates write amplification for viral accounts while keeping feed reads O(1) for 99.6% of users.
2. **Direct-to-S3 Upload with Pre-signed URLs:** Clients upload media directly to S3 (multipart, resumable), offloading ~200 Gbps peak ingress from application tier. Transcoding triggered asynchronously via S3→MSK→Lambda.
3. **Cassandra for High-Volume Mutable Data:** Social graph, stories (TTL), interactions, DMs all in Cassandra/Keyspaces. Wide rows, linear scalability, native TTL, counters, multi-region — fits access patterns perfectly.
4. **Redis Sorted Sets for Feed Cache:** Precomputed timelines as ZSETs keyed by user_id. Sub-millisecond reads, atomic trim, native score ordering. 30s merged cache for celebrity pull-path.
5. **Event-Driven Everything via MSK:** All mutations emit events. Enables fan-out, indexing, notifications, analytics, ML features from single source of truth. Replayable, backpressured, auditable.

### Biggest Technical Challenges
1. **Celebrity Fan-out Problem:** Solved by hybrid push/pull with configurable threshold. Requires careful merge logic at read time and cache warming.
2. **Media Pipeline at Scale:** 32 TB/day ingest, multi-rendition transcoding, global CDN delivery. Solved by direct S3 upload, GPU Lambda, perceptual dedupe, adaptive bitrate.
3. **Story Ephemeral Data at Scale:** 100M stories/day with 24h TTL, viewer tracking, tray fan-out. Solved by Cassandra TTL + Redis tray cache + EventBridge expiry + active-user-only push.
4. **Multi-Region Consistency vs. Latency:** Aurora Global DB for strong consistency on user/posts; Cassandra eventual for graph/interactions; Redis local per region with cross-region invalidation.
5. **Recommendation Freshness vs. Cost:** Daily batch + hourly incremental + lightweight online re-rank. Balances compute cost with relevance.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Feed Consistency vs. Write Throughput** | Eventual (seconds) | Strong consistency; followers may see post 1-5s late |
| **Story Viewer Accuracy vs. Performance** | Eventual counters | Exact viewer count may lag; list is accurate on demand |
| **Media Cost vs. Quality** | 3-4 renditions + WebP/AVIF | Original quality only for download; storage savings ~40% |
| **Search Freshness vs. Throughput** | Near-real-time (1-2s) | Not truly real-time; batch reindex for corrections |
| **ML Model Freshness vs. Training Cost** | Daily full retrain + hourly incremental | Not per-interaction; accepts hour-level staleness |

### Potential Follow-up Questions
1. **How would you handle a celebrity with 500M followers posting a Reel?** → Pull-path only; pre-warm CDN; fan-out notifications via batched SNS; prioritize transcoding.
2. **How do you ensure feed ordering with hybrid push/pull?** → All posts have `posted_at` timestamp; merge sorts by timestamp; cache merged result for 30s.
3. **What happens when a user crosses the 100K follower threshold?** → Async job migrates: stops push for new posts; backfills celebrity_posts table; updates follower caches.
4. **How do you handle "close friends" stories/posts?** → Separate fan-out to close_friends list only; separate Redis ZSET (`feed_cf:{user_id}`); merge at read if both.
5. **How would you implement "vanish mode" in DMs?** → TTL on messages table (24h); client-side timer; server enforces delete; screenshot detection via OS callback.
6. **How do you prevent feed manipulation (bots, engagement farming)?** → ML classifier on interactions; graph-based anomaly detection; shadowban; rate limits; reputation scores.
7. **What's your strategy for GDPR "Right to be Forgotten"?** → Async deletion pipeline: tombstone in all stores; S3 object delete; search index purge; analytics anonymization; completion webhook.
8. **How do you handle media deduplication?** → Perceptual hash (PDQ) at upload; check against recent hashes in Redis; if match, reuse existing renditions.
9. **How would you scale to 1B DAU?** → Increase shards (Aurora 128, Redis 12, Cassandra nodes); regionalize more aggressively; move feed assembly to edge (Lambda@Edge).
10. **How do you test the fan-out logic at scale?** → Shadow traffic from production; synthetic load tests with Locust/k6; chaos engineering on Redis/Cassandra; canary deployments.

---

*Document Version: 1.0*  
*Generated: 2024*  
*Template: Generic_format.md v1.0*  
*Sources: grokking-system-design, awesome-system-design, system-design-explainer, system-design-primer*