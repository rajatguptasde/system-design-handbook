# System Design: SLOs and Error Budgets for a Backend Service

## 1. Problem Understanding

### Problem Statement
Design a comprehensive Service Level Objective (SLO) and Error Budget management platform for backend services. The system enables engineering teams to define Service Level Indicators (SLIs), set SLO targets, track error budget consumption in real-time, configure multi-window burn rate alerting, and generate reliability reports. It serves as the foundational observability layer for Site Reliability Engineering (SRE) practices, translating raw metrics into actionable reliability signals that drive incident response, capacity planning, and product prioritization decisions.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Who are the primary users?** | SRE teams, platform engineers, service owners, engineering managers, and incident responders |
| **What types of services are monitored?** | HTTP/gRPC microservices, batch jobs, data pipelines, serverless functions, and managed services (databases, queues) |
| **What SLI types are supported?** | Latency (request duration), Availability (success rate), Quality (correctness, freshness), Throughput (request rate) |
| **What is the scale?** | 100–10,000 services, millions of SLI data points per minute, multi-region deployments |
| **What alerting channels?** | PagerDuty, Opsgenie, Slack, email, webhook, SMS, voice |
| **What is the retention requirement?** | Raw metrics: 14 days (hot), 13 months (cold); SLO evaluations: 3 years for compliance |
| **Do we need multi-tenancy?** | Yes — teams/orgs need isolated SLO definitions, dashboards, and alert policies |
| **Integration requirements?** | Prometheus, OpenTelemetry, CloudWatch, Datadog, Grafana, Kubernetes, CI/CD pipelines |

### Scope & Assumptions
**In Scope:**
- SLI definition and registration (latency, availability, quality, throughput)
- SLO target configuration with rolling time windows (7d, 30d, 90d)
- Error budget calculation, tracking, and visualization
- Multi-window, multi-burn-rate alerting (fast/slow burn detection)
- Alert routing, grouping, inhibition, and silencing
- SLO dashboards, burn-down charts, and reliability reports
- API for GitOps workflow (SLO-as-code), CI/CD integration
- Historical analysis and trend detection

**Out of Scope:**
- Metric collection agents (assumes Prometheus/OpenTelemetry/CloudWatch already deployed)
- Log aggregation and distributed tracing (separate systems)
- Incident management workflow (integrates with PagerDuty/Opsgenie)
- Chaos engineering orchestration
- Cost optimization recommendations
- Automated remediation (only alerting and reporting)

### Actors / User Roles
| Role | Responsibilities |
|------|------------------|
| **Service Owner** | Defines SLIs/SLOs for their service, reviews error budget, approves alert policies |
| **SRE/Platform Engineer** | Manages platform, configures global defaults, tunes alerting thresholds, maintains infrastructure |
| **Engineering Manager** | Reviews reliability reports, prioritizes error budget spending, makes release/go-no-go decisions |
| **Incident Responder** | Receives burn-rate alerts, accesses runbooks, acknowledges/resolves alerts |
| **Auditor/Compliance** | Reviews historical SLO adherence for SOC2, ISO, contractual SLAs |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | Register services with metadata (name, owner, tier, environment, dependencies) | P0 |
| FR-2 | Define SLIs: latency (histogram buckets), availability (success criteria), quality (custom ratio), throughput (rate) | P0 |
| FR-3 | Create SLOs with target (e.g., 99.9%), time window (rolling 7d/30d), and SLI reference | P0 |
| FR-4 | Calculate error budget: `budget = (1 - SLO_target) * total_events_in_window` | P0 |
| FR-5 | Track error budget consumption in real-time with burn rate computation | P0 |
| FR-6 | Configure multi-window burn rate alerts (1h/6h/24h windows, 2%/5%/10% budget/hour thresholds) | P0 |
| FR-7 | Alert routing: severity (page vs ticket), notification channels, escalation policies, grouping | P0 |
| FR-8 | SLO dashboard: current status, error budget remaining, burn rate trend, historical compliance | P0 |
| FR-9 | Reliability reports: weekly/monthly/quarterly with SLO adherence, error budget spend, incidents | P1 |
| FR-10 | GitOps API: CRUD SLOs via YAML/JSON, validate on PR, sync to platform | P1 |
| FR-11 | SLO hierarchy: service-level SLOs roll up to team/org-level composite SLOs | P1 |
| FR-12 | Alert inhibition: silence dependent service alerts during root cause incidents | P1 |
| FR-13 | Export error budget data to data warehouse (ClickHouse/BigQuery) for custom analysis | P2 |
| FR-14 | Anomaly detection on burn rate trends (ML-based seasonal baseline) | P2 |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Availability** | Platform uptime (SLO evaluation engine) | 99.95% (multi-AZ) |
| **Latency** | SLO status API (p99) | < 200 ms |
| **Latency** | Burn rate alert evaluation (end-to-end) | < 30 seconds from metric arrival |
| **Throughput** | SLI data points ingested | 10M points/minute |
| **Throughput** | SLO evaluations per minute | 100K evaluations/min |
| **Scalability** | Services supported | 10,000+ |
| **Scalability** | Concurrent dashboard users | 1,000+ |
| **Consistency** | SLO configuration writes | Strong consistency (PostgreSQL) |
| **Consistency** | Burn rate calculations | Eventual consistency acceptable (≤ 30s staleness) |
| **Durability** | SLO definitions and alert policies | Zero data loss (RPO=0) |
| **Retention** | Raw metric samples | 14 days hot (Prometheus/Thanos), 13 months cold (S3/ClickHouse) |
| **Retention** | SLO evaluation results | 3 years |
| **Security** | Data encryption | TLS 1.3 in transit, AES-256 at rest |
| **Security** | Access control | RBAC with SSO (OIDC/SAML), team-scoped permissions |

### Out of Scope
- Metric collection agent deployment and management
- Log aggregation, distributed tracing, profiling
- Incident runbook execution and postmortem tooling
- Chaos engineering experiment orchestration
- Infrastructure cost attribution and optimization
- Automated rollback or scaling based on error budget

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Services** | 5,000 (peak 10,000) | Typical mid-large org |
| **SLIs per service** | 5–10 (avg 7) | Latency (p50/p95/p99), availability, error rate, throughput, quality |
| **SLOs per service** | 3–5 (avg 4) | Per SLI with different windows/targets |
| **Total active SLOs** | 35,000 | 5,000 services × 7 SLIs × 1 SLO (simplified) |
| **Metric ingestion rate** | 5M samples/sec | 5,000 services × 100 endpoints × 10 req/sec × 10 labels |
| **SLO evaluation frequency** | Every 30 seconds | Near real-time burn rate |
| **Evaluations per minute** | 70,000 | 35,000 SLOs × 2 evals/min |
| **Alert evaluations per minute** | 210,000 | 35,000 SLOs × 3 windows × 2 burn rates |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| **Metric ingestion (write)** | 95% | Continuous stream from Prometheus/OTel |
| **SLO config CRUD (write)** | < 1% | GitOps-driven, bursty during deployments |
| **Dashboard queries (read)** | 4% | User-facing, bursty during incidents |
| **Report generation (read)** | < 1% | Scheduled, heavy queries |
| **Alert evaluation (read+write)** | Continuous | Reads metrics, writes alert state |

### Storage Estimation
| Data Type | Daily Growth | 14-Day Hot | 13-Month Cold | 3-Year Archive |
|-----------|--------------|------------|---------------|----------------|
| **Raw metric samples** | 432B samples (5M/s × 86,400s) | 6T samples | — | — |
| **Compressed (Prometheus TSDB)** | ~50 GB/day | ~700 GB | — | — |
| **SLO evaluations (1/min/SLO)** | 50M rows/day | 700M rows | 1.8B rows | 5.4B rows |
| **Alert events** | 1M events/day | 14M | 365M | 1B |
| **SLO configs + metadata** | Negligible | < 1 GB | < 1 GB | < 1 GB |
| **ClickHouse (aggregated)** | 10 GB/day | 140 GB | 3.6 TB | 10 TB |

**Total Hot Storage (Prometheus/Thanos + PostgreSQL):** ~1.5 TB  
**Total Cold Storage (S3 + ClickHouse):** ~15 TB over 3 years

### Bandwidth Estimation
| Flow | Ingress | Egress |
|------|---------|--------|
| **Metric ingestion (Prometheus remote write)** | 500 MB/s (43 TB/day) | — |
| **Thanos sidecar → object storage** | — | 50 MB/s (4.3 TB/day) |
| **Query path (dashboard/API)** | — | 50 MB/s (burst to 500 MB/s) |
| **Cross-region replication** | 100 MB/s | 100 MB/s |
| **Alert notifications (webhook/email)** | — | 10 MB/s |

### Key Observations
1. **Metric ingestion dominates** — write path must handle 5M samples/sec sustained; use Prometheus/Thanos with horizontal scaling
2. **SLO evaluation is compute-bound** — not storage-bound; pre-aggregate in streaming layer (Flink/ksqlDB) or use recording rules
3. **Alert latency budget is tight** — 30s end-to-end requires streaming evaluation, not batch queries
4. **Multi-tenancy isolation** — requires label-based partitioning in Prometheus/Thanos and row-level security in PostgreSQL
5. **Cold storage cost optimization** — downsample raw metrics to 1m/5m/1h rollups after 14 days; keep only SLO evaluations long-term

---

## 4. API Design

### Core Endpoints

#### Service Registry
```
POST   /api/v1/services                    # Register service
GET    /api/v1/services                    # List services (paginated, filtered)
GET    /api/v1/services/{service_id}       # Get service details
PATCH  /api/v1/services/{service_id}       # Update service metadata
DELETE /api/v1/services/{service_id}       # Decommission service
```

