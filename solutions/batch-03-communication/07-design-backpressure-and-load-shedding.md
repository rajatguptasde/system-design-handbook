# System Design: Backpressure and Load Shedding

## 1. Problem Understanding

### Problem Statement
Design a comprehensive backpressure and load shedding system that protects services from overload by:
- Detecting when downstream dependencies or the service itself cannot keep up with incoming request rates
- Applying bounded buffers with explicit policies (block, shed, drop) when capacity is exceeded
- Propagating backpressure signals upstream to slow down producers before queues grow unbounded
- Shedding load intelligently based on priority, latency budgets, and business criticality
- Integrating with observability to alert on overload trends and enable autoscaling

This is a **cross-cutting infrastructure pattern** used by API gateways, service meshes, message queues, and individual services to prevent cascading failures.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| Is this a library embedded in services or a standalone proxy/gateway? | **Library-first** with optional sidecar deployment; both patterns supported |
| What protocols must be supported? | HTTP/1.1, HTTP/2, gRPC, WebSocket; async message consumers (Kafka, SQS, RabbitMQ) |
| Who configures policies? | Platform team defines defaults; service owners override per-endpoint via config store |
| What is the target scale? | 100K–1M RPS per service; sub-millisecond decision latency |
| Must it work across service boundaries? | Yes — propagate signals via headers (HTTP), metadata (gRPC), or consumer lag (queues) |
| What shedding granularity? | Per-request (priority, deadline), per-client (fair queuing), per-endpoint (cost) |

### Scope & Assumptions
| In Scope | Out of Scope |
|----------|--------------|
| Backpressure library (Go, Java, Rust, Node.js) | Custom queue implementation (use Kafka/SQS/RabbitMQ) |
| Load shedding policies (priority, deadline, cost-based) | Autoscaling controller (integrates with K8s HPA/KEDA) |
| Signal propagation (headers, gRPC metadata, consumer lag) | Circuit breaker (complementary pattern, separate library) |
| Metrics export (Prometheus, CloudWatch, Datadog) | Rate limiting (preemptive; separate but related pattern) |
| Dead letter queue integration | Request transformation/routing (API gateway concern) |

**Assumptions:**
- Services run in Kubernetes (EKS/ECS) or VMs with sidecar support
- Shared config store (etcd/Consul/Parameter Store) for dynamic policy updates
- Observability stack: Prometheus + Grafana + OpenTelemetry + CloudWatch/X-Ray
- Request latency budget: P99 < 500ms for user-facing, < 5s for async

### Actors / User Roles
| Actor | Interaction |
|-------|-------------|
| **Service Developer** | Imports library, annotates endpoints with priority/cost, configures shedding rules |
| **Platform Engineer** | Deploys sidecars, manages config store, defines global defaults, tunes autoscaling |
| **SRE/On-call** | Receives alerts on shed rate, queue lag, circuit open; investigates via dashboards |
| **Client Applications** | Receives 429/503 with `Retry-After`, respects backoff, implements idempotency keys |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | **Bounded buffers** — Every internal queue/channel has a configurable max size derived from latency budget | P0 |
| FR-2 | **Shed policies** — Support: reject (429/503), drop oldest, drop newest, drop lowest-priority, probabilistic shed | P0 |
| FR-3 | **Priority-aware shedding** — Requests carry priority (critical/high/normal/low); shed low-priority first | P0 |
| FR-4 | **Deadline-aware shedding** — Track request arrival time; drop requests whose deadline has passed before processing | P0 |
| FR-5 | **Signal propagation** — Emit `Backpressure` header (HTTP), `grpc-backpressure` metadata, or consumer lag metric | P0 |
| FR-6 | **Per-endpoint configuration** — Cost, priority, max concurrency, queue depth, shed threshold via config store | P0 |
| FR-7 | **Fair queuing per client** — Token bucket per client/tenant to prevent noisy neighbors | P1 |
| FR-8 | **Graceful degradation** — Return cached/stale data, default responses, or empty results when shedding | P1 |
| FR-9 | **Dead letter queue** — Failed/expired requests routed to DLQ with context for replay/debugging | P1 |
| FR-10 | **Dynamic policy updates** — Reload shedding rules without restart (config store watcher) | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR-1 | **Decision latency** | < 100µs per request (in-process), < 1ms (sidecar) |
| NFR-2 | **Throughput** | 1M RPS per service instance (library), 100K RPS (sidecar) |
| NFR-3 | **Availability** | 99.99% (shedding decisions must not crash the process) |
| NFR-4 | **Consistency** | Eventual for config propagation (< 5s); strong for in-process state |
| NFR-5 | **Observability** | Metrics exported within 10s; alerts fire within 30s of sustained overload |
| NFR-6 | **Memory overhead** | < 50MB per instance for library; < 200MB for sidecar |
| NFR-7 | **Fail-open safety** | If config store unreachable, use last known good config; never crash |

### Out of Scope
- Building a message broker (use Kafka/SQS/RabbitMQ)
- Circuit breaker implementation (use separate library; integrates via shared metrics)
- Autoscaling controller (export metrics for KEDA/HPA to consume)
- Request routing/transformation (API gateway responsibility)
- Distributed tracing implementation (export spans; use OpenTelemetry)

---

## 3. Capacity Estimation

### Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Peak RPS per service | 500,000 | Large microservice (e.g., feed, search, checkout) |
| Average RPS | 100,000 | 5:1 peak-to-average ratio |
| Concurrent in-flight requests | 50,000 | At 200ms avg latency: 100K RPS × 0.2s = 20K; burst to 50K |
| Request size (avg) | 2 KB | JSON payload + headers |
| Response size (avg) | 5 KB | Typical API response |

### Latency Budgets & Queue Sizing
**Core Principle (from grokking-system-design/backpressure.md):** *Derive queue bound from latency budget, not available memory.*

| Endpoint Type | Latency Budget (P99) | Drain Rate (RPS) | Max Queue Depth | Max Wait Time |
|---------------|---------------------|------------------|-----------------|---------------|
| User-facing (checkout, search) | 500 ms | 10,000 | 5,000 | 500 ms |
| High-priority async (payment webhook) | 2 s | 5,000 | 10,000 | 2 s |
| Normal async (analytics, logging) | 30 s | 50,000 | 1,500,000 | 30 s |
| Low-priority bulk (export, sync) | 5 min | 1,000 | 300,000 | 5 min |

**Queue Depth Formula:** `max_queue = drain_rate × latency_budget`

