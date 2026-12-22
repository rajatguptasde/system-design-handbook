# System Design: Design YouTube

## 1. Problem Understanding

### Problem Statement
Design a video sharing and streaming platform where users can upload videos, which are then transcoded into multiple resolutions and bitrates, and streamed to a global audience with adaptive quality. The system must support search, recommendations, comments, likes, and view counting at massive scale, where uploads are infrequent but views are extremely frequent.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What types of videos? | User-generated and professional content; mix of live and on-demand (VOD) |
| Live streaming support? | Yes — concurrent live viewers with low-latency delivery |
| Maximum video length/size? | Unlimited length; max 256GB file size (per awesome-system-design solution) |
| Monetization? | Ads, premium subscriptions — not in scope for core design |
| Geographic distribution? | Global audience; must support CDN-based edge delivery |
| Comment threading? | Yes — top-level comments and replies |
| Privacy settings? | Public, unlisted, private — must affect visibility and access |
| Recommendation algorithm? | Ranking based on relevance, recency, engagement — separate from core pipeline |
| Search scope? | Video titles, descriptions, tags, and optionally auto-generated captions |

### Scope & Assumptions
**In Scope:**
- Video upload (chunked, resumable) with pre-signed URLs
- Asynchronous transcoding pipeline: raw video → multiple encoded renditions (240p–4K) + HLS/DASH manifests
- Adaptive streaming via CDN: HLS and DASH segments served from edge locations
- Video metadata service: title, description, channel, status, view count, timestamps
- Search functionality: rank videos by title/description/tags
- Recommendation engine: per-user video suggestions
- Comment system: top-level comments and threaded replies
- Like/dislike system: per-video sentiment
- View count tracking: aggregated with eventual consistency
- Channel pages: list of videos per channel
- Supports both live streaming (RTMP ingest → transcoding → HLS output) and VOD

**Out of Scope:**
- Building proprietary transcoding engines (use FFmpeg-based workers)
- Third-party CDN contracts (assume AWS CloudFront / equivalent)
- Ad serving infrastructure
- User authentication/authorization details (use JWT / OAuth2)
- Mobile app SDKs (assume standard push/notification channels)
- DRM/encryption at source — can be added later via Widevine/FairPlay

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Creators** | Upload videos, manage channels, view analytics |
| **Viewers** | Watch videos, search, like, comment, subscribe |
| **Transcoders** | Background workers that encode raw video into multiple renditions |
| **Moderators** | Flag inappropriate content, enforce community guidelines |
| **Ad System** | Serves ads during playback (out of scope — separate service) |

---

## 2. Capacity Estimation

### User / Traffic Estimation (from grokking-system-design design-youtube.md)
| Metric | Value | Derivation |
|--------|-------|------------|
| **Upload rate** | 500 hours/minute (given) | Source: grokking-system-design |
| **Average video length** | 10 minutes (given) | Source: grokking-system-design |
| **Uploads per second** | ~50 videos/sec | 500 hrs/min × 60 min/hr = 30,000 hrs/day ÷ 10 min = ~50 videos/sec |
| **Daily uploads** | 4.32M videos/day | 50 × 86,400 seconds |
| **Annual uploads** | ~1.58B videos/year | 4.32M × 365 |

**Viewing Traffic:**
| Metric | Value | Derivation |
|--------|-------|------------|
| **Daily watch time** | 1B hours/day (given) | Source: grokking-system-design |
| **Average bitrate** | 2.5 Mbps (given) | Source: grokking-system-design |
| **Concurrent streams** | ~41.7M simultaneous | 1B hrs × 3,600 sec/hr ÷ 86,400 sec/day |
| **Daily page views** | 5B views/day (given) | Source: grokking-system-design |
| **Average QPS (metadata reads)** | ~58K reads/sec | 5B ÷ 86,400s |

**Storage Estimation:**
| Metric | Value | Derivation |
|--------|-------|------------|
| **Encoded storage per hour** | 3 GB/hour (given) | Source: grokking-system-design |
| **Daily storage growth** | ~2.2 PB/day | 720,000 hrs/day × 3 GB/hr |
| **Annual storage growth** | ~790 PB/year (~0.8 EB) | 2.2 PB × 365 |

**Bandwidth Estimation:**
| Metric | Value | Derivation |
|--------|-------|------------|
| **Average egress per stream** | 2.5 Mbps | Given |
| **Average egress bandwidth** | ~104 Tbps | 41.7M streams × 2.5 Mbps |
| **Daily egress** | ~9.0 PB/day | 104 Tbps × 86,400s ÷ 8,000 Mbps/Tbps |

