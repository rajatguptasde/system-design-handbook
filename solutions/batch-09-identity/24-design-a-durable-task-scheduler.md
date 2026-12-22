# System Design: Durable Task Scheduler

## 1. Problem Understanding

### Problem Statement
Design a durable, scalable task scheduler that can execute millions of scheduled tasks (one-time and recurring) reliably across a distributed fleet. The system must guarantee that every due task runs at least once, handle retries with exponential backoff, support pause/resume/cancel operations, and provide execution history. This is essentially a distributed cron system that survives machine failures, network partitions, and scheduler crashes without missing or duplicating task executions beyond the at-least-once guarantee.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What is the scale of active schedules? | 100 million active schedules (jobs) |
| What is the average runs per schedule per day? | 10 runs/day average |
| What are the task types? | HTTP callbacks, internal service invocations, shell commands, lambda functions |
| What is the delivery guarantee? | At-least-once (exactly-once not achievable without idempotent handlers) |
| What is the acceptable latency for task start? | Within a few seconds of scheduled time |
| Do we need timezone and DST support? | Yes, named timezones (IANA) with DST transition handling |
| What is the retention period for execution history? | 30 days |
| What is the peak-to-average ratio? | 10x at top of hour (minute 0) due to cron expressions |
| Can tasks have priorities? | Yes, priority queue for execution ordering |
| Do we need catch-up for missed runs during outages? | Yes, per-schedule policy: run all missed, run latest only, or skip |

### Scope & Assumptions
**In Scope:**
- Schedule creation (one-time at timestamp, recurring with cron expression + timezone)
- Task dispatch to worker fleet with retries and backoff
- Pause, resume, cancel operations
- Execution history and status querying
- Distributed locking for exactly-once dispatch semantics
- Timezone-aware scheduling with DST handling
- Catch-up policies for missed executions
- Priority-based execution ordering

**Out of Scope:**
- Task implementation/execution environment (assumed to be handled by workers)
- Complex workflow orchestration (DAGs, dependencies) — this is a scheduler, not an orchestrator
- Multi-region active-active (single region with DR)
- User-facing dashboard (API only)
- Task result storage beyond status/error (payloads stored externally)

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **API Client** | Creates, manages, and monitors schedules via REST API |
| **Scheduler Service** | Owns shards, scans due indexes, dispatches runs |
| **Worker Fleet** | Executes task handlers, reports status, heartbeats |
| **Coordination Service** | Manages shard leases (etcd/ZooKeeper) |
| **Admin/Operator** | Monitors system health, manages DLQ, configures policies |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Create one-time schedule (run at specific timestamp) | P0 |
| FR2 | Create recurring schedule (cron expression + IANA timezone) | P0 |
| FR3 | Dispatch task to worker fleet at scheduled time (± few seconds) | P0 |
| FR4 | Retry failed tasks with exponential backoff (configurable max attempts) | P0 |
| FR5 | Pause, resume, cancel schedules | P0 |
| FR6 | Query execution history with pagination and filtering | P0 |
| FR7 | Manual trigger (ad-hoc run) for any schedule | P1 |
| FR8 | Per-schedule catch-up policy (all missed / latest only / skip) | P1 |
| FR9 | Priority queue for task execution ordering | P1 |
| FR10 | Timezone and DST transition handling (skip/repeat logic) | P1 |
| FR11 | Distributed locking to prevent duplicate dispatch | P0 |
| FR12 | Task timeout enforcement and lease-based worker heartbeats | P0 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Availability** | 99.99% (scheduler), 99.9% (API) |
| NFR2 | **Dispatch Latency** | Task starts within 5 seconds of scheduled time (p99) |
| NFR3 | **Throughput** | 11,600 tasks/sec average, 116,000 tasks/sec peak |
| NFR4 | **Durability** | Zero missed runs due to scheduler/worker failure |
| NFR5 | **Scalability** | Horizontal scaling to 100M+ schedules |
| NFR6 | **Consistency** | At-least-once execution; run records strongly consistent |
| NFR7 | **Retention** | Execution history retained for 30 days |
| NFR8 | **Fault Tolerance** | Survive loss of any single machine (scheduler, worker, coordinator) |
| NFR9 | **Observability** | Metrics, logs, traces for all critical paths |

### Out of Scope
- Workflow/DAG orchestration (use Step Functions / Temporal for that)
- Task result payload storage (only status, error, timestamps)
- Multi-region active-active scheduling
- Real-time streaming triggers (event-driven, not time-driven)
- Human-in-the-loop approval workflows

---

## 3. Capacity Estimation

### Assumptions (Stated, Not Measured)
| Parameter | Value | Source |
|-----------|-------|--------|
| Active schedules (jobs) | 100 million | Given |
| Average runs per schedule per day | 10 | Given |
| Average task duration | 30 seconds | Given |
| Peak-to-average ratio | 10x (at minute 0) | Cron expression pattern |
| Schedule definition size | 1 KB | JSON + cron + metadata |
| Run record size | 200 bytes | Status, timestamps, error |
| History retention | 30 days | Requirement |
| Worker concurrency | 50 tasks/host | Reasonable for I/O-bound tasks |
| Scheduler scan interval | 1 second | Balance latency vs load |
| Shard count | 1,024 | Power of 2, good distribution |

### Computed Numbers

#### Throughput
```
Daily runs = 100M schedules × 10 runs/day = 1 billion runs/day
Average RPS = 1,000,000,000 / 86,400 ≈ 11,574 runs/sec
Peak RPS (10x) = ~115,740 runs/sec
```

#### Concurrency
```
Average concurrent runs = 11,574 runs/sec × 30 sec = 347,220
Worker hosts needed (avg) = 347,220 / 50 ≈ 6,945 hosts
Worker hosts needed (peak) = 3,472,200 / 50 ≈ 69,444 hosts
```

#### Storage
```
Schedule definitions = 100M × 1 KB = 100 GB
Daily run records = 1B × 200 bytes = 200 GB/day
30-day history = 200 GB × 30 = 6 TB
Due index (sharded) ≈ 100M × (shard_id + next_run_at + job_id) ≈ 50 GB
Total primary storage ≈ 6.15 TB + indexes/replication
```

#### Bandwidth
```
Scheduler → DB: 1,024 shards × 1 scan/sec × ~100 rows = 100K rows/sec read
Scheduler → Queue: 115K messages/sec peak publish
Worker → DB: 115K heartbeats/sec peak + status updates
```

### Key Observations Influencing Architecture
1. **Scanning 100M rows/second is impossible** → Must use time-ordered index with range scans per shard
2. **10x peak at minute 0** → Queue between scheduler and workers absorbs burst; workers pull at steady rate
3. **6 TB history** → Partition run history by time (daily partitions); archive old partitions to cold storage
4. **347K concurrent runs** → Workers must be stateless, horizontally scalable, with lease-based heartbeats
5. **Zero missed runs requirement** → Durable queue + outbox pattern + unique run keys + shard leases

