# System Design: Push Notification Platform

## 1. Problem Understanding

### Problem Statement
Design a scalable, reliable push notification platform that delivers notifications to users across multiple channels (mobile push, email, SMS, in-app) with low latency, high throughput, and support for user preferences, templates, deduplication, and rate limiting.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What notification channels are supported? | Mobile push (iOS via APNs, Android via FCM), Email (SendGrid/Mailgun), SMS (Twilio), In-app (WebSocket/SSE) |
| What is the scale? | 100M DAU, 1B notifications/day peak, 10M concurrent devices |
| Is it real-time or batch? | Soft real-time: target <500ms p99 for push, <5s for email/SMS |
| Do users control preferences? | Yes: per-channel opt-out, quiet hours, frequency caps, topic subscriptions |
| Are notifications personalized? | Yes: templates with variable substitution, localization support |
| What delivery guarantees? | At-least-once with deduplication (exactly-once effect) |
| Are there scheduled/recurring notifications? | Yes: cron-like scheduling, recurring reminders |
| Multi-tenancy? | Yes: support multiple applications/tenants with isolation |

### Scope & Assumptions
**In Scope:**
- Multi-channel notification delivery (push, email, SMS, in-app)
- User preference management (opt-out, quiet hours, frequency caps)
- Template engine with personalization and localization
- Deduplication via idempotency keys
- Rate limiting per user/channel
- Scheduling (immediate, delayed, recurring)
- Delivery tracking (sent, delivered, opened, failed)
- Multi-tenant isolation

**Out of Scope:**
- Building APNs/FCM/Twilio/SendGrid (use third-party providers)
- Real-time chat/messaging (separate system)
- ML-based send-time optimization (future enhancement)
- Rich media attachments in push (images via separate CDN)

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Application Services** | Internal services triggering notifications (e.g., order service, social service) |
| **End Users** | Recipients on iOS, Android, Web, Email, SMS |
| **Platform Admins** | Configure tenants, templates, global rate limits, monitor health |
| **Third-party Providers** | APNs, FCM, Twilio, SendGrid, Mailgun |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Send notifications via push (iOS/Android), email, SMS, in-app | P0 |
| FR2 | Support notification templates with variable substitution | P0 |
| FR3 | Respect user preferences: per-channel opt-out, quiet hours, frequency caps | P0 |
| FR4 | Support idempotent sends via client-provided idempotency keys | P0 |
| FR5 | Support scheduling: immediate, delayed (timestamp), recurring (cron) | P1 |
| FR6 | Track delivery status: sent, delivered, opened/clicked, failed, bounced | P1 |
| FR7 | Support topic/segment-based fan-out (e.g., "all users in region X") | P1 |
| FR8 | Provide admin API for template management, tenant config, analytics | P1 |
| FR9 | Support webhook callbacks for delivery events | P2 |
| FR10 | Allow batch sends (up to 10K recipients per API call) | P2 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Availability** | 99.99% (multi-AZ, multi-region) |
| NFR2 | **Latency (API ack)** | <100ms p99 for enqueue |
| NFR3 | **End-to-end latency (push)** | <500ms p99 from enqueue to device |
| NFR4 | **End-to-end latency (email/SMS)** | <5s p99 |
| NFR5 | **Throughput** | 100K notifications/sec sustained, 1M/sec peak |
| NFR6 | **Durability** | No notification loss (at-least-once) |
| NFR7 | **Scalability** | Horizontal scaling for all components |
| NFR8 | **Consistency** | Eventual for preferences/templates; strong for idempotency keys |
| NFR9 | **Multi-region** | Active-active for ingestion; active-passive for delivery workers |
| NFR10 | **Observability** | Full metrics, logging, tracing, alerting |

### Out of Scope
- Building proprietary push gateways (rely on APNs/FCM)
- ML-based send-time optimization
- Rich push with media attachments (handled via CDN URLs)
- End-user preference UI (consumes admin API)
- Billing/quota enforcement per tenant (separate system)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **DAU** | 100M | Given |
| **MAU** | 300M | ~3x DAU typical |
| **Peak concurrent devices** | 10M | ~10% DAU online |
| **Notifications/day (avg)** | 1B | 10 notifs/user/day × 100M DAU |
| **Notifications/day (peak)** | 5B | 5x avg (events, promotions) |
| **Average QPS (ingestion)** | ~11.5K | 1B / 86,400s |
| **Peak QPS (ingestion)** | ~58K | 5B / 86,400s |
| **Peak QPS (delivery)** | ~200K | Fan-out: 1 event → 100 notifs avg |

**Read/Write Ratio:**
- Write-heavy: Ingestion (enqueue) ~90%, Delivery status updates ~10%
- Read: Preference lookup, template fetch, status queries, admin dashboards

### Storage Estimation
| Entity | Record Size | Daily Volume | Daily Growth | 30-Day Retention | 1-Year Retention |
|--------|-------------|--------------|--------------|------------------|------------------|
| **Notification Events** | 500 bytes | 1B | 500 GB | 15 TB | 180 TB |
| **Delivery Receipts** | 300 bytes | 1B | 300 GB | 9 TB | 108 TB |
| **User Preferences** | 200 bytes | 100M | 20 GB | 20 GB | 20 GB |
| **Templates** | 2 KB | 10K | 20 MB | 20 MB | 20 MB |
| **Idempotency Keys** | 200 bytes | 1B | 200 GB | 6 TB | 72 TB |

**Total Hot Storage (30 days):** ~30 TB (SSD/NVMe)
**Total Cold Storage (1 year):** ~360 TB (S3/Glacier)

### Bandwidth Estimation
| Direction | Calculation | Estimate |
|-----------|-------------|----------|
| **Ingress (API)** | 58K QPS × 1 KB avg payload | ~58 MB/s (464 Mbps) |
| **Egress to Providers** | 200K QPS × 2 KB avg | ~400 MB/s (3.2 Gbps) |
| **In-app WebSocket** | 10M concurrent × 1 msg/min × 500B | ~83 MB/s (664 Mbps) |
| **Inter-service** | Queue traffic, cache, DB | ~200 MB/s |

### Key Observations Influencing Architecture
1. **Write-heavy, async-friendly**: Ingestion must be fast; delivery can be async → **Message queue mandatory**
2. **Fan-out amplification**: 1 event → 100s of notifications → **Partitioned queues per channel**
3. **Third-party latency variance**: APNs/FCM ~100ms, Email/SMS ~1-5s → **Isolate workers per channel**
4. **Idempotency critical**: Retries from queue + provider retries → **Deduplication at ingestion + delivery**
5. **Preference lookups on hot path**: 200K QPS delivery → **Cache preferences (Redis) with TTL**
6. **Multi-tenant isolation**: Noisy neighbor problem → **Per-tenant queue partitions + rate limits**

---

## 4. API Design

### API Endpoints
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/tenants/{tenant_id}/notifications` | Send notification (single or batch) |
| `GET` | `/v1/tenants/{tenant_id}/notifications/{notification_id}` | Get notification status |
| `POST` | `/v1/tenants/{tenant_id}/notifications/batch` | Batch send (up to 10K recipients) |
| `POST` | `/v1/tenants/{tenant_id}/templates` | Create template |
| `GET` | `/v1/tenants/{tenant_id}/templates/{template_id}` | Get template |
| `PUT` | `/v1/tenants/{tenant_id}/templates/{template_id}` | Update template |
| `DELETE` | `/v1/tenants/{tenant_id}/templates/{template_id}` | Delete template |
| `GET` | `/v1/tenants/{tenant_id}/users/{user_id}/preferences` | Get user preferences |
| `PUT` | `/v1/tenants/{tenant_id}/users/{user_id}/preferences` | Update user preferences |
| `POST` | `/v1/tenants/{tenant_id}/schedules` | Create scheduled/recurring notification |
| `GET` | `/v1/tenants/{tenant_id}/analytics/delivery` | Delivery analytics (filtered) |

### Request / Response Examples

**Send Notification (Single)**
```json
POST /v1/tenants/t_123/notifications
Idempotency-Key: notif_abc123
Authorization: Bearer <token>
Content-Type: application/json

