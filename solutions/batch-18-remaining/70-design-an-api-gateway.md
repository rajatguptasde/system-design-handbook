# Design an API Gateway

## 1. Problem Understanding

**Problem Statement:**
Design a scalable, highly available API gateway that serves as the single entry point for all client traffic in a microservices architecture. The gateway must handle authentication, rate limiting, routing, request/response transformation, caching, observability, and cross-cutting concerns so that backend services remain thin and focused on business logic.

**Clarifying Questions:**
- How many concurrent clients and QPS are expected?
- What types of clients (web, mobile, third-party) and what authentication methods (JWT, OAuth2, mTLS, API keys)?
- Are there internal (service-to-service) and external (public) APIs with different requirements?
- What is the desired latency SLA for gateway processing?
- Must the gateway support WebSocket or SSE connections?
- Are there canary/blue-green deployment needs?

**Scope & Assumptions:**
- Primary focus on HTTP/HTTPS external API gateway
- Supports REST and gRPC protocols
- JWT-based authentication with optional OAuth2 integration
- Rate limiting per API key, consumer, and IP
- Request/response transformation and header manipulation
- Cache-aside pattern with configurable TTL
- Stateless gateway nodes for horizontal scaling
- Multi-region deployment with global load balancing

**Actors / User Roles:**
- **Client applications** (web browsers, mobile apps, third-party integrators) — send requests to the gateway
- **API consumers** — developers or systems using the public API, rate-limited by key/plan
- **Backend microservices** — receive forwarded requests after gateway processing
- **API administrators** — configure routes, policies, and authentication settings
- **Observability team** — consume metrics, logs, and traces from the gateway

## 2. Requirements

### Functional Requirements (FR)
- **FR1:** Route incoming requests to the correct backend service based on path, method, and host
- **FR2:** Authenticate clients using JWT, OAuth2, API keys, or mTLS
- **FR3:** Enforce per-consumer and per-IP rate limiting with configurable quotas
- **FR4:** Transform requests/responses (header manipulation, body mapping, protocol translation)
- **FR5:** Implement cache-aside: check cache before forwarding to backend, cache responses with TTL
- **FR6:** Emit metrics, logs, and tracing headers for observability
- **FR7:** Support canary and blue-green deployments via route weighting
- **FR8:** Provide health checks and readiness/liveness probes for gateway instances

### Non-Functional Requirements (NFR)
- **NFR1:** Latency < 20 ms per request (99th percentile) under normal load
- **NFR2:** Availability ≥ 99.95% — gateway must not be a single point of failure
- **NFR3:** Horizontal scalability to handle 50,000+ QPS across multiple regions
- **NFR4:** Rate limiting accuracy within ±5% of configured quota
- **NFR5:** Cache hit ratio ≥ 60% for stable workloads
- **NFR6:** Configuration changes propagate to all gateway nodes within 5 seconds
- **NFR7:** TLS 1.3 termination at the gateway; internal service communication may use mTLS

### Out of Scope
- Protocol translation beyond HTTP/HTTPS and gRPC
- GraphQL request validation or schema enforcement
- WebSocket connection management (beyond basic upgrade handling)
- Business logic or domain-specific validation
- Database management for backend services

## 3. Capacity Estimation

| Metric | Estimate | Derivation |
|--------|----------|------------|
| **Concurrent clients** | 10M | 5M mobile users + 5M web sessions |
| **Peak QPS** | 50,000 | 10K sustained + 5× burst factor for flash sales |
| **Average latency** | 15 ms | Target 99th percentile including cache lookups |
| **Request distribution** | 70% read / 30% write | Typical API workload ratio |
| **Routes** | 500+ | Versioned and namespaced APIs |
| **API keys/consumers** | 100K | Third-party and internal applications |
| **Cache size** | 10M entries | Working set of frequent responses |
| **Storage for policies** | 1 GB | Route definitions, rate limit configs in etcd |
| **Bandwidth (egress)** | 500 GB/day | 50K QPS × avg 2 KB response × 86,400 s |

