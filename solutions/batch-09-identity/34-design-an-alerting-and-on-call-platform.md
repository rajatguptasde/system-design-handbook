# System Design: Alerting and On-Call Platform

## 1. Problem Understanding

### Problem Statement
Design a platform that receives alerts from monitoring systems, routes them to the correct on-call engineer based on schedules and escalation policies, delivers notifications across multiple channels (SMS, voice call, push, email, Slack), and provides acknowledgment/escalation workflows with full audit trails.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| Who sends alerts? | Monitoring systems (Prometheus, Datadog, CloudWatch), custom applications, infrastructure agents |
| Who receives alerts? | On-call engineers organized in teams with rotation schedules |
| What channels? | SMS, voice call, mobile push (iOS/Android), email, Slack, Microsoft Teams, webhook |
| What is the latency target? | End-to-end alert delivery < 10 seconds (p99) from ingestion to notification dispatch |
| What scale? | 10M+ services globally, 100M alerts/day peak, 1M+ on-call users |
| Do we need multi-tenancy? | Yes, SaaS platform serving multiple organizations with data isolation |
| What about alert grouping/deduplication? | Critical — must suppress noise (flapping alerts, correlated events) |
| Do we need runbooks? | Yes, attach contextual runbooks to alerts for faster resolution |
| What compliance? | SOC2, HIPAA (for healthcare customers), GDPR — audit logs, encryption at rest/in transit |

### Scope & Assumptions
**In Scope:**
- Alert ingestion API (REST + webhook)
- On-call schedule management (daily/weekly/monthly rotations, overrides)
- Escalation policies (multi-level, time-based, conditional)
- Multi-channel notification delivery with provider abstraction
- Alert deduplication, grouping, and suppression
- Acknowledgment, snooze, and escalation workflows
- Audit logging and alert history
- Analytics (MTTA, MTTR, alert volume, on-call load)

**Out of Scope:**
- Metrics collection/storage (that's the monitoring system's job)
- Root cause analysis / automated remediation
- Incident management (postmortems, action items) — integrates with but doesn't replace
- Custom notification provider implementation (we integrate with Twilio, SendGrid, FCM, APNs, etc.)

### Actors / User Roles
| Role | Responsibilities |
|------|------------------|
| **Platform Admin** | Configure global settings, manage tenants, view system health |
| **Org Admin** | Manage teams, users, schedules, escalation policies, integrations |
| **Team Lead** | Manage team schedules, overrides, view team analytics |
| **On-Call Engineer** | Receive alerts, acknowledge, escalate, snooze, view runbooks |
| **Monitoring System** | Send alerts via API/webhook (machine actor) |
| **Notification Provider** | Twilio, SendGrid, FCM, APNs, Slack, etc. (external dependency) |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Ingest alerts via REST API and webhooks with schema validation | P0 |
| FR2 | Deduplicate alerts using configurable keys (fingerprint) with time windows | P0 |
| FR3 | Group correlated alerts (same service, same root cause) into incidents | P0 |
| FR4 | Resolve on-call engineer from schedule + escalation policy | P0 |
| FR5 | Deliver notifications via SMS, voice, push, email, Slack, webhook | P0 |
| FR6 | Support acknowledgment (ACK), snooze, manual escalation, re-assignment | P0 |
| FR7 | Automatic escalation if no ACK within configured timeout | P0 |
| FR8 | Manage on-call schedules: rotations, overrides, handoffs, time zones | P0 |
| FR9 | Manage escalation policies: levels, delays, targets (user/team/schedule) | P0 |
| FR10 | Attach runbooks (markdown/URL) to alert rules and services | P1 |
| FR11 | Alert history with full timeline (triggered, ACKed, escalated, resolved) | P0 |
| FR12 | Silence/maintenance windows (suppress alerts for known maintenance) | P1 |
| FR13 | Notification preferences per user (channels, quiet hours, contact info) | P0 |
| FR14 | Real-time alert dashboard (firing, acknowledged, resolved) | P1 |
| FR15 | Analytics: MTTA, MTTR, alert volume, on-call load, noise alerts | P1 |
| FR16 | Webhook callbacks for external incident tools (PagerDuty, Opsgenie, custom) | P1 |
| FR17 | Audit log for all config changes and alert lifecycle events | P0 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Availability** | 99.99% (52.6 min/year downtime) — alerting must work when monitoring is down |
| NFR2 | **Ingestion Latency** | p99 < 500ms from HTTP request to queue acknowledgment |
| NFR3 | **Delivery Latency** | p99 < 10s from alert ingestion to notification provider handoff |
| NFR4 | **Durability** | Zero alert loss — at-least-once delivery with idempotency |
| NFR5 | **Scalability** | Horizontal scaling to 100M alerts/day, 1M concurrent on-call users |
| NFR6 | **Consistency** | Eventual consistency for notification delivery; strong consistency for schedule/escalation config |
| NFR6 | **Multi-region** | Active-active in 3+ regions; RTO < 1 min, RPO = 0 |
| NFR7 | **Security** | Encryption at rest (AES-256), in transit (TLS 1.3), PII masking in logs |
| NFR8 | **Rate Limiting** | Per-tenant, per-integration limits to prevent noisy neighbor |
| NFR9 | **Observability** | Full distributed tracing, metrics, logging, alerting on the platform itself |

### Out of Scope
- Metrics ingestion, storage, and querying (separate monitoring system)
- Incident postmortem workflow
- Custom notification provider development
- ML-based alert correlation (rule-based only in v1)
- ChatOps integration (Slack bot commands) — v2

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Organizations (tenants) | 10,000 | SaaS target |
| Services per org (avg) | 100 | Microservices architecture |
| Total services | 1,000,000 | 10K × 100 |
| Alerts per service per day (avg) | 100 | Noisy + critical |
| **Total alerts/day** | **100,000,000** | 1M × 100 |
| Peak alerts/sec (10x avg) | **11,574** | 100M / 86,400 × 10 |
| On-call engineers | 1,000,000 | 100 per org avg |
| Notification channels per alert | 3 | SMS + push + email typical |
| **Notifications/day** | **300,000,000** | 100M × 3 |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| Alert ingestion (write) | 95% | High-volume write path |
| Schedule/escalation config (write) | 1% | Low frequency |
| Dashboard/history reads | 4% | Bursty during incidents |
| Analytics queries | <1% | Async, can use read replicas |

### Storage Estimation
| Entity | Daily Volume | Record Size | Daily Storage | Retention | Total Storage |
|--------|--------------|-------------|---------------|-----------|---------------|
| Alert Events | 100M | 2 KB | 200 GB | 90 days hot, 7 years cold | 18 TB hot + 500 TB cold (S3) |
| Notifications | 300M | 1 KB | 300 GB | 90 days hot, 7 years cold | 27 TB hot + 750 TB cold |
| Schedules/Configs | 10K writes/day | 5 KB | 50 MB | Forever | 10 GB |
| Audit Logs | 50M | 500 B | 25 GB | 7 years | 63 TB |
| **Total (Hot)** | | | **~525 GB/day** | | **~45 TB** |
| **Total (Cold/S3)** | | | | | **~1.3 PB** |

**Key Observations:**
- Write-heavy workload → optimize for append-only, partitioned by time + tenant
- Alerts and notifications are time-series → use columnar storage (ClickHouse) for analytics
- Hot data (90 days) in PostgreSQL/Aurora; cold data in S3 + Athena/ClickHouse
- Deduplication requires Redis with ~100M keys (fingerprint → alert_id), ~20 GB RAM

### Bandwidth Estimation
| Direction | Calculation | Estimate |
|-----------|-------------|----------|
| Ingress (alerts) | 11,574 alerts/s × 2 KB | ~23 MB/s (184 Mbps) |
| Egress (notifications) | 34,722 notifs/s × 1 KB | ~35 MB/s (280 Mbps) |
| Inter-service | Kafka replication (3x) | ~70 MB/s |
| **Total** | | **~130 MB/s sustained, 1.3 GB/s peak** |

---

## 4. API Design

### API Endpoints

#### Alert Ingestion
```
POST   /api/v1/alerts                    # Ingest alert (from monitoring systems)
POST   /api/v1/alerts/batch              # Batch ingest (high-throughput agents)
GET    /api/v1/alerts/{alert_id}         # Get alert details + timeline
POST   /api/v1/alerts/{alert_id}/ack     # Acknowledge alert
POST   /api/v1/alerts/{alert_id}/snooze  # Snooze alert (duration + reason)
POST   /api/v1/alerts/{alert_id}/escalate # Manual escalation
POST   /api/v1/alerts/{alert_id}/resolve  # Resolve alert
GET    /api/v1/alerts                    # List alerts (filter: status, service, time, assignee)
```

#### On-Call Schedules
```
POST   /api/v1/schedules                 # Create schedule
GET    /api/v1/schedules/{id}            # Get schedule
PUT    /api/v1/schedules/{id}            # Update schedule
DELETE /api/v1/schedules/{id}            # Delete schedule
POST   /api/v1/schedules/{id}/overrides  # Create override (vacation, swap)
GET    /api/v1/schedules/{id}/oncall     # Get current on-call (with time range)
GET    /api/v1/schedules/{id}/preview    # Preview future on-call assignments
```

#### Escalation Policies
```
POST   /api/v1/escalation-policies       # Create policy
GET    /api/v1/escalation-policies/{id}  # Get policy
PUT    /api/v1/escalation-policies/{id}  # Update policy
DELETE /api/v1/escalation-policies/{id}  # Delete policy
```

#### Teams & Users
```
POST   /api/v1/teams                     # Create team
GET    /api/v1/teams/{id}                # Get team
PUT    /api/v1/teams/{id}                # Update team
POST   /api/v1/users                     # Create user
GET    /api/v1/users/{id}                # Get user
PUT    /api/v1/users/{id}                # Update user (contact info, preferences)
GET    /api/v1/users/{id}/oncall         # Get user's upcoming shifts
```