### Key Observations
- **Read-heavy workload**: views far outnumber uploads (5B views vs 4.32M uploads daily)
- **Egress dominates**: 104 Tbps average outbound bandwidth cannot be served from origin — CDN is essential
- **Storage growth**: ~0.8 EB per year requires tiered storage (hot SSD → warm HDD → cold archival)
- **Transcoding is bottleneck**: CPU-intensive; must parallelize and queue efficiently

---

## 3. API Design

### REST Endpoints
| Method | Path | Description | Key Params | Response |
|--------|------|-------------|------------|----------|
| `POST` | `/api/v1/videos` | Create video metadata | `title`, `channel_id`, `description`, `status` (upload/processing/live/vod) | `{video_id, status, upload_url}` |
| `POST` | `/api/v1/uploads` | Resumable upload init | `video_size`, `content_type` | `{upload_id, chunk_size, pre_signed_url}` |
| `PUT` | `/api/v1/uploads/{upload_id}/chunks/{n}` | Upload chunk `n` | Chunk bytes | `{received: n}` |
| `POST` | `/api/v1/uploads/{upload_id}/complete` | Complete upload | — | `{video_id, status: "processing"}` |
| `GET` | `/api/v1/videos/{video_id}` | Get video metadata + playback info | — | `{video_id, title, channel, views, manifest_url, status}` |
| `GET` | `/api/v1/search` | Search videos | `q`, `page`, `per_page` | `{videos: [{id, title, thumbnail}], total}` |
| `POST` | `/api/v1/recommendations` | Get recommended videos | `user_id`, `limit` | `{videos: [{id, title, score}]}` |
| `POST` | `/api/v1/comments` | Add comment | `video_id`, `parent_id` (for replies), `content` | `{comment_id, content, author, created_at}` |
| `POST` | `/api/v1/likes` | Toggle like on video | `video_id` | `{video_id, liked: bool, like_count}` |

### Authentication & Authorization
- All write endpoints (`POST /videos`, `PUT /chunks`, `POST /comments`, `POST /likes`) require JWT/OAuth2 auth
- Read endpoints can be public or auth-qualified
- Channel ownership enforced for upload/update operations
- Like is idempotent: calling `POST /likes` twice toggles the state

### Pagination & Filtering
- Default `per_page: 20`, max `per_page: 100`
- Search supports `q` parameter with basic tokenization on title/description
- Filter by: `channel_id`, `status` (processing/published), `date_range`

### Error Handling
| Error Code | Situation | Retryable |
|------------|-----------|-----------|
| 400 | Bad request (invalid chunk, validation) | No |
| 401 | Unauthorized (invalid/missing JWT) | No |
| 403 | Forbidden (not owner, not public) | No |
| 404 | Video not found | No |
| 409 | Conflict (duplicate upload, chunk already received) | Yes |
| 429 | Rate limit exceeded | Yes |
| 500 | Transcode service internal error | Yes |
| 503 | Service unavailable, queue full | Yes |

---

## 4. Data Model & Database Design

### Core Entities & Relationships
```
Channel (1) — (N) Video
Video (1) — (N) Comment
Video (1) — (N) Like
Video — many Renditions (transcoded versions)
```

### Database Selection & Rationale
| Store | Purpose | Justification |
|-------|---------|---------------|
| **DynamoDB** | Primary video metadata store | Key-value access by video_id; single-digit millisecond latency; on-demand scaling for read-heavy workload; TTL for old videos |
| **Elasticsearch** | Full-text search | Tokenized search on titles, descriptions, tags; faceted filtering; supports auto-complete; eventual consistency from DynamoDB event stream |
| **Redis** | Hot counters & caching | View counts (hot videos), like counts, session caching, rate limiting; TTL-based expiry; pub/sub for real-time notifications |
| **Kafka** | Event backbone | Upload completion → transcoding trigger; view events → view count increment; like events → like count; comment events; fan-out to recommendation service |
| **S3 (object storage)** | Video bytes & renditions | Immutable video files; encoded segments (m3u8 manifests, .ts chunks); cost-effective at scale; lifecycle policies for tiering |
| **PostgreSQL** | Channel metadata, user data | Transactional consistency for channel data; relational queries for subscriptions, playlists; not performance-critical path |

### Schema Design

**DynamoDB: videos table**
| PK | SK | Attributes |
|-----|-----|------------|
| `VIDEO#${video_id}` | `META` | `title`, `description`, `channel_id`, `status`, `created_at`, `updated_at` |
| `VIDEO#${video_id}` | `STATS` | `view_count`, `like_count`, `dislike_count` |
| `CHANNEL#${channel_id}` | `VIDEOS` | Sort by `created_at` DESC — list videos per channel |

