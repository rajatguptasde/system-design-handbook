# System Design: Distributed Task Executor

## 1. Problem Understanding

### Problem Statement
Design a distributed task executor platform that allows users to submit arbitrary computational tasks (code, scripts, containers) for asynchronous execution across a fleet of workers. The system must handle task submission, scheduling, execution, result collection, retries, timeouts, and observability at scale.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What types of tasks? | Arbitrary: shell commands, Docker containers, WASM modules, Python/Node.js scripts, custom binaries |
| Task duration? | Milliseconds to hours (support both short and long-running) |
| Who submits tasks? | Internal services, CI/CD pipelines, ML training jobs, data processing, ad-hoc user scripts |
| Priority levels? | Yes: high/normal/low with preemption for critical tasks |
| Multi-tenancy? | Yes: teams/projects with quotas, isolation, and fair scheduling |
| Result size? | Small (JSON, logs) to large (artifacts, models up to GBs) |
| Scheduling? | Immediate, delayed (run at), recurring (cron), dependent (DAG) |
| Geographic distribution? | Multi-region for latency and disaster recovery |

### Scope & Assumptions
**In Scope:**
- Task submission API with idempotency
- Priority queue with fair scheduling per tenant
- Worker pool management (autoscaling, health checks)
- Task execution sandboxing (containers, gVisor, Firecracker)
- Result storage (small inline, large in object storage)
- Retry with exponential backoff, dead-letter queue
- Observability: metrics, logs, traces, alerting
- Multi-region active-active deployment

**Out of Scope:**
- Building the container images (assume pre-built)
- Language-specific SDKs (provide REST/gRPC only)
- Workflow/DAG orchestration (separate system, but support dependencies)
- Interactive/REPL execution (batch only)
- GPU scheduling (acknowledge as future work)

### Actors / User Roles
| Actor | Responsibilities |
|-------|------------------|
| **Client/Submitter** | Submits tasks, polls for status, retrieves results, cancels tasks |
| **Platform Operator** | Manages worker pools, quotas, capacity planning, incident response |
| **Worker Node** | Pulls tasks, executes in sandbox, reports progress/heartbeats, uploads results |
| **Scheduler Service** | Enqueues tasks, handles priorities, delayed/recurring, fair queuing |
| **Control Plane** | API gateway, auth, rate limiting, quota enforcement |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Submit task with payload, runtime spec, resource requirements, priority | P0 |
| FR2 | Schedule task: immediate, delayed (run_at), recurring (cron), dependent (after task_ids) | P0 |
| FR3 | Query task status (pending, running, succeeded, failed, cancelled) with progress | P0 |
| FR4 | Retrieve task result (stdout, stderr, exit code, artifacts) | P0 |
| FR5 | Cancel running/pending task (graceful SIGTERM then SIGKILL) | P0 |
| FR6 | Retry failed tasks with configurable policy (max attempts, backoff, jitter) | P0 |
| FR7 | Task timeout enforcement (wall-clock, CPU time) | P0 |
| FR8 | Worker autoscaling based on queue depth and task resource demands | P1 |
| FR9 | Multi-tenant quotas (concurrent tasks, CPU/memory, storage, priority) | P1 |
| FR10 | Task dependencies (DAG): task B runs after task A succeeds | P1 |
| FR11 | Streaming logs during execution (tail -f semantics) | P1 |
| FR12 | Artifact upload/download (large outputs to object storage) | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Availability** | 99.95% (control plane), 99.9% (execution) |
| NFR2 | **Submit latency** | p99 < 200ms (API ack) |
| NFR3 | **Queue-to-start latency** | p50 < 5s, p99 < 30s (for eligible tasks) |
| NFR4 | **Task throughput** | 10,000 tasks/sec submit, 5,000 tasks/sec execution |
| NFR5 | **Durability** | Zero task loss (persisted before ack) |
| NFR6 | **Consistency** | Read-your-writes for task status; eventual for queue position |
| NFR7 | **Isolation** | Tenant A tasks cannot affect Tenant B (resources, noise) |
| NFR8 | **Scalability** | Horizontal to 100K concurrent tasks, 10K workers |
| NFR9 | **Security** | Sandbox escape prevention, secrets injection, audit logging |
| NFR10 | **Observability** | Full distributed tracing, structured logs, SLO alerting |

### Out of Scope
- Workflow/DAG orchestration engine (separate system)
- Interactive debugging/REPL
- GPU/TPU scheduling (future)
- Custom scheduler plugins (fixed priority + fair share)
- Cross-cloud burst (single cloud provider per region)

---

## 3. Capacity Estimation

### Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Daily Active Tenants | 1,000 | Mid-size org |
| Tasks per tenant per day | 10,000 | CI/CD + batch + ad-hoc |
| **Total tasks/day** | **10M** | 1,000 × 10,000 |
| **Average QPS (submit)** | **~116** | 10M / 86,400 |
| **Peak QPS (submit)** | **~1,000** | 10× average (CI bursts) |
| **Peak execution QPS** | **~500** | 50% submit rate, some retries |
| Concurrent running tasks | **50,000** | 500 QPS × 100s avg duration |
| Max concurrent (burst) | **100,000** | 2× for safety |

### Read/Write Ratio
- **Write-heavy**: Task submission (write), status updates (write), heartbeats (write)
- **Read**: Status polling, result retrieval, log streaming
- **Ratio**: ~70% writes / 30% reads (by request count)
- **By bytes**: Reads dominate (log streaming, artifact download)

### Storage Estimation
| Data Type | Per Task | Daily Volume | Retention | Total (30 days) |
|-----------|----------|--------------|-----------|-----------------|
| Task metadata (DB) | 2 KB | 20 GB | 90 days | 1.8 TB |
| Execution records | 1 KB | 10 GB | 90 days | 900 GB |
| Logs (stdout/stderr) | 100 KB | 1 TB | 7 days | 7 TB |
| Artifacts (S3) | 10 MB (avg) | 100 TB | 30 days | 3 PB |
| **Total** | | **~101 TB/day** | | **~3 PB** |

### Bandwidth Estimation
- **Ingress (task payloads)**: 10M tasks × 10 KB = 100 GB/day ≈ 11.5 MB/s avg, 100 MB/s peak
- **Egress (logs + artifacts)**: 10M × (100 KB + 10 MB) = 101 TB/day ≈ 11.7 GB/s avg
- **Worker ↔ Control plane**: Heartbeats (1 KB/10s) × 10K workers = 1 MB/s

### Key Observations
1. **Artifact storage dominates** (3 PB) → S3 with lifecycle policies (IA after 7d, Glacier after 30d)
2. **Log volume high** (7 TB/week) → Compress, sample, or stream to Loki/CloudWatch; don't store full in DB
3. **Queue depth can spike** → Need priority queue with O(1) enqueue/dequeue; Redis sorted sets or SQS FIFO
4. **Worker heartbeats** → High write volume to Redis; use pipelining, local aggregation
4. **Multi-region** → Active-active for control plane; tasks execute in region submitted (data locality)

---

## 4. API Design

### REST API (v1)
Base URL: `https://api.task-executor.example.com/v1`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/tasks` | Submit task (idempotent) |
| `GET` | `/tasks/{task_id}` | Get task status + result |
| `GET` | `/tasks` | List tasks (filter: status, tenant, time, tags) |
| `DELETE` | `/tasks/{task_id}` | Cancel task |
| `POST` | `/tasks/{task_id}/retry` | Retry failed task |
| `GET` | `/tasks/{task_id}/logs` | Stream logs (WebSocket or SSE) |
| `GET` | `/tasks/{task_id}/artifacts` | List artifacts |
| `GET` | `/artifacts/{artifact_id}` | Download artifact (presigned URL) |
| `GET` | `/tenants/{tenant_id}/quotas` | Get quota usage |
| `GET` | `/workers` | List workers (admin) |

### Request/Response Examples

**Submit Task**
```http
POST /v1/tasks
Idempotency-Key: client-generated-uuid
Authorization: Bearer <jwt>
Content-Type: application/json

