# System Design: Distributed Transaction / Saga Orchestrator

## 1. Problem Understanding

### Problem Statement
Design a saga orchestrator that manages distributed transactions across multiple microservices, ensuring eventual consistency without a two-phase commit (2PC) bottleneck. The saga uses a sequence of local transactions, each of which either commits or triggers a compensating transaction on failure. Must support long-running business workflows (order fulfillment, payment processing), configurable retry policies, dead-letter handling for permanent failures, and monitoring of saga state and progress.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Saga type** | Compensation-based (each step has a compensating action) vs. choreography (event-driven) vs. orchestration (central coordinator) |
| **Typical workflow** | Order fulfillment: reserve inventory → charge payment → ship order → send confirmation; each step has a compensating action (release inventory, refund, mark shipped, unsubscribe) |
| **Max saga duration** | 24h to 7d per saga; long-running business processes |
| **Failure rate** | Transient (80%), permanent (20%); retry policy per step |
| **Visibility** | Real-time saga state tracking, alerting on stuck sagas, manual override capability |

### Scope & Assumptions
- **In scope**: Saga orchestration engine, local transaction coordination, compensating transaction triggers, retry/backoff policies, dead-letter queue, saga state persistence, monitoring/dashboard
- **Out of scope**: Business logic of individual steps (each service owns its local transaction), message broker selection, exact-once delivery (at-least-once with idempotency), security/authZ per step

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Saga Initiator** | Starts a new saga (e.g., customer places order) |
| **Orchestrator** | Coordinates step execution, tracks state, triggers compensations |
| **Service Participant** | Executes local transaction + compensating action; reports status to orchestrator |
| **Operations Center** | Monitors saga health, investigates stuck sagas, manual override, reschedule |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Orchestrate a saga with N steps (each with local transaction + compensating action) | P0 |
| FR2 | Track saga state: pending, running, compensating, completed, failed, cancelled | P0 |
| FR3 | Retry failed step with exponential backoff (configurable max retries) | P1 |
| FR4 | Trigger compensating transaction on irreversible failure | P1 |
| FR5 | Dead-letter handling for jobs exceeding max retries | P1 |
| FR6 | Admin API: start saga, query saga status, cancel saga, manual compensation | P1 |
| FR6 | Export saga audit trail for compliance | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Latency**: Saga step transition ≤ 200ms | ≤ 200ms |
| NFR2 | **Availability**: 99.9% (orchestrator failure → manual fallback) | 99.9% |
| NFR3 | **Scalability**: Linear with number of concurrent sagas | N × single-orchestrator |
| NFR4 | **Reliability**: Saga state persists across orchestrator restarts | Durable |
| NFR5 | **Observability**: Real-time saga state, step success/failure rates, alerting on stuck sagas | Full |

### Out of Scope
- Business logic of individual saga steps (each service owns its local transaction)
- Message broker selection (Redis, RabbitMQ, Kafka — any with at-least-once delivery)
- Exactly-once delivery (at-least-once with idempotent service participants)
- Security/authZ per saga step (opaque to orchestrator)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Daily sagas started** | 100,000 | Given |
| **Peak QPS (saga start)** | 2,000 | 100K / 60 sec avg; 5 min peak window |
| **Average QPS** | 500 | 100K / 200 min (8hr day) |
| **Concurrent sagas in progress** | 10,000 | 2K QPS × 5 min avg duration |
| **Max steps per saga** | 10 | Typical order fulfillment workflow |
| **Total step executions/day** | 1M | 100K sagas × 10 steps average |
| **Retry rate** | 20% | 20% of steps fail once then succeed |
| **Compensation rate** | 5% | 5% of sagas have at least one irreversible failure |

### Read / Write Ratio
- **Write (saga start, state transition)**: 2K QPS (saga start) + 2K QPS (state transitions) ≈ 4K QPS
- **Read (saga query, status)**: 5K QPS (admin queries, worker polling)
- **Ratio**: ~1:1 read-write (balanced)

