# System Design: Design a Simple URL Shortener

## 1. Problem Understanding

### Problem Statement
Design a URL shortening service (like TinyURL, Bit.ly) that:
- Accepts a long URL and returns a short, unique alias (e.g., `https://short.ly/abc123`)
- Redirects users from the short alias to the original long URL
- Handles high read traffic (redirects vastly outnumber creations)
- Ensures short URLs are durable and never reused

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| Who are the users? | General public (anonymous) + registered users for analytics/custom aliases |
| What is the scale? | 100M DAU, 1B total users, 100:1 read-to-write ratio |
| Custom aliases supported? | Yes, optional — user-provided short codes |
| Expiration / TTL? | Yes, optional expiry per link |
| Analytics required? | Basic click counts (optional deep dive) |
| Authentication required? | No for core redirect; optional for creation/analytics |
| Can the same long URL get different short codes? | Yes — each creation gets a new code (simpler, enables per-user analytics) |
| 301 vs 302 redirect? | 302 (temporary) to preserve analytics and revocation capability |

### Scope & Assumptions
**In Scope:**
- Core shortening: POST long URL → short code
- Core redirect: GET short code → 302 to long URL
- Custom alias support with uniqueness check
- Optional expiry per link
- High availability, low latency redirects (<200ms p99)
- Read-heavy workload optimization (caching, read replicas)

