# System Design: Polling / Voting System

## 1. Problem Understanding

### Problem Statement
Design a scalable, real-time polling/voting system that allows users to create polls with multiple options, cast votes, and view live results. The system must handle high concurrent traffic during viral polls, ensure vote integrity (one vote per user per option), provide real-time result updates, and prevent fraud/abuse.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Poll types?** | Single-choice, multiple-choice, ranked-choice. Start with single/multiple-choice. |
| **Authentication?** | Authenticated users only (prevents ballot stuffing). Anonymous voting with device fingerprinting as fallback. |
| **Real-time requirements?** | Results update within 1-2 seconds of vote cast. WebSocket/SSE for live dashboards. |
| **Poll lifecycle?** | Scheduled start/end, manual close, results visible after close or always. |
| **Scale?** | 10M DAU, 100K concurrent voters during viral events, 1M polls created/day. |
| **Geographic distribution?** | Global, multi-region active-active for low latency. |
| **Result visibility?** | Public results, creator-only until close, or weighted (e.g., token-gated). |
| **Audit/Compliance?** | Immutable vote log for contested elections, GDPR right to deletion. |

### Scope & Assumptions
**In Scope:**
- Poll CRUD (create, read, update settings, close/delete)
- Vote casting with idempotency (one vote per user per poll option)
- Real-time result aggregation and push to connected clients
- Anti-fraud: rate limiting, device fingerprinting, CAPTCHA challenges
- Result analytics: time-series, demographic breakdowns (opt-in)

**Out of Scope:**
- Ranked-choice voting (IRV/STV) — complex tally algorithms
- Blockchain/on-chain voting — different trust model
- Physical polling station hardware integration
- Delegated/proxy voting
- Weighted voting by token/stake (DAO governance) — separate design

### Actors / User Roles
| Role | Capabilities |
|------|--------------|
| **Voter** | Browse polls, cast vote, change vote (if allowed), view live results |
| **Poll Creator** | Create/edit/close polls, configure options/settings, view analytics, export results |
| **Moderator/Admin** | Remove abusive polls, investigate fraud, access audit logs |
| **System** | Aggregation workers, fraud detection, notification delivery |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Create poll with title, description, options (2-100), settings (single/multi, start/end time, visibility) | P0 |
| FR2 | Cast vote for one or more options (per poll config) | P0 |
| FR3 | Change/retract vote before poll closes (if enabled) | P1 |
| FR4 | Get real-time results (counts, percentages) via WebSocket/SSE | P0 |
| FR5 | Get historical results after poll closes | P0 |
| FR6 | List polls with filters (category, status, creator, time range) | P1 |
| FR7 | Share poll via link/QR code/embed | P1 |
| FR8 | Export results (CSV/JSON) for creators | P2 |
| FR9 | Anti-fraud: detect and block bots, duplicate votes, vote buying | P0 |
| FR10 | Notifications: poll starting, ending, result milestones | P2 |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Availability** | System uptime | 99.99% (52 min/yr downtime) |
| **Latency (P99)** | Vote submission acknowledgment | < 200 ms |
| **Latency (P99)** | Real-time result update delivery | < 500 ms end-to-end |
| **Latency (P99)** | Poll creation | < 500 ms |
| **Consistency** | Vote count accuracy | Strong consistency per option (no lost votes) |
| **Consistency** | Result reads | Eventual consistency acceptable (1-2s staleness) |
| **Durability** | Vote persistence | Zero data loss (RPO = 0) |
| **Scalability** | Peak write throughput | 100K votes/sec sustained, 500K burst |
| **Scalability** | Concurrent WebSocket connections | 1M+ |
| **Security** | Vote integrity | One vote per user per option, cryptographic audit trail |
| **Security** | Data protection | Encryption at rest (AES-256), in transit (TLS 1.3) |
| **Compliance** | GDPR/CCPA | Right to erasure, data portability |

### Out of Scope
- Ranked-choice/preferential voting algorithms
- On-chain/blockchain voting
- Physical ballot scanning
- Delegated voting / liquid democracy
- Predictive markets / betting integration

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **MAU** | 50M | Typical social app scale |
| **DAU** | 10M | 20% MAU |
| **Concurrent voters (peak)** | 100K | Viral poll (e.g., election, award show) |
| **Polls created/day** | 1M | 10% DAU creates 1 poll |
| **Votes/day (avg)** | 100M | 10 votes/DAU |
| **Votes/sec (avg)** | ~1,200 | 100M / 86,400 |
| **Votes/sec (peak)** | 100K | 100x average during viral events |
| **Peak:average ratio** | 100:1 | Super Bowl / Election night pattern |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| **Vote write** | 1 | Primary write path |
| **Result read (polling)** | 100:1 | Most users watch results |
| **Result read (WebSocket)** | 10:1 | Live dashboard subscribers |
| **Poll metadata read** | 50:1 | Listing, sharing |

### Storage Estimation
| Entity | Count | Size/Record | Daily Growth | 1-Year Total |
|--------|-------|-------------|--------------|--------------|
| **Polls** | 1M/day | 2 KB | 2 GB | 730 GB |
| **Options** | 5M/day (5/poll) | 500 B | 2.5 GB | 912 GB |
| **Votes** | 100M/day | 300 B | 30 GB | 11 TB |
| **Vote Events (Kafka)** | 100M/day | 500 B | 50 GB | 18 TB (7-day retention) |
| **Aggregates (Redis)** | 10M active options | 200 B | — | 2 GB (in-memory) |
| **Audit Log** | 100M/day | 400 B | 40 GB | 14.6 TB (1-year) |
| **Total (hot)** | — | — | — | ~15 TB |
| **Total (cold/archive)** | — | — | — | ~50 TB (S3 Glacier) |

### Bandwidth Estimation
| Direction | Calculation | Peak |
|-----------|-------------|------|
| **Ingress (votes)** | 100K votes/sec × 500 B | 50 MB/s |
| **Egress (results)** | 1M WS conn × 10 updates/sec × 200 B | 2 GB/s |
| **Egress (poll metadata)** | 10M DAU × 10 polls × 2 KB | 200 MB/s |
| **Inter-service (Kafka)** | 100K events/sec × 1 KB | 100 MB/s |

### Key Observations
1. **Write-heavy during viral events** — 100K votes/sec requires sharded counters + async aggregation
2. **Read-heavy for results** — WebSocket fan-out is the dominant egress path
3. **Hot keys** — Viral poll options become "hot counters" (like YouTube likes counter pattern)
4. **Real-time fan-out** — 1M WebSocket connections need pub/sub with consistent hashing
5. **Audit requirement** — Immutable event log (Kafka) for replay and dispute resolution

---

## 4. API Design

### API Endpoints

#### Poll Management
```
POST   /api/v1/polls                    # Create poll
GET    /api/v1/polls/{pollId}           # Get poll details + current results
PATCH  /api/v1/polls/{pollId}           # Update poll (creator only)
DELETE /api/v1/polls/{pollId}           # Delete/close poll (creator only)
GET    /api/v1/polls                    # List polls (with filters, pagination)
POST   /api/v1/polls/{pollId}/close     # Manually close poll
GET    /api/v1/polls/{pollId}/export    # Export results (CSV/JSON)
```

#### Voting
```
POST   /api/v1/polls/{pollId}/vote      # Cast vote(s)
DELETE /api/v1/polls/{pollId}/vote      # Retract vote (if allowed)
GET    /api/v1/polls/{pollId}/my-vote   # Get current user's vote
```

#### Real-time Results
```
GET    /api/v1/polls/{pollId}/results/stream  # SSE endpoint
WS     /api/v1/polls/{pollId}/results/ws      # WebSocket endpoint
```

#### Analytics (Creator/Moderator)
```
GET    /api/v1/polls/{pollId}/analytics       # Time-series, demographics
GET    /api/v1/polls/{pollId}/audit-log       # Immutable vote log (admin)
```

### Request / Response Examples

#### Create Poll
```http
POST /api/v1/polls
Authorization: Bearer <jwt>
Content-Type: application/json
Idempotency-Key: <uuid>  # Client-generated, prevents duplicate polls on retry

{
  "title": "Best Programming Language 2025",
  "description": "Vote for your favorite",
  "options": [
    {"text": "Rust", "metadata": {"color": "#DEA584"}},
    {"text": "Go", "metadata": {"color": "#00ADD8"}},
    {"text": "Python", "metadata": {"color": "#3776AB"}},
    {"text": "TypeScript", "metadata": {"color": "#3178C6"}}
  ],
  "settings": {
    "voteType": "single",           # "single" | "multiple" | "ranked"
    "maxChoices": 1,                # for multiple
    "startAt": "2025-01-15T00:00:00Z",
    "endAt": "2025-01-22T23:59:59Z",
    "visibility": "public",         # "public" | "unlisted" | "private"
    "allowVoteChange": true,
    "showResults": "always",        # "always" | "after_vote" | "after_close"
    "requireAuth": true,
    "captchaThreshold": 100         # votes/min per IP before CAPTCHA
  }
}
```

