# System Design: URL Preview / Metadata Fetcher

## 1. Problem Understanding

### Problem Statement
Design a URL Preview / Metadata Fetcher service that extracts rich metadata (title, description, images, video, author, etc.) from web pages when users share links in chat applications, social media posts, email clients, or collaboration tools. The service must fetch, parse, and return structured preview data (Open Graph, Twitter Cards, JSON-LD, microdata, HTML meta tags) within strict latency budgets while protecting against SSRF, respecting robots.txt, and handling redirects, malformed HTML, and adversarial content.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Who are the consumers?** | Internal services (chat, social feed, email composer), public API for developers, webhook callbacks |
| **What metadata standards to support?** | Open Graph (og:*), Twitter Cards (twitter:*), JSON-LD (schema.org), HTML `<meta>`, `<title>`, `<link rel="image_src">`, oEmbed |
| **What is the expected scale?** | 10M preview requests/day peak, 100K QPS burst, global distribution |
| **Latency budget?** | P50 < 500ms, P99 < 2s end-to-end (fetch + parse + response) |
| **Freshness requirements?** | Cache TTL 6h for static content, 15min for news/social; manual purge API |
| **Authentication?** | API keys for public tier; mTLS/JWT for internal services; rate limiting per key |
| **Content size limits?** | Max 10MB HTML download; max 5MB per image; timeout 10s connect, 30s total |
| **Robots.txt compliance?** | Mandatory — fetch and parse robots.txt per domain before crawling |
| **SSRF protection?** | Mandatory — block private IPs, metadata endpoints, loopback, link-local |
| **Redirect handling?** | Follow up to 10 redirects; track final URL for canonicalization |
| **Failure semantics?** | Return partial data on parse errors; 504 on fetch timeout; 422 on invalid URL |

### Scope & Assumptions
**In Scope:**
- HTTP/HTTPS URL fetching with redirect following
- Metadata extraction: Open Graph, Twitter Cards, JSON-LD, microdata, basic HTML meta
- Image/video metadata (dimensions, type, size via HEAD request)
- Caching layer with TTL and invalidation
- Rate limiting per domain (politeness) and per API key
- robots.txt fetching and compliance
- SSRF protection (private IP blocking, DNS rebinding mitigation)
- Async batch preview endpoint for bulk operations
- Observability: metrics, tracing, structured logging

**Out of Scope:**
- JavaScript rendering / headless browser execution (SPA content)
- Full-page screenshot generation
- PDF/Office document parsing
- Video transcoding or thumbnail generation
- User-facing UI (this is a backend API service)
- Content moderation / safety classification (separate pipeline)
- Historical archive of previews (only current cached version)

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Chat/Social Client** | Mobile/web app requesting preview when user pastes a link |
| **API Consumer** | Third-party developer integrating link previews |
| **Internal Services** | Notification service, email composer, search indexer |
| **Admin/Operator** | Manages cache purge, rate limit configs, blocklists |
| **Monitoring System** | Consumes metrics, traces, alerts |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | Accept a URL and return structured metadata (title, description, canonical URL, images, videos, site name, type, author, published time) | P0 |
| FR-2 | Support Open Graph, Twitter Cards, JSON-LD (schema.org), HTML meta tags, oEmbed discovery | P0 |
| FR-3 | Follow HTTP redirects (max 10), return final canonical URL | P0 |
| FR-4 | Fetch and respect robots.txt per domain (crawl-delay, disallow paths) | P0 |
| FR-5 | Enforce per-domain rate limiting (politeness: max 1 req/sec default, configurable) | P0 |
| FR-6 | Block SSRF targets: private RFC1918, loopback, link-local, cloud metadata endpoints (169.254.169.254) | P0 |
| FR-7 | Cache successful previews with TTL (configurable per content-type); serve stale-while-revalidate | P1 |
| FR-8 | Batch preview endpoint: accept up to 100 URLs, return results asynchronously via webhook/polling | P1 |
| FR-9 | Cache invalidation API: purge by URL, domain, or pattern | P1 |
| FR-10 | Return structured error codes: timeout, robots_denied, ssrf_blocked, too_large, parse_error, not_found | P1 |
| FR-11 | Extract image/video metadata via HEAD request (content-type, content-length, dimensions if in headers) | P2 |
| FR-12 | Support conditional requests (ETag/Last-Modified) for revalidation | P2 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR-1 | **Latency**: P50 ≤ 500ms, P95 ≤ 1.5s, P99 ≤ 2s (cache hit P50 ≤ 50ms) | P0 |
| NFR-2 | **Availability**: 99.95% (≤ 4.38 min downtime/month) | P0 |
| NFR-3 | **Throughput**: 10K sustained QPS, 100K burst QPS | P0 |
| NFR-4 | **Cache Hit Rate**: ≥ 85% for repeated URLs within TTL window | P1 |
| NFR-5 | **Durability**: Cached previews persisted for TTL duration; survive node restarts | P1 |
| NFR-6 | **Scalability**: Horizontal scaling of fetchers, parsers, cache; multi-region active-active | P1 |
| NFR-7 | **Security**: TLS 1.2+ in transit; encryption at rest for cached data; audit logs for all fetches | P1 |
| NFR-8 | **Observability**: Distributed tracing (100% sampled for errors, 10% for success); structured JSON logs | P1 |
| NFR-9 | **Cost Efficiency**: ≤ $0.001 per preview at scale (compute + bandwidth + storage) | P2 |

### Out of Scope
- JavaScript rendering (React/Vue/Angular SPAs)
- Screenshot/thumbnail generation
- PDF/Document parsing
- Video transcoding
- Content safety/moderation
- User authentication/authorization (handled by API Gateway)
- Historical preview versioning

---

## 3. Capacity Estimation

### Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Daily Active Users (DAU) | 50M | Chat/social app scale |
| Preview requests per user/day | 0.2 | 1 preview per 5 messages |
| **Daily Preview Requests** | **10M** | 50M × 0.2 |
| Peak QPS (3× average) | **~350 QPS avg, 1K peak** | 10M / 86.4K × 3 |
| **Burst QPS** (viral link) | **100K** | Single URL shared widely |
| Batch preview requests/day | 100K | Bulk imports, analytics |

### Read / Write Ratio
- **Read (cache hit)**: ~85% of requests → serve from cache
- **Write (cache miss + fetch)**: ~15% of requests → fetch + parse + store
- **Cache write rate**: 1.5M writes/day (10M × 0.15)
- **Cache read rate**: 8.5M reads/day

### Storage Estimation
| Data Type | Size per Entry | Daily Entries | Daily Growth | 30-Day Retention |
|-----------|----------------|---------------|--------------|------------------|
| Preview Metadata (JSON) | ~2 KB | 1.5M (unique URLs) | 3 GB | 90 GB |
| robots.txt (per domain) | ~500 B | 100K domains | 50 MB | 1.5 GB |
| Rate limit counters (Redis) | ~100 B | 1M keys | 100 MB | — (TTL 1h) |
| **Total** | | | **~3.15 GB/day** | **~95 GB** |

**Object Storage (S3) for raw HTML (optional, debug/audit):**
- 10MB max × 1.5M fetches/day = 15 TB/day → **NOT stored** (only metadata cached)
- Store only on explicit debug flag: ~0.1% → 15 GB/day