Example: Checkout at 10K RPS drain, 500ms budget → 5,000 max queue. At 12K RPS arrival, queue fills in 2.5s; after that, every request waits >500ms → shed.

### Storage Estimation
| Data Type | Daily Volume | Retention | Total Storage |
|-----------|--------------|-----------|---------------|
| Shed events (metrics) | 10M events/day | 30 days | ~3 GB (compressed) |
| DLQ messages | 100K messages/day | 7 days | ~500 MB |
| Config snapshots | 1K/day | 90 days | ~10 MB |
| Trace spans (sampled 1%) | 5M spans/day | 7 days | ~2 GB |

### Bandwidth Estimation
- **Ingress (metrics export):** 10M events/day × 500 bytes ≈ 5 GB/day ≈ 0.5 Mbps avg
- **Egress (config sync):** Negligible (< 1 KB per instance per 5s poll)

### Key Observations
1. **Queue depth is small for user-facing endpoints** (5K items) — memory is not the constraint; latency budget is
2. **Shed decision must be sub-millisecond** — cannot afford Redis round-trip for every request; use in-process state with periodic sync
3. **Priority inversion risk** — High-priority requests queued behind low-priority must be prevented (priority lanes)
4. **Retry amplification** — Client retries add 2-3x load; `Retry-After` and retry budgets essential
5. **Observability drives autoscaling** — Export `queue_depth`, `shed_rate`, `consumer_lag` for KEDA/HPA

---

## 4. API Design

### Library Interface (Go Example)
```go
// BackpressureConfig defines per-endpoint behavior
type BackpressureConfig struct {
    Endpoint        string        // e.g., "/api/v1/checkout"
    Priority        Priority      // Critical, High, Normal, Low
    Cost            int           // Relative compute cost (1-100)
    MaxConcurrency  int           // Max in-flight requests
    QueueDepth      int           // Derived from latency budget
    ShedPolicy      ShedPolicy    // Reject, DropOldest, DropNewest, DropLowestPriority, Probabilistic
    LatencyBudget   time.Duration // P99 target
    Fallback        FallbackFunc  // Optional: return cached/stale/default
    RetryAfter      time.Duration // For 429/503 responses
}

// Priority levels for shedding order
type Priority int
const (
    PriorityCritical Priority = iota // Never shed (payments, auth)
    PriorityHigh                      // Shed last (user-facing reads)
    PriorityNormal                    // Default
    PriorityLow                       // Shed first (analytics, bulk)
)

// ShedPolicy defines behavior when queue is full
type ShedPolicy int
const (
    ShedReject ShedPolicy = iota      // Return 429/503 immediately
    ShedDropOldest                    // Drop oldest queued request
    ShedDropNewest                    // Drop newest (incoming) request
    ShedDropLowestPriority            // Drop lowest priority in queue
    ShedProbabilistic                 // Drop with probability = queue_fill_ratio
)

// ApplyBackpressure is the core middleware/handler wrapper
func ApplyBackpressure(cfg BackpressureConfig, next http.Handler) http.Handler

// ShedDecision represents the outcome
type ShedDecision struct {
    Allowed      bool
    Reason       string          // "ok", "queue_full", "deadline_exceeded", "priority_shed"
    RetryAfter   time.Duration   // When client should retry
    QueueDepth   int             // Current queue depth
    WaitTimeEst  time.Duration   // Estimated wait if queued
}

// Metrics endpoint for Prometheus scraping
func MetricsHandler() http.Handler

// Health check including backpressure state
func HealthHandler() http.Handler
```

### gRPC Service Definition (for Sidecar/Proxy Mode)
```protobuf
service Backpressure {
  // Check if request should be allowed (called by sidecar/proxy)
  rpc Check(CheckRequest) returns (CheckResponse);
  
  // Report completion (success/failure/latency) for adaptive policies
  rpc Report(ReportRequest) returns (ReportResponse);
  
  // Stream config updates
  rpc WatchConfig(WatchRequest) returns (stream ConfigUpdate);
}

message CheckRequest {
  string endpoint = 1;
  string client_id = 2;
  Priority priority = 3;
  int32 cost = 4;
  google.protobuf.Timestamp deadline = 5;  // Absolute deadline
  map<string, string> metadata = 6;
}

message CheckResponse {
  bool allowed = 1;
  ShedReason reason = 2;
  int64 retry_after_ms = 3;
  int32 queue_depth = 4;
  int64 estimated_wait_ms = 5;
  FallbackAction fallback = 6;  // NONE, CACHED, DEFAULT, EMPTY
}

enum ShedReason {
  SHED_REASON_UNSPECIFIED = 0;
  SHED_REASON_OK = 1;
  SHED_REASON_QUEUE_FULL = 2;
  SHED_REASON_DEADLINE_EXCEEDED = 3;
  SHED_REASON_PRIORITY_SHED = 4;
  SHED_REASON_PROBABILISTIC = 5;
  SHED_REASON_CIRCUIT_OPEN = 6;  // Integrated circuit breaker
}
```

### HTTP Response Headers (when shedding)
| Header | Value | Purpose |
|--------|-------|---------|
| `Retry-After` | Seconds until retry allowed | Standard HTTP retry signal |
| `X-Backpressure-Reason` | `queue_full`, `deadline_exceeded`, `priority_shed` | Debugging |
| `X-Queue-Depth` | Current queue depth | Client observability |
| `X-Estimated-Wait-Ms` | Estimated wait time | Client can decide to retry or fail fast |
| `X-Fallback` | `cached`, `default`, `empty` | Indicates degraded response |

### Idempotency
- All mutating endpoints **require** `Idempotency-Key` header
- Library provides `IdempotencyMiddleware` that stores keys in Redis (TTL = 24h)
- Shed requests with idempotency keys are safe to retry

### Error Handling
| HTTP Status | Condition | Retryable |
|-------------|-----------|-----------|
| 429 | Rate limited / queue full (client-specific) | Yes, after `Retry-After` |
| 503 | Service overloaded (global shed) | Yes, after `Retry-After` |
| 504 | Deadline exceeded before processing | Yes, with new deadline |
| 400 | Invalid idempotency key / priority | No |

---

## 5. Data Model & Database Design

