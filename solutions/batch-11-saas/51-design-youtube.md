# Design YouTube

## 1. Problem Understanding

**Problem Statement:** Design a global video sharing and streaming platform where users can upload videos of varying lengths and resolutions, and other users can stream them with adaptive quality based on their bandwidth. The system must handle massive scale: hundreds of hours of video uploaded per minute, millions of concurrent viewers, and egress measured in terabits per second. Key challenges include efficient large-file upload, transcoding to multiple resolutions, cost-effective global distribution via CDN, and recommendation at scale.

**Clarifying Questions:**
- What is the expected upload rate and daily active user count?
- What maximum video size should be supported?
- What video formats and resolutions are required?
- Is live streaming required in addition to VOD?
- What search and recommendation features are needed?
- What are the consistency requirements for view/like counts?

**Scope & Assumptions:**
- VOD (Video on Demand) focus; live streaming is out of scope or treated as a separate pipeline
- Maximum video size of 256 GB (supports long-form content)
- Adaptive bitrate streaming via HLS/DASH is required
- Clients include web, mobile apps, and smart TVs
- Metadata stored in a sharded NoSQL/NewSQL store; video bytes in object storage
- View/like counts use eventual consistency (aggregated in batches)
- CDN carries the vast majority of egress traffic; origin only handles cache misses

**Actors / User Roles:**
- **Creator:** Uploads videos, manages channel, engages with audience
- **Viewer:** Watches videos, likes, comments, receives recommendations
- **Moderator:** Reviews flagged content, enforces community guidelines

---

## 2. Requirements

### Functional Requirements (FR)
- **FR-1:** Upload a video with resume after dropped connection (chunked/multipart upload)
- **FR-2:** Video is transcoded into multiple resolutions/bitrates (240p, 480p, 720p, 1080p, 4K)
- **FR-3:** Stream with adaptive bitrate quality that follows viewer's bandwidth
- **FR-4:** Search videos by title, description, tags
- **FR-5:** Like, dislike, and comment on videos
- **FR-6:** Subscribe to channels; receive upload notifications
- **FR-7:** Create and manage playlists
- **FR-8:** Live streaming support (separate pipeline; out of scope for core VOD design)

### Non-Functional Requirements (NFR)
- **NFR-1:** Playback starts in ≤2 seconds; rare rebuffering
- **NFR-2:** Very high availability for watching (99.99%+); uploads tolerate minutes of processing delay
- **NFR-3:** Global audience with low latency; CDN minimizes origin latency
- **NFR-4:** Support 500+ hours uploaded per minute, 1B+ hours watched per day
- **NFR-5:** Read-heavy: views outnumber uploads by 4 orders of magnitude
- **NFR-6:** Egress ~100+ Tbps average; must be served by CDN, not origin

### Out of Scope
- Real-time live streaming (separate design)
- DRM/encryption at storage layer (can be added later)
- 360° or VR video formats
- Social graph beyond subscribe/notification

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Daily video uploads | 500 hrs/min × 6 videos/hr × 24 hrs = 720,000 videos/day | From grokking question assumptions |
| Uploads per second | 720,000 / 86,400 ≈ 50 videos/sec | Average rate |
| Daily active users (DAU) | 100M | Given in design notes |
| Total hours watched/day | 1 billion hours | From grokking question |
| Concurrent streams | 1B hrs × 3,600 sec / 86,400 ≈ 41.7M | Peak simultaneous viewers |
| Average bitrate (mixed resolutions) | 2.5 Mbps | From grokking question assumption |

### Storage Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Encoded versions per hour of video | 3 GB (all resolutions) | Given assumption |
| New video storage/day | 720,000 hrs × 3 GB = 2.16 PB/day | |
| Annual video storage | ~790 PB (close to 1 EB) | 2.16 PB × 365 |
| Metadata per video (~100 bytes) | 720,000 videos/day × 100 B = 72 KB/day negligible | |

### Bandwidth Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Egress bandwidth (average) | 41.7M streams × 2.5 Mbps ≈ 104 Tbps | From grokking question |
| Peak egress (10× average) | ~1,040 Tbps | Rough peak factor |
| Ingress (upload) | ~50 videos/sec × 5 GB avg = 250 GB/sec peak, ~15 TB/day avg | Chunked upload |

### Key Observations
- **Egress dominates:** 104 Tbps cannot be served from a single origin; CDN is mandatory
- **Storage grows exabyte-scale annually:** cold storage tiers needed for old videos
- **Metadata hot spot:** 58,000 video metadata reads/sec requires cache layer
- **Upload rate is modest:** 50 videos/sec manageable with chunked upload pattern

---

## 4. API Design