#### Notification Channels & Providers
```
POST   /api/v1/notification-channels     # Register channel (Slack webhook, email, etc.)
GET    /api/v1/notification-channels/{id}
PUT    /api/v1/notification-channels/{id}
DELETE /api/v1/notification-channels/{id}
POST   /api/v1/notification-channels/{id}/test  # Send test notification
```

#### Analytics
```
GET    /api/v1/analytics/mtta            # Mean Time to Acknowledge
GET    /api/v1/analytics/mttr            # Mean Time to Resolve
GET    /api/v1/analytics/volume          # Alert volume trends
GET    /api/v1/analytics/oncall-load     # On-call burden per user/team
GET    /api/v1/analytics/noise           # Top noisy alerts
```

### Request / Response Examples

**Ingest Alert**
```json
POST /api/v1/alerts
{
  "source": "prometheus",
  "service": "payment-api",
  "severity": "critical",
  "summary": "Payment latency p99 > 5s",
  "description": "Payment API p99 latency exceeded 5s for 5 minutes",
  "fingerprint": "payment-api:high-latency:us-east-1",
  "labels": {
    "region": "us-east-1",
    "environment": "prod",
    "team": "payments"
  },
  "annotations": {
    "runbook_url": "https://wiki.company.com/runbooks/payment-latency",
    "dashboard_url": "https://grafana.company.com/d/payment-api"
  },
  "starts_at": "2024-01-15T10:30:00Z",
  "generator_url": "https://prometheus.company.com/alerts/123"
}
```

**Response (202 Accepted)**
```json
{
  "alert_id": "alt_01HX7K9Z3V2N4M5Q6R7S8T9W0X",
  "status": "queued",
  "dedup_key": "payment-api:high-latency:us-east-1",
  "received_at": "2024-01-15T10:30:00.123Z"
}
```

**Acknowledge Alert**
```json
POST /api/v1/alerts/alt_01HX7K9Z3V2N4M5Q6R7S8T9W0X/ack
{
  "user_id": "usr_01HX7K9Z3V2N4M5Q6R7S8T9W0Y",
  "note": "Investigating - checking database connections"
}
```

### Authentication / Authorization
- **Authentication**: JWT (RS256) issued by auth service; API keys for machine-to-machine (monitoring agents)
- **Authorization**: RBAC with roles: `org_admin`, `team_lead`, `oncall_engineer`, `viewer`
- **Resource-level**: Users can only access alerts/schedules for their teams (enforced at API gateway + service layer)

### Pagination / Filtering
- Cursor-based pagination for alert lists (`after`/`before` cursors)
- Filters: `status`, `severity`, `service`, `team`, `assignee`, `time_range`
- Default page size: 50, max: 500

### Idempotency
- **Alert ingestion**: Client provides `fingerprint` (dedup key). Server returns existing `alert_id` if duplicate within dedup window (default 6h, configurable)
- **ACK/Escalate/Resolve**: Idempotency key in header `Idempotency-Key` (UUID v4). Server stores key + result for 24h
- **Schedule/Config writes**: Natural idempotency via PUT (full replace) or conditional ETag

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| 400 | Invalid schema, missing required fields | No |
| 401 | Invalid/expired token | No (refresh token) |
| 403 | Insufficient permissions | No |
| 404 | Resource not found | No |
| 409 | Conflict (e.g., duplicate schedule name) | No |
| 422 | Business rule violation (e.g., snooze > max) | No |
| 429 | Rate limited | Yes (Retry-After header) |
| 500 | Internal error | Yes |
| 503 | Service unavailable (dependency down) | Yes |

---

## 5. Data Model & Database Design

### Core Entities

```
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│  Alert      │       │  Incident   │       │ Notification│
├─────────────┤       ├─────────────┤       ├─────────────┤
│ id (PK)     │──1:N──│ id (PK)     │──1:N──│ id (PK)     │
│ fingerprint │       │ alert_ids[] │       │ alert_id    │
│ status      │       │ status      │       │ channel     │
│ severity    │       │ created_at  │       │ recipient   │
│ service     │       │ resolved_at │       │ provider_id │
│ labels (JSON)       │ assignee    │       │ status      │
│ annotations (JSON)  │             │       │ sent_at     │
│ starts_at   │       └─────────────┘       │ delivered_at│
│ ends_at     │                              │ failed_at   │
│ created_at  │                              │ attempts    │
└─────────────┘                              └─────────────┘
       │                                           │
       │         ┌─────────────┐                   │
       └────N:1──│ Escalation  │                   │
                 ├─────────────┤                   │
                 │ id (PK)     │                   │
                 │ policy_id   │                   │
                 │ level       │                   │
                 │ target_type │                   │
                 │ target_id   │                   │
                 │ delay_sec   │                   │
                 └─────────────┘                   │
                        │                          │
                        │         ┌─────────────┐  │
                        └────N:1──│ OnCall      │  │
                                  ├─────────────┤  │
                                  │ id (PK)     │  │
                                  │ schedule_id │  │
                                  │ user_id     │  │
                                  │ start_time  │  │
                                  │ end_time    │  │
                                  │ override    │  │
                                  └─────────────┘  │
                                         │         │
                                         │         │
                                  ┌─────────────┐  │
                                  │ Schedule    │  │
                                  ├─────────────┤  │
                                  │ id (PK)     │  │
                                  │ name        │  │
                                  │ timezone    │  │
                                  │ rotation    │  │
                                  │ participants│  │
                                  │ layers (JSON)│ │
                                  └─────────────┘  │
                                         │         │
                                  ┌─────────────┐  │
                                  │ User        │──┘
                                  ├─────────────┤
                                  │ id (PK)     │
                                  │ name        │
                                  │ email       │
                                  │ phone       │
                                  │ push_tokens │
                                  │ preferences │
                                  │ timezone    │
                                  └─────────────┘
```

### Database Selection & Justification

| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Alerts, Incidents, Notifications** | **PostgreSQL (Aurora)** | Strong consistency for alert lifecycle, ACID for ACK/escalation, complex queries (filters, joins), JSONB for flexible labels/annotations |
| **On-Call Schedules, Escalation Policies, Users, Teams** | **PostgreSQL (Aurora)** | Relational, transactional config changes, low write volume, complex relationships |
| **Deduplication Cache** | **Redis Cluster** | Sub-ms lookup for fingerprint → alert_id, TTL-based expiry, high throughput |
| **Alert Grouping State** | **Redis** | Sliding window counters for correlation, ephemeral |
| **Notification Delivery Queue** | **Apache Kafka** | High-throughput, ordered per alert, replayable, at-least-once, DLQ support |
| **Analytics / Time-Series** | **ClickHouse** | Columnar, compression, fast aggregations (MTTA, MTTR, volume), 100M+ rows/day |
| **Audit Logs** | **PostgreSQL + S3 (Cold)** | Immutable append-only, compliance retention, cheap cold storage |
| **Cold Alert/Notification Archive** | **S3 (Parquet) + Athena** | Cost-effective 7-year retention, queryable for compliance |

### Schema Design (PostgreSQL)