#### SLI Management
```
POST   /api/v1/services/{service_id}/slis           # Create SLI
GET    /api/v1/services/{service_id}/slis           # List SLIs
GET    /api/v1/services/{service_id}/slis/{sli_id}  # Get SLI definition
PATCH  /api/v1/services/{service_id}/slis/{sli_id}  # Update SLI
DELETE /api/v1/services/{service_id}/slis/{sli_id}  # Delete SLI
```

#### SLO Management
```
POST   /api/v1/services/{service_id}/slos                    # Create SLO
GET    /api/v1/services/{service_id}/slos                    # List SLOs
GET    /api/v1/services/{service_id}/slos/{slo_id}           # Get SLO with current status
PATCH  /api/v1/services/{service_id}/slos/{slo_id}           # Update SLO target/window
DELETE /api/v1/services/{service_id}/slos/{slo_id}           # Delete SLO
GET    /api/v1/services/{service_id}/slos/{slo_id}/status    # Current error budget, burn rate
GET    /api/v1/services/{service_id}/slos/{slo_id}/history   # Historical evaluations (paginated)
```

#### Error Budget & Burn Rate
```
GET /api/v1/services/{service_id}/slos/{slo_id}/error-budget     # Current budget, consumed, remaining
GET /api/v1/services/{service_id}/slos/{slo_id}/burn-rate        # Current burn rate across windows
GET /api/v1/services/{service_id}/slos/{slo_id}/budget-history   # Time series of budget consumption
```

#### Alert Policy
```
POST   /api/v1/services/{service_id}/slos/{slo_id}/alert-policies     # Create alert policy
GET    /api/v1/services/{service_id}/slos/{slo_id}/alert-policies     # List policies
GET    /api/v1/services/{service_id}/slos/{slo_id}/alert-policies/{policy_id}
PATCH  /api/v1/services/{service_id}/slos/{slo_id}/alert-policies/{policy_id}
DELETE /api/v1/services/{service_id}/slos/{slo_id}/alert-policies/{policy_id}
POST   /api/v1/alert-policies/{policy_id}/test                        # Test alert firing
```

#### Alerting & Incidents
```
GET    /api/v1/alerts                              # List active alerts (filtered)
GET    /api/v1/alerts/{alert_id}                   # Alert details
POST   /api/v1/alerts/{alert_id}/acknowledge       # Acknowledge alert
POST   /api/v1/alerts/{alert_id}/resolve           # Resolve alert
POST   /api/v1/alerts/{alert_id}/silence           # Silence alert
GET    /api/v1/alerts/history                      # Historical alerts
```

#### Reporting
```
GET /api/v1/reports/slo-adherence          # SLO adherence report (team/org/service)
GET /api/v1/reports/error-budget-spend     # Error budget spend report
GET /api/v1/reports/incident-summary       # Incident summary by severity/service
GET /api/v1/reports/burn-rate-trends       # Burn rate trend analysis
POST /api/v1/reports/generate              # Trigger async report generation
GET  /api/v1/reports/{report_id}/download  # Download generated report (PDF/CSV/JSON)
```

#### GitOps / Bulk Operations
```
POST /api/v1/sync/slos                       # Bulk upsert SLOs from YAML/JSON
GET  /api/v1/sync/slos/validate              # Validate SLO definitions (dry-run)
GET  /api/v1/sync/slos/diff                  # Show diff between desired and actual state
```

### Request / Response Examples

#### Create SLI Request
```json
POST /api/v1/services/svc-payment-api/slis
{
  "name": "http_request_latency",
  "description": "HTTP request latency for payment API",
  "type": "LATENCY",
  "spec": {
    "metric_query": "histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket{service=\"payment-api\"}[5m])) by (le))",
    "threshold_seconds": 0.5,
    "good_query": "sum(rate(http_request_duration_seconds_bucket{service=\"payment-api\",le=\"0.5\"}[5m]))",
    "total_query": "sum(rate(http_request_duration_seconds_count{service=\"payment-api\"}[5m]))"
  },
  "labels": {
    "tier": "critical",
    "team": "payments"
  }
}
```

#### Create SLO Request
```json
POST /api/v1/services/svc-payment-api/slos
{
  "name": "payment_api_latency_p95_30d",
  "description": "95th percentile latency < 500ms over 30 days",
  "sli_id": "sli-http-request-latency",
  "target": 0.999,
  "time_window": "30d",
  "calendar_aligned": false,
  "alert_policy": {
    "name": "burn-rate-alerts",
    "rules": [
      {
        "window": "1h",
        "burn_rate_threshold": 14.4,
        "severity": "page",
        "description": "Fast burn: 2% budget/hour"
      },
      {
        "window": "6h",
        "burn_rate_threshold": 6,
        "severity": "page",
        "description": "Medium burn: 5% budget/6h"
      },
      {
        "window": "24h",
        "burn_rate_threshold": 1,
        "severity": "ticket",
        "description": "Slow burn: 100% budget/24h"
      }
    ],
    "grouping": {
      "group_by": ["service", "sli"],
      "group_wait": "30s",
      "group_interval": "5m",
      "repeat_interval": "4h"
    },
    "inhibition_rules": [
      {
        "target_match": { "severity": "page" },
        "source_match": { "alertname": "ServiceDown" },
        "equal": ["service"]
      }
    ]
  }
}
```

#### SLO Status Response
```json
GET /api/v1/services/svc-payment-api/slos/slo-payment-api-latency-p95-30d/status
{
  "slo_id": "slo-payment-api-latency-p95-30d",
  "service_id": "svc-payment-api",
  "current_status": {
    "sli_value": 0.9992,
    "target": 0.999,
    "error_budget_total": 43200,
    "error_budget_consumed": 12500,
    "error_budget_remaining": 30700,
    "error_budget_remaining_pct": 71.1,
    "burn_rate_1h": 0.8,
    "burn_rate_6h": 1.2,
    "burn_rate_24h": 0.9,
    "status": "OK",
    "projected_exhaustion": "2026-12-20T14:30:00Z",
    "last_evaluated": "2026-12-06T10:30:00Z"
  },
  "windows": {
    "1h": { "burn_rate": 0.8, "budget_consumed_pct": 0.15, "alert_state": "inactive" },
    "6h": { "burn_rate": 1.2, "budget_consumed_pct": 0.9, "alert_state": "inactive" },
    "24h": { "burn_rate": 0.9, "budget_consumed_pct": 3.2, "alert_state": "inactive" }
  }
}
```

#### Burn Rate Alert Payload (Webhook)
```json
{
  "alert_id": "alert-burn-rate-fast-payment-api",
  "alertname": "SLOBurnRateFast",
  "severity": "page",
  "status": "firing",
  "starts_at": "2026-12-06T10:31:00Z",
  "labels": {
    "service": "payment-api",
    "slo": "payment_api_latency_p95_30d",
    "sli": "http_request_latency",
    "window": "1h",
    "burn_rate": "18.5",
    "threshold": "14.4",
    "team": "payments",
    "tier": "critical"
  },
  "annotations": {
    "summary": "Fast burn rate detected: 18.5x (threshold 14.4x) for payment-api latency SLO",
    "description": "Error budget consumption is 2.5%/hour. At this rate, budget will be exhausted in 4.2 hours.",
    "runbook_url": "https://runbooks.company.com/slo-burn-rate-fast",
    "dashboard_url": "https://grafana.company.com/d/slo-payment-api"
  },
  "generator_url": "https://slo-platform.company.com/api/v1/alerts/alert-burn-rate-fast-payment-api"
}
```

### Authentication / Authorization
- **Authentication**: OIDC/OAuth2 with short-lived JWTs (15 min), refresh tokens
- **Authorization**: RBAC with roles: `Admin`, `SRE`, `ServiceOwner`, `Viewer`, `Auditor`
- **Scoping**: Team-based tenancy — users only see services/SLOs/alerts for their teams
- **API Keys**: Service accounts for CI/CD (GitOps sync) with scoped permissions

### Pagination / Filtering
- List endpoints support: `page`, `page_size` (max 100), `sort_by`, `sort_order`
- Filtering: `?team=payments&tier=critical&status=firing&window=1h`
- Time range: `?start=2026-12-01T00:00:00Z&end=2026-12-06T23:59:59Z`

### Idempotency
- `POST /sync/slos` supports `If-Match` header with ETag for optimistic concurrency
- GitOps sync is idempotent: applying same manifest twice produces same state
- Alert acknowledgment/resolution are idempotent operations

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| 400 | Invalid SLI spec, malformed PromQL | No |
| 401 | Invalid/expired token | No (refresh) |
| 403 | Insufficient permissions for team/service | No |
| 404 | Service/SLI/SLO not found | No |
| 409 | Concurrent modification (ETag mismatch) | Yes (retry with fresh ETag) |
| 422 | SLO target invalid (e.g., > 1.0), window parse error | No |
| 429 | Rate limit exceeded | Yes (exponential backoff) |
| 500 | Internal evaluation engine error | Yes |
| 503 | Thanos/PostgreSQL unavailable | Yes |

---

## 5. Data Model & Database Design

### Core Entities

```mermaid
erDiagram
    TEAM ||--o{ SERVICE : owns
    SERVICE ||--o{ SLI : defines
    SERVICE ||--o{ SLO : has
    SLI ||--o{ SLO : referenced_by
    SLO ||--o{ ERROR_BUDGET : tracks
    SLO ||--o{ ALERT_POLICY : configures
    ALERT_POLICY ||--o{ ALERT_RULE : contains
    ALERT_RULE ||--o{ ALERT : generates
    SERVICE ||--o{ DEPENDENCY : depends_on
    SLO ||--o{ SLO_HIERARCHY : rolls_up_to
    REPORT ||--o{ REPORT_SCHEDULE : generated_by
```