**Response (201 Created):**
```json
{
  "pollId": "poll_abc123",
  "title": "Best Programming Language 2025",
  "status": "scheduled",
  "options": [
    {"optionId": "opt_1", "text": "Rust", "voteCount": 0},
    {"optionId": "opt_2", "text": "Go", "voteCount": 0},
    {"optionId": "opt_3", "text": "Python", "voteCount": 0},
    {"optionId": "opt_4", "text": "TypeScript", "voteCount": 0}
  ],
  "createdAt": "2025-01-10T12:00:00Z",
  "startsAt": "2025-01-15T00:00:00Z",
  "endsAt": "2025-01-22T23:59:59Z"
}
```

#### Cast Vote
```http
POST /api/v1/polls/poll_abc123/vote
Authorization: Bearer <jwt>
Content-Type: application/json
Idempotency-Key: <uuid>  # Per vote attempt, prevents double-charge on retry

{
  "optionIds": ["opt_1"],           # Array for multiple-choice
  "clientTimestamp": "2025-01-15T10:30:00.123Z",
  "deviceFingerprint": "fp_xyz789"  # Optional, for fraud detection
}
```

**Response (200 OK):**
```json
{
  "voteId": "vote_def456",
  "pollId": "poll_abc123",
  "optionIds": ["opt_1"],
  "status": "counted",
  "timestamp": "2025-01-15T10:30:00.125Z",
  "resultsSnapshot": {
    "opt_1": 15420,
    "opt_2": 8930,
    "opt_3": 12100,
    "opt_4": 9870
  }
}
```

**Error Responses:**
| Code | Scenario |
|------|----------|
| 400 | Invalid optionIds, poll not open, max choices exceeded |
| 401 | Missing/invalid auth (when requireAuth=true) |
| 403 | User already voted (if vote change disabled) |
| 409 | Idempotency key conflict with different payload |
| 429 | Rate limited (IP/user), CAPTCHA required |
| 410 | Poll closed/expired |

#### Real-time Results (WebSocket)
```javascript
// Client connects
const ws = new WebSocket('wss://api.example.com/api/v1/polls/poll_abc123/results/ws?token=<jwt>');

// Server pushes updates
ws.onmessage = (event) => {
  const update = JSON.parse(event.data);
  // { type: "results_update", pollId: "poll_abc123", counts: {"opt_1": 15421, ...}, timestamp: "..." }
  // { type: "poll_status", status: "closed" }
  // { type: "heartbeat" }
};
```

**SSE Alternative:**
```http
GET /api/v1/polls/poll_abc123/results/stream
Accept: text/event-stream

// Server sends:
event: results_update
data: {"pollId":"poll_abc123","counts":{"opt_1":15421,"opt_2":8930},"timestamp":"2025-01-15T10:30:01Z"}

event: heartbeat
data: {}
```

### Authentication / Authorization
- **Authentication**: JWT (RS256) issued by auth service, validated at API Gateway
- **Authorization**:
  - Poll creator: full CRUD on own polls
  - Voter: read public polls, vote on open polls
  - Admin: read all, delete abusive polls, access audit logs
- **API Keys**: For server-to-server (webhook delivery, embed widgets)

### Pagination / Filtering
```
GET /api/v1/polls?status=open&category=tech&creatorId=user_123&page=2&limit=20&sort=-createdAt
```
- Cursor-based pagination for large result sets
- Filterable: status (scheduled/open/closed), category, creator, date range
- Sortable: createdAt, startsAt, endsAt, totalVotes

### Idempotency
- **Poll Creation**: Client generates `Idempotency-Key` (UUID v4), sent in header. Server stores key → pollId mapping with 24h TTL. Duplicate key with same payload returns existing poll. Different payload → 409.
- **Vote Casting**: Client generates `Idempotency-Key` per vote attempt. Server checks key before processing. If key exists with `status=counted`, return saved result. If `status=in_progress`, return 409 (retry later). Key scoped to `userId:pollId` to prevent cross-poll collisions.
- **Implementation**: Redis `SETNX` with Lua script for atomic check-and-set, or DynamoDB conditional write.

### Error Handling
| Error Code | HTTP Status | Retryable | Description |
|------------|-------------|-----------|-------------|
| `POLL_NOT_FOUND` | 404 | No | Poll ID invalid or deleted |
| `POLL_NOT_OPEN` | 400 | No | Voting outside start/end window |
| `ALREADY_VOTED` | 403 | No | User already voted, changes not allowed |
| `INVALID_OPTIONS` | 400 | No | Option IDs don't exist or exceed maxChoices |
| `IDEMPOTENCY_CONFLICT` | 409 | No | Same key, different payload |
| `RATE_LIMITED` | 429 | Yes (backoff) | IP/user exceeded threshold |
| `CAPTCHA_REQUIRED` | 429 | After solve | Suspicious activity detected |
| `INTERNAL_ERROR` | 500 | Yes | Transient failure, retry with same idempotency key |

---

## 5. Data Model & Database Design

### Core Entities
```mermaid
erDiagram
    USER ||--o{ POLL : creates
    USER ||--o{ VOTE : casts
    POLL ||--o{ OPTION : has
    POLL ||--o{ VOTE : receives
    OPTION ||--o{ VOTE : receives
    POLL ||--o{ POLL_ANALYTICS : generates
```

| Entity | Description |
|--------|-------------|
| **User** | Authenticated voter/creator. Minimal profile: id, email, createdAt, reputationScore |
| **Poll** | Container for question, options, settings, lifecycle state |
| **Option** | Single choice in a poll. Has text, optional metadata (image, color), computed voteCount |
| **Vote** | Immutable record of user's selection. One per user per poll (or per option for multi-choice) |
| **VoteEvent** | Append-only event for audit/aggregation (Kafka topic) |
| **Aggregate** | Real-time counter per option (Redis sorted set / DynamoDB counter) |

### Database Selection

| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Poll metadata, User, Vote records** | **PostgreSQL (Aurora)** | ACID for vote integrity, relational queries (user's votes, creator's polls), JSONB for flexible settings/metadata. Aurora provides multi-AZ HA, read replicas for scaling reads. |
| **Real-time vote counters** | **ElastiCache Redis (Cluster Mode)** | Sub-millisecond INCR, sorted sets for top-N, pub/sub for WebSocket fan-out, TTL for auto-expiry of closed polls. Cluster mode shards hot keys. |
| **Vote event log (audit, replay)** | **Apache Kafka (MSK) / Kinesis** | Immutable, ordered, replayable. 7-day hot retention, S3 Glacier for cold. Enables exactly-once aggregation, dispute resolution, analytics. |
| **Time-series analytics** | **TimescaleDB (on Aurora) / ClickHouse** | Efficient rollups, downsampling, demographic breakdowns. Separate from OLTP. |
| **Poll search/discovery** | **OpenSearch** | Full-text search on title/description, geo-filtering, category facets. Async index via CDC. |
| **Large exports / backups** | **S3** | CSV/JSON exports, audit log archives, poll media (images). |

### Schema Design

