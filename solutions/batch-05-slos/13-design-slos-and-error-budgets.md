# System Design: SLOs and Error Budgets for a Backend Service

## 1. Problem Understanding

### Problem Statement
Design a comprehensive Service Level Objective (SLO) and Error Budget management platform for backend services. The system enables engineering teams to define Service Level Indicators (SLIs), set SLO targets, track error budget consumption in real-time, configure multi-window burn rate alerting, and generate compliance reports. It serves as the observability backbone for reliability engineering, connecting metrics infrastructure to actionable alerting and business-level reliability decisions.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| Who are the primary users? | Platform/SRE teams, service owners, engineering managers, incident responders |
| What SLI types are supported? | Latency (request duration), Availability (success rate), Quality (correctness/freshness), Throughput (QPS capacity) |
| How are SLIs computed? | From Prometheus/Thanos metrics via PromQL queries; support for ratio, histogram, and counter-based SLIs |
| What SLO time windows? | Rolling 7d, 30d, 90d windows; calendar-aligned monthly/quarterly windows |
| How is error budget calculated? | `Error Budget = (1 - SLO Target) × Total Events` for ratio SLIs; `Good Events = Total Events × SLO Target` |
| What burn rate alerting? | Multi-window, multi-burn-rate (1h/5m, 6h/1h, 1d/6h, 3d/1d) per Google SRE workbook |
| Alert routing? | Paging (critical burn) vs ticketing (warning burn); integration with PagerDuty, Opsgenie, Slack, email |
| Multi-tenancy? | Yes — per-service, per-team, per-environment isolation with RBAC |
| Historical retention? | 13 months for compliance; 30 days hot, 13 months cold (S3/ClickHouse) |
| Integration points? | Prometheus/Thanos, Grafana, Kubernetes, CI/CD (deployment markers), incident management |

### Scope & Assumptions
**In Scope:**
- SLI definition, validation, and registration API
- SLO CRUD with versioning and rollback
- Real-time error budget computation and burn rate tracking
- Multi-window burn rate alerting with configurable thresholds
- Alert policy management (paging vs ticketing, notification channels)
- SLO dashboard and reporting (compliance, burn down, error budget remaining)
- Deployment marker correlation (deployments as annotations on burn charts)
- SLO hierarchy (service → dependency → business journey)

**Out of Scope:**
- Metrics collection agents (assumes Prometheus/OTel already deployed)
- Log aggregation (separate logging platform)
- Distributed tracing (separate tracing platform)
- Chaos engineering / fault injection
- Capacity planning / auto-scaling decisions
- Cost optimization recommendations

### Actors / User Roles
| Role | Responsibilities |
|------|------------------|
| **Service Owner** | Defines SLIs/SLOs for their service, reviews burn rate alerts, owns error budget decisions |
| **Platform/SRE Engineer** | Manages platform config, global alert policies, multi-window burn rate templates |
| **Engineering Manager** | Reviews SLO compliance reports, approves error budget spend for releases |
| **Incident Responder** | Receives pages/tickets, acknowledges, resolves, runs postmortems |
| **Auditor/Compliance** | Reviews historical SLO reports for SOC2, ISO, customer contracts |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | Register SLIs with PromQL queries, label filters, and validation | P0 |
| FR-2 | Create/update/delete SLOs with target, time window, and SLI binding | P0 |
| FR-3 | Compute error budget remaining and burn rate in real-time (≤30s latency) | P0 |
| FR-4 | Multi-window, multi-burn-rate alert evaluation (1h/5m, 6h/1h, 1d/6h, 3d/1d) | P0 |
| FR-5 | Alert policies: paging (fast burn) vs ticketing (slow burn) with escalation | P0 |
| FR-6 | Notification channels: PagerDuty, Opsgenie, Slack, Email, Webhook | P0 |
| FR-7 | SLO dashboard: error budget remaining, burn down chart, compliance % | P0 |
| FR-8 | Deployment marker correlation on burn rate charts | P1 |
| FR-9 | SLO hierarchy: service → dependency → business journey rollup | P1 |
| FR-10 | Historical reporting: weekly/monthly/quarterly compliance reports | P1 |
| FR-11 | RBAC: per-service, per-team, per-environment access control | P1 |
| FR-12 | SLO versioning with rollback and change audit trail | P1 |
| FR-13 | API for CI/CD integration: deployment annotations, SLO gate checks | P2 |
| FR-14 | Export: Prometheus metrics for error budget, burn rate, compliance | P2 |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Availability** | SLO platform itself must be highly available | 99.95% (multi-AZ) |
| **Latency** | Error budget query (p99) | < 500ms |
| **Latency** | Burn rate alert evaluation cycle | < 30s end-to-end |
| **Latency** | Dashboard load (p95) | < 2s |
| **Throughput** | SLI evaluation (metrics queries/sec) | 10,000 QPS |
| **Throughput** | Alert evaluations per minute | 100,000 |
| **Scalability** | Services monitored | 10,000+ |
| **Scalability** | SLOs per service | 50 |
| **Scalability** | Alert policies | 5,000 |
| **Consistency** | SLO config writes | Strong (PostgreSQL) |
| **Consistency** | Error budget reads | Eventual (≤30s staleness OK) |
| **Durability** | SLO config & audit log | 13 months, multi-region |
| **Durability** | Metrics data | 30 days hot, 13 months cold |

### Out of Scope
- Metrics ingestion pipeline (assumes Prometheus/Thanos)
- Log storage and query
- Trace storage and query
- Automated remediation / self-healing
- Cost attribution / FinOps integration
- ML-based anomaly detection (rule-based only)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Services monitored | 10,000 | Large org (Netflix/Google scale) |
| SLOs per service | 20 (avg) | Latency p50/p95/p99, availability, quality |
| Total SLOs | 200,000 | 10,000 × 20 |
| Alert policies | 5,000 | ~1 per 4 SLOs (some share policies) |
| Teams | 500 | Conway's law: ~20 services/team |
| Dashboard users (DAU) | 2,000 | SREs, service owners, managers |
| API requests/day (config) | 500,000 | CRUD + CI/CD integration |
| Alert evaluations/min | 100,000 | 200k SLOs × 4 windows / 8 min cycle |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| SLO/Alert config writes | 1% | Infrequent changes |
| Error budget reads (API) | 40% | Dashboards, CI/CD gates |
| Burn rate computation | 50% | Continuous background jobs |
| Alert evaluation | 9% | Scheduled every 30-60s |
| Reporting/export | <1% | Batch jobs |

### Storage Estimation
| Data Type | Daily Growth | 30-Day Hot | 13-Month Cold | Notes |
|-----------|--------------|------------|---------------|-------|
| SLO Config (PostgreSQL) | 10 MB | 300 MB | 1.3 GB | JSONB for flexible schema |
| Audit Log (PostgreSQL) | 50 MB | 1.5 GB | 6.5 GB | Immutable, append-only |
| Error Budget Snapshots (ClickHouse) | 2 GB | 60 GB | 780 GB | 200k SLOs × 144 snapshots/day × ~500 bytes |
| Burn Rate History (ClickHouse) | 5 GB | 150 GB | 1.9 TB | 200k SLOs × 4 windows × 1440/min × ~200 bytes |
| Alert Events (ClickHouse) | 1 GB | 30 GB | 390 GB | Fired/resolved/acknowledged |
| Deployment Markers (PostgreSQL) | 5 MB | 150 MB | 650 MB | ~10k deploys/day |

**Total Hot (30d):** ~242 GB (ClickHouse) + ~2 GB (PostgreSQL)  
**Total Cold (13mo):** ~3.1 TB (ClickHouse/S3) + ~8.5 GB (PostgreSQL)

### Bandwidth Estimation
| Path | Ingress | Egress | Notes |
|------|---------|--------|-------|
| PromQL queries to Thanos | 50 MB/s | 200 MB/s | 10k QPS × 5 KB req / 20 KB resp |
| Alert notifications | — | 10 MB/s | 100k alerts/min × 1 KB |
| Dashboard API | 5 MB/s | 50 MB/s | 2k DAU × 25 req/session |
| CI/CD webhooks | 1 MB/s | — | 500k req/day |
| Cross-region replication | 100 MB/s | 100 MB/s | Multi-AZ PostgreSQL + ClickHouse |

### Key Observations
1. **Write-heavy on metrics computation** — Burn rate evaluation is continuous background work, not user-driven
2. **ClickHouse for time-series** — Columnar compression (10:1) essential for 3 TB cold storage
3. **PostgreSQL for config** — Strong consistency, RBAC, audit trails need relational model
4. **30s evaluation latency** — Requires pre-aggregated materialized views in ClickHouse, not raw PromQL per evaluation
5. **Multi-window burn rate** — 4 windows × 200k SLOs = 800k concurrent evaluations; needs horizontal scaling

---

## 4. API Design

### Core Endpoints

#### SLI Management
```
POST   /api/v1/slis                          # Register SLI
GET    /api/v1/slis                          # List SLIs (filter: service, type, owner)
GET    /api/v1/slis/{sli_id}                 # Get SLI details
PUT    /api/v1/slis/{sli_id}                 # Update SLI (creates new version)
DELETE /api/v1/slis/{sli_id}                 # Delete SLI (soft delete)
POST   /api/v1/slis/{sli_id}/validate        # Validate PromQL syntax & labels
```

#### SLO Management
```
POST   /api/v1/slos                          # Create SLO
GET    /api/v1/slos                          # List SLOs (filter: service, team, status)
GET    /api/v1/slos/{slo_id}                 # Get SLO with current error budget
PUT    /api/v1/slos/{slo_id}                 # Update SLO (versioned)
DELETE /api/v1/slos/{slo_id}                 # Delete SLO
GET    /api/v1/slos/{slo_id}/versions        # List SLO versions
POST   /api/v1/slos/{slo_id}/rollback        # Rollback to version
GET    /api/v1/slos/{slo_id}/error-budget    # Current error budget status
GET    /api/v1/slos/{slo_id}/burn-rate       # Current burn rates (all windows)
GET    /api/v1/slos/{slo_id}/compliance      # Compliance % over time range
```

