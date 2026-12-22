# System Design: Global Rate Limiting at Massive Scale

## 1. Problem Understanding

### Problem Statement
Design a globally distributed rate limiting system that can enforce request limits across millions of clients and thousands of edge locations, with sub-10ms latency, per-client and per-endpoint granularity, dynamic rule updates without service restart, and fail-open/fail-closed behavior per endpoint sensitivity. Must support 100M+ DAU, 1M+ RPS peak, and be deployable across multiple regions.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Client identification** | Support user ID (authenticated), API key (programmatic), IP address (anonymous). Hybrid: prefer user ID > API key > IP. |
| **Rate limit granularity** | Per-client, per-endpoint, per-time-window. Rules configurable at runtime. |
| **Algorithm choice** | Token bucket (allows controlled bursts, memory-efficient: 2 numbers per client). Sliding window counter as alternative for stricter limits. |
| **Deployment model** | Embedded in API Gateway (sidecar or middleware) — not a separate service, to avoid extra network hop. |
| **Consistency vs availability** | Availability > consistency. Fail-open for most endpoints (allow traffic if backend down), fail-closed for auth-sensitive endpoints (login, password reset). |
| **Rule propagation** | Rules stored in etcd/Consul, pushed to gateways via watch mechanism. |
| **Scale targets** | 100M DAU, 1M RPS peak, 50K RPS per Redis instance → 20 Redis shards. |

### Scope & Assumptions
- **In scope**: Distributed token bucket rate limiting, rule management, metrics, admin API, multi-region deployment
- **Out of scope**: Client-side rate limiting, DDoS protection at network layer (WAF), billing/quota enforcement (separate system), WebSocket rate limiting (different protocol)

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **API Client** | Mobile app, web frontend, third-party integrations — sends requests, receives 429 when limited |
| **API Gateway** | Entry point; hosts rate limiter middleware; enforces limits before forwarding to backend |
| **Platform Admin** | Configures rate limit rules, views dashboards, manages tiered quotas |
| **Backend Services** | Receive only allowed requests; unaware of rate limiting logic |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Identify client by user ID, API key, or IP address (with precedence) | P0 |
| FR2 | Enforce configurable limits: requests per time window (e.g., 1000 req/min) | P0 |
| FR3 | Support burst allowance via token bucket (bucket size + refill rate) | P0 |
| FR4 | Return HTTP 429 with standard headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, `Retry-After` | P0 |
| FR5 | Dynamic rule updates without gateway restart (push from config store) | P1 |
| FR6 | Per-endpoint and per-client-tier rule differentiation | P1 |
| FR7 | Admin API for rule CRUD, metrics query, manual reset | P1 |
| FR8 | Distributed enforcement across multiple gateway instances | P0 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Latency**: Rate limit check adds ≤ 10ms p99 to request path | ≤ 10ms p99 |
| NFR2 | **Throughput**: Support 1M RPS globally | 1M RPS |
| NFR3 | **Availability**: 99.99% (fail-open for non-auth endpoints) | 99.99% |
| NFR4 | **Scalability**: Horizontal scaling of gateway + Redis shards | Linear |
| NFR5 | **Consistency**: Eventual consistency for rule propagation (< 1s); strong consistency for counter updates (atomic Lua) | Eventual/Strong |
| NFR6 | **Fault tolerance**: Redis node failure → rebalance via consistent hashing; gateway failure → LB removes from pool | Auto-recover |
| NFR7 | **Memory efficiency**: ≤ 200 bytes per active client in Redis | ~200 bytes |

### Out of Scope
- Client-side rate limiting libraries
- Network-layer DDoS mitigation (AWS Shield, Cloudflare)
- Billing/quota management for paid tiers (separate entitlement service)
- WebSocket/gRPC streaming rate limiting (different semantics)
- Machine learning-based anomaly detection

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **DAU** | 100M | Given |
| **MAU** | 300M | ~3x DAU typical |
| **Peak RPS** | 1,000,000 | Given |
| **Average RPS** | 100,000 | 10:1 peak:avg ratio |
| **Concurrent clients** | 10M | 10% of DAU active at peak |
| **Rules in system** | 10,000 | Per-tier + per-endpoint + custom |

