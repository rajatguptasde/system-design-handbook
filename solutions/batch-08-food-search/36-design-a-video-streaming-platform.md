# System Design: Video Streaming Platform

## 1. Problem Understanding

### Problem Statement
Design a global video streaming platform (like YouTube/Netflix) that supports video upload, transcoding into multiple resolutions, adaptive bitrate streaming (HLS/DASH), search, recommendations, and playback with minimal buffering. The system must handle massive scale: billions of daily views, petabytes of storage, and terabits of egress bandwidth.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **User-generated (YouTube) or curated catalog (Netflix)?** | Hybrid: support both user uploads and premium content ingestion |
| **Live streaming required?** | Yes, but as a separate pipeline (RTMP/SRT ingest → MediaLive → HLS/DASH); VOD is primary focus |
| **Maximum video duration/size?** | 12 hours / 256 GB (YouTube limit); typical videos 10–30 min |
| **Geo-restrictions / DRM?** | Yes: per-title geo-blocking via CloudFront geo-restriction; DRM via Widevine/FairPlay/PlayReady |
| **Monetization?** | Ads (pre/mid/post-roll), subscriptions, rentals — handled by separate billing service |
| **Analytics / metrics?** | Yes: view counts, watch time, completion rate, QoE metrics (rebuffer ratio, startup latency) |
| **Content moderation?** | Yes: automated (ML-based copyright/NSFW detection) + human review queue |

### Scope & Assumptions
- **In scope**: Upload (chunked/resumable), transcoding pipeline, adaptive streaming (HLS/DASH), CDN delivery, metadata API, search, recommendations, view counting, DRM, geo-blocking
- **Out of scope**: Live streaming deep dive, ad insertion (SSAI/CSAI), billing/payments, creator studio analytics UI, mobile app implementation
- **Scale targets**: 500 hours uploaded/minute, 1B hours watched/day, 5B video page views/day (from grokking-system-design YouTube estimates)
- **Consistency model**: Eventual consistency for metadata/search; strong consistency for upload completion, payment-gated content access

### Actors / User Roles
| Role | Capabilities |
|------|--------------|
| **Viewer** | Browse, search, stream video, adjust quality, resume playback, like/comment/share |
| **Creator** | Upload video (chunked), manage metadata, view analytics, monetization settings |
| **Content Partner** | Bulk ingest (Aspera/S3 batch), premium content metadata, DRM policies, geo-restrictions |
| **Moderator** | Review flagged content, approve/reject, manage copyright claims |
| **Admin** | Platform config, transcoding ladder, CDN policies, abuse prevention |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | **Chunked/resumable upload**: Client splits video into chunks, uploads via pre-signed URLs, resumes after interruption | P0 |
| FR2 | **Transcoding pipeline**: Convert raw upload into adaptive bitrate ladder (240p–4K/8K), per-title encoding, audio tracks, thumbnails, sprites | P0 |
| FR3 | **Adaptive bitrate streaming**: Serve HLS (`.m3u8`) and DASH (`.mpd`) manifests; client switches quality based on bandwidth | P0 |
| FR4 | **Global CDN delivery**: Video segments served from edge; origin only on cache miss | P0 |
| FR5 | **Metadata API**: CRUD for video metadata (title, description, tags, visibility, monetization) | P0 |
| FR6 | **Search & discovery**: Full-text search on title/description/tags/transcripts; autocomplete; trending | P0 |
| FR7 | **Recommendations**: Personalized home feed, related videos, watch-next | P1 |
| FR8 | **View counting**: Increment view count on legitimate play (not bot); eventual consistency acceptable | P0 |
| FR9 | **Resume playback**: Store watch progress per user/video; resume from offset | P1 |
| FR10 | **DRM & geo-blocking**: Widevine/FairPlay/PlayReady license delivery; CloudFront geo-restriction | P1 |
| FR11 | **Content moderation**: Automated ML scan (copyright, NSFW) + human review queue | P1 |
| FR12 | **Captions/subtitles**: Upload WebVTT/SRT; serve with manifests | P2 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target | Rationale |
|----|-------------|--------|-----------|
| NFR1 | **Playback startup latency** | < 2 seconds (p50), < 5 seconds (p99) | User retention drops sharply after 2s |
| NFR2 | **Rebuffer ratio** | < 0.5% of sessions | QoE benchmark |
| NFR3 | **Availability (playback)** | 99.99% (4 nines) | Revenue-critical path |
| NFR4 | **Availability (upload)** | 99.9% | Can tolerate minutes of delay |
| NFR5 | **Upload-to-ready latency** | < 5 min for 1080p; < 30 min for 4K | Creator expectation |
| NFR6 | **Storage durability** | 99.999999999% (11 nines) | S3 standard |
| NFR7 | **Metadata read latency** | < 50 ms (p99) | Cache hit path |
| NFR8 | **Search latency** | < 100 ms (p99) | OpenSearch cluster |
| NFR9 | **Scalability** | Linear horizontal scaling to 10x current peak | Future-proof |
| NFR10 | **Data residency** | GDPR/CCPA compliance; regional storage options | Legal requirement |

### Out of Scope
- Live streaming encoding/transcoding (separate MediaLive pipeline)
- Ad decisioning/insertion (SSAI/CSAI) — separate ad server
- Billing/subscription management — separate service
- Creator studio frontend — separate application
- Comment threading/moderation UI — separate service
- Video editing/trimming post-upload — out of scope

---

## 3. Capacity Estimation

### Assumptions (labeled, not measured)
| Parameter | Value | Source |
|-----------|-------|--------|
| Hours uploaded/minute | 500 | grokking-system-design YouTube |
| Average video length | 10 minutes | grokking-system-design YouTube |
| Encoded size per hour (all renditions) | 3 GB | grokking-system-design YouTube |
| Hours watched/day | 1 billion | grokking-system-design YouTube |
| Average bitrate (weighted) | 2.5 Mbps | grokking-system-design YouTube |
| Video page views/day | 5 billion | grokking-system-design YouTube |
| Read/write ratio | ~10,000:1 | Derived (views vs uploads) |
| Peak:average ratio | 3:1 | Typical diurnal pattern |
| Retention period | 10 years | Business requirement |

### Computed Estimates

#### Upload Path
```
Uploads per day = 500 hrs/min × 60 min/hr × 24 hr × (6 videos/hr) = 4.32M videos/day
Uploads per second (avg) = 4.32M / 86,400 = 50 videos/sec
Uploads per second (peak) = 50 × 3 = 150 videos/sec
```

#### Storage
```
Daily raw ingest = 500 hrs/min × 60 × 24 = 720,000 hours/day
Daily encoded storage = 720,000 hrs × 3 GB/hr = 2.16 PB/day
Annual encoded storage = 2.16 PB × 365 = 788 PB/year
10-year total (no tiering) = ~7.9 EB
With tiering (80% cold after 90 days): ~1.5 EB hot + 6.4 EB cold (S3 Glacier)
```

#### Bandwidth (Egress — the dominant cost)
```
Concurrent streams (avg) = 1B hrs/day × 3600 sec/hr / 86,400 sec = 41.7M
Concurrent streams (peak) = 41.7M × 3 = 125M
Egress (avg) = 41.7M × 2.5 Mbps = 104 Tbps
Egress (peak) = 125M × 2.5 Mbps = 312 Tbps
Origin egress (cache miss rate ~2%) = 2–6 Tbps (manageable)
```

#### Metadata & Search
```
Metadata reads (video page views) = 5B / 86,400 = 58K QPS (avg), 174K QPS (peak)
Search queries = ~10% of page views = 5.8K QPS (avg), 17K QPS (peak)
View count increments = 1B views/day = 11.6K writes/sec (avg), batched
```

#### Transcoding Compute
```
Segments per video (10 min, 6-sec segments) = 100 segments
Renditions per video = 8 (240p, 360p, 480p, 720p, 1080p, 1440p, 2160p, 4320p) + audio
Transcode tasks per video = 100 × 8 = 800 segment-tasks
Daily segment-tasks = 4.32M × 800 = 3.46B tasks/day = 40K tasks/sec (avg)
GPU worker throughput ~30 segments/min = 0.5 segments/sec
Workers needed (peak) = 150 videos/sec × 800 tasks / 0.5 = 240K concurrent GPU workers
→ Use spot fleet + autoscaling; per-title encoding reduces renditions for simple content
```

### Key Observations Influencing Architecture
1. **Egress dominates cost** → CDN is mandatory; origin must handle only cache misses
2. **Read-heavy (10,000:1)** → Aggressive caching (CloudFront + ElastiCache) for metadata/manifests
3. **Upload is async** → Decouple upload from transcoding via queue; creators accept minutes of delay
4. **Storage tiering essential** → 80% of views on 20% of content (Pareto); move cold to Glacier
5. **Transcoding is bursty** → Queue-based with autoscaling workers; per-title encoding reduces waste
6. **View counting is high-write** → Async aggregation via Kinesis/Flink → batched DynamoDB updates