### Key Observations
- The gateway sits on every request path, so its per-request cost multiplies across all traffic
- A 99.9% available gateway in front of 99.9% available services yields ~99.8% end-to-end availability; target ≥ 99.95% for the gateway fleet
- Rate limiting must be fast (Redis/Lua) to avoid becoming the latency bottleneck
- Cache hit ratio directly reduces backend load; prioritize caching stable, read-heavy endpoints

## 4. API Design

### Primary Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET /` | Root health check |
| `GET /v1/users` | List users (versioned route) |
| `GET /v1/users/{id}` | Get user by ID |
| `POST /v1/auth/login` | Authenticate and issue JWT |
| `POST /v1/auth/refresh` | Refresh expired JWT |
| `DELETE /v1/sessions/{token}` | Invalidate session |

### Request / Response

**Example: Protected user request**
```
Request:
  GET /v1/users/123
  Authorization: Bearer <jwt>
  X-Correlation-ID: <uuid>

Response (200):
  {
    "id": "123",
    "name": "John Doe",
    "email": "john@example.com",
    "avatar": "https://cdn.example.com/avatar.jpg"
  }

Response (401):
  {
    "error": "invalid_token",
    "code": "AUTH_INVALID_TOKEN"
  }

Response (429):
  {
    "error": "rate_limit_exceeded",
    "retry_after": 60,
    "limit": "100/minute",
    "consumer_id": "cns_abc123"
  }
```

### Authentication / Authorization
- **JWT verification:** Gateway caches the public key (RSA/EC) and verifies signature locally; no remote call needed
- **Token expiry:** Short-lived access tokens (15 min) with refresh tokens (30 days)
- **OAuth2 / OpenID Connect:** Delegated to an auth service (e.g., Auth0, Keycloak) for login flows; gateway validates issued JWTs
- **API keys:** HMAC-signed keys for server-to-server; verified via lookup in Redis or DynamoDB
- **mTLS:** Optional mutual TLS for internal service-to-service calls behind the gateway

### Pagination / Filtering
- Standard `?page=&size=` query parameters
- Optional `?sort=&dir=` and field-level `?filter=`
- Gateway does not execute filtering; it passes through to the backend

### Idempotency
- Clients can provide `Idempotency-Key` header for POST/PUT operations
- Gateway stores key→service response mapping for 24h (in Redis) to replay safely

### Error Handling
| Code | Meaning |
|------|---------|
| 400 | Bad request — validation failure |
| 401 | Unauthorized — missing/invalid token |
| 403 | Forbidden — authenticated but not authorized |
| 429 | Too many requests — rate limit exceeded |
| 502 | Bad gateway — upstream service error |
| 503 | Service unavailable — gateway undergoing maintenance |

## 5. Data Model & Database Design

### Core Entities

| Entity | Fields | Store |
|--------|--------|-------|
| **Route** | `id`, `path`, `method`, `service_url`, `weight`, `auth_type`, `cache_ttl`, `is_active` | etcd/Consul (strongly consistent KV store) |
| **Policy** | `id`, `type` (rate_limit, auth, cache), `value`, `consumer_scope`, `valid_from`, `valid_until` | etcd/Consul |
| **Consumer** | `id`, `name`, `api_key_hash`, `rate_limit`, `created_at`, `status` | PostgreSQL |
| **Certificate** | `id`, `domain`, `pem`, `private_key`, `expires_at`, `auto_renew` | S3 (pem files) + Redis cache |
| **Metric** | `id`, `name`, `unit`, `tags`, `collected_at`, `value` | PostgreSQL + CloudWatch |

### Store Justification

| Store | Why |
|-------|-----|
| **etcd/Consul** | Strongly consistent, leader-based replication, < 100 ms reads, ideal for configuration and service discovery; small, frequently updated keys (routes, policies) |
| **Redis** | Sub-millisecond latency for cache, rate limit counters, and session data; supports TTL and Lua scripts for atomic operations; distributed across nodes |
| **PostgreSQL** | Durable storage for consumer profiles, API key mappings, and long-term metric aggregation; ACID guarantees for key management |
| **S3** | Durable storage for TLS certificates and keys; lifecycle policies for rotation; served via CloudFront for fast distribution |

