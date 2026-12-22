# System Design: Design Netflix

## 1. Problem Understanding

### Problem Statement
Design a global video streaming platform (like Netflix) that supports on-demand video streaming, adaptive bitrate streaming, personalized recommendations, and global content delivery. The system must handle massive scale: millions of concurrent streams, petabytes of stored video, and global reach with low latency.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Curated catalog vs user-generated?** | Curated: Netflix-style licensed/owned content, no user uploads |
| **Live streaming required?** | Yes, but separate pipeline (linear channels, events); VOD is primary focus |
| **Maximum video duration?** | Unlimited per title; typical movies 90-180 min, series episodes 30-60 min |
| **Geo-restrictions / DRM required?** | Yes: per-title geo-blocking; DRM via Widevine/FairPlay/PlayReady for all content |
| **Number of concurrent streams at peak?** | Estimate: ~1M concurrent at peak global time |
| **Recommendation personalization?** | Yes: per-user home feed, related videos, continue-watching |
| **Offline/download viewing?** | Yes: limited downloads per subscription tier; DRM-protected |

### Scope & Assumptions
- **In scope**: VOD upload/ingest, transcoding/encoding pipeline, adaptive bitrate streaming (HLS/DASH), global CDN delivery, metadata API, search, personalized recommendations, view tracking, DRM/license delivery, geo-blocking, user profiles, continue-watching, watch history
- **Out of scope**: Live streaming deep dive (separate linear channel pipeline), ad insertion (SSAI/CSAI), billing/subscription management, creator studio UI, mobile app implementation, real-time chat/social features
- **Scale targets**: ~100M daily active users, ~1B hours watched/month, ~4,000 titles in catalog, ~2,000 concurrent streams at peak local time, ~10,000 videos uploaded/ingested per day (partner ingest only)
- **Consistency model**: Eventual consistency for metadata/search; strong consistency for upload completion, DRM license, view tracking updates

### Actors / User Roles
| Role | Capabilities |
|------|--------------|
| **Viewer** | Browse catalog, search, stream video (adaptive quality), create profile, resume playback, like/dislocate, download for offline |
| **Content Partner** | Bulk ingest (Aspera/S3 batch), premium content metadata, DRM policies, geo-restriction policies, analytics access |
| **Moderator** | Review flagged content, approve/reject, manage copyright claims, update DRM policies |
| **Admin** | Platform config, encoding ladder, CDN policies, A/B test controls, content lifecycle |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | **Chunked/resumable ingest**: Partner/video upload splits into chunks via pre-signed URLs; resumes after interruption | P0 |
| FR2 | **Transcoding pipeline**: Convert raw upload into adaptive bitrate ladder (240p–4K/8K), per-title encoding, audio tracks, thumbnails, sprites; per-title encoding reduces renditions for simple content | P0 |
| FR3 | **Adaptive bitrate streaming**: Serve HLS (`.m3u8`) and DASH (`.mpd`) manifests; client switches quality based on bandwidth; supports seamless quality switching | P0 |
| FR4 | **Global CDN delivery**: Video segments served from edge; origin only on cache miss; per-title edge caching for long-tail content | P0 |
| FR5 | **Metadata API**: CRUD for video metadata (title, description, tags, visibility, DRM, geo-blocking) | P0 |
| FR6 | **Search & discovery**: Full-text search on title/description/tags/actors; autocomplete; trending; genre filtering | P0 |
| FR7 | **Personalized recommendations**: Home feed, related videos, continue-watching, "because you watched" | P1 |
| FR8 | **View tracking**: Increment view count on legitimate play (not bot); store watch progress per user/video; eventual consistency acceptable | P0 |
| FR9 | **Resume playback**: Store watch offset per user/video; resume from exact offset on re-access | P1 |
| FR10 | **DRM & license delivery**: Widevine (Android/HTML5), FairPlay (iOS), PlayReady (Silverlight/Edge); SPEKE-compliant license server; token-gated manifests | P1 |
| FR11 | **Geo-blocking**: Per-title regional availability via CloudFront KeyValueStore; enforce at edge; respect content licensing agreements | P1 |
| FR12 | **User profiles**: Multiple profiles per account (up to 5); per-profile watch history, recommendations, parental controls | P2 |
| FR13 | **Download for offline**: DRM-protected download of encoded segments; expiration per tier; manage storage on device | P2 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target | Rationale |
|----|-------------|--------|-----------|
| NFR1 | **Playback startup latency** | < 2 seconds (p50), < 5 seconds (p99) | User retention drops sharply after 2s; competitor advantage |
| NFR2 | **Rebuffer ratio** | < 0.5% of sessions | QoE benchmark; rebuffer is #1 cause of abandonment |
| NFR3 | **Availability (playback)** | 99.99% (4 nines) | Revenue-critical path; each 1% downtime = significant revenue loss |
| NFR4 | **Availability (upload/ingest)** | 99.9% | Can tolerate minutes of delay; partners accept async processing |
| NFR5 | **Upload-to-ready latency** | < 30 min for 1080p; < 60 min for 4K | Creator/partner expectation; not real-time |
| NFR6 | **Storage durability** | 99.999999999% (11 nines) | S3 standard; protect against data loss |
| NFR7 | **Metadata read latency** | < 50 ms (p99) | Cache hit path via ElastiCache; user-perceived performance |
| NFR8 | **Search latency** | < 100 ms (p99) | OpenSearch cluster with warm nodes |
| NFR9 | **Recommendation latency** | < 100 ms (p99) for home feed | Sub-ms per candidate; pre-ranked sorted set |
| NFR10 | **DRM license latency** | < 200 ms (p99) | Must not delay playback startup |
| NFR11 | **Geo-enforcement latency** | < 50 ms (p99) | CloudFront KeyValueStore at edge; must not break playback |
| NFR12 | **Scalability** | Linear horizontal scaling to 5x current peak | Future-proof; handle growth without re-architecting |
| NFR13 | **Data residency** | GDPR/CCPA compliance; regional storage options | Legal requirement for EU/California users |

### Out of Scope
- Live streaming encoding/transcoding (separate MediaLive/Linear channel pipeline)
- Ad decisioning/insertion (SSAI/CSAI) — separate ad server
- Billing/subscription management — separate payment service
- Creator studio frontend — separate application
- Real-time chat/social features — separate service
- Video editing/trimming post-ingest — out of scope
- Multi-language audio track management beyond basic dubbing/subtitle mapping

---

## 3. Capacity Estimation

### Assumptions (labeled, not measured)
| Parameter | Value | Source |
|-----------|-------|--------|
| Daily active users (DAU) | 100M | Industry estimate for Netflix-scale |
| Monthly active users (MAU) | 250M | Industry estimate |
| Average daily streams per user | 3.5 | 1 session/day average |
| Hours watched/day | 1B | Industry estimate |
| Average bitrate (weighted) | 3.5 Mbps | Mix of 1080p (5 Mbps) and 4K (15 Mbps) with heavy 720p usage |
| Catalog size (active titles) | 4,000 | Typical Netflix library |
| New titles per month | 200 | Content acquisition rate |
| Concurrent streams (peak global) | 1M | Peak evening hour global |
| Videos ingested/day (partner) | 10,000 | Partner bulk ingest only |
| Average video length (ingested) | 120 min | Movies/episodes |
| Retention period | 10 years | Business requirement |
| Peak:average traffic ratio | 3:1 | Diurnal pattern (evening peak) |
| Recommendations served/day | 500M | Home feed per user |
| Search queries/day | 50M | ~50% of DAU search per day |
| Profile per account | 3 avg, 5 max | Typical household |

### Computed Estimates

#### Upload / Ingest Path
```
Videos ingested per day = 10,000 (partner only)
Uploads per second (avg) = 10,000 / 86,400 = 0.12 videos/sec
Uploads per second (peak) = 0.12 × 3 = 0.36 videos/sec
```
*Note: User-generated uploads are out of scope; only partner ingest pipeline*

#### Storage
```
Encoded size per title (all renditions, weighted avg) ≈ 8 GB
Storage for active catalog = 4,000 titles × 8 GB = 32 PB
Long-tail catalog (beyond top 4K) ≈ 2,000 titles × 8 GB = 16 PB
Total active + long-tail = 48 PB

With tiering:
- Hot (90 days, 20% of views): S3 Standard ≈ 10 PB
- Warm (90 days – 5 yr, 50% of views): S3 IA ≈ 24 PB
- Cold (> 5 yr, 30% of views): S3 Glacier Deep Archive ≈ 14 PB

10-year total with tiering ≈ 48 PB hot/warm + 14 PB cold ≈ 62 PB
```

#### Bandwidth (Egress — the dominant cost)
```
Concurrent streams (avg) = 1B hrs/month × 3600 sec/hr / (30 × 86,400 sec) ≈ 44M
Concurrent streams (peak) = 44M × 3 = 132M

Egress (avg) = 44M × 3.5 Mbps = 154 Tbps
Egress (peak) = 132M × 3.5 Mbps = 462 Tbps

Origin egress (cache miss rate ~2%) = 2–6 Tbps (manageable via CloudFront)
Origin ingest (partner uploads) = 0.36 videos/sec × 8 GB/avg × 3600 sec ≈ 3.9 TB/hr ≈ 94 TB/day
```