### Core Entities
| Entity | Description | Storage |
|--------|-------------|---------|
| **QueueMetrics** | Per-endpoint: depth, drain rate, wait time, shed count | In-memory (ring buffer) + Redis (aggregated) |
| **ShedPolicy** | Configuration: endpoint, priority, cost, queue depth, policy | etcd/Consul/Parameter Store (source of truth) |
| **ClientTokenBucket** | Per-client fair queuing: tokens, last refill | Redis (distributed) or in-memory (single instance) |
| **CircuitState** | Per-dependency: closed/open/half-open, failure count | In-memory + Redis (for multi-instance coordination) |
| **DLQEntry** | Shed/failed request: payload, metadata, reason, timestamp | DynamoDB / PostgreSQL (durable, queryable) |
| **ConfigSnapshot** | Versioned config for rollback/audit | S3 + etcd |

### Database Selection
| Data Type | Store | Justification |
|-----------|-------|---------------|
| **In-process queue metrics** | In-memory (ring buffer, atomic counters) | Sub-microsecond access; no network hop for hot path |
| **Aggregated metrics (Prometheus)** | Redis (sorted sets for time-series) + Prometheus | High write throughput; Prometheus scrapes /metrics |
| **Shed policies (config)** | etcd / AWS Parameter Store / Consul | Watch-based updates; strong consistency; versioning |
| **Client token buckets** | Redis (Lua script for atomicity) | Distributed fair queuing; 50K ops/sec per shard |
| **Circuit breaker state** | In-memory + Redis (for multi-instance) | Fast local decisions; coordinated open/close |
| **DLQ entries** | DynamoDB (on-demand) / PostgreSQL | Durable, queryable by reason/time/client; TTL for auto-expiry |
| **Config audit log** | S3 (append-only) | Immutable history; cheap long-term retention |

### Schema Design

#### Redis: Client Token Bucket (sharded by client_id)
```redis
# Key: bp:tokenbucket:{shard}:{client_id}
# Value: Hash { tokens: "45", last_refill_ms: "1700000000000", capacity: "100", refill_rate: "10" }
# Lua script for atomic check-and-consume:
-- KEYS[1] = bucket key, ARGV[1] = cost, ARGV[2] = now_ms, ARGV[3] = capacity, ARGV[4] = refill_rate_per_sec
local bucket = redis.call('HMGET', KEYS[1], 'tokens', 'last_refill_ms')
local tokens = tonumber(bucket[1]) or tonumber(ARGV[3])
local last_refill = tonumber(bucket[2]) or tonumber(ARGV[2])
local elapsed_sec = (tonumber(ARGV[2]) - last_refill) / 1000
tokens = math.min(tonumber(ARGV[3]), tokens + elapsed_sec * tonumber(ARGV[4]))
if tokens >= tonumber(ARGV[1]) then
  tokens = tokens - tonumber(ARGV[1])
  redis.call('HMSET', KEYS[1], 'tokens', tokens, 'last_refill_ms', ARGV[2])
  return {1, tokens}  -- allowed
else
  redis.call('HMSET', KEYS[1], 'tokens', tokens, 'last_refill_ms', ARGV[2])
  return {0, tokens}  -- rejected
end
```

#### DynamoDB: DLQ Table
```json
{
  "TableName": "backpressure-dlq",
  "KeySchema": [
    { "AttributeName": "endpoint", "KeyType": "HASH" },
    { "AttributeName": "timestamp_uuid", "KeyType": "RANGE" }
  ],
  "AttributeDefinitions": [
    { "AttributeName": "endpoint", "AttributeType": "S" },
    { "AttributeName": "timestamp_uuid", "AttributeType": "S" },
    { "AttributeName": "client_id", "AttributeType": "S" },
    { "AttributeName": "shed_reason", "AttributeType": "S" }
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "ClientIdIndex",
      "KeySchema": [
        { "AttributeName": "client_id", "KeyType": "HASH" },
        { "AttributeName": "timestamp_uuid", "KeyType": "RANGE" }
      ],
      "Projection": { "ProjectionType": "ALL" }
    },
    {
      "IndexName": "ReasonIndex",
      "KeySchema": [
        { "AttributeName": "shed_reason", "KeyType": "HASH" },
        { "AttributeName": "timestamp_uuid", "KeyType": "RANGE" }
      ],
      "Projection": { "ProjectionType": "ALL" }
    }
  ],
  "TimeToLiveSpecification": { "AttributeName": "ttl", "Enabled": true }
}
```

#### etcd: Shed Policy Config
```
/backpressure/policies/{service}/{endpoint} → JSON:
{
  "endpoint": "/api/v1/checkout",
  "priority": "critical",
  "cost": 10,
  "max_concurrency": 1000,
  "queue_depth": 5000,
  "shed_policy": "reject",
  "latency_budget_ms": 500,
  "fallback": "cached",
  "retry_after_ms": 2000,
  "version": 42,
  "updated_at": "2024-01-15T10:30:00Z"
}
```

### Indexing Strategy
| Query Pattern | Index |
|---------------|-------|
| DLQ by endpoint + time | Primary key (endpoint, timestamp_uuid) |
| DLQ by client + time | GSI: ClientIdIndex (client_id, timestamp_uuid) |
| DLQ by shed reason + time | GSI: ReasonIndex (shed_reason, timestamp_uuid) |
| Config by service + endpoint | etcd prefix: `/backpressure/policies/{service}/` |

### Partitioning / Sharding
- **Redis token buckets**: Consistent hashing on `client_id` (16 shards default, configurable)
- **DLQ**: Partitioned by `endpoint` (hash key) — natural access pattern
- **Metrics**: Per-instance in-memory; aggregated via Prometheus federation