#### PostgreSQL (Aurora) — Core Tables
```sql
-- Users (minimal, auth service owns full profile)
CREATE TABLE users (
    user_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email         CITEXT UNIQUE NOT NULL,
    display_name  VARCHAR(100),
    reputation_score INT DEFAULT 0,  -- for fraud weighting
    created_at    TIMESTAMPTZ DEFAULT now(),
    updated_at    TIMESTAMPTZ DEFAULT now()
);

-- Polls
CREATE TABLE polls (
    poll_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    creator_id       UUID NOT NULL REFERENCES users(user_id),
    title            VARCHAR(500) NOT NULL,
    description      TEXT,
    status           VARCHAR(20) NOT NULL DEFAULT 'draft',  -- draft, scheduled, open, closed, archived
    vote_type        VARCHAR(20) NOT NULL DEFAULT 'single', -- single, multiple, ranked
    max_choices      INT DEFAULT 1,
    visibility       VARCHAR(20) NOT NULL DEFAULT 'public', -- public, unlisted, private
    allow_vote_change BOOLEAN DEFAULT true,
    show_results     VARCHAR(20) NOT NULL DEFAULT 'always', -- always, after_vote, after_close
    require_auth     BOOLEAN DEFAULT true,
    captcha_threshold INT DEFAULT 100,
    starts_at        TIMESTAMPTZ,
    ends_at          TIMESTAMPTZ,
    closed_at        TIMESTAMPTZ,
    settings         JSONB DEFAULT '{}',  -- extensible: themes, embed config, etc.
    created_at       TIMESTAMPTZ DEFAULT now(),
    updated_at       TIMESTAMPTZ DEFAULT now(),
    version          BIGINT DEFAULT 0  -- optimistic locking
);

CREATE INDEX idx_polls_creator ON polls(creator_id, created_at DESC);
CREATE INDEX idx_polls_status_time ON polls(status, starts_at, ends_at);
CREATE INDEX idx_polls_visibility ON polls(visibility) WHERE visibility = 'public';

-- Options
CREATE TABLE options (
    option_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    poll_id        UUID NOT NULL REFERENCES polls(poll_id) ON DELETE CASCADE,
    text           VARCHAR(1000) NOT NULL,
    display_order  INT NOT NULL,
    metadata       JSONB DEFAULT '{}',  -- image_url, color, etc.
    vote_count     BIGINT DEFAULT 0,    -- denormalized, updated by aggregation worker
    created_at     TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_options_poll ON options(poll_id, display_order);

-- Votes (immutable, append-only)
CREATE TABLE votes (
    vote_id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    poll_id           UUID NOT NULL REFERENCES polls(poll_id),
    user_id           UUID NOT NULL REFERENCES users(user_id),
    option_ids        UUID[] NOT NULL,  -- array for multiple-choice
    idempotency_key   VARCHAR(64) NOT NULL,  -- client-provided
    client_timestamp  TIMESTAMPTZ,
    device_fingerprint VARCHAR(128),
    ip_address        INET,
    status            VARCHAR(20) NOT NULL DEFAULT 'counted', -- counted, retracted, disputed
    created_at        TIMESTAMPTZ DEFAULT now(),
    updated_at        TIMESTAMPTZ DEFAULT now()
);

-- Critical: one vote per user per poll (for single-choice) or per option (multi)
CREATE UNIQUE INDEX uq_votes_user_poll ON votes(user_id, poll_id) 
    WHERE vote_type = 'single' AND status = 'counted';
-- For multi-choice, unique per user+option
CREATE UNIQUE INDEX uq_votes_user_option ON votes(user_id, option_id) 
    WHERE vote_type = 'multiple' AND status = 'counted';

CREATE INDEX idx_votes_poll_time ON votes(poll_id, created_at);
CREATE INDEX idx_votes_user ON votes(user_id, created_at DESC);

-- Idempotency keys (short TTL, separate table for cleanup)
CREATE TABLE idempotency_keys (
    key_hash        CHAR(64) PRIMARY KEY,  -- SHA256(key:userId:pollId)
    user_id         UUID NOT NULL,
    poll_id         UUID NOT NULL,
    request_hash    CHAR(64) NOT NULL,     -- SHA256(canonical request body)
    response_body   JSONB NOT NULL,
    status          VARCHAR(20) NOT NULL,  -- in_progress, completed, failed
    expires_at      TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_idempotency_expires ON idempotency_keys(expires_at);
```

#### Redis (ElastiCache) — Real-time Counters & Pub/Sub
```
# Per-option counter (sharded for hot keys)
# Key: poll:{pollId}:option:{optionId}:count
# Type: String (INCR/DECR) or Hash for multi-field
# For viral polls: sharded counter pattern
# Key: poll:{pollId}:option:{optionId}:shard:{0..N-1}
# Read: SUM across shards (Lua script)

# Sorted set for top-N options (leaderboard style)
# Key: poll:{pollId}:leaderboard
# ZADD optionId voteCount
# ZREVRANGE 0 9 WITHSCORES for top 10

# WebSocket connection registry (consistent hashing)
# Key: ws:conn:{connectionId} -> {pollId, userId, subscribedAt}
# Key: ws:poll:{pollId} -> Set of connectionIds (for fan-out)

# Rate limiting counters
# Key: ratelimit:ip:{ip}:votes -> INCR with TTL 60s
# Key: ratelimit:user:{userId}:votes -> INCR with TTL 60s

# Vote deduplication (short-term, before Kafka persistence)
# Key: vote:dedup:{userId}:{pollId} -> optionIds (JSON) with TTL 24h
```

#### Kafka (MSK) — Vote Event Log
```
Topic: votes.raw
Partitions: 100 (by pollId hash for ordering per poll)
Retention: 7 days hot, then S3 Glacier
Key: pollId (ensures per-poll ordering)
Value: Avro/Protobuf
{
  "eventId": "uuid",
  "eventType": "VOTE_CAST" | "VOTE_RETRACTED" | "VOTE_CHANGED",
  "pollId": "uuid",
  "userId": "uuid",
  "optionIds": ["uuid"],
  "previousOptionIds": ["uuid"],  // for change
  "idempotencyKey": "string",
  "clientTimestamp": "ISO8601",
  "serverTimestamp": "ISO8601",
  "deviceFingerprint": "string",
  "ipAddress": "string"
}

Topic: votes.aggregated (compacted, latest count per option)
Key: pollId:optionId
Value: { "count": long, "updatedAt": "ISO8601" }
```

#### OpenSearch — Poll Discovery
```json
{
  "mappings": {
    "properties": {
      "pollId": { "type": "keyword" },
      "title": { "type": "text", "analyzer": "standard" },
      "description": { "type": "text" },
      "creatorId": { "type": "keyword" },
      "category": { "type": "keyword" },
      "tags": { "type": "keyword" },
      "status": { "type": "keyword" },
      "visibility": { "type": "keyword" },
      "startsAt": { "type": "date" },
      "endsAt": { "type": "date" },
      "totalVotes": { "type": "long" },
      "location": { "type": "geo_point" }  // optional, for local polls
    }
  }
}
```

### Indexing Strategy
| Table | Index | Query Pattern |
|-------|-------|---------------|
| `polls` | `(creator_id, created_at DESC)` | "My polls" |
| `polls` | `(status, starts_at, ends_at)` | "Open polls now" |
| `polls` | `(visibility) WHERE public` | Public discovery |
| `options` | `(poll_id, display_order)` | Poll detail + options |
| `votes` | `(poll_id, created_at)` | Poll vote history |
| `votes` | `(user_id, created_at DESC)` | User's vote history |
| `votes` | Unique `(user_id, poll_id)` | Prevent double vote (single-choice) |
| `votes` | Unique `(user_id, option_id)` | Prevent double vote per option (multi) |

### Partitioning / Sharding
| Layer | Strategy |
|-------|----------|
| **PostgreSQL (Aurora)** | Single writer, read replicas for scaling reads. Polls table < 1TB, fits in Aurora. Partition `votes` by `poll_id` hash (pg_partman) if > 100M rows. |
| **Redis Cluster** | 100+ shards. Hot poll options → sharded counters (N=10 shards per option). Key: `poll:{pollId}:option:{optionId}:shard:{hash(userId) % N}`. |
| **Kafka** | 100 partitions by `pollId` hash. Ensures per-poll ordering for correct aggregation. |
| **OpenSearch** | Index per month (time-based), shards by `pollId` hash. |