---

## 4. API Design

### API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/schedules` | Create a new schedule (one-time or recurring) |
| `GET` | `/api/v1/schedules/{scheduleId}` | Get schedule definition and next run time |
| `PATCH` | `/api/v1/schedules/{scheduleId}` | Update schedule (pause/resume/cancel, modify) |
| `DELETE` | `/api/v1/schedules/{scheduleId}` | Delete schedule and future runs |
| `GET` | `/api/v1/schedules/{scheduleId}/runs` | List execution history (paginated, filtered) |
| `POST` | `/api/v1/schedules/{scheduleId}/trigger` | Manual ad-hoc trigger |
| `GET` | `/api/v1/schedules` | List schedules with filters (status, owner, tags) |

### Request / Response Payloads

#### Create Schedule (POST /api/v1/schedules)
```json
{
  "name": "daily-report-generation",
  "owner": "analytics-team",
  "schedule": {
    "type": "CRON",
    "expression": "0 2 * * *",
    "timezone": "America/Los_Angeles"
  },
  "handler": {
    "type": "HTTP",
    "url": "https://internal-api.company.com/reports/generate",
    "method": "POST",
    "headers": { "Authorization": "Bearer {{SECRET:report-token}}" },
    "payload": { "reportType": "daily", "format": "pdf" }
  },
  "timeoutSec": 300,
  "retryPolicy": {
    "maxAttempts": 3,
    "initialBackoffSec": 60,
    "maxBackoffSec": 3600,
    "backoffMultiplier": 2.0
  },
  "catchUpPolicy": "LATEST_ONLY",
  "priority": 50,
  "tags": { "team": "analytics", "env": "prod" }
}
```

**Response (201 Created):**
```json
{
  "scheduleId": "sched_abc123def456",
  "name": "daily-report-generation",
  "status": "ACTIVE",
  "nextRunAt": "2026-12-07T02:00:00-08:00",
  "createdAt": "2026-12-06T10:30:00Z"
}
```

#### List Runs (GET /api/v1/schedules/{scheduleId}/runs?limit=20&status=FAILED&cursor=...)
```json
{
  "runs": [
    {
      "runId": "run_xyz789",
      "scheduleId": "sched_abc123def456",
      "scheduledAt": "2026-12-06T02:00:00-08:00",
      "startedAt": "2026-12-06T02:00:03Z",
      "finishedAt": "2026-12-06T02:00:45Z",
      "attempt": 1,
      "status": "SUCCEEDED",
      "workerId": "worker-i-0a1b2c3d",
      "error": null
    }
  ],
  "nextCursor": "eyJvZmZzZXQiOjIwfQ==",
  "hasMore": true
}
```

#### Manual Trigger (POST /api/v1/schedules/{scheduleId}/trigger)
```json
{
  "payloadOverride": { "reportType": "daily", "format": "csv" },
  "idempotencyKey": "manual-trigger-2026-12-06-abc123"
}
```

**Response (202 Accepted):**
```json
{
  "runId": "run_manual_abc123",
  "status": "QUEUED",
  "queuedAt": "2026-12-06T10:35:00Z"
}
```

### Authentication / Authorization
- **Authentication**: JWT Bearer tokens validated at API Gateway
- **Authorization**: RBAC — `scheduler:write` for create/update/delete, `scheduler:read` for list/get
- **Ownership**: Schedules scoped to owner (team/service); cross-owner access requires admin role

### Pagination / Filtering
- **Cursor-based pagination** for runs (ordered by `scheduledAt` DESC)
- **Filters**: `status` (PENDING/RUNNING/SUCCEEDED/FAILED/CANCELLED), `attempt`, `startedAt` range
- **Default limit**: 50, max 500

### Idempotency
- **Schedule creation**: Client-provided `idempotencyKey` (optional) deduplicates creates
- **Manual trigger**: Requires `idempotencyKey` to prevent duplicate ad-hoc runs
- **Run dispatch**: Unique constraint on `(scheduleId, scheduledAt)` prevents duplicate run records

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| 400 | Invalid cron expression, timezone, payload | No |
| 401 | Invalid/expired JWT | No |
| 403 | Insufficient permissions | No |
| 404 | Schedule not found | No |
| 409 | Idempotency key conflict (different payload) | No |
| 429 | Rate limit exceeded | Yes (with backoff) |
| 500 | Internal error | Yes |
| 503 | Scheduler/queue unavailable | Yes |

---

## 5. Data Model & Database Design

### Core Entities

```mermaid
erDiagram
    SCHEDULE ||--o{ RUN : "has"
    SCHEDULE {
        string schedule_id PK
        string owner
        string name
        json schedule_config
        string timezone
        json handler_config
        int timeout_sec
        json retry_policy
        string catch_up_policy
        int priority
        string status
        timestamp next_run_at
        timestamp created_at
        timestamp updated_at
    }
    RUN {
        string schedule_id PK
        timestamp scheduled_at PK
        string run_id
        int attempt
        string status
        string worker_id
        timestamp lease_expires_at
        timestamp started_at
        timestamp finished_at
        string error
        json payload_override
    }
    DUE_INDEX {
        int shard_id PK
        timestamp next_run_at PK
        string schedule_id PK
    }
    OUTBOX {
        bigint id PK
        string aggregate_id
        string event_type
        json payload
        timestamp created_at
        boolean sent
    }
```

### Database Selection

| Data | Store | Justification |
|------|-------|---------------|
| **Schedules, Runs, Due Index** | **PostgreSQL (Aurora)** | Strong consistency for run records, ACID transactions for dispatch (insert run + update next_run_at), range scans on time-ordered index, mature tooling |
| **Shard Leases / Coordination** | **etcd** | Consensus-backed leases with TTL, watch notifications for lease changes, fencing tokens for correctness |
| **Task Queue** | **Amazon SQS (FIFO)** | Delivery delay (up to 15 min), visibility timeout, dead-letter queue, at-least-once, ordering per schedule |
| **Cache (Hot Schedules, Next Run Times)** | **ElastiCache Redis** | Sub-millisecond reads for API, TTL-based expiry, pub/sub for cache invalidation |
| **Execution Logs / Large Payloads** | **S3** | Cost-effective storage for handler payloads, response bodies, debug logs |
| **Metrics / Time-Series** | **CloudWatch / Prometheus** | Built-in integration, alerting, dashboards |

### Schema Design (PostgreSQL)