**Elasticsearch: videos index**
| Field | Type | Description |
|-------|------|-------------|
| `video_id` | keyword | Unique identifier |
| `title` | text | Full-text search |
| `description` | text | Full-text search |
| `tags` | keyword | User-assigned tags |
| `channel_id` | keyword | Filter |
| `view_count` | integer | Ranking factor |
| `created_at` | date | Sorting / recency |

**Redis: hot keys**
| Key | Value | TTL |
|-----|-------|-----|
| `video:views:${video_id}` | integer count | 30 days (hot) → batch aggregate to DynamoDB |
| `video:likes:${video_id}` | integer count | 30 days |
| `user:liked:${video_id}:${user_id}` | boolean | Session-level |

**S3: object keys**
| Path | Content |
|------|---------|
| `raw/${video_id}.mp4` | Original upload |
| `renditions/240p/${video_id}.m3u8` | HLS manifest |
| `renditions/240p/${video_id}/seg%03d.ts` | Video segments |
| `manifest/${video_id}.m3u8` | Master manifest (all resolutions) |

### Indexing Strategy
- **DynamoDB**: Primary key access patterns only; no secondary indexes needed for core lookups
- **Elasticsearch**: Inverted index on `title`, `description`; field data on `view_count` for ranking; geo-filtering if adding location search
- **Redis**: In-memory hash map; no complex indexes needed

### Partitioning / Sharding
- **DynamoDB**: Video table partitioned on `video_id` (hash key); hot videos may exceed single partition — use composite PK `CHANNEL#${channel_id}#VIDEO#${video_id}` for skew mitigation, or employ hot-key sharding (split popular video stats into sub-keys)
- **Elasticsearch**: Index auto-partitioned across shards (default 5); rebalance as index grows; use routing for custom shard distribution
- **S3**: Key space is globally unique; no logical partitioning needed — leverage prefix partitioning across buckets/regions if needed

### Data Lifecycle
- **Raw uploads**: Retain in S3 Glacier Deep Archive after 365 days
- **Encoded renditions**: Keep in S3 Standard for 365 days, then transition to Infrequent Access
- **View/like logs**: Aggregate daily; keep raw event stream in Kafka 30 days, then compacted
- **Comments**: Retain indefinitely; soft-delete with `is_deleted` flag

---

## 5. High-Level Architecture

### Architecture Diagram (Generic)
```mermaid
graph TB
    Creator[Creator Client] -->|HTTPS| API[API Gateway / Load Balancer]
    API -->|JWT Auth| UploadSvc[Upload Service]
    API -->|Auth| MetaSvc[Metadata Service]
    API -->|Auth| SearchSvc[Search Service]
    API -->|Auth| RecSvc[Recommendation Service]
    API -->|Auth| CommentSvc[Comment Service]
    API -->|Auth| LikeSvc[Like Service]
    
    UploadSvc -->|Pre-signed URL| S3[Object Storage: S3]
    UploadSvc -->|Complete event| Kafka[Kafka Topic: video-uploads]
    
    Kafka -->|Transcode trigger| Transcode[Transcoding Workers]
    Transcode -->|Encoded segments & manifests| S3
    
    S3 -->|Segments & manifests| CDN[CDN Edge Network: CloudFront / equivalent]
    CDN -->|HLS/DASH segments| Player[Player Client]
```

## 6. AWS-Specific Architecture Diagram

```mermaid
graph TB
    Client[Client] -->|HTTPS| VPC[VPC]
    VPC -->|TLS| ALB[Application Load Balancer]
    ALB -->|JWT Auth| APIGW[API Gateway (REST)]
    APIGW -->|Auth| Lambda[Lambda Functions]
    Lambda -->|Metadata reads/writes| DynamoDB[(DynamoDB Table)]
    Lambda -->|Publish events| MSK[Amazon MSK (Kafka)]
    MSK -->|Transcode trigger| MediaConvert[AWS Elemental MediaConvert]
    MediaConvert -->|Encoded renditions| S3[Amazon S3]
    S3 -->|HLS/DASH manifests & segments| CloudFront[Amazon CloudFront]
    CloudFront -->|Low-latency playback| Player[Player Client]
    Lambda -->|Cache hits| ElastiCache[(ElastiCache Redis)]
    Lambda -->|Full-text search| OpenSearch[Amazon OpenSearch Service]
    Lambda -->|Model inference| SageMaker[SageMaker]
    EventBridge[EventBridge] -->|Workflow orchestration| StepFn[Step Functions]
    StepFn -->|Media pipeline coordination| MediaConvert
    Client -->|DNS resolution| Route53[Route 53]
```
    
    MetaSvc -->|Read/Write| DynamoDB[DynamoDB: Video Metadata]
    MetaSvc -->|Write events| Elasticsearch[Elasticsearch: Search Index]
    MetaSvc -->|Read| Redis[(Redis Cache)]
    
    RecSvc -->|Consume events| Kafka
    RecSvc -->|Query| Elasticsearch
    RecSvc -->|Cache| Redis
    
    CommentSvc -->|Write| DynamoDB
    CommentSvc -->|Publish| Kafka
    
    LikeSvc -->|Atomic incr| DynamoDB
    LikeSvc -->|Publish event| Kafka
    LikeSvc -->|Update| Redis
    
    MetaSvc -->|Publish view events| Kafka
    ViewCounter[View Counter Service] -->|Consume| Kafka
    ViewCounter -->|Batch update| DynamoDB
    ViewCounter -->|Update| Redis
