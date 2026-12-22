# Design a Workflow Engine

## 1. Problem Understanding

### Problem Statement
Design a **Workflow Engine** that allows developers to define, execute, and manage long-running, multi-step business processes (workflows) with support for:
- **Stateful execution** with persistence and recovery
- **Human-in-the-loop** tasks (approvals, manual interventions)
- **Retry, timeout, and compensation** (saga pattern) for failure handling
- **Versioning** of workflow definitions
- **Observability** (tracing, metrics, debugging)
- **Scalability** to millions of concurrent workflow executions

The engine should be usable as a library (embedded) or as a managed service, supporting both **orchestration** (centralized coordinator) and **choreography** (event-driven) patterns.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Target users?** | Backend engineers building order processing, onboarding, CI/CD pipelines, data pipelines, approval chains |
| **Execution model?** | Both **orchestrated** (central state machine) and **choreographed** (event-driven); orchestration is primary for complex flows |
| **State persistence?** | Durable, queryable, with full history for replay/debugging |
| **Human tasks?** | Yes — async callbacks, SLA timers, escalation |
| **Scale?** | 10K–1M workflows/sec; 10–100 steps per workflow; state size 1KB–10MB |
| **Multi-tenancy?** | Yes — tenant isolation, quotas, separate namespaces |
| **Language SDKs?** | Go, TypeScript, Python, Java — engine core in Go/Rust |
| **Deployment?** | Self-hosted (Kubernetes) + managed cloud (AWS) |

### Scope & Assumptions
| In Scope | Out of Scope |
|----------|--------------|
| Workflow definition (DSL/JSON/YAML) | Visual workflow designer (UI) |
| Execution engine (state machine) | Business rule engine (Drools-style) |
| Step types: activity, human, sub-workflow, wait, parallel, conditional | ML-based workflow optimization |
| Retry policies, timeouts, compensation (saga) | Distributed tracing backend (integrates with Jaeger/Zipkin) |
| Versioning & migration | Workflow marketplace/templates |
| Observability (metrics, logs, traces) | Custom scheduler (uses existing: cron, event-driven) |
| Multi-tenancy, RBAC | Cross-region active-active (future) |

### Actors / User Roles
| Role | Responsibilities |
|------|------------------|
| **Workflow Author** | Defines workflows (DSL), versions, tests locally |
| **Platform Engineer** | Deploys engine, configures workers, sets quotas |
| **Application Developer** | Starts workflows, signals human tasks, queries state |
| **Operations/SRE** | Monitors executions, replays failed runs, manages capacity |
| **Human Task Actor** | Approves/rejects manual steps via UI or API |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Define workflows as **DAG of steps** (activities, human tasks, sub-workflows, waits, parallel branches, conditionals) | P0 |
| FR2 | **Execute workflows** with durable state persistence at every step transition | P0 |
| FR3 | **Human-in-the-loop**: create tasks, assign, SLA timers, escalation, callback on completion | P0 |
| FR4 | **Retry policies**: exponential backoff, max attempts, retryable error classification | P0 |
| FR5 | **Timeouts**: per-step and per-workflow with configurable actions (retry, compensate, fail) | P0 |
| FR6 | **Compensation/Saga**: define compensating actions for each step; execute on failure | P0 |
| FR7 | **Versioning**: immutable workflow versions; running executions complete on their version; new executions use latest | P0 |
| FR8 | **Signals/Events**: external events can advance waiting workflows (e.g., payment webhook) | P0 |
| FR9 | **Query/Visibility**: list executions, filter by status, get full history, replay from step | P0 |
| FR10 | **Pause/Resume/Terminate**: operational control over running executions | P1 |
| FR11 | **Sub-workflows**: call child workflows with parent-child relationship | P1 |
| FR12 | **Parallel execution**: fan-out/fan-in with join semantics | P1 |
| FR13 | **Dynamic workflows**: construct workflow at runtime (advanced) | P2 |
| FR14 | **Multi-tenancy**: tenant isolation, quotas, separate namespaces | P1 |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Availability** | Engine API available for workflow start/query | 99.99% |
| **Durability** | No workflow state loss on engine crash | Zero data loss (RPO=0) |
| **Latency (p99)** | Workflow start → first step scheduled | < 100ms |
| **Latency (p99)** | Step completion → next step scheduled | < 50ms |
| **Throughput** | Workflow executions started per second | 100K/sec (burst 1M/sec) |
| **Concurrency** | Simultaneously running workflow executions | 10M+ |
| **Scalability** | Horizontal scaling of workers and API | Linear |
| **Consistency** | Workflow state transitions | Strong (linearizable) |
| **Read Model** | Execution listing, search | Eventual (< 1s) |
| **Recovery** | Engine restart recovers in-flight workflows | < 30s for 1M executions |
| **Observability** | Full distributed tracing, metrics, structured logs | 100% coverage |

### Out of Scope
- Visual workflow designer (drag-and-drop UI)
- Business rule engine (complex decision tables)
- ML-based workflow optimization/auto-scaling
- Cross-region active-active replication (single-region primary with DR)
- Custom scheduler (leverages Kubernetes cron, EventBridge, etc.)

---

## 3. Capacity Estimation

### Traffic Estimation
| Metric | Value | Calculation |
|--------|-------|-------------|
| **Tenants** | 1,000 | Mid-market to enterprise |
| **Workflows/tenant/day** | 10,000 | Average |
| **Total workflow starts/day** | 10M | 1,000 × 10,000 |
| **Peak factor** | 10x | Promo, batch jobs |
| **Peak workflow starts/sec** | ~11,500 | 10M × 10 / 86,400 |
| **Avg steps/workflow** | 20 | Mix of simple (5) and complex (100) |
| **Step executions/sec (peak)** | ~230,000 | 11,500 × 20 |
| **Concurrent executions** | 5M | 10M/day × avg 12hr duration / 86,400s |

### Read/Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| **Workflow start (write)** | 1 | Creates execution record |
| **Step completion (write)** | 20 | Per workflow |
| **State query (read)** | 100 | Polling, dashboards, APIs |
| **History/replay (read)** | 10 | Debugging, auditing |
| **Overall** | **~1:15 write:read** | Read-heavy for visibility |

### Storage Estimation
| Entity | Count | Size/Record | Daily Growth | 5-Year Total |
|--------|-------|-------------|--------------|--------------|
| **Workflow Definitions** | 100K versions | 10 KB | 1 GB | 50 GB |
| **Executions** | 10M/day | 2 KB | 20 GB | 36 TB |
| **Step Executions** | 200M/day | 1 KB | 200 GB | 365 TB |
| **Human Tasks** | 1M/day | 500 B | 0.5 GB | 1 TB |
| **Events/Signals** | 50M/day | 500 B | 25 GB | 45 TB |
| **Outbox/Event Log** | 200M/day | 1 KB | 200 GB | 365 TB |
| **Total (hot)** | — | — | **~450 GB/day** | **~800 TB** |

**Storage Tiering:**
- **Hot (last 30 days)**: SSD (PostgreSQL, DynamoDB) — ~15 TB
- **Warm (30 days – 1 year)**: Compressed columnar (ClickHouse, Athena) — ~150 TB
- **Cold (1–5 years)**: S3 Glacier — ~650 TB

### Bandwidth Estimation
| Direction | Peak | Average |
|-----------|------|---------|
| **Ingress (API, events)** | 50 MB/s | 5 MB/s |
| **Egress (queries, webhooks)** | 200 MB/s | 20 MB/s |
| **Inter-service (engine ↔ workers)** | 1 GB/s | 100 MB/s |

### Key Observations
1. **Write path is latency-critical** — step transitions must persist in < 50ms p99
2. **Read path is high-volume** — execution listing, dashboards need read replicas / materialized views
3. **State size varies** — small workflows (1 KB) to large (10 MB with payloads); large payloads → S3 reference
4. **Event log is append-only** — ideal for Kafka/EventBridge; enables replay, audit, CDC
5. **Human tasks add async wait** — executions can stay "running" for days; need efficient polling/notification