### Indexing Strategy
- **Route table:** Primary key on `id`; secondary index on `(path, method)` for lookup during request routing
- **Consumer table:** Index on `api_key_hash` for O(1) authentication lookup; partial index on `status = 'active'`
- **Rate limit counters (Redis):** Key format `rl:{consumer_id}:{window}` with atomic INCR/EXPIRE via Lua scripts

### Partitioning / Sharding
- **Routes/Policies:** etcd/Consul uses Raft; partition by cluster per region; global config replicated via federation
- **Rate limit counters:** Hash-based sharding across Redis nodes; key prefix `{consumer_id % num_shards}` to distribute load
- **Consumers:** PostgreSQL partitioned by `created_at` or hash-sharded across read replicas

## 6. High-Level Architecture

```mermaid
graph TB
    %% Clients
    C1[Web Client] -->|HTTPS| LB1[DNS / Route 53]
    C2[Mobile App] -->|HTTPS| LB2[DNS / Route 53]
    
    %% Global load balancing
    LB1 -->|gRPC/H2| GW[API Gateway Fleet]
    LB2 -->|gRPC/H2| GW
    
    %% Gateway instances
    GW -->|Route: /v1/*| US[User Service]
    GW -->|Route: /v2/*| OS[Order Service]
    GW -->|Route: /search/*| SS[Search Service]
    GW -->|Route: /ws/*| WS[WebSocket Service]
    
    %% Cross-cutting dependencies
    GW -->|Auth check| Auth[Auth Service / JWT Cache]
    GW -->|Rate limits| RL[Redis Rate Limiter]
    GW -->|Cache lookup| Cache[(Response Cache - Redis)]
    GW -->|Metrics| MW[CloudWatch / Prometheus]
    GW -->|Tracing| XR[X-Ray / OpenTelemetry]
    
    %% Data stores
    Cache -->|Read/Write| Redis[(Redis Cluster)]
    GW -->|Persist| PostgreSQL[(PostgreSQL)]
    GW -->|Config| etcd[(etcd Cluster)]
    GW -->|Certificates| S3[(S3 / CloudFront)]
    
    %% Observability
    GW -->|Logs| ELK[(ELK Stack)]
    GW -->|Metrics| Prom[(Prometheus)]
    GW -->|Traces| OTel[OpenTelemetry]
```

### Component Responsibilities
- **API Gateway Fleet (stateless):** TLS termination, JWT verification, routing, rate limiting, caching, request/response transformation, metrics/trace propagation
- **Auth Service:** Token issuance, revocation list, OAuth2 flows; provides public keys to gateway via JWKS endpoint
- **Redis Cluster:** Cache storage + rate limit counters; partitioned across availability zones
- **etcd/Consul:** Distributed configuration store for routes, policies, and service metadata
- **Backend Services:** Business logic, domain-specific validation, persistence

### Communication Patterns
- **Synchronous:** All client requests flow through gateway → backend (request-response)
- **Asynchronous:** Gateway publishes events to Kafka for audit logging, rate limit violations, and metrics
- **Health checks:** Each gateway instance registers with Route 53 health checks; unhealthy instances are drained

## 7. Deep Dives & Critical Workflows

### Core Workflow: Authenticated Request

