# System Design: Distributed Job Scheduler

## 1. Problem Understanding

### Problem Statement
Design a distributed job scheduler that accepts job submissions, queues them, and dispatches them to worker nodes for execution. The system must support job priorities, retries with exponential backoff, dead-letter queues for failed jobs, schedule-dependent execution (cron-like), and scaling to millions of jobs per day across thousands of workers. Must provide at-least-once execution semantics, job progress tracking, and observability.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Job type** | CPU-bound (image processing, data transformation), I/O-bound (API calls, report generation), or lightweight (email notification, status update) |
| **Cron schedule frequency** | Minute-level (`0 * * * *`), hour-level (`0 9 * * 1-5`), or custom expressions |
| **Execution guarantee** | At-least-once (retry on failure) vs. exactly-once (deduplication required at consumer) |
| **Worker scale** | 100-5,000 nodes; each node runs 1-100 workers |
| **Job timeout** | 30s to 24h per job; long-running jobs split into chunks |

### Scope & Assumptions
- **In scope**: Job submission API, queue management, worker assignment, retry/dead-letter, basic scheduling (cron), metrics, admin API
- **Out of scope**: Job code execution environment (sandbox, container), job result aggregation, fine-grained priority queues (beyond 3 levels), real-time streaming jobs

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Job Submitter** | Service or user submits jobs; receives job_id and status |
| **Job Queue** | Persistent queue holding pending jobs |
| **Worker Node** | Executes jobs; reports status, heartbeats, completion |
| **Operations Center** | Monitors job pipeline, investigates failures, reschedules stuck jobs |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Submit job with payload, priority (high/normal/low), and optional schedule | P0 |
| FR2 | Queue job and assign to available worker | P0 |
| FR3 | Execute job on worker; report status (pending, running, completed, failed) | P0 |
| FR4 | Retry failed jobs with exponential backoff (configurable max retries) | P1 |
| FR5 | Dead-letter queue for jobs exceeding max retries | P1 |
| FR6 | Support cron-like scheduled execution (e.g., "every Monday at 9am") | P1 |
| FR7 | Job progress tracking (percentage complete, logs) | P1 |
| FR8 | Admin API: query job status, retry failed, cancel job | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Latency**: Job submission → queue entry ≤ 50ms | ≤ 50ms |
| NFR2 | **Throughput**: 1M jobs/day per cluster | 1M jobs/day (~12 jobs/sec) |
| NFR3 | **Availability**: 99.9% (queue available for submissions) | 99.9% |
| NFR4 | **Scalability**: Linear with worker count | N × single-node |
| NFR5 | **Job visibility**: Workers see new jobs within 1s of submission | ≤ 1s |

### Out of Scope
- Job code sandboxing or container isolation
- Real-time stream processing (use Kafka/Flink instead)
- Fine-grained priority beyond 3 levels (high/normal/low)
- Cross-job dependencies (DAG — use dedicated orchestrator)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Daily job submissions** | 1,000,000 | Given |
| **Peak QPS** | 15,000 | 1M / 65 sec avg; 5 min peak window |
| **Average QPS** | 3,000 | 1M / 333 min (8hr day) |
| **Concurrent jobs in flight** | 10,000 | 12/sec × 15 min avg duration |
| **Max retries per job** | 3 | Configurable; exponential backoff |
| **Dead-letter rate** | 5% | Empirical: flaky workers, transient failures |
| **Worker nodes** | 500 | Each runs ~20 workers |
| **Workers total** | 10,000 | 500 nodes × 20 workers |

### Read / Write Ratio
- **Write (job enqueue)**: 15K QPS — every submission writes to queue
- **Read (worker dequeue)**: 15K QPS — every job picked up once (plus retries)
- **Retry writes**: ~5K QPS (20% of jobs fail once, retry after backoff)
- **Ratio**: ~3:1 write-heavy (enqueue + retries vs. single dequeue)