#### Metadata & Search
```
Metadata reads (page views) = 100M DAU × 3.5 streams × 2 page views/stream × 24 × 30 ≈ 1.5B/month
Metadata reads QPS (avg) = 1.5B / 2.6M ≈ 576 QPS
Metadata reads QPS (peak) = 576 × 3 = 1,728 QPS

Search queries/day = 50M
Search QPS (avg) = 50M / 86,400 ≈ 578 QPS
Search QPS (peak) = 578 × 3 = 1,734 QPS

View count increments = 1B/month = 11.6K writes/sec (avg), batched via Kinesis → DynamoDB
View progress updates = 1B hrs/month × 60 min/hr × 60 sec/min ≈ 3.6B min/month ≈ 42K writes/sec (batched)
```

#### Transcoding Compute
```
Segments per video (120 min, 6-sec segments) = 1200 segments
Renditions per video = 8 (240p, 360p, 480p, 720p, 1080p, 1440p, 2160p, 4320p) + 2 audio tracks
Per-title optimization: Simple content → 5 renditions; Complex action → 8 renditions
Weighted avg renditions per video ≈ 6.5

Transcode tasks per video = 1200 segments × 6.5 renditions ≈ 7,800 tasks
Daily transcode tasks = 10,000 videos × 7,800 ≈ 78M tasks/day = 904 tasks/sec (avg)

GPU worker throughput ≈ 30 segments/min = 0.5 segments/sec per worker
Workers needed (peak) = 904 tasks/sec × 6.5 / 0.5 ≈ 11,752 concurrent GPU workers
→ Use MediaConvert on-demand queues; per-title encoding reduces render cost by 40% for simple content
```

### Key Observations Influencing Architecture
1. **Egress dominates cost** → CDN is mandatory; origin must handle only cache misses (2% miss rate)
2. **Read-heavy (~10,000:1)** → Aggressive caching (CloudFront + ElastiCache) for metadata/manifests
3. **Ingest is async** → Decouple partner upload from transcoding via SQS + Step Functions; partners accept minutes of delay
4. **Storage tiering essential** → 80/20 rule: 80% of views on 20% of content (popular titles); move cold to Glacier
5. **Transcoding is bursty** → Queue-based with autoscaling workers (MediaConvert); per-title encoding reduces waste
6. **View counting is high-write** → Async aggregation via Kinesis/Flink → batched DynamoDB updates every 30s
7. **DRM latency critical** → License delivery must not delay playback; sub-200ms at edge
8. **Geo-enforcement at edge** → CloudFront KeyValueStore must respond in <50ms; cannot round-trip to origin

---

## 4. API Design

### Authentication & Authorization
- **Auth**: JWT in Authorization header (issued by Cognito/OIDC provider); scopes for `video:read`, `video:manage`, `profile:manage`, `admin:moderate`
- **Idempotency**: `Idempotency-Key` header for view reporting, profile updates
- **Rate limiting**: Per-API-key limits (view API: 200/min, upload: 50/min, search: 30/min)

### Core Endpoints

#### Upload Flow
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/ingest` | Initiate ingest; returns `uploadId`, `chunkSize`, `preSignedUrls[]` |
| `PUT` | `{preSignedUrl}` | Upload single chunk (partner → S3 directly) |
| `POST` | `/api/v1/ingest/{uploadId}/complete` | Signal completion; triggers transcoding via EventBridge → Step Functions |
| `GET` | `/api/v1/ingest/{uploadId}/status` | Poll for chunk receipt status (resume support) |
| `DELETE` | `/api/v1/ingest/{uploadId}` | Abort multipart upload; cleanup S3 parts |

**Request: Initiate Ingest**
```json
POST /api/v1/ingest
Authorization: Bearer <jwt>
Content-Type: application/json
{
  "title": "Documentary Series Eq. 3",
  "description": "4-part series on deep sea",
  "durationSeconds": 7200,
  "fileSizeBytes": 15000000000,
  "contentType": "video/mp4",
  "tags": ["nature", "ocean", "documentary"],
  "visibility": "public",
  "drmRequired": true,
  "geoBlocked": ["CN", "RU", "IR"],
  "partnerId": "partner_xyz"
}
```

**Response: Initiate Ingest**
```json
{
  "uploadId": "upl_abc123",
  "videoId": "vid_xyz789",
  "chunkSizeBytes": 8388608,
  "totalChunks": 1800,  // 120 min / 6 sec segments
  "preSignedUrls": [
    "https://bucket.s3.region.amazonaws.com/ingest/upl_abc123/0?X-Amz-Signature=...",
    "..."
  ],
  "expiresAt": "2026-12-06T14:00:00Z"
}
```

#### Video Playback
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/videos/{videoId}` | Get metadata + manifest URLs (HLS/DASH) |
| `GET` | `/api/v1/videos/{videoId}/manifest.m3u8` | HLS master playlist (redirects to CloudFront, signed URL) |
| `GET` | `/api/v1/videos/{videoId}/manifest.mpd` | DASH manifest (redirects to CloudFront, signed URL) |
| `GET` | `/api/v1/videos/{videoId}/progress` | Get user's watch progress (offset seconds, completed flag) |
| `POST` | `/api/v1/videos/{videoId}/progress` | Update watch progress (client-reported offset) |
| `POST` | `/api/v1/videos/{videoId}/view` | Report view (client-side, after 3s playback minimum) |
| `GET` | `/api/v1/videos/{videoId}/related` | Related videos (pre-computed recommendations) |
| `POST` | `/api/v1/profiles/{profileId}` | Create/update profile (name, PIN, parental controls) |

**Request: Report View**
```json
POST /api/v1/videos/vid_xyz789/view
Authorization: Bearer <jwt>
{
  "offsetSeconds": 300,
  "quality": "1080p",
  "durationSeconds": 180
}
```

**Response: View Reported**
```json
{
  "status": "accepted",
  "viewId": "view_abc123"
}
```

#### Search & Discovery
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/search?q={query}&filter=genre&pageToken={token}&pageSize=20` | Full-text search |
| `GET` | `/api/v1/search/autocomplete?q={prefix}` | Typeahead suggestions |
| `GET` | `/api/v1/videos/trending?region=US&time=24h` | Trending videos (last 24h) |
| `GET` | `/api/v1/recommendations/home` | Personalized home feed (per profile) |
| `GET` | `/api/v1/recommendations/continue-watching` | Continue-watching row (per profile) |
| `GET` | `/api/v1/recommendations/related?videoId={id}` | Related videos |

#### Profiles
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/profiles` | List profiles for authenticated user |
| `POST` | `/api/v1/profiles` | Create new profile |
| `PATCH` | `/api/v1/profiles/{profileId}` | Update profile (name, PIN, parental controls) |
| `DELETE` | `/api/v1/profiles/{profileId}` | Delete profile (within limit) |

