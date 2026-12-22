# System Design: Plugin-Based Notification Framework

## 1. Problem Understanding

### Problem Statement
Design a **Plugin-Based Notification Framework** that allows applications to send notifications across multiple channels (email, SMS, push, in-app, webhook, Slack, etc.) through a unified API. The framework must support **extensible channel plugins** so new delivery channels can be added without modifying core code, support **templating with personalization**, respect **user preferences and opt-outs**, provide **delivery tracking and observability**, and handle **retries, deduplication, and failure isolation** at scale.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What channels must be supported out of the box? | Email (SES/SendGrid), SMS (Twilio/SNS), Push (FCM/APNs), In-App, Webhook, Slack. Extensible for custom channels. |
| Is this a real-time or batch system? | Soft real-time: target < 5s p99 for single notifications; batch campaigns can tolerate minutes. |
| Who are the producers? | Internal microservices, scheduled jobs, event-driven workflows, user-triggered actions. |
| What is the scale? | 10M notifications/day baseline, 100M/day peak (marketing campaigns), 10K QPS peak. |
| Do we need multi-tenancy? | Yes — SaaS platform serving multiple customers (organizations), each with isolated templates, plugins, and preferences. |
| What are the delivery guarantees? | At-least-once with idempotency keys; exactly-once effect via deduplication. |
| How are plugins deployed? | Plugins are versioned, sandboxed (WASM or separate process), registered via API, and loaded dynamically. |
| What templating engine? | Liquid/Handlebars-compatible with per-channel overrides, localization, and preview API. |

### Scope & Assumptions
**In Scope:**
- Core notification API (send, batch send, schedule, cancel)
- Plugin registry and lifecycle management (register, enable/disable, version, health)
- Channel abstraction with unified interface
- Template management (CRUD, versioning, preview, localization)
- User preference center (opt-in/out, channel preferences, quiet hours, frequency caps)
- Delivery pipeline: validation → templating → routing → queue → plugin execution → tracking
- Retry with exponential backoff, dead-letter queue (DLQ), circuit breaker per channel
- Idempotency keys for exactly-once effect
- Observability: metrics, logs, traces, alerting, delivery dashboards
- Multi-tenancy with data isolation

**Out of Scope:**
- Building the actual third-party provider integrations (Twilio, SendGrid, FCM, etc.) — assumed as plugin implementations
- User authentication/authorization (assumed handled by API Gateway)
- Campaign management / journey builder (higher-level product feature)
- A/B testing for notifications (separate experimentation platform)
- Real-time in-app websocket delivery (separate real-time service; this framework hands off to it)

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Producer Service** | Internal microservice sending notifications (e.g., Order Service, Auth Service) |
| **Platform Admin** | Configures global plugins, default templates, rate limits |
| **Tenant Admin** | Manages tenant-specific templates, plugins, preferences, branding |
| **End User** | Receives notifications; manages preferences via Preference Center |
| **Plugin Developer** | Writes custom channel plugins (internal or third-party) |
| **On-Call Engineer** | Monitors delivery health, investigates DLQ, handles incidents |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | **Send Notification**: Accept notification request with template ID, recipient(s), channel overrides, variables, idempotency key, priority, scheduled time | P0 |
| FR2 | **Batch Send**: Accept up to 10K recipients in single request; fan out asynchronously | P0 |
| FR3 | **Template Management**: CRUD templates with versioning, per-channel content, localization, preview API | P0 |
| FR4 | **Plugin Registration**: Register channel plugins with manifest (name, version, config schema, supported features) | P0 |
| FR5 | **Plugin Lifecycle**: Enable/disable, health checks, version rollout (canary), deprecation | P0 |
| FR6 | **Channel Abstraction**: Unified interface for all channels: `send(NotificationContext) → DeliveryResult` | P0 |
| FR7 | **User Preferences**: Per-user opt-in/out per channel, quiet hours (timezone-aware), frequency caps (max N per window) | P0 |
| FR8 | **Delivery Tracking**: Persist delivery status (queued, sent, delivered, failed, bounced, opened, clicked) with timestamps | P0 |
| FR9 | **Retry & DLQ**: Configurable retry policy per channel (max attempts, backoff, jitter); DLQ after exhaustion | P0 |
| FR10 | **Idempotency**: Deduplicate by idempotency key (24h TTL); return original result on duplicate | P0 |
| FR11 | **Webhook Callbacks**: POST delivery status updates to producer-registered webhook URLs | P1 |
| FR12 | **Scheduling**: Send at specific time or with delay; support recurring (cron-like) | P1 |
| FR13 | **Tenant Isolation**: Data, config, and plugin execution isolated per tenant | P0 |
| FR14 | **Observability API**: Query delivery status, metrics, logs by notification ID, tenant, template, channel | P0 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Availability** | 99.99% (multi-AZ, stateless workers) |
| NFR2 | **Latency (p99)** | < 5s end-to-end for single notification; < 30s for batch fan-out completion |
| NFR3 | **Throughput** | 10K QPS sustained, 50K QPS burst (absorbed by queue) |
| NFR4 | **Durability** | Zero notification loss; at-least-once delivery |
| NFR5 | **Consistency** | Eventual for delivery status; strong for template/plugin CRUD |
| NFR6 | **Scalability** | Horizontal scaling of API, workers, plugins; partition by tenant + notification ID |
| NFR7 | **Security** | Encryption in transit (TLS 1.3) and at rest (AES-256); PII masking in logs; plugin sandboxing |
| NFR8 | **Plugin Isolation** | Fault in one plugin cannot crash core or other plugins; resource limits (CPU, memory, timeout) |
| NFR9 | **Observability** | 100% trace coverage; < 1min metric latency; structured JSON logs with correlation IDs |
| NFR10 | **Recovery** | RTO < 5min, RPO = 0 (queue + DB replication); DLQ replay capability |

### Out of Scope
- Campaign orchestration, A/B testing, journey builder
- Real-time in-app websocket server (hand-off only)
- Building provider SDKs (Twilio, SendGrid, FCM, etc.)
- User authentication/authorization (delegated to API Gateway)
- Billing/metering for notification volume

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Tenants | 1,000 | SaaS platform scale |
| MAU (end users) | 50M | 50K avg users/tenant |
| DAU | 10M | 20% of MAU |
| Notifications/day (baseline) | 10M | Transactional + engagement |
| Notifications/day (peak) | 100M | Marketing campaigns, flash sales |
| Average QPS | ~115 | 10M / 86,400 |
| Peak QPS | ~1,150 | 100M / 86,400 |
| **Peak QPS (with burst factor 10x)** | **~10,000** | Campaign sends in minutes |
| Batch fan-out size | Up to 10K recipients | Single API call |
| Channels per notification | 1–3 (avg 1.5) | User preferences + fallback |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| **Write** (send, template/plugin CRUD, preference updates) | 30% | Send dominates |
| **Read** (delivery status, preview, metrics, logs) | 70% | Dashboards, status polling, webhook callbacks |

### Storage Estimation
| Entity | Daily Volume | Record Size | Daily Storage | Annual (3yr retention) |
|--------|--------------|-------------|---------------|------------------------|
| Notification (core) | 10M | 500 B | 5 GB | ~5.5 TB |
| Delivery Attempt | 15M (1.5x) | 300 B | 4.5 GB | ~5 TB |
| Template | 10K (total) | 5 KB | Negligible | 50 MB |
| Plugin Manifest | 100 (total) | 10 KB | Negligible | 1 MB |
| User Preferences | 50M users | 200 B | 10 GB (one-time) | 10 GB |
| Idempotency Keys | 10M/day | 200 B | 2 GB/day (TTL 24h) | Rolling |
| **Total (hot)** | | | **~22 GB/day** | **~11 TB (3yr)** |