### Bandwidth Estimation
| Direction | Calculation | Value |
|-----------|-------------|-------|
| **Egress (fetch)** | 1.5M fetches/day × 500 KB avg | **~750 GB/day** (8.7 Gbps sustained) |
| **Ingress (client API)** | 10M req/day × 2 KB req + 5 KB resp | **~70 GB/day** |
| **Inter-service** | Cache sync, metrics, traces | **~50 GB/day** |

### Key Observations
1. **Fetch bandwidth dominates** — 8.7 Gbps sustained; need efficient connection pooling, HTTP/2, compression
2. **Cache hit rate is critical** — 85% target means only 1.5M fetches/day vs 10M requests
3. **Burst handling** — 100K QPS for viral links requires queue-based async processing + cache warming
4. **Per-domain politeness** — Rate limiting spreads fetch load over time; prevents IP bans
5. **SSRF protection adds latency** — DNS resolution + IP validation per fetch; cache DNS results

---

## 4. API Design

### REST Endpoints

#### Single URL Preview
```
GET /v1/preview?url=https://example.com/article
```

**Query Parameters:**
| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `url` | string | Yes | Absolute URL to preview (HTTP/HTTPS only) |
| `fresh` | boolean | No | Bypass cache, force fresh fetch (rate limited) |
| `timeout_ms` | integer | No | Override default fetch timeout (max 30000) |
| `fields` | string | No | Comma-separated field mask (title,description,images,...) |

**Response (200 OK):**
```json
{
  "url": "https://example.com/article",
  "final_url": "https://example.com/article?utm_source=preview",
  "title": "Article Title",
  "description": "Article description for preview",
  "site_name": "Example Site",
  "type": "article",
  "images": [
    {
      "url": "https://cdn.example.com/img.jpg",
      "width": 1200,
      "height": 630,
      "mime_type": "image/jpeg",
      "size_bytes": 45000,
      "alt": "Article hero image"
    }
  ],
  "videos": [
    {
      "url": "https://cdn.example.com/video.mp4",
      "mime_type": "video/mp4",
      "width": 1280,
      "height": 720,
      "duration_seconds": 120
    }
  ],
  "author": "Jane Doe",
  "published_time": "2024-01-15T10:30:00Z",
  "modified_time": "2024-01-15T12:00:00Z",
  "expiration_time": null,
  "tags": ["tech", "programming"],
  "metadata_source": "open_graph",
  "fetched_at": "2024-01-15T12:05:00Z",
  "cache_status": "HIT",
  "ttl_seconds": 21600
}
```

**Error Responses:**
| Code | Error Type | Description |
|------|------------|-------------|
| 400 | `invalid_url` | Malformed or unsupported URL scheme |
| 422 | `ssrf_blocked` | URL resolves to blocked IP range |
| 429 | `rate_limited` | Per-key or per-domain limit exceeded |
| 504 | `fetch_timeout` | Upstream fetch exceeded timeout |
| 502 | `fetch_failed` | DNS error, TLS error, connection refused |
| 404 | `not_found` | HTTP 404/410 from origin |
| 500 | `parse_error` | HTML parsing failed (partial data may be in `data` field) |

#### Batch Preview (Async)
```
POST /v1/preview/batch
Content-Type: application/json
Idempotency-Key: <uuid>
```

**Request:**
```json
{
  "urls": ["https://a.com", "https://b.com", "https://c.com"],
  "webhook_url": "https://client.com/callback",
  "fields": "title,description,images",
  "priority": "normal"
}
```

**Response (202 Accepted):**
```json
{
  "batch_id": "batch_abc123",
  "status": "pending",
  "submitted_at": "2024-01-15T12:00:00Z",
  "estimated_completion": "2024-01-15T12:05:00Z"
}
```

**Webhook Callback (POST to webhook_url):**
```json
{
  "batch_id": "batch_abc123",
  "status": "completed",
  "results": [
    {"url": "https://a.com", "status": "success", "data": {...}},
    {"url": "https://b.com", "status": "robots_denied", "error": "Disallowed by robots.txt"},
    {"url": "https://c.com", "status": "success", "data": {...}}
  ],
  "completed_at": "2024-01-15T12:02:30Z"
}
```

#### Cache Management
```
DELETE /v1/cache?url=https://example.com/article
DELETE /v1/cache?domain=example.com
DELETE /v1/cache?pattern=example.com/blog/*
```

**Response (200 OK):**
```json
{"purged_keys": 42, "domains_affected": ["example.com"]}
```

#### Health & Metrics
```
GET /healthz                    # Liveness
GET /readyz                     # Readiness (cache + fetcher pool healthy)
GET /metrics                    # Prometheus metrics
```

### Authentication & Authorization
- **Public API**: API Key in `Authorization: Bearer <key>` header; rate limited per key (1000 req/min default)
- **Internal Services**: mTLS + JWT with `preview:read` scope; higher rate limits (10K req/min)
- **Admin**: Separate API key with `preview:admin` scope for cache purge, config

### Idempotency
- Batch endpoint requires `Idempotency-Key` header (UUID v4)
- Single preview GET is naturally idempotent (cache key = normalized URL)
- Fetch workers use URL + ETag/Last-Modified for conditional revalidation

### Pagination / Filtering
- Not applicable for single preview
- Batch results returned in webhook payload (max 100 URLs per batch)

---

## 5. Data Model & Database Design

### Core Entities

#### 1. PreviewMetadata (Cached Preview)
| Field | Type | Description |
|-------|------|-------------|
| `cache_key` | string (PK) | Normalized URL (lowercase, sorted query params, fragment removed) |
| `final_url` | string | Canonical URL after redirects |
| `title` | string | Page title (og:title, twitter:title, <title>) |
| `description` | string | Description (og:description, twitter:description, meta description) |
| `site_name` | string | og:site_name or domain |
| `type` | string | og:type (website, article, video, product, etc.) |
| `images` | JSON array | Array of ImageMetadata objects |
| `videos` | JSON array | Array of VideoMetadata objects |
| `author` | string | article:author, twitter:creator |
| `published_time` | timestamp | article:published_time |
| `modified_time` | timestamp | article:modified_time |
| `expiration_time` | timestamp | article:expiration_time |
| `tags` | string array | article:tag, keywords |
| `metadata_source` | enum | `open_graph`, `twitter_card`, `json_ld`, `html_meta`, `mixed` |
| `fetched_at` | timestamp | When the preview was last fetched |
| `expires_at` | timestamp | TTL expiration (fetched_at + ttl) |
| `etag` | string | Origin ETag for revalidation |
| `last_modified` | timestamp | Origin Last-Modified for revalidation |
| `fetch_status` | enum | `success`, `partial`, `failed` |
| `error_code` | string | Nullable: `timeout`, `robots_denied`, `ssrf_blocked`, `too_large`, `not_found` |
| `content_hash` | string | SHA-256 of raw HTML (for change detection) |

#### 2. ImageMetadata
| Field | Type | Description |
|-------|------|-------------|
| `url` | string | Absolute image URL |
| `width` | integer | Width in pixels (from og:image:width or HEAD) |
| `height` | integer | Height in pixels |
| `mime_type` | string | image/jpeg, image/png, image/webp, etc. |
| `size_bytes` | integer | File size from Content-Length |
| `alt` | string | og:image:alt or alt text |

#### 3. VideoMetadata
| Field | Type | Description |
|-------|------|-------------|
| `url` | string | Video URL |
| `mime_type` | string | video/mp4, video/webm |
| `width` | integer | Width |
| `height` | integer | Height |
| `duration_seconds` | integer | Duration if available |

