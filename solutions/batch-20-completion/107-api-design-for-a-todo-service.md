# System Design: API Design for a Todo Service

## 1. Problem Understanding

### Problem Statement
Design a RESTful API for a Todo Service that allows users to create, read, update, and delete todo items. The service should support task management features including task categorization, due dates, priorities, recurring tasks, sharing/collaboration, and subtasks. The API must be scalable, secure, and provide low-latency responses for a global user base.

### Clarifying Questions
1. **What is the expected scale?** — Targeting 10M MAU, 1M DAU with global distribution
2. **What authentication model?** — JWT-based authentication with OAuth 2.0/OIDC support for third-party integrations
3. **Real-time requirements?** — WebSocket/SSE for live updates when todos change (shared lists, collaborative editing)
4. **Offline support?** — API must support eventual consistency with conflict resolution for offline-first clients
5. **Data retention?** — Soft delete with 30-day recovery window, GDPR-compliant hard delete
6. **Attachment support?** — Optional file attachments (images, documents) up to 10MB per task
7. **Integration needs?** — Webhooks for external systems (Zapier, IFTTT, custom integrations)
8. **Multi-tenancy?** — Single-tenant SaaS with future multi-tenant roadmap

### Scope & Assumptions
**In Scope:**
- CRUD operations for todos, lists, subtasks
- Task properties: title, description, due date, priority, labels/tags, recurrence rules
- Sharing and collaboration (read/write permissions per list)
- Search and filtering (full-text, by date, priority, label, assignee)
- Webhooks for event notifications
- API versioning and deprecation policy

**Out of Scope:**
- Native mobile app development
- AI-powered task suggestions (future enhancement)
- Calendar synchronization (CalDAV/Exchange) — webhook-based only
- Time tracking and reporting analytics
- Voice assistant integration

