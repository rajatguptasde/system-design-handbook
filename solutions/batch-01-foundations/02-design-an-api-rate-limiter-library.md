# System Design: API Rate Limiter Library

## 1. Problem Understanding

### Problem Statement
Design a reusable, production-grade **API Rate Limiter Library** that can be embedded in applications or deployed as middleware at the API gateway layer. The library must enforce configurable request limits per client (identified by user ID, API key, or IP address) across a distributed fleet of servers, with low latency overhead (~10ms per check), high availability, and clear feedback to clients when limits are exceeded (HTTP 429 with `Retry-After` header).

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Client-side or server-side?** | Server-side library/middleware (runs in the application process or at the gateway) |
| **Identification dimensions?** | User ID (authenticated), API key (programmatic), IP address (anonymous), or hybrid |
| **Rule configuration?** | Dynamic rules stored in a config store (etcd/Consul), pushed to library instances |
| **Algorithm preference?** | Token Bucket (default) — allows controlled bursts; Sliding Window Counter as alternative |
| **Scale target?** | 1M requests/second aggregate across fleet; ~10ms p99 latency per check |
| **Consistency vs availability?** | Availability > consistency (fail-open for most endpoints; fail-closed for auth-sensitive) |
| **Deployment model?** | Embedded library (Go/Java/Node/Python) + optional sidecar; also usable as API Gateway plugin |
| **Multi-tenancy?** | Yes — rules scoped per tenant/application |

### Scope & Assumptions
| In Scope | Out of Scope |
|----------|--------------|
| Core rate limiting algorithms (token bucket, sliding window counter) | Client-side rate limiting (SDK responsibility) |
| Distributed counter storage with atomic operations | DDoS protection at network layer (WAF/CDN responsibility) |
| Dynamic rule management (CRUD + push propagation) | Billing/metering integration (separate system) |
| Library API for multiple languages | WebSocket/streaming rate limiting (different patterns) |
| Observability (metrics, logs, tracing) | Adaptive rate limiting based on downstream health |
| Fail-open/fail-closed policies per rule | Geo-distributed rule synchronization (single region first) |

### Actors / User Roles
| Actor | Interaction |
|-------|-------------|
| **Application Developer** | Embeds library, configures rules via admin API |
| **Platform Operator** | Manages rule store, monitors health, tunes Redis cluster |
| **API Consumer (End User)** | Receives 429 responses with `Retry-After` headers |
| **Security Team** | Defines abuse-prevention rules (login, password reset) |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | Allow/deny request based on client's recent request count against configured limit | P0 |
| FR-2 | Support multiple identification keys: user_id, api_key, ip_address, composite keys | P0 |
| FR-3 | Configurable rules: rate (requests/second), burst capacity, window size, scope (global/per-endpoint) | P0 |
| FR-4 | Return HTTP 429 with standard headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, `Retry-After` | P0 |
| FR-5 | Dynamic rule updates without library restart (push from config store) | P1 |
| FR-6 | Support multiple algorithms: Token Bucket (default), Sliding Window Counter, Fixed Window | P1 |
| FR-7 | Per-rule fail-open or fail-closed behavior on counter store unavailability | P1 |
| FR-8 | Rule inheritance: global defaults + endpoint-specific overrides | P2 |
| FR-9 | Admin API for rule CRUD, listing, and dry-run evaluation | P2 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target | Rationale |
|----|-------------|--------|-----------|
| NFR-1 | **Latency** (p99) | ≤ 10ms per check | On hot path of every request |
| NFR-2 | **Throughput** | 1M rps aggregate | Large-scale public API |
| NFR-3 | **Availability** | 99.99% | Fail-open default prevents cascade failure |
| NFR-4 | **Consistency** | Eventual for rules; strong for counters | Rules propagate in <1s; counters must be accurate |
| NFR-5 | **Durability** | Counter state survives restarts | Redis persistence + TTL-based expiry |
| NFR-6 | **Memory efficiency** | O(1) per active client | Token bucket: 2 numbers; Sliding window: 2 counters |
| NFR-7 | **Horizontal scalability** | Add library instances without coordination | Stateless library; sharded Redis |

### Out of Scope
- Client-side rate limiting libraries
- Network-level DDoS mitigation (WAF, CloudFront rate-based rules)
- Billing/quota enforcement for paid tiers (separate entitlement service)
- WebSocket connection rate limiting (different semantics)
- Multi-region active-active rule synchronization (future phase)

---

## 3. Capacity Estimation

### Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **DAU** | 100M | Large public API (e.g., Twitter, Stripe scale) |
| **Peak RPS** | 1,000,000 | 100M DAU × 10 req/day ÷ 86400s × 10x peak factor |
| **Average RPS** | 100,000 | Peak / 10 |
| **Concurrent clients** | 10M | 10% of DAU active at peak |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| **Read (check limit)** | 99.9% | Every API request hits the limiter |
| **Write (increment counter)** | 99.9% | Same path — check-and-increment is atomic |
| **Rule reads** | 0.1% | Cached locally, refreshed on push |
| **Rule writes** | <0.001% | Admin operations only |

### Storage Estimation
**Counter Storage (Redis):**
- Active clients at peak: 10M
- Token Bucket per client: 2 × 8 bytes (tokens, last_refill_ts) + Redis overhead ≈ 200 bytes/key
- **Total counter memory**: 10M × 200B = **2 GB** (well within single Redis node; sharded for throughput)

**Rule Storage (etcd/DynamoDB):**
- Rules per tenant: ~1,000 (global + per-endpoint)
- Tenants: 1,000
- Rule size: ~500 bytes
- **Total rule storage**: 1M × 500B = **500 MB**

**Daily Counter Churn:**
- Each request updates a counter (atomic INCR or Lua)
- 1M rps × 86400s = 86.4B operations/day
- Redis handles this easily with pipelining; TTL auto-expires inactive keys

### Bandwidth Estimation
| Direction | Calculation | Result |
|-----------|-------------|--------|
| **Ingress (client → library)** | 1M rps × 500B req | 500 MB/s |
| **Egress (library → Redis)** | 1M rps × 200B (pipelined) | 200 MB/s |
| **Rule push (etcd → library)** | 1K instances × 1MB rules | 1 GB per push (rare) |