### Storage Estimation
| Entity | Count | Size/Entry | Total |
|--------|-------|------------|-------|
| **Job records (hot)** | 10K in-flight + 100K daily | 512 bytes (id, payload, priority, schedule, status) | ~50 MB |
| **Dead-letter jobs** | 50K/month | 512 bytes | ~25 MB/month |
| **Job metadata (1yr)** | 365M | 512 bytes | ~180 GB/year (S3/ClickHouse) |
| **Metrics (1hr granularity)** | 10K jobs × 24 × 365 | 100 bytes | ~87 MB/year |
| **Total (hot)** | | | **~50 MB** (Redis/RabbitMQ) |
| **Total (cold)** | | | **~180 GB/year** (S3/ClickHouse) |

**Key observation**: Hot working set (50 MB) fits in Redis memory (typical 64-128 GB instance). Use Redis Stream for job queue + TTL for auto-expiry.

### Bandwidth Estimation
- **Inbound (job submission)**: 15K QPS × 1 KB (JSON payload) = **15 MB/s** (120 Mbps)
- **Outbound (worker ack)**: 15K QPS × 200 bytes (status update) = **3 MB/s** (24 Mbps)
- **Metrics egress**: 15K QPS × 100 bytes = **1.5 MB/s** (12 Mbps)

### Key Observations Influencing Architecture
1. **Hot state is tiny** (50 MB) — Redis cluster of 3 nodes easily handles; no sharding needed for core queue
2. **Throughput modest** (12 jobs/sec) — even single-node RabbitMQ or Redis Stream suffices; cluster for HA
3. **Long tails**: Some jobs run 24h; need worker capacity planning based on job duration distribution
4. **Dead-letter rate ~5%** — route to separate queue for manual triage; not part of hot path

---

## 4. API Design

### API Endpoints

#### Submit Job
```
POST /jobs
Content-Type: application/json

{
  "job_type": "image_processing",    # defined type or custom
  "priority": "normal",              # high | normal | low
  "schedule": "at(2024-01-15T10:00:00Z)"  # optional cron/at syntax; null = immediate
  "payload": { "image_id": "img:abc123", "params": { "format": "png", "size": "medium" } }
}
```

Response:
```json
{
  "job_id": "job:abc123",
  "status": "pending",
  "queued_at": "2024-01-15T10:00:00Z",
  "estimated_start": "2024-01-15T10:05:00Z",
  "expires_at": "2024-01-16T10:00:00Z"
}
```

#### Get Job Status
```
GET /jobs/{job_id}
```
Response:
```json
{
  "job_id": "job:abc123",
  "status": "running",    # pending | running | completed | failed | cancelled
  "progress": 45,         # 0-100 percentage
  "logs": ["Started processing", "Loaded image", "Applying filters"],
  "result": { "output_path": "s3://bucket/processed/img.png" },
  "completed_at": "2024-01-15T10:12:00Z",
  "error": "Timeout exceeded"  # if failed
}
```

#### Admin: Cancel Job
```
POST /jobs/{job_id}/cancel
```
Response: `{ "status": "cancelled", "cancelled_at": "2024-01-15T10:07:00Z" }`

#### Admin: Retry Failed Job
```
POST /jobs/{job_id}/retry
```
Response: `{ "status": "requeued", "new_job_id": "job:def456", "queued_at": "2024-01-15T10:07:00Z" }`

### Request / Response (Internal — Worker Dequeue)
Not a public API; worker calls this internally.

```
GET /jobs/dequeue?worker_id=worker:42&timeout=30
```
Response:
```json
{
  "job_id": "job:abc123",
  "job_type": "image_processing",
  "payload": { "image_id": "img:abc123", "params": {...} },
  "priority": "normal",
  "schedule": null,
  "max_retries": 3,
  "remaining_retries": 3,
  "expires_at": "2024-01-15T10:30:00Z"
}
```

### Authentication / Authorization
- **Submitter**: API key or JWT with scope `jobs:submit`
- **Worker**: mTLS + JWT with scope `jobs:execute`
- **Admin**: API key with scope `jobs:admin` (query, cancel, retry)

### Pagination / Filtering
- Not applicable for single job status or dequeue

