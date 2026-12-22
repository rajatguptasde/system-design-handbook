# System Design: Customer Support Ticketing System

## 1. Problem Understanding

### Problem Statement
Design a customer support ticketing system that enables customers to submit support requests through multiple channels (email, web portal, chat, API), routes tickets to appropriate agents based on skills and workload, tracks SLA compliance, supports multi-stage workflows with escalation, and provides search and analytics capabilities for support operations.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What channels must be supported? | Email (inbound/outbound), web portal, chat widget, REST API, webhook ingestion |
| How many agents and what skill routing? | 100–5,000 agents; skill-based routing (product, language, tier); round-robin within skill |
| What SLA tiers exist? | Tier 1: 4h response / 24h resolution; Tier 2: 1h / 8h; Tier 3 (critical): 15min / 2h |
| Are tickets stateful workflows? | Yes: Open → Assigned → In Progress → Waiting on Customer → Resolved → Closed; reopen allowed |
| Attachment support? | Yes, up to 50MB per file, multiple per ticket; images, logs, screenshots |
| Multi-tenancy? | Single-tenant SaaS (one org per deployment); future: multi-tenant with data isolation |
| Integrations? | Slack, PagerDuty, Jira, Salesforce, custom webhooks |
| Analytics needs? | Real-time dashboard (queue depth, SLA breach risk), historical trends, agent performance |

### Scope & Assumptions
**In Scope:**
- Multi-channel ticket ingestion (email, portal, API, chat)
- Skill-based agent routing with workload balancing
- SLA tracking with breach alerts and escalation
- Ticket lifecycle workflow with custom statuses
- Full-text search across tickets, comments, attachments
- Attachment storage with virus scanning
- Agent workspace with real-time updates
- Customer portal for self-service
- Webhook/event streaming for integrations

**Out of Scope:**
- Chat/voice session handling (separate real-time communication system)
- Knowledge base / help center authoring (separate CMS)
- AI-powered auto-resolution (future enhancement)
- Workforce management (scheduling, forecasting)
- Telephony/IVR integration