```sql
-- Core alert table (partitioned by created_at monthly, sub-partitioned by org_id hash)
CREATE TABLE alerts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    fingerprint     VARCHAR(256) NOT NULL,
    status          VARCHAR(32) NOT NULL, -- firing, acknowledged, resolved, suppressed
    severity        VARCHAR(16) NOT NULL, -- info, warning, critical
    service         VARCHAR(128) NOT NULL,
    summary         TEXT NOT NULL,
    description     TEXT,
    labels          JSONB NOT NULL DEFAULT '{}',
    annotations     JSONB NOT NULL DEFAULT '{}',
    starts_at       TIMESTAMPTZ NOT NULL,
    ends_at         TIMESTAMPTZ,
    acknowledged_at TIMESTAMPTZ,
    acknowledged_by UUID,
    resolved_at     TIMESTAMPTZ,
    resolved_by     UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

-- Indexes
CREATE INDEX idx_alerts_org_fingerprint ON alerts (org_id, fingerprint);
CREATE INDEX idx_alerts_org_status_created ON alerts (org_id, status, created_at DESC);
CREATE INDEX idx_alerts_org_service_created ON alerts (org_id, service, created_at DESC);
CREATE INDEX idx_alerts_labels_gin ON alerts USING GIN (labels);
CREATE INDEX idx_alerts_fingerprint_created ON alerts (fingerprint, created_at DESC);

-- Notifications (partitioned by created_at monthly)
CREATE TABLE notifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    alert_id        UUID NOT NULL REFERENCES alerts(id),
    channel         VARCHAR(32) NOT NULL, -- sms, voice, push, email, slack, webhook
    provider_id     VARCHAR(64) NOT NULL, -- twilio, sendgrid, fcm, apns, slack
    recipient       VARCHAR(256) NOT NULL, -- phone, email, user_id, channel_id
    status          VARCHAR(32) NOT NULL, -- queued, sent, delivered, failed, bounced
    payload         JSONB NOT NULL,
    sent_at         TIMESTAMPTZ,
    delivered_at    TIMESTAMPTZ,
    failed_at       TIMESTAMPTZ,
    error_message   TEXT,
    attempts        INT NOT NULL DEFAULT 0,
    idempotency_key VARCHAR(64) UNIQUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_notifications_alert ON notifications (alert_id);
CREATE INDEX idx_notifications_org_status_created ON notifications (org_id, status, created_at DESC);
CREATE INDEX idx_notifications_idempotency ON notifications (idempotency_key) WHERE idempotency_key IS NOT NULL;

-- On-call schedules
CREATE TABLE schedules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    team_id         UUID,
    name            VARCHAR(128) NOT NULL,
    description     TEXT,
    timezone        VARCHAR(64) NOT NULL DEFAULT 'UTC',
    rotation_type   VARCHAR(32) NOT NULL, -- daily, weekly, monthly, custom
    rotation_config JSONB NOT NULL,       -- {handoff_day, handoff_time, participants[]}
    layers          JSONB NOT NULL DEFAULT '[]', -- for complex multi-layer schedules
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_schedules_org_team ON schedules (org_id, team_id);

-- Schedule overrides (vacation, swaps)
CREATE TABLE schedule_overrides (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    schedule_id     UUID NOT NULL REFERENCES schedules(id),
    user_id         UUID NOT NULL,        -- replacement user
    original_user_id UUID,                -- user being replaced (null = add coverage)
    start_time      TIMESTAMPTZ NOT NULL,
    end_time        TIMESTAMPTZ NOT NULL,
    reason          VARCHAR(256),
    created_by      UUID NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_overrides_schedule_time ON schedule_overrides (schedule_id, start_time, end_time);

-- Escalation policies
CREATE TABLE escalation_policies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    name            VARCHAR(128) NOT NULL,
    description     TEXT,
    repeat_count    INT NOT NULL DEFAULT 0, -- 0 = no repeat
    repeat_interval INT,                    -- seconds between repeats
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Escalation rules (levels within a policy)
CREATE TABLE escalation_rules (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    policy_id           UUID NOT NULL REFERENCES escalation_policies(id) ON DELETE CASCADE,
    level               INT NOT NULL,       -- 1, 2, 3...
    delay_seconds       INT NOT NULL,       -- delay from previous level (level 1 = 0)
    target_type         VARCHAR(32) NOT NULL, -- user, team, schedule, rotation
    target_id           UUID NOT NULL,      -- user_id, team_id, schedule_id
    notify_channels     VARCHAR(32)[],      -- which channels to use at this level
    continue_on_ack     BOOLEAN NOT NULL DEFAULT false, -- continue escalating even if acked
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_escalation_rules_policy_level ON escalation_rules (policy_id, level);

-- Users & notification preferences
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    email           VARCHAR(256) NOT NULL UNIQUE,
    name            VARCHAR(128) NOT NULL,
    phone           VARCHAR(32),            -- E.164 format
    timezone        VARCHAR(64) NOT NULL DEFAULT 'UTC',
    push_tokens     JSONB NOT NULL DEFAULT '{}', -- {fcm: "...", apns: "..."}
    preferences     JSONB NOT NULL DEFAULT '{}', -- {quiet_hours, channels, severity_filters}
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_users_org ON users (org_id);

-- Teams
CREATE TABLE teams (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    name            VARCHAR(128) NOT NULL,
    description     TEXT,
    schedule_id     UUID REFERENCES schedules(id),
    escalation_policy_id UUID REFERENCES escalation_policies(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Audit log (append-only, partitioned by created_at monthly)
CREATE TABLE audit_logs (
    id              BIGSERIAL PRIMARY KEY,
    org_id          UUID NOT NULL,
    actor_id        UUID,                   -- user or system
    actor_type      VARCHAR(32) NOT NULL,   -- user, system, api_key
    action          VARCHAR(64) NOT NULL,   -- alert.ack, schedule.create, etc.
    resource_type   VARCHAR(64) NOT NULL,
    resource_id     UUID,
    old_value       JSONB,
    new_value       JSONB,
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_org_resource ON audit_logs (org_id, resource_type, resource_id, created_at DESC);
CREATE INDEX idx_audit_actor ON audit_logs (actor_id, created_at DESC);
```

### Redis Data Structures

```redis
# Deduplication: fingerprint -> alert_id (TTL = dedup_window, default 6h)
SET alert:dedup:{org_id}:{fingerprint} {alert_id} EX 21600

# Alert grouping: correlation_key -> {alert_ids} (TTL = grouping_window, default 30m)
SADD alert:group:{org_id}:{correlation_key} {alert_id}
EXPIRE alert:group:{org_id}:{correlation_key} 1800

# On-call cache: schedule_id + timestamp -> user_id (TTL = 5m, refreshed by scheduler)
SET oncache:{schedule_id}:{timestamp_bucket} {user_id} EX 300

# Rate limiting: org_id + endpoint -> token bucket (Redis Lua script)
# See rate-limiting pattern

# User contact cache: user_id -> {phone, email, push_tokens} (TTL = 1h)
HSET user:contact:{user_id} phone {phone} email {email} push_tokens {json}
EXPIRE user:contact:{user_id} 3600
```

### Partitioning / Sharding Strategy

| Table | Partitioning | Sharding Key |
|-------|--------------|--------------|
| `alerts` | Range (monthly) + Hash sub-partition | `org_id` (64 shards) |
| `notifications` | Range (monthly) + Hash sub-partition | `org_id` (64 shards) |
| `audit_logs` | Range (monthly) | `org_id` (implicit via range) |
| `schedules`, `users`, `teams`, `escalation_policies` | No partitioning (small) | Single primary, read replicas |

**Rationale**: 
- Alerts/notifications are high-volume, time-series → range partitioning enables fast time-range queries and easy partition dropping for retention
- Hash sub-partition on `org_id` distributes load evenly across shards, avoids hot partitions for large tenants
- 64 shards supports future growth (each shard ~500GB at 100M alerts/day)
- Config tables are small (<100K rows) → single primary with read replicas sufficient

### Data Lifecycle

| Data | Hot Retention | Cold Retention | Archive Mechanism |
|------|---------------|----------------|-------------------|
| Alerts | 90 days (Aurora) | 7 years (S3 Parquet) | Nightly batch export → S3 → Athena/ClickHouse |
| Notifications | 90 days (Aurora) | 7 years (S3 Parquet) | Same as alerts |
| Audit Logs | 1 year (Aurora) | 7 years (S3) | Continuous CDC → S3 |
| Schedules/Configs | Forever (Aurora) | N/A | Point-in-time recovery |
| Redis Cache | TTL-based | N/A | Auto-expiry |

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph Clients["Alert Sources"]
        Prom[Prometheus<br/>Alertmanager]
        DD[Datadog]
        CW[CloudWatch]
        Custom[Custom Apps<br/>Webhooks]
    end

    subgraph Edge["Edge Layer"]
        DNS[DNS / Route53]
        LB[Load Balancer<br/>L4/L7]
        GW[API Gateway<br/>Auth, Rate Limit,<br/>Schema Validation]
    end

    subgraph Ingestion["Ingestion Pipeline"]
        IngestSvc[Ingestion Service<br/>Stateless Workers]
        KafkaAlerts[(Kafka: alerts.raw<br/>Partitioned by org_id)]
    end

    subgraph Processing["Core Processing"]
        Dedup[Deduplication<br/>Worker]
        Group[Grouping/Correlation<br/>Worker]
        Route[Routing &<br/>Escalation Engine]
        Schedule[On-Call<br/>Schedule Resolver]
    end

    subgraph State["State Stores"]
        PG[(PostgreSQL/Aurora<br/>Alerts, Config, Audit)]
        Redis[(Redis Cluster<br/>Dedup, Cache, Grouping)]
        ClickHouse[(ClickHouse<br/>Analytics)]
    end

    subgraph Notification["Notification Delivery"]
        NotifQueue[(Kafka: notifications.out<br/>Partitioned by alert_id)]
        NotifWorker[Notification<br/>Delivery Workers]
        Providers[Providers:<br/>Twilio, SendGrid,<br/>FCM, APNs, Slack]
    end

    subgraph API["Management API"]
        MgmtAPI[Management API<br/>Schedules, Policies,<br/>Users, Analytics]
    end

    subgraph Observability["Observability"]
        Metrics[Metrics<br/>Prometheus]
        Logs[Logs<br/>ELK/Loki]
        Traces[Traces<br/>Jaeger/X-Ray]
        Alerting[Platform<br/>Self-Alerting]
    end

    Prom --> DNS
    DD --> DNS
    CW --> DNS
    Custom --> DNS
    DNS --> LB
    LB --> GW
    GW --> IngestSvc
    IngestSvc --> KafkaAlerts
    KafkaAlerts --> Dedup
    KafkaAlerts --> Group
    Dedup --> Redis
    Dedup --> PG
    Group --> Redis
    Group --> Route
    Route --> Schedule
    Schedule --> Redis
    Schedule --> PG
    Route --> NotifQueue
    Route --> PG
    NotifQueue --> NotifWorker
    NotifWorker --> Providers
    NotifWorker --> PG
    NotifWorker --> ClickHouse
    MgmtAPI --> PG
    MgmtAPI --> Redis
    MgmtAPI --> ClickHouse
    
    IngestSvc -.-> Metrics
    Dedup -.-> Metrics
    Route -.-> Metrics
    NotifWorker -.-> Metrics
    IngestSvc -.-> Logs
    Route -.-> Logs
    NotifWorker -.-> Logs
    IngestSvc -.-> Traces
    Route -.-> Traces
    NotifWorker -.-> Traces
    Alerting -.-> Metrics