#### DRM / License
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/drm/license` | Retrieve DRM license (Widevine/FairPlay/PlayReady); token from manifest |
| `POST` | `/api/drm/license` | Submit license request (client includes manifest token) |

### Pagination / Filtering
- Cursor-based pagination (`pageToken` = base64 encoded `lastEvaluatedKey`)
- Filter: `genre`, `language`, `duration`, `releaseDate`, `licenseType`, `geoAvailable`
- Sort: `popularity`, `releaseDate`, `rating`, `alphabetical`

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| `400` | Invalid chunk number, malformed request | No |
| `401` | Expired/invalid JWT | No (re-auth) |
| `403` | Geo-blocked, DRM license denied, private video | No |
| `404` | Video not found, upload expired | No |
| `409` | Duplicate uploadId, concurrent metadata update | Yes (with backoff) |
| `429` | Rate limited (upload: 50/min, API: 1000/min, search: 30/min) | Yes (exponential backoff) |
| `500` | Transcoding worker failure, S3 timeout | Yes |
| `503` | Transcoding queue backlog > threshold, CDN origin unavailability | Yes (circuit breaker) |

---

## 5. Data Model & Database Design

### Core Entities
```
┌─────────────────────────────────────────────────────────────────────┐
│                         Video Catalog Store                         │
├─────────────────────┬─────────────────────┬───────────────────────┤
│         Videos       │      Renditions      │    ViewingHistory      │
├─────────────────────┼─────────────────────┼───────────────────────┤
│ video_id (PK)       │ rendition_id (PK)   │ user_id#video_id (PK) │
│ title               │ video_id (FK)       │ watch_offset_sec      │
│ description         │ resolution          │ quality               │
│ channel_id/partner  │ bitrate_kbps        │ last_watched_at       │
│ status              │ codec               │ completed             │
│ visibility          │ s3_key              │ user_id               │
│ drm_policy_id       │ s3_prefix           │ updated_at            │
│ geo_policy_id       │ created_at          │                       │
│ created_at          │ version             │                       │
│ updated_at          │                     │                       │
│ published_at        │                     │                       │
└─────────────────────┴─────────────────────┴───────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                      Recommendation Store                           │
├─────────────────────┬─────────────────────┬───────────────────────┤
│        Candidates    │      Ranked Set     │  Profile State         │
├─────────────────────┼─────────────────────┼───────────────────────┤
│ candidate_id (PK)   │ profile_id (PK)     │ profile_id (PK)        │
│ video_id            │ video_id            │ home_candidates       │
│ score               │ rank                │ last_updated          │
│ source (ALS/CF)     │ score               │ viewed_candidates     │
│ created_at          │                     │ not_viewed_candidates │
│                     │                     │ updated_at            │
└─────────────────────┴─────────────────────┴───────────────────────┘
```

### Database Selection & Justification

| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Video metadata, renditions, manifests** | **DynamoDB** | Single-digit ms latency at any scale; PK=video_id for hot reads; TTL for expired uploads; on-demand capacity for bursty writes; GSI for partner/channel lookups |
| **User viewing history, watch progress** | **DynamoDB** | Composite PK `user_id#video_id`; TTL 1 year for inactive users; atomic updates for offset; strong consistency for resume path |
| **Aggregated view counts, likes** | **DynamoDB** (separate table) | Batched updates from Kinesis/Flink; eventual consistency acceptable; 30s update interval |
| **Search index (title, description, tags, actors)** | **OpenSearch (Amazon OpenSearch Service)** | Full-text, fuzzy, autocomplete; near-real-time indexing via DynamoDB CDC; genre/language filtering |
| **Recommendation candidates, ranked sets** | **ElastiCache Redis (Cluster Mode, Sorted Sets)** | Sub-ms latency for home feed per profile; sorted set = video_id → score; daily refresh from SageMaker batch |
| **User profiles, preferences, DRM policies** | **PostgreSQL (RDS)** | Relational data: profiles → users many-to-many; DRM/geo policies with versioning; ACID for policy updates |
| **Video bytes (raw, encoded, thumbnails, sprites)** | **S3 (Standard → IA → Glacier)** | Immutable objects; lifecycle policies; multipart upload; pre-signed URLs for upload/ download |
| **Transcoding job queue** | **SQS (FIFO per uploadId) + Step Functions** | Durable, ordered, exactly-once semantics per video; Step Functions orchestrates DAG: MediaConvert → MediaPackage → Manifest → Index |
| **DRM license usage, audit** | **DynamoDB** | Low-latency lookup; per-license tracking; compliance |
| **Audit logs, moderation actions** | **CloudWatch Logs + S3 (immutable)** | Compliance, debugging; append-only; immutable for legal retention |

### Schema Details (DynamoDB)

#### Table: `Videos`
| Attribute | Type | Key | Notes |
|-----------|------|-----|-------|
| `video_id` | String | PK | UUID v7 (time-ordered) |
| `partner_id` | String | GSI1-PK | For partner video listings |
| `status` | String | GSI1-SK | `processing` \| `ready` \| `deleted` |
| `title` | String | | |
| `description` | String | | |
| `visibility` | String | | `public` \| `unlisted` \| `private` |
| `duration_sec` | Number | | |
| `drm_policy_id` | String | | Ref to DRMPolicies table |
| `geo_policy_id` | String | | Ref to GeoPolicies table |
| `hls_manifest_key` | String | | S3 key for master.m3u8 |
| `dash_manifest_key` | String | | S3 key for master.mpd |
| `thumbnail_keys` | Map | | `{default, high, medium}` |
| `sprite_key` | String | | VTT sprite sheet |
| `renditions` | List<Map> | | `[{rendition_id, resolution, bitrate, codec, s3_prefix}]` |
| `created_at` | Number | | Unix epoch ms |
| `updated_at` | Number | | Unix epoch ms |
| `published_at` | Number | | Unix epoch ms (TTL for scheduled) |

**GSI1**: `partner_id` (PK) + `status#created_at` (SK) → List partner's videos by status recency

#### Table: `ViewingHistory`
| Attribute | Type | Key | Notes |
|-----------|------|-----|-------|
| `user_id#video_id` | String | PK | Composite key: user_id + video_id |
| `watch_offset_sec` | Number | | Resume position (last watched) |
| `quality` | String | | Last quality watched: 240p, 360p, 480p, 720p, 1080p, 4K |
| `last_watched_at` | Number | | Unix epoch ms |
| `completed` | Boolean | | Watched > 90% of video |
| `updated_at` | Number | | TTL attribute: 1 year after last update |

**Read path**: `user_id#video_id` → single item read (strong consistency); write path: atomic update via UpdateExpression

#### Table: `ViewCounts` (Aggregated)
| Attribute | Type | Key | Notes |
|-----------|------|-----|-------|
| `video_id` | String | PK | |
| `view_count` | Number | | Updated every 30s via Flink sink |
| `like_count` | Number | | |
| `dislike_count` | Number | | Optional |
| `last_updated` | Number | | Unix epoch ms |

#### Table: `RecommendationCandidates`
| Attribute | Type | Key | Notes |
|-----------|------|-----|-------|
| `candidate_id` | String | PK | UUID |
| `video_id` | String | GSI1-PK | For profile→candidates lookup |
| `profile_id` | String | GSI1-SK | Sorted by score (high to low) |
| `score` | Number | | ALS ranking score (0-1) |
| `source` | String | | `als` \| `cf` \| `hybrid` |
| `created_at` | Number | | Unix epoch ms (daily refresh) |

**GSI1**: `profile_id` (PK) + `score` (SK) → Sorted set already ordered by score; read top-K for home feed

#### Table: `DRMPolicies`
| Attribute | Type | Key | Notes |
|-----------|------|-----|-------|
| `drm_policy_id` | String | PK | |
| `widevine` | Boolean | | Enable Widevine license |
| `fairplay` | Boolean | | Enable FairPlay license |
| `playready` | Boolean | | Enable PlayReady license |
| `policy_name` | String | | Human-readable name |
| `created_at` | Number | | |
| `updated_at` | Number | | |

#### Table: `GeoPolicies`
| Attribute | Type | Key | Notes |
|-----------|------|-----|-------|
| `geo_policy_id` | String | PK | |
| `allowed_regions` | Set<String> | | Regions where content is allowed |
| `blocked_regions` | Set<String> | | Regions where content is blocked |
| `policy_name` | String | | Human-readable name |
| `created_at` | Number | | |
| `updated_at` | Number | | |

### Partitioning / Sharding Strategy
- **DynamoDB**: Natural partitioning by `video_id` (high cardinality, uniform hash). GSI on `partner_id` for creator dashboards. `ViewingHistory` composite key ensures hot user IDs don't overload single partition (UUID v7 provides good distribution).
- **OpenSearch**: Shard by `video_id` hash (12 shards base, scale to 60+). Replica count = 2 for HA. Near-real-time indexing via DynamoDB Streams → OpenSearch.
- **Kinesis**: 50 shards base (1 MB/s ingest each); scale to 500+ for peak. Partition key = `video_id` for ordering per video; ensures view events for same video go to same shard.
- **S3**: Prefix by `video_id` first 2 chars → `ab/cdef...` for flat listing performance; avoid directory listing bottlenecks.
- **Redis**: Hash slots (cluster mode); add shards for more keys; TTL on watch progress entries.

### Data Lifecycle
| Data | Hot Tier | Warm Tier | Cold Tier | Deletion |
|------|----------|-----------|-----------|----------|
| Raw ingest | S3 Standard (7 days) | — | — | Auto-delete after transcode |
| Encoded renditions (popular) | S3 Standard | — | — | Never |
| Encoded renditions (long-tail) | S3 Standard (90 days) | S3 IA (1 yr) | S3 Glacier Deep Archive | Never |
| Thumbnails/sprites | S3 Standard | — | — | Never |
| Manifests | S3 Standard | — | — | Never |
| View events (raw) | Kinesis (24h) → S3 Parquet | S3 IA (90d) | Glacier (7 yr) | Compliance |
| Aggregated counts | DynamoDB | — | — | Never |
| Search index | OpenSearch (hot nodes) | OpenSearch (warm nodes) | — | On video delete |
| Recommendation candidates | Redis (cluster) | — | — | Daily refresh from SageMaker |
| Viewing history | DynamoDB (TTL 1 yr) | — | — | Auto-delete after TTL |
| DRM policy | PostgreSQL RDS | — | — | Never |

---

## 6. High-Level Architecture

### Generic Architecture Diagram (Technology-Agnostic)