---

## 4. API Design

### Core Endpoints

#### Workflow Definition Management
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/namespaces/{namespace}/workflows` | Register new workflow version |
| `GET` | `/api/v1/namespaces/{namespace}/workflows/{name}` | Get latest version |
| `GET` | `/api/v1/namespaces/{namespace}/workflows/{name}/versions/{version}` | Get specific version |
| `GET` | `/api/v1/namespaces/{namespace}/workflows` | List workflows (filter: name, tag) |
| `DELETE` | `/api/v1/namespaces/{namespace}/workflows/{name}/versions/{version}` | Deprecate version (soft) |

#### Execution Management
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/namespaces/{namespace}/executions` | Start new workflow execution |
| `GET` | `/api/v1/namespaces/{namespace}/executions/{executionId}` | Get execution state & history |
| `GET` | `/api/v1/namespaces/{namespace}/executions` | List executions (filter: workflow, status, time, tags) |
| `POST` | `/api/v1/namespaces/{namespace}/executions/{executionId}/pause` | Pause execution |
| `POST` | `/api/v1/namespaces/{namespace}/executions/{executionId}/resume` | Resume paused execution |
| `POST` | `/api/v1/namespaces/{namespace}/executions/{executionId}/terminate` | Terminate with optional compensation |
| `POST` | `/api/v1/namespaces/{namespace}/executions/{executionId}/replay` | Replay from specific step (new execution) |

#### Human Task & Signals
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/namespaces/{namespace}/tasks/{taskId}/complete` | Complete human task (approve/reject + output) |
| `POST` | `/api/v1/namespaces/{namespace}/executions/{executionId}/signal` | Send signal to waiting workflow |
| `GET` | `/api/v1/namespaces/{namespace}/tasks` | List tasks (assignee, status, workflow) |

### Request/Response Examples

#### Start Workflow Execution
```http
POST /api/v1/namespaces/prod/executions
Content-Type: application/json
Idempotency-Key: exec-order-12345
Authorization: Bearer <token>

{
  "workflowName": "order-fulfillment",
  "version": "v3",
  "input": {
    "orderId": "ord-789",
    "customerId": "cust-456",
    "items": [{"sku": "ABC", "qty": 2}]
  },
  "options": {
    "priority": "normal",
    "tags": {"region": "us-east", "channel": "web"},
    "timeoutSeconds": 86400
  }
}
```

```http
HTTP/1.1 202 Accepted
Content-Type: application/json

{
  "executionId": "exec-a1b2c3d4",
  "workflowName": "order-fulfillment",
  "version": "v3",
  "status": "RUNNING",
  "startTime": "2026-01-15T10:30:00Z",
  "links": {
    "self": "/api/v1/namespaces/prod/executions/exec-a1b2c3d4",
    "history": "/api/v1/namespaces/prod/executions/exec-a1b2c3d4/history"
  }
}
```

#### Get Execution State
```http
GET /api/v1/namespaces/prod/executions/exec-a1b2c3d4
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "executionId": "exec-a1b2c3d4",
  "workflowName": "order-fulfillment",
  "version": "v3",
  "status": "RUNNING",
  "currentStep": "payment-capture",
  "startTime": "2026-01-15T10:30:00Z",
  "lastUpdateTime": "2026-01-15T10:30:05Z",
  "input": { "orderId": "ord-789", ... },
  "output": null,
  "steps": [
    {"name": "validate-inventory", "status": "COMPLETED", "startTime": "...", "endTime": "...", "output": {"available": true}},
    {"name": "payment-capture", "status": "RUNNING", "startTime": "...", "attempt": 1, "heartbeat": "..."},
    {"name": "ship-order", "status": "PENDING", "dependsOn": ["payment-capture"]}
  ],
  "variables": {"paymentIntentId": "pi_xyz"},
  "tags": {"region": "us-east"}
}
```

#### Complete Human Task
```http
POST /api/v1/namespaces/prod/tasks/task-xyz789/complete
Content-Type: application/json
Authorization: Bearer <token>