### Read / Write Ratio
- **Read (check)**: 1M RPS — every request checks rate limit
- **Write (counter update)**: ~1M RPS — every allowed request updates bucket
- **Rule reads**: 10K RPS — gateways poll/watch config (cached locally)
- **Admin writes**: < 100/day — rule changes are rare
- **Ratio**: ~10,000:1 read-heavy for counters; rule config is read-mostly

### Storage Estimation
| Entity | Count | Size/Entry | Total |
|--------|-------|------------|-------|
| **Active token buckets** | 10M (concurrent clients) | 200 bytes (key + tokens + last_refill + TTL) | ~2 GB |
| **Rate limit rules** | 10K | 1 KB (JSON config) | ~10 MB |
| **Metrics (1hr granularity)** | 1M clients × 24 × 30 | 100 bytes | ~72 GB/month |
| **Audit logs** | 1M events/day | 500 bytes | ~15 GB/month |
| **Total (hot)** | | | **~2.5 GB** (Redis) |
| **Total (cold)** | | | **~100 GB/month** (S3/ClickHouse) |

**Key observation**: Hot working set fits in Redis memory (2.5 GB << typical 64-128 GB instance). Use Redis Cluster with 20 shards.

### Bandwidth Estimation
- **Inbound (client → gateway)**: 1M RPS × 1 KB avg request = **1 GB/s** (8 Gbps)
- **Outbound (gateway → Redis)**: 1M RPS × 200 bytes (Lua script + response) = **200 MB/s** (1.6 Gbps)
- **Rule propagation**: 10K rules × 1 KB × 20 gateways = **200 MB** per config change (negligible)
- **Metrics egress**: 1M RPS × 100 bytes = **100 MB/s** to monitoring pipeline

### Key Observations Influencing Architecture
1. **Latency budget is tight (10ms)** → Rate limiter must run in API Gateway (same process or sidecar), not as separate service. Redis round-trip must be < 2ms (local AZ).
2. **1M RPS / 50K per Redis** → 20 shards minimum; use consistent hashing for client affinity.
3. **Race conditions at scale** → Atomic Lua scripts in Redis for check-and-update.
4. **Fail-open default** → If Redis unavailable, allow request (except auth endpoints) to avoid cascading failure.
5. **Rule changes are rare** → Push-based config (etcd watch) with local cache in gateway.

---

## 4. API Design

### API Endpoints

#### Internal (Gateway-internal) Interface
```
POST /_internal/rate-limit/check
```
```
POST /_internal/rate-limit/check
Content-Type: application/json

{
  "client_id": "user:12345",
  "endpoint": "/api/v1/order",
  "request_id": "req-abc123"
}
```

Response:
```json
{
  "allowed": true,
  "remaining": 999,
  "reset": 1704067200,
  "limit": 1000
}
```

#### Admin Interface
```
POST /_admin/rate-limit/rules
```
```
POST /_admin/rate-limit/rules
Content-Type: application/json

{
  "name": "tier1-endpointA",
  "limit": 1000,
  "duration": "min",
  "burst": 100,
  "target": "auth",
  "description": "Tier 1 users, endpoint A, 1000 req/min with 100 req burst"
}
```

Response:
```json
{ "rule_id": "rule-t1-e1", "status": "active", "propagation_ttl_ms": 500 }
```

```
GET /_admin/rate-limit/rules/{rule_id}
```
Response: full rule config with last_propagation, version, etc.

```
DELETE /_admin/rate-limit/rules/{rule_id}
```
Response: `{ "status": "deleted", "rule_id": "rule-t1-e1" }`

### Request / Response (Check)
```
Request body fields:
- client_id: STRING (user ID, API key, or IP prefix)
- endpoint: STRING (path + method, e.g. "/api/v1/order")
- request_id: STRING (correlation ID for tracing)

Response body fields:
- allowed: BOOLEAN (true if within limit)
- remaining: INTEGER (requests left in current window)
- reset: INTEGER (unix timestamp when window resets)
- limit: INTEGER (configured limit for this client/endpoint/tier)
- retry_after: INTEGER (seconds to wait before retry, 0 if allowed)
- bucket_state: STRING ("full", "partial", "empty")
```

### Authentication / Authorization
- mTLS for gateway-internal communication
- JWT or API key for client authentication (optional; rate limiter works with or without)
- Rule-level targeting: `target: "auth"` / `"public"` / `"internal"`