**Object Storage (S3)**: Template assets, plugin WASM binaries, DLQ payloads → ~1 TB/year

### Bandwidth Estimation
| Direction | Calculation | Estimate |
|-----------|-------------|----------|
| **Ingress** (API requests) | 10K QPS × 2 KB avg | ~20 MB/s (160 Gbps) peak |
| **Egress** (to providers) | 15M deliveries/day × 1 KB | ~170 MB/s avg, ~1.7 GB/s peak |
| **Inter-service** (queue, DB, cache) | 3× write volume | ~60 MB/s avg |

### Key Observations
1. **Queue is critical**: Peak 10K QPS → 100K messages/sec into queue (with fan-out). Must absorb bursts without backpressure on producers.
2. **Plugin execution is the bottleneck**: External provider latency (100ms–5s) dominates. Workers must be horizontally scalable and isolated per channel.
3. **Idempotency key store**: 10M keys/day with 24h TTL → ~10M active keys. Redis with TTL eviction fits.
4. **Multi-tenancy partitioning**: Shard by `tenant_id` for templates, preferences, plugins. Notification routing key = `tenant_id + notification_id`.
5. **Read-heavy delivery status**: Use read replicas + caching (ElastiCache) for status queries.

---

## 4. API Design

### API Endpoints
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/notifications` | Send single notification |
| `POST` | `/v1/notifications/batch` | Send batch (up to 10K recipients) |
| `GET` | `/v1/notifications/{id}` | Get delivery status |
| `POST` | `/v1/notifications/{id}/cancel` | Cancel scheduled/queued notification |
| `POST` | `/v1/templates` | Create template |
| `GET` | `/v1/templates/{id}` | Get template |
| `PUT` | `/v1/templates/{id}` | Update template (creates new version) |
| `DELETE` | `/v1/templates/{id}` | Delete template |
| `GET` | `/v1/templates/{id}/versions` | List template versions |
| `POST` | `/v1/templates/{id}/preview` | Render preview with sample variables |
| `POST` | `/v1/plugins` | Register plugin (admin) |
| `GET` | `/v1/plugins` | List plugins |
| `GET` | `/v1/plugins/{id}` | Get plugin manifest |
| `PUT` | `/v1/plugins/{id}/enable` | Enable/disable plugin |
| `PUT` | `/v1/plugins/{id}/config` | Update plugin config (per-tenant override) |
| `GET` | `/v1/preferences/{user_id}` | Get user preferences |
| `PUT` | `/v1/preferences/{user_id}` | Update user preferences |
| `POST` | `/v1/webhooks/delivery` | Register delivery webhook (producer) |

### Request / Response Examples

#### Send Notification
```http
POST /v1/notifications
Idempotency-Key: notif-abc-123
Content-Type: application/json
X-Tenant-ID: tenant-456

{
  "template_id": "welcome-email-v2",
  "recipients": [
    { "user_id": "user-789", "channels": ["email", "push"], "variables": { "name": "Alice" } },
    { "user_id": "user-790", "channels": ["sms"], "variables": { "name": "Bob", "code": "1234" } }
  ],
  "priority": "high",
  "scheduled_at": "2025-01-15T10:00:00Z",
  "webhook_url": "https://ordersvc.example.com/callbacks/notification",
  "metadata": { "order_id": "ord-123", "correlation_id": "corr-456" }
}
```

**Response (202 Accepted):**
```json
{
  "notification_id": "notif-xyz-789",
  "status": "queued",
  "recipients": [
    { "user_id": "user-789", "recipient_id": "rcpt-1", "status": "queued" },
    { "user_id": "user-790", "recipient_id": "rcpt-2", "status": "queued" }
  ],
  "created_at": "2025-01-15T09:59:58Z"
}
```

#### Template Preview
```http
POST /v1/templates/welcome-email-v2/preview
Content-Type: application/json

{
  "channel": "email",
  "locale": "en-US",
  "variables": { "name": "Alice", "company": "Acme Inc" }
}
```

**Response:**
```json
{
  "subject": "Welcome to Acme Inc, Alice!",
  "body_html": "<html>...",
  "body_text": "Welcome to Acme Inc, Alice!...",
  "rendered_at": "2025-01-15T09:59:59Z"
}
```

#### Plugin Registration
```http
POST /v1/plugins
Content-Type: application/json