### Actors / User Roles
| Role | Description | Permissions |
|------|-------------|-------------|
| **Anonymous** | Unauthenticated users | Public API docs, health checks |
| **Registered User** | Authenticated account owner | Full CRUD on owned resources, create lists, share lists |
| **Collaborator** | User with shared list access | Read/Write based on granted permission (viewer/editor/admin) |
| **Service Account** | Machine-to-machine (webhooks, integrations) | Scoped API keys with granular permissions |
| **Admin** | Platform operations | User management, system metrics, abuse moderation |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Description |
|----|-------------|-------------|
| FR1 | Create Todo | Create a new todo item with title, optional description, due date, priority, labels |
| FR2 | Read Todo | Retrieve single todo, list todos with pagination, filtering, sorting |
| FR3 | Update Todo | Full (PUT) and partial (PATCH) updates including status toggle |
| FR4 | Delete Todo | Soft delete with recovery, permanent delete after retention period |
| FR5 | List Management | Create, rename, delete, archive todo lists |
| FR6 | Subtasks | Hierarchical subtasks (max 3 levels deep) with independent status |
| FR7 | Recurring Tasks | RRULE-based recurrence (daily, weekly, monthly, custom) with exception handling |
| FR8 | Sharing & Collaboration | Share lists with permissions: viewer, editor, admin; real-time presence |
| FR9 | Search & Filter | Full-text search, filter by date range, priority, labels, assignee, status |
| FR10 | Attachments | Upload/download attachments (max 10MB, types: images, PDF, docs) |
| FR11 | Webhooks | Register callbacks for events: todo.created, todo.updated, todo.deleted, list.shared |
| FR12 | Bulk Operations | Batch create/update/delete up to 100 items per request |
| FR13 | Import/Export | Export to JSON/CSV, import from popular formats (Todoist, Things, Microsoft To Do) |
| FR14 | Reminders | Configurable push/email reminders before due dates |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Availability** | Uptime SLA | 99.95% (4.38 hrs downtime/year) |
| **Latency** | p50 API latency (read) | < 50ms |
| | p99 API latency (read) | < 200ms |
| | p50 API latency (write) | < 100ms |
| | p99 API latency (write) | < 500ms |
| **Scalability** | Horizontal scaling | Stateless services, partition by user_id |
| | Peak throughput | 10,000 RPS sustained, 50,000 RPS burst |
| **Consistency** | Read-after-write | Strong consistency for own writes |
| | Cross-user | Eventual consistency (< 500ms) for shared lists |
| **Durability** | Data durability | 99.999999999% (11 9's) via multi-AZ replication |
| **Security** | Encryption in transit | TLS 1.3 minimum |
| | Encryption at rest | AES-256 for PII, attachments |
| | Auth | JWT (RS256), short-lived access tokens (15min), refresh tokens (30 days) |
| **Observability** | Tracing | 100% request sampling for errors, 10% for success |
| | Metrics | RED metrics (Rate, Errors, Duration) per endpoint |
| **Compliance** | GDPR/CCPA | Right to erasure, data portability, consent logging |

### Out of Scope
- Real-time collaborative editing (OT/CRDT) — simple last-write-wins with version vectors
- AI/ML features (smart scheduling, priority inference)
- Offline-first conflict resolution UI — API provides version vectors, client handles merge
- Calendar protocol sync (CalDAV) — webhook-based push only
- Time tracking, pomodoro, analytics dashboards

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Calculation |
|--------|-------|-------------|
| Monthly Active Users (MAU) | 10,000,000 | Target scale |
| Daily Active Users (DAU) | 1,000,000 | 10% of MAU |
| Peak Concurrent Users | 500,000 | ~50% of DAU during peak hours |
| Average Sessions/Day per User | 5 | Morning, lunch, evening, night, mobile |
| Average API Calls/Session | 20 | List, create, update, search, sync |
| **Average RPS** | **~1,150** | (1M × 5 × 20) / 86,400 |
| **Peak RPS** | **~10,000** | 8× average (morning peak) |
| **Burst RPS** | **~50,000** | 5× peak (viral events, notifications) |

### Read / Write Ratio
| Operation | Ratio | RPS (Avg) | RPS (Peak) |
|-----------|-------|-----------|------------|
| Reads (GET, LIST, SEARCH) | 80% | 920 | 8,000 |
| Writes (POST, PUT, PATCH, DELETE) | 20% | 230 | 2,000 |
| - Creates | 8% | 92 | 800 |
| - Updates | 10% | 115 | 1,000 |
| - Deletes | 2% | 23 | 200 |

### Storage Estimation
| Entity | Avg Size | Daily Creates | Daily Storage | 1-Year Storage |
|--------|----------|---------------|---------------|----------------|
| Todo Item | 500 bytes | 9.2M | 4.6 GB | 1.68 TB |
| Todo List | 300 bytes | 230K | 69 MB | 25 GB |
| Subtask | 300 bytes | 4.6M | 1.4 GB | 511 GB |
| Attachments | 2 MB (avg) | 46K | 92 GB | 33 TB |
| Search Index | 2× base | — | — | ~7 TB |
| **Total (with 3× replication)** | | | | **~120 TB** |

**Key Observations:**
- Attachment storage dominates (33 TB/year) — use S3 with lifecycle policies
- Search index requires Elasticsearch/OpenSearch cluster
- Write-heavy on recurring task expansion (generate instances on-the-fly vs pre-materialize)
- Partition by `user_id` for horizontal scaling; shared lists need cross-partition queries

### Bandwidth Estimation
| Direction | Avg | Peak |
|-----------|-----|------|
| Ingress (writes, uploads) | 92 GB/day | 800 GB/day |
| Egress (reads, downloads, webhooks) | 460 GB/day | 4 TB/day |
| **CDN offload (attachments)** | **90%** | **95%** |

---

## 4. API Design

### API Endpoints

#### Todo Lists
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/lists` | Create a new list |
| GET | `/api/v1/lists` | List all lists (with pagination) |
| GET | `/api/v1/lists/{listId}` | Get list details + metadata |
| PATCH | `/api/v1/lists/{listId}` | Update list (name, color, icon) |
| DELETE | `/api/v1/lists/{listId}` | Archive/soft-delete list |
| POST | `/api/v1/lists/{listId}/share` | Share list with user/email |
| PATCH | `/api/v1/lists/{listId}/members/{userId}` | Update member permission |
| DELETE | `/api/v1/lists/{listId}/members/{userId}` | Remove collaborator |

#### Todos
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/lists/{listId}/todos` | Create todo in list |
| GET | `/api/v1/lists/{listId}/todos` | List todos (with filters, pagination) |
| GET | `/api/v1/todos/{todoId}` | Get single todo with subtasks |
| PUT | `/api/v1/todos/{todoId}` | Full replace todo |
| PATCH | `/api/v1/todos/{todoId}` | Partial update (status, due date, etc.) |
| DELETE | `/api/v1/todos/{todoId}` | Soft delete todo |
| POST | `/api/v1/todos/{todoId}/subtasks` | Add subtask |
| PATCH | `/api/v1/todos/{todoId}/subtasks/{subtaskId}` | Update subtask |
| DELETE | `/api/v1/todos/{todoId}/subtasks/{subtaskId}` | Delete subtask |

#### Search & Bulk
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/search/todos` | Full-text search across user's todos |
| POST | `/api/v1/todos/batch` | Bulk create/update/delete (max 100) |
| POST | `/api/v1/lists/{listId}/import` | Import from JSON/CSV |
| GET | `/api/v1/lists/{listId}/export` | Export to JSON/CSV |

#### Attachments
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/todos/{todoId}/attachments` | Initiate upload (returns pre-signed URL) |
| GET | `/api/v1/todos/{todoId}/attachments/{attachmentId}` | Download attachment |
| DELETE | `/api/v1/todos/{todoId}/attachments/{attachmentId}` | Delete attachment |

#### Webhooks
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/webhooks` | Register webhook |
| GET | `/api/v1/webhooks` | List webhooks |
| DELETE | `/api/v1/webhooks/{webhookId}` | Delete webhook |
| POST | `/api/v1/webhooks/{webhookId}/test` | Send test payload |

### Request / Response Examples

#### Create Todo
```http
POST /api/v1/lists/{listId}/todos
Authorization: Bearer <access_token>
Content-Type: application/json
Idempotency-Key: <uuid>

{
  "title": "Finish system design doc",
  "description": "Complete the API design section",
  "dueDate": "2026-12-25T23:59:00Z",
  "priority": "high",
  "labels": ["work", "documentation"],
  "recurrenceRule": null,
  "assigneeId": "user_123"
}
```

**Response (201 Created):**
```json
{
  "id": "todo_abc123",
  "listId": "list_xyz789",
  "title": "Finish system design doc",
  "description": "Complete the API design section",
  "completed": false,
  "dueDate": "2026-12-25T23:59:00Z",
  "priority": "high",
  "labels": ["work", "documentation"],
  "recurrenceRule": null,
  "assigneeId": "user_123",
  "createdBy": "user_456",
  "version": 1,
  "createdAt": "2026-12-22T10:30:00Z",
  "updatedAt": "2026-12-22T10:30:00Z",
  "subtasks": [],
  "attachments": []
}
```

#### List Todos with Filters
```http
GET /api/v1/lists/{listId}/todos?status=active&priority=high&label=work&sort=dueDate&order=asc&limit=20&cursor=eyJpZCI6InRvZG9fYWJjMTIzIn0
Authorization: Bearer <access_token>
```

**Response (200 OK):**
```json
{
  "data": [
    {
      "id": "todo_abc123",
      "title": "Finish system design doc",
      "completed": false,
      "dueDate": "2026-12-25T23:59:00Z",
      "priority": "high",
      "labels": ["work", "documentation"],
      "version": 1,
      "updatedAt": "2026-12-22T10:30:00Z"
    }
  ],
  "pagination": {
    "nextCursor": "eyJpZCI6InRvZG9fZGVmNDU2In0",
    "hasMore": true,
    "totalCount": 147
  }
}
```

#### Bulk Operations
```http
POST /api/v1/todos/batch
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "operations": [
    { "action": "create", "listId": "list_xyz", "data": { "title": "Task 1" } },
    { "action": "update", "id": "todo_123", "data": { "completed": true, "version": 5 } },
    { "action": "delete", "id": "todo_456", "version": 2 }
  ]
}
```

**Response (200 OK):**
```json
{
  "results": [
    { "action": "create", "id": "todo_new1", "status": "success", "version": 1 },
    { "action": "update", "id": "todo_123", "status": "success", "version": 6 },
    { "action": "delete", "id": "todo_456", "status": "success" }
  ],
  "failed": 0
}
```

### Authentication / Authorization
- **Authentication**: JWT (RS256) issued by Auth Service (OIDC compliant)
  - Access token: 15 min expiry, `aud: todo-api`, `scope: todos:read todos:write`
  - Refresh token: 30 days, rotating, stored in httpOnly secure cookie
  - API Keys for service accounts: prefixed `tk_live_` / `tk_test_`, scoped permissions
- **Authorization**: 
  - Resource-based: User owns list → full access
  - Shared list: Permission check (viewer/editor/admin) via membership table
  - Service account: Scope-based (e.g., `webhooks:write`, `todos:read:all`)

### Pagination / Filtering
- **Cursor-based pagination** (opaque base64 cursor) for consistent ordering
- **Filter parameters**: `status` (active/completed/all), `priority` (low/medium/high/urgent), `label`, `assigneeId`, `dueBefore`, `dueAfter`, `createdAfter`
- **Sort**: `dueDate`, `createdAt`, `updatedAt`, `priority` with `order=asc|desc`
- **Default limit**: 20, **max limit**: 100

### Idempotency
- **Idempotency-Key header** (UUID v4) required for all mutating operations (POST, PUT, PATCH, DELETE)
- Server stores key + request hash + response for 24 hours
- Duplicate key with same request → returns cached response (200/201)
- Duplicate key with different request → 409 Conflict
- Bulk operations: each sub-operation has its own idempotency key in the payload

### Error Handling
| Code | Scenario | Response Body |
|------|----------|---------------|
| 400 | Validation error | `{ "error": "validation_error", "details": [{ "field": "dueDate", "message": "Invalid ISO8601 date" }] }` |
| 401 | Missing/invalid token | `{ "error": "unauthorized", "message": "Access token expired" }` |
| 403 | Insufficient permission | `{ "error": "forbidden", "message": "Editor role required" }` |
| 404 | Resource not found | `{ "error": "not_found", "message": "Todo not found" }` |
| 409 | Version conflict / idempotency | `{ "error": "conflict", "message": "Resource modified, current version: 7" }` |
| 413 | Payload too large | `{ "error": "payload_too_large", "maxSize": "10MB" }` |
| 422 | Business rule violation | `{ "error": "unprocessable", "message": "Cannot complete todo with incomplete subtasks" }` |
| 429 | Rate limited | `{ "error": "rate_limited", "retryAfter": 60, "limit": 1000, "remaining": 0 }` |
| 500 | Internal error | `{ "error": "internal_error", "requestId": "req_abc123" }` |
| 503 | Service unavailable | `{ "error": "service_unavailable", "retryAfter": 30 }` |

**Retryable errors**: 429, 500, 503 (exponential backoff with jitter)
**Non-retryable**: 400, 401, 403, 404, 409, 413, 422

---

## 5. Data Model & Database Design

### Core Entities
```mermaid
erDiagram
    USER ||--o{ TODO_LIST : owns
    USER ||--o{ LIST_MEMBERSHIP : "has membership"
    TODO_LIST ||--o{ TODO : contains
    TODO_LIST ||--o{ LIST_MEMBERSHIP : "shared with"
    TODO ||--o{ SUBTASK : "has subtasks"
    TODO ||--o{ ATTACHMENT : "has attachments"
    TODO ||--o{ TODO_LABEL : labeled
    LABEL ||--o{ TODO_LABEL : "used in"
    TODO ||--o{ RECURRENCE_EXCEPTION : "exceptions"
    WEBHOOK ||--o{ WEBHOOK_DELIVERY : "deliveries"
    USER ||--o{ WEBHOOK : registers
```

### Database Selection
| Data Type | Database | Justification |
|-----------|----------|---------------|
| **User, Lists, Todos, Subtasks, Memberships** | **PostgreSQL (Aurora)** | Strong consistency for ownership, ACID transactions for moves/copies, complex queries (JOINs for shared lists), mature tooling |
| **Full-text Search** | **OpenSearch (managed)** | Inverted index for title/description/label search, fuzzy matching, per-user index partitioning |
| **Attachments Metadata** | **PostgreSQL** | Small metadata, joins with todos |
| **Attachment Blobs** | **S3** | Cost-effective, durable, CDN integration, lifecycle policies |
| **Webhook Deliveries / Event Log** | **DynamoDB** | High write throughput, TTL for auto-expiry, partition by webhookId |
| **Real-time Presence / Cursors** | **ElastiCache (Redis)** | Sub-millisecond latency, pub/sub for live updates, sorted sets for presence |
| **Idempotency Keys** | **ElastiCache (Redis)** | TTL-based expiry (24h), atomic SETNX for deduplication |
| **Rate Limit Counters** | **ElastiCache (Redis)** | Sliding window with Lua scripts, distributed |

### Schema Design (PostgreSQL)

```sql
-- Users (managed by Auth Service, replicated here for FK)
CREATE TABLE users (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email        CITEXT UNIQUE NOT NULL,
    name         VARCHAR(255),
    avatar_url   TEXT,
    timezone     VARCHAR(50) DEFAULT 'UTC',
    locale       VARCHAR(10) DEFAULT 'en-US',
    created_at   TIMESTAMPTZ DEFAULT now(),
    updated_at   TIMESTAMPTZ DEFAULT now()
);

-- Todo Lists
CREATE TABLE todo_lists (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    owner_id        UUID NOT NULL REFERENCES users(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    color           VARCHAR(7),           -- hex color
    icon            VARCHAR(50),          -- lucide icon name
    is_archived     BOOLEAN DEFAULT false,
    sort_order      INTEGER DEFAULT 0,    -- for manual ordering
    version         BIGINT DEFAULT 1,     -- optimistic locking
    created_at      TIMESTAMPTZ DEFAULT now(),
    updated_at      TIMESTAMPTZ DEFAULT now(),
    deleted_at      TIMESTAMPTZ           -- soft delete
);

CREATE INDEX idx_todo_lists_owner ON todo_lists(owner_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_todo_lists_archived ON todo_lists(owner_id, is_archived) WHERE deleted_at IS NULL;

-- List Memberships (sharing)
CREATE TABLE list_memberships (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    list_id         UUID NOT NULL REFERENCES todo_lists(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id),
    role            VARCHAR(20) NOT NULL CHECK (role IN ('viewer', 'editor', 'admin')),
    invited_by      UUID REFERENCES users(id),
    invited_at      TIMESTAMPTZ DEFAULT now(),
    accepted_at     TIMESTAMPTZ,
    UNIQUE (list_id, user_id)
);

CREATE INDEX idx_list_memberships_user ON list_memberships(user_id) WHERE accepted_at IS NOT NULL;

-- Todos
CREATE TABLE todos (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    list_id         UUID NOT NULL REFERENCES todo_lists(id) ON DELETE CASCADE,
    parent_todo_id  UUID REFERENCES todos(id) ON DELETE CASCADE,  -- for subtasks (max 3 levels)
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    completed       BOOLEAN DEFAULT false,
    completed_at    TIMESTAMPTZ,
    due_date        TIMESTAMPTZ,
    start_date      TIMESTAMPTZ,          -- for "start on" date
    priority        VARCHAR(10) DEFAULT 'medium' CHECK (priority IN ('low', 'medium', 'high', 'urgent')),
    sort_order      BIGINT DEFAULT 0,     -- for manual ordering within list
    recurrence_rule TEXT,                 -- RFC5545 RRULE string
    recurrence_exceptions UUID[],         -- array of exception dates
    assignee_id     UUID REFERENCES users(id),
    created_by      UUID NOT NULL REFERENCES users(id),
    version         BIGINT DEFAULT 1,     -- optimistic locking
    created_at      TIMESTAMPTZ DEFAULT now(),
    updated_at      TIMESTAMPTZ DEFAULT now(),
    deleted_at      TIMESTAMPTZ
);

-- Partition by list_id for scalability (pg_partman or manual)
CREATE INDEX idx_todos_list ON todos(list_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_todos_assignee ON todos(assignee_id) WHERE deleted_at IS NULL AND completed = false;
CREATE INDEX idx_todos_due_date ON todos(due_date) WHERE deleted_at IS NULL AND completed = false AND due_date IS NOT NULL;
CREATE INDEX idx_todos_parent ON todos(parent_todo_id) WHERE deleted_at IS NULL;

-- Subtasks are just todos with parent_todo_id set (max depth enforced in application)

-- Labels (global per user for consistency)
CREATE TABLE labels (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID NOT NULL REFERENCES users(id),
    name        VARCHAR(50) NOT NULL,
    color       VARCHAR(7),
    created_at  TIMESTAMPTZ DEFAULT now(),
    UNIQUE (user_id, name)
);

-- Todo-Label many-to-many
CREATE TABLE todo_labels (
    todo_id   UUID NOT NULL REFERENCES todos(id) ON DELETE CASCADE,
    label_id  UUID NOT NULL REFERENCES labels(id) ON DELETE CASCADE,
    PRIMARY KEY (todo_id, label_id)
);

-- Attachments
CREATE TABLE attachments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    todo_id         UUID NOT NULL REFERENCES todos(id) ON DELETE CASCADE,
    filename        VARCHAR(255) NOT NULL,
    content_type    VARCHAR(100) NOT NULL,
    size_bytes      BIGINT NOT NULL,
    s3_key          VARCHAR(512) NOT NULL,        -- S3 object key
    s3_bucket       VARCHAR(255) NOT NULL,
    checksum_sha256 VARCHAR(64) NOT NULL,         -- for dedup verification
    uploaded_by     UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_attachments_todo ON attachments(todo_id);

-- Webhooks
CREATE TABLE webhooks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    url             TEXT NOT NULL,
    secret          VARCHAR(64) NOT NULL,         -- for HMAC signature
    events          TEXT[] NOT NULL,              -- ['todo.created', 'todo.updated', ...]
    is_active       BOOLEAN DEFAULT true,
    failure_count   INTEGER DEFAULT 0,
    last_triggered  TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT now(),
    updated_at      TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_webhooks_user ON webhooks(user_id) WHERE is_active = true;

-- Idempotency Keys (Redis-backed, but schema for reference)
-- key: idempotency:{key} -> { "request_hash": "...", "response": {...}, "status": 201 }
-- TTL: 24 hours
```

### Indexing Strategy
| Query Pattern | Index |
|---------------|-------|
| User's active lists | `idx_todo_lists_owner` (partial) |
| List's active todos | `idx_todos_list` (partial) |
| User's assigned open todos | `idx_todos_assignee` (partial) |
| Due soon queries (notifications) | `idx_todos_due_date` (partial) |
| Subtask lookup | `idx_todos_parent` (partial) |
| Label filtering | `todo_labels` PK + `labels` unique |

### Partitioning / Sharding
- **Primary shard key**: `user_id` (owner) for all user-owned data
- **Cross-shard queries**: Shared lists require querying by `list_id` → join `list_memberships` to get accessible lists
- **Strategy**: 
  - Logical sharding by `user_id` hash (1024 shards)
  - Physical: Aurora PostgreSQL with read replicas per region
  - Shared list access: Application-layer fan-out or materialized view in OpenSearch
- **Recurring tasks**: Store RRULE only; expand on-read for next 90 days, or materialize next N instances in a `todo_occurrences` table for calendar views

### Data Lifecycle
| Policy | Details |
|--------|---------|
| **Soft Delete** | `deleted_at` timestamp, excluded from queries via partial indexes |
| **Recovery Window** | 30 days via `POST /api/v1/todos/{id}/restore` |
| **Hard Delete** | Background job purges `deleted_at < now() - 30 days` |
| **GDPR Erasure** | `DELETE /api/v1/account` → anonymize PII, delete all data in 30 days |
| **Attachment Lifecycle** | S3 Intelligent-Tiering → Glacier after 90 days → expire after 7 years |
| **Webhook Delivery Log** | DynamoDB TTL: 7 days for success, 30 days for failures |
| **Idempotency Keys** | Redis TTL: 24 hours |

---

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    Client[Client Apps\nWeb / Mobile / CLI] --> DNS[DNS / Geo-Routing]
    DNS --> CDN[CDN / Edge Cache]
    CDN --> LB[Load Balancer\nL7 / L4]
    LB --> APIGW[API Gateway\nAuth, Rate Limit, Routing]
    
    APIGW --> TodoSvc[Todo Service\nStateless Microservice]
    APIGW --> ListSvc[List Service]
    APIGW --> SearchSvc[Search Service]
    APIGW --> WebhookSvc[Webhook Service]
    APIGW --> AuthSvc[Auth Service]
    
    TodoSvc --> PG[(PostgreSQL\nAurora Primary)]
    TodoSvc --> PGReplica[(Read Replicas)]
    TodoSvc --> Redis[(Redis Cluster\nCache, Pub/Sub, Idempotency)]
    TodoSvc --> OS[(OpenSearch\nFull-Text Search)]
    TodoSvc --> S3[(S3\nAttachments)]
    TodoSvc --> MQ[Message Queue\nAsync Events]
    
    ListSvc --> PG
    ListSvc --> Redis
    SearchSvc --> OS
    WebhookSvc --> MQ
    WebhookSvc --> DDB[(DynamoDB\nDelivery Log)]
    AuthSvc --> Redis
    
    MQ --> Worker[Async Workers\nNotifications, Webhooks, Recurrence]
    Worker --> PushSvc[Push Notification Service\nFCM/APNs]
    Worker --> EmailSvc[Email Service\nSES]
    Worker --> SearchIdx[Search Indexer]
    
    subgraph "Data Layer"
        PG
        PGReplica
        Redis
        OS
        S3
        DDB
    end
    
    subgraph "Async Processing"
        MQ
        Worker
        PushSvc
        EmailSvc
        SearchIdx
    end
```

### AWS-Specific Architecture Diagram

```mermaid
graph TB
    Client[Client Apps] --> Route53[Route 53\nLatency-based Routing]
    Route53 --> CloudFront[CloudFront CDN\nWAF, Edge Auth]
    CloudFront --> ALB[Application Load Balancer\nMulti-AZ]
    ALB --> APIGW[API Gateway REST/HTTP\nCustom Domain, Throttling]
    
    APIGW --> LambdaAuth[Lambda Authorizer\nJWT Validation]
    APIGW --> LambdaRateLimit[Lambda@Edge\nRate Limiting]
    
    APIGW --> ECS_Todo[ECS Fargate Service\nTodo API]
    APIGW --> ECS_List[ECS Fargate Service\nList API]
    APIGW --> ECS_Search[ECS Fargate Service\nSearch API]
    APIGW --> ECS_Webhook[ECS Fargate Service\nWebhook API]
    
    ECS_Todo --> RDS_Aurora[(Aurora PostgreSQL\nPrimary + Read Replicas)]
    ECS_Todo --> ElastiCache[(ElastiCache Redis\nCluster Mode)]
    ECS_Todo --> OpenSearch[(OpenSearch Service\nMulti-AZ)]
    ECS_Todo --> S3_Attachments[(S3\nStandard + IA + Glacier)]
    ECS_Todo --> SQS[SQS FIFO\nAsync Events]
    ECS_Todo --> EventBridge[EventBridge\nDomain Events]
    
    ECS_List --> RDS_Aurora
    ECS_List --> ElastiCache
    ECS_Search --> OpenSearch
    ECS_Webhook --> SQS
    ECS_Webhook --> DDB[(DynamoDB\nWebhook Deliveries)]
    
    SQS --> Lambda_Worker[Lambda Workers\nFan-out, Retry, DLQ]
    EventBridge --> Lambda_Worker
    Lambda_Worker --> SNS[SNS Topics\nPush, Email, Webhooks]
    SNS --> Lambda_Push[Lambda: FCM/APNs Push]
    SNS --> Lambda_Email[Lambda: SES Email]
    SNS --> Lambda_Webhook[Lambda: Webhook Delivery]
    SNS --> Lambda_SearchIdx[Lambda: OpenSearch Indexer]
    
    Lambda_Webhook --> DDB
    Lambda_SearchIdx --> OpenSearch
    
    subgraph "Compute"
        ECS_Todo
        ECS_List
        ECS_Search
        ECS_Webhook
        Lambda_Worker
        Lambda_Push
        Lambda_Email
        Lambda_Webhook
        Lambda_SearchIdx
    end
    
    subgraph "Data"
        RDS_Aurora
        ElastiCache
        OpenSearch
        S3_Attachments
        SQS
        EventBridge
        DDB
    end
    
    subgraph "Observability"
        CloudWatch[CloudWatch Metrics/Logs]
        XRay[X-Ray Tracing]
        Grafana[Grafana Dashboards]
    end
    
    ECS_Todo --> CloudWatch
    ECS_Todo --> XRay
    Lambda_Worker --> CloudWatch
    Lambda_Worker --> XRay
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|---------------|------------|
| **API Gateway** | TLS termination, auth validation, rate limiting, request routing, API versioning | API Gateway (REST/HTTP) + Lambda Authorizer |
| **Todo Service** | Core CRUD, business logic, validation, recurrence expansion, subtask hierarchy | ECS Fargate (Go/Node.js), stateless |
| **List Service** | List management, sharing/permissions, membership, archiving | ECS Fargate |
| **Search Service** | Full-text search, autocomplete, filter aggregation | ECS Fargate → OpenSearch |
| **Webhook Service** | Registration, delivery, retry with exponential backoff, signature verification | ECS Fargate + SQS + Lambda |
| **Auth Service** | Token issuance, validation, refresh, API key management, OIDC | Separate service (Keycloak/Cognito) |
| **Async Workers** | Event processing: notifications, webhook delivery, search indexing, recurrence materialization | Lambda (short) / ECS (long-running) |
| **PostgreSQL (Aurora)** | Primary data store: users, lists, todos, subtasks, labels, attachments metadata | Aurora PostgreSQL 15+, Multi-AZ |
| **ElastiCache Redis** | Caching (list/todo), idempotency keys, rate limit counters, pub/sub for real-time | Redis 7, Cluster Mode |
| **OpenSearch** | Full-text search, log analytics, per-user index partitioning | OpenSearch 2.x, Multi-AZ |
| **S3** | Attachment storage, import/export files, backup snapshots | S3 Standard, IA, Glacier |
| **SQS/EventBridge** | Event backbone for async processing, guaranteed delivery, ordering per aggregate | SQS FIFO + EventBridge |
| **DynamoDB** | Webhook delivery logs, high-write audit trail | On-demand, TTL |

### Communication Patterns
| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Client → API | Synchronous request/response | HTTPS/REST, WebSocket for real-time |
| API Gateway → Services | Synchronous | HTTP/gRPC (internal) |
| Services → Database | Synchronous | pgx/pgpool (connection pool) |
| Services → Cache | Synchronous | Redis pipelining |
| Services → Search | Synchronous (read), Async (write) | OpenSearch REST |
| Services → Queue | Async fire-and-forget | SQS SendMessage |
| Queue → Workers | Async pull | SQS ReceiveMessage (long polling) |
| Workers → External | Async with retry | HTTP (webhooks), SNS (push/email) |
| Real-time updates | Pub/Sub | Redis PUB/SUB → WebSocket gateway |

### Request / Data Flow

**Create Todo (Happy Path):**
```
1. Client → POST /api/v1/lists/{listId}/todos (with Idempotency-Key)
2. API Gateway → Lambda Authorizer (validate JWT, extract user_id, scopes)
3. API Gateway → Rate Limiter (check Redis counter for user_id)
4. API Gateway → Todo Service (ECS)
5. Todo Service → Redis (check idempotency key)
6. Todo Service → PostgreSQL (BEGIN; INSERT todo; UPDATE list version; COMMIT)
7. Todo Service → Redis (cache new todo, invalidate list cache)
8. Todo Service → SQS (publish TodoCreatedEvent)
9. Todo Service → Response 201 Created
10. Async: SQS → Lambda Worker → OpenSearch (index todo)
11. Async: SQS → Lambda Worker → SNS → Push/Email reminders (if due soon)
12. Async: EventBridge → Webhook Service → Deliver to registered URLs
```

**Real-time Update (Shared List):**
```
1. User A updates todo (PATCH)
2. Todo Service → Redis PUBLISH "list:{listId}:updates" { event: "todo.updated", todoId, version }
3. WebSocket Gateway (subscribed to Redis channel) → Push to User B's connection
4. Client B receives update → Optimistic UI update
```

### Technology Choices
| Layer | Choice | Rationale |
|-------|--------|-----------|
| **Compute** | ECS Fargate | Serverless containers, no EC2 management, fine-grained scaling, ARM Graviton support |
| **API Gateway** | API Gateway HTTP API | 70% cheaper than REST, JWT authorizer, native Lambda integration |
| **Database** | Aurora PostgreSQL | Managed, Multi-AZ, read replicas, pg_partman for partitioning, IAM auth |
| **Cache** | ElastiCache Redis Cluster | Cluster mode for horizontal scaling, pub/sub, Lua scripts for atomic ops |
| **Search** | OpenSearch Service | Managed, OpenSearch Dashboards, per-index isolation, ISM policies |
| **Queue** | SQS FIFO + EventBridge | Exactly-once semantics, ordering per listId, EventBridge for fan-out |
| **Blob Storage** | S3 | 11 9's durability, lifecycle policies, pre-signed URLs for direct upload |
| **Auth** | Cognito + Custom Lambda | OIDC compliant, MFA, social login, token customization |
| **Real-time** | API Gateway WebSocket + Redis | Managed WebSocket, Redis pub/sub for cross-node fan-out |
| **Observability** | CloudWatch + X-Ray + Grafana | Native AWS integration, distributed tracing, custom dashboards |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow Deep Dive: Create Todo with Recurrence

**Scenario**: User creates a recurring todo "Weekly team meeting" every Monday 10am, with 2 exceptions (holidays).

```
1. Client Request:
   POST /api/v1/lists/{listId}/todos
   {
     "title": "Weekly team meeting",
     "dueDate": "2026-12-22T10:00:00Z",
     "recurrenceRule": "FREQ=WEEKLY;BYDAY=MO;INTERVAL=1",
     "recurrenceExceptions": ["2026-12-25", "2027-01-01"]
   }

2. Validation (Todo Service):
   - Parse RRULE (using rrule library)
   - Validate exceptions are valid dates within rule
   - Check max recurrence horizon (2 years / 104 occurrences)
   - Verify list access (editor/admin role)

3. Persistence (Single Transaction):
   BEGIN;
   INSERT INTO todos (list_id, title, due_date, recurrence_rule, recurrence_exceptions, ...);
   -- Store RRULE as text, exceptions as UUID[] (converted to timestamps)
   UPDATE todo_lists SET version = version + 1 WHERE id = list_id;
   COMMIT;

4. Cache Invalidation:
   - DEL cache:list:{listId}:todos:active
   - SET cache:todo:{todoId} (with version)
   - PUBLISH list:{listId}:updates {event: "todo.created", todoId}

5. Async Event (SQS):
   { "eventType": "TODO_CREATED", "todoId": "...", "listId": "...", "userId": "...", "recurrence": true }

6. Recurrence Materialization Worker (Lambda, triggered by SQS):
   - For next 90 days, generate occurrence instances
   - Store in todo_occurrences table (virtual todos for calendar views)
   - Each occurrence: { base_todo_id, occurrence_date, is_exception }
   - Index in OpenSearch for "upcoming" queries

7. Calendar View Query (GET /api/v1/todos/upcoming?days=30):
   - Query todo_occurrences for date range
   - Join with base todos for title, description
   - Filter out exceptions
   - Return merged list sorted by date
```

### Concurrency Handling

**Optimistic Locking (Primary):**
- Every todo/list has `version` (BIGINT)
- PATCH/PUT/DELETE requires `If-Match: <version>` header or `version` in body
- Update: `UPDATE todos SET ..., version = version + 1 WHERE id = ? AND version = ?`
- If 0 rows affected → 409 Conflict with current version in response

**Pessimistic Locking (Rare):**
- List reordering (drag-drop bulk update): `SELECT ... FOR UPDATE` on list row
- Bulk operations: Acquire advisory lock `pg_advisory_xact_lock(hash(list_id))`

**Real-time Conflict Resolution:**
- Last-write-wins with version vector
- Client sends `baseVersion` with edit
- Server merges: if `baseVersion == currentVersion` → apply; else → 409 with server state
- For collaborative checklists: Operational Transform (OT) on subtask order only

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| Own todo CRUD | **Strong** (read-after-write) | User expects immediate visibility |
| Shared list reads | **Eventual** (< 500ms) | Cache invalidation via Redis pub/sub |
| Search index | **Eventual** (< 2s) | Async indexing via SQS |
| Recurrence expansion | **Eventual** (next 90 days materialized) | Background worker, acceptable delay |
| Webhook delivery | **At-least-once** | Idempotent receivers, retry with backoff |
| Cross-region reads | **Eventual** (async replication) | Aurora Global Database, < 1s typical |

**Read-after-write guarantee for own writes:**
- After successful write, invalidate Redis cache for that entity
- Subsequent read goes to primary DB (not replica)
- Implemented via `pg_routing` or application-level sticky routing for 5s post-write

### Caching Strategy

| Cache Key | TTL | Invalidation | Strategy |
|-----------|-----|--------------|----------|
| `todo:{id}` | 5 min | On update/delete (pub/sub) | Cache-aside |
| `list:{id}:todos:active:{filterHash}` | 2 min | On any todo change in list | Cache-aside |
| `list:{id}:metadata` | 10 min | On list update | Cache-aside |
| `user:{id}:lists` | 5 min | On list create/archive/share | Cache-aside |
| `search:{userId}:{queryHash}` | 1 min | N/A (search is eventual) | Cache-aside |
| `rate_limit:{userId}:{endpoint}` | 1 min | Sliding window | Fixed window counter |
| `idempotency:{key}` | 24 hr | Auto-expiry | SETNX |

**Hot Key Mitigation:**
- Popular shared lists: Add jitter to TTL (2-5 min), use `GETSET` for atomic refresh
- Cache stampede: `SETNX` + background refresh, or probabilistic early expiration
- Redis Cluster: Hash tags `{listId}` to co-locate related keys

### Asynchronous Processing

**Event Types (published to EventBridge):**
```json
{
  "source": "todo.service",
  "detail-type": "Todo Event",
  "detail": {
    "eventId": "evt_abc123",
    "eventType": "TODO_CREATED|TODO_UPDATED|TODO_DELETED|TODO_COMPLETED|LIST_SHARED",
    "aggregateId": "todo_abc123",
    "listId": "list_xyz789",
    "userId": "user_456",
    "timestamp": "2026-12-22T10:30:00Z",
    "payload": { ... }
  }
}
```

**SQS Queue Design:**
| Queue | Purpose | Configuration |
|-------|---------|---------------|
| `todo-events.fifo` | Core domain events (ordered per listId) | FIFO, ContentBasedDeduplication, 4-day retention |
| `webhook-deliveries` | Webhook delivery attempts | Standard, DLQ after 5 retries |
| `search-indexing` | OpenSearch indexing | Standard, batch up to 100 |
| `notifications` | Push/email reminders | Standard, scheduled via EventBridge Scheduler |
| `recurrence-materialize` | Generate future occurrences | Standard, daily cron trigger |

**Retry & Dead Letter:**
- Lambda: Max 3 retries (configurable), then DLQ
- SQS: `maxReceiveCount: 5` → DLQ
- DLQ processed by manual replay tool or automated after fix
- Webhooks: Exponential backoff (1m, 5m, 15m, 1h, 6h), max 7 days

**Ordering Guarantees:**
- Per-list ordering: FIFO queue with `MessageGroupId = listId`
- Cross-list: No ordering guarantee (acceptable)

### Failure Scenarios

| Failure | Detection | Recovery |
|---------|-----------|----------|
| **Primary DB failure** | Aurora health checks, connection errors | Automatic failover to replica (< 30s), DNS update |
| **Redis node failure** | ElastiCache auto-failover, client retry | Client reconnects to new primary, cache miss → DB fallback |
| **OpenSearch node failure** | Cluster health YELLOW/RED | Replica promotion, rebalance; read from replica |
| **SQS message processing failure** | Lambda error metrics, DLQ growth | DLQ replay after fix, alert on DLQ depth > 100 |
| **Webhook endpoint down** | HTTP 5xx, timeout, failure_count in DB | Exponential backoff, alert after 24h failures, disable after 7d |
| **S3 upload failure** | Pre-signed URL expiry, client error | Client retries with new pre-signed URL (idempotent) |
| **Rate limiter Redis down** | Fail-open (allow) with logging | Circuit breaker: if Redis errors > 50% in 10s, allow all, alert |
| **Auth service unavailable** | Lambda authorizer timeout | Cache valid tokens in Redis (5 min TTL), fail-open for cached |
| **Network partition (AZ)** | Multi-AZ deployment | Traffic routed to healthy AZ, RPO=0 (sync replication) |

### Bottleneck Analysis

| Bottleneck | Symptoms | Mitigation |
|------------|----------|------------|
| **Hot list (viral/shared)** | High CPU on Todo Service, Redis hot key | Read replicas, cache warming, shard list metadata |
| **Search index lag** | Stale search results > 5s | Increase Lambda concurrency, batch indexing, dedicated indexing pipeline |
| **Webhook delivery backlog** | DLQ growth, delayed notifications | Horizontal scaling of Lambda, priority queues for critical webhooks |
| **Recurrence expansion** | Worker timeout on large RRULE sets | Limit horizon (2 years), chunk processing, pre-compute on create |
| **Attachment upload** | Large files timeout API Gateway | Direct S3 upload via pre-signed URLs, multipart for >5MB |
| **Connection pool exhaustion** | PG connection errors | PgBouncer, increase pool size, optimize query patterns |
| **Rate limit false positives** | Legitimate users blocked | Distributed sliding window (Redis sorted sets), per-endpoint limits |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **API Gateway** | Managed, automatic | N/A |
| **Todo/List/Search Services** | ECS Service Auto Scaling | CPU > 70%, RPS > 1000/task, custom metric (queue depth) |
| **Async Workers (Lambda)** | Concurrency scaling | SQS queue depth, EventBridge throttle |
| **Aurora Primary** | Vertical (instance class) | CPU > 80%, connection count |
| **Aurora Read Replicas** | Add replicas (max 15) | Replica lag > 1s, read CPU > 70% |
| **ElastiCache Redis** | Cluster mode: add shards | Memory > 80%, CPU > 70% |
| **OpenSearch** | Add data nodes, increase instance size | JVM heap > 75%, search latency p99 > 500ms |
| **SQS** | Managed, automatic | N/A |

**Sharding Strategy:**
- **Logical shards**: 1024 by `hash(user_id) % 1024`
- **Physical**: Aurora handles partitioning; application routes by shard key
- **Cross-shard queries**: Scatter-gather for shared lists (fan-out to relevant shards)
- **Rebalancing**: Not needed (fixed hash space); new users distribute naturally

### Load Balancing
- **External**: ALB + CloudFront (L7) → distributes by least outstanding requests
- **Internal**: Service Discovery (Cloud Map) + Client-side load balancing (gRPC) or ALB per service
- **WebSocket**: Sticky sessions via ALB target group stickiness (cookie-based)
- **Overload handling**: API Gateway throttling (10k RPS/account burst), Lambda concurrency limits

### Fault Tolerance
| Component | Redundancy | Failover Time | Data Loss |
|-----------|------------|---------------|-----------|
| **API Gateway** | Multi-AZ managed | Instant | None |
| **ECS Services** | Min 3 tasks across 3 AZs | < 30s (health check) | None (stateless) |
| **Aurora Primary** | 1 writer + 2 replicas (Multi-AZ) | < 30s (automatic) | 0 (sync replication) |
| **Aurora Global** | Cross-region replica | < 1 min (manual promote) | < 1s (async) |
| **ElastiCache** | Cluster mode + replicas | < 10s (automatic) | Cache only (rebuildable) |
| **OpenSearch** | 3 dedicated masters + data nodes | < 60s | None (replica shards) |
| **SQS/S3/DynamoDB** | Multi-AZ managed | Instant | None |

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 15 min (single region) | Multi-AZ, automated failover |
| | < 60 min (region failure) | Aurora Global + Route53 failover, runbook |
| **RPO (Recovery Point Objective)** | 0 (single region) | Synchronous replication |
| | < 1s (cross-region) | Aurora Global Database |
| **Backup** | Daily snapshots + PITR (35 days) | Aurora automated backups |
| **Cross-region DR** | Active-passive (warm standby) | Aurora Global, replicated S3, DynamoDB Global Tables |
| **Chaos Engineering** | Monthly | Fail AZ, kill primary, inject latency |

### Performance Optimization
- **Database**: Connection pooling (PgBouncer), prepared statements, partial indexes, `EXPLAIN ANALYZE` for slow queries
- **Caching**: Cache-aside with probabilistic early expiration, cache warming for predictable traffic (morning peak)
- **Pagination**: Keyset pagination (cursor) instead of OFFSET for deep pages
- **Search**: OpenSearch index per user (smaller shards), n-gram analyzer for autocomplete
- **Attachments**: Pre-signed URLs for direct S3 upload/download, CloudFront for downloads
- **Compression**: gzip/br for API responses, WebP for images
- **Database Read Replicas**: Route LIST/SEARCH to replicas, CRUD to primary
- **Async Processing**: Batch SQS messages (10 at a time), parallel Lambda invocations

---

## 9. Security & Data Protection

### Authentication
- **Primary**: JWT (RS256) via Cognito User Pools + Custom Lambda Triggers
  - Access token: 15 min, `kid` rotation weekly
  - Refresh token: 30 days, rotation on use, revocation on password change
  - Device tracking: Remember device (extend refresh to 90 days)
- **MFA**: TOTP (authenticator apps), SMS (backup), WebAuthn (passkeys)
- **Social Login**: Google, Apple, Microsoft (OIDC federation)
- **Session Management**: Secure httpOnly cookies for web, token storage in Keychain/Keystore for mobile

### Authorization
- **Resource-Based**: Owner = full access; Membership role = scoped access
- **Roles**: `viewer` (read), `editor` (read/write todos), `admin` (manage members, delete list)
- **API Keys**: Scoped tokens for integrations (`tk_live_...`), granular scopes:
  - `todos:read`, `todos:write`, `lists:read`, `lists:write`, `webhooks:write`, `attachments:read`
- **Permission Check Flow**:
  1. Extract `userId` from JWT
  2. For list operations: Check `list_memberships` (cached in Redis, 5 min TTL)
  3. For todo operations: Check list membership via listId
  4. Cache: `perm:{userId}:{listId}` → role (invalidate on membership change)

### Data Encryption
| State | Method | Key Management |
|-------|--------|----------------|
| **In Transit** | TLS 1.3 (all external), mTLS (service-to-service) | ACM for public certs, Private CA for internal |
| **At Rest (RDS)** | AES-256 (Aurora encryption) | AWS KMS (managed key) |
| **At Rest (S3)** | SSE-S3 (default) / SSE-KMS (PII) | KMS customer-managed key |
| **At Rest (Redis)** | In-transit TLS, at-rest encryption | ElastiCache encryption at rest |
| **At Rest (OpenSearch)** | AES-256 | KMS key |
| **At Rest (DynamoDB)** | AES-256 | AWS owned key |

### PII / Sensitive Data
| Data | Classification | Handling |
|------|----------------|----------|
| Email, Name | PII | Encrypted at rest, minimal logging (hash in logs) |
| Todo content | User Content | Encrypted at rest, not logged |
| Attachments | User Content | SSE-KMS, pre-signed URLs expire in 15 min |
| API Keys | Secrets | Hashed (bcrypt) in DB, plaintext only at creation |
| Webhook Secrets | Secrets | Encrypted in DB (envelope encryption), rotated annually |

**Data Minimization:**
- API responses exclude PII unless requested (`?include=owner`)
- Search indexes: Tokenized content only, no raw text stored
- Analytics: Pseudonymized user IDs, aggregated metrics only

### Abuse Prevention
- **Rate Limiting**: 
  - Per-user: 1000 req/min (burst 200), per-endpoint stricter (create: 60/min)
  - Per-IP (unauth): 100 req/min
  - Sliding window (Redis sorted sets), Lua script for atomicity
- **Input Validation**: Strict schema validation (JSON Schema), max payload 1MB
- **Attachment Scanning**: ClamAV on upload (async), block malicious types
- **Webhook SSRF Protection**: Allowlist domains, block private IPs, timeout 10s
- **Account Takeover**: Failed login tracking, CAPTCHA after 5 failures, device fingerprinting
- **Spam Prevention**: New account limits (10 lists, 100 todos first 24h), invite rate limits

### Audit Logging
| Event | Logged Fields | Retention |
|-------|---------------|-----------|
| Authentication | userId, method, IP, device, success/failure | 1 year |
| Authorization changes | actor, target, oldRole, newRole, listId | 2 years |
| Data export | userId, format, listIds, recordCount | 1 year |
| Data deletion | userId, resourceType, resourceIds, reason | 2 years |
| Admin actions | adminId, action, target, reason | 2 years |
| Webhook delivery | webhookId, eventType, statusCode, latency | 30 days (DynamoDB TTL) |

Logs shipped to CloudWatch → S3 (parquet) → Athena for queries, OpenSearch for real-time search.

---

## 10. Observability & Operations

### Metrics (RED + USE)
| Category | Metrics | Alert Threshold |
|----------|---------|-----------------|
| **API (per endpoint)** | Rate (RPS), Errors (5xx rate), Duration (p50, p95, p99) | 5xx > 1%, p99 > 500ms |
| **Database** | Connections, CPU, Replica Lag, Deadlocks, Slow Queries | Lag > 1s, CPU > 80% |
| **Cache** | Hit Rate, Memory %, Evictions, Latency | Hit rate < 90%, Memory > 85% |
| **Search** | Index Latency, Search Latency, Indexing Queue Depth | Queue > 1000, p99 > 1s |
| **Queue** | Message Age, Visibility Timeout Exceeded, DLQ Depth | DLQ > 100, Age > 5 min |
| **Webhooks** | Delivery Success Rate, Latency, Retry Rate | Success < 95%, Retry > 20% |
| **Auth** | Token Validation Latency, Error Rate, Refresh Rate | Error > 0.1% |
| **Business** | Active Users, Todos Created, Completion Rate, Share Rate | Anomaly detection |

### Logging
- **Format**: Structured JSON (ECS pattern)
- **Fields**: `timestamp`, `level`, `service`, `traceId`, `spanId`, `userId`, `listId`, `todoId`, `message`, `attrs`
- **Correlation**: `X-Request-ID` header propagated through all services
- **Sampling**: 100% errors/warn, 10% info/debug (tail-based sampling for traces)
- **PII Redaction**: Automatic redaction of emails, tokens, attachment content

### Distributed Tracing
- **Instrumentation**: OpenTelemetry (Go/Node.js SDKs), X-Ray daemon
- **Propagation**: W3C TraceContext headers
- **Sampling**: 
  - 100% for errors (5xx)
  - 10% for success
  - 100% for webhook deliveries
- **Key Spans**: HTTP request, DB query, Redis op, SQS send, Lambda invoke, External HTTP
- **Analysis**: X-Ray Service Map, latency distribution, error root cause

### Alerting
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| **API High Error Rate** | 5xx > 1% for 5 min | P1 | Check deploy, DB, dependencies |
| **API High Latency** | p99 > 500ms for 10 min | P2 | Check CPU, DB, cache hit rate |
| **DB Replica Lag** | Lag > 5s for 5 min | P2 | Check replica CPU, long queries |
| **Cache Memory High** | > 85% for 15 min | P2 | Add shard, investigate hot keys |
| **DLQ Growth** | DLQ messages > 100 | P1 | Investigate lambda errors, replay |
| **Webhook Failure Rate** | > 10% failures in 1 hr | P2 | Check endpoint health, backoff |
| **Auth Errors** | Validation error > 0.1% | P2 | Check Cognito, token format |
| **Disk Space** | > 80% on any node | P2 | Cleanup, scale storage |

### Operational Recovery
| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **Bad Deploy** | Error spike post-deploy, trace to new version | Rollback via ECS (previous task definition), < 2 min |
| **DB Performance** | Slow queries, high CPU | Identify query (pg_stat_statements), add index, kill long queries |
| **Cache Stampede** | Sudden miss rate spike, DB load | Add jitter, warm cache, increase TTL |
| **Webhook Storm** | Single webhook receiving excessive events | Rate limit per webhook, circuit breaker |
| **Search Index Corruption** | Empty results, errors | Reindex from source (SQS replay), monitor |
| **Data Corruption** | Inconsistent state (e.g., orphan todos) | Point-in-time recovery (Aurora PITR), run validation scripts |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Trade-off |
|----------|-----------|-----------|
| **PostgreSQL over NoSQL** | Complex relations (lists, memberships, subtasks, labels), ACID for moves, mature SQL tooling | Horizontal scaling requires sharding logic; NoSQL would simplify scale but complicate queries |
| **RRULE storage vs materialization** | Store RRULE only, materialize next 90 days on-write | Slight write latency; avoids massive pre-computation, handles exceptions cleanly |
| **Optimistic locking everywhere** | Low contention typical for todos; simpler than pessimistic | 409 conflicts on concurrent edits; client must handle retry |
| **Eventual consistency for shared lists** | High read volume, low write conflict; Redis pub/sub for near-real-time | Brief staleness (< 500ms) acceptable for collaborative UX |
| **Cursor pagination over OFFSET** | Consistent performance at any depth; works with real-time updates | Opaque cursors, no random access to page N |
| **S3 pre-signed URLs for attachments** | Offload bandwidth from API, direct client-S3, scalable | Client must handle multipart for large files; URL expiry management |
| **SQS FIFO for domain events** | Per-list ordering critical for recurrence, subtasks | Throughput limit (30k msg/s per queue); use content-based dedup |
| **Lambda for async workers** | Pay-per-use, auto-scale, short-lived tasks | Cold starts (mitigated by provisioned concurrency), 15-min timeout |
| **Single-tenant now, multi-tenant later** | Simpler auth, data isolation, compliance | Future migration effort; schema supports tenant_id column |

### Alternatives Considered

| Alternative | Why Not Selected |
|-------------|------------------|
| **DynamoDB for primary data** | Complex queries (JOINs for shared lists, recursive subtasks), transactions limited to 100 items |
| **GraphQL API** | Overhead for simple CRUD, caching complexity, N+1 problems; REST + OpenAPI sufficient |
| **Full materialization of recurrence** | Storage explosion (10M users × 10 recurring × 365 days = 36.5B rows) |
| **Pessimistic locking** | Unnecessary contention for typical usage; poor UX on conflicts |
| **WebSocket for all updates** | Complexity, connection management; polling + Redis pub/sub sufficient |
| **Event Sourcing** | Overkill for CRUD-heavy domain; audit log sufficient |
| **Cassandra for todos** | No need for massive write throughput; SQL better for relational queries |
| **Self-hosted Redis/Kafka** | Operational burden; managed services reduce toil |

### Bottlenecks & Limitations

1. **Shared List Cross-Shard Queries**: Fan-out to multiple shards for "all my todos" view
   - *Mitigation*: Materialized view in OpenSearch, cached aggregation
2. **Recurrence Expansion at Scale**: Users with many recurring tasks
   - *Mitigation*: Limit to 100 active recurrences per user, chunked Lambda processing
3. **Webhook Delivery Reliability**: At-least-once requires idempotent receivers
   - *Mitigation*: Document idempotency keys in webhook payload, provide replay API
4. **Search Index Freshness**: Async indexing lag
   - *Mitigation*: Synchronous index for creates/updates (critical), async for deletes
5. **Attachment Malware**: Async scanning delay
   - *Mitigation*: Quarantine until scan complete, block download if infected

### Future Improvements

| Improvement | Effort | Impact |
|-------------|--------|--------|
| **Real-time Collaborative Editing (CRDT)** | High | Enable simultaneous editing of todo descriptions |
| **AI-Powered Suggestions** | Medium | Smart due dates, priority inference, duplicate detection |
| **CalDAV/Exchange Sync** | High | Native calendar integration |
| **Time Tracking & Reports** | Medium | Pomodoro, time logs, productivity analytics |
| **Multi-Tenant SaaS** | High | Shared infrastructure, tenant isolation, custom domains |
| **Offline-First SDK** | Medium | Client-side conflict resolution, background sync |
| **Plugin/Extension System** | High | Custom fields, workflows, integrations marketplace |
| **Advanced Recurrence** | Medium | Custom patterns, skip dates, end after N occurrences |

---

## Interview Summary

### Core Architectural Decisions
1. **PostgreSQL + Aurora** for relational integrity and complex queries (sharing, subtasks, labels) with read replicas for scale
2. **Event-driven async architecture** (SQS + EventBridge + Lambda) for webhooks, notifications, search indexing, recurrence
3. **Optimistic locking with version vectors** for concurrency — simple, low contention, client-handled retries
4. **Hybrid consistency model**: Strong for own writes, eventual (< 500ms) for shared lists via Redis pub/sub
5. **S3 pre-signed URLs** for attachments — offloads bandwidth, enables direct upload, integrates with CloudFront

### Biggest Technical Challenges
1. **Recurring task management**: Balancing storage (materialize vs compute-on-read), exception handling, timezone correctness
2. **Shared list permissions at scale**: Cross-shard queries for "all my todos" without sacrificing latency
3. **Real-time updates without WebSocket complexity**: Redis pub/sub + periodic polling fallback for simplicity
4. **Webhook reliability**: At-least-once delivery with exponential backoff, dead-letter handling, SSRF protection
5. **Search freshness vs write throughput**: Async indexing with synchronous path for critical creates

### Key Trade-offs
| Sacrificed | Gained |
|------------|--------|
| **Strong consistency for shared lists** | Horizontal scalability, low read latency via caching |
| **Pre-computed recurrence instances** | Storage efficiency, flexible exception handling |
| **GraphQL flexibility** | Simpler caching, REST ecosystem, predictable performance |
| **Immediate search indexing** | Write throughput, decoupled failure domains |
| **Native calendar protocols** | Faster delivery, webhook extensibility |

### Potential Follow-up Questions
1. **How would you handle a user with 10,000 recurring todos?**
   - Chunk recurrence materialization, priority queue for active recurrences, limit concurrent expansions
2. **What if a shared list has 100,000 collaborators?**
   - Fan-out notifications via SNS topics per list, batch webhook deliveries, consider separate notification service
3. **How to migrate to multi-tenant?**
   - Add `tenant_id` to all tables, row-level security policies, separate OpenSearch indices, dedicated cache namespaces
4. **What happens when Aurora primary fails during a transaction?**
   - Client receives error, retries with idempotency key; Aurora fails over, transaction rolls back automatically
5. **How to implement "smart suggestions" for due dates?**
   - Async ML pipeline: aggregate user patterns → train lightweight model → serve via Lambda/ECS → cache predictions
6. **How to handle GDPR "right to be forgotten" at scale?**
   - Async deletion job: anonymize PII, delete user data across all stores, verify via audit log, completion webhook

---

*Generated for System Design Solutions Generator — Question 107: API Design for a Todo Service*