```sql
-- Schedules table
CREATE TABLE schedules (
    schedule_id       VARCHAR(64) PRIMARY KEY,
    owner             VARCHAR(128) NOT NULL,
    name              VARCHAR(256) NOT NULL,
    schedule_type     VARCHAR(16) NOT NULL CHECK (schedule_type IN ('ONCE', 'CRON')),
    cron_expression   VARCHAR(128),           -- NULL for ONCE
    run_at            TIMESTAMPTZ,            -- For ONCE schedules
    timezone          VARCHAR(64) NOT NULL,   -- IANA tz, e.g., 'America/Los_Angeles'
    handler_type      VARCHAR(32) NOT NULL,   -- HTTP, LAMBDA, COMMAND, etc.
    handler_config    JSONB NOT NULL,         -- URL, method, headers, payload, etc.
    timeout_sec       INT NOT NULL DEFAULT 300,
    retry_policy      JSONB NOT NULL,         -- maxAttempts, backoff config
    catch_up_policy   VARCHAR(32) NOT NULL DEFAULT 'LATEST_ONLY',
    priority          INT NOT NULL DEFAULT 50, -- 0-100, higher = more urgent
    status            VARCHAR(32) NOT NULL DEFAULT 'ACTIVE',
    next_run_at       TIMESTAMPTZ NOT NULL,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    version           BIGINT NOT NULL DEFAULT 1  -- Optimistic locking
);

-- Indexes for schedules
CREATE INDEX idx_schedules_owner_status ON schedules(owner, status);
CREATE INDEX idx_schedules_next_run ON schedules(next_run_at) WHERE status = 'ACTIVE';

-- Due index (time-ordered, sharded)
CREATE TABLE due_index (
    shard_id          INT NOT NULL,
    next_run_at       TIMESTAMPTZ NOT NULL,
    schedule_id       VARCHAR(64) NOT NULL,
    PRIMARY KEY (shard_id, next_run_at, schedule_id)
) PARTITION BY HASH (shard_id);

-- Create 1024 partitions
-- (In practice, use pg_partman or declarative partitioning)

-- Runs table (partitioned by day for retention)
CREATE TABLE runs (
    schedule_id       VARCHAR(64) NOT NULL,
    scheduled_at      TIMESTAMPTZ NOT NULL,
    run_id            VARCHAR(64) NOT NULL,
    attempt           INT NOT NULL DEFAULT 1,
    status            VARCHAR(32) NOT NULL,  -- PENDING, RUNNING, SUCCEEDED, FAILED, CANCELLED
    worker_id         VARCHAR(64),
    lease_expires_at  TIMESTAMPTZ,
    started_at        TIMESTAMPTZ,
    finished_at       TIMESTAMPTZ,
    error             TEXT,
    payload_override  JSONB,
    PRIMARY KEY (schedule_id, scheduled_at)
) PARTITION BY RANGE (scheduled_at);

-- Daily partitions for runs (auto-managed by pg_partman)
-- Retention: drop partitions older than 30 days

-- Outbox table for reliable event publishing
CREATE TABLE outbox (
    id                BIGSERIAL PRIMARY KEY,
    aggregate_id      VARCHAR(64) NOT NULL,   -- schedule_id
    event_type        VARCHAR(64) NOT NULL,   -- RUN_DISPATCHED, RUN_COMPLETED, etc.
    payload           JSONB NOT NULL,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    sent_at           TIMESTAMPTZ
);

CREATE INDEX idx_outbox_unsent ON outbox(created_at) WHERE sent_at IS NULL;
```

### Partitioning / Sharding Strategy

| Table | Strategy | Details |
|-------|----------|---------|
| **schedules** | Hash sharding by `schedule_id` (1024 shards) | Shard ID = `hash(schedule_id) % 1024`; each scheduler node owns subset of shards |
| **due_index** | Same hash sharding as schedules | Co-located with schedules for transactional dispatch |
| **runs** | Range partitioning by `scheduled_at` (daily) | Enables efficient 30-day retention via partition drop; local indexes per partition |
| **outbox** | Single table, indexed by `created_at` | Relay polls unsent rows; CDC (Debezium) for production |

### Indexing Strategy

| Query Pattern | Index |
|---------------|-------|
| Find due jobs in shard S for next 30 sec | `due_index (shard_id, next_run_at)` — **clustered PK** |
| Get schedule by ID | `schedules PK (schedule_id)` |
| List schedules by owner + status | `schedules (owner, status)` |
| Get next run time for active schedules | `schedules (next_run_at) WHERE status='ACTIVE'` (partial index) |
| Query runs by schedule + time range | `runs PK (schedule_id, scheduled_at)` |
| List runs by status (for monitoring) | `runs (status, scheduled_at)` per partition |
| Outbox relay polling | `outbox (created_at) WHERE sent_at IS NULL` (partial index) |

### Data Lifecycle

| Data | Retention | Archival/Deletion |
|------|-----------|-------------------|
| **Schedules** | Forever (until deleted) | Soft delete → status=DELETED, hard delete after 90 days |
| **Runs** | 30 days | Daily partition drop (automated via pg_partman) |
| **Outbox** | 7 days after sent | Batch delete sent rows older than 7 days |
| **Handler Payloads (S3)** | 30 days | Lifecycle policy → Glacier after 7 days, delete after 30 |
| **Metrics/Logs** | 90 days (metrics), 30 days (logs) | CloudWatch retention policies |

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph Client["Clients"]
        API_CLIENT[API Clients]
        ADMIN[Admin Console]
    end

    subgraph Edge["Edge Layer"]
        LB[Load Balancer]
        APIGW[API Gateway]
        AUTH[Auth Service]
    end

    subgraph Control["Control Plane"]
        SCHED_API[Schedule API Service]
        QUERY_API[Query API Service]
        SCHEDULER[Scheduler Nodes]
        COORD[Coordination Service<br/>(etcd)]
    end

    subgraph Data["Data Layer"]
        PG[(PostgreSQL/Aurora<br/>Schedules, Due Index, Runs)]
        REDIS[(Redis/ElastiCache<br/>Cache, Hot Schedules)]
        SQS[Message Queue<br/>(SQS FIFO)]
        S3[(Object Storage<br/>Payloads, Logs)]
    end

    subgraph Workers["Worker Plane"]
        WORKER_POOL[Worker Fleet<br/>(Auto Scaling Group)]
        DLQ[Dead Letter Queue]
    end

    subgraph Observability["Observability"]
        CW[CloudWatch/Metrics]
        XRAY[X-Ray/Tracing]
        LOGS[Centralized Logs]
    end

    API_CLIENT --> LB
    ADMIN --> LB
    LB --> APIGW
    APIGW --> AUTH
    APIGW --> SCHED_API
    APIGW --> QUERY_API
    
    SCHED_API --> PG
    SCHED_API --> REDIS
    SCHED_API --> S3
    
    QUERY_API --> PG
    QUERY_API --> REDIS
    
    COORD -.->|Shard Leases| SCHEDULER
    SCHEDULER -->|Scan Due Index| PG
    SCHEDULER -->|Dispatch Runs| PG
    SCHEDULER -->|Outbox Write| PG
    PG -->|CDC Relay| SQS
    SQS --> WORKER_POOL
    WORKER_POOL -->|Heartbeats, Status| PG
    WORKER_POOL -->|Results, Logs| S3
    WORKER_POOL -.->|Failed > Max Retries| DLQ
    
    SCHEDULER --> CW
    WORKER_POOL --> CW
    SCHED_API --> XRAY
    WORKER_POOL --> XRAY
    ALL -.-> LOGS