### Storage Estimation
| Entity | Count | Size/Entry | Total |
|--------|-------|------------|-------|
| **Saga records (hot)** | 10K in-flight + 100K daily | 512 bytes (saga_id, step, state, timestamps) | ~50 MB |
| **Compensation records** | 5K/month | 512 bytes | ~2.5 MB/month |
| **Saga history (1yr)** | 36.5M | 512 bytes | ~18 GB/year |
| **Metrics (1hr granularity)** | 10K sagas × 24 × 365 | 100 bytes | ~87 MB/year |
| **Total (hot)** | | | **~50 MB** (Redis/RabbitMQ) |
| **Total (cold)** | | | **~18 GB/year** (S3/ClickHouse) |

**Key observation**: Hot working set (50 MB) fits in Redis memory (typical 64-128 GB instance). Use Redis Hash for saga state + Redis Stream for event history.

### Bandwidth Estimation
- **Inbound (saga start)**: 2K QPS × 1 KB (JSON payload) = **2 MB/s** (16 Mbps)
- **Outbound (step completion ack)**: 2K QPS × 200 bytes (status update) = **400 KB/s** (3.2 Mbps)
- **Metrics egress**: 2K QPS × 100 bytes = **200 KB/s** (1.6 Mbps)

### Key Observations Influencing Architecture
1. **Hot state is tiny** (50 MB) — Redis cluster of 3 nodes easily handles; no sharding needed for core saga state
2. **Throughput modest** (2K saga starts/sec) — even single-node RabbitMQ or Redis Stream suffices; cluster for HA
3. **Long tails** — some sagas run 24h; need orchestrator capacity planning based on saga duration distribution
4. **Compensation rate ~5%** — route to separate review queue for manual triage; not part of hot path

---

## 4. API Design

### API Endpoints

#### Start Saga
```
POST /sagas
Content-Type: application/json

{
  "workflow_name": "order_fulfillment",  # defined workflow type
  "steps": [
    { "service": "inventory", "action": "reserve", "compensate": "release" },
    { "service": "payment", "action": "charge", "compensate": "refund" },
    { "service": "shipping", "action": "ship", "compensate": "mark_cancelled" },
    { "service": "notification", "action": "send", "compensate": "unscribe" }
  ],
  "saga_data": { "order_id": "ord:abc123", "customer_id": "user:123", "total_amount": 99.99 }
}
```

Response:
```json
{
  "saga_id": "saga:abc123",
  "status": "running",
  "current_step": 0,
  "total_steps": 4,
  "created_at": "2024-01-15T10:00:00Z",
  "estimated_completion": "2024-01-15T10:30:00Z"
}
```

#### Get Saga Status
```
GET /sagas/{saga_id}
```
Response:
```json
{
  "saga_id": "saga:abc123",
  "status": "running",    # pending | running | compensating | completed | failed | cancelled
  "current_step": 2,
  "total_steps": 4,
  "step_statuses": [
    { "step": 0, "status": "completed", "result": "inventory reserved" },
    { "step": 1, "status": "completed", "result": "payment charged" },
    { "step": 2, "status": "failed", "error": "payment timeout" },
    { "step": 3, "status": "pending" }
  ],
  "completed_at": null,
  "error": "payment timeout after 3 retries"
}
```

#### Admin: Cancel Saga
```
POST /sagas/{saga_id}/cancel
```
Response: `{ "status": "cancelled", "cancelled_at": "2024-01-15T10:07:00Z" }`

#### Admin: Manual Compensation
```
POST /sagas/{saga_id}/compensate?step=2
```
Response: `{ "status": "compensating", "step": 2, "compensating_action": "release inventory" }`

### Internal: Step Completion (Worker → Orchestrator)
Not a public API; worker calls this after completing its local transaction.

```
POST /sagas/{saga_id}/step-complete
Content-Type: application/json

{
  "step_index": 1,
  "result": "payment charged successfully",
  "idempotency_key": "pay:abc123:xyz"
}
```

Response:
```json
{
  "status": "next",
  "next_step": 2,
  "compensating_required": false
}
```

### Authentication / Authorization
- **Initiator**: JWT with scope `sagas:start`
- **Orchestrator internal**: mTLS between orchestrator and service participants
- **Admin**: API key with scope `sagas:admin` (query, cancel, manual compensate)

### Pagination / Filtering
- Not applicable for single saga status