### Data Lifecycle
| Data | Hot Retention | Cold/Archive | Deletion |
|------|---------------|--------------|----------|
| **Polls** | Forever (Aurora) | — | Soft delete (status=archived), GDPR purge on request |
| **Votes** | 1 year (Aurora) | S3 Parquet (Glacier) | Anonymize userId after 2 years (keep for analytics) |
| **Kafka Events** | 7 days (MSK) | S3 (Glacier Deep Archive) | 7 years for audit/compliance |
| **Redis Counters** | Poll open + 24h | Persisted to Aurora via worker | Auto-expire (TTL) |
| **Analytics** | 2 years (TimescaleDB) | S3 (Glacier) | Aggregate to yearly rollups after 2 years |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Clients"]
        Web[Web App]
        Mobile[Mobile App]
        Embed[Embed Widget]
        API_Consumer[API Consumers]
    end

    subgraph Edge["Edge Layer"]
        DNS[DNS / Route 53]
        CDN[CDN / CloudFront]
        WAF[WAF / Rate Limit]
        ALB[Load Balancer]
    end

    subgraph Gateway["API Gateway"]
        REST[REST API]
        WS[WebSocket / SSE]
        GraphQL[GraphQL (optional)]
    end

    subgraph Services["Core Services"]
        PollSvc[Poll Service]
        VoteSvc[Vote Service]
        ResultSvc[Result Service]
        AuthSvc[Auth Service]
        FraudSvc[Fraud Detection]
        NotifSvc[Notification Service]
    end

    subgraph Async["Async Processing"]
        Kafka[Event Log (Kafka)]
        AggWorker[Aggregation Workers]
        AnalyticsWorker[Analytics Workers]
        ExportWorker[Export Workers]
        NotifWorker[Notification Workers]
    end

    subgraph Storage["Data Layer"]
        PG[(PostgreSQL / Aurora)]
        Redis[(Redis Cluster)]
        KafkaStore[(Kafka / MSK)]
        OS[(OpenSearch)]
        S3[(S3 / Object Storage)]
        TSDB[(TimescaleDB / ClickHouse)]
    end

    Client --> DNS
    DNS --> CDN
    CDN --> WAF
    WAF --> ALB
    ALB --> Gateway
    Gateway --> PollSvc
    Gateway --> VoteSvc
    Gateway --> ResultSvc
    Gateway --> AuthSvc
    
    PollSvc --> PG
    PollSvc --> OS
    PollSvc --> Kafka
    
    VoteSvc --> PG
    VoteSvc --> Redis
    VoteSvc --> Kafka
    VoteSvc --> FraudSvc
    
    ResultSvc --> Redis
    ResultSvc --> PG
    ResultSvc --> WS
    
    Kafka --> AggWorker
    Kafka --> AnalyticsWorker
    Kafka --> ExportWorker
    Kafka --> NotifWorker
    
    AggWorker --> Redis
    AggWorker --> PG
    AnalyticsWorker --> TSDB
    ExportWorker --> S3
    NotifWorker --> NotifSvc
    
    FraudSvc --> Redis
    FraudSvc --> PG
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph Client["Clients"]
        Web[Web App]
        Mobile[Mobile App]
        Embed[Embed Widget]
    end

    subgraph Edge["AWS Edge"]
        Route53[Route 53<br/>Latency-based routing]
        CloudFront[CloudFront CDN<br/>Edge caching, WAF]
        WAF[AWS WAF<br/>Rate rules, IP reputation]
        ALB[Application Load Balancer<br/>TLS termination]
    end

    subgraph Gateway["API Layer"]
        APIGW[API Gateway<br/>REST + WebSocket]
        AppSync[AWS AppSync<br/>GraphQL Subscriptions]
    end

    subgraph Compute["Compute (Serverless First)"]
        LambdaPoll[Lambda: Poll CRUD]
        LambdaVote[Lambda: Vote Ingestion]
        LambdaResult[Lambda: Result Query]
        LambdaWS[Lambda: WebSocket Handler]
        FargateAgg[ECS Fargate: Aggregation Workers]
        FargateAnalytics[ECS Fargate: Analytics Workers]
    end

    subgraph Async["Event Backbone"]
        MSK[Amazon MSK<br/>Kafka: votes.raw, votes.aggregated]
        EventBridge[EventBridge<br/>Poll lifecycle events]
        StepFn[Step Functions<br/>Export/Analytics workflows]
        SQS[SQS<br/>DLQ, Export queue]
        SNS[SNS<br/>Fan-out to push/email]
    end

    subgraph Data["Data Layer"]
        Aurora[Aurora PostgreSQL<br/>Multi-AZ, Read Replicas]
        ElastiCache[ElastiCache Redis<br/>Cluster Mode, Multi-AZ]
        OpenSearch[Amazon OpenSearch<br/>Poll discovery]
        S3[S3 Standard + IA + Glacier<br/>Exports, Archives, Media]
        Timestream[Timestream / Redshift<br/>Time-series Analytics]
        DDB[DynamoDB<br/>Idempotency keys, Session state]
    end

    subgraph Security["Security & Observability"]
        Cognito[Cognito / OIDC<br/>Auth]
        Secrets[Secrets Manager<br/>DB creds, API keys]
        KMS[KMS<br/>Encryption keys]
        CloudWatch[CloudWatch<br/>Metrics, Logs, Alarms]
        XRay[X-Ray<br/>Distributed Tracing]
        GuardDuty[GuardDuty<br/>Threat Detection]
    end

    Client --> Route53
    Route53 --> CloudFront
    CloudFront --> WAF
    WAF --> ALB
    ALB --> APIGW
    ALB --> AppSync
    
    APIGW --> LambdaPoll
    APIGW --> LambdaVote
    APIGW --> LambdaResult
    APIGW --> LambdaWS
    AppSync --> LambdaPoll
    AppSync --> LambdaResult
    
    LambdaPoll --> Aurora
    LambdaPoll --> OpenSearch
    LambdaPoll --> MSK
    LambdaPoll --> EventBridge
    
    LambdaVote --> Aurora
    LambdaVote --> ElastiCache
    LambdaVote --> MSK
    LambdaVote --> DDB
    LambdaVote --> LambdaFraud[Lambda: Fraud Check]
    
    LambdaResult --> ElastiCache
    LambdaResult --> Aurora
    LambdaWS --> ElastiCache
    LambdaWS --> APIGW[Management API]
    
    MSK --> FargateAgg
    MSK --> FargateAnalytics
    EventBridge --> StepFn
    StepFn --> FargateAnalytics
    StepFn --> SQS
    SQS --> LambdaExport[Lambda: Export Generator]
    LambdaExport --> S3
    SNS --> LambdaPush[Lambda: Push Notification]
    
    Cognito --> APIGW
    Secrets --> LambdaPoll
    Secrets --> LambdaVote
    KMS --> Aurora
    KMS --> ElastiCache
    KMS --> S3
    CloudWatch --> All
    XRay --> All
```

### Component Responsibilities

| Component | Responsibility | Scaling Strategy |
|-----------|----------------|------------------|
| **API Gateway** | Request routing, auth validation, throttling, request/response transformation | Managed, auto-scales |
| **Poll Service (Lambda)** | Poll CRUD, settings, lifecycle, search indexing | Concurrent executions, reserved concurrency for bursts |
| **Vote Service (Lambda)** | Vote validation, idempotency check, fraud signals, counter increment, event emit | High concurrency (10K+), provisioned concurrency for cold start |
| **Result Service (Lambda)** | Real-time count reads, WebSocket connection management | Connection count drives scaling |
| **Aggregation Workers (Fargate)** | Consume Kafka, compute exact counts, update Redis + Aurora, handle sharded counter merge | Horizontal: partition count = consumer count |
| **Fraud Detection (Lambda + Fargate)** | Real-time: rate limits, device fingerprinting. Batch: ML model for coordinated voting | Real-time: Lambda. Batch: Scheduled Fargate |
| **Notification Service** | WebSocket push, push notifications (FCM/APNs), email | Fan-out via SNS + Lambda |
| **Aurora PostgreSQL** | Source of truth for polls, votes, users. ACID guarantees. | Read replicas (5+), partition votes table |
| **ElastiCache Redis** | Hot counters, sorted sets, pub/sub, rate limits, session state | Cluster mode (100 shards), read replicas |
| **MSK (Kafka)** | Immutable vote event log, exactly-once semantics, replay for recovery | 100 partitions, tiered storage to S3 |
| **OpenSearch** | Poll search, discovery, trending | Dedicated master nodes, data nodes auto-scale |
| **Timestream/Redshift** | Time-series analytics, rollups, dashboards | Serverless auto-scale |

### Communication Patterns

| Interaction | Pattern | Protocol | Why |
|-------------|---------|----------|-----|
| Client → Vote | Sync request/response | HTTPS (REST) | Immediate acknowledgment, idempotency |
| Client → Results (live) | Server push | WebSocket / SSE | Sub-second updates, bidirectional |
| Vote Service → Counter | Async fire-and-forget | Redis INCR (local) + Kafka emit | Low latency, durability via Kafka |
| Aggregation → Redis/Aurora | Async batch | Kafka consumer → DB writes | Throughput, exactly-once |
| Poll Service → Search | Async CDC | Kafka → OpenSearch indexer | Decouple write latency from indexing |
| Fraud → Vote Service | Sync check | Lambda invoke (sync) | Block vote before counting |
| Export → S3 | Async workflow | Step Functions → Lambda → S3 | Long-running, retryable, auditable |

### Request / Data Flow: Cast Vote (Critical Path)

```mermaid
sequenceDiagram
    participant Client
    participant APIGW as API Gateway
    participant LambdaVote as Vote Lambda
    participant Redis as ElastiCache Redis
    participant DDB as DynamoDB (Idempotency)
    participant Fraud as Fraud Lambda
    participant Kafka as MSK
    participant Aurora as Aurora PG
    participant AggWorker as Aggregation Worker

    Client->>APIGW: POST /vote {pollId, optionIds, idempotencyKey}
    APIGW->>LambdaVote: Invoke (auth validated)
    
    par Idempotency Check
        LambdaVote->>DDB: GetItem(keyHash)
        alt Key exists, completed
            DDB-->>LambdaVote: Return saved response
            LambdaVote-->>APIGW: 200 OK (cached result)
        else Key exists, in_progress
            DDB-->>LambdaVote: 409 Conflict
            LambdaVote-->>APIGW: 409 Retry Later
        else Key not found
            DDB-->>LambdaVote: PutItem(status=in_progress)
    end
    
    par Fraud Check (async, non-blocking for known users)
        LambdaVote->>Fraud: InvokeAsync {userId, ip, fingerprint, pollId}
        Fraud-->>LambdaVote: {riskScore, action: allow|challenge|block}
    end
    
    alt Fraud = block
        LambdaVote->>DDB: UpdateItem(status=failed)
        LambdaVote-->>APIGW: 403 Forbidden
    else Fraud = challenge
        LambdaVote->>DDB: UpdateItem(status=challenge)
        LambdaVote-->>APIGW: 429 CAPTCHA Required
    else Fraud = allow
        LambdaVote->>Redis: INCR sharded counter(s)
        LambdaVote->>Kafka: Produce VoteEvent (pollId key)
        LambdaVote->>DDB: UpdateItem(status=completed, response)
        LambdaVote-->>APIGW: 200 OK {voteId, snapshot}
    end
    
    Note over Kafka,AggWorker: Async, exactly-once
    Kafka->>AggWorker: Consume batch (per partition)
    AggWorker->>Redis: Merge sharded counters → exact count
    AggWorker->>Aurora: UPSERT votes table + update option.vote_count
    AggWorker->>Kafka: Produce to votes.aggregated (compacted)