#### 4. RobotsTxtEntry
| Field | Type | Description |
|-------|------|-------------|
| `domain` | string (PK) | e.g., `example.com` |
| `user_agent` | string | `*` or specific bot name |
| `disallow_paths` | string array | Paths disallowed |
| `allow_paths` | string array | Paths explicitly allowed |
| `crawl_delay_seconds` | float | Crawl-delay directive |
| `sitemap_urls` | string array | Sitemap references |
| `fetched_at` | timestamp | When robots.txt was fetched |
| `expires_at` | timestamp | TTL (default 24h) |
| `parse_status` | enum | `success`, `failed`, `not_found` |

#### 5. DomainRateLimit
| Field | Type | Description |
|-------|------|-------------|
| `domain` | string (PK) | e.g., `example.com` |
| `tokens` | integer | Current token bucket tokens |
| `last_refill` | timestamp | Last refill time |
| `max_tokens` | integer | Bucket capacity (default 10) |
| `refill_rate_per_sec` | float | Tokens per second (default 1.0) |
| `blocked_until` | timestamp | Nullable: temporary block for 429/5xx |

### Database Selection

| Data | Store | Justification |
|------|-------|---------------|
| **PreviewMetadata** | **DynamoDB** (primary) + **ElastiCache Redis** (L2 cache) | Single-digit ms latency, auto-scaling, TTL support, 95% reads from Redis |
| **RobotsTxtEntry** | **DynamoDB** | Low write volume (100K domains), TTL auto-expiry, strong consistency for compliance |
| **DomainRateLimit** | **ElastiCache Redis** (only) | High-frequency counter updates, atomic Lua scripts, TTL-based expiry, no durability needed |
| **Raw HTML (debug)** | **S3** (optional) | Cheap, durable, lifecycle policies; only for sampled debug fetches |
| **Audit Logs** | **CloudWatch Logs** + **S3** (via Firehose) | Structured JSON, retention, Athena queryable |

### Schema Design (DynamoDB)

**Table: `PreviewCache`**
```
PK: cache_key (String)          # Normalized URL
GSI1: domain-fetched_at (domain, fetched_at)  # For domain-level queries, TTL scans
TTL: expires_at (Epoch seconds) # Auto-expiry
```
- **Item size**: ~2 KB → fits in 4 KB item limit
- **Read capacity**: 8.5M reads/day = ~100 RCU sustained; burst to 10K RCU
- **Write capacity**: 1.5M writes/day = ~18 WCU sustained; burst to 1K WCU
- **On-demand billing** for unpredictable bursts

**Table: `RobotsTxtCache`**
```
PK: domain (String)
TTL: expires_at
```
- 100K items, tiny; on-demand

### Indexing Strategy
- **Primary access**: `GET cache_key` → single-key read (DynamoDB) or `GET key` (Redis)
- **Domain scan**: GSI1 for admin purge by domain, TTL cleanup scans
- **No complex queries** — access pattern is key-value

### Partitioning / Sharding
- **DynamoDB**: Automatic partitioning by `cache_key` hash; uniform distribution since URLs are diverse
- **Redis Cluster**: 16384 slots; key = `cache_key` → slot = CRC16(key) % 16384
- **Rate limit Redis**: Separate cluster or sharded by domain hash

### Data Lifecycle
| Data | TTL | Policy |
|------|-----|--------|
| PreviewMetadata | 6h (default), 15m (news), 1h (social), 24h (static) | Configurable per domain pattern; `Cache-Control` header respected if present |
| RobotsTxtEntry | 24h | Re-fetch on expiry; stale-while-revalidate 1h |
| DomainRateLimit | 1h (sliding window) | Auto-expire inactive domains |
| Raw HTML (S3) | 7 days | Lifecycle: Standard → IA (30d) → Glacier (90d) → Delete (1y) |
| Audit Logs | 90 days hot, 1 year cold | CloudWatch → S3 via Firehose |

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph Client["Clients"]
        ChatApp[Chat / Social App]
        APIConsumer[API Consumers]
        InternalSvc[Internal Services]
    end

    subgraph Edge["Edge Layer"]
        DNS[DNS / Route53]
        CDN[CDN / CloudFront]
        WAF[WAF]
        APIGW[API Gateway]
    end

    subgraph SyncPath["Synchronous Preview Path (Cache Hit)"]
        Cache[Redis Cluster<br/>L2 Cache]
    end

    subgraph AsyncPath["Asynchronous Fetch Path (Cache Miss)"]
        Queue[Message Queue<br/>SQS / Kafka]
        Fetchers[Fetcher Workers<br/>Stateless Pool]
        Parsers[Parser Workers<br/>Stateless Pool]
        Robots[Robots.txt Service]
        RateLimiter[Domain Rate Limiter<br/>Redis + Lua]
        SSRF[SSRF Guard<br/>DNS + IP Validation]
    end

    subgraph Storage["Storage Layer"]
        DynamoDB[(DynamoDB<br/>Preview Cache)]
        RobotsDB[(DynamoDB<br/>Robots.txt Cache)]
        S3[(S3<br/>Raw HTML Debug)]
        RedisRL[(Redis<br/>Rate Limit Counters)]
    end

    subgraph Observability["Observability"]
        Metrics[Metrics / Prometheus]
        Traces[Distributed Tracing<br/>X-Ray / Jaeger]
        Logs[Structured Logs<br/>CloudWatch / ELK]
        Alerts[Alerting]
    end

    ChatApp --> DNS
    APIConsumer --> DNS
    InternalSvc --> DNS
    DNS --> CDN
    CDN --> WAF
    WAF --> APIGW
    APIGW --> Cache

    Cache -->|Hit| APIGW
    Cache -->|Miss| Queue

    Queue --> Fetchers
    Fetchers --> SSRF
    Fetchers --> Robots
    Fetchers --> RateLimiter
    Fetchers -->|HTTP Fetch| Internet[(Internet)]
    Internet --> Fetchers
    Fetchers --> Parsers
    Parsers --> DynamoDB
    Parsers --> Cache
    Parsers --> S3
    Robots --> RobotsDB
    RateLimiter --> RedisRL

    Fetchers --> Metrics
    Fetchers --> Traces
    Fetchers --> Logs
    Parsers --> Metrics
    Parsers --> Traces
    Parsers --> Logs
    APIGW --> Metrics
    APIGW --> Traces
    APIGW --> Logs
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | Auth, rate limiting (per-key), request validation, routing, response caching (short TTL) | AWS API Gateway / Kong / Envoy |
| **CDN (CloudFront)** | Cache successful preview responses at edge (TTL 60s); absorb viral bursts | CloudFront |
| **WAF** | Block malicious payloads, SQLi, XSS in URL params; IP reputation | AWS WAF |
| **Redis Cluster (L2 Cache)** | Hot preview cache; sub-ms latency; 85% hit target; LRU eviction | ElastiCache Redis Cluster (cluster mode) |
| **SQS / Kafka** | Decouple fetch from API; buffer bursts; retry with backoff; DLQ for poison messages | SQS FIFO (ordering per URL) or Kafka |
| **Fetcher Workers** | HTTP fetch with redirect following, timeout, compression, SSRF guard, robots.txt check, rate limiting | Go/Rust on ECS Fargate / Lambda; connection pooling |
| **Parser Workers** | HTML parsing, metadata extraction (OG, Twitter, JSON-LD, microdata), normalization, validation | Go/Rust; `goquery`, `htmlquery`, custom JSON-LD parser |
| **Robots.txt Service** | Fetch, parse, cache robots.txt per domain; evaluate `Disallow`/`Allow`/`Crawl-delay` | Shared library + DynamoDB cache |
| **Domain Rate Limiter** | Token bucket per domain (Redis + Lua); enforce politeness; configurable per domain | Redis Cluster + Lua scripts |
| **SSRF Guard** | DNS resolution → IP validation → block private/link-local/metadata IPs; DNS rebinding protection (pin TTL) | Shared library; cached DNS results (TTL 60s) |
| **DynamoDB** | Durable preview storage; TTL auto-expiry; GSI for domain scans | On-demand capacity |
| **S3** | Optional raw HTML storage for debug/audit (sampled 0.1%) | Lifecycle policies |
| **CloudWatch / X-Ray** | Metrics, traces, logs, alerts | Native AWS |