#### Alert Policy Management
```
POST   /api/v1/alert-policies                # Create alert policy
GET    /api/v1/alert-policies                # List policies
GET    /api/v1/alert-policies/{policy_id}    # Get policy details
PUT    /api/v1/alert-policies/{policy_id}    # Update policy
DELETE /api/v1/alert-policies/{policy_id}    # Delete policy
POST   /api/v1/alert-policies/{policy_id}/test  # Test policy against historical data
```

#### Alert Events
```
GET    /api/v1/alerts                        # List alerts (filter: status, severity, service)
GET    /api/v1/alerts/{alert_id}             # Get alert details
POST   /api/v1/alerts/{alert_id}/acknowledge # Acknowledge alert
POST   /api/v1/alerts/{alert_id}/resolve     # Resolve alert
POST   /api/v1/alerts/{alert_id}/silence     # Silence alert (with duration)
```

#### Deployment Markers
```
POST   /api/v1/deployments                   # Record deployment (CI/CD webhook)
GET    /api/v1/deployments                   # List deployments (filter: service, env, time)
GET    /api/v1/services/{service_id}/deployments  # Deployments for service
```

#### Reporting
```
GET    /api/v1/reports/compliance            # Compliance report (weekly/monthly/quarterly)
GET    /api/v1/reports/error-budget          # Error budget burn down report
GET    /api/v1/reports/burn-rate             # Burn rate history report
POST   /api/v1/reports/generate              # Trigger async report generation
GET    /api/v1/reports/{report_id}           # Get report status/result
```

#### SLO Hierarchy
```
POST   /api/v1/hierarchy/nodes               # Create hierarchy node (service, journey, dependency)
GET    /api/v1/hierarchy/nodes/{node_id}     # Get node with rolled-up SLO
GET    /api/v1/hierarchy/tree                # Get full hierarchy tree
PUT    /api/v1/hierarchy/nodes/{node_id}     # Update node (add/remove children)
```

### Request / Response Examples

#### Create SLI
```json
POST /api/v1/slis
{
  "name": "http_request_latency_p99",
  "service": "payment-api",
  "type": "latency",
  "description": "P99 latency of HTTP requests",
  "promql": "histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket{service=\"payment-api\"}[5m])))",
  "good_query": "histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket{service=\"payment-api\",le=\"0.5\"}[5m])))",
  "total_query": "sum(rate(http_request_duration_seconds_count{service=\"payment-api\"}[5m]))",
  "threshold": 0.5,
  "unit": "seconds",
  "labels": {"environment": "prod", "team": "payments"}
}
```

#### Create SLO
```json
POST /api/v1/slos
{
  "name": "payment-api-latency-p99",
  "service": "payment-api",
  "sli_id": "sli_abc123",
  "target": 0.999,
  "time_window": "rolling_30d",
  "calendar_aligned": false,
  "alert_policy_id": "policy_xyz789",
  "description": "P99 latency < 500ms for 99.9% of requests over 30 days",
  "labels": {"tier": "1", "criticality": "high"}
}
```

#### Error Budget Response
```json
GET /api/v1/slos/slo_abc123/error-budget
{
  "slo_id": "slo_abc123",
  "slo_name": "payment-api-latency-p99",
  "target": 0.999,
  "time_window": "rolling_30d",
  "window_start": "2024-11-05T00:00:00Z",
  "window_end": "2024-12-05T00:00:00Z",
  "total_events": 2592000000,
  "good_events": 2589408000,
  "bad_events": 2592000,
  "error_budget_total": 2592000,
  "error_budget_consumed": 2592000,
  "error_budget_remaining": 0,
  "error_budget_remaining_pct": 0.0,
  "burn_rate_1h_5m": 12.5,
  "burn_rate_6h_1h": 8.2,
  "burn_rate_1d_6h": 3.1,
  "burn_rate_3d_1d": 1.8,
  "status": "exhausted",
  "last_updated": "2024-12-05T10:30:00Z"
}
```

#### Burn Rate Alert Policy
```json
POST /api/v1/alert-policies
{
  "name": "critical-service-burn-rate",
  "description": "Multi-window burn rate for tier-1 services",
  "rules": [
    {
      "window_short": "5m",
      "window_long": "1h",
      "burn_rate_threshold": 14.4,
      "severity": "critical",
      "notification_channel": "pagerduty-critical",
      "description": "Fast burn: 2% budget in 1h (14.4x)"
    },
    {
      "window_short": "1h",
      "window_long": "6h",
      "burn_rate_threshold": 6.0,
      "severity": "critical",
      "notification_channel": "pagerduty-critical",
      "description": "Fast burn: 5% budget in 6h (6x)"
    },
    {
      "window_short": "6h",
      "window_long": "1d",
      "burn_rate_threshold": 3.0,
      "severity": "warning",
      "notification_channel": "slack-warning",
      "description": "Slow burn: 10% budget in 1d (3x)"
    },
    {
      "window_short": "1d",
      "window_long": "3d",
      "burn_rate_threshold": 1.0,
      "severity": "warning",
      "notification_channel": "slack-warning",
      "description": "Slow burn: 25% budget in 3d (1x)"
    }
  ],
  "cooldown": "15m",
  "group_by": ["service", "slo"],
  "labels": {"tier": "1"}
}
```

### Authentication / Authorization
- **Authentication**: JWT via OAuth2/OIDC (corporate IdP: Okta, Azure AD, Google Workspace)
- **Authorization**: RBAC with roles: `admin`, `platform-engineer`, `service-owner`, `viewer`, `incident-responder`
- **Resource-level permissions**: Team-scoped (service labels), environment-scoped (prod/staging)
- **API Keys**: For CI/CD integration (scoped to deployment markers + SLO gate checks)

### Pagination / Filtering
- List endpoints: `?page=1&page_size=50&sort=created_at:desc`
- Filter: `?service=payment-api&team=payments&status=active&tier=1`
- Time range: `?start=2024-11-01T00:00:00Z&end=2024-12-01T00:00:00Z`

### Idempotency
- Deployment markers: `Idempotency-Key` header (deployment ID) prevents duplicate recordings
- Alert acknowledgment: Idempotent by alert ID + user ID
- SLO gate checks: Idempotent by pipeline run ID

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| 400 | Invalid PromQL, missing required fields | No |
| 401 | Invalid/expired token | No (re-auth) |
| 403 | Insufficient permissions for resource | No |
| 404 | SLI/SLO/Policy not found | No |
| 409 | Version conflict (optimistic locking) | Yes (retry with latest version) |
| 422 | Validation failed (threshold out of range) | No |
| 429 | Rate limited (config API: 100/min) | Yes (exponential backoff) |
| 500 | Internal error (Thanos query timeout) | Yes |
| 503 | Thanos/ClickHouse unavailable | Yes |

---

## 5. Data Model & Database Design

### Core Entities

```mermaid
erDiagram
    SERVICE ||--o{ SLI : has
    SERVICE ||--o{ SLO : owns
    SERVICE ||--o{ DEPLOYMENT : deploys
    SLI ||--o{ SLO : defines
    SLO ||--o{ SLO_VERSION : versions
    SLO ||--o{ ERROR_BUDGET_SNAPSHOT : tracks
    SLO ||--o{ BURN_RATE_HISTORY : measures
    ALERT_POLICY ||--o{ ALERT_RULE : contains
    ALERT_POLICY }|--o{ SLO : monitors
    ALERT_EVENT }|--o{ ALERT_POLICY : triggers
    ALERT_EVENT }|--o{ SLO : relates
    HIERARCHY_NODE ||--o{ HIERARCHY_NODE : parent_child
    HIERARCHY_NODE ||--o{ SLO : rolls_up
    TEAM ||--o{ SERVICE : owns
    USER ||--o{ TEAM : member_of
```

### Database Selection

| Data Type | Store | Justification |
|-----------|-------|---------------|
| **SLO/SLI/Alert Config** | PostgreSQL (Aurora) | Strong consistency, ACID, RBAC, JSONB for flexible schema, audit triggers, foreign keys |
| **Audit Log** | PostgreSQL (Aurora) | Immutable, append-only, transactional with config changes |
| **Error Budget Snapshots** | ClickHouse | Columnar, 10:1 compression, fast aggregations, TTL for tiered storage |
| **Burn Rate History** | ClickHouse | High write throughput (800k inserts/min), time-series optimized, materialized views |
| **Alert Events** | ClickHouse | Append-only, fast filtering by time/service/severity, retention policies |
| **Deployment Markers** | PostgreSQL | Relational, low volume, joins with SLO config |
| **Hierarchy** | PostgreSQL | Recursive CTEs for tree traversal, ACID for moves |
| **Hot Metrics Cache** | Redis Cluster | Sub-ms latency for dashboard queries, TTL-based eviction |
| **Cold Storage** | S3 (Parquet) | ClickHouse tiered storage, 13-month compliance, Athena queryable |

### Schema Design

#### PostgreSQL (Aurora) — Config & Metadata