---

## 4. API Design

### Authentication & Authorization
- **Auth**: JWT in Authorization header (issued by Cognito/OIDC provider)
- **Scopes**: `video:upload`, `video:read`, `video:manage`, `admin:moderate`
- **Idempotency**: `Idempotency-Key` header for upload completion, view reporting

### Core Endpoints

#### Upload Flow
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/uploads` | Initiate upload; returns `uploadId`, `chunkSize` (default 8 MB), `preSignedUrls[]` |
| `PUT` | `{preSignedUrl}` | Upload single chunk (client → S3 directly) |
| `POST` | `/api/v1/uploads/{uploadId}/complete` | Signal completion; triggers transcoding; returns `videoId`, `status: "processing"` |
| `GET` | `/api/v1/uploads/{uploadId}/status` | Poll for chunk receipt status (resume support) |
| `DELETE` | `/api/v1/uploads/{uploadId}` | Abort multipart upload; cleanup S3 parts |

**Request: Initiate Upload**
```json
POST /api/v1/uploads
Authorization: Bearer <jwt>
Content-Type: application/json
{
  "title": "My Vacation",
  "description": "Trip to Hawaii",
  "fileSizeBytes": 2147483648,
  "contentType": "video/mp4",
  "tags": ["travel", "hawaii"],
  "visibility": "public",
  "monetization": { "enabled": true, "adFormat": "pre-roll" },
  "drm": { "required": false },
  "geoRestrictions": { "blocked": ["CN", "IR"] }
}
```

**Response: Initiate Upload**
```json
{
  "uploadId": "upl_abc123",
  "videoId": "vid_xyz789",
  "chunkSizeBytes": 8388608,
  "totalChunks": 256,
  "preSignedUrls": [
    "https://bucket.s3.region.amazonaws.com/uploads/upl_abc123/0?X-Amz-Signature=...",
    "https://bucket.s3.region.amazonaws.com/uploads/upl_abc123/1?X-Amz-Signature=...",
    "..."
  ],
  "expiresAt": "2026-12-06T12:00:00Z"
}
```

#### Video Playback
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/videos/{videoId}` | Get metadata + manifest URLs (HLS/DASH) |
| `GET` | `/api/v1/videos/{videoId}/manifest.m3u8` | HLS master playlist (redirects to CloudFront) |
| `GET` | `/api/v1/videos/{videoId}/manifest.mpd` | DASH manifest (redirects to CloudFront) |
| `GET` | `/api/v1/videos/{videoId}/progress` | Get user's watch progress (offset seconds) |
| `POST` | `/api/v1/videos/{videoId}/progress` | Update watch progress |
| `POST` | `/api/v1/videos/{videoId}/view` | Report view (client-side, after 3s playback) |

**Response: Video Metadata**
```json
GET /api/v1/videos/vid_xyz789
{
  "videoId": "vid_xyz789",
  "title": "My Vacation",
  "description": "Trip to Hawaii",
  "channelId": "ch_123",
  "channelName": "TravelVlogger",
  "durationSeconds": 642,
  "status": "ready",
  "hlsManifestUrl": "https://cdn.example.com/vid_xyz789/master.m3u8",
  "dashManifestUrl": "https://cdn.example.com/vid_xyz789/master.mpd",
  "thumbnails": {
    "default": "https://cdn.example.com/vid_xyz789/thumb_default.jpg",
    "high": "https://cdn.example.com/vid_xyz789/thumb_high.jpg"
  },
  "sprites": "https://cdn.example.com/vid_xyz789/sprites.vtt",
  "views": 125430,
  "likes": 3421,
  "publishedAt": "2026-12-05T10:30:00Z",
  "drm": { "widevine": true, "fairplay": true },
  "geoBlocked": ["CN", "IR"]
}
```

#### Search & Discovery
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/search?q={query}&pageToken={token}&pageSize=20` | Full-text search |
| `GET` | `/api/v1/search/autocomplete?q={prefix}` | Typeahead suggestions |
| `GET` | `/api/v1/videos/trending?region=US&category=music` | Trending videos |
| `GET` | `/api/v1/recommendations/home` | Personalized home feed |
| `GET` | `/api/v1/recommendations/related?videoId={id}` | Related videos |

#### Creator/Partner APIs
| Method | Path | Description |
|--------|------|-------------|
| `PATCH` | `/api/v1/videos/{videoId}` | Update metadata (title, description, tags, visibility) |
| `DELETE` | `/api/v1/videos/{videoId}` | Delete video (soft delete → Glacier) |
| `GET` | `/api/v1/videos/{videoId}/analytics` | Views, watch time, retention, demographics |
| `POST` | `/api/v1/videos/{videoId}/captions` | Upload WebVTT/SRT captions |

#### Moderation/Admin
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/moderation/queue?status=pending` | Review queue |
| `POST` | `/api/v1/moderation/{videoId}/decision` | Approve/reject/escalate |
| `POST` | `/api/v1/admin/transcoding/ladders` | Update per-title encoding profiles |

### Pagination / Filtering
- Cursor-based pagination (`pageToken` = base64 encoded `lastEvaluatedKey`)
- Filter: `region`, `category`, `language`, `duration`, `uploadDate`, `licenseType`

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| `400` | Invalid chunk number, malformed request | No |
| `401` | Expired/invalid JWT | No (re-auth) |
| `403` | Geo-blocked, DRM license denied, private video | No |
| `404` | Video not found, upload expired | No |
| `409` | Duplicate uploadId, concurrent metadata update | Yes (with backoff) |
| `429` | Rate limited (upload: 50/min, API: 1000/min) | Yes (exponential backoff) |
| `500` | Transcoding worker failure, S3 timeout | Yes |
| `503` | Transcoding queue backlog > threshold | Yes |

---

## 5. Data Model & Database Design

### Core Entities

```
┌─────────────────┐       ┌──────────────────┐       ┌──────────────────┐
│     Video       │       │  TranscodeJob    │       │    Segment       │
├─────────────────┤       ├──────────────────┤       ├──────────────────┤
│ video_id (PK)   │◄──────│ job_id (PK)      │◄──────│ segment_id (PK)  │
│ upload_id       │       │ video_id (FK)    │       │ job_id (FK)      │
│ channel_id      │       │ status           │       │ rendition_id     │
│ title           │       │ priority         │       │ sequence_num     │
│ description     │       │ created_at       │       │ duration_sec     │
│ status          │       │ started_at       │       │ s3_key           │
│ visibility      │       │ completed_at     │       │ size_bytes       │
│ duration_sec    │       │ error_message    │       │ checksum         │
│ drm_policy_id   │       │ worker_id        │       │ created_at       │
│ geo_policy_id   │       └──────────────────┘       └──────────────────┘
│ created_at      │                ▲                        ▲
│ updated_at      │                │                        │
│ published_at    │                │                        │
└─────────────────┘                │                        │
         ▲                         │                        │
         │                         │                        │
         │              ┌───────────┴───────────┐          │
         │              │                       │          │
         │       ┌──────┴──────┐         ┌───────┴───────┐  │
         │       │  Rendition  │         │   Manifest    │  │
         │       ├─────────────┤         ├───────────────┤  │
         │       │ rendition_id│         │ manifest_id   │  │
         │       │ video_id    │         │ video_id      │  │
         │       │ resolution  │         │ format (HLS/  │  │
         │       │ bitrate_kbps│         │  DASH)        │  │
         │       │ codec       │         │ s3_key        │  │
         │       │ audio_codec │         │ version       │  │
         │       │ s3_prefix   │         │ created_at    │  │
         │       │ created_at  │         └───────────────┘  │
         │       └─────────────┘                            │
         │                                                  │
         │       ┌──────────────────┐                       │
         └──────►│   ViewEvent      │                       │
                 ├──────────────────┤                       │
                 │ event_id (PK)    │                       │
                 │ video_id         │                       │
                 │ user_id          │                       │
                 │ timestamp        │                       │
                 │ watch_duration   │                       │
                 │ quality          │                       │
                 │ client_info      │                       │
                 └──────────────────┘                       │
```

### Database Selection & Justification

| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Video metadata, renditions, manifests** | **DynamoDB** | Single-digit ms latency at any scale; PK=video_id for hot reads; TTL for expired uploads; on-demand capacity for bursty writes |
| **User watch progress, view events (raw)** | **Kinesis Data Streams → Flink → S3 (Parquet)** | High-throughput append-only; Flink for windowed aggregation; S3 for analytics/ML |
| **Aggregated view counts, likes** | **DynamoDB (separate table)** | Batched updates from Flink; eventual consistency acceptable |
| **Search index (title, description, tags, transcripts)** | **OpenSearch (managed)** | Full-text, fuzzy, autocomplete; near-real-time indexing via CDC |
| **Recommendations (candidate sets, scores)** | **ElastiCache Redis (sorted sets) + S3 (model artifacts)** | Sub-ms latency for feed ranking; model retrained daily via SageMaker |
| **Video bytes (raw, encoded, thumbnails, sprites)** | **S3 (Standard → IA → Glacier)** | Immutable objects; lifecycle policies; multipart upload; pre-signed URLs |
| **Transcoding job queue** | **SQS (FIFO for ordering per video) + Step Functions** | Durable, ordered, exactly-once semantics; Step Functions orchestrates DAG |
| **DRM licenses, geo-policies** | **DynamoDB + CloudFront KeyValueStore** | Low-latency policy lookup at edge |
| **Audit logs, moderation actions** | **CloudWatch Logs + S3 (immutable)** | Compliance, debugging |

### Schema Details (DynamoDB)

#### Table: `Videos`
| Attribute | Type | Key | Notes |
|-----------|------|-----|-------|
| `video_id` | String | PK | UUID v7 (time-ordered) |
| `channel_id` | String | GSI1-PK | For channel video listings |
| `status` | String | GSI1-SK | `processing` \| `ready` \| `failed` \| `deleted` |
| `title` | String | | |
| `description` | String | | |
| `visibility` | String | | `public` \| `unlisted` \| `private` \| `scheduled` |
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
| `upload_id` | String | | For upload tracking |

**GSI1**: `channel_id` (PK) + `status#created_at` (SK) → List channel's ready videos by recency

#### Table: `TranscodeJobs`
| Attribute | Type | Key | Notes |
|-----------|------|-----|-------|
| `job_id` | String | PK | UUID |
| `video_id` | String | GSI1-PK | For video→jobs lookup |
| `status` | String | GSI1-SK | `queued` \| `running` \| `completed` \| `failed` |
| `priority` | Number | | Higher = urgent (partner content) |
| `rendition_ladder` | String | | JSON ref to encoding profile |
| `created_at` | Number | | |
| `started_at` | Number | | |
| `completed_at` | Number | | |
| `error_message` | String | | Nullable |

#### Table: `ViewCounts` (Aggregated)
| Attribute | Type | Key | Notes |
|-----------|------|-----|-------|
| `video_id` | String | PK | |
| `view_count` | Number | | Updated every 30s via Flink sink |
| `like_count` | Number | | |
| `last_updated` | Number | | |

#### Table: `WatchProgress`
| Attribute | Type | Key | Notes |
|-----------|------|-----|-------|
| `user_id#video_id` | String | PK | Composite key |
| `offset_seconds` | Number | | Resume position |
| `completed` | Boolean | | Watched > 90% |
| `updated_at` | Number | | TTL 1 year |

### Partitioning / Sharding Strategy
- **DynamoDB**: Natural partitioning by `video_id` (high cardinality). GSI on `channel_id` for creator dashboards.
- **OpenSearch**: Shard by `video_id` hash (12 shards base, scale to 60+). Replica count = 2.
- **Kinesis**: 100 shards base (1 MB/s ingest each); scale to 1000+ for peak. Partition key = `video_id` for ordering per video.
- **S3**: Prefix by `video_id` first 2 chars → `ab/cdef...` for flat listing performance.

### Data Lifecycle
| Data | Hot Tier | Warm Tier | Cold Tier | Deletion |
|------|----------|-----------|-----------|----------|
| Raw upload | S3 Standard (7 days) | — | — | Auto-delete after transcode |
| Encoded renditions (popular) | S3 Standard | — | — | Never |
| Encoded renditions (long-tail) | S3 Standard (90 days) | S3 IA (1 yr) | S3 Glacier Deep Archive | Never |
| Thumbnails/sprites | S3 Standard | — | — | Never |
| Manifests | S3 Standard | — | — | Never |
| View events (raw) | Kinesis (24h) → S3 Parquet | S3 IA (90d) | Glacier (7 yr) | Compliance |
| Aggregated counts | DynamoDB | — | — | Never |
| Search index | OpenSearch (hot nodes) | OpenSearch (warm nodes) | — | On video delete |

---

## 6. High-Level Architecture

### Generic Architecture Diagram (Technology-Agnostic)

```mermaid
flowchart TB
    subgraph Client["Client Layer"]
        Creator[Creator App]
        Viewer[Viewer App/Web]
        Partner[Partner Ingest]
    end

    subgraph Edge["Edge / CDN"]
        DNS[Global DNS / Geo-Routing]
        CDN[CDN Edge Network]
        WAF[WAF / Bot Protection]
    end

    subgraph Gateway["API Gateway Layer"]
        ALB[Load Balancer]
        APIGW[API Gateway]
        Auth[Auth / Rate Limit]
    end

    subgraph Upload["Upload Path (Async)"]
        UploadSvc[Upload Service]
        RawStore[(Object Storage: Raw)]
        ChunkQueue[Chunk Receipt Queue]
        UploadDB[(Metadata DB: Uploads)]
    end

    subgraph Transcode["Transcoding Pipeline"]
        TranscodeOrchestrator[Workflow Orchestrator]
        JobQueue[Transcode Job Queue]
        TranscodeWorkers[Transcode Workers (GPU/CPU)]
        EncStore[(Object Storage: Encoded)]
        ManifestGen[Manifest Generator]
    end

    subgraph Metadata["Metadata & Serving"]
        VideoSvc[Video Metadata Service]
        MetaCache[(Cache: Metadata/Manifests)]
        MetaDB[(Metadata DB: Videos)]
        SearchSvc[Search Service]
        SearchIdx[(Search Index)]
        RecSvc[Recommendation Service]
        RecCache[(Cache: Rec Candidates)]
    end

    subgraph Playback["Playback Path"]
        ManifestSvc[Manifest Service]
        DRMSvc[DRM License Service]
        ViewIngest[View Event Ingest]
    end

    subgraph Analytics["Analytics & Moderation"]
        ViewProcessor[Stream Processor (Flink)]
        ViewAggDB[(Aggregated Counts DB)]
        ModerationQueue[Moderation Queue]
        ModerationUI[Moderation Console]
        AnalyticsSvc[Analytics Service]
        DataLake[(Data Lake: Parquet)]
    end

    %% Connections
    Creator --> DNS
    Viewer --> DNS
    Partner --> DNS
    DNS --> CDN
    CDN --> WAF
    WAF --> ALB
    ALB --> APIGW
    APIGW --> Auth

    %% Upload flow
    Auth --> UploadSvc
    UploadSvc --> RawStore
    UploadSvc --> UploadDB
    UploadSvc --> ChunkQueue
    ChunkQueue --> UploadSvc

    %% Transcode flow
    UploadSvc --> TranscodeOrchestrator
    TranscodeOrchestrator --> JobQueue
    JobQueue --> TranscodeWorkers
    TranscodeWorkers --> RawStore
    TranscodeWorkers --> EncStore
    TranscodeWorkers --> ManifestGen
    ManifestGen --> EncStore
    TranscodeOrchestrator --> VideoSvc

    %% Metadata flow
    Auth --> VideoSvc
    VideoSvc --> MetaCache
    MetaCache --> MetaDB
    VideoSvc --> SearchSvc
    SearchSvc --> SearchIdx
    VideoSvc --> RecSvc
    RecSvc --> RecCache

    %% Playback flow
    Viewer --> CDN
    CDN --> ManifestSvc
    ManifestSvc --> MetaCache
    ManifestSvc --> DRMSvc
    Viewer --> CDN
    CDN --> EncStore
    Viewer --> ViewIngest
    ViewIngest --> ViewProcessor
    ViewProcessor --> ViewAggDB
    ViewProcessor --> DataLake
    ViewProcessor --> SearchSvc

    %% Moderation
    TranscodeWorkers --> ModerationQueue
    ModerationQueue --> ModerationUI
    ModerationUI --> VideoSvc

    %% Styling
    classDef client fill:#e3f2fd,stroke:#1976d2
    classDef edge fill:#fff3e0,stroke:#f57c00
    classDef gateway fill:#f3e5f5,stroke:#7b1fa2
    classDef upload fill:#e8f5e9,stroke:#388e3c
    classDef transcode fill:#fce4ec,stroke:#c2185b
    classDef metadata fill:#e0f2f1,stroke:#00796b
    classDef playback fill:#f1f8e9,stroke:#689f38
    classDef analytics fill:#fafafa,stroke:#616161

    class Creator,Viewer,Partner client
    class DNS,CDN,WAF edge
    class ALB,APIGW,Auth gateway
    class UploadSvc,RawStore,ChunkQueue,UploadDB upload
    class TranscodeOrchestrator,JobQueue,TranscodeWorkers,EncStore,ManifestGen transcode
    class VideoSvc,MetaCache,MetaDB,SearchSvc,SearchIdx,RecSvc,RecCache metadata
    class ManifestSvc,DRMSvc,ViewIngest playback
    class ViewProcessor,ViewAggDB,ModerationQueue,ModerationUI,AnalyticsSvc,DataLake analytics
```