```

### AWS-Specific Architecture Diagram

```mermaid
graph TB
    subgraph Clients["Alert Sources"]
        Prom[Prometheus<br/>Alertmanager]
        DD[Datadog]
        CW[CloudWatch]
        Custom[Custom Apps]
    end

    subgraph Edge["AWS Edge"]
        Route53[Route 53<br/>Latency-based Routing]
        WAF[AWS WAF<br/>DDoS Protection]
        CloudFront[CloudFront<br/>API Caching / WAF]
        ALB[Application Load Balancer<br/>TLS Termination,<br/>Auth via Lambda@Edge]
        APIGW[API Gateway<br/>REST + WebSocket<br/>Usage Plans, Throttling]
    end

    subgraph Ingestion["Ingestion (Event-Driven)"]
        LambdaIngest[Lambda: Ingest Handler<br/>Validate, Enrich,<br/>Write to Kinesis]
        KinesisAlerts[Kinesis Data Streams<br/>alerts-raw<br/>Shards = 64 (org_id hash)]
        LambdaDedup[Lambda: Deduplication<br/>Redis + DynamoDB Check]
        LambdaGroup[Lambda: Grouping<br/>Sliding Window in Redis]
    end

    subgraph Core["Core Services (ECS Fargate)"]
        SvcRouting[Routing Service<br/>ECS Fargate Service<br/>Auto Scaling: CPU + Custom]
        SvcSchedule[Schedule Service<br/>ECS Fargate Service<br/>Cron + Event-Driven]
        SvcEscalation[Escalation Engine<br/>Step Functions<br/>Durable Timers]
        SvcMgmt[Management API<br/>ECS Fargate + ALB]
    end

    subgraph State["Data Layer"]
        Aurora[(Aurora PostgreSQL<br/>Multi-AZ, Read Replicas<br/>Partitioned Tables)]
        ElastiCache[(ElastiCache Redis<br/>Cluster Mode Enabled<br/>64 Shards)]
        DynamoDB[(DynamoDB<br/>On-Call Cache,<br/>Idempotency Keys)]
        KinesisNotif[Kinesis Data Streams<br/>notifications-out<br/>Shards = 128]
        S3Hot[S3 Standard<br/>Hot Parquet Export]
        S3Cold[S3 Glacier IR<br/>7-year Compliance Archive]
        ClickHouse[ClickHouse on EKS<br/>Analytics Cluster]
    end

    subgraph Notification["Notification Delivery"]
        LambdaNotif[Lambda: Notification Dispatcher<br/>Fan-out to Providers]
        SQSNotif[SQS FIFO<br/>Per-Provider Queues<br/>DLQ + Retry]
        LambdaTwilio[Lambda: Twilio SMS/Voice]
        LambdaSendGrid[Lambda: SendGrid Email]
        LambdaFCM[Lambda: FCM Push]
        LambdaAPNs[Lambda: APNs Push]
        LambdaSlack[Lambda: Slack Webhook]
    end

    subgraph Observability["AWS Observability"]
        CloudWatch[CloudWatch Metrics<br/>Custom Metrics]
        XRay[X-Ray<br/>Distributed Tracing]
        CloudWatchLogs[CloudWatch Logs<br/>Structured JSON]
        EventBridge[EventBridge<br/>Audit Events,<br/>Schedule Triggers]
        StepFn[Step Functions<br/>Escalation Workflows]
    end

    subgraph Security["Security & Compliance"]
        KMS[KMS<br/>Envelope Encryption]
        SecretsMgr[Secrets Manager<br/>Provider Credentials]
        IAM[IAM Roles<br/>Least Privilege]
        Config[AWS Config<br/>Compliance Rules]
    end

    Prom --> Route53
    DD --> Route53
    CW --> Route53
    Custom --> Route53
    Route53 --> WAF
    WAF --> CloudFront
    CloudFront --> ALB
    ALB --> APIGW
    APIGW --> LambdaIngest
    LambdaIngest --> KinesisAlerts
    KinesisAlerts --> LambdaDedup
    KinesisAlerts --> LambdaGroup
    LambdaDedup --> ElastiCache
    LambdaDedup --> DynamoDB
    LambdaDedup --> Aurora
    LambdaGroup --> ElastiCache
    LambdaGroup --> SvcRouting
    SvcRouting --> SvcSchedule
    SvcSchedule --> ElastiCache
    SvcSchedule --> Aurora
    SvcRouting --> SvcEscalation
    SvcEscalation --> KinesisNotif
    SvcEscalation --> Aurora
    SvcEscalation --> DynamoDB
    KinesisNotif --> LambdaNotif
    LambdaNotif --> SQSNotif
    SQSNotif --> LambdaTwilio
    SQSNotif --> LambdaSendGrid
    SQSNotif --> LambdaFCM
    SQSNotif --> LambdaAPNs
    SQSNotif --> LambdaSlack
    LambdaTwilio --> Twilio[Twilio API]
    LambdaSendGrid --> SendGrid[SendGrid API]
    LambdaFCM --> FCM[Firebase FCM]
    LambdaAPNs --> APNs[Apple APNs]
    LambdaSlack --> Slack[Slack API]
    
    SvcMgmt --> Aurora
    SvcMgmt --> ElastiCache
    SvcMgmt --> ClickHouse
    
    LambdaIngest -.-> XRay
    SvcRouting -.-> XRay
    SvcEscalation -.-> XRay
    LambdaNotif -.-> XRay
    
    LambdaIngest -.-> CloudWatchLogs
    SvcRouting -.-> CloudWatchLogs
    SvcEscalation -.-> CloudWatchLogs
    LambdaNotif -.-> CloudWatchLogs
    
    LambdaIngest -.-> CloudWatch
    SvcRouting -.-> CloudWatch
    SvcEscalation -.-> CloudWatch
    LambdaNotif -.-> CloudWatch
    
    SvcEscalation -.-> StepFn
    EventBridge --> SvcSchedule
    EventBridge --> SvcEscalation
    
    Aurora -.-> KMS
    ElastiCache -.-> KMS
    DynamoDB -.-> KMS
    S3Hot -.-> KMS
    S3Cold -.-> KMS
    SecretsMgr --> LambdaTwilio
    SecretsMgr --> LambdaSendGrid
    SecretsMgr --> LambdaFCM
    SecretsMgr --> LambdaAPNs
    SecretsMgr --> LambdaSlack
```

### Component Responsibilities

| Component | Responsibility | Technology | Scaling |
|-----------|---------------|------------|---------|
| **API Gateway** | Auth, rate limiting, request validation, routing | AWS API Gateway / Kong | Horizontal (stateless) |
| **Ingestion Service** | Schema validation, enrichment, write to Kafka/Kinesis | Go / Lambda | Horizontal (partitioned by org_id) |
| **Deduplication Worker** | Fingerprint lookup in Redis, write to PostgreSQL | Go / Lambda | Horizontal (partitioned by org_id) |
| **Grouping Worker** | Correlation logic (time window, label similarity) | Go / Lambda | Horizontal (partitioned by correlation_key) |
| **Routing Service** | Resolve on-call, evaluate escalation policy, emit notification events | Go (ECS Fargate) | Horizontal (partitioned by alert_id) |
| **Schedule Service** | CRUD schedules, compute on-call, handle overrides, cache in Redis | Go (ECS Fargate) | Horizontal (read-heavy, cached) |
| **Escalation Engine** | Durable timers, multi-level escalation, repeat logic | AWS Step Functions | Managed (scales automatically) |
| **Notification Dispatcher** | Fan-out to channel-specific queues, retry logic | Go / Lambda | Horizontal (partitioned by alert_id) |
| **Channel Workers** | Provider-specific delivery (Twilio, SendGrid, FCM, APNs, Slack) | Lambda per provider | Horizontal (per-provider queues) |
| **Management API** | Schedules, policies, users, teams, analytics | Go (ECS Fargate) | Horizontal (read replicas) |

### Communication Patterns

| Interaction | Pattern | Protocol | Rationale |
|-------------|---------|----------|-----------|
| Alert Source → Ingestion | Sync HTTP | REST/JSON | Simple, universal, monitoring systems expect HTTP |
| Ingestion → Kafka/Kinesis | Async | Kafka/Kinesis | Buffer bursts, durability, replay |
| Deduplication/Grouping → Routing | Async | Kafka/Kinesis | Decouple, independent scaling |
| Routing → Schedule Service | Sync gRPC | gRPC | Low latency, strong consistency for on-call lookup |
| Routing → Escalation Engine | Async | Step Functions / EventBridge | Durable timers, visual workflow, retry built-in |
| Escalation → Notification Queue | Async | Kafka/Kinesis | High throughput, ordering per alert |
| Notification Dispatcher → Providers | Async | SQS FIFO + Lambda | Provider rate limits, retry/DLQ, isolation |
| Management API → DB | Sync | PostgreSQL Protocol | ACID for config, low write volume |
| Analytics → ClickHouse | Sync | HTTP/ClickHouse | Columnar, fast aggregations |

### Request / Data Flow: Alert Ingestion to Notification

```
1. Monitoring System (Prometheus Alertmanager)
   │
   ▼
2. POST /api/v1/alerts (JSON) → API Gateway
   │  • JWT validation
   │  • Rate limit check (per org/integration)
   │  • Schema validation (required fields, label limits)
   │
   ▼
3. Ingestion Service (stateless)
   │  • Enrich: add received_at, generate alert_id (ULID)
   │  • Write to Kafka topic `alerts.raw` (partition = hash(org_id))
   │  • Return 202 Accepted with alert_id
   │
   ▼
4. Kafka `alerts.raw` (retention 7 days, 64 partitions)
   │
   ├──────────────────┬──────────────────┐
   ▼                  ▼                  ▼
5a. Dedup Worker   5b. Group Worker   5c. Persist Worker
   │                  │                  │
   │  • Redis GET     │  • Redis sliding │  • Write to
   │    fingerprint   │    window by     │    Aurora
   │  • If exists:    │    correlation   │  • CDC →
   │    return existing│    key          │    ClickHouse
   │    alert_id      │  • If match:     │
   │  • If new:       │    add to group  │
   │    SET fingerprint│    emit group   │
   │    → alert_id    │    event         │
   │    (TTL=6h)      │                  │
   ▼                  ▼                  ▼
   └──────────────────┴──────────────────┘
                          │
                          ▼