```mermaid
flowchart TB
    %% AWS-specific diagram
    Client[Client] -->|HTTPS| Route53[Route 53]
    Route53 --> CloudFront[CloudFront CDN]
    CloudFront --> ALB[Application Load Balancer]
    ALB --> APIGW[API Gateway]
    APIGW --> Lambda[Lambda Functions]
    APIGW --> Cognito[Cognito User Pool]
    Lambda --> ElastiCache[(ElastiCache Redis)]
    Lambda --> DynamoDB[(DynamoDB)]
    Lambda --> SQS[SQS Queue]
    SQS --> LambdaWorker[Lambda Workers]
    Lambda --> S3[(S3)]
    Lambda --> EventBridge[EventBridge]
    EventBridge --> StepFn[Step Functions]
    Lambda --> CloudWatch[CloudWatch Metrics]
    Lambda --> XRay[X-Ray Tracing]
    
    %% Fail open/closed notes
    style Client fill:#e1f5fe,stroke:#01579b
    style Route53 fill:#e1f5fe,stroke:#01579b
    style CloudFront fill:#e1f5fe,stroke:#01579b
    style ALB fill:#e1f5fe,stroke:#01579b
    style APIGW fill:#fff3e0,stroke:#ef6c00
    style Lambda fill:#e8f5e9,stroke:#2e7d32
    style Cognito fill:#e8f5e9,stroke:#2e7d32
    style ElastiCache fill:#e8f5e9,stroke:#2e7d32
    style DynamoDB fill:#e8f5e9,stroke:#2e7d32
    style SQS fill:#e8f5e9,stroke:#2e7d32
    style LambdaWorker fill:#e8f5e9,stroke:#2e7d32
    style S3 fill:#e8f5e9,stroke:#2e7d32
    style EventBridge fill:#e8f5e9,stroke:#2e7d32
    style StepFn fill:#e8f5e9,stroke:#2e7d32
    style CloudWatch fill:#e8f5e9,stroke:#2e7d32
    style XRay fill:#e8f5e9,stroke:#2e7d32
```

#### Step-by-Step
1. **TLS termination:** Client connection is decrypted; TLS 1.3 provides forward secrecy
2. **JWT verification:** Gateway extracts token from `Authorization: Bearer` header; verifies signature using cached JWKS public key; validates `exp`, `nbf`, `iss` claims; no network round-trip if key is cached (refresh every 1h)
3. **Rate limit check:** Lua script in Redis atomically increments counter for `{consumer_id}:{window}` with TTL; returns `ALLOW` or `OVER_QUOTA`; per-API-key and per-IP limits configurable
4. **Cache lookup:** Key format `cache:{path}:{normalized_params}`; if hit, response is served directly from Redis with minimal serialization
5. **Backend forward:** If cache miss, gateway forwards request to appropriate backend service via internal DNS or service mesh; adds `X-Forwarded-For`, `X-Request-ID` headers
6. **Cache write:** Backend response is cached with configured TTL; cache key includes query params for idempotent GETs
7. **Trace propagation:** `X-Request-ID` and `X-B3-TraceId` headers passed end-to-end; gateway records its own span in OpenTelemetry

### Concurrency Handling
- Gateway instances are stateless; no in-process session storage
- Rate limit counters use Redis with atomic Lua scripts — no race conditions
- Cache reads/writes are idempotent; cache-aside pattern avoids double-write issues
- Configuration reloads via etcd Raft consensus — consistent across fleet

### Consistency Model
- **JWT verification:** Stateless; token validity is self-contained. Revocation requires short-lived token expiry + refresh token rotation, or a pushed revocation list to gateway nodes.
- **Rate limits:** Eventually consistent per-window; counter may be slightly over/under quota during window boundaries, but accuracy improves with smaller windows (e.g., 1-min vs 1-day)
- **Cache:** Read-through/write-through with TTL; stale entries expire and are refreshed on next request

### Caching Strategy
- **Placement:** Gateway-side Redis; close to gateway instances (same VPC/availability zone)
- **Strategy:** Cache-aside (check-through) — gateway checks cache, falls back to backend, then writes response
- **TTL:** Configurable per route; read-heavy endpoints get longer TTL (e.g., 30 min to 24h); write-heavy or personalized endpoints get short TTL (e.g., 10–30 s) or no cache
- **Invalidation:** Time-based TTL only; no active invalidation. Personalized responses are excluded from caching via `Cache-Control: no-store` headers
- **Warm-up:** Frequently accessed routes pre-populated during deployment or via warm-up scripts