```mermaid
flowchart TB
    subgraph Client["Client Layer"]
        Viewer[Viewer App\n(iOS/Android/Web/TV)]
        Creator[Creator/Partner App]
    end

    subgraph Edge["Edge / CDN"]
        DNS[Global DNS\nLatency/Geo Routing]
        CDN[CDN Edge Network]\n(Pre-positioned video segments)
        WAF[WAF / Bot Protection]
    end

    subgraph Gateway["API Gateway Layer"]
        ALB[Load Balancer]
        APIGW[API Gateway]
        Auth[Auth / Rate Limit]
    end

    subgraph Upload["Upload / Ingest Path (Async)"]
        UploadAPI[API Gateway: Ingest Endpoints]
        PreSigned[Pre-signed URL Service\n(S3 Multipart Upload)]
        ChunkQueue[Chunk Receipt Queue\n(SQS FIFO)]
        UploadMeta[(Metadata DB: Uploads)]
        Orchestrator[Workflow Orchestrator\n(Step Functions)]
    end

    subgraph Transcode["Transcoding Pipeline"]
        TranscodeOrch[Orchestrator]
        JobQueue[Job Queue\n(SQS or Message Broker)]
        TranscodeWorkers[Transcode Workers\n(GPU/CPU MediaConvert)]
        EncStore[(Object Storage: Encoded)]
        ManifestGen[Manifest Generator]
    end

    subgraph Metadata["Metadata & Serving"]
        MetaSvc[Metadata Service]
        MetaCache[(Cache: Metadata/Manifests)]
        MetaDB[(Metadata DB: Videos + ViewingHistory)]
        SearchSvc[Search Service]
        SearchIdx[(Search Index: OpenSearch)]
        RecSvc[Recommendation Service]
        RecCache[(Cache: Rec Candidates)]
    end

    subgraph Playback["Playback Path"]
        ManifestSvc[Manifest Service\n(CDN + Signed URLs)]
        DRMSvc[DRM License Service]
        ViewIngest[View Event Ingest]
    end

    subgraph Analytics["Analytics & Moderation"]
        ViewProcessor[Stream Processor\n(Flink/Kafka Streams)]
        AggCounts[(Aggregated Counts DB)]
        ModerationQueue[Moderation Queue]
        ModerationConsole[Moderation Console]
        AnalyticsSvc[Analytics Service]
        DataLake[(Data Lake: S3 Parquet)]
    end

    %% Connections
    Viewer --> DNS
    Creator --> DNS
    DNS --> CDN
    DNS --> WAF
    WAF --> ALB
    ALB --> APIGW
    APIGW --> Auth

    %% Upload flow
    Auth --> UploadAPI
    UploadAPI --> PreSigned
    UploadAPI --> ChunkQueue
    UploadAPI --> Orchestrator
    PreSigned --> S3Raw
    ChunkQueue --> UploadMeta
    Orchestrator --> TranscodeOrch

    %% Transcode flow
    Orchestrator --> JobQueue
    JobQueue --> TranscodeWorkers
    TranscodeWorkers --> EncStore
    TranscodeWorkers --> ManifestGen
    ManifestGen --> EncStore
    TranscodeOrch --> MetaSvc

    %% Metadata flow
    MetaSvc --> MetaCache
    MetaCache --> MetaDB
    MetaSvc --> SearchSvc
    SearchSvc --> SearchIdx
    MetaSvc --> RecSvc
    RecSvc --> RecCache

    %% Playback flow
    Viewer --> CDN
    CDN --> ManifestSvc
    ManifestSvc --> MetaCache
    ManifestSvc --> DRMSvc
    Viewer --> ViewIngest
    ViewIngest --> ViewProcessor
    ViewProcessor --> AggCounts
    ViewProcessor --> SearchSvc

    %% Moderation
    TranscodeWorkers --> ModerationQueue
    ModerationQueue --> ModerationConsole
    ModerationConsole --> MetaSvc

    %% Styling
    classDef client fill:#e3f2fd,stroke:#1976d2
    classDef edge fill:#fff3e0,stroke:#f57c00
    classDef gateway fill:#f3e5f5,stroke:#7b1fa2
    classDef upload fill:#e8f5e9,stroke:#388e3c
    classDef transcode fill:#fce4ec,stroke:#c2185b
    classDef metadata fill:#e0f2f1,stroke:#00796b
    classDef playback fill:#f1f8e9,stroke:#689f38
    classDef analytics fill:#fafafa,stroke:#616161

    class Viewer,Creator client
    class DNS,CDN,WAF edge
    class ALB,APIGW,Auth gateway
    class UploadAPI,PreSigned,ChunkQueue,UploadMeta upload
    class TranscodeOrch,JobQueue,TranscodeWorkers,EncStore,ManifestGen transcode
    class MetaSvc,MetaCache,MetaDB,SearchSvc,SearchIdx,RecSvc,RecCache metadata
    class ManifestSvc,DRMSvc,ViewIngest playback
    class ViewProcessor,AggCounts,ModerationQueue,ModerationConsole,AnalyticsSvc,DataLake analytics
```

### AWS-Specific Architecture Diagram

```mermaid
flowchart TB
    subgraph Client["Client Layer"]
        ViewerApp[Viewer App\n(iOS/Android/Web/TV)]
        CreatorApp[Creator/Partner App\n(Aspera/S3 Batch)]
    end

    subgraph Edge["AWS Edge Network"]
        Route53[Route 53\nLatency/Geo Routing]
        CloudFront[CloudFront CDN\n+ Lambda@Edge\n+ KeyValueStore]
        WAF[AWS WAF\n+ Bot Control]
        Shield[AWS Shield Advanced]
    end

    subgraph Gateway["API Gateway Layer"]
        ALB[Application Load Balancer\n(WAF integrated)]
        APIGW[API Gateway REST/HTTP\n+ JWT Authorizer\n+ Usage Plans]
        Cognito[Cognito User Pools\n+ Identity Pools]
    end

    subgraph Upload["Upload / Ingest Path (Async)"]
        UploadLambda[Lambda: Ingest API\n(Initiate/Complete/Status)]
        S3Raw[S3: Raw Uploads\n+ Multipart Upload\n+ Lifecycle: 7d expiry]
        SQSChunks[SQS: Chunk Receipts\n(FIFO per uploadId)]
        DynamoUploads[DynamoDB: Uploads Table\n+ TTL 24h]
        EventBridge[EventBridge\n(Upload Complete rule)]
    end

    subgraph Transcode["Transcoding Pipeline (MediaConvert + Step Functions)"]
        EventBridge[EventBridge\n(Rule: Upload Complete)]
        StepFn[Step Functions\n(Transcode Orchestrator)]
        MediaConvert[AWS Elemental MediaConvert\n(Per-Title Encoding\n+ DRM Packaging)]
        S3Encoded[S3: Encoded Assets\n+ Standard → IA → Glacier\n+ Lifecycle: 90d→IA→Glacier]
        MediaPackage[AWS Elemental MediaPackage\n(Just-in-time HLS/DASH\n+ SPEKE DRM encryption)]
        LambdaManifest[Lambda: Manifest Finalize\n+ DynamoDB Update]
    end

    subgraph Metadata["Metadata & Serving"]
        VideoLambda[Lambda: Video Metadata API\n(CRUD, Search, Recs)]
        ElastiCache[ElastiCache Redis\nCluster Mode\n(Metadata + Manifests + Rec Cand.)]
        DynamoVideo[DynamoDB: Videos Table\n+ GSI: partner_id, user#video]
        OpenSearch[Amazon OpenSearch Service\n(Search Index\n+ Autocomplete)\n+ Data Nodes]
        RecLambda[Lambda: Recommendation API]
        RecCache[ElastiCache Redis\n(Sorted Sets: Home Feed Cand.)]
        Personalize[Amazon Personalize\n(Realtime Ranking)\n+ Batch Retraining daily]
    end

    subgraph Playback["Playback & DRM"]
        ManifestLambda[Lambda@Edge: Manifest Rewrite\n+ Token Validation\n+ Signed URL Injection]
        SPEKE[SPEKE-compliant DRM Key Provider\n(Lambda + Secrets Manager)]
        CloudFrontKeyStore[CloudFront KeyValueStore\n(Geo/DRM Policies\nat edge, sub-ms)]
    end

    subgraph Analytics["Analytics & Moderation"]
        Kinesis[Kinesis Data Streams\n(View Events\n+ 50-500 shards)]
        Flink[Kinesis Data Analytics\n(Flink: Windowed Agg\n+ Sessionization\n+ Exactly-once sinks)]
        S3Analytics[S3: Data Lake\n(Parquet, Partitioned\nby date/video_id)]
        Athena[Athena / Redshift\n(Ad-hoc Analytics)\n+ Business Intelligence]
        QuickSight[QuickSight\n(Dashboards)\n+ Executive metrics]
        ModerationSQS[SQS: Moderation Queue]
        Rekognition[Rekognition\n(ML Moderation:\nLabels, Celebrities, Text)]
        A2I[A2I Human Review\n(Moderation Console)]
        StepFnMod[Step Functions\n(Moderation Workflow)]
    end

    subgraph Observability["Observability"]
        CloudWatch[CloudWatch Metrics\n+ Logs + Alarms]
        XRay[X-Ray Distributed Tracing]
        EventBridgeOps[EventBridge\n(Operational Events)]
    end

    %% Connections
    ViewerApp --> Route53
    CreatorApp --> Route53
    Route53 --> CloudFront
    CloudFront --> WAF
    WAF --> Shield
    Shield --> ALB
    ALB --> APIGW
    APIGW --> Cognito

    %% Upload
    Cognito --> UploadLambda
    UploadLambda --> S3Raw
    UploadLambda --> DynamoUploads
    UploadLambda --> SQSChunks
    S3Raw --> S3Event[S3 Event Notifications]
    S3Event --> EventBridge

    %% Transcode
    EventBridge --> StepFn
    StepFn --> MediaConvert
    MediaConvert --> S3Encoded
    MediaConvert --> MediaPackage
    MediaPackage --> S3Encoded
    StepFn --> LambdaManifest
    LambdaManifest --> DynamoVideo
    LambdaManifest --> OpenSearch

    %% Metadata
    Cognito --> VideoLambda
    VideoLambda --> ElastiCache
    ElastiCache --> DynamoVideo
    VideoLambda --> OpenSearch
    VideoLambda --> RecLambda
    RecLambda --> RecCache
    RecLambda --> Personalize

    %% Playback
    ViewerApp --> CloudFront
    CloudFront --> ManifestLambda
    ManifestLambda --> ElastiCache
    ManifestLambda --> CloudFrontKeyStore
    ManifestLambda --> SPEKE
    CloudFront --> S3Encoded
    ViewerApp --> Kinesis

    %% Analytics
    Kinesis --> Flink
    Flink --> DynamoVideo
    Flink --> S3Analytics
    S3Analytics --> Athena
    Athena --> QuickSight
    MediaConvert --> ModerationSQS
    ModerationSQS --> Rekognition
    Rekognition --> StepFnMod
    StepFnMod --> VideoLambda

    %% Observability
    UploadLambda -.-> CloudWatch
    StepFn -.-> CloudWatch
    MediaConvert -.-> CloudWatch
    VideoLambda -.-> CloudWatch
    VideoLambda -.-> XRay
    Kinesis -.-> CloudWatch
    Flink -.-> CloudWatch

    %% Styling
    classDef client fill:#e3f2fd,stroke:#1976d2
    classDef edge fill:#fff3e0,stroke:#f57c00
    classDef gateway fill:#f3e5f5,stroke:#7b1fa2
    classDef upload fill:#e8f5e9,stroke:#388e3c
    classDef transcode fill:#fce4ec,stroke:#c2185b
    classDef metadata fill:#e0f2f1,stroke:#00796b
    classDef playback fill:#f1f8e9,stroke:#689f38
    classDef analytics fill:#fafafa,stroke:#616161
    classDef obs fill:#eceff1,stroke:#455a64

    class ViewerApp,CreatorApp client
    class Route53,CloudFront,WAF,Shield edge
    class ALB,APIGW,Cognito gateway
    class UploadLambda,S3Raw,SQSChunks,DynamoUploads upload
    class EventBridge,StepFn,MediaConvert,S3Encoded,MediaPackage,LambdaManifest transcode
    class VideoLambda,ElastiCache,DynamoVideo,OpenSearch,RecLambda,RecCache,Personalize metadata
    class ManifestLambda,SPEKE,CloudFrontKeyStore playback
    class Kinesis,Flink,S3Analytics,Athena,QuickSight,ModerationSQS,Rekognition,A2I,StepFnMod analytics
    class CloudWatch,XRay,EventBridgeOps obs
```