### Key Observations Influencing Architecture
1. **Counter operations dominate** — 1M rps means Redis must handle 1M atomic ops/sec. Sharding by client key (consistent hashing) across 20 Redis nodes (50K rps each) achieves this.
2. **Latency budget is tight** — 10ms p99 leaves ~1-2ms for Redis round-trip. Requires connection pooling, local batching, or async local caches.
3. **Rule propagation must be fast** — Push-based (etcd watch) ensures <1s propagation vs polling.
4. **Memory per client is minimal** — Token bucket (2 numbers) scales to 10M+ clients in few GB.

---

## 4. API Design

### 4.1 Library Interface (Embedded Usage)

```go
// Go example — similar interfaces for Java, Node.js, Python

type RateLimiter interface {
    // CheckAndConsume evaluates the request against rules and atomically consumes a token if allowed.
    // Returns Result with allowance decision, remaining tokens, and reset time.
    CheckAndConsume(ctx context.Context, req CheckRequest) (*Result, error)
    
    // Close releases resources (connection pools, background goroutines)
    Close() error
}

type CheckRequest struct {
    // Client identification (at least one required)
    UserID    string            // Authenticated user
    APIKey    string            // Programmatic access
    IPAddress string            // Anonymous / fallback
    // Optional: custom dimensions for composite keys
    Dimensions map[string]string
    
    // Request context for rule matching
    Endpoint   string          // e.g., "/api/v1/users"
    Method     string          // HTTP method
    TenantID   string          // Multi-tenancy
    
    // Cost (default 1) — for weighted requests (e.g., expensive search = 5)
    Cost int
}

type Result struct {
    Allowed      bool          // true = request proceeds
    Remaining    int64         // Tokens/requests remaining in current window
    ResetTime    time.Time     // When the window resets / bucket refills
    Limit        int64         // Configured limit (rate × window)
    RetryAfter   time.Duration // Zero if allowed; >0 if denied
    RuleID       string        // Matched rule identifier (for debugging)
}

// Configuration for library initialization
type Config struct {
    // Redis cluster addresses (for counter storage)
    RedisAddrs []string
    
    // Config store for rules (etcd/Consul)
    ConfigStore ConfigStoreConfig
    
    // Local cache TTL for rules (default 10s)
    RuleCacheTTL time.Duration
    
    // Fail-open by default; per-rule override via Rule.FailClosed
    DefaultFailOpen bool
    
    // Connection pool sizing
    RedisPoolSize int
    
    // Metrics / tracing hooks
    MetricsCollector MetricsCollector
    Tracer           Tracer
}
```

**Usage Example:**
```go
limiter, err := NewRateLimiter(Config{
    RedisAddrs: []string{"redis-1:6379", "redis-2:6379", ...},
    ConfigStore: ConfigStoreConfig{Endpoints: []string{"etcd-1:2379"}},
})
defer limiter.Close()

// In HTTP middleware
func RateLimitMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        result, err := limiter.CheckAndConsume(r.Context(), CheckRequest{
            UserID:   getUserID(r),
            APIKey:   getAPIKey(r),
            IPAddress: getClientIP(r),
            Endpoint: r.URL.Path,
            Method:   r.Method,
        })
        if err != nil {
            // Fail-open: log error, allow request
            log.Error("rate limiter error", "err", err)
            next.ServeHTTP(w, r)
            return
        }
        
        // Set standard headers
        w.Header().Set("X-RateLimit-Limit", strconv.FormatInt(result.Limit, 10))
        w.Header().Set("X-RateLimit-Remaining", strconv.FormatInt(result.Remaining, 10))
        w.Header().Set("X-RateLimit-Reset", strconv.FormatInt(result.ResetTime.Unix(), 10))
        
        if !result.Allowed {
            w.Header().Set("Retry-After", strconv.FormatInt(int64(result.RetryAfter.Seconds()), 10))
            http.Error(w, "Rate limit exceeded", http.StatusTooManyRequests)
            return
        }
        next.ServeHTTP(w, r)
    })
}
```

### 4.2 Admin API (Rule Management)