### Failure Scenarios
| Failure | Effect | Mitigation |
|---------|--------|------------|
| **Gateway instance crash** | Requests routed to other healthy instances | Fleet of ≥3 instances per zone; load balancer health checks |
| **Redis unavailability** | Rate limit checks bypassed (fail-open) or cached responses served from stale cache | Fail-open for rate limiting (temporary lack of limits is preferable to outage); cache miss → forward to backend |
| **etcd partition** | Configuration changes halted; existing routes still valid if already loaded | Routes cached in gateway memory; only new deployments affected |
| **JWT key rotation delay** | Previously valid tokens rejected during transition | Overlap old/new keys for 24h; gateway caches JWKS with TTL |
| **Cache stampede** | Thundering herd on cache miss for hot key | Randomized TTL jitter; maximum TTL cap; backend can handle burst |

### Bottleneck Analysis
- **TLS handshake:** Offloaded to gateway; hardware acceleration (AES-NI, TLS offload cards)
- **JWT verification:** Local CPU operation; < 1 ms with cached keys
- **Redis latency:** Network RTT ~0.5 ms in same VPC; use connection pooling and keep-alive
- **Route lookup:** etcd Raft read < 10 ms; cached in gateway memory after first lookup
- **Overall target:** < 20 ms 99th percentile; each component budgeted ≤ 5 ms

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
- **Gateway fleet:** Add/remove instances behind ALB; autoscale on CPU, memory, or QPS metrics
- **Redis cluster:** Scale-out with cluster mode; add shards to increase counter capacity
- **etcd:** Scale by adding members; Raft group size ≤ 5 for performance; use federation for cross-region config
- **PostgreSQL:** Read replicas for metric queries; connection pooling via PgBouncer

### Load Balancing
- **DNS level:** Route 53 latency-based + health checks per region
- **L4/L7 ALB:** Distributes traffic across gateway instances per AZ; sticky sessions not required (stateless)
- **Gateway-to-backend:** Internal service mesh (Envoy/Istio) or DNS round-robin per service

### Fault Tolerance
- **Gateway redundancy:** Minimum 3 instances per AZ; AZ failure → traffic rerouted to other AZs
- **Redis redundancy:** Cluster mode with replica nodes; failover via Redis Sentinel or Cluster meet
- **etcd redundancy:** Odd number of members (3 or 5); Raft majority required for writes
- **Circuit breaker:** Gateway wraps backend calls; if error rate > threshold, short-circuit and return 503 with retry-after

### Availability & Disaster Recovery
- **RTO:** < 5 minutes (gateway fleet restart + config propagation)
- **RPO:** < 1 minute (rate limit counters may lose ~1 minute of granularity; acceptable)
- **Multi-region:** Global ALB + Route 53 geolocation routing; each region has independent gateway fleet + Redis cluster
- **Backup:** etcd snapshots stored in S3 every 4 hours; PostgreSQL WAL archiving

### Performance Optimization
- **Connection pooling:** HTTP keep-alive to backend services; connection reuse across requests
- **Batch metric emission:** Export metrics every 10s via OpenTelemetry collector; avoid per-request overhead
- **Header minimization:** Only essential forwarded headers; reduce per-request processing
- **Edge caching:** CloudFront in front of gateway for static assets and cacheable API responses

## 9. Security & Data Protection

### Authentication
- **JWT:** Signed with RS256 or ES256; gateway verifies signature with cached JWKS; no secret sharing needed
- **API keys:** HMAC-SHA256; gateway looks up hash in Redis; key rotation via consumer update API
- **OAuth2:** Authorization code flow for web; PKCE for mobile/native apps; tokens validated as JWTs
- **mTLS:** Optional for internal traffic; client certificates issued via internal PKI

### Authorization
- **RBAC:** Each consumer assigned roles; gateway checks role-permission mapping (stored in etcd)
- **Scope-based:** API keys scoped to specific services or paths (e.g., `key: /v1/users/read`)
- **Resource-level:** Backend services enforce fine-grained auth; gateway passes principal identity via headers

