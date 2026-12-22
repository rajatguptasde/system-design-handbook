# System Design: Live Streaming Platform

## 1. Problem Understanding

### Problem Statement
Design a live streaming platform (like Twitch, YouTube Live, or Amazon IVS) that allows streamers to broadcast live video to viewers worldwide with sub-second latency, supports interactive features (chat, reactions), provides DVR/recording capabilities, and scales to millions of concurrent viewers.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Target latency?** | Sub-second (≤ 1s) for interactive streams; 3-5s acceptable for broadcast-style |
| **Stream types?** | Gaming, events, webinars, social live, 24/7 channels |
| **Max concurrent viewers per stream?** | Up to 1M+ (large events); typical 10K-100K |
| **Stream duration?** | Minutes to 24/7 continuous |
| **Ingest protocols?** | RTMP (primary), SRT (contribution), WebRTC (sub-second interactive) |
| **Playback protocols?** | LL-HLS (primary), WebRTC (ultra-low latency), DASH |
| **Interactive features?** | Live chat, reactions, polls, donations, co-streaming |
| **Monetization?** | Ads, subscriptions, bits/donations, pay-per-view |
| **Content protection?** | DRM (Widevine/FairPlay/PlayReady), token auth, geo-blocking |
| **Global reach?** | Yes, multi-region with edge delivery |
| **Recording/DVR?** | Yes, full VOD archive + time-shifted live (rewind) |
| **Transcoding?** | Adaptive bitrate (ABR) ladder: 1080p60 → 144p |

### Scope & Assumptions
**In Scope:**
- Live ingest (RTMP/SRT/WebRTC) → Transcoding → Packaging (LL-HLS/DASH) → CDN delivery
- Real-time chat with presence, reactions, moderation
- Stream management (start/stop, metadata, thumbnails, categories)
- DVR/recording with VOD conversion
- Monetization hooks (ads, subs, donations)
- Analytics & observability

**Out of Scope:**
- VOD-on-demand platform (separate system, though recordings feed into it)
- Streamer dashboard/creator tools (separate frontend)
- Recommendation/discovery algorithm (separate service)
- Payment processing (integrate with Stripe/PayPal)
- Mobile SDKs (client-side concern)