### REST API Endpoints

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| `POST` | `/api/v1/upload/init` | Initialize upload; return pre-signed URL and chunk size | JWT |
| `PUT` | `/{pre-signed-url}` | Upload a chunk via pre-signed URL (multipart/resumable) | — |
| `POST` | `/api/v1/upload/complete` | Complete upload; enqueue transcoding job | JWT |
| `GET` | `/api/v1/videos/{videoId}` | Get video metadata + streaming manifest URL | JWT |
| `GET` | `/api/v1/videos/{videoId}/manifest` | Get HLS/DASH manifest for playback | — |
| `GET` | `/api/v1/search?q=` | Search videos by title/description/tags | JWT |
| `GET` | `/api/v1/videos/{videoId}/related` | Get recommended videos | JWT |
| `POST` | `/api/v1/videos/{videoId}/like` | Like a video (idempotent) | JWT |
| `POST` | `/api/v1/videos/{videoId}/unlike` | Unlike a video | JWT |
| `POST` | `/api/v1/videos/{videoId}/comment` | Add a comment to a video | JWT |
| `GET` | `/api/v1/videos/{videoId}/comments` | Get comments for a video | JWT |

### Request / Response Examples

**Init Upload Response:**
```json
{
  "uploadId": "upload-5f9a2b",
  "chunkSize": "5MB",
  "preSignedUrl": "https://s3.amazonaws.com/...?signature=...",
  "objectKey": "videos/abc123/raw.mp4"
}
```

**Video Metadata Response:**
```json
{
  "videoId": "v42",
  "title": "How to design YouTube",
  "channelId": "c1",
  "duration": "12:34",
  "status": "processing",   // or "ready"
  "manifestUrl": "https://cdn.example.com/manifests/v42.m3u8",
  "thumbnailUrl": "https://cdn.example.com/thumbs/v42.jpg"
}

**Search Response:**
```json
{
  "results": [
    { "videoId": "v42", "title": "Design YouTube", "score": 0.95, "thumbnailUrl": "..." }
  ],
  "total": 12
}
```

### Authentication / Authorization
- **JWT** issued after OAuth flow; passed in `Authorization: Bearer <token>` header
- **Upload:** Creator can upload own videos; admins can restrict by category
- **Playback:** Authenticated viewers can watch; geo-restriction via CDN signed URLs
- **Search/Recommendation:** Public (no auth required for trending/search)

### Pagination / Filtering
- Search supports `q`, `sortBy` (relevance/views/uploadDate), `pageToken`, `maxResults`
- Video listing supports `channelId`, `status`, `durationRange`

### Idempotency
- `POST /like` is idempotent: duplicate likes from same user are deduplicated via per-user state (see Deep Dive)
- `POST /upload/init` can be retried safely; uploadId is unique per attempt

### Error Handling
| Error | Code | Meaning |
|-------|------|---------|
| Invalid upload | 400 | Bad chunk size, missing fields |
| Pre-signed URL expired | 410 | URL no longer valid; re-request |
| Transcoding failed | 500 | Retry job; mark video partial |
| Video not found | 404 | Metadata deleted or never existed |
| Rate limited | 429 | Back off and retry with exponential delay |

---

## 5. Data Model & Database Design

### Core Entities

| Entity | Fields | Primary Key | Store |
|--------|--------|-------------|-------|
| **Video** | video_id, channel_id, title, description, status, duration, created_at, updated_at, view_count, like_count, thumbnail_url, manifest_url | video_id (sharded) | DynamoDB / Cassandra |
| **Channel** | channel_id, owner_id, name, description, subscriber_count, created_at | channel_id | DynamoDB |
| **Comment** | comment_id, video_id, author_id, text, created_at, parent_id (for threads) | comment_id (time-series) | Cassandra + Redis cache |
| **Like** | like_id, video_id, user_id, created_at | (video_id, user_id) composite | DynamoDB (check existence) + Redis sharded counter |
| **View** | view_id, video_id, user_id, timestamp | (video_id, timestamp) | Kafka topic + aggregated in Redis |
| **Recommendation** | video_id, candidate_id, rank, features | video_id, candidate_id | Elasticsearch + SageMaker |

### Database Selection Rationale

| Store | Purpose | Why |
|-------|---------|-----|
| **Amazon S3** | Raw video chunks, transcoded renditions, manifests, thumbnails | Unlimited scale, cheap storage, pre-signed URLs for secure upload/download, high durability (99.999999999%) |
| **DynamoDB** | Video metadata, channel metadata, like existence checks | Single-digit millisecond latency, automatic scaling, per-item TTL for old data, native integration with pre-signed URLs |
| **Cassandra** | High-write activity (view events, like events) | Linear scalability, no single write bottleneck, tunable consistency, wide-column for sparse data |
| **Elasticsearch** | Full-text search on titles, descriptions, tags | Powerful relevance scoring, faceted search, autocomplete, near-real-time indexing from event stream |
| **Redis** | Sharded view/like counters, hot video metadata, caching | Sub-millisecond reads, atomic INCR for sharded counters, pub/sub for event fan-out |
| **Kafka** | Event pipeline: upload complete → transcoding, view events → like aggregation | Durable log, replayability, fan-out to multiple consumers (transcoder, aggregator, analytics), exactly-once with transactions |

### Schema Design (DynamoDB - Videos Table)

| Attribute | Type | Notes |
|-----------|------|-------|
| `pk` | String | `VIDEO#${videoId}` |
| `sk` | String | `METADATA` (for single-item read) |
| `videoId` | String | Original UUID |
| `channelId` | String | Foreign key to Channel |
| `title` | String | |
| `description` | String | |
| `status` | String | `processing`, `ready`, `deleted` |
| `duration` | String | HH:MM:SS format |
| `createdAt` | Number | Epoch seconds |
| `updatedAt` | Number | Epoch seconds |
| `viewCount` | Number | Updated via batch aggregation |
| `likeCount` | Number | Updated via batch aggregation |
| `thumbnailUrl` | String | S3 key |
| `manifestUrl` | String | S3 key for HLS manifest |
| `ttl` | Number | TTL for old videos (e.g., 10 years) |