### Data Lifecycle
| Data | Retention | Disposal |
|------|-----------|----------|
| In-memory metrics | Rolling window (5 min) | Overwritten |
| Redis token buckets | TTL 1 hour (idle clients) | Auto-expire |
| DLQ entries | 7 days (configurable) | TTL deletion |
| Config snapshots | 90 days | S3 lifecycle policy |
| Prometheus metrics | 30 days (default) | Compaction |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Applications"]
        C1[Web Client]
        C2[Mobile Client]
        C3[Service-to-Service]
        C4[Async Consumer]
    end

    subgraph Edge["Edge Layer"]
        LB[Load Balancer]
        GW[API Gateway]
    end

    subgraph Service["Service Mesh / Sidecar"]
        BPLib[Backpressure Library]
        Sidecar[Backpressure Sidecar]
    end

    subgraph Core["Core Services"]
        SVC1[Service A\n(Checkout)]
        SVC2[Service B\n(Search)]
        SVC3[Service C\n(Analytics)]
    end

    subgraph Data["Data Layer"]
        Redis[(Redis Cluster\nToken Buckets\nConfig Cache)]
        ETCD[(etcd / Config Store\nShed Policies)]
        DLQ[(DLQ Store\nDynamoDB / PostgreSQL)]
        Cache[(Cache\nRedis / Memcached)]
        DB[(Primary DB\nPostgreSQL / MySQL)]
    end

    subgraph Async["Async Processing"]
        MQ[Message Queue\nKafka / SQS / RabbitMQ]
        Workers[Async Workers]
    end

    subgraph Obs["Observability"]
        Prom[Prometheus]
        Grafana[Grafana Dashboards]
        Alert[AlertManager]
        Trace[Distributed Tracing\nJaeger / X-Ray]
        Logs[Structured Logs\nELK / Loki]
    end

    C1 --> LB
    C2 --> LB
    C3 --> LB
    C4 --> MQ

    LB --> GW
    GW --> BPLib
    GW --> Sidecar

    BPLib --> SVC1
    BPLib --> SVC2
    BPLib --> SVC3
    Sidecar --> SVC1
    Sidecar --> SVC2
    Sidecar --> SVC3

    SVC1 --> Redis
    SVC2 --> Redis
    SVC3 --> Redis
    SVC1 --> ETCD
    SVC2 --> ETCD
    SVC3 --> ETCD

    SVC1 --> Cache
    SVC2 --> Cache
    SVC3 --> DB

    SVC1 --> MQ
    SVC2 --> MQ
    MQ --> Workers
    Workers --> DLQ

    SVC1 --> Prom
    SVC2 --> Prom
    SVC3 --> Prom
    Sidecar --> Prom
    BPLib --> Prom

    Prom --> Grafana
    Prom --> Alert
    SVC1 --> Trace
    SVC2 --> Trace
    SVC3 --> Trace
    GW --> Logs
    Sidecar --> Logs
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph Client["Clients"]
        C1[Web / Mobile]
        C3[Service Clients]
    end

    subgraph Edge["AWS Edge"]
        Route53[Route 53]
        CloudFront[CloudFront CDN]
        WAF[AWS WAF]
        ALB[Application Load Balancer]
        APIGW[API Gateway\nREST / HTTP / WebSocket]
    end

    subgraph Compute["Compute Layer"]
        ECS[ECS Fargate Services\n+ Backpressure Sidecar]
        Lambda[Lambda Functions\n(Async Handlers)]
        EKS[EKS Pods\n+ Backpressure Library]
    end

    subgraph Config["Configuration"]
        ParamStore[AWS Parameter Store\nShed Policies]
        AppConfig[AWS AppConfig\nDynamic Config]
        SecretsMgr[Secrets Manager\nKeys / Certs]
    end

    subgraph Data["Data Layer"]
        ElastiCache[ElastiCache Redis\nToken Buckets / Metrics Cache]
        DynamoDB[DynamoDB\nDLQ / Idempotency Keys]
        RDS[RDS PostgreSQL\nPrimary Data]
        Aurora[Aurora Serverless\nRead Replicas]
        S3[S3\nConfig Audit / DLQ Archive]
    end

    subgraph Async["Async Processing"]
        SQS[SQS Queues\nStandard / FIFO]
        SNS[SNS Topics]
        EventBridge[EventBridge\nEvent Bus]
        StepFn[Step Functions\nWorkflows]
        Kinesis[Kinesis Data Streams\nHigh-throughput Ingest]
        MSK[MSK / Kafka\nEvent Streaming]
    end

    subgraph Obs["Observability"]
        CW[CloudWatch Metrics]
        CWLogs[CloudWatch Logs]
        XRay[AWS X-Ray]
        AMP[Amazon Managed Prometheus]
        AMG[Amazon Managed Grafana]
        SLO[CloudWatch SLOs]
    end

    C1 --> Route53
    C3 --> Route53
    Route53 --> CloudFront
    CloudFront --> WAF
    WAF --> ALB
    ALB --> APIGW
    APIGW --> ECS
    APIGW --> Lambda
    APIGW --> EKS

    ECS --> ParamStore
    ECS --> AppConfig
    ECS --> ElastiCache
    ECS --> DynamoDB
    ECS --> RDS
    ECS --> SQS
    ECS --> EventBridge
    ECS --> S3

    Lambda --> ParamStore
    Lambda --> ElastiCache
    Lambda --> DynamoDB
    Lambda --> SQS
    Lambda --> EventBridge
    Lambda --> StepFn

    EKS --> ParamStore
    EKS --> AppConfig
    EKS --> ElastiCache
    EKS --> DynamoDB
    EKS --> RDS
    EKS --> SQS
    EKS --> EventBridge

    SQS --> Lambda
    SQS --> ECS
    EventBridge --> Lambda
    EventBridge --> StepFn
    EventBridge --> SNS
    StepFn --> Lambda
    StepFn --> ECS
    Kinesis --> Lambda
    Kinesis --> ECS
    MSK --> ECS

    ECS --> CW
    ECS --> CWLogs
    ECS --> XRay
    Lambda --> CW
    Lambda --> CWLogs
    Lambda --> XRay
    EKS --> CW
    EKS --> CWLogs
    EKS --> XRay

    CW --> AMP
    AMP --> AMG
    CW --> SLO
    XRay --> AMG