### Data Encryption
- **In transit:** TLS 1.3 everywhere; TLS termination at gateway; internal service communication may use mTLS
- **At rest:** Redis data encrypted at rest (AES-256); PostgreSQL with Transparent Data Encryption; S3 with SSE-S3 or SSE-KMS

### PII / Sensitive Data
- **Data minimization:** Gateway does not store raw PII; only retains `consumer_id` and rate limit counters
- **Masking:** Sensitive response fields (e.g., passwords, SSNs) stripped or redacted before caching
- **Retention:** Rate limit counters have TTL; cached responses respect `Cache-Control` max-age and `no-store`

### Abuse Prevention
- **Rate limiting:** Per-consumer, per-IP, and global caps; burst allowance of 2× quota for 5 s
- **Challenge CAPTCHA:** Optional for suspicious patterns (integrated via external service)
- **IP blocking:** Manual or automated (rate of failed auth attempts > threshold → temporary block)
- **Request size limits:** Max 10 MB body; larger requests rejected at gateway

### Audit Logging
- **Structured logs:** Every request logged with `request_id`, `consumer_id`, `path`, `method`, `status`, `latency`, `ip`
- **Sensitive redaction:** JWT tokens, API keys, PII masked in log output
- **Retention:** 30 days in ELK; archived to S3 for 1 year
- **Integrity:** Logs signed with gateway fleet key; tamper-evident via append-only S3 bucket

## 10. Observability & Operations

### Metrics (Prometheus format)
| Metric | Type | Description |
|--------|------|-------------|
| `gateway_requests_total` | Counter | Total requests by method, path, status |
| `gateway_request_latency_ms` | Histogram | Request latency by percentile |
| `gateway_rate_limit_denied_total` | Counter | Number of denied requests by consumer/IP |
| `gateway_cache_hits_total` | Counter | Cache hit count by route |
| `gateway_cache_misses_total` | Counter | Cache miss count by route |
| `gateway_jwt_verifications_total` | Counter | Successful verifications; failed separately |
| `gateway_open_connections` | Gauge | Active TLS connections per instance |
| `gateway_cpu_utilization` | Gauge | CPU % per instance (autoscale trigger) |

### Logging
- **Structured JSON logs:** Emitted to stdout → collected by Fluent Bit → Elasticsearch
- **Correlation ID:** `X-Request-ID` propagated in every header; used to trace across services
- **Log fields:** `timestamp`, `level`, `service`, `instance_id`, `request_id`, `consumer_id`, `path`, `method`, `status`, `latency_ms`

### Distributed Tracing
- **OpenTelemetry:** Gateway instruments each major step (TLS, auth, rate limit, cache, backend) as a span
- **Trace context:** `X-B3-TraceId`, `X-B3-SpanId`, `X-Request-ID` propagated from client or generated at gateway
- **Backend integration:** Backend services continue the trace; gateway adds `gateway.` prefix to span names

### Alerting
| Alert | Condition | Severity |
|-------|-----------|----------|
| High latency | p99 latency > 100 ms for 5 min | critical |
| Rate limit errors | `gateway_rate_limit_denied_total` > 1000/min | warning |
| Cache hit ratio drop | Hit ratio < 40% for 10 min | warning |
| Gateway errors | 5xx rate > 5% for 2 min | critical |
| Redis latency | Avg RTT > 5 ms for 3 min | warning |
| Config drift | etcd version differs across fleet | info |

### Operational Recovery
- **Deploy drain:** New instances launched before old ones terminated; draining timeout 30 s
- **Rollback:** etcd revision-based rollout; previous route/policy config restored in < 5 s
- **Incident runbook:** Step-by-step for (1) Redis failover, (2) gateway config rollback, (3) certificate rotation, (4) rate limit quota adjustment

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| **Stateless gateway fleet** | Enables horizontal scaling; no session affinity needed; simplifies deployments. Trade-off: rate limit counters and cache must be distributed (Redis). |
| **JWT local verification** | Avoids remote auth service round-trip on every request; latency critical for every-request path. Trade-off: revocation window = token TTL (15 min); mitigated with short tokens + refresh. |
| **Redis-backed rate limiting** | Sub-millisecond counter updates; atomic Lua scripts ensure accuracy. Trade-off: Redis becomes a critical dependency; fail-open policy chosen over fail-closed. |
| **Cache-aside with TTL** | Simple, bounded cache growth; no complex invalidation logic. Trade-off: stale data possible within TTL; acceptable for read-heavy, non-personalized endpoints. |
| **Multi-region deployment with global ALB** | Improves latency for global clients; provides disaster recovery. Trade-off: configuration replication latency (~5 s); use etcd federation for config sync. |