### Idempotency
- Job submission is idempotent for same payload — duplicate `POST /jobs` with same job_type + payload may be deduplicated by client or produce duplicate job_id (idempotency handled at consumer)
- Job cancellation is idempotent — repeated cancels produce same result

### Error Handling
| Error Code | Meaning | Retryable |
|------------|---------|-----------|
| 200 | Job submitted/status retrieved | N/A |
| 400 | Invalid job_type, payload, schedule format | No |
| 404 | Job not found | No |
| 429 | Rate limit exceeded (submissions) | Yes (back off 1-2s) |
| 500 | Internal scheduler error | Yes (with exponential backoff) |
| 503 | Queue unavailable — retry submission | Yes (back off 2-5s) |

---

## 5. Data Model & Database Design

### Core Entities
| Entity | Fields | Type | Store |
|--------|--------|------|-------|
| **Job Record** | job_id, job_type, priority, schedule, payload, status, progress, created_at, started_at, completed_at, error, retry_count, max_retries | Hash | Redis Stream + Hash |
| **Dead-Letter Record** | job_id, original_payload, error, retries, moved_at | Hash | Redis Stream (separate consumer group) |
| **Worker Record** | worker_id, status (idle/busy/offline), last_heartbeat, capacity (max concurrent) | Hash | Redis Hash |
| **Job Metrics** | job_id, queue_time, start_time, end_time, duration, retries | Sorted Set | Redis Sorted Set (for analytics) |

### Database Selection
- **Primary store**: Redis Stream + Hash (job queue + records; sub-ms enqueue/dequeue, TTL, pub/sub for notifications)
- **Long-term analytics**: S3/ClickHouse (job history, duration distribution, failure rates — not on critical path)
- **Why Redis over alternatives**: Redis Stream: native backpressure, consumer groups for dead-letter, TTL support, pub/sub for real-time notifications; RabbitMQ: viable alternative but extra operational overhead; SQS: higher latency (~20ms vs < 1ms), per-request pricing at scale

### Schema Design (Redis Stream, key=jobs)
```
Job Stream:
  - Message ID: auto-generated `*0-XXXXX-YYYYYYYYYYYYYYYYYYYYYYYYYYYY` (milliseconds + random)
  - Fields: job_id, job_type, priority, schedule, payload (JSON), status, created_at, started_at, completed_at, error, retry_count, max_retries
```

### Schema Design (Redis Hash, key=job:{job_id})
```
Job Record:
  - job_id: STRING (primary key)
  - job_type: STRING (image_processing, email_send, data_transform, etc.)
  - priority: STRING (high | normal | low)
  - schedule: STRING (cron expression or "at(ISO_timestamp)" or null)
  - payload: STRING (JSON-serialized job-specific data)
  - status: STRING (pending | running | completed | failed | cancelled)
  - progress: INTEGER (0-100, percentage complete)
  - created_at: INTEGER (unix epoch)
  - started_at: INTEGER (unix epoch, null if not started)
  - completed_at: INTEGER (unix epoch, null if not completed)
  - error: STRING (if failed; e.g., "TimeoutExpired", "WorkerCrash")
  - retry_count: INTEGER (how many times retried)
  - max_retries: INTEGER (configurable, default 3)
  - expires_at: INTEGER (unix epoch; auto-remove after this time)
```

### Indexing Strategy
- **Primary key**: Redis Stream message ID + `job:{job_id}` hash key — native O(1) access
- **Status index**: Redis Sorted Set `job_metrics:progress` — sorted by `progress`; `ZRANGE` for progress tracking
- **Priority index**: Redis Sorted Set `job_queue:priority` — sorted by priority (high=1, normal=2, low=3) then `created_at`; `ZPOP` for dequeue with priority ordering
- **Schedule index**: Not indexed in Redis (cron evaluated by scheduler worker); jobs with schedule → delayed queue