### Indexing Strategy
- **DynamoDB GSI:** `GSI1PK = "channel#${channelId}"`, `GSI1SK = createdAt` — query videos by channel
- **Elasticsearch:** Inverted index on `title`, `description`, `tags` — full-text search
- **Redis:** Sharded counters for `viewCount` and `likeCount` — atomic increment via Lua scripts

### Partitioning / Sharding
- **DynamoDB:** Video IDs hashed to ~200+ partitions for even distribution; channel GSIs co-locate videos by channel
- **Cassandra:** Row key = `video_id`, clustering columns for comments sorted by created_at; partition key ranges spread across cluster
- **Elasticsearch:** Shards auto-distributed across nodes; index routing based on video_id hash

### Data Lifecycle
- **Retention:** Videos kept indefinitely; metadata TTL after 10 years of inactivity
- **Archival:** After 2 years, transcoded renditions moved to S3 Glacier; original kept in Standard
- **Expiration:** View/like events older than 2 years aggregated and purged; counters updated incrementally

---

## 6. High-Level Architecture

### Overview Diagram (Mermaid - Generic)

```mermaid
graph TB
    Creator[Creator Client] -->|HTTPS| API[API Gateway / Load Balancer]
    API -->|Auth| Auth[Auth Service: JWT Validation]
    API -->|Upload Init| VideoSvc[Video Service]
    API -->|Playback Query| VideoSvc
    VideoSvc -->|Pre-signed URL| S3[Amazon S3: raw chunks / transcoded]
    VideoSvc -->|Metadata| DynamoDB[(DynamoDB: video metadata)]
    VideoSvc -->|Enqueue Job| Kafka[Apache Kafka: event pipeline]
    Kafka -->|Transcode Jobs| TWorker[Transcoding Workers: FFmpeg]
    TWorker -->|Output| S3
    TWorker -->|Metadata| DynamoDB
    S3 -->|Streaming| CDN[CloudFront / CDN Edge]
    CDN -->|HLS/DASH| Viewer[Viewer: Web/Mobile/TV]
    Viewer -->|Metadata Query| VideoSvc
    VideoSvc -->|View/Like Events| Kafka
    Kafka -->|Aggregate| AggWorker[Stream Processing: Flink/Spark]
    AggWorker -->|Update Counters| Redis[(Redis: sharded counters)]
    Redis -->|Read Cache| VideoSvc
    VideoSvc -->|Search Query| OpenSearch[(OpenSearch: full-text)]
    OpenSearch -->|Results| Viewer
```

### Overview Diagram (Mermaid - AWS-Specific)