### Component Responsibilities

| Component | Responsibility | AWS Service | Scaling Strategy |
|-----------|----------------|-------------|------------------|
| **Route 53** | Global DNS, latency-based routing, geo-routing for geo-blocking | Route 53 | Managed |
| **CloudFront** | Global CDN, edge caching of segments/manifests, Lambda@Edge for auth/rewrite | CloudFront | Auto-scales; 400+ PoPs; origin shield for cache coherence |
| **WAF/Shield** | DDoS protection, bot mitigation, rate limiting at edge | WAF + Shield Advanced | Managed; auto-scales with traffic |
| **API Gateway** | REST/HTTP APIs, JWT auth, throttling, request validation | API Gateway | 10K RPS default; quota increase for burst |
| **Cognito** | User auth, token issuance, social/SAML federation | Cognito | Managed; supports MFA, custom claims |
| **Upload Lambda** | Initiate multipart upload, generate pre-signed URLs, track chunks | Lambda | Concurrent executions (1K default, scalable to 100K+) |
| **S3 Raw** | Store raw uploads, multipart upload, lifecycle to expire incomplete | S3 | Unlimited; multipart upload API |
| **SQS Chunks** | Track chunk receipts for resume; FIFO per uploadId | SQS FIFO | 30K msg/s per queue; multiple queues for parallelism |
| **DynamoDB Uploads** | Upload metadata, TTL for cleanup | DynamoDB On-Demand | Auto-scales; near-infinite capacity |
| **EventBridge** | Event bus: upload complete → transcode; moderation events | EventBridge | Managed, 400K events/s; rules to Step Functions |
| **Step Functions** | Orchestrate transcoding DAG: MediaConvert → MediaPackage → Manifest → Index | Step Functions | Standard workflows; Express workflows for high-throughput per-video |
| **MediaConvert** | Broadcast-grade transcoding, per-title encoding, DRM packaging (CENC) | MediaConvert | On-demand queues; auto-scale; pay-per-use; 4K GPU acceleration |
| **MediaPackage** | Just-in-time packaging (HLS/DASH), DRM encryption (SPEKE), time-shift | MediaPackage | Managed; scales with origin; no capacity planning |
| **S3 Encoded** | Store encoded renditions, manifests, thumbnails, sprites; tiered lifecycle | S3 + Lifecycle | Unlimited; intelligent-tiering config |
| **Lambda Manifest** | Finalize manifests, update DynamoDB, trigger OpenSearch indexing | Lambda | Concurrent executions; < 15s max per invocation |
| **Video Lambda** | Metadata CRUD, search proxy, recommendation proxy | Lambda | Concurrent executions; < 15s max |
| **ElastiCache Redis** | Cache metadata, manifests, view counts; cluster mode for sharding | ElastiCache Redis | Add shards; read replicas; TTL on keys |
| **DynamoDB Videos** | Primary video metadata store; GSI for partner/channel listings | DynamoDB On-Demand | Auto-scales; uniform key distribution |
| **OpenSearch** | Full-text search, autocomplete, trending; near-real-time via CDC | OpenSearch | Add data nodes; warm/cold tiers; snapshot backups |
| **Amazon Personalize** | Real-time recommendation ranking; batch retraining daily | Personalize | Managed; real-time endpoints; batch jobs daily |
| **Lambda@Edge Manifest** | Rewrite manifest URLs to signed CloudFront URLs; validate tokens; inject DRM info | Lambda@Edge | Runs at edge (128MB, 50ms); 10K requests/min per region |
| **SPEKE Provider** | DRM key delivery (Widevine/FairPlay/PlayReady) via AWS SPEKE API | Lambda + Secrets Manager | Concurrent executions; AWS managed license server |
| **CloudFront KeyValueStore** | Geo-restriction policies, DRM policies at edge (sub-ms lookup) | CloudFront KeyValueStore | Managed; sub-ms latency; eventually consistent |
| **Kinesis** | Ingest view events (video_id, user_id, timestamp, quality, duration) | Kinesis Data Streams | Add shards (1 MB/s each); 1,000 shards = 1 GB/s ingest |
| **Flink (KDA)** | Windowed aggregation (30s tumbling), sessionization, exactly-once sinks | Kinesis Data Analytics | Parallelism = shards; state backend = RocksDB |
| **Athena/Redshift** | Ad-hoc analytics, BI dashboards, executive reporting | Athena / Redshift | Serverless; query S3 Parquet directly; columnar caching |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow Deep Dive: Video Upload and Playback

#### Upload Flow (Partner Ingest)
1. **Partner initiates upload**: Partner App calls `POST /api/v1/ingest` with video metadata
2. **Upload API**: API Gateway → Lambda validates JWT, generates `uploadId`, chunk size (8 MB), and `totalChunks` (based on duration × 10 chunks/min)
3. **Pre-signed URLs**: Lambda returns `preSignedUrls[]` for each chunk; partner uploads directly to S3 via multipart upload
4. **Chunk receipt**: Each chunk upload triggers S3 Event Notification → EventBridge → Step Functions orchestrator
5. **Upload tracking**: DynamoDB `Uploads` table tracks `uploadId` status; TTL cleans up after 24h if incomplete
6. **Transcode trigger**: When all chunks received, EventBridge rule fires → Step Functions starts transcoding workflow
7. **Completion**: Partner receives webhook/notification; video ID returned; metadata visible in catalog

**Key idempotency**: `Idempotency-Key` header prevents duplicate chunk uploads; S3 multipart upload ID ensures exactly-once per `uploadId`.