### AWS-Specific Architecture Diagram

```mermaid
flowchart TB
    subgraph Client["Client Layer"]
        CreatorApp[Creator App\n(iOS/Android/Web)]
        ViewerApp[Viewer App\n(iOS/Android/Web/TV)]
        PartnerIngest[Partner Ingest\n(Aspera/S3 Batch)]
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

    subgraph Upload["Upload Path (Async)"]
        UploadLambda[Lambda: Upload API\n(Initiate/Complete/Status)]
        S3Raw[S3: Raw Uploads\n+ Multipart Upload\n+ Lifecycle: 7d expiry]
        SQSChunks[SQS: Chunk Receipts\n(FIFO per uploadId)]
        DynamoUploads[DynamoDB: Uploads Table\n+ TTL 24h]
        S3Event[S3 Event Notifications\n→ EventBridge]
    end

    subgraph Transcode["Transcoding Pipeline (MediaConvert + Step Functions)"]
        EventBridge[EventBridge\n(Rule: Upload Complete)]
        StepFn[Step Functions\n(Transcode Orchestrator)]
        MediaConvert[AWS Elemental MediaConvert\n(Per-Title Encoding\n+ DRM Packaging)]
        S3Encoded[S3: Encoded Assets\n+ Standard → IA → Glacier]
        MediaPackage[MediaPackage\n(HLS/DASH Packaging\n+ DRM Encryption)]
        LambdaManifest[Lambda: Manifest Finalize\n+ DynamoDB Update]
    end

    subgraph Metadata["Metadata & Serving"]
        VideoLambda[Lambda: Video Metadata API\n(CRUD, Search, Recs)]
        ElastiCache[ElastiCache Redis\nCluster Mode\n(Metadata + Manifests)]
        DynamoVideo[DynamoDB: Videos Table\n+ GSI: channel_id]
        OpenSearch[Amazon OpenSearch\n(Search Index\n+ Autocomplete)]
        RecLambda[Lambda: Recommendation API]
        RecCache[ElastiCache Redis\n(Sorted Sets: Rec Candidates)]
        Personalize[Amazon Personalize\n(Realtime Rankings)]
    end

    subgraph Playback["Playback & DRM"]
        ManifestLambda[Lambda@Edge: Manifest Rewrite\n+ Token Validation]
        SPEKE[SPEKE-compliant\nDRM Key Provider\n(Lambda + Secrets Manager)]
        CloudFrontKeyStore[CloudFront KeyValueStore\n(Geo/DRM Policies)]
    end

    subgraph Analytics["Analytics & Moderation"]
        Kinesis[Kinesis Data Streams\n(View Events\n100-1000 shards)]
        Flink[Kinesis Data Analytics\n(Flink: Windowed Agg\n+ Sessionization)]
        S3Analytics[S3: Data Lake\n(Parquet, Partitioned\nby date/video_id)]
        Athena[Athena / Redshift\n(Ad-hoc Analytics)]
        QuickSight[QuickSight\n(Dashboards)]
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
    CreatorApp --> Route53
    ViewerApp --> Route53
    PartnerIngest --> Route53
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
    S3Raw --> S3Event
    S3Event --> EventBridge

    %% Transcode
    EventBridge --> StepFn
    StepFn --> MediaConvert
    MediaConvert --> S3Raw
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
    StepFnMod --> A2I
    A2I --> VideoLambda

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

    class CreatorApp,ViewerApp,PartnerIngest client
    class Route53,CloudFront,WAF,Shield edge
    class ALB,APIGW,Cognito gateway
    class UploadLambda,S3Raw,SQSChunks,DynamoUploads,S3Event upload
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
| **CloudFront** | Global CDN, edge caching of segments/manifests, Lambda@Edge for auth/rewrite | CloudFront | Auto-scales; 400+ PoPs |
| **WAF/Shield** | DDoS protection, bot mitigation, rate limiting at edge | WAF + Shield Advanced | Managed |
| **API Gateway** | REST/HTTP APIs, JWT auth, throttling, request validation | API Gateway | 10K RPS default, quota increase |
| **Cognito** | User auth, token issuance, social/SAML federation | Cognito | Managed |
| **Upload Lambda** | Initiate multipart upload, generate pre-signed URLs, track chunks | Lambda | Concurrent executions (1K default, scalable) |
| **S3 Raw** | Store raw uploads, multipart upload, lifecycle to expire incomplete | S3 | Unlimited |
| **SQS Chunks** | Track chunk receipts for resume; FIFO per uploadId | SQS FIFO | 30K msg/s per queue, multiple queues |
| **DynamoDB Uploads** | Upload metadata, TTL for cleanup | DynamoDB On-Demand | Auto-scales |
| **EventBridge** | Event bus: upload complete → transcode; moderation events | EventBridge | Managed, 400K events/s |
| **Step Functions** | Orchestrate transcoding DAG: MediaConvert → MediaPackage → Manifest → Index | Step Functions | Express workflows for high throughput |
| **MediaConvert** | Broadcast-grade transcoding, per-title encoding, DRM packaging (CENC) | MediaConvert | On-demand queues, auto-scale |
| **MediaPackage** | Just-in-time packaging (HLS/DASH), DRM encryption (SPEKE), time-shift | MediaPackage | Managed, scales with origin |
| **S3 Encoded** | Store encoded renditions, manifests, thumbnails, sprites; tiered lifecycle | S3 + Lifecycle | Unlimited |
| **Lambda Manifest** | Finalize manifests, update DynamoDB, trigger OpenSearch indexing | Lambda | Concurrent executions |
| **Video Lambda** | Metadata CRUD, search proxy, recommendation proxy | Lambda | Concurrent executions |
| **ElastiCache Redis** | Cache metadata, manifests, view counts; cluster mode for sharding | ElastiCache Redis | Add shards; read replicas |
| **DynamoDB Videos** | Primary video metadata store; GSI for channel listings | DynamoDB On-Demand | Auto-scales |
| **OpenSearch** | Full-text search, autocomplete, trending; near-real-time via CDC | OpenSearch | Add data nodes; warm/cold tiers |
| **Personalize** | Real-time recommendation ranking; batch retraining daily | Personalize | Managed |
| **Lambda@Edge Manifest** | Rewrite manifest URLs to signed CloudFront URLs; validate tokens | Lambda@Edge | Runs at edge, 128MB/50ms |
| **SPEKE Provider** | DRM key delivery (Widevine/FairPlay/PlayReady) via SPEKE API | Lambda + Secrets Manager | Concurrent executions |
| **CloudFront KeyValueStore** | Geo-restriction policies, DRM policies at edge (sub-ms) | CloudFront KeyValueStore | Managed |
| **Kinesis** | Ingest view events (video_id, user_id, timestamp, quality, duration) | Kinesis Data Streams | Add shards (1 MB/s each) |
| **Flink (KDA)** | Windowed aggregation (30s tumbling), sessionization, exactly-once sinks | Kinesis Data Analytics | Parallelism = shards |
| **S3 Data Lake** | Raw events (Parquet), partitioned by date/video_id for Athena | S3 | Unlimited |
| **Rekognition + A2I** | Automated moderation (labels, text, celebrities) + human review | Rekognition + A2I | Managed |
| **CloudWatch/X-Ray** | Metrics, logs, alarms, distributed tracing | CloudWatch + X-Ray | Managed |

### Communication Patterns

| Interaction | Pattern | Protocol | Reason |
|-------------|---------|----------|--------|
| Client → API Gateway | Synchronous | HTTPS/REST | Low latency, request-response |
| Client → S3 (upload) | Direct (pre-signed) | HTTPS/PUT | Bypass API for large payloads |
| Client → CloudFront (playback) | Direct | HTTPS/Byte-range | CDN offloads origin |
| Upload → Transcode | Event-driven | EventBridge → Step Functions | Decouple, durable, retryable |
| Transcode steps | Orchestrated workflow | Step Functions | DAG, error handling, exactly-once |
| MediaConvert → S3 | Async callback | S3 Event → EventBridge | Native integration |
| View events → Analytics | Stream processing | Kinesis → Flink | High throughput, ordering per video |
| Metadata reads | Cache-aside | Lambda → ElastiCache → DynamoDB | Sub-ms latency |
| Search indexing | CDC (async) | DynamoDB Streams → Lambda → OpenSearch | Near-real-time |
| Moderation | Async workflow | SQS → Step Functions → A2I | Human-in-the-loop |

### Request/Data Flows

#### Flow 1: Video Upload (Creator)
```
1. Creator App → POST /uploads → API Gateway → Upload Lambda
2. Upload Lambda: creates uploadId, videoId, initiates S3 multipart upload
3. Upload Lambda: returns pre-signed URLs for N chunks (8 MB each)
4. Creator App → PUT each chunk directly to S3 (parallel, resumable)
5. S3 Event Notification (on part upload) → EventBridge → SQS Chunks (tracking)
6. Creator App → POST /uploads/{id}/complete → Upload Lambda
7. Upload Lambda: completes multipart upload, writes Upload record to DynamoDB
8. Upload Lambda: emits "UploadComplete" event to EventBridge
9. EventBridge → Step Functions (Transcode Orchestrator) starts
```

#### Flow 2: Transcoding Pipeline
```
1. Step Functions: "Transcode Orchestrator" starts
2. Step Functions: invokes MediaConvert job (per-title encoding profile)
3. MediaConvert: reads raw from S3, outputs renditions + HLS/DASH to S3 Encoded
4. MediaConvert: emits "JobComplete" event → EventBridge
5. Step Functions: invokes MediaPackage for just-in-time packaging + DRM (SPEKE)
6. MediaPackage: outputs final manifests to S3 Encoded
7. Step Functions: invokes Lambda Manifest Finalize
8. Lambda: reads MediaPackage outputs, constructs master manifests, writes to S3
9. Lambda: updates DynamoDB Videos (status=ready, manifest keys, renditions)
9. Lambda: triggers OpenSearch indexing via DynamoDB Streams
10. Step Functions: emits "VideoReady" event (for notifications, webhooks)
```

#### Flow 3: Video Playback (Viewer)
```
1. Viewer App → GET /videos/{videoId} → API Gateway → Video Lambda
2. Video Lambda: checks ElastiCache → miss → DynamoDB → populates cache
3. Video Lambda: returns metadata + HLS/DASH manifest URLs (CloudFront domain)
4. Viewer App → GET manifest.m3u8 → CloudFront (edge)
5. CloudFront: Lambda@Edge validates geo/DRM token, rewrites segment URLs to signed URLs
6. Viewer App → GET segment.ts → CloudFront (edge)
7. CloudFront: cache hit → serve from edge; miss → fetch from S3 Encoded (origin)
8. Viewer App: measures throughput, selects next quality from manifest
9. Viewer App (after 3s playback) → POST /videos/{videoId}/view → Kinesis
```

#### Flow 4: View Count Aggregation
```
1. Kinesis: receives view events (partitioned by video_id)
2. Flink (KDA): 30-second tumbling window, counts unique (user_id, video_id) pairs
3. Flink: sinks to DynamoDB ViewCounts (atomic ADD) + S3 Data Lake (Parquet)
4. Video Lambda: reads ViewCounts from ElastiCache (populated by Flink TTL write-through)
```

---

## 7. Deep Dives & Critical Workflows

### 7.1 Core Workflow: Chunked Upload → Transcode → Ready

**Step-by-step with failure handling:**

| Step | Action | Failure Mode | Recovery |
|------|--------|--------------|----------|
| 1 | Client requests upload initiation | Lambda timeout | Retry with idempotency key |
| 2 | Lambda creates S3 multipart upload | S3 throttling | Exponential backoff, retry |
| 3 | Client uploads chunks (parallel) | Network failure mid-chunk | Client retries failed chunks only (idempotent PUT) |
| 4 | S3 receives chunk | S3 5xx | Client retries with backoff |
| 5 | Client signals completion | Lambda timeout | Idempotent complete; S3 CompleteMultipartUpload is idempotent |
| 6 | Lambda emits EventBridge event | EventBridge throttle | Lambda retries (DLQ after 3 attempts) |
| 7 | Step Functions starts orchestrator | Step Functions throttle | EventBridge retry policy |
| 8 | MediaConvert job queued | Queue backlog | MediaConvert auto-scales; priority queue for partners |
| 9 | MediaConvert runs transcoding | Worker crash (spot interruption) | MediaConvert retries automatically; checkpointing per segment |
| 10 | MediaConvert writes outputs | S3 partial write | MediaConvert uses multipart; incomplete parts cleaned by lifecycle |
| 11 | MediaPackage packages + DRM | SPEKE key provider failure | Circuit breaker; fallback to clear (if allowed) |
| 12 | Lambda finalizes manifests | Lambda timeout | Step Functions retries (max 3) |
| 13 | DynamoDB update | Conditional check fails (concurrent) | Optimistic locking with version attribute; retry |
| 14 | OpenSearch index | OpenSearch bulk reject | Lambda retries with backoff; DLQ for manual replay |

**Per-Title Encoding Rationale:**
- Fixed ladder (240p–4K) wastes bits on simple content (animation, talking head)
- Per-title: analyze source complexity → compute convex hull of quality-bitrate → select optimal renditions
- MediaConvert supports this natively; reduces storage 20–40%, CDN egress 15–30%
- Fallback to fixed ladder for live/urgent content

**Manifest Generation:**
- HLS: Master playlist (`.m3u8`) lists variant playlists; each variant lists segments (`.ts` or `.m4s`)
- DASH: MPD (XML) with Representation (rendition) + SegmentTemplate (URL pattern)
- Segments: 6-second duration (HLS), aligned to keyframes (IDR frames)
- Thumbnails: 1 per 10s; Sprite sheet (VTT) for scrubbing preview
- DRM: CENC Common Encryption; `EXT-X-KEY` (HLS) / `ContentProtection` (DASH) with SPEKE key URLs

### 7.2 Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent chunk uploads** | S3 multipart upload: each part independent; client can retry any part |
| **Concurrent metadata updates** | DynamoDB optimistic locking: `version` attribute; `ConditionExpression: version = :old` |
| **Concurrent transcode jobs for same video** | Step Functions: `ExecutionId` = `videoId`; `StartExecution` fails if running (idempotent) |
| **Concurrent view events** | Kinesis partition key = `video_id`; Flink keyed state per video; exactly-once sink |
| **Concurrent recommendation updates** | Personalize: real-time ranker handles concurrent requests; batch retraining daily |

### 7.3 Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| Upload initiation/completion | **Strong** (DynamoDB conditional write) | Creator must know videoId immediately |
| Transcode job status | **Eventual** (Step Functions → DynamoDB) | Minutes of delay acceptable |
| Video metadata read | **Eventual** (ElastiCache → DynamoDB) | Cache TTL 5 min; stale metadata harmless |
| View count display | **Eventual** (Flink 30s window → DynamoDB) | Lag < 30s imperceptible |
| Search index | **Eventual** (DynamoDB Streams → OpenSearch, ~1-5s) | New videos searchable within seconds |
| DRM license issuance | **Strong** (SPEKE + CloudFront KeyValueStore) | Must enforce geo/entitlement at edge |
| Watch progress | **Strong** (DynamoDB conditional update) | Resume must be accurate |

### 7.4 Caching Strategy

| Cache Layer | What | TTL | Invalidation | Consistency Impact |
|-------------|------|-----|--------------|-------------------|
| **CloudFront (Edge)** | Video segments (`.ts`, `.m4s`), manifests | 1 year (immutable) | None (content-addressable) | None |
| **CloudFront (Edge)** | Thumbnails, sprites | 1 year | None | None |
| **Lambda@Edge** | Manifest rewrite results | 5 min | Token rotation | Low (token validation at origin) |
| **ElastiCache (Redis)** | Video metadata (title, manifest URLs, renditions) | 5 min | DynamoDB Streams → Lambda → `DEL` | Stale metadata for ≤5 min |
| **ElastiCache (Redis)** | Aggregated view/like counts | 30 sec | Flink writes directly to cache + DynamoDB | Near-real-time |
| **ElastiCache (Redis)** | Recommendation candidate sets | 1 hour | Personalize batch retrain | Stale recs for ≤1 hour |
| **CloudFront KeyValueStore** | Geo/DRM policies | Real-time | API update → immediate propagation | Strong at edge |

**Cache-Aside Pattern (Metadata):**
```
GET /videos/{id}
  1. Check ElastiCache (key: `video:{id}`)
  2. Hit → return
  3. Miss → DynamoDB GetItem
  4. Populate ElastiCache (TTL 5 min)
  5. Return