{
  "name": "slack",
  "version": "1.2.0",
  "description": "Slack channel plugin",
  "entry_point": "wasm://slack-plugin-v1.2.0.wasm",
  "config_schema": {
    "type": "object",
    "properties": {
      "bot_token": { "type": "string", "format": "secret" },
      "signing_secret": { "type": "string", "format": "secret" },
      "default_channel": { "type": "string" }
    },
    "required": ["bot_token"]
  },
  "capabilities": {
    "supports_batch": true,
    "supports_rich_formatting": true,
    "max_payload_bytes": 40000,
    "rate_limit_qps": 50
  },
  "health_check": { "type": "http", "path": "/health" }
}
```

### Authentication / Authorization
- **API Gateway** validates JWT (RS256) issued by Auth Service
- **Scopes**: `notifications:send`, `templates:write`, `plugins:admin`, `preferences:write`
- **Tenant isolation**: `X-Tenant-ID` header required; gateway enforces tenant matches token claim
- **Plugin registration**: Restricted to platform admins (`plugins:admin` scope)

### Pagination / Filtering
- List endpoints support `?page=1&page_size=50&sort=-created_at`
- Filter: `?status=failed&channel=email&since=2025-01-01`
- Cursor-based pagination for high-volume lists (delivery attempts)

### Idempotency
- **Header**: `Idempotency-Key` (client-generated UUID v4 or deterministic hash)
- **TTL**: 24 hours in Redis
- **Behavior**: 
  - First request: processes, stores result with key
  - Duplicate within TTL: returns stored response (200 OK with `X-Idempotent-Replay: true`)
  - Different payload with same key: **409 Conflict** (payload hash mismatch)
- **Scope**: Per tenant + key

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| 400 | Invalid request (validation error) | No |
| 401 | Invalid/expired token | No |
| 403 | Scope/tenant mismatch | No |
| 404 | Template/plugin not found | No |
| 409 | Idempotency key conflict (payload mismatch) | No |
| 429 | Rate limited (per-tenant QPS) | Yes (Retry-After) |
| 500 | Internal error | Yes |
| 503 | Queue/plugin unavailable | Yes |

---

## 5. Data Model & Database Design

### Core Entities
```mermaid
erDiagram
    TENANT ||--o{ TEMPLATE : owns
    TENANT ||--o{ PLUGIN_CONFIG : configures
    TENANT ||--o{ USER_PREFERENCE : manages
    TENANT ||--o{ NOTIFICATION : sends
    TEMPLATE ||--o{ TEMPLATE_VERSION : versions
    NOTIFICATION ||--o{ RECIPIENT : fans_out_to
    RECIPIENT ||--o{ DELIVERY_ATTEMPT : attempts
    PLUGIN ||--o{ PLUGIN_CONFIG : configured_as
    USER_PREFERENCE }|--|| USER : belongs_to
```

### Database Selection
| Data | Store | Justification |
|------|-------|---------------|
| **Tenants, Templates, Versions, Plugins, Plugin Configs** | **PostgreSQL (Aurora)** | Relational, ACID for config CRUD, complex queries, foreign keys, JSONB for flexible schema |
| **User Preferences** | **PostgreSQL (Aurora)** | Per-user rows, indexed by `user_id`, strong consistency for opt-out enforcement |
| **Notifications, Recipients, Delivery Attempts** | **PostgreSQL (Aurora) + Partitioning** | High write volume, time-series access patterns, partition by `tenant_id + created_at` (monthly) |
| **Idempotency Keys** | **Redis (ElastiCache)** | Sub-ms latency, TTL auto-expiry, atomic SETNX |
| **Delivery Status Cache** | **Redis (ElastiCache)** | Hot reads for status polling, TTL 1h |
| **Plugin WASM Binaries / Template Assets** | **S3** | Large blobs, versioned, CDN-backed |
| **DLQ Payloads / Audit Logs** | **S3 + Athena** | Cheap long-term storage, queryable for investigations |
| **Analytics / Metrics** | **ClickHouse** | OLAP for dashboards, aggregations, retention |

### Schema Design (PostgreSQL)

#### `tenants`
```sql
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'active', -- active, suspended, deleted
    settings        JSONB NOT NULL DEFAULT '{}',           -- global defaults, rate limits
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

#### `templates` & `template_versions`
```sql
CREATE TABLE templates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    current_version INT NOT NULL DEFAULT 1,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, name)
);

CREATE TABLE template_versions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    template_id     UUID NOT NULL REFERENCES templates(id) ON DELETE CASCADE,
    version         INT NOT NULL,
    subject         VARCHAR(500),                          -- for email/push
    content         JSONB NOT NULL,                        -- { "email": { "html": "...", "text": "..." }, "push": { "title": "...", "body": "..." }, "sms": { "text": "..." } }
    locale          VARCHAR(10) NOT NULL DEFAULT 'en-US',
    variables_schema JSONB,                                -- JSON Schema for validation
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by      UUID NOT NULL,
    UNIQUE (template_id, version, locale)
);
CREATE INDEX idx_template_versions_template ON template_versions(template_id, version DESC);
```

#### `plugins` & `plugin_configs`
```sql
CREATE TABLE plugins (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(100) NOT NULL UNIQUE,          -- e.g., "email", "slack", "webhook"
    version         VARCHAR(50) NOT NULL,
    description     TEXT,
    entry_point     VARCHAR(500) NOT NULL,                 -- s3://bucket/key or wasm://...
    config_schema   JSONB NOT NULL,                        -- JSON Schema for config validation
    capabilities    JSONB NOT NULL DEFAULT '{}',           -- batch, rich_formatting, rate_limit_qps, etc.
    health_check    JSONB,                                 -- { "type": "http", "path": "/health" }
    status          VARCHAR(20) NOT NULL DEFAULT 'active', -- active, deprecated, disabled
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (name, version)
);

CREATE TABLE plugin_configs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    plugin_id       UUID NOT NULL REFERENCES plugins(id),
    config          JSONB NOT NULL,                        -- validated against plugin.config_schema
    is_enabled      BOOLEAN NOT NULL DEFAULT true,
    priority        INT NOT NULL DEFAULT 100,              -- for fallback ordering
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, plugin_id)
);
CREATE INDEX idx_plugin_configs_tenant ON plugin_configs(tenant_id, is_enabled);
```

#### `user_preferences`
```sql
CREATE TABLE user_preferences (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         VARCHAR(255) NOT NULL,                 -- external user ID
    channel         VARCHAR(50) NOT NULL,                  -- email, sms, push, in_app, webhook, slack
    enabled         BOOLEAN NOT NULL DEFAULT true,
    quiet_hours_start TIME,                                -- e.g., '22:00:00'
    quiet_hours_end   TIME,                                -- e.g., '08:00:00'
    timezone        VARCHAR(50) NOT NULL DEFAULT 'UTC',
    frequency_cap   INT,                                   -- max per window
    frequency_window VARCHAR(20),                          -- hour, day, week
    metadata        JSONB NOT NULL DEFAULT '{}',           -- channel-specific (e.g., email_format: html)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, user_id, channel)
);
CREATE INDEX idx_user_prefs_tenant_user ON user_preferences(tenant_id, user_id);
```

#### `notifications` (partitioned by `tenant_id + created_at` monthly)
```sql
CREATE TABLE notifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    template_id     UUID NOT NULL REFERENCES templates(id),
    template_version INT NOT NULL,
    idempotency_key VARCHAR(255),                          -- nullable for non-idempotent
    priority        VARCHAR(20) NOT NULL DEFAULT 'normal', -- low, normal, high, critical
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',-- pending, queued, processing, completed, failed, cancelled
    scheduled_at    TIMESTAMPTZ,                           -- null = immediate
    webhook_url     TEXT,
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
) PARTITION BY RANGE (created_at);

-- Monthly partitions created automatically via pg_partman or migration
-- CREATE TABLE notifications_2025_01 PARTITION OF notifications FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');
CREATE INDEX idx_notifications_tenant_status ON notifications(tenant_id, status, created_at);
CREATE INDEX idx_notifications_idempotency ON notifications(tenant_id, idempotency_key) WHERE idempotency_key IS NOT NULL;
```

#### `recipients` (partitioned same as notifications)
```sql
CREATE TABLE recipients (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    notification_id UUID NOT NULL,
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         VARCHAR(255) NOT NULL,
    channels        VARCHAR(50)[] NOT NULL,                -- requested channels
    variables       JSONB NOT NULL DEFAULT '{}',
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',-- pending, queued, sent, delivered, failed, bounced, opened, clicked
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);
CREATE INDEX idx_recipients_notification ON recipients(notification_id);
CREATE INDEX idx_recipients_tenant_user ON recipients(tenant_id, user_id, created_at);
```

#### `delivery_attempts` (partitioned by `created_at` monthly)
```sql
CREATE TABLE delivery_attempts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    recipient_id    UUID NOT NULL REFERENCES recipients(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    channel         VARCHAR(50) NOT NULL,
    plugin_name     VARCHAR(100) NOT NULL,
    plugin_version  VARCHAR(50) NOT NULL,
    attempt_number  INT NOT NULL DEFAULT 1,
    status          VARCHAR(20) NOT NULL,                  -- queued, sending, sent, delivered, failed, bounced
    provider_message_id VARCHAR(255),                      -- e.g., SES message ID, Twilio SID
    error_code      VARCHAR(100),
    error_message   TEXT,
    latency_ms      INT,
    request_payload JSONB,                                 -- sanitized (no secrets)
    response_payload JSONB,                                -- sanitized
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
) PARTITION BY RANGE (created_at);
CREATE INDEX idx_delivery_recipient ON delivery_attempts(recipient_id, attempt_number);
CREATE INDEX idx_delivery_tenant_channel ON delivery_attempts(tenant_id, channel, status, created_at);
```

### Indexing Strategy
| Table | Index | Purpose |
|-------|-------|---------|
| `notifications` | `(tenant_id, status, created_at)` | List notifications by tenant + status |
| `notifications` | `(tenant_id, idempotency_key)` | Idempotency lookup |
| `recipients` | `(notification_id)` | Fan-out lookup |
| `recipients` | `(tenant_id, user_id, created_at)` | User notification history |
| `delivery_attempts` | `(recipient_id, attempt_number)` | Retry logic |
| `delivery_attempts` | `(tenant_id, channel, status, created_at)` | Channel health dashboards |
| `user_preferences` | `(tenant_id, user_id)` | Preference resolution |
| `plugin_configs` | `(tenant_id, is_enabled)` | Active plugin enumeration |

### Partitioning / Sharding
- **PostgreSQL**: Native range partitioning on `created_at` (monthly) for `notifications`, `recipients`, `delivery_attempts`. Sub-partition by `tenant_id` hash if single partition > 100GB.
- **Redis**: Sharded by `tenant_id` (consistent hashing) for idempotency keys and status cache.
- **Kafka/SQS**: Partition by `tenant_id` for ordering per tenant; `notification_id` as message key for per-notification ordering.

### Data Lifecycle
| Data | Retention | Archival |
|------|-----------|----------|
| Notifications / Recipients | 3 years hot (Aurora) | → S3 Parquet + Athena |
| Delivery Attempts | 1 year hot | → S3 Parquet + Athena |
| Idempotency Keys | 24 hours (TTL) | Auto-evicted |
| Template Versions | Indefinite | Never deleted |
| Plugin Configs | Indefinite | Soft delete |
| User Preferences | Indefinite | GDPR delete on request |
| DLQ Payloads | 30 days | → S3 for investigation |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Clients"]
        Producer[Producer Services]
        Admin[Admin UI / CLI]
        User[End User Pref Center]
    end

    subgraph Edge["Edge Layer"]
        DNS[DNS / Route53]
        CDN[CDN / CloudFront]
        GW[API Gateway]
        Auth[Auth / Rate Limit]
    end

    subgraph Core["Core Services"]
        API[Notification API<br/>Stateless]
        TemplateSvc[Template Service]
        PluginReg[Plugin Registry]
        PrefSvc[Preference Service]
        Scheduler[Scheduler Service]
    end

    subgraph Data["Data Layer"]
        PG[(PostgreSQL<br/>Aurora)]
        Redis[(Redis<br/>ElastiCache)]
        S3[(Object Storage<br/>S3)]
        Kafka[Message Queue<br/>Kafka / SQS]
        ClickHouse[(Analytics<br/>ClickHouse)]
    end

    subgraph Workers["Delivery Workers"]
        Router[Channel Router]
        PluginHost[Plugin Host<br/>WASM / Process]
        EmailPlugin[Email Plugin]
        SMSPlugin[SMS Plugin]
        PushPlugin[Push Plugin]
        InAppPlugin[In-App Plugin]
        WebhookPlugin[Webhook Plugin]
        SlackPlugin[Slack Plugin]
        CustomPlugin[Custom Plugins...]
    end

    subgraph Observability["Observability"]
        Metrics[Metrics / Prometheus]
        Logs[Structured Logs]
        Traces[Distributed Traces]
        Alerts[Alerting]
        Dashboard[Delivery Dashboards]
    end

    Producer --> DNS
    Admin --> DNS
    User --> DNS
    DNS --> CDN
    CDN --> GW
    GW --> Auth
    Auth --> API
    Auth --> TemplateSvc
    Auth --> PluginReg
    Auth --> PrefSvc
    Auth --> Scheduler

    API --> PG
    API --> Redis
    API --> Kafka
    TemplateSvc --> PG
    TemplateSvc --> S3
    PluginReg --> PG
    PluginReg --> S3
    PrefSvc --> PG
    PrefSvc --> Redis
    Scheduler --> Kafka

    Kafka --> Router
    Router --> PluginHost
    PluginHost --> EmailPlugin
    PluginHost --> SMSPlugin
    PluginHost --> PushPlugin
    PluginHost --> InAppPlugin
    PluginHost --> WebhookPlugin
    PluginHost --> SlackPlugin
    PluginHost --> CustomPlugin

    EmailPlugin --> PG
    EmailPlugin --> Redis
    EmailPlugin --> ClickHouse
    SMSPlugin --> PG
    SMSPlugin --> Redis
    SMSPlugin --> ClickHouse
    PushPlugin --> PG
    PushPlugin --> Redis
    PushPlugin --> ClickHouse
    InAppPlugin --> PG
    InAppPlugin --> Redis
    InAppPlugin --> ClickHouse
    WebhookPlugin --> PG
    WebhookPlugin --> Redis
    WebhookPlugin --> ClickHouse
    SlackPlugin --> PG
    SlackPlugin --> Redis
    SlackPlugin --> ClickHouse
    CustomPlugin --> PG
    CustomPlugin --> Redis
    CustomPlugin --> ClickHouse

    API --> Metrics
    API --> Logs
    API --> Traces
    Router --> Metrics
    Router --> Logs
    Router --> Traces
    PluginHost --> Metrics
    PluginHost --> Logs
    PluginHost --> Traces
    Metrics --> Alerts
    Logs --> Dashboard
    Traces --> Dashboard
```

### Component Responsibilities

| Component | Responsibility | Scaling |
|-----------|----------------|---------|
| **API Gateway** | TLS termination, auth, rate limiting, request routing, request/response transformation | Horizontal (stateless) |
| **Notification API** | Validate request, resolve template, check idempotency, enforce preferences, fan-out to recipients, enqueue to Kafka | Horizontal (stateless), 10+ replicas |
| **Template Service** | CRUD templates, versioning, rendering (Liquid), preview, asset management | Horizontal, read-heavy |
| **Plugin Registry** | Plugin registration, manifest validation, versioning, enable/disable, config schema, health checks | Low write, horizontal reads |
| **Preference Service** | User preference CRUD, caching, quiet-hours evaluation, frequency cap checking | Horizontal, read-heavy |
| **Scheduler Service** | Delayed/cron sends, writes to Kafka at scheduled time | Horizontal, leader election for cron |
| **Channel Router** | Consumes from Kafka, resolves channel plugins per recipient, applies fallback, dispatches to Plugin Host | Horizontal, partitioned by tenant |
| **Plugin Host** | Sandboxed execution (WASM runtime or sidecar process), resource limits, timeout, plugin lifecycle | Horizontal, per-channel pools |
| **Channel Plugins** | Implement `send(ctx) → result`; handle provider SDK, retries, mapping to unified result | Embedded in host |
| **PostgreSQL (Aurora)** | System of record: tenants, templates, plugins, preferences, notifications, delivery attempts | Read replicas, partitioning |
| **Redis (ElastiCache)** | Idempotency keys, preference cache, delivery status cache, rate limit counters | Cluster mode, multi-AZ |
| **Kafka / SQS** | Async buffer between API and workers; absorption of bursts; replay for DLQ | Partitioned by tenant |
| **S3** | Plugin WASM binaries, template assets, DLQ payloads, audit logs | Versioned, lifecycle policies |
| **ClickHouse** | Analytics: delivery rates, latency percentiles, channel health, tenant usage | Columnar, partitioned by day |

### Communication Patterns
| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Client → API | Synchronous | HTTPS / REST (JSON) |
| API → Kafka | Async produce | Kafka protocol / SQS HTTPS |
| Kafka → Router | Async consume | Kafka consumer groups |
| Router → Plugin Host | Sync RPC (in-process or gRPC) | gRPC / WASM call |
| Plugin Host → Provider | Sync HTTP | Provider SDK / REST |
| Worker → PostgreSQL | Sync | pgx / asyncpg |
| Worker → Redis | Sync | Redis protocol |
| Worker → ClickHouse | Async batch insert | HTTP / native |
| Scheduler → Kafka | Async produce | Kafka protocol |

### Request / Data Flow (Send Notification)
```mermaid
sequenceDiagram
    participant Producer
    participant GW as API Gateway
    participant API as Notification API
    participant Redis
    participant PG as PostgreSQL
    participant Kafka
    participant Router as Channel Router
    participant Host as Plugin Host
    participant Plugin as Channel Plugin
    participant Provider as External Provider

    Producer->>GW: POST /v1/notifications (Idempotency-Key)
    GW->>API: Forward (validated auth, tenant)
    API->>Redis: CHECK idempotency key (SETNX)
    alt Key exists
        Redis-->>API: Return stored response
        API-->>Producer: 200 OK (X-Idempotent-Replay)
    else New key
        API->>PG: Fetch template + versions
        API->>PrefSvc: Resolve preferences per recipient
        API->>PG: INSERT notification + recipients (status=queued)
        API->>Kafka: PRODUCE NotificationEnqueued events (per recipient)
        API->>Redis: STORE idempotency key + response
        API-->>Producer: 202 Accepted (notification_id)
    end

    Kafka->>Router: CONSUME (partitioned by tenant)
    Router->>PG: FETCH recipient + template + plugin config
    Router->>Host: DISPATCH send(NotificationContext)
    Host->>Plugin: EXECUTE send(ctx) [sandboxed, timeout]
    Plugin->>Provider: HTTP CALL (SES, Twilio, FCM, etc.)
    Provider-->>Plugin: Response
    Plugin-->>Host: DeliveryResult
    Host-->>Router: Result
    Router->>PG: UPDATE delivery_attempt + recipient status
    Router->>Redis: UPDATE status cache
    Router->>ClickHouse: INSERT analytics event
    Router->>Kafka: PRODUCE DeliveryStatusEvent (for webhooks)
```

### Technology Choices Justification
| Choice | Rationale |
|--------|-----------|
| **PostgreSQL (Aurora)** | Relational integrity for config, ACID for notification/recipient creation, JSONB for flexible schemas, partitioning for time-series scale, read replicas for read-heavy status queries |
| **Redis (ElastiCache)** | Sub-ms for idempotency (SETNX), preference caching, rate limiting counters, status cache; TTL auto-expiry; cluster mode for scale |
| **Kafka (MSK) / SQS** | Kafka for high-throughput, replay, ordering per tenant; SQS as simpler alternative if Kafka ops burden too high. Both absorb bursts. |
| **WASM (Wasmtime/Wasmer)** | Plugin sandboxing: memory/CPU limits, fast startup, language-agnostic (Rust, Go, TS compile to WASM), no container overhead |
| **ClickHouse** | OLAP for analytics dashboards: aggregations, percentiles, retention queries; columnar compression |
| **S3** | Immutable blobs (WASM, assets), versioning, lifecycle to Glacier, Athena-queryable DLQ |
| **API Gateway (AWS)** | Managed auth, rate limiting, throttling, request validation, WAF integration |
| **Lambda (optional)** | For sporadic scheduler, webhook delivery, DLQ processor — pay-per-use |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Send Notification (Detailed)

```mermaid
flowchart TD
    A[Receive Request] --> B{Idempotency Key?}
    B -->|Yes| C[Redis SETNX key]
    C -->|Exists| D[Return Cached Response]
    C -->|New| E[Validate Request]
    B -->|No| E
    E --> F[Fetch Template + Version]
    F --> G[Resolve Recipients]
    G --> H[Check Preferences per Recipient]
    H --> I[Filter Channels by Prefs]
    I --> J[Apply Quiet Hours / Freq Caps]
    J --> K[Build NotificationContext per Channel]
    K --> L[INSERT Notification + Recipients]
    L --> M[PRODUCE to Kafka per Recipient+Channel]
    M --> N[STORE Idempotency Key + Response]
    N --> O[Return 202 Accepted]
```

**Key Steps:**
1. **Idempotency Check**: `SET key value EX 86400 NX` — atomic, returns cached response if exists
2. **Template Resolution**: Fetch `template_versions` by `template_id + version` (or current_version)
3. **Preference Resolution**: 
   - Batch fetch `user_preferences` for all recipients (single query with `IN`)
   - Merge with tenant defaults
   - Evaluate: `enabled=true` AND `now() NOT IN quiet_hours` AND `frequency_cap not exceeded`
   - Frequency cap: Redis counter `freq:{tenant}:{user}:{channel}:{window}` with TTL = window
4. **Channel Selection**: Recipient requests `["email", "push"]` → preferences allow `email` only → final channels = `["email"]`
5. **Fan-out**: One Kafka message per `(recipient_id, channel)` for independent retry/tracking
6. **Kafka Message Schema**:
```json
{
  "event": "NotificationEnqueued",
  "notification_id": "notif-xyz",
  "recipient_id": "rcpt-1",
  "channel": "email",
  "tenant_id": "tenant-456",
  "template_id": "welcome-v2",
  "template_version": 2,
  "variables": { "name": "Alice" },
  "priority": "high",
  "plugin_config": { "from": "noreply@example.com", "reply_to": "support@example.com" },
  "idempotency_key": "notif-xyz-email-rcpt-1",
  "webhook_url": "https://...",
  "metadata": { "order_id": "ord-123" }
}
```

### Channel Router & Plugin Host

```mermaid
flowchart TD
    Router[Channel Router] --> Consume[Consume from Kafka]
    Consume --> Resolve[Resolve Plugin Config]
    Resolve --> Select[Select Plugin + Version]
    Select --> Host[Plugin Host]
    Host --> Sandbox[Sandbox Check]
    Sandbox -->|OK| Exec[Execute Plugin.send]
    Sandbox -->|Fail| DLQ[Send to DLQ]
    Exec --> Result{Result}
    Result -->|Success| Record[Record Attempt + Update Status]
    Result -->|Retryable| Retry[Schedule Retry]
    Result -->|Fatal| DLQ
    Retry --> Backoff[Exponential Backoff + Jitter]
    Backoff --> Kafka[Reproduce to Kafka with attempt+1]
    Record --> Cache[Update Redis Status Cache]
    Record --> CH[Insert ClickHouse Analytics]
    Record --> Webhook[Emit DeliveryStatusEvent]
```

**Plugin Host Responsibilities:**
- **Sandboxing**: WASM runtime (Wasmtime) with:
  - Memory limit: 64 MB
  - CPU limit: 100ms per call (configurable)
  - No network/syscall access (host provides `http_fetch` host function)
  - Fuel metering for deterministic timeout
- **Plugin Interface** (WIT/IDL):
```wit
interface notification-plugin {
  record notification-context {
    notification-id: string,
    recipient-id: string,
    channel: string,
    template: template-content,
    variables: map<string, string>,
    config: map<string, string>,
    metadata: map<string, string>,
  }
  record delivery-result {
    status: enum{success, retryable, fatal},
    provider-message-id: option<string>,
    error-code: option<string>,
    error-message: option<string>,
    latency-ms: u32,
  }
  send: func(context: notification-context) -> delivery-result
}
```
- **Fallback Chain**: If primary plugin fails (fatal), router tries next plugin in priority order (e.g., `email` → `sendgrid` → `ses` → `mailgun`)

### Concurrency Handling
| Scenario | Mechanism |
|----------|-----------|
| **Concurrent sends to same user** | Per-recipient Kafka partition key = `recipient_id` → ordered processing per recipient |
| **Concurrent template updates** | Optimistic locking: `template_versions` version column; `UPDATE ... WHERE version = expected` |
| **Concurrent plugin config updates** | Row-level lock in PG; cache invalidation via Redis pub/sub |
| **Duplicate idempotency keys** | Redis `SETNX` atomic; payload hash stored to detect mismatch |
| **Worker scaling** | Kafka consumer group rebalance; each partition processed by one worker |

### Consistency Model
| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| Template/Plugin/Preference CRUD | **Strong** (PG synchronous replication) | Config correctness critical |
| Notification creation | **Strong** (PG primary) | Must not lose notifications |
| Delivery status updates | **Eventual** (async worker → PG) | High throughput; status cache in Redis for reads |
| Idempotency key check | **Strong** (Redis atomic) | Prevents duplicate sends |
| Analytics (ClickHouse) | **Eventual** (batch insert) | OLAP doesn't need real-time |

### Caching Strategy
| Cache | Key | TTL | Invalidation |
|-------|-----|-----|--------------|
| **Template (rendered)** | `tpl:{tenant}:{template_id}:{version}:{locale}:{channel}` | 1 hour | On template version update (pub/sub) |
| **User Preferences** | `pref:{tenant}:{user_id}` | 5 min | On preference update (pub/sub) |
| **Plugin Config** | `plugin_cfg:{tenant}:{plugin_name}` | 5 min | On config update (pub/sub) |
| **Delivery Status** | `status:{notification_id}:{recipient_id}` | 1 hour | On status update (worker writes) |
| **Idempotency Keys** | `idem:{tenant}:{key}` | 24 hours | Auto-expiry |
| **Frequency Counters** | `freq:{tenant}:{user}:{channel}:{window}` | Window size (1h/1d/1w) | Auto-expiry |

**Cache-Aside Pattern**: Worker checks Redis → on miss, fetches PG → populates Redis. Write-through for status updates.

### Asynchronous Processing

#### Kafka Topics
| Topic | Partitions | Retention | Key | Consumers |
|-------|------------|-----------|-----|-----------|
| `notifications.enqueued` | 100 (by tenant) | 7 days | `tenant_id` | Channel Router |
| `notifications.retry` | 100 (by tenant) | 7 days | `tenant_id` | Channel Router (delayed) |
| `notifications.dlq` | 10 | 30 days | `notification_id` | DLQ Processor |
| `delivery.status` | 50 (by tenant) | 3 days | `tenant_id` | Webhook Dispatcher, Analytics |

#### Retry Policy (per channel, configurable)
```json
{
  "email": { "max_attempts": 5, "base_delay_sec": 60, "max_delay_sec": 3600, "jitter": 0.2 },
  "sms": { "max_attempts": 3, "base_delay_sec": 30, "max_delay_sec": 300, "jitter": 0.1 },
  "push": { "max_attempts": 3, "base_delay_sec": 10, "max_delay_sec": 60, "jitter": 0.2 },
  "webhook": { "max_attempts": 5, "base_delay_sec": 60, "max_delay_sec": 1800, "jitter": 0.2 }
}
```
- **Backoff**: `delay = min(base * 2^(attempt-1) * (1 ± jitter), max_delay)`
- **Retry Topic**: Separate topic with delayed delivery (Kafka: timestamp-based; SQS: delay queue)
- **DLQ**: After `max_attempts` exhausted → `notifications.dlq` with full context for manual replay

#### Dead Letter Queue Processing
```mermaid
flowchart TD
    DLQ[DLQ Topic] --> Processor[DLQ Processor]
    Processor --> Classify{Error Type}
    Classify -->|Config Error| Alert[Alert Tenant Admin]
    Classify -->|Provider Outage| Wait[Wait + Auto-Replay]
    Classify -->|Plugin Bug| Ticket[Create Engineering Ticket]
    Classify -->|Permanent Fail| Notify[Notify Producer via Webhook]
    Alert --> Manual[Manual Fix + Replay]
    Wait --> Replay[Replay to enqueued topic]
    Ticket --> Fix[Fix Plugin + Replay]
    Notify --> Done[Mark Final Failed]
```

### Failure Scenarios & Recovery

| Failure | Detection | Mitigation | Recovery |
|---------|-----------|------------|----------|
| **Provider API down** | Circuit breaker opens (5xx rate > 50%) | Fail fast, retry with backoff, fallback plugin | Auto-recover when breaker half-open succeeds |
| **Plugin crash (OOM/panic)** | Host catches trap, returns `fatal` | Isolate per plugin; other channels unaffected | Restart host instance; plugin reload |
| **Kafka broker down** | Consumer lag alert, produce failures | Multi-AZ brokers; producer retries | ISR reassignment; no data loss (acks=all) |
| **Redis unavailable** | Cache miss fallback to PG; idempotency fail-open (allow) | Circuit breaker on Redis; degrade to PG | Failover to replica; warm cache |
| **PG primary down** | Connection errors, replication lag | Multi-AZ Aurora; read replicas for reads | Automatic failover (< 30s); retry writes |
| **Worker OOM** | Container restart, Kafka rebalance | Memory limits, request size limits | New worker picks up partition |
| **Scheduled notification missed** | Scheduler leader election gap | Idempotent scheduler: `INSERT ... ON CONFLICT DO NOTHING` | Catch-up scan on startup |
| **Webhook delivery fails** | HTTP non-2xx, timeout | Retry with backoff (separate queue), DLQ after max | Manual replay from DLQ |

### Bottleneck Analysis

| Bottleneck | Cause | Solution |
|------------|-------|----------|
| **Plugin execution latency** | External provider RTT (100ms–5s) | Horizontal worker scaling; async; connection pooling; per-channel worker pools |
| **Kafka consumer lag** | Burst > drain rate | Auto-scale workers on lag metric; increase partitions; priority queue for high-priority |
| **Redis hot keys** | Popular tenant/user frequency counters | Shard counters; use probabilistic counting (HyperLogLog) for approx caps |
| **PG write throughput** | High INSERT rate for delivery attempts | Batch inserts (COPY); partitioning; async commit; read replicas for status reads |
| **Template rendering** | Complex Liquid templates at scale | Pre-compile templates; cache rendered output; limit template complexity |
| **Plugin sandbox startup** | WASM instantiation per call | Pool instantiated modules; reuse across calls; AOT compilation |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
| Layer | Scaling Strategy |
|-------|------------------|
| **API Gateway** | Managed (AWS API Gateway) — automatic |
| **Notification API** | Stateless pods (K8s Deployment); HPA on CPU + request latency + queue depth |
| **Template/Plugin/Pref Services** | Stateless; read replicas for PG; Redis cluster for cache |
| **Channel Router** | Kafka consumer group; partition count = max parallelism; HPA on consumer lag |
| **Plugin Host** | Per-channel Deployment; HPA on channel-specific queue depth; resource limits per plugin |
| **PostgreSQL** | Aurora: read replicas (up to 15); partitioning; connection pooling (PgBouncer) |
| **Redis** | ElastiCache Cluster Mode: shard by key; add shards |
| **Kafka** | MSK: add partitions (requires rebalance); add brokers |
| **ClickHouse** | Add shards/replicas; merge tree partitioning by day |

### Load Balancing
- **API Layer**: ALB → Target Group (API pods) — round robin, least outstanding requests
- **Kafka Consumers**: Partition assignment via consumer group protocol (cooperative sticky)
- **Plugin Host**: gRPC load balancing (pick_first or round_robin) via service mesh (Envoy)
- **Provider Calls**: Plugin manages connection pool per provider (e.g., SES: 50 connections)

### Fault Tolerance
| Component | Redundancy | Failover |
|-----------|------------|----------|
| **API Pods** | 3+ AZs, min 3 replicas | ALB health check → drain |
| **Aurora** | Multi-AZ (1 writer + 2 readers) | Automatic failover < 30s |
| **ElastiCache** | Cluster mode, multi-AZ replicas | Automatic failover |
| **Kafka (MSK)** | 3 AZs, ISR replication factor 3 | Controller failover; producer acks=all |
| **Plugin Host** | Per-channel pools, 2+ replicas | Router retries other replica |
| **Scheduler** | Leader election (Redis lock) | New leader elected < 5s |

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO** | < 5 min | Multi-AZ active-active; automated failover; runbooks |
| **RPO** | 0 (sync) / < 1 min (async) | Aurora sync replication; Kafka acks=all; Redis multi-AZ |
| **Backup** | Daily snapshots + PITR | Aurora automated backups (35 days); S3 cross-region replication |
| **DR Region** | Warm standby | Aurora Global Database; MSK cross-region replication; S3 CRR |
| **Chaos Engineering** | Monthly | Simulate AZ loss, provider outage, plugin crash |

### Performance Optimization
| Area | Optimization |
|------|--------------|
| **API Latency** | Async validation; parallel PG + Redis fetches; response streaming for batch |
| **Template Rendering** | Pre-compiled Liquid templates; bytecode cache; variable schema validation |
| **Preference Resolution** | Batch fetch + Redis cache; bitmap for channel enable/disable |
| **Kafka Produce** | Async produce with callbacks; batching (linger.ms=5, batch.size=64KB) |
| **Plugin Execution** | WASM module pooling; host function for HTTP (connection reuse); fuel metering |
| **DB Writes** | Batch delivery attempts (COPY); async commit; partitioning |
| **Status Reads** | Redis cache (95% hit rate); read replicas for cache misses |
| **Analytics** | ClickHouse materialized views for common dashboards; pre-aggregated rollups |

---

## 9. Security & Data Protection

### Authentication
- **API Gateway**: Validates JWT (RS256) from Auth Service; extracts `tenant_id`, `user_id`, `scopes`
- **Service-to-Service**: mTLS via service mesh (Envoy); SPIFFE identities
- **Plugin Host → Provider**: Provider credentials stored in AWS Secrets Manager; injected at runtime

### Authorization
| Resource | Policy |
|----------|--------|
| `POST /notifications` | `notifications:send` scope + tenant match |
| `GET /notifications/{id}` | `notifications:read` + tenant match + (owner OR admin) |
| `POST /templates` | `templates:write` + tenant match |
| `POST /plugins` | `plugins:admin` (platform admin only) |
| `PUT /plugins/{id}/config` | `plugins:config` + tenant match |
| `GET /preferences/{user_id}` | `preferences:read` + (user_id == token.sub OR admin) |

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.3 everywhere (ALB, PG, Redis, Kafka, inter-service mTLS) |
| **At Rest (PG)** | Aurora encryption (AWS KMS, AES-256) |
| **At Rest (Redis)** | ElastiCache encryption at rest (KMS) |
| **At Rest (Kafka)** | MSK encryption at rest (KMS) |
| **At Rest (S3)** | SSE-S3 (AES-256) or SSE-KMS |
| **Secrets** | AWS Secrets Manager (provider API keys, plugin config secrets) |

### PII / Sensitive Data
- **Minimization**: Only store `user_id` (opaque), not email/phone in core tables
- **Delivery Attempt Payloads**: Sanitized before logging (strip `variables` PII, mask secrets)
- **Template Variables**: Rendered output may contain PII → encrypted in ClickHouse (column encryption)
- **Access Control**: Column-level grants; analytics roles cannot read `variables` column
- **Retention**: GDPR delete API → cascades to notifications, recipients, attempts, preferences

### Abuse Prevention
| Vector | Mitigation |
|--------|------------|
| **API Rate Limiting** | Token bucket per tenant (Redis); 10K QPS default; burst to 20K |
| **Notification Rate Limiting** | Per-user frequency caps (preferences); per-tenant daily quota |
| **Spam/Phishing** | Template review workflow; domain reputation checks; unsubscribe links mandatory |
| **Bot Signups** | reCAPTCHA on preference center; rate limit preference writes |
| **Plugin Supply Chain** | Signed WASM binaries; allowlist; vulnerability scanning (Trivy) |

### Audit Logging
| Event | Logged Fields |
|-------|---------------|
| Template CRUD | `actor`, `tenant`, `template_id`, `version`, `action`, `timestamp`, `diff` |
| Plugin Register/Config | `actor`, `tenant`, `plugin_id`, `config_hash`, `action` |
| Preference Change | `actor`, `tenant`, `user_id`, `channel`, `old_value`, `new_value` |
| Notification Send | `actor`, `tenant`, `notification_id`, `recipient_count`, `channels` |
| DLQ Replay | `actor`, `tenant`, `dlq_id`, `replay_count`, `reason` |
| **Storage** | CloudWatch Logs (structured JSON) → S3 (immutable) → Athena queryable |

---

## 10. Observability & Operations

### Metrics (Prometheus / CloudWatch)
| Metric | Type | Labels | Alert Threshold |
|--------|------|--------|-----------------|
| `notifications_sent_total` | Counter | `tenant`, `channel`, `status` | — |
| `notification_latency_seconds` | Histogram | `tenant`, `channel`, `priority` | p99 > 5s |
| `kafka_consumer_lag` | Gauge | `topic`, `partition`, `consumer_group` | > 10,000 for 5m |
| `plugin_execution_duration_seconds` | Histogram | `plugin`, `version`, `status` | p99 > 2s |
| `plugin_failure_rate` | Ratio | `plugin`, `version` | > 5% for 5m |
| `delivery_retry_rate` | Counter | `channel`, `attempt` | — |
| `dlq_size` | Gauge | `topic` | > 100 for 15m |
| `idempotency_cache_hit_rate` | Ratio | `tenant` | < 90% |
| `preference_cache_hit_rate` | Ratio | `tenant` | < 95% |
| `template_render_duration_seconds` | Histogram | `template_id`, `channel` | p99 > 100ms |
| `provider_api_latency_seconds` | Histogram | `provider`, `channel` | p99 > provider SLA |
| `circuit_breaker_state` | Gauge | `plugin`, `channel` | open > 1m |

### Logging
- **Format**: Structured JSON (ECS compatible)
- **Correlation IDs**: `trace_id`, `span_id`, `notification_id`, `recipient_id`, `tenant_id`
- **Levels**: 
  - `DEBUG`: Plugin input/output, template rendering
  - `INFO`: Notification queued, sent, delivered, webhook dispatched
  - `WARN`: Retry triggered, circuit breaker half-open, preference cache miss
  - `ERROR`: Plugin fatal, DLQ send, provider 5xx, DB error
- **Sampling**: 100% for ERROR/WARN; 10% for INFO/DEBUG (tail-based for traces)

### Distributed Tracing (OpenTelemetry → X-Ray / Jaeger)
| Span | Attributes |
|------|------------|
| `POST /notifications` | `tenant_id`, `template_id`, `recipient_count`, `priority` |
| `template.resolve` | `template_id`, `version`, `locale`, `cache_hit` |
| `preference.resolve` | `user_id`, `channels_requested`, `channels_allowed` |
| `kafka.produce` | `topic`, `partition`, `key`, `message_size` |
| `router.consume` | `topic`, `partition`, `offset`, `lag` |
| `plugin.execute` | `plugin`, `version`, `channel`, `sandboxed` |
| `provider.call` | `provider`, `endpoint`, `status_code`, `latency_ms` |
| `db.write` | `table`, `operation`, `rows`, `latency_ms` |
| `webhook.dispatch` | `url`, `status_code`, `latency_ms` |

### Alerting (Critical Alerts)
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `HighConsumerLag` | `kafka_consumer_lag > 10000` for 5m | P1 | Scale workers; check plugin health |
| `PluginFailureRate` | `plugin_failure_rate > 5%` for 5m | P1 | Check provider status; rollback plugin version |
| `DLQGrowing` | `dlq_size > 100` for 15m | P2 | Investigate DLQ; replay if transient |
| `CircuitBreakerOpen` | `circuit_breaker_state == open` for 1m | P2 | Check provider; verify fallback |
| `ApiErrorRate` | `http_5xx_rate > 1%` for 5m | P1 | Check dependencies; rollback deploy |
| `IdempotencyCacheMiss` | `idempotency_cache_hit_rate < 90%` | P3 | Check Redis health; eviction pressure |
| `SchedulerMissedJobs` | `scheduler_missed_count > 0` | P2 | Check leader election; catch-up scan |

### Operational Recovery
| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **Notifications stuck in queue** | Check consumer lag, worker logs, plugin health | Scale workers; restart stuck partition; check DLQ |
| **Duplicate notifications** | Check idempotency key TTL, payload hash mismatch | Verify client key generation; extend TTL |
| **Template not rendering** | Check template version, locale, variable schema | Verify template exists; check cache invalidation |
| **Plugin OOM crashes** | Host logs: `wasm trap: memory limit exceeded` | Increase memory limit; optimize plugin; profile WASM |
| **Provider rate limited** | 429 responses, circuit breaker open | Back off; increase retry delay; request quota increase |
| **Aurora CPU saturation** | Long-running queries, missing indexes | Analyze `pg_stat_statements`; add indexes; read replica |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **Plugin Architecture: WASM Sandbox** | Strong isolation, language-agnostic, fast startup, no container overhead, deterministic resource limits | Sidecar containers (heavier, slower), Shared process (no isolation), Lua/JS sandbox (less performant) |
| **Async Pipeline via Kafka** | Absorbs bursts, replay for DLQ, ordering per tenant, decouples API from provider latency | SQS (simpler ops, no replay, weaker ordering), Direct sync calls (blocks API, no burst absorption) |
| **Per-Recipient-Per-Channel Kafka Messages** | Independent retry, tracking, fallback; fine-grained observability | Single message per notification (simpler, but all-or-nothing retry, no per-channel fallback) |
| **Idempotency Keys in Redis (24h TTL)** | Sub-ms latency, auto-expiry, atomic SETNX | PG unique constraint (slower, no TTL), Client-side only (unreliable) |
| **PostgreSQL + Partitioning for Core Data** | ACID for config, relational integrity, time-series partitioning, mature tooling | Cassandra (no ACID, complex), DynamoDB (no relations, expensive scans), MongoDB (no partitioning) |
| **ClickHouse for Analytics** | Columnar compression, fast aggregations, materialized views, cost-effective | Elasticsearch (expensive, not OLAP), Athena on S3 (slow for dashboards), PG (not columnar) |
| **Preference Resolution at Send Time** | Real-time respect for opt-outs/quiet-hours; no stale cache | Pre-compute at ingest (stale), Async preference check (adds latency) |
| **Circuit Breaker per Plugin/Channel** | Isolates provider failures; prevents cascade; fast fail | Global breaker (too coarse), No breaker (cascading failure) |
| **WASM Host Functions for HTTP** | Sandboxed network access; connection pooling in host; timeout control | Plugin manages own HTTP (no pooling, no timeout control, security risk) |

### Alternatives Considered & Rejected
| Alternative | Why Rejected |
|-------------|--------------|
| **Event Sourcing for Notifications** | Overkill; notification is not an aggregate; current state + attempts sufficient |
| **GraphQL API** | Adds complexity; REST sufficient for this domain; clients are internal services |
| **Single Plugin Process (no sandbox)** | One buggy plugin crashes all; no resource limits; security risk |
| **SQS FIFO for Ordering** | Throughput limit (3K msg/s); Kafka handles 100K+/s with partitioning |
| **No Idempotency (At-Most-Once)** | Unacceptable for payments, auth, critical alerts; duplicates cause real harm |
| **Synchronous Provider Calls from API** | API latency = provider latency; burst = API overload; no retry isolation |
| **Shared Redis for All Tenants (No Sharding)** | Hot tenant noisy neighbor; single point of failure; no isolation |

### Bottlenecks & Limitations
1. **Plugin WASM Cold Start**: First call per module ~10-50ms. Mitigation: Pre-warm pool on deploy.
2. **Kafka Rebalance Storm**: Scaling workers triggers rebalance. Mitigation: Cooperative sticky assigner; scale gradually.
3. **Template Rendering at Scale**: Complex Liquid templates can be slow. Mitigation: Compile to bytecode; cache; complexity limits.
4. **Cross-Region Latency**: Multi-region active-active adds complexity. Current: Single region + DR standby.
5. **Frequency Cap Accuracy**: Redis counters are eventually consistent across shards. Mitigation: Accept slight over-count; use Lua for atomicity.

### Future Improvements
| Improvement | Effort | Impact |
|-------------|--------|--------|
| **Multi-Region Active-Active** | High | Lower latency, higher availability |
| **Plugin Marketplace** | Medium | Ecosystem growth; third-party plugins |
| **ML-Based Send Time Optimization** | High | Higher engagement; lower opt-outs |
| **Advanced Template Features** | Medium | Conditional blocks, loops, partials |
| **Real-Time In-App WebSocket** | Medium | Instant in-app delivery; presence |
| **Cost Attribution / Chargeback** | Low | Tenant billing; usage optimization |
| **Chaos Engineering Automation** | Medium | Continuous resilience validation |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Plugin-Based Extensibility via WASM Sandbox** — Channels as plugins with strong isolation, language-agnostic, resource-limited execution. Enables adding Slack, WhatsApp, custom channels without core changes.
2. **Async Pipeline with Kafka** — Decouples API latency from provider latency; absorbs 10x bursts; enables replay, DLQ, ordering per tenant.
3. **Per-Recipient-Per-Channel Granularity** — Each delivery attempt independently tracked, retried, and fallback-enabled. Critical for observability and reliability.
4. **Idempotency Keys + At-Least-Once Delivery** — Redis SETNX for 24h deduplication; exactly-once effect without distributed transactions.
5. **Multi-Layer Caching (Redis) + Partitioned PostgreSQL** — Sub-ms preference/idempotency lookups; time-series partitioning for 100M+ notifications.

### Biggest Technical Challenges
1. **Plugin Sandbox Security & Performance** — Balancing isolation (WASM fuel metering, memory limits) with throughput (module pooling, host functions for HTTP).
2. **Burst Absorption Without Data Loss** — Kafka partitioning + producer acks=all + consumer lag autoscaling + DLQ replay.
3. **Real-Time Preference Enforcement at Scale** — Batch fetch + Redis cache + quiet-hours/frequency-cap evaluation in < 5ms per recipient.
4. **Cross-Channel Fallback & Retry Coordination** — Router manages plugin priority chain; circuit breaker per channel; exponential backoff with jitter.
5. **Observability Across Async Boundaries** — Correlation IDs propagated through Kafka, plugin host, provider calls; unified traces in X-Ray.

### Key Trade-offs
| Sacrificed | Gained |
|------------|--------|
| **Strong Consistency for Delivery Status** | High throughput, horizontal scalability, burst absorption |
| **Operational Complexity (Kafka, WASM, ClickHouse)** | Extensibility, replayability, rich analytics, provider isolation |
| **Synchronous Simplicity** | Resilience to provider outages, independent scaling, 99.99% availability |
| **Single-Region Deployment (for now)** | Lower latency, simpler operations; DR standby for recovery |

### Potential Follow-up Questions
1. **How would you handle a plugin that leaks memory in WASM?**
   - Fuel metering + memory limit per call; host monitors and restarts plugin instance; module pooling with max-use count.
2. **What if a tenant sends 1M notifications in 1 minute?**
   - Kafka absorbs; consumer lag triggers HPA; priority queue processes high-priority first; per-tenant rate limit at API Gateway.
3. **How do you ensure exactly-once for webhook callbacks?**
   - Idempotency key in webhook payload; receiver deduplicates; at-least-once delivery with retry.
4. **How would you add a new channel (e.g., WhatsApp) in 1 hour?**
   - Develop WASM plugin implementing WIT interface; register via API; configure per-tenant; enable — zero core changes.
5. **What happens if Redis fails during idempotency check?**
   - Fail-open (allow request) with warning; log for audit; circuit breaker on Redis; fallback to PG unique constraint check.
6. **How do you handle template changes for in-flight scheduled notifications?**
   - Scheduled notifications capture `template_version` at enqueue time; render uses that version; new version doesn't affect scheduled.
7. **How do you test plugin upgrades safely?**
   - Canary deployment: register new version, enable for 1% traffic, monitor metrics, gradual rollout; instant rollback via disable.

---

*Document Version: 1.0*  
*Generated: 2025-01-15*  
*Template: Generic_format.md v1.0*