### Actors / User Roles
| Role | Description |
|------|-------------|
| **Streamer** | Creates and broadcasts live content; manages stream metadata |
| **Viewer** | Watches live streams; participates in chat; subscribes/donates |
| **Moderator** | Manages chat (ban, timeout, delete messages); assists streamer |
| **Admin/Platform** | Content policy enforcement, analytics, billing, infra ops |
| **Advertiser** | Inserts pre-roll/mid-roll/post-roll ads via ad server integration |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Streamer can start/stop a live stream via RTMP/SRT/WebRTC ingest | P0 |
| FR2 | Platform transcodes ingest to ABR ladder (1080p60 → 144p) | P0 |
| FR3 | Viewers play stream via LL-HLS (2-5s latency) or WebRTC (<1s) | P0 |
| FR4 | Real-time chat with presence, reactions, moderation tools | P0 |
| FR5 | DVR recording with time-shift (rewind up to 4h) and VOD archive | P0 |
| FR6 | Stream metadata management (title, category, tags, thumbnail) | P0 |
| FR7 | Authentication/authorization (OAuth, JWT, stream keys) | P0 |
| FR8 | Monetization: pre/mid/post-roll ads, subscriptions, donations | P1 |
| FR9 | Content protection: DRM, tokenized URLs, geo-blocking | P1 |
| FR10 | Analytics: concurrent viewers, bitrate distribution, chat velocity | P1 |
| FR11 | Co-streaming / guest invite (multi-party ingest) | P2 |
| FR12 | Clip creation (viewer clips last 30s) | P2 |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Latency** | Glass-to-glass (ingest → viewer) | ≤ 3s (LL-HLS), ≤ 1s (WebRTC) |
| **Availability** | Platform uptime | 99.99% (52.6 min/yr downtime) |
| **Scalability** | Concurrent viewers (platform) | 10M+ |
| **Scalability** | Concurrent viewers (single stream) | 1M+ |
| **Scalability** | Concurrent streams | 100K+ |
| **Durability** | Recording/VOD persistence | 99.999999999% (11 9's) |
| **Consistency** | Chat message ordering | Per-channel causal + eventual |
| **Consistency** | Stream metadata | Strong (read-your-writes) |
| **Throughput** | Chat messages/sec (large stream) | 10K+ msg/s |
| **Recovery** | Stream failover (ingest/transcode) | < 5s automatic |
| **Security** | Encryption in transit | TLS 1.3 everywhere |
| **Security** | Encryption at rest | AES-256 (S3, DynamoDB, EBS) |

### Out of Scope
- VOD platform (separate, consumes recordings)
- Recommendation/discovery engine
- Creator studio/dashboard UI
- Payment gateway implementation
- Mobile/client SDKs

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **MAU** | 100M | Twitch-scale |
| **DAU** | 30M | ~30% MAU |
| **Concurrent Viewers (peak)** | 5M | Major events (Worlds, The International) |
| **Concurrent Streams (peak)** | 200K | Long-tail + top creators |
| **Avg Concurrent Viewers/Stream** | 25 | Power-law: top 1% have 90% viewers |
| **Chat Messages/Day** | 500M | ~15 msg/viewer/day active chatters |
| **Peak Chat Msg/s** | 50K | Burst during hype moments |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| **Stream metadata reads** | 1000:1 | Viewers fetch stream info; streamers update rarely |
| **Chat reads (history)** | 100:1 | Viewers scroll back; new messages append |
| **Chat writes** | 1:100 | High write during live |
| **Manifest/segment reads** | 10000:1 | CDN serves; origin hit only on cache miss |
| **Analytics writes** | High | Firehose → S3 → Athena/Redshift |

### Storage Estimation
| Data Type | Daily Growth | Retention | Total (1 yr) |
|-----------|--------------|-----------|--------------|
| **Live segments (transient)** | 500 TB | 4h DVR window | 500 TB (rolling) |
| **VOD Archives** | 50 TB | 7 yr | 18 PB |
| **Chat Messages** | 50 GB | 2 yr | 36 TB |
| **Stream Metadata** | 1 GB | Indefinite | 365 GB |
| **Thumbnails/Posters** | 100 GB | Indefinite | 36 TB |
| **Analytics/Logs** | 10 TB | 1 yr | 3.6 PB |

**Assumptions:**
- 200K concurrent streams × 6 Mbps avg ingest = 1.2 Tbps ingress
- ABR ladder: 6 renditions × 3s segments = 20 segments/min/stream
- Segment size: ~500 KB (1080p) → 50 KB (144p) avg ~200 KB
- Daily segments: 200K × 20 × 1440 = 5.76B segments → ~1.15 PB raw (deduped by CDN)

### Bandwidth Estimation
| Direction | Peak | Average | Notes |
|-----------|------|---------|-------|
| **Ingress (ingest)** | 2 Tbps | 500 Gbps | RTMP/SRT from streamers |
| **Egress (CDN)** | 50 Tbps | 10 Tbps | 5M viewers × 10 Mbps (1080p) |
| **Inter-region (transcode)** | 5 Tbps | 1 Tbps | Cross-region replication |
| **Chat/WebSocket** | 10 Gbps | 1 Gbps | Text + presence |

### Key Observations
1. **Egress dominates** — CDN offload critical; origin must handle cache misses only
2. **Chat is write-heavy during live** — needs partitioned, append-only store
3. **Transcoding is CPU/GPU bound** — must autoscale; spot instances for cost
4. **DVR window (4h) bounds transient storage** — rolling TTL on segments
5. **Power-law distribution** — top 100 streams consume 50%+ of egress; cache aggressively
6. **Latency budget** — LL-HLS: 3s segments + 1s CDN + 1s player buffer = ~5s; WebRTC: <1s

---

## 4. API Design

### API Endpoints

#### Stream Management
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/streams` | Create stream (returns stream key, ingest URLs) |
| `GET` | `/api/v1/streams/{streamId}` | Get stream metadata (title, category, status) |
| `PUT` | `/api/v1/streams/{streamId}` | Update stream metadata (title, tags, thumbnail) |
| `DELETE` | `/api/v1/streams/{streamId}` | End stream (transition to VOD) |
| `POST` | `/api/v1/streams/{streamId}/start` | Signal stream start (ingest active) |
| `POST` | `/api/v1/streams/{streamId}/stop` | Signal stream stop |
| `GET` | `/api/v1/streams/{streamId}/ingest-urls` | Get RTMP/SRT/WebRTC ingest endpoints |
| `GET` | `/api/v1/streams/{streamId}/playback-urls` | Get LL-HLS/WebRTC/DASH playback URLs (tokenized) |

#### Chat
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/streams/{streamId}/chat/history` | Paginated chat history (cursor-based) |
| `POST` | `/api/v1/streams/{streamId}/chat/messages` | Send chat message (auth required) |
| `DELETE` | `/api/v1/streams/{streamId}/chat/messages/{msgId}` | Delete message (mod/streamer) |
| `POST` | `/api/v1/streams/{streamId}/chat/moderators` | Add moderator |
| `GET` | `/api/v1/streams/{streamId}/chat/presence` | Active chatter count, badges |

#### Viewer/Playback
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/streams/{streamId}/manifest.m3u8` | LL-HLS master manifest (tokenized) |
| `GET` | `/api/v1/streams/{streamId}/manifest.mpd` | DASH manifest (tokenized) |
| `POST` | `/api/v1/streams/{streamId}/webrtc/offer` | WebRTC SDP offer (viewer → SFU) |
| `GET` | `/api/v1/streams/{streamId}/dvr/window` | DVR time range available |

#### Clips & VOD
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/streams/{streamId}/clips` | Create clip (start/end timestamp) |
| `GET` | `/api/v1/clips/{clipId}` | Get clip metadata + playback URL |
| `GET` | `/api/v1/vods/{vodId}` | Get VOD metadata + playback URL |

#### Analytics (Internal)
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/streams/{streamId}/analytics/realtime` | Concurrent viewers, bitrate dist, chat velocity |
| `GET` | `/api/v1/streams/{streamId}/analytics/summary` | Post-stream summary (peak, avg, unique viewers) |

### Request / Response Examples

**Create Stream**
```http
POST /api/v1/streams
Authorization: Bearer <jwt>
Content-Type: application/json

{
  "title": "Elden Ring Speedrun Attempt #42",
  "category": "Gaming",
  "tags": ["speedrun", "elden-ring", "fromsoftware"],
  "isMature": false,
  "dvrEnabled": true,
  "latencyMode": "LOW"  // LOW (LL-HLS ~3s) | ULTRA_LOW (WebRTC <1s)
}
```

```json
{
  "streamId": "str_7f8a9b2c",
  "streamKey": "sk_live_abc123xyz",
  "ingestUrls": {
    "rtmp": "rtmp://ingest.live.example.com/app/sk_live_abc123xyz",
    "srt": "srt://ingest.live.example.com:443?streamid=sk_live_abc123xyz",
    "webrtc": "wss://ingest.live.example.com/webrtc/sk_live_abc123xyz"
  },
  "playbackUrls": {
    "llhls": "https://playback.live.example.com/str_7f8a9b2c/manifest.m3u8?token=...",
    "dash": "https://playback.live.example.com/str_7f8a9b2c/manifest.mpd?token=...",
    "webrtc": "wss://playback.live.example.com/webrtc/str_7f8a9b2c"
  },
  "status": "CREATED",
  "createdAt": "2026-01-15T10:30:00Z"
}
```

**Send Chat Message**
```http
POST /api/v1/streams/str_7f8a9b2c/chat/messages
Authorization: Bearer <jwt>
Content-Type: application/json
Idempotency-Key: <uuid>

{
  "content": "GG! That was insane!",
  "replyToMsgId": "msg_abc123",
  "type": "TEXT"  // TEXT | REACTION | SYSTEM | DONATION
}
```

```json
{
  "messageId": "msg_xyz789",
  "streamId": "str_7f8a9b2c",
  "userId": "usr_123",
  "username": "SpeedrunFan99",
  "badges: ["subscriber", "moderator"],
  "content": "GG! That was insane!",
  "type": "TEXT",
  "timestamp": "2026-01-15T10:35:12.345Z",
  "replyTo": { "messageId": "msg_abc123", "username": "Streamer", "preview": "Just beat the boss!" }
}
```

**LL-HLS Master Manifest (tokenized)**
```m3u8
#EXTM3U
#EXT-X-VERSION:7
#EXT-X-STREAM-INF:BANDWIDTH=6000000,RESOLUTION=1920x1080,CODECS="avc1.640028,mp4a.40.2",FRAME-RATE=60
1080p60/manifest.m3u8?token=eyJhbGciOiJIUzI1NiIs...
#EXT-X-STREAM-INF:BANDWIDTH=3000000,RESOLUTION=1280x720,CODECS="avc1.64001F,mp4a.40.2",FRAME-RATE=60
720p60/manifest.m3u8?token=eyJhbGciOiJIUzI1NiIs...
#EXT-X-STREAM-INF:BANDWIDTH=1500000,RESOLUTION=854x480,CODECS="avc1.4D401E,mp4a.40.2"
480p/manifest.m3u8?token=eyJhbGciOiJIUzI1NiIs...
#EXT-X-STREAM-INF:BANDWIDTH=800000,RESOLUTION=640x360,CODECS="avc1.4D401E,mp4a.40.2"
360p/manifest.m3u8?token=eyJhbGciOiJIUzI1NiIs...
#EXT-X-STREAM-INF:BANDWIDTH=300000,RESOLUTION=256x144,CODECS="avc1.42E00C,mp4a.40.2"
144p/manifest.m3u8?token=eyJhbGciOiJIUzI1NiIs...
```

### Authentication / Authorization
- **Streamers**: JWT (OAuth2/OIDC) + stream key for ingest auth
- **Viewers**: JWT for chat, personalized features; anonymous playback allowed (tokenized URLs)
- **Moderators**: Role claim in JWT (`role: moderator`, `channel: str_...`)
- **API Gateway**: Validates JWT, extracts claims, enforces rate limits per user/IP
- **Playback Tokens**: Short-lived (5-15 min), signed JWT in query param; includes `streamId`, `exp`, `allowedRenditions`, `geo`, `drmPolicy`

### Pagination / Filtering
- **Chat History**: Cursor-based (`?cursor=msg_abc&limit=50&direction=backward`)
- **Stream List**: `?category=Gaming&status=LIVE&sort=viewers_desc&page=1&size=20`
- **Clips**: `?streamId=str_...&startTime=...&endTime=...`

### Idempotency
- **Chat Send**: `Idempotency-Key` header (client-generated UUID); server deduplicates within 5 min window using Redis SETNX
- **Stream Start/Stop**: Idempotent by design (state machine)
- **Clip Creation**: Idempotency key prevents duplicate clips on retry

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| `400` | Invalid stream key, malformed manifest request | No |
| `401` | Expired/invalid JWT, invalid playback token | No (re-auth) |
| `403` | Geo-blocked, DRM policy violation, banned user | No |
| `404` | Stream not found, VOD not ready | No |
| `409` | Stream already live, clip overlap conflict | No |
| `429` | Rate limited (chat, API) | Yes (backoff) |
| `500` | Transcoder failure, packaging error | Yes |
| `503` | Ingest capacity exceeded, origin overloaded | Yes (backoff) |

---

## 5. Data Model & Database Design

### Core Entities
```mermaid
erDiagram
    STREAM ||--o{ CHAT_MESSAGE : has
    STREAM ||--o{ STREAM_SESSION : "ingest session"
    STREAM ||--o{ VOD : produces
    STREAM ||--o{ CLIP : generates
    STREAM ||--o{ STREAM_ANALYTICS : tracks
    USER ||--o{ STREAM : owns
    USER ||--o{ CHAT_MESSAGE : sends
    USER ||--o{ SUBSCRIPTION : subscribes
    STREAM }|--o{ MODERATOR : managed_by
    STREAM_SESSION ||--o{ SEGMENT : produces
    VOD ||--o{ VOD_RENDITION : has
```

### Database Selection & Justification

| Entity | Store | Justification |
|--------|-------|---------------|
| **Stream Metadata** | **DynamoDB** | Single-digit ms latency, strong consistency for read-your-writes, auto-scales, TTL for expired streams |
| **Chat Messages** | **DynamoDB** (partitioned by `streamId`) | Append-only, high write throughput, ordered per partition, TTL for 2yr retention |
| **Stream Sessions/Segments** | **DynamoDB** | High write rate during live, query by `streamId + startTime` |
| **VOD/Clip Metadata** | **PostgreSQL (Aurora)** | Relational queries (joins, complex filters), ACID for publishing workflow |
| **User/Subscription** | **PostgreSQL (Aurora)** | Relational, transactions for billing |
| **Segments/Manifests (objects)** | **S3** | Immutable, versioned, CDN origin, lifecycle policies |
| **Chat Presence/Counters** | **ElastiCache Redis** | Sub-ms, ephemeral, pub/sub for real-time fan-out |
| **Analytics/Events** | **Kinesis Data Streams → S3 → Athena/Redshift** | High-throughput firehose, columnar analytics |
| **Search/Discovery** | **OpenSearch** | Full-text search on titles, tags, categories |

### Schema Design

#### DynamoDB: Stream Metadata (`Streams` table)
| Attribute | Type | Key | Notes |
|-----------|------|-----|-------|
| `streamId` | String | PK | `str_` prefix, UUIDv7 |
| `userId` | String | GSI1-PK | Owner lookup |
| `status` | String | GSI1-SK | `CREATED|LIVE|ENDED|ARCHIVED` |
| `title` | String | | Max 140 chars |
| `category` | String | GSI2-PK | Discovery filter |
| `tags` | StringSet | | Searchable |
| `streamKey` | String | | Hashed (bcrypt) for ingest auth |
| `ingestUrls` | Map | | RTMP, SRT, WebRTC endpoints |
| `playbackUrls` | Map | | LL-HLS, DASH, WebRTC (tokenized) |
| `latencyMode` | String | | `LOW` \| `ULTRA_LOW` |
| `dvrEnabled` | Boolean | | 4h rolling window |
| `drmPolicy` | String | | `WIDEVINE` \| `FAIRPLAY` \| `PLAYREADY` \| `NONE` |
| `geoAllowed` | StringSet | | ISO country codes; empty = global |
| `createdAt` | Number | | Unix ms (sort key for GSI1) |
| `startedAt` | Number | | Unix ms; null if not live |
| `endedAt` | Number | | Unix ms; null if live |
| `ttl` | Number | | Auto-expire CREATED streams after 24h |

**GSIs:**
- `GSI1`: `userId` (PK) + `createdAt` (SK) → Streamer's stream history
- `GSI2`: `category` (PK) + `startedAt` (SK) → Live streams by category
- `GSI3`: `status` (PK) + `startedAt` (SK) → All LIVE streams (admin)

#### DynamoDB: Chat Messages (`ChatMessages` table)
| Attribute | Type | Key | Notes |
|-----------|------|-----|-------|
| `streamId` | String | PK | Partition = stream (hot partition risk → see sharding) |
| `sequenceNum` | Number | SK | Monotonic per stream (atomic counter) |
| `messageId` | String | | `msg_` + UUIDv7 (global unique) |
| `userId` | String | | Sender |
| `username` | String | | Denormalized for display |
| `badges` | StringSet | | `subscriber`, `moderator`, `vip`, `founder` |
| `content` | String | | Max 500 chars |
| `type` | String | | `TEXT`, `REACTION`, `SYSTEM`, `DONATION`, `HIGHLIGHT` |
| `replyTo` | Map | | Optional: `{messageId, username, preview}` |
| `timestamp` | Number | | Unix ms (client + server) |
| `isDeleted` | Boolean | | Soft delete for moderation |
| `ttl` | Number | | 2 years retention |

**Hot Partition Mitigation:**
- For streams > 10K concurrent viewers, split chat into **shards**: `streamId#shard{N}`
- Viewer assigned to shard via `hash(userId) % shardCount`
- Read merges last N messages from each shard (fan-out read)
- Shard count stored in stream metadata; increases dynamically

#### DynamoDB: Stream Sessions (`StreamSessions` table)
| Attribute | Type | Key | Notes |
|-----------|------|-----|-------|
| `streamId` | String | PK | |
| `sessionId` | String | SK | `sess_` + UUIDv7 (new ingest = new session) |
| `ingestProtocol` | String | | `RTMP`, `SRT`, `WEBRTC` |
| `ingestNode` | String | | MediaLive/EC2 instance ID |
| `startedAt` | Number | | Unix ms |
| `endedAt` | Number | | Unix ms |
| `status` | String | | `CONNECTING`, `ACTIVE`, `RECONNECTING`, `ENDED`, `FAILED` |
| `bitrateKbps` | Number | | Current ingest bitrate |
| `resolution` | String | | `1920x1080@60` |
| `codec` | String | | `H264`, `HEVC`, `VP9`, `AV1` |

#### DynamoDB: Segments (`Segments` table) — Transient (4h TTL)
| Attribute | Type | Key | Notes |
|-----------|------|-----|-------|
| `streamId` | String | PK | |
| `rendition` | String | SK | `1080p60#seg_000123` (rendition + sequence) |
| `s3Key` | String | | S3 object key |
| `durationMs` | Number | | Target 3000ms (LL-HLS) |
| `sizeBytes` | Number | | |
| `startTimeMs` | Number | | Relative to stream start |
| `isKeyframe` | Boolean | | IDR frame (segment boundary) |

#### Aurora PostgreSQL: VODs & Clips
```sql
CREATE TABLE vods (
    vod_id        VARCHAR(32) PRIMARY KEY,  -- 'vod_' + UUIDv7
    stream_id     VARCHAR(32) NOT NULL REFERENCES streams(stream_id),
    user_id       VARCHAR(32) NOT NULL REFERENCES users(user_id),
    title         VARCHAR(200),
    description   TEXT,
    category      VARCHAR(50),
    tags          TEXT[],
    duration_sec  INTEGER NOT NULL,
    status        VARCHAR(20) NOT NULL,  -- PROCESSING, READY, FAILED, DELETED
    drm_policy    VARCHAR(20),
    geo_allowed   TEXT[],
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at  TIMESTAMPTZ,
    deleted_at    TIMESTAMPTZ
);

CREATE TABLE vod_renditions (
    vod_id        VARCHAR(32) REFERENCES vods(vod_id),
    rendition     VARCHAR(20) NOT NULL,  -- '1080p60', '720p60', ...
    s3_prefix     VARCHAR(500) NOT NULL, -- s3://bucket/vods/vod_xxx/1080p60/
    manifest_s3_key VARCHAR(500) NOT NULL,
    bitrate_kbps  INTEGER,
    resolution    VARCHAR(20),
    codec         VARCHAR(20),
    PRIMARY KEY (vod_id, rendition)
);

CREATE TABLE clips (
    clip_id       VARCHAR(32) PRIMARY KEY,  -- 'clip_' + UUIDv7
    stream_id     VARCHAR(32) NOT NULL,
    vod_id        VARCHAR(32) REFERENCES vods(vod_id),  -- null if live clip
    user_id       VARCHAR(32) NOT NULL,  -- clip creator
    title         VARCHAR(140),
    start_offset_sec  NUMERIC(10,3) NOT NULL,
    end_offset_sec    NUMERIC(10,3) NOT NULL,
    duration_sec      NUMERIC(10,3) GENERATED ALWAYS AS (end_offset_sec - start_offset_sec) STORED,
    status        VARCHAR(20) NOT NULL,  -- PROCESSING, READY, FAILED
    view_count    BIGINT DEFAULT 0,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_vods_user ON vods(user_id, created_at DESC);
CREATE INDEX idx_vods_stream ON vods(stream_id);
CREATE INDEX idx_clips_stream ON clips(stream_id, created_at DESC);
```

#### ElastiCache Redis: Chat Presence & Real-time
| Key | Type | TTL | Purpose |
|-----|------|-----|---------|
| `chat:presence:{streamId}` | Hash | 5 min | `userId` → `{username, badges, joinedAt}` |
| `chat:counters:{streamId}` | String | 5 min | `viewerCount`, `chatterCount`, `msgRate` |
| `chat:pubsub:{streamId}` | Pub/Sub | — | Real-time message fan-out to WebSocket gateways |
| `chat:moderation:{streamId}` | Set | 24h | Banned user IDs, timed-out user IDs with expiry |
| `stream:live:{streamId}` | String | 4h | `sessionId` of current live session (for ingest routing) |

#### S3 Object Layout
```
s3://live-platform-segments/
  ├─ live/
  │   ├─ {streamId}/
  │   │   ├─ 1080p60/
  │   │   │   ├─ seg_000001.ts
  │   │   │   ├─ seg_000002.ts
  │   │   │   └─ manifest.m3u8 (rolling, 6 segments)
  │   │   ├─ 720p60/
  │   │   │   └─ ...
  │   │   └─ master.m3u8
  │   └─ {streamId}/dvr/  (4h rolling window, longer manifest)
  └─ vods/
      └─ {vodId}/
          ├─ 1080p60/
          │   ├─ seg_000001.ts
          │   └─ manifest.m3u8
          ├─ 720p60/
          └─ master.m3u8

s3://live-platform-thumbnails/
  └─ {streamId}/
      ├─ poster.jpg
      └─ storyboards/  (for scrubbing preview)
```

### Indexing Strategy
| Table | Index | Query Pattern |
|-------|-------|---------------|
| `Streams` | GSI1 (`userId`, `createdAt`) | "My streams" page |
| `Streams` | GSI2 (`category`, `startedAt`) | Browse live by category |
| `Streams` | GSI3 (`status`, `startedAt`) | Admin: all live streams |
| `ChatMessages` | PK (`streamId`, `sequenceNum`) | Paginated history (latest first) |
| `ChatMessages` | GSI (`userId`, `timestamp`) | User's message history (rare) |
| `StreamSessions` | PK (`streamId`, `sessionId`) | Current/previous sessions |
| `Segments` | PK (`streamId`, `rendition#seq`) | Packager reads next segment |
| `Vods` | `user_id`, `created_at` | Creator dashboard |
| `Vods` | `stream_id` | Stream → VOD link |
| `Clips` | `stream_id`, `created_at` | Clips for a stream |

### Partitioning / Sharding
- **DynamoDB**: Native partitioning by PK hash. Chat hot partitions mitigated by sharding (see above).
- **Aurora**: Partition by `user_id` (hash) for VODs; read replicas for query scaling.
- **S3**: Prefix-based partitioning (`streamId/`); CloudFront caches at edge.
- **Kinesis**: 100 shards (scales with ingest throughput); partition key = `streamId`.
- **Redis Cluster**: Hash slots by `streamId`; pub/sub fan-out via Redis Cluster.

### Data Lifecycle
| Data | Retention | Policy |
|------|-----------|--------|
| Live segments (S3) | 4 hours (DVR) | S3 Lifecycle: expire after 4h |
| DVR manifest | 4 hours | Rolling window (6 segments live, 480 segments DVR) |
| VOD segments (S3) | 7 years | Glacier after 90 days, Deep Archive after 1 yr |
| Chat messages (DynamoDB) | 2 years | TTL attribute |
| Stream metadata (DynamoDB) | Indefinite | No TTL for ENDED/ARCHIVED |
| Analytics (S3/Parquet) | 3 years | Partitioned by date; Athena queries |
| Thumbnails | Indefinite | No expiry |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Clients"]
        Streamer[Streamer<br/>OBS / Mobile App]
        Viewer[Viewer<br/>Web / Mobile / TV]
        Moderator[Moderator<br/>Dashboard]
    end

    subgraph Edge["Edge / CDN"]
        DNS[DNS / Geo-Routing]
        CDN[CDN<br/>CloudFront / Akamai]
        WAF[WAF / DDoS Protection]
    end

    subgraph Ingest["Ingest Layer"]
        LB_I[Load Balancer]
        RTMP_I[RTMP Ingest Nodes]
        SRT_I[SRT Ingest Nodes]
        WebRTC_I[WebRTC Ingest / SFU]
        Auth_I[Auth / Stream Key Validation]
    end

    subgraph Processing["Media Processing"]
        Queue[Message Queue<br/>Kafka / Kinesis]
        Transcode[Transcode Workers<br/>GPU / CPU]
        Package[Packager<br/>LL-HLS / DASH / CMAF]
        DRM[DRM Packager<br/>Widevine / FairPlay / PlayReady]
    end

    subgraph Storage["Storage Layer"]
        S3_Live[S3 Live Segments<br/>4h TTL]
        S3_VOD[S3 VOD Archive<br/>Long-term]
        Redis[Redis Cluster<br/>Chat, Presence, Counters]
        DynamoDB[(DynamoDB<br/>Metadata, Chat, Sessions)]
        Aurora[(Aurora PostgreSQL<br/>VODs, Clips, Users)]
        OpenSearch[(OpenSearch<br/>Discovery)]
    end

    subgraph Chat["Chat Service"]
        WS_Gateway[WebSocket Gateways]
        Chat_API[Chat API Service]
        Moderation[Moderation Service]
    end

    subgraph Playback["Playback Layer"]
        LB_P[Load Balancer]
        Manifest[Manifest Service<br/>Tokenization, Personalization]
        Token[Token Service<br/>JWT Signing]
    end

    subgraph Analytics["Analytics & Observability"]
        Kinesis_Analytics[Kinesis Data Streams]
        Firehose[Firehose → S3]
        Athena[Athena / Redshift]
        CloudWatch[CloudWatch / X-Ray]
        Alerting[Alerting / PagerDuty]
    end

    subgraph Control["Control Plane"]
        Stream_Mgmt[Stream Management API]
        User_Svc[User / Auth Service]
        Config[Config / Feature Flags]
        Deploy[CI/CD / Deploy]
    end

    %% Flows
    Streamer -->|RTMP/SRT/WebRTC| DNS
    DNS --> CDN
    CDN --> WAF
    WAF --> LB_I
    LB_I --> RTMP_I
    LB_I --> SRT_I
    LB_I --> WebRTC_I
    RTMP_I --> Auth_I
    SRT_I --> Auth_I
    WebRTC_I --> Auth_I
    Auth_I --> Queue
    Queue --> Transcode
    Transcode --> Package
    Package --> DRM
    DRM --> S3_Live
    S3_Live --> CDN

    Viewer --> DNS
    DNS --> CDN
    CDN -->|Cache Miss| LB_P
    LB_P --> Manifest
    Manifest --> Token
    Manifest --> S3_Live
    Manifest --> S3_VOD
    CDN --> Viewer

    Viewer -->|WebSocket| WS_Gateway
    WS_Gateway --> Chat_API
    Chat_API --> Redis
    Chat_API --> DynamoDB
    Chat_API --> Moderation
    Moderation --> Redis

    Streamer -->|REST| Stream_Mgmt
    Stream_Mgmt --> DynamoDB
    Stream_Mgmt --> Aurora
    Stream_Mgmt --> Queue

    Queue --> Kinesis_Analytics
    Kinesis_Analytics --> Firehose
    Firehose --> S3_VOD
    S3_VOD --> Athena

    Transcode --> CloudWatch
    Package --> CloudWatch
    CDN --> CloudWatch
    WS_Gateway --> CloudWatch
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **DNS / Geo-Routing** | Route viewers to nearest PoP; failover | Route 53 (latency-based, health checks) |
| **CDN** | Cache segments/manifests; absorb 99%+ egress | CloudFront (primary), multi-CDN for large events |
| **WAF** | DDoS protection, bot mitigation, geo-block | AWS WAF + Shield Advanced |
| **RTMP Ingest** | Accept RTMP, validate stream key, forward to queue | MediaLive / Custom on EC2 (nginx-rtmp) |
| **SRT Ingest** | Secure Reliable Transport for contribution | MediaLive / SRT Gateway on EC2 |
| **WebRTC Ingest/SFU** | Sub-second ingest; simulcast; SFU for co-streaming | MediaLive / Custom (Pion, Janus) on EKS |
| **Auth/Stream Key Validation** | Verify stream key, rate limit, emit auth decision | Lambda@Edge / API Gateway Authorizer |
| **Message Queue** | Buffer ingest → transcode; durability, replay | Kinesis Data Streams (ordered per stream) |
| **Transcode Workers** | ABR ladder (H.264/HEVC/AV1), GPU accelerated | MediaConvert / Custom on EC2/G4/G5 (FFmpeg, NVENC) |
| **Packager** | Segment (3s), generate LL-HLS/DASH/CMAF manifests | MediaPackage / Custom (GPAC, Shaka Packager) |
| **DRM Packager** | Encrypt segments, generate license URLs | SPEKE-compliant (Axinom, BuyDRM, EZDRM) |
| **S3 Live** | Transient segment storage (4h TTL), origin for CDN | S3 Standard + Lifecycle |
| **S3 VOD** | Permanent archive, Glacier tiering | S3 Standard → IA → Glacier → Deep Archive |
| **Redis Cluster** | Chat pub/sub, presence, counters, rate limits | ElastiCache Redis Cluster (sharded) |
| **DynamoDB** | Stream metadata, chat messages, sessions | On-demand + GSIs |
| **Aurora PostgreSQL** | VODs, clips, users, subscriptions | Multi-AZ, read replicas |
| **OpenSearch** | Stream search, discovery, recommendations | Multi-AZ, dedicated masters |
| **WebSocket Gateways** | Persistent connections for chat, presence | EKS (Go/Node), consistent hashing |
| **Chat API** | REST for history, send, moderation | EKS (Go), stateless |
| **Moderation Service** | Ban, timeout, delete, automod (ML) | EKS (Python), async via Kinesis |
| **Manifest Service** | Personalize manifests (token, DRM, ads, ABR) | Lambda@Edge / CloudFront Functions |
| **Token Service** | Sign playback tokens (JWT, short TTL) | Lambda / EKS |
| **Stream Management API** | CRUD streams, ingest URLs, analytics | API Gateway + Lambda/EKS |
| **User/Auth Service** | OAuth2/OIDC, JWT, stream keys | Cognito + Custom |
| **Analytics Pipeline** | Real-time + batch analytics | Kinesis → Firehose → S3 → Athena/Redshift |
| **Observability** | Metrics, logs, traces, alerts | CloudWatch, X-Ray, Prometheus/Grafana |

### Communication Patterns

| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Streamer → Ingest | Sync (long-lived) | RTMP (TCP), SRT (UDP), WebRTC (UDP) |
| Ingest → Transcode | Async (fire-and-forget) | Kinesis (ordered per stream) |
| Transcode → Packager | Async | Kinesis / S3 Event Notification |
| Packager → S3 | Sync (write) | S3 PutObject (multipart) |
| CDN → S3 (Origin) | Sync (read) | HTTP/HTTPS (Range requests) |
| Viewer → Playback | Sync (short-lived) | HTTPS (HLS/DASH), WebSocket (WebRTC) |
| Viewer ↔ Chat | Sync (persistent) | WebSocket (WSS) |
| Chat API → Redis | Sync | Redis Protocol (cluster-aware) |
| Chat API → DynamoDB | Sync | AWS SDK (DDB) |
| Moderation → Chat | Async (fan-out) | Redis Pub/Sub → WebSocket Gateways |
| Analytics → Kinesis | Async (firehose) | Kinesis PutRecords |
| Control Plane → Data Plane | Async (config) | EventBridge / Parameter Store |

### Request / Data Flow: End-to-End

#### 1. Stream Start (Ingest)
```
Streamer (OBS)
    │ RTMP: rtmp://ingest.live.example.com/app/sk_live_abc123xyz
    ▼
Route 53 (latency routing) → CloudFront (WAF) → NLB (TCP) → RTMP Ingest Node (EC2/MediaLive)
    │
    ├─ Validate stream key (Lambda Authorizer → DynamoDB)
    ├─ Emit "StreamStart" event → Kinesis (partitionKey=streamId)
    └─ Forward raw RTMP → Kinesis Video Streams / MediaLive internal
```

#### 2. Transcode & Package
```
Kinesis (StreamStart + video chunks)
    ▼
Transcode Workers (MediaConvert / EC2 GPU)
    ├─ Decode → Scale/Encode → 6 renditions (1080p60, 720p60, 480p, 360p, 240p, 144p)
    ├─ Output: CMAF segments (fMP4) + audio tracks
    ▼
Packager (MediaPackage / Shaka Packager)
    ├─ Segment: 3s (LL-HLS), 6s (DASH)
    ├─ Generate: rendition manifests + master manifest
    ├─ DRM: Encrypt via SPEKE (Widevine/FairPlay/PlayReady)
    ▼
S3 Live: s3://bucket/live/{streamId}/{rendition}/seg_XXXXX.m4s + manifest.m3u8
    │
    └─ S3 Event → CloudFront Invalidation (optional, TTL-based)
```

#### 3. Viewer Playback (LL-HLS)
```
Viewer (Video.js / hls.js / Native)
    │ GET https://playback.live.example.com/str_7f8a9b2c/manifest.m3u8?token=...
    ▼
Route 53 → CloudFront (Edge)
    │
    ├─ Cache Hit: Return manifest/segment immediately
    └─ Cache Miss:
        ▼
        CloudFront → ALB → Manifest Service (Lambda@Edge)
            │
            ├─ Validate JWT token (signature, exp, streamId, geo, DRM)
            ├─ Rewrite manifest: inject token into segment URLs, add DRM signaling
            ├─ Ad Insertion: Splice in ad manifest (SCTE-35 markers)
            ▼
            Return personalized manifest
        ▼
        Viewer requests segments → CloudFront → S3 Live (Range GET)
```

#### 4. Chat Message Flow
```
Viewer (WebSocket: wss://chat.live.example.com/str_7f8a9b2c)
    │
    ▼
WebSocket Gateway (EKS, consistent hash by streamId)
    │
    ├─ Auth: Validate JWT from connection handshake
    ├─ Rate Limit: Redis INCR (userId + streamId) < 20 msg/30s
    ▼
Chat API (REST via internal call or gRPC)
    │
    ├─ Persist: DynamoDB PutItem (streamId, sequenceNum=atomic_incr)
    ├─ Enrich: Add badges, username, timestamp
    ▼
Redis Pub/Sub: PUBLISH chat:pubsub:{streamId} {message}
    │
    ▼
All WebSocket Gateways subscribed to streamId
    │
    ▼
Push to all connected viewers in that stream
```

#### 5. Stream End → VOD
```
Streamer stops OBS
    │
    ▼
Ingest Node detects disconnect → Emit "StreamEnd" → Kinesis
    │
    ▼
Stream Management Service
    ├─ Update DynamoDB: status=ENDED, endedAt=now
    ├─ Trigger VOD Assembly: Lambda → MediaConvert (stitch segments)
    ├─ Generate VOD manifests (full duration, no DVR window)
    ├─ Copy S3 Live → S3 VOD (permanent)
    ├─ Create Aurora record: VOD metadata
    └─ Emit Analytics: "StreamSummary" → Kinesis
```

### Technology Choices Justification

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Ingest Protocol** | RTMP (primary), SRT (contribution), WebRTC (interactive) | RTMP: universal encoder support; SRT: resilient over public internet; WebRTC: sub-second |
| **Transcode** | MediaConvert + Custom GPU (G5) | MediaConvert: managed, SPEKE DRM, pay-per-min; Custom: cost at scale, AV1, custom filters |
| **Packaging** | MediaPackage v2 (LL-HLS, DASH, CMAF) | Managed, origin shield, DRM integration, ad markers |
| **CDN** | CloudFront (primary) + Multi-CDN | Global PoPs, Lambda@Edge for manifest manipulation, Shield for DDoS |
| **Chat Transport** | WebSocket (WSS) | Bidirectional, low overhead, native browser support |
| **Chat Storage** | DynamoDB (partitioned) | Append-only, ordered per stream, auto-scale, TTL |
| **Chat Fan-out** | Redis Pub/Sub + WebSocket Gateways | Sub-ms latency, horizontal scaling via consistent hashing |
| **Metadata** | DynamoDB (streams, sessions) + Aurora (VODs, users) | DynamoDB: high QPS, single-digit ms; Aurora: relational, ACID for billing |
| **Segments** | S3 (Standard → IA → Glacier) | Immutable, versioned, CDN origin, lifecycle policies |
| **Analytics** | Kinesis → Firehose → S3 (Parquet) → Athena | Serverless, columnar, SQL interface, cost-effective |
| **DRM** | SPEKE (Axinom/BuyDRM) + MediaPackage | Standardized, multi-key, license proxy |
| **Observability** | CloudWatch + X-Ray + Prometheus/Grafana | AWS-native + open standards |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Live Stream Lifecycle

```mermaid
sequenceDiagram
    participant Streamer
    participant DNS
    participant CDN
    participant Ingest
    participant Auth
    participant Kinesis
    participant Transcode
    participant Package
    participant S3
    participant Viewer
    participant ChatGW
    participant ChatAPI
    participant Redis

    Streamer->>DNS: RTMP ingest URL
    DNS->>CDN: Route to nearest PoP
    CDN->>Ingest: Forward RTMP
    Ingest->>Auth: Validate stream key
    Auth->>DynamoDB: Lookup streamKey hash
    Auth-->>Ingest: Allow/Deny
    Ingest->>Kinesis: Emit StreamStart + video chunks
    
    par Transcode Pipeline
        Kinesis->>Transcode: Consume chunks (ordered)
        Transcode->>Transcode: Decode → ABR encode (6 renditions)
        Transcode->>Package: fMP4 segments
        Package->>Package: Segment (3s LL-HLS), DRM encrypt
        Package->>S3: PutObject segments + manifests
    end
    
    S3-->>CDN: Origin for segments
    
    Viewer->>DNS: Playback URL
    DNS->>CDN: Route to edge
    CDN->>Viewer: Manifest (cache hit) or Origin fetch
    Viewer->>CDN: Segment requests (Range GET)
    CDN->>Viewer: Video segments
    
    Viewer->>ChatGW: WebSocket connect
    ChatGW->>Auth: Validate JWT
    ChatGW->>Redis: Join presence, sub pubsub
    
    Viewer->>ChatGW: Send message
    ChatGW->>ChatAPI: Persist message
    ChatAPI->>DynamoDB: PutItem (atomic sequence)
    ChatAPI->>Redis: PUBLISH to stream channel
    Redis->>ChatGW: Fan-out to all gateways
    ChatGW->>Viewer: Push message
```

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Multiple ingests for same stream key** | First-come-wins; subsequent connections rejected (409). Stream key rotation API for handoff. |
| **Concurrent chat messages** | DynamoDB atomic counter (`sequenceNum`) per `streamId` partition ensures total order. |
| **Concurrent VOD assembly** | Single-writer pattern: StreamEnd event → SQS FIFO → single Lambda assembles. |
| **WebSocket gateway scaling** | Consistent hashing (ring) by `streamId`; viewers for same stream land on same gateway. Gateway registers in Redis; rebalance on scale. |
| **Transcode parallelism** | Kinesis shards = partition key `streamId`; one consumer per shard. Scale shards for throughput. |

### Consistency Model

| Data | Model | Rationale |
|------|-------|-----------|
| **Stream Metadata** | Strong (read-your-writes) | Streamer expects immediate visibility of title/category changes |
| **Chat Messages** | Causal + Eventual per stream | Total order via `sequenceNum`; replicas eventually consistent (DDB) |
| **Viewer Count** | Eventual (approximate) | Redis counter; slight drift acceptable |
| **Playback Manifest** | Eventual (cache TTL) | CDN caches manifest 3-6s; token validation at edge |
| **VOD Metadata** | Strong (Aurora) | Billing, publishing workflow require ACID |
| **Analytics** | Eventual (batch) | Near-real-time (minutes) acceptable |

### Caching Strategy

| Layer | What | TTL | Invalidation |
|-------|------|-----|--------------|
| **CloudFront (Segments)** | `.ts` / `.m4s` files | 1 year (immutable) | None (content-addressable) |
| **CloudFront (Live Manifest)** | `manifest.m3u8` (rolling) | 3-6s (LL-HLS) | Natural expiry; version in URL |
| **CloudFront (VOD Manifest)** | `master.m3u8` | 1 hour | Cache key includes `vodId` + version |
| **Lambda@Edge (Manifest Personalization)** | Token injection, ad splicing | N/A (compute) | Per-request |
| **ElastiCache Redis** | Chat presence, counters, rate limits | 5 min (presence), 1 min (counters) | TTL + explicit DEL on ban/timeout |
| **API Gateway / Lambda** | Stream metadata (DDB) | 30s (DDB DAX) | Write-through on update |
| **OpenSearch** | Stream search index | Near-real-time (1s) | Async update via DynamoDB Streams |

### Asynchronous Processing

| Pipeline | Queue | Consumer | Retry / DLQ |
|----------|-------|----------|-------------|
| **Ingest → Transcode** | Kinesis Data Streams | MediaConvert / EC2 Workers | Kinesis retry (24h retention); DLQ → S3 for manual replay |
| **Transcode → Package** | Kinesis / S3 Event | MediaPackage / Shaka Packager | Exponential backoff (max 3); DLQ → S3 |
| **Package → S3** | Direct PutObject | — | S3 multipart retry; checksum validation |
| **StreamEnd → VOD** | SQS FIFO (streamId group) | Lambda (MediaConvert stitch) | Max 3 retries; DLQ → manual |
| **Chat Moderation** | Kinesis (moderation events) | Moderation Service | At-least-once; idempotent by `messageId` |
| **Analytics** | Kinesis Data Streams | Firehose → S3 (Parquet) | Firehose buffers (60s/64MB); retry on S3 failure |
| **Webhook/Callbacks** | SQS (standard) | Lambda (retry + DLQ) | Exponential backoff; DLQ after 5 attempts |

**Ordering Guarantees:**
- Kinesis: Per-shard ordering (partitionKey = `streamId`) → ingest→transcode→package ordered per stream
- SQS FIFO: Exactly-once processing for VOD assembly per stream
- Chat: DynamoDB atomic counter provides total order; Redis Pub/Sub delivers in publish order

### Failure Scenarios & Recovery

| Failure | Detection | Recovery | RTO | RPO |
|---------|-----------|----------|-----|-----|
| **Ingest Node Failure** | NLB health check (10s) | NLB routes to healthy node; streamer reconnects (OBS auto-reconnect) | < 30s | 0 (live) |
| **Transcode Worker Crash** | Kinesis consumer lag alarm | Kinesis rebalances shards; new worker picks up from checkpoint | < 60s | 0 (reprocess from Kinesis) |
| **Packager Failure** | CloudWatch metric (segments not appearing) | MediaPackage HA (multi-AZ); custom: ASG replaces | < 30s | < 3s (last segment) |
| **S3 Outage (Region)** | CloudWatch / Health Events | Multi-region S3 (CRR); failover DNS to standby region | < 5 min | 0 (CRR async ~15 min) |
| **DynamoDB Throttling** | ConsumedCapacity metrics | On-demand mode; adaptive capacity; retry with backoff | < 1s | 0 |
| **Redis Node Failure** | ElastiCache auto-failover | Replica promoted; clients reconnect (client-side cluster awareness) | < 30s | 0 (ephemeral) |
| **WebSocket Gateway Crash** | Health check / connection drop | Client reconnects (exponential backoff); consistent hash rebalances | < 10s | 0 (messages in Redis Pub/Sub) |
| **CDN PoP Failure** | CloudFront health checks | Route 53 failover to next nearest PoP | < 60s | 0 |
| **DRM License Server Down** | License request failures | Multi-region license proxies; cached licenses (hours) | < 30s | 0 |
| **Streamer Network Flap** | Ingest disconnect | OBS auto-reconnect (3-5s); DVR covers gap; viewers see brief freeze | < 10s | < 5s |

### Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **Ingest Bandwidth** | Streamers can't push bits | Multi-AZ ingest; SRT for lossy networks; edge ingest PoPs |
| **Transcode GPU Capacity** | Queue lag > 30s | Autoscale G5 instances; spot fleet; priority queue (partner streams first) |
| **Chat Hot Partition** | DynamoDB throttling on top stream | Shard chat (`streamId#shardN`); increase shards dynamically |
| **WebSocket Connections** | Gateway OOM / CPU | Connection limit per pod; horizontal scale; binary protocol (protobuf) |
| **Manifest Personalization** | Lambda@Edge timeout (5s) | Pre-compute variants; cache tokenized manifests at edge (3s TTL) |
| **CDN Origin Overload** | 5xx from S3 | Origin Shield (CloudFront); tiered caching; S3 request rate scaling |
| **Analytics Ingestion** | Kinesis throttling | Increase shards; batch PutRecords; compress payloads |
| **Database Connections** | Aurora max_connections | RDS Proxy; connection pooling; read replicas |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Component | Scaling Mechanism | Trigger |
|-----------|-------------------|---------|
| **RTMP/SRT Ingest** | ASG (EC2) / MediaLive (managed) | CPU > 70%, Network > 80% |
| **WebRTC SFU** | EKS HPA (custom metrics: sessions/pod) | Sessions > 500/pod |
| **Transcode Workers** | ASG (GPU) / MediaConvert (auto) | Kinesis ConsumerLag > 10s |
| **Packager** | MediaPackage (managed) / EKS HPA | Request latency > 500ms |
| **WebSocket Gateways** | EKS HPA (connections/pod) | Connections > 10K/pod |
| **Chat API** | EKS HPA (RPS) | CPU > 60%, RPS > 1000/pod |
| **DynamoDB** | On-demand / Provisioned + Autoscaling | ConsumedWCU/RCU > 70% |
| **Aurora** | Read Replicas (up to 15) | ReplicaLag > 1s, CPU > 70% |
| **Redis** | ElastiCache Cluster (add shards) | CPU > 70%, Memory > 80% |
| **Kinesis** | Split/Merge Shards | IncomingBytes > 80% of limit |
| **CloudFront** | Automatic (global edge) | N/A |

### Load Balancing

| Layer | Strategy | Details |
|-------|----------|---------|
| **DNS** | Latency-based + Geolocation | Route 53: viewer → nearest healthy PoP |
| **Ingest (TCP/RTMP)** | Network Load Balancer (Layer 4) | TLS passthrough; preserve source IP; cross-zone LB |
| **Ingest (WebRTC/UDP)** | NLB (UDP) + Consistent Hash | Hash by `streamId` for session affinity |
| **Playback (HTTP)** | CloudFront (Layer 7) | Edge caching; Origin Shield; Lambda@Edge |
| **Chat WebSocket** | Application Load Balancer (Layer 7) | Sticky sessions via cookie (gateway ID) |
| **Internal Services** | Service Discovery (Cloud Map) + Client-side LB | gRPC/HTTP; round-robin with zone affinity |

### Fault Tolerance

| Component | Redundancy | Failover |
|-----------|------------|----------|
| **Ingest Nodes** | Multi-AZ ASG (min 3 AZs) | NLB health check → 10s detection |
| **MediaLive** | Managed (2 AZs) | Automatic |
| **Transcode** | Stateless workers; Kinesis checkpoint | Rebalance on crash |
| **Packager** | MediaPackage (multi-AZ) / Multi-AZ EKS | Automatic |
| **S3** | Cross-Region Replication (CRR) | DNS failover to standby region |
| **DynamoDB** | Global Tables (multi-region) | Automatic (strong consistency per region) |
| **Aurora** | Multi-AZ (writer + 2 readers) | < 30s failover; RDS Proxy |
| **Redis** | Cluster mode (3+ shards, 1 replica each) | Auto-failover < 30s |
| **Kinesis** | Multi-AZ (managed) | Automatic |
| **WebSocket Gateways** | Multi-AZ EKS (min 3 AZs) | Client reconnect + consistent hash |
| **CloudFront** | 400+ PoPs globally | Automatic PoP failover |

### Availability & Disaster Recovery

| Metric | Target | Strategy |
|--------|--------|----------|
| **Platform Availability** | 99.99% | Multi-AZ everything; no single point of failure |
| **Stream Ingest Availability** | 99.95% | Redundant ingest PoPs; streamer multi-homing |
| **Playback Availability** | 99.99% | CDN + multi-origin (S3 CRR) |
| **Chat Availability** | 99.9% | Redis Cluster + multi-AZ gateways |
| **RTO (Region Failure)** | < 15 min | Active-passive (warm standby); Route 53 failover |
| **RPO (Region Failure)** | < 1 min (metadata) / < 15 min (segments) | DynamoDB Global Tables (sync); S3 CRR (async) |
| **Backup** | Daily snapshots | Aurora: automated; DynamoDB: PITR (35 days); S3: versioning |

**DR Architecture (Active-Passive):**
```
Primary Region (us-east-1)          Standby Region (us-west-2)
┌─────────────────────────┐         ┌─────────────────────────┐
│ Ingest (Active)         │         │ Ingest (Warm: min 2)    │
│ Transcode (Active)      │         │ Transcode (Warm: min 2) │
│ Packager (Active)       │         │ Packager (Warm)         │
│ S3 (Primary) ───────────┼──CRR──▶ │ S3 (Replica)            │
│ DynamoDB Global Table   │◀──Sync─▶│ DynamoDB Global Table   │
│ Aurora Global DB        │◀──Sync─▶│ Aurora Global DB        │
│ Redis (Primary)         │         │ Redis (Replica)         │
│ Kinesis (Primary)       │         │ Kinesis (Standby)       │
└─────────────────────────┘         └─────────────────────────┘
                │                              │
                └────── Route 53 Failover ─────┘
                       (Health Checks)
```

### Performance Optimization

| Optimization | Technique | Impact |
|--------------|-----------|--------|
| **LL-HLS Latency** | 3s segments, `#EXT-X-PREFETCH`, `#EXT-X-PROGRAM-DATE-TIME` | 3-5s glass-to-glass |
| **WebRTC Latency** | SFU (selective forwarding), simulcast, NACK/PLI | < 1s |
| **Segment Delivery** | CloudFront Origin Shield + Tiered Caching | 99%+ cache hit ratio |
| **Manifest Personalization** | Lambda@Edge (viewer request) | Per-viewer tokens, ads, DRM |
| **Chat Fan-out** | Redis Pub/Sub + local gateway cache | < 50ms p99 |
| **Transcode Speed** | GPU (NVENC), parallel renditions | 0.3-0.5x realtime |
| **ABR Ladder** | Per-title encoding (convex hull) | 20-30% bitrate savings |
| **Connection Reuse** | HTTP/2, keep-alive, TLS 1.3 0-RTT | Reduced handshake latency |
| **Edge Ingest** | MediaLive Anywhere / Custom at PoPs | Reduced ingest RTT for streamers |

---

## 9. Security & Data Protection

### Authentication
- **Streamers**: OAuth2/OIDC (Google, Apple, Twitch, Email) → Cognito User Pools → JWT (RS256)
- **Stream Keys**: Generated per stream, hashed (bcrypt) in DynamoDB, rotated on demand
- **Viewers**: Anonymous allowed; JWT for personalized features (chat, subs, history)
- **API Access**: JWT validated at API Gateway (Lambda Authorizer) + mTLS for service-to-service

### Authorization
| Resource | Policy |
|----------|--------|
| **Stream Management** | Owner only (`userId` match); Admin override |
| **Ingest** | Valid stream key + rate limit (1 concurrent ingest/key) |
| **Playback** | Tokenized URL (JWT): `streamId`, `exp`, `renditions`, `geo`, `drm` |
| **Chat Send** | Authenticated viewer; not banned/timed out; rate limited |
| **Moderation** | `role: moderator` + `channel: streamId` claim |
| **VOD/Clips** | Owner + collaborators; public/private/unlisted |
| **Analytics** | Owner + platform admins |

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit (Client ↔ Edge)** | TLS 1.3 (CloudFront managed certs) |
| **In Transit (Edge ↔ Origin)** | TLS 1.3 (S3, ALB, MediaPackage) |
| **In Transit (Service ↔ Service)** | mTLS (SPIFFE/SPIRE) or AWS PrivateLink |
| **At Rest (S3)** | SSE-S3 (AES-256) + optional SSE-KMS (customer key) |
| **At Rest (DynamoDB)** | Encryption at rest (AWS managed key) |
| **At Rest (Aurora)** | Encryption at rest (AWS KMS) |
| **At Rest (Redis)** | In-transit TLS + at-rest encryption (ElastiCache) |
| **DRM Content** | AES-128 CENC (Common Encryption) + license delivery |

### PII / Sensitive Data
| Data | Handling |
|------|----------|
| **User Email/Name** | Encrypted at rest; minimal in logs; access via IAM |
| **IP Addresses** | Hashed in analytics; retained 30 days |
| **Chat Messages** | User content; moderation visibility; deletion on request (GDPR) |
| **Stream Keys** | Bcrypt hash; never logged; rotation API |
| **Payment Data** | Never stored; tokenized via Stripe/PayPal |
| **Geo/IP for Blocking** | Processed at edge (Lambda@Edge); not stored |

### Abuse Prevention
| Vector | Mitigation |
|--------|------------|
| **DDoS (Ingest/Playback)** | AWS Shield Advanced + WAF (rate rules, IP reputation) |
| **Chat Spam/Bots** | Rate limits (20 msg/30s), CAPTCHA on suspicious, Automod (ML) |
| **Stream Key Theft** | Short TTL playback tokens; key rotation; IP allowlist option |
| **Content Piracy** | DRM (Widevine/FairPlay/PlayReady), forensic watermarking, tokenized URLs |
| **Unauthorized Re-stream** | SCTE-35 ad markers + watermark; fingerprinting (Audible Magic) |
| **API Abuse** | API Gateway throttling (10K req/min/user), WAF bot control |
| **Credential Stuffing** | Cognito advanced security (compromised credentials, MFA) |

### Audit Logging
| Event | Log Destination | Retention |
|-------|-----------------|-----------|
| **Stream Start/Stop** | CloudTrail + Custom (Kinesis) | 2 years |
| **Metadata Changes** | DynamoDB Streams → Kinesis | 2 years |
| **Moderation Actions** | Custom (Kinesis) | 2 years |
| **Auth Events (Login, MFA)** | Cognito / CloudTrail | 1 year |
| **Admin Actions** | CloudTrail (management events) | 7 years |
| **Data Access (GDPR)** | Custom audit log | 2 years |
| **Key Rotation** | KMS CloudTrail | 7 years |

---

## 10. Observability & Operations

### Metrics

#### Business Metrics
| Metric | Source | Alert Threshold |
|--------|--------|-----------------|
| **Concurrent Live Streams** | Stream Management API | < 100 (unexpected drop) |
| **Concurrent Viewers (Platform)** | CloudFront + Chat Gateway | > 5M (capacity), < 100K (anomaly) |
| **Concurrent Viewers (Per Stream)** | Chat Gateway + Manifest Service | > 500K (pre-scale) |
| **Chat Messages/sec** | Chat API / Redis | > 50K (pre-scale) |
| **Stream Start Success Rate** | Ingest Logs | < 99% |
| **Viewer Join Latency (Time to First Frame)** | Client SDK / RUM | > 3s (LL-HLS), > 1s (WebRTC) |
| **VOD Processing Time** | MediaConvert / Lambda | > 30 min (1h stream) |
| **Revenue (Ads/Subs/Donations)** | Billing Pipeline | Daily drop > 20% |

#### Infrastructure Metrics
| Component | Key Metrics |
|-----------|-------------|
| **Ingest Nodes** | CPU, Network In/Out, Active Connections, RTMP Handshake Latency |
| **Transcode** | Queue Lag (Kinesis ConsumerLag), GPU Utilization, Encode Speed (x realtime), Error Rate |
| **Packager** | Segment Latency (ingest→S3), Manifest Freshness, DRM Encryption Errors |
| **S3** | Request Latency (p50/p99), 4xx/5xx Rate, Throttling |
| **CloudFront** | Cache Hit Ratio, Origin Latency, Error Rate, Data Transfer |
| **DynamoDB** | Consumed RCU/WCU, Throttled Requests, Latency (p50/p99), UserErrors |
| **Aurora** | CPU, Connections, Replica Lag, Deadlocks, Storage |
| **Redis** | CPU, Memory, Connections, Evictions, Latency |
| **Kinesis** | IncomingRecords, IteratorAge (lag), PutRecords.Success/Latency |
| **WebSocket Gateways** | Connections, Messages/sec, CPU, Memory, Goroutine Count |
| **Lambda@Edge** | Invocations, Duration, Errors, Throttles |

### Logging
- **Structured JSON** everywhere: `{timestamp, level, service, traceId, spanId, streamId, userId, message, fields...}`
- **Correlation IDs**: `traceId` propagated via HTTP headers (`x-amzn-trace-id`), WebSocket handshake, Kinesis records
- **Log Levels**: DEBUG (dev), INFO (prod), WARN (degraded), ERROR (failed), CRITICAL (data loss)
- **Destinations**: CloudWatch Logs (real-time), S3 (archive, Parquet), OpenSearch (search/analysis)
- **Sampling**: 100% for ERROR+; 10% for INFO (high-volume services); tail-based for traces

### Distributed Tracing
- **Instrumentation**: AWS X-Ray SDK (Go, Node, Python, Java) + OpenTelemetry
- **Trace Context**: W3C TraceContext (`traceparent`, `tracestate`) across all services
- **Key Spans**:
  - Ingest: `RTMP Handshake` → `Auth Check` → `Kinesis Put`
  - Transcode: `Decode` → `Encode (per rendition)` → `Package` → `S3 Put`
  - Playback: `Manifest Request` → `Token Validate` → `S3 Get` → `CDN Response`
  - Chat: `WS Receive` → `DDB Put` → `Redis Pub` → `WS Broadcast`
- **Sampling**: 1% baseline; 100% for errors; adaptive for high-cardinality (streamId)

### Alerting
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| **Ingest Capacity** | Active connections > 80% max | P1 | Scale ASG; check streamer complaints |
| **Transcode Lag** | Kinesis IteratorAge > 30s | P1 | Scale GPU fleet; check MediaConvert queue |
| **Packager Errors** | 5xx > 1% for 5m | P1 | Check MediaPackage health; failover |
| **Chat Latency** | P99 > 200ms | P2 | Scale gateways; check Redis CPU |
| **CDN Cache Hit** | < 95% for 10m | P2 | Check origin health; invalidation storm? |
| **DynamoDB Throttle** | ThrottledRequests > 0 for 5m | P2 | Check hot keys; enable on-demand |
| **Aurora Replica Lag** | > 5s | P2 | Check writer load; add replica |
| **WebRTC SFU Load** | Sessions/pod > 450 | P2 | Scale EKS; check simulcast config |
| **DRM License Errors** | > 5% failure rate | P1 | Check SPEKE endpoint; failover license proxy |
| **VOD Processing Stuck** | > 1h in PROCESSING | P3 | Check MediaConvert job; retry |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Stream Stuck in "STARTING"** | Ingest node didn't emit StreamStart | 1. Check ingest logs 2. Force state to ENDED 3. Streamer restarts |
| **No Video on Playback** | Packager not writing segments / CDN cache stale | 1. Check S3 for segments 2. Invalidate CloudFront 3. Check packager health |
| **Chat Not Delivering** | Gateway not subscribed to Redis channel | 1. Check gateway logs 2. Restart gateway pod 3. Verify Redis Pub/Sub |
| **High Transcode Lag** | GPU fleet saturated | 1. Scale ASG 2. Prioritize partner streams 3. Drop non-critical renditions |
| **Regional Outage** | Health checks failing | 1. Route 53 failover 2. Promote standby 3. Verify data sync (DDB Global, S3 CRR) |
| **DRM License Failures** | SPEKE endpoint down | 1. Failover to backup license proxy 2. Check key rotation 3. Contact DRM vendor |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale | Alternatives Considered |
|----------|--------|-----------|-------------------------|
| **Ingest Protocol** | RTMP primary, SRT/WebRTC optional | RTMP: universal encoder support (OBS, vMix, hardware). SRT: better over lossy internet. WebRTC: sub-second for interactive. | Pure WebRTC (encoder support limited), HLS ingest (high latency) |
| **Latency Mode** | LL-HLS (3s) default, WebRTC opt-in | LL-HLS: broad device support (iOS Safari, Android, TV). WebRTC: requires SFU, higher infra cost. | Pure WebRTC (cost), Standard HLS (6-30s latency) |
| **Transcode** | MediaConvert + Custom GPU fleet | MediaConvert: managed, SPEKE, pay-per-min. Custom: AV1, cost at scale, custom filters. | Pure MediaConvert (cost at scale), Pure custom (ops burden) |
| **Packaging** | MediaPackage v2 (CMAF) | Managed, origin shield, DRM, ad markers, LL-HLS/DASH dual. | Shaka Packager on EKS (ops), GPAC (legacy) |
| **Chat Storage** | DynamoDB (partitioned by streamId) | Append-only, ordered, auto-scale, TTL, pay-per-request. | Cassandra (ops), PostgreSQL (write throughput), Kafka (replay but no random access) |
| **Chat Fan-out** | Redis Pub/Sub + WebSocket Gateways | Sub-ms, horizontal scale via consistent hashing, native pub/sub. | Kafka (higher latency), Pusher/Ably (cost, vendor lock-in) |
| **Segment Storage** | S3 (Standard → IA → Glacier) | Immutable, CDN origin, lifecycle, 11 9's durability. | EFS (latency), Custom object store (ops) |
| **Manifest Personalization** | Lambda@Edge | Per-viewer tokens, ads, DRM at edge; no origin round-trip. | Origin-side (latency), Client-side (security) |
| **DVR Window** | 4 hours rolling | Balance storage cost vs rewind utility; configurable per tier. | 24h (cost), 1h (limited rewind) |
| **DRM** | SPEKE (CENC) + Multi-DRM | Standardized, key rotation, license proxy, wide device support. | ClearKey (no security), Proprietary (fragmentation) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **HLS Ingest** | High latency (segments), not real-time; encoder support poor |
| **MPEG-DASH Only** | No native Safari/iOS support; LL-HLS is Apple standard |
| **Kafka for Chat** | Overkill for append-only per-stream; no random access for history; higher latency |
| **WebSocket for Ingest** | Not designed for media; no hardware encoder support |
| **Single-Region** | Latency for global viewers; no DR |
| **Self-Managed CDN** | Cost, complexity; CloudFront + multi-CDN sufficient |
| **PostgreSQL for Chat** | Write throughput (10K msg/s) exceeds practical limits without sharding |
| **Client-Side Token Validation** | Tokens exposed; replay attacks; no revocation |
| **Long-Polling for Chat** | Higher latency, more connections, server resource waste |

### Bottlenecks & Limitations

| Bottleneck | Current Limit | Mitigation Path |
|------------|---------------|-----------------|
| **Chat Hot Partition** | ~10K msg/s per DynamoDB partition | Dynamic sharding (`streamId#shardN`); move to ScyllaDB/Cassandra if needed |
| **WebRTC SFU Scale** | ~500 sessions/pod (CPU) | Horizontal scale; simulcast; selective forwarding; media pipeline optimization |
| **Transcode Cost** | GPU instances expensive | Spot fleet; per-title encoding; AV1 (better compression); MediaConvert spot |
| **Manifest Personalization** | Lambda@Edge 5s timeout | Pre-compute variants; cache at edge; move complex logic to origin |
| **Global Latency** | Speed of light | Edge ingest (MediaLive Anywhere); multi-region playback origins |
| **DVR Storage** | 4h × 200K streams × 6 renditions | Tiered storage; delete non-popular DVR after stream ends |

### Future Improvements

| Improvement | Description | Effort |
|-------------|-------------|--------|
| **AV1 Transcode** | 30% better compression than HEVC; hardware encode on G5/G6 | Medium |
| **AI Moderation** | Real-time toxicity detection, auto-timeout | Medium |
| **Low-Latency DASH (LL-DASH)** | Alternative to LL-HLS for non-Apple | Low |
| **Edge Transcode** | Transcode at PoP (MediaLive Anywhere) | High |
| **Peer-Assisted Delivery** | WebRTC data channels for viewer-to-viewer segment sharing | High |
| **Interactive Overlays** | Polls, predictions, extensions via iframe/overlay API | Medium |
| **Multi-Language Audio** | Multiple audio tracks in CMAF; client selects | Medium |
| **Adaptive Bitrate Ladder** | Per-title, per-scene encoding (ML-based) | High |
| **Real-Time Analytics Dashboard** | Streamer view: concurrent, chat velocity, bitrate health | Low |
| **Federated Chat** | Cross-platform chat (Discord, YouTube) via Matrix/ActivityPub | High |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **LL-HLS as Default Playback** — 3s segments + CloudFront + Lambda@Edge tokenization gives 3-5s latency with universal device support; WebRTC reserved for interactive tier.
2. **Kinesis as Media Backbone** — Ordered, per-stream partitioning connects ingest → transcode → package with durability and replay; replaces custom queue + DB.
3. **DynamoDB + Redis for Chat** — DynamoDB provides durable, ordered persistence with TTL; Redis Pub/Sub enables sub-ms fan-out to WebSocket gateways.
4. **MediaPackage + CMAF + SPEKE** — Managed packaging eliminates custom packager ops; CMAF single-encrypt serves both HLS/DASH; SPEKE standardizes DRM.
5. **Multi-Layer Caching** — CloudFront (segments), Origin Shield (manifests), Lambda@Edge (personalization), Redis (chat) — each layer protects the next.

### Biggest Technical Challenges
1. **Sub-Second Latency at Scale** — Requires WebRTC SFU fleet, simulcast, selective forwarding, and edge deployment; significantly more complex than LL-HLS.
2. **Chat Hot Partitions** — Top streams generate 10K+ msg/s; requires dynamic sharding, careful partition strategy, and read-fan-out merging.
3. **Transcode Cost vs Quality** — GPU instances are expensive; per-title encoding, spot fleets, and AV1 adoption needed for economics.
4. **Global Consistency vs Latency** — DynamoDB Global Tables give strong consistency but add cross-region latency; chat uses eventual consistency with Redis.
5. **DRM + Personalization at Edge** — Lambda@Edge 5s timeout forces pre-computation; token rotation, ad splicing, and multi-DRM signaling must be lightweight.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Latency vs Reach** | LL-HLS (3-5s) default | Sub-second for all viewers |
| **Cost vs Quality** | Spot GPU + per-title encoding | Guaranteed capacity, simplest ops |
| **Consistency vs Availability** | Chat: eventual (Redis) | Strong ordering across shards |
| **Managed vs Control** | MediaConvert + MediaPackage | Custom codec support, fine-grained tuning |
| **Storage vs Rewind** | 4h DVR window | 24h rewind for all streams |

### Potential Follow-up Questions
1. **How would you handle a 1M viewer stream (Super Bowl scale)?**
   - Pre-warm CDN, origin shield, static manifest variants, reduce personalization, dedicated transcode capacity, multi-CDN.
2. **How to reduce glass-to-glass latency to < 500ms?**
   - WebRTC end-to-end (WHIP/WHEP), edge ingest/transcode, CMAF chunked transfer encoding (CTE).
3. **How to implement co-streaming (multiple streamers, one output)?**
   - SFU mixes at ingest; MediaLive/Janus composites; single transcode pipeline; chat merged via streamId alias.
4. **How to handle streamer failover (OBS disconnect/reconnect)?**
   - Stream key rotation API; ingest node buffers 5s; DVR covers gap; viewer sees brief freeze.
5. **How to implement clip creation without re-transcoding?**
   - CMAF segments are independent; clip = manifest referencing existing segment range + new init segment.
6. **How to prevent stream key leakage?**
   - Short TTL playback tokens, IP allowlist, key rotation API, watermarking, DRM.
7. **How to scale chat to 100K concurrent chatters?**
   - Shard by `streamId#shardN`, increase shards dynamically, read merges last N from each shard, presence via Redis HyperLogLog.
8. **How to implement geo-blocking at scale?**
   - CloudFront geo restriction + Lambda@Edge token validation (geo claim in JWT) + WAF geo match.
9. **How to handle ad insertion (SSAI vs CSAI)?**
   - SSAI (server-side): MediaPackage + Lambda@Edge stitches ad manifests at SCTE-35 markers; CSAI: client requests VAST/VMAP.
10. **How to migrate from RTMP to WHIP/WHEP (WebRTC-HTTP)?**
    - Dual ingest support; MediaLive supports WHIP; gradual encoder migration; fallback to RTMP.

---

*Document Version: 1.0*  
*Generated: 2026-01-15*  
*Template: Generic_format.md v1.0*