6. Routing Service (consumes deduped/grouped alerts)
   │  • Lookup escalation policy for service/team
   │  • Call Schedule Service (gRPC) → current on-call user
   │  • Create escalation execution (Step Functions)
   │  • Emit `notification.requested` events to Kafka
   │
   ▼
7. Kafka `notifications.out` (partition = alert_id for ordering)
   │
   ▼
8. Notification Dispatcher
   │  • Fan-out to channel-specific SQS FIFO queues
   │  • Attach idempotency key (alert_id + channel + attempt)
   │
   ▼
9. Channel Workers (Lambda per provider)
   │  • Twilio: SMS + Voice
   │  • SendGrid: Email
   │  • FCM: Android Push
   │  • APNs: iOS Push
   │  • Slack: Webhook API
   │  • Webhook: Generic HTTP
   │  • Record delivery status in Aurora
   │  • On failure: retry with exponential backoff (max 5)
   │  • On max retries: DLQ + alert on-call
   │
   ▼
10. Notification Providers (External)
    │
    ▼
11. On-Call Engineer receives notification
    │
    ▼
12. Engineer ACKs via mobile app / API
    │  • POST /api/v1/alerts/{id}/ack
    │  • Routing Service receives ACK
    │  • Cancel pending escalation timers (Step Functions)
    │  • Update alert status = acknowledged
    │  • Emit audit event
```

### Technology Choices Justification

| Choice | Alternatives Considered | Why Selected |
|--------|------------------------|--------------|
| **Kafka/Kinesis** for event backbone | RabbitMQ, SQS, Pulsar | High throughput, replay, ordering per partition, retention, exactly-once semantics |
| **PostgreSQL/Aurora** for primary store | MySQL, DynamoDB, Cassandra | ACID, JSONB, rich indexing, partitioning, mature ecosystem, Aurora multi-AZ |
| **Redis Cluster** for dedup/cache | Memcached, DynamoDB DAX | Sub-ms latency, data structures (sets for grouping), TTL, cluster mode |
| **ClickHouse** for analytics | Athena, BigQuery, TimescaleDB | Columnar, compression, fast aggregations, self-managed on EKS for cost |
| **Step Functions** for escalation | Custom timer service, Temporal, Cadence | Durable timers, visual workflow, built-in retry, serverless, integrates with EventBridge |
| **SQS FIFO + Lambda** for notification delivery | Direct HTTP, Kafka consumers | Provider rate limits, per-message ordering, DLQ, serverless scaling, cost-effective |
| **ECS Fargate** for core services | EKS, EC2, Lambda | Container flexibility without node management, fine-grained scaling, cost-effective |
| **Aurora Global Database** for multi-region | Custom replication, DynamoDB Global Tables | <1s replication lag, managed failover, read replicas in each region |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Alert Ingestion → Notification Delivery

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        ALERT INGESTION PIPELINE                              │
└─────────────────────────────────────────────────────────────────────────────┘

1. HTTP Request Received
   ├── API Gateway validates JWT, rate limits (10k req/min per integration)
   ├── Schema validation: required fields (service, severity, fingerprint)
   ├── Label cardinality check: max 50 labels, max 128 chars each
   └── Returns 202 with alert_id (ULID) immediately

2. Ingestion Service (Stateless, Horizontal)
   ├── Enrichment: add received_at, ingestion_node_id, trace_id
   ├── Partition key = hash(org_id) % 64
   ├── Produce to Kafka `alerts.raw` with key=partition_key
   ├── Async produce (acks=all, linger.ms=5, batch.size=64KB)
   └── Metrics: ingestion_latency, batch_size, produce_errors

3. Kafka `alerts.raw` (64 partitions, retention 7 days)
   ├── Partition strategy: hash(org_id) → even distribution
   ├── Consumer groups: dedup, grouping, persist (independent)
   └── Monitoring: consumer_lag, under_replicated_partitions

┌─────────────────────────────────────────────────────────────────────────────┐
│                        DEDUPLICATION WORKER                                  │
└─────────────────────────────────────────────────────────────────────────────┘

4. Deduplication Worker (Consumer Group: alert-dedup)
   ├── Poll batch (max 500 records, max.wait=100ms)
   ├── For each alert:
   │   ├── Redis GET `alert:dedup:{org_id}:{fingerprint}`
   │   ├── If HIT: 
   │   │   ├── Existing alert_id = value
   │   │   ├── Update existing alert: ends_at = now, status = firing (if resolved)
   │   │   ├── Emit `alert.deduped` event (for analytics)
   │   │   └── Commit offset
   │   ├── If MISS:
   │   │   ├── Redis SET `alert:dedup:{org_id}:{fingerprint}` = alert_id EX 21600 (6h)
   │   │   ├── Write alert to Aurora (async, batched)
   │   │   ├── Emit `alert.created` event to `alerts.deduped` topic
   │   │   └── Commit offset
   ├── Batch Redis MGET/MSET for throughput
   ├── Lua script for atomic check-and-set (prevents race)
   └── Metrics: dedup_hit_rate, dedup_latency_p99, redis_errors

┌─────────────────────────────────────────────────────────────────────────────┐
│                        GROUPING / CORRELATION WORKER                         │
└─────────────────────────────────────────────────────────────────────────────┘

5. Grouping Worker (Consumer Group: alert-grouping)
   ├── Consumes from `alerts.deduped` (only new alerts)
   ├── Correlation key derivation:
   │   ├── Primary: service + region + alertname (from labels)
   │   ├── Secondary: custom grouping rules (regex on labels)
   │   └── Fallback: service only
   ├── Sliding window in Redis (5 min default, configurable):
   │   ├── SADD `alert:group:{org_id}:{correlation_key}` alert_id
   │   ├── EXPIRE 300s
   │   ├── If SCARD > 1: emit `alert.grouped` with all alert_ids in set
   │   └── If SCARD == 1 after 30s: emit `alert.singleton` (no grouping)
   ├── Grouping suppresses individual notifications for grouped alerts
   │   ├── Only ONE notification for the group (to on-call)
   │   ├── Notification includes all alert summaries
   │   └── ACK on group ACKs all member alerts
   └── Metrics: grouping_rate, avg_group_size, singleton_rate

┌─────────────────────────────────────────────────────────────────────────────┐
│                        ROUTING & ESCALATION ENGINE                           │
└─────────────────────────────────────────────────────────────────────────────┘

6. Routing Service (Consumer Group: alert-routing)
   ├── Consumes `alert.created` + `alert.grouped`
   ├── For each alert/group:
   │   ├── Resolve escalation policy:
   │   │   ├── Direct: alert.labels.escalation_policy_id
   │   │   ├── Service-level: service → team → policy
   │   │   └── Org default policy
   │   ├── Call Schedule Service (gRPC) → GetOnCall(policy.target, now)
   │   │   ├── Checks Redis cache `oncache:{schedule_id}:{time_bucket}`
   │   │   ├── Cache miss: compute from schedule layers + overrides
   │   │   ├── Cache result (TTL 5 min)
   │   │   └── Returns {user_id, contact_info, notification_preferences}
   │   ├── Create Escalation Execution (Step Functions):
   │   │   ├── Input: alert_id, policy_id, level=1, target_user_id
   │   │   ├── Step Functions executes escalation workflow
   │   │   └── Returns execution_arn for tracking
   │   ├── Emit `notification.requested` events (one per channel)
   │   │   ├── Payload: alert_id, channel, recipient, template_data, idempotency_key
   │   │   └── Partition key = alert_id (ordering per alert)
   │   └── Update alert status = routing, acknowledged_at = null
   └── Metrics: routing_latency, schedule_cache_hit, escalation_started

┌─────────────────────────────────────────────────────────────────────────────┐
│                        ESCALATION WORKFLOW (STEP FUNCTIONS)                  │
└─────────────────────────────────────────────────────────────────────────────┘

7. Step Functions Escalation State Machine (per alert execution)
   ```
   Start → Level 1: Notify Target
              │
              ├── Wait (delay_seconds from policy)
              │   │
              │   ├── ACK Received? → Success → End
              │   │
              │   └── Timeout → Level 2: Notify Next Target
              │                   │
              │                   ├── Wait (delay_seconds)
              │                   │   ├── ACK? → Success → End
              │                   │   └── Timeout → Level 3...
              │                   │
              │                   └── Max Levels Reached → Repeat Policy?
              │                       ├── Yes → Wait repeat_interval → Level 1
              │                       └── No → Mark alert.unacknowledged → End
              │
              └── Manual Escalation API → Jump to next level immediately
   ```
   ├── Durable: survives deployments, restarts
   ├── Visual: ops can see execution state in console
   ├── Retry: built-in for transient failures
   ├── Timeout: max execution time = 24h (configurable)
   └── Metrics: escalation_level_reached, ack_rate_per_level, repeat_count

┌─────────────────────────────────────────────────────────────────────────────┐
│                        NOTIFICATION DELIVERY                                 │
└─────────────────────────────────────────────────────────────────────────────┘

8. Notification Dispatcher (Consumer Group: notification-dispatch)
   ├── Consumes `notification.requested` from Kafka
   ├── For each request:
   │   ├── Validate idempotency key not used (DynamoDB)
   │   ├── Render template (Go templates + user preferences)
   │   ├── Route to channel-specific SQS FIFO queue:
   │   │   ├── SMS/Voice → `notif-twilio.fifo` (MessageGroupId = alert_id)
   │   │   ├── Email → `notif-sendgrid.fifo`
   │   │   ├── Push → `notif-fcm.fifo` / `notif-apns.fifo`
   │   │   ├── Slack → `notif-slack.fifo`
   │   │   └── Webhook → `notif-webhook.fifo`
   │   └── Metrics: dispatch_latency, queue_depth_per_channel

9. Channel Workers (Lambda, triggered by SQS)
   ├── Twilio Lambda:
   │   ├── Batch size 10, max concurrency 100
   │   ├── Rate limit: 1 msg/sec/number (Twilio limit)
   │   ├── On success: update notification.delivered_at
   │   ├── On 429: retry with backoff (visibility timeout)
   │   ├── On 4xx (invalid number): mark failed, no retry
   │   └── On 5xx: retry (max 5), then DLQ
   ├── SendGrid Lambda: similar, batch 100, rate 600/sec
   ├── FCM/APNs Lambda: batch 500, multicast support
   ├── Slack Lambda: rate limit 50/sec, thread replies for updates
   └── All: write delivery status to Aurora, emit to ClickHouse

10. Delivery Status Tracking
    ├── Notification record updated: sent_at, delivered_at, failed_at, attempts
    ├── ClickHouse: real-time delivery funnel (queued → sent → delivered → failed)
    ├── Alert timeline updated: notification_sent, notification_delivered
    └── Webhook callback to external systems (optional)
```

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent ACKs** | Optimistic locking on alert row (`version` column). First ACK wins, others get 409 with current state |
| **Concurrent Escalation + ACK** | Step Functions `SendTaskHeartbeat` + `WaitForTaskToken`. ACK sends `TaskToken` to cancel wait |
| **Schedule Override Race** | PostgreSQL `SELECT FOR UPDATE` on schedule row during override creation |
| **Dedup Race (Same Fingerprint)** | Redis Lua script: `if redis.call('SET', key, val, 'NX', 'EX', ttl) then return 1 else return 0 end` |
| **Notification Retry Storm** | SQS visibility timeout = 5 * avg_delivery_time. Lambda concurrency limits per provider |

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| Alert Ingestion → Queue | **Eventual** (async produce) | High throughput, 202 Accepted, client polls for status |
| Deduplication | **Strong** (Redis + DB transaction) | Must not create duplicate alerts |
| On-Call Lookup | **Strong** (gRPC + DB read) | Wrong on-call = missed page |
| Escalation Timer | **Strong** (Step Functions) | Durable, exactly-once timer execution |
| Notification Delivery | **At-least-once** (idempotency keys) | Provider retries, dedup at dispatcher |
| Alert Status Updates | **Strong** (PostgreSQL) | ACK/Resolve must be linearizable |
| Analytics | **Eventual** (CDC → ClickHouse) | Seconds delay acceptable for dashboards |