### Communication Patterns

| Interaction | Pattern | Protocol | Notes |
|-------------|---------|----------|-------|
| Client → API Gateway | Synchronous | HTTPS/REST | Request-response; 2s timeout |
| API Gateway → Redis | Synchronous | RESP3 | `GET` cache_key; P50 < 1ms |
| API Gateway → SQS | Async (fire-and-forget) | AWS SDK | `SendMessage` on cache miss |
| SQS → Fetchers | Async (polling) | AWS SDK | Long polling (20s); batch size 10 |
| Fetchers → Origin | Synchronous | HTTP/1.1, HTTP/2 | Connection pool; 10s connect, 30s total |
| Fetchers → Robots/RateLimit/SSRF | Synchronous (local) | In-process / Redis | Sub-ms; cached decisions |
| Fetchers → Parsers | Async | SQS / Direct invoke | Separate queue for parsing |
| Parsers → DynamoDB/Redis | Synchronous | AWS SDK / RESP3 | `PutItem` + `SET` (pipeline) |
| Workers → Observability | Async (batch) | OTLP / CloudWatch | Non-blocking |

### Request / Data Flow

#### Cache Hit Path (85% of requests)
```
1. Client → DNS → CloudFront → WAF → API Gateway
2. API Gateway: Validate API key, check per-key rate limit
3. API Gateway: Normalize URL → cache_key
4. API Gateway → Redis: GET cache_key
5. Redis → API Gateway: Return PreviewMetadata (JSON)
6. API Gateway → Client: 200 OK + metadata + Cache-Control: max-age=60, stale-while-revalidate=300
```

#### Cache Miss Path (15% of requests)
```
1. Steps 1-4 above, Redis returns MISS
2. API Gateway → SQS: SendMessage {cache_key, url, request_id, priority, fields, idempotency_key}
3. API Gateway → Client: 202 Accepted {request_id, estimated_ready_ms: 2000} OR 200 with stale data if stale-while-revalidate
4. Fetcher Worker polls SQS, receives message
5. Fetcher: SSRF Guard → resolve DNS → validate IP (block if private/metadata)
6. Fetcher: Robots.txt Service → check domain robots.txt (cached or fetch)
7. Fetcher: Domain Rate Limiter → acquire token (Redis Lua); wait/backoff if empty
8. Fetcher: HTTP GET with headers (Accept: text/html, User-Agent: PreviewBot/1.0, If-None-Match, If-Modified-Since)
9. Origin → Fetcher: Response (follow redirects ≤10, max 10MB, timeout 30s)
10. Fetcher → Parser Queue: SendMessage {request_id, final_url, html, headers, content_hash}
11. Parser Worker: Parse HTML → extract metadata (priority: JSON-LD > OG > Twitter > HTML meta)
12. Parser: Normalize, validate, enrich (HEAD images for dimensions)
13. Parser → DynamoDB: PutItem (TTL = now + ttl_seconds)
14. Parser → Redis: SET cache_key JSON EX ttl_seconds
15. Parser → S3 (sampled): PutObject raw HTML
16. Parser → Metrics/Traces/Logs: Record success, latency, source
```

#### Batch Preview Flow
```
1. Client → API Gateway: POST /v1/preview/batch {urls[], webhook_url, idempotency_key}
2. API Gateway: Validate, deduplicate URLs, check per-key batch quota
3. API Gateway → SQS (Batch Queue): SendMessageBatch (up to 10 per message)
4. API Gateway → Client: 202 {batch_id}
5. Batch Fetcher Workers: Process each URL (same as single fetch but with batch context)
6. Batch Aggregator: Collect results, handle partial failures
7. Batch Aggregator → Webhook: POST results (with retry + exponential backoff)
8. Batch Aggregator → Client (polling fallback): GET /v1/preview/batch/{batch_id}
```

### Technology Choices Justification

| Choice | Rationale |
|--------|-----------|
| **Go/Rust for workers** | Low memory, fast HTTP, excellent concurrency, small containers for Fargate/Lambda |
| **SQS over Kafka** | Fully managed, infinite scaling, FIFO for per-URL ordering, DLQ native, lower ops burden |
| **DynamoDB** | Single-digit ms, auto-scaling, TTL, on-demand billing, no schema migration |
| **ElastiCache Redis Cluster** | Sub-ms latency, horizontal scaling, Lua for atomic rate limiting, LRU eviction |
| **CloudFront** | Global edge cache for viral links; absorbs 90%+ of burst traffic at edge |
| **ECS Fargate** | Serverless containers; no EC2 management; scale to 0; fast startup for burst |
| **X-Ray + CloudWatch** | Native integration; no agent management; cost-effective at scale |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Metadata Extraction Pipeline

```mermaid
sequenceDiagram
    participant Client
    participant APIGW as API Gateway
    participant Redis
    participant SQS
    participant Fetcher
    participant SSRF as SSRF Guard
    participant Robots as Robots.txt
    participant RateLimit as Domain Rate Limiter
    participant Origin
    participant Parser
    participant DynamoDB
    participant S3

    Client->>APIGW: GET /preview?url=...
    APIGW->>Redis: GET cache_key
    alt Cache Hit
        Redis-->>APIGW: PreviewMetadata
        APIGW-->>Client: 200 OK + metadata
    else Cache Miss
        APIGW->>SQS: SendMessage {url, request_id}
        APIGW-->>Client: 202 Accepted {request_id}
        Fetcher->>SQS: ReceiveMessage
        Fetcher->>SSRF: Validate URL (DNS + IP check)
        SSRF-->>Fetcher: Allowed / Blocked
        Fetcher->>Robots: Check robots.txt (cached or fetch)
        Robots-->>Fetcher: Allow / Delay / Disallow
        Fetcher->>RateLimit: Acquire token (Lua)
        RateLimit-->>Fetcher: Token granted / Wait
        Fetcher->>Origin: HTTP GET (redirects, timeouts)
        Origin-->>Fetcher: HTML + Headers
        Fetcher->>SQS (Parser): SendMessage {html, final_url, headers}
        Parser->>SQS: ReceiveMessage
        Parser->>Parser: Extract metadata (JSON-LD → OG → Twitter → HTML)
        Parser->>Parser: Normalize & Validate
        Parser->>DynamoDB: PutItem (TTL)
        Parser->>Redis: SET cache_key EX ttl
        Parser->>S3: PutObject (sampled)
        Parser-->>Metrics: Record latency, source, status
    end
```