```

### Component Responsibilities
| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **Backpressure Library** | In-process queue, shed decisions, metrics emission | Go/Java/Rust/Node; zero-dependency core |
| **Backpressure Sidecar** | Proxy mode for polyglot/legacy; gRPC/HTTP check API | Go; deployed as DaemonSet or sidecar |
| **Config Store** | Centralized shed policies, versioning, watch notifications | etcd / Parameter Store / AppConfig |
| **Token Bucket Store** | Distributed fair queuing per client/tenant | ElastiCache Redis (Lua atomic ops) |
| **DLQ Store** | Durable storage for shed/failed requests with query | DynamoDB / RDS |
| **Message Queue** | Async work buffering; consumer lag = backpressure signal | SQS / Kafka (MSK) / Kinesis |
| **Metrics Export** | Prometheus `/metrics`, CloudWatch EMF, OpenTelemetry | Built-in exporters |
| **Alerting** | Sustained shed rate, queue depth trend, consumer lag | AlertManager / CloudWatch Alarms / SLOs |

### Communication Patterns
| Pattern | Use Case | Backpressure Signal |
|---------|----------|---------------------|
| **Synchronous (HTTP/gRPC)** | User-facing APIs, service-to-service | `429/503 + Retry-After`, `Backpressure` header, gRPC metadata |
| **Asynchronous (Queue)** | Background jobs, event processing | Consumer lag metric, visibility timeout, DLQ routing |
| **Streaming (Kinesis/MSK)** | High-throughput ingest | Consumer lag, `MillisBehindLatest`, checkpoint delay |
| **Sidecar Proxy** | Polyglot services, legacy apps | Local gRPC check call (< 1ms) |

### Request/Data Flow (Synchronous Path)
```mermaid
sequenceDiagram
    participant Client
    participant GW as API Gateway
    participant BP as Backpressure Library/Sidecar
    participant Redis as ElastiCache Redis
    participant SVC as Service Handler
    participant Prom as Prometheus

    Client->>GW: HTTP Request (priority, deadline headers)
    GW->>BP: Forward request
    BP->>BP: Check in-process queue depth & priority lanes
    alt Queue has capacity
        BP->>BP: Enqueue (priority lane)
        BP->>SVC: Execute handler
        SVC-->>BP: Response
        BP->>BP: Dequeue, record latency
        BP-->>GW: Response
        GW-->>Client: 200 OK
    else Queue full
        BP->>Redis: Check client token bucket (async, non-blocking)
        alt Tokens available
            BP->>BP: Probabilistic shed? (based on fill ratio)
            alt Not shed
                BP->>BP: Enqueue (may exceed soft limit)
                BP->>SVC: Execute
                ...
            else Shed
                BP->>Prom: Emit shed counter
                BP-->>GW: 429/503 + Retry-After
                GW-->>Client: 429 + headers
            end
        else No tokens (noisy neighbor)
            BP->>Prom: Emit shed counter (fair_queue_exhausted)
            BP-->>GW: 429 + Retry-After
            GW-->>Client: 429
        end
    end
    BP->>Prom: Export queue_depth, latency, shed_rate (periodic)
```

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Synchronous Request with Backpressure
```mermaid
flowchart TD
    A[Request Arrives] --> B{Extract Priority\nDeadline, Cost}
    B --> C[Select Priority Lane]
    C --> D{Lane Queue\n< Max Depth?}
    D -- Yes --> E[Enqueue Request\nRecord Arrival Time]
    D -- No --> F{Shed Policy}
    F -->|Reject| G[Return 429/503\nRetry-After]
    F -->|DropOldest| H[Dequeue Oldest\nEnqueue New]
    F -->|DropLowestPriority| I[Find Lowest Priority\nAcross Lanes\nDrop It\nEnqueue New]
    F -->|Probabilistic| J[Random < Fill Ratio?\nYes: Shed\nNo: Enqueue]
    E --> K[Worker Picks\nHighest Priority\nEarliest Deadline]
    K --> L{Deadline\nPassed?}
    L -- Yes --> M[Drop Unprocessed\nEmit Deadline Shed Metric]
    L -- No --> N[Execute Handler]
    N --> O[Record Latency\nUpdate Drain Rate]
    O --> P[Return Response]
    G --> Q[Client Receives\nRetry-After]
    H --> Q
    I --> Q
    J --> Q
    M --> Q
```

**Key Implementation Details:**
1. **Priority Lanes**: Separate bounded queues per priority (Critical=100, High=500, Normal=2000, Low=5000). Critical never sheds.
2. **Deadline Tracking**: Each request carries absolute deadline (`arrival + latency_budget`). Worker checks before execution.
3. **Drain Rate Estimation**: Exponential moving average of completed requests/sec (α=0.1). Used for `estimated_wait = queue_depth / drain_rate`.
4. **Adaptive Queue Depth**: If drain rate drops (downstream slow), shrink effective queue depth to maintain latency budget.

### Concurrency Handling
| Mechanism | Purpose |
|-----------|---------|
| **Priority Lanes** | Prevent priority inversion; critical requests bypass normal/low queues |
| **Per-Client Token Bucket** | Fair queuing; noisy neighbor limited to configured share (e.g., 10% of capacity) |
| **Max Concurrency Semaphore** | Hard limit on in-flight requests (protects thread pool / connection pool) |
| **Deadline-Aware Scheduling** | Worker picks highest-priority, earliest-deadline request (EDF scheduling) |
| **Lock-Free Ring Buffers** | In-process queue implementation (no mutex contention on hot path) |

### Consistency Model
| State | Consistency | Rationale |
|-------|-------------|-----------|
| **In-process queue depth** | Strong (single process) | Hot path; no distributed coordination |
| **Client token bucket** | Eventual (Redis async replication) | Fair queuing approximate; small over-limit acceptable |
| **Shed policy config** | Strong (etcd/Parameter Store) | Safety-critical; watch-based propagation < 5s |
| **Circuit breaker state** | Per-instance (local) + eventual (Redis) | Fast local decisions; coordinated for multi-instance |
| **DLQ writes** | Strong (DynamoDB/RDS) | Durability required for replay/debugging |

### Caching Strategy
| Cache | TTL | Invalidation | Purpose |
|-------|-----|--------------|---------|
| **Shed Policy Config** | 30s (local) + watch | etcd watch / AppConfig poll | Avoid config store on every request |
| **Client Token Bucket** | N/A (Redis authoritative) | Lua script atomic | Distributed fair queuing |
| **Fallback Responses** | Configurable (default 30s) | Explicit purge on data change | Degraded mode: serve stale data |
| **Drain Rate Estimate** | 10s window (EMA) | Continuous update | Adaptive queue sizing |

### Asynchronous Processing (Queue Consumer Backpressure)
```mermaid
flowchart LR
    subgraph Producer["Producer Service"]
        P1[Write to SQS/Kafka]
    end
    
    subgraph Queue["Message Queue"]
        Q1[(Partition/Queue)]
        Q2[Consumer Lag Metric]
    end
    
    subgraph Consumer["Consumer Workers"]
        C1[Worker Pool]
        C2[Backpressure Check]
        C3[Process Message]
        C4[DLQ on Failure]
    end
    
    subgraph Scaling["Autoscaling"]
        S1[KEDA / HPA]
        S2[Scale on Lag]
    end
    
    P1 --> Q1
    Q1 --> C1
    C1 --> C2
    C2 -->|Lag > Threshold| C3
    C2 -->|Lag Critical| S1
    C3 -->|Success| Q1
    C3 -->|Fail x N| C4
    Q2 --> S1
    S1 --> C1