#### Playback Flow (Viewer)
1. **Client requests video**: Viewer App calls `GET /api/v1/videos/{videoId}` → Video Lambda fetches metadata from DynamoDB
2. **Manifest retrieval**: Video Lambda returns `hls_manifest_key` and `dash_manifest_key` (S3 object keys)
3. **Signed CDN URLs**: Lambda@Edge rewrites manifest URLs to CloudFront signed URLs (token + expiry); validates geo-blocking via KeyValueStore in <50ms
4. **Client fetches manifest**: Viewer fetches `.m3u8` (HLS) or `.mpd` (DASH) from nearest CloudFront edge; manifest lists segment URLs and quality levels
5. **Segment playback**: Player requests first few segments; each segment has quality level; client measures bandwidth and switches quality adaptively
6. **DRM license**: If content protected, player requests license from SPEKE provider; CloudFront KeyValueStore validates entitlement; license delivered via Widevine/FairPlay/PlayReady
7. **View tracking**: After 3s playback, client calls `POST /api/v1/videos/{videoId}/view` → Kinesis → Flink aggregates view count every 30s → DynamoDB `ViewCounts`
8. **Resume playback**: Client calls `GET /api/v1/videos/{videoId}/progress` → DynamoDB `ViewingHistory` returns last offset; player seeks to that position

**Key consistency**: View tracking is eventually consistent; resume path uses strong consistency read from DynamoDB (consistent read flag).

#### Recommendation Flow (Personalized Home Feed)
1. **Daily candidate generation**: SageMaker batch job trains ALS (alternating least squares) and collaborative filtering models on view history; generates candidate video sets per profile
2. **Candidate ranking**: Features extracted per video (genre, actors, release year, watch-time distribution); deep learning ranker (LightGBM/XGBoost) scores candidates; features include: user's historical preferences, trending signals, freshness, diversity
3. **Daily refresh**: At off-peak hours, Ranker produces sorted candidate sets; stored in ElastiCache Redis as sorted sets per profile: `video_id → score`
4. **Real-time serving**: Home feed API (Lambda) reads top-K from Redis sorted set; sub-ms per candidate; Personalize real-time endpoint can re-rank based on current session context (time of day, device type)
5. **Cold start**: New videos get initial score from metadata features; after 10 views, collaborative model takes over
6. **Diversity enforcement**: Max 1 video per genre in top 10; minimum 20% "surprise me" selections from long-tail

**Key freshness**: Daily refresh balances cost vs freshness; real-time Personalize endpoint handles session-level signals.

### Concurrency Handling
- **Upload chunk tracking**: DynamoDB `Uploads` table uses `ConditionalExpression` for atomic status updates; `uploadId` is unique per partner session
- **View progress**: `ViewingHistory` uses atomic `UpdateExpression` with `watch_offset_sec = :new_offset IF :new_offset > :old_offset` to prevent stale resume positions
- **View count aggregation**: Kinesis → Flink sinks use idempotent DynamoDB `ADD` operations every 30s; batched writes avoid hot partition
- **Recommendation sorted sets**: Redis `ZADD` is idempotent; daily refresh from SageMaker overwrites entire set per profile

### Consistency Model
- **Metadata**: Strong consistency for write-then-read patterns (DynamoDB default consistent read); eventual consistency for cross-service updates (OpenSearch eventual from DynamoDB CDC)
- **View counts**: Eventual consistency; updated every 30s; acceptable for UI display
- **Watch progress**: Strong consistency for resume path; update with conditional `IF new > old`
- **Recommendations**: Daily batch refresh; real-time Personalize endpoint provides latest session signals
- **DRM licenses**: Per-license issuance is idempotent; SPEKE ensures license tied to user entitlement

### Failure Scenarios & Recovery
| Failure | Impact | Recovery |
|---------|--------|----------|
| **API Gateway outage** | All API calls fail | Retry with exponential backoff; ALB health checks route traffic |
| **S3 upload failure** | Incomplete video; partner retry | Multipart upload ID allows resume; TTL cleanup of incomplete uploads |
| **MediaConvert failure** | Transcode job fails; retry in Step Functions | Max retries = 3 with exponential backoff; dead-letter queue for manual intervention |
| **CloudFront cache miss surge** | Origin overload; increased egress | Origin Shield ensures single fetch per region; autoscaling origin fleet |
| **DynamoDB throttling** | Read/write failures | Auto-scaling; adaptive capacity; backoff retry; provisioned mode with auto-scaling |
| **OpenSearch node failure** | Search degraded | Replica nodes take over; cluster auto-heals; snapshot restore if needed |
| **ElastiCache Redis failure** | Cache misses; fallback to DB | Cluster mode auto-rebalancing; read-through cache pattern; read replica |
| **Kinesis shard exhaustion** | View event backpressure | Auto-scale shards; increase retention; DLQ for failed records |
| **MediaPackage origin failure** | Packaging unavailable | S3 fallback; MediaPackage multi-origin; failover to next available origin |
| **SPEKE DRM license failure** | Protected content unplayable | License cache at edge; fallback to next DRM system; user can switch quality |
| **Geo-policy propagation delay** | Content accessible in blocked region briefly | CloudFront KeyValueStore TTL = 5 min; push updates via EventBridge; eventual consistency |

### Bottleneck Analysis
1. **CDN egress cost** → Dominant cost; levers: cache optimization, origin shielding, regional pricing contracts
2. **Transcoding GPU capacity** → Bursty; levers: on-demand queues (MediaConvert), per-title encoding, spot instance fleet for workers
3. **DynamoDB hot partitions** → Popular videos with high view counts; levers: composite PK with UUID v7, view count aggregation every 30s, separate `ViewCounts` table
4. **OpenSearch cluster cost** → Warm nodes for long-tail; levers: snapshot backups, index lifecycle management, hot/warm tiering
5. **Redis memory pressure** → Sorted sets per profile; levers: TTL on stale candidates, daily refresh window, memory-optimized instance types
6. **DRM license latency** → Must not delay playback; levers: edge caching (CloudFront KeyValueStore), SPEKE provider provisioned concurrency, pre-warmed connections

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
- **API layer**: API Gateway + ALB scale automatically with request rate; add more Lambda concurrent executions
- **Transcoding**: MediaConvert on-demand queues auto-scale; Step Functions Express workflows scale to thousands per second; add more GPU workers via spot fleet
- **CDN**: CloudFront auto-scales with traffic; 400+ PoPs globally; no capacity planning needed
- **DynamoDB**: On-demand mode scales automatically; partition key distribution ensures uniform scaling
- **ElastiCache Redis**: Add shards in cluster mode; read replicas for read scaling; TTL reduces key count over time
- **OpenSearch**: Add data nodes; increase shard count; warm/cold tiering moves old indices to cheaper storage

### Load Balancing
- **Global**: Route 53 latency-based + geo routing + health checks; directs viewers to nearest CloudFront + API endpoint
- **Regional**: ALB distributes API Gateway traffic across Availability Zones; target group health checks
- **CDN**: Anycast routing; CloudFront PoPs automatically distribute load; origin shield reduces origin pressure
- **Lambda**: AWS manages concurrent execution scaling; per-region limit increases as needed

### Fault Tolerance
- **Multi-AZ**: All stateful services (DynamoDB, ElastiCache, RDS) deployed across 3 AZs
- **Data replication**: S3 has 3-way replication within region; DynamoDB global tables for cross-region; OpenSearch replica nodes
- **Circuit breakers**: Step Functions Catch/Retry; Lambda error handling; API Gateway throttling
- **Graceful degradation**: If transcoding fails, video marked `processing`; viewer sees placeholder thumbnail; metadata indicates unavailable
- **Failover**: DynamoDB Global Tables (cross-region); OpenSearch snapshot restore; Kinesis increased retention

### Availability & Disaster Recovery
| Metric | Target | Strategy |
|--------|--------|----------|
| **RTO (Recovery Time Objective)** | < 30 min | DynamoDB point-in-time recovery; S3 versioning; Step Functions state restart |
| **RPO (Recovery Point Objective)** | < 1 hour | Kinesis retention 24h; S3 event history; DynamoDB TTL; daily batch refreshes |
| **Playback availability** | 99.99% | CloudFront multi-AZ; origin failover; MediaPackage redundancy; DRM license cache |
| **Metadata availability** | 99.99% | DynamoDB multi-AZ; ElastiCache replication; OpenSearch replica |
| **Cross-region DR** | RTO < 4 hr, RPO < 24 hr | DynamoDB Global Tables (us-east-1 → eu-west-1); S3 cross-region replication; OpenSearch cross-cluster replication |

### Performance Optimization
- **Edge caching**: CloudFront caches manifests and popular video segments; TTL configured per content type; origin shield ensures single origin fetch
- **Manifest pre-warming**: Popular videos pre-fetched to edge based on predictive analytics; reduces startup latency
- **Connection pooling**: HTTP/2 multiplexed connections from player to CDN; reduce TCP handshake latency
- **Binary segment transfer**: Video segments served as binary over HTTPS; optimized for mobile networks; range requests for seek
- **Compression**: GZIP/ Brotli for manifest text files; not for video segments (already compressed)
- **Query optimization**: DynamoDB query with specific PK/SK; OpenSearch filter caches; Redis read-through with TTL