**Base Path:** `/admin/v1/rate-limit/rules`

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/rules` | Create a new rate limit rule |
| `GET` | `/rules` | List rules (filter by tenant, scope) |
| `GET` | `/rules/{ruleId}` | Get rule details |
| `PATCH` | `/rules/{ruleId}` | Update rule (triggers push to libraries) |
| `DELETE` | `/rules/{ruleId}` | Delete rule |
| `POST` | `/rules/{ruleId}/dry-run` | Evaluate request against rule without consuming tokens |

**Rule Schema (JSON):**
```json
{
  "ruleId": "rl_login_endpoint",
  "tenantId": "acme-corp",
  "name": "Login endpoint protection",
  "description": "Strict limit on login to prevent credential stuffing",
  "scope": "ENDPOINT",           // GLOBAL | ENDPOINT | CLIENT_TIER
  "match": {
    "endpoints": ["/api/v1/auth/login"],
    "methods": ["POST"],
    "clientTiers": ["FREE", "PAID"]  // optional
  },
  "algorithm": "TOKEN_BUCKET",     // TOKEN_BUCKET | SLIDING_WINDOW_COUNTER | FIXED_WINDOW
  "tokenBucket": {
    "ratePerSecond": 5,            // Sustained rate
    "burstCapacity": 10            // Max burst (bucket size)
  },
  "slidingWindow": {
    "windowSeconds": 60,
    "maxRequests": 100
  },
  "keyBuilder": "USER_ID",         // USER_ID | API_KEY | IP | COMPOSITE
  "compositeKeyTemplate": "{user_id}:{endpoint}", // if COMPOSITE
  "failClosed": true,              // Auth endpoints fail closed
  "priority": 100,                 // Higher = more specific, evaluated first
  "enabled": true,
  "createdAt": "2024-01-15T10:30:00Z",
  "updatedAt": "2024-01-15T10:30:00Z"
}
```

**Dry-Run Request:**
```json
POST /admin/v1/rate-limit/rules/rl_login_endpoint/dry-run
{
  "userId": "user_123",
  "endpoint": "/api/v1/auth/login",
  "method": "POST"
}
```

**Dry-Run Response:**
```json
{
  "allowed": true,
  "matchedRule": "rl_login_endpoint",
  "remaining": 9,
  "resetTime": "2024-01-15T10:30:10Z",
  "limit": 10
}
```

### 4.3 Authentication / Authorization
- **Library ↔ Redis**: Mutual TLS + ACL (library user with `INCR`, `EVAL`, `GET` permissions only)
- **Library ↔ Config Store**: mTLS + read-only lease for rule watches
- **Admin API**: OAuth2/JWT with RBAC (roles: `rate-limit-admin`, `rate-limit-viewer`)

### 4.4 Idempotency
- **CheckAndConsume** is inherently non-idempotent (consumes token)
- **Admin API** mutations are idempotent via `If-Match` ETag or `ruleId` uniqueness

### 4.5 Error Handling
| Error Code | HTTP Status | Cause | Client Action |
|------------|-------------|-------|---------------|
| `RATE_LIMIT_EXCEEDED` | 429 | Limit reached | Back off per `Retry-After` |
| `CONFIG_STORE_UNAVAILABLE` | 503 (fail-closed) / 200 (fail-open) | etcd down | Retry with backoff |
| `COUNTER_STORE_UNAVAILABLE` | 503 (fail-closed) / 200 (fail-open) | Redis down | Retry with backoff |
| `INVALID_RULE` | 400 | Rule validation failed | Fix rule definition |
| `RULE_NOT_FOUND` | 404 | Rule ID unknown | Verify ruleId |

---

## 5. Data Model & Database Design

### 5.1 Core Entities

```mermaid
erDiagram
    TENANT ||--o{ RULE : owns
    RULE ||--o{ RULE_MATCH : defines
    CLIENT ||--o{ COUNTER : tracked_by
    RULE ||--o{ COUNTER : governs
    
    TENANT {
        string tenantId PK
        string name
        string plan
        timestamp createdAt
    }
    
    RULE {
        string ruleId PK
        string tenantId FK
        string name
        string algorithm
        json config
        string keyBuilder
        boolean failClosed
        int priority
        boolean enabled
        timestamp createdAt
        timestamp updatedAt
    }
    
    RULE_MATCH {
        string ruleId FK
        string endpoint
        string method
        string clientTier
    }
    
    CLIENT {
        string clientKey PK  // hashed: user_123, api_key_abc, ip_1.2.3.4
        string tenantId
        string identifierType
        timestamp firstSeen
        timestamp lastSeen
    }
    
    COUNTER {
        string counterKey PK  // {ruleId}:{clientKey}:{window}
        int64 tokensOrCount
        int64 lastRefillOrWindowStart
        int ttlSeconds
    }
```

### 5.2 Database Selection

| Data | Store | Justification |
|------|-------|---------------|
| **Rate Limit Counters** | **Redis Cluster** (ElastiCache) | Sub-millisecond latency, atomic INCR/Lua, TTL auto-expiry, horizontal sharding via consistent hashing, 50K rps/node |
| **Rate Limit Rules** | **etcd** (or Consul/DynamoDB) | Strong consistency for config, watch-based push notifications, small data size (<1MB), lease-based TTL for health |
| **Audit Logs** | **CloudWatch Logs / OpenSearch** | Immutable, queryable, retention policies |
| **Metrics** | **Prometheus / CloudWatch** | Time-series optimized, alerting integration |

**Why not alternatives?**
- **DynamoDB for counters**: Higher latency (~5-10ms), costlier at 1M rps, no native atomic Lua scripting
- **In-memory only**: Not distributed; each instance sees partial traffic
- **PostgreSQL for counters**: Too slow for 1M rps atomic increments; connection overhead
- **ZooKeeper for rules**: Operational complexity; etcd simpler for KV + watch

### 5.3 Schema Design

#### Redis Counter Keys (Token Bucket)
```
Key: "rl:counter:{ruleId}:{clientKey}"
Value: Hash { "tokens": "8", "last_refill": "1705312200000" }
TTL: 2 × window_seconds (e.g., 120s for 60s window)
```
- Atomic update via Lua script (see Deep Dive)
- `clientKey` = `user:{userId}` | `apikey:{hash}` | `ip:{ipAddress}` | `composite:{template}`

#### Redis Counter Keys (Sliding Window Counter)
```
Key: "rl:swc:{ruleId}:{clientKey}:{currentWindow}"
Value: Integer count (INCR with TTL)
Key: "rl:swc:{ruleId}:{clientKey}:{prevWindow}"
Value: Integer count (read-only, TTL expires)
```
- Two keys per client per rule; weighted calculation in Lua

#### etcd Rule Keys
```
/rate-limit/rules/{tenantId}/{ruleId} → JSON rule (see API Design)
/rate-limit/rules/{tenantId}/_index → JSON array of ruleIds sorted by priority
```
- Watch prefix `/rate-limit/rules/{tenantId}/` for changes

### 5.4 Indexing Strategy
| Store | Index | Purpose |
|-------|-------|---------|
| **etcd** | Prefix `/rate-limit/rules/{tenantId}/` | List all rules for tenant |
| **etcd** | Priority sort in `_index` | Evaluate rules in priority order |
| **Redis** | None needed — direct key access | O(1) by design |
| **OpenSearch** | `tenantId`, `ruleId`, `timestamp` | Audit query: "show all 429s for tenant X" |

### 5.5 Partitioning / Sharding

**Redis Cluster (Counter Storage):**
- **Sharding key**: `clientKey` (hashed via CRC16 → 16384 slots)
- **Nodes**: 20 shards (3 master + 3 replica each = 60 nodes for HA)
- **Throughput per shard**: ~50K rps → 20 × 50K = 1M rps
- **Hot key mitigation**: 
  - Local token batching (fetch 10 tokens at once, consume locally)
  - For extreme hot keys (e.g., viral endpoint), add per-instance local cache with async write-back

**etcd (Rule Storage):**
- Single cluster (3-5 nodes); data < 1MB — no sharding needed
- Read scalability: libraries cache rules locally (10s TTL + watch invalidation)

### 5.6 Data Lifecycle
| Data | Retention | Cleanup Mechanism |
|------|-----------|-------------------|
| **Counter keys** | 2× window (e.g., 120s) | Redis TTL auto-expiry |
| **Rules** | Indefinite | Soft delete (enabled=false); hard delete via admin API |
| **Audit logs** | 90 days | OpenSearch ILM policy |
| **Metrics** | 15 months | Prometheus retention / CloudWatch |

---

## 6. High-Level Architecture

### 6.1 Generic Architecture Diagram

```mermaid
graph TB
    subgraph ClientLayer[Client Layer]
        Client[API Client\nWeb/Mobile/Server]
    end
    
    subgraph GatewayLayer[API Gateway / Load Balancer]
        LB[Load Balancer\nL4/L7]
        GW[API Gateway\nAuth, Routing, Rate Limit]
    end
    
    subgraph AppLayer[Application Fleet]
        direction TB
        App1[Service Instance 1\n+ Rate Limiter Library]
        App2[Service Instance 2\n+ Rate Limiter Library]
        AppN[Service Instance N\n+ Rate Limiter Library]
    end
    
    subgraph ConfigLayer[Configuration Plane]
        ConfigStore[(Config Store\n etcd / Consul)]
        AdminAPI[Admin API\nRule CRUD]
    end
    
    subgraph CounterLayer[Counter Storage Plane]
        RedisCluster[(Redis Cluster\n20 Shards\nConsistent Hashing)]
    end
    
    subgraph ObservabilityLayer[Observability]
        Metrics[Metrics\nPrometheus/CloudWatch]
        Logs[Structured Logs\nOpenSearch/CloudWatch]
        Traces[Distributed Traces\nJaeger/X-Ray]
        Alerts[Alerting\nPagerDuty/Slack]
    end
    
    Client --> LB
    LB --> GW
    GW --> App1
    GW --> App2
    GW --> AppN
    
    App1 <-->|Atomic Lua / INCR| RedisCluster
    App2 <-->|Atomic Lua / INCR| RedisCluster
    AppN <-->|Atomic Lua / INCR| RedisCluster
    
    ConfigStore -.->|Watch / Push| App1
    ConfigStore -.->|Watch / Push| App2
    ConfigStore -.->|Watch / Push| AppN
    
    AdminAPI --> ConfigStore
    
    App1 --> Metrics
    App1 --> Logs
    App1 --> Traces
    Metrics --> Alerts
    Logs --> Alerts
```

### 6.2 AWS-Specific Architecture Diagram

```mermaid
graph TB
    subgraph Edge[AWS Edge Network]
        Route53[Route 53\nDNS + Health Checks]
        CloudFront[CloudFront CDN\nWAF Rate-Based Rules\n(First line of defense)]
    end
    
    subgraph Network[AWS Network Layer]
        ALB[Application Load Balancer\nTLS Termination\nTarget Groups]
        VPC[VPC\nPrivate Subnets (App)\nPublic Subnets (ALB/NAT)]
    end
    
    subgraph Compute[Compute Layer]
        direction TB
        ECS[ECS Fargate Services\n+ Rate Limiter Library\nSidecar Pattern]
        LambdaAuth[Lambda@Edge / CloudFront Functions\nLightweight Token Bucket\n(Optional: edge rate limit)]
    end
    
    subgraph Config[AWS Configuration Plane]
        ParameterStore[Parameter Store\nRule Definitions\n(Versioned, Encrypted)]
        EventBridge[EventBridge\nRule Change Events]
        LambdaConfig[Lambda\nConfig Propagator\nPush to ECS via SSM/Env]
    end
    
    subgraph Storage[AWS Storage Layer]
        ElastiCache[ElastiCache Redis Cluster\nCluster Mode Enabled\n20 Shards, Multi-AZ\nAuto-failover]
        DynamoDB[DynamoDB\nRule Metadata / Audit\n(Optional backup store)]
        S3[S3\nAudit Log Archive\n(Parquet, Partitioned)]
    end
    
    subgraph Observability[AWS Observability]
        CloudWatch[CloudWatch Metrics\nCustom Namespace: RateLimiter]
        XRay[X-Ray\nDistributed Tracing]
        LogsInsights[CloudWatch Logs Insights\nStructured Log Queries]
        SNS[SNS Topics\nAlerts → PagerDuty/Slack]
    end
    
    Client[API Client] --> Route53
    Route53 --> CloudFront
    CloudFront --> ALB
    ALB --> ECS
    ALB --> LambdaAuth
    
    ECS <-->|TLS, Cluster Client| ElastiCache
    LambdaAuth <-->|TLS| ElastiCache
    
    ParameterStore --> EventBridge
    EventBridge --> LambdaConfig
    LambdaConfig -.->|SSM SendCommand / Env Update| ECS
    
    ECS --> CloudWatch
    ECS --> XRay
    ECS --> LogsInsights
    CloudWatch --> SNS
    XRay --> SNS
    
    ElastiCache -->|Backup| S3
    CloudWatch -->|Metric Streams| S3
```

### 6.3 Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **Rate Limiter Library** | Core algorithm, rule matching, counter ops, headers | Go/Rust (core), FFI bindings for Java/Node/Python |
| **API Gateway / ALB** | TLS termination, auth, routing, first-line WAF rate limits | AWS ALB + WAF / Kong / Envoy |
| **Config Store (etcd/Parameter Store)** | Rule persistence, versioning, watch notifications | etcd (self-hosted) / AWS Parameter Store |
| **Counter Store (Redis/ElastiCache)** | Atomic counter storage, TTL expiry, sharding | Redis Cluster / ElastiCache Redis |
| **Admin API** | Rule CRUD, dry-run, validation | Go + gRPC/REST |
| **Config Propagator** | Translate etcd changes → library config (push) | Lambda / Sidecar / Operator |
| **Observability Stack** | Metrics, logs, traces, alerts | Prometheus/Grafana or CloudWatch/X-Ray |

### 6.4 Communication Patterns

| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| Client → Gateway | Sync request/response | HTTP/2, gRPC | N/A |
| Gateway → App | Sync request/response | HTTP/1.1, gRPC | <5ms |
| Library → Redis | Sync atomic op | RESP3 (TCP) | <2ms p99 |
| Library → Config Store | Async watch (push) | gRPC (etcd) / HTTP (Parameter Store) | <1s propagation |
| Admin API → Config Store | Sync write | gRPC / HTTP | <100ms |
| Library → Observability | Async batch | OTLP / StatsD | Non-blocking |

### 6.5 Request / Data Flow

**Happy Path (Request Allowed):**
```
1. Client → ALB → Service Instance (with embedded library)
2. Library extracts client key (user_id / api_key / ip)
3. Library matches request to rules (priority order, cached)
4. Library executes atomic Lua script on Redis:
   - KEYS[1] = counter key
   - ARGV = rate, burst, now_ms
   - Script: refill tokens, check >0, decrement, return {allowed, remaining, reset_ts}
5. Redis returns result in <1ms
6. Library sets response headers, forwards to business logic
7. Business logic processes, returns response
8. Library emits metrics (allowed, latency, rule_id)
```

**Rate Limited Path (429):**
```
1-4. Same as above
5. Lua script returns {allowed=false, remaining=0, reset_ts=...}
6. Library sets 429 headers (Retry-After, X-RateLimit-*)
7. Returns 429 immediately — business logic NOT invoked
8. Emits metrics (denied, rule_id, client_key)
```

**Rule Update Propagation:**
```
1. Operator → Admin API → PUT /rules/{id} → etcd
2. etcd notifies all watchers (library instances)
3. Library receives event, validates rule, updates local cache
4. Next CheckAndConsume uses new rule (within 100-500ms)
```

### 6.6 Technology Choices Justification

| Choice | Alternatives Considered | Why Selected |
|--------|------------------------|--------------|
| **Token Bucket (default)** | Sliding Window Log, Fixed Window | Allows bursts, O(1) memory, atomic Lua, industry standard (Stripe, GitHub) |
| **Redis Cluster** | DynamoDB, Cassandra, In-memory | Sub-ms latency, atomic Lua, TTL, horizontal sharding, mature |
| **etcd for rules** | Consul, ZooKeeper, DynamoDB | Watch mechanism, strong consistency, small data, Kubernetes-native |
| **Lua scripting** | Redis transactions (MULTI/EXEC), Application-level locks | True atomicity, no round-trips, server-side execution |
| **Consistent hashing** | Modulo, Range-based | Minimal reshuffle on scale, uniform distribution |
| **Fail-open default** | Fail-closed | Availability > strict enforcement for most endpoints |
| **Sidecar / Library** | Standalone service (gRPC) | Zero network hop, shared fate with app, lower latency |

---

## 7. Deep Dives & Critical Workflows

### 7.1 Core Workflow: Token Bucket Check-and-Consume (Lua Script)

```lua
-- KEYS[1] = counter key (e.g., "rl:counter:rl_login:user:123")
-- ARGV[1] = rate_per_second (e.g., "5")
-- ARGV[2] = burst_capacity (e.g., "10")
-- ARGV[3] = now_ms (current timestamp in milliseconds)
-- ARGV[4] = cost (default "1")
-- ARGV[5] = ttl_ms (2 * window_ms for safety)

local key = KEYS[1]
local rate = tonumber(ARGV[1])
local burst = tonumber(ARGV[2])
local now = tonumber(ARGV[3])
local cost = tonumber(ARGV[4])
local ttl_ms = tonumber(ARGV[5])

-- Fetch current state
local bucket = redis.call('HMGET', key, 'tokens', 'last_refill')
local tokens = tonumber(bucket[1])
local last_refill = tonumber(bucket[2])

-- Initialize if new
if tokens == nil then
    tokens = burst
    last_refill = now
end

-- Calculate token refill
local elapsed_ms = now - last_refill
local refill_tokens = (elapsed_ms / 1000) * rate
tokens = math.min(burst, tokens + refill_tokens)

local allowed = false
local remaining = 0
local reset_ms = 0

if tokens >= cost then
    allowed = true
    tokens = tokens - cost
    remaining = math.floor(tokens)
    -- Reset time: when bucket will be full again
    reset_ms = now + math.ceil((burst - tokens) / rate * 1000)
else
    allowed = false
    remaining = 0
    -- Retry-After: when enough tokens for one request
    reset_ms = now + math.ceil((cost - tokens) / rate * 1000)
end

-- Persist updated state
redis.call('HMSET', key, 'tokens', tokens, 'last_refill', now)
redis.call('PEXPIRE', key, ttl_ms)

return {allowed and 1 or 0, remaining, reset_ms}
```

**Why Lua?**
- **Atomicity**: Read-refill-check-write in single Redis execution — no lost updates
- **Performance**: Single round-trip vs 4 (GET, compute, SET, EXPIRE)
- **Correctness**: Eliminates race condition where two servers read 99, both write 100

### 7.2 Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent requests from same client** | Redis single-threaded + Lua = serialized execution per key |
| **Concurrent requests across shards** | Independent — no cross-shard coordination needed |
| **Rule update during request** | Library uses cached rule snapshot; next request picks up new rule |
| **Redis failover (primary → replica)** | Redis Cluster automatic failover; library retries with exponential backoff (max 3) |

### 7.3 Consistency Model

| Data | Consistency | Rationale |
|------|-------------|-----------|
| **Counters** | **Strong** (per key) | Lua script executes atomically on primary shard; linearizable |
| **Rules** | **Eventual** (≤1s) | Push-based watch; brief window where instances have stale rules — acceptable |
| **Fail-open decision** | **Local** | Each instance decides independently when Redis unreachable |

**Why not strong consistency for rules?**
- Rule changes are infrequent (minutes/hours)
- 1s staleness window is acceptable (user gets slightly old limit)
- Strong consistency would require distributed lock or consensus per request — too slow

### 7.4 Caching Strategy

| Cache | What | TTL | Invalidation |
|-------|------|-----|--------------|
| **Local Rule Cache** | Parsed rule objects (priority-sorted) | 10s + watch invalidation | etcd watch event → immediate refresh |
| **Local Token Batch** | Pre-fetched tokens (e.g., 10 at a time) | N/A (consumed locally) | Refill when local batch exhausted |
| **Redis Key Cache** | None — direct access | N/A | N/A |

**Local Token Batching (Optimization):**
- Instead of 1 Redis call per request, library fetches `batch_size` tokens (e.g., 10) via Lua
- Consumes locally until batch exhausted
- **Trade-off**: Slight over/under-counting (max `batch_size` error), but 10x fewer Redis calls
- **Use case**: High-throughput, less strict limits (e.g., general API)
- **Not for**: Auth-sensitive endpoints (login, payment) — use exact mode

### 7.5 Asynchronous Processing

| Async Component | Mechanism |
|-----------------|-----------|
| **Rule Propagation** | etcd watch → library callback (push) |
| **Metrics Emission** | Buffered batch (1000 ops or 1s) → Prometheus Pushgateway / CloudWatch |
| **Audit Logging** | Async write to CloudWatch Logs / Kinesis Firehose → S3 / OpenSearch |
| **Config Propagator (AWS)** | EventBridge → Lambda → SSM SendCommand / ECS Env Update |

### 7.6 Failure Scenarios & Recovery

| Failure | Detection | Mitigation | Recovery |
|---------|-----------|------------|----------|
| **Redis node down** | Client library connection error / Redis Cluster MOVED | Failover to replica (auto, <5s); library retries with backoff | Cluster rebalances slots; no data loss (AOF/RDB) |
| **Redis cluster unavailable** | All shards unreachable | **Fail-open** (default): allow all, log warning, emit metric `rate_limiter_fail_open_total` | Auto-reconnect when Redis healthy; **Fail-closed** for auth rules |
| **etcd unavailable** | Watch disconnect / read timeout | Use local rule cache (stale but functional); alert after 30s | Reconnect watch; full resync on reconnect |
| **Network partition (library ↔ Redis)** | Timeout / connection reset | Same as Redis down — fail-open/closed per rule | TCP keepalive + retry |
| **Hot key (viral client)** | Single shard CPU >80%, latency spike | Local batching + per-instance token cache; alert for manual shard split | Redis Cluster `RESHARD` to split hot slot |
| **Rule misconfiguration (limit=0)** | Dry-run validation / admin API validation | Reject at write time; library guards against 0/negative | Fix rule; push update |

### 7.7 Bottleneck Analysis

| Bottleneck | Symptom | Solution |
|------------|---------|----------|
| **Redis single-threaded CPU** | Latency p99 >10ms, CPU >80% | Add shards (consistent hashing); enable Redis 7.2+ threaded I/O |
| **Hot key (single client)** | One shard hot, others idle | Local batching; per-instance cache; client-tier isolation |
| **Rule evaluation overhead** | CPU spike on library | Compile rules to decision tree; cache compiled matchers |
| **Config propagation delay** | Inconsistent limits across fleet | Reduce cache TTL; use push (watch) not poll |
| **Connection exhaustion** | "Max clients reached" | Connection pooling (per library instance); increase `maxclients` |

---

## 8. Scalability, Reliability & Performance

### 8.1 Horizontal Scaling

| Layer | Scaling Mechanism |
|-------|-------------------|
| **Library Instances** | Stateless — add ECS tasks / pods; no coordination |
| **Redis Cluster** | Add shards (rebalance slots online); 16384 slots → up to 1000 nodes |
| **Config Store** | etcd: 3-5 nodes (read scales via learner nodes); Parameter Store: managed |
| **Admin API** | Stateless — behind ALB, auto-scale on CPU/requests |

### 8.2 Load Balancing
- **Client → ALB**: Round-robin / least outstanding requests
- **Library → Redis**: Client-side consistent hashing (Redis Cluster client) — each key maps to one slot
- **No sticky sessions needed** — library is stateless

### 8.3 Fault Tolerance

| Technique | Implementation |
|-----------|----------------|
| **Redis HA** | ElastiCache Multi-AZ: primary + 2 replicas per shard; auto-failover <5s |
| **Library Resilience** | Circuit breaker (Hystrix/Go-breaker) on Redis client; fail-open after 3 failures |
| **Graceful Degradation** | If Redis slow (>5ms), switch to local-only mode with conservative limits |
| **Config Resilience** | Local rule cache survives etcd outage for hours |

### 8.4 Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | <5 min | Redis Multi-AZ failover; ECS auto-replace unhealthy tasks |
| **RPO (Recovery Point Objective)** | <1 sec | Redis AOF everysec; etcd raft log replication |
| **Multi-AZ** | 3 AZs | ElastiCache + ECS spread across 3 AZs |
| **Multi-Region (Future)** | Active-passive | Global DynamoDB for rules; Redis replication (CRDT) or active-passive |

### 8.5 Performance Optimization

| Optimization | Impact |
|--------------|--------|
| **Connection Pooling** | Reuse TCP connections; 100-500 connections per library instance |
| **Pipeline Batching** | Batch multiple Lua calls in single RTT (for non-atomic ops) |
| **Local Token Batching** | 10x fewer Redis calls for high-throughput rules |
| **Rule Compilation** | Pre-compile match conditions to decision tree (O(log n) vs O(n)) |
| **Zero-Copy Headers** | Direct header write to response buffer |
| **ARM/Graviton** | 20-40% cost savings for Redis + ECS |

---

## 9. Security & Data Protection

### 9.1 Authentication
- **Library ↔ Redis**: Mutual TLS (ElastiCache in-transit encryption) + Redis ACL user
- **Library ↔ etcd**: mTLS + client cert authentication
- **Admin API**: OAuth2/OIDC with JWT; validate `aud`, `iss`, `exp`

### 9.2 Authorization
| Resource | Policy |
|----------|--------|
| **Admin API** | RBAC: `rate-limit-admin` (write), `rate-limit-viewer` (read) |
| **Redis Keys** | ACL: library user only `INCR`, `EVAL`, `HMGET`, `HMSET`, `PEXPIRE` on `rl:counter:*` |
| **etcd Keys** | Lease-based read-only for library; read-write for admin API |

### 9.3 Data Encryption
| State | Encryption |
|-------|------------|
| **In Transit** | TLS 1.3 everywhere (ALB, Redis, etcd, inter-service) |
| **At Rest (Redis)** | ElastiCache encryption at rest (KMS-managed keys) |
| **At Rest (etcd)** | etcd encryption at rest (KMS) |
| **At Rest (Logs)** | S3 SSE-KMS / CloudWatch encryption |

### 9.4 PII / Sensitive Data
- **Client keys stored in Redis**: Hashed (SHA-256) for IP/API key; user IDs pseudonymized
- **No PII in counters** — only opaque identifiers
- **Audit logs**: Client key hashed; full IP only in secure audit index (access-controlled)

### 9.5 Abuse Prevention
- **Login/Password Reset**: Fail-closed, strict limits (5/min), separate rule priority
- **API Key Abuse**: Per-key limits + global IP fallback
- **Distributed Attacks**: WAF at CloudFront (rate-based rules, IP reputation)
- **Token Bucket Burst**: Bounded by `burstCapacity` — prevents unlimited burst

### 9.6 Audit Logging
| Event | Logged Fields |
|-------|---------------|
| **Rule Created/Updated/Deleted** | `ruleId`, `tenantId`, `actor`, `oldValue`, `newValue`, `timestamp` |
| **Rate Limit Exceeded** | `clientKeyHash`, `ruleId`, `endpoint`, `limit`, `remaining`, `timestamp` |
| **Fail-Open Triggered** | `instanceId`, `reason`, `duration`, `timestamp` |
| **Config Propagation** | `ruleId`, `version`, `instancesUpdated`, `latencyMs` |

---

## 10. Observability & Operations

### 10.1 Metrics (Prometheus / CloudWatch)

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `rate_limiter_requests_total` | Counter | `result` (allowed/denied), `rule_id`, `tenant_id` | Total check-and-consume calls |
| `rate_limiter_latency_seconds` | Histogram | `rule_id`, `tenant_id` | End-to-end latency (library + Redis) |
| `rate_limiter_redis_latency_seconds` | Histogram | `operation` (lua_eval), `shard` | Redis round-trip latency |
| `rate_limiter_fail_open_total` | Counter | `reason` (redis_down, timeout), `tenant_id` | Fail-open activations |
| `rate_limiter_fail_closed_total` | Counter | `rule_id`, `tenant_id` | Fail-closed denials |
| `rate_limiter_rule_cache_age_seconds` | Gauge | `tenant_id` | Staleness of local rule cache |
| `rate_limiter_local_batch_usage` | Counter | `rule_id` | Local token batch consumption |
| `rate_limiter_hot_key_detected` | Counter | `client_key_hash`, `shard` | Alert on skewed distribution |

### 10.2 Logging (Structured JSON)
```json
{
  "timestamp": "2024-01-15T10:30:00.123Z",
  "level": "WARN",
  "logger": "rate_limiter",
  "trace_id": "abc123",
  "span_id": "def456",
  "event": "rate_limit_exceeded",
  "tenant_id": "acme-corp",
  "rule_id": "rl_login_endpoint",
  "client_key_hash": "sha256:...",
  "endpoint": "/api/v1/auth/login",
  "limit": 10,
  "window_seconds": 60,
  "algorithm": "TOKEN_BUCKET"
}
```

### 10.3 Distributed Tracing
- **Trace Context**: W3C TraceContext (`traceparent`, `tracestate`)
- **Spans**: 
  - `rate_limiter.check` (parent: HTTP server span)
  - `rate_limiter.redis.lua_eval` (child)
  - `rate_limiter.rule_match` (child)
- **Attributes**: `rule_id`, `client_key_hash`, `allowed`, `latency_ms`

### 10.4 Alerting Rules

| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `RateLimiterHighLatency` | p99 > 10ms for 5m | P1 | Check Redis CPU, hot keys, network |
| `RateLimiterFailOpen` | `fail_open_total` > 0 for 1m | P1 | Redis down? Check ElastiCache events |
| `RateLimiterFailClosed` | `fail_closed_total` > 100/min | P2 | Auth endpoint under attack? |
| `RateLimiterRuleStale` | `rule_cache_age` > 30s | P2 | etcd watch broken? Restart library |
| `RateLimiterHotKey` | One shard >80% CPU, others <20% | P2 | Enable local batching; consider reshard |
| `RateLimiterConfigPropagationDelay` | Rule update → all instances > 5s | P3 | Check EventBridge/Lambda propagator |

### 10.5 Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Redis OOM** | `used_memory` > `maxmemory` | 1. Check TTL working 2. Reduce `maxmemory-policy` 3. Scale cluster |
| **Rule Not Propagating** | `rule_cache_age` increasing | 1. Check etcd health 2. Check library watch connection 3. Restart affected tasks |
| **False Positives (Legitimate Traffic Blocked)** | Spike in `denied` for known clients | 1. Dry-run rule 2. Check rule priority 3. Adjust burst/rate |
| **Library Crash Loop** | ECS task restarting | 1. Check logs for panic 2. Verify Redis/etcd connectivity 3. Rollback config |

---

## 11. Trade-offs & Design Decisions

### 11.1 Key Design Decisions

| Decision | Rationale | Alternatives Rejected |
|----------|-----------|----------------------|
| **Token Bucket as default algorithm** | Allows controlled bursts (real-world traffic is bursty); O(1) memory; atomic Lua; used by Stripe, GitHub, Cloudflare | Sliding Window Log (exact but O(N) memory); Fixed Window (boundary burst); Leaky Bucket (adds latency) |
| **Redis for counters** | Sub-ms latency, atomic Lua, TTL, horizontal sharding, mature ecosystem | DynamoDB (higher latency, cost); In-memory (not distributed); Cassandra (higher latency, no Lua) |
| **etcd for rules + push (watch)** | Strong consistency, instant propagation (<1s), small data, Kubernetes-native | Polling (delayed, wasteful); DynamoDB Streams (complex); ConfigMap (no watch, no versioning) |
| **Fail-open by default** | Availability > strict enforcement; prevents cascade failure when Redis blips | Fail-closed (causes full outage if Redis down); Hybrid (complex) |
| **Library embedded (not sidecar service)** | Zero network hop (<1ms vs 2-5ms); shared fate; simpler deployment | Sidecar (extra hop, extra resource); Standalone gRPC service (latency, complexity) |
| **Consistent hashing for Redis sharding** | Minimal reshuffle on scale; uniform distribution; Redis Cluster native | Modulo (reshuffles all keys); Range-based (hot spots) |
| **Lua scripting for atomicity** | True atomicity, single RTT, no application-level locks | Redis MULTI/EXEC (not atomic for read-modify-write); Application locks (distributed lock overhead) |
| **Local token batching (optional)** | 10x fewer Redis calls for high-throughput rules | Always exact (higher Redis load); Always batched (accuracy loss) |

### 11.2 Alternatives Considered

| Alternative | Why Not Selected |
|-------------|------------------|
| **Sliding Window Log (Redis Sorted Set)** | Exact but stores timestamp per request → 100x memory at 100 req/min limit; slower (ZADD/ZREMRANGEBYSCORE) |
| **Fixed Window Counter** | Simple but allows 2x burst at window boundaries — unacceptable for auth endpoints |
| **DynamoDB for Counters** | 5-10ms latency vs <1ms Redis; no atomic Lua; cost at 1M rps ~$500/mo vs $100 for ElastiCache |
| **Standalone Rate Limiter Service (gRPC)** | Adds 2-5ms network hop per request; extra failure domain; connection pooling complexity |
| **Client-Side Rate Limiting Only** | Untrustworthy — clients can bypass; must have server-side enforcement |
| **API Gateway Native Rate Limiting (Kong/Envoy/AWS WAF)** | Limited algorithm flexibility; no dynamic rule push; hard to test; vendor lock-in |
| **Bloom Filter for Pre-Check** | False positives cause unnecessary Redis calls; adds complexity for marginal gain |

### 11.3 Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Redis Single-Threaded** | CPU bound at ~100K ops/sec per core | Use Redis 7.2+ threaded I/O; add shards; local batching |
| **Hot Key Skew** | Viral client overloads one shard | Per-instance local cache; client-tier isolation; alerting |
| **Rule Evaluation Overhead** | O(n) rule matching per request | Compile to decision tree; cache compiled matchers |
| **Fail-Open Window** | Brief period of no limiting during Redis outage | Short TTL on fail-open metric; alert immediately; fail-closed for auth |
| **Clock Skew** | Token refill calculation uses local clock | Use Redis server time (`TIME` command) for `now_ms` in Lua |
| **Memory Growth (Inactive Clients)** | 10M active → 2GB; but churn creates many keys | TTL auto-expiry; Redis `maxmemory-policy` allkeys-lru |

### 11.4 Future Improvements

| Improvement | Description | Effort |
|-------------|-------------|--------|
| **Adaptive Rate Limiting** | Adjust limits based on downstream latency/error rate | Medium |
| **Multi-Region Active-Active** | CRDT-based counter sync across regions | High |
| **ML-Based Abuse Detection** | Anomaly detection on request patterns | High |
| **GraphQL Cost-Based Limiting** | Limit by query complexity, not request count | Medium |
| **WebSocket/Stream Limiting** | Connection + message rate limits | Medium |
| **Cost-Aware Batching** | Dynamic batch size based on Redis latency | Low |
| **Rule Simulation UI** | Visualize rule impact before deploy | Low |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Token Bucket + Redis Lua** — Atomic, burst-tolerant, O(1) memory, industry-proven
2. **Embedded Library (not service)** — Eliminates network hop on hot path; <1ms overhead
3. **Push-Based Rule Propagation (etcd Watch)** — Sub-second config updates without polling
4. **Fail-Open Default + Fail-Closed for Auth** — Availability for general API; security for sensitive endpoints
5. **Consistent Hashing + Local Batching** — Horizontal scale to 1M rps; 10x Redis call reduction

### Biggest Technical Challenges
1. **Distributed Atomic Counters** — Solved by Redis Lua scripting (single-threaded Redis = linearizable per key)
2. **Hot Key Skew** — Viral clients concentrate load on one shard; mitigated by local batching + per-instance cache
3. **Rule Propagation Consistency** — Eventual consistency (1s) acceptable; push-based watch minimizes window
4. **Fail-Open Safety** — Prevents cascade failure but allows abuse during Redis outage; scoped to non-auth endpoints
5. **Latency Budget (10ms p99)** — Requires connection pooling, local batching, compiled rule matching, ARM/Graviton

### Key Trade-offs
| Sacrificed | Gained |
|------------|--------|
| **Exact Global Limit** (local batching allows ~batch_size error) | **10x Throughput** (fewer Redis calls) |
| **Strong Rule Consistency** (1s eventual) | **Availability** (no distributed lock per request) |
| **Strict Enforcement During Redis Outage** (fail-open) | **System Survival** (no cascade failure) |
| **Memory for Exact Sliding Window** (timestamps per request) | **O(1) Memory** (token bucket: 2 numbers/client) |

### Potential Follow-up Questions
1. **How would you handle multi-region active-active rate limiting?**
   - CRDT counters (G-Counter per region) + merge; or centralized Redis Global Datastore
2. **What if a single client generates 100K rps (hot key)?**
   - Per-instance local cache with async write-back; client-tier isolation; dedicated shard
3. **How do you prevent clock skew from breaking token refill?**
   - Use Redis `TIME` command in Lua for authoritative timestamp
4. **How would you implement sliding window counter atomically?**
   - Two keys (current + previous window) + Lua weighted calculation
5. **What changes for GraphQL cost-based rate limiting?**
   - Cost = query complexity (depth, fields); token bucket consumes variable cost; pre-flight analysis
6. **How do you test rate limiter correctness under concurrency?**
   - Chaos testing (Redis failover); load test with `vegeta`/`k6`; property-based testing of Lua script
7. **What if rule propagation is delayed (network partition)?**
   - Local cache TTL (10s) bounds staleness; alert on `rule_cache_age` > 30s; graceful degradation
8. **How do you handle rate limiting for WebSocket connections?**
   - Separate limiter: connection rate (per minute) + message rate (per second); different key space