```

### Technology Choices Justification

| Choice | Alternatives Considered | Reason for Selection |
|--------|------------------------|---------------------|
| **Aurora PostgreSQL** | DynamoDB, CockroachDB, Spanner | Relational vote integrity, JSONB flexibility, Aurora Serverless v2 for cost, multi-AZ HA |
| **ElastiCache Redis Cluster** | Memcached, DynamoDB DAX, Redis Enterprise | Sorted sets, pub/sub, Lua scripting, sharded counters, Multi-AZ |
| **MSK (Kafka)** | Kinesis, EventBridge, Pulsar | Exactly-once, log retention, replay, ecosystem, tiered storage |
| **Lambda (Vote/Poll)** | ECS Fargate, EC2 ASG, Cloud Run | Scale-to-zero, per-request billing, 10K+ concurrency, low cold start with provisioned |
| **Fargate (Workers)** | Lambda (max 15 min), EC2, Batch | Long-running aggregation, exactly-once stateful processing, custom runtimes |
| **AppSync (GraphQL)** | Pure WebSocket Lambda, Pusher, Ably | Managed subscriptions, offline support, fine-grained auth |
| **Timestream** | ClickHouse, InfluxDB, Redshift | Serverless time-series, built-in retention/downsampling, SQL compatible |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Cast Vote (Step-by-Step)

```mermaid
flowchart TD
    A[Client: POST /vote] --> B{API Gateway: Auth + Rate Limit}
    B -->|Valid| C[Vote Lambda]
    C --> D[Idempotency Check: DynamoDB]
    D -->|Duplicate| E[Return Cached Result]
    D -->|New| F[Fraud Check: Lambda]
    F -->|Block| G[Return 403]
    F -->|Challenge| H[Return 429 + CAPTCHA]
    F -->|Allow| I[Redis: INCR Sharded Counter]
    I --> J[Kafka: Produce VoteEvent]
    J --> K[DynamoDB: Mark Idempotency Complete]
    K --> L[Return 200 + Snapshot]
    
    J --> M[Kafka Partition by pollId]
    M --> N[Aggregation Worker per Partition]
    N --> O[Merge Sharded Counters]
    O --> P[Redis: Set Exact Count]
    O --> Q[Aurora: UPSERT Vote + Update Option Count]
    Q --> R[Kafka: votes.aggregated Compacted Topic]
```

**Detailed Steps:**
1. **Client** sends vote with `Idempotency-Key` (UUID v4), optionIds, device fingerprint
2. **API Gateway** validates JWT, checks WAF rules (IP rate limit), forwards to Vote Lambda
3. **Vote Lambda** computes `keyHash = SHA256(idempotencyKey:userId:pollId)`
4. **DynamoDB** `GetItem(keyHash)`:
   - Found + `status=completed` → return saved response (200)
   - Found + `status=in_progress` → return 409 (retry after backoff)
   - Not found → `PutItem(keyHash, status=in_progress, requestHash, TTL=24h)`
5. **Fraud Lambda** (async, non-blocking for low-risk users):
   - Check Redis rate limits: `IP:votes/min`, `User:votes/min`, `Device:votes/min`
   - Device fingerprint reputation (ML model score)
   - Behavioral: vote velocity, pattern similarity to known bots
   - Returns `{action: allow|challenge|block, riskScore}`
6. **If allow**: 
   - Redis: `INCR poll:{pollId}:option:{optionId}:shard:{hash(userId)%N}` (N=10 for hot options)
   - Kafka: `produce(votes.raw, key=pollId, value=VoteEvent)`
   - DynamoDB: `UpdateItem(keyHash, status=completed, response=snapshot)`
   - Return 200 with current snapshot (from Redis shards sum)
7. **Aggregation Worker** (per Kafka partition):
   - Consumes batch, groups by `pollId:optionId`
   - For each: reads all shard keys from Redis, sums → exact count
   - Redis: `SET poll:{pollId}:option:{optionId}:count exactCount`
   - Redis: `ZADD poll:{pollId}:leaderboard optionId exactCount`
   - Aurora: `INSERT INTO votes ... ON CONFLICT DO NOTHING` + `UPDATE options SET vote_count = exactCount`
   - Kafka: `produce(votes.aggregated, key=pollId:optionId, value={count, updatedAt})`

### Concurrency Handling

**Hot Counter Problem** (viral poll option receiving 50K votes/sec):
- **Sharded Counters**: Split each option counter into N=10-100 shards. Writer hashes `userId` to pick shard. Reader sums all shards (Lua script for atomicity).
- **Write Path**: `INCR` on single shard → O(1), no contention.
- **Read Path**: Aggregation worker merges shards every 100ms → exact count in Redis.
- **Burst Absorption**: Kafka buffers 100K+ events/sec; workers consume at sustainable rate.

**Vote Change / Retraction**:
- Client sends `DELETE /vote` or `POST /vote` with new options (if `allowVoteChange=true`)
- Idempotency key **must be new** (different logical operation)
- Vote Lambda: 
  1. Check existing vote in Aurora (by `userId:pollId`)
  2. If retracting: `DECR` old option shards, Kafka `VOTE_RETRACTED` event
  3. If changing: `DECR` old, `INCR` new, Kafka `VOTE_CHANGED` with `previousOptionIds`
  4. Aggregation worker handles delta correctly

**Optimistic Locking** (Poll settings update):
- `polls.version` column incremented on each update
- `UPDATE polls SET ..., version = version + 1 WHERE poll_id = ? AND version = ?`
- Prevents lost updates from concurrent admin edits

### Consistency Model

| Data | Model | Rationale |
|------|-------|-----------|
| **Vote recorded (user perspective)** | **Strong (Linearizable)** | User must see their vote counted immediately. Sync acknowledgment after Kafka ack + Redis INCR. |
| **Vote count (real-time display)** | **Eventual (≤ 500ms)** | Aggregation worker merges shards ~100ms, WebSocket push ~50ms. Staleness acceptable for live UI. |
| **Vote count (historical/export)** | **Strong** | Aggregation worker writes exact count to Aurora in same transaction as vote insert. |
| **Poll metadata** | **Strong** | Creator edits must be linearizable. Aurora primary. |
| **Search index** | **Eventual (seconds)** | Async CDC via Kafka → OpenSearch. Brief staleness acceptable. |
| **Analytics/rollups** | **Eventual (minutes-hours)** | Batch workers, downsampled. Not user-facing real-time. |

**Why not strong consistency everywhere?**
- 100K votes/sec on single counter requires coordination (Paxos/Raft) → latency > 100ms, throughput limited
- Eventual on display saves 10x infrastructure cost, user perceives "real-time"
- Strong on durability (Kafka + Aurora) ensures zero vote loss

### Caching Strategy

| Cache Layer | What | TTL | Invalidation | Consistency |
|-------------|------|-----|--------------|-------------|
| **Redis (Counter)** | Sharded counts, exact merged count, leaderboard | Poll open + 1h | Auto-expire, worker refreshes | Eventual (worker is source of truth) |
| **Redis (Poll Metadata)** | Poll detail, options, settings | 5 min | `PollUpdated` event → `DEL` | Eventual |
| **CloudFront** | Poll embed widget, static assets | 1 hr (widget), 1 yr (assets) | Cache key includes poll version | Eventual |
| **API Gateway Cache** | GET /polls/{id} (public polls) | 30 sec | N/A (short TTL) | Eventual |
| **Client (SW/IndexedDB)** | Offline vote queue, viewed polls | 24 hr | Service worker update | Eventual |

**Cache-Aside Pattern** for poll metadata:
```python
def get_poll(poll_id):
    cached = redis.get(f"poll:{poll_id}")
    if cached: return json.loads(cached)
    poll = aurora.query("SELECT * FROM polls WHERE poll_id = ?", poll_id)
    redis.setex(f"poll:{poll_id}", 300, json.dumps(poll))
    return poll