### Caching Strategy

| Cache | Key | TTL | Invalidation | Consistency Impact |
|-------|-----|-----|--------------|-------------------|
| **Dedup Fingerprint** | `alert:dedup:{org}:{fp}` | 6h (config) | Auto-expiry | None (dedup window) |
| **On-Call Schedule** | `oncache:{schedule_id}:{bucket}` | 5 min | EventBridge on schedule change | Stale on-call for ≤5 min (acceptable) |
| **User Contact Info** | `user:contact:{user_id}` | 1h | On user update (cache write-through) | Delayed contact info update |
| **Escalation Policy** | `policy:{policy_id}` | 10 min | On policy update | Stale policy for ≤10 min |
| **Query Results (Analytics)** | `query:{hash}` | 30s | Auto-expiry | Slightly stale dashboards |

**Cache Invalidation Strategy**: 
- Write-through for user/contact updates (update Redis in same transaction as DB)
- EventBridge rule on schedule/policy tables → Lambda invalidates Redis keys
- TTL as safety net for missed invalidations

### Asynchronous Processing

| Queue/Topic | Partitions | Consumer Groups | Ordering | Retention | DLQ |
|-------------|------------|-----------------|----------|-----------|-----|
| `alerts.raw` | 64 (org_id) | dedup, grouping, persist | Per org | 7 days | N/A (source of truth) |
| `alerts.deduped` | 64 (org_id) | routing | Per org | 3 days | `alerts.deduped.dlq` |
| `notifications.out` | 128 (alert_id) | dispatch | Per alert | 3 days | `notifications.dlq` |
| `notif-{provider}.fifo` | N/A (FIFO) | Lambda | Per alert_id | 14 days | `notif-{provider}.dlq` |

**Retry Policy**:
- Kafka consumers: exponential backoff (1s, 2s, 4s, 8s, 16s) max 5 retries, then DLQ
- SQS: visibility timeout 30s → 60s → 120s → 300s → 600s, max 5 receives, then DLQ
- Step Functions: built-in retry on `States.ALL` with interval 2s, max 3 attempts

**Dead Letter Handling**:
- DLQ consumers: alert on-call engineer, write to S3 for replay
- Replay tool: CLI to re-drive DLQ messages after fix

### Failure Scenarios & Recovery

| Failure | Detection | Recovery | RTO | RPO |
|---------|-----------|----------|-----|-----|
| **Ingestion Service Down** | ALB health check, CloudWatch alarm | Auto-scaling replaces tasks; multi-AZ | <30s | 0 (client retries) |
| **Kafka Broker Down** | Controller election, ISR shrink | ISR reassignment; min.insync.replicas=2 | <1min | 0 (acks=all) |
| **Redis Node Failure** | Cluster failover (replica promotion) | Automatic, <5s | <10s | 0 (dedup keys in DB) |
| **Aurora Primary Failover** | Health check, promotion | Automatic, <30s | <30s | 0 (synchronous replication) |
| **Step Functions Execution Stuck** | CloudWatch metric `ExecutionTime` > threshold | Manual intervention / restart execution | <5min | 0 (state persisted) |
| **Notification Provider Outage** | Lambda error rate > threshold, DLQ growth | Circuit breaker (per provider), queue buffering | N/A | 0 (messages queued) |
| **Region Outage** | Route53 health check, Global Accelerator | DNS failover to healthy region | <1min | <1s (Aurora Global DB) |
| **Schedule Service Bug** | Alert on-call wrong person | Manual override API, cache TTL limits blast radius | <5min | 0 |

### Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **Kafka Ingestion Throughput** | Producer latency > 100ms, consumer lag growing | Increase partitions, batch.size, linger.ms; add brokers |
| **Redis Dedup Hot Keys** | Single fingerprint high frequency (flapping alert) | Local in-memory cache in dedup worker (100ms), rate limit per fingerprint |
| **Schedule Cache Miss Storm** | Schedule change → cache invalidation → thundering herd | Staggered TTL (jitter 0-30s), pre-warm on deploy |
| **Notification Provider Rate Limits** | 429 errors, queue depth growing | Per-provider Lambda concurrency limits, SQS maxReceiveCount, provider quota increase |
| **Step Functions Execution History** | 25,000 event history limit per execution | Split long-running escalations into child workflows |
| **Aurora Write Throughput** | CPU > 80%, write latency > 50ms | Read replicas for queries, partition alerts table, batch inserts |
| **ClickHouse Insert Rate** | MergeTree parts accumulating | Batch inserts (10k rows), increase merge threads, tiered storage |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Component | Scaling Trigger | Mechanism | Max Scale |
|-----------|-----------------|-----------|-----------|
| **API Gateway** | CPU > 70%, latency > 200ms | API Gateway auto-scales (managed) | 100k RPS |
| **Ingestion Service** | Kafka produce latency, CPU | ECS Fargate Service Auto Scaling (target tracking) | 200 tasks |
| **Dedup/Grouping Workers** | Consumer lag > 1000 | Kinesis Enhanced Fan-Out / Kafka consumer group scaling | 64 consumers (1 per partition) |
| **Routing Service** | Request latency, queue depth | ECS Fargate + SQS/Kinesis scaling | 100 tasks |
| **Schedule Service** | Read latency, cache hit rate | ECS Fargate + Aurora read replicas | 20 tasks + 5 read replicas |
| **Notification Dispatcher** | Kafka consumer lag | Consumer group scaling | 128 consumers |
| **Channel Lambdas** | SQS queue depth, duration | Lambda reserved concurrency + provisioned concurrency | 1000 concurrent per provider |
| **Aurora** | CPU, connections, storage | Read replicas (15 max), storage auto-scale (128 TB) | 1 writer + 15 readers |
| **ElastiCache Redis** | Memory > 80%, CPU > 70% | Add shards (online resharding), replica nodes | 90 shards, 5 replicas each |
| **ClickHouse** | Query latency, insert lag | Add shards/replicas on EKS | 50+ nodes |

### Load Balancing

| Layer | Strategy | Health Check |
|-------|----------|--------------|
| **DNS** | Route53 Latency-Based + Geolocation | HTTP /health endpoint |
| **ALB** | Round Robin (least outstanding requests) | HTTP 200 on /health, interval 10s |
| **API Gateway** | Managed | Built-in |
| **gRPC (Routing → Schedule)** | Client-side load balancing (gRPC resolver) | L7 health check via gRPC Health Checking Protocol |
| **Kafka Consumers** | Partition assignment (cooperative sticky) | Consumer group protocol |
| **SQS → Lambda** | Polling (managed) | N/A |

### Fault Tolerance

| Component | Redundancy | Failover | Data Protection |
|-----------|------------|----------|-----------------|
| **Ingestion Service** | 3+ AZs, min 3 tasks | ALB routes away from unhealthy | Stateless |
| **Kafka/Kinesis** | 3 AZs, RF=3, min.insync.replicas=2 | Controller election, ISR | Disk replication, retention |
| **Redis** | Cluster mode, 3 replicas/shard | Automatic replica promotion | AOF + RDB, multi-AZ |
| **Aurora** | Multi-AZ (1 writer + 2 readers) | Automatic promotion (<30s) | 6-way storage replication |
| **Step Functions** | Managed, multi-AZ | Built-in | Execution history in DynamoDB |
| **SQS/Lambda** | Multi-AZ by default | Built-in | Message durability (SQS), code in S3 |
| **ClickHouse** | 3 replicas per shard (Keeper) | Automatic leader election | ReplicatedMergeTree |

### Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 1 minute | Multi-AZ active-active, Route53 failover, Aurora Global DB |
| **RPO (Recovery Point Objective)** | 0 (sync) / < 1s (async) | Aurora Global DB (sync within region, async cross-region), Kafka mirror maker |
| **Backup Frequency** | Continuous (Aurora), Daily (ClickHouse), Hourly (Redis RDB) | Point-in-time recovery to any second (Aurora) |
| **Multi-Region** | 3 regions (us-east-1, us-west-2, eu-west-1) | Active-active for ingestion/routing; active-passive for Aurora primary |
| **Chaos Engineering** | Monthly | Simulate AZ loss, region loss, dependency failure |

**Multi-Region Architecture**:
```
Region A (Primary)          Region B (Secondary)          Region C (Tertiary)
┌─────────────────┐         ┌─────────────────┐         ┌─────────────────┐
│ API Gateway     │◄───────►│ API Gateway     │◄───────►│ API Gateway     │
│ Ingestion Svc   │         │ Ingestion Svc   │         │ Ingestion Svc   │
│ Kafka (Mirror)  │────────►│ Kafka (Mirror)  │────────►│ Kafka (Mirror)  │
│ Routing Svc     │         │ Routing Svc     │         │ Routing Svc     │
│ Aurora Global   │◄───────►│ Aurora Global   │◄───────►│ Aurora Global   │
│   (Reader)      │  Async  │   (Reader)      │  Async  │   (Writer)      │
│ Redis Cluster   │         │ Redis Cluster   │         │ Redis Cluster   │
│ Step Functions  │         │ Step Functions  │         │ Step Functions  │
└─────────────────┘         └─────────────────┘         └─────────────────┘
        │                           │                           │
        └───────────────────────────┼───────────────────────────┘
                                    ▼
                          Route53 Latency-Based
                          Health Checks per Region
                          Failover < 60s
```

### Performance Optimization

| Optimization | Implementation | Impact |
|--------------|----------------|--------|
| **Batch Kafka Produce** | `linger.ms=5`, `batch.size=64KB`, `compression.type=zstd` | 10x throughput, 50% latency reduction |
| **Batch Kafka Consume** | `max.poll.records=500`, `fetch.min.bytes=1MB` | Reduced consumer CPU |
| **Redis Pipeline/Multi** | MGET/MSET for dedup, Lua for atomic ops | 5x dedup throughput |
| **Aurora Batch Insert** | `COPY` / multi-row INSERT (1000 rows/batch) | 20x write throughput |
| **Connection Pooling** | PgBouncer (transaction mode), 100 connections/pool | Reduced DB connection overhead |
| **Lambda Provisioned Concurrency** | 50 per channel worker | Eliminates cold starts for p99 latency |
| **SQS FIFO MessageGroupId** | `alert_id` for ordering, `org_id` for throughput | Per-alert ordering, cross-alert parallelism |
| **ClickHouse MergeTree** | Partition by day, order by (org_id, service, timestamp) | 100x query speed for time-range |
| **gRPC Keepalive** | 10s ping, 20s timeout | Connection reuse, failover detection |

---

## 9. Security & Data Protection

### Authentication
- **Human Users**: OIDC/OAuth 2.0 (Auth0, Okta, Azure AD) → JWT (RS256, 15min expiry)
- **Machine-to-Machine**: API Keys (hashed with bcrypt, prefix `ak_`) + HMAC signing for webhooks
- **Service-to-Service**: mTLS (SPIFFE/SPIRE) for gRPC; IAM roles for AWS services

### Authorization (RBAC)
| Role | Permissions |
|------|-------------|
| `org_admin` | Full org access: users, teams, schedules, policies, analytics, billing |
| `team_lead` | Team-scoped: schedules, overrides, policies, team analytics |
| `oncall_engineer` | Self: ACK, snooze, escalate, view own shifts, personal analytics |
| `viewer` | Read-only: alerts, schedules, analytics (no config changes) |
| `integration` | Write: alerts ingestion only (scoped to integration) |

**Enforcement**: API Gateway (JWT validation, scope check) + Service Layer (resource-level checks)

### Data Encryption
| State | Method | Key Management |
|-------|--------|----------------|
| **In Transit** | TLS 1.3 (all external + internal) | ACM for public, SPIRE for internal |
| **At Rest (Aurora)** | AES-256 (AWS managed) | Aurora encryption + KMS CMK per region |
| **At Rest (Redis)** | AES-256 (in-transit + at-rest) | ElastiCache encryption + KMS |
| **At Rest (S3)** | SSE-KMS (bucket default) | KMS CMK with key rotation |
| **At Rest (ClickHouse)** | Disk encryption (EBS) + TLS | KMS for EBS, TLS for network |
| **Secrets (API Keys, Provider Creds)** | AWS Secrets Manager | Automatic rotation (30 days for provider creds) |

### PII / Sensitive Data Handling
| Data | Classification | Handling |
|------|----------------|----------|
| **Phone Numbers** | PII | Encrypted at rest, masked in logs (`+1-***-***-1234`), access logged |
| **Email Addresses** | PII | Encrypted at rest, masked in logs (`u***@domain.com`) |
| **Push Tokens** | Sensitive | Encrypted at rest, never logged |
| **Alert Labels/Annotations** | Potentially PII | Configurable field-level encryption, audit on access |
| **Audit Logs** | Contains PII | Separate retention, encrypted, access-controlled |

### Abuse Prevention
| Vector | Mitigation |
|--------|------------|
| **Alert Storm** | Per-integration rate limit (10k/min), per-org global limit (100k/min), auto-suppress flapping alerts |
| **Notification Spam** | Per-user rate limit (max 10/min per channel), quiet hours enforcement, deduplication |
| **API Abuse** | WAF rules (SQLi, XSS), API Gateway throttling, JWT validation |
| **Provider Quota Exhaustion** | Circuit breaker per provider, queue buffering, alert on quota usage > 80% |
| **Schedule Manipulation** | Audit log on all changes, approval workflow for critical overrides (optional) |

### Audit Logging
- **All Config Changes**: Schedule, policy, user, team, integration CRUD
- **Alert Lifecycle**: Created, deduped, grouped, routed, escalated, ACKed, snoozed, resolved
- **Notification Events**: Queued, sent, delivered, failed, bounced
- **Auth Events**: Login, MFA, API key creation, permission changes
- **Storage**: Aurora (hot 1 year) → S3 Glacier IR (cold 7 years)
- **Immutability**: Append-only, WORM S3 bucket, CloudTrail integration

---

## 10. Observability & Operations

### Metrics (Key SLIs/SLOs)

| SLI | SLO | Alert Threshold |
|-----|-----|-----------------|
| **Ingestion Availability** | 99.99% | < 99.95% over 5m |
| **Ingestion Latency (p99)** | < 500ms | > 1s over 5m |
| **Delivery Latency (p99)** | < 10s | > 30s over 5m |
| **Alert Loss Rate** | 0% | Any detected loss |
| **Notification Delivery Rate** | 99.9% | < 99.5% over 15m |
| **On-Call Lookup Latency (p99)** | < 100ms | > 500ms over 5m |
| **Escalation Timer Accuracy** | ±1s | > 5s drift |
| **System CPU/Memory** | < 70% | > 85% over 10m |

**Business Metrics**:
- Alerts ingested/sec (per org, per service)
- Alerts deduplicated/sec
- Alerts grouped/sec
- Notifications sent/delivered/failed per channel
- MTTA (Mean Time to Acknowledge) per team/service
- MTTR (Mean Time to Resolve) per team/service
- On-call load (alerts per engineer per week)
- Noise alerts (auto-resolved < 5min, no action taken)

### Logging
- **Format**: Structured JSON (ECS format)
- **Fields**: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `org_id`, `alert_id`, `user_id`, `message`, `context`
- **Sampling**: 100% for ERROR/WARN, 10% for INFO (tail-based for traces)
- **Storage**: CloudWatch Logs (hot 30 days) → S3 (cold 7 years)
- **Correlation**: `trace_id` propagated via HTTP headers (`x-b3-traceid`) and gRPC metadata

### Distributed Tracing
- **Instrumentation**: OpenTelemetry (Go, Lambda, ECS)
- **Backend**: AWS X-Ray (primary) + Jaeger (self-hosted for cross-cloud)
- **Sampling**: 100% for errors, 10% for success, adaptive for high-throughput
- **Key Spans**: HTTP ingress, Kafka produce/consume, DB queries, Redis ops, gRPC calls, Lambda invocations, Step Functions transitions
- **Trace Context Propagation**: W3C TraceContext standard

### Alerting (Platform Self-Monitoring)
| Alert | Condition | Severity | Notification |
|-------|-----------|----------|--------------|
| **Ingestion Down** | No alerts received for 5 min (per integration) | Critical | Page on-call |
| **Kafka Consumer Lag** | Lag > 10,000 for 5 min | Warning | Slack + Email |
| **Redis Memory** | > 85% used | Warning | Slack |
| **Aurora CPU** | > 80% for 10 min | Warning | Slack |
| **Delivery Failure Rate** | > 5% for 15 min | Critical | Page on-call |
| **Step Functions Failures** | > 10 failures in 5 min | Critical | Page on-call |
| **DLQ Growth** | > 100 messages in any DLQ | Warning | Slack |
| **Certificate Expiry** | < 30 days | Warning | Email |

### Operational Recovery