### Idempotency
- Saga start is idempotent for same (workflow_name, saga_data) — dedup at client or produce duplicate saga_id (idempotency handled at orchestrator)
- Step completion is idempotent for same (saga_id, step_index, idempotency_key) — deduplication at orchestrator

### Error Handling
| Error Code | Meaning | Retryable |
|------------|---------|-----------|
| 200 | Saga started/status retrieved | N/A |
| 400 | Invalid workflow_name, invalid step definition | No |
| 404 | Saga not found | No |
| 429 | Rate limit exceeded (saga start) | Yes (back off 1-2s) |
| 500 | Internal orchestrator error | Yes (with exponential backoff) |
| 503 | Orchestrator unavailable — retry submission | Yes (back off 2-5s) |

---

## 5. Data Model & Database Design

### Core Entities
| Entity | Fields | Type | Store |
|--------|--------|------|-------|
| **Saga Record** | saga_id, workflow_name, steps[], state, current_step, saga_data, created_at, started_at, completed_at, error, retry_counts[] | Hash | Redis Hash |
| **Step Record** | step_index, status, result, error, retry_count, max_retries, compensating_action | Hash | Redis Hash (per saga) |
| **Dead-Letter Record** | saga_id, step_index, error, retries, moved_at | Hash | Redis Stream (dead-letter consumer group) |
| **Saga Metrics** | saga_id, step_index, duration, success, error_code | Sorted Set | Redis Sorted Set (for analytics) |

### Database Selection
- **Primary store**: Redis (tiny state, sub-ms operations, Hash for saga/step records, Stream for event history, TTL for auto-expiry)
- **Long-term analytics**: S3/ClickHouse (saga history, duration distribution, failure rates — not on critical path)
- **Why Redis over alternatives**: Sub-millisecond operations, Hash for nested state, Stream for event sourcing/history, TTL support, pub/sub for real-time notifications, proven at scale

### Schema Design (Redis Hash, key=saga:{saga_id})
```
Saga Record:
  - saga_id: STRING (primary key)
  - workflow_name: STRING (order_fulfillment, payment_processing, etc.)
  - steps: LIST of step definitions (JSON) — [{"action": "reserve", "compensate": "release"}, ...]
  - state: STRING (pending | running | compensating | completed | failed | cancelled)
  - current_step: INTEGER (0 to total_steps-1)
  - saga_data: STRING (JSON-serialized workflow data; order_id, customer_id, amounts, etc.)
  - created_at: INTEGER (unix epoch)
  - started_at: INTEGER (unix epoch, null if not started)
  - completed_at: INTEGER (unix epoch, null if not completed)
  - error: STRING (if failed; e.g., "payment timeout after 3 retries")
  - retry_counts: LIST per step (how many times each step has been retried)
```

### Schema Design (Redis Hash, key=step:{saga_id}:{step_index})
```
Step Record:
  - step_index: INTEGER (0-based)
  - status: STRING (pending | running | completed | failed)
  - result: STRING (output of local transaction; e.g., "inventory reserved")
  - error: STRING (if failed; e.g., "timeout exceeded")
  - retry_count: INTEGER (how many times this step has been retried)
  - max_retries: INTEGER (configurable, default 3)
  - compensating_action: STRING (e.g., "release inventory", "refund payment")
  - started_at: INTEGER (unix epoch, null if not started)
  - completed_at: INTEGER (unix epoch, null if not completed)
```

### Indexing Strategy
- **Primary key**: Redis key `saga:{saga_id}` — native O(1) access for entire saga state
- **Status index**: Redis Sorted Set `saga_metrics:progress` — sorted by `current_step`; `ZRANGE` for progress tracking across all sagas
- **Workflow index**: Not needed (saga_id is unique); admin queries by saga_id only

### Partitioning / Sharding
- **Per-cluster** — no sharding needed for core saga state (50 MB hot state, single Redis cluster suffices)
- **Multi-tenant**: Each saga_id isolated; no cross-saga data leakage; Redis DB number or key prefix segregates

### Data Lifecycle
- **Saga creation** — `HSET saga:{saga_id} ...` → immediately visible to orchestrator; TTL 48h (auto-remove if not completed; extended if running)
- **Step execution** — Worker completes local transaction → `POST /sagas/{saga_id}/step-complete` → orchestrator updates state → `XACK` acknowledgement
- **Compensation** — Orchestrator triggers compensating action → updates saga state to `compensating` → eventually `completed` or `failed`
- **Dead-letter** — After max retries, move to Redis Stream `dead_letter sagas` with consumer group `manual-triage`; ops team reviews