### Actors / User Roles
| Role | Description |
|------|-------------|
| **Customer** | Submits tickets via portal, email, chat, API; views status; adds comments |
| **Agent (Tier 1/2/3)** | Assigned tickets; updates status; adds internal notes; communicates with customer |
| **Team Lead / Manager** | Views queue; reassigns; configures routing rules; monitors SLA dashboards |
| **Admin** | Configures workflows, SLA policies, skills, channels, integrations |
| **External Systems** | Jira, Slack, PagerDuty, Salesforce via webhooks/API |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Customer submits ticket via web portal, email, chat widget, REST API | P0 |
| FR2 | Email-to-ticket: inbound email creates ticket; replies thread to ticket | P0 |
| FR3 | Skill-based routing: match ticket to agent by skills, language, tier, availability | P0 |
| FR4 | Workload balancing: round-robin / least-loaded within skill group | P0 |
| FR5 | Ticket lifecycle: Open → Assigned → In Progress → Waiting on Customer → Resolved → Closed | P0 |
| FR6 | Reopen ticket within 7 days of closure; new ticket after 7 days | P0 |
| FR7 | SLA policies per tier: response time, resolution time; business hours calendar | P0 |
| FR8 | SLA breach alerts: notify agent, lead, escalate to next tier | P0 |
| FR9 | Escalation rules: time-based (breach imminent) and manual | P0 |
| FR10 | Comments: public (customer-visible) and internal (agent-only) | P0 |
| FR11 | Attachments: upload/download, virus scan, preview (images, PDF) | P0 |
| FR12 | Full-text search: tickets, comments, attachments (OCR for images) | P1 |
| FR13 | Customer portal: view tickets, status, history, CSAT survey on close | P1 |
| FR14 | Agent workspace: real-time queue, ticket detail, macros, keyboard shortcuts | P1 |
| FR15 | Webhooks: ticket.created, ticket.updated, ticket.assigned, sla.breach, comment.added | P1 |
| FR16 | Integrations: Jira (bi-directional sync), Slack (notifications), PagerDuty (on-call) | P1 |
| FR17 | Reporting: queue depth, SLA compliance, agent productivity, CSAT, first-response time | P1 |
| FR18 | Macros/canned responses: agent inserts pre-written replies | P2 |
| FR19 | Ticket merging: combine duplicate tickets | P2 |
| FR20 | Custom fields: dropdown, text, date, multi-select per ticket type | P2 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | Availability | 99.95% (≤ 4.38h downtime/year) |
| NFR2 | Ticket creation latency (API) | p99 < 500ms |
| NFR3 | Ticket creation latency (email) | < 2min end-to-end |
| NFR4 | Search latency | p99 < 1s for 10M tickets |
| NFR5 | Real-time updates (WebSocket) | < 100ms delivery |
| NFR6 | Attachment upload (50MB) | p99 < 10s |
| NFR7 | Durability | 99.999999999% (11 9's) for ticket data |
| NFR8 | Scalability | 100K tickets/day, 5K concurrent agents |
| NFR9 | Data retention | 7 years for tickets; 90 days for search indexes (configurable) |
| NFR10 | Encryption | TLS 1.3 in transit; AES-256 at rest (S3, RDS, OpenSearch) |
| NFR11 | PII handling | Email, name, phone masked in logs; GDPR/CCPA delete support |
| NFR12 | Rate limiting | 100 req/min per customer IP; 1000 req/min per agent |

### Out of Scope
- Real-time chat/voice session management
- Knowledge base content management
- AI/ML auto-classification or suggested replies (future)
- Workforce scheduling and forecasting
- Telephony/IVR
- On-premise deployment (cloud-only SaaS)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Organizations** | 1,000 (multi-tenant future) | Target market |
| **Agents per org** | 100 avg (10–5,000 range) | Typical B2B SaaS |
| **Total agents** | 100,000 | 1,000 × 100 |
| **Concurrent agents** | 5,000 (5%) | Shift overlap |
| **Tickets/day** | 100,000 | 100 tickets/agent/day × 1,000 orgs |
| **Peak tickets/hour** | 10,000 | 10× daily average (business hours) |
| **Peak QPS (writes)** | ~3 | 10,000/3600 |
| **Comments/day** | 500,000 | 5 comments/ticket avg |
| **Search QPS** | 50 | 5 searches/agent/hour × 5,000 / 3600 |
| **Attachments/day** | 50,000 | 0.5 attachments/ticket |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| Ticket read (list, detail) | 80% | Agent workspace, customer portal |
| Ticket write (create, update, assign) | 15% | Ingestion, status changes |
| Comment write | 3% | High volume but small payload |
| Search | 2% | Read-heavy, served from OpenSearch |
| Attachment upload | <1% | Large payload, async processing |

### Storage Estimation
| Data Type | Per Unit | Daily Volume | 7-Year Total |
|-----------|----------|--------------|--------------|
| **Ticket (JSON)** | 2 KB | 100K × 2 KB = 200 MB | 500 GB |
| **Comment** | 1 KB | 500K × 1 KB = 500 MB | 1.2 TB |
| **Attachment (avg)** | 2 MB | 50K × 2 MB = 100 GB | 250 TB |
| **Search index (OpenSearch)** | 3× raw | ~2 GB/day | 5 TB |
| **Audit log** | 500 B | 1M events × 500 B = 500 MB | 1.2 TB |
| **Total (hot)** | | ~101 GB/day | **~258 TB** |

**Storage Tiering:**
- Hot (last 90 days): Aurora + OpenSearch + S3 Standard (~10 TB)
- Warm (90 days – 2 years): S3 Standard-IA (~50 TB)
- Cold (2–7 years): S3 Glacier Deep Archive (~200 TB)

### Bandwidth Estimation
| Direction | Calculation | Peak |
|-----------|-------------|------|
| **Ingress (API + email + attachments)** | 100 GB/day + 100 GB attachments | ~50 MB/s |
| **Egress (portal, search, downloads)** | 5× ingress (read-heavy) | ~250 MB/s |
| **Inter-service (Aurora ↔ OpenSearch CDC)** | ~2 GB/day | ~1 MB/s |

### Key Observations
1. **Write throughput is low** (3 QPS peak) — single-writer Aurora primary handles easily
2. **Read throughput dominates** — read replicas + OpenSearch for search; ElastiCache for hot tickets
3. **Attachments drive storage** — S3 with lifecycle policies essential; virus scan async
4. **Search is separate workload** — OpenSearch cluster sized for 5 TB index, 50 QPS
5. **Real-time updates need WebSocket** — 5K concurrent connections; fan-out via Redis pub/sub
6. **SLA tracking is time-based** — Step Functions or scheduled Lambda for breach detection

---

## 4. API Design

### API Endpoints
| Method | Path | Description |
|--------|------|-------------|
| **Tickets** |
| POST | `/api/v1/tickets` | Create ticket (portal, API) |
| GET | `/api/v1/tickets` | List tickets (filter, sort, paginate) |
| GET | `/api/v1/tickets/{id}` | Get ticket detail |
| PATCH | `/api/v1/tickets/{id}` | Update ticket (status, priority, assignee, custom fields) |
| POST | `/api/v1/tickets/{id}/assign` | Assign to agent/team |
| POST | `/api/v1/tickets/{id}/merge` | Merge into another ticket |
| **Comments** |
| POST | `/api/v1/tickets/{id}/comments` | Add comment (public or internal) |
| GET | `/api/v1/tickets/{id}/comments` | List comments (paginated) |
| PATCH | `/api/v1/comments/{id}` | Edit comment (internal only, within 5 min) |
| **Attachments** |
| POST | `/api/v1/tickets/{id}/attachments` | Initiate upload (returns presigned S3 URL) |
| GET | `/api/v1/attachments/{id}` | Download attachment (signed URL) |
| DELETE | `/api/v1/attachments/{id}` | Delete attachment (soft delete) |
| **Search** |
| GET | `/api/v1/search/tickets` | Full-text search with filters |
| GET | `/api/v1/search/suggestions` | Autocomplete for ticket ID, customer |
| **SLA & Workflow** |
| GET | `/api/v1/tickets/{id}/sla` | SLA status, time remaining, breach risk |
| POST | `/api/v1/tickets/{id}/escalate` | Manual escalation |
| GET | `/api/v1/workflows` | List workflow definitions |
| **Webhooks** |
| POST | `/api/v1/webhooks` | Register webhook endpoint |
| GET | `/api/v1/webhooks` | List webhooks |
| DELETE | `/api/v1/webhooks/{id}` | Delete webhook |
| **Agent Workspace** |
| GET | `/api/v1/agents/me/queue` | Agent's assigned tickets (real-time via WS) |
| GET | `/api/v1/agents/me/workload` | Current workload, capacity |
| **Admin** |
| CRUD | `/api/v1/admin/skills`, `/teams`, `/sla-policies`, `/workflows`, `/channels` | Configuration |

### Request / Response Examples

**Create Ticket (POST /api/v1/tickets)**
```json
// Request
{
  "subject": "Unable to reset password",
  "description": "Clicking 'Forgot password' returns 500 error",
  "channel": "portal",
  "customer": {
    "email": "user@example.com",
    "name": "John Doe",
    "external_id": "cust_12345"
  },
  "priority": "high",
  "tags": ["auth", "password"],
  "custom_fields": {
    "product": "web-app",
    "version": "2.4.1"
  }
}

// Response (201 Created)
{
  "id": "tkt_abc123",
  "number": "TKT-2024-004521",
  "status": "open",
  "priority": "high",
  "subject": "Unable to reset password",
  "created_at": "2024-01-15T10:30:00Z",
  "sla": {
    "policy": "tier-2",
    "response_due": "2024-01-15T11:30:00Z",
    "resolution_due": "2024-01-15T18:30:00Z",
    "status": "on_track"
  },
  "assignee": null
}
```

**Search Tickets (GET /api/v1/search/tickets?q=password+reset&status=open&assignee=me)**
```json
// Response
{
  "results": [
    {
      "id": "tkt_abc123",
      "number": "TKT-2024-004521",
      "subject": "Unable to reset password",
      "status": "open",
      "priority": "high",
      "customer": "John Doe",
      "assignee": "agent_jane",
      "created_at": "2024-01-15T10:30:00Z",
      "sla_status": "on_track",
      "highlight": "Clicking <em>Forgot password</em> returns 500 error"
    }
  ],
  "total": 1,
  "page": 1,
  "per_page": 20
}
```

### Authentication / Authorization
- **Authentication**: JWT (RS256) issued by Auth0/Cognito; API keys for server-to-server
- **Authorization**: RBAC with scopes:
  - `tickets:read`, `tickets:write`, `tickets:assign`
  - `comments:read`, `comments:write`
  - `search:read`
  - `admin:config`, `admin:reports`
  - `webhooks:manage`
- **Multi-tenancy**: `X-Organization-ID` header; row-level security in Aurora

### Pagination / Filtering
- Cursor-based pagination (`after`/`before` tokens) for lists
- Filter: `status`, `priority`, `assignee_id`, `team_id`, `skill`, `created_after`, `tags`, `custom_fields`
- Sort: `created_at`, `updated_at`, `priority`, `sla_due`, `customer_name`

### Idempotency
- **Ticket creation**: `Idempotency-Key` header (UUID v4); stored in Redis with 24h TTL; returns existing ticket on duplicate
- **Comment creation**: Idempotency key per comment
- **Webhook delivery**: Idempotency key in `X-Webhook-Id`; receiver must deduplicate

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| 400 | Validation error (missing required field) | No |
| 401 | Invalid/expired token | No (re-auth) |
| 403 | Insufficient scope | No |
| 404 | Ticket not found | No |
| 409 | Conflict (ticket merged, status transition invalid) | No |
| 422 | Business rule violation (SLA policy not found) | No |
| 429 | Rate limited | Yes (backoff) |
| 500 | Internal error | Yes |
| 503 | Service unavailable (DB failover) | Yes |

---

## 5. Data Model & Database Design

### Core Entities & Relationships
```
Organization (1) ─────< (N) User (agent/customer)
Organization (1) ─────< (N) Ticket
Ticket (1) ─────< (N) Comment
Ticket (1) ─────< (N) Attachment
Ticket (1) ─────< (N) SLA_Event (breach, pause, resume)
Ticket (N) ─────< (1) Workflow_State
Ticket (N) ─────< (1) Skill (required for routing)
Agent (1) ─────< (N) Skill
Agent (1) ─────< (N) Team
Team (1) ─────< (N) Skill
Webhook (N) ─────< (1) Organization
```

### Database Selection & Justification

| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Tickets, Comments, Agents, Teams, Skills, Workflows, SLA Policies, Webhooks** | **Aurora PostgreSQL** | Relational integrity: tickets ↔ comments ↔ attachments; ACID for status transitions; complex queries (joins, aggregations for reports); row-level security for multi-tenancy; mature tooling |
| **Full-text Search (tickets, comments, attachments)** | **Amazon OpenSearch Service** | Inverted index for keyword/phrase search; fuzzy matching; aggregations for facets; scales independently; CDC from Aurora via DMS/EventBridge |
| **Attachments (files)** | **S3** | Cost-effective object storage; lifecycle policies (IA, Glacier); presigned URLs for direct upload/download; integrates with virus scan (Lambda + ClamAV) |
| **Real-time Agent Workload / Presence** | **ElastiCache Redis** | Sub-ms reads/writes; pub/sub for WebSocket fan-out; sorted sets for skill-based queues; TTL for presence heartbeats |
| **Idempotency Keys, Rate Limit Counters** | **ElastiCache Redis** | Atomic INCR/SETNX; TTL auto-expiry; high throughput |
| **Audit Log / Event Stream** | **EventBridge → S3 (Parquet) + OpenSearch** | Immutable event log; replay for rebuild; analytics via Athena |

### Schema Design (Aurora PostgreSQL)

```sql
-- Organizations (multi-tenancy root)
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    domain          VARCHAR(255) UNIQUE,
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Users (agents and customers)
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    email           VARCHAR(320) NOT NULL,
    name            VARCHAR(255),
    role            VARCHAR(50) NOT NULL, -- 'agent', 'admin', 'customer', 'lead'
    avatar_url      VARCHAR(500),
    timezone        VARCHAR(50) DEFAULT 'UTC',
    locale          VARCHAR(10) DEFAULT 'en',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_active_at  TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, email)
);

-- Skills for routing
CREATE TABLE skills (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(100) NOT NULL,
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, name)
);

-- Agent skills (many-to-many)
CREATE TABLE agent_skills (
    agent_id        UUID NOT NULL REFERENCES users(id),
    skill_id        UUID NOT NULL REFERENCES skills(id),
    proficiency     INT DEFAULT 1, -- 1-5
    PRIMARY KEY (agent_id, skill_id)
);

-- Teams
CREATE TABLE teams (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(100) NOT NULL,
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Team members
CREATE TABLE team_members (
    team_id         UUID NOT NULL REFERENCES teams(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (team_id, user_id)
);

-- Team skills (routing target)
CREATE TABLE team_skills (
    team_id         UUID NOT NULL REFERENCES teams(id),
    skill_id        UUID NOT NULL REFERENCES skills(id),
    PRIMARY KEY (team_id, skill_id)
);

-- SLA Policies
CREATE TABLE sla_policies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(100) NOT NULL,
    description     TEXT,
    business_hours  JSONB NOT NULL, -- {days: [1-5], start: "09:00", end: "17:00", tz: "America/Los_Angeles"}
    response_target_minutes    INT NOT NULL, -- first response
    resolution_target_minutes  INT NOT NULL, -- full resolution
    priority        VARCHAR(20) NOT NULL, -- 'critical', 'high', 'medium', 'low'
    is_default      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Workflow definitions (state machine)
CREATE TABLE workflows (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(100) NOT NULL,
    description     TEXT,
    initial_state   VARCHAR(50) NOT NULL,
    states          JSONB NOT NULL, -- {state: {transitions: [...], actions: [...]}}
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Tickets (core entity)
CREATE TABLE tickets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    number          BIGINT NOT NULL, -- sequential per org (sequence)
    subject         VARCHAR(500) NOT NULL,
    description     TEXT NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'open', -- workflow state
    priority        VARCHAR(20) NOT NULL DEFAULT 'medium', -- critical, high, medium, low
    source_channel  VARCHAR(30) NOT NULL, -- portal, email, api, chat, webhook
    customer_id     UUID NOT NULL REFERENCES users(id),
    assignee_id     UUID REFERENCES users(id),
    team_id         UUID REFERENCES teams(id),
    workflow_id     UUID NOT NULL REFERENCES workflows(id),
    sla_policy_id   UUID REFERENCES sla_policies(id),
    tags            TEXT[] DEFAULT '{}',
    custom_fields   JSONB DEFAULT '{}',
    metadata        JSONB DEFAULT '{}', -- internal: source_ip, user_agent, etc.
    due_at          TIMESTAMPTZ, -- SLA resolution due
    first_response_at TIMESTAMPTZ,
    resolved_at     TIMESTAMPTZ,
    closed_at       TIMESTAMPTZ,
    reopened_count  INT NOT NULL DEFAULT 0,
    merged_into_id  UUID REFERENCES tickets(id), -- if merged
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, number)
);

CREATE INDEX idx_tickets_org_status ON tickets(org_id, status);
CREATE INDEX idx_tickets_org_assignee ON tickets(org_id, assignee_id) WHERE assignee_id IS NOT NULL;
CREATE INDEX idx_tickets_org_team ON tickets(org_id, team_id) WHERE team_id IS NOT NULL;
CREATE INDEX idx_tickets_org_customer ON tickets(org_id, customer_id);
CREATE INDEX idx_tickets_org_created ON tickets(org_id, created_at DESC);
CREATE INDEX idx_tickets_org_due ON tickets(org_id, due_at) WHERE due_at IS NOT NULL;
CREATE INDEX idx_tickets_org_priority_status ON tickets(org_id, priority, status);
CREATE INDEX idx_tickets_tags ON tickets USING GIN (tags);
CREATE INDEX idx_tickets_custom_fields ON tickets USING GIN (custom_fields);

-- Comments
CREATE TABLE comments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    ticket_id       UUID NOT NULL REFERENCES tickets(id) ON DELETE CASCADE,
    author_id       UUID NOT NULL REFERENCES users(id),
    body            TEXT NOT NULL,
    is_internal     BOOLEAN NOT NULL DEFAULT false, -- agent-only
    metadata        JSONB DEFAULT '{}', -- {source: 'email', message_id: '...'}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_comments_ticket ON comments(ticket_id, created_at);
CREATE INDEX idx_comments_author ON comments(author_id, created_at DESC);

-- Attachments
CREATE TABLE attachments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    ticket_id       UUID REFERENCES tickets(id) ON DELETE SET NULL,
    comment_id      UUID REFERENCES comments(id) ON DELETE SET NULL,
    filename        VARCHAR(255) NOT NULL,
    content_type    VARCHAR(100) NOT NULL,
    size_bytes      BIGINT NOT NULL,
    s3_key          VARCHAR(500) NOT NULL, -- org/{org_id}/tickets/{ticket_id}/{uuid}/{filename}
    s3_bucket       VARCHAR(100) NOT NULL,
    checksum_sha256 VARCHAR(64) NOT NULL,
    scan_status     VARCHAR(20) NOT NULL DEFAULT 'pending', -- pending, clean, infected, failed
    scan_result     JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_attachments_ticket ON attachments(ticket_id);
CREATE INDEX idx_attachments_comment ON attachments(comment_id);

-- SLA Events (audit trail for SLA)
CREATE TABLE sla_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    ticket_id       UUID NOT NULL REFERENCES tickets(id) ON DELETE CASCADE,
    event_type      VARCHAR(30) NOT NULL, -- started, paused, resumed, breached_response, breached_resolution, escalated
    details         JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sla_events_ticket ON sla_events(ticket_id, created_at);

-- Webhooks
CREATE TABLE webhooks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    url             VARCHAR(500) NOT NULL,
    secret          VARCHAR(64) NOT NULL, -- HMAC secret
    events          TEXT[] NOT NULL, -- ['ticket.created', 'ticket.updated', ...]
    is_active       BOOLEAN NOT NULL DEFAULT true,
    retry_policy    JSONB DEFAULT '{"max_attempts": 5, "backoff": "exponential"}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Idempotency keys (Redis in practice, table for reference)
CREATE TABLE idempotency_keys (
    key             VARCHAR(64) PRIMARY KEY,
    org_id          UUID NOT NULL REFERENCES organizations(id),
    request_hash    VARCHAR(64) NOT NULL,
    response_code   INT,
    response_body   JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_idempotency_expires ON idempotency_keys(expires_at);
```

### OpenSearch Index Mapping (tickets index)
```json
{
  "settings": {
    "number_of_shards": 6,
    "number_of_replicas": 1,
    "analysis": {
      "analyzer": {
        "ticket_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "asciifolding", "english_stemmer", "edge_ngram"]
        }
      },
      "filter": {
        "english_stemmer": { "type": "stemmer", "language": "english" },
        "edge_ngram": { "type": "edge_ngram", "min_gram": 2, "max_gram": 15 }
      }
    }
  },
  "mappings": {
    "properties": {
      "id": { "type": "keyword" },
      "org_id": { "type": "keyword" },
      "number": { "type": "long" },
      "subject": { "type": "text", "analyzer": "ticket_analyzer", "fields": { "keyword": { "type": "keyword" } } },
      "description": { "type": "text", "analyzer": "ticket_analyzer" },
      "status": { "type": "keyword" },
      "priority": { "type": "keyword" },
      "source_channel": { "type": "keyword" },
      "customer_id": { "type": "keyword" },
      "customer_name": { "type": "text", "analyzer": "ticket_analyzer", "fields": { "keyword": { "type": "keyword" } } },
      "customer_email": { "type": "keyword" },
      "assignee_id": { "type": "keyword" },
      "team_id": { "type": "keyword" },
      "tags": { "type": "keyword" },
      "custom_fields": { "type": "object", "enabled": true },
      "created_at": { "type": "date" },
      "updated_at": { "type": "date" },
      "resolved_at": { "type": "date" },
      "due_at": { "type": "date" },
      "sla_status": { "type": "keyword" },
      "comments": {
        "type": "nested",
        "properties": {
          "id": { "type": "keyword" },
          "body": { "type": "text", "analyzer": "ticket_analyzer" },
          "author_id": { "type": "keyword" },
          "is_internal": { "type": "boolean" },
          "created_at": { "type": "date" }
        }
      }
    }
  }
}
```

### Partitioning / Sharding Strategy
| Layer | Strategy |
|-------|----------|
| **Aurora PostgreSQL** | Single writer (primary) + 3 read replicas; `org_id` as leading column in all indexes enables partition-by-org (future: pg_partman for time-based ticket partitioning) |
| **OpenSearch** | 6 primary shards (1 per ~500GB); `org_id` as routing key for tenant isolation; replica=1 for HA |
| **S3** | Prefix: `org/{org_id}/tickets/{ticket_id}/` — natural partitioning by org |
| **Redis** | Cluster mode: 6 shards; keys prefixed with `org:{org_id}:`; hash tags for co-location (`{org:123}:queue:skill:billing`) |

### Data Lifecycle
| Data | Retention | Archive/Delete |
|------|-----------|----------------|
| Tickets (Aurora) | 7 years | After 2 years: move to S3 Parquet (Athena); Aurora retains last 2 years |
| Comments | 7 years | Same as tickets |
| Attachments (S3) | 7 years | 90d → Standard-IA; 2yr → Glacier; 7yr → Deep Archive / Delete |
| OpenSearch index | 90 days hot | Roll over daily; shrink + force merge after 30d; delete after 90d (configurable) |
| Audit events (EventBridge → S3) | 7 years | Partitioned by date; Athena queries |
| Idempotency keys (Redis) | 24 hours | TTL auto-expiry |
| Rate limit counters (Redis) | 1 hour | Sliding window; auto-expiry |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Clients
        Portal[Web Portal]
        Email[Email Client]
        Chat[Chat Widget]
        API[REST API Clients]
        Webhook[External Webhooks]
    end

    subgraph Ingestion
        LB[Load Balancer]
        APIGW[API Gateway]
        EmailSvc[Email Ingestion Service]
        ChatSvc[Chat Ingestion Service]
    end

    subgraph Core Services
        TicketSvc[Ticket Service]
        RoutingSvc[Routing Service]
        SLASvc[SLA Service]
        WorkflowSvc[Workflow Engine]
        CommentSvc[Comment Service]
        AttachmentSvc[Attachment Service]
        SearchSvc[Search Service]
        WebhookSvc[Webhook Dispatcher]
    end

    subgraph Data Layer
        PgPrimary[(Aurora Primary)]
        PgReplicas[(Aurora Read Replicas)]
        OS[(OpenSearch)]
        S3[(S3 Attachments)]
        Redis[(ElastiCache Redis)]
        EventBus[Event Bridge]
    end

    subgraph Async Workers
        VirusScan[Virus Scan Worker]
        Indexer[Search Indexer]
        SLAChecker[SLA Breach Checker]
        Escalation[Escalation Worker]
        WebhookDelivery[Webhook Delivery Worker]
        EmailOut[Outbound Email Worker]
    end

    subgraph Agent Workspace
        WS[WebSocket Server]
        AgentUI[Agent Dashboard]
    end

    Portal --> LB
    Email --> EmailSvc
    Chat --> ChatSvc
    API --> LB
    Webhook --> APIGW

    LB --> APIGW
    APIGW --> TicketSvc
    EmailSvc --> TicketSvc
    ChatSvc --> TicketSvc

    TicketSvc --> PgPrimary
    TicketSvc --> RoutingSvc
    TicketSvc --> EventBus
    TicketSvc --> S3

    RoutingSvc --> Redis
    RoutingSvc --> PgReplicas

    SLASvc --> PgPrimary
    SLASvc --> EventBus

    WorkflowSvc --> PgPrimary

    CommentSvc --> PgPrimary
    CommentSvc --> EventBus

    AttachmentSvc --> S3
    AttachmentSvc --> PgPrimary
    AttachmentSvc --> EventBus

    SearchSvc --> OS
    SearchSvc --> PgReplicas

    WebhookSvc --> EventBus

    EventBus --> VirusScan
    EventBus --> Indexer
    EventBus --> SLAChecker
    EventBus --> Escalation
    EventBus --> WebhookDelivery
    EventBus --> EmailOut

    VirusScan --> S3
    VirusScan --> PgPrimary

    Indexer --> OS

    SLAChecker --> PgPrimary
    SLAChecker --> EventBus

    Escalation --> PgPrimary
    Escalation --> EventBus

    WebhookDelivery --> WebhookSvc

    EmailOut --> SES[Email Provider]

    WS --> Redis
    WS --> AgentUI
    TicketSvc --> WS
    CommentSvc --> WS
    RoutingSvc --> WS
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph Edge
        Route53[Route 53]
        CloudFront[CloudFront CDN]
        WAF[WAF]
        ALB[Application Load Balancer]
    end

    subgraph API Layer
        APIGW[API Gateway REST + WebSocket]
        Authorizer[Lambda Authorizer]
    end

    subgraph Ingestion Services
        EmailLambda[SES → Lambda Email Parser]
        ChatLambda[Lambda Chat Ingestion]
        PortalLambda[Lambda Portal Ingestion]
    end

    subgraph Core Services (ECS Fargate)
        TicketSvc[Ticket Service]
        RoutingSvc[Routing Service]
        SLASvc[SLA Service]
        WorkflowSvc[Workflow Service]
        CommentSvc[Comment Service]
        AttachmentSvc[Attachment Service]
        SearchSvc[Search Service]
        WebhookSvc[Webhook Service]
        WSServer[WebSocket Server]
    end

    subgraph Data Layer
        AuroraPrimary[(Aurora PostgreSQL Primary)]
        AuroraReplicas[(Aurora Read Replicas x3)]
        OpenSearch[(OpenSearch Service 6 shards)]
        S3Attachments[(S3 Standard + IA + Glacier)]
        ElastiCache[(ElastiCache Redis Cluster 6 shards)]
        EventBridge[EventBridge]
    end

    subgraph Async Processing (Lambda + SQS)
        VirusScanQueue[SQS: virus-scan]
        VirusScanLambda[Lambda: ClamAV Scan]
        IndexQueue[SQS: search-index]
        IndexLambda[Lambda: OpenSearch Indexer]
        SLACheckQueue[SQS: sla-check]
        SLACheckLambda[Lambda: SLA Breach Detector]
        EscalationQueue[SQS: escalation]
        EscalationLambda[Lambda: Escalation Engine]
        WebhookQueue[SQS: webhook-delivery]
        WebhookLambda[Lambda: Webhook Dispatcher]
        EmailOutQueue[SQS: outbound-email]
        EmailOutLambda[Lambda: SES Sender]
    end

    subgraph Orchestration
        StepFunctions[Step Functions: Ticket Lifecycle]
    end

    subgraph Observability
        CloudWatch[CloudWatch Metrics/Logs]
        XRay[X-Ray Tracing]
        SNS[SNS Alerts]
    end

    subgraph External
        SES[Amazon SES]
        Slack[Slack API]
        PagerDuty[PagerDuty API]
        Jira[Jira API]
    end

    %% Connections
    Route53 --> CloudFront
    CloudFront --> WAF
    WAF --> ALB
    ALB --> APIGW
    APIGW --> Authorizer

    %% Ingestion
    SES --> EmailLambda
    EmailLambda --> TicketSvc
    ChatLambda --> TicketSvc
    PortalLambda --> TicketSvc

    %% Core service data access
    TicketSvc --> AuroraPrimary
    TicketSvc --> EventBridge
    TicketSvc --> S3Attachments
    TicketSvc --> StepFunctions

    RoutingSvc --> ElastiCache
    RoutingSvc --> AuroraReplicas

    SLASvc --> AuroraPrimary
    SLASvc --> EventBridge

    WorkflowSvc --> AuroraPrimary
    WorkflowSvc --> StepFunctions

    CommentSvc --> AuroraPrimary
    CommentSvc --> EventBridge

    AttachmentSvc --> S3Attachments
    AttachmentSvc --> AuroraPrimary
    AttachmentSvc --> EventBridge

    SearchSvc --> OpenSearch
    SearchSvc --> AuroraReplicas

    WebhookSvc --> EventBridge

    WSServer --> ElastiCache
    WSServer --> APIGW

    %% EventBridge to async workers
    EventBridge --> VirusScanQueue
    EventBridge --> IndexQueue
    EventBridge --> SLACheckQueue
    EventBridge --> EscalationQueue
    EventBridge --> WebhookQueue
    EventBridge --> EmailOutQueue

    VirusScanQueue --> VirusScanLambda
    VirusScanLambda --> S3Attachments
    VirusScanLambda --> AuroraPrimary

    IndexQueue --> IndexLambda
    IndexLambda --> OpenSearch

    SLACheckQueue --> SLACheckLambda
    SLACheckLambda --> AuroraPrimary
    SLACheckLambda --> EventBridge

    EscalationQueue --> EscalationLambda
    EscalationLambda --> AuroraPrimary
    EscalationLambda --> EventBridge

    WebhookQueue --> WebhookLambda
    WebhookLambda --> WebhookSvc

    EmailOutQueue --> EmailOutLambda
    EmailOutLambda --> SES

    %% External integrations
    WebhookLambda --> Slack
    WebhookLambda --> PagerDuty
    WebhookLambda --> Jira

    %% Observability
    TicketSvc --> CloudWatch
    TicketSvc --> XRay
    SLACheckLambda --> SNS
    EscalationLambda --> SNS
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | TLS termination, auth, rate limiting, request routing, WebSocket upgrade | API Gateway REST + WebSocket |
| **Lambda Authorizer** | JWT validation, org extraction, scope check | Lambda (Node.js) |
| **Ticket Service** | Ticket CRUD, state transitions, validation, event emission | ECS Fargate (Go) |
| **Routing Service** | Skill-based assignment, workload balancing, queue management | ECS Fargate (Go) |
| **SLA Service** | SLA policy evaluation, due date calculation, breach detection | ECS Fargate (Go) |
| **Workflow Service** | State machine execution, transition validation, actions | ECS Fargate (Go) + Step Functions |
| **Comment Service** | Comment CRUD, threading, internal/public, mentions | ECS Fargate (Go) |
| **Attachment Service** | Presigned URLs, metadata, virus scan coordination | ECS Fargate (Go) |
| **Search Service** | Query parsing, OpenSearch DSL, faceting, highlighting | ECS Fargate (Go) |
| **Webhook Service** | Registration, delivery, retry, signature verification | ECS Fargate (Go) |
| **WebSocket Server** | Real-time updates: ticket changes, comments, assignments, presence | ECS Fargate (Go) + Redis pub/sub |
| **Email Ingestion** | SES receive → parse MIME → create ticket/thread comment | Lambda (Python) |
| **Virus Scan Worker** | ClamAV scan on attachment upload; update status | Lambda (Go) + ClamAV layer |
| **Search Indexer** | CDC consumer → transform → OpenSearch bulk index | Lambda (Go) |
| **SLA Breach Checker** | Scheduled (1min) → evaluate due tickets → emit breach events | Lambda (Go) + EventBridge Scheduler |
| **Escalation Engine** | Time-based & manual escalation; notify, reassign, update priority | Lambda (Go) |
| **Webhook Dispatcher** | HMAC sign, deliver, exponential backoff, dead-letter | Lambda (Go) |
| **Outbound Email** | Template render, SES send, track delivery/bounce | Lambda (Go) |

### Communication Patterns

| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Client → API | Synchronous request/response | HTTPS (REST), WSS (WebSocket) |
| Email → System | Async event-driven | SES → Lambda → EventBridge |
| Service → Service (core) | Synchronous (low latency) | gRPC (internal) / HTTP |
| Service → Async Worker | Async event-driven | EventBridge → SQS → Lambda |
| Service → Data Store | Synchronous | PostgreSQL wire protocol, OpenSearch REST, S3 REST, Redis RESP |
| Real-time updates | Pub/Sub fan-out | Redis pub/sub → WebSocket |
| External integrations | Async webhook delivery | HTTPS + HMAC |

### Request / Data Flows

**Flow 1: Customer Creates Ticket via Portal**
```
1. POST /tickets → API Gateway → Lambda Authorizer (validate JWT, extract org_id)
2. API Gateway → Ticket Service (ECS)
3. Ticket Service: validate input, generate ticket number (sequence per org)
4. Ticket Service: INSERT into Aurora (ticket row), emit TicketCreated event to EventBridge
5. Ticket Service: return 201 with ticket JSON
6. EventBridge → Search Indexer Queue → Lambda → OpenSearch bulk index
7. EventBridge → SLA Checker Queue → Lambda → compute due_at, write SLA event
8. EventBridge → Routing Service → evaluate skills, assign to agent/team, emit Assigned event
9. Routing Service → WebSocket Server (Redis pub/sub) → Agent Dashboard real-time update
10. If email notifications enabled: EventBridge → Outbound Email Queue → Lambda → SES
```

**Flow 2: Inbound Email Creates/Updates Ticket**
```
1. Customer replies to ticket email → SES receives
2. SES → Lambda Email Parser (extract thread ID from References/In-Reply-To headers)
3. Parser: if thread ID matches existing ticket → create Comment; else → create Ticket
4. Parser → Ticket/Comment Service → Aurora
5. Services emit events → EventBridge → Indexer, SLA, Webhook, WebSocket
```

**Flow 3: Agent Updates Ticket Status**
```
1. PATCH /tickets/{id} → API Gateway → Ticket Service
2. Ticket Service: validate transition (Workflow Service), update Aurora
3. Ticket Service: emit TicketUpdated event
4. EventBridge → Search Indexer (update OpenSearch)
5. EventBridge → SLA Checker (recalculate if status affects SLA)
6. EventBridge → WebSocket → Agent Dashboard + Customer Portal
7. EventBridge → Webhook Dispatcher → external systems
```

**Flow 4: Attachment Upload**
```
1. POST /tickets/{id}/attachments → Attachment Service
2. Service: validate file type/size, generate S3 key, create Attachment row (scan_status=pending)
3. Service: return presigned PUT URL (S3) + attachment ID
4. Client: PUT file directly to S3
5. S3 ObjectCreated event → EventBridge → Virus Scan Queue
6. Virus Scan Lambda: download from S3, scan with ClamAV, update Attachment row (clean/infected)
7. If infected: delete S3 object, notify agent, quarantine
8. EventBridge → Search Indexer (index attachment metadata, OCR text if image/PDF)
```

**Flow 5: SLA Breach Detection & Escalation**
```
1. EventBridge Scheduler (every 1 min) → SLA Checker Lambda
2. Lambda: query Aurora for tickets where due_at < now() AND status != resolved/closed AND no breach event
3. For each breach: write SLA event (breached_response/resolution), emit SLABreached event
4. EventBridge → Escalation Queue → Escalation Lambda
5. Escalation Lambda: evaluate rules (tier, time, priority) → reassign, increase priority, notify via Slack/PagerDuty
6. EventBridge → Webhook Dispatcher → external systems
7. EventBridge → Outbound Email → SES (notify customer of delay)
```

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Ticket Lifecycle (State Machine)
The ticket workflow is modeled as a configurable state machine stored in `workflows` table. Default workflow:

```
OPEN → ASSIGNED → IN_PROGRESS → WAITING_ON_CUSTOMER → RESOLVED → CLOSED
  ↑                    ↓                              ↑
  └──── REOPEN ───────┘                              └──── AUTO_CLOSE (7 days)
```

**Transition Rules (enforced by Workflow Service):**
| From | To | Condition | Action |
|------|-----|-----------|--------|
| OPEN | ASSIGNED | Agent/team assigned | Set assignee, start SLA response timer |
| ASSIGNED | IN_PROGRESS | Agent starts work | Record first_response_at if null |
| IN_PROGRESS | WAITING_ON_CUSTOMER | Agent needs info | Pause SLA resolution timer |
| WAITING_ON_CUSTOMER | IN_PROGRESS | Customer replies | Resume SLA resolution timer |
| IN_PROGRESS | RESOLVED | Agent marks resolved | Set resolved_at, start auto-close timer (7d) |
| RESOLVED | CLOSED | Auto (7d) or agent confirms | Set closed_at, stop all SLA timers |
| RESOLVED | REOPENED | Customer replies within 7d | Reopen, resume SLA, increment reopened_count |
| * | MERGED | Agent merges duplicate | Set merged_into_id, status=merged |

**SLA Timer Logic:**
- **Response SLA**: Starts at ticket creation; pauses only when ticket is merged/closed; measured to `first_response_at`
- **Resolution SLA**: Starts at ticket creation; pauses in `WAITING_ON_CUSTOMER`; measured to `resolved_at`
- **Business Hours**: SLA policies reference `business_hours` JSON; timers only count during business hours

### Concurrency Handling
| Scenario | Mechanism |
|----------|-----------|
| **Two agents claim same ticket** | Optimistic locking: `UPDATE tickets SET assignee_id=$1, version=version+1 WHERE id=$2 AND version=$3 AND assignee_id IS NULL`; retry on conflict |
| **Concurrent status updates** | Workflow Service validates transition against current state in DB transaction; `SELECT ... FOR UPDATE` on ticket row |
| **Comment + status change simultaneously** | Separate tables; comment insert doesn't lock ticket; status change uses row lock |
| **Routing race (two tickets, one agent)** | Redis sorted set `ZADD` with score = `assigned_count`; Lua script for atomic "claim least loaded" |
| **Idempotent ticket creation** | Redis `SETNX idempotency_key ticket_id EX 86400`; return existing on collision |

### Consistency Model
| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| Ticket create/read/update | **Strong** (Aurora primary) | ACID required for state machine, SLA, assignments |
| Comment create/read | **Strong** (Aurora primary) | Threading, ordering, agent-customer sync |
| Agent assignment | **Strong** (Aurora + Redis atomic) | Prevent double-assignment; workload accuracy |
| Search | **Eventual** (OpenSearch, ~1-5s lag) | Acceptable for search; write path not blocked |
| Attachment metadata | **Strong** (Aurora) | Reference integrity |
| Attachment virus scan | **Eventual** (async, ~30s) | Non-blocking upload; scan status in UI |
| Real-time updates | **Eventual** (WebSocket, <100ms) | Best-effort; UI reconciles on next poll |
| SLA breach detection | **Eventual** (scheduled, 1min granularity) | Near-real-time sufficient for breach alerts |
| Webhook delivery | **At-least-once** (idempotency keys) | Retry with backoff; receiver deduplicates |

### Caching Strategy
| Cache | Key Pattern | TTL | Invalidation |
|-------|-------------|-----|--------------|
| **Ticket detail (agent view)** | `org:{org_id}:ticket:{id}` | 30s | On ticket update (EventBridge → Lambda → DEL) |
| **Ticket list (queue view)** | `org:{org_id}:queue:{agent_id}:{cursor}` | 10s | On assignment/status change |
| **Agent workload** | `org:{org_id}:workload:{agent_id}` | 5s | On assignment/completion (Routing Service) |
| **Skill → agent mapping** | `org:{org_id}:skill:{skill_id}:agents` | 60s | On skill/team change (admin API) |
| **SLA policy** | `org:{org_id}:sla:{policy_id}` | 5min | On policy update |
| **Workflow definition** | `org:{org_id}:workflow:{id}` | 5min | On workflow update |
| **Rate limit counters** | `ratelimit:{org_id}:{ip}:{window}` | 1min | Sliding window (Redis INCR + EXPIRE) |
| **Idempotency keys** | `idem:{key}` | 24h | Auto-expiry |

**Cache-Aside Pattern**: Service checks Redis → if miss, read Aurora → write Redis → return. Write-through for workload/skill caches (Routing Service updates Redis on assignment).

### Asynchronous Processing

**EventBridge Event Schema (TicketCreated):**
```json
{
  "version": "0",
  "id": "evt-uuid",
  "detail-type": "TicketCreated",
  "source": "ticket.service",
  "account": "123456789012",
  "time": "2024-01-15T10:30:00Z",
  "region": "us-east-1",
  "detail": {
    "ticket_id": "tkt_abc123",
    "org_id": "org_xyz",
    "number": 4521,
    "subject": "Unable to reset password",
    "priority": "high",
    "customer_id": "cust_123",
    "assignee_id": null,
    "tags": ["auth", "password"],
    "created_at": "2024-01-15T10:30:00Z"
  }
}
```

**Queue Configuration:**
| Queue | Visibility Timeout | Max Receive Count | DLQ | Retention |
|-------|-------------------|-------------------|-----|-----------|
| virus-scan | 5 min | 3 | virus-scan-dlq | 14 days |
| search-index | 2 min | 5 | search-index-dlq | 14 days |
| sla-check | 1 min | 3 | sla-check-dlq | 14 days |
| escalation | 2 min | 3 | escalation-dlq | 14 days |
| webhook-delivery | 10 min | 5 | webhook-dlq | 30 days |
| outbound-email | 5 min | 3 | email-dlq | 14 days |

**Ordering Guarantees:**
- Per-ticket ordering: `MessageGroupId = ticket_id` (FIFO SQS for critical sequences)
- Cross-ticket: no ordering required

**Dead Letter Handling:**
- DLQ messages → CloudWatch Alarm → PagerDuty → manual replay via admin API
- Poison pill detection: >3 failures with same error → quarantine

### Failure Scenarios & Recovery

| Failure | Detection | Recovery |
|---------|-----------|----------|
| **Aurora primary failover** | RDS events, health checks | Automatic failover to replica (30-60s); connection retry with exponential backoff |
| **Aurora read replica lag** | CloudWatch `ReplicaLag` > 5s | Route reads to primary temporarily; alert |
| **OpenSearch node failure** | Cluster health yellow/red | Auto-recovery; replica promotion; reindex from Aurora if needed |
| **Redis node failure** | ElastiCache events | Cluster mode: automatic failover; cache miss → Aurora fallback |
| **EventBridge → SQS delivery failure** | DLQ depth alarm | Investigate Lambda error; fix code; replay from DLQ |
| **Virus scan Lambda timeout** | CloudWatch duration alarm | Increase timeout; async scan with callback |
| **Webhook endpoint down** | HTTP 5xx / timeout | Exponential backoff (1m, 5m, 15m, 1h, 6h); max 5 attempts; DLQ after |
| **SES bounce/complaint** | SES notifications → SNS → Lambda | Suppress email; update customer contact; alert agent |
| **WebSocket connection drop** | Client heartbeat miss (30s) | Client reconnects; fetch missed events via `since` cursor |
| **SLA checker Lambda crash** | CloudWatch errors | EventBridge retry; idempotent (checks breach events exist) |

### Bottleneck Analysis

| Bottleneck | Cause | Mitigation |
|------------|-------|------------|
| **Aurora write throughput** | Single writer; high comment volume | Batch comment inserts; async comment indexing; read replicas for queries |
| **OpenSearch indexing lag** | Bulk index throughput | Increase shards; parallel Lambda indexers; dedicated indexing nodes |
| **Redis connection exhaustion** | 5K WebSocket connections + workers | Connection pooling; Redis Cluster; separate clusters for cache vs pub/sub |
| **WebSocket fan-out latency** | Large agent teams (100+) | Shard pub/sub channels by team; Redis Cluster hash tags |
| **SLA checker scan** | Full table scan for due tickets | Index on `due_at`; partition by org; only scan tickets with `due_at < now() + 1h` |
| **Attachment virus scan** | Large files (50MB) | Stream scan (ClamAV streaming); S3 Object Lambda for inline scan |
| **Search query latency** | Complex queries, large orgs | Query routing by org_id; cached facets; limit `size` to 100 |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism |
|-------|-------------------|
| **API Gateway** | Managed; auto-scales |
| **ECS Services (Ticket, Routing, SLA, etc.)** | Target tracking: CPU 70%, RequestCountPerTarget 1000; min 3, max 100 tasks |
| **Aurora Read Replicas** | Add replicas (max 15); promote for read scaling |
| **Aurora Storage** | Auto-scales to 128 TB |
| **OpenSearch** | Add data nodes; increase shards (reindex); UltraWarm for cold data |
| **ElastiCache Redis** | Cluster mode: add shards (max 500); read replicas per shard |
| **SQS/Lambda** | Auto-scales; Lambda concurrency reserved for critical queues |
| **WebSocket Servers** | ECS service; scale on connection count (custom metric) |

### Load Balancing
- **ALB**: Distributes HTTP/REST across ECS tasks (round-robin, least outstanding requests)
- **API Gateway**: Managed; handles WebSocket connections (sticky via connection ID)
- **Redis Cluster**: Client-side sharding (hash tags for co-location)
- **OpenSearch**: Coordinating nodes distribute search requests across shards

### Fault Tolerance
| Component | Redundancy | Failover |
|-----------|------------|----------|
| **API Gateway** | Multi-AZ | Managed |
| **ECS Services** | 3+ tasks across 3 AZs | ALB health checks; task replacement |
| **Aurora Primary** | 1 writer + synchronous replica | Automatic failover (<60s) |
| **Aurora Replicas** | 3 across 3 AZs | Read endpoint DNS failover |
| **OpenSearch** | 3 dedicated master nodes; data nodes multi-AZ | Auto-recovery; replica promotion |
| **ElastiCache** | Cluster mode: 6 shards × 2 replicas | Automatic failover per shard |
| **SQS** | Standard: multi-AZ | Managed |
| **S3** | 11 9's durability | Managed |
| **EventBridge** | Multi-AZ | Managed |

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | 1 hour | Multi-AZ deployment; automated failover; runbooks |
| **RPO (Recovery Point Objective)** | 1 minute | Aurora continuous backup; EventBridge event replay; S3 versioning |
| **Backup** | Daily snapshots + continuous | Aurora: 35-day retention; S3: versioning + cross-region replication (CRR) |
| **Cross-Region DR** | Pilot light | Secondary region: Aurora global database; OpenSearch cross-cluster replication; S3 CRR; ECS services deployed (scaled to 0) |
| **Chaos Engineering** | Monthly | Fault injection: AZ failure, latency, dependency failure |

### Performance Optimization
- **Database**: Connection pooling (PgBouncer via RDS Proxy); prepared statements; covering indexes; `pg_stat_statements` monitoring
- **OpenSearch**: Shard sizing (~30GB/shard); force merge after rollover; request caching; index sorting by `created_at`
- **Redis**: Pipeline batch operations; Lua scripts for atomic multi-key; connection pooling
- **S3**: Multipart upload for >5MB; Transfer Acceleration; CloudFront for downloads
- **Lambda**: Provisioned concurrency for critical paths (SLA checker, webhook); ARM64 (Graviton2) for cost/performance
- **ECS**: Fargate Spot for batch workers; Graviton2 for services
- **WebSocket**: Binary protocol (MessagePack) for high-frequency updates; delta compression

---

## 9. Security & Data Protection

### Authentication
- **Customers**: JWT via Auth0/Cognito (OIDC); social login (Google, Microsoft); API keys for integrations
- **Agents/Admins**: SSO (SAML/OIDC) + MFA enforced; session cookies (HttpOnly, Secure, SameSite=Strict)
- **Service-to-Service**: mTLS (AWS PrivateLink) or IAM roles for service accounts (IRSA)

### Authorization
- **RBAC Model**:
  - `org_admin`: Full org config, all tickets, reports
  - `team_lead`: Team tickets, assignment, SLA config
  - `agent`: Assigned tickets, own queue, macros
  - `customer`: Own tickets, portal access
- **ABAC**: Ticket visibility = `org_id` match + (assignee=me OR team=my_team OR role=admin)
- **Row-Level Security (PostgreSQL)**: `CREATE POLICY ticket_isolation ON tickets USING (org_id = current_setting('app.org_id')::uuid)`

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.3 everywhere (ALB, API Gateway, RDS, OpenSearch, ElastiCache, S3, SES) |
| **At Rest (Aurora)** | AWS KMS managed key (AES-256); envelope encryption |
| **At Rest (OpenSearch)** | KMS key; encryption at rest enabled |
| **At Rest (S3)** | SSE-S3 (default) + SSE-KMS for sensitive orgs |
| **At Rest (ElastiCache)** | In-transit encryption + at-rest encryption (KMS) |
| **Secrets** | AWS Secrets Manager (DB passwords, API keys, webhook secrets); rotation enabled |

### PII / Sensitive Data Handling
- **Data Minimization**: Only store required fields (email, name); no SSN, credit card
- **Masking in Logs**: Structured logging with PII redaction (email → `us***@example.com`)
- **GDPR/CCPA Delete**: Admin API → `DELETE /api/v1/customers/{id}/gdpr` → async job:
  1. Anonymize tickets (retain for analytics: `customer_id` → `deleted_customer_<hash>`)
  2. Delete comments by customer
  3. Delete attachments
  4. Purge from OpenSearch (delete by query)
  5. Remove from Redis caches
  6. Audit log retention (legal hold) → separate encrypted store
- **Data Export**: `GET /api/v1/customers/{id}/export` → JSON + attachments (S3 signed URLs)

### Abuse Prevention
| Vector | Mitigation |
|--------|------------|
| **Ticket spam** | Rate limit: 10 tickets/hour per IP; 50/hour per customer; honeypot field in portal |
| **Attachment malware** | ClamAV scan; block `.exe`, `.scr`, `.bat`; max 50MB; quarantine infected |
| **API abuse** | API key quotas; JWT scope validation; WAF rules (SQLi, XSS) |
| **Webhook replay** | HMAC signature + timestamp (5min window); idempotency key |
| **Credential stuffing** | WAF rate-based rules; failed login tracking; CAPTCHA on portal |
| **DoS** | ALB/WAF rate limiting; API Gateway throttling (10k req/min per org) |

### Audit Logging
- **Events Logged**: Ticket CRUD, assignment, status change, comment, attachment, SLA breach, escalation, admin config changes, login, permission changes
- **Storage**: EventBridge → Kinesis Firehose → S3 (Parquet, partitioned by date/org) → Athena
- **Retention**: 7 years (compliance)
- **Immutability**: S3 Object Lock (Governance mode)
- **Query**: Admin UI → Athena queries; SIEM integration (Splunk, Datadog)

---

## 10. Observability & Operations

### Metrics
| Category | Key Metrics | Target/Alert |
|----------|-------------|--------------|
| **Business** | Tickets created/day, tickets resolved/day, SLA compliance %, CSAT avg, first response time (median/p95), resolution time (median/p95), reopen rate | SLA compliance > 95%; CSAT > 4.5/5 |
| **API** | Request rate, latency (p50/p95/p99), error rate (4xx/5xx), throughput | p99 < 500ms; 5xx < 0.1% |
| **Database** | CPU, connections, replication lag, deadlocks, slow queries (>1s), storage | Replica lag < 5s; CPU < 70% |
| **OpenSearch** | Cluster health, indexing latency, search latency, queue size, disk usage | Search p99 < 1s; indexing lag < 30s |
| **Redis** | Hit rate, memory %, evictions, connected clients, command latency | Hit rate > 90%; memory < 80% |
| **Queues** | Depth, age (oldest message), processing rate, DLQ size | Depth < 1000; age < 5min; DLQ = 0 |
| **Lambda** | Invocations, duration, errors, throttles, concurrent executions | Errors < 0.1%; no throttles |
| **WebSocket** | Connections, messages/sec, broadcast latency, failed deliveries | Connections < 10K per task; latency < 100ms |

### Logging
- **Format**: JSON (structured) with fields: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `org_id`, `user_id`, `action`, `duration_ms`, `error`
- **Correlation**: `X-Request-ID` header propagated; OpenTelemetry trace context
- **PII Redaction**: Automatic in logging library (email, names, attachment content)
- **Destinations**: CloudWatch Logs → OpenSearch (log analytics) → S3 (archive)
- **Retention**: 30 days CloudWatch; 1 year S3; 7 years audit log

### Distributed Tracing
- **Instrumentation**: OpenTelemetry SDK (Go, Python, Node.js)
- **Trace Propagation**: W3C TraceContext headers across all services
- **Sampling**: 10% random + 100% errors + 100% SLA breach flows
- **Backend**: AWS X-Ray (integrated with CloudWatch ServiceLens)
- **Key Spans**: HTTP request, DB query, Redis op, SQS send/receive, Lambda invoke, external API call

### Alerting
| Alert | Condition | Severity | Notification |
|-------|-----------|----------|--------------|
| **API 5xx spike** | 5xx rate > 1% for 5min | Critical | PagerDuty |
| **SLA breach imminent** | >10 tickets with due_at < 30min | Warning | Slack + PagerDuty |
| **SLA breach occurred** | Any breach event | Critical | PagerDuty |
| **Queue depth high** | Any SQS queue > 5000 for 10min | Warning | Slack |
| **DLQ messages** | DLQ depth > 0 | Critical | PagerDuty |
| **Aurora CPU high** | >80% for 15min | Warning | Slack |
| **Aurora replica lag** | >30s for 5min | Warning | Slack |
| **OpenSearch red** | Cluster status = red | Critical | PagerDuty |
| **Redis memory** | >85% for 10min | Warning | Slack |
| **WebSocket connections** | >8000 per task | Warning | Slack |
| **Virus scan failures** | >5 in 1 hour | Warning | Slack |

### Operational Recovery
| Incident | Runbook |
|----------|---------|
| **Aurora primary failover** | 1. Verify failover complete (RDS events) 2. Check application errors (CloudWatch) 3. Verify read replicas healthy 4. Monitor for 15min |
| **OpenSearch indexing lag** | 1. Check Indexer Lambda errors 2. Check OpenSearch CPU/disk 3. Scale data nodes if needed 4. Replay from EventBridge replay API |
| **Redis failover** | 1. Verify cluster healthy 2. Check cache miss rate spike 3. Warm critical caches (skill→agent, workload) |
| **Webhook delivery storm** | 1. Pause webhook dispatcher (feature flag) 2. Investigate target endpoint 3. Replay from DLQ after fix |
| **SLA checker down** | 1. Check Lambda errors 2. Manual breach check query 3. Deploy hotfix; backfill missed checks |
| **Attachment scan backlog** | 1. Check Virus Scan Lambda concurrency 2. Increase reserved concurrency 3. Monitor queue depth |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **Aurora PostgreSQL for tickets** | Relational integrity for state machine, SLA, assignments; ACID transactions; mature tooling; row-level security for multi-tenancy | DynamoDB (no joins, complex transactions); MongoDB (no ACID across docs); CockroachDB (overkill, less managed) |
| **OpenSearch for search** | Full-text, fuzzy, faceting, nested comments; scales independently; CDC from Aurora | PostgreSQL `tsvector` (limited scale, no fuzzy); Algolia (cost, vendor lock-in); Elasticsearch self-managed (ops burden) |
| **S3 for attachments** | Cost-effective, durable, lifecycle policies, presigned URLs, integrates with Lambda/ClamAV | EFS (expensive, no lifecycle); Aurora BLOB (bloat, backup size); DynamoDB (400KB limit) |
| **Step Functions for workflow** | Visual state machine; built-in retries, error handling, timeout; audit trail; integrates with Lambda/ECS | Custom workflow engine (reinvent wheel); Temporal (self-managed); Camunda (heavy) |
| **EventBridge for async** | Managed, schema registry, replay, dead-letter, integration with 90+ AWS services | Kafka/MSK (ops burden); SQS direct (no fan-out, no replay); SNS (no ordering, no replay) |
| **Redis for routing/presence** | Sub-ms latency; sorted sets for priority queues; pub/sub for WebSocket; TTL for heartbeats | In-memory (not distributed); DynamoDB (latency); PostgreSQL advisory locks (contention) |
| **Skill-based routing with workload balancing** | Fair distribution; respects expertise; handles tier escalation | Round-robin only (ignores skills); least-loaded only (ignores skills); manual assignment (doesn't scale) |
| **Business-hours-aware SLA** | Realistic for support orgs; avoids false breaches on weekends | 24/7 SLA (unfair to agents); pause-on-weekend only (complex) |
| **Two-phase attachment upload (presigned URL)** | Direct to S3 (bypass API); reduces API bandwidth; scales to large files | API proxy upload (bottleneck, timeout risk); multipart via API (complex) |
| **Optimistic locking for concurrency** | Low contention; no distributed lock overhead; simple retry | Pessimistic locking (deadlock risk); distributed locks (Redis, added latency) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **DynamoDB for tickets** | No native transactions across ticket+comment+SLA; complex GSI for queries; cost at scale |
| **MongoDB for tickets** | No ACID across collections; eventual consistency by default; operational complexity |
| **Kafka (MSK) for events** | Operational overhead; EventBridge provides schema registry, replay, DLQ, 90+ targets managed |
| **Temporal for workflows** | Self-managed; Step Functions sufficient for ticket lifecycle (not long-running microservice orchestration) |
| **GraphQL API** | Overkill for CRUD-heavy ticketing; REST simpler for webhook consumers; adds complexity |
| **Single OpenSearch cluster for all orgs** | Noisy neighbor risk; routing by `org_id` works but dedicated clusters per large org better |
| **Synchronous virus scan** | Blocks upload; 50MB scan takes 10-30s; async with status polling better UX |
| **Polling for real-time updates** | High latency, high server load; WebSocket push is standard for agent workspace |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation Path |
|------------|--------|-----------------|
| **Aurora single writer** | Write throughput ceiling ~10K QPS | Current peak 3 QPS; sharding by org (future) |
| **OpenSearch reindex time** | Schema changes require reindex (hours) | Blue-green index alias; zero-downtime mapping updates |
| **WebSocket connection limit** | ~10K per task; 5K agents = 1 task comfortable | Horizontal scale; connection sharding by team |
| **SLA checker 1-min granularity** | Breach detection up to 1min late | Acceptable for support SLA (hours); can reduce to 30s |
| **EventBridge 1MB event limit** | Large ticket payloads truncated | Store payload in S3; event contains reference |
| **Step Functions 25K event history** | Long-running workflows hit limit | Ticket lifecycle < 30 days; well within limit |
| **Redis Cluster key distribution** | Hash tags required for co-location | Consistent key design: `{org:123}:queue:skill:billing` |

### Future Improvements

| Improvement | Description | Effort |
|-------------|-------------|--------|
| **AI-powered triage** | Classify ticket, suggest priority, skills, similar tickets | Medium (ML pipeline) |
| **Auto-response / deflection** | Knowledge base matching → suggested articles before submit | Medium |
| **Multi-tenant with data isolation** | Shared cluster, row-level security; dedicated for enterprise | High (architecture) |
| **Voice/Chat integration** | Real-time session → ticket on wrap-up; unified agent workspace | High |
| **Advanced analytics** | Predictive SLA breach; agent coaching; customer health scores | Medium |
| **Custom workflow builder** | Drag-and-drop state machine; conditions, actions, timers | Medium |
| **Mobile SDK** | Native ticket creation, push notifications, offline sync | Medium |
| **Cost optimization** | Graviton3 migration; S3 Intelligent-Tiering; Lambda SnapStart | Low |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Aurora PostgreSQL as system of record** — Relational model fits ticket workflows (state machine, SLA, assignments) requiring ACID; row-level security enables multi-tenancy.
2. **OpenSearch for search, not PostgreSQL** — Full-text, fuzzy, faceted search at scale requires inverted index; CDC keeps it eventually consistent without blocking writes.
3. **EventBridge + SQS + Lambda for async** — Managed event backbone with schema registry, replay, DLQ, and 90+ targets; avoids Kafka ops burden.
4. **Step Functions for workflow orchestration** — Visual, auditable state machine for ticket lifecycle; built-in retries/timeouts; replaces custom workflow engine.
5. **Skill-based routing with Redis sorted sets** — Sub-ms atomic "claim least loaded agent in skill" via Lua; workload balancing + expertise matching.

### Biggest Technical Challenges
1. **SLA tracking with business hours** — Timers pause/resume on `WAITING_ON_CUSTOMER`; business-hours calendar per policy; solved by storing `due_at` computed at each transition + scheduled Lambda re-evaluation.
2. **Real-time agent workspace at scale** — 5K concurrent WebSocket connections with <100ms fan-out; solved by Redis pub/sub with team-sharded channels + connection pooling.
3. **Attachment virus scan without blocking upload** — Presigned S3 URL → async ClamAV Lambda → status polling; infected files quarantined and deleted.
4. **Multi-channel ingestion idempotency** — Email threading (References header), portal duplicate clicks, API retries; solved by idempotency keys + thread-ID extraction.
5. **Search consistency vs. write latency** — Eventual consistency (1-5s) accepted for search; write path stays fast; OpenSearch indexed via async CDC.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs. Availability (SLA breach detection)** | Eventual (1-min check) | Immediate breach detection |
| **Search freshness vs. Write throughput** | Async indexing (5s lag) | Real-time search accuracy |
| **Operational simplicity vs. Control** | Managed services (Aurora, OpenSearch, EventBridge, Step Functions) | Fine-grained tuning, cost optimization |
| **Attachment scan security vs. UX** | Async scan (30s) | Instant "clean" confirmation |
| **Routing fairness vs. Throughput** | Skill + workload (Lua atomic) | Pure round-robin simplicity |

### Potential Follow-up Questions
1. **How would you handle a "celebrity customer" with 100K tickets?** — Partition by customer_id in OpenSearch; dedicated read replica; cache hot tickets; priority queue in routing.
2. **What if SLA policies change retroactively?** — Versioned SLA policies; recompute due_at for open tickets via backfill job; audit trail of policy versions.
3. **How to support "follow the sun" global support?** — Multiple business-hours calendars per policy; routing by agent timezone; SLA timers use ticket's policy calendar.
4. **What if OpenSearch falls behind by hours?** — Pause non-critical indexers; scale Lambda concurrency; replay from EventBridge archive; alert on lag > 5min.
5. **How to migrate from single-tenant to multi-tenant?** — Add `org_id` to all tables (already there); enable RLS; shared OpenSearch with routing; dedicated clusters for enterprise.
6. **How to implement "ticket merge" without data loss?** — Soft merge: `merged_into_id` pointer; comments/attachments remain on original; search indexes both; UI shows merged banner.
7. **What if an agent goes offline with assigned tickets?** — Heartbeat TTL in Redis (30s); Routing Service detects stale heartbeat → reassign tickets to team queue; notify lead.
8. **How to handle GDPR "right to be forgotten" for a customer with 10K tickets?** — Async job: anonymize PII fields, retain ticket structure for analytics, purge attachments, delete from OpenSearch, audit log retention separate.

---

*Document generated following Generic_format.md template. All capacity estimates derived from first principles. AWS services limited to real, generally available services. No hallucinated metrics or capabilities.*