```

**Write-Through** for counters: Vote Lambda writes Redis shard immediately, worker reconciles.

### Asynchronous Processing

**Kafka Topics & Consumers:**
```
votes.raw (100 partitions, 7-day retention)
  └── Aggregation Workers (100 consumers, 1 per partition)
        → Redis (exact counts)
        → Aurora (vote records + option counts)
        → votes.aggregated (compacted, latest count per option)

votes.raw
  └── Analytics Workers (separate consumer group)
        → Timestream (time-series: votes/min, by demographic)
        → S3 (Parquet for ML training)

poll.lifecycle (EventBridge → Kafka)
  └── Search Indexer → OpenSearch
  └── Notification Worker → SNS (poll starting/ending alerts)

export.jobs (SQS)
  └── Export Worker → S3 (CSV/JSON) → Presigned URL → Email/Webhook
```

**Exactly-Once Semantics:**
- **Kafka Transactions**: Aggregation worker uses `initTransactions()`, `sendOffsetsToTransaction()`, `commitTransaction()` — ensures vote processed exactly once even on worker crash.
- **Idempotent Writes**: Aurora `INSERT ... ON CONFLICT DO NOTHING` (unique `vote_id`), Redis `SET` (idempotent).
- **Deduplication**: `idempotency_key` in vote record prevents double-count from client retry.

**Dead Letter Queue:**
- Failed aggregation messages → `votes.raw.dlq` (SQS)
- Alert on DLQ depth > 100
- Manual replay after fix

**Ordering Guarantees:**
- Partition by `pollId` → all votes for a poll go to same partition → processed in order
- Critical for vote change/retraction (must see prior vote)

### Failure Scenarios

| Failure | Detection | Recovery | Data Loss Risk |
|---------|-----------|----------|----------------|
| **Vote Lambda crash** | Lambda timeout/error metric | Client retries with same idempotency key → DynamoDB returns in_progress → 409 → client retries → succeeds | None (idempotency) |
| **Redis node failure** | ElastiCache auto-failover (Multi-AZ) | Replica promoted < 30s. Sharded counters on other shards unaffected. | None (Kafka has source of truth) |
| **Aggregation worker crash** | Consumer lag metric, heartbeat | Kubernetes/Fargate restarts task. Resumes from last committed offset. | None (Kafka transaction) |
| **Kafka broker down** | MSK multi-AZ, ISR reassignment | Producer retries (acks=all). Brief latency spike. | None (acks=all, min.insync.replicas=2) |
| **Aurora primary failover** | RDS auto-failover (60-120s) | Read replica promoted. Lambda retries with backoff. | None (synchronous replication) |
| **Network partition (client)** | Client timeout | Client retries with exponential backoff + jitter. Idempotency key ensures safety. | None |
| **Fraud Lambda timeout** | Lambda timeout | Vote Lambda treats as "allow" (fail-open for availability) + async recheck | Low (fraud caught in batch) |
| **WebSocket connection drop** | Client detects close | Client reconnects, fetches latest snapshot via REST, resumes WS | None (state in Redis) |

### Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **Hot option counter** | Redis CPU 100% on single shard | Increase shards (N=100), move to Lua script for atomic multi-shard read |
| **Kafka partition skew** | One partition lagging (viral poll) | Increase partitions (pre-split), or use sticky partitioning with `pollId:optionId` |
| **WebSocket connection count** | Lambda WS handler memory/CPU | Connection sharding via consistent hashing, AppSync managed connections |
| **Aurora write throughput** | Vote insert latency > 100ms | Batch inserts in aggregation worker (1000 votes/txn), read replicas for queries |
| **DynamoDB idempotency hot key** | Throttling on popular poll | Use `pollId` as partition key, `keyHash` as sort key. Or Redis SETNX for hot polls. |
| **Fraud check latency** | Vote latency > 200ms | Async non-blocking for trusted users, sync only for new/suspicious |
| **Export job timeout** | Large poll export > 15 min | Chunked export via Step Functions Map state, parallel Lambda workers |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **API Gateway** | Managed | Automatic |
| **Vote Lambda** | Concurrent executions (10K default, request increase) | Invocation rate, provisioned concurrency for cold start |
| **Aggregation Workers (Fargate)** | Service auto-scaling (target tracking: Kafka consumer lag) | Consumer lag > 1000 per partition |
| **Redis Cluster** | Add shards (online resharding) | CPU > 70%, memory > 80%, hot key metrics |
| **Aurora Read Replicas** | Add replicas (max 15) | Read latency, CPU on primary |
| **Aurora Storage** | Auto-grow (10GB → 128TB) | Automatic |
| **MSK** | Add partitions (pre-planned), tiered storage | Partition count fixed at creation; plan for 10x peak |
| **OpenSearch** | Add data nodes, warm/cold tiers | Storage, query latency |
| **WebSocket (AppSync)** | Managed | Automatic |

### Load Balancing
- **ALB**: Round-robin for REST, least outstanding requests for WebSocket (sticky via cookie)
- **API Gateway**: Managed, distributes across Lambda invocations
- **Redis Cluster**: Client-side sharding (Redis Cluster protocol), keys distributed by hash slot
- **Kafka**: Producer partitions by `pollId` hash → even distribution unless viral poll (mitigate with pre-split)

### Fault Tolerance
- **Multi-AZ**: All stateful services (Aurora, ElastiCache, MSK, OpenSearch) deployed across 3 AZs
- **Retry with Backoff**: Exponential backoff (base 100ms, max 10s) + jitter on all downstream calls
- **Circuit Breaker**: Vote Lambda → Fraud Lambda (Hystrix/Resilience4j pattern). Open after 50% errors in 10s.
- **Graceful Degradation**:
  - Fraud service down → fail-open (allow vote, async recheck)
  - Redis down → read from Aurora (stale but correct), writes queue in Kafka
  - WebSocket down → fall back to SSE → fall back to polling (client-side)
- **Chaos Engineering**: Regular GameDays (AZ failure, Kafka broker loss, Redis failover)

### Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 5 min (single AZ), < 30 min (region) | Multi-AZ active-active, Route 53 health checks, Global Accelerator |
| **RPO (Recovery Point Objective)** | 0 (votes), < 1 min (metadata) | Synchronous Aurora replication, Kafka acks=all, MSK multi-AZ |
| **Backup** | Daily snapshots + continuous | Aurora: automated backups (35 days), point-in-time recovery. MSK: tiered storage to S3. |
| **Cross-Region DR** | Active-active (read), active-passive (write) | Aurora Global Database (primary + secondary), MSK MirrorMaker, S3 Cross-Region Replication |
| **Failover Testing** | Monthly | Automated failover drills, runbook validation |

**Multi-Region Active-Active (Read) / Active-Passive (Write):**
- Primary region: us-east-1 (writes)
- Secondary: eu-west-1, ap-southeast-1 (read replicas)
- Route 53 latency routing → clients hit nearest region for reads
- Writes routed to primary via API Gateway custom domain
- Aurora Global Database: < 1s replication lag
- Kafka MirrorMaker 2: active-active topics for analytics, active-passive for vote log

### Performance Optimization

| Optimization | Impact |
|--------------|--------|
| **Provisioned Concurrency (Vote Lambda)** | Eliminates cold starts (< 10ms p99) |
| **Redis Pipeline/Batch** | Aggregation worker: `MGET` shards, `MSET` exact counts |
| **Kafka Batch Consume** | `max.poll.records=500`, `fetch.min.bytes=1MB` → throughput |
| **Aurora Batch Insert** | `INSERT ... VALUES (...), (...), ...` 1000 rows/txn |
| **Connection Pooling** | RDS Proxy for Lambda → Aurora (reuse connections) |
| **WebSocket Compression** | `permessage-deflate` → 60% bandwidth reduction |
| **Result Snapshot in Vote Response** | Avoids extra round-trip for initial render |
| **Edge Caching (CloudFront)** | Poll embed widget cached at edge, 30s TTL |
| **Timestream Downsampling** | Auto rollup: 1min → 1hr → 1day → storage cost 90% less |

---

## 9. Security & Data Protection

### Authentication
- **Primary**: JWT (RS256) issued by Cognito / Auth0 / custom OIDC
- **Validation**: API Gateway Lambda Authorizer (cached 5 min) or native JWT authorizer
- **Token Contents**: `sub` (userId), `email`, `roles`, `exp`, `iat`, `poll_permissions` (optional)
- **Refresh**: Silent refresh via refresh token rotation

### Authorization
| Resource | Policy |
|----------|--------|
| **Poll CRUD** | Creator = `poll.creator_id` (owner), Admin = `role:admin` |
| **Vote** | Authenticated user, poll `status=open`, not already voted (unless `allowVoteChange`) |
| **Results** | Public poll: anyone. Private: creator + shared users. `showResults` setting respected. |
| **Analytics/Export** | Creator only |
| **Audit Log** | Admin only |
| **WebSocket** | Same as REST, validated on connect + per-message |

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.3 everywhere (ALB, API Gateway, MSK, Aurora, ElastiCache, inter-service mTLS) |
| **At Rest (Aurora)** | AWS KMS managed key (AES-256), envelope encryption |
| **At Rest (Redis)** | ElastiCache encryption at rest (KMS) |
| **At Rest (MSK)** | MSK encryption at rest (KMS) |
| **At Rest (S3)** | SSE-S3 (default) or SSE-KMS for exports |
| **Secrets** | Secrets Manager (DB passwords, API keys, JWT signing keys) with automatic rotation |

### PII / Sensitive Data
| Data | Handling |
|------|----------|
| **User Email** | Stored in Auth service only. Poll DB stores `userId` (UUID), not email. |
| **IP Address** | Stored in votes table for fraud. Hashed (SHA256) after 30 days. |
| **Device Fingerprint** | Hashed, not reversible. Used only for fraud scoring. |
| **Vote Choices** | Not PII (public poll). Private poll: encrypted at rest, access controlled. |
| **GDPR Right to Erasure** | Anonymize: `userId` → `anon_<hash>`, retain vote for integrity. Delete device/IP data. |
| **Data Minimization** | Collect only `userId`, `optionIds`, `timestamp`. No unnecessary fields. |

### Abuse Prevention
| Vector | Mitigation |
|--------|------------|
| **Bot Voting** | reCAPTCHA v3 / hCaptcha on suspicious traffic. Device fingerprinting (fingerprintjs). Behavioral ML model (vote velocity, pattern). |
| **Vote Buying / Coordinated Brigading** | Graph analysis: clusters of users voting same way from same ASN/geo. Reputation scoring. |
| **Sybil Attacks** | Phone verification (optional, per poll), email verification, social auth. |
| **Rate Limiting** | Per IP (100 votes/min), per User (10 votes/min), per Device (50 votes/min). Sliding window in Redis. |
| **Poll Spam** | Creator reputation, poll creation rate limit (10/day), content moderation (Perspective API). |
| **Result Manipulation** | Immutable Kafka log. Aggregation worker is single writer per partition. Audit trail. |

### Audit Logging
- **All Mutations**: CloudTrail for AWS API calls. Application audit log in Aurora (`audit_log` table) + Kafka (`audit.events`).
- **Logged**: Vote cast/change/retract, poll create/update/delete, admin actions, export requests, auth failures.
- **Format**: Structured JSON (userId, action, resource, resourceId, timestamp, ip, userAgent, result).
- **Retention**: 7 years (compliance). Immutable (append-only Kafka + WORM S3).
- **Access**: Admin only, SIEM integration (Splunk/Datadog/Security Lake).

---

## 10. Observability & Operations

### Metrics

| Category | Metrics | Target / Alert |
|----------|---------|----------------|
| **Business** | Votes/sec, Active polls, Unique voters, Vote change rate | Alert on 50% drop in votes/sec |
| **Latency** | Vote p50/p95/p99, Result WS push latency, Poll create latency | Vote p99 < 200ms, WS push < 500ms |
| **Availability** | API error rate (5xx), Lambda error rate, Kafka consumer lag | Error rate > 1%, Lag > 10k |
| **Infrastructure** | Lambda concurrency, Redis CPU/memory, Aurora CPU/IOPS, MSK broker disk | Auto-scale triggers |
| **Fraud** | Block rate, Challenge rate, CAPTCHA solve rate | Block rate > 5% → investigate |
| **WebSocket** | Active connections, Connection churn, Message delivery latency | Connections > 80% quota |

### Logging
- **Structured JSON**: All services log to stdout → CloudWatch Logs → OpenSearch (log analytics)
- **Correlation ID**: `X-Request-ID` propagated through all services (Lambda, Kafka headers, Aurora `application_name`)
- **Log Levels**: ERROR (failures), WARN (retries, fallbacks), INFO (key milestones), DEBUG (dev only)
- **Sampling**: High-volume paths (vote ingestion) sample 10% DEBUG, 100% ERROR/WARN

### Distributed Tracing
- **X-Ray**: Enabled on all Lambda, API Gateway, ALB, Aurora (RDS Proxy)
- **Trace Context**: W3C TraceContext headers propagated
- **Key Spans**: Vote ingestion (API GW → Lambda → Redis → Kafka → DynamoDB), Aggregation (Kafka → Worker → Redis → Aurora)
- **Sampling**: 10% default, 100% for errors, 100% for `X-B3-Flags: debug`

### Alerting
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| **VoteIngestionLatencyHigh** | Vote p99 > 500ms for 5min | P1 | Check Lambda concurrency, Redis CPU, Fraud Lambda latency |
| **KafkaConsumerLag** | Lag > 10k per partition for 10min | P1 | Scale aggregation workers, check worker errors |
| **RedisMemoryHigh** | Memory > 85% | P2 | Add shards, evict expired polls, check for memory leaks |
| **AuroraCPUHigh** | CPU > 80% for 15min | P2 | Add read replica, check slow queries, enable RDS Proxy |
| **WebSocketConnectionDrop** | > 10% connections drop in 1min | P2 | Check AppSync/Lambda WS errors, network issues |
| **FraudBlockRateHigh** | Block rate > 10% | P3 | Review fraud rules, check for false positives |
| **DLQDepth** | DLQ messages > 100 | P2 | Inspect DLQ, fix root cause, replay |

### Operational Recovery
| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **Vote counts wrong** | Compare Kafka `votes.raw` replay vs Redis vs Aurora | Replay aggregation from Kafka offset, update Redis/Aurora |
| **Redis data lost** | Failover occurred, shards not synced | Rebuild from Kafka `votes.aggregated` compacted topic + Aurora |
| **Poll stuck in "scheduled"** | EventBridge rule failed, Lambda error | Manual trigger via admin API, fix EventBridge rule |
| **WebSocket not updating** | Pub/sub broken, connection registry stale | Restart Lambda WS handler, check Redis pub/sub, reconnect clients |
| **Export job stuck** | Step Functions execution failed | Check Lambda logs, retry from failed state, increase timeout |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Rejected |
|----------|-----------|----------------------|
| **Sharded Counters in Redis** | Handles 100K votes/sec on single option. Linear write scaling. | Single Redis INCR (hot key bottleneck), DynamoDB atomic counter (latency, cost), CRDT (complexity) |
| **Kafka as Source of Truth** | Immutable, replayable, exactly-once, decouples ingestion from aggregation | Direct DB writes (no replay, coupling), Kinesis (less ecosystem, no transactions), EventBridge (no ordering guarantee) |
| **Eventual Consistency for Display** | 500ms staleness imperceptible, 10x cost savings vs strong | Strong consistency everywhere (requires distributed locks/Paxos, kills throughput) |
| **Lambda for Vote Ingestion** | Scale-to-zero, per-request billing, 10K+ concurrency, low latency with provisioned | Fargate (cold start, min 1 task), EC2 (ops burden), Cloud Run (vendor lock-in) |
| **Aurora for Vote Durability** | ACID, relational queries, JSONB, multi-AZ, Serverless v2 | DynamoDB (no relational integrity, expensive scans), CockroachDB (ops complexity) |
| **AppSync for WebSocket** | Managed connections, GraphQL subscriptions, fine-grained auth, offline | Raw Lambda WS (connection management burden), Pusher/Ably (cost, vendor lock-in) |
| **Idempotency Keys in DynamoDB** | Single-digit ms latency, TTL auto-cleanup, conditional writes | Redis (no durability), Aurora (higher latency, connection pooling) |
| **Fraud Check Async (Fail-Open)** | Vote latency < 200ms even if fraud service slow. Batch catches coordinated attacks. | Sync fraud check (adds 50-200ms, availability risk) |

### Alternatives Considered

| Alternative | Why Not Selected |
|-------------|------------------|
| **DynamoDB for Votes** | No native unique constraint on `(userId, pollId)` without GSI. Vote change requires transaction. Cost at 100K writes/sec high. |
| **Cassandra for Counters** | Counter type not idempotent on retry. Read repair latency. Operational complexity. |
| **CRDT (Riak/Redis CRDT)** | Overkill for counter. Last-write-wins loses votes. No audit trail. |
| **PostgreSQL Advisory Locks** | Doesn't scale to 100K/sec. Single writer bottleneck. |
| **WebSocket on EC2/ECS** | Connection management (sticky sessions, drain, health checks) is undifferentiated heavy lifting. |
| **GraphQL for All APIs** | Overhead for simple CRUD. REST + WebSocket is simpler. GraphQL only for complex queries (analytics). |
| **Blockchain for Audit** | Throughput, latency, cost incompatible. Centralized Kafka + Aurora provides sufficient auditability. |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation Path |
|------------|--------|-----------------|
| **Single Poll Viral Limit** | One poll with 1 option at 100K votes/sec → 1 Kafka partition hot | Pre-split partitions for known events, `pollId:optionId` partitioning |
| **WebSocket Scale** | 1M connections → AppSync quota, Lambda WS memory | Shard by pollId, use AppSync enterprise, or dedicated WS fleet (Gorilla/ws) |
| **Aggregation Worker Lag** | Burst > worker capacity → result staleness > 1s | Horizontal scale (more partitions/consumers), priority queue for live polls |
| **Fraud False Positives** | Legitimate users blocked | Human review queue, appeal flow, model retraining |
| **Cross-Region Write Latency** | Active-active writes conflict | Active-passive for writes, active-active for reads only |
| **GDPR Erasure vs Audit** | Can't delete votes (integrity) | Anonymize userId, retain hash for deduplication |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **Ranked-Choice Voting (IRV/STV)** | High | New poll type, complex tally algorithm |
| **Token-Gated / Weighted Voting** | Medium | DAO governance, NFT voting power |
| **End-to-End Verifiable Voting** | High | Cryptographic receipts, zero-knowledge proofs |
| **ML-Powered Fraud Detection** | Medium | Real-time graph neural net on vote stream |
| **Poll Templates / Wizard** | Low | UX improvement, faster creation |
| **Real-time Demographic Breakdowns** | Medium | Age/gender/location analytics (opt-in) |
| **Offline-First Mobile SDK** | Medium | Queue votes offline, sync on reconnect |
| **Cost Attribution / Chargeback** | Low | Per-poll cost tracking for multi-tenant |

---

## Interview Summary

### Core Architectural Decisions (3-5 Most Important)

1. **Sharded Counters + Kafka for Vote Ingestion** — Decouples high-throughput write path (100K votes/sec) from durable storage. Redis shards absorb burst; Kafka provides immutable log for replay, audit, and exactly-once aggregation.

2. **Eventual Consistency for Real-Time Display, Strong for Durability** — Users see their vote instantly (Redis INCR), live results update within 500ms (worker merge), but exact counts are guaranteed in Aurora via transactional aggregation. This balances UX with correctness.

3. **Idempotency Keys at Every Write Boundary** — Client-generated keys in DynamoDB prevent double-voting on retry. Combined with Kafka transactions and Aurora unique constraints, achieves exactly-once semantics end-to-end.

4. **Managed Serverless First (Lambda, AppSync, Aurora Serverless v2)** — Eliminates capacity planning for unpredictable viral traffic. Pay-per-request aligns cost with usage. Provisioned concurrency handles cold starts.

5. **Multi-Layer Fraud Defense** — Sync rate limits (Redis) + async ML scoring (Lambda) + batch graph analysis (Fargate) + fail-open design. Defense in depth without adding latency to happy path.

### Biggest Technical Challenges

1. **Hot Key Problem** — A single viral poll option receiving 50K+ votes/sec. Solved by sharded counters (N=10-100 shards per option) with Lua-scripted atomic merge.

2. **Exactly-Once at Scale** — Network failures cause retries; duplicates must not inflate counts. Solved by idempotency keys (client→DynamoDB), Kafka transactions (worker), and Aurora unique constraints (vote record).

3. **Real-Time Fan-Out to 1M WebSockets** — Pushing updates to millions of concurrent viewers. Solved by AppSync managed subscriptions + Redis pub/sub with consistent hashing for connection registry.

4. **Fraud Without Latency** — Blocking bots without slowing legitimate votes. Solved by async non-blocking fraud check for trusted users, sync only for suspicious, fail-open default.

5. **Cross-Region Consistency** — Global users need low latency; votes must be globally consistent. Solved by active-passive writes (primary region) + active-active reads (Aurora Global Database) + Route 53 latency routing.

### Key Trade-offs

| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Latency** | Eventual for display (500ms) | Strong consistency on live numbers |
| **Cost vs Simplicity** | Serverless managed services | Vendor lock-in (AWS), less control |
| **Fraud Strictness vs Availability** | Fail-open (allow vote, async recheck) | Some fraud votes counted temporarily |
| **Real-Time vs Batch Analytics** | Separate pipelines | Dual maintenance, eventual sync |
| **Sharded Counters vs Simplicity** | N shards per option | Read complexity (sum shards), worker merge logic |

### Potential Follow-up Questions

1. **"How would you handle a poll that goes viral unexpectedly (1M votes/sec)?"**
   - Pre-split Kafka partitions for known events, emergency partition split not possible → use `pollId:optionId` as partition key from start, increase shards to 100, add priority consumer group.

2. **"What if the aggregation worker falls behind by hours?"**
   - Consumer lag alert → auto-scale Fargate tasks. If persistent, pause non-live poll aggregation, prioritize live polls. Replay from Kafka is always possible.

3. **"How do you prevent a user from voting multiple times across devices?"**
   - Authenticated: `userId` unique constraint. Anonymous: device fingerprint + IP + CAPTCHA. Not foolproof without identity verification.

4. **"What changes for ranked-choice voting?"**
   - Vote payload: ranked array `[opt_3, opt_1, opt_2]`. Tally algorithm (IRV/STV) runs as batch job after poll closes. Real-time shows first-choice only.

5. **"How do you audit a contested election?"**
   - Kafka `votes.raw` is immutable source of truth. Replay from offset 0 → reconstruct exact counts. Export to independent auditor. Cryptographic hash chain on Kafka records.

6. **"What if Redis loses data during failover?"**
   - ElastiCache Multi-AZ with replica. On failover, rebuild counters from Kafka `votes.aggregated` compacted topic (latest per key) + Aurora. Worker reprocesses recent window.

7. **"How do you handle poll results export for 100M votes?"**
   - Step Functions Map state → parallel Lambda workers each export a partition → write CSV parts to S3 → manifest file → presigned URL. Streaming, not memory-bound.

8. **"What's the cost at peak?"**
   - Lambda: 100K invocations/sec × $0.20/M = $7.20/hr. MSK: 100 partitions × $0.21/hr = $21/hr. Redis: 50 shards × $0.33/hr = $16.50/hr. Aurora: ~$5/hr. Total ~$50/hr peak, ~$5/hr average.

---

*Document Version: 1.0*  
*Generated: 2025*  
*Template: Generic_format.md v1.0*