### Metadata Extraction Priority & Logic

| Priority | Source | Fields Extracted | Notes |
|----------|--------|------------------|-------|
| 1 | **JSON-LD (schema.org)** | `Article`, `NewsArticle`, `BlogPosting`, `VideoObject`, `Product`, `WebPage` | Most structured; multiple `@type` possible; pick most specific |
| 2 | **Open Graph** | `og:title`, `og:description`, `og:image`, `og:video`, `og:type`, `og:site_name`, `og:url`, `article:*` | De facto standard for social; multiple `og:image` allowed |
| 3 | **Twitter Cards** | `twitter:title`, `twitter:description`, `twitter:image`, `twitter:player`, `twitter:card` | Fallback for OG; `summary_large_image` preferred |
| 4 | **HTML Meta** | `<title>`, `<meta name="description">`, `<meta name="keywords">`, `<link rel="image_src">`, `<meta property="...">` | Basic fallback |
| 5 | **Microdata / RDFa** | `itemprop="name"`, `itemprop="description"`, `itemprop="image"` | Schema.org in HTML attributes; rare but valid |

**Merging Strategy:**
- Start with empty result object
- For each source in priority order: **merge non-empty fields** (higher priority wins)
- `images`: Collect all unique URLs from all sources; deduplicate by URL; sort by priority source then `og:image:width` desc
- `videos`: Collect from `og:video`, `twitter:player`, JSON-LD `VideoObject`
- `metadata_source`: Record highest-priority source that contributed ≥1 field

### Concurrency Handling

| Scenario | Handling |
|----------|----------|
| **Concurrent fetches for same URL** | **Request coalescing**: First fetcher acquires distributed lock (Redis `SETNX lock:<cache_key> EX 30`); others wait on lock or poll cache. Prevents duplicate fetches. |
| **Concurrent cache writes** | DynamoDB `PutItem` with `ConditionExpression: attribute_not_exists(cache_key) OR fetched_at < :new_fetched_at` — last-write-wins by timestamp |
| **Parser scaling** | SQS concurrency = number of parser tasks; each message processed once (visibility timeout 60s); idempotent by `request_id` |
| **Rate limiter contention** | Redis Lua script executes atomically; no race on token bucket refill |

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **Cache Read (Redis)** | Eventual (stale-while-revalidate) | Acceptable for previews; 60s edge TTL + 300s SWR |
| **Cache Write (Redis + DynamoDB)** | Eventual (async dual-write) | Parser writes to both; Redis may lag DynamoDB by <100ms |
| **Robots.txt Check** | Strong (DynamoDB consistent read) | Compliance requirement; must not crawl disallowed |
| **Rate Limit** | Strong (Redis atomic Lua) | Correctness critical; token bucket must be accurate |
| **SSRF Guard** | Strong (DNS + IP validation per fetch) | Security critical; no caching of "allowed" decisions |

### Caching Strategy

| Layer | Key | TTL | Eviction | Invalidation |
|-------|-----|-----|----------|--------------|
| **CloudFront (Edge)** | Normalized URL + query params | 60s (success), 10s (error) | LRU | `Cache-Control`, purge API |
| **API Gateway Response Cache** | Same | 30s | LRU | Same |
| **Redis (L2)** | `preview:<cache_key>` | Dynamic (6h default, 15m news, 1h social) | LRU + TTL | Purge API, TTL expiry, content hash change |
| **DynamoDB** | `cache_key` (PK) | TTL attribute (`expires_at`) | Auto-expiry | Purge API (DeleteItem), TTL |
| **Robots.txt (DynamoDB)** | `domain` (PK) | 24h | Auto-expiry | Purge API, TTL |
| **DNS Cache (in-process)** | `domain` → `[]IP` | 60s (respect TTL min 60s) | LRU | TTL expiry |
| **Rate Limit (Redis)** | `ratelimit:<domain>` | 1h sliding | Auto-expiry | Inactivity |

**Cache Invalidation Triggers:**
1. **Explicit Purge API** → Delete from Redis + DynamoDB + CloudFront invalidation
2. **TTL Expiry** → Automatic (Redis TTL, DynamoDB TTL)
3. **Content Hash Change** → On re-fetch, if `content_hash` differs, overwrite cache
4. **Robots.txt Change** → Next fetch re-evaluates; no proactive invalidation
5. **Error State** → Cache errors for 10s only (prevent error caching storms)

### Asynchronous Processing

**Queues:**
| Queue | Purpose | Retention | Visibility Timeout | DLQ |
|-------|---------|-----------|-------------------|-----|
| `preview-fetch` | Cache miss fetch jobs | 14 days | 60s | `preview-fetch-dlq` |
| `preview-parse` | HTML parsing jobs | 14 days | 60s | `preview-parse-dlq` |
| `preview-batch` | Batch preview jobs | 14 days | 300s | `preview-batch-dlq` |
| `preview-revalidate` | Periodic revalidation (cron-triggered) | 14 days | 60s | `preview-revalidate-dlq` |

**Retry Policy:**
- **Fetch**: 3 attempts, exponential backoff (1s, 4s, 10s), jitter ±20%
- **Parse**: 2 attempts (parsing is deterministic; retry only on worker crash)
- **Batch**: 3 attempts per URL; aggregate results; webhook retry 5× (1m, 5m, 15m, 1h, 6h)

**Dead Letter Handling:**
- DLQ messages → CloudWatch Alarm → PagerDuty
- Admin can inspect, fix (e.g., update blocklist), replay via CLI

### Failure Scenarios & Recovery

| Failure Point | Detection | Mitigation | Recovery |
|---------------|-----------|------------|----------|
| **Origin timeout** | Fetcher timeout (30s) | Return 504; cache error for 10s; increment domain error rate | Auto-retry on next request; circuit breaker if error rate > 50% |
| **Origin returns 429/5xx** | HTTP status | Backoff per `Retry-After` or exponential; increment domain error rate | Circuit breaker: block domain for 5m if 10 consecutive 5xx |
| **SSRF block** | IP validation fails | Immediate 422; no fetch attempted; log for audit | N/A (security control) |
| **Robots.txt disallow** | Robots service returns `Disallow` | Immediate 422 `robots_denied`; cache denial for 1h | Re-check on next request after TTL |
| **Parser crash (OOM, panic)** | SQS visibility timeout expiry | Message returns to queue; DLQ after 3 receives | Fix parser bug; replay from DLQ |
| **Redis cache unavailable** | Client timeout / error | Fail open: bypass cache, fetch directly; alert | Redis Cluster auto-failover; multi-AZ |
| **DynamoDB throttle** | `ProvisionedThroughputExceeded` | Exponential backoff + jitter; on-demand mode absorbs | On-demand billing; alert if sustained |
| **Fetcher pool exhaustion** | SQS `ApproximateAgeOfOldestMessage` > 30s | Auto-scale Fargate (target tracking: 10 msg/task); burst to Lambda | Scale-out alarm; max capacity guard |
| **Viral link burst** | CloudFront cache hit rate drops; SQS depth spikes | CloudFront absorbs 90%+; batch coalescing; priority queue for fresh requests | Pre-warm cache for known viral domains |

### Bottleneck Analysis