```

### AWS-Specific Architecture Diagram

```mermaid
graph TB
    subgraph Client["Clients"]
        API_CLIENT[API Clients]
        ADMIN[Admin Console]
    end

    subgraph Edge["Edge Layer"]
        ROUTE53[Route 53]
        CF[CloudFront]
        ALB[Application Load Balancer]
        APIGW[AWS API Gateway<br/>REST + JWT Authorizer]
        WAF[AWS WAF]
    end

    subgraph Control["Control Plane"]
        ECS_API[ECS Fargate Service<br/>Schedule API]
        ECS_QUERY[ECS Fargate Service<br/>Query API]
        ECS_SCHED[ECS Fargate Service<br/>Scheduler Nodes]
        ETCD[etcd on EC2 /<br/>AWS Managed etcd]
    end

    subgraph Data["Data Layer"]
        AURORA[(Aurora PostgreSQL<br/>Multi-AZ, Read Replicas)]
        ELASTICACHE[(ElastiCache Redis<br/>Cluster Mode)]
        SQS_FIFO[SQS FIFO Queue<br/>+ DLQ]
        S3_BUCKET[S3 Bucket<br/>Payloads, Logs, Archives]
        EVENTBRIDGE[EventBridge<br/>Scheduler Events]
        STEPFN[Step Functions<br/>Catch-up Workflows]
    end

    subgraph Workers["Worker Plane"]
        ECS_WORKERS[ECS Fargate / EC2 ASG<br/>Worker Fleet]
        LAMBDA_WORKERS[Lambda Functions<br/>Lightweight Handlers]
    end

    subgraph Observability["Observability"]
        CW[CloudWatch Metrics/Alarms]
        XRAY[AWS X-Ray]
        LOGS[CloudWatch Logs / OpenSearch]
        SNS[SNS Alerts]
    end

    API_CLIENT --> ROUTE53
    ADMIN --> ROUTE53
    ROUTE53 --> CF
    CF --> ALB
    ALB --> APIGW
    APIGW --> WAF
    WAF --> ECS_API
    WAF --> ECS_QUERY
    
    ECS_API --> AURORA
    ECS_API --> ELASTICACHE
    ECS_API --> S3_BUCKET
    ECS_API --> EVENTBRIDGE
    
    ECS_QUERY --> AURORA
    ECS_QUERY --> ELASTICACHE
    
    ETCD -.->|Shard Leases| ECS_SCHED
    ECS_SCHED -->|Scan Due Index| AURORA
    ECS_SCHED -->|Dispatch: Insert Run + Update Next| AURORA
    ECS_SCHED -->|Outbox Write| AURORA
    AURORA -->|CDC (DMS/Debezium)| SQS_FIFO
    SQS_FIFO --> ECS_WORKERS
    SQS_FIFO --> LAMBDA_WORKERS
    ECS_WORKERS -->|Heartbeats, Status| AURORA
    ECS_WORKERS -->|Results, Logs| S3_BUCKET
    ECS_WORKERS -.->|Failed > Max Retries| SQS_FIFO_DLQ[SQS DLQ]
    
    EVENTBRIDGE --> STEPFN
    STEPFN -->|Catch-up Logic| ECS_SCHED
    
    ECS_SCHED --> CW
    ECS_WORKERS --> CW
    ECS_API --> XRAY
    ECS_WORKERS --> XRAY
    ALL -.-> LOGS
    CW --> SNS
```

### Component Responsibilities

| Component | Responsibility | Scaling |
|-----------|----------------|---------|
| **API Gateway** | TLS termination, auth, rate limiting, request routing | Managed, auto-scales |
| **Schedule API Service** | Create/update/delete schedules, validate cron, compute next_run_at | ECS Fargate, HPA on CPU/RPS |
| **Query API Service** | List schedules, paginated run history, manual trigger | ECS Fargate, read replicas |
| **Scheduler Nodes** | Own shards, scan due_index, dispatch runs (transactional) | ECS Fargate, 1 task per shard-set; max 1024 tasks |
| **Coordination (etcd)** | Shard leases, leader election, fencing tokens | 3-5 node cluster, odd number |
| **Aurora PostgreSQL** | Primary store for schedules, due_index, runs, outbox | Writer + 2 read replicas; storage auto-scales |
| **ElastiCache Redis** | Hot schedule cache, next_run_at cache, distributed locks (efficiency) | Cluster mode, sharded |
| **SQS FIFO** | Task queue with delivery delay, ordering per schedule, DLQ | Managed, infinite scale |
| **Worker Fleet** | Execute handlers, heartbeat, update status, retry logic | ECS Fargate/EC2 ASG, target tracking on queue depth |
| **EventBridge + Step Functions** | Catch-up workflows for missed runs during outages | Managed, per-schedule workflows |
| **S3** | Handler payloads, response bodies, debug logs, archives | Unlimited, lifecycle policies |

### Communication Patterns

| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Client → API | Synchronous | HTTPS/REST |
| API → Aurora | Synchronous | PostgreSQL wire protocol |
| API → Redis | Synchronous | Redis protocol |
| Scheduler → Aurora | Synchronous (scan, dispatch) | PostgreSQL wire protocol |
| Aurora → SQS | Asynchronous (CDC/Outbox relay) | Debezium → SQS API |
| Scheduler → etcd | Synchronous (lease acquire/renew) | gRPC (etcd client) |
| SQS → Workers | Asynchronous (pull) | SQS API (long polling) |
| Workers → Aurora | Synchronous (heartbeat, status) | PostgreSQL wire protocol |
| Workers → S3 | Asynchronous | S3 API |
| EventBridge → Step Functions | Asynchronous (event) | AWS EventBridge API |

### Request / Data Flow: Schedule Creation → Execution

```mermaid
sequenceDiagram
    participant Client
    participant APIGW
    participant SchedAPI
    participant Aurora
    participant Redis
    participant Scheduler
    participant SQS
    participant Worker
    participant S3

    Client->>APIGW: POST /schedules {cron, handler, ...}
    APIGW->>SchedAPI: Forward request
    SchedAPI->>SchedAPI: Validate cron, timezone, handler
    SchedAPI->>Aurora: BEGIN; INSERT schedule; COMMIT
    SchedAPI->>Redis: Invalidate/Update cache
    SchedAPI->>Client: 201 {scheduleId, nextRunAt}
    
    Note over Scheduler: Shard owner scans due_index
    Scheduler->>Aurora: SELECT * FROM due_index WHERE shard=X AND next_run_at < NOW()+30s
    Aurora-->>Scheduler: Due schedules
    
    loop For each due schedule
        Scheduler->>Aurora: BEGIN
        Scheduler->>Aurora: INSERT INTO runs (schedule_id, scheduled_at, ...) 
        Scheduler->>Aurora: UPDATE schedules SET next_run_at=... WHERE schedule_id=...
        Scheduler->>Aurora: INSERT INTO outbox (event_type='RUN_DISPATCHED', ...)
        Scheduler->>Aurora: COMMIT
    end
    
    Note over Aurora: CDC picks up outbox rows
    Aurora->>SQS: Publish RUN_DISPATCHED (delay=0, group=schedule_id)
    
    Worker->>SQS: ReceiveMessage (long poll)
    Worker->>Aurora: UPDATE runs SET status=RUNNING, worker_id=..., lease_expires_at=NOW()+60s
    Worker->>Worker: Execute handler (HTTP call, Lambda invoke, etc.)
    Worker->>S3: Store request/response payloads
    Worker->>Aurora: UPDATE runs SET status=SUCCEEDED, finished_at=NOW()
    Worker->>SQS: DeleteMessage
    
    alt Handler fails
        Worker->>Aurora: UPDATE runs SET status=FAILED, error=..., attempt=attempt+1
        Worker->>Worker: Calculate backoff
        Worker->>SQS: ChangeMessageVisibility (delay=backoff)
        Worker->>SQS: DeleteMessage (original)
    end
