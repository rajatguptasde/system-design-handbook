# 57. Design a Music Streaming Service

## 1. Problem Understanding

**Problem Statement:** Design a music streaming service like Spotify or Apple Music that allows users to browse millions of tracks, create playlists, stream audio, receive personalized recommendations, and support offline listening across devices.

**Clarifying Questions:**
- What's the expected scale? (millions of tracks, hundreds of millions of users)
- What audio quality? (standard 128-320 kbps, lossless options)
- Social features? (share, follow, collaborative playlists)
- Podcast integration?
- Live streaming / radio features?

**Scope & Assumptions:**
- **In scope:** Music streaming, playlist management, search, recommendations, offline sync, basic social features
- **Out of scope:** Podcast hosting, live radio streaming, artist dashboard/analytics, complex social graph, video content

**Actors / User Roles:**
- **Listener:** Browse, stream, create playlists, like/save tracks, offline mode
- **Artist:** Upload tracks, manage catalog (handled by separate system)
- **Curator:** Create featured playlists

## 2. Requirements

### Functional Requirements (FR)
- **FR1:** Stream audio tracks on-demand with < 3s latency
- **FR2:** Search tracks by title, artist, album
- **FR3:** Create, edit, and share playlists
- **FR4:** Receive personalized recommendations (Daily Mix, Discover Weekly)
- **FR5:** Offline download for listening without internet
- **FR6:** Like/save tracks to user library
- **FR7:** Follow artists and see their updates
- **FR8:** Browse by genre, mood, activity

### Non-Functional Requirements (NFR)
- **Latency:** < 3s for audio start, < 200ms for UI interactions
- **Availability:** 99.9% — music must be accessible
- **Scalability:** Support 500M+ users, 100M+ tracks
- **Durability:** Audio files must not be lost; metadata must be consistent
- **Consistency:** Eventual consistency acceptable for recommendations; strong for user library

### Out of Scope
- Podcast hosting and streaming
- Live radio / AVC streaming
- Artist revenue/royalty management
- Complex social networking features

## 3. Capacity Estimation

### User / Traffic Estimation
- **DAU:** 200 million
- **MAU:** 500 million
- **Concurrent listeners:** 50 million (10% of DAU)
- **Sessions/day:** 800 million
- **Average session length:** 45 minutes

### Read / Write Ratio
- **Read-heavy:** 90% reads / 10% writes
- **Reads/sec:** ~5,000 (stream start) + search/query traffic
- **Writes/sec:** ~500 (new tracks, playlist updates, likes)

### Storage Estimation
- **Number of tracks:** 100 million
- **Average track duration:** 3 minutes
- **Average bitrate:** 192 kbps (MP3/AAC)
- **Audio size per track:** ~4 MB (3 min @ 192 kbps)
- **Total audio storage:** 100M × 4 MB = 400 TB
- **Metadata (PostgreSQL):** ~50 bytes/track × 100M = 5 GB
- **Play history:** 1 event/sec per active user × 50M users × 3600 s/hr × 24 hr/day = 4.3 GB/day
- **Daily data growth:** ~5 GB/day (new tracks + play history)

### Bandwidth Estimation
- **Egress bandwidth (peak):** 50M concurrent × 192 kbps ≈ 9.6 Gbps ≈ 35 TB/hour
- **Daily egress:** 35 TB/hr × 24 hr ≈ 840 TB/day
- **Ingress (uploads/metadata):** ~5 GB/day

### Key Observations
- Audio storage is the dominant cost driver
- Read traffic dominates (streaming is read-heavy)
- Offline downloads add write traffic
- Recommendation system is compute-intensive but read-dominated

## 4. API Design