```

**Write-Through (View Counts):**
```
Flink sink (every 30s):
  1. DynamoDB UpdateItem (ADD view_count)
  2. ElastiCache SET `views:{video_id}` (TTL 60s)
```

### 7.5 Asynchronous Processing

| Queue/Stream | Producer | Consumer | Ordering | Retry/DLQ |
|--------------|----------|----------|----------|-----------|
| **SQS Chunks (FIFO)** | S3 Event (via EventBridge) | Upload Lambda (tracking) | Per `uploadId` (MessageGroupId) | 3 retries → DLQ |
| **EventBridge (UploadComplete)** | Upload Lambda | Step Functions | N/A (single event) | Retry policy (3, exponential) |
| **Step Functions (Transcode)** | EventBridge | MediaConvert → MediaPackage → Lambda | Orchestrated DAG | Step Functions retry/catch |
| **Kinesis (ViewEvents)** | Viewer App (via API Gateway) | Flink (KDA) | Per `video_id` (partition key) | Flink checkpointing (exactly-once) |
| **SQS (Moderation)** | MediaConvert/Rekognition | Step Functions → A2I | Per `video_id` | Step Functions retry; A2I human loop |
| **DynamoDB Streams (Search Index)** | DynamoDB (Videos table) | Lambda → OpenSearch | Per shard (video_id) | Lambda retry (3) → DLQ |

**Backpressure Handling:**
- Kinesis: `PutRecord` throttling → client exponential backoff (max 5s)
- MediaConvert: Queue depth metric → CloudWatch Alarm → Scale queue priority
- Step Functions: `Throttling` error → `Retry` with `IntervalSeconds: 30, MaxAttempts: 5`
- Flink: Checkpoint alignment timeout → increase `execution.checkpointing.interval`

### 7.6 Failure Scenarios & Recovery

| Failure Point | Detection | Recovery | RTO | RPO |
|---------------|-----------|----------|-----|-----|
| **S3 Raw bucket unavailable** | CloudWatch alarm (5xx) | Multi-AZ S3 (automatic); failover to replica bucket (Cross-Region Replication) | < 1 min | 0 (CRR) |
| **MediaConvert job fails** | Step Functions `Catch` | Retry (3x); fallback to fixed ladder; alert on persistent failure | 5–30 min | 0 (reprocess raw) |
| **DynamoDB regional outage** | CloudWatch alarm | Global Tables (active-active); redirect traffic via Route 53 health checks | < 30 sec | < 1 sec (async replication) |
| **ElastiCache node failure** | Auto-failover (cluster mode) | Replica promotion; client retry with new endpoint | < 5 sec | 0 (replica sync) |
| **OpenSearch cluster red** | Cluster health alarm | Restore from snapshot; add data nodes; reindex from DynamoDB | 15–60 min | 5 min (CDC lag) |
| **Kinesis shard saturation** | `WriteProvisionedThroughputExceeded` | Split shards (automated via Lambda); increase retention | < 5 min | 0 (producer buffers) |
| **Flink job failure** | KDA job status | Restore from latest checkpoint (S3); resume from Kafka/Kinesis offset | < 2 min | < 30 sec (checkpoint interval) |
| **CloudFront origin failure** | Origin latency/5xx alarm | Origin failover (S3 + MediaPackage); Shield Advanced | < 1 min | 0 |
| **DRM key provider (SPEKE) down** | Lambda@Edge error rate | Circuit breaker → serve clear (if policy allows) or deny | < 10 sec | 0 |
| **Moderation false negative** | User report / audit | Re-scan via Rekognition; human review; takedown API | < 1 hour | N/A |

### 7.7 Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **Transcode GPU capacity** | Queue depth > 10K, job latency > 30 min | Spot fleet + On-Demand backup; per-title encoding reduces renditions; priority queue for partners |
| **S3 Origin egress (cache misses)** | Origin bandwidth > 5 Gbps | Increase CloudFront TTL; pre-warm popular content; tiered caching (Regional Edge Caches) |
| **DynamoDB hot partition (viral video)** | Throttling on `video_id` PK | Add `video_id#shard` suffix for write sharding; read from ElastiCache |
| **Kinesis shard limit** | `ProvisionedThroughputExceeded` | Auto-split shards (Lambda on `IncomingBytes` metric); increase retention |
| **OpenSearch indexing lag** | Search not returning new videos | Increase indexing bulk size; warm nodes for recent data; async bulk API |
| **Recommendation latency** | p99 > 100 ms | Cache candidate sets in Redis; Personalize real-time ranker < 20 ms |
| **View count contention** | DynamoDB `ConditionalCheckFailed` on viral video | Flink aggregates per video → single batched `ADD` per 30s window |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **API Gateway** | Managed (10K RPS default, quota increase) | CPU/latency metrics |
| **Lambda (Upload, Video, Manifest)** | Concurrent executions (1K default, request increase) | `ConcurrentExecutions` metric |
| **MediaConvert** | On-demand queues; reserved queues for guaranteed capacity | Queue depth, job wait time |
| **Step Functions** | Express workflows (100K+ executions/s) | Execution throttling |
| **DynamoDB** | On-demand capacity (auto-scales to 2x peak) | `ConsumedCapacity` |
| **ElastiCache Redis** | Add shards (cluster mode); read replicas | `CPUUtilization`, `CacheHitRate` |
| **OpenSearch** | Add data nodes; warm/cold tiers for time-series | `ClusterIndexWritesBlocked`, `JVMMemoryPressure` |
| **Kinesis** | Split/merge shards (automated via Lambda) | `IncomingBytes`, `WriteProvisionedThroughputExceeded` |
| **Flink (KDA)** | Parallelism = Kinesis shards; add KPU | `checkpointDuration`, `backpressure` |
| **CloudFront** | Automatic (400+ PoPs, Regional Edge Caches) | N/A |