**Out of Scope:**
- User authentication/authorization (handled at API Gateway)
- Advanced analytics dashboard (separate service)
- QR code generation
- Bulk URL shortening
- Link editing after creation
- Multi-region active-active (single-region primary with DR)

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Anonymous User** | Creates short URLs, follows redirects |
| **Registered User** | Creates short URLs with custom aliases, views basic analytics |
| **Admin** | Manages blocklist, monitors abuse, configures rate limits |
| **External Systems** | CDN (CloudFront), DNS (Route 53), Monitoring (CloudWatch) |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | Accept a long URL and return a unique short code | P0 |
| FR-2 | Redirect from short code to original long URL via HTTP 302 | P0 |
| FR-3 | Support optional custom alias (user-provided short code) | P1 |
| FR-4 | Support optional expiration time per short URL | P1 |
| FR-5 | Return same short code for identical long URL (optional dedup) | P2 |
| FR-6 | Basic click counting for analytics | P2 |
| FR-7 | Blocklist malicious destination URLs | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR-1 | **Availability** | 99.99% (redirects must almost never fail) |
| NFR-2 | **Redirect Latency (p99)** | ≤ 200 ms end-to-end |
| NFR-3 | **Creation Latency (p99)** | ≤ 500 ms |
| NFR-4 | **Read/Write Ratio** | 100:1 (read-heavy) |
| NFR-5 | **Durability** | No lost URLs; 99.999999999% (11 9's) |
| NFR-6 | **Scalability** | Handle 100M DAU, 10k–100k RPS peak |
| NFR-7 | **Consistency** | Eventual consistency acceptable for redirects; strong for creation |
| NFR-8 | **Security** | Rate limiting on creation, blocklist validation, HTTPS only |

### Out of Scope
- User authentication/management
- Advanced analytics (geography, referrer, device)
- Link editing/deletion by users
- QR code generation
- Bulk operations
- Multi-region active-active (DR only)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **DAU** | 100 million | Given |
| **MAU** | ~300 million | ~3× DAU |
| **Total Users** | 1 billion | Given |
| **New URLs/day** | 100 million / 30 = 3.33M | 100M DAU × ~0.033 creations/user/day |
| **New URLs/month** | 100 million | Given |
| **Peak QPS (writes)** | ~40 avg, 400 peak | 3.33M / 86,400s × 10 (peak factor) |
| **Peak QPS (reads)** | ~4,000 avg, 40,000 peak | 100:1 read/write ratio |

### Read / Write Ratio
- **Reads (Redirects)**: ~4,000 QPS average, 40,000 QPS peak
- **Writes (Creations)**: ~40 QPS average, 400 QPS peak
- **Ratio**: 100:1 — heavily read-optimized architecture

### Storage Estimation
| Component | Calculation | Result |
|-----------|-------------|--------|
| **URL Mapping Record** | short_code (6B) + long_url (200B avg) + metadata (50B) + overhead | ~300 bytes/record |
| **5-Year Total URLs** | 100M/month × 12 × 5 = 6 billion | 6B records |
| **Total Storage (5 years)** | 6B × 300 bytes = 1.8 TB | ~2 TB with indexes/overhead |
| **Daily Growth** | 3.33M × 300 bytes = ~1 GB/day | ~1 GB/day |

**Key Observation**: 2 TB fits comfortably in a single PostgreSQL/Aurora instance or DynamoDB table. Storage is NOT the bottleneck — read latency and availability are.

### Bandwidth Estimation
| Direction | Calculation | Result |
|-----------|-------------|--------|
| **Ingress (Creation)** | 400 QPS peak × 500 bytes (request) = 200 KB/s | ~0.2 MB/s |
| **Egress (Redirect)** | 40,000 QPS peak × 300 bytes (response + redirect) = 12 MB/s | ~12 MB/s |
| **CDN Egress** | Most redirects served from CDN edge | Offloads origin |

**Key Observation**: Bandwidth is minimal. CDN absorbs >95% of redirect traffic.

### Key Observations Influencing Architecture
1. **Read-heavy (100:1)** → Cache aggressively (Redis + CDN), read replicas
2. **Low write QPS (40 avg)** → Single-leader DB sufficient; no sharding needed for writes
3. **2 TB total** → Fits in single Aurora PostgreSQL or DynamoDB; partition by short_code for scale
4. **Redirect latency critical** → Cache hot codes in Redis (LRU), CDN at edge
5. **Code predictability concern** → Counter-based is predictable; key-range service mitigates
6. **302 vs 301** → 302 preserves analytics/revocation; 301 reduces load but loses control

---

## 4. API Design

### API Endpoints
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/urls` | Create a short URL |
| `GET` | `/{shortCode}` | Redirect to long URL (302) |
| `GET` | `/api/v1/urls/{shortCode}` | Get URL metadata (analytics) |
| `DELETE` | `/api/v1/urls/{shortCode}` | Delete/expire a short URL (admin) |
| `GET` | `/api/v1/urls` | List user's URLs (paginated) |

### Request / Response

#### Create Short URL
```http
POST /api/v1/urls
Content-Type: application/json
Authorization: Bearer <token>  # Optional for anonymous

{
  "longUrl": "https://example.com/very/long/url/path?query=params",
  "customAlias": "my-brand",     // Optional, 4-20 chars, alphanumeric + hyphen
  "expiresAt": "2026-12-31T23:59:59Z",  // Optional ISO 8601
  "tags": ["marketing", "q4"]    // Optional
}
```

**Response (201 Created):**
```json
{
  "shortCode": "abc123",
  "shortUrl": "https://short.ly/abc123",
  "longUrl": "https://example.com/very/long/url/path?query=params",
  "createdAt": "2026-06-15T10:30:00Z",
  "expiresAt": "2026-12-31T23:59:59Z",
  "clicks": 0
}
```

#### Redirect
```http
GET /abc123
Host: short.ly
```

**Response (302 Found):**
```
HTTP/1.1 302 Found
Location: https://example.com/very/long/url/path?query=params
Cache-Control: no-cache, no-store, must-revalidate
X-Short-Code: abc123
```

#### Get Metadata
```http
GET /api/v1/urls/abc123
Authorization: Bearer <token>
```

**Response (200 OK):**
```json
{
  "shortCode": "abc123",
  "shortUrl": "https://short.ly/abc123",
  "longUrl": "https://example.com/very/long/url/path?query=params",
  "createdAt": "2026-06-15T10:30:00Z",
  "expiresAt": "2026-12-31T23:59:59Z",
  "clicks": 1247,
  "tags": ["marketing", "q4"],
  "ownerId": "user_123"
}
```

### Authentication / Authorization
- **Redirect (`GET /{shortCode}`)**: No auth — public, cacheable at CDN
- **Creation (`POST /api/v1/urls`)**: Optional JWT (anonymous allowed, rate-limited stricter)
- **Metadata (`GET /api/v1/urls/{shortCode}`)**: JWT required, owner or admin only
- **Admin APIs**: Admin role required

### Pagination / Filtering
- `GET /api/v1/urls?page=1&limit=20&sort=createdAt:desc&tag=marketing`
- Cursor-based pagination for large datasets

### Idempotency
- **Creation**: Client-generated `Idempotency-Key` header (UUID) for retry safety
- **Redirect**: Naturally idempotent (GET, no side effects beyond click count)
- **Click counting**: Async, best-effort; duplicate clicks acceptable

### Error Handling
| HTTP Code | Scenario | Response Body |
|-----------|----------|---------------|
| 400 | Invalid long URL format, alias too short/long, invalid chars | `{ "error": "VALIDATION_ERROR", "details": [...] }` |
| 409 | Custom alias already exists | `{ "error": "ALIAS_CONFLICT", "message": "Alias 'my-brand' is taken" }` |
| 429 | Rate limit exceeded (creation) | `{ "error": "RATE_LIMITED", "retryAfter": 60 }` |
| 404 | Short code not found or expired | `{ "error": "NOT_FOUND" }` (redirect returns 404 page) |
| 410 | Short code expired | `{ "error": "EXPIRED" }` |
| 500 | Internal error (DB, cache) | `{ "error": "INTERNAL_ERROR" }` |
| 503 | Service degraded (cache down, DB read-only) | Retry-After header, degraded response |

---

## 5. Data Model & Database Design

### Core Entities
```
┌─────────────────────────────────────────────────────────────┐
│                        UrlMapping                            │
├─────────────────────────────────────────────────────────────┤
│ short_code (PK)      │ VARCHAR(7)       │ Base62 encoded    │
│ long_url             │ VARCHAR(2048)    │ Original URL      │
│ owner_id             │ VARCHAR(36)      │ UUID, nullable    │
│ custom_alias         │ BOOLEAN          │ User-provided?    │
│ expires_at           │ TIMESTAMPTZ      │ Nullable          │
│ created_at           │ TIMESTAMPTZ      │ Default now()     │
│ clicks               │ BIGINT           │ Default 0         │
│ tags                 │ TEXT[]           │ Optional array    │
│ is_blocked           │ BOOLEAN          │ Admin block       │
└─────────────────────────────────────────────────────────────┘
```

### Database Selection
| Requirement | Choice | Rationale |
|-------------|--------|-----------|
| **Primary Store** | **Amazon Aurora PostgreSQL** (or DynamoDB) | ACID for creation, strong consistency, SQL flexibility for admin queries, read replicas for scale |
| **Cache** | **Amazon ElastiCache Redis** (cluster mode) | Sub-ms latency, LRU eviction, pub/sub for invalidation, sorted sets for top URLs |
| **Counter/Key Gen** | **Redis INCR** (single-threaded) or **Key Range Service** | Atomic, no collisions, predictable performance |
| **Blocklist** | **Redis Set** + **DynamoDB** | O(1) lookup, durable backup |

**Why not pure DynamoDB?** Aurora gives SQL for admin/analytics, easier migrations, lower cost at 2 TB. DynamoDB is viable alternative for pure KV access pattern.

**Why not Cassandra?** Overkill for 2 TB, no range scans needed, higher operational complexity.

### Schema Design (Aurora PostgreSQL)
```sql
CREATE TABLE url_mappings (
    short_code      VARCHAR(7) PRIMARY KEY,
    long_url        VARCHAR(2048) NOT NULL,
    owner_id        UUID,
    custom_alias    BOOLEAN NOT NULL DEFAULT FALSE,
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    clicks          BIGINT NOT NULL DEFAULT 0,
    tags            TEXT[],
    is_blocked      BOOLEAN NOT NULL DEFAULT FALSE
);

-- Indexes
CREATE INDEX idx_url_mappings_owner ON url_mappings(owner_id, created_at DESC);
CREATE INDEX idx_url_mappings_expires ON url_mappings(expires_at) WHERE expires_at IS NOT NULL;
CREATE INDEX idx_url_mappings_clicks ON url_mappings(clicks DESC);  -- For top URLs

-- Partial index for active URLs only
CREATE INDEX idx_url_mappings_active ON url_mappings(short_code) 
WHERE expires_at IS NULL OR expires_at > NOW();
```

### Partitioning / Sharding Strategy
**Current Scale (2 TB, 40K QPS reads)**: Single Aurora writer + 5 read replicas sufficient.

**Future Scale (if >100K QPS or >10 TB)**:
- **Shard by `short_code` hash** (consistent hashing or `short_code[0:2]` prefix)
- 64 shards → each handles ~625 QPS reads
- Key-range service assigns code ranges per shard
- Application routes by `hash(short_code) % N`

### Data Lifecycle
| Policy | Implementation |
|--------|----------------|
| **Expiry Check** | Read path: if `expires_at < NOW()`, return 410/404, do not cache |
| **Reclamation** | Nightly batch job: `DELETE FROM url_mappings WHERE expires_at < NOW() - INTERVAL '30 days'` |
| **Code Reuse** | **Never reuse codes** — links live in emails, docs forever. Expired codes stay deleted. |
| **Click Count Sync** | Async: Redis `INCR` → periodic flush to PostgreSQL (every 10s or 1000 increments) |
| **Archival** | After 5 years: export to S3 (Parquet), drop from Aurora |

---

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    subgraph Client["Client Layer"]
        Browser[Browser / Mobile App]
        APIClient[API Client]
    end

    subgraph Edge["Edge Layer"]
        DNS[DNS / Route 53]
        CDN[CDN / CloudFront]
        WAF[WAF / Rate Limit]
    end

    subgraph Gateway["API Gateway Layer"]
        ALB[Load Balancer / ALB]
        APIGW[API Gateway]
        Auth[Auth / JWT Validation]
        RateLimit[Rate Limiter]
    end

    subgraph Services["Application Services"]
        ShortenerSvc[URL Shortener Service\n(Stateless, Horizontal)]
        KeyGenSvc[Key Generation Service\n(Redis INCR / Range Allocator)]
        AdminSvc[Admin Service]
    end

    subgraph Data["Data Layer"]
        Redis[(Redis Cluster\nCache + Counter)]
        AuroraWriter[(Aurora PostgreSQL\nPrimary Writer)]
        AuroraReaders[(Aurora Read Replicas\nx5)]
        S3[(S3\nArchival / Backups)]
        DynamoDB[(DynamoDB\nBlocklist / Config)]
    end

    subgraph Async["Async Processing"]
        ClickQueue[SQS Queue\nClick Events]
        ClickWorker[Click Aggregator Workers]
        ExpiryWorker[Expiry Reclamation Job]
    end

    subgraph Observability["Observability"]
        CW[CloudWatch Metrics]
        XRay[X-Ray Tracing]
        Logs[CloudWatch Logs]
        Alert[Alerting / PagerDuty]
    end

    Browser --> DNS
    DNS --> CDN
    CDN --> WAF
    WAF --> ALB
    ALB --> APIGW
    
    APIGW --> Auth
    APIGW --> RateLimit
    
    Auth --> ShortenerSvc
    RateLimit --> ShortenerSvc
    
    ShortenerSvc --> KeyGenSvc
    ShortenerSvc --> Redis
    ShortenerSvc --> AuroraWriter
    ShortenerSvc --> ClickQueue
    
    ShortenerSvc -.->|Read| AuroraReaders
    ShortenerSvc -.->|Read Cache| Redis
    
    CDN -.->|Cache Miss| ShortenerSvc
    CDN -.->|Cache Hit| Browser
    
    ClickQueue --> ClickWorker
    ClickWorker --> AuroraWriter
    ClickWorker --> Redis
    
    ExpiryWorker --> AuroraWriter
    
    AdminSvc --> DynamoDB
    AdminSvc --> AuroraWriter
    
    ShortenerSvc --> CW
    ShortenerSvc --> XRay
    ShortenerSvc --> Logs
    CW --> Alert
```
### Architecture Diagram (AWS-Specific)

```mermaid
graph TB
    subgraph Client["Clients"]
        Browser[Browser / Mobile App]
        APIClient[API Client]
    end

    subgraph Edge["AWS Edge"]
        DNS[DNS / Route 53]
        CDN[CDN / CloudFront]
        WAF[WAF / Rate Limit]
    end

    subgraph Gateway["API Gateway Layer"]
        ALB[Load Balancer / ALB]
        APIGW[API Gateway]
        Auth[Auth / JWT Validation]
        RateLimit[Rate Limiter]
    end

    subgraph Services["Application Services (EKS/ECS)"]
        ShortenerSvc[URL Shortener Service
(Stateless, Horizontal)]
        KeyGenSvc[Key Generation Service
(Redis INCR / Range Allocator)]
        AdminSvc[Admin Service]
    end

    subgraph Data["Storage (AWS)"]
        Redis[(Amazon ElastiCache
Redis Cluster)]
        AuroraWriter[(Amazon RDS
Aurora PostgreSQL
Primary Writer)]
        AuroraReaders[(Amazon RDS
Aurora Read Replicas
x5)]
        S3[Amazon S3
Archival / Backups]
        DynamoDB[AWS DynamoDB
Blocklist / Config]
    end

    subgraph Async["Async Processing (AWS)"]
        ClickQueue[Amazon SQS
Click Events]
        ClickWorker[AWS Lambda
Click Aggregator]
        ExpiryWorker[AWS Lambda
Expiry Reclamation]
    end

    subgraph Observability["Observability (AWS)"]
        CW[Amazon CloudWatch
Metrics]
        XRay[X-Ray
Tracing]
        Logs[CloudWatch Logs
Log Groups]
        Alert[AWS PagerDuty
Alerting]
    end

    Browser --> DNS
    DNS --> CDN
    CDN --> WAF
    WAF --> ALB
    ALB --> APIGW
    
    APIGW --> Auth
    APIGW --> RateLimit
    
    Auth --> ShortenerSvc
    RateLimit --> ShortenerSvc
    
    ShortenerSvc --> KeyGenSvc
    ShortenerSvc --> Redis
    ShortenerSvc --> AuroraWriter
    ShortenerSvc --> ClickQueue
    
    ShortenerSvc -.->|Read| AuroraReaders
    ShortenerSvc -.->|Read Cache| Redis
    
    CDN -.->|Cache Miss| ShortenerSvc

    ClickQueue --> ClickWorker
    ClickWorker --> ExpiryWorker

    ShortenerSvc -->|Write| ClickQueue

    ShortenerSvc -->|Read| AuroraReaders

    CW -->|Publish| ClickQueue
    ShortenerSvc -->|Metrics| CW
    ShortenerSvc -->|Traces| XRay
    ShortenerSvc -->|Logs| Logs

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **Route 53** | DNS resolution, health checks, failover | AWS Route 53 |
| **CloudFront** | Global CDN, TLS termination, edge caching | AWS CloudFront |
| **WAF** | Rate limiting, IP blocklist, bot mitigation | AWS WAF |
| **ALB** | L7 load balancing, health checks | AWS ALB |
| **API Gateway** | Request routing, auth, throttling, transformation | AWS API Gateway (HTTP API) |
| **URL Shortener Service** | Core logic: create, redirect, metadata | Go/Java on ECS Fargate / Lambda |
| **Key Generation Service** | Allocate unique short codes | Redis INCR + Base62 / Range Allocator |
| **Admin Service** | Blocklist, config, analytics queries | Go on ECS Fargate |
| **ElastiCache Redis** | Hot URL cache (read-through), counter, click buffer, blocklist | Redis Cluster (3+ shards) |
| **Aurora PostgreSQL** | Primary durable store, ACID writes, read replicas | Aurora PostgreSQL (db.r6g.xlarge+) |
| **SQS** | Click event buffering, decoupling | SQS Standard (FIFO not needed) |
| **Click Workers** | Aggregate clicks, flush to DB | Lambda / ECS Fargate |
| **S3** | Long-term archival, backups, exports | S3 Standard + Glacier |
| **DynamoDB** | Blocklist, feature flags, rate limit config | DynamoDB On-Demand |

### Communication Patterns

| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| Client → CDN | Sync | HTTPS | <50ms (edge) |
| CDN → Origin (miss) | Sync | HTTPS | <100ms |
| API Gateway → Shortener | Sync | HTTP/gRPC | <50ms |
| Shortener → Redis (cache) | Sync | Redis protocol | <2ms |
| Shortener → Aurora (write) | Sync | PostgreSQL wire | <50ms |
| Shortener → SQS (click) | Async | AWS SDK | Fire-and-forget |
| Click Worker → Aurora | Async batch | PostgreSQL wire | <500ms (batch) |
| Key Gen → Redis | Sync | Redis protocol | <2ms |

### Request / Data Flow

#### Flow 1: Create Short URL (Write Path)
```
1. Client POST /api/v1/urls {longUrl, customAlias?, expiresAt?}
2. API Gateway: Validate JWT (optional), rate limit (stricter for anon)
3. Shortener Service:
   a. Validate long URL format, reachability (HEAD request, timeout 2s)
   b. Check blocklist (Redis SET) — reject if blocked
   c. If customAlias: 
      - Check Redis cache for alias → if exists, 409 CONFLICT
      - Conditional INSERT in Aurora (ON CONFLICT DO NOTHING)
   d. If no customAlias:
      - Get next code from KeyGen Service (Redis INCR → Base62)
   e. INSERT mapping into Aurora (primary)
   f. Invalidate/prime Redis cache: SET short_code → long_url (TTL 24h)
   g. Return shortCode + shortUrl
4. Response 201 Created
```

#### Flow 2: Redirect (Read Path — Hot)
```
1. Client GET /abc123
2. CloudFront: Check edge cache (Cache-Control: no-cache on 302, but can cache DNS/TCP)
   - Actually: 302 responses NOT cached by browser/CDN by default
   - CloudFront forwards to origin
3. ALB → API Gateway → Shortener Service
4. Shortener Service:
   a. Check Redis: GET abc123
      - HIT: Return long_url, async INCR click counter in Redis
      - MISS: Go to step 5
5. Read from Aurora Read Replica: SELECT long_url FROM url_mappings WHERE short_code = 'abc123'
   a. If not found OR expired OR blocked → 404/410
   b. If found: 
      - Populate Redis: SET abc123 → long_url EX 86400 (24h TTL)
      - Async: SQS send click event {short_code, timestamp, referrer?}
6. Return HTTP 302 Location: long_url
7. Browser follows redirect to destination
```

#### Flow 3: Click Aggregation (Async)
```
1. Shortener Service: SQS SendMessage {short_code, ts, ip_hash}
2. Click Worker (Lambda, batch 100): 
   a. Aggregate counts per short_code in memory
   b. Redis: INCRBY click_buffer:{short_code} <count>
   c. Every 10s or 1000 increments: 
      - UPDATE url_mappings SET clicks = clicks + N WHERE short_code = ?
      - Redis: DEL click_buffer:{short_code}
3. If worker fails: SQS DLQ → retry / manual replay
```

---

## 7. Deep Dives & Critical Workflows

### Core Workflow Deep Dive: Redirect (The Hot Path)

**Step-by-step with timing budget (target p99 < 200ms):**

| Step | Operation | Target Latency | Notes |
|------|-----------|----------------|-------|
| 1 | DNS Resolution (Route 53) | <10ms | Cached at ISP/OS |
| 2 | TLS + TCP to CloudFront Edge | <30ms | Anycast, edge POPs |
| 3 | CloudFront → ALB (origin fetch) | <50ms | Keep-alive, AWS backbone |
| 4 | ALB → API Gateway → Shortener | <20ms | Same AZ, VPC |
| 5 | Redis GET (cache) | <2ms | Local AZ, cluster mode |
| 6a | **CACHE HIT**: Build 302 response | <5ms | Async click INCR |
| 6b | **CACHE MISS**: Aurora Read Replica SELECT | <30ms | Connection pooled |
| 7 | Redis SET (populate cache) | <2ms | Fire-and-forget |
| 8 | SQS SendMessage (click) | <5ms | Async, non-blocking |
| 9 | Return 302 to CloudFront | <5ms | |
| 10 | CloudFront → Client | <30ms | |
| **TOTAL (HIT)** | | **~100ms** | Well within 200ms |
| **TOTAL (MISS)** | | **~130ms** | Still within 200ms |

**Critical Optimizations:**
- **Connection pooling**: PgBouncer / RDS Proxy for Aurora
- **Redis pipelining**: Batch cache ops
- **Read replica routing**: Route 53 latency-based or application-level
- **Circuit breaker**: On Redis/Aurora failure, fail open (serve stale cache or direct DB)

### Concurrency Handling

| Scenario | Handling |
|----------|----------|
| **Simultaneous custom alias creation** | DB unique constraint on `short_code` + `ON CONFLICT DO NOTHING`; application retries with new alias suggestion |
| **Counter race condition** | Redis INCR is atomic (single-threaded); no race |
| **Click counting** | Best-effort: Redis INCR (atomic) → periodic flush; duplicate clicks acceptable |
| **Cache stampede (cold key)** | **Probabilistic early expiration**: `TTL = base + random(0, 10%)`; or **Redis SETNX** lock for recomputation |

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **Create Short URL** | **Strong** (linearizable) | User must see their created URL immediately; Aurora primary write |
| **Redirect (Read)** | **Eventual** (read-your-writes via cache prime) | Cache miss reads from read replica (async replication ~10-50ms lag); acceptable for redirects |
| **Click Count** | **Eventual** (async, best-effort) | Analytics tolerance for ~10s delay; Redis buffer + periodic flush |
| **Expiry Check** | **Strong at read time** | Read path checks `expires_at` on every request; no stale serves |
| **Blocklist** | **Strong** (Redis SET sync + DynamoDB backup) | Security-critical; synchronous check on creation |

### Caching Strategy

| Layer | What | TTL | Invalidation | Consistency |
|-------|------|-----|--------------|-------------|
| **CloudFront** | 302 responses **NOT cached** (Cache-Control: no-cache) | N/A | N/A | N/A |
| **CloudFront** | Static assets, DNS, TCP | N/A | N/A | N/A |
| **ElastiCache Redis** | `short_code → long_url` mapping | 24h (TTL) | On create: SET; On block: DEL; On expiry: auto | Read-through; stale <24h acceptable |
| **ElastiCache Redis** | Click count buffer | 10s flush | Auto on flush | Eventual |
| **ElastiCache Redis** | Blocklist (SET) | Persistent | Pub/Sub invalidation on admin update | Strong (sync check) |
| **Application Memory** | Hot key local cache (Caffeine) | 1min | TTL | Best-effort |

**Cache Invalidation:**
- **On create**: `SET short_code long_url EX 86400` (prime cache)
- **On block/delete**: `DEL short_code` + publish invalidation to other cache nodes
- **On expiry**: Read path returns 410, does not cache; background job cleans DB

### Asynchronous Processing

| Queue | Producer | Consumer | Pattern | Retry/DLQ |
|-------|----------|----------|---------|-----------|
| **Click Events** | Shortener Service | Click Worker (Lambda) | Fan-out, batch aggregate | 3 retries → DLQ (SQS) |
| **Expiry Reclamation** | Scheduler (EventBridge) | Expiry Worker (Batch) | Scheduled, scan + delete | Manual replay |
| **Analytics Export** | Scheduler | Export Worker | Scheduled, S3 write | Retry with backoff |

**Click Worker Details:**
- **Batch size**: 100 messages or 10s window
- **Aggregation**: In-memory map `short_code → count`
- **Flush**: `UPDATE url_mappings SET clicks = clicks + :n WHERE short_code = :code` (batched)
- **Redis**: `INCRBY click_buffer:{code} :n` for real-time approx counts
- **Idempotency**: SQS messages have `MessageDeduplicationId` (short_code + timestamp bucket)

### Failure Scenarios

| Failure | Detection | Mitigation | Recovery |
|---------|-----------|------------|----------|
| **Redis Cache Down** | Health check, circuit breaker | **Fail open**: Skip cache, read directly from Aurora read replicas (40K QPS survivable) | Redis auto-failover (multi-AZ); warm cache on recovery |
| **Aurora Primary Down** | RDS failover (~30-60s) | **Read-only mode**: Serve redirects from replicas; reject creates with 503 | Automatic failover to standby; DNS update |
| **Aurora Read Replica Lag** | Replication lag metric > 5s | Route reads to primary temporarily; or serve stale cache | Add replicas; investigate cause |
| **SQS Backlog** | Queue depth > 10K | Scale click workers (Lambda concurrency); batch larger | Drain backlog; alert if >1hr |
| **KeyGen Service Down** | Health check | Pre-allocated code ranges per app server (1000 codes each) | Restore Redis; ranges survive restart |
| **Custom Alias Collision** | 409 on INSERT | Return error with suggestions; client retries | N/A |
| **Blocklist False Positive** | Admin review | Allowlist override in DynamoDB; audit log | Remove from blocklist |
| **Network Partition (AZ)** | ALB health checks | Multi-AZ deployment; Route 53 failover | Auto-failover; capacity in other AZs |

### Bottleneck Analysis

| Bottleneck | Current Limit | Mitigation | Scale Trigger |
|------------|---------------|------------|---------------|
| **Aurora Write Throughput** | ~400 QPS (db.r6g.2xlarge) | Single writer sufficient for 40 QPS avg; vertical scale first | >500 QPS sustained writes |
| **Aurora Read Throughput** | 5 replicas × ~5K QPS = 25K QPS | Add replicas (max 15); cache hit rate >95% | >30K QPS reads |
| **Redis Throughput** | 3-shard cluster ~300K ops/s | Add shards; connection pooling | >200K ops/s |
| **API Gateway Throttle** | 10K RPS default | Request quota increase; regional API GW | >8K RPS |
| **Lambda Concurrency** | 1K default (click workers) | Reserve concurrency; move to ECS Fargate | >800 concurrent |
| **SQS Throughput** | Unlimited (std) | N/A | N/A |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **Shortener Service (ECS Fargate)** | Target tracking: CPU > 60% or RPS > 1000/task | ALB request count, custom metrics |
| **Click Workers (Lambda)** | Concurrent executions = queue depth / batch size | SQS ApproximateNumberOfMessages |
| **Aurora Read Replicas** | Add replica (max 15) | Read replica CPU > 70%, replication lag |
| **ElastiCache Redis** | Add shards (cluster mode) | CPU > 70%, memory > 80% |
| **API Gateway** | Regional quota increase (default 10K RPS) | Throttle metrics |

**Stateless Design**: Shortener service holds no local state — all state in Redis/Aurora. Enables instant scale-out.

### Load Balancing
- **ALB**: Round-robin with least outstanding requests
- **Target Group**: ECS Fargate services with health check `/health`
- **Cross-zone load balancing**: Enabled
- **Connection draining**: 30s deregistration delay

### Fault Tolerance

| Component | Redundancy | Failover Time | Data Loss Risk |
|-----------|------------|---------------|----------------|
| **Shortener Service** | 3+ tasks across 3 AZs | <30s (ALB health check) | None (stateless) |
| **Aurora Primary** | 1 standby in different AZ | 30-60s (automatic) | Zero (synchronous replication) |
| **Aurora Replicas** | 5 across 3 AZs | <30s (DNS/endpoint) | None (read-only) |
| **ElastiCache Redis** | Multi-AZ (primary + replica per shard) | <30s (automatic) | Last few seconds (async replica) |
| **SQS** | 3 AZs inherent | N/A | None (durable) |
| **S3** | 3 AZs inherent | N/A | None (11 9's) |

### Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 5 minutes | Multi-AZ active; automated failover |
| **RPO (Recovery Point Objective)** | < 1 second (Aurora) / < 5 min (Redis) | Synchronous Aurora replication; Redis AOF + replica |
| **Backup** | Daily snapshots + continuous | Aurora: automated backups (35 days), point-in-time restore |
| **Cross-Region DR** | Pilot light in us-west-2 | Aurora Global Database (1s RPO); S3 Cross-Region Replication; Route 53 failover |

**DR Strategy**: Pilot light — Aurora Global Database with read-only replica in us-west-2. On region failure: promote replica, update Route 53, scale ECS in DR region. Estimated RTO: 5-10 minutes.

### Performance Optimization

| Optimization | Impact |
|--------------|--------|
| **Read-through cache (Redis)** | 95%+ cache hit rate → sub-5ms redirect latency |
| **Connection pooling (RDS Proxy)** | Reduces DB connection overhead, handles failover |
| **Base62 encoding (6 chars = 56B codes)** | No collision checks; compact URLs |
| **Async click aggregation** | Removes DB write from hot path |
| **Probabilistic TTL jitter** | Prevents cache stampede on cold keys |
| **CDN at edge (CloudFront)** | Terminates TLS close to user; reduces origin load |
| **Prepared statements / parameterized queries** | Prevents SQL injection, enables plan caching |
| **Batch click flush (1000 or 10s)** | Reduces Aurora write load by 100x |

---

## 9. Security & Data Protection

### Authentication
- **Redirect endpoint**: Public, no auth (by design — links shared publicly)
- **Creation endpoint**: Optional JWT (Bearer token) for registered users; anonymous allowed with stricter rate limits
- **Admin endpoints**: JWT with `admin` claim; mTLS for internal services

### Authorization
| Resource | Policy |
|----------|--------|
| `POST /api/v1/urls` | Any valid JWT or anonymous (rate limited) |
| `GET /api/v1/urls/{code}` | Owner (matches `owner_id`) OR Admin |
| `DELETE /api/v1/urls/{code}` | Owner OR Admin |
| `GET /api/v1/urls` | Owner only (filtered by `owner_id`) |
| Blocklist management | Admin only |

### Data Encryption
| State | Implementation |
|-------|----------------|
| **In Transit** | TLS 1.2+ everywhere: CloudFront → ALB → API Gateway → Services → Aurora/Redis (TLS) |
| **At Rest** | Aurora: AES-256 (AWS KMS managed); Redis: encryption at rest (KMS); S3: SSE-S3; SQS: SSE-SQS |
| **Key Management** | AWS KMS with automatic rotation; separate keys per service |

### PII / Sensitive Data
- **No PII in URL mappings** — only `owner_id` (UUID, not email/name)
- **IP addresses**: Hashed (SHA-256 with salt) before storing in click events
- **Referrer headers**: Not stored by default; optional opt-in
- **Long URLs**: May contain PII in query params — **do not log full URLs**; log only `short_code` + hash

### Abuse Prevention
| Vector | Mitigation |
|--------|------------|
| **Spam/phishing URLs** | Blocklist check on creation (Redis SET + DynamoDB); integrate with Google Safe Browsing / custom ML |
| **Creation rate abuse** | Token bucket rate limiter: Anonymous 10/min, Authenticated 100/min, per IP + per user |
| **Redirect loops** | Detect self-referential short codes; max redirect hops (5) at client |
| **Enumeration attack** | Random-looking Base62 codes (counter is sequential but 6-char space = 56B); rate limit metadata API |
| **Cache poisoning** | Cache only on DB read-through; validate `short_code` format (regex `^[a-zA-Z0-9]{4,7}$`) |

### Audit Logging
| Event | Logged Fields |
|-------|---------------|
| URL Created | `short_code`, `owner_id`, `ip_hash`, `timestamp`, `custom_alias?` |
| URL Redirected | `short_code`, `ip_hash`, `referrer_hash`, `timestamp` (sampled 1%) |
| URL Blocked | `short_code`, `admin_id`, `reason`, `timestamp` |
| Config Change | `admin_id`, `key`, `old_value`, `new_value`, `timestamp` |
| Auth Failure | `ip_hash`, `endpoint`, `reason`, `timestamp` |

**Log Destination**: CloudWatch Logs → OpenSearch (for query) + S3 (archive)  
**Retention**: 90 days hot, 7 years cold (compliance)

---

## 10. Observability & Operations

### Metrics

| Category | Metrics | Target / Alert |
|----------|---------|----------------|
| **Business** | `urls_created_total`, `redirects_total`, `unique_visitors_daily` | Trend monitoring |
| **Latency (Redirect)** | `redirect_latency_p50`, `p95`, `p99` | p99 < 200ms (alert > 300ms) |
| **Latency (Create)** | `create_latency_p99` | < 500ms |
| **Availability** | `redirect_success_rate`, `create_success_rate` | > 99.99% (alert < 99.9%) |
| **Cache** | `cache_hit_rate`, `redis_cpu`, `redis_memory_pct` | Hit rate > 95% (alert < 90%) |
| **Database** | `aurora_cpu`, `aurora_connections`, `replica_lag_ms` | Lag < 1s (alert > 5s) |
| **Queue** | `sqs_visible_messages`, `sqs_age_seconds` | Age < 60s (alert > 300s) |
| **Error Rates** | `5xx_rate`, `429_rate`, `404_rate` | 5xx < 0.1% |

### Logging
- **Format**: JSON structured logs
- **Fields**: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `short_code?`, `owner_id?`, `latency_ms`, `error?`
- **Correlation**: `trace_id` propagated via `X-B3-TraceId` header (W3C TraceContext)
- **Sampling**: 100% errors, 10% successes, 1% redirects (high volume)

### Distributed Tracing
- **Instrumentation**: OpenTelemetry (Go/Java SDK)
- **Spans**: 
  - `http.server` (API Gateway → Shortener)
  - `redis.get/set` (cache ops)
  - `postgresql.query` (DB ops)
  - `sqs.send` (click event)
- **Backend**: AWS X-Ray (native) or Jaeger (self-hosted)
- **Sampling**: 10% traces, 100% errors

### Alerting

| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| **High Redirect Latency** | p99 > 300ms for 5m | P1 | Check Redis health, Aurora replica lag, CPU |
| **Redirect Error Rate** | 5xx > 1% for 2m | P1 | Check Aurora primary, Redis, deployment |
| **Cache Hit Rate Drop** | < 90% for 10m | P2 | Check Redis memory, eviction, cold start |
| **Aurora Replica Lag** | > 5s for 5m | P2 | Check replica CPU, long queries, add replica |
| **SQS Backlog** | > 10K messages for 15m | P2 | Scale click workers, check DLQ |
| **Creation Rate Limit** | 429 > 100/min | P3 | Check WAF rules, legitimate spike? |
| **Disk Space** | Aurora storage > 80% | P2 | Archive old data, increase storage |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Redirects returning 500** | Check X-Ray traces → Redis/Aurora errors | 1. Failover Aurora if primary down 2. Restart Redis if OOM 3. Rollback deployment if new code |
| **Cache hit rate dropped** | Redis `INFO` → evicted_keys, memory | 1. Increase Redis memory 2. Check TTL config 3. Warm cache for top keys |
| **Click counts stale** | SQS queue depth, worker logs | 1. Scale Lambda concurrency 2. Replay DLQ 3. Manual flush from Redis buffer |
| **Custom alias 409 incorrectly** | Check DB unique constraint, cache | 1. Clear Redis cache for alias 2. Verify DB state 3. Check for race condition |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale | Alternatives Considered |
|----------|--------|-----------|-------------------------|
| **Code Generation** | Redis INCR + Base62 (6 chars) | No collisions, atomic, simple, 56B capacity | Random (collisions), Hash (collisions), Snowflake (longer codes), Key-range service (complex) |
| **Redirect Code** | HTTP 302 (Temporary) | Preserves analytics, allows revocation, enables A/B testing | 301 (Permanent) — browser caches, loses analytics, cannot disable link |
| **Primary Database** | Aurora PostgreSQL | ACID, SQL for admin, read replicas, 2TB fits | DynamoDB (no SQL, higher cost at scale), Cassandra (overkill) |
| **Cache Strategy** | Read-through Redis + 24h TTL | 95%+ hit rate, simple, self-healing | Write-through (extra write latency), Cache-aside (same), CDN caching 302 (not standard) |
| **Click Counting** | Async via SQS + Redis buffer | Removes DB write from hot path, 100x write reduction | Sync DB update (bottleneck), Client-side (inaccurate), Redis only (durability risk) |
| **Expiry Handling** | Read-time check + background reclamation | No scan overhead, immediate correctness | TTL index (Aurora doesn't support), Scheduled delete (lag) |
| **Custom Alias** | Separate namespace, DB unique constraint | Prevents collision with generated codes | Same namespace (collision risk), Separate table (complexity) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Pure DynamoDB** | Higher cost at 2TB, no SQL for admin queries, conditional writes for alias add latency |
| **Cassandra** | Operational complexity, no strong consistency for creation, overkill for KV |
| **301 Redirect** | Loses click analytics, cannot revoke/disable links, browser caches aggressively |
| **Random 6-char codes** | Birthday paradox: 50% collision at ~7.5M codes (sqrt(56B)); requires DB check per create |
| **Hash-based (MD5/SHA256 prefix)** | Collisions inevitable; requires retry loop; non-uniform distribution |
| **Client-side click tracking** | Unreliable (ad blockers, JS disabled), no server-side verification |
| **CDN caching 302 responses** | Not standard; browsers don't cache 302 by default; defeats analytics |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation Path |
|------------|--------|-----------------|
| **Sequential counter predictable** | Security: enumeration of all short URLs | Key-range service (pre-allocate random ranges); or add random suffix |
| **Single-region primary** | Region failure = 5-10 min RTO | Aurora Global Database (active standby) |
| **Click count eventual consistency** | Dashboard shows stale counts (~10s) | Acceptable for analytics; real-time via Redis buffer |
| **No link editing** | User cannot update destination | Feature request: new short code + optional redirect chain |
| **6-char code limit** | 56B codes; 6B used in 5 years → 9x headroom | Move to 7 chars (3.5T) when needed; zero-downtime migration |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **Key-range service** | Medium | Unpredictable codes, better security, horizontal key gen |
| **Aurora Global Database** | Low | <1s RPO, <5min RTO cross-region |
| **Advanced analytics pipeline** | High | Kinesis → Redshift/OpenSearch for geography, referrer, device |
| **Link editing (redirect chain)** | Medium | Update destination without changing short code |
| **QR code generation** | Low | On-demand image generation via Lambda + S3 |
| **Custom domain support** | Medium | CNAME verification, SSL cert management (ACM) |
| **ML-based phishing detection** | High | Real-time URL scanning, reduce blocklist false negatives |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Counter + Base62 for code generation** — Zero collisions, atomic, 56B capacity with 6 chars; predictable but mitigated by key-range service
2. **Read-through Redis cache (24h TTL) + Aurora read replicas** — 95%+ cache hit rate, sub-200ms p99 redirect latency, handles 40K QPS reads
3. **Async click aggregation via SQS** — Decouples click counting from hot path, 100x write reduction, eventual consistency acceptable
4. **HTTP 302 redirects** — Preserves analytics, enables revocation, supports A/B testing; trade-off: more origin traffic vs 301
5. **Aurora PostgreSQL with read replicas** — Strong consistency for writes, SQL flexibility for admin, 2TB fits single instance, vertical then horizontal scale

### Biggest Technical Challenges
1. **Redirect latency at scale** — Solved by multi-layer caching (Redis + read replicas + connection pooling)
2. **Code generation without collisions** — Solved by Redis INCR (atomic) + Base62; key-range service for unpredictability
3. **Cache stampede on cold keys** — Solved by probabilistic TTL jitter + read-through pattern
4. **Click counting without blocking redirects** — Solved by async SQS + Redis buffer + batch flush
5. **Expiration without table scans** — Solved by read-time check + background reclamation job

### Key Trade-offs
| Sacrificed | Gained |
|------------|--------|
| **Strong consistency on redirects** (eventual via replica lag) | **Low latency** (cache + replicas), **high availability** |
| **Real-time click counts** (10s delay) | **Zero write latency on redirect hot path** |
| **Code unpredictability** (sequential counter) | **Zero collision checks**, **simple implementation** |
| **301 browser caching** (load reduction) | **Analytics, revocation, A/B testing capability** |
| **Multi-region active-active** (complexity, cost) | **Single-region simplicity**; DR via pilot light (5min RTO) |

### Potential Follow-up Questions
1. **How would you handle 10x traffic (400K QPS reads)?**
   - Add Redis shards, more Aurora replicas, key-range sharding, CloudFront edge caching improvements
2. **How to make codes unpredictable without key-range service?**
   - XOR counter with secret per-server salt; or Feistel network encryption of counter
3. **How to support custom domains (e.g., `brand.com/abc`)?**
   - CNAME verification, ACM certs, routing by Host header, separate namespace
4. **How to detect and handle malicious redirects at scale?**
   - Async Safe Browsing API integration, ML classifier on destination, user reporting, blocklist propagation
5. **How to migrate from 6-char to 7-char codes?**
   - Dual-write: new creates get 7 chars; 6-char reads unchanged; no migration needed (forward compatible)
6. **What if Redis loses data on failover?**
   - Aurora is source of truth; cache repopulates on read miss; click buffer replay from SQS DLQ
7. **How to implement rate limiting per user vs per IP?**
   - Token bucket in Redis: `ratelimit:{user_id}` and `ratelimit:{ip}`; Lua script for atomic check+decrement
8. **How to handle "link rot" (destination returns 404)?**
   - Periodic HEAD checks (sampling), user reports, auto-expire after N consecutive failures
9. **How to shard the database if needed?**
   - Hash `short_code` → 64 shards; key-range service assigns ranges; application routes by hash
10. **How to add real-time analytics dashboard?**
    - Kinesis Data Streams (click events) → Kinesis Data Analytics (Flink) → OpenSearch/Dashboard; separate from core path