---

## 9. Security & Data Protection

### Authentication (Optional)
- **Identity verification**: JWT issued by Cognito User Pools; OAuth 2.0 / OpenID Connect; social login (Apple, Google, Facebook)
- **Token lifecycle**: Access token TTL = 15 min; refresh token TTL = 30 days; revocation via Cognito; silent refresh via SDK
- **Multi-tenant isolation**: Each API call includes `X-Profile-ID` header; DynamoDB queries scoped to profile; S3 keys scoped to account

### Authorization (Optional)
- **Role-based access control**: 
  - `viewer`: Read-only access to catalog and own watch history
  - `partner`: Ingest management, metadata update for own content
  - `moderator`: Flag/review content, approve/reject
  - `admin`: Platform-wide config, user management, A/B test controls
- **Resource-level permissions**: DynamoDB fine-grained access control (FGAC); S3 bucket policies; API Gateway resource policies

### Data Encryption (Optional)
- **Encryption in transit**: TLS 1.3 everywhere; API Gateway terminates TLS; CloudFront supports custom TLS; S3 HTTPS-only
- **Encryption at rest**: 
  - S3: SSE-S3 (AES-256) or SSE-KMS for all encoded assets
  - DynamoDB: AWS managed KMS; customer-managed keys for PII
  - RDS: AWS KMS encryption for PostgreSQL metadata
  - ElastiCache: In-transit TLS; at-rest encryption optional per cluster
- **Key management**: AWS KMS with CMKs rotated annually; separate KMS keys per environment (prod/staging/dev); alias-based access control

### PII / Sensitive Data
- **Data minimization**: Store only essential profile data (name, email, watch history); no credit card data in system (handled by payment provider)
- **Masking**: Email addresses partially masked in logs/moderation UI; user-generated metadata screened for PII
- **Retention**: Viewing history TTL = 1 year; search index retains 90 days; moderation logs retained 7 years for compliance
- **Access restrictions**: Profile data accessed only via authenticated API; DynamoDB point-in-time recovery; audit logs immutable

### Abuse Prevention
- **Rate limiting**: Per-API-key limits (view API: 200/min, upload: 50/min, search: 30/min); API Gateway throttling; WAF bot control
- **Spam prevention**: CAPTCHA for account creation; content flagging flow; moderation queue with A2I human review
- **Bot mitigation**: WAF rules for known bot signatures; CAPTCHA challenges; rate limit exceeded returns 429 with Retry-After header
- **Content ID**: Automated ML scan (Rekognition) for copyright/NSFW; human review queue; takedown notices processed via Step Functions workflow
- **Account takeover prevention**: MFA enforcement after 3 failed login attempts; device fingerprinting; anomalous session detection (impossible travel, unusual geo)

### Audit Logging
- **Operation logging**: All API calls logged to CloudWatch Logs with correlation ID; include user ID, endpoint, request ID, response status, latency
- **Data change logging**: DynamoDB Streams captures all item-level changes; OpenSearch index changes; S3 version events
- **DRM audit**: License issuance logged with user ID, content ID, DRM system, timestamp; retained 90 days for compliance
- **Moderation actions**: All moderation decisions (approve/reject/escalate) logged with reviewer ID, timestamp, rationale; retained 7 years
- **Retention**: Audit logs exported to S3 Parquet daily; retained 1 year; compliance logs (DRM, moderation) retained 7 years per regulation

---

## 10. Observability & Operations

### Metrics
| Category | Metric | Description | Alert Threshold |
|----------|--------|-------------|-----------------|
| **Playback** | `playback_startup_latency_ms` | Time from play request to first frame | p99 > 5s |
| | `rebuffer_ratio` | % of playback time spent rebuffering | > 0.5% |
| | `concurrent_streams` | Number of active streams globally | Sudden drop/increase |
| | `cdn_cache_hit_ratio` | % of requests served from edge | < 80% (increase origin load) |
| **API** | `api_request_latency_ms` | End-to-end API latency (p99) | p99 > 200ms |
| | `api_error_rate` | % of requests returning 4xx/5xx | > 1% |
| | `rate_limit_exceeded` | Count of 429 responses | Sudden spike |
| **Transcoding** | `transcode_job_duration_sec` | Job duration from queue start to completion | p99 > 4 hr |
| | `transcode_queue_depth` | Pending jobs in SQS | > 10K pending |
| | `media_convert_throughput` | Segments processed per minute | < 80% of provisioned |
| **Metadata** | `metadata_read_latency_ms` | DynamoDB read latency p99 | > 50ms |
| | `metadata_write_latency_ms` | DynamoDB write latency p99 | > 20ms |
| | `dynamodb_throttled_requests` | Count of throttled requests | > 1% of total |
| **Search** | `search_latency_ms` | OpenSearch query latency p99 | > 100ms |
| | `search_error_rate` | % of failed search queries | > 0.1% |
| **Recommendations** | `rec_feed_latency_ms` | Home feed API latency p99 | > 100ms |
| | `rec_candidate_count` | Number of candidates per profile | Sudden drop |
| **DRM** | `drm_license_latency_ms` | License request latency p99 | > 200ms |
| | `drm_license_error_rate` | % of failed license requests | > 0.5% |
| **Infrastructure** | `cpu_utilization` | Average CPU across transcoding workers | > 80% sustained |
| | `memory_utilization` | Average memory across workers | > 85% sustained |
| | `network_in_out` | CDN egress/inbound traffic | Sudden spike |

### Logging
- **Structured logging**: JSON format with correlation ID, request ID, user ID, endpoint, latency, status code, timestamp
- **Correlation IDs**: Generated at API Gateway; propagated through Lambda, Step Functions, Kinesis; enables end-to-end trace
- **Key log sources**:
  - API Gateway access logs
  - Lambda function logs (CloudWatch Logs)
  - Step Functions execution history
  - Kinesis Data Streams records
  - DynamoDB Streams events
  - OpenSearch slow queries
  - ElastiCache slow queries (if any)
  - MediaConvert job completion events
  - CloudFront access logs (edge metrics)
  - WAF logs (bot protection)
  - Shield dashboard (DDoS metrics)

### Distributed Tracing
- **X-Ray end-to-end**: Trace IDs propagated from API Gateway → Lambda → Step Functions → Kinesis → DynamoDB → OpenSearch
- **Service map**: Automatic service map in X-Ray console; identify latency hotspots and error paths
- **Custom annotations**: Key business metrics annotated at each service level (e.g., `video_id`, `upload_id`, `profile_id`)
- **Trace retention**: 90 days in X-Ray; longer retention via S3 export for forensic analysis

### Alerting
- **CloudWatch Alarms**: Metric-based alarms with SNS notifications to on-call pager; evaluate over 5 consecutive periods
- **Alarms configured**:
  - Playback startup latency p99 > 5s for 5 min
  - Rebuffer ratio > 0.5% for 10 min
  - API error rate > 1% for 5 min
  - Transcode queue depth > 10K for 5 min
  - DynamoDB throttled requests > 1% for 5 min
  - Search error rate > 0.1% for 5 min
  - DRM license error rate > 0.5% for 5 min
  - WAF blocked requests spike > 10x baseline
- **Runbooks**: Each alarm has associated runbook in Confluence; runbook includes diagnosis steps, rollback procedures, escalation contacts

### Operational Recovery
- **Common incident response**:
  1. **Identify**: Check X-Ray trace, CloudWatch dashboards, correlation ID
  2. **Diagnose**: Read logs, check service health, verify capacity metrics
  3. **Mitigate**: Circuit breaker, scale up/down, rollback recent deployment, warm up origin
  4. **Resolve**: Fix code/config, restart service, re-sync state from backup
  5. **Validate**: Verify metric return to normal; run smoke tests
  6. **Post-mortem**: Document root cause, action items, prevent future recurrence