| Bottleneck | Symptom | Solution |
|------------|---------|----------|
| **Origin fetch latency** | P99 > 2s | Connection pooling (keep-alive), HTTP/2, DNS caching, geographic fetcher placement |
| **Parser CPU (complex HTML)** | Parser queue depth grows | Offload to dedicated parser pool; limit HTML size (10MB); streaming parse |
| **Redis hot keys (viral URL)** | Single key > 10K QPS | CloudFront edge cache absorbs; Redis read replicas; local in-process cache (10s TTL) |
| **Rate limiter Redis contention** | Lua script latency > 5ms | Shard rate limit keys by domain hash; local token batches (10 tokens) |
| **DynamoDB write throttle** | `ConsumedWriteCapacityUnits` near limit | On-demand mode; batch writes (25 items/WriteRequest); GSI only for admin |
| **SQS polling cost** | Empty receives at low load | Long polling (20s); scale fetchers to 0 via Fargate min=0 |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Component | Scaling Mechanism | Trigger |
|-----------|-------------------|---------|
| **API Gateway** | Managed (AWS) | Automatic |
| **CloudFront** | Managed (AWS) | Automatic |
| **Redis Cluster** | Add shards (rebalance slots) | CPU > 70%, memory > 80%, key count per shard |
| **Fetcher Workers (Fargate)** | Target tracking: `SQS ApproximateNumberOfMessagesVisible / desired_per_task` | Queue depth > 10 msg/task |
| **Parser Workers (Fargate)** | Same as fetchers | Queue depth > 10 msg/task |
| **DynamoDB** | On-demand / auto-scaling | Automatic |
| **Batch Workers** | Scheduled + queue depth | Batch queue depth |

**Scaling Limits:**
- Fargate: 1000 tasks/service (soft limit, can increase)
- SQS: Unlimited throughput (FIFO 3K msg/s per queue, use sharding)
- Redis Cluster: 500 nodes (90 shards × 5 replicas)
- DynamoDB: Virtually unlimited (on-demand)

### Load Balancing
- **API Gateway**: Managed LB distributes across AZs
- **Fargate Services**: AWS Service Discovery (Cloud Map) + ALB for internal gRPC/HTTP
- **Redis**: Client-side sharding (Redis Cluster protocol); no proxy
- **SQS**: Native partitioning; consumers poll multiple queues

### Fault Tolerance

| Layer | Redundancy | Failover |
|-------|------------|----------|
| **API Gateway** | Multi-AZ (managed) | Automatic |
| **CloudFront** | Global edge (200+ PoPs) | Automatic |
| **Redis Cluster** | 3 AZs, 3 replicas/shard | Automatic (promote replica) |
| **Fargate Tasks** | Min 3 tasks across 3 AZs | Task replacement < 30s |
| **DynamoDB** | 3 AZs, synchronous replication | Automatic |
| **SQS** | 3 AZs, durable | Automatic |
| **S3** | 3 AZs, 99.999999999% durability | Automatic |

**Graceful Degradation:**
- Redis down → Bypass cache, fetch directly (increased origin load, alert)
- Parser pool down → Queue backs up; fetchers continue; alert at 5min queue age
- Origin unreachable → Return cached stale data (if SWR) or 504; circuit breaker per domain

### Availability & Disaster Recovery

| Metric | Target | Strategy |
|--------|--------|----------|
| **Availability** | 99.95% | Multi-AZ deployment; health checks; graceful degradation |
| **RTO (Recovery Time Objective)** | 5 min | Automated failover; pre-warmed capacity in secondary region |
| **RPO (Recovery Point Objective)** | 0 (cache) / 1 min (DynamoDB) | DynamoDB Global Tables (active-active); Redis Global Datastore |
| **Backup** | Daily point-in-time | DynamoDB PITR (35 days); S3 versioning; Redis RDB snapshots |

**Multi-Region Active-Active:**
- **Primary**: us-east-1
- **Secondary**: eu-west-1, ap-southeast-1
- **DynamoDB Global Tables**: Replicate `PreviewCache` and `RobotsTxtCache`
- **Redis**: AWS Global Datastore (cross-region replication)
- **Routing**: Route 53 latency-based + health checks
- **Data Consistency**: Last-write-wins by `fetched_at` timestamp; conflicts rare (same URL fetched in two regions)

### Performance Optimization

| Optimization | Impact |
|--------------|--------|
| **HTTP/2 + Connection Pooling** | 30-50% latency reduction for multi-resource fetches |
| **DNS Caching (60s TTL)** | Eliminates DNS round-trip for repeated domains |
| **Streaming HTML Parse** | Parse while downloading; early exit if metadata found in `<head>` |
| **Early HEAD for Images** | Fetch image metadata without downloading body |
| **Brotli/Gzip Compression** | 70% bandwidth reduction for HTML |
| **CloudFront Edge Cache** | 90%+ of viral traffic served at edge (<50ms) |
| **Request Coalescing** | Prevents duplicate fetches for same URL |
| **Stale-While-Revalidate** | Serves stale data while background refresh runs |
| **Local In-Process Cache (10s)** | Protects Redis from hot-key stampede |

---

## 9. Security & Data Protection

### Authentication
- **Public API**: API Key (HMAC-SHA256 signed, rotated quarterly); transmitted via `Authorization: Bearer <key>`
- **Internal Services**: mTLS (SPIFFE/SPIRE) + JWT (RS256, 15min expiry, `preview:read` scope)
- **Admin**: Separate key with `preview:admin` scope; IP allowlist

### Authorization
| Resource | Policy |
|----------|--------|
| `GET /v1/preview` | `preview:read` scope; rate limit per key |
| `POST /v1/preview/batch` | `preview:write` scope; batch quota per key |
| `DELETE /v1/cache` | `preview:admin` scope; audit logged |
| `GET /metrics` | Internal network only; no auth |

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.2+ everywhere (ALB, API Gateway, Redis, DynamoDB, SQS, inter-service) |
| **At Rest (DynamoDB)** | AWS KMS managed key (SSE-KMS) |
| **At Rest (Redis)** | In-transit TLS; at-rest encryption (ElastiCache encryption at rest) |
| **At Rest (S3)** | SSE-S3 (AES-256) |
| **Secrets** | AWS Secrets Manager (API keys, DB passwords); rotated automatically |

### PII / Sensitive Data Handling
- **No PII stored** in preview metadata (only public page content)
- **URLs may contain PII** (query params with tokens, emails) → **Normalize**: strip known sensitive params (`token`, `api_key`, `session`, `email`, `password`) before caching
- **Audit Logs**: Log `cache_key` (normalized), not raw URL with sensitive params
- **Data Minimization**: Only store fields needed for preview; discard full HTML after parse (except 0.1% debug sample)

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **SSRF** | DNS resolution → IP validation: block RFC1918 (10/8, 172.16/12, 192.168/16), loopback (127/8), link-local (169.254/16), cloud metadata (169.254.169.254), private IPv6 (fc00::/7, ::1/128, fe80::/10); DNS rebinding protection: pin first resolved IP for TTL duration |
| **Rate Limit Bypass** | Per-API-key limits at Gateway; per-domain politeness at fetcher; distributed token bucket in Redis |
| **Large Response DoS** | Max 10MB HTML; streaming parse; timeout 30s; cancel on size exceed |
| **Redirect Loops** | Max 10 redirects; track visited URLs in fetch context |
| **Slowloris / Header Bomb** | HTTP/2; request body limit 1MB; header count/size limits |
| **Cache Poisoning** | Normalize cache key (lowercase host, sort query params, remove fragment, strip tracking params); validate `Content-Type: text/html` |
| **Malicious HTML** | Parser sandboxed (no network, no file I/O); memory limit 100MB; parse timeout 5s |
| **Bot/Impersonation** | Fixed `User-Agent: PreviewBot/1.0 (+https://example.com/bot)`; `Accept: text/html,application/xhtml+xml` |