### Database Selection

| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Raw metrics (counters, histograms, gauges)** | **Prometheus + Thanos** | Purpose-built for time-series; compression, downsampling, remote write/read; horizontal scaling via sidecars |
| **SLO configurations, alert policies, service metadata, team/org hierarchy** | **PostgreSQL (Aurora)** | Relational integrity, ACID for config changes, complex queries, row-level security for multi-tenancy, mature ecosystem |
| **SLO evaluations, error budget time series, burn rate history, alert events** | **ClickHouse** | Columnar, fast aggregations over time ranges, compression, TTL support, materialized views for rollups |
| **Long-term metric storage (13 months)** | **Thanos + S3** | Cost-effective object storage, global query via Thanos Querier, downsampling built-in |
| **Report artifacts (PDF/CSV)** | **S3** | Immutable, versioned, lifecycle policies, presigned URLs for download |
| **Real-time alert state, silencing, inhibition** | **Redis Cluster** | Sub-ms latency for alert routing, pub/sub for notification dispatch, TTL for auto-expiry |

### Schema Design (PostgreSQL)

```sql
-- Teams and organizational hierarchy
CREATE TABLE teams (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL UNIQUE,
    display_name    VARCHAR(255),
    parent_team_id  UUID REFERENCES teams(id),
    slack_channel   VARCHAR(255),
    pagerduty_service_key VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Services
CREATE TABLE services (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    display_name    VARCHAR(255),
    description     TEXT,
    team_id         UUID NOT NULL REFERENCES teams(id),
    tier            VARCHAR(50) NOT NULL CHECK (tier IN ('critical', 'high', 'medium', 'low')),
    environment     VARCHAR(50) NOT NULL CHECK (environment IN ('prod', 'staging', 'dev')),
    owner_email     VARCHAR(255),
    repo_url        VARCHAR(500),
    runbook_url     VARCHAR(500),
    labels          JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ,
    UNIQUE (name, environment)
);

CREATE INDEX idx_services_team_tier ON services(team_id, tier);
CREATE INDEX idx_services_labels ON services USING GIN (labels);

-- SLIs
CREATE TABLE slis (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    service_id      UUID NOT NULL REFERENCES services(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    type            VARCHAR(50) NOT NULL CHECK (type IN ('LATENCY', 'AVAILABILITY', 'QUALITY', 'THROUGHPUT')),
    spec            JSONB NOT NULL,  -- PromQL queries, thresholds, bucket boundaries
    labels          JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ,
    UNIQUE (service_id, name)
);

CREATE INDEX idx_slis_service ON slis(service_id);

-- SLOs
CREATE TABLE slos (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    service_id              UUID NOT NULL REFERENCES services(id) ON DELETE CASCADE,
    sli_id                  UUID NOT NULL REFERENCES slis(id) ON DELETE RESTRICT,
    name                    VARCHAR(255) NOT NULL,
    description             TEXT,
    target                  DECIMAL(6,5) NOT NULL CHECK (target > 0 AND target <= 1),
    time_window             INTERVAL NOT NULL,  -- e.g., '30 days'
    calendar_aligned        BOOLEAN NOT NULL DEFAULT false,
    rolling                 BOOLEAN NOT NULL DEFAULT true,
    alert_policy_id         UUID REFERENCES alert_policies(id) ON DELETE SET NULL,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at              TIMESTAMPTZ,
    UNIQUE (service_id, name)
);

CREATE INDEX idx_slos_service ON slos(service_id);
CREATE INDEX idx_slos_sli ON slos(sli_id);

-- Alert Policies
CREATE TABLE alert_policies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Alert Rules (multi-window burn rate)
CREATE TABLE alert_rules (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    alert_policy_id         UUID NOT NULL REFERENCES alert_policies(id) ON DELETE CASCADE,
    window                  INTERVAL NOT NULL,  -- e.g., '1 hour', '6 hours', '24 hours'
    burn_rate_threshold     DECIMAL(10,2) NOT NULL,  -- e.g., 14.4, 6, 1
    severity                VARCHAR(20) NOT NULL CHECK (severity IN ('page', 'ticket', 'info')),
    description             TEXT,
    enabled                 BOOLEAN NOT NULL DEFAULT true,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Alert Rule Grouping & Inhibition
CREATE TABLE alert_grouping_configs (
    alert_policy_id     UUID PRIMARY KEY REFERENCES alert_policies(id) ON DELETE CASCADE,
    group_by            TEXT[] NOT NULL DEFAULT '{}',
    group_wait          INTERVAL NOT NULL DEFAULT '30s',
    group_interval      INTERVAL NOT NULL DEFAULT '5m',
    repeat_interval     INTERVAL NOT NULL DEFAULT '4h'
);

CREATE TABLE alert_inhibition_rules (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    alert_policy_id     UUID NOT NULL REFERENCES alert_policies(id) ON DELETE CASCADE,
    target_match        JSONB NOT NULL,  -- labels that must match on target alert
    source_match        JSONB NOT NULL,  -- labels that must match on source alert
    equal               TEXT[] NOT NULL DEFAULT '{}',  -- labels that must be equal
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- SLO Hierarchy (composite SLOs)
CREATE TABLE slo_hierarchy (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    parent_slo_id       UUID NOT NULL REFERENCES slos(id) ON DELETE CASCADE,
    child_slo_id        UUID NOT NULL REFERENCES slos(id) ON DELETE CASCADE,
    weight              DECIMAL(4,3) NOT NULL DEFAULT 1.0,  -- for weighted composite
    aggregation         VARCHAR(20) NOT NULL DEFAULT 'MIN' CHECK (aggregation IN ('MIN', 'AVG', 'WEIGHTED_AVG')),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (parent_slo_id, child_slo_id)
);

-- Service Dependencies (for inhibition)
CREATE TABLE service_dependencies (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_service_id   UUID NOT NULL REFERENCES services(id) ON DELETE CASCADE,
    target_service_id   UUID NOT NULL REFERENCES services(id) ON DELETE CASCADE,
    dependency_type     VARCHAR(50) NOT NULL CHECK (dependency_type IN ('hard', 'soft', 'observability')),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (source_service_id, target_service_id)
);
```

### ClickHouse Schema (Evaluations & Alerts)

```sql
-- SLO Evaluations (one row per SLO per evaluation interval)
CREATE TABLE slo_evaluations (
    slo_id              UUID,
    service_id          UUID,
    team_id             UUID,
    evaluation_timestamp DateTime64(3),
    window_start        DateTime64(3),
    window_end          DateTime64(3),
    sli_value           Float64,
    target              Float64,
    error_budget_total  Float64,
    error_budget_consumed Float64,
    error_budget_remaining Float64,
    burn_rate_1h        Float64,
    burn_rate_6h        Float64,
    burn_rate_24h       Float64,
    status              Enum8('OK'=1, 'WARNING'=2, 'CRITICAL'=3, 'EXHAUSTED'=4),
    projected_exhaustion DateTime64(3)
) ENGINE = MergeTree()
PARTITION BY toDate(evaluation_timestamp)
ORDER BY (slo_id, evaluation_timestamp)
TTL evaluation_timestamp + INTERVAL 3 YEAR
SETTINGS index_granularity = 8192;

-- Alert Events
CREATE TABLE alert_events (
    alert_id            UUID,
    alert_policy_id     UUID,
    slo_id              UUID,
    service_id          UUID,
    team_id             UUID,
    rule_id             UUID,
    window              String,  -- '1h', '6h', '24h'
    severity            Enum8('page'=1, 'ticket'=2, 'info'=3),
    status              Enum8('firing'=1, 'resolved'=2, 'acknowledged'=3, 'silenced'=4),
    burn_rate           Float64,
    threshold           Float64,
    budget_consumed_pct Float64,
    starts_at           DateTime64(3),
    ends_at             DateTime64(3),
    acknowledged_at     DateTime64(3),
    acknowledged_by     String,
    labels              Map(String, String),
    annotations         Map(String, String)
) ENGINE = MergeTree()
PARTITION BY toDate(starts_at)
ORDER BY (service_id, slo_id, starts_at)
TTL starts_at + INTERVAL 3 YEAR;

-- Materialized View: Hourly SLO Rollups (for fast dashboards)
CREATE MATERIALIZED VIEW slo_evaluations_hourly
ENGINE = SummingMergeTree()
PARTITION BY toDate(hour)
ORDER BY (slo_id, hour)
AS SELECT
    slo_id,
    service_id,
    team_id,
    toStartOfHour(evaluation_timestamp) AS hour,
    avg(sli_value) AS avg_sli_value,
    min(sli_value) AS min_sli_value,
    max(burn_rate_1h) AS max_burn_rate_1h,
    max(burn_rate_6h) AS max_burn_rate_6h,
    max(burn_rate_24h) AS max_burn_rate_24h,
    sum(error_budget_consumed) AS total_budget_consumed,
    argMax(status, evaluation_timestamp) AS last_status
FROM slo_evaluations
GROUP BY slo_id, service_id, team_id, hour;
```

### Indexing Strategy

| Table | Index | Purpose |
|-------|-------|---------|
| `services` | `(team_id, tier)` | List services by team and criticality |
| `services` | `GIN(labels)` | Filter by arbitrary labels |
| `slis` | `(service_id)` | Get all SLIs for a service |
| `slos` | `(service_id, sli_id)` | Join SLOs to SLIs |
| `alert_rules` | `(alert_policy_id)` | Get rules for a policy |
| `slo_evaluations` (CH) | `(slo_id, evaluation_timestamp)` | Time-series queries per SLO |
| `alert_events` (CH) | `(service_id, slo_id, starts_at)` | Alert history per service/SLO |