### Alternatives Considered
| Alternative | Why Rejected |
|-------------|--------------|
| **Stateful gateway with local rate limits** | Does not scale; requires session affinity; complex deployments; abandoned. |
| **Remote auth service call per request** | Adds 5–50 ms latency per request; unacceptable for every-request path; rejected. |
| **Token introspection endpoint** | Additional network hop; stateful on auth server; only used for opaque tokens, not JWTs. |
| **No caching** | Shifts all load to backend services; does not scale to 50K+ QPS; rejected for read-heavy workloads. |
| **API keys only (no JWT)** | Simpler but loses statelessness; key storage and rotation become operational burden; rejected for multi-tenant public API. |

### Bottlenecks & Limitations
- **Gateway latency floor:** ~5 ms minimum (TLS + JWT + Redis check); cannot eliminate without removing features
- **Rate limit granularity:** Per-window counters; sub-window bursts possible; acceptable for API use cases
- **Cache staleness:** Data reflected within TTL; not suitable for real-time personalized data
- **Single point of failure risk:** Gateway fleet must have ≥3 instances across AZs; single AZ failure tolerated but not multi-AZ outage without global DNS failover

### Future Improvements
- **Request/response schema validation** using JSON Schema at the gateway (delegated to specialized validator if needed)
- **GraphQL gateway** support for introspection and field-level caching
- **AI/ML-based anomaly detection** for abuse patterns (integrate with CloudWatch Anomaly Detection)
- **Per-consumer quota bursting** for premium tiers (dynamic rate limit adjustment via feature flag)
- **WebSocket upgrade handling** with session sticky load balancing for real-time APIs

---

## Interview Summary

**Core Architectural Decisions:**
1. **Stateless gateway fleet** with Redis for distributed rate limiting and cache — enables horizontal scaling across zones and regions without session affinity.
2. **JWT local verification** with cached JWKS — eliminates remote round-trip latency on every request; revocation handled via short token TTL (15 min) + refresh token rotation.
3. **Cache-aside pattern in Redis** — reduces backend load for read-heavy endpoints; TTL-driven expiration avoids complex invalidation.
4. **Fail-open rate limiting** during dependency failures — a brief period without rate limits is preferable to a full gateway outage; authentication always fails closed.
5. **Multi-region deployment with global ALB + Route 53** — improves latency for global clients and provides disaster recovery.

**Biggest Technical Challenges:**
- Balancing latency vs. feature richness — every added check (auth, rate limit, cache) adds milliseconds that multiply across 50K+ QPS.
- Choosing the right consistency model for rate limit counters — eventual consistency acceptable; must avoid false positives/negatives that degrade user experience.
- Managing configuration propagation across global fleet — etcd federation provides consistency but introduces ~5 s lag during deployments.

**Key Trade-offs:**
- Shorter JWT TTL improves security (shorter revocation window) but increases refresh frequency and auth server load.
- Aggressive caching improves backend scalability but risks serving stale data; TTL must be tuned per endpoint.
- Fail-open vs. fail-closed for rate limiting during outages — industry practice favors fail-open for availability, fail-closed for security.

**Potential Follow-up Questions:**
- How do you handle token revocation if a JWT is compromised?
- What happens to rate limiting when Redis experiences a partition?
- How do you perform zero-downtime gateway version upgrades?
- Can the gateway handle WebSocket upgrades and long-lived connections?
- What is the process for adding a new route without downtime?