### Load Balancing
- **ALB**: Distributes API traffic across AZs; targets Lambda (via Lambda integration) or ECS/Fargate
- **CloudFront**: Global load balancing via Anycast DNS; routes to nearest healthy edge
- **Route 53**: Latency-based routing to nearest API Gateway regional endpoint; geo-routing for geo-blocking
- **MediaConvert**: Internal load balancing across transcoding fleet

### Fault Tolerance
- **Multi-AZ**: All managed services (DynamoDB, S3, ElastiCache, OpenSearch, Kinesis) run multi-AZ by default
- **Cross-Region**: DynamoDB Global Tables (active-active), S3 CRR, OpenSearch cross-cluster replication
- **Graceful Degradation**:
  - ElastiCache down → fallback to DynamoDB (higher latency, still functional)
  - OpenSearch down → fallback to DynamoDB scan (slow) or cached popular results
  - Personalize down → fallback to popularity-based recs (cached in Redis)
  - DRM provider down → circuit breaker → serve clear (if license allows) or 403
- **Retry Policies**: Exponential backoff (base 100ms, max 5s) + jitter for all external calls

### Availability & Disaster Recovery

| Tier | RTO | RPO | Strategy |
|------|-----|-----|----------|
| **Playback (CDN + S3)** | < 1 min | 0 | Multi-origin (S3 + MediaPackage); CloudFront origin failover |
| **Metadata (DynamoDB)** | < 30 sec | < 1 sec | Global Tables (active-active); Route 53 health checks |
| **Transcoding (Step Functions + MediaConvert)** | < 15 min | 0 | Replay from raw S3; idempotent jobs |
| **Analytics (Kinesis + Flink)** | < 5 min | < 30 sec | Flink checkpoints to S3; Kinesis retention 7 days |
| **Search (OpenSearch)** | < 60 min | 5 min | Restore snapshot + replay CDC from DynamoDB Streams |
| **Full Region Loss** | < 15 min | < 1 sec | Route 53 failover to secondary region; Global Tables serve reads/writes |

**Backup Strategy:**
- DynamoDB: Point-in-time recovery (PITR) + on-demand backups daily
- S3: Versioning + Cross-Region Replication + Lifecycle to Glacier
- OpenSearch: Automated daily snapshots (retention 14 days)
- Step Functions: Execution history retained 90 days

### Performance Optimization

| Optimization | Implementation | Impact |
|--------------|----------------|--------|
| **Pre-signed URLs** | Direct client→S3 upload; bypass API Gateway | 10x upload throughput, reduced API cost |
| **Byte-range requests** | CloudFront + S3 support Range headers | Efficient seeking, partial downloads |
| **Segment duration (6s)** | Balance startup latency vs manifest size | < 2s startup; manifest < 50 KB |
| **Per-title encoding** | MediaConvert auto ladder | 20–40% storage/egress reduction |
| **Just-in-time packaging** | MediaPackage (HLS/DASH on demand) | Single source (CMAF); reduces storage 50% |
| **CMAF (Common Media Application Format)** | Single `.m4s` segment for HLS + DASH | Eliminates duplicate segment storage |
| **Lambda@Edge manifest rewrite** | Sign URLs at edge; no origin round-trip | Sub-ms auth, reduced origin load |
| **ElastiCache read replicas** | Scale reads for metadata API | 10x read throughput |
| **Flink windowed aggregation** | 30s tumbling windows, exactly-once | Accurate counts, low write amplification |
| **S3 Intelligent-Tiering** | Auto-move cold objects to IA/Glacier | 30–50% storage cost reduction |