- **Disaster recovery drill**: Quarterly; failover to secondary region; validate RTO/RPO; update runbooks

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|------------------------|
| **Open Connect-style CDN (CloudFront vs custom edge)** | CloudFront provides 400+ PoPs globally with zero infrastructure management; origin shield reduces origin egress by ~40%; Lambda@Edge enables auth/geo at edge; custom Open Connect would require building/operating edge network | - Custom CDN (Netflix Open Connect): full control, but massive CAPEX/OpEx to build edge network<br>- Akamai/Verizon CDN: similar coverage, but higher cost per TB; less Lambda@Edge flexibility |
| **Per-title encoding vs fixed ladder** | Per-title encoding analyzes each video's complexity; simple videos get 5 renditions, complex action get 8; reduces storage 20-30% and transcoding cost 40% without quality loss | - Fixed ladder (8 renditions for all): simpler, but wastes compute on simple content, over-encodes complex content |
| **Cassandra for viewing history vs DynamoDB** | Cassandra: wide-column, high-write feed; but poor per-user query performance, no TTL built-in, operational overhead | - DynamoDB: single-digit ms, TTL, point-in-time recovery, built-in scalability, FGAC<br>- PostgreSQL: ACID, rich queries, but doesn't scale to millions of concurrent writers |
| **Kafka/Flink for view aggregation vs simple CloudWatch metrics** | Kafka + Flink: exactly-once semantics, windowed aggregation, event-driven; supports complex analytics (sessionization, retention) | - CloudWatch metrics: simpler, but only supports basic counters; no per-user state, no windowed analytics<br>- Redis INCR: fast but doesn't support time-windowed aggregation or exactly-once |
| **ElastiCache Redis sorted sets for recommendations vs full SageMaker real-time** | Redis: sub-ms latency, simple sorted-set read; daily batch refresh from SageMaker balances cost vs freshness | - Real-time Personalize: freshest signals, but 2-3x cost; latency higher (~200ms); minimum 1K requests/min per endpoint<br>- No recommendations: simpler, but poor user engagement; not acceptable for Netflix-scale |
| **DynamoDB on-demand vs provisioned capacity** | On-demand: automatic scaling, no capacity planning; pay-per-use; ideal for unpredictable bursty workloads (uploads, view spikes) | - Provisioned: lower cost at steady state, but requires capacity forecasting; risk of throttling during spikes; operational overhead |
| **Geo-blocking at CloudFront edge vs origin enforcement** | CloudFront KeyValueStore: sub-ms latency; enforces at edge; no round-trip to origin; reduces playback latency; eventual consistency acceptable | - Origin enforcement: 100ms+ round-trip; breaks playback startup; only as fallback; not user-visible |
| **Daily recommendation refresh vs real-time ranking** | Daily refresh: cost-effective, proven at scale; SageMaker batch + Redis serving; fresh enough for home feed | - Real-time ranking every request: most freshest, but 3-5x cost; latency ~200ms; Personalize real-time endpoint limits |
| **Eventual consistency for view counts vs strong consistency** | Eventual: acceptable for display; batched aggregation reduces write pressure; 30s update interval; simple implementation | - Strong consistency: every view immediately reflected; high write pressure on DynamoDB; risk of hot partitions; complex implementation |

### Alternatives Considered
1. **User-generated content (YouTube model)**: Would require uploader transcoding pipeline, content moderation, copyright enforcement (Content ID). Rejected: Netflix is curated partner content only; no user uploads.
2. **gRPC over HTTP/2 for all internal services**: Considered for low-latency inter-service comms; but REST/HTTP + JSON broader client compatibility; API Gateway handles protocol translation.
3. **TensorFlow Probabilistic Models for recommendations**: Considered for advanced ranking; rejected: LightGBM/XGBoost is simpler, cheaper, and sufficient for top-K home feed; lower latency.
4. **WebSocket for real-time playback progress**: Considered for live edge cases; rejected: HTTP-based progress reporting is sufficient; WebSocket adds complexity for occasional progress updates.
5. **Separate database per region (multi-tenant isolation)**: Considered for data residency; rejected: DynamoDB Global Tables + CloudFront KeyValueStore provides per-region content availability with global catalog; simpler architecture.
6. **AV1 codec over H.264/H.265**: Considered for better compression; rejected: broader device support for H.264/H.265; AV1 support growing but not universal; hybrid approach: AV1 for 4K where supported, H.264 fallback.

### Bottlenecks & Limitations
1. **CDN egress cost remains the dominant operational expense**; difficult to reduce without reducing content volume or increasing cache hit ratio
2. **Transcoding GPU capacity is bursty and expensive**; per-title encoding reduces cost but requires complex analysis; spot instances add failure handling overhead
3. **DynamoDB hot partitions on popular videos** (e.g., trending show release day); mitigated by view count aggregation every 30s, separate `ViewCounts` table, UUID v7 composite keys
4. **Redis memory pressure with many profiles and candidates**; mitigated by TTL on stale entries, daily refresh window, memory-optimized instance types, candidate pruning
5. **DRM license latency must not delay playback**; edge caching (KeyValueStore) helps but depends on policy propagation; SPEKE provider concurrency limits
6. **Geo-policy propagation delay**; EventBridge + KeyValueStore updates every 5 min; content may be briefly accessible in blocked region after policy change

### Future Improvements
1. **AV1/AV2 codec adoption** as primary codec; better compression (~30% bitrate reduction vs H.265); gradual device support expansion
2. **Machine learning-powered per-title encoding optimization**; auto-detect complexity scenes; optimize bitrate ladder per video
3. **Real-time recommendation personalization** using Amazon Personalize real-time endpoints for session-based signals; improve engagement
4. **Multi-region active-active** with DynamoDB Global Tables and Route 53 latency-based routing; improve RTO and reduce latency for global users
5. **Progressive loading and pre-fetching** based on viewer behavior; pre-fetch next 3 segments based on watch pattern; reduce rebuffer
6. **Adaptive keyframe interval** per video; optimize seek time and bandwidth; per-video encoding parameters
7. **Video analytics ML pipeline** for content insights; detect engagement drop-off points; inform content acquisition decisions
8. **Cost optimization**: S3 Intelligent-Tiering auto-migration; DynamoDB on-demand with usage caps; Spot instance fleets for transcoding with fallback to on-demand

---

## Interview Summary

### Core Architectural Decisions
1. **CDN-first playback architecture**: CloudFront + S3 + Lambda@Edge provides global low-latency video delivery without managing edge infrastructure; the trade-off is ongoing egress cost but eliminates CAPX for edge nodes.
2. **Partner ingest pipeline with async transcoding**: Decouples partner upload from video availability via SQS + Step Functions + MediaConvert; partners accept 30-min ready latency in exchange for unlimited scale and no player-side processing.
3. **Per-title encoding**: Reduces storage and compute cost by 20-30% compared to fixed ladder; each video analyzed for complexity; simple content gets fewer renditions, complex action gets more.
4. **DynamoDB as the primary metadata store**: Single-digit ms latency at any scale; on-demand capacity handles bursty workloads (upload spikes, view count updates); TTL and FGAC provide operational simplicity.
5. **Daily batch recommendation refresh**: Balances cost vs freshness; SageMaker batch training + Redis serving provides sub-ms home feed latency; real-time Personalize endpoint available for session-based re-ranking.

### Biggest Technical Challenges
1. **CDN egress cost optimization**: At petabyte scale, even 1% improvement in cache hit ratio saves millions annually; requires predictive caching, origin shield, and regional pricing negotiations.
2. **Transcoding pipeline at scale**: Per-title encoding is compute-intensive; balancing quality vs cost; managing GPU spot instance failures and queue depth; ensuring 30-min ready latency for all uploaded content.
3. **DynamoDB hot partitions on trending content**: New releases, trending shows cause write spikes; mitigated by aggregation intervals, separate counters, and careful key design with UUID v7.
4. **DRM license delivery latency**: Must not delay playback startup (<200ms); edge caching helps but requires careful key management and policy propagation; multi-DRM (Widevine/FairPlay/PlayReady) increases complexity.
5. **Geo-policy enforcement at scale**: 200+ regions, per-title blocking; CloudFront KeyValueStore provides sub-ms lookup but eventual consistency; push updates via EventBridge; race conditions between policy change and content availability.

### Key Trade-offs
1. **Cost vs freshness**: Daily recommendation refresh vs real-time ranking; daily saves cost, real-time provides freshest signals but at 2-3x cost and higher latency.
2. **Complexity vs control**: Custom Open Connect CDN vs CloudFront-managed; custom gives full control but requires billions in infrastructure; CloudFront provides 95% of benefit with 5% of effort.
3. **Strong consistency vs scalability**: Strong consistency for view counts/resume position vs eventual consistency acceptable for display; strong consistency limits write throughput and risks hot partitions.
4. **Latency vs feature richness**: DRM license latency vs feature set; sub-200ms constraint limits complex license logic; simpler license flow serves more users smoothly.
5. **Storage cost vs tiering aggressiveness**: Hot tier (S3 Standard) vs cold tier (Glacier); aggressive tiering reduces cost but increases retrieval latency and complexity; current 80/20 hot/cold split balances cost and access.

### Potential Follow-up Questions
1. **How would you handle live linear channels?** Would add a separate pipeline: RTMP ingest → MediaLive → HLS → CloudFront → CDN; channel guide API; limited concurrent viewers per channel.
2. **What if you needed to support user-generated uploads?** Would add content moderation pipeline (Rekognition + human review), Content ID for copyright, uploader-facing transcoding, and community features (comments, likes, channels).
3. **How would you implement A/B testing for UI changes?** Would use feature flag service (LaunchDarkly or internal); DynamoDB feature flag table; Step Functions to route user traffic; metrics in CloudWatch; statistical significance testing.
4. **What's your approach to password sharing mitigation?** Would implement profile PIN, concurrent stream limits per tier, household detection via IP/device fingerprinting; enforce stream limits at API Gateway level; gentle upsell prompts.
5. **How would you handle 8K video streaming?** Would add 8K rendition to encoding ladder (HEVC/H.265); ensure CDN supports 8K segments; use AV1 for 8K where supported; adaptive quality based on bandwidth; 8K requires ~25+ Mbps sustained.