### REST Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/v1/me/tracks` | GET | Get user's saved tracks |
| `/v1/me/tracks` | POST | Save/like a track |
| `/v1/me/tracks/{track_id}` | DELETE | Remove from saved tracks |
| `/v1/me/playlists` | GET | List user's playlists |
| `/v1/me/playlists` | POST | Create a new playlist |
| `/v1/playlists/{playlist_id}` | GET | Get playlist details |
| `/v1/playlists/{playlist_id}/tracks` | GET | Get playlist tracks |
| `/v1/playlists/{playlist_id}/tracks` | POST | Add track to playlist |
| `/v1/search` | GET | Search tracks/artists/playlists |
| `/v1/recommendations` | GET | Get personalized recommendations |
| `/v1/browse` | GET | Browse genres, moods, featured |
| `/v1/audio-features/{track_id}` | GET | Get audio analysis |

### Request/Response Examples

**Search:**
```
GET /v1/search?q=bohemian%20rhapsody&type=track&limit=20
```
Response: `{ tracks: [{id, name, artists, album, duration_ms, preview_url}], total: 1 }`

**Recommendations:**
```
GET /v1/recommendations?seed_tracks=1dBfS110u3wCJ1Wgr5x6u2&limit=10
```
Response: `{ tracks: [{id, name, artists, album, duration_ms, external_urls}], limit: 10 }`

**Like Track:**
```
POST /v1/me/tracks
Content-Type: application/json
{ "track_ids": ["1dBfS110u3wCJ1Wgr5x6u2", "2liWGHT61b8GwC3J2lvq4k"] }
```

### Authentication / Authorization
- OAuth 2.0 with scopes: `user-read-playback`, `user-library-read`, `user-library-modify`, `playlist-read-private`, `playlist-modify-public`
- JWT tokens with 1-hour expiry, refresh via refresh token

### Pagination
- Cursor-based or offset-based with `limit` (max 50) and `offset` parameters
- `next_cursor` in response for cursor-based navigation

### Error Handling
- `401` — Unauthorized / invalid token
- `403` — Insufficient scopes
- `404` — Track/playlist not found
- `429` — Rate limited
- `500` — Internal server error
- `503` — Service unavailable (playback not available)

## 5. Data Model & Database Design

### Core Entities & Relationships

```
User (1) — (N) Playlist
User (1) — (N) Track (saved/loved)
Artist (1) — (N) Track
Album (1) — (N) Track
Playlist (1) — (N) Track (via PlaylistTrack join)
```

### Database Selection Rationale

| Data | Store | Justification |
|---|---|---|
| **User profiles, preferences** | **PostgreSQL** | ACID transactions, complex queries, relational data |
| **Track metadata, catalog** | **Cassandra** | Write-heavy (ingest new tracks), wide rows, fast lookups by artist/album |
| **Play history, listening events** | **Kafka** | Event streaming, replayable, fan-out to analytics |
| **User libraries, saved tracks** | **Elasticsearch** | Fast full-text search, aggregation for "loved tracks" |
| **Playlists, collaborative data** | **PostgreSQL** | Relational integrity, ACID for playlist edits |
| **Real-time status (online/playing)** | **Redis** | Sub-millisecond get/set, TTL for session expiry |
| **Audio files** | **S3** | Scalable object storage, pre-signed URLs for direct access |
| **Search indexing** | **OpenSearch** | Full-text search, autocomplete, genre filtering |

### Schema Design

#### PostgreSQL: users table
```sql
CREATE TABLE users (
    user_id UUID PRIMARY KEY,
    username VARCHAR(255) UNIQUE,
    email VARCHAR(255) UNIQUE,
    plan_type ENUM('free', 'premium'),
    created_at TIMESTAMP,
    last_active_at TIMESTAMP,
    device_tokens JSONB,  -- for push notifications
    offline_available BOOLEAN DEFAULT FALSE
);
```

#### Cassandra: tracks table (partitioned by artist)
```sql
CREATE TABLE tracks (
    artist_id UUID,
    track_id UUID,
    title VARCHAR,
    album_id UUID,
    duration_ms INT,
    bitrate INT,
    times_played BIGINT DEFAULT 0,
    PRIMARY KEY (artist_id, track_id)
) WITH compaction = {'class': 'SizeTieredCompactionStrategy'};
```