---

## 9. Security & Data Protection

### Authentication
- **Viewer/Creator**: Cognito User Pools (OAuth 2.0/OIDC); JWT access tokens (15 min) + refresh tokens
- **Partner Ingest**: IAM roles + S3 batch operations; or Cognito with client credentials flow
- **Service-to-Service**: IAM roles for Lambda/Step Functions; SigV4 for API Gateway
- **Edge Auth**: Lambda@Edge validates JWT for manifest/segment requests (optional for public content)

### Authorization
| Resource | Policy |
|----------|--------|
| **Video metadata (read)** | Public: allow all; Unlisted: allow with link; Private: owner + collaborators |
| **Video upload** | `video:upload` scope; rate limit 50/min per user |
| **Video delete** | Owner only; soft delete → Glacier (recoverable 30 days) |
| **DRM license** | SPEKE provider checks: subscription tier, rental window, geo-policy |
| **Geo-blocking** | CloudFront KeyValueStore: `country_code → allowed/blocked` evaluated at edge |
| **Moderation actions** | `admin:moderate` scope; audit logged |

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.2+ everywhere (CloudFront, ALB, API Gateway, S3, DynamoDB, Kinesis, OpenSearch) |
| **At Rest (S3)** | SSE-S3 (default) + SSE-KMS for DRM content (customer-managed keys) |
| **At Rest (DynamoDB)** | AWS-owned key (default) + KMS for PII tables |
| **At Rest (ElastiCache)** | In-transit TLS + at-rest encryption (Redis 6+) |
| **At Rest (OpenSearch)** | KMS encryption + node-to-node TLS |
| **DRM Content** | CENC (Common Encryption) + Widevine/FairPlay/PlayReady keys via SPEKE |

### PII / Sensitive Data
- **User PII**: Email, name, watch history → encrypted at rest; access via IAM least privilege
- **Watch History**: Stored in Kinesis/S3 (analytics) + DynamoDB (progress); TTL 1 year for progress
- **Data Minimization**: Analytics uses hashed `user_id` (SHA-256 with salt); no raw PII in Data Lake
- **Right to Delete**: GDPR/CCPA API → purge from DynamoDB, S3, Kinesis (via partition deletion), OpenSearch

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **Bot views (view count inflation)** | Client-side token (signed by Lambda@Edge); require 3s playback; reCAPTCHA on suspicious IPs |
| **Credential stuffing** | Cognito advanced security (compromised credentials, adaptive auth) |
| **Upload abuse (copyright, malware)** | Rekognition scan (labels, text, celebrities); Content ID matching (partner); ClamAV on raw |
| **DDoS** | Shield Advanced + WAF rate rules (10K req/5min per IP); CloudFront absorption |
| **Hotlinking** | Signed URLs (CloudFront); Referer header validation; token expiration |
| **Scraping** | WAF bot control; rate limiting on search/autocomplete; honeypot endpoints |

### Audit Logging
- **CloudTrail**: All management API calls (IAM, S3, DynamoDB, Lambda, MediaConvert)
- **Data Events**: S3 object-level API (upload, download, delete) for raw/encoded buckets
- **Application Logs**: Structured JSON (request_id, user_id, action, resource, outcome) → CloudWatch Logs
- **Moderation Audit**: Every decision (approve/reject/escalate) with moderator_id, timestamp, reason
- **Retention**: 7 years (compliance); immutable S3 Object Lock for audit logs

---

## 10. Observability & Operations

### Metrics (Business + Infrastructure)

| Category | Key Metrics | Target / Alert |
|----------|-------------|----------------|
| **Playback QoE** | Startup latency (p50, p95, p99), Rebuffer ratio, Rebuffer frequency, Bitrate distribution | p50 < 2s, p99 < 5s; Rebuffer < 0.5% |
| **Upload Success** | Upload initiation rate, Completion rate, Time-to-ready (p50, p95) | Completion > 99%; p95 ready < 30 min |
| **Transcoding** | Queue depth, Job duration (per rendition), Error rate, Spot interruption rate | Queue < 10K; Error < 1% |
| **CDN** | Cache hit ratio (segments, manifests), Origin latency, Origin error rate, Egress (Tbps) | Hit ratio > 98% (segments), > 95% (manifests) |
| **Metadata API** | Latency (p50, p99), Error rate, Cache hit rate | p99 < 50ms; Cache hit > 95% |
| **Search** | Query latency (p99), Index freshness (lag), Error rate | p99 < 100ms; Lag < 10s |
| **Recommendations** | CTR, Latency, Candidate set freshness | Latency < 50ms; Freshness < 1hr |
| **View Counting** | Event ingest rate, Aggregation lag, Count accuracy (vs ground truth) | Lag < 30s; Accuracy > 99.9% |
| **Infrastructure** | Lambda errors/throttles, DynamoDB throttles, Kinesis iterator age, OpenSearch CPU/JVM | All < 1% error; Iterator age < 30s |

### Logging
- **Format**: Structured JSON (ECS/EC2) or native Lambda logs
- **Fields**: `timestamp`, `request_id`, `trace_id`, `span_id`, `service`, `level`, `message`, `user_id`, `video_id`, `duration_ms`, `status_code`, `error_code`
- **Correlation**: X-Ray trace ID propagated via `X-Amzn-Trace-Id` header; Lambda@Edge injects trace ID
- **Sampling**: 100% errors; 10% success (adjustable via X-Ray sampling rules)
- **Retention**: CloudWatch Logs (30 days hot, 1 year S3 archive)

### Distributed Tracing
- **X-Ray**: Enabled on API Gateway, Lambda, Step Functions, DynamoDB, S3
- **Trace Context**: Propagated via `X-Amzn-Trace-Id` through all services
- **Key Spans**: Upload initiation → S3 multipart → Transcode steps → Manifest → Index → Ready
- **Playback Trace**: Manifest request → Lambda@Edge → CloudFront → S3 → Client
- **Analytics Trace**: View event → Kinesis → Flink → DynamoDB/S3

### Alerting (Critical Alerts)

| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| **PlaybackStartupLatencyP99** | p99 > 5s for 5 min | P1 (Critical) | Check CloudFront origin health, S3 latency, Lambda@Edge errors |
| **RebufferRatio** | > 1% for 10 min | P1 | Check CDN cache hit ratio, origin bandwidth, segment availability |
| **TranscodeQueueDepth** | > 50K for 15 min | P2 | Scale MediaConvert reserved queue; check spot interruptions |
| **MetadataAPILatencyP99** | > 200ms for 5 min | P2 | Check ElastiCache hit rate, DynamoDB throttles, Lambda cold starts |
| **ViewCountLag** | Flink checkpoint lag > 2 min | P2 | Check Kinesis iterator age, Flink backpressure, parallelism |
| **SearchIndexLag** | CDC lag > 60s | P3 | Check DynamoDB Streams consumer lag, OpenSearch bulk rejections |
| **DRMLicenseErrors** | > 5% for 5 min | P1 | Check SPEKE provider health, CloudFront KeyValueStore sync |
| **ModerationQueueBacklog** | > 1000 pending for 30 min | P2 | Scale A2I workforce; check Rekognition error rate |

### Operational Recovery