### Partitioning / Sharding
- **Per-cluster** — no sharding needed for core queue (50 MB hot state, single Redis cluster suffices)
- **Multi-tenant**: Each tenant gets logical queue prefix (`tenant:X:jobs`) within same Redis Stream; logical isolation via key prefix
- **Consumer groups**: Redis Stream consumer groups per priority (high/normal/low) — each worker group dequeues its priority level

### Data Lifecycle
- **Job enqueue**: `XADD jobs * fields` → immediately visible to workers; TTL 24h (auto-remove if unclaimed)
- **Worker dequeue**: `XREAD CONSUMER GROUP` with `BLOCK 30000` (30s timeout); if no job, return null → worker polls again
- **Job execution**: Worker processes job → updates status via `HSET job:{job_id} ...` → acknowledges to Redis Stream (`XACK`)
- **Retry**: On failure, increment `retry_count`; if `< max_retries`, `XADD dead_letter * fields` → re-enqueue after backoff; if `≥ max_retries`, move to dead-letter queue permanently
- **Dead-letter**: Separate Stream `dead_letter Jobs` with consumer group `manual-triage`; ops team reviews and decides

---

## 6. High-Level Architecture

```mermaid
graph TB
    Submitter[Job Submitter] -->|POST /jobs| LB[Load Balancer]
    LB -->|HTTPS| Scheduler[Job Scheduler Service]
    Scheduler -->|XADD| Redis[Redis Stream (jobs)]
    Redis -->|XREAD| Worker[Worker Nodes]
    Redis -->|XACK| Scheduler[Ack]
    Redis -->|XCLAIM| Scheduler[Retry Handler]
    Redis -->|XREAD| DeadLetter[Dead-Letter Consumer]
    Scheduler -->|Metrics| Prom[Prometheus]
    Prom -->|Alerts| Alert[Alertmanager]
    
    style Scheduler fill:#ff69b4,stroke:#333,stroke-width:2px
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
- **Job Scheduler Service**: Accepts submissions → writes to Redis Stream → manages consumer groups → handles retries/dead-letter
- **Redis Stream**: Job queue backbone; persistent, backpressure-supported, consumer groups for priority & dead-letter
- **Worker Nodes**: Poll Redis Stream (dequeue) → execute job → acknowledge (XACK) → update job status
- **Load Balancer**: Routes job submissions across scheduler instances; health checks for scheduler/worker availability

### Communication Patterns
- **Synchronous**: Submitter → LB → Scheduler → Redis → Response (job submission: ≤ 50ms)
- **Asynchronous**: Scheduler → Redis Stream → Worker (dequeue + execute); Worker → Redis → Scheduler (ack/nack); Scheduler → Redis → Dead-Letter (failed jobs); Redis → Prometheus (metrics exporter); Redis → Alertmanager (alerts)

### Technology Choices
- **Redis Stream**: Native queue; `XADD` enqueue, `XREAD CONSUMER GROUP` dequeue, `XACK` acknowledgement, `XCLAIM` retry, consumer groups for dead-letter
- **Scheduler**: Go or Rust (low-latency, concurrent; ~0.05ms enqueue, ~0.1ms dequeue)
- **Worker**: Any language; poll Redis Stream with `BLOCK 30000` (30s timeout); process job → `XACK`
- **Priority**: Redis Stream consumer groups — one per priority level (high/normal/low); workers subscribe to preferred group

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Job Submission and Dequeue
1. Submitter sends `POST /jobs` → Scheduler validates → `XADD jobs * job_id ... priority ... status pending` → returns `job_id` to submitter
2. Scheduler writes to Redis Stream → message immediately visible to all consumer groups
3. Worker (normal priority group) does `XREAD CONSUMER GROUP normal GROUP worker:42 STREAM jobs COUNT 1 BLOCK 30000`
4. If job available: worker receives job message → `ackId = job message ID` → processes job (execute code, update DB, etc.)
5. After processing: `XACK jobs ackId` → Redis marks job as acknowledged; Scheduler updates job status to `completed` (or `failed` if exception)
6. If job fails during processing: worker does NOT `XACK` → Redis message remains pending → after retry timeout, scheduler `XCLAIM` message to same or different worker group with `remaining_retries - 1`
7. If `retry_count ≥ max_retries`: message moved to dead-letter Stream `dead_letter jobs` with consumer group `manual-triage`; ops team reviews

### Concurrency Handling
- **Stream consumer groups**: Each group independently reads from the same Stream; offset tracking per group → no duplicate processing within same group
- **Idempotent job execution**: Worker must make job execution idempotent (same result on repeated runs); deduplication at consumer required for exactly-once
- **Retries with backoff**: `XCLAIM` with `retry_delay` = `2^remaining_retries * 10s` (10s, 20s, 40s); prevents thundering herd on transient failures
- **Dead-letter separation**: After max retries, job moved out of hot path → manual triage queue; prevents failed jobs from blocking healthy job pipeline

### Consistency Model
- **Job status**: Eventual — Redis Stream + ACK provides at-least-once; exactly-once requires deduplication at consumer (idempotent job code)
- **Retry scheduling**: Exact — `XCLAIM` with explicit `retry_delay`; scheduler tracks `retry_count` per job
- **Consumer group offset**: Stored per group; on restart, resume from last committed offset → at-least-once guarantee

### Caching Strategy
- **Job metadata**: Redis Hash (always current; source of truth, no separate cache)
- **Progress updates**: Not cached (streamed via Redis Pub/Sub to monitoring dashboards)
- **Priority re-ranking**: Not cached (dynamically computed from `priority` field + `created_at`)

### Asynchronous Processing
- **Job enqueue → worker**: Redis Stream → immediate (≤ 50ms); worker polling loop (30s block timeout)
- **Worker → job status**: `XACK` → Scheduler updates Hash → Redis Pub/Sub notifies monitoring
- **Retry → re-enqueue**: `XCLAIM` after backoff → new consumer group sees job; or scheduler re-`XADD` to main stream
- **Dead-letter → ops**: Separate Stream → consumer group `manual-triage`; periodic review; no impact on hot path

### Failure Scenarios
| Failure | Detection | Recovery |
|---------|-----------|----------|
| **Worker crash mid-job** | No `XACK` within retry timeout (configurable, default 1h) | `XCLAIM` to different worker; increment `retry_count`; if `≥ max_retries` → dead-letter |
| **Scheduler crash** | Health check failure (5s) | New scheduler instance reads Redis Stream from offset; no job loss (Stream persists) |
| **Redis Stream lag** | Consumer lag metric > 100 messages | Scale out Redis cluster; add more consumer groups/workers; increase memory |
| **Consumer group lag** | Lag > 30s (no new jobs consumed) | Add new consumer group; increase worker count; check for dead-letter buildup |
| **Job stuck in retry loop** | `retry_count` keeps incrementing | Cap at `max_retries` (default 3); after that, move to dead-letter automatically |

### Bottleneck Analysis
1. **Redis Stream enqueue**: ~50K msg/sec per node → 1M jobs/day ≈ 12 msg/sec → trivial for single Redis node
2. **Worker dequeue latency**: ~1-5ms per `XREAD` → 12 jobs/sec → trivial; 30s block timeout dominates, not latency
3. **Lua script for status update**: ~0.5ms per `HSET` → negligible
4. **Consumer group coordination**: Redis handles natively; no external coordination service needed

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
| Metric | Single Node | 3-Node Cluster | 500-Node Fleet | Scaling Factor |
|--------|-------------|----------------|-----------------|----------------|
| **QPS (enqueue)** | 50K | 150K | 2M+ | 40×+ |
| **QPS (dequeue)** | 50K | 150K | 2M+ | 40×+ |
| **Concurrent jobs** | 10K | 30K | 500K | 50× |
| **Cost** | $0.10/hr | $0.30/hr | $50/hr | 500× |

**Scaling procedure**: Add Redis node → Stream auto-shards (8+ partitions); add scheduler instance → register with same Redis; add worker nodes → new consumer groups; linear scaling as each addition adds ~5K QPS and ~2K concurrent jobs.

### Load Balancing
- **Submitter-side**: Consistent hashing on job type → scheduler instance; or round-robin LB
- **Worker dequeue**: Each consumer group independent → no coordination; workers scale linearly (add group → more throughput)
- **Scheduler instance**: Client-side consistent hashing or DNS round-robin; health-checked via LB

### Fault Tolerance
- **Redis Stream persistence**: `AppendOnlyFile` (AOF) enabled → survives restarts; message loss < 1 in 1M
- **Scheduler failure**: New instance reads Stream from saved offset; no job loss; consumer groups maintain their offsets
- **Worker failure**: `XCLAIM` after timeout reassigns job; `retry_count` incremented; if `≥ max_retries` → dead-letter
- **Consumer group offset**: Redis tracks per-group offset; on restart, resume from last committed → at-least-once

### Availability & DR
- **RTO (Recovery Time Objective)**: < 30s (new scheduler reads Stream offset; no data loss)
- **RPO (Recovery Point Objective)**: < 1 message (Stream AOF; minimal lag)
- **Multi-region**: Cross-region Redis replication (Stream is replicated); same job schema; per-region consumer groups; global admin views aggregate across regions

### Performance Optimization
- **Lua script for status update**: Atomic `HSET` + `XACK` in single EVAL → 1 round-trip instead of 2
- **Consumer group priority**: Three groups (high/normal/low) → workers self-select; no central scheduler needed for priority ordering beyond group assignment
- **Pipeline mode**: Workers batch-process multiple jobs per poll cycle → amortize Redis round-trip overhead
- **Key prefix partitioning**: `tenant:X:jobs` → logical isolation without separate Streams; reduces admin overhead

---

## 9. Security & Data Protection

### Authentication (Optional)
- **Job Submitter**: API key or JWT with scope `jobs:submit`
- **Worker**: mTLS + JWT with scope `jobs:execute`
- **Admin**: API key with scope `jobs:admin` (query, cancel, retry)

### Authorization (Optional)
- **Submitter**: Can view own jobs; cannot view other users' jobs (per-key prefix isolation)
- **Worker**: Can view/process jobs assigned to its consumer group; cannot access other priority groups
- **Admin**: Can query all jobs; cancel/retry any job; cannot modify job payload or payload fields

### Data Encryption (Optional)
- **In-transit**: TLS 1.2+ between all parties
- **At-rest**: Redis `ACTIVE EXPIRE` + encrypted volumes on nodes; job payload may contain sensitive data (encrypt client-side before submission)

### PII / Sensitive Data
- **Job payload**: May contain user IDs, image IDs, report parameters — encrypt client-side or at REST via Redis `SIMPLEAUTH` + TLS
- **Job ID**: Opaque identifier; no PII embedded
- **Error messages**: Sanitize before logging; do not leak stack traces or payload details to audit logs

### Abuse Prevention
- **Rate limiting**: Per-API-key submission quota (100 jobs/min); excess rejected with 429
- **Job size limit**: Max 100 KB per payload; larger jobs split into chunks (multi-part upload)
- **Retry bomb**: Max 3 retries per job (configurable); after that, dead-letter — prevents runaway retries
- **Consumer group starvation**: Fair scheduling; each priority group gets proportional throughput; starvation prevented by round-robin group creation

### Audit Logging
- **Logged events**: Job submitted, started, completed, failed, cancelled, retried, moved to dead-letter, admin actions (cancel/retry)
- **Storage**: Scheduler → Kafka → S3 (immutable, 7-year retention with Glacier deep archive)
- **Access**: Read-only via Athena; alerts on unusual patterns (e.g., sudden spike in failures for a job type, dead-letter rate > 20%)

---

## 10. Observability & Operations

### Metrics (Prometheus)
| Metric | Type | Description |
|--------|------|-------------|
| `jobs_submitted_total` | Counter | Total job submissions (per priority) |
| `jobs_active` | Gauge | Currently running jobs (across all workers) |
| `jobs_completed_total` | Counter | Successfully completed jobs |
| `jobs_failed_total` | Counter | Jobs that failed (before max retries) |
| `jobs_dead_letter_total` | Counter | Jobs moved to dead-letter queue |
| `jobs_retry_count` | Histogram | Number of retries per job (distribution) |
| `jobs_queue_depth` | Gauge | Current depth of Redis Stream (pending jobs) |
| `scheduler_latency_ms` | Histogram | Enqueue + dequeue latency p99 |
| `worker_heartbeat` | Gauge | Last heartbeat per worker (liveness) |

### Logging (Structured JSON)
```json
{"time":"2024-01-15T10:00:00Z","level":"INFO","event":"job_completed","job_id":"job:abc123","duration_seconds":32,"output":"s3://bucket/result.png","worker_id":"worker:42"}
```

### Distributed Tracing (OpenTelemetry)
- **Trace context**: W3C TraceContext from submitter → scheduler → Redis → worker → completion → response
- **Spans**: Job submission span (10-50ms), Enqueue span (1-5ms), Dequeue span (1-3ms), Job execution span (varies 1s-3600s), ACK/NACK span (1-5ms), Completion span (1-10ms)
- **Sampling**: 100% for failed jobs (investigation); 20% for successful jobs

### Alerting
| Alert | Condition | Severity |
|-------|-----------|----------|
| `jobs_queue_depth_spike` | depth > 10K for 10 min (backlog building) | warning |
| `jobs_failure_rate` | failed/total > 10% for 5 min (job type unhealthy) | warning |
| `jobs_dead_letter_rate` | dead_letter/total > 5% for 10 min | warning |
| `scheduler_latency_high` | p99 latency > 100ms for 5 min | warning |
| `worker_heartbeat_missing` | no heartbeat > 30s from worker | critical |

### Operational Recovery
1. **Scheduler crash**: New instance reads Redis Stream from saved offset; consumer groups maintain offsets; no job loss
2. **Redis Stream corruption**: AOF recovery → replay from last checkpoint; job state reconstructible from Hash records
3. **Worker cluster down**: `XCLAIM` reassigns jobs to new workers; `retry_count` incremented; dead-letter if `≥ max_retries`
4. **Dead-letter buildup**: Ops team reviews; manually re-enqueue valid jobs; permanently failed jobs archived; investigate root cause (worker bug, timeout config too low)

---

## 11. Trade-offs & Design Decisions

| Decision | Chosen | Rejected | Rationale |
|----------|--------|----------|-----------|
| **Queue technology** | Redis Stream | RabbitMQ, SQS, Kafka Streams | Redis Stream: native TTL, consumer groups (dead-letter), pub/sub notifications, sub-ms latency, open-source, no per-request pricing. RabbitMQ: viable, extra operational overhead. SQS: higher latency (~20ms), cost-per-request at 1M scale. Kafka Streams: overkill for job queue (stream processing use case). |
| **Execution guarantee** | At-least-once (ACK model) | Exactly-once (idempotent consumer) | At-least-once: simpler, no deduplication burden on job code; sufficient for most jobs (retry on transient failure). Exactly-once: requires idempotent job code + distributed consensus — overhead not justified for 95% of use cases. |
| **Priority scheme** | 3 levels (high/normal/low) + consumer groups | Continuous priority score, 5+ levels | 3 levels: simple, sufficient for most workloads; workers self-select group; no central scheduler needed for ordering. Continuous: finer granularity but more complex consumer management, harder to tune. |
| **Retry backoff** | Exponential (10s, 20s, 40s) | Linear (10s each), Fixed window | Exponential: prevents thundering herd on transient failures; backoff gives system time to recover. Linear: simpler but can overwhelm system if many jobs fail simultaneously. Fixed window: too rigid; either too short (no recovery) or too long (excessive delay). |
| **Dead-letter handling** | Separate Stream + manual triage | Auto-requeue after max retries, auto-cancel | Separate: ops team reviews before decision; prevents accidentally re-enqueueing permanently failed jobs. Auto-requeue: simpler but risks re-introducing failing jobs into pipeline. |

**Bottlenecks & Limitations**:
- **Max retries cap**: 3 retries may not suffice for deeply flaky environments; increase to 5-7 if needed (still manageable with dead-letter after cap)
- **Job duration variance**: Some jobs 1s, some 24h — worker capacity planning based on median/percentile; long-running jobs should support heartbeat/progress updates
- **Consumer group lag**: If all workers in a group are slow, lag builds; mitigate by adding more consumer groups (e.g., split high priority into 2 groups)
- **Very high throughput (> 100K jobs/sec)**: Single Redis node may saturate; scale to 2-3 node cluster with Stream partitions

**Future Improvements**:
- **Job DAG dependencies**: Support job dependencies (job B starts after job A completes) — use dedicated orchestrator (Airflow, Prefect) instead of inline
- **Priority inheritance**: Low-priority job blocked by high-priority stream — implement fair scheduling across groups
- **Job progress WebSockets**: Real-time progress UI via Redis Pub/Sub → WebSocket server → client
- **Spot worker integration**: Low-priority jobs on spot/preemptible VMs; checkpoint state; graceful shutdown signal

---

## Interview Summary

### Core Architectural Decisions
1. **Redis Stream as queue backbone** — native TTL, consumer groups (priority + dead-letter), pub/sub notifications, sub-ms enqueue/dequeue; eliminates need for separate message broker
2. **At-least-once execution (ACK model)** — simplest guarantee; job code must be idempotent; exactly-once requires consumer-side deduplication overhead not justified for 95% of use cases
3. **3-level priority + consumer groups** — high/normal/low groups self-select; workers subscribe to preferred group; no central scheduler needed for priority ordering; simpler than continuous priority scores
4. **Exponential retry backoff** (10s, 20s, 40s) — prevents thundering herd on transient failures; gives system time to recover between retries
5. **Dead-letter queue (separate Stream + manual triage)** — after max retries, job moved out of hot path; ops team reviews before re-enqueue decision; prevents failed jobs from blocking healthy pipeline

### Biggest Technical Challenges
1. **Thundering herd on concurrent retries** — many jobs failing simultaneously → exponential backoff prevents simultaneous re-submission; critical for system stability under failure
2. **Consumer group lag under variable job durations** — some jobs 1s, some 24h — capacity planning based on job duration distribution; heartbeat/progress updates help monitor long-running jobs
3. **Idempotent job code requirement** — at-least-once guarantee means duplicate execution; developers must design idempotent handlers or use deduplication keys

### Key Trade-offs
- **At-least-once vs. exactly-once**: At-least-once simpler, no consumer-side deduplication burden; exactly-once requires idempotent job code + distributed consensus overhead — chose at-least-once for operational simplicity
- **3-level priority vs. continuous priority**: 3 levels sufficient for most workloads; continuous granularity adds consumer management complexity without proportional benefit — chose simplicity
- **Dead-letter manual triage vs. auto-requeue**: Manual triage prevents re-introducing failing jobs; auto-requeue simpler but risks pipeline disruption — chose safety (manual review) for production systems

### Potential Follow-up Questions
1. "How would you handle a job that takes 24 hours? Would you support progress updates and preemption?"
2. "What if the job failure rate is 30% — would you increase max_retries, or is the dead-letter rate too high?"
3. "Can this design support job dependencies (job B starts after job A completes)?"
4. "How do you prevent consumer group starvation when one priority level has more submissions than others?"
5. "How does this compare to using a dedicated orchestrator like Airflow or Prefect for the same workload?"

### Design Rationale
The design prioritizes operational simplicity, low latency, and scalability. Redis Stream provides the right set of features (TTL, consumer groups, pub/sub, persistence) without the overhead of a separate message broker. The at-least-once guarantee balances correctness with simplicity — most jobs can tolerate retries on transient failures, and idempotent code is the industry standard. Three priority levels with consumer groups strike the right balance between expressiveness and operational complexity. Exponential backoff and dead-letter queues are standard patterns for resilience under failure. The design handles 1M jobs/day on a single Redis node, scaling linearly with cluster size for extreme workloads.