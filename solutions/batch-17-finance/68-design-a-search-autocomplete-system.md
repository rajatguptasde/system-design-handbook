# System Design: Search Autocomplete System

## 1. Problem Understanding

### Problem Statement
Design a search autocomplete (typeahead) system that returns the top-k ranked query suggestions as a user types a prefix. The system must serve suggestions within **sub-50ms latency** (ideally <100ms end-to-end) so they appear before the next keystroke, handle **high read throughput** (millions of QPS), and reflect trending queries within minutes to hours.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| Matching position? | Prefix-only (beginning of query), not infix/substring |
| Number of suggestions? | Top 5–10 per request |
| Ranking signal? | Historical query frequency with time-decay weighting; recent searches weighted more |
| Spell check / autocorrect? | Out of scope |
| Languages? | English primary; Unicode support for multi-language extension |
| Capitalization / special chars? | Normalize to lowercase alphanumeric; strip accents/diacritics |
| Scale? | 10M DAU, ~1B searches/day, ~10B suggestion requests/day |
| Freshness requirement? | Trending queries visible within minutes; full rebuild daily/weekly |
| Personalization? | Optional: blend user history with global rankings |
| Offensive content filtering? | Required: blocklist at build time + fast removal path |

### Scope & Assumptions
**In Scope:**
- Prefix-based suggestion retrieval (top-k per prefix)
- Global popularity ranking with time-decay scoring
- Trending/real-time overlay for breaking queries
- Multi-language support via separate prefix maps
- Offensive content filtering (blocklist + fast removal)
- Personalization via user history merge (private, non-cached)