```sql
-- Services
CREATE TABLE services (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL UNIQUE,
    display_name    VARCHAR(255),
    description     TEXT,
    team_id         UUID NOT NULL REFERENCES teams(id),
    environment     VARCHAR(50) NOT NULL DEFAULT 'prod', -- prod, staging, canary
    tier            INT NOT NULL DEFAULT 3, -- 1=critical, 2=important, 3=standard
    labels          JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ
);
CREATE INDEX idx_services_team_env ON services(team_id, environment);
CREATE INDEX idx_services_labels ON services USING GIN(labels);

-- Teams
CREATE TABLE teams (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL UNIQUE,
    display_name    VARCHAR(255),
    slack_channel   VARCHAR(255),
    pagerduty_service_key VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- SLIs
CREATE TABLE slis (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    service_id      UUID NOT NULL REFERENCES services(id),
    name            VARCHAR(255) NOT NULL,
    type            VARCHAR(50) NOT NULL, -- latency, availability, quality, throughput
    description     TEXT,
    promql          TEXT NOT NULL, -- Full PromQL for SLI computation
    good_query      TEXT, -- Optional: explicit good events query
    total_query     TEXT, -- Optional: explicit total events query
    threshold       DOUBLE PRECISION, -- For latency: threshold in seconds
    unit            VARCHAR(50), -- seconds, percent, count
    labels          JSONB NOT NULL DEFAULT '{}',
    version         INT NOT NULL DEFAULT 1,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (service_id, name, version)
);
CREATE INDEX idx_slis_service_active ON slis(service_id, is_active);

-- SLOs
CREATE TABLE slos (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    service_id          UUID NOT NULL REFERENCES services(id),
    sli_id              UUID NOT NULL REFERENCES slis(id),
    name                VARCHAR(255) NOT NULL,
    target              DOUBLE PRECISION NOT NULL CHECK (target > 0 AND target < 1),
    time_window         VARCHAR(50) NOT NULL, -- rolling_7d, rolling_30d, rolling_90d, calendar_monthly, calendar_quarterly
    calendar_aligned    BOOLEAN NOT NULL DEFAULT false,
    alert_policy_id     UUID REFERENCES alert_policies(id),
    description         TEXT,
    labels              JSONB NOT NULL DEFAULT '{}',
    version             INT NOT NULL DEFAULT 1,
    is_active           BOOLEAN NOT NULL DEFAULT true,
    created_by          UUID NOT NULL REFERENCES users(id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (service_id, name, version)
);
CREATE INDEX idx_slos_service_active ON slos(service_id, is_active);
CREATE INDEX idx_slos_alert_policy ON slos(alert_policy_id);

-- SLO Versions (Audit)
CREATE TABLE slo_versions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    slo_id          UUID NOT NULL REFERENCES slos(id),
    version         INT NOT NULL,
    target          DOUBLE PRECISION NOT NULL,
    time_window     VARCHAR(50) NOT NULL,
    alert_policy_id UUID REFERENCES alert_policies(id),
    labels          JSONB NOT NULL,
    changed_by      UUID NOT NULL REFERENCES users(id),
    change_reason   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (slo_id, version)
);

-- Alert Policies
CREATE TABLE alert_policies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL UNIQUE,
    description     TEXT,
    rules           JSONB NOT NULL, -- Array of burn rate rules
    cooldown        INTERVAL NOT NULL DEFAULT '15m',
    group_by        TEXT[] NOT NULL DEFAULT '{}', -- e.g., ['service', 'slo']
    labels          JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Alert Rules (denormalized for querying)
CREATE TABLE alert_rules (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    policy_id               UUID NOT NULL REFERENCES alert_policies(id),
    window_short            INTERVAL NOT NULL, -- 5m, 1h, 6h, 1d
    window_long             INTERVAL NOT NULL, -- 1h, 6h, 1d, 3d
    burn_rate_threshold     DOUBLE PRECISION NOT NULL,
    severity                VARCHAR(20) NOT NULL, -- critical, warning, info
    notification_channel_id UUID NOT NULL REFERENCES notification_channels(id),
    description             TEXT,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Notification Channels
CREATE TABLE notification_channels (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL UNIQUE,
    type            VARCHAR(50) NOT NULL, -- pagerduty, opsgenie, slack, email, webhook
    config          JSONB NOT NULL, -- API keys, webhook URLs, channel IDs
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Alert Events
CREATE TABLE alert_events (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    policy_id               UUID NOT NULL REFERENCES alert_policies(id),
    rule_id                 UUID NOT NULL REFERENCES alert_rules(id),
    slo_id                  UUID NOT NULL REFERENCES slos(id),
    service_id              UUID NOT NULL REFERENCES services(id),
    severity                VARCHAR(20) NOT NULL,
    status                  VARCHAR(20) NOT NULL DEFAULT 'firing', -- firing, acknowledged, resolved, silenced
    burn_rate               DOUBLE PRECISION NOT NULL,
    threshold               DOUBLE PRECISION NOT NULL,
    window_short            INTERVAL NOT NULL,
    window_long             INTERVAL NOT NULL,
    error_budget_remaining_pct DOUBLE PRECISION,
    message                 TEXT,
    labels                  JSONB NOT NULL DEFAULT '{}',
    starts_at               TIMESTAMPTZ NOT NULL,
    ends_at                 TIMESTAMPTZ,
    acknowledged_by         UUID REFERENCES users(id),
    acknowledged_at         TIMESTAMPTZ,
    resolved_by             UUID REFERENCES users(id),
    resolved_at             TIMESTAMPTZ,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_alert_events_status ON alert_events(status, severity);
CREATE INDEX idx_alert_events_service_time ON alert_events(service_id, starts_at DESC);
CREATE INDEX idx_alert_events_slo_time ON alert_events(slo_id, starts_at DESC);

-- Deployments
CREATE TABLE deployments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    service_id      UUID NOT NULL REFERENCES services(id),
    environment     VARCHAR(50) NOT NULL,
    version         VARCHAR(255) NOT NULL, -- git sha, semver, docker tag
    deployer        VARCHAR(255), -- user or CI/CD system
    pipeline_url    TEXT,
    commit_sha      VARCHAR(64),
    branch          VARCHAR(255),
    started_at      TIMESTAMPTZ NOT NULL,
    finished_at     TIMESTAMPTZ,
    status          VARCHAR(20) NOT NULL, -- success, failed, rolled_back
    labels          JSONB NOT NULL DEFAULT '{}',
    idempotency_key VARCHAR(255) UNIQUE, -- Prevents duplicates
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_deployments_service_time ON deployments(service_id, started_at DESC);
CREATE INDEX idx_deployments_idempotency ON deployments(idempotency_key);

-- Hierarchy Nodes
CREATE TABLE hierarchy_nodes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    type            VARCHAR(50) NOT NULL, -- service, journey, dependency, business_unit
    parent_id       UUID REFERENCES hierarchy_nodes(id),
    service_id      UUID REFERENCES services(id), -- Leaf nodes link to service
    labels          JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_hierarchy_parent ON hierarchy_nodes(parent_id);

-- Users (minimal, auth handled by IdP)
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) NOT NULL UNIQUE,
    name            VARCHAR(255),
    avatar_url      TEXT,
    role            VARCHAR(50) NOT NULL DEFAULT 'viewer', -- admin, platform-engineer, service-owner, viewer, incident-responder
    team_id         UUID REFERENCES teams(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Audit Log (generic)
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resource_type   VARCHAR(50) NOT NULL, -- slo, sli, alert_policy, hierarchy_node
    resource_id     UUID NOT NULL,
    action          VARCHAR(50) NOT NULL, -- create, update, delete, rollback
    actor_id        UUID NOT NULL REFERENCES users(id),
    before          JSONB,
    after           JSONB,
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_audit_resource ON audit_log(resource_type, resource_id, created_at DESC);
CREATE INDEX idx_audit_actor ON audit_log(actor_id, created_at DESC);
```

#### ClickHouse — Time-Series Analytics

```sql
-- Error Budget Snapshots (one per SLO per evaluation cycle ~5min)
CREATE TABLE error_budget_snapshots (
    slo_id                  UUID,
    service_id              UUID,
    team_id                 UUID,
    timestamp               DateTime64(3),
    window_start            DateTime64(3),
    window_end              DateTime64(3),
    time_window             LowCardinality(String), -- rolling_30d, etc.
    target                  Float64,
    total_events            UInt64,
    good_events             UInt64,
    bad_events              UInt64,
    error_budget_total      UInt64,
    error_budget_consumed   UInt64,
    error_budget_remaining  UInt64,
    error_budget_remaining_pct Float64,
    status                  LowCardinality(String), -- healthy, warning, critical, exhausted
    burn_rate_1h_5m         Float64,
    burn_rate_6h_1h         Float64,
    burn_rate_1d_6h         Float64,
    burn_rate_3d_1d         Float64
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (slo_id, timestamp)
TTL timestamp + INTERVAL 13 MONTH TO VOLUME 'cold', timestamp + INTERVAL 30 DAY TO VOLUME 'hot'
SETTINGS index_granularity = 8192;

-- Burn Rate History (high resolution, per evaluation)
CREATE TABLE burn_rate_history (
    slo_id                  UUID,
    service_id              UUID,
    team_id                 UUID,
    timestamp               DateTime64(3),
    window_short            LowCardinality(String), -- 5m, 1h, 6h, 1d
    window_long             LowCardinality(String), -- 1h, 6h, 1d, 3d
    burn_rate               Float64,
    threshold               Float64,
    is_alerting             UInt8,
    error_budget_remaining_pct Float64
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (slo_id, window_short, window_long, timestamp)
TTL timestamp + INTERVAL 13 MONTH TO VOLUME 'cold', timestamp + INTERVAL 7 DAY TO VOLUME 'hot'
SETTINGS index_granularity = 8192;

-- Materialized View: Pre-aggregated burn rates for dashboards
CREATE MATERIALIZED VIEW burn_rate_agg_1m
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (slo_id, window_short, window_long, timestamp)
AS SELECT
    slo_id,
    service_id,
    team_id,
    toStartOfMinute(timestamp) as timestamp,
    window_short,
    window_long,
    avg(burn_rate) as avg_burn_rate,
    max(burn_rate) as max_burn_rate,
    min(burn_rate) as min_burn_rate,
    count() as sample_count,
    max(is_alerting) as was_alerting
FROM burn_rate_history
GROUP BY slo_id, service_id, team_id, timestamp, window_short, window_long;

-- Alert Events (denormalized for fast querying)
CREATE TABLE alert_events_ch (
    id                      UUID,
    policy_id               UUID,
    rule_id                 UUID,
    slo_id                  UUID,
    service_id              UUID,
    team_id                 UUID,
    severity                LowCardinality(String),
    status                  LowCardinality(String),
    burn_rate               Float64,
    threshold               Float64,
    window_short            LowCardinality(String),
    window_long             LowCardinality(String),
    error_budget_remaining_pct Float64,
    message                 String,
    labels                  Map(String, String),
    starts_at               DateTime64(3),
    ends_at                 Nullable(DateTime64(3)),
    acknowledged_at         Nullable(DateTime64(3)),
    resolved_at             Nullable(DateTime64(3)),
    created_at              DateTime64(3)
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(starts_at)
ORDER BY (service_id, severity, starts_at)
TTL starts_at + INTERVAL 13 MONTH TO VOLUME 'cold', starts_at + INTERVAL 30 DAY TO VOLUME 'hot'
SETTINGS index_granularity = 8192;

-- SLO Compliance Daily Rollup (for reports)
CREATE TABLE slo_compliance_daily (
    slo_id                  UUID,
    service_id              UUID,
    team_id                 UUID,
    date                    Date,
    time_window             LowCardinality(String),
    target                  Float64,
    compliance_pct          Float64, -- % of time SLO was met
    error_budget_remaining_pct_avg Float64,
    error_budget_remaining_pct_min Float64,
    max_burn_rate_1h_5m     Float64,
    max_burn_rate_6h_1h     Float64,
    max_burn_rate_1d_6h     Float64,
    max_burn_rate_3d_1d     Float64,
    alert_count_critical    UInt32,
    alert_count_warning     UInt32,
    deployment_count        UInt32
) ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(date)
ORDER BY (slo_id, date)
TTL date + INTERVAL 13 MONTH
SETTINGS index_granularity = 8192;
```