### Pagination / Filtering
- Not applicable for single-check endpoint

### Idempotency
- Rate limit check is idempotent for same (client_id, endpoint) pair — repeated calls return same result within same window

### Error Handling
| Error Code | Meaning | Retryable |
|------------|---------|-----------|
| 200 | Allowed within limit | N/A |
| 400 | Invalid request format | No |
| 429 | Rate limit exceeded | Yes (after Retry-After seconds) |
| 500 | Internal rate limiter error | Yes (with exponential backoff) |
| 503 | Rate limiter backend unavailable | Yes — fail-open (allow request) for non-auth endpoints |

---

## 5. Data Model & Database Design

### Core Entities
| Entity | Fields | Type | Store |
|--------|--------|------|-------|
| **Token Bucket** | key, tokens, refill_rate, last_refill, ttl, bucket_size | Hash | Redis |
| **Rate Limit Rule** | rule_id, limit, duration, burst, target, is_active, last_propagated, version | JSON Document | etcd / Consul |
| **Client Tier** | tier_id, name, default_limit, default_duration, burst_factor | JSON Document | DynamoDB |
| **Metrics Counter** | client_id, endpoint, window_start, request_count | Counter | Redis + S3 |
| **Audit Log** | client_id, endpoint, timestamp, action, outcome | Log Entry | Kafka → S3 |

### Database Selection
- **Primary store**: Redis (token buckets — O(1) check/update, 200 bytes/entry, native TTL)
- **Rule config**: etcd/Consul (strong consistency for config, watch mechanism for propagation)
- **Long-term metrics**: DynamoDB or S3/ClickHouse (aggregated analytics, not hot path)
- **Why Redis over alternatives**: Sub-millisecond operations, native TTL, cluster mode, Lua scripting for atomicity, eviction-friendly memory footprint

### Schema Design (Redis Hash, key=rateLimiter:{client_id}:{endpoint})
```
Rate Limit Bucket (Redis Hash):
  - tokens: FLOAT (current tokens, refilled since last_refill)
  - refill_rate: FLOAT (tokens per second)
  - last_refill: INTEGER (unix epoch, last refill time)
  - bucket_size: FLOAT (max tokens, e.g., 1000 for 1000 req/min)
  - ttl: INTEGER (seconds until bucket resets fully)
  - version: INTEGER (optimistic concurrency version)
```

### Indexing Strategy
- **Primary key**: Redis key `rateLimiter:{client_id}:{endpoint}` — native O(1) access
- **Secondary**: Sorted set `rateLimiter:global_rank` for global top-K limited clients (ZCOUNT with score = tokens_used)
- **Partitioning**: Consistent hashing on `CRC32(client_id + endpoint)` → maps to Redis shard

### Partitioning / Sharding
- **Consistent hashing** on `CRC32(client_id + endpoint)` → maps to one of N Redis shards
- **Virtual nodes** (100-200 per physical node) for even distribution
- **Rule distribution**: Global rules stored etcd/Consul (single consensus group, < 100 rules)
- **Client-to-shard mapping**: Sticky — client stays on same shard as long as shard count unchanged

### Data Lifecycle
- **Token refill**: `tokens = min(bucket_size, tokens + (now - last_refill) * refill_rate)` — atomic via Lua script
- **TTL**: Automatic expiry via Redis TTL on bucket key; bucket resets when TTL expires
- **Rule TTL**: Config changes pushed via etcd watch; local cache in gateway expires after TTL (default 1s)
- **Audit retention**: 30 days hot (Redis), 90 days warm (Kafka), 7 years cold (S3/Glacier)

---

## 6. High-Level Architecture

```mermaid
graph TB
    Client[API Client] -->|HTTPS| LB[Load Balancer]
    LB -->|gRPC/HTTP| GW[API Gateway Instances]
    GW -->|Token Check| Redis[Redis Cluster]
    Redis -->|Config| Etcd[etcd/Consul]
    GW -->|Metrics| Prom[Prometheus]
    Prom -->|Alerts| Alert[Alertmanager]
    
    style GW fill:#ff69b4,stroke:#333,stroke-width:2px
    style Redis fill:#90ee90,stroke:#333,stroke-width:2px
```

### Architecture Diagram (AWS-Specific)