### Partitioning / Sharding

| Store | Strategy |
|-------|----------|
| **Prometheus/Thanos** | Horizontal sharding by service label (`service="payment-api"`); each shard handles subset of services; Thanos Querier fans out |
| **PostgreSQL (Aurora)** | Single writer, read replicas for queries; partition `slo_evaluations` not needed (in ClickHouse); row-level security by `team_id` |
| **ClickHouse** | Partition by `toDate(timestamp)`; order by `(slo_id, timestamp)`; TTL for auto-expiry |
| **Redis Cluster** | Hash slots by `alert:{alert_id}` for alert state; `silence:{silence_id}` for silencing |

### Data Lifecycle

| Data | Hot Retention | Cold Retention | Archive | Disposal |
|------|---------------|----------------|---------|----------|
| Raw metrics (Prometheus) | 14 days (local) | 13 months (Thanos/S3) | — | Auto-delete |
| SLO evaluations (ClickHouse) | 90 days (SSD) | 3 years (S3 via ClickHouse S3 table) | 7 years (compliance) | GDPR/legal hold |
| Alert events (ClickHouse) | 90 days | 3 years | 7 years | Auto-delete |
| SLO configs (PostgreSQL) | Forever | — | — | Soft delete (`deleted_at`) |
| Reports (S3) | 90 days | 3 years | 7 years | Lifecycle policy |

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph "Data Sources"
        SVCS[Backend Services]
        K8S[Kubernetes / VMs]
        MANAGED[Managed Services<br/>RDS, ElastiCache, SQS]
    end

    subgraph "Metric Collection"
        OTEL[OpenTelemetry Collector]
        PROM[Prometheus<br/>(per cluster/region)]
        REMOTE_WRITE[Remote Write]
    end

    subgraph "Long-term Storage & Query"
        THANOS_SIDE[Thanos Sidecar]
        THANOS_QUERY[Thanos Querier]
        THANOS_STORE[Thanos Store Gateway]
        S3_METRICS[(S3 / GCS<br/>Metric Blocks)]
    end

    subgraph "SLO Platform Core"
        API[SLO API Service<br/>(Go/gRPC/REST)]
        EVAL[SLO Evaluation Engine<br/>(Streaming / Batch)]
        ALERT[Alert Engine<br/>(Multi-window Burn Rate)]
        CONFIG[Config Store<br/>(PostgreSQL/Aurora)]
        CACHE[Redis Cluster<br/>Alert State, Silencing]
    end

    subgraph "Analytics & History"
        CLICKHOUSE[(ClickHouse<br/>Evaluations, Alerts)]
        FLINK[Flink / ksqlDB<br/>Stream Processing]
    end

    subgraph "User Interface"
        UI[Web Dashboard<br/>(React/TypeScript)]
        GRAFANA[Grafana Datasources]
        CLI[CLI / GitOps Sync]
    end

    subgraph "Notifications"
        ALERTMGR[Alertmanager<br/>Routing, Grouping, Inhibition]
        PAGER[PagerDuty / Opsgenie]
        SLACK[Slack / Teams / Email]
        WEBHOOK[Custom Webhooks]
    end

    subgraph "Reporting"
        REPORT[Report Generator<br/>(Async Workers)]
        S3_REPORTS[(S3<br/>Report Artifacts)]
    end

    SVCS --> OTEL
    K8S --> OTEL
    MANAGED --> OTEL
    OTEL --> PROM
    PROM --> REMOTE_WRITE
    REMOTE_WRITE --> THANOS_SIDE
    THANOS_SIDE --> S3_METRICS
    THANOS_SIDE --> THANOS_QUERY
    THANOS_STORE --> S3_METRICS
    THANOS_STORE --> THANOS_QUERY

    THANOS_QUERY --> EVAL
    THANOS_QUERY --> API
    API --> CONFIG
    API --> CLICKHOUSE
    EVAL --> FLINK
    FLINK --> CLICKHOUSE
    EVAL --> ALERT
    ALERT --> CACHE
    ALERT --> ALERTMGR
    ALERTMGR --> PAGER
    ALERTMGR --> SLACK
    ALERTMGR --> WEBHOOK

    API --> UI
    API --> GRAFANA
    API --> CLI
    CLICKHOUSE --> UI
    CLICKHOUSE --> REPORT
    REPORT --> S3_REPORTS
    UI --> S3_REPORTS
```

### AWS-Specific Architecture Diagram

```mermaid
graph TB
    subgraph "AWS Cloud - Primary Region (us-east-1)"
        subgraph "Data Sources"
            EKS[EKS Clusters]
            EC2[EC2 Auto Scaling Groups]
            LAMBDA_SVC[Lambda Functions]
            RDS_SVC[RDS / Aurora]
            ELASTICACHE_SVC[ElastiCache]
            SQS_SVC[SQS / SNS]
        end

        subgraph "Metric Collection"
            ADOT[AWS Distro for OpenTelemetry<br/>(DaemonSet + Sidecar)]
            AMP[Amazon Managed Service for Prometheus<br/>(AMP Workspaces per Env)]
        end

        subgraph "Long-term Storage & Query"
            AMP_QUERY[AMP Query API]
            S3_METRICS_AWS[(S3 Standard-IA<br/>Metric Blocks)]
            ATHENA[Athena / Redshift<br/>Ad-hoc Metric Queries]
        end

        subgraph "SLO Platform Core"
            ECS_FARGATE[ECS Fargate Services<br/>API, Evaluation, Alert Engines]
            ALB[Application Load Balancer]
            WAF[AWS WAF]
            ACM[ACM TLS Certificates]
            RDS_AURORA[(Aurora PostgreSQL<br/>Multi-AZ, Config Store)]
            ELASTICACHE_RDS[(ElastiCache Redis<br/>Cluster Mode, Alert State)]
            SECRETS[AWS Secrets Manager<br/>API Keys, Webhook Secrets]
            PARAM_STORE[Parameter Store<br/>Feature Flags, Thresholds]
        end

        subgraph "Analytics & History"
            MSK[MSK (Kafka)<br/>Metric Stream]
            FLINK_KDA[Kinesis Data Analytics<br/>(Flink) / EMR Serverless]
            OPENSH[(OpenSearch Serverless<br/>Log/Trace Correlation)]
            S3_ANALYTICS[(S3 Intelligent-Tiering<br/>ClickHouse / Parquet)]
            ATHENA_ANALYTICS[Athena<br/>SQL on S3]
        end

        subgraph "User Interface"
            CLOUDFRONT[CloudFront CDN]
            S3_UI[(S3 Static Website<br/>React Dashboard)]
            AMP_GRAFANA[AMP Managed Grafana]
        end

        subgraph "Notifications & Alerting"
            SNS_TOPICS[SNS Topics<br/>Alert Routing]
            EVENTBRIDGE[EventBridge<br/>Alert Events, State Changes]
            STEP_FN[Step Functions<br/>Alert Enrichment, Auto-remediation]
            LAMBDA_ALERT[Lambda<br/>Notification Dispatch]
            CHIME[Amazon Chime SDK<br/>Voice/Video Escalation]
            SES[SES<br/>Email Notifications]
        end

        subgraph "Reporting & Compliance"
            LAMBDA_REPORT[Lambda / Batch<br/>Report Generation]
            S3_REPORTS_AWS[(S3 Glacier IR<br/>Report Archive)]
            QUICKSIGHT[QuickSight<br/>Executive Dashboards]
            CONFIG_AWS[AWS Config<br/>Compliance Tracking]
        end

        subgraph "Observability & Operations"
            CW[CloudWatch<br/>Platform Metrics]
            XRAY[X-Ray<br/>Distributed Tracing]
            CW_LOGS[CloudWatch Logs<br/>Centralized Logging]
            CW_EVIDENTLY[CloudWatch Evidently<br/>Feature Rollout]
        end

        subgraph "Security & Identity"
            COGNITO[Cognito User Pools<br/>OIDC/SAML IdP]
            IAM[IAM Roles / Policies<br/>Least Privilege]
            KMS[KMS<br/>Encryption Keys]
            SHIELD[AWS Shield Advanced<br/>DDoS Protection]
        end
    end

    subgraph "AWS Cloud - Secondary Region (us-west-2) - DR"
        AMP_DR[AMP Workspace<br/>Replica]
        S3_METRICS_DR[(S3 Cross-Region Replication)]
        ECS_DR[ECS Fargate<br/>Standby]
        RDS_DR[Aurora Global DB<br/>Secondary]
    end

    %% Connections
    EKS --> ADOT
    EC2 --> ADOT
    LAMBDA_SVC --> ADOT
    RDS_SVC --> ADOT
    ELASTICACHE_SVC --> ADOT
    SQS_SVC --> ADOT

    ADOT --> AMP
    AMP --> AMP_QUERY
    AMP --> S3_METRICS_AWS
    S3_METRICS_AWS --> ATHENA

    AMP_QUERY --> ECS_FARGATE
    AMP_QUERY --> FLINK_KDA
    FLINK_KDA --> MSK
    MSK --> FLINK_KDA
    FLINK_KDA --> S3_ANALYTICS
    S3_ANALYTICS --> ATHENA_ANALYTICS

    ECS_FARGATE --> ALB
    ALB --> WAF
    WAF --> ACM
    ECS_FARGATE --> RDS_AURORA
    ECS_FARGATE --> ELASTICACHE_RDS
    ECS_FARGATE --> SECRETS
    ECS_FARGATE --> PARAM_STORE
    ECS_FARGATE --> SNS_TOPICS
    ECS_FARGATE --> EVENTBRIDGE

    EVENTBRIDGE --> STEP_FN
    STEP_FN --> LAMBDA_ALERT
    LAMBDA_ALERT --> SNS_TOPICS
    SNS_TOPICS --> CHIME
    SNS_TOPICS --> SES
    SNS_TOPICS --> LAMBDA_ALERT

    ECS_FARGATE --> CLOUDFRONT
    CLOUDFRONT --> S3_UI
    CLOUDFRONT --> AMP_GRAFANA

    LAMBDA_REPORT --> S3_ANALYTICS
    LAMBDA_REPORT --> S3_REPORTS_AWS
    S3_REPORTS_AWS --> QUICKSIGHT

    ECS_FARGATE --> CW
    ECS_FARGATE --> XRAY
    ECS_FARGATE --> CW_LOGS

    ALB --> COGNITO
    ECS_FARGATE --> IAM
    ECS_FARGATE --> KMS
    ALB --> SHIELD

    %% Cross-region DR
    AMP --> S3_METRICS_DR
    S3_METRICS_AWS -.->|CRR| S3_METRICS_DR
    RDS_AURORA -.->|Aurora Global DB| RDS_DR
    ECS_FARGATE -.->|Active-Standby| ECS_DR
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **ADOT / OpenTelemetry Collector** | Metric collection, transformation, batching, remote write to AMP | ADOT (DaemonSet + Sidecar) |
| **AMP (Managed Prometheus)** | Scalable metric ingestion, storage, PromQL query engine; 150M samples/sec per workspace | AWS Managed Prometheus |
| **Thanos (Self-hosted alt)** | Global query, downsampling, long-term storage to S3 | Thanos Sidecar/Querier/Store |
| **SLO API Service** | CRUD for services/SLIs/SLOs/alert policies; GitOps sync; authZ; serves dashboard | Go, gRPC, REST, Chi/gin, PostgreSQL |
| **SLO Evaluation Engine** | Periodic evaluation of SLOs against SLI queries; computes error budget, burn rate | Flink SQL / ksqlDB / Custom Go workers |
| **Alert Engine** | Multi-window burn rate evaluation; alert state machine (firing/acknowledged/resolved/silenced) | Custom Go, Redis for state |
| **Alertmanager** | Grouping, inhibition, silencing, routing to receivers | Prometheus Alertmanager (HA) |
| **Notification Dispatch** | Delivery to PagerDuty, Slack, Email, Webhook, Chime; retry with exponential backoff | Lambda + SNS + Step Functions |
| **ClickHouse / Athena** | Historical SLO evaluations, alert events, rollups; fast analytical queries | ClickHouse (self-hosted) or Athena on Parquet |
| **Dashboard (React)** | Real-time SLO status, error budget burn-down, alert timeline, reports | React, TypeScript, Recharts, TanStack Query |
| **Report Generator** | Scheduled/on-demand PDF/CSV/JSON reports; executive summaries | Lambda / Batch, Go templates, Chromium headless |
| **Config Store (Aurora)** | SLO definitions, alert policies, team/service hierarchy, RBAC | Aurora PostgreSQL Multi-AZ |
| **Alert State (ElastiCache)** | Real-time alert state, silencing, inhibition rules, deduplication | ElastiCache Redis Cluster |