### Indexing Strategy

| Table | Index | Purpose |
|-------|-------|---------|
| `services` | `(team_id, environment)` | Team-scoped service listing |
| `services` | `GIN(labels)` | Label-based filtering |
| `slis` | `(service_id, is_active)` | Active SLIs for service |
| `slos` | `(service_id, is_active)` | Active SLOs for service |
| `slos` | `(alert_policy_id)` | Reverse lookup for policy changes |
| `alert_events` | `(status, severity)` | Active alert dashboard |
| `alert_events` | `(service_id, starts_at DESC)` | Service alert history |
| `alert_events` | `(slo_id, starts_at DESC)` | SLO alert history |
| `deployments` | `(service_id, started_at DESC)` | Deployment timeline |
| `deployments` | `(idempotency_key)` | Deduplication |
| `hierarchy_nodes` | `(parent_id)` | Tree traversal |
| `audit_log` | `(resource_type, resource_id, created_at DESC)` | Resource audit trail |
| `audit_log` | `(actor_id, created_at DESC)` | User activity |
| ClickHouse tables | `PARTITION BY toYYYYMM(timestamp)` | Time-based partition pruning |
| ClickHouse tables | `ORDER BY (slo_id, timestamp)` | SLO-scoped time-range queries |

### Partitioning / Sharding

**PostgreSQL (Aurora):**
- Single writer instance (Aurora provisioned or Serverless v2)
- Read replicas for dashboard queries (up to 15)
- No sharding needed: config data < 10 GB, connection pooling via PgBouncer
- Multi-AZ deployment for 99.95% availability

**ClickHouse:**
- **Sharding key**: `slo_id` (consistent hashing across 6-12 shards)
- **Replication**: 3 replicas per shard (ClickHouse Keeper/ZooKeeper)
- **Partitioning**: Monthly partitions (`toYYYYMM(timestamp)`)
- **Tiered storage**: Hot (NVMe, 30 days) → Cold (S3, 13 months)
- **Cluster**: 3 AZs, 2 shards per AZ = 6 shards × 3 replicas = 18 nodes

**Redis Cluster:**
- 6 shards, 3 replicas each
- Keys: `slo:{slo_id}:budget` (TTL 5min), `slo:{slo_id}:burn_rate:{window}` (TTL 1min)
- Used for dashboard real-time reads; source of truth is ClickHouse

### Data Lifecycle

| Data | Hot Retention | Cold Retention | Disposition |
|------|---------------|----------------|-------------|
| SLO/SLI Config | Forever | Forever | Never deleted (soft delete only) |
| Audit Log | 13 months | 7 years (S3/Glacier) | Compliance archive |
| Error Budget Snapshots | 30 days | 13 months | Drop after 13 months |
| Burn Rate History | 7 days | 13 months | Drop after 13 months |
| Alert Events | 30 days | 13 months | Drop after 13 months |
| Deployment Markers | 13 months | 7 years | Compliance archive |
| Compliance Daily Rollups | 13 months | 7 years | Long-term reporting |

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph Clients["Clients & Integrations"]
        UI[Web Dashboard]
        CLI[CLI Tool]
        CICD[CI/CD Pipelines]
        GRAFANA[Grafana Dashboards]
        ALERTMGR[Alertmanager]
    end

    subgraph Edge["Edge Layer"]
        LB[Load Balancer]
        API_GW[API Gateway\nAuth, Rate Limit, Routing]
    end

    subgraph Core["Core Services"]
        SLI_SVC[SLI Service\nRegister, Validate, Version]
        SLO_SVC[SLO Service\nCRUD, Versioning, Hierarchy]
        BUDGET_SVC[Error Budget Service\nCompute, Snapshots, Burn Rate]
        ALERT_SVC[Alert Evaluation Service\nMulti-window Burn Rate]
        NOTIF_SVC[Notification Service\nRoute, Dedupe, Escalate]
        DEPLOY_SVC[Deployment Service\nMarkers, Correlation]
        REPORT_SVC[Reporting Service\nCompliance, Burn Down]
        HIERARCHY_SVC[Hierarchy Service\nRollup, Tree Ops]
    end

    subgraph Async["Async Processing"]
        KAFKA[Kafka / Event Bus]
        EVAL_WORKER[Burn Rate\nEvaluation Workers]
        SNAPSHOT_WORKER[Snapshot\nWorkers]
        REPORT_WORKER[Report\nGeneration Workers]
        NOTIF_WORKER[Notification\nDelivery Workers]
    end

    subgraph Storage["Storage Layer"]
        PG[(PostgreSQL\nConfig, Audit, Deployments)]
        CH[(ClickHouse\nTime-Series Analytics)]
        REDIS[(Redis Cluster\nHot Cache)]
        S3[(S3 / Parquet\nCold Archive)]
    end

    subgraph Metrics["Metrics Infrastructure"]
        THANOS[Thanos / Prometheus\nMetrics Query Engine]
    end

    Clients --> LB
    LB --> API_GW
    API_GW --> SLI_SVC
    API_GW --> SLO_SVC
    API_GW --> BUDGET_SVC
    API_GW --> ALERT_SVC
    API_GW --> NOTIF_SVC
    API_GW --> DEPLOY_SVC
    API_GW --> REPORT_SVC
    API_GW --> HIERARCHY_SVC

    SLI_SVC --> PG
    SLO_SVC --> PG
    SLO_SVC --> KAFKA
    BUDGET_SVC --> THANOS
    BUDGET_SVC --> CH
    BUDGET_SVC --> REDIS
    BUDGET_SVC --> KAFKA
    ALERT_SVC --> CH
    ALERT_SVC --> KAFKA
    NOTIF_SVC --> PG
    NOTIF_SVC --> KAFKA
    DEPLOY_SVC --> PG
    DEPLOY_SVC --> KAFKA
    REPORT_SVC --> CH
    REPORT_SVC --> KAFKA
    HIERARCHY_SVC --> PG

    KAFKA --> EVAL_WORKER
    KAFKA --> SNAPSHOT_WORKER
    KAFKA --> REPORT_WORKER
    KAFKA --> NOTIF_WORKER

    EVAL_WORKER --> THANOS
    EVAL_WORKER --> CH
    EVAL_WORKER --> REDIS
    SNAPSHOT_WORKER --> CH
    REPORT_WORKER --> CH
    REPORT_WORKER --> S3
    NOTIF_WORKER --> PG
    NOTIF_WORKER --> EXTERNAL[External: PagerDuty, Slack, Email]

    CH --> S3
    PG -.->|Replication| PG_REPLICA[(Read Replicas)]
