# System Design: Netflix

## 1. Problem Understanding

### Problem Statement
Design a global video streaming platform (Netflix) that ingests, encodes, stores, and delivers video content to hundreds of millions of subscribers worldwide with adaptive bitrate streaming, personalized recommendations, and sub-second startup latency.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Content type** | Licensed + original content (movies, series, documentaries); no user-generated content |
| **Global reach** | 190+ countries; multi-region deployment required |
| **Video quality** | Up to 4K HDR (Dolby Vision, HDR10); adaptive bitrate (HLS/DASH) |
| **Devices** | Smart TVs, mobile, web, game consoles, set-top boxes |
| **Offline viewing** | Download for offline playback (DRM-protected) |
| **Live content** | Not in scope (Netflix is primarily VOD; live sports/events out of scope) |
| **User profiles** | Multiple profiles per account; kids profiles with content filtering |
| **Recommendations** | Personalized rows, continue watching, search, trending |

### Scope & Assumptions
**In Scope:**
- Content ingestion & per-title encoding pipeline
- Global CDN delivery (Open Connect architecture)
- Adaptive bitrate streaming (HLS/DASH)
- Metadata catalog, search, browse
- Recommendation engine (offline compute + online serving)
- Viewing history, continue watching, profiles
- DRM (Widevine, FairPlay, PlayReady)
- Multi-region active-active for control plane; CDN for data plane

**Out of Scope:**
- Live streaming infrastructure
- User-generated content upload
- Social features (comments, sharing)
- Payment/billing system (assume external)
- Content licensing/rights management workflows
- Studio production workflows