```mermaid
graph TB
    subgraph Client["Clients"]
        Mobile[Mobile App]
        Web[Web Application]
        Desktop[Desktop Application]
    end

    subgraph Edge["AWS Edge"]
        Route53[Route 53
Latency-based Routing]
        CloudFront[CloudFront CDN
Edge Caching]
        WAF[WAF
DDoS Protection]
    end

    subgraph Gateway["API Gateway Layer (EKS)"]
        ALB[Application Load Balancer
Cross-zone LB]
        GW1[Gateway Node 1
Rate Limiter Middleware]
        GW2[Gateway Node 2
Rate Limiter Middleware]
        GWN[Gateway Node N
Rate Limiter Middleware]
        HPA[Horizontal Pod Autoscaler
CPU + RPS Metric]
    end

    subgraph RateLimit["Rate Storage (Redis Cluster)"]
        Redis[Redis Cluster
Token Buckets]
    end

    subgraph Config["Rule Management (etcd)"]
        Etcd[etcd/Consul
Rate Limit Rules]
    end

    subgraph Monitoring["Monitoring (AWS)"]
        CW[CloudWatch
Metrics]
        XRay[X-Ray
Tracing]
        Alert[PagerDuty
Alerting]
    end

    Mobile --> Route53
    Web --> Route53
    Desktop --> Route53
    Route53 --> CloudFront
    CloudFront --> WAF
    CloudFront --> ALB
    ALB --> GW1
    ALB --> GW2
    ALB --> GWN
    GW1 --> HPA
    GW2 --> HPA
    GWN --> HPA

    GW1 --> Redis
    GW2 --> Redis
    GWN --> Redis

    Redis -->|Config| Etcd

    GW1 -->|Metrics| CW
    GW2 -->|Metrics| CW
    GWN -->|Metrics| CW

    CW -->|Alarms| Alert

### Component Responsibilities
- **API Gateway**: Embedded rate limiter middleware; checks token bucket on every request; returns 429 if limited
- **Redis Cluster**: Stores token buckets; handles check-and-update atomically via Lua scripts
- **etcd/Consul**: Stores rate limit rules; watches for changes; pushes updates to gateways
- **Load Balancer**: Routes requests across gateway instances; health checks

### Communication Patterns
- **Synchronous**: Client → LB → Gateway → Redis → Response (all within 10ms)
- **Asynchronous**: etcd watch → gateway cache update; metrics exporter → monitoring pipeline; gateway logs → Kafka

### Technology Choices
- **Lua scripting**: Atomic check-and-update in single Redis round-trip
- **Consistent hashing**: `CRC32` modulo shard count + virtual nodes for even distribution
- **Config store**: etcd (Kubernetes) or Consul (VMware/on-prem); 3-member Raft cluster for strong consistency
- **Gateway**: Envoy, NGINX, or custom Go middleware; embed Lua for atomic operations

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Rate Limit Check (Lua Script)
1. Gateway receives request → extracts `client_id` and `endpoint`
2. Gateway looks up rule config from local cache (etcd watch, TTL ~1s)
3. Gateway sends SHA of Lua script to Redis + key arguments:
   - `tokens` (current), `refill_rate`, `last_refill`, `bucket_size`, `refill_time`
4. Redis Lua script executes atomically:
   ```
   -- Calculate elapsed time since last refill
   elapsed = tonumber(args[5]) - tonumber(args[4])
   -- Refill tokens
   new_tokens = math.min(bucket_size, tokens + elapsed * refill_rate)
   -- Check if request allowed
   if new_tokens >= 1 then
     new_tokens = new_tokens - 1
     redis.call('HSET', key, 'tokens', new_tokens)
     return {1, new_tokens, reset_time}  -- allowed
   else
     reset_time = last_refill + bucket_size / refill_rate
     return {0, 0, reset_time}  -- denied, with reset time
   end
   ```
5. Gateway receives result → returns 200 (allowed) or 429 (denied) with `Retry-After: reset_time - now`
6. If Redis down → fail-open (allow request) for non-auth endpoints; fail-closed for auth endpoints

### Concurrency Handling
- **Atomic Lua script**: Single Redis operation → no race conditions between check and update
- **Gateway local cache**: Rule config cached locally with TTL; stale for ≤ 1s but acceptable for rate limits
- **Distributed counter**: Redis handles atomic increment — no separate distributed counter needed
- **Hot key mitigation**: Per-client bucket; popular clients have separate buckets; no single-point contention beyond normal Redis limits

### Consistency Model
- **Rule propagation**: Eventual — etcd watch pushes to gateways within < 1s (config changes rarely)
- **Counter updates**: Strong — atomic Lua script in Redis guarantees linearizability per key
- **Read-your-writes**: Within same gateway+Redis pair; across gateways → eventual (cache miss rate increases briefly after rule change)

### Caching Strategy
- **Rule cache**: Each gateway caches current rules locally; TTL-based refresh from etcd
- **Bucket cache**: Token buckets reside in Redis; gateways read-write through Redis only
- **Metrics cache**: Aggregated counters in Redis with 1-minute TTL; detailed logs in Kafka

### Asynchronous Processing
- **Rule propagation**: etcd → gateway cache update (async; gateway uses stale config until TTL expiry)
- **Metrics pipeline**: Redis → custom exporter → Pushgateway → Prometheus → Grafana (buffered, not on critical path)
- **Audit logs**: Kafka topic `rate-limiter-logs` → consumer → S3 (at-least-once delivery)

### Failure Scenarios
| Failure | Detection | Recovery |
|---------|-----------|----------|
| **Redis node crash** | Missing response within 5ms (timeout) | Fail-open (allow request) or fail-closed per endpoint config; LB rebalances |
| **Lua script error** | Redis returns `SCRIPT_ERR` | Fallback to pre-computed rate limit (last known good config); alert admin |
| **Rule config stale** | Gateway cache TTL exceeded (1s) | Reload from etcd; temporary rule default (global default limit) |
| **Gateway crash** | LB health check failure | LB removes gateway from pool; remaining gateways handle load (increased latency) |
| **Network partition** | Heartbeat timeout (3× gateway interval) | Split-brain: each partition operates independently; eventual merge via etcd |

### Bottleneck Analysis
1. **Redis single-threaded**: Throughput limited per node → cluster with 20 shards for 1M RPS
2. **Lua script overhead**: ~0.5ms per execution → acceptable within 10ms budget; optimize with lightweight logic
3. **Gateway CPU**: Rate check per request → use Go/ Rust for low overhead; consider FPGA for ultra-low latency
4. **Rule config propagation**: etcd watch scales to ~10K rules, 1s TTL → sufficient for rare config changes

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
| Metric | Single Node | 20-Node Cluster | Scaling Factor |
|--------|-------------|-----------------|----------------|
| **QPS** | 50K | 1M | 20× |
| **Clients** | 1M | 20M | 20× |
| **Memory** | 200 MB | 4 GB | 20× |
| **Cost** | $0.50/hr | $5.00/hr | 10× (includes etcd) |

**Scaling procedure**: Add Redis shard → update consistent hashing → ~1/20 of buckets migrate incrementally; add gateway instance → LB redistributes load

### Load Balancing
- **Client-side**: Consistent hashing library in SDK; CRC32(client_id) → shard selection
- **Server-side**: Envoy RBAC + rate limiting filter; per-destination load metric
- **Request redistribution**: Re-hash on cluster resize; incremental migration (no full rebalance)

### Fault Tolerance
- **Redis Cluster replication**: Each shard has 1 replica (replication factor 2); failover via Redis Sentinel or Cluster meet
- **Gateway failure**: LB health check → remove failed gateway → remaining handle load (increased latency within budget)
- **etcd failure**: Gateway uses local cache (stale for ≤ 1s); config changes lost temporarily; no data plane impact

### Availability & DR
- **RTO (Recovery Time Objective)**: < 60s (heartbeat + rebalance + gateway pool update)
- **RPO (Recovery Point Objective)**: 0 for counters (Redis persistence + replica); ~1s for rule config (cache TTL)
- **Multi-region**: Global rate limit rules in multi-master etcd; per-region Redis clusters; cross-region failover with adjusted limits

### Performance Optimization
- **Lua script pipelining**: Pre-compute SHA once per rule change, reuse for all requests
- **Gateway local cache**: Rule config in memory (etcd watch callbacks); ~0ms lookup after initial load
- **Connection pooling**: HTTP keep-alive to Redis; reduce TCP handshake overhead
- **Key normalization**: Map synonymous endpoints to canonical form before hashing (e.g., `/order` and `/order/` → `/order`)

---

## 9. Security & Data Protection

### Authentication (Optional)
- **Inter-cluster**: mTLS between gateway and Redis; certificates via cert-manager (Kubernetes)
- **Client-facing**: API key or JWT; rate limiter runs orthogonal to auth (can be bypassed for public endpoints)

### Authorization (Optional)
- **Rule-level targeting**: `target: "auth"` → check auth status before rate limit; `target: "public"` → skip auth check
- **Tenant isolation**: Per-tenant rate limits via client_id prefix (e.g., `tier1:`, `tier2:`)

### Data Encryption (Optional)
- **In-transit**: TLS 1.3 between all parties
- **At-rest**: Redis `INACTIVE-TTL` + OS-level dm-crypt on EC2/AKS nodes
- **Sensitive data**: Rate limit data is non-PII (counters, timestamps); no PII stored

### PII / Sensitive Data
- **Data minimization**: Store only `client_id` hash, not raw IP or user ID in rate limit buckets
- **Hashing**: `SHA256(client_id)` as bucket key; irreversible, preserves privacy
- **Retention**: TTL-based auto-expiry; no manual purge needed

### Abuse Prevention
- **Rate limiting on rate limiter**: Throttle admin API calls (10 req/s per admin user)
- **Key space limits**: Max 1M unique (client_id, endpoint) pairs per gateway
- **Dos protection**: WAF in front of LB; limit burst size; CAPTCHA for suspicious API key patterns

### Audit Logging
- **Logged events**: Check result (allowed/denied), client_id hash, endpoint, timestamp, outcome, rule_id
- **Storage**: Gateway → Kafka → S3 (immutable, 7-year retention)
- **Access**: Read-only via Athena; alerts on unusual patterns (e.g., sudden spike in denials for previously-allowed client)

---

## 10. Observability & Operations

### Metrics (Prometheus)
| Metric | Type | Description |
|--------|------|-------------|
| `rate_limit_checks_total` | Counter | Total rate limit checks performed |
| `rate_limit_allowed_total` | Counter | Successful checks (allowed) |
| `rate_limit_denied_total` | Counter | Denied checks (429 returned) |
| `rate_limit_denied_ratio` | Gauge | Denied / total ratio (alert on spike) |
| `rate_limit_lua_latency_ms` | Histogram | Lua script execution latency p99 |
| `rate_limit_bucket_tokens` | Gauge | Current tokens per bucket (sampled) |
| `gateway_cpu_percent` | Gauge | Per-gateway CPU usage |
| `etcd_sync_latency_ms` | Histogram | Config propagation latency |

### Logging (Structured JSON)
```json
{"time":"2024-01-15T10:00:00Z","level":"INFO","event":"rate_limit_check","client_hash":"a5f2c3...","endpoint":"/api/v1/order","allowed":true,"reason":"within_limit","remaining":999,"reset":1704067200}
```

### Distributed Tracing (OpenTelemetry)
- **Trace context**: W3C TraceContext propagates from client HTTP → gateway → Redis → response
- **Spans**: Rate limit check span (0.5-2ms), Lua script span (0.2-1ms), Config reload span (5-50ms)
- **Sampling**: 20% for high-throughput paths; 100% for denied requests (investigation)

### Alerting
| Alert | Condition | Severity |
|-------|-----------|----------|
| `rate_limit_deny_spike` | deny_ratio > 5% for 5 min (sudden change) | warning |
| `rate_limit_lua_high_latency` | p99 > 3ms for 10 min | warning |
| `rate_limit_redis_down` | no response from Redis within 5ms | critical |
| `rate_limit_etcd_lag` | config propagation > 3s | warning |
| `gateway_cpu_high` | cpu > 80% for 5 min | warning |

### Operational Recovery
1. **Redis down**: Gateway fails open (allow) or fail closed (deny) per endpoint config; manual Redis restart → rebalance
2. **Lua script failure**: Fallback to last-known-good rate limit config (from gateway cache); alert and investigate
3. **Rule config out of sync**: Gateway reloads from etcd (TTL-based); temporary use of global default limits
4. **Gateway crash**: LB redistributes to remaining gateways; increased latency but no request loss (fail-open)

---

## 11. Trade-offs & Design Decisions

| Decision | Chosen | Rejected | Rationale |
|----------|--------|----------|-----------|
| **Algorithm** | Token bucket (Lua) | Sliding window counter, Leaky bucket | Token bucket allows controlled bursts; sliding window has 2 windows to track; leaky bucket too strict (forces constant rate). |
| **Consistency** | Eventual rules + strong counters | Strong consistency everywhere | Strong for rules adds 2-phase commit latency; eventual for rules is fine (changes rare). Counters need strong (atomic Lua). |
| **Deployment** | Embedded in gateway | Separate microservice | Embedded: 0 extra network hop, < 2ms latency. Separate: clean separation but 2-5ms overhead per hop. |
| **Fail behavior** | Fail-open for non-auth, fail-closed for auth | Always fail-open, always fail-closed | Auth endpoints (login, password reset) → fail-closed to prevent credential stuffing. All others → fail-open to avoid cascading outage. |
| **Config store** | etcd/Consul | DynamoDB, ZooKeeper | etcd: strong Raft consensus, simple for < 10K rules. DynamoDB: eventual consistency, overkill. ZooKeeper: operational complexity. |
| **Client ID** | Hash of raw identifier | Raw identifier | Hashing preserves privacy (no raw IPs/emails in rate limit data); consistent across restarts. |

**Bottlenecks & Limitations**:
- Redis cluster max ~1M RPS with 20 shards → need 40+ shards for > 2M RPS
- Lua script latency adds ~0.5ms → within 10ms budget but measurable
- Rule config staleness ≤ 1s → acceptable for rare config changes; not for real-time rate limit changes
- Client hash collisions negligible (SHA256); but map to bounded bucket count

**Future Improvements**:
- Adaptive token refill based on historical traffic patterns
- ML-predicted bucket refill rates for burst optimization
- Integration with CDN edge rate limiting for global distribution
- Quic-driven rate limits for transport-layer control

---

## Interview Summary

### Core Architectural Decisions
1. **Token bucket in Redis Lua** — atomic check-and-update, burst-friendly, memory-efficient (200 bytes/bucket)
2. **Embedded in API Gateway** — zero network hop, < 2ms Redis round-trip, fail-open/fail-closed per endpoint
3. **etcd for rule config** — strong consistency for config, watch-based propagation, simple for < 10K rules
4. **Consistent hashing on hashed client_id** — even distribution, minimal rebalance on scale/changes
5. **Fail-open for non-auth, fail-closed for auth** — availability for general traffic, security for sensitive endpoints

### Biggest Technical Challenges
1. **Cache stampede / request surge** — sudden traffic spike causes cascading DB load; solved with per-client bucket rate limiting and client-side exponential backoff
2. **Hot key distribution** — skewed client access → popular clients consume disproportionate buckets; mitigated with virtual nodes + key prefix randomization
3. **Rule config staleness** — etcd watch propagation delay (~1s) → acceptable since rules change rarely; design for eventual consistency

### Key Trade-offs
- **Latency vs. separate service**: Embedded gateway adds 0ms overhead but couples rate limit to deployment; separate service adds 2-5ms but cleaner separation
- **Algorithm complexity vs. burst allowance**: Token bucket allows bursts; sliding window is stricter but simpler to reason about; chosen token bucket for realism
- **Strong counter consistency vs. scale**: Atomic Lua gives strong per-key consistency; cluster scale adds shard coordination overhead; chosen Lua for correctness at scale

### Potential Follow-up Questions
1. "How would you handle a globally distributed client base with high skew (e.g., 10% of clients generate 50% of traffic)?"
2. "What happens to rate limiting during a 30-second etcd partition? Do gates use stale config or defaults?"
3. "Can this design support per-endpoint rate limits that change every minute without gateway restart?"
4. "How do you prevent client_id hash collisions from causing cross-client rate limit contamination?"
5. "What metrics would you monitor to detect rate limiter misconfiguration before users notice?"

### Design Rationale
The design prioritizes availability (fail-open for most endpoints) while maintaining security for auth-sensitive paths. Token buckets in Redis provide the right balance of memory efficiency, O(1) operations, and burst handling. Embedding in the gateway eliminates the latency penalty of a separate service, and etcd provides just enough consistency for rule management without over-engineering. The 1s staleness window on rule configs is a deliberate trade-off: rate limit rules change rarely (per deployment, per campaign), so eventual consistency is acceptable and greatly simplifies the architecture.