```

### AWS-Specific Architecture Diagram

```mermaid
graph TB
    subgraph Clients["Clients & Integrations"]
        UI[Web Dashboard\nCloudFront + S3]
        CLI[CLI Tool]
        CICD[CI/CD Pipelines\nCodePipeline/GitHub Actions]
        GRAFANA[Grafana\nECS Fargate / EKS]
        ALERTMGR[Alertmanager\nECS Fargate]
    end

    subgraph Edge["Edge Layer"]
        ROUTE53[Route 53\nDNS]
        WAF[AWS WAF\nRate Limit, IP Rules]
        CF[CloudFront\nCDN, TLS Termination]
        ALB[Application Load Balancer\nL7 Routing, Auth]
        APIGW[API Gateway\nREST + WebSocket\nAuth, Throttle, Cache]
    end

    subgraph Compute["Compute Layer"]
        ECS_SVC[ECS Fargate Services\nSLI, SLO, Budget, Alert, Notif, Deploy, Report, Hierarchy]
        LAMBDA_EVAL[Lambda\nBurn Rate Evaluation\nEventBridge Schedule]
        LAMBDA_SNAP[Lambda\nSnapshot Workers\nEventBridge Schedule]
        LAMBDA_REPORT[Lambda\nReport Generation\nEventBridge Schedule]
        LAMBDA_NOTIF[Lambda\nNotification Delivery\nSQS Consumer]
        STEP_FN[Step Functions\nReport Workflow, Alert Escalation]
    end

    subgraph Messaging["Messaging & Events"]
        EVENTBRIDGE[EventBridge\nEvent Bus]
        SQS_EVAL[SQS\nEvaluation Queue]
        SQS_NOTIF[SQS\nNotification Queue\nDLQ Enabled]
        SNS_ALERT[SNS\nAlert Fan-out]
        KINESIS[Kinesis Data Streams\nHigh-throughput Metrics Ingest]
    end

    subgraph Storage["Storage Layer"]
        AURORA[Aurora PostgreSQL\nMulti-AZ, Serverless v2\nConfig, Audit, Deployments]
        AURORA_RO[Aurora Read Replicas\nDashboard Queries]
        CLICKHOUSE[ClickHouse on EKS\nManaged/ClickHouse Cloud\nTime-Series Analytics]
        ELASTICACHE[ElastiCache Redis Cluster\nHot Cache, Session Store]
        S3_HOT[S3 Standard\nHot Parquet Export]
        S3_COLD[S3 Glacier IR\nCold Archive 13mo+]
        SECRETS[Secrets Manager\nDB Creds, API Keys]
    end

    subgraph Metrics["Metrics Infrastructure"]
        THANOS[Thanos on EKS\nSidecar + Query + Store]
        PROM[Prometheus\nPer-cluster/namespace]
        XRAY[AWS X-Ray\nDistributed Tracing]
    end

    subgraph Observability["Observability"]
        CW[CloudWatch\nMetrics, Logs, Alarms]
        CW_DASH[CloudWatch Dashboards\nPlatform Health]
    end

    subgraph Auth["Authentication & Authorization"]
        COGNITO[Cognito / OIDC\nEnterprise IdP Federation]
        IAM[IAM Roles\nService-to-Service]
    end

    ROUTE53 --> CF
    CF --> WAF
    WAF --> ALB
    ALB --> APIGW
    APIGW --> ECS_SVC
    APIGW --> LAMBDA_EVAL
    APIGW --> LAMBDA_SNAP
    APIGW --> LAMBDA_REPORT
    APIGW --> LAMBDA_NOTIF

    ECS_SVC --> AURORA
    ECS_SVC --> CLICKHOUSE
    ECS_SVC --> ELASTICACHE
    ECS_SVC --> EVENTBRIDGE
    ECS_SVC --> SQS_EVAL
    ECS_SVC --> SQS_NOTIF
    ECS_SVC --> SNS_ALERT
    ECS_SVC --> SECRETS

    LAMBDA_EVAL --> THANOS
    LAMBDA_EVAL --> CLICKHOUSE
    LAMBDA_EVAL --> ELASTICACHE
    LAMBDA_EVAL --> EVENTBRIDGE

    LAMBDA_SNAP --> CLICKHOUSE
    LAMBDA_REPORT --> CLICKHOUSE
    LAMBDA_REPORT --> S3_HOT
    LAMBDA_REPORT --> STEP_FN

    LAMBDA_NOTIF --> SQS_NOTIF
    SQS_NOTIF --> LAMBDA_NOTIF
    LAMBDA_NOTIF --> SNS_ALERT
    SNS_ALERT --> PAGERDUTY[PagerDuty]
    SNS_ALERT --> OPSGENIE[Opsgenie]
    SNS_ALERT --> SLACK[Slack]
    SNS_ALERT --> SES[SES Email]

    EVENTBRIDGE --> LAMBDA_EVAL
    EVENTBRIDGE --> LAMBDA_SNAP
    EVENTBRIDGE --> STEP_FN

    STEP_FN --> LAMBDA_REPORT
    STEP_FN --> LAMBDA_NOTIF

    THANOS --> PROM
    THANOS --> S3_HOT
    PROM --> KINESIS

    AURORA -.->|Async Replication| AURORA_RO
    CLICKHOUSE --> S3_HOT
    S3_HOT -->|Lifecycle Policy| S3_COLD

    ECS_SVC --> CW
    LAMBDA_EVAL --> CW
    LAMBDA_SNAP --> CW
    LAMBDA_REPORT --> CW
    LAMBDA_NOTIF --> CW
    APIGW --> CW
    ALB --> CW

    APIGW --> COGNITO
    ECS_SVC --> IAM
    LAMBDA_EVAL --> IAM
    LAMBDA_SNAP --> IAM
    LAMBDA_REPORT --> IAM
    LAMBDA_NOTIF --> IAM
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | Auth (JWT/OIDC), rate limiting (100 req/min config, 1000 req/min read), request routing, caching, request/response transformation | AWS API Gateway / Kong / Envoy |
| **SLI Service** | SLI registration, PromQL validation (syntax, label cardinality), versioning, label management | Go/TypeScript, PostgreSQL |
| **SLO Service** | SLO CRUD, versioning, rollback, time window management, label inheritance, hierarchy linking | Go/TypeScript, PostgreSQL |
| **Error Budget Service** | Query Thanos for good/total events, compute budget remaining, burn rates, write snapshots to ClickHouse, update Redis cache | Go, Thanos Query API, ClickHouse, Redis |
| **Alert Evaluation Service** | Multi-window burn rate evaluation (1h/5m, 6h/1h, 1d/6h, 3d/1d), threshold comparison, alert firing/resolution, cooldown management | Go, ClickHouse, EventBridge/SQS |
| **Notification Service** | Route alerts to channels (PagerDuty, Opsgenie, Slack, Email, Webhook), deduplication, grouping, escalation, silence management | Go, SQS/SNS, Lambda |
| **Deployment Service** | Record deployment markers (CI/CD webhook), idempotency, correlation with burn rate charts, SLO gate evaluation | Go, PostgreSQL, EventBridge |
| **Reporting Service** | Generate compliance reports (weekly/monthly/quarterly), burn down charts, error budget trends, PDF/CSV export, async generation | Go, ClickHouse, S3, Step Functions |
| **Hierarchy Service** | Manage SLO hierarchy tree (service → journey → business unit), rollup computation (worst-of, weighted), tree operations | Go, PostgreSQL (recursive CTEs) |
| **Burn Rate Workers** | Scheduled evaluation (every 30s), parallel per-SLO, fan-out via Kafka/SQS, write to ClickHouse + Redis | Go, Lambda/ECS, EventBridge |
| **Snapshot Workers** | Periodic error budget snapshots (every 5min), aggregate for dashboards, write to ClickHouse | Go, Lambda/ECS, EventBridge |
| **Report Workers** | Async report generation, query ClickHouse, render charts, upload to S3, notify on completion | Go, Lambda, Step Functions |

### Communication Patterns

| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| Client → API | Synchronous | HTTPS/REST | < 200ms p99 |
| Dashboard → Budget API | Synchronous | HTTPS/REST | < 500ms p99 |
| SLO Service → PostgreSQL | Synchronous | pgx (pool) | < 50ms p99 |
| Budget Service → Thanos | Synchronous | HTTP/PromQL | < 2s p99 |
| Budget Service → ClickHouse | Async (batch) | HTTP/ClickHouse | < 1s p99 |
| Alert Evaluation → ClickHouse | Synchronous | HTTP/ClickHouse | < 500ms p99 |
| Services → EventBridge | Async (fire-and-forget) | HTTP/JSON | < 100ms |
| Workers → Thanos | Synchronous | HTTP/PromQL | < 5s (batch) |
| Notification → External | Async (retry + DLQ) | HTTP/Webhook | < 30s |
| Report Generation | Async (poll/webhook) | HTTP/S3 | Minutes |

### Request / Data Flow

#### 1. SLO Creation Flow
```
User → API Gateway → SLO Service → PostgreSQL (write SLO + version)
                                    ↓
                              EventBridge (SLO_CREATED)
                                    ↓
                              Alert Evaluation Service (registers SLO for evaluation)
                                    ↓
                              Budget Service (initial snapshot)
```

#### 2. Burn Rate Evaluation Flow (every 30s via EventBridge)
```
EventBridge → Lambda (fan-out to SQS per shard)
    → SQS → Evaluation Workers (parallel, 200k SLOs / 30s = ~7k/sec/worker)
        → ClickHouse (read last snapshot + burn rate history)
        → Thanos (PromQL for good/total events over windows)
        → Compute burn rates for 4 windows
        → Compare vs thresholds (from Alert Policy)
        → Fire/Resolve alerts → ClickHouse + EventBridge
        → Update Redis cache (current burn rate, budget remaining)
        → If alert firing → SQS → Notification Workers → SNS → PagerDuty/Slack/Email
```

#### 3. Error Budget Snapshot Flow (every 5min)
```
EventBridge → Snapshot Workers
    → ClickHouse (read latest evaluation)
    → Compute budget remaining, status (healthy/warning/critical/exhausted)
    → Write snapshot to ClickHouse
    → Update Redis cache
```

#### 4. Dashboard Query Flow
```
User → CloudFront → ALB → API Gateway → Budget Service
    → Redis (cache hit: < 10ms) → Return budget, burn rate, status
    → Cache miss → ClickHouse (latest snapshot) → Return + populate Redis
```

#### 5. Deployment Correlation Flow
```
CI/CD → API Gateway → Deployment Service → PostgreSQL (idempotent write)
                                    ↓
                              EventBridge (DEPLOYMENT_RECORDED)
                                    ↓
                              Budget Service (annotates burn rate chart)
                              Alert Evaluation (suppresses alerts during deploy window if configured)
```

#### 6. Report Generation Flow
```
User/API → Report Service → Step Functions (workflow)
    → Lambda: Query ClickHouse (compliance, burn down, trends)
    → Lambda: Render charts (Python/Plotly or Go/Charts)
    → Lambda: Generate PDF/CSV → Upload to S3 (presigned URL)
    → Step Functions: Notify user (email/Slack) with download link
```

### Technology Choices Justification

| Choice | Alternatives | Rationale |
|--------|--------------|-----------|
| **PostgreSQL (Aurora)** | MySQL, DynamoDB, CockroachDB | ACID, JSONB, recursive CTEs for hierarchy, mature tooling, Aurora multi-AZ HA |
| **ClickHouse** | TimescaleDB, InfluxDB, VictoriaMetrics, Apache Druid | Columnar compression (10:1), fast aggregations, materialized views, SQL interface, tiered storage to S3 |
| **Redis Cluster** | Memcached, Valkey, Dragonfly | Sub-ms latency, TTL, pub/sub for cache invalidation, cluster mode for scale |
| **Kafka / EventBridge** | RabbitMQ, NATS, SQS/SNS | EventBridge: serverless, schema registry, replay, AWS-native; Kafka: higher throughput if self-managed |
| **Thanos / Prometheus** | Cortex, Mimir, VictoriaMetrics | Thanos: global query, downsampling, S3 storage, CNCF graduated |
| **Lambda for Workers** | ECS Fargate, EKS, Batch | Event-driven, per-invocation billing, auto-scale to zero, 15min max (fits evaluation) |
| **Step Functions** | Airflow, Temporal, custom state machine | Visual workflow, retry/catch, service integration, serverless |
| **S3 + Parquet** | HDFS, local disk, EBS | Durability, Athena queryable, lifecycle to Glacier, cost-effective |
| **CloudFront + ALB + API Gateway** | NGINX, Envoy, Traefik | Managed TLS, WAF, auth, throttling, caching, custom domains |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Multi-Window Burn Rate Evaluation

The heart of the system is the **multi-window, multi-burn-rate alerting** algorithm from the Google SRE Workbook. This evaluates 4 window pairs simultaneously to detect both fast and slow burn conditions.

#### Algorithm
For each SLO with an alert policy, every 30 seconds:

```
For each rule in alert_policy.rules:
    short_window = rule.window_short    // e.g., 5m
    long_window  = rule.window_long     // e.g., 1h
    threshold    = rule.burn_rate_threshold  // e.g., 14.4

    // Burn rate = (error rate in short window) / (error rate in long window)
    // Error rate = 1 - (good_events / total_events)
    
    short_error_rate = query_error_rate(slo_id, now() - short_window, now())
    long_error_rate  = query_error_rate(slo_id, now() - long_window, now())
    
    if long_error_rate == 0:
        burn_rate = 0  // No errors in long window
    else:
        burn_rate = short_error_rate / long_error_rate

    // Alert logic
    if burn_rate >= threshold:
        if not alert_exists(slo_id, rule):
            fire_alert(slo_id, rule, burn_rate, severity)
    else:
        if alert_exists(slo_id, rule) and alert.status == 'firing':
            resolve_alert(slo_id, rule)
```

#### Window Pairs & Thresholds (Google SRE Workbook defaults for 99.9% SLO over 30d)

| Short Window | Long Window | Burn Rate Threshold | Budget % Consumed | Severity | Action |
|--------------|-------------|---------------------|-------------------|----------|--------|
| 5m | 1h | 14.4 | 2% in 1h | Critical | Page (PagerDuty) |
| 1h | 6h | 6.0 | 5% in 6h | Critical | Page (PagerDuty) |
| 6h | 1d | 3.0 | 10% in 1d | Warning | Ticket (Slack) |
| 1d | 3d | 1.0 | 25% in 3d | Warning | Ticket (Slack) |

**Derivation**: For 30d window, error budget = 0.1% × 30d = 43.2 min downtime.
- 2% budget in 1h = 0.02 × 43.2 min = 51.8 sec error rate → 14.4× normal
- 5% budget in 6h = 0.05 × 43.2 min = 2.16 min error rate → 6× normal
- 10% budget in 1d = 0.10 × 43.2 min = 4.32 min error rate → 3× normal
- 25% budget in 3d = 0.25 × 43.2 min = 10.8 min error rate → 1× normal

#### Implementation Details

**PromQL Queries for Error Rate:**
```promql
// Ratio SLI (availability): error rate = 1 - (good / total)
1 - (
  sum(rate(http_requests_total{service="payment-api",code=~"2.."}[5m]))
  /
  sum(rate(http_requests_total{service="payment-api"}[5m]))
)

// Latency SLI (histogram): error rate = 1 - (good / total)
// Good = requests under threshold (e.g., 500ms)
1 - (
  histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket{service="payment-api",le="0.5"}[5m])))
  /
  histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket{service="payment-api"}[5m])))
)
```

**Optimization: Pre-aggregated Materialized Views**
Instead of querying Thanos for every evaluation (200k SLOs × 4 windows × 2 queries = 1.6M queries/30s), we use ClickHouse materialized views:

```sql
-- Pre-computed error rates per SLO per minute
CREATE MATERIALIZED VIEW error_rate_1m
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (slo_id, timestamp)
AS SELECT
    slo_id,
    toStartOfMinute(timestamp) as timestamp,
    sum(good_events) as good_events,
    sum(total_events) as total_events,
    sum(good_events) / sum(total_events) as good_ratio,
    1 - (sum(good_events) / sum(total_events)) as error_rate
FROM error_budget_snapshots
GROUP BY slo_id, timestamp;
```

Evaluation workers read from `error_rate_1m` and compute burn rates using window functions — **no Thanos queries in hot path**.

**Thanos used only for:**
- Initial bootstrap (backfill)
- Ad-hoc dashboard queries (user-initiated)
- SLO gate checks in CI/CD (point-in-time)

#### Concurrency Handling

| Challenge | Solution |
|-----------|----------|
| **200k SLOs evaluated every 30s** | Shard by `slo_id` hash; 50 workers × 4000 SLOs each; SQS fan-out with 50 queues |
| **Thanos query overload** | Pre-aggregated ClickHouse views; Thanos only for cold/adhoc |
| **Alert storm during incident** | Cooldown (15min), grouping by `service,slo`, deduplication in Notification Service |
| **Concurrent SLO updates** | Optimistic locking (`version` column); retry with exponential backoff |
| **Deployment during evaluation** | Deployment markers annotate charts; optional alert suppression window (±5min) |

#### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| SLO/SLI/Alert Config writes | **Strong** (PostgreSQL) | Config correctness critical; RBAC, audit, versioning |
| Error budget snapshots | **Eventual** (≤30s) | Derived from metrics; 30s staleness acceptable for dashboards |
| Burn rate evaluations | **Eventual** (≤30s cycle) | Continuous background; alerting on computed values |
| Alert firing/resolution | **Eventual** (≤30s + notification latency) | Notification delivery async; alert state in ClickHouse |
| Dashboard reads | **Read-your-writes** (Redis cache invalidated on write) | User sees their config changes immediately |
| Hierarchy rollups | **Eventual** (computed on demand, cached 5min) | Tree changes infrequent; rollup not on alerting path |

#### Caching Strategy

| Cache Key | TTL | Invalidation | Purpose |
|-----------|-----|--------------|---------|
| `slo:{id}:budget` | 30s | On snapshot write | Current budget remaining, status |
| `slo:{id}:burn_rate:{window}` | 30s | On evaluation write | Current burn rates for all 4 windows |
| `service:{id}:slos` | 60s | On SLO create/update/delete | Service SLO list for dashboard |
| `hierarchy:{node_id}:rollup` | 5min | On hierarchy change | Rolled-up compliance for parent nodes |
| `alert_policy:{id}:rules` | 60s | On policy update | Alert rules for evaluation workers |

**Cache Invalidation:** EventBridge events (`SLO_UPDATED`, `SNAPSHOT_WRITTEN`, `HIERARCHY_CHANGED`) trigger Lambda to `DEL` keys.

#### Asynchronous Processing

| Queue | Producer | Consumer | Pattern | Retry/DLQ |
|-------|----------|----------|---------|-----------|
| `evaluation-{shard}` | EventBridge (schedule) | Evaluation Workers | Fan-out, parallel | 3 retries, then DLQ → alert |
| `snapshot` | EventBridge (schedule) | Snapshot Workers | Fan-out | 3 retries, DLQ |
| `notification` | Alert Service | Notification Workers | Fan-out, ordered by severity | 5 retries, exponential backoff, DLQ → manual |
| `report-generation` | Report Service | Report Workers | Async, long-running | Step Functions manages retries |
| `deployment-correlation` | Deployment Service | Budget/Alert Workers | Fire-and-forget | Best effort |

**SQS Configuration:**
- Standard queues (not FIFO) for throughput
- Visibility timeout: 5min (evaluation), 10min (report)
- Max receive count: 3 → DLQ
- DLQ retention: 14 days

#### Failure Scenarios

| Failure | Detection | Mitigation | Recovery |
|---------|-----------|------------|----------|
| **Thanos unavailable** | Health check, query timeout | Evaluation workers use ClickHouse pre-aggregated data; alert on Thanos health | Auto-recover when Thanos returns; backfill gaps |
| **ClickHouse write failure** | Write latency > 5s, error rate | Buffer in worker memory (max 1min), batch retry; alert on queue lag | Replay from Kafka/EventBridge if data lost |
| **Evaluation worker crash** | Heartbeat missing, SQS queue depth | Auto-scaling group replaces; SQS redelivers after visibility timeout | No data loss (idempotent evaluation) |
| **Alert notification failure** | HTTP error, timeout | Exponential backoff (1m, 5m, 15m, 1h); DLQ after 5 retries | Manual replay from DLQ; PagerDuty/Slack have their own retry |
| **PostgreSQL primary failover** | Aurora automatic (30-60s) | Read replicas serve reads; writes queue briefly | Aurora handles; connection pool (PgBouncer) reconnects |
| **Redis cache miss storm** | Cache miss rate > 80% | Probabilistic early expiration (jitter TTL), request coalescing | Cache repopulates from ClickHouse |
| **EventBridge rule disabled** | CloudWatch alarm on `Invocations=0` | Alert on evaluation lag (no snapshots > 10min) | Manual re-enable; backfill via Lambda |

#### Bottleneck Analysis

| Bottleneck | Symptom | Solution |
|------------|---------|----------|
| **Thanos query latency** | Evaluation > 30s, queue backup | Pre-aggregated ClickHouse views; increase evaluation interval to 60s for low-tier SLOs |
| **ClickHouse insert throughput** | Write latency > 1s, replication lag | Batch inserts (10k rows), async insert, more shards, tune `max_insert_block_size` |
| **Alert evaluation cardinality** | 200k SLOs × 4 rules = 800k evals/30s | Shard by `slo_id`; priority queue (tier-1 first); skip evaluation if budget > 50% |
| **Notification fan-out** | 10k alerts/min → external API limits | Batch notifications (group by channel), rate limit per provider, async delivery |
| **Dashboard query latency** | p99 > 2s | Redis cache for hot SLOs; ClickHouse materialized views for rollups; pagination |
| **Hierarchy rollup computation** | Deep trees (10+ levels) slow | Materialized path closure table; incremental update on change; cache 5min |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Component | Scaling Strategy | Trigger |
|-----------|------------------|---------|
| **API Gateway** | Managed (API Gateway) / Horizontal (Kong/Envoy) | CPU > 70%, latency p99 > 200ms |
| **Core Services (ECS Fargate)** | Service Auto Scaling (target tracking) | CPU > 60%, RequestCountPerTarget > 1000 |
| **Evaluation Workers (Lambda)** | Concurrency scaling (reserved + on-demand) | SQS queue depth > 100 per worker |
| **Snapshot Workers (Lambda)** | Concurrency scaling | EventBridge schedule (fixed) |
| **Notification Workers (Lambda)** | Concurrency scaling | SQS queue depth > 50 |
| **ClickHouse** | Add shards (rebalance via `RESHARD`) | Disk > 70%, query latency p99 > 1s, insert latency > 500ms |
| **ClickHouse Replicas** | Add replicas per shard | Read query concurrency > 80% capacity |
| **Redis Cluster** | Add shards (reshard) | Memory > 70%, CPU > 70% |
| **Aurora** | Serverless v2 auto-scale / Add read replicas | CPU > 70%, connections > 80% max |