{
  "template_id": "tpl_welcome",
  "recipient": {
    "user_id": "u_456",
    "channels": ["push", "email"]
  },
  "data": {
    "first_name": "Alice",
    "order_id": "ord_789"
  },
  "options": {
    "priority": "high",
    "schedule_at": null,
    "ttl_seconds": 86400
  }
}
```

**Response (202 Accepted)**
```json
{
  "notification_id": "notif_xyz789",
  "status": "accepted",
  "enqueued_at": "2026-01-15T10:30:00Z",
  "estimated_delivery": "2026-01-15T10:30:05Z"
}
```

**Batch Send**
```json
POST /v1/tenants/t_123/notifications/batch
Idempotency-Key: batch_abc123

{
  "template_id": "tpl_promo",
  "recipients": [
    {"user_id": "u_1", "channels": ["push"]},
    {"user_id": "u_2", "channels": ["email", "sms"]}
  ],
  "data": {"promo_code": "SAVE20"},
  "options": {"priority": "normal"}
}
```

**Response (202 Accepted)**
```json
{
  "batch_id": "batch_xyz789",
  "accepted_count": 2,
  "enqueued_at": "2026-01-15T10:30:00Z"
}
```

### Authentication / Authorization
- **Authentication**: JWT Bearer tokens (issued by auth service, validated at API Gateway)
- **Authorization**: 
  - Tenant-scoped: All resources scoped to `tenant_id` in path
  - Roles: `admin` (full), `sender` (send only), `analyst` (read analytics)
  - API keys for service-to-service (mapped to tenant + role)

### Pagination / Filtering
- List endpoints support `?limit=100&cursor=<opaque_token>&status=failed&channel=email&from=2026-01-01&to=2026-01-31`
- Cursor-based pagination for consistent results during high write volume

### Idempotency
- **Required header**: `Idempotency-Key` (client-generated UUID v4 or deterministic hash)
- **Scope**: Per tenant + key
- **TTL**: 24 hours (covers max retry window)
- **Behavior**: 
  - First request: Process, store key + response, return 202
  - Duplicate within TTL: Return stored response (202) with `X-Idempotent-Replay: true`
  - Duplicate with different payload: Return 409 Conflict
- **Storage**: Redis (fast lookup) + DynamoDB (durable backup)

### Error Handling
| HTTP Code | Error Code | Scenario | Retryable |
|-----------|------------|----------|-----------|
| 400 | `INVALID_PAYLOAD` | Schema validation failed | No |
| 401 | `UNAUTHORIZED` | Invalid/expired token | No |
| 403 | `FORBIDDEN` | Tenant mismatch, insufficient role | No |
| 404 | `NOT_FOUND` | Template/user not found | No |
| 409 | `IDEMPOTENCY_CONFLICT` | Same key, different payload | No |
| 429 | `RATE_LIMITED` | Tenant/user/channel limit exceeded | Yes (Retry-After) |
| 500 | `INTERNAL_ERROR` | Unexpected failure | Yes |
| 503 | `SERVICE_UNAVAILABLE` | Queue full, downstream down | Yes |

---

## 5. Data Model & Database Design

### Core Entities
```mermaid
erDiagram
    TENANT ||--o{ TEMPLATE : has
    TENANT ||--o{ USER : owns
    TENANT ||--o{ NOTIFICATION : sends
    USER ||--o{ PREFERENCES : has
    USER ||--o{ DEVICE_TOKEN : has
    NOTIFICATION ||--o{ DELIVERY_ATTEMPT : generates
    NOTIFICATION ||--o{ DELIVERY_RECEIPT : receives
    TEMPLATE ||--o{ NOTIFICATION : renders
    SCHEDULE ||--o{ NOTIFICATION : triggers
```

### Database Selection & Justification
| Entity | Store | Justification |
|--------|-------|---------------|
| **Tenants, Templates, Schedules** | **PostgreSQL (Aurora)** | Relational, ACID for config, low write volume, complex queries (JOINs for analytics) |
| **User Preferences** | **DynamoDB** | Key-value access by `user_id`, high read QPS (200K), single-digit ms latency, TTL for cleanup |
| **Device Tokens** | **DynamoDB** | Key-value by `user_id`, high write (token rotation), TTL for expiry |
| **Idempotency Keys** | **Redis (primary) + DynamoDB (backup)** | Sub-ms lookup for hot path, 24h TTL, durable backup for Redis failure |
| **Notification Events** | **Apache Kafka / Amazon MSK** | Immutable log, replay for reprocessing, partitioning by tenant, 7-day retention |
| **Delivery Receipts/Attempts** | **ClickHouse / Apache Druid** | Analytical queries, time-series, high write throughput, compression |
| **In-app Messages** | **DynamoDB** | Per-user message list, TTL for auto-expiry (30 days) |

### Schema Design

**PostgreSQL (Aurora) - Tenants & Templates**
```sql
CREATE TABLE tenants (
    tenant_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    status          VARCHAR(20) DEFAULT 'active', -- active, suspended, deleted
    rate_limit_qps  INT DEFAULT 10000,
    created_at      TIMESTAMPTZ DEFAULT now(),
    updated_at      TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE templates (
    template_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id),
    name            VARCHAR(100) NOT NULL,
    channel         VARCHAR(20) NOT NULL, -- push, email, sms, in_app
    subject         VARCHAR(500),         -- for email/push
    body_template   TEXT NOT NULL,        -- Handlebars/Mustache syntax
    locale          VARCHAR(10) DEFAULT 'en',
    version         INT DEFAULT 1,
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ DEFAULT now(),
    updated_at      TIMESTAMPTZ DEFAULT now(),
    UNIQUE (tenant_id, name, channel, locale)
);

CREATE INDEX idx_templates_tenant ON templates(tenant_id);
CREATE INDEX idx_templates_lookup ON templates(tenant_id, channel, is_active);
```

**DynamoDB - User Preferences**
```json
{
  "TableName": "user_preferences",
  "KeySchema": [
    {"AttributeName": "user_id", "KeyType": "HASH"}
  ],
  "Attributes": {
    "user_id": "S",
    "tenant_id": "S",
    "channels": "M",  -- {"push": {"enabled": true, "quiet_hours": "22:00-08:00", "max_per_day": 50}, "email": {...}}
    "topics": "M",    -- {"promotions": true, "security": true}
    "timezone": "S",
    "updated_at": "N",
    "ttl": "N"        -- TTL for auto-cleanup (e.g., 1 year inactive)
  },
  "GlobalSecondaryIndexes": [
    {"IndexName": "tenant_id-index", "KeySchema": [{"AttributeName": "tenant_id", "KeyType": "HASH"}]}
  ]
}
```

**DynamoDB - Device Tokens**
```json
{
  "TableName": "device_tokens",
  "KeySchema": [
    {"AttributeName": "user_id", "KeyType": "HASH"},
    {"AttributeName": "device_id", "KeyType": "RANGE"}
  ],
  "Attributes": {
    "user_id": "S",
    "device_id": "S",
    "tenant_id": "S",
    "platform": "S",        -- ios, android, web
    "token": "S",           -- APNs device token / FCM registration token
    "app_version": "S",
    "os_version": "S",
    "is_active": "BOOL",
    "registered_at": "N",
    "last_used_at": "N",
    "ttl": "N"              -- 90 days inactivity
  },
  "GlobalSecondaryIndexes": [
    {"IndexName": "tenant_id-platform-index", "KeySchema": [{"AttributeName": "tenant_id", "KeyType": "HASH"}, {"AttributeName": "platform", "KeyType": "RANGE"}]}
  ]
}
```

**Kafka Topics (MSK)**
| Topic | Partitions | Key | Retention | Purpose |
|-------|------------|-----|-----------|---------|
| `notifications.ingestion` | 100 (by tenant_id) | `tenant_id` | 7 days | Raw ingestion events |
| `notifications.delivery.push` | 50 (by user_id) | `user_id` | 3 days | Push delivery jobs |
| `notifications.delivery.email` | 50 (by user_id) | `user_id` | 3 days | Email delivery jobs |
| `notifications.delivery.sms` | 50 (by user_id) | `user_id` | 3 days | SMS delivery jobs |
| `notifications.delivery.in_app` | 50 (by user_id) | `user_id` | 3 days | In-app delivery jobs |
| `notifications.receipts` | 20 (by tenant_id) | `tenant_id` | 30 days | Delivery receipts for analytics |
| `notifications.dlq` | 10 (by tenant_id) | `tenant_id` | 14 days | Dead letter queue |

**ClickHouse - Delivery Analytics**
```sql
CREATE TABLE delivery_events (
    event_id        UUID,
    tenant_id       UUID,
    notification_id UUID,
    batch_id        UUID,
    template_id     UUID,
    user_id         UUID,
    channel         LowCardinality(String),  -- push, email, sms, in_app
    provider        LowCardinality(String),  -- apns, fcm, twilio, sendgrid
    status          LowCardinality(String),  -- sent, delivered, opened, clicked, failed, bounced
    error_code      String,
    error_message   String,
    sent_at         DateTime64(3),
    delivered_at    DateTime64(3),
    opened_at       DateTime64(3),
    clicked_at      DateTime64(3),
    metadata        Map(String, String)
) ENGINE = MergeTree()
PARTITION BY toDate(sent_at)
ORDER BY (tenant_id, channel, sent_at, user_id)
TTL sent_at + INTERVAL 90 DAY
SETTINGS index_granularity = 8192;
```

### Indexing Strategy
| Table/Collection | Index | Query Pattern |
|------------------|-------|---------------|
| `templates` | `(tenant_id, channel, is_active)` | Fetch active templates for channel |
| `user_preferences` (DDB) | PK: `user_id` | Get preferences by user (hot path) |
| `device_tokens` (DDB) | PK: `(user_id, device_id)`, GSI: `(tenant_id, platform)` | Get tokens for user; admin queries |
| `delivery_events` (ClickHouse) | `ORDER BY (tenant_id, channel, sent_at, user_id)` | Tenant analytics, channel breakdown, time-range |

### Partitioning / Sharding
- **Kafka**: 100 partitions for ingestion (by `tenant_id` hash), 50 per delivery channel (by `user_id` hash) → ensures ordering per user per channel
- **DynamoDB**: Automatic partitioning by `user_id` (high cardinality)
- **Aurora**: Single writer, read replicas for analytics; shard by `tenant_id` if >10K tenants (not expected initially)
- **ClickHouse**: Partition by date (`toDate(sent_at)`), order by `(tenant_id, channel, sent_at)`

### Data Lifecycle
| Data | Hot Retention | Cold Retention | Disposal |
|------|---------------|----------------|----------|
| Kafka ingestion/delivery | 7 days / 3 days | N/A | Auto-expire |
| Idempotency keys (Redis) | 24 hours | N/A | TTL eviction |
| Idempotency keys (DynamoDB) | 24 hours | 30 days (backup) | TTL |
| Delivery events (ClickHouse) | 30 days (SSD) | 90 days (S3) | Drop partition |
| User preferences | Active + 1 year inactive | N/A | TTL on `updated_at` |
| Device tokens | Active + 90 days inactive | N/A | TTL on `last_used_at` |
| In-app messages | 30 days | N/A | TTL |

---

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    subgraph Client["Clients"]
        AppSvc[Application Services]
        AdminUI[Admin UI]
        WebApp[Web App / Mobile App]
    end

    subgraph Edge["Edge Layer"]
        DNS[DNS / Route53]
        CDN[CDN / CloudFront]
        APIGW[API Gateway]
        WAF[WAF / Rate Limiter]
    end

    subgraph Ingestion["Ingestion Layer"]
        AuthSvc[Auth Service]
        ValSvc[Validation Service]
        IdempSvc[Idempotency Service]
        KafkaIngest[(Kafka: notifications.ingestion)]
    end

    subgraph Processing["Processing Layer"]
        PrefSvc[Preference Service]
        TplSvc[Template Service]
        FanoutSvc[Fan-out Service]
        SchedSvc[Scheduler Service]
    end

    subgraph Delivery["Delivery Layer"]
        KafkaPush[(Kafka: delivery.push)]
        KafkaEmail[(Kafka: delivery.email)]
        KafkaSMS[(Kafka: delivery.sms)]
        KafkaInApp[(Kafka: delivery.in_app)]
        
        PushWorkers[Push Workers\n(APNs/FCM)]
        EmailWorkers[Email Workers\n(SendGrid/Mailgun)]
        SMSWorkers[SMS Workers\n(Twilio)]
        InAppWorkers[In-App Workers\n(WebSocket/SSE)]
    end

    subgraph Providers["External Providers"]
        APNs[APNs]
        FCM[FCM]
        Twilio[Twilio]
        SendGrid[SendGrid]
    end

    subgraph State["State & Storage"]
        Redis[(Redis Cluster\nPreferences, Idempotency, Tokens)]
        Postgres[(PostgreSQL/Aurora\nTenants, Templates, Schedules)]
        DynamoDB[(DynamoDB\nPreferences, Device Tokens)]
        ClickHouse[(ClickHouse\nDelivery Analytics)]
        KafkaReceipts[(Kafka: receipts)]
    end

    subgraph Observability["Observability"]
        Metrics[Metrics / Prometheus]
        Logs[Logs / ELK]
        Traces[Traces / Jaeger]
        Alerts[Alerting / PagerDuty]
    end

    %% Flows
    AppSvc --> DNS
    AdminUI --> DNS
    WebApp --> DNS
    DNS --> CDN
    CDN --> APIGW
    APIGW --> WAF
    WAF --> AuthSvc
    AuthSvc --> ValSvc
    ValSvc --> IdempSvc
    IdempSvc --> Redis
    IdempSvc --> KafkaIngest
    
    KafkaIngest --> PrefSvc
    KafkaIngest --> TplSvc
    KafkaIngest --> FanoutSvc
    KafkaIngest --> SchedSvc
    
    PrefSvc --> Redis
    PrefSvc --> DynamoDB
    TplSvc --> Postgres
    TplSvc --> Redis
    SchedSvc --> Postgres
    SchedSvc --> KafkaIngest
    
    FanoutSvc --> KafkaPush
    FanoutSvc --> KafkaEmail
    FanoutSvc --> KafkaSMS
    FanoutSvc --> KafkaInApp
    
    KafkaPush --> PushWorkers
    KafkaEmail --> EmailWorkers
    KafkaSMS --> SMSWorkers
    KafkaInApp --> InAppWorkers
    
    PushWorkers --> APNs
    PushWorkers --> FCM
    EmailWorkers --> SendGrid
    SMSWorkers --> Twilio
    InAppWorkers --> WebApp
    
    PushWorkers --> KafkaReceipts
    EmailWorkers --> KafkaReceipts
    SMSWorkers --> KafkaReceipts
    InAppWorkers --> KafkaReceipts
    
    KafkaReceipts --> ClickHouse
    KafkaReceipts --> DynamoDB
    
    %% Observability connections
    AuthSvc -.-> Metrics
    ValSvc -.-> Metrics
    IdempSvc -.-> Metrics
    FanoutSvc -.-> Metrics
    PushWorkers -.-> Metrics
    EmailWorkers -.-> Metrics
    SMSWorkers -.-> Metrics
    InAppWorkers -.-> Metrics
```

### Architecture Diagram (AWS-Specific)

```mermaid
graph TB
    subgraph Client["Clients"]
        AppSvc[Application Services]
        AdminUI[Admin Console]
        WebApp[Web / Mobile App]
    end

    subgraph Edge["Edge Layer (Global)"]
        Route53[Route 53\nLatency DNS]
        CloudFront[CloudFront CDN\nWAF + Shield]
        APIGW[API Gateway\nREST + WebSocket]
    end

    subgraph Ingestion["Ingestion Layer (Multi-AZ)"]
        Cognito[Cognito / Lambda Authorizer\nJWT Validation]
        LambdaIngest[Lambda: Ingestion Handler\nValidation + Idempotency]
        MSKIngest[(MSK: notifications.ingestion\n100 partitions, key=tenant_id)]
    end

    subgraph Processing["Processing Layer (Multi-AZ)"]
        LambdaFanout[Lambda: Fan-out Consumer\n(Provisioned Concurrency)]
        LambdaPref[Lambda: Preference Lookup]
        LambdaTpl[Lambda: Template Render]
        LambdaSched[Lambda: Scheduler\n(EventBridge Schedule)]
        ElastiCache[(ElastiCache Redis Cluster\nPreferences, Idempotency, Tokens)]
        DynamoDBPref[(DynamoDB\nUser Preferences + Device Tokens)]
        Aurora[(Aurora PostgreSQL\nTenants, Templates, Schedules)]
    end

    subgraph Delivery["Delivery Layer (Per-Channel Isolation)"]
        MSKPush[(MSK: delivery.push\n50 partitions, key=user_id)]
        MSKEmail[(MSK: delivery.email\n50 partitions, key=user_id)]
        MSKSMS[(MSK: delivery.sms\n50 partitions, key=user_id)]
        MSKInApp[(MSK: delivery.in_app\n50 partitions, key=user_id)]
        
        LambdaPush[Lambda: Push Worker\n(APNs/FCM HTTP/2)]
        LambdaEmail[Lambda: Email Worker\n(SendGrid/Mailgun)]
        LambdaSMS[Lambda: SMS Worker\n(Twilio)]
        LambdaInApp[Lambda: In-App Worker\n(AppSync / API Gateway WS)]
    end

    subgraph Providers["External Providers"]
        APNs[APNs\n(HTTP/2)]
        FCM[FCM\n(HTTP v1)]
        Twilio[Twilio]
        SendGrid[SendGrid]
    end

    subgraph Analytics["Analytics & State"]
        MSKReceipts[(MSK: receipts\n20 partitions, key=tenant_id)]
        LambdaReceipts[Lambda: Receipt Processor]
        ClickHouse[(ClickHouse / Athena\nDelivery Analytics)]
        S3[(S3 Data Lake\nRaw Events + Backups)]
        DynamoDBStatus[(DynamoDB\nNotification Status)]
    end

    subgraph Observability["Observability"]
        CWMetrics[CloudWatch Metrics\nCustom + Embedded]
        CWLogs[CloudWatch Logs\nStructured JSON]
        XRay[AWS X-Ray\nDistributed Tracing]
        SNSAlerts[SNS → PagerDuty/Slack\nAlerting]
    end

    %% Flows
    AppSvc --> Route53
    AdminUI --> Route53
    WebApp --> Route53
    Route53 --> CloudFront
    CloudFront --> APIGW
    APIGW --> Cognito
    Cognito --> LambdaIngest
    LambdaIngest --> ElastiCache
    LambdaIngest --> DynamoDBPref
    LambdaIngest --> MSKIngest
    
    MSKIngest --> LambdaFanout
    LambdaFanout --> LambdaPref
    LambdaFanout --> LambdaTpl
    LambdaFanout --> LambdaSched
    
    LambdaPref --> ElastiCache
    LambdaPref --> DynamoDBPref
    LambdaTpl --> Aurora
    LambdaTpl --> ElastiCache
    LambdaSched --> Aurora
    LambdaSched --> EventBridge[EventBridge Scheduler]
    EventBridge --> MSKIngest
    
    LambdaFanout --> MSKPush
    LambdaFanout --> MSKEmail
    LambdaFanout --> MSKSMS
    LambdaFanout --> MSKInApp
    
    MSKPush --> LambdaPush
    MSKEmail --> LambdaEmail
    MSKSMS --> LambdaSMS
    MSKInApp --> LambdaInApp
    
    LambdaPush --> APNs
    LambdaPush --> FCM
    LambdaEmail --> SendGrid
    LambdaSMS --> Twilio
    LambdaInApp --> APIGW
    APIGW --> WebApp
    
    LambdaPush --> MSKReceipts
    LambdaEmail --> MSKReceipts
    LambdaSMS --> MSKReceipts
    LambdaInApp --> MSKReceipts
    
    MSKReceipts --> LambdaReceipts
    LambdaReceipts --> ClickHouse
    LambdaReceipts --> S3
    LambdaReceipts --> DynamoDBStatus
    
    %% Observability
    LambdaIngest -.-> CWMetrics
    LambdaFanout -.-> CWMetrics
    LambdaPush -.-> CWMetrics
    LambdaEmail -.-> CWMetrics
    LambdaSMS -.-> CWMetrics
    LambdaInApp -.-> CWMetrics
    LambdaIngest -.-> XRay
    LambdaFanout -.-> XRay
    LambdaPush -.-> XRay
    APIGW -.-> CWLogs
    MSKIngest -.-> CWMetrics
```

### Component Responsibilities

### Component Responsibilities

| Component | Responsibility | Scaling |
|-----------|---------------|---------|
| **API Gateway** | TLS termination, auth validation, request routing, rate limiting (tenant-level) | Horizontal (stateless) |
| **Auth Service** | JWT validation, tenant/role extraction, API key lookup | Horizontal, cached JWKS |
| **Validation Service** | Schema validation, channel support check, payload size limits | Horizontal (stateless) |
| **Idempotency Service** | Check/store idempotency keys (Redis + DynamoDB), return replay response | Horizontal, Redis Cluster |
| **Preference Service** | Fetch user preferences (Redis cache → DynamoDB fallback), evaluate quiet hours, frequency caps | Horizontal, read-heavy |
| **Template Service** | Fetch/compile templates (PostgreSQL → Redis cache), render with data | Horizontal, read-heavy |
| **Fan-out Service** | Resolve recipients (single user, topic, segment), partition by channel, enqueue to delivery queues | Horizontal, CPU-bound |
| **Scheduler Service** | Process delayed/recurring schedules, enqueue to ingestion at scheduled time | Single-leader (distributed lock) |
| **Push Workers** | Pull from Kafka, call APNs/FCM, handle token invalidation, retry logic | Horizontal, per-partition consumer |
| **Email Workers** | Pull from Kafka, call SendGrid/Mailgun, handle bounces/complaints | Horizontal |
| **SMS Workers** | Pull from Kafka, call Twilio, handle delivery receipts | Horizontal |
| **In-App Workers** | Push to WebSocket/SSE connections via connection service | Horizontal |
| **Connection Service** | Manage WebSocket/SSE connections, route in-app messages | Horizontal, consistent hashing |

### Communication Patterns
| Interaction | Pattern | Protocol | Reason |
|-------------|---------|----------|--------|
| Client → API | Sync | HTTPS/REST | Request-response, immediate ack |
| Ingestion → Processing | Async | Kafka | Decouple, buffer bursts, replay |
| Processing → Delivery Queues | Async | Kafka | Channel isolation, independent scaling |
| Workers → Providers | Sync (with async retry) | HTTPS | Provider APIs are request-response |
| Workers → Receipts | Async | Kafka | Non-blocking, durable |
| In-App → Client | Push | WebSocket/SSE | Real-time, persistent connection |
| Services → Observability | Async | gRPC/OTLP | Non-blocking telemetry |

### Request / Data Flow (Core Path: Send Push Notification)

```mermaid
sequenceDiagram
    participant Client as App Service
    participant APIGW as API Gateway
    participant Auth as Auth Service
    participant Val as Validation
    participant Idemp as Idempotency
    participant KafkaIn as Kafka Ingestion
    participant Fanout as Fan-out Service
    participant Pref as Preference Service
    participant Tpl as Template Service
    participant KafkaPush as Kafka Push Queue
    participant Worker as Push Worker
    participant APNs as APNs/FCM
    participant Receipts as Receipts Kafka
    participant CH as ClickHouse

    Client->>APIGW: POST /notifications (Idempotency-Key)
    APIGW->>Auth: Validate JWT, extract tenant/role
    Auth-->>APIGW: Tenant ID, permissions
    APIGW->>Val: Validate schema, channels, payload size
    Val-->>APIGW: Validated payload
    APIGW->>Idemp: Check idempotency key
    alt Key exists
        Idemp-->>APIGW: Return stored response (202, X-Idempotent-Replay)
    else Key new
        Idemp->>Redis: SET key with TTL 24h (atomic)
        Idemp->>DynamoDB: Backup write (async)
        Idemp-->>APIGW: Key stored
        APIGW->>KafkaIn: Produce event (key=tenant_id)
        KafkaIn-->>APIGW: ACK
        APIGW-->>Client: 202 Accepted {notification_id}
    end

    Note over KafkaIn, Fanout: Async processing begins
    KafkaIn->>Fanout: Consume event
    Fanout->>Pref: Get user preferences (Redis → DynamoDB)
    Pref-->>Fanout: Preferences (enabled channels, quiet hours, caps)
    Fanout->>Tpl: Get & render template (Postgres → Redis)
    Tpl-->>Fanout: Rendered content per channel
    Fanout->>Fanout: Evaluate: channel enabled? quiet hours? frequency cap?
    Fanout->>KafkaPush: Produce delivery job (key=user_id)
    KafkaPush->>Worker: Consume (partitioned by user_id)
    Worker->>Worker: Get device token (DynamoDB)
    Worker->>APNs: Send push (HTTP/2)
    APNs-->>Worker: Response (success / token invalid / rate limited)
    Worker->>Receipts: Produce delivery receipt
    Receipts->>CH: Batch insert (analytics)
    Receipts->>DynamoDB: Update notification status (optional)
    
    alt Token invalid
        Worker->>DynamoDB: Mark token inactive
    end
    alt Rate limited by provider
        Worker->>KafkaPush: Re-queue with backoff (delay queue)
    end
    alt Permanent failure (max retries)
        Worker->>KafkaDLQ: Send to DLQ
    end
```

### Technology Choices & Justification

| Layer | Choice | Why Not Alternative |
|-------|--------|---------------------|
| **API Gateway** | Kong / AWS API Gateway | NGINX: less built-in auth/rate-limiting; Envoy: more ops burden |
| **Message Queue** | Apache Kafka (MSK) | RabbitMQ: no replay, lower throughput; SQS: no ordering per key, no replay; Pulsar: more complex ops |
| **Cache** | Redis Cluster (ElastiCache) | Memcached: no persistence, no data structures; In-process: no sharing |
| **Primary DB** | PostgreSQL (Aurora) | MySQL: similar, but PG has better JSONB for templates; DynamoDB: not relational enough for templates/schedules |
| **KV Store** | DynamoDB | Cassandra: more ops; Redis: not durable enough for preferences/tokens |
| **Analytics** | ClickHouse | Druid: similar, but CH simpler for this workload; BigQuery: cost at scale, latency |
| **Push Providers** | APNs (HTTP/2), FCM (HTTP v1) | Legacy binary APNs: deprecated; XMPP FCM: deprecated |
| **Email/SMS** | SendGrid, Twilio | Self-hosted: deliverability nightmare, ops burden |
| **In-App** | WebSocket (Socket.io/ws) + Redis Pub/Sub | SSE: no binary, harder bidirectional; Polling: high latency, resource waste |
| **Scheduler** | Custom (Kafka-based) + distributed lock | Quartz: single-node; Airflow: overkill; EventBridge: limited precision |
| **Observability** | Prometheus/Grafana, ELK, Jaeger | Datadog/NewRelic: cost at scale; CloudWatch: limited tracing |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Send Notification (Detailed)

```mermaid
flowchart TD
    A[API Request] --> B{Idempotency<br/>Key Check}
    B -->|Exists| C[Return Stored<br/>Response]
    B -->|New| D[Store Key<br/>Redis + DynamoDB]
    D --> E[Produce to<br/>Kafka Ingestion]
    E --> F[Fan-out Consumer]
    F --> G[Fetch Preferences<br/>(Redis/DynamoDB)]
    G --> H{Channel<br/>Enabled?}
    H -->|No| I[Skip Channel]
    H -->|Yes| J[Check Quiet<br/>Hours]
    J --> K{In Quiet<br/>Hours?}
    K -->|Yes| L[Delay to<br/>Quiet Hours End]
    K -->|No| M[Check Frequency<br/>Cap]
    M --> N{Cap<br/>Exceeded?}
    N -->|Yes| O[Drop / Queue<br/>for Next Window]
    N -->|No| P[Fetch Template<br/>(Postgres/Redis)]
    P --> Q[Render Template<br/>with Data]
    Q --> R[Produce to<br/>Channel Queue]
    R --> S[Channel Worker<br/>Consumes]
    S --> T[Get Device Token<br/>(DynamoDB)]
    T --> U[Call Provider<br/>APNs/FCM/Twilio/SG]
    U --> V{Provider<br/>Success?}
    V -->|Yes| W[Produce Receipt<br/>(delivered)]
    V -->|Temp Fail| X[Retry with<br/>Exponential Backoff]
    V -->|Perm Fail| Y[Mark Token Bad<br/>(if invalid)]
    Y --> Z[Produce Receipt<br/>(failed)]
    X --> S
    W --> AA[ClickHouse<br/>Analytics]
    Z --> AA
    AA --> AB[Update Status<br/>(DynamoDB)]
```

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent sends to same user** | Kafka partitioning by `user_id` ensures per-user ordering within a channel; preferences cached with short TTL (30s) |
| **Concurrent preference updates** | DynamoDB conditional writes (`expected_version`) + cache invalidation on write |
| **Concurrent template updates** | PostgreSQL row-level locking + Redis cache invalidation via Kafka event |
| **Worker scaling** | Kafka consumer groups: each partition consumed by one worker; add workers up to partition count |
| **Idempotency key races** | Redis `SET key value NX EX 86400` (atomic set-if-not-exists); DynamoDB `ConditionExpression: attribute_not_exists(key)` |

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **Idempotency key check** | **Strong** (linearizable) | Prevents duplicate sends; Redis `SET NX` + DynamoDB conditional write |
| **Preference read** | **Eventual** (≤30s staleness) | Cache-aside with 30s TTL; brief over-send acceptable, corrected next send |
| **Template read** | **Eventual** (≤60s staleness) | Cache-aside with 60s TTL; template changes rare |
| **Delivery receipt** | **Eventual** | Async via Kafka; analytics eventually consistent |
| **Device token update** | **Strong** (per token) | DynamoDB conditional write; token rotation must be accurate |
| **Schedule trigger** | **At-least-once** | Scheduler may fire twice; idempotency key on re-ingestion prevents duplicates |

### Caching Strategy

| Cache | Key Pattern | TTL | Invalidation | Strategy |
|-------|-------------|-----|--------------|----------|
| **User Preferences** | `pref:{tenant_id}:{user_id}` | 30s | On preference update (Kafka event → cache delete) | Cache-aside |
| **Device Tokens** | `tokens:{user_id}` | 5 min | On token register/update/delete (Kafka event) | Cache-aside |
| **Templates** | `tpl:{tenant_id}:{template_id}:{locale}` | 60s | On template update (Kafka event → cache delete) | Cache-aside |
| **Rendered Templates** | `rendered:{template_id}:{data_hash}` | 5 min | Implicit via TTL (data varies) | Cache-aside |
| **Idempotency Keys** | `idem:{tenant_id}:{key}` | 24h | Automatic (TTL) | Write-through (Redis + DynamoDB) |
| **Rate Limit Counters** | `ratelimit:{tenant_id}:{user_id}:{channel}:{window}` | Window size | Automatic (TTL) | Token bucket in Redis (Lua script) |

**Cache Stampede Mitigation:**
- **Request coalescing**: Redis `SET NX` lock for template rendering; waiters subscribe to key expiry notification
- **Staggered TTLs**: Add random jitter (±10%) to all TTLs
- **Background refresh**: For hot templates (detected via access count), async refresh before expiry

### Asynchronous Processing

**Queue Topology:**
```
Ingestion Topic (100 partitions, key=tenant_id)
    │
    ├─▶ Fan-out Consumer Group (scales with partitions)
    │       │
    │       ├─▶ Push Delivery Topic (50 partitions, key=user_id)
    │       ├─▶ Email Delivery Topic (50 partitions, key=user_id)
    │       ├─▶ SMS Delivery Topic (50 partitions, key=user_id)
    │       └─▶ In-App Delivery Topic (50 partitions, key=user_id)
    │
    └─▶ Scheduler Consumer (single partition, leader-elected)
            │
            └─▶ Re-ingest at scheduled time → Ingestion Topic
```

**Delivery Worker Logic (per channel):**
```python
def process_delivery_job(job):
    max_retries = 5
    base_backoff = 2  # seconds
    
    for attempt in range(max_retries):
        try:
            # 1. Get device token / contact info
            token = get_device_token(job.user_id, job.channel)
            if not token:
                raise PermanentFailure("No valid token")
            
            # 2. Call provider
            response = call_provider(job.channel, token, job.rendered_content)
            
            # 3. Handle provider-specific responses
            if response.is_rate_limited:
                raise TransientFailure("Rate limited", retry_after=response.retry_after)
            if response.is_token_invalid:
                mark_token_invalid(job.user_id, token)
                raise PermanentFailure("Invalid token")
            
            # 4. Success
            emit_receipt(job, status="delivered", provider_response=response)
            return
            
        except TransientFailure as e:
            if attempt == max_retries - 1:
                emit_receipt(job, status="failed", error="max_retries")
                send_to_dlq(job)
            else:
                delay = e.retry_after or (base_backoff ** attempt) + jitter()
                requeue_with_delay(job, delay)
                
        except PermanentFailure as e:
            emit_receipt(job, status="failed", error=str(e))
            return
```

**Dead Letter Queue (DLQ) Handling:**
- Separate Kafka topic per channel: `notifications.dlq.push`, etc.
- Retention: 14 days
- Alerting: PagerDuty on DLQ lag > 1000 messages
- Replay tool: Admin CLI to reprocess DLQ messages after fix

**Ordering Guarantees:**
- Per-user, per-channel ordering via Kafka partition key = `user_id`
- Cross-channel: no ordering guarantee (independent queues)
- Fan-out: single consumer per ingestion partition → deterministic fan-out order

### Failure Scenarios & Recovery

| Failure Point | Detection | Mitigation | Recovery |
|---------------|-----------|------------|----------|
| **API Gateway down** | Health checks, ALB 5xx | Multi-AZ deployment, auto-scaling | Failover to healthy AZ |
| **Kafka broker down** | Controller metrics, ISR shrink | MSK multi-AZ, min.insync.replicas=2 | Auto-rebalance, replica promotion |
| **Redis cache down** | Circuit breaker, latency spikes | Fallback to DynamoDB (preferences/tokens), fail-open for rate limits | ElastiCache multi-AZ, auto-failover |
| **DynamoDB throttle** | ConsumedCapacity metrics | Provisioned capacity + on-demand burst, retry with backoff | Auto-scaling, partition split |
| **Provider API down (APNs/FCM)** | Worker error rates, provider status page | Queue absorption (Kafka retention 3 days), exponential backoff | Auto-recovery when provider returns |
| **Provider rate limit** | 429 responses, `Retry-After` header | Per-provider token bucket in worker, requeue with `Retry-After` delay | Automatic |
| **Invalid device token** | Provider error code (APNs: 410, FCM: UNREGISTERED) | Mark token inactive in DynamoDB, emit failed receipt | User re-registers token on next app open |
| **Worker crash mid-processing** | Kafka consumer lag, missing acks | At-least-once: message redelivered after visibility timeout | Idempotent processing (dedup key in receipt) |
| **Scheduler leader loss** | Lock expiry (Redis/etcd) | New leader elected via distributed lock | Catch up missed schedules (scan DB) |
| **Network partition** | Cross-AZ latency, failed health checks | Graceful degradation: prefer local AZ, queue locally | Auto-heal when partition resolves |

### Bottleneck Analysis

| Bottleneck | Symptom | Solution |
|------------|---------|----------|
| **Fan-out consumer CPU** | High latency, consumer lag | Optimize template rendering (pre-compile), batch preference fetches, scale consumers |
| **Kafka partition count** | Consumer lag can't be reduced by adding workers | Increase partitions (requires topic recreation or new topic), use key-splitting for hot tenants |
| **Provider rate limits** | 429 errors, delivery latency spikes | Per-provider token bucket in workers, request quota increases, multi-provider fallback |
| **DynamoDB hot partitions** | Throttling on popular users (celebrities) | Add random suffix to PK for fan-out writes, use DAX for reads |
| **Redis memory pressure** | Evictions, latency spikes | Increase cluster size, reduce TTL for cold keys, use LFU eviction |
| **ClickHouse insert throughput** | Receipt processing lag | Batch inserts (10K rows), async buffer, scale ClickHouse cluster |
| **WebSocket connection count** | Connection service OOM, high CPU | Shard by user_id (consistent hashing), offload to managed service (AppSync, Pusher) |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Component | Scaling Mechanism | Trigger |
|-----------|-------------------|---------|
| **API Gateway** | Add instances behind ALB | CPU > 70%, latency p99 > 100ms |
| **Auth/Validation/Idempotency** | Stateless, add pods | Request rate, latency |
| **Kafka Consumers (Fan-out, Workers)** | Add consumers up to partition count | Consumer lag > 10K, processing latency > 5s |
| **Redis Cluster** | Add shards (rebalance slots) | Memory > 70%, CPU > 60% |
| **DynamoDB** | On-demand / auto-scaling | Throttled requests > 1% |
| **Aurora** | Read replicas for analytics | Replica lag > 1s, CPU > 70% |
| **ClickHouse** | Add shards/replicas | Insert latency, query latency |
| **Connection Service** | Add nodes, consistent hashing rebalance | Connections per node > 50K, CPU > 70% |

### Load Balancing
- **External**: AWS ALB (Layer 7) → API Gateway pods
- **Internal**: gRPC/REST client-side load balancing (service mesh or library)
- **Kafka**: Partition-aware consumers (no load balancer needed)
- **WebSocket**: Consistent hashing (user_id → connection node), ALB with sticky sessions for initial handshake

### Fault Tolerance
- **Multi-AZ**: All stateful services (Kafka, Redis, DynamoDB, Aurora, ClickHouse) deployed across 3 AZs
- **Multi-Region (Active-Active for Ingestion)**: 
  - Primary region: us-east-1
  - Secondary: us-west-2
  - Global API Gateway (Route 53 latency-based routing)
  - Kafka MirrorMaker for cross-region replication (ingestion topic)
  - DynamoDB Global Tables for preferences/tokens
  - Aurora Global Database for templates/schedules
- **Graceful Degradation**:
  - Redis down → fallback to DynamoDB (higher latency, but functional)
  - Provider down → queue absorbs, retry later
  - Analytics down → buffer in Kafka, replay later

### Availability & Disaster Recovery
| Metric | Target | Strategy |
|--------|--------|----------|
| **RTO (Recovery Time Objective)** | < 5 min | Multi-AZ auto-failover, pre-warmed capacity |
| **RPO (Recovery Point Objective)** | < 1 min | Synchronous replication (Aurora, DynamoDB Global Tables), Kafka acks=all |
| **Backup** | Daily snapshots | Aurora automated backups, DynamoDB PITR, ClickHouse S3 exports |
| **Region Failover** | < 15 min | Route 53 health checks, automated DNS failover, runbook |

### Performance Optimization
- **Connection pooling**: HTTP/2 for APNs/FCM, connection pools for DB/Redis
- **Batching**: 
  - Kafka producers: `linger.ms=5`, `batch.size=64KB`
  - ClickHouse inserts: 10K rows/batch
  - Provider APIs: FCM/APNs support batch sends (up to 500/1000)
- **Compression**: 
  - Kafka: `snappy` (fast, good ratio)
  - HTTP: `gzip` for API responses
  - ClickHouse: `ZSTD` for storage
- **Async I/O**: Workers use async HTTP clients (aiohttp, httpx) for provider calls
- **Prefetch**: Kafka consumers `fetch.min.bytes=1MB`, `max.wait.ms=500`

---

## 9. Security & Data Protection

### Authentication
- **Service-to-Service**: mTLS via service mesh (Istio/Linkerd) or AWS VPC Lattice
- **API Clients**: JWT (RS256) issued by central auth service, validated at API Gateway
- **Admin UI**: OIDC/OAuth2 with MFA, short-lived access tokens (15 min), refresh tokens

### Authorization
- **Tenant Isolation**: All data scoped by `tenant_id`; enforced at API Gateway (JWT claim) and DB (RLS policies)
- **Role-Based Access**:
  - `tenant_admin`: Full CRUD on templates, schedules, preferences, analytics
  - `sender`: Send notifications only
  - `analyst`: Read-only analytics
- **Resource-Level**: Users can only access their own preferences/device tokens

### Data Encryption
| State | Method |
|-------|--------|
| **In Transit** | TLS 1.3 everywhere (ALB, inter-service mTLS, Kafka SSL, Redis TLS, DynamoDB HTTPS) |
| **At Rest** | AES-256: Aurora (AWS KMS), DynamoDB (AWS KMS), Kafka (MSK encryption), ClickHouse (disk encryption), S3 (SSE-KMS) |
| **Secrets** | AWS Secrets Manager / Parameter Store (API keys, DB passwords, JWT signing keys) |

### PII / Sensitive Data
- **Minimization**: Store only `user_id` (opaque), not PII (name, email, phone) — resolved at delivery time via external user service
- **Device Tokens**: Treated as sensitive (can identify device); encrypted at rest, access logged
- **Message Content**: May contain PII (order details, names); encrypted in Kafka (optional), not logged
- **Retention**: Auto-delete via TTL (preferences 1yr inactive, tokens 90d inactive, analytics 90d)
- **Access Logging**: All preference/token reads/writes logged to audit trail (CloudTrail + custom)

### Abuse Prevention
- **Rate Limiting**: 
  - Tenant-level: Configurable QPS (default 10K) at API Gateway
  - User-level: Per-channel frequency caps (preferences)
  - Provider-level: Token bucket per provider account
- **Spam Prevention**: 
  - Template approval workflow for marketing channels
  - Unsubscribe links mandatory in email templates
  - SMS: STOP keyword handling via Twilio webhook
- **Bot/Abuse Detection**: 
  - WAF rules (SQLi, XSS, rate-based)
  - Anomaly detection on send patterns (sudden spike from single user)
- **API Key Rotation**: Automated 90-day rotation, revocation on compromise

### Audit Logging
- **Logged Operations**: Template CRUD, schedule CRUD, preference changes, admin actions, send API calls (metadata only)
- **Format**: Structured JSON to CloudWatch / ELK
- **Retention**: 2 years (compliance)
- **Immutability**: Write-once S3 bucket with Object Lock

---

## 10. Observability & Operations

### Metrics (Key SLIs/SLOs)

| Metric | Type | SLO | Alert Threshold |
|--------|------|-----|-----------------|
| **API Availability** | Counter | 99.99% | < 99.9% over 5m |
| **API Latency (p99)** | Histogram | < 100ms | > 200ms over 5m |
| **Ingestion Throughput** | Counter | N/A | Drop > 50% from baseline |
| **End-to-End Latency Push (p99)** | Histogram | < 500ms | > 1s over 5m |
| **End-to-End Latency Email (p99)** | Histogram | < 5s | > 10s over 5m |
| **Delivery Success Rate** | Ratio | > 99% (push), > 95% (email/SMS) | < 98% / 93% over 15m |
| **Kafka Consumer Lag** | Gauge | < 10K | > 50K for 5m |
| **DLQ Size** | Gauge | 0 | > 100 for 5m |
| **Redis Hit Rate** | Ratio | > 95% | < 90% over 15m |
| **DynamoDB Throttle Rate** | Counter | 0 | > 1% over 5m |
| **Provider Error Rate** | Ratio | < 1% | > 5% over 5m |
| **WebSocket Connections** | Gauge | N/A | Drop > 20% sudden |

### Logging
- **Format**: JSON, structured fields: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `tenant_id`, `user_id`, `notification_id`, `channel`, `operation`, `duration_ms`, `error`
- **Correlation**: `trace_id` propagated via `X-B3-TraceId` / W3C TraceContext headers
- **Sampling**: 100% for errors, 10% for success (adjustable)
- **Destinations**: CloudWatch Logs → OpenSearch (ELK) for search, S3 for archive

### Distributed Tracing
- **Instrumentation**: OpenTelemetry (auto-instrumentation for Java/Go/Python/Node)
- **Spans**: API Gateway → Auth → Validation → Idempotency → Kafka Produce → Fan-out → Template → Preference → Channel Queue → Worker → Provider → Receipt
- **Backend**: Jaeger (self-hosted) or AWS X-Ray
- **Sampling**: Probabilistic 10%, always sample errors and high-latency (>1s)

### Alerting
| Alert | Condition | Severity | Notification |
|-------|-----------|----------|--------------|
| **API High Latency** | p99 > 200ms for 5m | Warning | Slack |
| **API Errors** | 5xx rate > 1% for 5m | Critical | PagerDuty |
| **Kafka Consumer Lag** | Lag > 50K for 5m | Warning | Slack |
| **DLQ Growth** | DLQ messages > 100 | Critical | PagerDuty |
| **Delivery Failure Rate** | Push < 98%, Email < 93% for 15m | Critical | PagerDuty |
| **Provider Rate Limited** | 429 rate > 10% for 5m | Warning | Slack |
| **Redis Memory** | Used > 80% | Warning | Slack |
| **DynamoDB Throttles** | Throttled requests > 1% | Warning | Slack |
| **WebSocket Drop** | Connections drop > 20% in 1m | Critical | PagerDuty |

### Operational Recovery (Runbooks)

| Incident | Diagnosis Steps | Resolution |
|----------|----------------|------------|
| **High API Latency** | 1. Check API Gateway CPU/memory<br>2. Check downstream (Auth, Redis, Kafka) latency<br>3. Check for deployment regression | Scale API Gateway, fix downstream, rollback deploy |
| **Kafka Consumer Lag** | 1. Check consumer count vs partitions<br>2. Check worker error rates<br>3. Check provider latency | Add consumers, fix worker bugs, contact provider |
| **DLQ Accumulation** | 1. Inspect DLQ messages (error codes)<br>2. Identify root cause (provider, token, code bug)<br>3. Fix and replay | Fix bug, replay via admin tool |
| **Push Delivery Failures** | 1. Check APNs/FCM status pages<br>2. Check token invalidation rate<br>3. Check worker logs for error codes | Wait for provider, clean tokens, fix payload |
| **Redis OOM** | 1. Check memory usage by key pattern<br>2. Check eviction rate<br>3. Check for cache stampede | Increase cluster, reduce TTL, fix stampede |
| **Region Failover** | 1. Route 53 health check failing<br>2. Verify secondary region healthy<br>3. Confirm data replication caught up | Manual DNS failover (or auto), verify ingestion |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **Kafka over SQS/RabbitMQ** | Replay for reprocessing, ordering per key, high throughput, retention for backlog absorption | SQS: no ordering, no replay, lower throughput; RabbitMQ: no replay, lower throughput, more ops |
| **Redis + DynamoDB for Idempotency** | Redis: sub-ms latency for hot path; DynamoDB: durability for Redis failure | Redis only: risk of data loss on failover; DynamoDB only: higher latency (5-10ms) |
| **Cache-aside with short TTL (30s) for Preferences** | Balances consistency (brief over-send OK) with read latency; writes invalidate cache | Write-through: slower writes, complex; Long TTL: stale preferences cause over-send |
| **Per-channel Kafka Topics** | Isolate failure domains, independent scaling, different retry policies | Single topic with channel field: head-of-line blocking, can't scale channels independently |
| **Partition by user_id for Delivery** | Per-user ordering, fair distribution, handles celebrity problem | Partition by tenant_id: hot partitions for large tenants; Random: no ordering |
| **ClickHouse for Analytics** | Columnar, compression, fast aggregations, cost-effective at scale | Druid: similar but more complex; BigQuery: expensive at high ingest; Elasticsearch: not optimized for time-series |
| **Third-party Providers (APNs/FCM/Twilio/SendGrid)** | Deliverability expertise, infrastructure, compliance, scale | Self-hosted: deliverability nightmare, ops burden, compliance (TCPA, CAN-SPAM) |
| **WebSocket for In-App** | True push, low latency, bidirectional | SSE: no binary, harder reconnection; Polling: high latency, resource waste |
| **Scheduler via Kafka + Distributed Lock** | Leverages existing Kafka, no new dependency, precise timing | Quartz: single-node; Airflow: overkill; EventBridge: 1-min granularity only |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **SQS FIFO for Delivery** | Limited throughput (30K msg/s), no replay, higher cost at scale |
| **Cassandra for Preferences/Tokens** | Operational complexity, repair overhead; DynamoDB managed, on-demand scaling |
| **MongoDB for Templates** | Overkill for relational template data; PostgreSQL JSONB sufficient |
| **Self-hosted Kafka (EC2)** | MSK reduces ops burden (broker patches, monitoring, scaling) |
| **GraphQL API** | Adds complexity; REST sufficient for this domain |
| **gRPC for Internal** | HTTP/JSON simpler for polyglot, debugging; gRPC for high-perf paths later |
| **Single Kafka Topic for All Channels** | Head-of-line blocking: email slowdown blocks push |
| **No Idempotency Keys** | Unacceptable: duplicates on retry, provider retries, network issues |

### Bottlenecks & Limitations

1. **Celebrity Problem**: User with 10M followers → 10M notifications from one event
   - *Mitigation*: Async fan-out, separate "broadcast" path with batching, rate limiting per recipient
2. **Provider Rate Limits**: Hard caps from APNs/FCM/Twilio
   - *Mitigation*: Multi-provider fallback, quota requests, token bucket in workers
3. **Kafka Partition Count**: Fixed at creation; re-partitioning requires new topic
   - *Mitigation*: Over-provision partitions (100 ingestion, 50 delivery), monitor lag
4. **WebSocket Scale**: 10M concurrent connections requires many connection nodes
   - *Mitigation*: Consistent hashing, consider managed service (AppSync, Pusher) for extreme scale
5. **Template Rendering CPU**: Complex Handlebars templates at 200K QPS
   - *Mitigation*: Pre-compile templates, cache rendered output for static data, offload to workers

### Future Improvements

| Improvement | Effort | Impact |
|-------------|--------|--------|
| **Send-Time Optimization (ML)** | High | +10-20% open rates |
| **Multi-Provider Fallback (Auto)** | Medium | Higher delivery rates |
| **Rich Push (Images, Actions)** | Medium | Better engagement |
| **In-App Message Center (History)** | Medium | User-facing feature |
| **A/B Testing Framework** | High | Data-driven optimization |
| **Real-time Analytics Dashboard** | Medium | Operational visibility |
| **Cost Attribution per Tenant** | Low | Billing/showback |
| **Geo-Routing for Providers** | Low | Lower latency, compliance |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Async Ingestion via Kafka**: Decouples API latency from delivery; absorbs bursts; enables replay for debugging/reprocessing.
2. **Per-Channel Delivery Isolation**: Separate Kafka topics + worker pools for push/email/SMS/in-app prevent head-of-line blocking and allow independent scaling/retry policies.
3. **Idempotency at Ingestion + Delivery**: Redis + DynamoDB for keys at ingestion; deduplication in workers via notification_id prevents duplicates from queue retries and provider retries.
4. **Cache-Aside with Short TTLs for Hot Reads**: Preferences (30s), templates (60s), tokens (5min) balance consistency with latency; cache invalidation via Kafka events.
5. **Partitioning by user_id for Delivery Ordering**: Ensures per-user, per-channel ordering; handles celebrity problem via partition count over-provisioning.

### Biggest Technical Challenges
1. **Celebrity Fan-out**: One event → millions of notifications. Solved by async fan-out, batching, and rate limiting per recipient.
2. **Exactly-Once Delivery Semantics**: Network failures + provider retries + queue retries = duplicates. Solved by idempotency keys at ingestion + deduplication at delivery + provider-level dedup (APNs collapse, FCM collapse).
3. **Provider Heterogeneity**: APNs (HTTP/2, token auth), FCM (HTTP v1, OAuth), Twilio (REST, webhook receipts), SendGrid (REST, webhook). Solved by channel-specific workers with provider SDKs and normalized receipt format.
4. **Multi-Tenant Noisy Neighbor**: One tenant's burst shouldn't affect others. Solved by per-tenant rate limits at gateway, Kafka partition isolation, per-tenant worker quotas.
5. **WebSocket at Scale**: 10M persistent connections. Solved by consistent hashing, connection draining, and considering managed services.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Latency (Preferences)** | Eventual (30s TTL) | Brief over-send during preference change |
| **Durability vs Latency (Idempotency)** | Redis (fast) + DynamoDB async backup | Tiny window of Redis-only before DynamoDB sync |
| **Ordering vs Throughput** | Per-user ordering via partitioning | Cross-channel ordering; partition count limits max parallelism |
| **Simplicity vs Features** | No ML send-time optimization v1 | Lower open rates initially |
| **Managed vs Self-Hosted** | MSK, ElastiCache, DynamoDB, Aurora | Higher cost, less control |

### Potential Follow-up Questions
1. **How would you handle a tenant sending 10M notifications in 1 minute?**
   - Rate limit at gateway, queue absorbs, fan-out workers drain at steady rate, monitor lag, alert tenant.
2. **What if APNs is down for 2 hours?**
   - Kafka retention (3 days) absorbs backlog; workers retry with backoff; alert on DLQ growth; replay when APNs recovers.
3. **How do you prevent a user from receiving 100 push notifications in 1 minute?**
   - Frequency cap in preferences (e.g., max 10/hour), evaluated at fan-out; excess queued for next window or dropped.
4. **How would you add a new channel (e.g., WhatsApp)?**
   - Add WhatsApp template type, new Kafka topic `delivery.whatsapp`, new worker pool, provider integration (Twilio/WhatsApp Business API), update fan-out routing.
5. **How do you debug a missing notification?**
   - Trace via `notification_id`: check ingestion Kafka → fan-out logs → delivery Kafka → worker logs → provider response → receipt in ClickHouse.
6. **What happens if the scheduler fires the same schedule twice?**
   - Idempotency key on re-ingestion (schedule_id + run_timestamp) prevents duplicate processing.
7. **How do you handle device token rotation?**
   - Client registers new token on app start; old token marked inactive on provider error (410/UNREGISTERED); DynamoDB TTL cleans stale tokens.
8. **How would you implement "quiet hours" across timezones?**
   - Store user timezone in preferences; fan-out service converts quiet hours to UTC; if in quiet hours, delay to end of quiet hours via delayed Kafka message (or scheduler re-queue).

---

*Document Version: 1.0*  
*Generated: 2026-01-15*  
*Template: Generic_format.md v1.0*