```

### Technology Choices Justification

| Choice | Alternatives Considered | Why Selected |
|--------|------------------------|--------------|
| **PostgreSQL/Aurora** | MySQL, DynamoDB, Cassandra | ACID transactions for dispatch (run insert + next_run_at update), range scans on time-ordered index, mature tooling, read replicas |
| **etcd** | ZooKeeper, Consul, Redis | Consensus-backed leases with fencing tokens, watch notifications, simpler than ZK, no JVM |
| **SQS FIFO** | Kafka, RabbitMQ, Redis Streams | Delivery delay (critical for backoff), per-message-group ordering, DLQ, managed, at-least-once |
| **ECS Fargate** | EC2 ASG, Lambda, Kubernetes | Serverless containers, no node management, fine-grained scaling, IAM per task |
| **Aurora CDC → SQS** | Polling relay, Kafka Connect | No polling lag, commit-order guarantee, managed (DMS) or self-hosted (Debezium) |
| **ElastiCache Redis** | In-memory cache, Memcached | Cluster mode for scale, pub/sub for invalidation, TTL, Lua scripts for atomic ops |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Finding and Dispatching Due Tasks

**The fundamental challenge**: With 100M schedules, how do we find the ~11K due tasks per second without scanning all rows?

**Solution**: Time-ordered `due_index` table, sharded by `schedule_id` hash.

```
due_index PK: (shard_id, next_run_at, schedule_id)
```

Each scheduler node owns a set of shards (via etcd lease). Every second, it runs:

```sql
-- For each owned shard
SELECT schedule_id, next_run_at 
FROM due_index 
WHERE shard_id = $1 
  AND next_run_at <= NOW() + INTERVAL '30 seconds'
ORDER BY next_run_at
LIMIT 1000;
```

**Why 30-second lookahead?** Allows scheduler to load tasks into memory and fire at exact second precision using an in-memory timing wheel, while the 30s window covers scheduler GC pauses and network latency.

**Dispatch Transaction** (atomic, per schedule):
```sql
BEGIN;
-- 1. Create run record (unique key prevents duplicates)
INSERT INTO runs (schedule_id, scheduled_at, run_id, attempt, status, ...)
VALUES ($schedule_id, $scheduled_at, $run_id, 1, 'PENDING', ...)
ON CONFLICT (schedule_id, scheduled_at) DO NOTHING;

-- 2. Only if insert succeeded, update next_run_at
UPDATE schedules 
SET next_run_at = compute_next_run(schedule_id, $scheduled_at),
    version = version + 1
WHERE schedule_id = $schedule_id AND version = $expected_version;

-- 3. Write outbox event for queue
INSERT INTO outbox (aggregate_id, event_type, payload)
VALUES ($schedule_id, 'RUN_DISPATCHED', jsonb_build_object(
    'run_id', $run_id,
    'scheduled_at', $scheduled_at,
    'priority', $priority
));
COMMIT;
```

**Why this order?** Run insert first (unique constraint catches duplicates). Then next_run_at update with optimistic locking (prevents lost updates if schedule modified concurrently). Outbox last (guarantees event published if transaction commits).

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Two schedulers claim same shard** | etcd lease: only one holder at a time; lease TTL (10s) + renewal (every 3s); fencing token increments on each acquisition |
| **Two workers pull same run** | SQS visibility timeout (60s default); worker extends via `ChangeMessageVisibility` during execution; if worker dies, message reappears |
| **Concurrent schedule updates** | Optimistic locking on `schedules.version`; PATCH fails with 409 if version mismatch |
| **Manual trigger during scheduled run** | Unique constraint on `(schedule_id, scheduled_at)` — manual trigger uses `scheduled_at = NOW()` with unique run_id; if collision, returns existing run |

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **Schedule create/update/delete** | Strong (linearizable) | Single-row Aurora write; read-after-write via primary |
| **Run dispatch** | Strong (within shard) | Single transaction: run insert + next_run_at update + outbox |
| **Run status updates** | Strong | Single-row update on `runs` PK |
| **Next run time queries** | Eventual (cached) | Redis cache with 1s TTL; API reads from cache |
| **Run history listing** | Strong | Read from Aurora read replica (may be <100ms stale) |

**At-least-once execution guarantee**: 
- Run record inserted before queue publish (outbox pattern)
- Worker marks RUNNING with lease before execution
- If worker dies, lease expires → run re-queued → new worker picks up
- Idempotency key = `(schedule_id, scheduled_at, attempt)` passed to handler
- Handler must be idempotent (deduplicate on this key)

### Caching Strategy

| Cache | Key | TTL | Invalidation |
|-------|-----|-----|--------------|
| **Schedule definition** | `sched:{schedule_id}` | 60s | On update/delete (pub/sub) |
| **Next run time** | `nextrun:{schedule_id}` | 1s | On dispatch (scheduler publishes invalidation) |
| **Owner's schedule list** | `scheds:owner:{owner}:{cursor}` | 30s | On create/update/delete |
| **Hot run status** | `run:{schedule_id}:{scheduled_at}` | 10s | On status change |

**Cache-aside pattern**: API checks Redis first, falls back to Aurora, populates cache. Scheduler publishes cache invalidation events via Redis pub/sub after dispatch.

### Asynchronous Processing

**Queue Design**: SQS FIFO with `MessageGroupId = schedule_id`
- Guarantees ordering per schedule (run N+1 doesn't start before run N completes)
- Allows parallelism across schedules
- Delivery delay used for retry backoff (max 15 min; longer backoffs re-queued with new delay)

**Worker Processing Loop**:
```python
while True:
    messages = sqs.receive_message(MaxNumberOfMessages=10, WaitTimeSeconds=20)
    for msg in messages:
        run = parse(msg)
        # Acquire lease (optimistic)
        updated = db.execute("""
            UPDATE runs SET status='RUNNING', worker_id=$1, lease_expires_at=NOW()+INTERVAL '60s'
            WHERE schedule_id=$2 AND scheduled_at=$3 AND status='PENDING'
        """, worker_id, run.schedule_id, run.scheduled_at)
        
        if not updated:
            sqs.delete_message(msg)  # Already claimed
            continue
        
        try:
            result = execute_handler(run)
            db.execute("UPDATE runs SET status='SUCCEEDED', finished_at=NOW() WHERE ...")
            sqs.delete_message(msg)
        except HandlerError as e:
            attempt = run.attempt + 1
            if attempt > max_attempts:
                db.execute("UPDATE runs SET status='FAILED', error=$1 WHERE ...", str(e))
                sqs.delete_message(msg)  # Goes to DLQ via redrive policy
            else:
                backoff = calculate_backoff(attempt)
                db.execute("UPDATE runs SET status='PENDING', attempt=$1 WHERE ...", attempt)
                sqs.change_message_visibility(msg, VisibilityTimeout=backoff)