**Sharding Strategy for ClickHouse:**
- **Shard key**: `slo_id` (UUID → consistent hash ring)
- **Shard count**: Start at 6 (2 per AZ), grow to 24+ as SLOs increase
- **Rebalancing**: `ALTER TABLE ... RESHARD` during maintenance window; uses `clickhouse-keeper` for coordination

### Load Balancing

| Layer | Mechanism | Health Check |
|-------|-----------|--------------|
| **DNS** | Route 53 latency-based + failover | HTTP 200 on `/health` |
| **CDN** | CloudFront (edge caching for static assets) | Origin health (ALB) |
| **L7** | ALB (target groups per service) | HTTP 200 on `/health`, interval 30s |
| **API Gateway** | Built-in (per-stage throttling) | Integration health |
| **Service-to-Service** | Client-side load balancing (AWS SDK, gRPC resolver) | gRPC health checking protocol |

### Fault Tolerance

| Component | Redundancy | Failover | Graceful Degradation |
|-----------|------------|----------|----------------------|
| **API Gateway** | Multi-AZ (managed) | Automatic | Return cached responses (CloudFront) |
| **Core Services** | 3+ tasks per AZ (ECS) | ALB reroutes | Read-only mode (serve from Redis/ClickHouse replicas) |
| **Evaluation Workers** | Lambda (stateless) | Automatic retry | Skip cycle, alert on lag |
| **ClickHouse** | 3 replicas per shard, 3 AZs | Keeper elects new leader | Read from surviving replicas; writes queue |
| **Aurora** | Multi-AZ (1 writer, 2+ readers) | Automatic (< 60s) | Read replicas serve reads; writes pause briefly |
| **Redis** | 3 replicas per shard | Automatic (Redis Cluster) | Cache misses → ClickHouse fallback |
| **EventBridge** | Managed, multi-AZ | Automatic | Events buffered in SQS (if configured) |
| **S3** | 99.999999999% durability | N/A | N/A |

### Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **Platform Availability** | 99.95% (4.38h/yr downtime) | Multi-AZ, managed services, no single points of failure |
| **RTO (Recovery Time Objective)** | 15 min | Aurora failover < 60s, ECS tasks restart < 2min, Lambda instant |
| **RPO (Recovery Point Objective)** | 0 (config), 5 min (metrics) | Aurora synchronous replication; ClickHouse async replication (5s lag) |
| **Backup** | Daily snapshots + continuous | Aurora: automated backups + point-in-time recovery; ClickHouse: S3 tiered storage + `BACKUP TABLE` |
| **Cross-Region DR** | Pilot light (config + schema) | Aurora Global Database (async, 1s lag); ClickHouse replication to secondary region; EventBridge global endpoints |
| **Chaos Engineering** | Monthly | Simulate AZ loss, Thanos outage, ClickHouse node failure, network partition |

### Performance Optimization

| Area | Optimization | Impact |
|------|--------------|--------|
| **Evaluation Latency** | Pre-aggregated ClickHouse views; avoid Thanos in hot path | 30s → < 5s for 200k SLOs |
| **Dashboard Load** | Redis cache (30s TTL); materialized views for rollups | p95 < 500ms |
| **ClickHouse Queries** | Partition pruning (monthly), `ORDER BY (slo_id, timestamp)`, `LowCardinality` for enums | 10x faster range queries |
| **ClickHouse Inserts** | Batch (10k rows), async insert, `max_insert_block_size=1048576` | 100k inserts/sec per shard |
| **Alert Evaluation** | Skip SLOs with budget > 50% (low priority); tier-based priority queue | 50% fewer evaluations during healthy periods |
| **Notification Delivery** | Batch by channel (Slack: 50 alerts/message); provider rate limit awareness | 10x throughput |
| **Report Generation** | Step Functions parallel map; pre-aggregated daily rollups | Minutes → seconds |

---

## 9. Security & Data Protection

### Authentication
- **Primary**: OIDC/OAuth2 via corporate IdP (Okta, Azure AD, Google Workspace) → Cognito / API Gateway authorizer
- **Service-to-Service**: IAM roles (IRSA for EKS, Task Roles for ECS) + mTLS for service mesh (if adopted)
- **CI/CD**: API keys (scoped, rotating, stored in Secrets Manager)
- **Session**: JWT (15min access, 7d refresh), stored in HttpOnly Secure cookies

### Authorization (RBAC)

| Role | Permissions |
|------|-------------|
| **admin** | Full access: all services, teams, config, users, audit |
| **platform-engineer** | Manage alert policies, global templates, platform config, view all |
| **service-owner** | CRUD SLIs/SLOs for owned services (team-scoped), manage deployments, view alerts |
| **incident-responder** | Acknowledge/resolve/silence alerts, view dashboards, read-only config |
| **viewer** | Read-only: dashboards, reports, SLO config |
| **auditor** | Read-only: audit logs, compliance reports, historical data |

**Resource Scoping:**
- Team scope: `team_id` label on services → users inherit via team membership
- Environment scope: `environment` label (prod/staging/canary) → separate RBAC rules
- Service scope: Direct service ownership (override team)

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.3 everywhere: ALB, API Gateway, inter-service (mTLS via App Mesh / Sidecar), ClickHouse, Redis, PostgreSQL |
| **At Rest (Aurora)** | AWS KMS managed keys (AES-256), automatic |
| **At Rest (ClickHouse)** | S3 SSE-KMS for tiered storage; local disk encryption (EBS encrypted volumes) |
| **At Rest (Redis)** | In-transit TLS; at-rest encryption (ElastiCache encryption at rest) |
| **At Rest (S3)** | SSE-KMS (bucket default), bucket keys for cost optimization |
| **Secrets** | AWS Secrets Manager (auto-rotation for DB creds, API keys) |

### PII / Sensitive Data
- **No PII in metrics**: SLIs/SLOs operate on aggregated metrics (counts, latencies), no user identifiers
- **Audit logs**: Contain user email (actor), IP, user agent — encrypted at rest, access-controlled
- **Deployment markers**: May contain git author — minimal, not sensitive
- **Data Minimization**: Only store what's needed for SLO computation and audit
- **Retention**: Audit logs 7 years (compliance); metrics 13 months; auto-delete via TTL

### Abuse Prevention
| Vector | Mitigation |
|--------|------------|
| **API Rate Limiting** | API Gateway: 100 req/min (config), 1000 req/min (read), 10k req/min (metrics query) |
| **PromQL Injection** | SLI Service validates PromQL: allowlist functions, reject `label_replace`, `label_join`, limit label cardinality |
| **Cardinality Explosion** | SLI registration checks: `count by (label)` < 1000; alert on high cardinality |
| **Alert Storm** | Cooldown (15min), grouping, deduplication, max alerts per policy (100) |
| **Resource Exhaustion** | Per-tenant quotas: max SLOs/service (50), max alert policies/team (20), max dashboard queries/min |
| **DDoS** | AWS Shield Standard (ALB/CloudFront), WAF rate rules, API Gateway throttling |

### Audit Logging
- **All config changes**: SLO, SLI, Alert Policy, Hierarchy, Deployment → `audit_log` table (immutable)
- **Alert actions**: Fire, acknowledge, resolve, silence → `alert_events_ch` + `audit_log`
- **Access**: Admin/auditor role; query via API with time range, actor, resource filters
- **Export**: Immutable S3 archive (Parquet) for compliance; CloudTrail for AWS API calls

---

## 10. Observability & Operations

### Metrics (Platform Self-Monitoring)

| Metric | Type | Description | Alert Threshold |
|--------|------|-------------|-----------------|
| `slo_platform_up` | Gauge | Service health (1=up) | < 1 for 1m |
| `slo_evaluation_duration_seconds` | Histogram | Evaluation cycle latency | p99 > 30s |
| `slo_evaluation_total` | Counter | Evaluations completed | Rate drop > 50% |
| `slo_evaluation_errors_total` | Counter | Evaluation failures | > 1% rate |
| `slo_snapshot_duration_seconds` | Histogram | Snapshot write latency | p99 > 10s |
| `slo_alert_firing_total` | Gauge | Active alerts by severity | Critical > 0 for 5m |
| `slo_alert_latency_seconds` | Histogram | Alert fire → notification sent | p99 > 60s |
| `slo_notification_delivery_duration_seconds` | Histogram | Notification delivery latency | p99 > 30s |
| `slo_notification_failures_total` | Counter | Failed deliveries | > 0 for 5m |
| `slo_dashboard_request_duration_seconds` | Histogram | Dashboard API latency | p99 > 2s |
| `slo_clickhouse_insert_latency_seconds` | Histogram | ClickHouse write latency | p99 > 1s |
| `slo_clickhouse_query_latency_seconds` | Histogram | ClickHouse query latency | p99 > 5s |
| `slo_thanos_query_latency_seconds` | Histogram | Thanos query latency | p99 > 10s |
| `slo_redis_cache_hit_ratio` | Gauge | Cache hit rate | < 0.8 |
| `slo_sqs_queue_depth` | Gauge | Pending messages per queue | > 1000 for 5m |
| `slo_lambda_concurrent_executions` | Gauge | Lambda concurrency | > 80% account limit |
| `slo_aurora_cpu_utilization` | Gauge | Aurora CPU | > 70% for 10m |
| `slo_aurora_connections` | Gauge | Active connections | > 80% max |

### Logging
- **Format**: JSON, structured, correlation IDs (`request_id`, `trace_id`)
- **Fields**: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `message`, `attrs...`
- **Aggregation**: CloudWatch Logs → OpenSearch (if needed) / Loki
- **Retention**: 30 days hot, 1 year cold (S3)
- **Key Log Events**: Config changes, alert fires/resolves, evaluation errors, auth failures, deployment correlations

### Distributed Tracing
- **Instrumentation**: OpenTelemetry (Go, Python, TypeScript SDKs)
- **Propagation**: W3C TraceContext headers
- **Backend**: AWS X-Ray (integrated with ALB, API Gateway, Lambda, ECS)
- **Sampling**: 10% baseline, 100% for errors, 100% for alert firing path
- **Key Spans**: API request → SLO service → PostgreSQL; Evaluation → Thanos → ClickHouse → Alert → Notification