### Communication Patterns

| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| Metric ingestion | Async push | Prometheus Remote Write (HTTP/2) | < 1s |
| SLO evaluation (streaming) | Stream processing | Flink/Kafka (exactly-once) | < 30s |
| SLO evaluation (batch) | Scheduled pull | PromQL over HTTP | < 60s |
| API (CRUD) | Sync request-response | gRPC / REST (HTTP/2) | < 200ms p99 |
| Dashboard queries | Sync request-response | REST / GraphQL | < 500ms p99 |
| Alert firing | Async event | Alertmanager → SNS → Lambda | < 10s |
| Notification delivery | Async with retry | HTTP webhook / SMTP / Chime API | < 30s |
| GitOps sync | Async webhook | GitHub/GitLab webhook → API | < 5s |
| Cross-region replication | Async replication | S3 CRR, Aurora Global DB | RPO < 1min |

### Request / Data Flow: SLO Evaluation & Alerting

```
1. Services emit metrics → ADOT → AMP (Prometheus)
2. AMP stores metrics locally (2h) + ships to S3 (Thanos-compatible blocks)
3. Evaluation Engine (Flink) reads from AMP Query API every 30s:
   a. For each active SLO: execute good_query and total_query
   b. Compute SLI = good / total
   c. Compute error_budget_consumed = (1 - SLI) * total_events_in_window
   d. Compute burn_rate = budget_consumed_in_window / (window_hours * budget_per_hour)
   e. Write evaluation row to ClickHouse / S3 Parquet
4. Alert Engine reads latest evaluations from ClickHouse/Redis:
   a. For each alert rule: compare burn_rate against threshold
   b. If threshold exceeded and not silenced/inhibited → create alert
   c. Write alert event to ClickHouse, push to Alertmanager via API
5. Alertmanager groups, inhibits, routes to receivers (SNS topics)
6. SNS → Lambda → PagerDuty/Slack/Email/Chime/Webhook
7. Dashboard polls API / ClickHouse for real-time status
8. Report Generator queries ClickHouse/Athena for scheduled reports
```

### Technology Choices Justification

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Metric backend** | AMP (or Thanos+Prometheus) | Managed, scales to 150M samples/sec, PromQL compatible, integrates with CloudWatch/Grafana |
| **Stream processing** | Flink (KDA/EMR Serverless) | Exactly-once, event-time semantics, windowing, stateful ops for burn rate; SQL interface |
| **Config DB** | Aurora PostgreSQL | ACID for config changes, row-level security for multi-tenancy, read replicas, Global DB for DR |
| **Alert state** | ElastiCache Redis Cluster | Sub-ms latency for alert deduplication, silencing checks, pub/sub for notification fan-out |
| **Historical analytics** | ClickHouse / Athena on Parquet | Columnar compression, fast aggregations, materialized views for rollups, cost-effective |
| **Long-term metrics** | S3 + AMP/Thanos | Cheap, durable, queryable via Athena/Thanos Querier, lifecycle policies |
| **Notification routing** | Alertmanager + SNS + Step Functions | Proven grouping/inhibition, AWS-native fan-out, retry/backoff, enrichment via Step Functions |
| **Dashboard** | React + AMP Managed Grafana | Grafana for ops familiarity, custom React for SLO-specific UX (burn-down, budget projections) |
| **Auth** | Cognito + OIDC | Enterprise SSO (SAML/OIDC), MFA, token exchange for service accounts |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: SLO Evaluation & Burn Rate Calculation

#### Step-by-Step Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SLO EVALUATION PIPELINE (Every 30s)                      │
└─────────────────────────────────────────────────────────────────────────────┘

1. SCHEDULER (Flink Timer / Cron)
   └─> Triggers evaluation for all active SLOs (parallelism = SLO count)

2. QUERY EXECUTION (Parallel per SLO)
   ├─> good_query = "sum(rate(http_requests_total{service="svc",status=~"2.."}[5m]))"
   ├─> total_query = "sum(rate(http_requests_total{service="svc"}[5m]))"
   └─> Execute via AMP Query API (PromQL) with time range = SLO window (e.g., 30d)

3. SLI COMPUTATION
   ├─> sli_value = good / total
   ├─> Handle division by zero: if total == 0 → sli_value = 1.0 (no traffic = perfect)
   └─> Clamp: sli_value = min(max(sli_value, 0), 1)

4. ERROR BUDGET CALCULATION
   ├─> total_events = total (from total_query integrated over window)
   ├─> error_budget_total = (1 - target) * total_events
   ├─> error_budget_consumed = (1 - sli_value) * total_events
   ├─> error_budget_remaining = error_budget_total - error_budget_consumed
   └─> error_budget_remaining_pct = (error_budget_remaining / error_budget_total) * 100

5. BURN RATE CALCULATION (Multi-Window)
   For each window W in [1h, 6h, 24h]:
   ├─> budget_consumed_W = error_budget_consumed_over_last_W
   ├─> budget_per_hour_W = error_budget_total / (window_hours_total)
   ├─> burn_rate_W = budget_consumed_W / (W_hours * budget_per_hour_W)
   │   └─> burn_rate = 1.0 means consuming budget at exactly the SLO target rate
   │   └─> burn_rate = 14.4 means consuming 14.4x faster (2% budget/hour for 99.9% SLO)
   └─> Store burn_rate_1h, burn_rate_6h, burn_rate_24h

6. STATUS DETERMINATION
   ├─> If error_budget_remaining_pct <= 0 → EXHAUSTED
   ├─> Else if burn_rate_1h >= 14.4 OR burn_rate_6h >= 6 → CRITICAL
   ├─> Else if burn_rate_24h >= 1 → WARNING
   └─> Else → OK

7. PROJECTED EXHAUSTION
   ├─> If burn_rate_1h > 0: hours_remaining = error_budget_remaining_pct / (burn_rate_1h * budget_per_hour_1h)
   └─> projected_exhaustion = now() + hours_remaining

8. PERSISTENCE
   ├─> Write to ClickHouse (slo_evaluations table)
   ├─> Update Redis cache (latest status for dashboard)
   └─> Emit to Kafka for downstream consumers (alert engine, audit log)

9. ALERT EVALUATION (Separate process, reads from ClickHouse/Redis)
   ├─> For each alert_rule on this SLO:
   │   ├─> If burn_rate_window >= threshold AND alert not firing → FIRE
   │   ├─> If burn_rate_window < threshold AND alert firing → RESOLVE
   │   └─> Apply inhibition rules (check dependent service alerts)
   └─> Push to Alertmanager