### Audit Logging
| Event | Logged Fields |
|-------|---------------|
| Preview Request | `request_id`, `api_key_hash`, `cache_key`, `cache_status`, `latency_ms`, `status_code` |
| Fetch Attempt | `request_id`, `domain`, `final_url`, `ip`, `status`, `bytes`, `latency_ms`, `robots_decision` |
| Cache Purge | `admin_key_hash`, `pattern`, `keys_affected`, `timestamp` |
| Rate Limit Exceeded | `api_key_hash`, `domain`, `limit_type`, `retry_after` |
| SSRF Block | `request_id`, `url`, `resolved_ip`, `block_reason` |

**Log Format**: Structured JSON; shipped to CloudWatch Logs → S3 (Firehose) → Athena; retention 90 days hot, 1 year cold.

---

## 10. Observability & Operations

### Metrics (Prometheus / CloudWatch)

| Metric | Type | Labels | Alert Threshold |
|--------|------|--------|-----------------|
| `preview_requests_total` | Counter | `status` (hit, miss, error), `source` (api, batch) | — |
| `preview_latency_seconds` | Histogram | `path` (cache_hit, cache_miss, fetch, parse) | P99 > 2s |
| `preview_fetch_duration_seconds` | Histogram | `domain`, `status` (success, timeout, error, robots_denied, ssrf_blocked) | P99 > 10s |
| `preview_cache_hit_ratio` | Gauge | — | < 0.80 for 5m |
| `preview_queue_depth` | Gauge | `queue` (fetch, parse, batch) | > 1000 for 5m |
| `preview_fetcher_pool_size` | Gauge | — | < min_capacity |
| `preview_parser_errors_total` | Counter | `error_type` (timeout, oom, parse_failed) | > 10/min |
| `preview_domain_error_rate` | Gauge | `domain` | > 0.5 for 5m |
| `preview_ssrf_blocks_total` | Counter | `block_reason` (private_ip, metadata, loopback) | > 100/min |
| `preview_rate_limit_rejections_total` | Counter | `type` (api_key, domain) | — |
| `preview_batch_job_duration_seconds` | Histogram | `status` | P99 > 300s |

### Structured Logging
```json
{
  "timestamp": "2024-01-15T12:05:00.123Z",
  "level": "INFO",
  "service": "preview-fetcher",
  "trace_id": "abc123",
  "span_id": "def456",
  "request_id": "req_789",
  "cache_key": "https://example.com/article",
  "domain": "example.com",
  "event": "fetch_complete",
  "status": "success",
  "final_url": "https://example.com/article",
  "content_length": 45000,
  "content_hash": "sha256:...",
  "redirect_count": 2,
  "robots_decision": "allow",
  "rate_limit_wait_ms": 0,
  "fetch_latency_ms": 850,
  "parse_latency_ms": 45
}
```

**Correlation**: `trace_id` propagated via `X-B3-TraceId` / `traceparent` header through all services.

### Distributed Tracing (X-Ray / OpenTelemetry)
- **Sampling**: 100% errors, 10% success, 100% batch jobs
- **Spans**: API Gateway → Redis → SQS → Fetcher (DNS, Robots, RateLimit, HTTP Fetch) → Parser → DynamoDB/Redis
- **Annotations**: `cache_status`, `domain`, `robots_decision`, `ssrf_check`, `content_hash`
- **Latency Analysis**: Identify slow domains, parser bottlenecks, queue wait times

### Alerting Rules

| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `PreviewHighLatency` | P99 latency > 2s for 5m | P1 | Check fetcher pool, origin health, queue depth |
| `PreviewLowCacheHitRatio` | Hit ratio < 80% for 10m | P2 | Check cache eviction, TTL config, viral link |
| `PreviewQueueBacklog` | Queue depth > 1000 for 5m | P1 | Scale fetchers/parsers; check origin errors |
| `PreviewHighErrorRate` | Error rate > 5% for 5m | P1 | Check origin, SSRF blocks, parser crashes |
| `PreviewSSRFBlockSpike` | SSRF blocks > 100/min for 5m | P2 | Review blocklist; possible attack |
| `PreviewFetcherPoolExhausted` | Active tasks = max capacity for 5m | P1 | Increase max capacity; check for stuck fetches |
| `PreviewDynamoDBThrottle` | Throttled requests > 10/min | P2 | Switch to on-demand; check hot keys |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Cache stampede (viral link)** | Sudden Redis CPU spike, queue depth spike | 1. CloudFront absorbs; 2. Enable local in-process cache (10s); 3. Pre-warm cache via batch job |
| **Parser OOM on malicious HTML** | Parser task restarts, DLQ grows | 1. Reduce HTML size limit; 2. Add parse timeout; 3. Deploy parser fix; 4. Replay DLQ |
| **Domain blocks all fetches** | `domain_error_rate` = 1.0, circuit breaker open | 1. Check origin health; 2. If false positive, reset circuit breaker; 3. Adjust error threshold |
| **Redis failover** | Brief cache miss spike, client errors | 1. Client retries with exponential backoff; 2. Fail open to DynamoDB; 3. Monitor recovery |
| **DynamoDB hot partition** | Throttles on specific `cache_key` | 1. On-demand mode absorbs; 2. Add random suffix to key for viral URL; 3. Pre-split not possible (on-demand) |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **Async fetch on cache miss (202 Accepted)** | Meets P99 < 2s for API; decouples slow fetch from client; enables batching | Synchronous fetch with longer timeout (violates latency SLO); WebSocket push (complexity) |
| **Dual-write: Redis + DynamoDB** | Redis for sub-ms reads; DynamoDB for durability + TTL + multi-region | Redis only (data loss on restart); DynamoDB only (higher latency, cost) |
| **Priority: JSON-LD > OG > Twitter > HTML** | JSON-LD most structured/rich; OG de facto social standard; Twitter fallback | OG only (misses schema.org); merge all (complexity, conflicts) |
| **Per-domain rate limiting (token bucket)** | Politeness prevents IP bans; respects `crawl-delay`; fair sharing | Global rate limit (unfair to popular domains); no limit (abusive) |
| **SSRF Guard with DNS pinning** | Blocks private/metadata IPs; prevents DNS rebinding | Allowlist only (breaks legitimate sites); no guard (critical vulnerability) |
| **CloudFront edge cache (60s)** | Absorbs 90%+ viral traffic; reduces origin load | No edge cache (origin overwhelmed); longer TTL (stale previews) |
| **SQS FIFO for fetch queue** | Per-URL ordering prevents duplicate fetches; exactly-once semantics | Standard SQS (duplicates possible); Kafka (ops overhead) |
| **Streaming HTML parse (head-first)** | Early exit when metadata found in `<head>`; saves bandwidth/CPU | Full download then parse (wasted work for large pages) |
| **Content hash for change detection** | Avoids re-caching identical content; enables conditional revalidation | TTL-only (writes unchanged data); ETag only (not all origins support) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Headless Browser (Puppeteer/Playwright)** | High resource cost (100× CPU/memory); slow (2-5s); only needed for SPA — out of scope |
| **Kafka for Queues** | Operational complexity; SQS FIFO sufficient for ordering; no replay needed |
| **Cassandra for Preview Cache** | Overkill for key-value; DynamoDB simpler, cheaper, managed TTL |
| **GraphQL API** | Overhead for simple key-value fetch; REST + field mask sufficient |
| **Write-Through Cache (Redis → DynamoDB sync)** | Dual-write simpler; write-through adds latency to fetch path |
| **Bloom Filter for URL Seen** | Not needed — cache key normalization + Redis SETNX coalescing handles dedup |
| **Separate Image Fetch Service** | HEAD requests lightweight; inline in parser avoids extra hop |
| **gRPC for Internal APIs** | HTTP/JSON sufficient; gRPC adds complexity for marginal gain |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **No JavaScript Rendering** | Misses SPA content (React/Vue apps) | Document limitation; future: optional headless browser tier |
| **10MB HTML Limit** | Truncates very large pages | Configurable; most metadata in `<head>` (first 100KB) |
| **Single-Region Redis (per deployment)** | Cross-region latency for cache | Global Datastore; accept eventual consistency |
| **Robots.txt Cache 24h TTL** | May miss robots.txt changes | Acceptable risk; `Crawl-delay` changes rare |
| **No Content Safety** | Malicious/illegal content in previews | Separate moderation pipeline; out of scope |
| **Batch Webhook Reliability** | Client endpoint may be down | Retry with backoff; polling fallback; DLQ for failed deliveries |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **Optional Headless Browser Tier** | High | Support SPA previews (React, Vue, Next.js) |
| **ML-Based Metadata Extraction** | Medium | Improve extraction from non-standard markup |
| **Real-Time Preview Updates (WebSocket)** | Medium | Push updates to clients when cache refreshes |
| **Per-User Preview Personalization** | High | Show different previews based on locale, auth state |
| **Preview Analytics Dashboard** | Low | Track popular domains, error rates, cache efficiency |
| **Cost Attribution per Domain** | Low | Chargeback for bandwidth-heavy domains |
| **IPv6-Only Fetch Support** | Medium | Future-proofing; dual-stack fetcher |
| **WARC Archive Integration** | High | Long-term web archive compliance |