```mermaid
graph TB
    Client[Client: Web/Mobile/TV] -->|HTTPS + DNS| Route53[Route 53]
    Route53 -->|TLS| CloudFront[CloudFront CDN]
    CloudFront -->|HTTP/2| ALB[Application Load Balancer]
    ALB -->|JWT Auth| APIGW[API Gateway]
    APIGW -->|Upload Init| VideoSvc[Video Service (ECS/Fargate)]
    APIGW -->|Playback Query| VideoSvc
    VideoSvc -->|Pre-signed URL| S3[S3: raw uploads, transcoded renditions, manifests]
    VideoSvc -->|Metadata| DynamoDB[(DynamoDB: video, channel metadata)]
    VideoSvc -->|Enqueue Job| MSK[Amazon MSK: Kafka-compatible event pipeline]
    MSK -->|Transcode Jobs| ECS[ECS Workers: FFmpeg / MediaConvert]
    ECS -->|Output renditions| S3
    ECS -->|Metadata update| DynamoDB
    S3 -->|Streaming| CloudFront
    CloudFront -->|HLS/DASH| Viewer
    Viewer -->|Metadata Query| VideoSvc
    VideoSvc -->|View/Like Events| MSK
    MSK -->|Aggregate| Flink[Amazon Flink: stream processing]
    Flink -->|Update counters| ElastiCache[(ElastiCache Redis: sharded counters)]
    Flink -->|Search index| OpenSearch[Amazon OpenSearch Service]
    OpenSearch -->|Results| Viewer
    VideoSvc -->|Recommendation| SageMaker[SageMaker: candidate generation + ranking]
```
```

### Component Responsibilities

| Component | Responsibility |
|-----------|---------------|
| **API Gateway / LB** | TLS termination, request routing, rate limiting, auth offloading |
| **Auth Service** | JWT validation, token introspection, scope-based access control |
| **Video Service** | Stateless API handler; generates pre-signed URLs; enqueues transcoding; serves metadata; orchestration |
| **Amazon S3** | Object storage for raw uploads, transcoded videos, manifests, thumbnails; durability and scale |
| **DynamoDB** | Video metadata, channel info, like existence; strong consistency for critical ops |
| **Kafka** | Event backbone: upload-complete, view events, like events, transcoding status |
| **Transcoding Workers** | FFmpeg-based workers; per-resolution encoding; segment generation (keyframe-aligned) |
| **CloudFront CDN** | Global edge network; caches popular manifests and segments; reduces origin egress |
| **Flink/Spark Workers** | Stream processing; aggregate view/like counts into sharded Redis; windowed analytics |
| **Redis** | Sharded counters for view/like; hot metadata cache; pub/sub for notification |
| **OpenSearch** | Full-text search index; updated from DynamoDB change stream or Kafka |

### Communication Patterns

- **Synchronous (HTTP/HTTPS):** Upload init, metadata queries, search, like/unlike, comment
- **Asynchronous (Kafka):** Upload complete → transcoding; view events → counter aggregation; like events → notification fan-out
- **CDN Fetch:** Viewer → edge → origin (on cache miss); origin returns segment or 302 to S3
- **Pub/Sub:** Redis pub/sub for real-time notification of new comments/likes to subscribed clients

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Upload → Transcode → Stream

#### 7.1 Upload Workflow

1. **Client → API Gateway:** `POST /upload/init` with `{title, description, tags}`
2. **API Gateway → Video Service:** Validate JWT, create upload record in DynamoDB (status=processing)
3. **Video Service → S3:** Generate pre-signed URL for multipart upload; return to client
   - Chunk size: 5 MB; total parts bounded by max file size / 5 MB
   - Content hash (SHA256) per part for dedupe and integrity
4. **Client → S3:** Upload chunks directly via pre-signed URLs (multipart/resumable)
   - Each chunk upload is idempotent: same part number + hash = no duplicate
   - Progress tracked per uploadId in DynamoDB
5. **Client → API Gateway:** `POST /upload/complete` after all chunks uploaded
6. **API Gateway → Video Service:** Mark upload complete in DynamoDB; enqueue transcoding job to Kafka
   - Job message: `{videoId, s3ObjectKey, uploaderId, metadata}`

**Rationale for chunked upload to S3 (not via origin):**
- Avoids origin bottleneck; uploads go directly to S3 (scale of 50 videos/sec is fine for direct S3)
- Resumable: client can resume from last successful chunk after network interruption
- Content hash dedupe: if same video already uploaded, S3 ETag match skips re-upload and transcoding

#### 7.2 Transcoding Workflow

1. **Kafka → Transcoding Worker:** Consumer reads upload-complete job; spawns FFmpeg job
2. **FFmpeg:** Decodes raw video; encodes into ladder of renditions:
   - 240p (300 kbps), 480p (800 kbps), 720p (2 Mbps), 1080p (5 Mbps), 4K (20 Mbps)
   - Each rendition cut into GOP-aligned segments (2-4 seconds each)
   - Keyframe-aligned cuts enable segment-Level parallel encoding and fast seek
3. **Worker → S3:** Each segment and manifest uploaded to S3; keys: `videos/${videoId}/renditions/240p/seg-001.ts`
4. **Worker → DynamoDB:** Update video status to `ready`; write manifest URL and rendition metadata
5. **Worker → Kafka:** Publish `transcoding-complete` message

**Why per-title encoding?**
- Not all videos need all resolutions; per-title optimization balances quality vs. storage
- Shorter videos can use fewer renditions; long-form gets full ladder
- Reduces transcoding compute by ~30% vs. fixed ladder for all videos

#### 7.3 Streaming Workflow (Playback)

1. **Viewer → CDN Edge:** Request video page → `GET /videos/v42` → API → metadata + manifest URL
2. **Viewer → CDN Edge:** `GET manifest.m3u8` (HLS) or `manifest.mpd` (DASH)
   - Manifest lists all available renditions with segment URLs and bitrates
3. **Viewer Player:** Downloads first segment at lowest bitrate; measures throughput
4. **Viewer → CDN Edge:** Fetches subsequent segments at adaptive bitrate:
   - If segment download time > threshold → switch to lower bitrate next segment
   - If download fast → switch to higher bitrate after 2-3 segments
5. **CDN Edge → Origin (on miss):** If segment not at edge:
   - CDN fetches from S3 origin
   - Origin returns segment; CDN caches per TTL (e.g., 24 hours for popular, 1 hour for long-tail)
   - Origin egress minimized; cache hit ratio ~80% for top 10% videos by views

**Rationale for HLS/DASH via CDN:**
- Adaptive bitrate follows bandwidth; no server-side streaming needed
- CDN carries 104 Tbps egress; origin only sees cache misses
- Segments are small (2-8 MB); easy to cache, easy to replace on update

#### 7.4 Like / Unlike Workflow (Sharded Counters)

1. **Client → API Gateway:** `POST /videos/${videoId}/like` with JWT
2. **API Gateway → Video Service:** Check if user already liked (DynamoDB `user_id` in like set)
   - If already liked: return current count (idempotent)
   - If new like: proceed
3. **Video Service → Redis:** Atomic increment on sharded counter key
   - Hash `videoId` → partition index (0..N-1, N=64 shards)
   - Lua script: `INCRBY counter:vid:v42:shard${hash} 1`
   - Total count = SUM across all shards (eventually consistent)
4. **Video Service → Kafka:** Publish `like-event` `{videoId, userId}`
5. **Kafka → Flink Aggregator:** Process like events in time windows
   - Update running totals in Redis and durable store (Cassandra)
   - Compensate for double-likes via per-user dedup state (TTL ~30 days)

**Why sharded counters?**
- Viral video: thousands of likes/sec on single video_id
- Single counter would be a write bottleneck; 64 shards parallelizes writes
- Eventual consistency acceptable: count lags by seconds; no one notices
- Read path: sum 64 shards on read (fast) or maintain running total in Redis

#### 7.5 Search Workflow

1. **Client → API Gateway:** `GET /search?q=design patterns`
2. **API Gateway → Video Service / OpenSearch:** Query full-text index
3. **OpenSearch:** Ranked results from inverted index on title+description+tags
4. **Results returned:** `{videoId, title, thumbnailUrl, score}` with pagination
5. **Index updated:** When video status changes to `ready`, push metadata to OpenSearch via:
   - DynamoDB Streams → Lambda → OpenSearch index update, OR
   - Kafka `transcoding-complete` → Flink → OpenSearch bulk update

**Why Elasticsearch/OpenSearch?**
- Near-real-time indexing (1-2 second latency acceptable for search)
- Powerful relevance scoring (BM25, phrase matching)
- Faceted filtering by channel, duration, upload date
- Handles 5B+ daily queries at scale

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Strategy |
|-------|-----------------|
| **API Gateway / Video Service** | Stateless; auto-scaled behind ALB; horizontal pods; scale based on CPU/RPS |
| **S3** | Infinite scale; partitioned across buckets/keys; multi-region for global latency |
| **DynamoDB** | On-demand mode; per-partition throughput auto-scales; add more partitions by key range |
| **Kafka** | Add brokers; increase partition count (upper bound: 1 partition/GB log); consumer groups scale |
| **Transcoding Workers** | Scale with queue depth; each worker processes one job at a time; autoscale on Kafka lag |
| **CDN** | Add edge locations; popular videos pre-staged; geo-routing via Anycast DNS |
| **Redis** | Cluster mode; shard counter distribution; add nodes to increase shard count |
| **OpenSearch** | Add nodes; increase shard count; index routing based on node capacity |

### Load Balancing

- **API Gateway:** ALB with round-robin or least-connections; health checks per pod
- **CDN:** Anycast DNS + origin group failover; weighted routing based on cache hit ratio
- **Kafka:** Broker metadata; leader election per partition; producer picks broker based on topic metadata
- **Transcoding:** Consumer group rebalancing when workers join/leave; partition assignment round-robin

### Fault Tolerance

| Failure | Mitigation |
|---------|-----------|
| **Transcoding worker dies** | Job returns to Kafka after timeout; another worker picks it up; idempotent encoding (same output for same input) |
| **S3 bucket loss** | S3 multi-AZ; cross-region replication for critical videos; fallback to secondary bucket |
| **DynamoDB partition hotspot** | Key rehashing; add GSIs; adjust shard key range |
| **Kafka broker loss** | Leader election; ISR (in-sync replicas) promotes new leader; producers retry on `NotLeaderForPartition` |
| **CDN edge cache full** | LRU eviction; push popular content; increase cache TTL for subscribed channels |
| **Redis node failure** | Cluster auto-failover; shard rebalancing; counters eventually consistent; fallback to summing DynamoDB |
| **Transcoding CPU spike** | GPU-accelerated workers; queue depth-based scaling; priority queue for breaking news / time-sensitive |

### Availability & Disaster Recovery

- **RTO (Recovery Time Objective):** < 30 minutes for transcoding pipeline; < 5 minutes for metadata service failover
- **RPO (Recovery Point Objective):** < 5 minutes of upload data (Kafka log retention 24h); < 1 minute of like/view events
- **Multi-region:** DynamoDB global tables for metadata; S3 cross-region replication; CDN multi-region by design
- **Backup:** S3 versioning; daily DynamoDB point-in-time recovery; Kafka log compaction
- **Failover:** Video service stateless; new instances pick up where left off; Kafka consumer groups rebalance

### Performance Optimization

- **Cache warming:** On popular video upload, pre-fetch segments to CDN edges; invalidate on transcoding update
- **Connection pooling:** HTTP keep-alive for CDN-origin; prepared statements for DynamoDB
- **Batch aggregation:** View/like counts aggregated every 30 seconds; reduces write amplification by 10-100×
- **Compression:** Thumbnails stored as WebP/AVIF (25-50% smaller than JPEG); manifests gzipped
- **Prefetch:** For subscribed channels, push new video metadata to viewer cache before explicit request

---

## 9. Security & Data Protection

### Authentication (Optional but Recommended)
- **OAuth 2.0 / OpenID Connect:** Login via Google/Apple/Amazon; JWT issued with claims
- **JWT scope claims:** `video:read`, `video:write`, `comment:write`, `like:give`
- **Token refresh:** Short-lived access tokens (15 min) + refresh tokens (30 days)
- **API Gateway:** JWT validation at edge; reject invalid/malformed tokens early

### Authorization (Optional)
- **Channel-level permissions:** Creator owns videos; admins can flag/remove; moderators review
- **Geo-restriction:** CDN signed URLs with country code; some content unavailable in certain regions
- **Age restriction:** Marking 18+ content; viewer must verify age to play

### Data Encryption
- **At rest:** S3 SSE-S3 (AES-256) for all objects; DynamoDB encryption at rest; Kafka encryption with TLS
- **In transit:** TLS 1.3 everywhere; API Gateway terminates TLS; CDN uses HTTPS; S3 transfer via HTTPS
- **Video content protection:** 
  - DRM (Widevine/ClearKey) for premium content — player decrypts in hardware
  - HLS AES-128 encryption per-segment; decryption key via CDN metadata API
  - Watermarking: transient watermark during playback for copyright enforcement

### PII / Sensitive Data
- **Minimization:** Store only essential PII (name, email); no credit card numbers in system
- **Masking:** Email addresses partially masked in public views (e.g., `r*****t@gmail.com`)
- **Retention:** User data retained per privacy policy; delete on request via API
- **Audit logging:** All metadata changes written to Kafka with user context; retained 1 year

### Abuse Prevention
- **Rate limiting:** API Gateway per-IP and per-user token bucket (100 req/min upload, 1000 req/min read)
- **Upload quotas:** Per-creator daily limit (e.g., 10 videos/day for free tier)
- **Spam prevention:** CAPTCHA on comment; content moderation pipeline (auto-flag + human review)
- **Bot detection:** Behavior analytics; challenge popular patterns (rapid like/unlike, comment spam)
- **Copyright:** DMCA takedown flow; Content ID matching against known corpus; transient watermarking

### Audit Logging
- **Who:** All API requests with JWT; admin actions; transcoding job completion
- **What:** Request path, parameters (redacted), response status, latency, userId
- **Where:** Kafka topic `audit-events`; consumed by Elasticsearch for dashboards; S3 archived daily
- **Why:** Security investigation; capacity planning; compliance (GDPR, CCPA)

---

## 10. Observability & Operations

### Metrics (Prometheus-style)

| Category | Metric | Description |
|----------|--------|-------------|
| **Traffic** | `youtube_uploads_total` | Total uploads (counter); rate per second |
| | `youtube_streams_total` | Total stream seconds (counter) |
| | `youtube_egress_bytes_total` | Egress bytes by CDN edge (counter) |
| **Latency** | `api_upload_latency_seconds` | Upload init + complete latency (histogram) |
| | `api_playback_latency` | Time to first frame (histogram) |
| | `cdn_cache_hit_ratio` | Fraction of requests served from edge (gauge) |
| **Error Rates** | `api_errors_total` | By status code and endpoint (counter) |
| | `transcode_failures_total` | FFmpeg failures (counter) |
| | `cdn_miss_total` | Origin fetch count (counter) |
| **Business** | `active_streams` | Concurrent viewers (gauge) |
| | `video_ready_latency` | Time from upload-complete to ready (histogram) |
| | `search_latency_ms` | Search response time (histogram) |

### Logging

- **Structured JSON logs** with correlation ID per request
- **Log correlation:** Request ID propagated via X-Request-ID header; traced across services
- **Key log sources:**
  - API Gateway access logs (request/response latency, IP, status)
  - Video service internal logs (job enqueue, errors, retries)
  - Transcoding worker logs (FFmpeg output, duration, errors)
  - Kafka consumer lag metrics (per-partition lag, under-replicated partitions)
  - CDN logs (edge requests, cache status, origin fetch details)
  - Redis metrics (hit/miss ratio, eviction count, latency)

### Distributed Tracing

- **OpenTelemetry** or **X-Ray** trace IDs propagated across HTTP and Kafka
- **Trace spans:** API Gateway → Video Service → DynamoDB/Kafka; Kafka → Transcoder; CDN → S3
- **Visualization:** Dashboards in CloudWatch/Grafana; latency hotspots identified; error propagation tracked
- **End-to-end:** Viewer request → CDN edge → origin → metadata DB → search — single trace shows full path

### Alerting

| Alert | Condition | Severity |
|-------|-----------|----------|
| High error rate | `api_errors_total/5m > 5%` | Critical |
| Transcoding backlog | Kafka lag > 10 min for transcoding topic | Warning |
| CDN cache miss spike | `cdn_miss_total/5m > 20% of total` | Warning |
| Redis memory pressure | Used > 80% of allocated | Critical |
| Search latency | `search_latency_ms/5m P99 > 2000ms` | Warning |
| DynamoDB throttling | `ThrottledRequests/5m > 1% of total` | Critical |
| S3 error rate | `1xxErrors/5m > 0.1%` | Critical |

### Operational Recovery

- **Runbooks:** Documented procedures for common incidents (transcoding backlog, CDN cache purge, DynamoDB throttling)
- **Chaos testing:** Regularly kill transcoding workers, S3 zones, Redis nodes; verify auto-recovery
- **Incident triage:** On-call rotation; dashboard-driven triage; blame-free post-mortem
- **Disaster recovery drill:** Monthly failover to secondary region; verify data consistency and cutover time

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions (with Rationale)

| Decision | Alternatives Considered | Rationale |
|----------|------------------------|-----------|
| **Chunked upload to S3 (not via origin)** | Upload via API server; server-side resize | Avoids origin bottleneck; enables direct client-S3 scale; resumable; idempotent |
| **Adaptive bitrate via HLS/DASH + CDN** | Progressive download (single MP4); server-side streaming | CDN carries 100+ Tbps egress; adaptive quality follows bandwidth; segments cacheable |
| **Sharded view/like counters in Redis** | Single DB row counter; per-event write to SQL | Shards parallelize writes for viral videos; eventual consistency acceptable; sub-ms reads |
| **Per-title encoding (not fixed ladder)** | Fixed 240p/480p/720p/1080p/4K for all videos | Per-title optimizes quality+storage balance; reduces compute by ~30%; shorter videos need fewer renditions |
| **Kafka as event backbone (not RabbitMQ/SQS)** | Direct service calls; SQS FIFO | Kafka: durable log, replayability, per-partition ordering, consumer groups, exactly-once with transactions |
| **Elasticsearch for search (not Algolia/Typesense)** | Database LIKE queries; no search index | OpenSource, full-text relevance, faceted filtering, near-real-time indexing, cost-effective at scale |
| **DynamoDB for metadata (not pure SQL)** | Single PostgreSQL table; sharded MySQL | Single-digit ms latency, automatic scaling, per-item TTL, no schema migrations for new fields |

### Alternatives Considered (and Why Rejected)

| Alternative | Why Rejected |
|------------|-------------|
| **Server-side transcoding only (no client chunked upload)** | Origin becomes bottleneck; no resumable upload; poor UX on flaky networks |
| **RTMP/MPEG-TS streaming (not HLS/DASH)** | Requires proprietary server; not HTTP-friendly; CDN support limited; harder adaptive bitrate |
| **Strong consistency for view counts** | Requires distributed lock per view; kills write throughput; no user-visible benefit |
| **All videos pre-encoded at upload time** | Wastes compute on long-tail videos never watched; storage too costly; 2.16 PB/day too fast |
| **No CDN; all origin-served** | 104 Tbps egress impossible from single data center; latency too high for global audience |
| **Single counter for likes (no sharding)** | Hot key on viral videos; write throughput limited to ~10K/sec per partition; not scalable |

### Bottlenecks & Limitations

- **Transcoding CPU:** FFmpeg encoding is CPU/GPU intensive; scale via queue + autoscale workers; per-title encoding reduces load
- **CDN cost:** 100+ Tbps egress is expensive; optimize by pre-pushing popular content; region-specific CDN strategies
- **Metadata hot keys:** Channel pages with millions of videos; mitigated by DynamoDB partitioning + Redis cache
- **Search relevance tuning:** Requires constant relevance judgment; dedicated team for relevance engineering
- **Live vs VOD pipeline duplication:** Live streaming requires separate pipeline (WebRTC → CDN); not duplicated in VOD design

### Future Improvements

- **Per-title encoding automation:** ML model predicts optimal bitrate ladder per video content type
- **AV1/Codec adoption:** Next-gen codec reduces bandwidth 30-50% vs. H.264 at same quality
- **Real-time recommendations:** Online ranking service with bandit feedback; model updated every 5 minutes
- **Edge transcoding:** CloudFront Functions or Lambda@Edge to generate thin manifests at edge; reduce origin round-trips
- **Blockchain-based rights management:** Provenance tracking for creator content; automated royalty distribution
- **Multi-language subtitles:** Auto-generated via Whisper ASR; stored as separate tracks in manifest

---

## Interview Summary

### Core Architectural Decisions (3-5 most important)

1. **Chunked multipart upload to S3 with pre-signed URLs** — Enables scalable, resumable video uploads without origin bottleneck; clients upload directly to object storage, reducing system complexity and cost.

2. **Adaptive bitrate streaming via HLS/DASH with CDN** — The 100+ Tbps egress cannot be served from origin; CDN carries the load, while origin only handles cache misses. HLS/DASH provides quality adaptation based on viewer bandwidth.

3. **Sharded counters for likes/views in Redis** — Viral videos can receive thousands of likes/sec; sharding across 64 Redis keys parallelizes writes while accepting eventual consistency (count lags by seconds, which is imperceptible).

4. **Per-title encoding ladder (not fixed for all videos)** — Balances quality, storage, and compute; shorter videos get fewer renditions; long-form gets full 240p-4K ladder; reduces transcoding load by ~30%.

5. **Kafka as the event backbone** — Durable log with replayability, fan-out to multiple consumers (transcoder, aggregator, audit), per-partition ordering for critical keys (uploader ID, video ID), and exactly-once processing with transactions.

### Biggest Technical Challenges

- **Egress at scale:** 100+ Tbps average outbound bandwidth; requires CDN offload and careful cache management to control origin costs.
- **Transcoding pipeline scale:** FFmpeg workers must keep up with 50+ uploads/sec; queue depth-based autoscaling and per-title encoding are essential.
- **Viral content hot keys:** A video going viral can overwhelm like/view counters; sharded Redis counters with eventual consistency are the pragmatic solution.
- **Metadata consistency at read scale:** 58,000 video metadata reads/sec requires aggressive caching (Redis) and read replicas; origin DB only on cache miss.

### Key Trade-offs

- **Consistency vs. scalability:** View/like counts use eventual consistency (sharded Redis) to achieve horizontal scalability; exact counts would require distributed locks that kill throughput.
- **Storage cost vs. compute cost:** Pre-encoding all resolutions at upload wastes compute on long-tail videos; per-title encoding optimizes but adds complexity.
- **Latency vs. throughput:** CDN cache TTL trade-off: shorter TTL fresher content but more origin fetches; longer TTL lower cost but stale segments.
- **Feature breadth vs. depth:** Live streaming is a separate design; including it in VOD would dilute focus and complicate the pipeline.

### Potential Follow-up Questions (Interviewer Could Explore)

1. **How would you handle 8K video uploads and streaming?** — AV1 codec; higher bitrates; CDN edge cache capacity; maybe on-demand encoding only for premium content.

2. **What if we needed strong consistency for like counts?** — Distributed consensus (Raft/ZooKeeper); per-user like tracking with deduplication; accept that exact counts are harder at scale.

3. **How do you handle content ID matching for copyright?** — Content ID service with fingerprinting ( perceptual hashing ); DMCA takedown workflow; transient watermarking during playback.

4. **How would you design for live streaming alongside VOD?** — Separate pipeline: WebRTC or RTMP ingest → transcoder (live) → low-latency CDN (CMAF); shared metadata and search; different latency targets (sub-3s vs. VOD's <2s start).

5. **What would you change if this were cost-optimized vs. scale-optimized?** — Fewer transcoding resolutions; longer CDN TTL; more aggressive cold storage; fewer shards; simpler search (database LIKE vs. full-text index).

---

## References & Source Material

- **Grokking System Design** — Design YouTube question walkthrough; estimation numbers (500 hrs/min, 1B hours watched/day, 2.5 Mbps avg bitrate)
- **Grokking System Design** — YouTube likes counter design; sharded counters; gossip protocol for distributed counts
- **Grokking System Design** — Kafka distributed messaging deep dive; partitions, offsets, replication, retention
- **Grokking System Design** — Flink stream processing deep dive; watermarks, windows, checkpoints, exactly-once
- **Awesome System Design** — YouTube solution; pre-signed URLs; media transcoding pipeline; CDN patterns
- **Awesome System Design** — Video sharing service case study; pre-signed upload URLs; protection options (DRM, AES, watermarking)
- **Awesome System Design** — Video view counter case study; quorum writes/reads; gossip protocol
- **System Design Explainer** — NOTES.md: YouTube key notes (chunked upload, transcoding pipeline, CDN, recommendations, estimates)
- **System Design Explainer** — Technology frequency: Redis, Kafka, Elasticsearch, CDN, Cassandra/DynamoDB, S3, JWT/OAuth
- **System Design Explainer** — Cross-cutting patterns: chunked/resumable upload, adaptive bitrate, content hash dedupe, idempotency, fan-out on write