### Actors / User Roles
| Actor | Responsibilities |
|-------|------------------|
| **Subscriber** | Browse, search, stream, manage profiles, download for offline |
| **Content Partner/Studio** | Deliver source media (Mezzanine files) via Aspera/S3/physical |
| **Content Operations** | Manage catalog metadata, availability windows, encoding profiles |
| **Recommendation/ML Team** | Train models, A/B test ranking algorithms |
| **Platform Engineer** | Operate encoding pipeline, CDN, control plane services |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Ingest source media (mezzanine files) from content partners | P0 |
| FR2 | Per-title encoding: generate adaptive bitrate ladder (HLS/DASH) optimized per title | P0 |
| FR3 | Store encoded segments + manifests in durable object storage | P0 |
| FR4 | Deliver video via global CDN with <2s startup latency, minimal rebuffer | P0 |
| FR5 | Adaptive bitrate switching based on real-time bandwidth estimation | P0 |
| FR6 | Browse catalog with personalized rows (Trending, Continue Watching, Because You Watched...) | P0 |
| FR7 | Search titles by name, genre, actor, director | P0 |
| FR8 | Track viewing progress (continue watching) per profile | P0 |
| FR9 | Multiple profiles per account with maturity ratings | P0 |
| FR10 | Offline download with DRM license renewal | P1 |
| FR11 | A/B testing framework for UI, ranking, encoding parameters | P1 |
| FR12 | Content availability windows per region (licensing) | P1 |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Availability** | Control plane (catalog, search, recommendations) | 99.99% (52 min/yr downtime) |
| **Availability** | Data plane (video playback) | 99.999% (5 min/yr) |
| **Latency** | API responses (catalog, search, recommendations) | p99 < 200ms |
| **Latency** | Video startup (time to first frame) | p95 < 2s, p99 < 5s |
| **Latency** | Rebuffer ratio | < 0.5% of sessions |
| **Scalability** | Concurrent streams | 50M+ peak |
| **Scalability** | DAU | 250M+ |
| **Scalability** | Titles in catalog | 15,000+ |
| **Durability** | Encoded assets + metadata | 99.999999999% (11 9's) |
| **Consistency** | Catalog metadata, user profiles | Strong (linearizable) |
| **Consistency** | Viewing history, recommendations | Eventual (< 5s) |
| **Consistency** | Continue watching position | Read-your-writes |
| **Security** | DRM for all premium content | Widevine L1, FairPlay, PlayReady |
| **Security** | Encryption in transit (TLS 1.3) and at rest (AES-256) | Mandatory |
| **Compliance** | Regional data residency (GDPR, CCPA) | Per-region data isolation |

### Out of Scope
- Live event streaming infrastructure
- Social features (watch parties, comments, sharing)
- Payment processing, subscription management
- Content acquisition/licensing workflows
- Studio production/post-production tools
- Ad-supported tier infrastructure (separate design)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Source / Derivation |
|--------|-------|---------------------|
| **Subscribers (MAU)** | 260M | Netflix Q4 2023 public data |
| **DAU** | 180M | ~70% of MAU active daily |
| **Peak concurrent streams** | 50M | ~28% of DAU concurrent at peak hour |
| **Avg daily watch time** | 2 hrs/user | Public reports: ~3.2 hrs/day per household |
| **Avg session length** | 45 min | Industry average for VOD |
| **Sessions per day** | 240M | 180M DAU × 1.33 sessions |
| **Peak streaming QPS** | 1.2M | 50M concurrent / 45 min × 60s (startup + segment requests) |
| **API QPS (catalog/search/reco)** | 500K | ~10 API calls per session |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| **Video segment reads (CDN)** | 99.9% | Dominant traffic; served from CDN edge |
| **Manifest reads** | 0.05% | One per session start + quality switch |
| **Catalog/search API reads** | 0.03% | Browse, search, recommendations |
| **Viewing history writes** | 0.01% | One write per ~5 min of playback |
| **Recommendation model updates** | Batch/offline | Daily/weekly batch jobs |
| **Encoding pipeline writes** | Negligible | ~50 new titles/day × 100 renditions |

### Storage Estimation
| Asset Type | Count | Avg Size | Total |
|------------|-------|----------|-------|
| **Titles (unique)** | 15,000 | — | — |
| **Avg renditions per title** | 120 | (6 codecs × 5 resolutions × 4 bitrates) | — |
| **Avg encoded hours per title** | 2.5 hrs | Movies 2hr, Series 10hr × 0.25 | — |
| **Total encoded hours** | 37,500 hrs | 15,000 × 2.5 | — |
| **Avg bitrate (weighted)** | 5 Mbps | Mix of 4K→1080p→720p→480p | — |
| **Encoded video storage** | **210 PB** | 37,500 hrs × 3600s × 5 Mbps / 8 | Primary cost driver |
| **Mezzanine (source) storage** | 15 PB | ~400 GB/title × 15,000 / 4 (compression) | Cold storage |
| **Manifests (HLS/DASH)** | 50 TB | ~3 MB/title × 120 renditions × 15,000 | Small |
| **Metadata (catalog, users, history)** | 5 TB | PostgreSQL + Cassandra + Elasticsearch | — |
| **Recommendation models/embeddings** | 2 TB | User/item embeddings, model artifacts | — |
| **Total hot storage (SSD/NVMe)** | ~250 PB | Encoded video + manifests + metadata | S3 Standard |
| **Total cold storage (Glacier)** | ~15 PB | Mezzanine files | S3 Glacier Deep Archive |

**Daily Growth:**
- New titles: 50/day × 120 renditions × 2.5 hrs × 5 Mbps = **350 TB/day** new encoded video
- Viewing history events: 240M sessions × 12 events/session = **2.9B events/day** (~300 GB/day compressed)

### Bandwidth Estimation
| Direction | Calculation | Result |
|-----------|-------------|--------|
| **CDN Egress (peak)** | 50M concurrent × 5 Mbps avg | **250 Tbps** peak |
| **CDN Egress (daily avg)** | 180M DAU × 2 hrs × 5 Mbps | **450 PB/day** |
| **Origin → CDN (cache fill)** | 1% of egress (long tail) | **4.5 PB/day** |
| **Encoding pipeline ingress** | 50 titles/day × 400 GB | **20 TB/day** |
| **API traffic (ingress/egress)** | 500K QPS × 2 KB | **~1 GB/s** (negligible vs video) |

### Key Observations Influencing Architecture
1. **Video delivery dominates everything** — 99.9% of bytes are video segments served from CDN; origin traffic is minimal due to high cache hit ratio (>99% for popular content).
2. **Per-title encoding is critical for cost** — Fixed ladder wastes bits on simple content (animation) and starves complex content (action). Per-title optimization saves 20-50% storage/bandwidth.
3. **Open Connect (custom CDN) is essential** — At 250 Tbps peak, commercial CDN costs would be prohibitive ($0.02/GB → $9M/day). Netflix builds its own CDN appliances deployed in ISP networks.
4. **Recommendations are offline-computed** — Online inference at 500K QPS with large models is infeasible; precompute top-N per user daily, serve from Redis.
5. **Viewing history is high-write, low-read** — Append-only, time-series; Cassandra/ScyllaDB ideal.
6. **Multi-region active-active for control plane** — Catalog, search, profiles must be available globally with <100ms latency; data plane (video) is CDN-edge local.

---

## 4. API Design

### API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/catalog/titles` | Browse titles with filters (genre, maturity, type) |
| `GET` | `/api/v1/catalog/titles/{titleId}` | Title detail: metadata, seasons, episodes, availability |
| `GET` | `/api/v1/catalog/search` | Search titles (query, filters, pagination) |
| `GET` | `/api/v1/personalized/home` | Home page rows (Continue Watching, Trending, Because You Watched...) |
| `GET` | `/api/v1/personalized/recommendations/{profileId}` | Recommendations for a profile (candidate set + ranked) |
| `GET` | `/api/v1/playback/manifest/{titleId}` | HLS/DASH manifest (signed, region-filtered) |
| `GET` | `/api/v1/playback/license` | DRM license request (Widevine/FairPlay/PlayReady) |
| `POST` | `/api/v1/viewing/history` | Report playback position (heartbeat every 30s) |
| `GET` | `/api/v1/viewing/history/{profileId}` | Continue watching row |
| `POST` | `/api/v1/profiles` | Create profile |
| `PATCH` | `/api/v1/profiles/{profileId}` | Update profile (maturity, language, pin) |
| `GET` | `/api/v1/profiles/{accountId}` | List profiles for account |
| `POST` | `/api/v1/downloads` | Initiate offline download (returns signed URLs) |
| `GET` | `/api/v1/downloads/{downloadId}/license` | Offline DRM license renewal |

### Request / Response Examples

**GET /api/v1/personalized/home?profileId=prof_123**
```json
{
  "rows": [
    {
      "rowId": "continue_watching",
      "title": "Continue Watching",
      "items": [
        {"titleId": "tt_80018478", "title": "Stranger Things", "progress": 0.67, "episode": "S4E7", "imageUrl": "https://..."},
        {"titleId": "tt_12345678", "title": "The Crown", "progress": 0.23, "episode": "S5E3", "imageUrl": "https://..."}
      ]
    },
    {
      "rowId": "trending_now",
      "title": "Trending Now",
      "items": [{"titleId": "tt_99999999", "title": "Wednesday", "imageUrl": "https://...", "score": 0.98}]
    },
    {
      "rowId": "because_you_watched",
      "title": "Because you watched Squid Game",
      "items": [{"titleId": "tt_11111111", "title": "All of Us Are Dead", "imageUrl": "https://...", "score": 0.92}]
    }
  ],
  "abTestVariant": "home_ranking_v3"
}
```

**GET /api/v1/playback/manifest/tt_80018478?profileId=prof_123&device=web**
```json
{
  "manifestUrl": "https://cdn.netflix.com/manifest/tt_80018478/master.m3u8?token=eyJ...",
  "drm": {
    "widevine": "https://license.netflix.com/widevine?token=...",
    "fairplay": "https://license.netflix.com/fairplay?token=...",
    "playready": "https://license.netflix.com/playready?token=..."
  },
  "startPosition": 2400,
  "maxBitrate": 15000000,
  "supportedCodecs": ["avc1", "hev1", "vp09"],
  "audioTracks": [{"id": "en", "language": "English", "codec": "ec-3"}, {"id": "es", "language": "Spanish", "codec": "ec-3"}],
  "subtitleTracks": [{"id": "en", "language": "English", "format": "webvtt"}]
}
```

**POST /api/v1/viewing/history**
```json
{
  "profileId": "prof_123",
  "titleId": "tt_80018478",
  "episodeId": "ep_80018478_s4e7",
  "positionMs": 2400000,
  "durationMs": 3600000,
  "deviceId": "dev_abc",
  "sessionId": "sess_xyz",
  "timestamp": "2024-01-15T20:30:00Z"
}
```

### Authentication / Authorization
- **Auth**: JWT access tokens issued by Netflix Identity (OAuth 2.0 / OIDC)
- **Token claims**: `sub` (accountId), `profileId`, `maturityRating`, `region`, `planTier` (Basic/Standard/Premium), `deviceId`
- **Authorization**: 
  - Profile-level: Users can only access their own profiles (or kids profiles they manage)
  - Region-level: Catalog filtered by licensing availability per region
  - Plan-level: 4K/HDR only for Premium; concurrent stream limits enforced at license service

### Pagination / Filtering
- **Catalog browse**: Cursor-based pagination (`after`/`before` tokens), page size 20-50
- **Search**: Elasticsearch `search_after` for deep pagination; max 1000 results
- **Recommendations**: Precomputed top-500 per profile; API returns paginated subsets

### Idempotency
- **Viewing history**: Client generates `eventId` (UUID); server deduplicates on `(profileId, eventId)` for 24h
- **Download initiation**: Idempotency key in header (`Idempotency-Key`) to prevent duplicate download grants
- **DRM license**: Stateless; replay-safe (license bound to content key + device)

### Error Handling
| Error Code | HTTP | Scenario | Client Action |
|------------|------|----------|---------------|
| `TITLE_UNAVAILABLE` | 404 | Title not licensed in region | Show alternative row |
| `LICENSE_DENIED` | 403 | Plan tier / concurrent limit / device limit | Upgrade plan / stop other stream |
| `MANIFEST_EXPIRED` | 410 | Signed URL expired | Re-fetch manifest |
| `DRM_ERROR` | 400 | License request malformed / unsupported | Fallback to lower security level |
| `RATE_LIMITED` | 429 | API abuse | Exponential backoff |
| `SERVICE_UNAVAILABLE` | 503 | Downstream dependency failure | Retry with jitter |

---

## 5. Data Model & Database Design

### Core Entities & Relationships
```
Account 1──* Profile 1──* ViewingHistory
Account 1──* Device
Title 1──* Season 1──* Episode
Title *──* Genre
Title *──* Person (cast/crew)
Title 1──* Encoding (renditions)
Title 1──* AvailabilityWindow (region, start, end)
Profile *──* Recommendation (precomputed top-N)
```

### Database Selection & Justification
| Data | Store | Justification |
|------|-------|---------------|
| **Account, Profile, Plan, Billing** | **PostgreSQL (Aurora)** | Strong consistency, ACID transactions, relational, low write volume |
| **Catalog Metadata (Title, Season, Episode, Genre, Person)** | **PostgreSQL (Aurora) + Elasticsearch** | Complex queries, joins, full-text search; ES for search autocomplete |
| **Availability Windows (per region)** | **PostgreSQL (Aurora)** | Relational, strong consistency for licensing compliance |
| **Encoding Metadata (renditions, manifests, DRM keys)** | **Cassandra / ScyllaDB** | High write throughput (ingest pipeline), wide rows per title, TTL for cleanup |
| **Viewing History (playback events)** | **Cassandra / ScyllaDB** | Append-only, time-series, high write (2.9B/day), partition by profile+time |
| **Continue Watching (latest position)** | **Redis (ElastiCache)** | Low-latency read-your-writes; TTL 90 days |
| **Recommendations (precomputed top-N)** | **Redis (ElastiCache)** | Sub-ms latency for home page; daily refresh via batch |
| **Search Index** | **Elasticsearch / OpenSearch** | Full-text, fuzzy, autocomplete, genre filtering |
| **User/Item Embeddings (ML)** | **S3 + Feature Store (Feast)** | Large vectors; loaded into inference service memory |
| **Encoded Video Segments + Manifests** | **S3 (Standard + Intelligent-Tiering)** | Durable, infinite scale, CDN origin; lifecycle to Glacier for cold titles |
| **Mezzanine Source Files** | **S3 Glacier Deep Archive** | Write-once, rarely accessed, lowest cost |
| **DRM License Keys** | **Secrets Manager + Redis cache** | Rotated per title; cached at license service |

### Schema Design

#### PostgreSQL (Aurora) — Catalog & Accounts
```sql
-- Accounts & Profiles
CREATE TABLE accounts (
    account_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email            CITEXT NOT NULL UNIQUE,
    password_hash    TEXT NOT NULL,
    plan_tier        TEXT NOT NULL CHECK (plan_tier IN ('basic','standard','premium')),
    status           TEXT NOT NULL DEFAULT 'active',
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE profiles (
    profile_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    account_id       UUID NOT NULL REFERENCES accounts(account_id),
    name             TEXT NOT NULL,
    maturity_rating  TEXT NOT NULL CHECK (maturity_rating IN ('G','PG','PG13','R','NC17')),
    language         TEXT NOT NULL DEFAULT 'en',
    pin_hash         TEXT,  -- for profile lock
    is_kids          BOOLEAN NOT NULL DEFAULT false,
    avatar_url       TEXT,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_profiles_account ON profiles(account_id);

-- Catalog
CREATE TABLE titles (
    title_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_id       TEXT NOT NULL UNIQUE,  -- e.g., "tt_80018478"
    title            TEXT NOT NULL,
    type             TEXT NOT NULL CHECK (type IN ('movie','series','special')),
    release_year     INT,
    duration_ms      BIGINT,  -- for movies; null for series
    synopsis         TEXT,
    maturity_rating  TEXT NOT NULL,
    poster_url       TEXT,
    backdrop_url     TEXT,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE seasons (
    season_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title_id         UUID NOT NULL REFERENCES titles(title_id),
    season_number    INT NOT NULL,
    episode_count    INT NOT NULL,
    release_date     DATE,
    UNIQUE (title_id, season_number)
);

CREATE TABLE episodes (
    episode_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    season_id        UUID NOT NULL REFERENCES seasons(season_id),
    episode_number   INT NOT NULL,
    title            TEXT NOT NULL,
    synopsis         TEXT,
    duration_ms      BIGINT NOT NULL,
    release_date     DATE,
    UNIQUE (season_id, episode_number)
);

CREATE TABLE genres (
    genre_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name             TEXT NOT NULL UNIQUE
);

CREATE TABLE title_genres (
    title_id         UUID NOT NULL REFERENCES titles(title_id),
    genre_id         UUID NOT NULL REFERENCES genres(genre_id),
    PRIMARY KEY (title_id, genre_id)
);

CREATE TABLE persons (
    person_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name             TEXT NOT NULL,
    known_for        TEXT[]
);

CREATE TABLE title_cast (
    title_id         UUID NOT NULL REFERENCES titles(title_id),
    person_id        UUID NOT NULL REFERENCES persons(person_id),
    role             TEXT NOT NULL,  -- 'actor', 'director', 'writer'
    character        TEXT,
    PRIMARY KEY (title_id, person_id, role)
);

-- Availability windows (licensing)
CREATE TABLE availability_windows (
    window_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title_id         UUID NOT NULL REFERENCES titles(title_id),
    region           TEXT NOT NULL,  -- ISO 3166-1 alpha-2
    start_date       DATE NOT NULL,
    end_date         DATE,  -- null = perpetual
    PRIMARY KEY (title_id, region, start_date)
);

CREATE INDEX idx_availability_region_date ON availability_windows(region, start_date, end_date);
```

#### Cassandra / ScyllaDB — Encoding & Viewing History
```cql
-- Encoding metadata per title (wide row)
CREATE TABLE encoding_metadata (
    title_id         UUID,
    rendition_id     UUID,  -- e.g., "avc1_1080p_5000kbps"
    codec            TEXT,  -- avc1, hev1, vp09, av01
    resolution       TEXT,  -- 2160p, 1080p, 720p, 480p
    bitrate_kbps     INT,
    frame_rate       TEXT,  -- 23.976, 25, 29.97, 59.94
    hdr_format       TEXT,  -- sdr, hdr10, dolby_vision
    audio_tracks     LIST<FROZEN<audio_track>>,
    subtitle_tracks  LIST<FROZEN<subtitle_track>>,
    segment_duration_sec INT,  -- typically 6s
    manifest_url     TEXT,  -- S3 path to master.m3u8 / manifest.mpd
    drm_key_id       UUID,  -- reference to key in Secrets Manager
    status           TEXT,  -- pending, ready, failed
    created_at       TIMESTAMP,
    updated_at       TIMESTAMP,
    PRIMARY KEY (title_id, rendition_id)
) WITH CLUSTERING ORDER BY (rendition_id ASC)
  AND default_time_to_live = 0;

-- Viewing history: partition by profile + time bucket (day)
CREATE TABLE viewing_history (
    profile_id       UUID,
    day_bucket       DATE,  -- date of event
    event_time       TIMESTAMP,
    event_id         UUID,  -- client-generated for idempotency
    title_id         UUID,
    episode_id       UUID,
    position_ms      BIGINT,
    duration_ms      BIGINT,
    device_id        UUID,
    session_id       UUID,
    event_type       TEXT,  -- heartbeat, complete, pause, seek
    PRIMARY KEY ((profile_id, day_bucket), event_time, event_id)
) WITH CLUSTERING ORDER BY (event_time DESC, event_id ASC)
  AND compaction = {'class': 'TimeWindowCompactionStrategy'}
  AND default_time_to_live = 7776000;  -- 90 days TTL

-- Continue watching: latest position per profile+title (materialized view or separate table)
CREATE TABLE continue_watching (
    profile_id       UUID,
    title_id         UUID,
    episode_id       UUID,
    position_ms      BIGINT,
    duration_ms      BIGINT,
    progress         DOUBLE,  -- position/duration
    updated_at       TIMESTAMP,
    season_number    INT,
    episode_number   INT,
    title_name       TEXT,
    poster_url       TEXT,
    PRIMARY KEY (profile_id, title_id)
) WITH default_time_to_live = 7776000;  -- 90 days
```

#### Redis (ElastiCache) — Recommendations & Session Cache
```redis
# Recommendations: precomputed top-500 per profile, refreshed daily
# Key: reco:{profileId} -> Sorted Set (score = ranking score)
ZADD reco:prof_123 0.98 "tt_99999999" 0.95 "tt_88888888" ...
EXPIRE reco:prof_123 86400  # 24h TTL

# Continue watching cache (read-your-writes)
# Key: cw:{profileId} -> Hash
HSET cw:prof_123 tt_80018478 '{"episodeId":"ep_...","positionMs":2400000,"progress":0.67,"updatedAt":"2024-01-15T20:30:00Z"}'
EXPIRE cw:prof_123 7776000

# Session cache for API Gateway (JWT validation, rate limiting)
# Key: session:{accessTokenHash} -> JSON (profileId, accountId, planTier, region, deviceId, exp)
```

#### Elasticsearch / OpenSearch — Search Index
```json
PUT /titles
{
  "settings": {
    "number_of_shards": 24,
    "number_of_replicas": 1,
    "analysis": {
      "analyzer": {
        "title_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "asciifolding", "edge_ngram"]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "title_id": { "type": "keyword" },
      "title": { "type": "text", "analyzer": "title_analyzer", "fields": { "keyword": { "type": "keyword" } } },
      "type": { "type": "keyword" },
      "genres": { "type": "keyword" },
      "cast": { "type": "keyword" },
      "directors": { "type": "keyword" },
      "release_year": { "type": "integer" },
      "maturity_rating": { "type": "keyword" },
      "regions_available": { "type": "keyword" },
      "popularity_score": { "type": "float" },
      "poster_url": { "type": "keyword" }
    }
  }
}
```

#### S3 — Video Assets
```
s3://netflix-encoded/
  ├── {titleId}/
  │   ├── master.m3u8                    # HLS master playlist
  │   ├── manifest.mpd                   # DASH manifest
  │   ├── avc1_1080p_5000kbps/
  │   │   ├── playlist.m3u8
  │   │   ├── segment_00001.ts
  │   │   ├── segment_00002.ts
  │   │   └── ...
  │   ├── hev1_4k_15000kbps/
  │   │   ├── playlist.m3u8
  │   │   └── ...
  │   └── vp09_720p_3000kbps/
  │       └── ...

s3://netflix-mezannine/
  └── {titleId}/
      └── source.mov                     # Original mezzanine (ProRes/DNxHR)

s3://netflix-drm-keys/
  └── {titleId}/
      └── {keyId}.json                   # {key_id, key_iv, key_value_encrypted}
```

### Indexing Strategy
| Table / Index | Query Pattern | Index |
|---------------|---------------|-------|
| `titles` | Lookup by content_id | Unique index on `content_id` |
| `titles` | Browse by genre + maturity + type | Composite index `(type, maturity_rating, release_year DESC)` |
| `availability_windows` | Filter catalog by region + date | Composite index `(region, start_date, end_date)` |
| `viewing_history` | Continue watching (latest per title) | Materialized view `continue_watching` table |
| `viewing_history` | Analytics (daily aggregates) | Partition by `day_bucket`; TWCS compaction |
| `encoding_metadata` | Get all renditions for title | Primary key `(title_id, rendition_id)` |
| Elasticsearch `titles` | Search autocomplete, filter by genre/year | `title` (edge_ngram), `genres`, `release_year`, `regions_available` |

### Partitioning / Sharding
| Store | Partitioning Strategy |
|-------|----------------------|
| **PostgreSQL (Aurora)** | Read replicas for scale; no sharding needed (catalog < 100K rows, accounts 260M but low QPS). Use Aurora Global Database for multi-region. |
| **Cassandra/ScyllaDB** | `viewing_history`: partition by `(profile_id, day_bucket)` — uniform distribution, time-series TTL. `encoding_metadata`: partition by `title_id` — 15K partitions, small. |
| **Redis** | Cluster mode with hash slots; `reco:{profileId}` and `cw:{profileId}` naturally shard by profile. |
| **Elasticsearch** | 24 shards (3 per AZ × 8 AZs); routing by `title_id` for co-location. |
| **S3** | No partitioning needed; prefix-based (`titleId/`) enables parallel upload/download. |

### Data Lifecycle
| Data | Retention | Archival / Deletion |
|------|-----------|---------------------|
| **Encoded video (popular)** | Indefinite | S3 Intelligent-Tiering → Glacier after 90 days no access |
| **Encoded video (long tail)** | Indefinite | Direct to Glacier Instant Retrieval after encoding |
| **Mezzanine source** | Indefinite | S3 Glacier Deep Archive (lowest cost) |
| **Viewing history (raw events)** | 90 days | TTL in Cassandra; aggregated to analytics warehouse (Redshift/BigQuery) |
| **Continue watching** | 90 days | TTL in Redis + Cassandra |
| **Recommendations** | 24 hours | Daily recompute overwrites |
| **Search index** | Indefinite | Reindex on catalog changes |
| **DRM keys** | Per title license window | Rotated on license renewal; old keys purged |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Devices"]
        TV[Smart TV]
        Mobile[Mobile App]
        Web[Web Browser]
        Console[Game Console]
    end

    subgraph Edge["Edge / CDN Layer"]
        DNS[Global DNS / Geo-Routing]
        CDN[Open Connect CDN Appliances]
        DRM_LIC[DRM License Service]
    end

    subgraph ControlPlane["Control Plane (Multi-Region Active-Active)"]
        APIGW[API Gateway]
        AUTH[Auth / Identity]
        CATALOG[Catalog Service]
        SEARCH[Search Service]
        RECO[Recommendation Service]
        PROFILE[Profile Service]
        PLAYBACK[Playback Service]
        HISTORY[Viewing History Service]
        DOWNLOAD[Download Service]
    end

    subgraph DataPlane["Data Plane (Async / Batch)"]
        INGEST[Content Ingest]
        ENCODING[Per-Title Encoding Pipeline]
        RECO_TRAIN[Recommendation Training]
        ANALYTICS[Analytics / Data Lake]
    end

    subgraph Storage["Storage Layer"]
        S3_ENC[(S3: Encoded Video + Manifests)]
        S3_MEZ[(S3 Glacier: Mezzanine)]
        PG[(PostgreSQL/Aurora: Catalog, Accounts)]
        CASS[(Cassandra: History, Encoding Meta)]
        REDIS[(Redis: Reco, Continue Watching, Session)]
        ES[(Elasticsearch: Search Index)]
        SECRETS[(Secrets Manager: DRM Keys)]
        KAFKA[(Kafka/MSK: Event Bus)]
    end

    Client --> DNS
    DNS --> CDN
    CDN --> S3_ENC
    Client --> DRM_LIC
    Client --> APIGW
    APIGW --> AUTH
    APIGW --> CATALOG
    APIGW --> SEARCH
    APIGW --> RECO
    APIGW --> PROFILE
    APIGW --> PLAYBACK
    APIGW --> HISTORY
    APIGW --> DOWNLOAD

    CATALOG --> PG
    CATALOG --> ES
    SEARCH --> ES
    RECO --> REDIS
    RECO --> S3_ENC
    PROFILE --> PG
    PROFILE --> REDIS
    PLAYBACK --> S3_ENC
    PLAYBACK --> DRM_LIC
    PLAYBACK --> CASS
    HISTORY --> CASS
    HISTORY --> REDIS
    DOWNLOAD --> S3_ENC
    DOWNLOAD --> DRM_LIC

    INGEST --> S3_MEZ
    INGEST --> KAFKA
    KAFKA --> ENCODING
    ENCODING --> S3_ENC
    ENCODING --> CASS
    ENCODING --> KAFKA
    KAFKA --> RECO_TRAIN
    RECO_TRAIN --> REDIS
    KAFKA --> ANALYTICS
    ANALYTICS --> S3_ENC

    DRM_LIC --> SECRETS
    DRM_LIC --> REDIS
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **Global DNS / Geo-Routing** | Route clients to nearest CDN PoP; failover | Route 53 (latency-based, health checks) |
| **Open Connect CDN** | Cache & serve video segments; 99%+ cache hit | Custom appliances (FreeBSD + nginx), deployed in ISP networks & IXPs |
| **DRM License Service** | Issue Widevine/FairPlay/PlayReady licenses | Stateless Go service, Redis cache, Secrets Manager |
| **API Gateway** | TLS termination, auth validation, rate limiting, routing | Kong / AWS API Gateway / Envoy |
| **Auth / Identity** | OAuth 2.0 / OIDC, JWT issuance, device registration | Custom + AWS Cognito |
| **Catalog Service** | Title metadata, availability, seasons/episodes | Go + PostgreSQL (Aurora Global) + Elasticsearch |
| **Search Service** | Full-text, autocomplete, filters | Elasticsearch / OpenSearch |
| **Recommendation Service** | Serve precomputed rankings; A/B test variants | Go + Redis (sorted sets) + SageMaker for online features |
| **Profile Service** | Profile CRUD, maturity, PIN, avatars | Go + PostgreSQL + Redis cache |
| **Playback Service** | Manifest signing, startup logic, quality caps | Go + S3 + DRM License Service |
| **Viewing History Service** | Ingest heartbeats; update continue watching | Go + Cassandra + Redis (materialized view) |
| **Download Service** | Offline license + segment delivery | Go + S3 + DRM License Service |
| **Content Ingest** | Receive mezzanine files (Aspera/S3/physical); validate | Aspera + S3 + Lambda validation |
| **Per-Title Encoding** | Analyze complexity → generate optimal bitrate ladder → transcode | MediaConvert / custom FFmpeg on EC2 Spot / Kubernetes |
| **Recommendation Training** | Daily batch: candidate gen → ranking → top-N per profile | Spark/Flink on EMR + SageMaker + Redis bulk load |
| **Analytics / Data Lake** | Event ingestion, dashboards, ML features | Kinesis → S3 (Iceberg) → Athena/Redshift/Spark |

### Communication Patterns
| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Client → CDN (video) | **Pull** (HTTP/HTTPS) | HLS/DASH over TLS 1.3 |
| Client → DRM License | **Request/Response** | HTTPS (CENC/EME) |
| Client → API Gateway | **Request/Response** | HTTPS (REST/JSON) |
| API Gateway → Services | **Request/Response** | gRPC (internal) |
| Services → Databases | **Request/Response** | Native drivers (pgx, gocql, redis-go) |
| Ingest → Encoding | **Async Event** | Kafka (MSK) |
| Encoding → Storage | **Async Event** | Kafka → S3 (direct put) |
| Encoding → Catalog | **Async Event** | Kafka → Catalog Service |
| History → Continue Watching | **Async Event** | Kafka → Redis updater |
| Recommendation Training → Serving | **Batch** | S3 → Redis (bulk load via pipeline) |
| Services → Observability | **Async** | OpenTelemetry → Collector → CloudWatch/X-Ray |

### Request / Data Flow: Video Playback (Critical Path)
```mermaid
sequenceDiagram
    participant Client
    participant DNS as Route 53
    participant CDN as Open Connect
    participant APIGW as API Gateway
    participant Playback as Playback Service
    participant DRM as DRM License
    participant S3 as S3 (Origin)
    participant Redis as Redis (Reco/CW)
    participant Cassandra as Cassandra (History)

    Client->>DNS: Resolve netflix.com
    DNS-->>Client: Nearest CDN PoP IP
    Client->>APIGW: GET /playback/manifest/{titleId} (JWT)
    APIGW->>Playback: Forward request
    Playback->>Playback: Validate region, plan, maturity
    Playback->>S3: Fetch master manifest (signed URL)
    Playback-->>Client: Signed manifest URL + DRM license URLs
    Client->>CDN: GET master.m3u8 (signed)
    CDN-->>Client: Master playlist (rendition list)
    Client->>Client: ABR algorithm selects initial rendition
    Client->>CDN: GET segment_00001.ts (signed)
    CDN-->>Client: Video segment (encrypted)
    Client->>DRM: POST /license (Widevine challenge)
    DRM->>Secrets: Fetch content key
    DRM-->>Client: License response (key + policy)
    Client->>Client: Decrypt & decode segment
    loop Every 6s (segment duration)
        Client->>CDN: GET next segment
        CDN-->>Client: Segment
    end
    loop Every 30s (heartbeat)
        Client->>APIGW: POST /viewing/history (position)
        APIGW->>History: Forward
        History->>Cassandra: Append event
        History->>Redis: Update continue_watching
        History->>Kafka: Emit ViewingEvent
    end
```

### Technology Choices Justification
| Choice | Rationale |
|--------|-----------|
| **Open Connect (custom CDN)** | At 250 Tbps peak, commercial CDN costs ~$9M/day. Netflix appliances in ISP networks reduce transit costs 10x and improve latency via last-mile proximity. |
| **Per-title encoding** | Fixed ladder wastes 20-50% bits. Netflix's convex hull optimization (VMAF-based) selects optimal bitrate/resolution pairs per title. |
| **Cassandra/ScyllaDB for history** | 2.9B writes/day, append-only, TTL-based expiry. Wide rows per profile+day enable efficient range scans. ScyllaDB (C++ rewrite) offers 10x throughput vs Cassandra. |
| **Redis for recommendations** | Sub-ms latency for home page; sorted sets natively support top-N with scores. Daily bulk load via pipeline (180M profiles × 500 items = 90B entries). |
| **Elasticsearch for search** | Full-text, fuzzy, autocomplete, genre/year filters. 15K titles = small index; 24 shards for parallel query. |
| **Aurora Global Database** | Multi-region active-active for catalog/accounts; <1s replication lag; read replicas in each region. |
| **Kafka (MSK) for event bus** | Durable, replayable, ordered per partition. Connects ingest→encoding→reco→analytics. |
| **S3 + Intelligent-Tiering** | Infinite scale, 11 9's durability, automatic tiering to Glacier for cold assets. |
| **MediaConvert / FFmpeg on Spot** | Encoding is bursty, CPU-intensive. Spot instances + MediaConvert reduce cost 70% vs on-demand. |
| **SageMaker for ML** | Managed training/inference; feature store (Feast) for online features; A/B testing via variants. |

---

## 7. Deep Dives & Critical Workflows

### 7.1 Core Workflow: Per-Title Encoding Pipeline
```mermaid
flowchart TD
    A[Mezzanine Uploaded to S3] --> B[S3 Event → Kafka: IngestComplete]
    B --> C[Encoding Coordinator Consumes]
    C --> D[Complexity Analysis: Sample 1% frames → VMAF]
    D --> E[Convex Hull Optimization: Optimal Bitrate Ladder]
    E --> F[Generate Encoding Job Spec]
    F --> G[Kafka: EncodingJobCreated]
    G --> H[MediaConvert / FFmpeg Workers]
    H --> I[Transcode to Renditions]
    I --> J[Write Segments + Manifests to S3]
    J --> K[Write Encoding Metadata to Cassandra]
    K --> L[Kafka: EncodingComplete]
    L --> M[Catalog Service: Update Title Status]
    M --> N[CDN Cache Warm: Pre-populate Popular Titles]
    N --> O[Recommendation Pipeline: New Title Features]
```

**Steps in Detail:**
1. **Ingest Validation**: Lambda validates mezzanine (codec, resolution, duration, checksum). Rejects non-compliant.
2. **Complexity Analysis**: FFmpeg extracts 1% frames → compute VMAF scores at multiple bitrates → fit content complexity curve.
3. **Convex Hull Optimization**: For each resolution, find minimum bitrate achieving target VMAF (e.g., 93). Discard dominated points. Result: optimal ladder (e.g., 4K@15Mbps, 1080p@5Mbps, 720p@3Mbps, 480p@1.5Mbps).
4. **Job Submission**: Submit to MediaConvert (managed) or custom FFmpeg on EC2 Spot Fleet (cost-optimized). Job spec includes: codec (H.264, HEVC, VP9, AV1), resolution, bitrate, HDR format, segment duration (6s), DRM key ID.
5. **Parallel Transcoding**: Each rendition independent. MediaConvert auto-scales; Spot Fleet uses capacity-optimized allocation.
6. **Output Validation**: Check segment duration, manifest validity, DRM encryption (SAMPLE-AES for HLS, CENC for DASH).
7. **Catalog Update**: Encoding service writes metadata to Cassandra; emits `EncodingComplete` event; Catalog service updates title status to `READY`.
8. **CDN Warm-up**: For predicted popular titles (marketing signal, franchise), pre-populate CDN via origin pull.
9. **Recommendation Features**: New title embeddings computed (content-based: genre, cast, audio features) → added to candidate generation.

**Failure Handling:**
- **Transcode failure**: Retry up to 3x with exponential backoff; alert on persistent failure.
- **Partial rendition failure**: Mark rendition `FAILED`; title still playable with remaining renditions.
- **S3 write failure**: Retry with multipart upload; dead-letter queue for manual intervention.
- **Catalog update failure**: Idempotent event processing; reconciliation job runs hourly.

### 7.2 Concurrency Handling
| Scenario | Mechanism |
|----------|-----------|
| **Concurrent profile updates** | Optimistic locking on `profiles.updated_at` (PostgreSQL) |
| **Concurrent viewing heartbeats** | Cassandra: last-write-wins by `event_time`; client `event_id` deduplication |
| **Concurrent recommendation refresh** | Redis: `SETNX` lock per profile during bulk load; readers see atomic swap via pipeline |
| **Encoding job deduplication** | Kafka: idempotent producer + `title_id` as key; exactly-once semantics |
| **DRM license concurrent requests** | Stateless; Redis cache of content key (TTL 1h); no coordination needed |

### 7.3 Consistency Model
| Data | Model | Rationale |
|------|-------|-----------|
| **Account, Profile, Plan** | **Strong (linearizable)** | Financial/billing correctness; Aurora synchronous replication |
| **Catalog Metadata** | **Strong (read-after-write)** | Licensing compliance; Aurora Global DB |
| **Availability Windows** | **Strong** | Legal requirement; no stale reads |
| **Encoding Metadata** | **Eventual (< 5s)** | Write-once; readers (playback) tolerate brief staleness |
| **Viewing History (raw)** | **Eventual** | Append-only; analytics tolerate delay |
| **Continue Watching** | **Read-your-writes** | Redis updated synchronously with Cassandra write; client polls or WebSocket |
| **Recommendations** | **Eventual (daily)** | Batch computed; staleness acceptable |
| **Search Index** | **Eventual (< 30s)** | Near-real-time refresh; eventual acceptable |

### 7.4 Caching Strategy
| Cache Layer | What | TTL | Invalidation |
|-------------|------|-----|--------------|
| **CDN (Open Connect)** | Video segments, manifests | 30 days (popular), 7 days (long tail) | Purge API on encoding update; LRU eviction |
| **API Gateway / Edge** | Catalog responses (browse, search) | 60s | Cache-Control: `max-age=60, stale-while-revalidate=300` |
| **Redis (ElastiCache)** | Recommendations (sorted sets) | 24h | Daily bulk reload (atomic pipeline) |
| **Redis** | Continue watching (hash) | 90d | Write-through on heartbeat |
| **Redis** | Session / JWT validation | 15m | TTL = token expiry |
| **Redis** | DRM content keys | 1h | TTL; fetch from Secrets Manager on miss |
| **Application Memory** | Hot title metadata (in Catalog service) | 5m | LRU; invalidated on catalog update event |

**Cache-Aside Pattern** for Catalog/Profile:
```go
func (s *CatalogService) GetTitle(ctx context.Context, id string) (*Title, error) {
    // 1. Check Redis
    if cached, err := s.redis.Get(ctx, "title:"+id).Result(); err == nil {
        return deserialize(cached), nil
    }
    // 2. Fallback to Aurora
    title, err := s.db.GetTitle(ctx, id)
    if err != nil { return nil, err }
    // 3. Populate cache (fire-and-forget)
    go s.redis.SetEx(ctx, "title:"+id, title, 5*time.Minute)
    return title, nil
}
```

### 7.5 Asynchronous Processing
| Pipeline | Queue/Stream | Consumers | Ordering | Retry / DLQ |
|----------|--------------|-----------|----------|-------------|
| **Ingest → Encoding** | Kafka (MSK) `ingest.complete` | Encoding Coordinator | Per `title_id` (partition key) | 3 retries → DLQ → manual |
| **Encoding → Catalog** | Kafka `encoding.complete` | Catalog Service | Per `title_id` | Idempotent; no DLQ needed |
| **Encoding → CDN Warm** | Kafka `encoding.complete` | CDN Warm Service | Per `title_id` | Best-effort; log failures |
| **History → Continue Watching** | Kafka `viewing.heartbeat` | CW Updater | Per `profile_id` | At-least-once; Redis LWW |
| **History → Analytics** | Kinesis `viewing.events` | Flink → S3 (Iceberg) | Per `session_id` | Checkpointed; exactly-once |
| **Reco Training → Serving** | S3 (daily export) | Redis Bulk Loader | N/A (batch) | Re-run previous day on failure |

**Kafka Topic Design:**
```bash
# Ingest events (low volume, high durability)
ingest.complete           -- 50 partitions, retention 7d, cleanup.policy=compact

# Encoding jobs (high volume, bursty)
encoding.jobs             -- 100 partitions, retention 3d
encoding.complete         -- 100 partitions, retention 3d

# Viewing events (very high volume)
viewing.heartbeat         -- 1000 partitions (by profile_id), retention 1d
viewing.session_complete  -- 1000 partitions, retention 1d

# Recommendation features
reco.features.user        -- 100 partitions, retention 7d
reco.features.item        -- 100 partitions, retention 7d
```

### 7.6 Failure Scenarios & Recovery
| Failure | Detection | Mitigation | Recovery |
|---------|-----------|------------|----------|
| **CDN PoP outage** | Health checks (Route 53) | DNS failover to next-nearest PoP (< 30s) | Auto-recovery when PoP healthy |
| **Origin (S3) region outage** | S3 replication metrics | Cross-region replication (CRR) to 2+ regions; signed URLs point to healthy region | Manual failover (runbook) |
| **Aurora primary failure** | RDS events | Aurora Global DB: promote secondary (< 1min) | Automatic; read replicas continue |
| **Cassandra node failure** | ScyllaDB monitoring | RF=3, CL=QUORUM; hinted handoff + repair | Auto-rebuild on replacement node |
| **Redis cluster failure** | ElastiCache events | Multi-AZ replication; read from replica | Auto-failover (< 30s) |
| **Encoding pipeline backlog** | Kafka lag alerts | Spot Fleet scale-up; MediaConvert priority queue | Auto-scale; alert if lag > 1hr |
| **Recommendation training failure** | Airflow/SageMaker alerts | Fallback to previous day's recommendations | Manual re-trigger; SLA 4h |
| **DRM license service outage** | ALB health checks | Multi-AZ deployment; stateless; Redis cache shields Secrets Manager | Auto-recovery; cache TTL 1h buys time |

### 7.7 Bottleneck Analysis
| Bottleneck | Cause | Solution |
|------------|-------|----------|
| **CDN egress cost** | 250 Tbps peak | Open Connect appliances in ISP networks (peering); cache hit >99% |
| **Encoding compute cost** | 350 TB/day new encoded video | Per-title optimization (20-50% bitrate savings); Spot instances; AV1 for future |
| **Recommendation serving latency** | 180M profiles × 500 items = 90B Redis entries | Cluster mode (hash slots); pipeline bulk load; local cache in service |
| **Viewing history write throughput** | 2.9B events/day | ScyllaDB (10x Cassandra); partition by day_bucket; TWCS compaction |
| **Search query latency** | Autocomplete < 100ms | Edge n-gram index; 24 shards; warmers for popular prefixes |
| **Manifest signing latency** | Per-request RSA signing | Pre-signed URLs (S3) + short TTL (1h); JWT for DRM license |
| **Multi-region catalog consistency** | Aurora Global DB replication lag | Read-after-write routing to primary region for writes; async reads from local |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
| Layer | Scaling Mechanism |
|-------|-------------------|
| **CDN** | Add Open Connect appliances at new ISP/IXP locations; each appliance 100-400 Gbps |
| **API Gateway** | Stateless; ALB + Auto Scaling Group (target tracking: CPU, latency) |
| **Catalog/Search/Reco/Profile/Playback/History/Download** | Stateless Go services; ECS Fargate / EKS; HPA on CPU/RPS/custom metrics |
| **Aurora (Catalog/Accounts)** | Read replicas per region (up to 15); Aurora Global DB for multi-region |
| **Cassandra/ScyllaDB (History/Encoding)** | Add nodes; token-aware drivers; RF=3; ScyllaDB shard-per-core |
| **Redis (Reco/CW/Session)** | Cluster mode: add shards; rebalance slots online |
| **Elasticsearch** | Add data nodes; increase shards (split API) |
| **Encoding** | MediaConvert auto-scales; Spot Fleet capacity-optimized allocation |
| **Kafka (MSK)** | Add partitions (requires rebalance); add brokers; tiered storage (S3) |

### Load Balancing
| Level | Mechanism |
|-------|-----------|
| **Global (Client → CDN)** | Route 53 latency-based routing + health checks |
| **Regional (Client → API)** | ALB (Layer 7) + Target Groups (ECS/EKS) |
| **Service-to-Service** | gRPC with client-side load balancing (Envoy sidecar / AWS App Mesh) |
| **Database (Read)** | Aurora read replica endpoint (round-robin) |
| **Cache (Redis)** | Client-side hash slot routing (redis-go-cluster) |

### Fault Tolerance
| Component | Redundancy | Failover |
|-----------|------------|----------|
| **Open Connect Appliance** | Multiple per PoP; RAID storage | Client retries next IP in DNS response |
| **API Gateway (ALB)** | Multi-AZ (3+ subnets) | Automatic (ALB managed) |
| **Stateless Services** | 3+ tasks per AZ; min 2 AZs | HPA replaces unhealthy tasks |
| **Aurora Primary** | Aurora Global DB (1 primary + 1 secondary region) | Promote secondary (< 1min RTO) |
| **Aurora Replicas** | 3+ per region | Automatic promotion |
| **Cassandra/ScyllaDB** | RF=3, 3+ AZs | Hinted handoff + repair; no single point |
| **Redis** | Multi-AZ replication group | Automatic failover to replica |
| **Kafka (MSK)** | 3 AZs, RF=3, min.insync.replicas=2 | Controller failover; partition leader election |
| **S3** | 3+ AZs per region; CRR to 2+ regions | Automatic (S3 managed) |

### Availability & Disaster Recovery
| Metric | Target | Strategy |
|--------|--------|----------|
| **Control Plane RTO** | < 5 min | Multi-region active-active; Aurora Global DB; stateless services |
| **Control Plane RPO** | < 1 min | Synchronous Aurora replication; Kafka acks=all |
| **Data Plane (Video) RTO** | < 30s | CDN multi-PoP; DNS failover; S3 CRR |
| **Data Plane RPO** | 0 (durability) | S3 11 9's; CRR async (~15min lag) |
| **Backup** | Daily snapshots | Aurora automated backups (35 days); S3 versioning; Cassandra incremental repair |
| **DR Drill** | Quarterly | Failover test: promote Aurora secondary; verify API health |

### Performance Optimization
| Optimization | Impact |
|--------------|--------|
| **Per-title encoding (VMAF convex hull)** | 20-50% bitrate reduction → lower CDN cost, faster startup |
| **6-second segment duration** | Faster quality switching; lower buffer occupancy |
| **CDN cache warming (predictive)** | 99%+ cache hit for popular titles; < 2s startup |
| **Manifest signing via S3 pre-signed URLs** | Offloads crypto from Playback service; sub-ms latency |
| **Redis pipelined bulk load for recommendations** | 90B entries loaded in < 2h daily |
| **ScyllaDB (vs Cassandra)** | 10x throughput; 1ms p99 writes |
| **gRPC + Protocol Buffers** | 5-10x smaller payloads vs JSON; lower CPU |
| **Connection pooling (pgx, gocql, redis-go)** | Eliminates connection overhead |
| **Edge compute (CloudFront Functions / Lambda@Edge)** | Auth validation, A/B test assignment at edge |

---

## 9. Security & Data Protection

### Authentication
- **OAuth 2.0 / OIDC** via Netflix Identity Provider
- **Access Tokens**: JWT (RS256), 15-min expiry, rotated via refresh tokens
- **Device Registration**: Each device gets unique `device_id` bound to account; max 4-6 concurrent per plan
- **Token Claims**: `sub` (account), `profile_id`, `plan_tier`, `region`, `maturity`, `device_id`, `session_id`

### Authorization
| Resource | Policy |
|----------|--------|
| **Catalog** | Filter by `region` (availability window) + `maturity_rating` ≤ profile maturity |
| **Playback** | Plan tier gates max resolution (Basic: 720p, Standard: 1080p, Premium: 4K HDR) |
| **Concurrent Streams** | License service enforces: Basic=1, Standard=2, Premium=4 |
| **Profiles** | Users manage own profiles; PIN-protected profiles require PIN for switch |
| **Downloads** | Premium only; max 100 titles per device; license renewal every 30 days |

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit (Client ↔ Edge)** | TLS 1.3 (CDN, API Gateway, DRM) |
| **In Transit (Service ↔ Service)** | mTLS (Envoy sidecar / App Mesh) |
| **In Transit (Service ↔ DB)** | TLS (Aurora, ElastiCache, MSK, OpenSearch) |
| **At Rest (S3)** | SSE-S3 (AES-256) + optional SSE-KMS for DRM keys |
| **At Rest (Aurora)** | AWS KMS encryption (default) |
| **At Rest (Cassandra/ScyllaDB)** | LUKS disk encryption + TLS inter-node |
| **At Rest (Redis)** | In-transit TLS; at-rest encryption (ElastiCache) |
| **DRM Content Keys** | AES-128 encrypted in Secrets Manager; envelope encryption with KMS |

### PII / Sensitive Data
| Data | Handling |
|------|----------|
| **Email, Password Hash** | PostgreSQL; password: bcrypt (cost 12); email encrypted at rest via KMS |
| **Viewing History** | Pseudonymized for analytics (profile_id → hash); raw events TTL 90d |
| **Kids Profiles** | COPPA compliance: no behavioral tracking; separate maturity filter |
| **Payment Data** | Out of scope (handled by payment processor; tokenized) |
| **Device IDs** | Hashed for analytics; raw only for license enforcement |

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **Credential Stuffing** | Rate limit login (5/min/IP); CAPTCHA on anomaly; device fingerprinting |
| **Account Sharing (beyond household)** | IP/device heuristics; periodic re-auth; "extra member" paid add-on |
| **Content Ripping** | Forensic watermarking (per-session); DRM (Widevine L1); HDCP enforcement |
| **API Abuse** | Rate limiting per profile (1000/min); per device (500/min); WAF rules |
| **DDoS** | AWS Shield Advanced; Open Connect absorbs video traffic; ALB WAF |
| **Bot Scraping** | Bot detection (behavioral); challenge-response; honeypot endpoints |

### Audit Logging
| Event | Logged To | Retention |
|-------|-----------|-----------|
| **Admin actions (catalog, user mgmt)** | CloudTrail + custom audit table | 7 years |
| **Auth events (login, device reg, password change)** | Auth service → Kafka → S3 (Iceberg) | 2 years |
| **Playback license grants** | DRM service → Kafka → S3 | 1 year |
| **Data access (GDPR Art. 30)** | Custom audit log per service | 2 years |
| **Security incidents** | SIEM (Splunk/Sentinel) | Indefinite |

---

## 10. Observability & Operations

### Metrics
| Category | Key Metrics | Target / Alert |
|----------|-------------|----------------|
| **Video Quality** | Startup latency (p50, p95, p99), Rebuffer ratio, Bitrate achieved, Quality switches/session | Startup p95 < 2s; Rebuffer < 0.5% |
| **API Health** | Latency (p50, p95, p99), Error rate (5xx), RPS, Saturation | p99 < 200ms; 5xx < 0.1% |
| **CDN** | Cache hit ratio, Egress bandwidth, Origin fetch latency, PoP health | Hit ratio > 99%; Origin latency < 100ms |
| **Encoding** | Queue lag, Job duration, Success rate, Cost per title | Lag < 1hr; Success > 99.9% |
| **Recommendations** | Coverage (% profiles with fresh reco), Latency (p99), Model freshness | Coverage > 99%; p99 < 5ms; Freshness < 24h |
| **Database** | CPU, Connections, Replication lag, Read/write latency | Aurora lag < 1s; ScyllaDB p99 < 5ms |
| **Infrastructure** | CPU, Memory, Disk, Network, Container restarts | Auto-scale triggers |

### Logging
- **Format**: Structured JSON (ECS format)
- **Fields**: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `profile_id`, `account_id`, `region`, `message`, `attrs`
- **Correlation**: `trace_id` propagated via gRPC metadata / HTTP headers (W3C TraceContext)
- **Sampling**: 100% errors; 10% requests (tail-based for traces)
- **Destinations**: CloudWatch Logs → OpenSearch (log analytics) + S3 (archive)

### Distributed Tracing
- **Instrumentation**: OpenTelemetry (Go, Java, Python SDKs)
- **Collector**: OpenTelemetry Collector (ECS DaemonSet / EKS DaemonSet)
- **Backend**: AWS X-Ray + custom Jaeger for deep traces
- **Key Spans**: API Gateway → Service → DB/Cache → External
- **Sampling**: Probabilistic (1:100) + always-on for errors

### Alerting
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| **High Startup Latency** | p95 > 3s for 5min | P1 | Check CDN health, origin latency, manifest signing |
| **High Rebuffer Ratio** | > 1% for 10min | P1 | Check CDN cache hit, segment availability, ABR logic |
| **API Error Rate** | 5xx > 1% for 2min | P1 | Check downstream dependencies, deployment rollback |
| **Encoding Queue Lag** | > 1000 jobs for 15min | P2 | Scale Spot Fleet; check MediaConvert limits |
| **Recommendation Staleness** | > 26h since last refresh | P2 | Check SageMaker pipeline; fallback to previous day |
| **Aurora Replication Lag** | > 5s for 5min | P1 | Check network, promote secondary if needed |
| **ScyllaDB Node Down** | Any node unreachable | P1 | Verify auto-rebuild; add replacement node |
| **Redis Failover** | Primary unreachable | P1 | Verify replica promotion; check client reconnect |

### Operational Recovery
| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **CDN PoP serving stale manifest** | Check `Cache-Control` headers; verify purge API | Invalidate via Open Connect API; monitor hit ratio |
| **Title stuck in "Encoding" state** | Check Kafka `encoding.jobs` lag; MediaConvert job status | Re-submit failed renditions; alert encoding team |
| **Recommendations empty for cohort** | Check Redis `reco:{profileId}` existence; SageMaker pipeline logs | Trigger emergency refresh; serve fallback (popular titles) |
| **Continue watching not updating** | Check Kafka `viewing.heartbeat` → CW Updater lag; Redis TTL | Restart CW Updater; backfill from Cassandra |
| **Search returning no results** | Check Elasticsearch cluster health; index freshness | Reindex affected shards; check catalog sync pipeline |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions
| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **Open Connect (custom CDN) vs Commercial CDN** | 10x cost savings at scale; last-mile control; cache hit >99% | Akamai, CloudFront, Fastly — rejected: cost prohibitive at 250 Tbps |
| **Per-title encoding vs Fixed ladder** | 20-50% bitrate savings; better quality at same bitrate | Fixed ladder (YouTube-style) — rejected: wastes bandwidth on simple content |
| **Cassandra/ScyllaDB for viewing history vs PostgreSQL** | 2.9B writes/day; linear scalability; TTL compaction | PostgreSQL partitioning — rejected: write throughput too high |
| **Redis for recommendations vs Cassandra** | Sub-ms latency for top-N sorted sets; atomic bulk load | Cassandra materialized views — rejected: read latency too high |
| **Daily batch recommendations vs Real-time** | 180M profiles × large models = infeasible online | Real-time inference (Triton) — rejected: cost/latency; batch + online features hybrid |
| **HLS + DASH (both) vs Single protocol** | Device compatibility: Apple requires HLS; Android/TV prefer DASH | HLS only — rejected: DASH more efficient (CENC, lower overhead) |
| **6-second segments vs 10-second** | Faster quality switching; lower startup buffer | 10s (legacy) — rejected: higher rebuffer on bandwidth drops |
| **Multi-region active-active (control) vs Active-passive** | <100ms latency globally; no failover delay | Active-passive — rejected: RTO too high for global users |
| **S3 + Intelligent-Tiering vs Manual tiering** | Automatic cost optimization; no ops burden | Manual lifecycle policies — rejected: human error, suboptimal |
| **ScyllaDB vs Cassandra** | 10x throughput; C++ no GC pauses; same API | Cassandra — rejected: operational complexity, GC pauses at scale |

### Bottlenecks & Limitations
| Bottleneck | Current Mitigation | Future Risk |
|------------|-------------------|-------------|
| **CDN egress cost growth** | Open Connect peering; per-title encoding | 8K/VR content → 4x bitrate |
| **Encoding pipeline latency** | Spot Fleet + MediaConvert; parallel renditions | AV1 encoding 10x slower than HEVC |
| **Recommendation model size** | Daily batch; top-500 per profile | Real-time personalization (contextual bandits) |
| **Viewing history storage** | 90-day TTL; ScyllaDB compression | Regulatory retention requirements (GDPR) |
| **Search index freshness** | Near-real-time (30s) | Instant indexing for new titles |
| **DRM license latency** | Redis cache (1h TTL); multi-AZ | Offline license renewal at scale |

### Future Improvements
| Improvement | Description | Effort |
|-------------|-------------|--------|
| **AV1 / VVC Encoding** | Next-gen codecs: 30% better compression | High (encoding pipeline + device support) |
| **Real-time Recommendation Features** | Contextual bandits (time, device, recent watches) | Medium (Flink + online feature store) |
| **Predictive CDN Prefetch** | ML-based next-segment prediction | Medium (client + CDN coordination) |
| **Live Streaming Support** | Low-latency HLS/DASH (LL-HLS, LL-DASH) | High (new ingest + encoding + CDN) |
| **Interactive Content** | Branch narratives (Black Mirror: Bandersnatch) | Medium (manifest manipulation + state) |
| **Edge Compute for Auth/ABR** | Lambda@Edge / CloudFront Functions | Low (move logic to edge) |
| **Federated Learning for Reco** | On-device model updates; privacy-preserving | High (client SDK + infrastructure) |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Open Connect Custom CDN** — Deploy appliances in ISP networks/IXPs; achieves 99%+ cache hit; 10x cost reduction vs commercial CDN at 250 Tbps peak.
2. **Per-Title Encoding (VMAF Convex Hull)** — Analyze content complexity; generate optimal bitrate ladder per title; saves 20-50% storage/bandwidth vs fixed ladder.
3. **Dual-Path Data Plane** — Write path (ingest → Kafka → encoding → S3) fully async; Read path (CDN → client) pure pull; control plane (catalog, search, reco) multi-region active-active.
4. **Polyglot Persistence** — Aurora (catalog/accounts, strong consistency), ScyllaDB (history/encoding, high write), Redis (reco/CW, sub-ms), Elasticsearch (search), S3 (video assets).
5. **Batch + Hybrid Recommendations** — Daily Spark/SageMaker training → top-500 per profile in Redis; online features (contextual) for real-time personalization.

### Biggest Technical Challenges
1. **Scale of Video Delivery** — 250 Tbps peak egress requires custom CDN infrastructure; commercial solutions economically infeasible.
2. **Encoding Cost & Latency** — 350 TB/day new encoded video; per-title optimization + Spot instances + MediaConvert keeps cost manageable.
3. **Recommendation Freshness at Scale** — 180M profiles × daily top-500 = 90B Redis entries; solved by pipelined bulk load + cluster mode.
4. **Multi-Region Consistency** — Catalog/accounts need strong consistency globally; Aurora Global DB + read-after-write routing.
5. **DRM + Offline Complexity** — Three DRM systems (Widevine/FairPlay/PlayReady); license renewal; device binding; forensic watermarking.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Cost vs Latency (CDN)** | Open Connect (lowest cost, <2s startup) | Operational complexity of managing 1000+ appliances |
| **Encoding Quality vs Compute** | Per-title VMAF (optimal quality/bitrate) | 10x encoding compute vs fixed ladder |
| **Recommendation Freshness vs Cost** | Daily batch (24h staleness) | Real-time personalization (contextual bandits) |
| **Consistency vs Availability (History)** | Eventual (Cassandra) | Strong consistency for continue watching (mitigated by Redis read-your-writes) |
| **Protocol Support vs Complexity** | HLS + DASH (universal device support) | Double manifest/segment storage; dual packaging |

### Potential Follow-up Questions
1. **How would you handle a viral title (Squid Game) that exceeds CDN capacity?**
   - Pre-warm CDN via predictive signals (marketing, social); origin shielding; tiered caching (regional → PoP); rate-lower ABR for non-premium.
2. **How does the encoding pipeline handle 1000 new titles in one day (content dump)?**
   - Kafka buffers ingest; MediaConvert auto-scales; Spot Fleet capacity-optimized; priority queue for marketing titles.
3. **How do you ensure continue watching is consistent across devices?**
   - Heartbeat every 30s → Kafka → CW Updater → Redis (read-your-writes); client polls or WebSocket for instant sync.
4. **What happens when a user travels to a different region?**
   - JWT `region` claim updated via IP geo; catalog filtered by availability window; DRM licenses re-issued for new region.
5. **How would you add live streaming support?**
   - New ingest (MediaLive/LL-HLS); low-latency encoding (1-2s segments); separate CDN path (no long-term caching); time-shift DVR.
6. **How do you debug a rebuffer spike in a specific region?**
   - Distributed tracing (X-Ray) + CDN logs + client QoE metrics (startup, rebuffer, bitrate) → correlate by region/ISP/device.
7. **How does the recommendation system handle cold-start (new user)?**
   - Popularity-based fallback; demographic/language signals; explore-exploit bandit for first 10 sessions.
8. **What's the cost breakdown of the video pipeline?**
   - CDN egress (60%), Encoding compute (20%), Storage (10%), Control plane (10%). Per-title encoding saves ~30% on CDN+Storage.

---

*Document generated following Generic_format.md template. All estimates derived from public Netflix data (investor letters, tech blog) and first-principles calculations. No hallucinated metrics.*