---

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    subgraph Client["Clients"]
        Web["Web Browser / App"]
        API["API Client"]
    end

    subgraph Edge["Edge / Load Balancer"]
        LB["Load Balancer"]
        DNS["DNS"]
    end

    subgraph Service["Service Layer"]
        Orch[Orchestrator Service]
        Redis[(Redis / Hash)]
        Kafka[Message Broker]
    end

    subgraph Data["Data Layer"]
        PG[(PostgreSQL / RDS)"]
        ES[(Elasticsearch)]
    end

    subgraph Comp["Compensation Layer"]
        Compensator["Compensating Transaction"]
    end

    Web --> LB
    API --> LB
    LB --> Orch
    Orch --> Redis
    Redis --> Kafka
    Kafka --> Comp
    Orch --> PG
    Orch --> ES
```
### Architecture Diagram (AWS-Specific)

```mermaid
graph TB
    Initiator[Saga Initiator] -->|POST /sagas| LB[Load Balancer]
    LB -->|HTTPS| Orchestrator[Saga Orchestrator Service]
    Orchestrator -->|Local TX + Comp| Service[Service Participants]
    Orchestrator -->|XACK| Redis[Redis (saga state + history)]
    Redis -->|Pub/Sub| Kafka[Event Bus: saga events]
    Kafka -->|Consumer| Monitoring[Monitoring & Dashboard]
    Orchestrator -->|Metrics| Prom[Prometheus]
    Prom -->|Alerts| Alert[Alertmanager]
    
    style Orchestrator fill:#ff69b4,stroke:#333,stroke-width:2px
    style Redis fill:#90ee90,stroke:#333,stroke-width:2px
```

### Component Responsibilities
- **Saga Orchestrator**: Receives saga start → coordinates step execution → tracks state → triggers compensations → handles retries/dead-letter
- **Service Participants** — Execute local transaction + compensating action; report status to orchestrator
- **Redis** — Stores saga state (Hash), event history (Stream), metrics (Sorted Set)
- **Kafka** — Event stream for saga events (start, step complete, compensate, complete/fail); fan-out to monitoring
- **Load Balancer** — Routes saga submissions across orchestrator instances; health checks

### Communication Patterns
- **Synchronous**: Initiator → LB → Orchestrator → Redis → Response (saga start: ≤ 200ms)
- **Asynchronous**: Orchestrator → Redis → Service Participants (step execution); Service → Orchestrator (step complete/ack); Orchestrator → Kafka → Monitoring (saga events); Orchestrator → Redis → Dead-Letter (failed sagas)

### Technology Choices
- **Lua scripting** — Atomic saga state update (step status, current_step, retry_count) in single EVAL → guarantees consistency
- **Redis Stream** — Event sourcing for saga history; `XADD` events, `XREAD CONSUMER GROUP` for monitoring, `XCLAIM` for retries
- **Orchestrator** — Go or Rust (low-latency, concurrent; ~0.1ms state update, ~0.2ms step transition)
- **Service participants** — Any language; report status via HTTP POST to orchestrator

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Saga Execution (Order Fulfilment Example)
1. Initiator sends `POST /sagas` with `order_fulfillment` workflow + 4 steps → Orchestrator stores saga in Redis → returns `saga_id` to initiator
2. Orchestrator reads first step (step 0: inventory reserve) → invokes service participant's local transaction (reserve inventory) → participant returns success/failure
3. If success: Orchestrator updates saga state → `current_step = 1` → `XACK` to participant → Kafka event `saga.step.complete` → next step (payment charge)
4. If failure: Orchestrator increments `retry_counts[0]` → if `< max_retries` → wait exponential backoff → retry step 0 → if `≥ max_retries` → trigger compensating action (release inventory) → mark saga state as `compensating` → step 1 skipped → saga proceeds to compensation phase
5. Repeat steps 2-4 for each subsequent step (payment charge, shipping, notification)
6. If all steps complete: saga state → `completed` → Kafka event `saga.completed` → orchestrator cleanup (TTL-driven TTL expiry)
7. If any irrecoverable failure: saga state → `failed` → Kafka event `saga.failed` → dead-letter → manual triage via admin API

### Concurrency Handling
- **Atomic state update** — Lua script updates `current_step`, `state`, `retry_counts[step]` in single Redis EVAL → no race conditions between step transition and retry logic
- **Idempotent step completion** — `idempotency_key` (e.g., payment transaction ID) ensures same result on repeated calls; orchestrator stores result and skips re-execution
- **Compensation ordering** — Compensating actions executed in **reverse order** of forward steps (step N-1 first, then N-2, ..., step 0) — guaranteed by orchestrator state machine
- **Saga cancellation** — `POST /sagas/{saga_id}/cancel` → orchestrator sets state to `cancelled` → triggers compensations for all completed steps in reverse order → final state `cancelled`

### Consistency Model
- **Saga state** — strong within same Redis cluster (Lua script atomic); eventual across orchestrator restarts (state persisted via Hash TTL + AOF replay)
- **Step completion** — at-least-once (ACK model); idempotency key ensures no double-execution; exactly-once requires idempotent service participants
- **Compensation ordering** — guaranteed by orchestrator state machine (reverse order); no distributed consensus needed

### Caching Strategy
- **Saga state** — Redis Hash (always current; source of truth, no separate cache)
- **Progress tracking** — Not cached (computed from Hash on each query; ≤ 0.5ms)
- **Metrics** — Not cached (streamed via Redis Pub/Sub to monitoring dashboards)

### Asynchronous Processing
- **Step completion → orchestrator** — Service → HTTP POST → orchestrator updates Redis → `XACK` acknowledgement → Kafka event → monitoring (not on critical path for next step)
- **Compensation → completion** — Orchestrator triggers compensations → updates state → Kafka event → monitoring → eventual `completed`/`failed` state
- **Metrics → monitoring** — Redis → exporter → Pushgateway → Prometheus → Grafana (buffered, not on critical path)

### Failure Scenarios
| Failure | Detection | Recovery |
|---------|-----------|----------|
| **Service participant crash mid-step** | No `XACK` within retry timeout (configurable, default 5min) | `XCLAIM` to same or different participant; increment `retry_count`; if `≥ max_retries` → compensate → dead-letter |
| **Orchestrator crash** | Health check failure (5s) | New orchestrator instance reads saga state from Redis (saved offset); no saga loss; consumer groups maintain offsets |
| **Redis downtime** | Heartbeat missed (3× sync interval = 3s) | Manual fallback: check Redis AOF/replay; new orchestrator reads from last checkpoint; saga state reconstructible |
| **Saga stuck in retry loop** | `retry_count` keeps incrementing for same step | Auto-cap at `max_retries` (default 3); after that, trigger compensation → dead-letter; alert admin |
| **Compensation failure** | Compensating action itself fails | Escalate to manual override via admin API; log error; saga state remains `compensating` until human intervention |

### Bottleneck Analysis
1. **Redis single-threaded** — State update latency ~0.1ms → well within 200ms budget; cluster for scale
2. **Lua script overhead** — ~0.2ms per atomic state update → negligible within 200ms budget
3. **Service participant latency** — Local transaction time varies (10ms-5s); orchestrator waits but has overall saga SLA (e.g., 30min total)
4. **Kafka produce latency** — ~2ms per event → buffered, not on critical path for step transition

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
| Metric | Single Orchestrator | 3-Orchestrator Cluster | 100-Orchestrator Fleet | Scaling Factor |
|--------|--------------------|------------------------|-------------------------|----------------|
| **Sagas started/sec** | 2K | 6K | 20K+ | 10×+ |
| **Concurrent sagas** | 10K | 30K | 500K | 50× |
| **Step executions/day** | 1M | 3M | 10M+ | 10× |
| **Cost** | $0.10/hr | $0.30/hr | $50/hr | 500× |

**Scaling procedure**: Add new orchestrator instance → reads Redis state from saved offset → consumer groups maintain their offsets; linear scaling as each addition adds ~2K QPS and ~2K concurrent sagas; Redis cluster handles state persistence.

### Load Balancing
- **Client-side**: Consistent hashing on saga_id → orchestrator instance; or round-robin LB
- **Step completion** — Each worker polls orchestrator; no central coordinator needed beyond saga_id routing
- **Saga redistribution** — On orchestrator resize, incremental key migration (1/N of sagas shift); no full rebalance

### Fault Tolerance
- **Orchestrator failure** — New instance reads Redis state from saved offset; consumer groups maintain offsets; no saga loss; manual fallback via admin API if needed
- **Redis node failure** — Replica promotes; saga state available with minor replication lag (≤ 2s); consumer groups resume from last committed offset
- **Service participant failure** — `XCLAIM` reassigns step; `retry_count` incremented; if `≥ max_retries` → compensate → dead-letter
- **Kafka partition loss** — Re-elect leader (3-replica RF); brief unavailability (≤ 30s); orchestrator uses Redis state (no dependency on Kafka for core state)

### Availability & DR
- **RTO (Recovery Time Objective)** — < 30s (new orchestrator reads Redis state; no saga loss)
- **RPO (Recovery Point Objective)** — 
  - Saga state: 0 (Redis + AOF; or last-known-good from UPS-backed RAM)
  - Step execution: ~5s (replication lag); periodic sync ensures drift < 30s
  - Compensation: 0 (orchestrator tracks in Redis; re-executes from last known good state)
- **Multi-region** — Each region independent; inter-region saga flow rare → global fallback with extended SLA; no single point of failure

### Performance Optimization
- **Lua scripting** — Atomic saga state update in single EVAL → 1 round-trip instead of 3-4
- **Hash schema** — Saga state in single Redis key → O(1) read/write; no multi-key transactions needed
- **Stream event sourcing** — Saga history in Redis Stream → persistent, replayable, pub/sub for monitoring; no separate event store needed
- **Step completion pipelining** — Workers can batch-step-complete multiple steps per poll cycle → amortize HTTP round-trip overhead

---

## 9. Security & Data Protection

### Authentication (Optional)
- **Initiator**: JWT with scope `sagas:start`
- **Orchestrator internal**: mTLS between orchestrator and service participants
- **Admin**: API key with scope `sagas:admin` (query, cancel, manual compensate)

### Authorization (Optional)
- **Initiator**: Can start sagas; can view own sagas (per saga_id prefix); cannot view other users' sagas without authorization
- **Service participant**: Can view/process sagas assigned to its consumer group; cannot access other workflow types
- **Admin**: Can query all sagas; cancel any saga; manual compensate any step; cannot modify saga payload or step definitions

### Data Encryption (Optional)
- **In-transit**: TLS 1.2+ between all parties
- **At-rest**: Redis `ACTIVE EXPIRE` + encrypted volumes on orchestrator nodes; saga data may contain sensitive business data (order IDs, customer IDs, amounts) — encrypt client-side or at REST
- **Saga data** — business-critical (order IDs, customer IDs, amounts) — encrypt at REST or client-side before submission

### PII / Sensitive Data
- **Saga data** — may contain customer IDs, order IDs, amounts, email addresses — hash or encrypt before storage
- **Error messages** — sanitize before logging; do not leak stack traces or business data to audit logs
- **Saga IDs** — opaque identifiers; no PII embedded

### Abuse Prevention
- **Rate limiting** — Per-API-key saga start quota (10 sagas/min); excess rejected with 429
- **Saga complexity cap** — Max 20 steps per saga; excess rejected; prevents runaway sagas
- **Retry bomb** — Max 3 retries per step (configurable); after that, compensate → dead-letter — prevents runaway retries
- **Saga sprawl** — Auto-expire sagas after 48h (configurable) if not completed; alert on high number of incomplete sagas

### Audit Logging
- **Logged events** — Saga started, step completed, compensated, failed, cancelled, admin actions (cancel/retry)
- **Storage** — Orchestrator → Kafka → S3 (immutable, 7-year retention with Glacier deep archive)
- **Access** — Read-only via Athena; alerts on unusual patterns (e.g., sudden spike in failures for a workflow type, dead-letter rate > 5%)

---

## 10. Observability & Operations

### Metrics (Prometheus)
| Metric | Type | Description |
|--------|------|-------------|
| `sagas_started_total` | Counter | Total sagas started (per workflow type) |
| `sagas_active` | Gauge | Currently active sagas |
| `sagas_completed_total` | Counter | Successfully completed sagas |
| `sagas_failed_total` | Counter | Sagas that failed (before completion or compensation) |
| `sagas_compensated_total` | Counter | Sagas that went through compensation phase |
| `sagas_cancelled_total` | Counter | Sagas manually cancelled by admin |
| `saga_step_duration_seconds` | Histogram | Per-step duration p99 (target ≤ 200ms) |
| `saga_retry_count` | Histogram | Number of retries per step (distribution) |
| `saga_dead_letter_total` | Counter | Sagas moved to dead-letter queue |
| `orchestrator_latency_ms` | Histogram | Enqueue + step-transition latency p99 |

### Logging (Structured JSON)
```json
{"time":"2024-01-15T10:00:00Z","level":"INFO","event":"step_completed","saga_id":"saga:abc123","step_index":1,"result":"payment charged successfully","duration_seconds":12,"idempotency_key":"pay:abc123:xyz"}
```

### Distributed Tracing (OpenTelemetry)
- **Trace context** — W3C TraceContext from initiator → LB → Orchestrator → Service Participant → Redis → Response
- **Spans** — Saga start span (10-50ms), Step execution span (10-500ms), Compensation span (10-100ms), ACK/NACK span (1-5ms), Completion span (1-10ms)
- **Sampling** — 100% for failed sagas (investigation); 20% for successful sagas

### Alerting
| Alert | Condition | Severity |
|-------|-----------|----------|
| `saga_step_duration_high` | p99 latency > 500ms for 10 min (SLA breach) | warning |
| `saga_failure_rate` | failed/total > 10% for 5 min (workflow unhealthy) | warning |
| `saga_dead_letter_rate` | dead_letter/total > 5% for 10 min | warning |
| `orchestrator_latency_high` | p99 latency > 500ms for 5 min | warning |
| `saga_stuck` | no progress > 30 min (SLA breach, no step completion) | critical |

### Operational Recovery
1. **Orchestrator crash** — New instance reads Redis state from saved offset; consumer groups maintain offsets; no saga loss; in-flight steps may be retried by new instance
2. **Redis downtime** — Controller has last-state in RAM (UPS-backed, ~30min battery); if expired, new orchestrator reads from AOF replay; saga state reconstructible from Hash + Stream records
3. **Saga stuck in retry loop** — Auto-cap at `max_retries` (default 3); after that, compensation → dead-letter; alert admin; manual override via API to resume/ compensate/ cancel
4. **Compensation failure** — Escalate to manual override via admin API; log error; saga state remains `compensating` until human intervention; archived for root-cause analysis

---

## 11. Trade-offs & Design Decisions

| Decision | Chosen | Rejected | Rationale |
|----------|--------|----------|-----------|
| **Saga model** | Compensation-based (orchestrated) | Choreography (event-driven), Orchestration (central coordinator with 2PC) | Compensation: balances control (central orchestrator knows state) with decoupling (participants don't need to know about each other). Choreography: too decentralized; hard to track global state. 2PC: bottleneck, deadlock-prone, not suitable for long-running sagas. |
| **State store** | Redis Hash + Stream | PostgreSQL, DynamoDB, MongoDB | Redis: sub-ms operations, native data structures (Hash for state, Stream for event sourcing), TTL, pub/sub — perfect for transient saga state. PostgreSQL/DynamoDB: overkill for ~50 MB hot state; would add 10-100x latency. |
| **Execution guarantee** | At-least-once (ACK model) | Exactly-once (idempotent consumer) | At-least-once: simpler, no deduplication burden on service participants; sufficient for 95% of sagas (retry on transient failure). Exactly-once: requires idempotent service participants + distributed consensus overhead — not justified for most use cases. |
| **Retry backoff** | Exponential (10s, 20s, 40s) | Linear (10s each), Fixed window | Exponential: prevents thundering herd on transient failures; backoff gives system time to recover. Linear: simpler but can overwhelm system if many jobs fail simultaneously. Fixed window: too rigid; either too short (no recovery) or too long (excessive delay). |
| **Dead-letter handling** | Separate Stream + manual triage | Auto-requeue after max retries, auto-cancel | Separate: ops team reviews before decision; prevents accidentally re-enqueueing permanently failed jobs. Auto-requeue: simpler but risks re-introducing failing jobs into pipeline — chose safety for production. |

**Bottlenecks & Limitations**:
- **Max retries cap**: 3 retries may not suffice for deeply flaky environments; increase to 5-7 if needed (still manageable with dead-letter after cap)
- **Saga duration variance**: Some sagas 1min, some 7 days — orchestrator capacity planning based on median/percentile; long-running sagas should support heartbeat/progress updates
- **Compensation complexity**: Reverse-order compensation can be complex for sagas with many steps; consider idempotent compensations or idempotency keys per step

**Future Improvements**:
- **Job DAG dependencies** — Support job dependencies (step B starts after step A completes) — use dedicated orchestrator (Airflow, Prefect) instead of inline
- **Priority sagas** — Low-priority sagas deferred during high load; high-priority get preferential treatment; fair scheduling across workflow types
- **Saga versioning** — Support workflow evolution (new step added, old step deprecated) — backward compatibility via feature flags
- **Spot worker integration** — Low-priority sagas on spot/preemptible VMs; checkpoint state; graceful shutdown signal on preemption notice

---

## Interview Summary

### Core Architectural Decisions
1. **Compensation-based orchestrated saga** — central orchestrator knows state; participants decoupled (no need to know about each other); balances control with modularity
2. **Redis Hash + Stream as state + event store** — Hash for compact saga state (50 MB hot), Stream for persistent event sourcing/history, TTL for auto-expiry, pub/sub for real-time notifications — perfect fit for transient saga state
3. **At-least-once execution (ACK model)** — simplest guarantee; service participants must be idempotent; exactly-once requires idempotent code + distributed consensus overhead not justified for 95% of use cases
4. **Exponential retry backoff** (10s, 20s, 40s) — prevents thundering herd on transient failures; gives system time to recover between retries
5. **Reverse-order compensation** — guaranteed by orchestrator state machine; ensures all forward steps are undone; no distributed consensus needed for ordering

### Biggest Technical Challenges
1. **Thundering herd on concurrent retries** — many jobs failing simultaneously → exponential backoff prevents simultaneous re-submission; critical for system stability under failure
2. **Saga stuck in retry loop** — `retry_count` keeps incrementing for same step → auto-cap at `max_retries`; after that, compensation → dead-letter; critical for system stability
3. **Compensation ordering correctness** — reverse-order guarantee must be maintained even with concurrent sagas, crashes, restarts; Lua script atomic state update ensures correctness

### Key Trade-offs
- **At-least-once vs. exactly-once**: At-least-once simpler, no consumer-side deduplication burden; exactly-once requires idempotent service code + distributed consensus overhead — chose at-least-once for operational simplicity
- **Central orchestrator vs. choreography**: Central orchestrator provides strong state visibility and coordination; choreography is more decentralized but makes global state tracking hard — chose central for sagas needing explicit state management and compensation ordering
- **Max retries cap**: 3 retries balances between allowing transient recovery and preventing runaway retries; adjustable per deployment; dead-letter after cap prevents pipeline blocking

### Potential Follow-up Questions
1. "How would you handle a saga that spans 20+ steps? Would the reverse-order compensation become complex?"
2. "What if a service participant's local transaction itself requires a mini-saga (nested saga)? How is that handled?"
3. "Can this design support long-running sagas that span multiple days or weeks?"
4. "What if the compensation action itself fails — do you have a fallback compensation or escalation path?"
5. "How does this compare to using a dedicated orchestration tool like Apache Airflow or Temporal for the same workload?"

### Design Rationale
The design prioritizes operational simplicity, low latency, and scalability. Redis provides the right set of features (Hash for compact state, Stream for event sourcing, TTL for auto-expiry, Lua for atomicity) without the overhead of a separate saga database or orchestrator framework. The compensation-based orchestrated model strikes the right balance: enough central control to guarantee correct compensation ordering and state tracking, while keeping participants decoupled and the system scalable. Exponential backoff and dead-letter queues are standard resilience patterns. The design handles 100K daily sagas on a single Redis node, scaling linearly with cluster size for extreme workloads.