```

**Dead Letter Queue**: SQS Redrive Policy → after `maxReceiveCount` (e.g., 5), move to DLQ. DLQ consumer alerts on-call, provides replay tool.

### Failure Scenarios & Recovery

| Failure | Detection | Recovery |
|---------|-----------|----------|
| **Scheduler node dies** | etcd lease expires (10s) | New node acquires shard lease, scans from oldest `next_run_at`, dispatches missed runs (unique key prevents duplicates) |
| **Worker dies mid-execution** | Lease expires (60s) | Run status remains RUNNING; scheduler's periodic "stale run detector" (every 60s) finds runs with expired lease, resets to PENDING, re-queues |
| **Aurora writer fails** | Multi-AZ failover (~30s) | Scheduler pauses (lease not renewed); new writer promoted; scheduler resumes scanning |
| **SQS outage** | CloudWatch alarm | Scheduler continues dispatch (outbox accumulates); CDC relay catches up when SQS recovers |
| **Network partition (scheduler ↔ Aurora)** | Lease not renewed | etcd expires lease; new scheduler takes over; old scheduler's in-flight transactions either commit or rollback |
| **Handler timeout** | Worker enforces `timeout_sec` | Worker kills process, marks run FAILED, triggers retry/backoff |
| **DST transition (spring forward)** | Cron library computes next run | Skipped local time (e.g., 2:30 AM) → run at 3:30 AM UTC equivalent; **run once** |
| **DST transition (fall back)** | Cron library computes next run | Repeated local time (e.g., 1:30 AM twice) → **run once** at first occurrence |

### Bottleneck Analysis

| Bottleneck | Mitigation |
|------------|------------|
| **Due index scan at minute 0 (10x peak)** | Scheduler pre-loads next minute into in-memory timing wheel; SQS absorbs burst; workers drain at steady rate |
| **Aurora write throughput (dispatch transaction)** | Sharding (1024 shards) spreads writes; each shard ~11 writes/sec avg, 110 peak; well within Aurora capacity |
| **SQS publish rate** | Batch outbox relay (1000 msgs/batch); SQS supports 10K+ msg/sec per queue |
| **Worker lease renewal contention** | Workers renew lease via async background task; single UPDATE per run per 20s |
| **Run history query on large partitions** | Daily partitions + index on `(schedule_id, scheduled_at)`; cursor pagination avoids OFFSET |
| **Cache stampede on schedule update** | Redis pub/sub invalidation + probabilistic early expiration (TTL ± 10%) |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism |
|-------|-------------------|
| **API Services** | ECS Fargate HPA: target 70% CPU, scale on RPS; stateless |
| **Scheduler Nodes** | Fixed 1024 shards; each node owns N shards; add nodes → rebalance shards via etcd; max 1024 nodes (1 shard each) |
| **Aurora** | Read replicas for queries (auto-scale); storage auto-scales; writer vertical scale (instance class) |
| **Redis** | Cluster mode: add shards; rebalance slots; read replicas per shard |
| **SQS** | Managed, infinite scale; FIFO throughput 3,000 msg/sec per queue (use multiple queues if needed) |
| **Workers** | Target tracking on `ApproximateNumberOfMessagesVisible`; scale out when queue depth > 100 per worker |

### Load Balancing
- **API**: ALB + API Gateway (round-robin, least outstanding requests)
- **Scheduler → Aurora**: Connection pooling (PgBouncer); each scheduler node maintains pool
- **Workers → SQS**: Long polling (20s wait) reduces empty receives; prefetch 10 messages

### Fault Tolerance

| Component | Redundancy | Failover Time |
|-----------|------------|---------------|
| **API Services** | 3+ tasks across AZs | < 5s (ALB health check) |
| **Scheduler** | 1 active per shard + standby | 10s (etcd lease TTL) |
| **Aurora** | Multi-AZ (writer + 2 replicas) | ~30s (DNS flip) |
| **Redis** | Cluster mode + replicas | < 5s (automatic failover) |
| **SQS** | Multi-AZ by default | Transparent |
| **Workers** | ASG across AZs | Instance replacement ~2-5 min |

### Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | 15 minutes | Multi-AZ deployment; automated failover; runbook for region failover |
| **RPO (Recovery Point Objective)** | 0 (synchronous) | Aurora synchronous replication; SQS durable; outbox in same DB |
| **Backup** | Daily snapshots + PITR | Aurora automated backups (35-day retention); S3 cross-region replication |
| **Region Failover** | Manual (DNS switch) | Route 53 health checks; secondary region warm standby (Aurora global DB, SQS not replicated — replay from outbox) |

### Performance Optimization

| Optimization | Impact |
|--------------|--------|
| **In-memory timing wheel** | Scheduler fires at exact second without DB round-trip; reduces dispatch latency from ~100ms to <5ms |
| **Batched outbox relay** | 1000 rows/batch, 500ms poll → 2,000 events/sec per relay; low lag |
| **Connection pooling** | PgBouncer reduces Aurora connection overhead; 100 connections per scheduler node |
| **Cursor pagination** | Avoids OFFSET scan on large run partitions; O(1) seek |
| **Redis pipelining** | Batch cache invalidations; reduces RTT |
| **SQS batch receive** | Workers pull 10 messages per call; reduces API calls by 10x |

---

## 9. Security & Data Protection

### Authentication
- **API Gateway**: JWT authorizer (validates `Authorization: Bearer <token>`)
- **Token claims**: `sub` (user/service), `scope` (scheduler:read, scheduler:write), `org` (tenant)
- **Service-to-service**: mTLS via AWS PrivateLink / VPC endpoints; IAM roles for ECS tasks

### Authorization
- **RBAC Model**:
  - `scheduler:admin` — full access, cross-owner
  - `scheduler:write` — create/update/delete own schedules
  - `scheduler:read` — list/get own schedules and runs
  - `scheduler:trigger` — manual trigger (subset of write)
- **Resource-level**: Schedule `owner` field enforced in API service; cross-owner requires admin

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.2+ everywhere (ALB, API Gateway, Aurora, Redis, SQS, S3) |
| **At Rest (Aurora)** | AWS KMS managed keys (AES-256); envelope encryption |
| **At Rest (Redis)** | In-transit TLS + at-rest encryption (ElastiCache) |
| **At Rest (SQS/S3)** | SSE-S3 (AES-256) or SSE-KMS |
| **Secrets (handler tokens)** | AWS Secrets Manager; injected at runtime via ECS task definition |

### PII / Sensitive Data
- **Handler payloads** may contain PII → stored in S3 with SSE-KMS; access logged
- **Run error messages** may leak data → sanitize before storing (strip headers, tokens)
- **Audit logs** → CloudTrail + custom audit table (schedule_id, action, actor, timestamp)
- **Data minimization**: Only store `schedule_id`, `scheduled_at`, `status`, `error` in runs table; payloads in S3

### Abuse Prevention
- **Rate limiting**: API Gateway usage plans (1000 req/min per client; burst 2000)
- **Schedule limits**: Max 10,000 schedules per owner; max 1 run/minute per schedule (configurable)
- **Payload size**: Max 256 KB for handler config; max 1 MB for manual trigger override
- **Timeout enforcement**: Worker kills handler after `timeout_sec`; prevents runaway tasks
- **Queue depth alarm**: CloudWatch alarm on `ApproximateNumberOfMessagesVisible > 1M` → throttle API creates

### Audit Logging
| Event | Logged Fields |
|-------|---------------|
| Schedule created/updated/deleted | schedule_id, owner, actor, diff, timestamp |
| Manual trigger | schedule_id, run_id, actor, payload_override, timestamp |
| Run status change | run_id, old_status, new_status, worker_id, timestamp |
| Shard lease change | shard_id, old_holder, new_holder, fencing_token, timestamp |
| DLQ message | run_id, schedule_id, error, attempt, timestamp |

---

## 10. Observability & Operations

### Metrics

| Category | Metrics | Alert Threshold |
|----------|---------|-----------------|
| **Dispatch** | `scheduler.dispatch.latency.p99`, `scheduler.dispatch.rate`, `scheduler.dispatch.errors` | p99 > 5s, error rate > 1% |
| **Queue** | `sqs.queue.depth`, `sqs.queue.oldest_message_age`, `sqs.dlq.size` | depth > 100K, age > 5 min, DLQ > 0 |
| **Workers** | `worker.active_count`, `worker.utilization`, `worker.heartbeat.failures` | utilization > 85%, heartbeat failures > 10/min |
| **Runs** | `run.status.{pending,running,succeeded,failed}.count`, `run.duration.p99` | failed rate > 5%, duration > timeout |
| **Scheduler** | `scheduler.shard_ownership`, `scheduler.scan.duration`, `scheduler.lease.renewal.failures` | lease failures > 0, scan > 1s |
| **Database** | `aurora.cpu`, `aurora.connections`, `aurora.replica_lag`, `aurora.storage` | CPU > 80%, connections > 80%, lag > 1s |
| **Cache** | `redis.hit_rate`, `redis.memory`, `redis.evictions` | hit rate < 90%, memory > 80% |

### Logging
- **Structured JSON logs** with fields: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `schedule_id`, `run_id`, `message`
- **Correlation IDs**: `trace_id` propagated via HTTP headers (`X-B3-TraceId`) and SQS message attributes
- **Log levels**: ERROR (failures), WARN (retries, lease expiry), INFO (dispatch, completion), DEBUG (scheduler scans)
- **Retention**: 30 days hot (CloudWatch Logs), 1 year archive (S3 → Glacier)

### Distributed Tracing
- **AWS X-Ray** integrated via SDKs
- **Trace segments**: API request → Schedule API → Aurora → Scheduler → Outbox → SQS → Worker → Handler → Aurora
- **Annotations**: `schedule_id`, `run_id`, `shard_id`, `attempt`, `handler_type`
- **Sampling**: 10% of requests; 100% of errors

### Alerting

| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| **SchedulerDown** | No lease renewal for shard > 15s | P1 | Check scheduler task health; etcd connectivity |
| **DispatchLatencyHigh** | p99 dispatch latency > 5s for 5 min | P2 | Check Aurora CPU, scheduler scan duration, queue depth |
| **QueueBacklogGrowing** | SQS depth > 100K for 10 min | P2 | Scale workers; check handler errors; check DLQ |
| **DLQNotEmpty** | DLQ message count > 0 | P1 | Investigate failed runs; fix handler; replay |
| **WorkerUtilizationHigh** | > 85% for 15 min | P3 | Scale out worker ASG |
| **AuroraReplicaLag** | > 1s for 5 min | P2 | Check read replica load; consider adding replica |
| **RunFailureRateHigh** | Failed runs > 5% of total for 10 min | P2 | Check handler logs; recent deploy? |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Missed runs during outage** | Compare `next_run_at` vs actual time; check run records | Trigger catch-up workflow (Step Functions) per schedule's `catch_up_policy` |
| **Stuck runs (RUNNING > timeout)** | Query runs with `lease_expires_at < NOW()` and status=RUNNING | Scheduler's stale detector resets to PENDING; re-queues |
| **Duplicate runs** | Check runs with same `(schedule_id, scheduled_at)` | Unique constraint prevents; if handler not idempotent, manual cleanup |
| **Scheduler not dispatching** | Check etcd lease ownership; scheduler logs; Aurora connectivity | Restart scheduler tasks; verify etcd cluster health |
| **Worker fleet unhealthy** | High heartbeat failures; low active workers | Check ECS service events; container insights; recent deploy rollback |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Rejected |
|----------|-----------|----------------------|
| **PostgreSQL + time-ordered due_index** | Range scans on `(shard, next_run_at)` are O(log N + K); ACID dispatch transaction; mature | DynamoDB (no range scan on sort key across partitions), Cassandra (no transactions), Redis sorted set (not durable, memory cost) |
| **etcd for shard leases + fencing tokens** | Consensus-backed correctness; fencing tokens prevent split-brain corruption | Redis Redlock (timing assumptions, no fencing), ZooKeeper (operational complexity, JVM), Consul (larger footprint) |
| **SQS FIFO for task queue** | Delivery delay (backoff), per-schedule ordering, DLQ, managed, at-least-once | Kafka (no delivery delay, operational burden), RabbitMQ (managed option limited, no native delay), Redis Streams (no delay, no DLQ) |
| **Outbox pattern + CDC for queue publish** | Guarantees event published exactly once per committed run; no dual-write | Direct publish after commit (crash loses event), polling relay (lag, skip risk) |
| **Daily partitioned runs table** | Efficient 30-day retention via partition drop; query performance | Single table with DELETE (slow, bloat), monthly partitions (larger drops) |
| **Catch-up via Step Functions** | Declarative, durable, observable; per-schedule policy | Custom scheduler logic (complex, hard to debug), manual scripts (not auditable) |
| **In-memory timing wheel in scheduler** | Exact-second firing without DB round-trip; handles 10x peak | Pure DB polling (latency), pure in-memory (crash loses timing) |

### Alternatives Considered

| Alternative | Why Not Selected |
|-------------|------------------|
| **Quartz / Spring Batch embedded** | Not distributed; single-node; no horizontal scale |
| **Kubernetes CronJobs** | No at-least-once guarantee; no retry/backoff; no history; 1 job = 1 pod (resource waste) |
| **AWS EventBridge Scheduler** | Limited to 1M schedules; no custom retry/backoff; no catch-up; vendor lock-in |
| **Temporal / Cadence** | Overkill for pure time-based scheduling; workflow engine, not scheduler |
| **Redis sorted set as due index** | Memory cost: 100M × ~100 bytes = 10 GB RAM; not durable; no transactions |
| **Single global queue (no sharding)** | Contention on queue; no parallelism; single point of failure |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **1024 shard limit** | Max 1024 scheduler nodes; each shard ~100K schedules | Increase to 4096 if needed; shard split is online operation |
| **SQS FIFO 3,000 msg/sec limit** | Per-queue throughput cap | Use multiple queues (hash schedule_id → queue); or standard SQS + client-side ordering |
| **15-min max delivery delay** | Backoff > 15 min requires re-queue | Worker re-queues with new delay; adds complexity |
| **Aurora writer single-threaded** | Dispatch throughput limited by writer | Sharding spreads writes; batch dispatch (100 runs/txn) for bulk catch-up |
| **No multi-region active-active** | Region outage = downtime | Warm standby in secondary region; RTO 15 min via DNS failover |
| **Handler idempotency required** | Burden on task authors | Provide idempotency key library; document patterns |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **Multi-region active-active** | High | Zero RTO; global scheduling |
| **Workflow/DAG support** | High | Enable dependencies between tasks |
| **Smart catch-up (incremental)** | Medium | Only recompute missed windows, not full backfill |
| **Predictive scaling** | Medium | Pre-scale workers before known peaks (cron at 00:00) |
| **Schedule versioning / rollback** | Medium | Audit trail; revert bad schedule changes |
| **Webhook callbacks on completion** | Low | Push notifications instead of polling |
| **Cost attribution per schedule** | Low | Chargeback/showback for shared fleet |

---

## Interview Summary

### Core Architectural Decisions (3-5 Most Important)

1. **Time-ordered sharded due_index + etcd leases** — Solves "find due jobs cheaply at scale" and "exactly one scheduler owns each shard" with fencing tokens for correctness. This is the heart of the distributed scheduler.

2. **Outbox pattern + CDC → SQS FIFO** — Guarantees reliable dispatch without dual-write problem. SQS FIFO provides delivery delay (for backoff), per-schedule ordering, and DLQ — all managed.

3. **At-least-once + idempotency keys** — Accepts that exactly-once is impossible at network level; pushes deduplication to handler via `(schedule_id, scheduled_at, attempt)` key. Run record unique constraint prevents duplicate dispatch.

4. **Catch-up policies via Step Functions** — Handles the "what about missed runs during outage?" question declaratively. Per-schedule policy (ALL_MISSED / LATEST_ONLY / SKIP) covers billing vs cache-refresh semantics.

5. **In-memory timing wheel + 30s lookahead** — Achieves exact-second firing latency while absorbing 10x peak at minute 0. Scheduler loads next minute into memory, fires from timer, DB only for dispatch transaction.

### Biggest Technical Challenges

1. **Distributed locking correctness** — A lease alone is insufficient (pause > TTL = two holders). Fencing tokens + resource cooperation required. This is the classic "distributed systems are hard" moment.

2. **DST transition handling** — Spring-forward skips an hour (run once at next valid time); fall-back repeats an hour (run once at first occurrence). Must use IANA tz database, not fixed offsets.

3. **Peak absorption at minute 0** — 10x burst in 1 second. Timing wheel + SQS buffer + steady worker drain is the only way without massive over-provisioning.

4. **Zero missed runs guarantee** — Requires: durable run record before queue, unique constraint, shard lease failover scanning from oldest `next_run_at`, stale run detector for worker crashes. Every layer must be covered.

5. **Run history at 6 TB / 30 days** — Daily partitioning + partition drop is the only operational way. Cursor pagination avoids OFFSET. Read replicas for query isolation.

### Key Trade-offs

| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Availability (scheduler)** | Strong consistency per shard (etcd lease) | Scheduler unavailable for shard during lease expiry (10s) |
| **Exactly-once vs At-least-once** | At-least-once + idempotency | Handler authors must implement deduplication |
| **Ordering vs Parallelism** | Per-schedule ordering (FIFO group) | Cross-schedule parallelism only; no global ordering |
| **Latency vs Durability** | Outbox + CDC (async publish, ~250ms lag) | Slightly higher dispatch latency vs synchronous publish |
| **Operational simplicity vs Features** | Managed services (Aurora, SQS, ECS, ElastiCache) | Less control; vendor lock-in; cost at scale |

### Potential Follow-up Questions

1. **"How would you handle 1 billion schedules instead of 100M?"** → Increase shards to 16K; use tiered scheduling (coarse scheduler → fine scheduler); consider separate "hot" and "cold" schedule tiers.

2. **"What if a task needs to run exactly at 00:00:00.000 UTC?"** → In-memory timing wheel with high-resolution timer; pin scheduler CPU; accept <1ms jitter; or use hardware timestamping.

3. **"How do you prevent a noisy neighbor (one schedule spamming runs) from starving others?"** → Per-schedule rate limit in scheduler; priority queue in SQS (multiple queues by priority); worker pool isolation.

4. **"What if the handler is a long-running ML training job (hours)?"** → Separate worker pool with longer lease/timeout; checkpointing support; preemption handling; maybe delegate to batch system (Batch/Step Functions).

5. **"How would you implement schedule dependencies (run B after A succeeds)?"** → Out of scope for pure scheduler; would need workflow engine (Temporal, Step Functions) or event-driven chaining via EventBridge.

6. **"What happens during Aurora failover (30s)?"** → Scheduler pauses (lease not renewed); etcd expires lease; new scheduler takes over; in-flight transactions rollback; no runs lost due to unique constraint.

7. **"How do you test DST transitions?"** → Use `zoneinfo` test suite; simulate spring-forward/fall-back in integration tests; verify exactly one run per logical schedule occurrence.

---

*End of Design Document*