### Alerting (Platform Alerts)
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `SLOPlatformDown` | `slo_platform_up == 0` | Critical | Check ECS service, ALB health, CloudWatch |
| `EvaluationLag` | `time() - last_evaluation_timestamp > 120s` | Critical | Check Lambda concurrency, SQS depth, Thanos health |
| `SnapshotLag` | `time() - last_snapshot_timestamp > 600s` | Warning | Check snapshot workers, ClickHouse write latency |
| `AlertDeliveryFailure` | `rate(slo_notification_failures_total[5m]) > 0` | Critical | Check SQS DLQ, provider status (PagerDuty/Slack) |
| `ClickHouseWriteLatency` | `p99(slo_clickhouse_insert_latency_seconds) > 1s` | Warning | Check ClickHouse CPU, disk, replication lag |
| `ThanosQueryLatency` | `p99(slo_thanos_query_latency_seconds) > 10s` | Warning | Check Thanos sidecars, store gateway, S3 latency |
| `RedisCacheMissStorm` | `slo_redis_cache_hit_ratio < 0.5` | Warning | Check cache invalidation storm, add jitter |
| `AuroraHighCPU` | `slo_aurora_cpu_utilization > 80%` | Warning | Check slow queries, add read replica, scale |
| `SQSQueueBacklog` | `slo_sqs_queue_depth > 5000` | Warning | Scale consumers, check processing latency |

### Operational Recovery

| Scenario | Runbook Summary |
|----------|-----------------|
| **Evaluation workers stuck** | 1. Check Lambda errors in CloudWatch 2. Check SQS queue depth 3. Check Thanos/ClickHouse health 4. Redrive DLQ 5. Scale Lambda concurrency |
| **ClickHouse node down** | 1. Check Keeper/ZooKeeper 2. Verify replica count 3. If >1 replica down: stop writes, recover from S3 backup 4. Rebalance shards |
| **Aurora failover** | 1. Automatic (monitor) 2. Verify read replicas promoted 3. Check PgBouncer reconnections 4. Validate write path |
| **Alert storm (1000+ firing)** | 1. Identify root cause (deployment, dependency) 2. Silence affected SLOs via API 3. Page on-call for root cause 4. Postmortem |
| **Thanos outage** | 1. Evaluation falls back to ClickHouse pre-aggregated data 2. Alert on Thanos health 3. Restart Thanos components 4. Backfill gaps via snapshot workers |
| **Config corruption** | 1. Identify bad version via audit log 2. Rollback SLO/SLI to previous version 3. Force re-evaluation 4. Notify affected teams |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **Multi-window burn rate (Google SRE)** | Industry standard; detects fast + slow burn; actionable thresholds | Single-window % budget consumed; static threshold alerting |
| **ClickHouse for time-series** | Columnar compression (10:1), materialized views, SQL, tiered storage to S3, cost-effective at scale | TimescaleDB (PostgreSQL-based, less compression), InfluxDB (IOx/Parquet, younger), VictoriaMetrics (single-node limit), Druid (complex) |
| **Pre-aggregated materialized views** | Avoids 1.6M Thanos queries/30s; sub-second evaluation latency | Direct Thanos queries (simpler but doesn't scale); streaming Flink (overkill) |
| **EventBridge + Lambda for workers** | Serverless, per-invocation billing, auto-scale to zero, native scheduling | ECS Fargate (always running, higher cost), EKS (operational burden), Batch (latency) |
| **PostgreSQL for config** | ACID, JSONB, recursive CTEs, mature RBAC/audit tooling, Aurora HA | DynamoDB (no joins, no recursive CTEs), CockroachDB (overkill), etcd (no SQL) |
| **SLO hierarchy with rollup** | Business-aligned visibility; worst-of / weighted aggregation | Flat SLO list (no business context), separate dashboard per service |
| **Deployment correlation** | Essential for postmortems; deploy annotations on burn charts | Separate deployment tracker (disconnected context) |
| **Paging vs Ticketing by burn rate** | Fast burn = urgent (page); slow burn = investigate (ticket) | All alerts page (alert fatigue); all ticket (miss critical) |
| **30s evaluation cycle** | Balance between detection latency and system load | 10s (too much load), 60s (slow detection for fast burn) |
| **13-month retention** | SOC2/ISO compliance (12 months) + buffer | 30 days (insufficient for compliance), 7 years (costly) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Prometheus Rules for alerting** | No multi-window burn rate; no error budget tracking; no hierarchy; limited notification routing |
| **Grafana Alerting** | Same limitations; tied to Grafana; no SLO config management |
| **Datadog / New Relic SLO** | Vendor lock-in; cost at scale; limited customization; no self-hosted option |
| **Custom streaming (Flink/KSQL)** | Operational complexity; overkill for periodic evaluation; Lambda + ClickHouse simpler |
| **Single-window error budget %** | Misses fast burn (exhausts budget in minutes) vs slow burn (weeks); no actionable distinction |
| **No hierarchy (flat SLOs)** | Cannot answer "is the payment journey healthy?" — only "is payment-api healthy?" |
| **Real-time push from Prometheus** | Pushgateway anti-pattern; pull model scales better; Thanos provides global query |
| **Relational DB for time-series** | PostgreSQL/TimescaleDB: 10x storage cost, slower aggregations at 3 TB scale |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Thanos query latency** | Ad-hoc queries slow (>10s) | Pre-aggregated views for dashboards; async reports for deep analysis |
| **ClickHouse operational complexity** | Requires expertise (Keeper, merges, parts) | Managed ClickHouse Cloud; runbooks; automated upgrades |
| **Alert fatigue risk** | Too many warning alerts | Tunable thresholds; cooldown; grouping; "alert on budget exhaustion only" mode |
| **Hierarchy rollup latency** | Deep trees slow to compute | Materialized closure table; incremental updates; 5min cache |
| **Cold query performance** | S3/Glacier queries slow (minutes) | Athena for ad-hoc; pre-computed daily rollups for reports |
| **Single-region Thanos** | Regional outage = no metrics query | Thanos receive in multiple regions; cross-region query federation |
| **Lambda 15min timeout** | Long reports may timeout | Step Functions with Lambda chunks; ECS Fargate for >15min tasks |

### Future Improvements

| Improvement | Description | Effort |
|-------------|-------------|--------|
| **ML-based anomaly detection** | Supplement rule-based burn rate with learned seasonal baselines | High (data science) |
| **Error budget policies** | Auto-freeze deployments when budget < 10%; auto-escalate | Medium (policy engine) |
| **Cost-aware SLOs** | Link error budget to infrastructure cost (e.g., "spend 5% budget to save 20% cost") | High (FinOps integration) |
| **SLO recommendations** | Analyze historical SLIs to suggest realistic targets | Medium (analytics) |
| **Multi-cloud metrics** | Query GCP Cloud Monitoring, Azure Monitor via Thanos receivers | Medium (Thanos config) |
| **GitOps for SLO config** | ArgoCD/Flux sync SLO manifests from Git | Medium (CRD + controller) |
| **Real-time collaboration** | Concurrent SLO editing with OT/CRDT | High (frontend) |
| **Automated postmortem timeline** | Correlate alerts, deployments, config changes, logs into timeline | Medium (correlation engine) |

---

## Interview Summary

### Core Architectural Decisions
1. **Multi-window burn rate alerting** (Google SRE Workbook) — Detects both fast burn (page) and slow burn (ticket) with mathematically derived thresholds
2. **Pre-aggregated ClickHouse materialized views** — Eliminates Thanos from hot evaluation path; enables 200k SLOs evaluated every 30s
3. **Dual-database architecture** — PostgreSQL (Aurora) for strong-consistency config/audit; ClickHouse for high-throughput time-series analytics
4. **SLO hierarchy with rollup** — Connects service-level SLOs to business journeys; enables "is the checkout journey healthy?" questions
5. **Deployment correlation as first-class feature** — Deploy markers on burn charts + optional alert suppression; critical for postmortems

### Biggest Technical Challenges
1. **Evaluation scale**: 200k SLOs × 4 windows × 30s cycle = 26.7M evaluations/minute — solved by sharding, pre-aggregation, and priority queue
2. **Thanos query bottleneck**: Avoided by moving computation to ClickHouse; Thanos only for bootstrap/adhoc
3. **Alert fatigue**: Solved by multi-window thresholds, cooldown, grouping, and paging vs ticketing distinction
4. **Consistency vs latency**: Strong consistency for config (PostgreSQL), eventual for metrics (ClickHouse/Redis) — appropriate per use case
5. **Operational complexity of ClickHouse**: Mitigated by managed service option, tiered storage, and comprehensive runbooks

### Key Trade-offs
| Chosen | Sacrificed |
|--------|------------|
| ClickHouse (columnar, SQL, tiered storage) | Operational simplicity vs TimescaleDB/PostgreSQL |
| Serverless Lambda workers (auto-scale, per-invocation cost) | Max 15min execution vs long-running ECS tasks |
| Event-driven async (EventBridge/SQS) | Debugging complexity vs synchronous calls |
| Multi-window burn rate (4 windows) | Config complexity vs single-threshold alerting |
| 13-month retention (compliance) | Storage cost vs 30-day default |

### Potential Follow-up Questions
1. **How would you handle SLOs for batch/async workloads?** — Use "freshness" SLI (data age) + "correctness" SLI (output validation); time windows aligned to batch schedule
2. **How to set SLO targets for a new service?** — Start loose (99%), measure actual SLI distribution, tighten gradually; use error budget as "release currency"
3. **What if Thanos is down for hours?** — Evaluation continues on ClickHouse pre-aggregated data (last known good); alert on Thanos health; backfill when restored
4. **How to prevent alert storms during known maintenance?** — Deployment API supports `suppress_alerts_until`; maintenance windows in alert policy
5. **How to migrate from Datadog/New Relic SLOs?** — Export SLO config via API; import via our API; run parallel for 2 weeks; compare alert fidelity
6. **What's the cost at 10k services?** — ClickHouse: ~$2k/mo (3 TB hot + cold); Aurora: ~$500/mo; Lambda: ~$200/mo; total ~$3k/mo (vs $50k+ for Datadog)
7. **How to handle "celebrity" SLOs (high cardinality, high traffic)?** — Dedicated shard; higher evaluation priority; separate alert policy with tighter thresholds
8. **How does hierarchy rollup work mathematically?** — Worst-of (min compliance) for availability; weighted average (by QPS) for latency; configurable per node