---

## Interview Summary

### Core Architectural Decisions (Top 5)

1. **Async Cache-Miss Architecture**: Return `202 Accepted` immediately on cache miss; fetch/parse async via SQS. Meets strict P99 < 2s SLO while handling variable origin latency.

2. **Dual-Layer Cache (CloudFront + Redis + DynamoDB)**: CloudFront absorbs viral bursts at edge (60s TTL); Redis serves warm cache (sub-ms); DynamoDB provides durability, TTL, multi-region replication. 85%+ hit rate target.

3. **Metadata Extraction Priority (JSON-LD → OG → Twitter → HTML)**: Maximizes richness; JSON-LD provides structured schema.org data; OG/Twitter are social standards; HTML meta is fallback. Merge strategy: higher priority wins, collect all images.

4. **Politeness + SSRF Guard as First-Class Citizens**: Per-domain token bucket (Redis Lua) enforces `crawl-delay` and prevents overload. SSRF guard validates every resolved IP against blocklists (RFC1918, metadata, loopback) with DNS pinning to prevent rebinding.

5. **Streaming Head-First Parse + Content Hash**: Parse `<head>` incrementally; early exit when metadata found. SHA-256 content hash enables change detection and conditional revalidation (If-None-Match).

### Biggest Technical Challenges

1. **Viral Link Burst Handling**: Single URL shared by millions → cache stampede, origin overload, queue backlog. **Solution**: CloudFront edge cache (absorbs 90%+), request coalescing (distributed lock), local in-process cache (10s), priority queue for fresh requests, auto-scale fetchers.

2. **SSRF Protection Without Breaking Legitimate Sites**: Must block private IPs, metadata endpoints, but allow legitimate internal-like domains (e.g., `localhost.example.com` resolving to public IP). **Solution**: DNS resolution → IP validation (not hostname); DNS pinning (cache first resolved IP for TTL); allowlist for known-safe private domains.

3. **Metadata Extraction from Wild HTML**: Malformed, nested, conflicting tags (OG + Twitter + JSON-LD + microdata). **Solution**: Priority-based merge; streaming parse for early exit; schema validation; size/time limits; sandboxed parser.

4. **Politeness vs. Freshness Trade-off**: Per-domain rate limit (1 req/s) conflicts with freshness needs for news/social. **Solution**: Configurable `crawl-delay` from robots.txt; priority queue for high-value domains; batch revalidation during low-traffic windows.

5. **Multi-Region Cache Consistency**: Active-active DynamoDB Global Tables + Redis Global Datastore → last-write-wins by timestamp. **Solution**: `fetched_at` as conflict resolver; accept brief inconsistency (preview staleness < TTL).

### Key Trade-offs

| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Latency vs. Freshness** | Async 202 + stale-while-revalidate | Immediate fresh data on cache miss |
| **Simplicity vs. Richness** | Priority merge (not full unification) | Some fields may come from different sources |
| **Cost vs. Durability** | Dual-write (Redis + DynamoDB) | 2× write cost; Redis not durable |
| **Security vs. Compatibility** | Strict SSRF block (IP-based) | Blocks legitimate sites on private IPs (rare) |
| **Scale vs. Ordering** | SQS FIFO per URL | Throughput limit (3K msg/s per queue); shard by domain hash |

### Potential Follow-up Questions

1. **How would you add JavaScript rendering support?**
   - Add optional headless browser tier (Puppeteer/Playwright) behind feature flag; route only domains that need it (detected via `<noscript>` or config); separate queue with higher timeout (30s) and resource limits.

2. **How to handle preview for authenticated/private URLs?**
   - Signed URL exchange: client provides auth token; fetcher uses it for single fetch; never cached; separate API endpoint with stricter auth; audit log.

3. **How to reduce bandwidth costs for image-heavy previews?**
   - HEAD-only for image metadata (no body download); WebP/AVIF preference via `Accept` header; resize proxy for thumbnails; cache images in S3 + CloudFront.

4. **How would you implement per-domain custom extraction rules?**
   - Rule engine (CEL/Starlark) stored in DynamoDB; parser loads rules for domain; applies after standard extraction; versioned, testable, auditable.

5. **How to detect and handle cloaking (different content for bot vs. user)?**
   - Compare fetcher `User-Agent` vs. browser `User-Agent` via separate fetch; hash comparison; flag discrepancies; maintain cloaking domain list.

6. **What if the origin requires cookies/auth for preview?**
   - Out of scope for public preview; document limitation; enterprise feature: customer provides signed cookies via secure API; fetcher uses them for single fetch; never stored.

7. **How to handle internationalized domains (IDN) and Unicode URLs?**
   - Normalize to ASCII via Punycode (RFC 3492) for cache key; store original Unicode URL in metadata; SSRF guard validates resolved IPs (unchanged).

8. **How would you design the cache invalidation for "breaking news" scenarios?**
   - Webhook from CMS/publisher → purge API; or pub/sub (EventBridge) → Lambda purges cache_key; TTL reduced to 15m for news domains via config.

---

*End of System Design Document*