| Incident | Diagnosis Steps | Recovery Actions |
|----------|-----------------|------------------|
| **Viral video (sudden 100x traffic)** | 1. CloudFront metrics: cache hit ratio drop<br>2. Origin S3: 5xx/latency spike<br>3. DynamoDB: hot partition throttles | 1. Pre-warm CDN (cache manifest + top renditions)<br>2. Add read replicas for DynamoDB<br>3. Increase MediaConvert priority for this video |
| **Transcode pipeline stall** | 1. Step Functions: executions stuck in `Running`<br>2. MediaConvert: job status `ERROR`<br>3. SQS: message age > 1 hour | 1. Step Functions: `RedriveExecution` from failed state<br>2. MediaConvert: retry with On-Demand queue<br>3. Alert on-call if > 100 stuck |
| **DynamoDB hot partition** | 1. `ConsumedWriteCapacityUnits` > 80% on single partition<br>2. `ThrottledRequests` > 0 | 1. Enable `AdaptiveCapacity` (auto)<br>2. Add `video_id#shard` for write sharding<br>3. Increase ElastiCache TTL to absorb reads |
| **OpenSearch cluster red** | 1. Cluster health API<br>2. Shard allocation explanation<br>3. Disk usage > 85% | 1. Add data nodes<br>2. Move shards to warm tier<br>3. Restore from snapshot if corruption |
| **DRM license failures** | 1. CloudFront KeyValueStore: policy sync status<br>2. SPEKE Lambda: error rate, latency<br>3. Secrets Manager: key rotation status | 1. Force KeyValueStore sync<br>2. Rollback SPEKE Lambda version<br>3. Rotate keys via Secrets Manager |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered | Why Rejected |
|----------|-----------|------------------------|--------------|
| **Chunked upload via pre-signed S3 URLs** | Offloads API Gateway; resumable; scales to 256 GB; client controls parallelism | Single PUT to API Gateway → S3; TUS protocol | API Gateway 10 MB limit; TUS requires custom server |
| **MediaConvert + Step Functions for transcoding** | Managed broadcast-grade; per-title encoding; DRM packaging; DAG orchestration | Self-managed FFmpeg on EC2/ECS; Kubernetes + Argo | Operational burden; spot interruption handling; DRM complexity |
| **CMAF + Just-in-Time Packaging (MediaPackage)** | Single segment store (`.m4s`) serves HLS + DASH; 50% storage reduction | Separate HLS (`.ts`) + DASH (`.m4s`) segments | Double storage; manifest drift risk |
| **HLS + DASH (not proprietary)** | Universal device support; HTML5 MSE/EME; industry standard | Microsoft Smooth Streaming; Adobe HDS | Deprecated; limited device support |
| **6-second segments, keyframe-aligned** | Balance startup latency (2 segments = 12s buffer) vs manifest size | 2s segments (lower latency, huge manifests); 10s segments (larger buffer) | 2s: manifest > 200 KB for 1hr video; 10s: slow quality switch |
| **DynamoDB for metadata (not PostgreSQL)** | Single-digit ms at any scale; no connection pooling; on-demand capacity; TTL | Aurora PostgreSQL (read replicas) | Connection limits; scaling lag; no native TTL |
| **OpenSearch for search (not DynamoDB scan)** | Full-text, fuzzy, autocomplete, relevance scoring | DynamoDB + client-side filter; Algolia | DynamoDB: no full-text; Algolia: cost at scale |
| **Kinesis + Flink for view counting** | Exactly-once; windowed aggregation; ordering per video; replayable | Kafka + Flink (self-managed); Redis counters + async flush | Kafka: operational burden; Redis: no durability, no replay |
| **CloudFront KeyValueStore for geo/DRM** | Sub-ms at edge; no Lambda@Edge cold start; 5 MB limit sufficient | Lambda@Edge lookup (DynamoDB); CloudFront Functions (no external call) | Lambda@Edge: 50ms limit, cold starts; Functions: no network |
| **Per-title encoding (not fixed ladder)** | 20–40% storage/egress savings; better quality at same bitrate | Fixed ladder (240p–4K) | Wastes bits on simple content; higher CDN cost |
| **Eventual consistency for view counts** | 30s lag imperceptible; enables high-throughput aggregation | Strong consistency (DynamoDB atomic counter per view) | 11.6K writes/sec → hot partition, throttling, cost |

### Bottlenecks & Limitations

| Bottleneck | Current Limit | Mitigation Path |
|------------|---------------|-----------------|
| **MediaConvert queue depth** | ~100K jobs (soft limit) | Reserved queues; priority tiers; partner SLA queues |
| **DynamoDB item size (400 KB)** | Manifest + renditions in single item | Store manifest keys only; large metadata in S3 + reference |
| **OpenSearch shard count** | 1000 shards/cluster (soft) | Multi-cluster; warm/cold tiers; index per time period |
| **Lambda@Edge memory (128 MB)** | Manifest rewrite + crypto | Offload heavy crypto to SPEKE; keep Lambda@Edge minimal |
| **CloudFront KeyValueStore (5 MB)** | Geo/DRM policies per distribution | Compress policies; separate distributions for premium tiers |
| **Kinesis shard scaling** | Manual split/merge (or Lambda automation) | Kinesis On-Demand (preview); auto-scaling via KDA |
| **Spot interruption (transcode)** | ~5% interruption rate | Checkpointing per segment; fallback to On-Demand; Step Functions retry |

### Future Improvements

| Improvement | Effort | Impact |
|-------------|--------|--------|
| **AV1 / VVC codec support** | Medium (MediaConvert update) | 30% better compression → lower CDN cost |
| **Low-latency HLS (LL-HLS)** | Medium (MediaPackage + player) | Sub-5s live latency; faster VOD startup |
| **AI-generated chapters/thumbnails** | High (Rekognition + Bedrock) | Better discovery; higher engagement |
| **Peer-assisted delivery (WebRTC)** | High (client + signaling) | 50%+ CDN cost reduction for viral content |
| **Edge transcoding (CloudFront Functions)** | Experimental | Just-in-time rendition for rare resolutions |
| **Multi-region active-active playback** | High (Global Tables + CRR + Route 53) | < 1 min RPO/RTO for region loss |
| **Federated search (OpenSearch + vector)** | Medium (k-NN plugin) | Semantic search ("funny cat videos") |
| **Real-time analytics (Flink SQL)** | Low | Live dashboards for creators |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Separate upload and playback paths** — Upload is async, offline, heavy (transcoding); playback is fast, read-only, CDN-served. Mixing them causes scaling conflicts.
2. **Pre-signed URLs for direct-to-S3 upload** — Removes API Gateway from data path; enables resumable multipart upload; scales to 256 GB.
3. **MediaConvert + Step Functions + MediaPackage** — Managed broadcast-grade transcoding with per-title encoding, CMAF single-source packaging, and DRM via SPEKE. Avoids self-managed FFmpeg fleet.
4. **CMAF + Just-in-Time Packaging** — One segment format (`.m4s`) serves both HLS and DASH; MediaPackage generates manifests on demand. Cuts storage 50% vs dual-format.
5. **Eventual consistency for high-write paths (views, search)** — Flink windowed aggregation (30s) for view counts; DynamoDB Streams → OpenSearch for search. Accepts seconds of lag for massive throughput.

### Biggest Technical Challenges
1. **Transcoding burst handling** — 40K segment-tasks/sec at peak; solved by MediaConvert auto-scaling + per-title encoding (reduces renditions) + priority queues.
2. **Viral video hot partitions** — Single video attracting millions of concurrent views; solved by CloudFront caching (98%+ hit), ElastiCache for metadata, write-sharded DynamoDB for counts.
3. **Exactly-once view counting at scale** — Kinesis + Flink with checkpointing; partition by `video_id` for ordering; 30s tumbling windows → batched DynamoDB `ADD`.
4. **DRM + geo-blocking at edge** — CloudFront KeyValueStore for sub-ms policy evaluation; Lambda@Edge for manifest signing; SPEKE for key delivery.
5. **Cost optimization at exabyte scale** — S3 Intelligent-Tiering + Glacier for cold content; per-title encoding; CMAF; CloudFront cache hit ratio > 98%.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Throughput (views)** | Eventual (30s lag) | Real-time exact counts |
| **Storage vs Compute (transcoding)** | Per-title encoding (more CPU) | Fixed ladder (simpler, more storage) |
| **Latency vs Cache Efficiency (segments)** | 6s segments | 2s segments (faster switch, larger manifests) |
| **Managed vs Control (transcoding)** | MediaConvert (less control) | Self-managed FFmpeg (full control, high ops) |
| **Search Freshness vs Cost** | Near-real-time (1-5s lag) | Synchronous indexing (higher write latency) |

### Potential Follow-up Questions
1. **How would you handle live streaming differently?** → RTMP/SRT ingest → MediaLive → HLS/DASH → same CDN; lower latency (LL-HLS); no per-title encoding; real-time clipping.
2. **How to reduce startup latency further?** → Pre-warm top renditions at edge; 2s init segments; LL-HLS; player preload.
3. **How to implement "Watch Party" (synchronized playback)?** → WebSocket signaling + shared playback offset; leader controls seek/play/pause; broadcast to participants.
4. **How to handle copyright Content ID at scale?** → Fingerprinting (audio/video) on upload → match against reference DB → claim/block/monetize; async pipeline.
5. **How to migrate from HLS/DASH to CMAF-only?** → MediaPackage already outputs CMAF; deprecate `.ts` segments; update player support matrix.
6. **What if MediaConvert is unavailable in a region?** → Cross-region MediaConvert job; S3 CRR for raw; Step Functions handles region failover.
7. **How to implement age-gated content?** → Cognito user attributes (birthdate) → Lambda@Edge checks age vs content rating → allow/deny at edge.
8. **How to optimize for emerging markets (low bandwidth)?** → Lower renditions (144p, 240p HEVC); audio-only mode; progressive download fallback.

---

*Document generated following Generic_format.md template. All estimates derived from grokking-system-design YouTube/Netflix references and first-principles calculations. AWS services mapped via system-design-explainer NOTES.md and grokking-system-design AWS cheat sheet.*