```

#### Burn Rate Threshold Derivation (Google SRE Workbook)

For a 99.9% SLO over 30 days (720 hours):
- Error budget = 0.1% = 0.001
- Budget per hour = 0.001 / 720 = 1.39e-6 per hour
- **Fast burn (2% budget/hour)**: threshold = 0.02 / 1.39e-6 = **14.4x**
- **Medium burn (5% budget/6h)**: threshold = (0.05/6) / 1.39e-6 = **6x**
- **Slow burn (100% budget/24h)**: threshold = (1.0/24) / 1.39e-6 = **1x**

| SLO Target | Window | Budget % | Threshold (burn rate) | Alert Severity |
|------------|--------|----------|----------------------|----------------|
| 99.9% (30d) | 1h | 2% | 14.4 | Page |
| 99.9% (30d) | 6h | 5% | 6.0 | Page |
| 99.9% (30d) | 24h | 100% | 1.0 | Ticket |
| 99.95% (30d) | 1h | 2% | 28.8 | Page |
| 99.95% (30d) | 6h | 5% | 12.0 | Page |
| 99.95% (30d) | 24h | 100% | 2.0 | Ticket |
| 99.99% (30d) | 1h | 2% | 144 | Page |

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent SLO config updates** | Optimistic locking via `ETag` / `version` column in PostgreSQL; `UPDATE ... WHERE version = X` |
| **Parallel evaluation of same SLO** | Flink keyed by `slo_id` ensures single-threaded processing per SLO; exactly-once checkpointing |
| **Alert state races (fire/resolve)** | Redis Lua scripts for atomic compare-and-set on alert state; `SETNX` for deduplication |
| **GitOps sync conflicts** | Server-side apply with field ownership; last-write-wins with conflict detection via `generation` |
| **Dashboard concurrent users** | Read replicas for PostgreSQL; ClickHouse handles concurrent analytical queries natively |

### Consistency Model

| Data | Consistency | Rationale |
|------|-------------|-----------|
| **SLO/Alert Config (PostgreSQL)** | Strong (linearizable) | Config changes must be immediately visible; ACID required for safety |
| **SLO Evaluations (ClickHouse)** | Eventual (≤ 30s) | Analytics workload; slight staleness acceptable for dashboards |
| **Alert State (Redis)** | Strong (per key) | Alert firing/resolution must be atomic; Lua scripts ensure linearizability |
| **Metric Data (AMP/Thanos)** | Eventual (ingestion lag ~10s) | Prometheus remote write is async; query sees data after compaction |
| **Cross-region (Aurora Global DB)** | Eventual (RPO < 1s, RTO < 1min) | Async replication; primary region serves writes |

### Caching Strategy

| Cache Layer | What | TTL | Invalidation |
|-------------|------|-----|--------------|
| **Redis (Alert State)** | Alert firing state, silencing rules, inhibition rules | Persistent (TTL on silence) | Explicit on state change (Lua script) |
| **Redis (Dashboard)** | Latest SLO status, error budget %, burn rates | 30s | Write-through from evaluation engine |
| **CDN (CloudFront)** | Static dashboard assets, report PDFs | 1 year (assets), 1 hour (reports) | Cache busting via content hash |
| **AMP Query Cache** | PromQL query results | 30s (configurable) | Automatic on new block upload |
| **Application Cache (Go)** | Team/service hierarchy, RBAC policies | 5 min | Invalidate on config change event (EventBridge) |

### Asynchronous Processing

| Queue/Stream | Producer | Consumer | Pattern | Retry/DLQ |
|--------------|----------|----------|---------|-----------|
| **Kafka (MSK): metric-stream** | AMP (via Flink sink) | Flink evaluation jobs | Exactly-once, event-time windows | Checkpointing; no DLQ (reprocess from offset) |
| **Kafka: evaluation-events** | Flink | Alert Engine, Audit Log, ClickHouse sink | At-least-once | DLQ topic for poison pills |
| **SNS: alert-notifications** | Alertmanager | Lambda dispatchers | Fan-out, retry with backoff | DLQ (SQS) after 5 retries |
| **EventBridge: config-changes** | API Service | Cache invalidators, Audit log | Event-driven | Retry with exponential backoff |
| **SQS: report-generation** | Scheduler / API | Lambda / Batch workers | Async, idempotent | DLQ after 3 attempts; manual replay |

### Failure Scenarios & Recovery

| Failure | Detection | Mitigation | Recovery |
|---------|-----------|------------|----------|
| **AMP ingestion outage** | CloudWatch alarm on `PrometheusRemoteWriteFailed` | Buffer in ADOT (local disk, 2h); multi-AZ AMP workspaces | Auto-recovery when AMP healthy; backfill from ADOT buffer |
| **Flink job failure** | Flink checkpoint failure alert; Kafka lag alert | HA Flink (KDA/EMR Serverless manages); savepoint recovery | Restart from latest savepoint; exactly-once guarantees no duplicates |
| **ClickHouse node failure** | Replica lag, query failures | ClickHouse Keeper (ZooKeeper) for replication; 3 replicas | Auto-failover to replica; merge on recovery |
| **Aurora primary failure** | RDS failover event | Multi-AZ (synchronous standby); Aurora Global DB for cross-region | Automatic failover < 30s; read replicas promoted |
| **ElastiCache Redis failure** | Node failure, cluster mode shard loss | Cluster mode with replicas per shard; Multi-AZ | Auto-failover to replica; Lua scripts re-executed |
| **Alertmanager HA split-brain** | Alertmanager cluster gossip failure | Odd number of replicas (3); gossip protocol | Quorum required; minority partition stops processing |
| **Notification delivery failure** | Lambda error rate, DLQ growth | Exponential backoff (1m, 5m, 15m, 1h); DLQ in SQS | Manual replay from DLQ; alert on DLQ depth |
| **S3 metric block corruption** | Thanos compaction errors, checksum mismatch | S3 versioning + Cross-Region Replication | Restore from CRR replica or version history |
| **GitOps sync loop** | Repeated 409 conflicts, webhook storms | Exponential backoff on webhook; idempotent server-side apply | Manual intervention; audit log for forensics |

### Bottleneck Analysis

| Bottleneck | Symptom | Solution |
|------------|---------|----------|
| **AMP Query API latency** | Dashboard queries > 5s; evaluation timeouts | Add read replicas; use recording rules for common SLI queries; cache in Redis |
| **Flink processing lag** | Evaluation interval > 60s; backlog in Kafka | Scale Flink parallelism; optimize PromQL queries; pre-aggregate in recording rules |
| **ClickHouse insert throughput** | Insert latency spikes; merge mutations lag | Batch inserts (10k rows); use `MergeTree` with appropriate partition key; tune `max_insert_block_size` |
| **Alertmanager notification burst** | Thousands of alerts fire simultaneously (cascading) | Inhibition rules; grouping by service; `group_wait`/`group_interval` tuning |
| **PostgreSQL connection exhaustion** | API 503s during deploy bursts | PgBouncer connection pooling; read replicas for dashboard queries |
| **Redis memory pressure** | Eviction of alert state; OOM | TTL on all keys; `maxmemory-policy allkeys-lru`; monitor `used_memory` |
| **S3 API throttling** | Thanos compaction/queries slow | S3 Requester Pays; partition by date; use S3 Express One Zone for hot data |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Component | Scaling Mechanism | Trigger |
|-----------|-------------------|---------|
| **ADOT Collectors** | DaemonSet (1 per node) + Deployment (sidecar) | Node count / pod count |
| **AMP Workspaces** | Multiple workspaces per environment/team | Service count, sample rate |
| **Flink (KDA/EMR)** | Parallelism = number of SLOs / task slots | Kafka lag, CPU utilization |
| **SLO API (ECS Fargate)** | Service Auto Scaling (target tracking) | CPU > 70%, RPS > 1000/task, latency p99 > 200ms |
| **ClickHouse** | Add shards (replicated) | Query latency, insert throughput, disk usage |
| **Aurora Read Replicas** | Add replicas (up to 15) | Read replica lag, CPU, connections |
| **ElastiCache Redis** | Add shards (cluster mode) | Memory usage > 70%, CPU > 60% |
| **Alertmanager** | 3+ replicas (static) | HA requirement (not auto-scaled) |

### Load Balancing

| Layer | Technology | Algorithm | Health Check |
|-------|------------|-----------|--------------|
| **External (Internet → API)** | ALB + CloudFront | Round-robin (ALB), Latency-based (CloudFront) | `/health` endpoint (HTTP 200) |
| **Internal (API → Aurora)** | RDS Proxy | Least connections | TCP + SQL `SELECT 1` |
| **Internal (API → Redis)** | Client-side (go-redis) | Consistent hashing (cluster slots) | PING command |
| **Internal (Flink → Kafka)** | Kafka consumer groups | Partition assignment (cooperative sticky) | Heartbeat + offset commit |
| **Notification (SNS → Lambda)** | SNS fan-out | Parallel invocation per subscription | Lambda retry + DLQ |

### Fault Tolerance

| Component | Redundancy | Failover | Data Protection |
|-----------|------------|----------|-----------------|
| **AMP** | 3 AZs per workspace | Automatic (managed) | 2h local + S3 durable |
| **Flink (KDA)** | Multi-AZ task managers | Automatic (KDA managed) | Checkpoints to S3 (exactly-once) |
| **SLO API** | 3+ tasks across AZs (ECS) | ALB health check (10s) | Stateless; config in Aurora |
| **Aurora Primary** | 1 writer + 1 sync standby (Multi-AZ) | < 30s automatic | Synchronous replication; point-in-time recovery |
| **Aurora Global DB** | Primary + 1 secondary region | < 1min (manual) | Asynchronous replication (RPO < 1s) |
| **ClickHouse** | 3 replicas per shard (ClickHouse Keeper) | Automatic leader election | Synchronous quorum writes (2/3) |
| **ElastiCache** | Cluster mode: 1 primary + 2 replicas per shard | Automatic (DNS failover) | Multi-AZ; AOF + RDB snapshots |
| **Alertmanager** | 3 replicas (HA mode) | Gossip-based leader election | In-memory state; config in S3/ConfigMap |

### Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **Platform Availability (API)** | 99.95% | Multi-AZ ECS, ALB, Aurora, Redis |
| **Metric Ingestion Availability** | 99.9% | AMP multi-AZ; ADOT local buffering |
| **Alert Delivery Latency (p99)** | < 30s | Alertmanager → SNS → Lambda (async) |
| **RPO (Config Data)** | 0 | Aurora synchronous replication |
| **RPO (Metrics)** | < 1 min | AMP → S3 (continuous); CRR to secondary region |
| **RTO (Primary Region Loss)** | < 15 min | Aurora Global DB failover; ECS standby tasks; Route 53 failover |
| **Backup Retention** | 3 years | Aurora automated backups + manual snapshots; S3 versioning + Glacier |

**DR Runbook (Region Loss):**
1. Detect via CloudWatch/Health alarms (automated)
2. Promote Aurora Global DB secondary to primary (manual approval)
3. Update Route 53 latency/geo records to point to standby region
4. Scale up ECS Fargate standby tasks in secondary region
5. Verify AMP workspace in secondary region has metric data (CRR)
6. Notify on-call via Chime/voice (bypasses potentially affected PagerDuty)
7. Post-incident: failback when primary restored

### Performance Optimization

| Optimization | Impact |
|--------------|--------|
| **Recording Rules in AMP** | Pre-compute common SLI queries (good/total rates) → 10x faster evaluation |
| **Flink Event-Time Windows** | Correct handling of late-arriving metrics; watermark = 2min |
| **ClickHouse Materialized Views** | Hourly/daily rollups → dashboard queries < 100ms |
| **Redis Pipeline + Lua** | Atomic alert state transitions; batch dashboard reads |
| **ALB + CloudFront** | TLS termination at edge; cache static assets; WAF at edge |
| **gRPC + HTTP/2** | Multiplexed connections; lower latency for API calls |
| **Connection Pooling (PgBouncer)** | 10x connection efficiency for Aurora |
| **S3 Intelligent-Tiering** | Auto-move cold data to IA/Glacier; 40% cost savings |

---

## 9. Security & Data Protection

### Authentication
- **Human Users**: AWS Cognito User Pools with OIDC/SAML federation (Okta, Azure AD, Google Workspace)
  - MFA enforced (TOTP, WebAuthn)
  - Session timeout: 12h; refresh token: 30 days
  - Passwordless login via magic links / WebAuthn
- **Service Accounts (CI/CD)**: IAM Roles for Service Accounts (IRSA) + Cognito machine-to-machine OAuth2
  - Short-lived JWTs (15 min); scoped to specific team/service
  - Rotated automatically via Kubernetes service account token projection

### Authorization
- **RBAC Model**:
  - Roles: `PlatformAdmin`, `SRE`, `ServiceOwner`, `TeamLead`, `Viewer`, `Auditor`
  - Permissions: `slo:read`, `slo:write`, `slo:delete`, `alert:manage`, `report:generate`, `config:manage`
- **Resource Scoping**: Team-based tenancy enforced via PostgreSQL Row-Level Security (RLS)
  ```sql
  ALTER TABLE slos ENABLE ROW LEVEL SECURITY;
  CREATE POLICY team_isolation ON slos
    USING (service_id IN (SELECT id FROM services WHERE team_id = current_setting('app.current_team_id')::uuid));
  ```
- **API Gateway**: ALB + Cognito authorizer + custom Lambda authorizer for fine-grained checks

### Data Encryption
| State | Mechanism | Key Management |
|-------|-----------|----------------|
| **In Transit (External)** | TLS 1.3 (ALB, CloudFront) | ACM managed certificates |
| **In Transit (Internal)** | mTLS (gRPC), TLS 1.3 (HTTP) | AWS Private CA / SPIFFE |
| **At Rest (Aurora)** | AES-256 | AWS KMS (CMK per environment) |
| **At Rest (ClickHouse/S3)** | AES-256 (SSE-S3 / SSE-KMS) | KMS CMK with automatic rotation |
| **At Rest (ElastiCache)** | AES-256 (in-transit + at-rest) | KMS CMK |
| **Secrets (API keys, webhooks)** | AWS Secrets Manager | KMS CMK; automatic rotation for supported types |

### PII / Sensitive Data
- **No PII in metrics**: SLI queries must not select user identifiers, emails, IPs
- **Label sanitization**: ADOT processors drop/redact high-cardinality labels (`user_id`, `request_id`, `ip`)
- **Audit logging**: All config changes, alert acknowledgments, report downloads logged to CloudTrail + ClickHouse
- **Data minimization**: Only store `team_id`, `service_id` — no user names in evaluation/alert tables
- **Retention enforcement**: TTL on ClickHouse tables; S3 lifecycle policies; GDPR deletion API

### Abuse Prevention
- **Rate Limiting**: ALB + WAF rate rules (1000 req/min per IP; 10000 req/min per team)
- **API Quotas**: Per-team quotas on SLO creates, alert policies, report generations (API Gateway usage plans)
- **Query Protection**: AMP query timeout (30s); max samples per query (10M); query concurrency limits
- **Alert Storm Protection**: Alertmanager grouping + inhibition; max alerts per receiver (1000/hour)
- **Cost Guardrails**: Budget alerts on AMP ingestion, S3 storage, Lambda invocations

### Audit Logging
| Event | Log Destination | Retention |
|-------|-----------------|-----------|
| SLO/Alert config CRUD | CloudTrail (data events) + ClickHouse `audit_log` | 7 years |
| Alert acknowledge/resolve/silence | ClickHouse `alert_events` | 3 years |
| Report generation/download | CloudTrail (S3 data events) + ClickHouse | 3 years |
| GitOps sync apply | API audit log + GitHub/GitLab audit log | 7 years |
| Authentication events | Cognito logs → CloudWatch → ClickHouse | 1 year |
| Authorization decisions | Lambda authorizer logs → CloudWatch | 90 days |

---

## 10. Observability & Operations

### Metrics (Platform Self-Monitoring)

| Metric | Type | Description | Alert Threshold |
|--------|------|-------------|-----------------|
| `slo_platform_evaluation_duration_seconds` | Histogram | End-to-end evaluation latency | p99 > 30s |
| `slo_platform_evaluations_total` | Counter | Total evaluations (success/error) | error rate > 1% |
| `slo_platform_burn_rate_calculation_seconds` | Histogram | Burn rate computation time | p99 > 5s |
| `slo_platform_alert_firing_total` | Counter | Alerts fired by severity | page alerts > 100/min |
| `slo_platform_alert_delivery_latency_seconds` | Histogram | Alertmanager → receiver latency | p99 > 30s |
| `slo_platform_api_request_duration_seconds` | Histogram | API latency by endpoint | p99 > 500ms |
| `slo_platform_clickhouse_insert_latency_seconds` | Histogram | ClickHouse batch insert time | p99 > 10s |
| `slo_platform_amp_query_latency_seconds` | Histogram | PromQL query latency | p99 > 10s |
| `slo_platform_kafka_consumer_lag` | Gauge | Flink consumer lag per partition | > 1000 messages |
| `slo_platform_aurora_cpu_utilization` | Gauge | Aurora writer CPU | > 80% for 5m |
| `slo_platform_redis_memory_used_bytes` | Gauge | ElastiCache memory usage | > 80% maxmemory |

### Logging
- **Structured JSON**: All services emit JSON logs with fields: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `message`, `attrs`
- **Correlation IDs**: `X-Request-ID` propagated via gRPC metadata, HTTP headers, Kafka headers
- **Log Levels**: `DEBUG` (dev), `INFO` (prod), `WARN` (degraded), `ERROR` (failed ops)
- **Destinations**: CloudWatch Logs (via FireLens/Fluent Bit) → OpenSearch Serverless for query
- **Retention**: 30 days hot (OpenSearch), 1 year cold (S3/Glacier)

### Distributed Tracing
- **Instrumentation**: AWS X-Ray SDK (Go, Node.js) + OpenTelemetry (Java, Python)
- **Propagation**: W3C TraceContext (`traceparent`, `tracestate`) across all services
- **Sampling**: 10% baseline; 100% for errors; adaptive for high-throughput paths
- **Key Spans**: API request → AMP query → Flink evaluation → ClickHouse write → Alert evaluation → Notification dispatch
- **Analysis**: X-Ray Service Map; latency percentiles per operation; error root cause

### Alerting (Platform Alerts)
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `SLOPlatformEvaluationLag` | Max evaluation age > 2 min | Page | Check Flink job health, Kafka lag |
| `SLOPlatformAMPQueryFailures` | AMP query error rate > 5% | Page | Check AMP workspace health, throttling |
| `SLOPlatformClickHouseInsertFailures` | Insert error rate > 1% | Page | Check ClickHouse disk, memory, replicas |
| `SLOPlatformAlertDeliveryFailures` | Notification failure rate > 10% | Page | Check SNS, Lambda, PagerDuty status |
| `SLOPlatformAuroraStorageLow` | Free storage < 20% | Ticket | Enable storage autoscaling; purge old data |
| `SLOPlatformRedisMemoryHigh` | Memory > 85% | Ticket | Scale cluster; review TTL policies |
| `SLOPlatformGitOpsSyncFailures` | Sync failure rate > 10% | Ticket | Check webhook delivery, manifest validity |

### Operational Recovery

| Incident Type | Diagnosis | Recovery Steps |
|---------------|-----------|----------------|
| **Evaluation pipeline stuck** | Check Flink dashboard: backpressure, checkpoint duration, Kafka lag | 1. Cancel stuck job 2. Restart from latest savepoint 3. Verify catch-up |
| **AMP ingestion down** | CloudWatch: `PrometheusRemoteWriteFailed`, AMP workspace status | 1. Verify ADOT health 2. Check AMP quota 3. Failover to secondary workspace |
| **Alert storm (cascading)** | Alertmanager: thousands of firing alerts; inhibition not working | 1. Silence root cause alert 2. Verify inhibition rules 3. Drain notification queue |
| **ClickHouse query timeout** | Long-running queries; merge mutations blocking | 1. Kill query 2. Optimize partition key 3. Add materialized view |
| **Aurora failover** | RDS event: `FailoverComplete`; API 503s for 30s | 1. Verify new writer 2. Check RDS Proxy 3. Confirm read replicas caught up |
| **GitOps drift** | API state ≠ Git manifest; diff webhook alerts | 1. Run `sync/slos/diff` 2. Force apply with `--prune` 3. Audit changes |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Alternatives Considered | Rationale |
|----------|--------|------------------------|-----------|
| **Metric Backend** | AMP (Managed Prometheus) | Self-hosted Thanos/Prometheus; Datadog; CloudWatch Metrics | PromQL native; 150M samples/sec; no ops burden; integrates with Grafana; cost-effective at scale |
| **Stream Processing** | Flink (KDA/EMR Serverless) | ksqlDB; custom Go workers; Spark Streaming | Exactly-once; event-time semantics; complex windowing; SQL interface; managed scaling |
| **Config Database** | Aurora PostgreSQL | DynamoDB; etcd; CockroachDB | Relational integrity for hierarchy; RLS for multi-tenancy; mature tooling; Global DB for DR |
| **Historical Analytics** | ClickHouse | TimescaleDB; Athena on Parquet; InfluxDB IOx | Columnar compression (10x); materialized views; sub-second aggregations; cost-effective |
| **Alert State** | ElastiCache Redis | In-memory (API pods); PostgreSQL; etcd | Sub-ms latency; atomic Lua scripts; pub/sub; cluster mode scales horizontally |
| **Burn Rate Alerting** | Multi-window (1h/6h/24h) | Single threshold; percentile-based; static budget % | Google SRE proven; detects fast/slow burns; tunable per SLO tier |
| **GitOps Sync** | Server-side apply + validation API | Client-side apply; ArgoCD; Flux | Declarative; drift detection; PR validation; audit trail |
| **SLO Hierarchy** | Weighted composite (MIN/AVG) | Simple rollup (AND/OR); no hierarchy | Reflects business impact; flexible aggregation; supports team/org dashboards |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **CloudWatch Metrics + Metric Math** | Limited cardinality; no PromQL; expensive at high cardinality; no downsampling |
| **Datadog / New Relic / Grafana Cloud** | Vendor lock-in; per-host/per-metric pricing unpredictable; less control over data |
| **ksqlDB for Stream Processing** | Limited exactly-once; weaker windowing; operational complexity of Kafka Streams |
| **DynamoDB for Config** | No relational integrity for hierarchy; no RLS; complex transactions for SLO+alert atomicity |
| **TimescaleDB for Analytics** | Row-oriented; slower aggregations; compression less effective than ClickHouse |
| **Single-window burn rate** | Misses slow burns (24h) or alerts too late on fast burns (1h) |
| **Polling-based evaluation (cron)** | Latency > 1min; thundering herd; no exactly-once; hard to scale |
| **No SLO hierarchy** | Cannot answer "is my team healthy?" without manual aggregation |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **AMP query concurrency limits** | Dashboard storms during incidents | Recording rules; Redis cache; read replicas |
| **Flink state size** | Large windows (30d) require significant state | Incremental aggregation; rockdb state backend; TTL on state |
| **ClickHouse mutation merges** | `ALTER TABLE ... DELETE` for GDPR slow | Partition by day; `TTL` for auto-expiry; avoid mutations |
| **Alertmanager HA scaling** | Limited to ~3 replicas; gossip overhead | Acceptable for alert routing; not a data plane |
| **Aurora write throughput** | Single writer limits config write QPS | Config writes are low (< 100/s); use read replicas for queries |
| **Cross-region latency** | DR region reads stale data | Async replication acceptable for DR; primary serves all writes |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **ML-based Anomaly Detection** | High | Detect burn rate anomalies without static thresholds; seasonal baselines |
| **Automated Error Budget Policies** | Medium | Freeze deployments when budget < 10%; auto-escalate |
| **Cost Attribution per SLO** | Medium | Join with CUR data; show $/error-budget-unit |
| **SLO Recommendations** | High | Analyze historical SLI distribution; suggest realistic targets |
| **Chaos Engineering Integration** | Medium | Inject latency/errors; verify SLO/alert behavior |
| **Multi-cloud Metric Federation** | High | Thanos/Querier across GCP/Azure/AWS; unified view |
| **Natural Language Query** | High | "Show me services burning budget fast" → SQL/PromQL generation |

---

## Interview Summary

### Core Architectural Decisions (Top 5)

1. **Managed Prometheus (AMP) + Flink for streaming evaluation** — Avoids operational burden of self-hosted Thanos/Prometheus while providing exactly-once, event-time processing for burn rate calculations at scale.

2. **Multi-window burn rate alerting (1h/6h/24h) based on Google SRE workbook** — Detects both fast burns (pages) and slow burns (tickets) with mathematically derived thresholds; eliminates alert fatigue from single-threshold approaches.

3. **Aurora PostgreSQL with Row-Level Security for multi-tenant config** — Strong consistency for SLO/alert definitions; RLS enforces team isolation at database level; Global DB provides cross-region DR with RPO < 1s.

4. **ClickHouse for historical analytics + materialized views** — Columnar storage enables sub-second dashboard queries over years of evaluations; hourly/daily rollups pre-computed via materialized views.

5. **GitOps-native API with server-side apply + validation** — Declarative SLO management; drift detection; PR-based review; audit trail; integrates with existing CI/CD.

### Biggest Technical Challenges

1. **Evaluation correctness at scale** — Computing accurate SLI values from high-cardinality metrics across 30-day windows without double-counting or gaps. Solved by Flink event-time windows with watermarks and exactly-once checkpoints.

2. **Alert storm prevention** — Cascading failures generate thousands of correlated alerts. Solved by Alertmanager inhibition rules (dependency-aware), grouping by service/SLI, and multi-window burn rate (slow burns don't page).

3. **Cross-region DR for stateful components** — Aurora Global DB + S3 CRR + ECS standby tasks provide RPO < 1min, RTO < 15min, but require careful failover orchestration (Step Functions runbook).

4. **Cost control at high cardinality** — 5M samples/sec ingestion. Solved by ADOT label sanitization, AMP recording rules for common SLIs, S3 Intelligent-Tiering, and downsampling after 14 days.

5. **Consistency vs. latency trade-off** — Config needs strong consistency; evaluations tolerate 30s staleness. Hybrid: PostgreSQL for config (strong), ClickHouse/Redis for evaluations (eventual).

### Key Trade-offs

| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Managed vs. Self-hosted** | AMP + KDA (managed) | Full control over Prometheus/Thanos tuning; potential vendor lock-in |
| **Stream vs. Batch evaluation** | Flink streaming (30s) | Simpler batch cron jobs; higher operational complexity |
| **ClickHouse vs. Athena** | ClickHouse (self-hosted) | Serverless convenience; operational overhead of ClickHouse cluster |
| **Multi-window alerts** | 3 windows (1h/6h/24h) | Simpler single-threshold; more tuning parameters |
| **SLO hierarchy** | Weighted composites | Simpler flat model; added complexity in rollup logic |

### Potential Follow-up Questions

1. **How do you handle SLI queries that are expensive or slow?**
   - Recording rules in AMP pre-aggregate common patterns; query timeout (30s); cache results in Redis (30s TTL); allow async evaluation with webhook callback.

2. **What happens when a service has zero traffic during an SLO window?**
   - `total == 0` → SLI = 1.0 (vacuous truth); error budget = 0; burn rate = 0; status = OK. Documented in SLO spec.

3. **How do you prevent alert flapping at threshold boundaries?**
   - Hysteresis: require burn rate > threshold for 2 consecutive evaluations to fire; < 0.8 * threshold for 3 evaluations to resolve.

4. **How do you correlate SLO burns with deployments?**
   - EventBridge receives deployment events (CodeDeploy, ArgoCD); enriches alerts with `deployment_id`; dashboard shows deployment markers on burn-down chart.

5. **Can you support non-time-based SLOs (e.g., batch job success rate)?**
   - Yes: SLI type `QUALITY` with custom `good_query`/`total_query` over job executions; window = "last 100 runs" via `offset` in PromQL.

6. **How do you migrate SLO definitions between environments (dev → staging → prod)?**
   - GitOps: separate manifests per environment; `sync/slos` API with `environment` label; CI pipeline promotes via PR; validation API catches env-specific metric differences.

7. **What's the cost model at 10,000 services?**
   - AMP: ~$0.90/million samples ingested + $0.35/million samples stored → ~$400/month
   - KDA (Flink): ~$0.11/KPU-hour → ~$2,000/month for 50 KPUs
   - Aurora: ~$500/month (db.r6g.xlarge Multi-AZ)
   - ClickHouse: ~$1,500/month (3 r6g.2xlarge)
   - ElastiCache: ~$800/month (cluster mode, 3 shards)
   - **Total: ~$5,200/month** (excl. data transfer, S3, Lambda)

---

*Document Version: 1.0*  
*Generated: 2026-12-06*  
*Template: Generic_format.md v1.0*