**Out of Scope:**
- Spell check / autocorrect / fuzzy matching
- Semantic/vector-based suggestions (different problem: "Design Semantic Search")
- Full-text search results (that's the downstream search engine)
- Query understanding / intent classification
- Voice/input-method-specific handling

### Actors / User Roles
| Actor | Interaction |
|-------|-------------|
| End User (Browser/App) | Types prefix → receives suggestions via `/suggest` |
| Search Logger | Async writes completed queries to log pipeline |
| Data Pipeline | Aggregates logs → computes scores → builds prefix map snapshots |
| Content Moderator | Manages blocklist; triggers emergency removals |
| Platform Engineer | Operates shards, monitors latency, tunes ranking weights |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Given a prefix string, return top 10 ranked suggestions | P0 |
| FR2 | Rank by time-decayed frequency (recent searches weighted higher) | P0 |
| FR3 | Reflect trending queries within 5–15 minutes | P1 |
| FR4 | Support per-language prefix maps (ISO 639-1 code) | P1 |
| FR5 | Filter offensive/unsafe suggestions via blocklist | P0 |
| FR6 | Fast removal of specific suggestions (< 1 min propagation) | P1 |
| FR7 | Optional: merge user's recent search history into results | P2 |
| FR8 | Log completed searches for model training / analytics | P0 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | End-to-end latency (p99) | < 100 ms (edge cache hit < 20 ms) |
| NFR2 | Availability | 99.99% (graceful degradation: stale/empty suggestions) |
| NFR3 | Read throughput (peak) | 250,000 QPS sustained |
| NFR4 | Write throughput (log ingestion) | 15,000 writes/sec |
| NFR5 | Data freshness (full rebuild) | Daily; trending overlay every 5 min |
| NFR6 | Storage (prefix map + metadata) | ~200 GB hot, ~2 TB cold |
| NFR7 | Consistency | Eventual for suggestions; strong for blocklist removals |
| NFR8 | Multi-region latency | < 50 ms added for cross-region fallback |

### Out of Scope
- Spell correction, fuzzy prefix matching
- Semantic similarity / vector search
- Real-time collaborative filtering
- Query categorization / intent detection
- A/B testing framework for ranking models (separate system)

---

## 3. Capacity Estimation

### Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| DAU | 10M | Given |
| Searches/day | 1B | 100 searches/user/day (heavy search product) |
| Avg query length | 20 chars | Industry standard |
| Requests per search | 10 | 1 request per 2 chars typed, after debounce |
| **Suggestion requests/day** | **10B** | 1B × 10 |
| **Avg QPS** | **116K** | 10B / 86,400 |
| **Peak QPS (2×)** | **232K** | Diurnal + events |
| Completed search logs/day | 1B | 1 per search |
| Log write QPS | 11.6K | 1B / 86,400 |

### Read/Write Ratio
- **Read-heavy**: ~20:1 (suggestion requests : log writes)
- Suggestion path: **zero writes** on hot path (precomputed snapshots)
- Write path: async log ingestion → aggregation → snapshot build

### Storage Estimation
| Component | Calculation | Size |
|-----------|-------------|------|
| Distinct queries (after rare filter) | 100M | — |
| Avg prefixes per query | 15 (capped at 20) | — |
| Unique prefixes (deduped) | ~500M | Shared prefixes reduce 100M×15 |
| Entry size: prefix (20B) + 10×(suggestion_id 8B + score 4B) | 140 B | — |
| **Prefix map (hot)** | 500M × 140 B | **~70 GB** |
| With replication (3×) + overhead | — | **~210 GB** |
| Query counts table (hourly buckets, 168 hrs) | 100M × 168 × 8 B | ~134 GB |
| Suggestion metadata (text, lang, flags) | 100M × 50 B | ~5 GB |
| Trending overlay (top 1M prefixes × 10) | 1M × 140 B | ~140 MB |
| Blocklist | 100K entries × 50 B | ~5 MB |
| User history (last 50 queries × 10M users) | 500M × 40 B | ~20 GB |
| **Total hot storage** | — | **~400 GB** |
| Cold storage (raw logs, 90 days) | 1B/day × 200 B × 90 | ~18 TB (S3) |

### Bandwidth Estimation
| Direction | Calculation | Rate |
|-----------|-------------|------|
| Ingress (log writes) | 11.6K writes/sec × 200 B | ~2.3 MB/s |
| Egress (suggestions) | 232K QPS × 1 KB response | ~232 MB/s |
| CDN egress (edge hits ~80%) | 185 MB/s | Offloaded from origin |
| Snapshot replication (daily) | 70 GB / 86,400 s | ~0.8 MB/s sustained |

### Key Observations Driving Architecture
1. **Data fits in memory**: 70 GB prefix map → shard across 10–20 nodes, each holding ~5–7 GB in RAM
2. **Read latency budget demands in-memory serving**: No disk I/O on hot path
3. **Write path is async**: Log ingestion decoupled from serving; no write contention
4. **Short prefixes are hottest**: "a", "go", "you" → cache at CDN edge
5. **Sharding by prefix hash avoids hot shards**: First-letter sharding overloads 's', 'a', 'c'
6. **Two-layer freshness**: Daily full rebuild + 5-min trending overlay balances cost vs freshness

---

## 4. API Design

### API Endpoints

#### Public (Client-Facing)
```
GET /v1/suggest
  Query Params:
    - prefix: string (required, 1–50 chars, normalized)
    - limit: integer (default 10, max 20)
    - lang: string (ISO 639-1, default "en")
    - personalize: boolean (default false)
    - cursor: string (opaque, for pagination - rarely used)
  Headers:
    - Authorization: Bearer <jwt> (for personalization)
    - If-None-Match: <etag> (conditional request)
  Response: 200 OK
    {
      "suggestions": [
        {"text": "system design interview", "score": 0.987, "type": "global"},
        {"text": "system design primer", "score": 0.945, "type": "global"},
        {"text": "system design patterns", "score": 0.912, "type": "personal"}
      ],
      "prefix": "system desi",
      "lang": "en",
      "request_id": "req_abc123",
      "served_from": "cache|origin|trending_overlay"
    }
  Errors:
    - 400: invalid prefix (empty, too long, invalid chars)
    - 401: invalid auth (if personalize=true)
    - 429: rate limited (per-user token bucket)
    - 503: degraded (return stale/empty with Retry-After)
```

```
POST /v1/log/search
  Body:
    {
      "query": "system design interview questions",
      "user_id": "usr_123",        // optional, hashed
      "session_id": "sess_abc",    // optional
      "timestamp": "2026-01-15T10:30:00Z",
      "lang": "en",
      "result_clicked": "doc_456"  // optional, for CTR signal
    }
  Response: 202 Accepted (async, fire-and-forget)
  Idempotency: Client generates `log_id` (UUID v7); server deduplicates
```

#### Internal (Service-to-Service)
```
GET /internal/v1/prefix-map/{shard_id}/snapshot/{version}
  // Used by suggestion service to pull new snapshot
  Response: Streaming protobuf / MessagePack

POST /internal/v1/blocklist/remove
  Body: {"phrases": ["bad phrase 1", "bad phrase 2"]}
  // Triggers immediate invalidation + async DB cleanup

GET /internal/v1/trending-overlay/{shard_id}
  // Poll every 30s for incremental trending updates
```

### Authentication / Authorization
- **Public suggest**: No auth required (anonymous allowed)
- **Personalized suggest**: JWT with `user_id` claim; validated at API Gateway
- **Log ingestion**: API key per client platform (web, iOS, Android)
- **Admin APIs**: mTLS + IAM role `AutocompleteAdmin`

### Pagination / Filtering
- `limit` caps results (default 10, max 20)
- No offset pagination; suggestions are a ranked list, not a pageable collection
- `type` filter in response distinguishes `global` vs `personal` vs `trending`

### Idempotency
- Log ingestion: Client provides `log_id` (UUID v7); server stores in Redis SET with 24h TTL for deduplication
- Snapshot activation: Versioned snapshots; activation is idempotent (compare-and-set on version)

### Error Handling
| Code | Scenario | Client Action |
|------|----------|---------------|
| 400 | Invalid prefix (empty, >50 chars, control chars) | Show nothing; don't retry |
| 429 | Rate limit exceeded (100 req/s per user) | Backoff exponentially; max 5s |
| 503 | Shard unavailable / degraded | Retry after `Retry-After` header; fallback to stale cache |
| 504 | Upstream timeout | Retry once; then show empty |

---

## 5. Data Model & Database Design

### Core Entities

#### 1. Query (Raw Log Entry)
| Field | Type | Description |
|-------|------|-------------|
| log_id | UUID v7 (PK) | Client-generated idempotency key |
| query_text | VARCHAR(200) | Normalized query |
| user_id_hash | CHAR(16) | SHA-256 truncated; for personalization |
| session_id | VARCHAR(64) | Optional |
| lang | CHAR(2) | ISO 639-1 |
| timestamp | TIMESTAMP | Event time (not processing time) |
| result_clicked | VARCHAR(64) | Optional doc ID for CTR signal |

#### 2. QueryCount (Aggregated)
| Field | Type | Description |
|-------|------|-------------|
| query_text | VARCHAR(200) (PK) | Normalized query |
| lang | CHAR(2) (PK) | Partition key |
| hourly_counts | MAP<INT, BIGINT> | Hour bucket (0–167) → count |
| weekly_score | DOUBLE | Time-decayed aggregate (computed) |
| last_updated | TIMESTAMP | For incremental updates |

#### 3. Suggestion (Canonical Text)
| Field | Type | Description |
|-------|------|-------------|
| suggestion_id | BIGINT (PK) | Snowflake ID |
| text | VARCHAR(200) | Original query text |
| lang | CHAR(2) | Language |
| is_blocked | BOOLEAN | Moderation flag |
| created_at | TIMESTAMP | First seen |
| updated_at | TIMESTAMP | Last score update |

#### 4. PrefixMapEntry (Serving Artifact)
| Field | Type | Description |
|-------|------|-------------|
| prefix | VARCHAR(50) (PK) | Normalized prefix (lowercase, no accents) |
| lang | CHAR(2) (PK) | Shard key component |
| suggestions | ARRAY<STRUCT<suggestion_id: BIGINT, score: DOUBLE>> | Top 10, sorted by score desc |
| version | BIGINT | Snapshot version |
| updated_at | TIMESTAMP | Build timestamp |

#### 5. TrendingOverlayEntry (Real-time Layer)
| Field | Type | Description |
|-------|------|-------------|
| prefix | VARCHAR(50) (PK) | Prefix |
| lang | CHAR(2) (PK) | Language |
| suggestions | ARRAY<STRUCT<suggestion_id: BIGINT, score: DOUBLE>> | Top 10 from last 5-min window |
| window_start | TIMESTAMP | 5-min window boundary |
| version | BIGINT | Monotonic overlay version |

#### 6. BlocklistEntry
| Field | Type | Description |
|-------|------|-------------|
| phrase | VARCHAR(200) (PK) | Exact phrase to block |
| lang | CHAR(2) | Or "*" for all |
| reason | ENUM | hate, violence, sexual, piracy, PII, other |
| added_by | VARCHAR(64) | Moderator ID |
| added_at | TIMESTAMP | |
| expires_at | TIMESTAMP | Optional (temp blocks) |

#### 7. UserHistory (Personalization)
| Field | Type | Description |
|-------|------|-------------|
| user_id_hash | CHAR(16) (PK) | Hashed user ID |
| queries | ARRAY<STRUCT<query_text: VARCHAR(200), timestamp: TIMESTAMP, count: INT>> | Last 50 unique, LRU |
| updated_at | TIMESTAMP | |

---

### Database Selection & Justification

| Data | Store | Rationale |
|------|-------|-----------|
| **PrefixMapEntry (serving)** | **Redis Cluster (ElastiCache)** | Sub-ms latency, in-memory, native hash sharding, pub/sub for invalidation, TTL support. 70 GB fits in r6g.2xlarge × 10 shards. |
| **TrendingOverlayEntry** | **Redis Cluster (same cluster, separate keyspace)** | Same latency requirements; 5-min TTL auto-expiry; merged at read time. |
| **QueryCount (aggregation)** | **Apache Cassandra / ScyllaDB** | High write throughput (11K writes/sec), time-series friendly, TTL on hourly buckets, linear scalability. Partition by `lang + hash(query_text)`. |
| **Suggestion metadata** | **PostgreSQL (RDS/Aurora)** | ACID for canonical text, blocklist joins, admin mutations. Low write volume. |
| **Blocklist** | **Redis (ElastiCache) + PostgreSQL** | Redis for O(1) lookup at serve time (bloom filter or SET); PG for audit trail. |
| **UserHistory** | **DynamoDB** | Key-value access by `user_id_hash`; 10M users × 50 queries = 500M items; single-digit ms latency; TTL for auto-expiry. |
| **Raw Logs (cold)** | **S3 (Parquet, partitioned by date/lang)** | Cheap, durable, queryable by Athena/Trino for ML training. |
| **Snapshot Artifacts** | **S3 (versioned)** | Immutable snapshot blobs for disaster recovery / rollback. |

---

### Schema Details

#### Redis Key Schema (Prefix Map)
```
# Primary serving keys (hash sharded by CRC16(prefix) % 16384)
suggest:{lang}:{prefix} → MessagePack array of [suggestion_id, score] × 10
# Example: suggest:en:system desi → [[12345,0.987],[67890,0.945],...]

# Trending overlay (separate namespace, 5-min TTL)
trending:{lang}:{prefix} → same format

# Blocklist (global SET for fast SISMEMBER)
blocklist:{lang} → SET of blocked phrases
blocklist:* → SET for cross-language blocks

# Snapshot version tracking
snapshot:version:{lang} → BIGINT (current active version)
snapshot:meta:{lang}:{version} → JSON {built_at, shard_map, size_bytes}
```

#### Cassandra Table (QueryCount)
```sql
CREATE TABLE query_counts (
    lang text,
    query_hash bigint,      -- murmur3(query_text) for partition spread
    query_text text,
    hourly_counts map<int, bigint>,  -- hour_bucket -> count
    weekly_score double,
    last_updated timestamp,
    PRIMARY KEY ((lang, query_hash), query_text)
) WITH compaction = {'class': 'TimeWindowCompactionStrategy'}
  AND default_time_to_live = 604800;  -- 7 days for hourly buckets
```

#### PostgreSQL (Suggestion + Blocklist Audit)
```sql
CREATE TABLE suggestions (
    suggestion_id BIGSERIAL PRIMARY KEY,
    text VARCHAR(200) NOT NULL,
    lang CHAR(2) NOT NULL,
    is_blocked BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE (text, lang)
);

CREATE TABLE blocklist_audit (
    id BIGSERIAL PRIMARY KEY,
    phrase VARCHAR(200) NOT NULL,
    lang CHAR(2) NOT NULL,
    reason VARCHAR(32) NOT NULL,
    action VARCHAR(16) NOT NULL,  -- 'add', 'remove', 'expire'
    actor VARCHAR(64) NOT NULL,
    acted_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_suggestions_lang_text ON suggestions (lang, text);
```

#### DynamoDB (UserHistory)
```
PK: user_id_hash (STRING)
SK: query_text (STRING)  -- for deduplication
Attributes:
  - timestamp (NUMBER, epoch ms)
  - count (NUMBER)
  - ttl (NUMBER, epoch seconds + 90 days)
GSI: None needed (single-key access)
```

---

### Indexing Strategy

| Store | Index | Purpose |
|-------|-------|---------|
| Redis | Native hash slots (CRC16) | O(1) prefix lookup; 16384 slots across shards |
| Cassandra | Partition: `(lang, query_hash)` | Even write distribution; avoids hot partitions on popular queries |
| Cassandra | Clustering: `query_text` | Range scans for prefix-based aggregation jobs |
| PostgreSQL | `(lang, text)` unique | Canonical suggestion lookup; blocklist join |
| DynamoDB | PK: `user_id_hash` | Personal history fetch by user |
| S3 | Partitioned by `date/lang` | Athena partition pruning for ML training queries |

---

### Partitioning / Sharding Strategy

#### Prefix Map (Redis Cluster)
- **Sharding key**: `CRC16(prefix) % 16384` → 16384 hash slots
- **Slot assignment**: 10 primary shards × 2 replicas = 20 nodes
- **Why not first-letter?**: 's', 'a', 'c' would get 40%+ of traffic → hot shards
- **Why not query hash?**: Prefix is the lookup key; must shard by prefix
- **Cross-shard prefix?** No: each prefix maps to exactly one slot

#### QueryCount (Cassandra)
- **Partition key**: `(lang, murmur3(query_text))`
- **Why hash?**: Popular queries ("weather", "youtube") would create hot partitions
- **Virtual nodes**: 256 vnodes per physical node for even distribution

#### Trending Overlay (Redis)
- Same sharding as primary prefix map (co-located keys)
- Key pattern: `trending:{lang}:{prefix}` → same slot as primary

---

### Data Lifecycle

| Data | Retention | Disposal |
|------|-----------|----------|
| Raw logs (S3) | 90 days | Lifecycle policy → Glacier → Delete |
| Hourly counts (Cassandra) | 7 days | TTL auto-expiry |
| Weekly scores (Cassandra) | 30 days | Compaction drops old buckets |
| Prefix map snapshots (S3) | 30 versions | Version pruning |
| User history (DynamoDB) | 90 days inactivity | TTL attribute |
| Blocklist (Redis + PG) | Indefinite | Manual removal only |
| Trending overlay (Redis) | 5 min | TTL auto-expiry |

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph Client["Client Layer"]
        Browser[Browser / Mobile App]
    end

    subgraph Edge["Edge / CDN"]
        CDN[CDN / Edge Cache\n(Short prefixes: 1-3 chars)]
        DNS[DNS / Geo-Routing]
    end

    subgraph Gateway["API Gateway"]
        APIGW[API Gateway\nRate Limit, Auth, Routing]
        LB[Load Balancer]
    end

    subgraph Serving["Suggestion Serving Layer"]
        Svc1[Suggestion Service\n(Stateless, Horizontal)]
        Svc2[Suggestion Service]
        SvcN[Suggestion Service ...]
        
        Cache1[(Redis Cluster\nPrefix Map + Trending)]
        Cache2[(Redis Cluster\nReplica)]
        CacheN[(Redis Cluster\nReplica)]
    end

    subgraph Personalization["Personalization Layer"]
        HistSvc[User History Service]
        DDB[(DynamoDB\nUser History)]
    end

    subgraph Moderation["Moderation Layer"]
        BlockSvc[Blocklist Service]
        BlockCache[(Redis\nBlocklist SET)]
        BlockDB[(PostgreSQL\nBlocklist Audit)]
    end

    subgraph Ingestion["Log Ingestion Pipeline"]
        LogAPI[Log Ingestion API]
        Kafka[Message Queue\n(Kafka / Kinesis)]
    end

    subgraph Processing["Batch / Stream Processing"]
        Agg[Count Aggregator\n(Stream: 5-min windows)]
        Builder[Snapshot Builder\n(Batch: Daily Spark/Flink)]
        Trending[Trending Builder\n(Stream: 5-min windows)]
    end

    subgraph Storage["Persistent Storage"]
        CQL[(Cassandra\nQuery Counts)]
        PG[(PostgreSQL\nSuggestions + Audit)]
        S3[(S3\nRaw Logs + Snapshots)]
    end

    subgraph Observability["Observability"]
        CW[CloudWatch / Prometheus\nMetrics]
        XRay[X-Ray / Jaeger\nTracing]
        Logs[Centralized Logging]
    end

    Browser --> DNS
    DNS --> CDN
    CDN -->|Cache Hit| Browser
    CDN -->|Cache Miss| APIGW
    APIGW --> LB
    LB --> Svc1
    LB --> Svc2
    LB --> SvcN
    
    Svc1 --> Cache1
    Svc2 --> Cache2
    SvcN --> CacheN
    
    Svc1 --> HistSvc
    HistSvc --> DDB
    
    Svc1 --> BlockSvc
    BlockSvc --> BlockCache
    BlockSvc --> BlockDB
    
    Browser -->|Completed Search| LogAPI
    LogAPI --> Kafka
    
    Kafka --> Agg
    Kafka --> Trending
    Agg --> CQL
    Trending --> Cache1
    Trending --> Cache2
    Trending --> CacheN
    
    CQL --> Builder
    Builder --> S3
    Builder --> Cache1
    Builder --> Cache2
    Builder --> CacheN
    
    Svc1 --> CW
    Svc1 --> XRay
    Svc1 --> Logs
```

### Component Responsibilities

| Component | Responsibility | Scaling |
|-----------|----------------|---------|
| **CDN (CloudFront)** | Cache top 100K short prefixes (1-3 chars); 80%+ hit rate; TTL 1h | Edge locations auto-scale |
| **API Gateway** | TLS termination, rate limiting (token bucket per user), auth validation, request routing | Horizontal (managed) |
| **Load Balancer** | Distribute to healthy suggestion service instances; health checks | Horizontal (ALB/NLB) |
| **Suggestion Service** | Stateless workers: merge global + trending + personal → filter blocklist → rank → return top-k | Horizontal (ECS Fargate / EKS); CPU-bound (merge/sort) |
| **Redis Cluster (ElastiCache)** | Primary serving store: prefix map + trending overlay + blocklist; 10 shards, 2 replicas each | Vertical (larger nodes) + add shards (rebalance slots) |
| **User History Service** | Fetch/merge user's recent queries; write new queries async | Horizontal; DynamoDB handles storage scaling |
| **Blocklist Service** | Maintain blocklist in Redis SET; push invalidations via Redis pub/sub; audit in PG | Single-leader (low write volume) |
| **Log Ingestion API** | Validate, enrich, deduplicate (log_id), produce to Kafka | Horizontal; stateless |
| **Kafka / Kinesis** | Buffer 1B events/day; 7-day retention; partition by `lang + hash(user_id)` | Add partitions; consumer groups |
| **Count Aggregator (Flink)** | Tumbling 5-min windows → increment hourly counts in Cassandra | Parallelism = partitions |
| **Trending Builder (Flink)** | Sliding 5-min window → top-k per prefix → write to Redis trending namespace | Parallelism = partitions |
| **Snapshot Builder (Spark)** | Daily: read Cassandra → compute time-decayed scores → build prefix map → write to S3 + Redis | Batch; 1-2 hr runtime |
| **Cassandra** | Store hourly counts; time-series compaction; TTL 7 days | Add nodes; vnodes rebalance |
| **PostgreSQL** | Canonical suggestions, blocklist audit, metadata | Read replicas for serving |
| **S3** | Raw logs (Parquet), snapshot artifacts, ML training data | Unlimited |

---

### Communication Patterns

| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| Client → CDN | Sync request/response | HTTPS/HTTP2 | < 20 ms (edge) |
| CDN → API Gateway | Sync | HTTPS/HTTP2 | < 10 ms |
| API Gateway → Suggestion Service | Sync | gRPC (internal) / HTTP | < 5 ms |
| Suggestion Service → Redis | Sync (pipeline) | RESP3 | < 2 ms (p99) |
| Suggestion Service → DynamoDB | Sync | HTTPS | < 5 ms (p99) |
| Suggestion Service → Blocklist | Sync (local cache + pub/sub) | RESP3 | < 1 ms |
| Log Ingestion → Kafka | Async produce | Kafka protocol | Fire-and-forget |
| Kafka → Flink Consumers | Async consume | Kafka protocol | < 5 min (window) |
| Flink → Cassandra | Async batch write | CQL | < 100 ms/batch |
| Flink → Redis (trending) | Async pipeline | RESP3 | < 10 ms |
| Snapshot Builder → Redis | Bulk load (pipeline) | RESP3 | ~1-2 hr total |
| Snapshot Builder → S3 | Async upload | S3 API | Minutes |

---

### Request / Data Flow

#### 1. Suggestion Request (Read Path)
```
User types "sys" → debounce 50ms → GET /suggest?prefix=sys&lang=en
    ↓
DNS → CloudFront (edge)
    ├─ HIT: Return cached top-10 (20 ms total) ✓
    └─ MISS: Forward to API Gateway
        ↓
    API Gateway: rate limit check, auth (if personalize)
        ↓
    ALB → Suggestion Service (random healthy instance)
        ↓
    Suggestion Service:
        1. GET suggest:en:sys from Redis (pipeline)
        2. GET trending:en:sys from Redis (pipeline)
        3. IF personalize: GET user_history from DynamoDB
        4. MERGE: global + trending (boosted) + personal (boosted)
        5. FILTER: remove any in blocklist (Redis SISMEMBER)
        6. SORT by score desc, take top 10
        7. ENRICH: fetch suggestion text from local cache (or PG if miss)
        8. RETURN JSON + ETag
        ↓
    CloudFront caches response (TTL 1h for short prefixes, 5m for long)
    ↓
    Client renders suggestions
```

#### 2. Log Ingestion (Write Path)
```
User submits search "system design interview"
    ↓
Client POST /v1/log/search {query, user_id, log_id, ...}
    ↓
Log Ingestion API:
    1. Validate schema
    2. Check Redis SET log_idempotency:{log_id} (24h TTL)
    3. If new: produce to Kafka topic `search-logs-{lang}` partition=hash(user_id)
    4. Return 202 Accepted
    ↓
Kafka (retention 7 days, 100 partitions per lang)
    ↓
Flink Count Aggregator (5-min tumbling window):
    - KeyBy: query_text
    - Count per window
    - Write to Cassandra: increment hourly_counts[hour_bucket]
    ↓
Flink Trending Builder (5-min sliding window):
    - KeyBy: prefix (all prefixes of query)
    - Top-k per prefix by count in window
    - Write to Redis `trending:{lang}:{prefix}` with 5-min TTL
    ↓
Daily Spark Job (Snapshot Builder):
    - Read Cassandra: all query_text + hourly_counts (last 168 hrs)
    - Compute time-decayed score: Σ count[h] × decay^(168-h)
    - Build trie in memory → extract top-10 per prefix
    - Flatten to prefix map entries
    - Write to S3 (versioned) + bulk load to Redis `suggest:{lang}:{prefix}`
    - Atomic version swap: SET snapshot:version:{lang} = new_version
```

#### 3. Blocklist Removal (Emergency Path)
```
Moderator adds "bad phrase" to blocklist via admin UI
    ↓
Blocklist Service:
    1. INSERT into PostgreSQL blocklist_audit
    2. SADD blocklist:en "bad phrase"
    3. PUBLISH blocklist:invalidate "bad phrase"
    ↓
All Suggestion Service instances (subscribed to Redis pub/sub):
    1. Receive invalidation
    2. Invalidate local blocklist cache
    3. Next request: SISMEMBER catches blocked phrase
    ↓
Async cleanup job:
    - SCAN Redis for keys containing blocked phrase → DEL
    - UPDATE suggestions SET is_blocked=TRUE WHERE text="bad phrase"
    - Next daily rebuild excludes it permanently
```

---

### Technology Choices Justification

| Layer | Choice | Why Not Alternative |
|-------|--------|---------------------|
| **Edge Cache** | CloudFront | Global PoPs, Lambda@Edge for auth, integrated WAF |
| **API Gateway** | API Gateway (REST) | Managed auth, rate limiting, request/response transform |
| **Load Balancer** | ALB | Layer 7 routing, health checks, gRPC support |
| **Compute** | ECS Fargate | Serverless containers, no EC2 management, fast scale |
| **Primary Cache** | ElastiCache Redis Cluster | Managed Redis Cluster mode, 16384 slots, multi-AZ, encryption |
| **Stream Processing** | Kinesis Data Analytics (Flink) | Managed Flink, exactly-once, Kinesis integration |
| **Batch Processing** | EMR Serverless (Spark) | No cluster management, pay-per-job, S3 native |
| **Time-Series DB** | Cassandra (Keyspaces) | Managed, serverless, TTL, linear scale, multi-region |
| **Relational** | Aurora PostgreSQL | Managed, read replicas, ACID, JSONB for metadata |
| **Key-Value** | DynamoDB | Managed, single-digit ms, TTL, on-demand capacity |
| **Object Storage** | S3 | Durability, versioning, lifecycle, Athena integration |
| **Message Queue** | Kinesis / Kafka (MSK) | High throughput, replay, partitioning |
| **Monitoring** | CloudWatch + X-Ray | Native AWS integration, correlated traces |
| **Secrets** | Secrets Manager | Rotation, encryption, IAM integration |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Suggestion Request (Step-by-Step)

```
1. CLIENT DEBOUNCE
   - User types character
   - Client waits 50ms silence (configurable)
   - If new char before timer: reset timer
   - Reduces requests by ~60% vs per-keystroke

2. PREFIX NORMALIZATION
   - Lowercase
   - Strip diacritics (NFD → remove combining marks)
   - Remove non-alphanumeric (keep space)
   - Truncate to 50 chars
   - Example: "Système  Désign" → "systeme design"

3. CDN LOOKUP
   - CloudFront checks cache key: /suggest?prefix=systeme+desi&lang=en
   - Short prefixes (≤3 chars): TTL 1 hour, high hit rate
   - Long prefixes: TTL 5 min, lower hit rate
   - Cache key includes `lang` and `personalize=false`

4. ORIGIN REQUEST (on cache miss)
   - API Gateway: validate JWT if personalize=true
   - Rate limit: token bucket (100 req/s burst 200 per user)
   - ALB routes to healthy Suggestion Service instance

5. REDIS PIPELINE (single RTT)
   - MGET suggest:en:systeme desi  trending:en:systeme desi
   - Returns two arrays of [suggestion_id, score] × 10
   - Pipeline reduces RTT from 2× to 1×

6. PERSONALIZATION FETCH (conditional)
   - If personalize=true AND user authenticated:
     - GET user_history from DynamoDB (PK=user_id_hash)
     - Returns last 50 queries with timestamps
     - Convert to suggestions with boosted score: base_score × 1.5 × recency_decay

7. MERGE & RANK
   - Create map: suggestion_id → max_score_across_sources
   - Global score: as stored
   - Trending score: stored × 2.0 (trending boost)
   - Personal score: stored × 1.5 × recency_factor
   - Blocklist filter: for each candidate, SISMEMBER blocklist:en
   - Sort by final_score desc
   - Take top 10

8. TEXT ENRICHMENT
   - Suggestion Service keeps local LRU cache of suggestion_id → text (100K entries)
   - On miss: async fetch from PostgreSQL (background refresh)
   - Build response JSON

9. RESPONSE
   - Add ETag: hash of suggestions array
   - Cache-Control: public, max-age=300 (5 min) for long prefixes
   - Return 200 OK

10. CDN CACHING
    - CloudFront caches response per cache key
    - Subsequent requests served from edge
```

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent snapshot activation** | Versioned keys: `suggest:v123:en:prefix`. Builder writes to new version; atomic `SET snapshot:version:en 123` switches traffic. Old version TTL 1h for rollback. |
| **Trending overlay updates** | Flink writes `trending:en:prefix` with 5-min TTL. Overwrites are idempotent (same window → same top-k). No locking needed. |
| **Blocklist invalidation** | Redis PUB/SUB: all instances subscribe to `blocklist:invalidate`. On message, invalidate local cache. Next request hits Redis SET. |
| **User history writes** | DynamoDB conditional write: `UPDATE ... SET queries = list_append(queries, :new) WHERE user_id_hash = :uid AND attribute_not_exists(queries) OR size(queries) < 50`. Last-write-wins acceptable (minor dedup loss). |
| **Log deduplication** | Redis SET `log_idempotency:{log_id}` with 24h TTL. `SADD` returns 1 if new, 0 if duplicate. Exactly-once semantics for counts. |

### Consistency Model

| Data | Consistency | Rationale |
|------|-------------|-----------|
| **Prefix map (global)** | Eventual (snapshot version) | Stale suggestions acceptable; users keep typing |
| **Trending overlay** | Eventual (5-min window) | Near-real-time; brief inconsistency harmless |
| **Blocklist** | Strong (Redis SET + pub/sub) | Safety-critical; must propagate < 1 sec |
| **User history** | Eventual (DynamoDB eventual) | Personalization is best-effort; stale history = slightly less relevant |
| **Query counts** | Eventual (Cassandra tunable) | Aggregation is approximate; hourly buckets tolerate delay |
| **Snapshot activation** | Strong (atomic version swap) | Prevents half-built map serving |

### Caching Strategy

| Cache Layer | What | TTL | Invalidation |
|-------------|------|-----|--------------|
| **Browser** | Suggestion response | 5 min (Cache-Control) | ETag revalidation |
| **CDN (CloudFront)** | Full response | 1h (≤3 chars), 5m (>3 chars) | Version in cache key; purge on snapshot activate |
| **Suggestion Service (local)** | suggestion_id → text | LRU 100K entries | Background refresh; TTL 1h |
| **Suggestion Service (local)** | Blocklist phrases | LRU 10K entries | Redis pub/sub invalidation |
| **Redis (ElastiCache)** | Prefix map + trending | N/A (explicit version) | Snapshot builder overwrites; trending TTL 5m |
| **Redis (ElastiCache)** | Blocklist SET | N/A | Pub/sub + explicit SADD/SREM |

**Cache-Aside Pattern**: Suggestion Service reads Redis → on miss (should not happen for prefix map), fetch from S3 snapshot artifact → populate Redis → serve. Trending overlay has TTL so auto-expires.

### Asynchronous Processing

#### Kafka Topics
```
search-logs-en (100 partitions)     → key: hash(user_id)
search-logs-es (50 partitions)
search-logs-fr (50 partitions)
...
search-logs-all (for global ML)     → key: hash(query_text)
```

#### Flink Jobs

**Count Aggregator (Tumbling 5-min)**
```java
DataStream<SearchLog> logs = env.addSource(new KinesisSource(...));
logs
  .keyBy(log -> log.getQueryText())
  .window(TumblingEventTimeWindows.of(Time.minutes(5)))
  .reduce((a, b) -> new SearchLog(a.getQueryText(), a.getCount() + b.getCount()))
  .addSink(new CassandraSink<>(
    "UPDATE query_counts SET hourly_counts[?] = hourly_counts[?] + ? WHERE lang=? AND query_hash=?",
    (log, stmt) -> { /* bind hour_bucket, count, lang, hash */ }
  ));
```

**Trending Builder (Sliding 5-min)**
```java
logs
  .flatMap(log -> prefixes(log.getQueryText()).map(p -> new PrefixCount(p, log.getQueryText(), 1)))
  .keyBy(pc -> pc.getPrefix())
  .window(SlidingEventTimeWindows.of(Time.minutes(5), Time.minutes(1)))
  .process(new TopKPerPrefixProcessFunction(10))  // emits top 10 per prefix
  .addSink(new RedisSink<>(
    "trending:{lang}:{prefix}",  // key pattern
    TimeUnit.MINUTES.toMillis(5)  // TTL
  ));
```

#### Snapshot Builder (Daily Spark)
```python
# Read last 168 hours of hourly counts
df = spark.read.format("cassandra") \
    .options(table="query_counts", keyspace="autocomplete") \
    .load() \
    .filter(col("lang") == "en")

# Compute time-decayed score: decay = 0.95 per hour
from pyspark.sql import functions as F
hours = [F.col(f"hourly_counts[{h}]").alias(f"h{h}") for h in range(168)]
df = df.select("query_text", *hours)
# score = Σ h[i] * 0.95^(167-i)
score_expr = sum(F.col(f"h{i}") * (0.95 ** (167-i)) for i in range(168))
df = df.withColumn("score", score_expr).filter(F.col("score") > MIN_SCORE)

# Build trie in driver (fits in memory: 100M queries × 20 chars ≈ 2GB)
# Extract top-10 per prefix → write to S3 + Redis
```

### Failure Scenarios & Recovery

| Failure | Detection | Mitigation | Recovery |
|---------|-----------|------------|----------|
| **Redis primary shard down** | ElastiCloud health check / CloudWatch alarm | Replica promoted automatically (multi-AZ); ALB health check removes bad instance | Auto-failover < 30s; client retries |
| **Redis entire cluster down** | All shards unreachable | Suggestion Service returns 503 with `Retry-After: 30`; CDN serves stale (max-age) | ElastiCache auto-recovery; snapshot reload from S3 |
| **Suggestion Service instance OOM** | Container health check fails | ALB removes from target group; ECS launches replacement | New instance pulls current snapshot version on startup |
| **Kafka broker down** | ISR shrink alert | Producer acks=all; min.insync.replicas=2; Kinesis: multi-AZ | Auto-rebalance; no data loss |
| **Flink job failure** | Checkpoint failure / backpressure | Restart from last checkpoint (exactly-once); Kinesis replay | Manual intervention if poison pill |
| **Cassandra node down** | Repair service alert | Hinted handoff; read repair; RF=3 | `nodetool repair` on recovery |
| **Snapshot build failure** | Spark job failure alert | Retry with exponential backoff; fallback to previous version | Manual re-trigger; investigate data skew |
| **Blocklist propagation delay** | Metric: `blocklist_propagation_latency_p99` | Pub/sub + local cache TTL 1s; alert if > 5s | Investigate Redis pub/sub lag |
| **Personalization DynamoDB throttle** | ThrottledRequests metric | Circuit breaker: skip personalization, serve global only | Auto-scale DynamoDB (on-demand) |
| **CDN origin overload** | 5xx rate > 1% | Shield: API Gateway rate limit; Suggestion Service concurrency limit | Scale ECS service; increase Redis read replicas |

### Bottleneck Analysis

| Bottleneck | Cause | Solution |
|------------|-------|----------|
| **Hot prefixes ("a", "go", "you")** | 80% of requests hit < 1000 prefixes | CDN caches these at edge (1h TTL); Redis read replicas serve rest |
| **Snapshot build time** | 100M queries → trie build → 2B prefix entries | Incremental build: only recompute changed queries; parallel Spark partitions |
| **Trending overlay write amplification** | Every query → 15 prefixes → 5-min window | Batch writes in Flink; Redis pipeline; only top-1M prefixes get overlay |
| **Blocklist scan on every request** | SISMEMBER per candidate (10 per request) | Local LRU cache of blocked phrases (10K); pub/sub invalidation |
| **Personalization DynamoDB latency** | Cold user = 2 RTTs | Async fetch: fire request early in handler; merge when ready; timeout 10ms |
| **Cross-region latency** | User routed to far region | Geo-DNS routes to nearest; multi-region Redis (Global Datastore) for active-active |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Component | Scaling Mechanism | Trigger |
|-----------|-------------------|---------|
| **Suggestion Service** | ECS Service Auto Scaling (target tracking: CPU 60%, RequestCountPerTarget 1000) | CPU > 60% for 2 min |
| **Redis Cluster** | Add shards (online resharding); increase node size (r6g.xlarge → 2xlarge) | Memory > 70%, CPU > 50% |
| **Kinesis / Kafka** | Add partitions (split); increase retention | Consumer lag > 1M records |
| **Flink Parallelism** | Match partition count; scale task managers | Backpressure > 5 min |
| **Cassandra** | Add nodes (vnodes auto-rebalance) | Disk > 60%, latency p99 > 10ms |
| **DynamoDB** | On-demand capacity (auto) | ThrottledRequests > 0 |
| **Aurora Read Replicas** | Add replicas (max 15) | Replica lag > 1s, CPU > 70% |
| **API Gateway / ALB** | Managed (auto) | N/A |

### Load Balancing
- **ALB**: Round-robin with least outstanding requests; health check `/health` (checks Redis connectivity)
- **Client-side**: Retry with jitter (exponential backoff 100ms base, max 5s); circuit breaker after 5 failures
- **Cross-region**: Route 53 latency-based routing; health checks per region

### Fault Tolerance
- **Redis**: Multi-AZ (primary + 2 replicas per shard); automatic failover; Global Datastore for multi-region
- **Suggestion Service**: Stateless; 3+ AZs; min 3 instances per AZ; graceful degradation (return global only if personalization fails)
- **Kinesis**: 3 AZ replication; enhanced fan-out for consumers
- **Cassandra**: RF=3, DC=3; QUORUM reads/writes; hinted handoff
- **Aurora**: Multi-AZ writer; 2+ read replicas; automatic failover < 30s
- **DynamoDB**: Global Tables (active-active) for multi-region user history

### Availability & Disaster Recovery
| Metric | Target | Strategy |
|--------|--------|----------|
| **RTO (Recovery Time Objective)** | < 5 min | Multi-AZ active-active; automated failover |
| **RPO (Recovery Point Objective)** | < 1 min (logs) / 24h (snapshots) | Kinesis 7-day retention; daily S3 snapshots |
| **SLA** | 99.99% | Graceful degradation: stale suggestions > errors |
| **Backup** | Daily snapshots (S3, versioned) | Cross-region replication (CRR) to secondary region |
| **Chaos Engineering** | Monthly | Simulate: Redis failover, AZ loss, Flink restart, network partition |

### Performance Optimization
| Optimization | Impact |
|--------------|--------|
| **Client debounce (50ms)** | Reduces QPS by ~60% |
| **CDN edge caching (short prefixes)** | 80% of requests served < 20ms |
| **Redis pipelining (MGET)** | 1 RTT for global + trending |
| **Local LRU caches (text, blocklist)** | Avoids Redis round-trips for hot data |
| **Trending overlay (separate namespace)** | No full rebuild for breaking news |
| **Prefix length cap (20 chars)** | Limits prefix map size; diminishing returns beyond |
| **Time-decay scoring (precomputed)** | No runtime computation; O(1) lookup |
| **Connection pooling (Redis, DynamoDB)** | Reduces connection overhead |
| **gRPC internal (Suggestion Service ↔ History)** | Lower latency vs REST |
| **SIMD-accelerated merge (Rust/Go)** | Top-k merge in < 100µs |

---

## 9. Security & Data Protection

### Authentication
- **Public suggest**: No auth (anonymous)
- **Personalized suggest**: JWT (RS256) validated at API Gateway; claims: `user_id`, `exp`, `scope:autocomplete:personalize`
- **Log ingestion**: API key per platform (HMAC-SHA256 signed requests)
- **Admin APIs**: mTLS + IAM role `AutocompleteAdmin`

### Authorization
- **Rate limiting**: Token bucket per `user_id` (authenticated) or IP (anonymous): 100 req/s burst 200
- **Admin actions**: RBAC — `Moderator` can add/remove blocklist; `Engineer` can trigger rebuild; `Viewer` read-only

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In transit** | TLS 1.3 everywhere (ALB, CloudFront, inter-service mTLS) |
| **At rest (Redis)** | ElastiCache encryption at rest (KMS key) |
| **At rest (Cassandra)** | Keyspaces encryption (AWS managed KMS) |
| **At rest (Aurora)** | AES-256 (AWS managed KMS) |
| **At rest (DynamoDB)** | AES-256 (AWS managed KMS) |
| **At rest (S3)** | SSE-S3 (default) + SSE-KMS for snapshots |
| **In memory** | Redis: no native encryption; rely on VPC isolation + transit encryption |

### PII / Sensitive Data
- **User IDs**: Never stored raw; always SHA-256 truncated to 16 chars (`user_id_hash`)
- **Queries**: May contain PII (names, addresses) — treated as sensitive
  - Raw logs: S3 encrypted, access-controlled (IAM), 90-day retention
  - Aggregated counts: No user linkage
  - Prefix map: No user IDs
- **Blocklist**: No PII
- **Personalization**: User history stored in DynamoDB with TTL 90 days; encrypted at rest

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **Bot scraping suggestions** | Rate limit (100 req/s); CAPTCHA challenge on anomaly; WAF rules |
| **Prefix enumeration attack** | Randomized prefix sampling in logs; monitor for sequential prefix scans |
| **Log injection (large payloads)** | Schema validation; max query length 200 chars; reject oversized |
| **Blocklist evasion (homoglyphs)** | Normalization (NFKC) before blocklist check; Unicode confusable detection |
| **Trending manipulation (bot farms)** | Minimum unique user threshold for trending; IP reputation scoring |

### Audit Logging
- **Blocklist changes**: Every add/remove/expire → PostgreSQL `blocklist_audit` (immutable)
- **Snapshot activation**: Version, timestamp, trigger (scheduled/manual), builder job ID → CloudWatch Logs
- **Admin API calls**: CloudTrail + API Gateway access logs
- **Data access**: S3 access logs for snapshot/raw log buckets

---

## 10. Observability & Operations

### Metrics (CloudWatch / Prometheus)

#### Business Metrics
| Metric | Type | Alert Threshold |
|--------|------|-----------------|
| `suggest_requests_total` | Counter | — |
| `suggest_latency_p50/p95/p99` | Histogram | p99 > 100ms |
| `suggest_cache_hit_rate` | Gauge | < 90% (CDN), < 99% (Redis) |
| `suggestions_served_total` | Counter | — |
| `personalization_merge_rate` | Gauge | — |
| `blocklist_filtered_total` | Counter | Sudden spike > 10× baseline |
| `trending_overlay_hit_rate` | Gauge | — |

#### System Metrics
| Metric | Type | Alert Threshold |
|--------|------|-----------------|
| `redis_memory_used_pct` | Gauge | > 75% |
| `redis_cpu_pct` | Gauge | > 60% |
| `redis_replication_lag` | Gauge | > 1s |
| `ecs_cpu_utilization` | Gauge | > 70% |
| `ecs_memory_utilization` | Gauge | > 80% |
| `kinesis_consumer_lag` | Gauge | > 1M records |
| `flink_checkpoint_duration` | Histogram | > 5 min |
| `cassandra_read_latency_p99` | Histogram | > 10ms |
| `cassandra_write_latency_p99` | Histogram | > 5ms |
| `dynamodb_throttled_requests` | Counter | > 0 |
| `aurora_replica_lag` | Gauge | > 1s |

#### Data Quality Metrics
| Metric | Type | Alert Threshold |
|--------|------|-----------------|
| `distinct_queries_daily` | Gauge | Drop > 20% WoW |
| `avg_suggestions_per_prefix` | Gauge | < 5 (data gap) |
| `snapshot_build_duration` | Histogram | > 3 hours |
| `trending_overlay_size` | Gauge | < 100K prefixes (stale) |

### Logging
- **Structured JSON**: All services log JSON with fields: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `user_id_hash`, `prefix`, `latency_ms`, `cache_hit`, `source` (global/trending/personal)
- **Correlation IDs**: `trace_id` propagated via `X-B3-TraceId` header; generated at API Gateway
- **Sampling**: 100% for errors/warnings; 10% for info (adaptive)
- **PII Redaction**: `user_id` hashed; query text logged only in debug (opt-in)

### Distributed Tracing (X-Ray / Jaeger)
- **Trace spans**: API Gateway → Suggestion Service → Redis (2 calls) → DynamoDB (optional) → Blocklist
- **Annotations**: `cache_hit=true/false`, `personalize=true/false`, `suggestion_count=10`
- **Sampling**: 5% of requests; 100% of errors
- **Latency analysis**: Identify p99 contributors (Redis vs DynamoDB vs merge logic)

### Alerting (PagerDuty / OpsGenie)
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `HighSuggestLatency` | p99 > 100ms for 5m | P1 | Check Redis CPU, Suggestion Service CPU, DynamoDB throttle |
| `RedisMemoryPressure` | > 80% for 10m | P1 | Scale Redis node type; add shards |
| `KinesisConsumerLag` | > 1M for 15m | P2 | Scale Flink parallelism; check backpressure |
| `SnapshotBuildFailed` | Spark job FAILED | P2 | Check Spark UI; rerun; fallback to previous version |
| `BlocklistPropagationDelay` | p99 > 5s | P1 | Check Redis pub/sub; restart Blocklist Service |
| `PersonalizationThrottle` | DynamoDB throttle > 0 for 5m | P2 | Enable on-demand; check hot keys |
| `CDNOriginErrorRate` | 5xx > 1% for 5m | P1 | Check Suggestion Service health; scale ECS |
| `DistinctQueriesDrop` | Daily distinct < 80% of 7d avg | P3 | Check log ingestion pipeline; Kafka lag |

### Operational Recovery

#### Common Incidents & Runbooks
| Incident | Diagnosis | Resolution |
|----------|-----------|------------|
| **Suggestions stale** | `snapshot:version` not updated in 28h | Check Spark job; manual trigger `aws emr-serverless start-job-run`; verify S3 artifact |
| **Trending not updating** | `trending:*` keys TTL expired, no new writes | Check Flink job; restart from savepoint; verify Kinesis → Flink connectivity |
| **Blocklist not blocking** | `SISMEMBER` returns 0 for known bad phrase | Check pub/sub delivery; `SCAN` Redis for key; manual `SADD`; restart Suggestion Service |
| **High latency (p99 > 200ms)** | Redis CPU > 90% or network saturation | Scale Redis (larger nodes); enable read replicas; check for hot keys (`redis-cli --hotkeys`) |
| **Personalization missing** | DynamoDB `GetItem` throttled or timeout | Circuit breaker: skip personalization; scale DynamoDB; check hot `user_id_hash` |
| **CDN serving stale after snapshot** | Cache key doesn't include version | Invalidate CloudFront cache (`CreateInvalidation`); add version to cache key |

#### Deployment & Rollback
- **Suggestion Service**: Blue/green via ECS; health check + 5-min bake; rollback < 2 min
- **Snapshot activation**: Atomic version swap; rollback = `SET snapshot:version:en <prev_version>`
- **Flink jobs**: Savepoint-based upgrade; rollback = restore savepoint
- **Infrastructure (Terraform)**: Plan → apply; rollback = `terraform apply -refresh-only` previous state

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **Precomputed prefix map (not trie walk at query time)** | O(1) lookup; meets <50ms p99; 70GB fits in RAM | Trie walk: O(prefix_len + k log k) but scans millions of nodes for short prefixes; too slow at 232K QPS |
| **Flat hash map (prefix → top-k) vs trie with top-k at nodes** | Easier to shard (hash prefix); no cross-node trie traversal; CDN-friendly keys | Trie: more memory-efficient (shared prefixes) but complex distributed sharding; not worth it at 70GB |
| **Time-decayed scoring (precomputed daily)** | No runtime math; captures recency + popularity; simple | Real-time scoring: requires streaming join at query time → latency risk |
| **Two-layer freshness (daily full + 5-min trending)** | Balances cost (1 full build/day) vs freshness (breaking news in 5 min) | Hourly full rebuild: 24× cost; pure daily: misses trends; pure streaming: complex, no global context |
| **Hash-based sharding (CRC16) vs first-letter** | Even load distribution; 's'/'a'/'c' not hot | First-letter: simple but 40%+ traffic on 3 shards; requires manual rebalancing |
| **Redis Cluster (managed) vs self-managed / Memcached** | Cluster mode = native sharding + replication + failover; ElastiCache = managed | Memcached: no replication, no persistence, no pub/sub; self-managed: ops burden |
| **Cassandra for counts vs Redis sorted sets** | Cassandra: durable, TTL, linear scale, cheap storage; Redis: all-RAM expensive for 168-hour history | Redis sorted sets: fast but 100M queries × 168 scores = too much RAM; no TTL per field |
| **DynamoDB for user history vs Redis** | DynamoDB: durable, TTL, infinite scale, pay-per-request; Redis: all-RAM, eviction risk | Redis: lower latency but 20GB hot = expensive; DynamoDB p99 < 5ms is sufficient |
| **Blocklist in Redis SET + pub/sub vs SQL only** | O(1) check at serve time; sub-second propagation via pub/sub | SQL only: requires query per request or heavy caching; pub/sub ensures instant invalidation |
| **CDN caching short prefixes (1-3 chars)** | 80% of traffic on <1000 prefixes; edge latency < 20ms | No CDN: all requests hit origin → 10× origin capacity needed |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Elasticsearch / OpenSearch for suggestions** | Designed for full-text search, not prefix top-k; heavier; higher latency; overkill |
| **Ternary Search Tree / DAWG for prefix map** | Complex to distribute; marginal memory savings vs flat map at 70GB |
| **Real-time ML ranking (per-request inference)** | Latency budget too tight; batch precompute + trending overlay achieves 95% of quality |
| **Single global trie (not per-language)** | Unicode complexity; ranking signals differ by language; storage × languages |
| **Write-through cache (update prefix map on every search)** | Write amplification: 11K writes/sec × 15 prefixes = 165K Redis writes/sec; contention |
| **Client-side prefix map (download full map)** | 70GB too large for mobile; privacy; stale instantly |
| **gRPC streaming for suggestions** | Overhead not justified; request/response is simpler; HTTP/2 multiplexing sufficient |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Prefix length cap (20 chars)** | Very long queries get no suggestions | Acceptable: >20 char prefixes are rare; user likely typed full query |
| **Trending overlay only top 1M prefixes** | Long-tail trending queries missed | 1M covers 99.9% of request volume; long tail falls back to daily snapshot |
| **Personalization best-effort** | Cold users / DynamoDB throttle → no personalization | Graceful degradation; global suggestions still high quality |
| **Blocklist false positives** | Legitimate queries blocked (e.g., "scunthorpe") | Allowlist override; human review queue; regex-based exceptions |
| **Multi-language: separate maps** | No cross-language suggestions | By design: ranking signals not comparable; separate models per language |
| **Snapshot build time (1-2 hr)** | Daily window where new queries not in global map | Trending overlay covers gap; incremental build research for future |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **Incremental snapshot updates (CDC from Cassandra)** | High | Near-real-time global map; eliminate daily batch |
| **ML-based ranking (Learning to Rank)** | Medium | Better relevance: CTR, dwell time, personalization features |
| **Federated learning for on-device personalization** | High | Privacy-preserving; zero server-side user history |
| **Multi-region active-active (Redis Global Datastore)** | Medium | <50ms latency worldwide; disaster recovery |
| **Prefix map compression (Roaring bitmaps / FST)** | Medium | Reduce Redis memory 30-50%; fit more shards per node |
| **Automated blocklist via ML (toxicity classifier)** | Medium | Reduce human moderation load; catch novel abuse |
| **A/B testing framework for ranking weights** | Medium | Data-driven tuning of decay, trending boost, personal boost |
| **Query categorization (navigational vs informational)** | Low | Different ranking per intent; better UX |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Precomputed prefix map (flat hash) served from Redis Cluster** — O(1) lookup, horizontal sharding via CRC16, sub-ms latency, 70GB fits in memory
2. **Two-layer freshness: daily full rebuild + 5-min trending overlay** — Balances cost vs. breaking-news latency; trending overlay is a small Redis keyspace with TTL
3. **Hash-based sharding (not first-letter)** — Eliminates hot shards on 's', 'a', 'c'; CRC16 across 16384 slots enables online resharding
4. **Async write path (Kafka → Flink → Cassandra/Redis)** — Decouples ingestion from serving; zero writes on hot path; exactly-once counts via idempotency keys
5. **Blocklist in Redis SET + pub/sub invalidation** — O(1) safety check at serve time; sub-second emergency propagation; audit trail in PostgreSQL

### Biggest Technical Challenges
1. **Sub-50ms p99 at 232K QPS** — Solved by: CDN edge caching (80% hit), Redis pipelining, local LRU caches, hash sharding, stateless horizontal scaling
2. **Freshness vs. cost** — Solved by: two-layer architecture (daily global + 5-min trending); trending overlay is cheap (top 1M prefixes) and catches breaking queries
3. **Hot shard avoidance** — Solved by: CRC16(prefix) sharding; validated with production traffic simulation
4. **Emergency blocklist propagation** — Solved by: Redis pub/sub + local cache invalidation; <1s p99 propagation
5. **Personalization without latency penalty** — Solved by: async DynamoDB fetch early in handler; 10ms timeout; circuit breaker to global-only

### Key Trade-offs
| Traded Off | For | Why |
|------------|-----|-----|
| **Memory (70GB Redis)** | **Latency (O(1) lookup)** | Disk-based alternatives (ES, Cassandra) add 10-50ms; unacceptable for typeahead |
| **Daily rebuild latency** | **Trending overlay (5-min)** | Full rebuild hourly = 24× cost; pure daily misses news; overlay is 1% of data, 90% of freshness value |
| **Strong consistency (blocklist)** | **Eventual consistency (suggestions)** | Safety-critical vs. UX; different mechanisms for different data |
| **Per-language maps** | **Cross-language suggestions** | Ranking signals not comparable; storage × languages is cheap (70GB × 10 = 700GB) |
| **Prefix cap at 20 chars** | **Bounded storage** | Diminishing returns; >20 char prefixes are essentially full queries |

### Potential Follow-up Questions
1. **How would you support infix/substring matching?** → N-gram index or suffix array; different serving path; higher storage
2. **How to handle multi-language with shared prefixes?** → Separate maps per language; language detection from query; fallback chain
3. **What if trending overlay grows too large?** → Cap at top 1M prefixes by global score; LRU eviction; monitor `trending_overlay_size`
4. **How to A/B test ranking weights?** → Feature flag per user cohort; emit `ranking_version` in response; analyze CTR per version
5. **How to reduce Redis memory further?** → Finite State Transducer (FST) compression; Roaring bitmaps for suggestion IDs; prefix deduplication
6. **What if we need semantic suggestions (not just prefix)?** → Separate "Design Semantic Search" system; vector index (HNSW) + hybrid retrieval
7. **How to handle traffic spikes (Super Bowl, breaking news)?** → Pre-warm CDN for predicted prefixes; auto-scale ECS + Redis read replicas; trending overlay captures organic spikes
8. **How to migrate from this design to incremental updates?** → CDC from Cassandra (Debezium) → Flink → Redis; dual-write during migration; shadow validation

---

*Document Version: 1.0*  
*Generated: 2026-12-06*  
*Template: Generic_format.md v1.0*  
*Sources: grokking-system-design (typeahead), awesome-system-design (search-autocomplete), system-design-explainer (NOTES.md), system-design-primer (cache, database, async)*