```

**Key Points:**
- **Consumer Lag = Backpressure Signal**: `lag = produced_offset - consumed_offset`. Export to Prometheus/CloudWatch.
- **KEDA Scaling**: `ScaledObject` with `kafka` or `sqs` trigger; scale on `lag > 1000` per consumer.
- **Visibility Timeout**: Set to `max_processing_time × 2` (e.g., 60s for 30s max work). Extend via `ChangeMessageVisibility` for long jobs.
- **Poison Message Handling**: Max 3 retries → DLQ. DLQ consumer alerts on-call.

### Failure Scenarios & Recovery
| Failure | Detection | Mitigation | Recovery |
|---------|-----------|------------|----------|
| **Downstream DB slow** | Latency P99 > budget; queue depth rising | Shed low-priority; circuit breaker opens for DB calls | DB recovers → breaker half-open → probe → close |
| **Config store unreachable** | etcd/Parameter Store errors | Use last known good config (cached); fail-open for shedding | Config store recovers → watch reconnects → reload |
| **Redis token bucket down** | Redis errors / timeouts | Fail-open for fair queuing (allow all); log warning | Redis recovers → resume token checks |
| **Worker crash mid-processing** | Message visibility timeout expires | Message redelivered; idempotency key prevents double-processing | New worker picks up; DLQ if max retries |
| **Retry storm** | Shed rate > 50% for 30s; incoming RPS spikes | Global shed (503); `Retry-After` with jitter; client retry budget | Load normalizes → shed rate drops → resume |
| **Priority inversion** | Critical requests waiting behind low | Priority lanes + preemption (drop low to admit critical) | Monitor `critical_wait_time` metric; alert if > 10ms |

### Bottleneck Analysis
| Bottleneck | Symptom | Solution |
|------------|---------|----------|
| **In-process queue lock contention** | High CPU in mutex; latency spikes | Lock-free ring buffer (e.g., `ring` in Go, `Disruptor` in Java) |
| **Redis token bucket round-trip** | 99th percentile latency > 1ms | Local token bucket cache (refill from Redis every 100ms); batch updates |
| **Config watch latency** | Policy changes take > 10s to propagate | AppConfig / Parameter Store with 5s poll; etcd watch for < 1s |
| **DLQ write throughput** | DynamoDB throttling on burst shed | Batch DLQ writes (buffer 100ms); use on-demand capacity |
| **Metrics cardinality explosion** | Prometheus OOM; high series count | Limit labels: `endpoint`, `priority`, `shed_reason` only; no `client_id` in metrics |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **Service Instances** | K8s HPA / ECS Service Auto Scaling | CPU > 70%, custom metric `queue_depth > 1000` |
| **Sidecar Proxies** | DaemonSet (1 per node) or sidecar (1 per pod) | Scales with pods |
| **Redis (Token Buckets)** | Cluster mode: 16 shards → add shards | `used_memory > 70%`, `command_latency_p99 > 2ms` |
| **Config Store** | etcd: 3/5 nodes (fixed); Parameter Store: managed | N/A (managed) |
| **DLQ Store** | DynamoDB on-demand / RDS read replicas | Throttling, connection count |
| **Message Queue** | SQS: automatic; Kafka: add partitions + consumers | Consumer lag > threshold |
| **Workers** | KEDA ScaledObject (Kafka/SQS trigger) | `lag_per_consumer > 1000` |

### Load Balancing
- **ALB/API Gateway**: Round-robin + least outstanding requests
- **gRPC**: Client-side load balancing with `pick_first` or `round_robin` + outlier detection
- **Queue Consumers**: Competing consumers pattern (each message to one consumer)
- **Priority-Aware**: Not at LB level; handled in-process via priority lanes

### Fault Tolerance
| Failure Domain | Redundancy | Failover Time |
|----------------|------------|---------------|
| **AZ Failure** | Multi-AZ deployment (3 AZs) | < 30s (ALB health checks) |
| **Config Store** | etcd 5-node quorum; Parameter Store multi-AZ | < 5s (watch reconnect) |
| **Redis** | ElastiCache Cluster (replica per shard) | < 30s (automatic failover) |
| **DLQ Store** | DynamoDB multi-AZ / RDS Multi-AZ | < 60s (DNS failover) |
| **Message Queue** | SQS: 3 AZs; Kafka: ISR replication | < 1min (controller election) |

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | 5 min | Multi-AZ; automated failover; runbooks |
| **RPO (Recovery Point Objective)** | 0 (sync) / 1 min (async) | Sync: RDS Multi-AZ; Async: Kafka replication factor 3 |
| **Backup** | Daily config snapshots to S3 | Parameter Store → S3 pipeline; etcd snapshot cron |
| **Chaos Testing** | Monthly | Inject latency, kill pods, partition network; verify shedding |

### Performance Optimization
| Optimization | Impact |
|--------------|--------|
| **Lock-free queues** | 10x throughput vs mutex; sub-µs enqueue/dequeue |
| **Local token bucket cache** | Eliminates Redis RTT for 95% of checks |
| **Batch metrics export** | 100x fewer Prometheus scrape calls |
| **Config watch (not poll)** | < 1s propagation vs 30s poll |
| **Priority lane preemption** | Critical P99 latency stable under load |
| **Deadline-aware drop** | Zero wasted CPU on expired requests |
| **Connection pooling** | Reuse HTTP/Redis connections; avoid handshake overhead |

---

## 9. Security & Data Protection

### Authentication & Authorization
- **Service-to-Service**: mTLS (SPIFFE/SPIRE or AWS Private CA); JWT at API Gateway
- **Client Identification**: API Key, JWT `sub` claim, or IP (fallback)
- **Config Access**: IAM policies for Parameter Store/AppConfig; etcd RBAC

### Data Encryption
| Data | In Transit | At Rest |
|------|------------|---------|
| **Request/Response** | TLS 1.3 (ALB, API Gateway, gRPC) | N/A |
| **Redis Token Buckets** | TLS (ElastiCache in-transit encryption) | AES-256 (ElastiCache at-rest) |
| **DLQ Payloads** | TLS (DynamoDB/RDS) | AES-256 (DynamoDB/RDS encryption) |
| **Config** | TLS (Parameter Store/AppConfig) | KMS-managed keys |
| **Metrics/Logs** | TLS (CloudWatch, OTLP) | KMS (S3, CloudWatch Logs) |

### PII / Sensitive Data
- **DLQ Payloads**: May contain PII → encrypt with KMS; TTL 7 days; access via IAM
- **Idempotency Keys**: Hash before storing (SHA-256); never log full key
- **Metrics**: No PII in labels; cardinality-limited labels only

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **Noisy Neighbor** | Per-client token bucket (fair queuing); max 10% capacity per client |
| **Retry Storm** | `Retry-After` with jitter; client retry budget (max 10% of normal RPS) |
| **Priority Spoofing** | Priority validated at gateway; only trusted services can set `critical` |
| **Config Tampering** | Parameter Store/AppConfig IAM; etcd auth; audit log on changes |
| **Resource Exhaustion** | Hard max concurrency; memory limits on queues; OOM protection |

### Audit Logging
| Event | Logged Fields |
|-------|---------------|
| **Config Change** | `policy_id`, `old_version`, `new_version`, `changed_by`, `timestamp` |
| **Shed Event (sampled 1%)** | `endpoint`, `priority`, `shed_reason`, `client_id_hash`, `queue_depth` |
| **DLQ Write** | `dlq_id`, `endpoint`, `shed_reason`, `client_id_hash`, `timestamp` |
| **Circuit Breaker State Change** | `dependency`, `old_state`, `new_state`, `failure_count`, `timestamp` |

---

## 10. Observability & Operations

### Metrics (Prometheus / CloudWatch)
| Metric | Type | Labels | Alert Threshold |
|--------|------|--------|-----------------|
| `backpressure_queue_depth` | Gauge | `service`, `endpoint`, `priority` | `> 80% max_depth for 5m` |
| `backpressure_shed_total` | Counter | `service`, `endpoint`, `priority`, `reason` | `rate > 10% of throughput for 2m` |
| `backpressure_shed_rate` | Gauge | `service`, `endpoint` | `> 100/s sustained` |
| `backpressure_drain_rate` | Gauge | `service`, `endpoint` | `< 50% expected for 5m` |
| `backpressure_estimated_wait_ms` | Histogram | `service`, `endpoint`, `priority` | `P99 > latency_budget` |
| `backpressure_token_bucket_tokens` | Gauge | `service`, `client_tier` | `< 10% capacity` |
| `backpressure_circuit_state` | Gauge | `service`, `dependency` | `== 1 (open) for 1m` |
| `backpressure_dlq_size` | Gauge | `service`, `endpoint` | `> 1000 for 15m` |
| `backpressure_config_version` | Gauge | `service` | `stale > 60s` |

### Structured Logging
```json
{
  "timestamp": "2024-01-15T10:30:00.123Z",
  "level": "WARN",
  "service": "checkout-service",
  "trace_id": "abc123",
  "span_id": "def456",
  "event": "backpressure_shed",
  "endpoint": "/api/v1/checkout",
  "priority": "normal",
  "shed_reason": "queue_full",
  "queue_depth": 5000,
  "max_depth": 5000,
  "client_id_hash": "sha256:...",
  "estimated_wait_ms": 650,
  "latency_budget_ms": 500
}
```

### Distributed Tracing (OpenTelemetry → X-Ray / Jaeger)
| Span | Attributes |
|------|------------|
| `backpressure.check` | `endpoint`, `priority`, `queue_depth`, `allowed`, `shed_reason` |
| `backpressure.enqueue` | `priority`, `lane`, `position` |
| `backpressure.execute` | `handler`, `latency_ms`, `deadline_ms` |
| `backpressure.shed` | `reason`, `retry_after_ms`, `fallback` |
| `backpressure.token_bucket.check` | `client_id`, `tokens_remaining`, `allowed` |

### Alerting Rules (PrometheusRule / CloudWatch Alarms)
```yaml
# Critical: Sustained shedding
- alert: BackpressureHighShedRate
  expr: |
    sum(rate(backpressure_shed_total[2m])) by (service, endpoint)
    /
    sum(rate(backpressure_requests_total[2m])) by (service, endpoint)
    > 0.1
  for: 2m
  labels:
    severity: critical
  annotations:
    summary: "Service {{ $labels.service }} endpoint {{ $labels.endpoint }} shedding > 10%"