#### Elasticsearch: track metadata
```json
{
  "track_id": "1dBfS110u3wCJ1Wgr5x6u2",
  "title": "Bohemian Rhapsody",
  "artists": ["Queen"],
  "album": "A Night at the Opera",
  "duration_ms": 354000,
  "genres": ["rock", "progressive rock"],
  "popularity": 100,
  "language": "English"
}
```

#### Redis: user session & status
```text
key: user:{user_id}:session
value: { "status": "playing", "track_id": "1dBfS110u3wCJ1Wgr5x6u2", "timestamp": 1234567890 }
TTL: 1800 seconds (30 min)

key: user:{user_id}:library
value: SET of track IDs (loved/saved tracks)
```

#### S3: audio storage
- Store encoded audio files: `s3://music-streaming/audio/{track_id}.mp3`
- Store album art: `s3://music-streaming/covers/{album_id}.jpg`
- Use pre-signed URLs for secure, temporary access (expires in 24h)

### Indexing Strategy
- **Cassandra:** Secondary indexes on `album_id`, `times_played`; compound primary keys for artist-based queries
- **Elasticsearch:** Full-text inverted index on `title`, `artists`, `genres`. Field data on `duration_ms`, `popularity`. Recommendation feature using script_score or neural search.
- **PostgreSQL:** Indexes on `users(username)`, `users.email`. Partial indexes for active users.

### Partitioning / Sharding
- **Cassandra:** Partition key = `artist_id` — ensures all tracks by an artist co-locate; 256-512 partitions per data center for even distribution
- **PostgreSQL:** Shard users by `hash(user_id) % N` across read replicas; play history partitioned by `created_at` range
- **Redis:** Shard user sessions across cluster nodes; use consistent hashing for node addition/removal

### Data Lifecycle
- **Track metadata:** Permanent (as long as track is in catalog)
- **Play history:** Retain 2 years for analytics, then archive to S3/Glacier
- **Offline downloads:** Per-user, expire after subscription ends or 30 days of inactivity
- **Cache TTL:** Redis sessions expire after 30 min of inactivity; ElastiCache keys have 1-hour TTL

## 6. High-Level Architecture

### Architecture Diagram (Mermaid)

```mermaid
graph TB
    direction TB
    Client[/Clients<br/>Web, iOS, Android] -->|HTTPS / OAuth| API[API Gateway]
    API -->|Auth| Auth[Auth Service]
    API -->|Track ops| TrackSvc[Track Service]
    API -->|Playlist ops| PlSvc[Playlist Service]
    API -->|Search| Svc[Search Service]
    API -->|Recommendations| RecSvc[Recommendation Service]
    API -->|User ops| UsrSvc[User Service]
    
    %% Storage layers
    TrackSvc -->|Metadata| PG[(PostgreSQL<br/>Users, Playlists)]
    TrackSvc -->|Catalog| CS[(Cassandra<br/>Track metadata)]
    TrackSvc -->|Search idx| ES[(Elasticsearch<br/>Full-text search)]
    TrackSvc -->|Audio files| S3[S3<br/>Object storage]
    ES -->|Suggest| OpenSearch[OpenSearch]
    
    %% Real-time layer
    RecSvc -->|Model inference| SageMaker[SageMaker<br/>ML inference]
    RecSvc -->|Feature pipeline| Featurize[Feature Engineering]
    Featurize -->|User vectors| Redis[(Redis<br/>User vectors, cache)]
    RecSvg -->|Event stream| Kafka[Kafka<br/>Event streaming]
    
    %% Playback
    Client -->|Pre-signed URL| S3
    Client -->|Audio stream| S3
    Client -->|Playback status| Redis
    
    %% Notifications
    Auth -->|Push notifications| FCM[FCM / APNs]
    Kafka -->|New release alerts| Notify[Notification Service]
    
    %% Monitoring
    CloudWatch[CloudWatch] -->|Metrics| API
    CloudWatch -->|Metrics| Kafka
    XRay[X-Ray] -->|Tracing| API
```