```

### Component Responsibilities
| Component | Responsibility |
|-----------|--------------|
| **API Gateway / LB** | TLS termination, request routing, rate limiting, JWT validation |
| **Upload Service** | Generate pre-signed URLs; validate chunk receipt; orchestrate upload completion |
| **Metadata Service** | CRUD on video metadata; interact with DynamoDB; publish events to Kafka |
| **Transcoding Workers** | FFmpeg-based encoding; per-title encoding; generate HLS/DASH manifests |
| **Kafka** | Event backbone: upload complete, view, like, comment; fan-out to downstream services |
| **DynamoDB** | Video metadata, counters; strong consistency for critical reads; TTL expiration |
| **Elasticsearch** | Full-text search; ranking; faceted navigation |
| **Redis** | Hot counter caching; rate limiting; session data; pub/sub |
| **CDN** | Serve video segments from edge; cache manifests; reduce origin egress to ~miss-only |
| **Player** | Download manifest; adaptive bitrate selection; segment fetches |

### Communication Patterns
- **Synchronous (HTTP/HTTPS)**: All API calls; upload chunk upload; metadata queries; search; recommendations; comments; likes
- **Asynchronous (Kafka)**: Upload completion → transcoding; view event → counter increment; like event → counter update; comment → publish; recommendation candidate generation
- **CDN fetch**: Player → CDN edge for segments; CDN origin miss → S3 retrieval

---

## 6. Deep Dives & Critical Workflows

### Core Workflow 1: Video Upload (Chunked Resumable)
1. **Client** calls `POST /api/v1/videos` with metadata → **Metadata Service** creates video record in `PENDING` status, returns `video_id` and `upload_id`
2. **Client** obtains pre-signed URL from **Upload Service** → uploads chunks directly to **S3** via `PUT` with multipart/resumable upload
3. **Each chunk upload** includes `chunk_number` and `etag`/checksum for idempotency
4. **Client** calls `POST /api/v1/uploads/{upload_id}/complete` → **Upload Service** validates all chunks received, stores S3 object keys, marks video `PROCESSING`
5. **Upload Service** publishes `video-upload-complete` event to **Kafka** with `video_id` and S3 `raw` key
6. **Transcoding Workers** consume event, trigger FFmpeg pipeline

**Rationale for chunked upload**: No need to hold entire video in memory; resume after network failure; parallel chunk upload; idempotent chunk receipt (same chunk number overwrites without duplicate effect).

### Core Workflow 2: Playback (Adaptive Streaming)
1. **Player** calls `GET /api/v1/videos/{video_id}` → **Metadata Service** returns `{manifest_url, title, ...}` — single metadata read
2. **Player** fetches master manifest (`manifest/${video_id}.m3u8`) from **CDN** — lists all available renditions (240p, 360p, 480p, 720p, 1080p, 4K) with segment URLs
3. **Player** fetches first segment at lowest bitrate to start playback quickly
4. **Player** measures segment fetch time (bandwidth estimate) → selects next segment bitrate:
   - Fast fetch → higher bitrate
   - Slow fetch → lower bitrate
   - Switch within 2–3 segments based on conditions
5. **CDN** serves segment from edge cache; origin miss fetches from **S3**, caches at edge, returns to player

**Adaptive Bitrate (ABR) rationale**: Prevents rebuffering; quality follows available bandwidth; seamless quality switches; player-side decision keeps logic simple and avoids server round-trips per segment.

### Core Workflow 3: View Count Tracking (Eventual Consistency)
1. **Player** fetches segment from CDN — each segment fetch triggers a **view event** published to **Kafka** (async, at-least-once)
2. **View Counter Service** consumes events from Kafka — increments in-memory Redis counter (`video:views:${video_id}`)
3. **Batch aggregator** every 60 seconds: flush Redis counters to **DynamoDB** `STATS` SK, resetting Redis
4. **Dashboard/API** reads from DynamoDB (eventually consistent) or Redis (hot videos)

**Rationale**: Updating DynamoDB per view (58K/sec) would cause throttling and high latency. Eventual consistency is acceptable — view counts lag by ~1 minute, which viewers don't notice. Hot videos get Redis cache; cold videos read from DynamoDB.

### Core Workflow 4: Like/Dislike (Idempotent)
1. **User** calls `POST /api/v1/likes` with `video_id` → **Like Service** checks Redis `user:liked:${video_id}:${user_id}`
2. If not liked: atomically increment DynamoDB `like_count`, set Redis key with TTL, publish `like-event` to Kafka
3. If already liked: atomically decrement DynamoDB `like_count`, delete Redis key, publish `like-removed-event` to Kafka
4. **Like Service** returns current like count

**Idempotency**: The operation is inherently idempotent — toggling state. Redis check prevents double-counting. DynamoDB update is the source of truth; Redis is a read-through cache.

### Core Workflow 5: Search
1. **User** calls `GET /api/v1/search?q=query` → **Search Service** queries **Elasticsearch**
2. **Elasticsearch** ranks by: text relevance (title/description match) × recency × view_count boost
3. **Results** returned with `video_id, title, thumbnail, view_count`
4. **Cache** hot search results in Redis for 5-minute TTL

**Why Elasticsearch**: Full-text search with ranking, faceting, and auto-complete. DynamoDB is not suitable for free-text search. Eventual consistency from DynamoDB stream is acceptable — search results may lag by ~1 minute after upload.

### Core Workflow 6: Recommendation Engine
1. **Recommendation Service** consumes events from Kafka: `upload-complete`, `view`, `like`, `comment`
2. **Builds candidate pool** per user based on: watched history, liked videos, subscribed channels
3. **Ranks candidates** using a learned model (e.g., LightGBM) features: recency, engagement, category match, trending
4. **Stores ranked results** in Redis `rec:${user_id}` with TTL of 1 hour
5. **API** `GET /recommendations?user_id=X` reads from Redis, returns top-10

**Why async**: Recommendation computation is CPU-intensive and can be done in batch; real-time response requires sub-100ms latency, which Redis read satisfies.

---

## 7. Bottlenecks and Trade-offs

### Bottleneck 1: Transcoding CPU
- **Problem**: FFmpeg encoding is CPU-intensive; 500 hrs/min upload → constant transcoding load
- **Solution**: Autoscale transcoding workers on Kafka queue depth; use GPU-accelerated encoding; per-title encoding (optimize keyframes per video content, not fixed ladder)
- **Trade-off**: GPU workers cost more but finish faster; per-title encoding requires upfront analysis but reduces bitrate waste

### Bottleneck 2: CDN Egress Bandwidth
- **Problem**: 104 Tbps average egress cannot be served from origin
- **Solution**: CDN holds popular videos at edge; long-tail videos origin-only; pull-based caching on demand
- **Trade-off**: First view of long-tail video incurs origin latency; but subsequent views cached; pre-warming unpopular videos wastes storage

### Bottleneck 3: Hot Video Metadata Reads
- **Problem**: 58K metadata reads/sec for popular videos
- **Solution**: Redis cache with 30-day TTL for view/like counts; warm frequently accessed videos' metadata in Redis; DynamoDB on-demand mode for cold videos
- **Trade-off**: Redis cache staleness (eventual consistency); cache eviction under pressure requires LRU management

### Bottleneck 4: Kafka Throughput
- **Problem**: High event rate: upload complete, view, like, comment events
- **Solution**: Kafka partitioned by `video_id`; consumer groups for parallel processing; retention of 24 hours sufficient for view/count aggregation
- **Trade-off**: Partition skew on popular videos; use composite key or salting technique

### Trade-offs Considered & Rejected

| Decision | Alternative | Rationale for Selection |
|----------|-------------|------------------------|
| **Chunked upload to S3 vs single PUT** | Single PUT with client-side streaming | Chunked handles network failures; single PUT would require client to retransmit entire video on any interruption |
| **DynamoDB vs PostgreSQL for metadata** | PostgreSQL with read replicas | DynamoDB gives single-digit ms latency at any scale; PostgreSQL would need sharding and connection pooling, adding complexity |
| **Redis caching vs no caching for view counts** | Per-view DynamoDB updates | 58K writes/sec would throttle DynamoDB on-demand; Redis reduces writes by 99%+ with acceptable staleness |
| **Kafka vs RabbitMQ for event backbone** | RabbitMQ | Kafka's throughput, log compaction, and consumer group flexibility better suit the high-event-volume, at-least-once pattern |
| **Per-title encoding vs fixed ladder** | Fixed 240p/360p/480p/720p/1080p ladder | Per-title encoding adapts bitrate ladder to video content complexity; fixed ladder wastes bitrate on simple videos and lacks quality on complex ones |
| **Live vs VOD separate pipelines** | Single pipeline for both | Live requires RTMP ingest, real-time transcoding, low-latency HLS (LL-HLS); VOD can batch transcode; separate pipelines avoid head-of-line blocking |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
- **API Gateway / Services**: Stateless; scale horizontally behind ALB; add instances as Kafka consumer group
- **Transcoding Workers**: Scale based on Kafka queue depth; each worker processes one segment at a time; auto-scaling group with CPU/GQ metrics
- **DynamoDB**: On-demand capacity mode; auto-scales read/write; partition key design avoids hot spots
- **Elasticsearch**: Auto-sharding; add nodes as index grows; snapshot-based backup
- **Redis**: Cluster mode; hash slots distributed; add nodes to increase capacity
- **CDN**: Stateless edge nodes; add edge locations via CDN provider; no action needed from us

### Load Balancing
- **DNS + Health Checks**: Route 53 / ALB distributes across regions/instances
- **Kafka Consumer Groups**: Parallel consumption; each consumer handles partition subset
- **CDN Anycast**: Global IP anycast routes viewer to nearest edge

### Fault Tolerance
- **S3**: 99.999999999% durability; multi-AZ; cross-region replication for DR
- **Kafka**: Replicated partitions (factor 3); leader election; ISR (in-sync replicas)
- **DynamoDB**: Multi-AZ; automatic failover; TTL for automatic expiration
- **Redis**: Cluster mode with replication; failover of primary nodes
- **Transcoding Workers**: Stateless; if worker dies, message returns to queue; no in-flight state lost

### Availability & DR
- **RTO (Recovery Time Objective)**: <30 minutes for full recovery
- **RPO (Recovery Point Objective)**: <5 minutes of data loss (Kafka retention; DynamoDB TTL)
- **Multi-region**: DynamoDB Global Tables for cross-region replication; S3 cross-region replication; CDN multi-region by design
- **Backup**: Daily DynamoDB snapshots; Elasticsearch snapshot to S3; Kafka log compaction

### Performance Optimization
- **ABR player**: Switches bitrate within 2-3 segments; minimizes rebuffering
- **Cache warmers**: Pre-fetch popular video manifests to CDN edge before peak hours
- **Connection pooling**: HTTP keep-alive for metadata API calls; reduce TLS handshake overhead
- **Batch aggregates**: View/like counts aggregated in 60s windows; reduces per-write cost by 99%

---

## 9. Security & Data Protection

### Authentication
- **JWT/OAuth2** issued by identity provider; validated at API Gateway
- **Short-lived access tokens** (15 min) with refresh via refresh token flow
- **API Gateway** rejects requests with invalid/missing auth headers

### Authorization
- **Channel ownership**: Only video uploader can modify/delete their video
- **Public/unlisted/private**: Affects search visibility and playback access control
- **Like/comment**: Authenticated users can like/comment; content visibility depends on video privacy settings

### Data Encryption
- **In transit**: TLS 1.3 everywhere (API Gateway, client ↔ service, service ↔ service via VPC endpoints)
- **At rest**: 
  - S3: SSE-S3 or SSE-KMS for video objects
  - DynamoDB: AWS managed KMS encryption
  - Elasticsearch: TLS + index-level encryption
- **Video content protection**: 
  - HLS with AES-128 encryption for DRM-protected content (optional)
  - Signed URLs for segment access (prevent hotlinking)

### PII / Sensitive Data
- **Minimal PII**: Names, emails stored in user table (separate from video metadata)
- **Masking**: Never expose raw PII in error logs or public APIs
- **Retention**: User data retained per privacy policy; video metadata can be deleted on user request

### Abuse Prevention
- **Rate limiting**: Token bucket at API Gateway (100 req/min per IP; 1000 req/min per authenticated user)
- **Upload validation**: File type, size limits, virus scanning on raw upload (via third-party scanner)
- **Spam prevention**: Throttle comments per user (max 5/min); content moderation queue for first N comments
- **Copyright**: Content ID / fingerprinting (out of scope; integrate with third-party service)

### Audit Logging
- **CloudTrail**: All S3 API calls logged
- **API Gateway**: Request/response logging (redacted) for security events
- **Kafka**: Event log with user_id, video_id, event_type, timestamp — immutable append-only
- **Retention**: 1 year for security audits; 30 days for operational troubleshooting

---

## 10. Observability & Operations

### Metrics (Prometheus-style)
| Metric | Type | Description |
|--------|------|-------------|
| `api_requests_total` | Counter | Total API requests by endpoint and status code |
| `api_latency_seconds` | Histogram | Request latency p50/p95/p99 by endpoint |
| `kafka_consumer_lag` | Gauge | Consumer lag per partition; alerts if > 10k messages |
| `transcode_queue_depth` | Gauge | Number of queued transcoding jobs; auto-scaling trigger |
| `s3_egress_bytes_total` | Counter | Total egress bytes from S3; should match CDN logs |
| `cdn_cache_hit_ratio` | Ratio | CDN cache hit rate; target >90% for popular videos |
| `dynamodb_throttled_requests` | Counter | DynamoDB throttles per second; should be ~0 |
| `redis_evictions_total` | Counter | Redis evictions under memory pressure |
| `view_counter_redis_hits` | Counter | Redis cache hits for view counts |
| `search_latency_ms` | Histogram | Elasticsearch search latency |

### Logging
- **Structured JSON logs** with correlation ID per request
- **Log correlation**: Trace ID propagated across services (Kafka event key, HTTP header)
- **Log destinations**: CloudWatch / ELK stack; searchable by service, error type, time range
- **Key logs**: Upload completion, transcode start/complete, view events, like events, errors with stack traces

### Distributed Tracing
- **OpenTelemetry** or **X-Ray** trace IDs propagated through:
  - HTTP requests (header `X-Trace-Id`)
  - Kafka events (key includes video_id for correlation)
  - DynamoDB queries (attribute `trace_id` if needed)
- **Trace view**: End-to-end from client playback → metadata API → CDN → segment fetch; or upload → transcoding → storage

### Alerting
| Condition | Severity | Action |
|-----------|----------|--------|
| CDN cache hit ratio < 80% for > 5 min | Critical | Investigate origin latency; check for cache invalidation storms |
| Kafka consumer lag > 10k messages per partition | Warning | Scale transcoding workers; check FFmpeg worker health |
| DynamoDB throttling > 1% of reads | Critical | Enable on-demand mode; increase read capacity; review query patterns |
| Redis memory > 80% | Warning | Scale Redis cluster; review TTL/expiry policies |
| Transcode worker crash rate > 5/min | Critical | Restart workers; check FFmpeg availability; review input file corruption |
| Playback error rate > 2% | Warning | Check segment corruption; CDN configuration; origin S3 health |

### Operational Recovery
- **Incident triage**: Check CloudWatch dashboards; Kafka lag; DynamoDB throttling; Redis memory
- **Runbooks**: 
  - *High transcoding lag*: Scale worker group; check for input file format issues
  - *CDN cache miss spike*: Invalidate popular videos; check S3 object permissions
  - *DynamoDB throttling*: Switch to on-demand; review hot key patterns; apply composite keys
  - *Redis full*: Add nodes; increase memory; shorten TTL on non-critical keys
- **Disaster recovery**: Failover to secondary region; DynamoDB Global Tables; S3 CRR; CDN already multi-region

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions
| Decision | Rationale |
|----------|-----------|
| **Chunked upload to S3 with pre-signed URLs** | Handles network resiliency; avoids holding entire video in memory; idempotent chunk receipt; standard pattern for large file uploads |
| **Asynchronous transcoding via Kafka** | Decouples slow, CPU-intensive transcoding from fast upload path; enables parallel encoding; queue buffers handle traffic spikes |
| **Per-title adaptive bitrate with CDN** | ABR prevents rebuffering; CDN carries 104 Tbps egress; origin only serves cache misses; cost-effective at scale |
| **Eventual consistency for view/like counts** | 58K writes/sec would overwhelm strongly consistent store; 1-minute lag imperceptible to viewers; Redis cache provides hot-path performance |
| **DynamoDB for metadata + Elasticsearch for search** | DynamoDB gives millisecond key-value access; Elasticsearch provides full-text ranking; separate stores avoid compromising either use case |
| **Redis for hot counters + DynamoDB for source of truth** | Redis provides sub-millisecond read; DynamoDB is durable source; batch aggregation reduces write cost by 99%+ |
| **Separate live and VOD pipelines** | Live requires low-latency RTMP ingest + LL-HLS; VOD can batch transcode; mixing them causes head-of-line blocking and complicates scaling |

### Alternatives Considered
| Alternative | Why Rejected |
|-------------|--------------|
| **Single monolithic transcoding service** | Would be single point of failure; cannot parallelize per-video; queue-based pipeline is more resilient |
| **Strong consistency for view counts (per-view DynamoDB update)** | Too many writes (58K/sec); high cost; throttling; unnecessary precision for viewer-facing count |
| **All metadata in a single SQL database** | Would require sharding, connection pooling, read replicas; millisecond latency not guaranteed at scale; DynamoDB is simpler for key-value patterns |
| **No CDN — serve all video from origin** | 104 Tbps egress cost prohibitive; origin servers cannot handle global traffic; CDN is industry standard for video |
| **Single fixed bitrate ladder for all videos** | Wastes bitrate on simple videos; insufficient quality for complex content; per-title encoding optimizes per video |
| **RabbitMQ instead of Kafka** | Lower throughput; no log compaction; not ideal for at-least-once with consumer groups; chosen Kafka for system scale |

### Bottlenecks & Limitations
- **Transcoding CPU**: Headroom limited by FFmpeg/GPU availability; vertical scaling has diminishing returns
- **CDN cache cold starts**: Long-tail videos on first view experience origin latency; no perfect solution without pre-warming all videos
- **Hot key skew**: Extremely popular videos (e.g., MrBeast uploads) may exceed single DynamoDB partition; mitigated with hot-key sharding
- **Search latency**: Elasticsearch cluster size limits search throughput; shard count must grow with index
- **Kafka retention cost**: Long-term event retention requires disk space; compaction helps but retained keys grow

### Future Improvements
- **Per-title encoding**: Already in roadmap; optimize keyframe placement per video content complexity
- **AV1/HEVC codec adoption**: Higher compression → lower bandwidth; broader player support evolving
- **AI-powered thumbnail generation**: Auto-generate engaging thumbnails from video frames
- **Real-time comment overlay**: WebSocket-based live comments for live streams (separate from VOD)
- **Watch party feature**: Sync playback across multiple users; shared control plane
- **Edge transcoding**: Move FFmpeg to CDN edge (e.g., CloudFront Lambda@Edge) for faster manifest generation

---

## Interview Summary

### Core Architectural Decisions (3–5 most important)
1. **Chunked resumable upload to S3 with pre-signed URLs** — solves network resilience, avoids memory pressure, enables parallel upload, and is the industry standard for large video files.
2. **Asynchronous transcoding pipeline via Kafka** — decouples the slow, CPU-intensive encoding from the fast upload path; enables parallel workers, queue buffering for traffic spikes, and fault isolation.
3. **Adaptive bitrate streaming via CDN** — the 104 Tbps egress bandwidth cannot be served from origin; CDN carries the load; ABR ensures playback quality follows available bandwidth.
4. **Eventual consistency for view/like counts with Redis caching** — 58K metadata reads/sec would throttle a strongly consistent store; eventual consistency with 1-minute lag is imperceptible to viewers; Redis provides sub-millisecond hot-path performance.
5. **DynamoDB + Elasticsearch dual-store pattern** — DynamoDB gives millisecond key-value access for metadata; Elasticsearch provides full-text search with ranking; separating the stores avoids compromising either use case.

### Biggest Technical Challenges
- **Transcoding at scale**: 500 hours of video per minute must be encoded into multiple resolutions; requires autoscale GPU/CPU workers, per-title encoding, and queue management.
- **104 Tbps egress bandwidth**: No origin can serve this; CDN is non-negotiable; must design for cache hit ratios and long-tail cold starts.
- **Hot key skew on popular videos**: A viral video's metadata and counters can exceed single partition limits; requires sharding and composite key design.
- **Search relevance at scale**: 5B daily views means new videos constantly; ranking must balance recency, engagement, and relevance; Elasticsearch with learned reranking.

### Key Trade-offs
- **Transcoding latency vs quality**: Faster encoding (preset=fast) produces larger files; slower preset (preset=slow) produces smaller files at cost of encoding time.
- **CDN cache coverage vs storage cost**: Pre-caching all videos at every edge wastes storage; on-demand pulling gives slower first view for long-tail content.
- **Consistency vs latency for counters**: Strong consistency per-view writes adds latency and cost; eventual consistency with batch aggregation reduces cost but introduces staleness.
- **Feature completeness vs launch speed**: Live streaming (LL-HLS, WebRTC) vs VOD only; starting with VOD and adding live later is a common incremental approach.

### Potential Follow-up Questions
1. **How do you handle content ID / copyright enforcement?** — Integrate with third-party Content ID service (e.g., Audible Magic, Google Content ID); fingerprint audio/video segments against database; flag or block matches.
2. **What happens if a creator uploads a 4K video but viewers only have 1Mbps?** — ABR automatically selects 360p or 240p rendition; player switches based on measured bandwidth; lowest rendition (240p) ensures playback even on mobile networks.
3. **How do you prevent video piracy?** — HLS with AES-128 encryption; signed URLs for segments; DRM (Widevine/FairPlay) for premium content; watermarking for unregistered users; region-based access controls.
4. **How do you manage storage costs for the exabyte-scale data?** — Lifecycle policies: 30 days Standard → 90 days Infrequent Access → 365 days Glacier → permanent deletion; tiered storage based on watch frequency; delete unclaimed videos after TTL.
5. **How would you modify this design for 10x scale?** — Shard DynamoDB further; increase Kafka partitions; multi-region deployment with Global Tables; edge computing for transcoding; cost optimization via spot instances for workers.