| Scenario | Runbook |
|----------|---------|
| **Kafka Consumer Lag Spike** | 1. Check consumer errors in logs 2. Scale consumer tasks 3. Increase `max.poll.records` 4. If broker issue: restart broker |
| **Redis Memory Pressure** | 1. Check key count vs memory 2. Reduce dedup TTL temporarily 3. Add shard (online resharding) 4. Evict stale grouping keys |
| **Aurora Write Latency** | 1. Check active queries (pg_stat_activity) 2. Kill long-running 3. Check storage IOPS 4. Scale instance class |
| **Notification Provider Outage** | 1. Enable circuit breaker 2. Messages queue in SQS 3. Monitor DLQ 4. Replay after recovery |
| **Region Failover** | 1. Route53 health check triggers 2. Verify Aurora Global DB promotion 3. Warm up Lambda in new region 4. Update DNS weights |
| **Escalation Timer Drift** | 1. Check Step Functions execution history 2. Compare scheduled vs actual 3. If systemic: check Lambda clock sync 4. Restart affected executions |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **Kafka/Kinesis as Event Backbone** | High throughput, durability, replay, ordering per partition, exactly-once semantics | RabbitMQ (lower throughput, no replay), SQS (no ordering guarantee, higher latency), Pulsar (operational complexity) |
| **PostgreSQL/Aurora for Primary Store** | ACID, JSONB, rich indexing, partitioning, mature, Aurora multi-AZ/global | MySQL (weaker JSON), DynamoDB (no transactions across items, expensive at scale), Cassandra (no strong consistency) |
| **Redis for Dedup/Grouping** | Sub-ms latency, data structures (sets, sorted sets), TTL, cluster mode | Memcached (no persistence, no data structures), DynamoDB (higher latency, cost) |
| **Step Functions for Escalation** | Durable timers, visual workflow, built-in retry, serverless, integrates with EventBridge | Custom timer service (operational burden), Temporal (self-hosted complexity), Cron + DB (not durable) |
| **SQS FIFO + Lambda for Notifications** | Provider rate limits, per-message ordering, DLQ, serverless scaling, cost-effective | Direct HTTP (no retry/DLQ), Kafka consumers (manage scaling), ECS tasks (higher cost) |
| **ClickHouse for Analytics** | Columnar, compression, fast aggregations, self-managed on EKS | Athena (query cost at scale), TimescaleDB (slower aggregations), BigQuery (vendor lock-in, cost) |
| **Multi-Region Active-Active** | RTO < 1min, RPO ≈ 0, disaster survival | Active-passive (higher RTO), Single region (no DR) |
| **Fingerprint-Based Deduplication** | Client-controlled, explicit, handles flapping | Server-side content hash (breaks on label changes), time-window only (misses updates) |
| **Grouping by Correlation Key** | Reduces notification noise, single ACK for related alerts | No grouping (alert fatigue), ML-based (v2 complexity) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Single PostgreSQL for Everything** | Write throughput (100M/day) exceeds single-node capacity; analytics queries would impact OLTP |
| **DynamoDB for Alerts** | No native time-range queries, expensive for high write volume, no ACID across items |
| **Custom Timer Service (Redis + Workers)** | Operational complexity, timer drift, no durability, reinventing Step Functions |
| **gRPC for All Internal Communication** | Lambda doesn't support gRPC natively; HTTP/JSON simpler for webhook integrations |
| **WebSocket for Real-Time Dashboard** | Polling (5s) sufficient for dashboard; WebSocket adds connection management complexity |
| **ML-Based Alert Correlation** | High false positive risk, training data requirements, v2 feature |
| **Single Region Deployment** | Doesn't meet RTO/RPO requirements for enterprise customers |

### Bottlenecks & Limitations

| Bottleneck | Current Limit | Mitigation Path |
|------------|---------------|-----------------|
| **Kafka Partition Count** | 64 partitions → max 64 parallel consumers | Increase to 128/256; use consumer group scaling |
| **Aurora Write Throughput** | ~100k writes/sec per writer | Batch inserts, partition pruning, read replicas for queries |
| **Redis Memory for Dedup** | 100M keys ≈ 20GB | TTL tuning, probabilistic dedup (Bloom filter) for high-cardinality |
| **Step Functions History Limit** | 25,000 events per execution | Child workflows for long escalations; archive to S3 |
| **Provider Rate Limits** | Twilio: 1 SMS/sec/number; FCM: 240/min/device | Queue buffering, priority lanes, provider quota requests |
| **Schedule Cache Invalidation** | 5-min TTL → stale on-call for ≤5min | Event-driven invalidation + TTL safety net |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **ML-Based Alert Correlation** | High | Reduce noise by 50%+, auto-root-cause hints |
| **ChatOps Integration (Slack/Teams Bot)** | Medium | ACK/escalate/runbook from chat, incident collaboration |
| **Automated Runbook Execution** | High | One-click remediation for known issues |
| **Predictive On-Call Load Balancing** | Medium | Fair distribution, burnout prevention |
| **Custom Notification Providers SDK** | Medium | Customer-built channels (WhatsApp, Signal, etc.) |
| **Alert Quality Scoring** | Medium | Auto-identify noisy alerts, suggest tuning |
| **Cost Attribution per Team/Service** | Low | FinOps integration, alerting cost visibility |
| **Geo-Distributed Active-Active (5+ regions)** | High | Lower latency for global customers, higher availability |

---

## Interview Summary

### Core Architectural Decisions (Top 5)

1. **Event-Driven Pipeline with Kafka/Kinesis**: Decouples ingestion from processing, provides durability, replay, and horizontal scaling. Chosen over synchronous HTTP chains for resilience to downstream failures.

2. **Fingerprint-Based Deduplication + Correlation Grouping**: Client-provided fingerprint enables explicit dedup; server-side grouping by correlation key reduces notification noise. Redis provides sub-ms dedup lookup with TTL-based expiry.

3. **Step Functions for Escalation Workflows**: Durable timers, visual debugging, built-in retry, and integration with EventBridge make it superior to custom timer services. Each alert gets its own execution for isolation.

4. **Multi-Layer Storage Strategy**: Aurora (OLTP, strong consistency), Redis (cache/dedup), ClickHouse (analytics), S3 (archive). Each store optimized for its access pattern.

5. **SQS FIFO + Lambda for Notification Delivery**: Isolates provider failures, handles rate limits via queue buffering, provides DLQ for poison messages, and scales serverlessly per channel.

### Biggest Technical Challenges

1. **Zero Alert Loss at Scale**: Achieved via `acks=all` Kafka produce, idempotent consumers, transactional outbox pattern (DB + Kafka in same transaction), and DLQ with replay tooling.

2. **Sub-10s End-to-End Latency**: Optimized via batching (Kafka produce/consume), connection pooling, Lambda provisioned concurrency, Redis caching, and async notification dispatch.

3. **On-Call Correctness Under Concurrency**: Schedule cache with 5-min TTL + EventBridge invalidation + gRPC strong consistency for lookups. Optimistic locking on ACK prevents race conditions.

4. **Multi-Region Active-Active with RPO=0**: Aurora Global Database for synchronous replication within region, asynchronous cross-region; Route53 health checks for <60s failover.

5. **Notification Provider Heterogeneity**: Unified abstraction via channel-specific SQS FIFO queues + Lambda adapters. Each provider isolated; circuit breaker prevents cascade.

### Key Trade-offs

| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Latency** | Eventual for ingestion/analytics; Strong for scheduling/escalation | Ingestion 202 Accepted (not 200 OK with full result) |
| **Build vs Buy (Escalation)** | Step Functions (managed) | Vendor lock-in, less control over timer precision |
| **Dedup Window** | 6 hours (configurable) | Longer window = more memory; shorter = missed dedup |
| **Grouping Aggressiveness** | Correlation key + 5-min window | Over-grouping may hide distinct alerts; under-grouping = noise |
| **Multi-Region Cost** | 3 regions active-active | 3x infrastructure cost vs single region |

### Potential Follow-up Questions

1. **How would you handle a "thundering herd" when a major outage generates 100x normal alert volume?**
   - Auto-scaling on Kafka consumer lag, ingestion service, and routing service
   - Rate limiting at API Gateway (per integration + global)
   - Alert grouping suppresses correlated notifications
   - Circuit breakers on notification providers
   - Priority queue for critical alerts (separate Kafka topic)

2. **How do you ensure exactly-once notification delivery?**
   - At-least-once delivery + idempotency keys (alert_id + channel + attempt)
   - Dispatcher checks DynamoDB before enqueueing to SQS
   - Provider-level dedup where supported (Twilio Message SID, FCM collapse_key)
   - DLQ for manual reconciliation

3. **What happens if the Schedule Service is down during an alert?**
   - Redis cache serves stale on-call for up to 5 minutes (TTL)
   - Fallback: escalation policy can specify static fallback user/team
   - Circuit breaker on Schedule Service gRPC calls
   - Alert on-call if schedule lookup fails repeatedly

4. **How would you implement "maintenance windows" that suppress alerts?**
   - Maintenance window CRUD in Management API (schedule + service/label selectors)
   - Ingestion service checks windows before queuing (Redis cache of active windows)
   - Suppressed alerts still persisted with status=suppressed for audit
   - Separate `alert.suppressed` event for analytics

5. **How do you handle time zones correctly for on-call schedules?**
   - All timestamps stored in UTC (PostgreSQL `timestamptz`)
   - Schedule defines timezone (IANA tz database)
   - Schedule Service computes on-call in schedule's timezone
   - User preferences include timezone for notification timing
   - Daylight saving transitions handled by IANA tz data (no manual offset math)

---

*Document Version: 1.0*  
*Generated following Generic_format.md template*  
*Sources: grokking-system-design, awesome-system-design, system-design-primer, system-design-explainer/docs/NOTES.md*