#### AWS Integration Subgraph

```mermaid
subgraph AWS_Integration
    direction TB
    Client -->|DNS + TLS| Route53[Route 53]
    Route53 -->|HTTPS| CloudFront[CloudFront CDN]
    CloudFront -->|TCP/HTTPS| ALB[Application Load Balancer]
    ALB -->|OAuth2| Cognito[Cognito User Pool]
    ALB -->|API calls| APIGW[API Gateway REST]
    APIGW -->|Lambda| Lambda[Lambda Functions]
    Lambda -->|Cache| ElastiCache[(ElastiCache Redis)]
    Lambda -->|NoSQL| DynamoDB[(DynamoDB)]
    Lambda -->|Event queue| SQS[SQS Queue]
    SQS -->|Fan-out| LambdaWorker[Lambda Workers]
    Lambda -->|Store audio| S3[(S3)]
    Lambda -->|Event routing| EventBridge[EventBridge]
    EventBridge -->|Workflow| StepFn[Step Functions]
    Lambda -->|Model inference| SageMaker[SageMaker]
    StepFn -->|Orchestrate| Lambda
    CloudFront -->|Cache invalidation| ElastiCache
    DynamoDB -->|Global tables| DynamoDB_GT[(DynamoDB Global Tables)]
    ElastiCache -->|Replication| Redis_Cluster[(Redis Cluster)]
end subgraph
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| **API Gateway** | Entry point, request validation, rate limiting, OAuth termination |
| **Auth Service** | Token validation, scope checking, user identification |
| **Track Service** | CRUD on track metadata, artist/album lookups, pre-signed URL generation |
| **Playlist Service** | Create/edit playlists, add/remove tracks, collaborative editing |
| **Search Service** | Full-text search, faceted navigation, autocomplete, phonetic matching |
| **Recommendation Service** | Generate personalized track lists, Daily Mix, Discover Weekly |
| **User Service** | Profile management, preferences, subscription state |
| **Kafka** | Event streaming: new track uploads, play history, recommendations generated |
| **S3** | Durable audio storage, album art, pre-served via CloudFront |
| **Elasticsearch/OpenSearch** | Real-time search, suggestions, genre/artist filtering |
| **Redis** | User session state, currently playing, cached metadata, offline sync flags |
| **SageMaker** | Batch model training, real-time inference for recommendations |

### Communication Patterns
- **Synchronous (HTTP/REST):** API calls, track metadata ops, playlist edits
- **Asynchronous (Kafka):** Play history events, recommendation generation, new release notifications
- **Direct (S3 pre-signed):** Audio streaming — client fetches directly from S3 via pre-signed URL (decouples streaming from API layer)
- **Pub/Sub (Redis):** Channel-based notifications for followers, collaborative playlist changes

## 7. Deep Dives & Critical Workflows

### Core Workflow: Stream a Track

1. **Client requests track** → API Gateway → Auth Service (OAuth token validation) → Track Service
2. **Track Service** looks up metadata in Cassandra (artist/album) + Elasticsearch (search index)
3. **Track Service** generates pre-signed URL for S3 object → returns to client
4. **Client** fetches audio directly from S3 via pre-signed URL (bypasses API gateway for media)
5. **Client** begins streaming while displaying metadata
6. **Playback event** → Kafka topic `playback-events` with: `user_id, track_id, timestamp, position_ms`
7. **Kafka consumers** update: Redis cache (currently playing), Elasticsearch (search signals), Featurization pipeline (recommendation features)

### Workflow: Like/Save a Track

1. **Client** POST `/v1/me/tracks` with `track_id`
2. **API Gateway** → Auth → User Service checks subscription plan
3. **User Service** updates PostgreSQL: add `track_id` to user's saved library
4. **Kafka** publishes `track_liked` event
5. **Recommendation Service** consumes event → updates user feature vector in Redis
6. **Notification** (optional): If user follows artist, send push via FCM/APNs

### Workflow: Create a Playlist

1. **Client** POST `/v1/me/playlists` with `name, description, collaborative flag`
2. **Playlist Service** creates playlist in PostgreSQL with UUID primary key
3. **Kafka** publishes `playlist_created` event
4. **Client** can now add tracks via `/v1/playlists/{id}/tracks`

### Workflow: Personalized Recommendations (Discover Weekly)

1. **Daily job** (cron → SageMaker batch transform) processes last 24h of play history from Kafka
2. **Feature engineering** extracts: listened tracks, skipped tracks, liked tracks, search queries
3. **Matrix factorization** (or deep learning model) generates user × track affinity scores
4. **Top-N selection** filtered by: not already in library, not recently played, genre preferences
5. **Output** stored in Redis as `user:{id}:recommendations` with 7-day TTL
6. **API** `/v1/recommendations` returns cached list with < 100ms latency

### Concurrency Handling
- **Playlist collaborative editing:** Optimistic locking with version column in PostgreSQL; `SELECT ... FOR UPDATE` with `SKIP LOCKED` for track assignment
- **Track likes:** Atomic counter increment in Cassandra using `IF NOT EXISTS`; Redis SETADD for user library
- **Search index updates:** Near-real-time in Elasticsearch (refresh interval 1s); write to Kafka first, then indexer consumes

### Consistency Model
- **User library:** Strong consistency via PostgreSQL transaction; eventual consistency across recommendation cache (TTL 7 days)
- **Play counts:** Best-effort increment in Cassandra (idempotent via `IF NOT EXISTS`); Kafka replay for reconciliation
- **Search:** Eventual consistency — new tracks visible in Elasticsearch within 1-2 seconds
- **Audio metadata:** Strong consistency — single source of truth in Cassandra; ES replica syncs asynchronously

### Failure Scenarios
- **Cassandra node down:** Read from remaining replicas; write to hinted handoff; no data loss due to replication factor 3
- **Elasticsearch cluster lag:** New tracks appear in search after refresh interval; fallback to Cassandra basic query
- **S3 upload failure:** Retry with exponential backoff; track metadata remains, audio re-upload required
- **Kafka consumer lag:** Increase consumer group size; retention period (7 days) provides replay window
- **Redis cache miss:** Fallback to PostgreSQL/Cassandra read with slightly higher latency (200ms → 500ms)
- **API gateway overload:** Rate limiting, circuit breaker, fallback to degraded mode

### Bottleneck Analysis
- **Audio streaming:** S3 + CloudFront handles bandwidth; pre-signed URLs prevent API gateway bottleneck
- **Recommendation computation:** Batch processing via SageMaker; real-time served from Redis cache
- **Search latency:** Elasticsearch scaling via shard count; warm up frequently accessed genres
- **Kafka throughput:** Partition per artist; 3x replication for availability; monitor ISR (in-sync replicas)

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
- **API layer:** Stateless services behind ALB; autoscale on CPU/connections > 70%
- **Cassandra:** Add nodes; increase replication factor; no downtime with vnodes
- **Elasticsearch:** Add data nodes; increase shard count; rebalance via cluster reroute API
- **Redis:** Cluster mode; add nodes; consistent hashing redistributes slots
- **S3:** Infinite scale; no sharding needed

### Load Balancing
- **DNS:** Route 53 with health checks for global endpoints
- **Regional:** ALB / NLB per region; session affinity via JWT claims (not required — stateless)
- **Kafka:** Partition assignment via consistent hashing; rebalance on member join/leave

### Fault Tolerance
- **Cassandra:** RF3; if 1 node fails, reads still from 2 of 3; if 2 nodes fail, reads degrade with speculative execution
- **Elasticsearch:** Primary + replica shards; if primary shard fails, promote replica
- **S3:** 99.999999999% durability; multiple AZs; Cross-Region Replication (CRR) for disaster recovery
- **Kafka:** ISR (in-sync replicas); under-replicated partitions trigger alerts; auto-rebalance on consumer group change
- **Redis:** Cluster mode with TTL-based session expiry; fallback to DB read on miss

### Availability & Disaster Recovery
- **RTO (Recovery Time Objective):** < 30 min for full system recovery
- **RPO (Recovery Point Objective):** < 1 hour of play data loss (Kafka retention 7 days + DB WAL)
- **Multi-region:** Active-passive; primary region serves traffic; secondary region warm standby with Cassandra/S3 replication
- **Backups:** PostgreSQL snapshots daily → S3; Cassandra SSTables hardlink to S3; Elasticsearch snapshot repository to S3
- **DR test:** Monthly failover to secondary region; verify data consistency and playback functionality

### Performance Optimization
- **Audio pre-processing:** Encode to multiple bitrates (128, 192, 320 kbps) at upload; store all in S3; client selects based on bandwidth
- **Cache warming:** Popular tracks pre-loaded in Redis; genre indexes pre-built in Elasticsearch nightly
- **Connection pooling:** PostgreSQL/HikariCP; Cassandra async driver; Elasticsearch HTTP connection reuse
- **Compression:** JSON responses gzipped; metadata payloads < 5KB typical
- **CDN for metadata:** CloudFront in front of Elasticsearch for read-heavy search queries

## 9. Security & Data Protection

### Authentication
- **OAuth 2.0 Authorization Code Flow** with PKCE for mobile apps
- **Refresh tokens** stored encrypted in user's keychain/keystore
- **Session revocation** via token blacklist in Redis (TTL-matched to token expiry)

### Authorization (AuthZ)
- **Scope-based access control:** `user-read-playback`, `user-library-modify`, `playlist-modify-public/private`
- **Resource-level permissions:** User can only modify their own playlists/libraries; admins can manage all
- **Artist permissions:** Upload via IAM-restricted S3 bucket; metadata managed through admin API

### Data Encryption
- **At rest:** S3 SSE-KMS (customer-managed key); PostgreSQL TDE (Transparent Data Encryption); Cassandra encrypted at rest
- **In transit:** TLS 1.3 everywhere; API Gateway terminates TLS; internal services use mTLS
- **Secrets:** Rotation via AWS Secrets Manager; database credentials, API keys, KMS keys

### PII / Sensitive Data
- **Minimal PII:** Store only email (hashed + salted) and display name
- **Payment data:** Never stored in main DB — handled by Stripe/PayPal integration; reference tokens only
- **Listening history:** Pseudonymized — user ID is UUID, linked to session via Redis; GDPR export endpoint

### Abuse Prevention
- **Rate limiting:** Token bucket per IP + per user (API Gateway); 100 req/min per user, 1000 req/min per IP
- **Spam prevention:** Throttle playlist creation (max 50/day); track likes (max 1000/day)
- **Bot detection:** Behavioral analysis on API patterns; CAPTCHA on suspicious actions
- **Copyright enforcement:** Rights holder takedown requests processed via Kafka → compliance team; track removed from catalog within 24h

### Audit Logging
- **Operation log:** All API calls recorded in Kafka topic `api-audit` with: `user_id, endpoint, timestamp, success, error_code`
- **Data access:** Track who accessed user data (GDPR compliance)
- **Retention:** 1 year in Elasticsearch for analysis, then archive to S3
- **Alerting:** Unusual access patterns trigger PagerDuty alerts

## 10. Observability & Operations

### Metrics (Prometheus-style)
| Metric | Type | Description |
|---|---|---|
| `api_requests_total` | Counter | Total API requests by endpoint and status code |
| `api_latency_seconds` | Histogram | Request latency p50/p95/p99 by endpoint |
| `playbacks_started_total` | Counter | Tracks started per hour |
| `playback_duration_seconds` | Histogram | Actual listening duration |
| `cache_hit_ratio` | Gauge | Redis hit rate for track metadata |
| `kafka_lag_consumers` | Gauge | Lag per consumer group in partitions |
| `s3_egress_bytes_total` | Counter | Daily egress volume |
| `recommendation_latency_seconds` | Histogram | Rec service latency p95 |
| `error_rate_by_endpoint` | Gauge | Error rate per 1000 requests |

### Logging
- **Structured JSON logs** with correlation ID (UUID per request)
- **Fields:** `timestamp, correlation_id, service, endpoint, user_id, status_code, latency_ms, error_message`
- **Log aggregation:** CloudWatch Logs or ELK stack
- **Retention:** 30 days in hot storage, 1 year in cold S3, queryable via Athena

### Distributed Tracing
- **X-Ray / OpenTelemetry** traces across: Client → API GW → Services → Kafka → S3
- **Trace IDs** propagated via HTTP headers and Kafka message headers
- **Service map** shows latency breakdown per hop
- **Error sampling:** 20% of failed traces captured fully; 100% of 5xx errors

### Alerting
- **SLO-based alerts:** 
  - `api_error_rate > 1%` over 5min → PagerDuty
  - `playback_latency p99 > 5s` over 10min → PagerDuty
  - `kafka_lag > 10000 messages/partition` over 5min → PagerDuty
  - `redis_memory_usage > 80%` over 5min → PagerDuty
- **Runbooks:** Pre-written runbooks for common incidents (DB failover, cache miss storm, S3 upload failure)

### Operational Recovery
- **Database failover:** PostgreSQL read replica promoted to primary; Cassandra new node bootstraps; < 5 min RTO
- **Cache warm-up:** Redis cluster rebalance + key migration script; populate from DB on startup
- **Search degradation:** Fallback to Cassandra query; reduced functionality (no full-text, limited filters)
- **Playback degradation:** Cache audio pre-signed URLs; serve from edge CDN; reduce audio quality dynamically

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|---|---|---|
| **Cassandra for track metadata** | Write-optimized; ingest 1000+ new tracks/min; artist-based queries efficient | PostgreSQL (write bottleneck), DynamoDB (cost at scale), MongoDB (less mature tooling) |
| **S3 + pre-signed URLs for audio** | Decouples streaming from API layer; infinite scale; clients fetch directly; no bandwidth cost on API egress | CDN-only (additional cost), direct DB streaming (not scalable for millions of concurrent streams) |
| **Kafka for event streaming** | Replayable event history; fan-out to multiple consumers (analytics, recommendations, notifications); exactly-once processing possible | RabbitMQ (not replayable), SQS (limited features, shorter retention), direct DB writes (no replay) |
| **Elasticsearch for search** | Full-text, faceted, autocomplete in < 100ms; near-real-time indexing | PostgreSQL `LIKE` / `tsvector` (slower, less flexible), Algolia (additional cost, separate indexing) |
| **Redis for session/cache** | Sub-ms latency for frequently accessed data; TTL-based expiry; cluster mode scalable | Memcached (no persistence, no TTL guarantees), PostgreSQL (higher latency), in-app caching (not shared) |
| **Batch recommendation computation** | High-quality models; offline processing doesn't affect real-time latency; daily refresh aligns with "Discover Weekly" pattern | Real-time collaborative filtering (low latency, lower quality), hybrid approach (complexity) |

### Alternatives Considered

1. **Full PostgreSQL approach:** All metadata in single PostgreSQL database
   - *Rejected:* Write throughput bottleneck for 100M tracks + play history; not ideal for time-series play events; harder sharding

2. **No Cassandra, use DynamoDB instead**
   - *Rejected:* Cost at 100M item scale; eventual consistency complexities; query pattern limitations (no artist-based range queries natively)

3. **Host audio on CDN instead of S3**
   - *Rejected:* CDN costs for large media files; origin pull inefficiencies; S3 + CloudFront is more cost-effective for on-demand streaming

4. **Real-time recommendation computation in API service**
   - *Rejected:* High latency (> 2s), model staleness, difficult to A/B test, resource-intensive per request

5. **Strong consistency across all data**
   - *Rejected:* Unnecessary latency for eventual-consistent data (recommendations, play counts); complex distributed transactions; not user-visible benefit

### Bottlenecks & Limitations
- **Recommendation freshness:** Daily batch means recommendations lag by up to 24h; real-time signals partially mitigate
- **Search latency under cold start:** New tracks not in ES cache → fallback to DB query (500ms vs 50ms)
- **Kafka retention limit:** Play history beyond 7 days deleted; longer-term storage in DB with reduced query frequency
- **Redis memory pressure:** User libraries + session data; eviction policy (LRU) may remove less-frequently played tracks from cache
- **Cross-region latency:** Active-primary setup; users far from primary region experience higher latency (~150ms vs ~50ms local)

### Future Improvements
- **Per-title encoding:** Optimize bitrate per audio characteristics rather than fixed rates
- **Neural search:** Replace ES similarity with learned embeddings for better recommendations
- **Live audio streaming:** AAC/MP3 live streams via Kafka → transcoding → S3 → CDN (similar to YouTube Live)
- **Blockchain for royalties:** Immutable audit trail of plays for rights holder payments
- **Voice search:** Integration with Alexa/Google Assistant for hands-free browsing and playback
- **Social features:** Real-time collaborative playlists, live listening parties, artist-follower feed

## Interview Summary

### Core Architectural Decisions
1. **S3 + pre-signed URLs for audio streaming** — decouples media delivery from API layer, infinite scale, cost-efficient
2. **Cassandra for track metadata** — write-optimized for new track ingest; artist-based queries; scalable across nodes
3. **Kafka for event streaming** — replayable play history; fan-out to recommendations, notifications, analytics; enables exactly-once processing
4. **Elasticsearch for search** — full-text/faceted search with < 100ms latency; near-real-time indexing from Kafka
5. **Batch recommendations via SageMaker** — high-quality Daily Mix/Discover Weekly; doesn't impact real-time latency; daily refresh cycle

### Biggest Technical Challenges
- **Balancing consistency vs latency:** User library needs strong consistency; recommendations can be eventual; designing cross-system consistency boundaries
- **Offline sync design:** Tracking which tracks are offline per device; conflict resolution when reconnecting; storage accounting
- **Recommendation quality vs compute cost:** Daily batch processing is cost-effective but limits freshness; need hybrid approach for breaking changes in user taste
- **Licensing/metadata ingestion:** 1000+ tracks/min ingest with correct artist/album metadata; deduplication; rights management

### Key Trade-offs
- **Recommendation freshness vs cost:** Daily batch (low cost, 24h lag) vs real-time (high cost, immediate) vs hybrid (recommended)
- **Search capability vs storage cost:** Full Elasticsearch index (fast search, duplicate metadata) vs PostgreSQL only (slower search, less storage)
- **Audio quality vs bandwidth:** Higher bitrate (better quality, 2-3x bandwidth) vs adaptive bitrate (variable quality, optimized per user)
- **Global availability vs latency:** Multi-region active-active (lower latency worldwide, higher operational complexity) vs single-region with CDN (simpler, some users experience higher latency)

### Potential Follow-up Questions
1. How would you handle 10x increase in new track uploads (e.g., festival season)?
2. What would you change if you needed real-time recommendations (e.g., for a live radio feature)?
3. How do you handle copyright takedown requests across the system?
4. Explain how you'd design the system for 1 billion concurrent users during a major event (e.g., Taylor Swift tour announcement)
5. How would you modify the architecture for a podcast-only service?
6. What metrics would you use to detect a "popularity cascade" (a track going viral) in real-time?
7. How do you ensure audio quality consistency across different network conditions and devices?
8. What would you do if Cassandra write throughput became the bottleneck?