# Warning: Queue depth trend
- alert: BackpressureQueueDepthRising
  expr: |
    deriv(backpressure_queue_depth[10m]) > 0
    and
    backpressure_queue_depth / backpressure_max_queue_depth > 0.8
  for: 5m
  labels:
    severity: warning

# Critical: Circuit breaker open
- alert: BackpressureCircuitOpen
  expr: backpressure_circuit_state == 1
  for: 1m
  labels:
    severity: critical

# Warning: DLQ growing
- alert: BackpressureDLQGrowing
  expr: deriv(backpressure_dlq_size[15m]) > 10
  for: 15m
  labels:
    severity: warning
```

### Operational Recovery Runbooks
| Alert | Runbook Steps |
|-------|---------------|
| **High Shed Rate** | 1. Check downstream dependency health (DB, cache, external API) 2. Check config for recent changes 3. Scale service horizontally 4. If DB: check connections, slow queries 5. If external: check their status page |
| **Queue Depth Rising** | 1. Verify drain rate (is handler slow?) 2. Check for GC pauses / thread pool exhaustion 3. Scale consumers 4. Consider temporary priority shed (drop low) |
| **Circuit Open** | 1. Check dependency logs/metrics 2. Verify breaker threshold not too sensitive 3. If dependency down: enable fallback 4. Monitor half-open probes |
| **DLQ Growing** | 1. Query DLQ by `shed_reason` 2. Fix root cause (bug, schema change) 3. Replay from DLQ (idempotent) 4. Purge resolved entries |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions
| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **Library-first, sidecar optional** | Zero network hop for hot path; polyglot via sidecar | Pure sidecar (Envoy filter) — adds 1-2ms latency; pure library — no polyglot support |
| **Priority lanes (not single queue)** | Prevents priority inversion; critical requests never wait behind bulk | Single priority queue with priority field — requires scanning on dequeue; complex scheduling |
| **Deadline-aware drop before execution** | Zero wasted CPU on requests that will time out anyway | Process all, timeout at handler — wastes resources under overload |
| **In-process queue + periodic Redis sync** | Sub-µs enqueue/dequeue; Redis only for fair queuing | Full Redis queue (Redis Streams) — 500µs+ per op; too slow for 500K RPS |
| **Token bucket for fair queuing** | Allows bursts; smooths traffic; well-understood | Leaky bucket (no bursts); fixed window (boundary bursts); sliding log (memory) |
| **Fail-open for config/Redis failures** | Availability > strict fairness during infrastructure issues | Fail-closed — causes full outage if config store blips |
| **KEDA for queue-based autoscaling** | Native Kubernetes; scales on consumer lag (correct signal) | HPA on CPU — CPU low when blocked on downstream; custom controller — operational burden |
| **DLQ in DynamoDB (not Kafka)** | Query by client/reason/time; TTL; replay via API | Kafka DLQ topic — hard to query; no TTL; replay requires consumer |

### Alternatives Considered & Rejected
| Alternative | Why Rejected |
|-------------|--------------|
| **Netflix Hystrix (circuit breaker only)** | No queue management, no priority shedding, no deadline awareness, deprecated |
| **Envoy Rate Limit Service** | Global rate limiting only; no per-endpoint priority, no deadline, no fair queuing |
| **Token Bucket in Redis for all requests** | 500µs RTT per request → 500K RPS needs 1000 Redis nodes; cost prohibitive |
| **Single Global Queue** | Priority inversion; head-of-line blocking; no deadline awareness |
| **Reactive Streams (Project Reactor, RxJava)** | Framework-specific; backpressure protocol complex; not cross-language |
| **TCP Backpressure (window scaling)** | Only works per-connection; not application-level; no priority/fairness |

### Bottlenecks & Limitations
| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **In-process state not shared** | Multiple instances shed independently; no global view | Export metrics; global shed via config flag if aggregate shed rate high |
| **Token bucket eventual consistency** | Brief over-limit possible during Redis failover | Fail-open; over-limit bounded by local cache refill interval (100ms) |
| **Config propagation delay** | Up to 5s (Parameter Store) / 1s (etcd) | Critical policies (max concurrency) also enforced locally as hard limits |
| **No cross-service priority propagation** | Service B doesn't know Service A's priority | Propagate `x-priority` header; sidecar reads and maps to local lanes |
| **DLQ replay not automatic** | Requires manual/operator intervention | Build replay CLI; integrate with incident response |

### Future Improvements
| Improvement | Effort | Value |
|-------------|--------|-------|
| **Adaptive Shedding (ML-based)** | High | Predict overload 30s before; preemptive scale/shed |
| **Cross-Service Priority Propagation** | Medium | End-to-end priority; critical path never shed |
| **Global Shed Coordinator** | High | Single view of cluster capacity; coordinated shedding |
| **WASM Plugin for Envoy/NGINX** | Medium | Deploy shedding at edge without sidecar |
| **Cost-Aware Shedding (GPU/$$)** | Medium | Shed based on marginal cost (e.g., LLM inference) |
| **Formal Verification (TLA+)** | High | Prove no deadlock/liveliness in priority lane logic |

---

## Interview Summary

### Core Architectural Decisions (3-5 Most Important)
1. **Bounded Queues Derived from Latency Budgets** — Queue depth = drain_rate × latency_budget (e.g., 10K RPS × 500ms = 5,000). Not from memory.
2. **Priority Lanes + EDF Scheduling** — Separate queues per priority; worker picks highest-priority, earliest-deadline. Prevents priority inversion.
3. **Deadline-Aware Drop Before Execution** — Check `now > deadline` before running handler. Zero wasted CPU on expired work.
4. **Two-Layer Fair Queuing** — In-process priority lanes + distributed token bucket per client. Noisy neighbors contained.
5. **Signal Propagation via Standard Headers** — `Retry-After`, `Backpressure`, gRPC metadata. Clients back off correctly.

### Biggest Technical Challenges
1. **Sub-millisecond Shed Decision at 500K RPS** — Solved by lock-free in-process queues + local token bucket cache (Redis async).
2. **Priority Inversion Under Load** — Solved by strict priority lanes + preemption (drop low to admit critical).
3. **Retry Storm Amplification** — Solved by `Retry-After` with jitter + client retry budget (max 10% of normal RPS).
4. **Config Propagation vs. Consistency** — Solved by watch-based updates (etcd/AppConfig) + local hard limits as safety net.
5. **Observability Without Cardinality Explosion** — Solved by limiting labels to `endpoint`, `priority`, `shed_reason`; no `client_id`.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Latency vs. Fairness** | Local decisions (sub-µs) | Brief per-client over-limit during Redis failover |
| **Simplicity vs. Global Optimization** | Per-instance shedding | No global cluster-wide optimal shed; mitigated by metrics aggregation |
| **Availability vs. Strict Enforcement** | Fail-open on config/Redis failure | Temporary unfairness; no outage |
| **Library vs. Sidecar** | Library-first | Polyglot requires sidecar deployment |

### Potential Follow-up Questions
1. **How would you handle a flash sale where checkout traffic spikes 100x?**
   - Pre-warm capacity; static critical priority for checkout; aggressive low-priority shed; KEDA scale on queue depth; circuit breaker for payment dependency.

2. **What if the priority header is spoofed by a malicious client?**
   - Gateway validates priority: only trusted services (mTLS) can set `critical`/`high`; others default to `normal`.

3. **How does this integrate with a service mesh (Istio/Linkerd)?**
   - Sidecar replaces mesh retry/timeout; mesh handles mTLS/routing; backpressure sidecar adds queue/shed layer.

4. **What if the downstream is a third-party API with its own rate limit?**
   - Token bucket mirrors their limit; circuit breaker on their errors; queue depth = their quota × latency budget.

5. **How do you test backpressure behavior?**
   - Chaos testing: inject latency, kill pods, partition network; load test with priority mix; verify shed metrics, P99 latency, no OOM.

6. **Can this work for WebSocket / long-lived connections?**
   - Yes: per-connection token bucket; backpressure signal = pause reading from socket; shed = close with 429 + retry-after.

7. **How does this differ from rate limiting?**
   - Rate limiting: preemptive, per-client quota, static. Backpressure: reactive, system-wide capacity, dynamic, priority-aware, deadline-aware.

---

*Generated following Generic_format.md template with dual diagrams (Generic + AWS). All claims trace to grokking-system-design patterns (backpressure, rate-limiting, circuit-breaker, message-queues), awesome-system-design (scaling-writes, long-running-tasks, queues-and-kafka), system-design-explainer NOTES.md, and first-principles capacity reasoning.*