{
  "action": "APPROVE",
  "output": {"approvedBy": "manager-123", "notes": "OK for shipment"},
  "idempotencyKey": "task-complete-abc"
}
```

### Authentication & Authorization
- **Authentication**: JWT (OIDC) or mTLS for service-to-service
- **Authorization**: RBAC per namespace
  - `workflow.author` — register/update workflows
  - `workflow.executor` — start, signal, query executions
  - `workflow.operator` — pause, resume, terminate, replay
  - `task.assignee` — complete assigned human tasks
  - `admin` — all permissions, namespace management
- **Resource-level**: Execution tags can restrict visibility (e.g., `team:payments`)

### Pagination & Filtering
- **Cursor-based pagination** for all list endpoints (`cursor`, `limit` max 1000)
- **Filters**: `workflowName`, `status`, `startTime[gte/lte]`, `tags.key=value`, `assignee`
- **Sorting**: `startTime` (default desc), `lastUpdateTime`

### Idempotency
- **Workflow start**: `Idempotency-Key` header → deduplication window 24hrs; returns existing executionId if duplicate
- **Task completion**: `idempotencyKey` in body → prevents double-approval
- **Signal delivery**: Signal name + executionId + payload hash → at-least-once delivery with deduplication

### Error Handling
| HTTP Code | Error Code | Meaning | Retryable |
|-----------|------------|---------|-----------|
| 400 | `INVALID_INPUT` | Validation failed | No |
| 404 | `NOT_FOUND` | Workflow/execution/task not found | No |
| 409 | `CONFLICT` | Version conflict, duplicate idempotency key | No |
| 422 | `INVALID_TRANSITION` | Illegal state transition (e.g., complete completed task) | No |
| 429 | `RATE_LIMITED` | Quota exceeded | Yes (backoff) |
| 500 | `INTERNAL_ERROR` | Engine failure | Yes |
| 503 | `UNAVAILABLE` | Engine overloaded/maintenance | Yes |

---

## 5. Data Model & Database Design

### Core Entities

```mermaid
erDiagram
    WORKFLOW_DEFINITION ||--o{ WORKFLOW_VERSION : has
    WORKFLOW_VERSION ||--o{ EXECUTION : instantiated_as
    EXECUTION ||--o{ STEP_EXECUTION : contains
    EXECUTION ||--o{ HUMAN_TASK : creates
    EXECUTION ||--o{ EXECUTION_EVENT : generates
    STEP_EXECUTION ||--o{ STEP_ATTEMPT : has
    STEP_EXECUTION }|--|| COMPENSATION : may_have
    HUMAN_TASK ||--o{ TASK_ASSIGNMENT : assigned_to
```

### Database Selection & Justification

| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Workflow Definitions & Versions** | **PostgreSQL** | Relational, ACID for versioning, JSONB for DSL, complex queries (tags, deprecation) |
| **Execution State (Current)** | **PostgreSQL** (Primary) + **Redis** (Cache) | Strong consistency for state transitions; Redis for low-latency reads (polling) |
| **Step Executions & History** | **PostgreSQL** (Partitioned by `execution_id`) | Append-only, ordered by sequence; partitioning by execution keeps related steps together |
| **Human Tasks** | **PostgreSQL** | Relational, assignments, SLA queries, indexing by assignee/status |
| **Event Log / Outbox** | **Apache Kafka** (or **AWS EventBridge/Kinesis**) | Append-only, high throughput, replay, CDC for read models |
| **Large Payloads (> 256 KB)** | **S3** (referenced by URI) | Cost-effective, unlimited size, separate lifecycle |
| **Read Models (Listings, Dashboards)** | **ClickHouse / Athena / Elasticsearch** | Columnar for analytics, full-text search for tags, pre-aggregated metrics |
| **Distributed Locks / Leader Election** | **Redis** (Redlock) / **etcd** | Lease-based locks for singleton workers, leader election for schedulers |

### Schema Design (PostgreSQL)

#### `workflow_definitions`
```sql
CREATE TABLE workflow_definitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    namespace       VARCHAR(100) NOT NULL,
    name            VARCHAR(200) NOT NULL,
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by      VARCHAR(200),
    UNIQUE (namespace, name)
);
```

#### `workflow_versions`
```sql
CREATE TABLE workflow_versions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_definition_id UUID NOT NULL REFERENCES workflow_definitions(id) ON DELETE CASCADE,
    version             VARCHAR(50) NOT NULL,           -- semver or hash
    dsl                 JSONB NOT NULL,                 -- Full workflow definition
    dsl_hash            CHAR(64) NOT NULL,              -- SHA-256 for deduplication
    entry_point         VARCHAR(100) NOT NULL,          -- First step name
    status              VARCHAR(20) NOT NULL DEFAULT 'ACTIVE', -- ACTIVE, DEPRECATED, ARCHIVED
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    deprecated_at       TIMESTAMPTZ,
    UNIQUE (workflow_definition_id, version)
);

CREATE INDEX idx_wf_version_lookup ON workflow_versions (workflow_definition_id, status, version);
```

#### `executions` (Partitioned by `namespace` + `created_at` monthly)
```sql
CREATE TABLE executions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    namespace           VARCHAR(100) NOT NULL,
    workflow_name       VARCHAR(200) NOT NULL,
    workflow_version_id UUID NOT NULL REFERENCES workflow_versions(id),
    version             VARCHAR(50) NOT NULL,           -- Denormalized for queries
    status              VARCHAR(30) NOT NULL,           -- RUNNING, COMPLETED, FAILED, PAUSED, TERMINATED, COMPENSATING
    input               JSONB NOT NULL,
    output              JSONB,
    variables           JSONB DEFAULT '{}',             -- Runtime variables
    tags                JSONB DEFAULT '{}',             -- Searchable tags
    current_step        VARCHAR(200),                   -- Current step name
    retry_count         INT DEFAULT 0,
    priority            INT DEFAULT 0,                  -- Higher = more urgent
    idempotency_key     VARCHAR(200),                   -- For deduplication
    started_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at        TIMESTAMPTZ,
    last_heartbeat      TIMESTAMPTZ,                    -- For stuck detection
    parent_execution_id UUID REFERENCES executions(id), -- Sub-workflow link
    root_execution_id   UUID REFERENCES executions(id), -- Root of hierarchy
    -- Partition key
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

-- Monthly partitions (auto-managed by pg_partman or similar)
CREATE INDEX idx_exec_namespace_status ON executions (namespace, status, created_at DESC);
CREATE INDEX idx_exec_workflow_version ON executions (workflow_version_id, status);
CREATE INDEX idx_exec_tags ON executions USING GIN (tags);
CREATE INDEX idx_exec_idempotency ON executions (namespace, idempotency_key) WHERE idempotency_key IS NOT NULL;
CREATE INDEX idx_exec_parent ON executions (parent_execution_id);
CREATE INDEX idx_exec_stuck ON executions (last_heartbeat) WHERE status = 'RUNNING';
```

#### `step_executions` (Partitioned by `execution_id` hash — keeps steps of one execution together)
```sql
CREATE TABLE step_executions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    execution_id        UUID NOT NULL REFERENCES executions(id) ON DELETE CASCADE,
    step_name           VARCHAR(200) NOT NULL,
    step_type           VARCHAR(30) NOT NULL,           -- ACTIVITY, HUMAN, SUB_WORKFLOW, WAIT, PARALLEL, CONDITIONAL
    status              VARCHAR(30) NOT NULL,           -- PENDING, RUNNING, COMPLETED, FAILED, SKIPPED, COMPENSATING, COMPENSATED
    input               JSONB,
    output              JSONB,
    error               JSONB,                          -- Error details if failed
    retry_policy        JSONB,                          -- Retry config for this step
    attempt             INT DEFAULT 0,
    max_attempts        INT DEFAULT 3,
    started_at          TIMESTAMPTZ,
    completed_at        TIMESTAMPTZ,
    scheduled_at        TIMESTAMPTZ,                    -- For delayed steps
    depends_on          VARCHAR(200)[],                 -- Step names this depends on
    compensation_step   VARCHAR(200),                   -- Name of compensation step
    -- Partition key
    sequence_num        BIGSERIAL NOT NULL              -- Global order within execution
) PARTITION BY HASH (execution_id);

CREATE INDEX idx_step_exec_execution ON step_executions (execution_id, sequence_num);
CREATE INDEX idx_step_exec_status ON step_executions (execution_id, status) WHERE status IN ('RUNNING', 'PENDING');
```

#### `step_attempts` (Detailed attempt history for debugging)
```sql
CREATE TABLE step_attempts (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    step_execution_id   UUID NOT NULL REFERENCES step_executions(id) ON DELETE CASCADE,
    attempt_number      INT NOT NULL,
    worker_id           VARCHAR(200),                   -- Which worker picked it up
    started_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at        TIMESTAMPTZ,
    status              VARCHAR(20) NOT NULL,           -- STARTED, COMPLETED, FAILED, TIMED_OUT
    input               JSONB,
    output              JSONB,
    error               JSONB,
    duration_ms         BIGINT
);

CREATE INDEX idx_step_attempt_step ON step_attempts (step_execution_id, attempt_number);
```

#### `human_tasks`
```sql
CREATE TABLE human_tasks (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    execution_id        UUID NOT NULL REFERENCES executions(id) ON DELETE CASCADE,
    step_execution_id   UUID NOT NULL REFERENCES step_executions(id) ON DELETE CASCADE,
    namespace           VARCHAR(100) NOT NULL,
    name                VARCHAR(200) NOT NULL,          -- Task type/name
    title               VARCHAR(500),                   -- Human-readable title
    description         TEXT,
    assignee            VARCHAR(200),                   -- User/group ID
    assignee_type       VARCHAR(20),                    -- USER, GROUP, ROLE
    status              VARCHAR(30) NOT NULL,           -- PENDING, ASSIGNED, IN_PROGRESS, COMPLETED, EXPIRED, CANCELLED
    priority            INT DEFAULT 0,
    input               JSONB NOT NULL,                 -- Data needed for decision
    output              JSONB,                          -- Result from human
    due_at              TIMESTAMPTZ,                    -- SLA deadline
    escalation_policy   JSONB,                          -- Escalation rules
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    assigned_at         TIMESTAMPTZ,
    completed_at        TIMESTAMPTZ,
    completed_by        VARCHAR(200)
);

CREATE INDEX idx_task_assignee_status ON human_tasks (namespace, assignee, status, due_at);
CREATE INDEX idx_task_execution ON human_tasks (execution_id);
CREATE INDEX idx_task_due ON human_tasks (due_at) WHERE status IN ('PENDING', 'ASSIGNED', 'IN_PROGRESS');
```

#### `execution_events` (Append-only event log for replay, audit, CDC)
```sql
CREATE TABLE execution_events (
    id                  BIGSERIAL PRIMARY KEY,          -- Global sequence for ordering
    execution_id        UUID NOT NULL,
    namespace           VARCHAR(100) NOT NULL,
    event_type          VARCHAR(50) NOT NULL,           -- EXECUTION_STARTED, STEP_STARTED, STEP_COMPLETED, STEP_FAILED, TASK_CREATED, SIGNAL_RECEIVED, COMPENSATION_STARTED, etc.
    step_name           VARCHAR(200),
    payload             JSONB NOT NULL,
    metadata            JSONB DEFAULT '{}',             -- Correlation IDs, causation IDs
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_event_execution ON execution_events (execution_id, id);
CREATE INDEX idx_event_namespace_type ON execution_events (namespace, event_type, created_at);
```

#### `outbox` (Transactional outbox for reliable event publishing)
```sql
CREATE TABLE outbox (
    id                  BIGSERIAL PRIMARY KEY,
    aggregate_type      VARCHAR(100) NOT NULL,          -- EXECUTION, TASK, etc.
    aggregate_id        UUID NOT NULL,
    event_type          VARCHAR(100) NOT NULL,
    payload             JSONB NOT NULL,
    headers             JSONB DEFAULT '{}',             -- Kafka headers, correlation ID
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    published_at        TIMESTAMPTZ,
    attempts            INT DEFAULT 0
);

CREATE INDEX idx_outbox_unpublished ON outbox (created_at) WHERE published_at IS NULL;
```

### Indexing Strategy
| Query Pattern | Index |
|---------------|-------|
| List executions by namespace + status + time | `(namespace, status, created_at DESC)` |
| Get execution by idempotency key | `(namespace, idempotency_key)` partial |
| Find stuck executions (no heartbeat) | `(last_heartbeat)` WHERE `status='RUNNING'` |
| Steps of an execution in order | `(execution_id, sequence_num)` |
| Running/pending steps for scheduling | `(execution_id, status)` WHERE `status IN ('RUNNING','PENDING')` |
| Human tasks by assignee + due date | `(namespace, assignee, status, due_at)` |
| Event replay for execution | `(execution_id, id)` |
| Outbox publishing | `(created_at)` WHERE `published_at IS NULL` |

### Partitioning / Sharding
| Table | Strategy | Rationale |
|-------|----------|-----------|
| `executions` | **Range by `created_at` (monthly)** | Time-series access pattern; drop old partitions for retention |
| `step_executions` | **Hash by `execution_id` (64 partitions)** | Keeps all steps of one execution co-located; uniform distribution |
| `execution_events` | **Range by `created_at` (monthly)** | Append-only log; time-based retention |
| `human_tasks` | **Range by `created_at` (monthly)** | Time-based queries, SLA monitoring |

### Data Lifecycle
| Data | Hot Retention | Warm Retention | Cold/Archive | Deletion |
|------|---------------|----------------|--------------|----------|
| Execution state (current) | 30 days | 1 year | 5 years (S3) | After 5 years (GDPR) |
| Step history | 7 days | 1 year | 5 years (S3/ClickHouse) | After 5 years |
| Event log | 3 days | 90 days | 7 years (S3/Kafka tiered) | After 7 years (audit) |
| Human tasks | 30 days | 1 year | 3 years | After 3 years |
| Workflow definitions | Forever | — | — | Soft delete (deprecate) |
| Large payloads (S3) | — | 90 days | 5 years | After 5 years |

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph Client["Clients"]
        SDK[SDK / API Client]
        UI[Admin UI / Human Task UI]
        Webhook[External Webhooks]
    end

    subgraph Edge["Edge Layer"]
        LB[Load Balancer]
        APIGW[API Gateway\nAuth, Rate Limit, Routing]
    end

    subgraph Core["Workflow Engine Core"]
        API[API Service\nStateless\nHorizontal Scale]
        SCHED[Scheduler Service\nCron, Delayed Steps, SLA]
        ORCH[Orchestrator\nState Machine Executor]
        TASK[Human Task Service]
    end

    subgraph Workers["Worker Pool (Customer-Managed)"]
        W1[Activity Worker 1]
        W2[Activity Worker N]
        SUB[Sub-Workflow Worker]
    end

    subgraph Data["Data Layer"]
        PG[(PostgreSQL\nPrimary + Replicas)]
        REDIS[(Redis\nCache, Locks, Pub/Sub)]
        KAFKA[(Kafka / Event Log\nOutbox, CDC, Replay)]
        S3[(S3 / Object Storage\nLarge Payloads)]
        CLICK[(ClickHouse / Analytics\nRead Models, Dashboards)]
    end

    subgraph Observability["Observability"]
        METRICS[Metrics\nPrometheus/Grafana]
        LOGS[Structured Logs\nELK/Loki]
        TRACES[Distributed Traces\nJaeger/Zipkin/X-Ray]
        ALERTS[Alerting\nPagerDuty/OpsGenie]
    end

    SDK --> LB
    UI --> LB
    Webhook --> LB
    LB --> APIGW
    APIGW --> API
    APIGW --> SCHED
    APIGW --> TASK

    API --> PG
    API --> REDIS
    API --> KAFKA
    API --> S3

    SCHED --> PG
    SCHED --> REDIS
    SCHED --> KAFKA

    ORCH --> PG
    ORCH --> REDIS
    ORCH --> KAFKA
    ORCH --> W1
    ORCH --> W2
    ORCH --> SUB

    TASK --> PG
    TASK --> REDIS
    TASK --> KAFKA

    W1 --> ORCH
    W2 --> ORCH
    SUB --> ORCH

    ORCH --> KAFKA
    API --> KAFKA
    SCHED --> KAFKA
    TASK --> KAFKA

    KAFKA --> CLICK
    PG --> CLICK

    API --> METRICS
    ORCH --> METRICS
    SCHED --> METRICS
    TASK --> METRICS

    API --> LOGS
    ORCH --> LOGS
    SCHED --> LOGS
    TASK --> LOGS

    API --> TRACES
    ORCH --> TRACES
    SCHED --> TRACES

    METRICS --> ALERTS
    LOGS --> ALERTS
```

### AWS-Specific Architecture Diagram

```mermaid
graph TB
    subgraph Client["Clients"]
        SDK[SDK / API Client]
        UI[Admin UI / Human Task UI]
        Webhook[External Webhooks\nStripe, GitHub, etc.]
    end

    subgraph Edge["Edge Layer (AWS)"]
        Route53[Route 53\nDNS, Health Checks]
        CloudFront[CloudFront CDN\nStatic Assets, API Caching]
        WAF[WAF\nRate Limiting, IP Reputation]
        ALB[Application Load Balancer\nL7 Routing, TLS Termination]
        APIGW[AWS API Gateway\nREST/HTTP/WebSocket\nAuth: Cognito/Lambda Authorizer\nThrottling, Quotas]
    end

    subgraph Core["Workflow Engine Core (ECS Fargate / EKS)"]
        API[API Service\nECS Service / K8s Deployment\nStateless, Horizontal Scale]
        SCHED[Scheduler Service\nEventBridge Scheduler + Lambda\nor ECS Cron]
        ORCH[Orchestrator\nState Machine Executor\nECS Service / K8s Deployment]
        TASK[Human Task Service\nECS Service / K8s Deployment]
    end

    subgraph Workers["Worker Pool (Customer VPC)"]
        W1[Activity Workers\nECS Fargate / EC2 ASG / Lambda\nPoll from SQS]
        W2[Activity Workers\n...]
        SUB[Sub-Workflow Workers]
    end

    subgraph Data["Data Layer (AWS Managed)"]
        RDS[(RDS PostgreSQL\nMulti-AZ, Read Replicas\npg_partman for partitioning)]
        ElastiCache[(ElastiCache Redis\nCluster Mode, Multi-AZ\nCache, Locks, Pub/Sub)]
        MSK[(MSK / Kafka\nEvent Log, Outbox, CDC\nTiered Storage to S3)]
        S3[(S3\nLarge Payloads, Archives\nIntelligent Tiering, Glacier)]
        DynamoDB[(DynamoDB\nExecution Index, Idempotency Keys\nSingle-digit ms latency)]
        OpenSearch[(OpenSearch\nFull-text Search, Log Analytics)]
        Athena[(Athena / Redshift\nAnalytics, Dashboards\nParquet on S3)]
    end

    subgraph Messaging["Async Messaging (AWS)"]
        SQS[SQS\nWorker Task Queues\nFIFO for ordering, DLQ]
        SNS[SNS\nFan-out Notifications\nHuman Task Alerts]
        EventBridge[EventBridge\nEvent Bus, Rules, Scheduler\nWorkflow Signals, Webhooks]
        StepFn[Step Functions\nOptional: Native Orchestration\nfor Simple Workflows]
    end

    subgraph Observability["Observability (AWS)"]
        CW[CloudWatch\nMetrics, Logs, Alarms]
        XRay[X-Ray\nDistributed Tracing]
        EVD[EventBridge\nAudit Events]
        SNSAlert[SNS\nAlert Notifications]
    end

    subgraph Security["Security & Auth"]
        Cognito[Cognito / OIDC\nUser Pools, Identity Pools]
        IAM[IAM Roles\nService Permissions]
        Secrets[Secrets Manager\nDB Credentials, API Keys]
        KMS[KMS\nEncryption Keys]
    end

    %% Connections
    SDK --> Route53
    UI --> Route53
    Webhook --> Route53
    Route53 --> CloudFront
    CloudFront --> WAF
    WAF --> ALB
    ALB --> APIGW

    APIGW --> API
    APIGW --> SCHED
    APIGW --> TASK

    API --> RDS
    API --> ElastiCache
    API --> MSK
    API --> S3
    API --> DynamoDB
    API --> EventBridge

    SCHED --> EventBridge
    SCHED --> RDS
    SCHED --> ElastiCache

    ORCH --> RDS
    ORCH --> ElastiCache
    ORCH --> MSK
    ORCH --> SQS
    ORCH --> EventBridge

    TASK --> RDS
    TASK --> ElastiCache
    TASK --> SNS
    TASK --> EventBridge

    W1 --> SQS
    W2 --> SQS
    SUB --> SQS

    SQS --> ORCH
    EventBridge --> ORCH
    EventBridge --> API
    SNS --> TASK

    MSK --> Athena
    RDS --> Athena

    API --> CW
    ORCH --> CW
    SCHED --> CW
    TASK --> CW

    API --> XRay
    ORCH --> XRay
    SCHED --> XRay

    CW --> SNSAlert
    XRay --> SNSAlert

    APIGW --> Cognito
    API --> IAM
    ORCH --> IAM
    RDS --> Secrets
    MSK --> Secrets
    S3 --> KMS
```

### Component Responsibilities

| Component | Responsibility | Scaling |
|-----------|----------------|---------|
| **API Service** | REST/gRPC endpoints: workflow CRUD, execution start/query, signals, admin | Stateless, horizontal (CPU-bound), target 10K RPS/pod |
| **Orchestrator** | Core state machine: loads execution, evaluates transitions, persists state, dispatches steps | Stateless workers, horizontal (I/O-bound), partition by `execution_id` |
| **Scheduler Service** | Time-based triggers: delayed steps, workflow timeouts, human task SLA/escalation, cron workflows | Leader-elected singleton per namespace (Redis/etcd lease); EventBridge for cloud |
| **Human Task Service** | Task lifecycle: creation, assignment, completion, expiration, escalation, notifications | Stateless, horizontal |
| **Activity Workers** | Customer code: execute activity steps, report completion/failure, heartbeats | Customer-managed; poll from SQS; auto-scale on queue depth |
| **API Gateway** | Auth (JWT/Cognito), rate limiting, request validation, routing, TLS | Managed (AWS API Gateway / ALB) |
| **PostgreSQL (RDS)** | Source of truth: definitions, executions, steps, tasks, outbox | Vertical (primary) + read replicas; partitioning for scale |
| **Redis (ElastiCache)** | Caching (execution state), distributed locks, pub/sub for real-time updates, leader election | Cluster mode, multi-AZ |
| **Kafka (MSK)** | Event log, outbox relay, CDC, replay, audit, inter-service async | Partitioned by `execution_id`; tiered storage to S3 |
| **S3** | Large payload storage (>256 KB), cold archive, backup | Intelligent Tiering → Glacier |
| **DynamoDB** | Idempotency keys, execution index for fast lookup, TTL for auto-expiry | On-demand, global tables for DR |
| **ClickHouse/Athena** | Read models: execution listings, dashboards, analytics, search | Columnar, partitioned by time |

### Communication Patterns

| Interaction | Pattern | Protocol | Guarantees |
|-------------|---------|----------|------------|
| Client → API | Sync Request/Response | HTTPS (REST/gRPC) | At-least-once (idempotency keys) |
| Orchestrator → Activity Worker | Async Command/Reply | SQS (poll) + HTTP callback | At-least-once (idempotent activities) |
| Orchestrator → Sub-workflow | Async Parent/Child | Internal API + EventBridge | Exactly-once (transactional outbox) |
| Scheduler → Orchestrator | Async Trigger | EventBridge / Redis PubSub | At-least-once (deduplication) |
| Human Task → Orchestrator | Async Callback | HTTP Webhook + SQS | At-least-once (idempotency key) |
| Engine → Kafka | Async Event Publish | Transactional Outbox | Exactly-once (per partition) |
| Kafka → Read Models | Async Projection | Kafka Consumers | At-least-once (idempotent upsert) |

### Request / Data Flow: Workflow Execution

```mermaid
sequenceDiagram
    participant Client
    participant APIGW as API Gateway
    participant API as API Service
    participant PG as PostgreSQL
    participant Kafka as Kafka/Outbox
    participant ORCH as Orchestrator
    participant SQS as SQS Queue
    participant Worker as Activity Worker
    participant Redis as Redis Cache

    Client->>APIGW: POST /executions (idempotency key)
    APIGW->>API: Forward request
    API->>PG: BEGIN TX
    API->>PG: INSERT execution (status=RUNNING)
    API->>PG: INSERT outbox event (EXECUTION_STARTED)
    API->>PG: COMMIT
    API-->>Client: 202 Accepted {executionId}

    Kafka->>ORCH: Consume EXECUTION_STARTED
    ORCH->>PG: SELECT execution, workflow DSL
    ORCH->>PG: SELECT current step (entry point)
    ORCH->>PG: UPDATE step_execution status=RUNNING
    ORCH->>PG: INSERT outbox (STEP_STARTED)
    ORCH->>PG: COMMIT
    ORCH->>SQS: Send ActivityTask (step input, executionId, stepName)
    ORCH->>Redis: Cache execution state (TTL 5m)

    Worker->>SQS: Poll ActivityTask
    Worker->>Worker: Execute business logic
    Worker->>ORCH: POST /callback/step-complete {executionId, stepName, output}
    ORCH->>PG: BEGIN TX
    ORCH->>PG: UPDATE step_execution status=COMPLETED, output=...
    ORCH->>PG: Determine next step(s) from DSL
    ORCH->>PG: INSERT next step_execution(s) status=PENDING/RUNNING
    ORCH->>PG: INSERT outbox (STEP_COMPLETED, NEXT_STEP_SCHEDULED)
    ORCH->>PG: COMMIT
    ORCH->>SQS: Send next ActivityTask(s)
    ORCH->>Redis: Invalidate/update cache

    Note over ORCH,Worker: On failure: retry per policy, then compensation
```

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Activity Step Execution

```mermaid
flowchart TD
    A[Orchestrator picks up\nEXECUTION_STARTED] --> B{Load execution\n& workflow DSL}
    B --> C[Determine next\nrunnable step(s)]
    C --> D[Persist step\nstatus=RUNNING]
    D --> E[Publish to SQS\nActivityTask]
    E --> F[Worker polls\nSQS]
    F --> G[Worker executes\nactivity code]
    G --> H{Success?}
    H -->|Yes| I[Worker calls\nStepComplete API]
    H -->|No| J[Worker calls\nStepFailed API]
    I --> K[Orchestrator:\nMark COMPLETED]
    J --> L[Orchestrator:\nCheck retry policy]
    L --> M{Retryable &\nattempts < max?}
    M -->|Yes| N[Schedule retry\nwith backoff]
    M -->|No| O[Trigger\nCompensation]
    K --> P[Determine next\nsteps from DSL]
    P --> Q[Persist next\nsteps RUNNING]
    Q --> R[Publish to SQS]
    R --> S[Update Redis\ncache]
    N --> E
    O --> T[Execute\ncompensation steps]
    T --> U[Mark execution\nCOMPENSATED/FAILED]
```

**Key Details:**
1. **Optimistic Locking**: Each state transition uses `UPDATE ... WHERE status = 'EXPECTED' AND version = X` — prevents lost updates under concurrency
2. **Idempotent Completion**: Worker includes `attempt` number; orchestrator ignores stale completions
3. **Heartbeats**: Long-running activities (> 30s) send heartbeats; orchestrator updates `last_heartbeat` — enables stuck detection
4. **Large Outputs**: > 256 KB → upload to S3, store URI in DB

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent step completions** (parallel branches) | Each step completion is independent; orchestrator uses DB transaction to merge results and advance |
| **Concurrent signals to same execution** | Signal processing serialized per execution via Redis lock (`lock:exec:{id}`) or DB row lock (`SELECT ... FOR UPDATE`) |
| **Duplicate workflow start** (idempotency) | `INSERT ... ON CONFLICT (namespace, idempotency_key) DO NOTHING` — returns existing execution |
| **Worker rebalance** (scale up/down) | SQS visibility timeout + heartbeat; orphaned tasks re-queued after timeout |
| **Orchestrator leader election** (scheduler) | Redis/etcd lease; only leader enqueues time-based triggers |

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **Workflow start** | **Strong** (linearizable) | Idempotency key check + execution creation in single TX |
| **Step transition** | **Strong** | DB transaction: update step, create next steps, write outbox |
| **Execution state read (API)** | **Strong** (primary) / **Eventual** (replica/cache) | Primary for mutations; cache/replica for listings (staleness < 1s) |
| **Human task completion** | **Strong** | Task update + execution advance in single TX |
| **Event log (Kafka)** | **Eventual** (append acknowledged) | Outbox ensures no loss; consumers may lag |
| **Read models (ClickHouse)** | **Eventual** (< 5s) | Async projection from Kafka |

### Caching Strategy

| Cache | Key | TTL | Invalidation | Use Case |
|-------|-----|-----|--------------|----------|
| **Execution State** | `exec:{namespace}:{executionId}` | 5 min | On state change (pub/sub) | Polling UI, fast reads |
| **Workflow DSL** | `wf:dsl:{versionId}` | 1 hour | On version deprecation | Orchestrator hot path |
| **Step Definitions** | `wf:step:{versionId}:{stepName}` | 1 hour | On version deprecation | Orchestrator hot path |
| **Idempotency Keys** | `idem:{namespace}:{key}` | 24 hr | Auto-expiry (TTL) | Fast duplicate detection |
| **Human Task Assignments** | `task:assignee:{userId}` | 1 min | On assignment change | Task list UI |

**Cache Stampede Protection**: Jittered TTL (±10%), probabilistic early refresh, `GETSET` pattern for recomputation.

### Asynchronous Processing

| Queue | Purpose | Ordering | Retry/DLQ |
|-------|---------|----------|-----------|
| **Activity Tasks (SQS)** | Dispatch activity steps to workers | FIFO per `execution_id` (message group) | 3 retries → DLQ (manual replay) |
| **Scheduler Triggers (EventBridge)** | Delayed steps, timeouts, SLA | Per execution (partition key) | Retry with backoff → DLQ |
| **Human Task Notifications (SNS)** | Email, Slack, push for task assignment | Fan-out (no ordering) | Best effort |
| **Outbox Relay (Kafka)** | Publish DB changes to event log | Per `execution_id` partition | Exactly-once (transactional) |
| **CDC / Read Model (Kafka)** | Project to ClickHouse, OpenSearch | Per `execution_id` | Idempotent upsert |

**Dead Letter Handling**: DLQ messages include failure reason, attempt count, original timestamp. Admin UI allows replay with modified input or skip.

### Failure Scenarios & Recovery

| Failure | Detection | Recovery |
|---------|-----------|----------|
| **Orchestrator crashes mid-transition** | Incomplete TX (DB rollback) | On restart: replay from Kafka outbox; idempotent steps re-executed |
| **Worker crashes during activity** | No heartbeat > `heartbeatTimeout` | Orchestrator marks attempt FAILED; schedules retry or compensation |
| **Worker completes but callback lost** | Orchestrator never receives completion | Worker retries callback (idempotent); orchestrator deduplicates by `attempt` |
| **SQS message lost** | Not possible (SQS durability) | N/A |
| **Kafka broker down** | Producer acks=all; ISR shrinks | MSK multi-AZ; producer buffers; outbox retains until published |
| **PostgreSQL primary failover** | RDS Multi-AZ failover (~60s) | Connections retry; in-flight TX rolled back; orchestrator replays from Kafka |
| **Human task assignee unavailable** | SLA `due_at` passed | Escalation policy: reassign, notify manager, auto-approve/reject |
| **Network partition (orchestrator ↔ DB)** | DB connection errors | Orchestrator pauses scheduling; heartbeats stop; scheduler detects stuck executions |

### Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **PostgreSQL write throughput** (step transitions) | High CPU, lock contention on `executions`/`step_executions` | Partition `step_executions` by `execution_id`; batch transitions; async outbox |
| **Orchestrator CPU** (DSL evaluation, next-step computation) | High latency p99 > 100ms | Cache compiled DSL; pre-compute step graph; horizontal scale |
| **SQS polling latency** | Worker idle time, step start delay | Long polling (20s); prefetch; dedicated queues per priority |
| **Redis cache misses** | Cold starts, cache invalidation storms | Warm cache on deployment; probabilistic early refresh |
| **Kafka consumer lag** | Read model staleness > 30s | Increase consumer parallelism; partition by `execution_id` |
| **Human task SLA checks** | Millions of tasks, scanning `due_at` index | Partition `human_tasks` by time; EventBridge scheduler for per-task timers |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Component | Scaling Strategy |
|-----------|------------------|
| **API Service** | Stateless; HPA on CPU/RPS; target 10K RPS/pod |
| **Orchestrator** | Partition by `execution_id` hash; each pod owns subset; consistent hashing for assignment |
| **Scheduler** | Leader election (Redis lease); single active per namespace; standby takes over in < 5s |
| **Human Task Service** | Stateless; HPA on queue depth (task assignments) |
| **Activity Workers** | Customer-managed; SQS queue depth → ASG scale-out; FIFO queues per execution for ordering |
| **PostgreSQL** | Read replicas for queries; vertical scale primary; partitioning for write scale; Citus for sharding (future) |
| **Redis** | Cluster mode (hash slots); read replicas; multi-AZ |
| **Kafka/MSK** | Add partitions (pre-split); tiered storage; consumer group scaling |

### Load Balancing
- **API Gateway / ALB**: Round-robin + least outstanding requests
- **Orchestrator → Workers**: SQS distributes by message group (`execution_id`) — ensures ordering per execution
- **Scheduler**: Single leader per namespace; no load balancing needed

### Fault Tolerance

| Layer | Mechanism |
|-------|-----------|
| **API** | Multi-AZ deployment; health checks; graceful degradation (read-only mode if DB slow) |
| **Orchestrator** | Stateless; any pod can process any execution (with partitioning); replay from Kafka on restart |
| **Database** | RDS Multi-AZ (sync replica); automated failover; read replicas for query distribution |
| **Cache** | ElastiCache Multi-AZ; cluster mode; automatic failover |
| **Messaging** | SQS (multi-AZ durable); MSK (multi-AZ, ISR); EventBridge (managed, multi-AZ) |
| **Workers** | Customer VPC; ASG across AZs; SQS visibility timeout handles worker loss |

### Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **RPO (Recovery Point Objective)** | **0** (no data loss) | Synchronous replication (RDS Multi-AZ); Kafka acks=all; outbox in same TX |
| **RTO (Recovery Time Objective)** | **< 5 min** (single AZ) / **< 30 min** (region) | Multi-AZ active-active for stateless; RDS failover ~60s; DNS failover (Route 53) |
| **Backup** | Daily snapshots (RDS), continuous (Kafka tiered), point-in-time recovery | Automated; tested quarterly |
| **Cross-Region DR** | Pilot light (warm standby) | Replicate definitions, configs; RDS cross-region replica; Kafka MirrorMaker |

### Performance Optimization

| Area | Technique |
|------|-----------|
| **Step transition latency** | Single DB transaction; async outbox; compiled DSL cache; connection pooling (PgBouncer) |
| **Execution listing** | Materialized view in ClickHouse; partitioned by time; pre-aggregated counts |
| **Human task queries** | Redis cache for assignee lists; Elasticsearch for full-text search |
| **Large payloads** | S3 presigned URLs; streaming upload/download; reference in DB |
| **Cold start** | Pre-warm orchestrator pods; keep DSL in Redis; provisioned concurrency (Lambda) |

---

## 9. Security & Data Protection

### Authentication
- **API Clients**: JWT (RS256) issued by OIDC provider (Cognito, Auth0, Keycloak) or mTLS for service-to-service
- **Workers**: Short-lived tokens (STS AssumeRole) or mTLS; rotate every 15 min
- **Human Task UI**: Session cookies + CSRF; OIDC login

### Authorization (RBAC + ABAC)

| Resource | Permissions | Model |
|----------|-------------|-------|
| **Namespace** | `admin`, `workflow.author`, `workflow.executor`, `workflow.operator`, `task.assignee` | RBAC |
| **Execution** | Owner (creator), tags (`team:payments`), namespace roles | ABAC (tags + roles) |
| **Human Task** | Assignee, group, role | ABAC |
| **Workflow Definition** | Author, admin | RBAC |

**Policy Engine**: OPA (Open Policy Agent) for fine-grained decisions; cached decisions in Redis.

### Data Encryption

| State | Encryption |
|-------|------------|
| **In Transit** | TLS 1.3 everywhere (ALB, API Gateway, RDS, ElastiCache, MSK, inter-service) |
| **At Rest (RDS)** | AWS KMS managed keys (AES-256); envelope encryption |
| **At Rest (S3)** | SSE-KMS (bucket keys) |
| **At Rest (Kafka)** | MSK encryption at rest (KMS) |
| **In Memory** | Application-level field encryption for PII (see below) |

### PII / Sensitive Data Handling
- **Classification**: Workflow input/output may contain PII (customer data, payment info)
- **Minimization**: Encourage references (IDs) over full objects in workflow state
- **Field-Level Encryption**: Sensitive fields (SSN, card numbers) encrypted with per-tenant DEK (envelope encryption with KMS)
- **Masking**: API responses mask sensitive fields unless `?include_sensitive=true` + permission
- **Retention**: Configurable per namespace; auto-purge after expiry (GDPR Art. 17)
- **Access Logging**: All reads/writes to sensitive fields audited (CloudTrail + custom)

### Abuse Prevention

| Threat | Mitigation |
|--------|------------|
| **API Rate Limiting** | Token bucket per client (API Gateway + Redis); burst 100, sustained 10 RPS |
| **Workflow Spam** | Quotas per namespace: max concurrent executions, max starts/minute |
| **Large Payload DoS** | Max payload size 10 MB (configurable); > 256 KB → S3 presigned URL |
| **Worker Exhaustion** | Per-namespace worker queue limits; priority queues; circuit breaker |
| **Replay Attacks** | Idempotency keys (24hr window); webhook signatures (HMAC-SHA256) |

### Audit Logging
- **All Mutations**: Execution start, step transitions, task assignments, completions, terminations, replays
- **Format**: Structured JSON to CloudWatch / Kafka; includes: `actor`, `action`, `resource`, `before`, `after`, `correlationId`, `timestamp`
- **Retention**: 7 years (compliance); immutable (S3 Object Lock)
- **Query**: OpenSearch / Athena for investigations

---

## 10. Observability & Operations

### Metrics (Prometheus / CloudWatch)

| Category | Key Metrics | Alert Threshold |
|----------|-------------|-----------------|
| **Throughput** | `workflow_starts_total`, `step_completions_total`, `step_failures_total` | — |
| **Latency** | `workflow_start_latency_seconds` (p50, p95, p99), `step_transition_latency_seconds` | p99 > 500ms |
| **Queue Depth** | `sqs_messages_visible` (per queue), `sqs_age_seconds` (oldest) | > 10K or age > 5min |
| **Concurrency** | `executions_running`, `executions_pending`, `tasks_pending` | > 80% quota |
| **Errors** | `orchestrator_errors_total` (by type), `worker_callback_failures_total` | Rate > 1% |
| **Durability** | `outbox_unpublished_age_seconds`, `kafka_consumer_lag` | > 30s |
| **Scheduler** | `scheduled_triggers_fired_total`, `sla_breaches_total` | Any breach |
| **Resources** | CPU, memory, connections (PG, Redis), disk | > 80% |

### Structured Logging
- **Format**: JSON with fields: `timestamp`, `level`, `service`, `traceId`, `spanId`, `executionId`, `stepName`, `message`, `attrs`
- **Correlation**: `traceId` propagated via HTTP headers (`traceparent` W3C) and Kafka headers
- **Sampling**: 100% for errors/warn; 10% for info/debug (tail-based for traces)

### Distributed Tracing (X-Ray / Jaeger)

| Span | Attributes |
|------|------------|
| `workflow.start` | `workflow.name`, `workflow.version`, `execution.id`, `namespace` |
| `step.execute` | `step.name`, `step.type`, `attempt`, `worker.id`, `duration.ms` |
| `step.complete` | `step.name`, `status`, `output.size` |
| `compensation.execute` | `step.name`, `compensation.step`, `reason` |
| `human.task.complete` | `task.id`, `action`, `assignee` |
| `scheduler.trigger` | `trigger.type` (timeout, SLA, cron), `execution.id` |

**Trace Context Propagation**: W3C `traceparent` header on all HTTP; Kafka headers for async.

### Alerting (Critical Alerts)

| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `WorkflowStartLatencyHigh` | p99 > 500ms for 5m | P1 | Check orchestrator CPU, DB connections, Kafka lag |
| `StepTransitionLatencyHigh` | p99 > 200ms for 5m | P1 | Check DB write latency, lock contention |
| `SQSQueueBacklog` | Visible messages > 10K or oldest > 5min | P1 | Scale workers; check DLQ; pause low-priority |
| `SchedulerStuck` | No triggers fired in 10min | P1 | Check leader election; restart scheduler |
| `SLA Breach` | Any human task past `due_at` | P2 | Auto-escalation; notify on-call |
| `OutboxLag` | Unpublished events > 30s old | P2 | Check Kafka connectivity; relay health |
| `ExecutionStuck` | Running executions > 1hr no heartbeat | P2 | Orchestrator recovery job; manual intervention |

### Operational Recovery Procedures

| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **Orchestrator pod OOM** | Logs show OOM; metrics show memory spike | Restart pod; check for DSL memory leak; increase limits |
| **PostgreSQL primary failover** | RDS event; connections spike errors | App retries (exponential backoff); verify failover < 60s |
| **Kafka consumer lag growing** | `kafka_consumer_lag` metric; ClickHouse stale | Add consumer partitions; check for poison pill; restart consumers |
| **Stuck executions (no heartbeat)** | `execution_stuck` alert; `last_heartbeat` old | Run recovery job: re-evaluate next steps; if worker dead, re-queue |
| **Human task SLA storm** | Many tasks breached simultaneously | Check assignee availability; bulk reassign; adjust SLA config |
| **Idempotency key collision** | Duplicate execution started | Return existing execution; log warning; investigate client |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale | Alternatives Considered |
|----------|--------|-----------|-------------------------|
| **State Machine vs DAG Execution** | **State Machine (Orchestrator)** | Explicit state transitions, easier debugging, natural fit for retries/compensation, human-in-the-loop | Pure DAG (Airflow-style): harder to model dynamic decisions, compensation, human tasks |
| **Orchestration vs Choreography** | **Orchestration Primary** | Centralized visibility, deterministic replay, easier debugging, explicit failure handling | Choreography: looser coupling but implicit flow, hard to debug, eventual consistency by default |
| **Compensation Model** | **Saga with Explicit Compensation Steps** | Each step declares its compensation; orchestrator executes in reverse order on failure | 2PC: not viable across services; Choreography compensation: implicit, hard to order |
| **Idempotency** | **Client-provided Keys + Server Deduplication** | Works for all operations (start, signal, task complete); no server-side coordination | Server-generated IDs: requires round-trip; natural idempotency (GET): not for mutations |
| **Human-in-the-Loop** | **Async Tasks with SLA + Escalation** | Decouples engine from human latency; supports any notification channel | Synchronous wait: blocks orchestrator, no SLA, poor UX |
| **Versioning** | **Immutable Versions + Running Executions Complete on Their Version** | Zero-downtime deployments; no migration complexity; audit trail | Mutable versions: breaking changes risk in-flight executions; migration scripts complex |
| **Event Log** | **Transactional Outbox → Kafka** | Exactly-once semantics; no dual-write problem; replay for read models | Direct Kafka write: risk of loss on crash; CDC (Debezium): operational complexity |
| **Large Payloads** | **S3 Reference (> 256 KB)** | Keeps DB lean; cost-effective; separate lifecycle | Store in DB: bloats tables, slows backups, hits row size limits |
| **Read Models** | **Async Projection (Kafka → ClickHouse/OpenSearch)** | Decouples write path; supports multiple query patterns; scalable | Synchronous materialized views: adds write latency; single store: query limitations |
| **Scheduler** | **EventBridge (Cloud) / Redis Lease + Cron (Self-hosted)** | Managed, scalable, per-execution timers | Quartz in-app: single point of failure; external cron: no visibility |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Temporal.io / Cadence** | Excellent but opinionated; requires Go/Java; we need multi-language SDKs and custom DSL |
| **AWS Step Functions** | Vendor lock-in; limited custom DSL; cost at scale ($0.025/state transition); no self-hosted |
| **Camunda / Zeebe** | BPMN-focused; heavy; Java-centric; not cloud-native first |
| **Airflow** | Batch-oriented; no human tasks; no compensation; not for low-latency orchestration |
| **Custom DB-only (no Kafka)** | Loses replay, audit, CDC; read models become complex triggers |
| **Pure Choreography** | Debugging nightmare; no central visibility; compensation ordering undefined |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Single-region primary** | Region outage = downtime (RTO ~30 min for DR failover) | Pilot light DR; async replication; future: multi-region active-active |
| **PostgreSQL write throughput** | ~50K step transitions/sec per primary | Partitioning; batch transitions; Citus sharding (future) |
| **Orchestrator latency at scale** | p99 increases with concurrent executions | Partition orchestrator by execution_id; cache DSL; pre-compile |
| **Human task SLA precision** | EventBridge scheduler ~1 min granularity | Acceptable for business SLAs (hours/days); not for sub-minute |
| **Large workflow definitions** | DSL > 1 MB slows load | Encourage modular sub-workflows; lazy-load step definitions |
| **No visual designer** | Authoring requires code/JSON | Future: web-based DSL editor with validation |

### Future Improvements

| Improvement | Description | Effort |
|-------------|-------------|--------|
| **Multi-region Active-Active** | Global namespace; conflict-free replicated data types (CRDTs) for state | High |
| **Visual Workflow Designer** | Drag-and-drop DSL editor with live validation, simulation | Medium |
| **ML-based Retry/Timeout Prediction** | Learn optimal retry policies from historical data | Medium |
| **Workflow Templates/Marketplace** | Reusable patterns (order processing, onboarding) with parameters | Low |
| **Cross-namespace Workflow Calls** | Secure invocation across tenant boundaries | Medium |
| **WebAssembly Activity Workers** | Sandbox untrusted code; polyglot without containers | High |
| **Cost Attribution** | Per-workflow, per-tenant compute/storage costs | Low |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Orchestrator-based State Machine** — Centralized coordinator owns workflow state; enables deterministic replay, explicit compensation, human-in-the-loop, and debugging. Choreography rejected for complex flows.
2. **Transactional Outbox + Kafka** — Guarantees exactly-once event publishing without dual-write; powers audit log, read models, CDC, and replay.
3. **Immutable Versioning** — Running executions never migrate; new versions only for new starts. Zero-downtime deployments, full audit trail.
4. **Saga with Explicit Compensation** — Each step declares its undo action; orchestrator executes in reverse on failure. Handles distributed transactions without 2PC.
5. **Tiered Storage (PostgreSQL + Redis + Kafka + S3 + ClickHouse)** — Each store for its strength: ACID state, low-latency cache, durable log, large blobs, analytical queries.

### Biggest Technical Challenges
1. **Exactly-once Step Execution** — Solved by: idempotency keys (client), attempt numbers (server), optimistic locking (DB), transactional outbox (events).
2. **Human Task Latency Decoupling** — Async task model with SLA/escalation; engine never blocks waiting for humans.
3. **Scalable Scheduling** — Per-execution timers (timeouts, SLA) at millions of concurrent workflows; solved by EventBridge (cloud) or partitioned scheduler with leader election (self-hosted).
4. **Replay & Debugging** — Full event log in Kafka + PostgreSQL history; time-travel queries; step-level replay without re-running side effects (compensation-aware).
5. **Multi-tenancy at Scale** — Namespace isolation via row-level security, quotas, partitioned data, per-tenant encryption keys.

### Key Trade-offs

| Sacrificed | Gained |
|------------|--------|
| **Choreography simplicity** | Centralized visibility, deterministic replay, explicit failure handling |
| **Strong consistency for read models** | Write-path latency < 50ms; read models eventually consistent (< 5s) |
| **Single-region primary** | Simpler operations, lower cost; DR via pilot light (RTO 30 min) |
| **No visual designer (v1)** | Faster core engine delivery; DSL is code (versionable, testable, reviewable) |
| **Synchronous step dispatch (SQS)** | Ordering guarantees per execution; at-least-once with idempotency |

### Potential Follow-up Questions
1. **How would you implement "wait for external event" (e.g., payment webhook) without polling?**
   - Signal API + EventBridge rule → orchestrator wakes up execution; idempotent signal processing.
2. **How do you handle a compensation step that itself fails?**
   - Retry compensation with backoff; alert on repeated failure; manual intervention queue; compensation status tracked separately.
3. **How would you support dynamic workflows (construct DAG at runtime)?**
   - DSL allows `dynamicSteps` expression; orchestrator evaluates at runtime; versioning still applies to template.
4. **How do you migrate a long-running execution to a new workflow version?**
   - Not supported by default (immutable versions). Advanced: `migrate` API that creates new execution with new version, copies state, compensates old — opt-in, complex.
5. **How do you prevent "thundering herd" when thousands of workflows wake at same time (e.g., daily batch)?**
   - Jittered delays in DSL; priority queues; scheduler spreads triggers; worker auto-scale on queue depth.
6. **How do you handle workflows that need to run for months (e.g., subscription lifecycle)?**
   - Same engine; long-lived executions stored efficiently; periodic snapshots; SLA timers for renewals; cold storage for history.
7. **What changes for multi-region active-active?**
   - CRDTs for execution state; conflict resolution for concurrent transitions; global namespace routing; async replication with causal consistency.
8. **How do you test workflows locally?**
   - In-memory test harness (deterministic time, fake workers); DSL schema validation; property-based testing for state machine; integration test containers.

---

*Generated following Generic_format.md template with dual diagrams (Generic + AWS), explicit rationale, capacity math, and anti-hallucination verification against source materials.*