{
  "tenant_id": "team-platform",
  "name": "nightly-model-train",
  "priority": "normal",           // high | normal | low
  "runtime": {
    "type": "container",
    "image": "myorg/ml-trainer:v2.3",
    "command": ["python", "train.py", "--epochs", "100"],
    "env": {"WANDB_API_KEY": "{{secrets.wandb_key}}"},
    "resources": {"cpu": "4", "memory": "16Gi", "ephemeral_storage": "50Gi"}
  },
  "schedule": {
    "type": "immediate"           // immediate | delayed | cron | depends_on
    // "run_at": "2024-01-15T02:00:00Z"
    // "cron": "0 2 * * *"
    // "depends_on": ["task-uuid-1", "task-uuid-2"]
  },
  "retry_policy": {
    "max_attempts": 3,
    "backoff_seconds": 60,
    "backoff_multiplier": 2,
    "max_backoff_seconds": 3600,
    "jitter": true
  },
  "timeout_seconds": 7200,
  "artifacts": [
    {"path": "/output/model.pt", "name": "model", "content_type": "application/octet-stream"}
  ],
  "tags": {"git_sha": "abc123", "branch": "main"}
}
```

**Response (202 Accepted)**
```json
{
  "task_id": "tsk_abc123def456",
  "status": "pending",
  "created_at": "2024-01-15T01:00:00Z",
  "queue_position": 42
}
```

**Get Task Status**
```http
GET /v1/tasks/tsk_abc123def456
```
```json
{
  "task_id": "tsk_abc123def456",
  "tenant_id": "team-platform",
  "name": "nightly-model-train",
  "status": "running",
  "priority": "normal",
  "created_at": "2024-01-15T01:00:00Z",
  "started_at": "2024-01-15T01:00:05Z",
  "worker_id": "wkr_us-east-1_i-0abcd1234",
  "progress": 0.34,
  "current_step": "epoch 34/100",
  "resources_used": {"cpu_seconds": 1200, "memory_max_mib": 8192},
  "result": null,
  "artifacts": []
}
```

**Task Result (on completion)**
```json
{
  "task_id": "tsk_abc123def456",
  "status": "succeeded",
  "finished_at": "2024-01-15T01:45:22Z",
  "exit_code": 0,
  "result": {"accuracy": 0.94, "loss": 0.12},
  "artifacts": [
    {"artifact_id": "art_xyz789", "name": "model", "size_bytes": 524288000, "download_url": "https://s3.../model.pt?sig=..."}
  ]
}
```

### Authentication & Authorization
- **Auth**: JWT (OIDC) with `tenant_id` claim; API keys for CI/CD
- **AuthZ**: RBAC per tenant: `task:submit`, `task:read`, `task:cancel`, `admin:worker`
- **Quota enforcement**: At API gateway (submit rate, concurrent tasks, resource limits)

### Idempotency
- **Required** for `POST /tasks` via `Idempotency-Key` header (client-generated UUID v4)
- Server stores key → task_id mapping in Redis (TTL 24h) and PostgreSQL (permanent)
- Duplicate key returns original `task_id` with `200 OK` (not `202`)
- Key scope: per tenant (prevent cross-tenant collision)

### Pagination & Filtering
- `GET /tasks?status=running&tenant_id=team-platform&page_size=50&page_token=...`
- Cursor-based pagination (opaque token = encoded last sort key)
- Sort: `created_at desc` (default), `priority`, `queue_position`

### Error Codes
| Code | HTTP | Meaning | Retryable |
|------|------|---------|-----------|
| `QUOTA_EXCEEDED` | 429 | Tenant quota exceeded | Yes (backoff) |
| `INVALID_RUNTIME` | 400 | Image not found, bad resources | No |
| `TASK_NOT_FOUND` | 404 | Task ID unknown | No |
| `TASK_NOT_CANCELLABLE` | 409 | Already terminal state | No |
| `WORKER_UNAVAILABLE` | 503 | No workers for runtime | Yes |
| `INTERNAL_ERROR` | 500 | Unexpected failure | Yes |

---

## 5. Data Model & Database Design

### Core Entities

```mermaid
erDiagram
    TENANT ||--o{ TASK : owns
    TENANT ||--o{ WORKER_POOL : configures
    TASK ||--o{ EXECUTION_ATTEMPT : has
    TASK ||--o{ ARTIFACT : produces
    TASK ||--o{ TASK_DEPENDENCY : depends_on
    WORKER_POOL ||--o{ WORKER : manages
    WORKER ||--o{ EXECUTION_ATTEMPT : executes
```

### Database Selection
| Data | Store | Justification |
|------|-------|---------------|
| Task metadata, executions, tenants, quotas | **PostgreSQL (Aurora)** | ACID for state transitions, complex queries, foreign keys, transactions for idempotency |
| Task queue (priority + FIFO per priority) | **Redis Sorted Sets** | O(log N) enqueue/dequeue, score = (priority, enqueue_time), Lua for atomic pop |
| Worker heartbeats, capacity, assignments | **Redis Hash + Streams** | Sub-ms reads, TTL auto-expiry, pub/sub for notifications |
| Idempotency keys | **Redis (TTL 24h) + PostgreSQL** | Fast dedupe check, durable record |
| Logs (stdout/stderr) | **Loki / CloudWatch Logs** | Compressed, indexed by labels, cheap retention |
| Artifacts (large outputs) | **S3** | Unlimited scale, lifecycle policies, presigned URLs |
| Metrics/Traces | **Prometheus + Tempo / CloudWatch + X-Ray** | Standard observability stack |

### Schema Design (PostgreSQL)

```sql
-- Tenants
CREATE TABLE tenants (
    tenant_id       VARCHAR(64) PRIMARY KEY,
    name            VARCHAR(128) NOT NULL,
    quota_concurrent_tasks  INT DEFAULT 100,
    quota_cpu_cores         INT DEFAULT 500,
    quota_memory_gib        INT DEFAULT 2048,
    quota_storage_gib       INT DEFAULT 10240,
    created_at      TIMESTAMPTZ DEFAULT now(),
    updated_at      TIMESTAMPTZ DEFAULT now()
);

-- Tasks (core entity)
CREATE TABLE tasks (
    task_id         VARCHAR(32) PRIMARY KEY,        -- tsk_ + base62(20)
    tenant_id       VARCHAR(64) NOT NULL REFERENCES tenants(tenant_id),
    idempotency_key VARCHAR(64) NOT NULL,           -- client-provided
    name            VARCHAR(256),
    priority        SMALLINT NOT NULL DEFAULT 1,    -- 0=high, 1=normal, 2=low
    status          VARCHAR(32) NOT NULL,           -- pending, queued, running, succeeded, failed, cancelled
    runtime_type    VARCHAR(32) NOT NULL,           -- container, wasm, binary
    runtime_spec    JSONB NOT NULL,                 -- image, command, env, resources
    schedule_type   VARCHAR(16) NOT NULL DEFAULT 'immediate',
    schedule_spec   JSONB,                          -- run_at, cron, depends_on[]
    retry_policy    JSONB NOT NULL,
    timeout_seconds INT NOT NULL DEFAULT 3600,
    artifacts_spec  JSONB,                          -- paths to upload
    tags            JSONB,
    queue_position  INT,                            -- null if not queued
    worker_id       VARCHAR(64),                    -- assigned worker
    created_at      TIMESTAMPTZ DEFAULT now(),
    queued_at       TIMESTAMPTZ,
    started_at      TIMESTAMPTZ,
    finished_at     TIMESTAMPTZ,
    result          JSONB,                          -- exit_code, result_json, error
    CONSTRAINT uq_tenant_idempotency UNIQUE (tenant_id, idempotency_key)
);

CREATE INDEX idx_tasks_tenant_status ON tasks(tenant_id, status);
CREATE INDEX idx_tasks_queue_position ON tasks(status, priority, queued_at) WHERE status IN ('pending', 'queued');
CREATE INDEX idx_tasks_scheduled ON tasks(schedule_type, schedule_spec->>'run_at') WHERE schedule_type = 'delayed';

-- Execution attempts (one per retry)
CREATE TABLE execution_attempts (
    attempt_id      BIGSERIAL PRIMARY KEY,
    task_id         VARCHAR(32) NOT NULL REFERENCES tasks(task_id),
    attempt_number  INT NOT NULL,
    worker_id       VARCHAR(64) NOT NULL,
    status          VARCHAR(32) NOT NULL,           -- assigned, running, succeeded, failed, cancelled, timed_out
    started_at      TIMESTAMPTZ,
    finished_at     TIMESTAMPTZ,
    exit_code       INT,
    error_message   TEXT,
    resources_used  JSONB,                          -- cpu_seconds, memory_max_mib, network_bytes
    CONSTRAINT uq_task_attempt UNIQUE (task_id, attempt_number)
);

CREATE INDEX idx_attempts_task ON execution_attempts(task_id);

-- Artifacts
CREATE TABLE artifacts (
    artifact_id     VARCHAR(32) PRIMARY KEY,        -- art_ + base62
    task_id         VARCHAR(32) NOT NULL REFERENCES tasks(task_id),
    attempt_id      BIGINT REFERENCES execution_attempts(attempt_id),
    name            VARCHAR(256) NOT NULL,
    path            VARCHAR(1024) NOT NULL,
    content_type    VARCHAR(128),
    size_bytes      BIGINT NOT NULL,
    s3_bucket       VARCHAR(128) NOT NULL,
    s3_key          VARCHAR(1024) NOT NULL,
    checksum_sha256 VARCHAR(64),
    created_at      TIMESTAMPTZ DEFAULT now(),
    expires_at      TIMESTAMPTZ                     -- for lifecycle
);

CREATE INDEX idx_artifacts_task ON artifacts(task_id);

-- Task dependencies (DAG edges)
CREATE TABLE task_dependencies (
    task_id         VARCHAR(32) NOT NULL REFERENCES tasks(task_id),
    depends_on_task_id VARCHAR(32) NOT NULL REFERENCES tasks(task_id),
    PRIMARY KEY (task_id, depends_on_task_id)
);

CREATE INDEX idx_deps_depends_on ON task_dependencies(depends_on_task_id);

-- Worker pools (configuration)
CREATE TABLE worker_pools (
    pool_id         VARCHAR(32) PRIMARY KEY,
    tenant_id       VARCHAR(64) REFERENCES tenants(tenant_id),  -- null = shared
    name            VARCHAR(128) NOT NULL,
    runtime_types   VARCHAR(32)[],              -- ['container', 'wasm']
    min_workers     INT DEFAULT 0,
    max_workers     INT DEFAULT 100,
    instance_type   VARCHAR(64),                -- e.g., 'c6i.2xlarge'
    labels          JSONB,                      -- gpu=true, arch=arm64
    autoscaling     JSONB,                      -- target_queue_depth, scale_up_cooldown
    created_at      TIMESTAMPTZ DEFAULT now()
);

-- Workers (ephemeral, heartbeats in Redis)
CREATE TABLE workers (
    worker_id       VARCHAR(64) PRIMARY KEY,    -- wkr_<region>_<instance_id>
    pool_id         VARCHAR(32) REFERENCES worker_pools(pool_id),
    tenant_id       VARCHAR(64) REFERENCES tenants(tenant_id),
    status          VARCHAR(32) NOT NULL,       -- healthy, draining, unhealthy, terminated
    capacity_cpu    INT NOT NULL,               -- millicores
    capacity_mem    INT NOT NULL,               -- MiB
    current_task_id VARCHAR(32),                -- null if idle
    labels          JSONB,
    last_heartbeat  TIMESTAMPTZ,
    started_at      TIMESTAMPTZ DEFAULT now(),
    terminated_at   TIMESTAMPTZ
);

CREATE INDEX idx_workers_pool_status ON workers(pool_id, status);
```

### Redis Data Structures

```redis
# Task Queue: Sorted Set per priority (0=high, 1=normal, 2=low)
# Score = priority * 1e12 + unix_timestamp_ms * 1e3 + sequence
# ZADD queue:0 "tsk_abc123" 1000000000000
# ZPOPMIN queue:0 COUNT 1  (atomic pop highest priority, earliest)

# Worker Heartbeats: Hash per worker
# HSET worker:wkr_us-east-1_i-0abcd capacity_cpu=4000 capacity_mem=16384 status=healthy current_task=tsk_abc123 last_heartbeat=1705312800000
# EXPIRE worker:wkr_us-east-1_i-0abcd 30  (TTL = 3x heartbeat interval)

# Worker Capacity Index: Sorted Set for scheduling
# ZADD workers:available:container 4000 "wkr_us-east-1_i-0abcd"  (score = available CPU millicores)
# Updated on heartbeat and task assignment/completion

# Idempotency Keys: String with TTL
# SET idemp:team-platform:client-uuid-123 "tsk_abc123" EX 86400 NX

# Task Dependencies: Set for fast lookup
# SADD deps:tsk_abc123 "tsk_parent1" "tsk_parent2"
# SADD reverse_deps:tsk_parent1 "tsk_abc123"

# Distributed Locks (for critical sections)
# SET lock:task:tsk_abc123 "wkr_xyz" NX PX 30000
```

### Partitioning / Sharding
- **PostgreSQL**: Single writer (Aurora writer), read replicas for queries. Partition `tasks` by `tenant_id` (hash) if > 100M rows.
- **Redis**: Cluster mode with hash tags: `{tenant_id}:queue:0`, `{tenant_id}:workers` — keeps tenant data co-located.
- **S3**: Prefix by `tenant_id/date/task_id/` for isolation and lifecycle policies.

### Data Lifecycle
| Data | Retention | Cleanup |
|------|-----------|---------|
| Task metadata (DB) | 90 days | Partition by month, drop old partitions |
| Execution attempts | 90 days | Same as tasks |
| Logs (Loki) | 7 days (hot), 90 days (cold) | Compactor + retention |
| Artifacts (S3) | 30 days (configurable) | S3 Lifecycle: Standard → IA (7d) → Glacier (30d) → Delete (90d) |
| Idempotency keys (Redis) | 24 hours | TTL auto-expiry |
| Worker heartbeats | 30 seconds | TTL auto-expiry |

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph Client["Clients"]
        CLI[CLI / SDK]
        CI[CI/CD Pipeline]
        API[Internal Services]
    end

    subgraph Edge["Edge Layer"]
        DNS[DNS / Route53]
        CDN[CDN / CloudFront]
        WAF[WAF]
        GW[API Gateway]
    end

    subgraph ControlPlane["Control Plane"]
        AUTH[Auth / Quota Service]
        TASK_API[Task API Service]
        SCHED[Scheduler Service]
        QUEUE[(Priority Queue<br/>Redis Sorted Sets)]
        DEPS[Dependency Resolver]
        WORKER_MGR[Worker Manager]
        LOCK[Distributed Locks<br/>Redis/etcd]
    end

    subgraph DataLayer["Data Layer"]
        PG[(PostgreSQL<br/>Aurora)]
        REDIS[(Redis Cluster)]
        S3[(Object Storage<br/>S3)]
        LOKI[(Log Store<br/>Loki)]
    end

    subgraph Workers["Worker Fleet (per region)"]
        subgraph Pool1["Pool: container"]
            W1[Worker 1]
            W2[Worker 2]
            WN[Worker N]
        end
        subgraph Pool2["Pool: wasm"]
            W3[Worker 3]
            W4[Worker 4]
        end
        AGENT[Worker Agent<br/>Container Runtime]
        SANDBOX[Sandbox<br/>gVisor / Firecracker]
    end

    subgraph Observability["Observability"]
        PROM[Prometheus]
        TEMPO[Tempo / X-Ray]
        ALERT[Alertmanager]
        GRAF[Grafana]
    end

    CLI --> DNS
    CI --> DNS
    API --> DNS
    DNS --> CDN
    CDN --> WAF
    WAF --> GW
    GW --> AUTH
    AUTH --> TASK_API
    TASK_API --> PG
    TASK_API --> REDIS
    TASK_API --> QUEUE
    TASK_API --> DEPS
    TASK_API --> S3
    SCHED --> PG
    SCHED --> QUEUE
    SCHED --> DEPS
    WORKER_MGR --> REDIS
    WORKER_MGR --> PG
    WORKER_MGR --> LOCK
    QUEUE --> W1
    QUEUE --> W2
    QUEUE --> W3
    W1 --> AGENT
    W2 --> AGENT
    W3 --> AGENT
    AGENT --> SANDBOX
    SANDBOX --> PG
    SANDBOX --> S3
    SANDBOX --> LOKI
    W1 --> PROM
    W2 --> PROM
    TASK_API --> PROM
    TASK_API --> TEMPO
    SCHED --> TEMPO
```

### AWS-Specific Architecture Diagram

```mermaid
graph TB
    subgraph AWS_Global["AWS Global"]
        R53[Route 53<br/>Latency-based routing]
        CF[CloudFront<br/>Edge caching, WAF]
        ACM[ACM<br/>TLS certs]
    end

    subgraph Region_US_East["us-east-1 (Primary)"]
        subgraph Edge_US["Edge"]
            ALB[ALB<br/>TLS termination, auth]
            APIGW[API Gateway<br/>REST, throttling, auth]
        end

        subgraph Control_US["Control Plane (ECS Fargate)"]
            AUTH_SVC[Auth/Quota Service<br/>Fargate Service]
            TASK_API_SVC[Task API Service<br/>Fargate Service]
            SCHED_SVC[Scheduler Service<br/>Fargate Service]
            WORKER_MGR_SVC[Worker Manager<br/>Fargate Service]
            DEPS_SVC[Dependency Resolver<br/>Fargate Service]
        end

        subgraph Data_US["Data Layer"]
            AURORA[(Aurora PostgreSQL<br/>Multi-AZ, Read Replicas)]
            ELASTICACHE[(ElastiCache Redis<br/>Cluster Mode)]
            S3_US[(S3<br/>Standard + IA + Glacier)]
            LOKI_US[Loki on EC2/ECS<br/>or CloudWatch Logs]
        end

        subgraph Workers_US["Worker Fleet (EC2 Auto Scaling / Fargate)"]
            ASG_CONT[ASG: Container Workers<br/>c6i.2xlarge, gVisor]
            ASG_WASM[ASG: WASM Workers<br/>c6g.xlarge, wasmtime]
            FARGATE_SPOT[Fargate Spot<br/>Burst capacity]
        end

        subgraph Queue_US["Async Layer"]
            SQS_PRI[SQS FIFO<br/>High Priority]
            SQS_NORM[SQS FIFO<br/>Normal Priority]
            SQS_LOW[SQS FIFO<br/>Low Priority]
            SQS_DLQ[SQS DLQ<br/>Dead Letter]
            EVENTBRIDGE[EventBridge<br/>Task events, scheduling]
            STEP_FN[Step Functions<br/>DAG orchestration]
        end

        subgraph Obs_US["Observability"]
            CW_METRICS[CloudWatch Metrics]
            CW_LOGS[CloudWatch Logs]
            XRAY[X-Ray]
            EVP[EventBridge Pipes<br/>Queue → Workers]
        end
    end

    subgraph Region_EU_West["eu-west-1 (Secondary)"]
        ALB_EU[ALB]
        APIGW_EU[API Gateway]
        AURORA_EU[(Aurora Global DB<br/>Read Replica)]
        ELASTICACHE_EU[(ElastiCache Redis<br/>Global Datastore)]
        S3_EU[(S3 Cross-Region Replication)]
        WORKERS_EU[Worker Fleet]
    end

    %% Connections
    R53 --> CF
    CF --> ALB
    CF --> ALB_EU
    ALB --> APIGW
    ALB_EU --> APIGW_EU
    APIGW --> AUTH_SVC
    APIGW --> TASK_API_SVC
    AUTH_SVC --> AURORA
    AUTH_SVC --> ELASTICACHE
    TASK_API_SVC --> AURORA
    TASK_API_SVC --> ELASTICACHE
    TASK_API_SVC --> SQS_PRI
    TASK_API_SVC --> SQS_NORM
    TASK_API_SVC --> SQS_LOW
    TASK_API_SVC --> EVENTBRIDGE
    TASK_API_SVC --> S3_US
    SCHED_SVC --> AURORA
    SCHED_SVC --> SQS_PRI
    SCHED_SVC --> SQS_NORM
    SCHED_SVC --> SQS_LOW
    SCHED_SVC --> EVENTBRIDGE
    DEPS_SVC --> AURORA
    DEPS_SVC --> EVENTBRIDGE
    WORKER_MGR_SVC --> AURORA
    WORKER_MGR_SVC --> ELASTICACHE
    WORKER_MGR_SVC --> ASG_CONT
    WORKER_MGR_SVC --> ASG_WASM
    WORKER_MGR_SVC --> FARGATE_SPOT
    ASG_CONT --> SQS_PRI
    ASG_CONT --> SQS_NORM
    ASG_CONT --> SQS_LOW
    ASG_CONT --> S3_US
    ASG_CONT --> LOKI_US
    ASG_CONT --> CW_METRICS
    ASG_CONT --> XRAY
    ASG_WASM --> SQS_PRI
    ASG_WASM --> SQS_NORM
    ASG_WASM --> SQS_LOW
    FARGATE_SPOT --> SQS_PRI
    FARGATE_SPOT --> SQS_NORM
    FARGATE_SPOT --> SQS_LOW
    SQS_PRI --> SQS_DLQ
    SQS_NORM --> SQS_DLQ
    SQS_LOW --> SQS_DLQ
    EVENTBRIDGE --> STEP_FN
    EVENTBRIDGE --> SCHED_SVC
    STEP_FN --> TASK_API_SVC
    AURORA -.->|Global DB| AURORA_EU
    ELASTICACHE -.->|Global Datastore| ELASTICACHE_EU
    S3_US -.->|CRR| S3_EU
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | TLS termination, auth validation, rate limiting, request routing | API Gateway (REST) + ALB |
| **Auth/Quota Service** | JWT validation, tenant lookup, quota check (concurrent, resources, rate) | Fargate, Redis for cached quotas |
| **Task API Service** | CRUD for tasks, idempotency, status queries, artifact presigning | Fargate, Aurora, Redis, S3 |
| **Scheduler Service** | Polls DB for due tasks (delayed, cron), enqueues to priority queue, handles dependencies | Fargate, Aurora, SQS, EventBridge |
| **Dependency Resolver** | Tracks DAG edges, signals ready tasks when dependencies complete | Fargate, Aurora, EventBridge |
| **Worker Manager** | Manages ASGs/Fargate, registers workers, health checks, draining, capacity tracking | Fargate, EC2 ASG, ElastiCache |
| **Worker Agent** | Pulls tasks, prepares sandbox, executes, streams logs/heartbeats, uploads results | EC2/Fargate, containerd/gVisor, SSM Agent |
| **Priority Queue** | Holds pending tasks ordered by (priority, enqueue_time), fair per-tenant | SQS FIFO (per priority) + Redis for positioning |
| **Dead Letter Queue** | Captures tasks exceeding max retries for manual inspection | SQS DLQ per priority |

### Communication Patterns
| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Client → API | Synchronous request/response | HTTPS/REST (JSON) |
| API → Queue | Async fire-and-forget | SQS SendMessage |
| Scheduler → Queue | Async batch enqueue | SQS SendMessageBatch |
| Worker → Queue | Long-polling consume | SQS ReceiveMessage (WaitTime=20s) |
| Worker → Control Plane | Heartbeats, status updates | HTTPS/gRPC (or Redis pub/sub) |
| Worker → Storage | Artifact upload, log streaming | S3 PutObject (multipart), Loki push |
| Control Plane ↔ Control Plane | Internal service calls | gRPC (internal ALB) |
| Cross-region replication | Async replication | Aurora Global DB, ElastiCache Global, S3 CRR |

### Request/Data Flow: Task Submission to Completion

```mermaid
sequenceDiagram
    participant Client
    participant APIGW as API Gateway
    participant Auth as Auth/Quota
    participant TaskAPI as Task API
    participant PG as Aurora
    participant Redis as ElastiCache
    participant SQS as SQS FIFO
    participant Sched as Scheduler
    participant Worker as Worker Agent
    participant S3 as S3
    participant Loki as Loki

    Client->>APIGW: POST /tasks (Idempotency-Key)
    APIGW->>Auth: Validate JWT, check quota
    Auth-->>APIGW: OK + tenant_id
    APIGW->>TaskAPI: Forward request
    TaskAPI->>Redis: SET idempotency_key NX EX 86400
    alt Key exists
        Redis-->>TaskAPI: Existing task_id
        TaskAPI-->>Client: 200 OK {task_id}
    else New key
        TaskAPI->>PG: INSERT task (status=pending)
        TaskAPI->>Redis: ZADD queue:priority score task_id
        TaskAPI-->>Client: 202 Accepted {task_id, queue_position}
    end

    par Immediate scheduling
        Sched->>PG: Poll due tasks (immediate, delayed, cron)
        Sched->>SQS: SendMessageBatch (priority queue)
        Sched->>PG: UPDATE task status=queued, queued_at=now
    and Dependency resolution
        Sched->>PG: Check depends_on satisfied
        Sched->>EventBridge: PutEvent (task.ready)
        EventBridge->>Sched: Trigger enqueue
    end

    Worker->>SQS: ReceiveMessage (WaitTime=20s)
    SQS-->>Worker: Task message
    Worker->>PG: UPDATE task status=running, worker_id, started_at
    Worker->>Redis: HSET worker:heartbeat, ZADD workers:available
    Worker->>Worker: Pull container image (if not cached)
    Worker->>Worker: Start sandbox (gVisor/Firecracker)
    Worker->>Worker: Execute task (stream stdout/stderr)
    Worker->>Loki: Push log batches (async)
    Worker->>Redis: Heartbeat every 10s (update capacity, progress)
    Worker->>PG: Periodic progress updates (optional)

    alt Success
        Worker->>S3: Upload artifacts (multipart)
        Worker->>PG: UPDATE task status=succeeded, result, finished_at
        Worker->>SQS: DeleteMessage
        Worker->>EventBridge: PutEvent (task.completed)
        EventBridge->>DepResolver: Check reverse deps
        DepResolver->>PG: UPDATE dependent tasks ready
        DepResolver->>SQS: Enqueue ready dependents
    else Failure (retryable)
        Worker->>PG: INSERT execution_attempt (failed)
        Worker->>SQS: ChangeMessageVisibility (backoff delay)
        Worker->>EventBridge: PutEvent (task.failed)
    else Failure (max retries)
        Worker->>SQS: Send to DLQ
        Worker->>PG: UPDATE task status=failed
        Worker->>EventBridge: PutEvent (task.dead_letter)
    end
```

### Technology Choices Justification

| Choice | Alternatives | Rationale |
|--------|--------------|-----------|
| **SQS FIFO** for queue | Kafka, RabbitMQ, Redis Streams | Managed, infinite scale, native delay (15min), FIFO per message group (tenant), DLQ built-in, $0.40/M req |
| **Aurora PostgreSQL** | DynamoDB, CockroachDB, self-managed PG | ACID for state machines, complex queries, JSONB, read replicas, Global DB for multi-region |
| **ElastiCache Redis Cluster** | Self-managed Redis, Valkey, MemoryDB | Sub-ms latency, sorted sets for queue positioning, pub/sub, Lua scripts, Global Datastore |
| **EC2 Auto Scaling + gVisor** | Fargate, EKS, Lambda | Cost-effective for long-running, full kernel isolation (gVisor), custom AMIs, spot integration |
| **Fargate Spot for burst** | EC2 Spot, Lambda | Serverless burst, no node management, per-second billing, 70% discount |
| **S3 + Lifecycle** | EFS, FSx, local disks | Unlimited, durable, tiered storage, presigned URLs, event notifications |
| **Loki / CloudWatch Logs** | ELK, Datadog, Splunk | Cost-effective log aggregation, label-based, integrates with Prometheus/Grafana |
| **EventBridge** | Kafka, SNS, direct calls | Serverless event bus, schema registry, replay, 100+ AWS service integrations |
| **Step Functions** | Airflow, Temporal, custom | Managed state machine, visual debugging, integrates with EventBridge, 1yr execution history |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Task Execution Lifecycle

```mermaid
stateDiagram-v2
    [*] --> SUBMITTED: POST /tasks
    SUBMITTED --> PENDING: Persisted to DB
    PENDING --> QUEUED: Scheduler enqueues
    QUEUED --> ASSIGNED: Worker pulls from SQS
    ASSIGNED --> RUNNING: Sandbox starts
    RUNNING --> SUCCEEDED: Exit code 0
    RUNNING --> FAILED: Non-zero exit / timeout / OOM
    RUNNING --> CANCELLED: DELETE /tasks/{id}
    FAILED --> RETRYING: Attempts < max_attempts
    RETRYING --> QUEUED: Backoff elapsed
    FAILED --> DEAD_LETTER: Attempts >= max_attempts
    SUCCEEDED --> [*]
    CANCELLED --> [*]
    DEAD_LETTER --> [*]
```

**Detailed Steps:**

1. **Submission** (API)
   - Validate runtime spec (image exists, resources within quota)
   - Check idempotency key (Redis `SET NX`)
   - Insert task row in Aurora (status=`pending`)
   - Return `202 Accepted` with `task_id`

2. **Scheduling** (Scheduler Service, runs every 10s)
   - Query: `SELECT * FROM tasks WHERE status='pending' AND (schedule_type='immediate' OR (schedule_type='delayed' AND run_at <= now()) OR (schedule_type='cron' AND next_run <= now()))`
   - For each task: check dependencies (all `depends_on` tasks in `succeeded`)
   - If ready: `SendMessageBatch` to SQS FIFO (MessageGroupId = tenant_id for ordering)
   - Update task: `status=queued`, `queued_at=now`, `queue_position` (from Redis ZRANK)

3. **Worker Assignment** (Worker Agent)
   - Long-poll SQS (`ReceiveMessage`, `WaitTimeSeconds=20`, `MaxNumberOfMessages=1`)
   - Message contains: `task_id`, `attempt_number`, `runtime_spec`, `timeout`
   - Update Aurora: `status=running`, `worker_id`, `started_at`, `attempt_number++`
   - Acquire distributed lock: `SET lock:task:{task_id} {worker_id} NX PX 30000` (renew every 10s)
   - Register capacity reduction in Redis: `ZINCRBY workers:available -{cpu_millicores} {worker_id}`

4. **Execution** (Sandbox)
   - Pull container image (layer caching on worker)
   - Create sandbox: gVisor (`runsc`) or Firecracker microVM
   - Inject secrets via environment variables (from AWS Secrets Manager)
   - Mount ephemeral storage (tmpfs or EBS volume)
   - Set cgroups limits: CPU quota, memory limit, pids limit
   - Execute command, stream stdout/stderr to Loki (batch every 1s or 64KB)
   - Send heartbeats to Redis every 10s (progress %, resource usage)

5. **Completion**
   - On exit: capture exit code, duration, resource usage
   - Upload artifacts to S3 (multipart for >5MB, presigned URLs from API)
   - Update Aurora: `status=succeeded/failed`, `result`, `finished_at`
   - Release lock: `DEL lock:task:{task_id}` (only if owner)
   - Restore capacity: `ZINCRBY workers:available +{cpu_millicores} {worker_id}`
   - Delete SQS message (or let visibility timeout expire on failure)

6. **Post-Completion**
   - EventBridge: `TaskCompleted` event (detail: task_id, status, tenant_id)
   - Dependency Resolver consumes event, checks `reverse_deps`, enqueues ready tasks
   - If failed & retries left: schedule retry with `MessageDelaySeconds` (exponential backoff + jitter)
   - If failed & no retries: send to DLQ, alert on-call

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Duplicate submission** | Idempotency key (Redis `SET NX` + PG unique constraint) |
| **Double worker assignment** | SQS visibility timeout (30s default, extended to task timeout + buffer); distributed lock on task |
| **Concurrent status updates** | Optimistic locking: `UPDATE tasks SET ... WHERE task_id=? AND version=?` |
| **Dependency race** | Dependency resolver uses `SELECT FOR UPDATE` on dependent tasks; EventBridge ensures ordering |
| **Worker heartbeat vs termination** | Worker Manager marks worker `draining` on scale-in; waits for `current_task_id` to clear or timeout |

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| Task submission (idempotent) | **Strong** (linearizable) | Client must see same task_id on retry |
| Task status read | **Read-your-writes** | After submit, GET returns latest status |
| Queue position | **Eventual** | Approximate; Redis ZRANK updated async |
| Task enqueue order | **Per-tenant FIFO** | SQS FIFO MessageGroupId = tenant_id |
| Dependency resolution | **Eventual** (seconds) | EventBridge → Resolver → SQS |
| Worker capacity | **Eventual** (10s heartbeat) | Scheduler uses stale-acceptable data |

### Caching Strategy

| Cache | Key | TTL | Invalidation |
|-------|-----|-----|--------------|
| Tenant quota | `quota:{tenant_id}` | 30s | On quota change, task start/end |
| Worker capacity | `worker:cap:{worker_id}` | 15s | Heartbeat updates (Redis ZSET) |
| Task metadata (read-heavy) | `task:{task_id}` | 60s | On status change (pub/sub) |
| Container image manifest | `image:{digest}` | 24h | On image push (ECR webhook) |
| Queue depth per priority | `queue:depth:{priority}` | 10s | Scheduler updates after enqueue |

**Cache-Aside Pattern**: API reads cache → if miss, read DB → write cache. Worker Manager writes cache on heartbeat.

### Asynchronous Processing

**Queue Design: SQS FIFO per Priority**
- Three queues: `tasks-high.fifo`, `tasks-normal.fifo`, `tasks-low.fifo`
- `MessageGroupId = tenant_id` → per-tenant ordering, cross-tenant parallelism
- `MessageDeduplicationId = task_id` → exactly-once enqueue (5min dedup window)
- **Priority consumption**: Workers poll high → normal → low (weighted: 60/30/10)
- **Visibility Timeout**: Set to `task.timeout_seconds + 300` (5min buffer for heartbeats)
- **Dead Letter Queue**: Each priority queue has DLQ (`maxReceiveCount=max_attempts+1`)

**Retry with Exponential Backoff**
```
Attempt 1: immediate (or scheduled)
Attempt 2: backoff_seconds * 2^0 + jitter (e.g., 60s ± 10%)
Attempt 3: backoff_seconds * 2^1 + jitter (120s ± 10%)
Attempt N: min(backoff_seconds * 2^(N-2), max_backoff_seconds) + jitter
```
Implemented via SQS `MessageDelaySeconds` on re-queue (max 15min). For longer backoffs, Scheduler re-enqueues via EventBridge schedule.

**Dead Letter Queue Handling**
- DLQ messages contain: task_id, attempt_count, last_error, original_queue
- Alert: CloudWatch Alarm on `ApproximateNumberOfMessagesVisible > 0`
- Manual replay: Admin API `POST /admin/dlq/{message_id}/replay` → resets attempt_count, re-enqueues

### Failure Scenarios & Recovery

| Failure | Detection | Recovery |
|---------|-----------|----------|
| **Worker crashes mid-task** | Heartbeat missing > 30s (3× interval) | Worker Manager marks worker `unhealthy`; task lock expires (TTL); Scheduler re-queues task (visibility timeout) |
| **Worker OOM/killed** | Exit code 137, cgroup events | Same as crash; task retried on different worker |
| **Sandbox escape attempt** | gVisor/Firecracker logs, seccomp violations | Worker Agent kills task, marks failed, alerts security |
| **SQS message lost** | Not possible (SQS durability 99.999999999%) | N/A |
| **Aurora writer failover** | RDS failover (30-60s) | API retries with exponential backoff; read replicas serve reads |
| **Redis node failure** | ElastiCache auto-failover | Cluster mode: slots reassigned; Lua scripts re-executed |
| **S3 upload failure** | SDK retry (3×) then fail | Task marked failed; artifact upload retried on next attempt |
| **Dependency cycle** | Detected at submit (DFS on depends_on) | Reject at API with `400 CYCLE_DETECTED` |
| **Scheduler crash** | Leader election (Redis `SET NX` lease) | Standby takes over within 10s; no duplicate enqueues (idempotent SQS) |

### Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **Scheduler polling DB** | High DB CPU, lag in enqueue | Push-based: EventBridge rule on `tasks` table via CDC (Debezium) → EventBridge → Scheduler |
| **SQS polling overhead** | Empty receives cost $ | Long polling (20s), batch receive (10 msg), workers scale on `ApproximateNumberOfMessagesVisible` |
| **Redis sorted set contention** | High latency on ZADD/ZPOPMIN | Shard queues by tenant hash: `queue:{priority}:{shard}`; 16 shards |
| **Artifact upload bandwidth** | Worker network saturation | S3 multipart upload, bandwidth throttling (token bucket per worker), VPC endpoints |
| **Log ingestion** | Loki OOM, high cost | Sampling (10% for debug), compression (snappy), retention policies, structured JSON |
| **Aurora connections** | Max connections reached | RDS Proxy (connection pooling), Fargate tasks use Proxy endpoint |
| **Cold start (container pull)** | Queue-to-start latency high | Pre-pull common images on worker AMIs; ECR pull-through cache; layer caching |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Component | Scaling Trigger | Mechanism |
|-----------|-----------------|-----------|
| **Task API** | CPU > 70%, latency p99 > 200ms | Fargate Service Auto Scaling (target tracking) |
| **Scheduler** | Queue depth > 1000 per shard | Single leader (Redis lease); add shards (partition by tenant) |
| **Worker Fleet** | `ApproximateNumberOfMessagesVisible` > target_depth × workers | EC2 ASG target tracking; Fargate Spot for burst |
| **Redis** | Memory > 70%, CPU > 60% | ElastiCache Cluster: add shards (online resharding) |
| **Aurora** | CPU > 70%, storage > 80% | Read replicas (up to 15); storage auto-scales |
| **SQS** | Automatic | No action needed (managed) |

**Worker Autoscaling Algorithm:**
```
target_workers = ceil(queue_depth / tasks_per_worker)
tasks_per_worker = min(cpu_cores / avg_task_cpu, memory_gib / avg_task_mem)
min_workers = pool.min_workers
max_workers = pool.max_workers
desired = clamp(target_workers, min_workers, max_workers)
```
Cooldown: scale-up 3min, scale-down 10min (prevent thrashing).

### Load Balancing
- **API Gateway**: ALB distributes across Fargate tasks (round-robin, least outstanding requests)
- **SQS**: Workers pull from multiple queues; priority via weighted polling
- **Worker Assignment**: No central dispatcher; workers self-assign via SQS pull (avoids single point of contention)

### Fault Tolerance
- **Multi-AZ**: All services deployed across 3 AZs (Fargate, Aurora, ElastiCache, ASG)
- **Graceful Degradation**:
  - Redis unavailable → Queue position unknown, but SQS still works; fallback to DB for scheduling
  - Loki unavailable → Logs buffered on worker disk (1GB), flushed on recovery
  - S3 unavailable → Artifacts stored locally, retry with exponential backoff
- **Circuit Breaker**: Worker Agent uses circuit breaker for S3/Loki/Secrets Manager calls

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | 15 min | Multi-region active-active; Route53 failover |
| **RPO (Recovery Point Objective)** | 1 min | Aurora Global DB (1s replication lag), S3 CRR (async, ~min) |
| **Control Plane AZ failure** | < 30s failover | ALB + Fargate multi-AZ; Aurora auto-failover |
| **Region failure** | < 5 min failover | Route53 health checks → failover to secondary; workers drain in-place |

**Multi-Region Strategy:**
- **Active-Active for Control Plane**: Both regions accept writes (Aurora Global DB with write forwarding)
- **Task Affinity**: Tasks execute in region where submitted (data locality, latency)
- **Cross-Region Queue**: Not needed; each region has own SQS; global tasks use EventBridge cross-region

### Performance Optimization
- **Connection Pooling**: RDS Proxy for Aurora (reduces connection overhead 10×)
- **Batch Operations**: SQS `SendMessageBatch` (10 msg), `DeleteMessageBatch`; DB bulk inserts
- **Async I/O**: Worker Agent uses async runtime (Tokio/asyncio) for heartbeats, log streaming, artifact upload
- **Compression**: Logs (snappy), artifacts (gzip if compressible), API responses (gzip/br)
- **Caching**: Redis for quota, worker capacity, task metadata; CDN for artifact downloads
- **VPC Endpoints**: S3, DynamoDB, Secrets Manager, ECR — no NAT gateway traffic

---

## 9. Security & Data Protection

### Authentication
- **Primary**: OIDC/JWT (Auth0, Okta, AWS Cognito, Azure AD)
- **Service-to-Service**: mTLS (SPIFFE/SPIRE) or AWS IAM roles for service accounts (IRSA)
- **CI/CD**: Long-lived API keys (rotated quarterly, scoped to tenant)

### Authorization (RBAC)
| Role | Permissions |
|------|-------------|
| `task.submitter` | `POST /tasks`, `GET /tasks/{id}`, `GET /tasks/{id}/logs` |
| `task.viewer` | `GET /tasks`, `GET /tasks/{id}`, `GET /artifacts` |
| `task.admin` | `DELETE /tasks/{id}`, `POST /tasks/{id}/retry`, quota management |
| `platform.operator` | Worker pool management, DLQ replay, global quotas |

**Enforcement**: API Gateway Lambda Authorizer → validates JWT, checks scope, injects `tenant_id` header.

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.3 everywhere (ALB, API Gateway, gRPC, Redis, Aurora, S3) |
| **At Rest (Aurora)** | AWS KMS managed key (AES-256), automatic rotation |
| **At Rest (Redis)** | ElastiCache encryption at rest (KMS) + in-transit (TLS) |
| **At Rest (S3)** | SSE-S3 (default) or SSE-KMS (customer key) |
| **Secrets** | AWS Secrets Manager (KMS encrypted), injected at runtime only |

### PII / Sensitive Data
- **Task payloads** may contain secrets → Never log full payload; redact in logs
- **Secrets injection**: Runtime-only via environment variables (not in DB, not in container image)
- **Artifact scanning**: Optional malware scan (ClamAV) on upload; DLP for credentials
- **Data minimization**: Store only metadata in DB; large payloads in S3 with short-lived presigned URLs

### Abuse Prevention
- **Rate Limiting**: API Gateway usage plans (per API key: 1000 req/min burst, 100 req/s sustained)
- **Quota Enforcement**: Per-tenant concurrent tasks, CPU, memory, storage (checked at submit + runtime)
- **Priority Abuse**: High-priority tasks consume quota 10×; require `task.admin` role
- **Resource Exhaustion**: cgroups limits per task; worker-level `ulimit`; sandbox seccomp profile
- **DDoS**: AWS Shield Standard (ALB), WAF rules (IP reputation, rate-based)

### Audit Logging
- **CloudTrail**: All AWS API calls (S3, SQS, Aurora, IAM)
- **Application Audit**: Structured logs to Loki (immutable) for:
  - Task submit/cancel/retry (user, tenant, task_id, timestamp)
  - Quota changes (operator, old/new values)
  - Worker pool changes (scale events, config changes)
  - DLQ replay (operator, reason)
- **Retention**: 7 years (compliance), stored in S3 Glacier Deep Archive

---

## 10. Observability & Operations

### Metrics (Prometheus / CloudWatch)

| Metric | Type | Labels | Alert Threshold |
|--------|------|--------|-----------------|
| `tasks_submitted_total` | Counter | tenant, priority, runtime | — |
| `tasks_completed_total` | Counter | tenant, status (succeeded/failed/cancelled) | — |
| `task_queue_depth` | Gauge | priority, tenant | > 10,000 for 5min |
| `task_queue_latency_seconds` | Histogram | priority, tenant | p99 > 300s |
| `task_execution_duration_seconds` | Histogram | tenant, runtime, status | p99 > timeout * 0.8 |
| `worker_count` | Gauge | pool, status (healthy/draining/unhealthy) | < min_workers |
| `worker_capacity_utilization` | Gauge | pool | > 85% for 10min |
| `task_retry_rate` | Gauge | tenant | > 20% |
| `dlq_size` | Gauge | priority | > 0 |
| `api_request_latency_seconds` | Histogram | endpoint, status | p99 > 500ms |
| `artifact_upload_duration_seconds` | Histogram | size_bucket | p99 > 300s |

### Logging
- **Format**: JSON, structured fields: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `tenant_id`, `task_id`, `worker_id`
- **Correlation**: `trace_id` propagated via `X-B3-TraceId` header; Worker Agent injects into all child spans
- **Levels**: `DEBUG` (dev), `INFO` (prod), `WARN` (retry, throttle), `ERROR` (failures), `CRITICAL` (data loss)
- **Sampling**: Tail-based sampling (keep all errors, 10% of success traces)

### Distributed Tracing (X-Ray / Tempo)
- **Trace Context**: W3C TraceContext (`traceparent`, `tracestate`)
- **Spans**:
  - `api.submit` (API Gateway → Task API → DB → SQS)
  - `scheduler.enqueue` (Scheduler → SQS)
  - `worker.execute` (Worker → Sandbox → S3/Loki)
  - `dependency.resolve` (EventBridge → Resolver → SQS)
- **Sampling Rate**: 100% for errors, 10% for success, 100% for high-priority

### Alerting (Alertmanager / CloudWatch Alarms)

| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `TaskQueueBacklogHigh` | `task_queue_depth > 10000` for 5m | Warning | Scale workers; check worker health |
| `TaskQueueLatencyHigh` | `task_queue_latency_seconds{p99} > 300` | Critical | Check scheduler; check worker capacity |
| `WorkerPoolUnhealthy` | `worker_count{status="healthy"} < min_workers` | Critical | Check ASG events; check instance health |
| `DLQNotEmpty` | `dlq_size > 0` | Critical | Investigate DLQ messages; replay or fix |
| `TaskRetryRateHigh` | `task_retry_rate > 0.2` | Warning | Check common failure patterns; check image pulls |
| `APILatencyHigh` | `api_request_latency_seconds{p99} > 500ms` | Warning | Check DB/Redis latency; scale API |
| `ArtifactUploadFailures` | `rate(artifact_upload_failures_total[5m]) > 0.01` | Warning | Check S3 health; worker network |

### Operational Recovery

| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **Tasks stuck in queue** | Check `worker_capacity_utilization`, `worker_count`, SQS `ApproximateAgeOfOldestMessage` | Scale workers; drain unhealthy; check image pull errors |
| **High task failure rate** | Query `execution_attempts` for error patterns; check Loki for worker logs | Fix root cause (image, resources, code); replay from DLQ |
| **Scheduler not enqueueing** | Check Scheduler logs; check Aurora `tasks` table for `pending` stuck | Restart Scheduler; check leader election lock |
| **Worker heartbeats missing** | Check ASG instance health; check security groups; check Redis connectivity | Replace instances; check VPC endpoints |
| **Artifact uploads failing** | Check S3 error codes (throttling, permissions, network) | Retry with backoff; check VPC endpoint; check IAM role |
| **Region degraded** | Route53 health checks; CloudWatch cross-region | Failover DNS; drain tasks in affected region |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **SQS FIFO over Kafka** | Managed, infinite scale, native delay, DLQ, FIFO per tenant, $0.40/M vs Kafka ops burden | Kafka (replay, higher throughput), RabbitMQ (routing), Redis Streams (simpler) |
| **gVisor/Firecracker over plain containers** | Strong isolation (no shared kernel), prevents escape, supports untrusted code | Plain Docker (weak isolation), Kata Containers (heavier), Lambda (15min max) |
| **Aurora PostgreSQL over DynamoDB** | ACID transactions for state machine, complex queries, JSONB, foreign keys, Global DB | DynamoDB (simpler scale, no transactions across items), CockroachDB (multi-region strong) |
| **Pull-based worker assignment** | No central dispatcher bottleneck, workers self-throttle, natural backpressure | Push (dispatcher assigns), hybrid (dispatcher + pull) |
| **Per-tenant FIFO (MessageGroupId)** | Fairness: noisy tenant doesn't starve others; ordering within tenant | Global FIFO (starvation), priority-only (no ordering) |
| **EventBridge for async events** | Serverless, schema registry, replay, 100+ integrations, cross-region | Kafka (ops), SNS (no ordering/replay), direct gRPC (coupling) |
| **Redis for queue positioning** | Sub-ms ZRANK for queue_position API; sorted sets for priority | DB `COUNT(*)` (slow), SQS `ApproximateNumberOfMessages` (inaccurate) |
| **Fargate Spot for burst** | 70% discount, no node management, per-second billing | EC2 Spot (node management), Lambda (duration limit) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Kubernetes (EKS) for workers** | Operational complexity; gVisor on EKS requires privileged daemonset; Fargate/EC2 simpler |
| **Temporal/Step Functions for task execution** | Overkill for single tasks; designed for workflows; adds latency |
| **Lambda for task execution** | 15min max duration, 10GB memory, no GPU, cold starts, no background processes |
| **Single global queue (no priority)** | No differentiation; critical tasks blocked by bulk jobs |
| **Database-backed queue (SKIP LOCKED)** | Doesn't scale to 10K QPS; connection contention; no native delay/DLQ |
| **WebSocket for log streaming** | Complex scaling (sticky sessions); SSE simpler, works over HTTP/2 |
| **Custom scheduler (K8s scheduler framework)** | Reinventing; SQS + Scheduler service simpler for this use case |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **SQS FIFO throughput** | 3,000 msg/s per queue (30,000 with batching) | Shard by tenant hash (16 shards per priority); use standard SQS for low-priority |
| **Visibility timeout max 12h** | Tasks > 12h need heartbeat-based extension | Worker extends visibility via `ChangeMessageVisibility` every 10min |
| **Aurora write throughput** | Single writer; ~10K writes/s | Read replicas for reads; batch writes; partition by tenant if needed |
| **Redis memory for queue position** | 10M tasks × 100 bytes = 1GB (manageable) | TTL on completed tasks; only track `pending/queued` |
| **gVisor overhead** | ~5-15% CPU, ~10% memory | Acceptable for security; Firecracker lower overhead but needs KVM |
| **Cross-region latency** | 70ms US-EU; affects global scheduling | Task affinity to submission region; async cross-region only for DR |

### Future Improvements

1. **GPU/Accelerator Support**: Worker pools with `gpu: nvidia.com/gpu`, device plugin, NVIDIA container toolkit
2. **Workflow/DAG Engine**: Native Step Functions integration for multi-step pipelines
3. **Preemptive Scheduling**: High-priority tasks can preempt low-priority (checkpoint/restore via CRIU)
4. **Custom Runtimes**: WASI, WebAssembly Components, Unikernels (Nanos, OSv)
5. **Cost Attribution**: Per-task cost tracking (compute, storage, network) → showback/chargeback
6. **Advanced Fair Sharing**: Hierarchical quotas (org → team → project), weighted fair queuing
7. **Spot Instance Interruption Handling**: 2-min warning → checkpoint, drain, re-queue
8. **ML-based Autoscaling**: Predictive scaling based on historical queue patterns

---

## Interview Summary

### Core Architectural Decisions (3-5 Most Important)

1. **SQS FIFO + Priority Sharding** — Managed queue with native priority (3 queues), per-tenant ordering via `MessageGroupId`, built-in DLQ and delay. Avoids Kafka ops burden while meeting throughput needs.

2. **Pull-Based Worker Model with gVisor/Firecracker** — Workers self-assign via long-polling; no central dispatcher bottleneck. Strong sandbox isolation for untrusted code without VM overhead.

3. **Aurora PostgreSQL for Task State Machine** — ACID transactions for complex status transitions (pending→queued→running→succeeded/failed), dependency resolution, idempotency. Global DB for multi-region.

4. **EventBridge for Decoupled Async Events** — Task completion, dependency resolution, scheduling, DLQ alerts all via serverless event bus. Enables replay, schema evolution, cross-region.

5. **Redis for Real-Time Metadata** — Queue position (ZRANK), worker capacity (ZSET), quotas, idempotency keys. Sub-ms reads for hot paths; TTL-based cleanup.

### Biggest Technical Challenges

1. **Queue-to-Start Latency at Scale** — Cold container pulls, worker scale-up lag, scheduler polling interval. Solved by pre-pulled images, predictive autoscaling, push-based scheduling (CDC).

2. **Exactly-Once Execution Semantics** — Network partitions, worker crashes, SQS visibility timeout. Solved by idempotency keys (client), distributed locks (task), SQS deduplication (enqueue), at-least-once + dedupe (consumer).

3. **Multi-Tenant Fairness & Isolation** — Noisy neighbor (queue starvation, resource hogging). Solved by per-tenant FIFO, quota enforcement at submit + runtime, priority weighting, cgroups limits.

4. **Large Artifact Handling** — GB-scale outputs, bandwidth, cost. Solved by S3 multipart upload, presigned URLs, lifecycle policies, VPC endpoints, compression.

5. **Observability at 10K Tasks/sec** — Cardinality explosion (task_id, tenant_id). Solved by structured logging (Loki), metric labels bounded (tenant, priority, status), trace sampling.

### Key Trade-offs

| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Availability** | Strong for submit/status; eventual for queue position | Queue position may be stale by seconds |
| **Latency vs Cost** | Fargate Spot for burst (70% off) | Cold start ~10s; not for latency-critical |
| **Isolation vs Density** | gVisor (5-15% overhead) | Fewer tasks per worker vs plain containers |
| **Simplicity vs Features** | SQS FIFO (managed) | No message replay (Kafka); 12h max visibility timeout |
| **Multi-Region Active-Active** | Aurora Global DB + SQS per region | Cross-region task dependencies complex; eventual consistency |

### Potential Follow-up Questions

1. **How would you handle tasks that run for days?**
   - Checkpoint/restore (CRIU), periodic heartbeats, visibility timeout extension, spot interruption handling.

2. **How to support task dependencies with cycles?**
   - Detect at submit (DFS), reject; or allow with max depth, timeout.

3. **How to reduce queue-to-start latency for short tasks?**
   - Warm worker pool (min_workers), pre-pulled images, Firecracker snapshots, Lambda for <15min tasks.

4. **How to implement priority preemption?**
   - Low-priority task checkpoints (CRIU), worker drains, high-priority scheduled; complex, rarely worth it.

5. **How to handle tenant "burst" without affecting others?**
   - Per-tenant queue shards, quota on concurrent tasks, priority weighting, separate worker pools (dedicated).

6. **What if SQS FIFO throughput limit is hit?**
   - Shard queues (tenant hash → 16 shards), use standard SQS for low-priority, batch SendMessageBatch.

7. **How to debug a task that "disappeared"?**
   - Trace via `trace_id` across API → Scheduler → SQS → Worker → DB; check DLQ; check worker logs in Loki.

8. **How to migrate from this design to a workflow engine?**
   - Task Executor becomes a "task" type in Step Functions/Temporal; API unchanged; workers become activity workers.

---

*Document Version: 1.0*  
*Generated: 2024-12-06*  
*Template: Generic_format.md v1.0*