# System Design: Smart Home IoT Platform

## 1. Problem Understanding

### Problem Statement
Design a Smart Home IoT Platform that connects, manages, and automates millions of heterogeneous devices (lights, thermostats, locks, cameras, sensors, appliances) across residential homes. The platform must support device provisioning, real-time telemetry ingestion, command/control, rule-based automation, OTA firmware updates, and user-facing dashboards/mobile apps.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Device types?** | Heterogeneous: sensors (temp, motion, humidity), actuators (locks, valves, relays), cameras, thermostats, smart plugs, hubs/bridges. Protocol mix: MQTT, HTTP/HTTPS, CoAP, Matter/Thread, Zigbee, Z-Wave, Bluetooth LE. |
| **Scale?** | 10M homes, 50M devices, 100M daily active users (family members). Peak: 500K concurrent device connections, 1M msg/sec telemetry ingest. |
| **Latency requirements?** | Command/control: <200ms p99 (lock/unlock, light toggle). Telemetry: <5s end-to-end for dashboard. Automation rules: <1s evaluation. |
| **Connectivity model?** | Devices connect via home hub/bridge (local) or direct cloud (Wi-Fi/cellular). Hub provides protocol translation, local automation, offline buffering. |
| **Multi-tenancy?** | Yes — each home is a tenant. Data isolation, per-home quotas, role-based access (owner, family, guest). |
| **Offline support?** | Device shadows for desired/reported state. Local hub executes rules offline; syncs on reconnect. |
| **Firmware updates?** | OTA with staged rollout, rollback, device health monitoring. |
| **Integrations?** | Alexa, Google Home, HomeKit, IFTTT, custom webhooks. |

### Scope & Assumptions
**In Scope:**
- Device provisioning & identity (certificates, JWT)
- Telemetry ingestion (time-series) at scale
- Command/control with device shadows
- Rule engine for automations (if-this-then-that)
- OTA firmware management
- User dashboards & mobile apps (real-time)
- Third-party integrations (voice assistants, webhooks)
- Multi-region deployment for latency & DR

**Out of Scope:**
- Hardware design / firmware development
- Voice assistant backend (integrate via APIs)
- Physical installation / professional monitoring
- Energy market integration (demand response)
- Device manufacturing / supply chain

### Actors / User Roles
| Role | Capabilities |
|------|--------------|
| **Home Owner** | Full control: provision devices, create automations, view history, manage users, OTA approval |
| **Family Member** | Control devices, view dashboards, receive notifications, limited automation edit |
| **Guest** | Temporary access to specific devices (e.g., smart lock code) |
| **Device / Hub** | Authenticate, send telemetry, receive commands, report state, request OTA |
| **Third-party App** | OAuth2 access to authorized devices/data (e.g., energy dashboard) |
| **Platform Operator** | Fleet monitoring, staged rollouts, incident response, capacity planning |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Device provisioning: claim code / QR code / Matter pairing, certificate issuance | P0 |
| FR2 | Device registry: metadata (type, firmware, location, capabilities), grouping by home/room | P0 |
| FR3 | Telemetry ingestion: high-throughput, ordered per device, schema validation | P0 |
| FR4 | Command/control: async commands with ack, desired state via shadows, TTL expiry | P0 |
| FR5 | Device shadows: desired/reported/versioned state, delta sync, offline queue | P0 |
| FR6 | Rule engine: event-condition-action (ECA), local (hub) + cloud evaluation, <1s latency | P0 |
| FR7 | Automation execution: trigger actions (device commands, notifications, webhooks) | P0 |
| FR8 | OTA firmware: staged rollout (canary → progressive), rollback, health checks, scheduling | P0 |
| FR9 | Real-time dashboards: WebSocket/SSE for live telemetry, device status, alerts | P0 |
| FR10 | Notifications: push (FCM/APNs), email, SMS for alerts, automation triggers | P1 |
| FR11 | Third-party integrations: Alexa/Google/HomeKit sync, IFTTT, webhook egress | P1 |
| FR12 | Access control: RBAC (owner/admin/member/guest), device-level permissions | P1 |
| FR13 | Audit logging: all control plane actions, command history, automation runs | P1 |
| FR14 | Data export / GDPR: user data download, device history, account deletion | P2 |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Availability** | Control plane (provisioning, rules, dashboards) | 99.99% (52 min/yr) |
| | Data plane (telemetry, commands, shadows) | 99.95% (4.4 hr/yr) |
| **Latency** | Command ack (cloud → device) | p99 < 200ms |
| | Telemetry ingest → dashboard | p99 < 5s |
| | Rule evaluation (cloud) | p99 < 1s |
| | Rule evaluation (local hub) | p99 < 100ms |
| **Scalability** | Concurrent device connections | 500K (burst to 1M) |
| | Telemetry ingest rate | 1M msg/sec sustained, 5M peak |
| | Rules evaluated/sec | 10M evaluations/sec |
| | Homes supported | 10M (grow to 50M) |
| **Consistency** | Device shadow desired/reported | Eventual (≤5s), read-your-writes for commands |
| | Rule engine state | Strong for safety-critical (locks, valves) |
| | Telemetry | Eventual, ordered per device |
| **Durability** | Telemetry retention (hot) | 30 days (queryable) |
| | Telemetry retention (cold) | 7 years (S3/Glacier) |
| | Shadow state | Indefinite until device deletion |
| **Security** | Device auth | X.509 certs (mutual TLS) or JWT |
| | Data encryption | TLS 1.3 in transit, AES-256 at rest |
| | PII | Minimize, encrypt, access-controlled |
| **Compliance** | GDPR, CCPA, SOC2, Matter certification | Required |

### Out of Scope
- Hardware/firmware development
- Voice assistant natural language processing
- Professional monitoring / emergency dispatch
- Energy market / utility integration
- Device manufacturing / supply chain

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Homes (tenants) | 10M | Target scale |
| Devices per home | 50 (avg) | Sensors, lights, locks, thermostats, cameras, plugs |
| Total devices | 500M | 10M × 50 |
| Active devices (online) | 50M (10%) | Many battery sensors sleep; hubs always online |
| Daily active users (family) | 100M | ~10 per home |
| Peak concurrent connections | 500K | Hubs + direct Wi-Fi devices |
| Telemetry msg/sec (avg) | 500K | 50M devices × 1 msg/100s (sensors) + cameras higher |
| Telemetry msg/sec (peak) | 5M | Morning/evening routines, motion bursts |
| Commands/sec (avg) | 50K | User actions + automations |
| Commands/sec (peak) | 500K | "Good night" scenes, peak hours |
| Rule evaluations/sec | 10M | 500K events × 20 rules/home avg |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| Telemetry write | 95% | High-volume time-series ingest |
| Telemetry read (dashboards) | 5% | Aggregated, downsampled queries |
| Shadow desired state write | 1% | Commands + automation actions |
| Shadow reported state write | 3% | Device state reports |
| Shadow read | 1% | Dashboard, rule engine |
| Rule evaluation (read) | High | Triggered by telemetry/events |

### Storage Estimation
| Data Type | Daily Growth | 30-Day Hot | 7-Year Cold | Notes |
|-----------|--------------|------------|-------------|-------|
| Raw telemetry (JSON, ~500B/msg) | 500K msg/s × 500B × 86400s = **21.6 TB/day** | 648 TB | 55 PB | Compressed ~10x in columnar |
| Downsampled telemetry (1-min rollups) | ~200 GB/day | 6 TB | 500 TB | For dashboards, trends |
| Device shadows (state docs) | 50M × 2KB = **100 GB** | 100 GB | 100 GB | Current state only |
| Device registry | 500M × 1KB = **500 GB** | 500 GB | 500 GB | Metadata, certs |
| Automation rules | 10M homes × 20 rules × 500B = **100 GB** | 100 GB | 100 GB | |
| Audit logs | 10M events/day × 1KB = **10 GB/day** | 300 GB | 25 TB | |
| Firmware images | 100 versions × 10MB = **1 GB** | 1 GB | 10 GB | Deduplicated |
| **Total (hot)** | | **~650 TB** | | TimescaleDB + Redis + DynamoDB |
| **Total (cold)** | | | **~56 PB** | S3 + Glacier |

### Bandwidth Estimation
| Direction | Avg | Peak | Notes |
|-----------|-----|------|-------|
| Ingress (telemetry + state) | 500K msg/s × 500B = **250 MB/s** | 2.5 GB/s | MQTT/HTTP ingest |
| Egress (commands + shadows + dashboards) | 100 MB/s | 1 GB/s | WebSocket, MQTT, HTTP |
| Inter-service (rule engine, shadows) | 500 MB/s | 5 GB/s | Kinesis, gRPC |
| CDN (firmware, static assets) | 10 GB/s | 100 GB/s | CloudFront |

### Key Observations Influencing Architecture
1. **Write-heavy time-series** → TimescaleDB (PostgreSQL-based) or InfluxDB for telemetry; columnar compression, continuous aggregates
2. **High connection count, low per-device throughput** → MQTT over WebSocket, connection pooling, protocol translation at edge
3. **Device shadows need low-latency reads/writes** → Redis (ElastiCache) for hot shadow state, DynamoDB for durability
4. **Rule engine must evaluate 10M rules/sec** → Stateless evaluators, event-driven (Kinesis/EventBridge), local hub execution for latency-critical
5. **Multi-region for latency & DR** → Active-active for shadows/commands, active-passive for telemetry analytics
6. **OTA firmware distribution** → S3 + CloudFront, signed URLs, staged rollout via Device Management

---

## 4. API Design

### API Endpoints

#### Device Provisioning & Registry
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/v1/homes/{homeId}/devices/claim` | Claim device via claim code / QR / Matter |
| `GET` | `/v1/homes/{homeId}/devices` | List devices (paginated, filter by type, room, status) |
| `GET` | `/v1/homes/{homeId}/devices/{deviceId}` | Get device metadata, capabilities, firmware |
| `PATCH` | `/v1/homes/{homeId}/devices/{deviceId}` | Update metadata (name, room, groups) |
| `DELETE` | `/v1/homes/{homeId}/devices/{deviceId}` | Decommission device, revoke cert |
| `POST` | `/v1/homes/{homeId}/devices/{deviceId}/certificates` | Rotate/renew device certificate |

#### Telemetry & Shadows
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/v1/homes/{homeId}/devices/{deviceId}/telemetry` | Ingest telemetry (batch supported) |
| `GET` | `/v1/homes/{homeId}/devices/{deviceId}/telemetry` | Query telemetry (time range, aggregation, downsample) |
| `GET` | `/v1/homes/{homeId}/devices/{deviceId}/shadow` | Get full shadow (desired + reported + metadata) |
| `PATCH` | `/v1/homes/{homeId}/devices/{deviceId}/shadow/desired` | Update desired state (command) |
| `GET` | `/v1/homes/{homeId}/devices/{deviceId}/shadow/delta` | Get delta since version (for device sync) |

#### Command & Control
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/v1/homes/{homeId}/devices/{deviceId}/commands` | Send command (async, returns commandId) |
| `GET` | `/v1/homes/{homeId}/commands/{commandId}` | Get command status/result |
| `POST` | `/v1/homes/{homeId}/devices/batch/commands` | Batch command (scene/group) |

#### Automations / Rules
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/v1/homes/{homeId}/automations` | Create rule (ECA: trigger, condition, action) |
| `GET` | `/v1/homes/{homeId}/automations` | List automations |
| `GET` | `/v1/homes/{homeId}/automations/{automationId}` | Get automation details |
| `PATCH` | `/v1/homes/{homeId}/automations/{automationId}` | Update automation |
| `DELETE` | `/v1/homes/{homeId}/automations/{automationId}` | Delete automation |
| `POST` | `/v1/homes/{homeId}/automations/{automationId}/test` | Dry-run evaluation |
| `GET` | `/v1/homes/{homeId}/automations/{automationId}/history` | Execution history |

#### OTA Firmware
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/v1/firmware` | Upload firmware image (multipart) |
| `GET` | `/v1/firmware` | List firmware versions |
| `POST` | `/v1/homes/{homeId}/devices/{deviceId}/ota/schedule` | Schedule OTA for device/group |
| `GET` | `/v1/homes/{homeId}/ota/rollouts/{rolloutId}` | Get rollout status |
| `POST` | `/v1/homes/{homeId}/ota/rollouts/{rolloutId}/pause` | Pause rollout |
| `POST` | `/v1/homes/{homeId}/ota/rollouts/{rolloutId}/rollback` | Rollback to previous version |

#### Real-time & Notifications
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/v1/homes/{homeId}/realtime/connect` | WebSocket upgrade for live updates |
| `POST` | `/v1/homes/{homeId}/notifications/subscriptions` | Subscribe to alerts (push, email, webhook) |
| `GET` | `/v1/homes/{homeId}/notifications` | Notification history |

### Request / Response Examples

**Claim Device**
```json
POST /v1/homes/home_abc123/devices/claim
{
  "claimCode": "SMART-LOCK-X7Y9",
  "pairingMethod": "matter",
  "deviceInfo": {
    "name": "Front Door Lock",
    "room": "entryway",
    "groups": ["security", "entry"]
  }
}
```
```json
201 Created
{
  "deviceId": "dev_lock_01hk4m...",
  "certificate": "-----BEGIN CERTIFICATE-----...",
  "privateKey": "-----BEGIN PRIVATE KEY-----...",
  "mqttEndpoint": "mqtt.iot.example.com:8883",
  "shadowTopic": "$aws/things/dev_lock_01hk4m/shadow",
  "commandTopic": "$aws/things/dev_lock_01hk4m/commands"
}
```

**Send Command (async)**
```json
POST /v1/homes/home_abc123/devices/dev_lock_01hk4m/commands
{
  "command": "lock",
  "params": {},
  "idempotencyKey": "cmd_lock_20240115_001",
  "ttlSeconds": 30,
  "priority": "high"
}
```
```json
202 Accepted
{
  "commandId": "cmd_01hk4m...",
  "status": "queued",
  "expiresAt": "2024-01-15T10:30:30Z"
}
```

**Telemetry Ingest (batch)**
```json
POST /v1/homes/home_abc123/devices/dev_sensor_01hk4m/telemetry
{
  "messages": [
    {"timestamp": "2024-01-15T10:30:00.000Z", "metrics": {"temperature": 22.5, "humidity": 45}},
    {"timestamp": "2024-01-15T10:30:10.000Z", "metrics": {"temperature": 22.6, "humidity": 44}}
  ]
}
```
```json
202 Accepted
{
  "accepted": 2,
  "rejected": 0
}
```

**Create Automation**
```json
POST /v1/homes/home_abc123/automations
{
  "name": "Evening Lights",
  "enabled": true,
  "trigger": {
    "type": "schedule",
    "cron": "0 18 * * *",
    "timezone": "America/Los_Angeles"
  },
  "condition": {
    "type": "and",
    "clauses": [
      {"device": "dev_sensor_01hk4m", "metric": "illuminance", "op": "<", "value": 100},
      {"device": "dev_lock_01hk4m", "state": "locked", "op": "==", "value": true}
    ]
  },
  "actions": [
    {"type": "command", "device": "dev_light_01hk4m", "command": "turn_on", "params": {"brightness": 80}},
    {"type": "notification", "template": "evening_lights_on", "channels": ["push"]}
  ]
}
```

### Authentication / Authorization
- **Devices**: Mutual TLS (X.509 certs) or JWT signed by platform CA. Certificate per device, rotated every 90 days.
- **Users**: OAuth2 / OIDC via Cognito / Auth0. Access tokens with `home_id` claim, scopes: `devices:read`, `devices:control`, `automations:write`, `firmware:manage`.
- **Third-party apps**: OAuth2 client credentials, granular device/home scopes, rate limited.
- **API Gateway**: Validates JWT, enforces scopes, maps to internal service identities.

### Pagination / Filtering
- List endpoints: `?limit=50&nextToken=...&filter[type]=sensor&filter[room]=bedroom&sort=-lastSeen`
- Telemetry queries: `?start=2024-01-01T00:00:00Z&end=2024-01-15T00:00:00Z&interval=1m&aggregation=avg,min,max`

### Idempotency
- **Commands**: Client-generated `idempotencyKey` (UUID). Server stores key → commandId mapping in Redis (TTL 24h). Duplicate key returns original commandId.
- **Automation creation**: Client-generated key prevents duplicate rules.
- **OTA scheduling**: Idempotent per device+firmware version.
- **Telemetry**: Device-side sequence numbers; server deduplicates per device+seq.

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| `400` | Invalid payload, schema validation failed | No |
| `401` | Invalid/expired token, cert revoked | No (re-auth) |
| `403` | Insufficient scope, device not in home | No |
| `404` | Device/home/automation not found | No |
| `409` | Device already claimed, shadow version conflict | No |
| `429` | Rate limit exceeded (per home/device/user) | Yes (backoff) |
| `500` | Internal error | Yes |
| `503` | Service unavailable (circuit open) | Yes |
| `504` | Command timeout (device unresponsive) | Yes (retry with same idempotencyKey) |

---

## 5. Data Model & Database Design

### Core Entities & Relationships
```
Home (1) ──────< Device (N)
Home (1) ──────< Automation (N)
Home (1) ──────< User (N)  [via HomeMember]
Device (1) ──────< Telemetry (N)  [time-series]
Device (1) ───── Shadow (1)  [current state]
Device (1) ──────< Command (N)
Automation (1) ──────< AutomationExecution (N)
Firmware (1) ──────< OTA_Rollout (N)
OTA_Rollout (1) ──────< DeviceOTAStatus (N)
```

### Database Selection & Justification

| Data Type | Primary Store | Rationale |
|-----------|---------------|-----------|
| **Telemetry (time-series)** | **TimescaleDB** (Aurora PostgreSQL compatible) | Native time-series hypertables, continuous aggregates, compression (90%+), SQL queries, PostgreSQL ecosystem. Better than InfluxDB for relational joins (device metadata), multi-tenant RLS. |
| **Device Shadows (current state)** | **ElastiCache Redis** (hot) + **DynamoDB** (durable) | Redis: sub-ms reads/writes for desired/reported state, pub/sub for delta sync. DynamoDB: durable backup, TTL for expired shadows, global tables for multi-region. |
| **Device Registry & Metadata** | **Aurora PostgreSQL** (Aurora Global DB) | Relational: homes, devices, users, groups, certs. ACID for provisioning, foreign keys, RLS for multi-tenancy. Global DB for multi-region reads. |
| **Automations & Rules** | **Aurora PostgreSQL** | Complex queries (list by home, filter by trigger type), transactions for create/update, JSONB for flexible condition/action schema. |
| **Command History & Audit Logs** | **DynamoDB** | High write volume, partition by homeId, TTL for retention, sparse indexes for query by device/status. |
| **Telemetry Cold Storage** | **S3 (Parquet) + Athena / Redshift Spectrum** | Cost-effective, columnar, partition by homeId/date, queryable for analytics. |
| **Firmware Images** | **S3 + CloudFront** | Large blobs, signed URLs, versioning, global CDN. |
| **Real-time Subscriptions** | **API Gateway WebSocket + AppSync / IoT Core MQTT** | Managed WebSocket connections, fan-out via EventBridge/Kinesis. |

### Schema Design

#### Aurora PostgreSQL (Device Registry, Homes, Users, Automations)
```sql
-- Homes (tenants)
CREATE TABLE homes (
    home_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    timezone VARCHAR(50) NOT NULL DEFAULT 'UTC',
    location GEOGRAPHY(POINT),  -- for geo-aware rules
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    settings JSONB NOT NULL DEFAULT '{}',
    deleted_at TIMESTAMPTZ
);

-- Home members (RBAC)
CREATE TABLE home_members (
    home_id UUID REFERENCES homes(home_id) ON DELETE CASCADE,
    user_id UUID NOT NULL,  -- references external auth user
    role VARCHAR(20) NOT NULL CHECK (role IN ('owner','admin','member','guest')),
    permissions JSONB NOT NULL DEFAULT '{}',  -- device-level overrides
    invited_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    accepted_at TIMESTAMPTZ,
    PRIMARY KEY (home_id, user_id)
);

-- Devices
CREATE TABLE devices (
    device_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    home_id UUID NOT NULL REFERENCES homes(home_id) ON DELETE CASCADE,
    device_type VARCHAR(50) NOT NULL,  -- 'lock', 'thermostat', 'sensor', 'camera', 'plug', 'hub'
    manufacturer VARCHAR(100),
    model VARCHAR(100),
    firmware_version VARCHAR(50),
    hardware_version VARCHAR(50),
    name VARCHAR(255),
    room VARCHAR(100),
    groups TEXT[],  -- ['security', 'lighting', 'climate']
    capabilities JSONB NOT NULL DEFAULT '{}',  -- {'lock': true, 'battery': true, 'matter': true}
    protocol VARCHAR(20) NOT NULL,  -- 'mqtt', 'http', 'matter', 'zigbee', 'zwave', 'ble'
    connection_status VARCHAR(20) NOT NULL DEFAULT 'offline',  -- 'online', 'offline', 'provisioning'
    last_seen_at TIMESTAMPTZ,
    provisioned_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    certificate_arn VARCHAR(500),  -- ACM/Secrets Manager ARN
    shadow_version BIGINT NOT NULL DEFAULT 0,
    metadata JSONB NOT NULL DEFAULT '{}',
    deleted_at TIMESTAMPTZ,
    CONSTRAINT unique_home_device_name UNIQUE (home_id, name) WHERE deleted_at IS NULL
);

-- Indexes
CREATE INDEX idx_devices_home_id ON devices(home_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_devices_home_type ON devices(home_id, device_type) WHERE deleted_at IS NULL;
CREATE INDEX idx_devices_connection ON devices(connection_status, last_seen_at) WHERE connection_status = 'online';

-- Automations
CREATE TABLE automations (
    automation_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    home_id UUID NOT NULL REFERENCES homes(home_id) ON DELETE CASCADE,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    enabled BOOLEAN NOT NULL DEFAULT true,
    trigger JSONB NOT NULL,  -- {type: 'schedule'|'device_event'|'webhook', ...}
    condition JSONB,  -- optional, JSONLogic or CEL expression
    actions JSONB NOT NULL,  -- array of {type, device_id?, command, params, notification}
    execution_mode VARCHAR(20) NOT NULL DEFAULT 'cloud',  -- 'cloud', 'local', 'hybrid'
    created_by UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_executed_at TIMESTAMPTZ,
    execution_count BIGINT NOT NULL DEFAULT 0
);

CREATE INDEX idx_automations_home_enabled ON automations(home_id, enabled) WHERE enabled;

-- Automation executions (audit)
CREATE TABLE automation_executions (
    execution_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    automation_id UUID NOT NULL REFERENCES automations(automation_id) ON DELETE CASCADE,
    home_id UUID NOT NULL,
    trigger_event JSONB NOT NULL,
    condition_result BOOLEAN,
    actions_taken JSONB NOT NULL,
    status VARCHAR(20) NOT NULL,  -- 'success', 'partial', 'failed'
    error_message TEXT,
    started_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at TIMESTAMPTZ
) PARTITION BY RANGE (started_at);

-- Commands
CREATE TABLE commands (
    command_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    home_id UUID NOT NULL,
    device_id UUID NOT NULL,
    idempotency_key VARCHAR(255) NOT NULL,
    command VARCHAR(100) NOT NULL,
    params JSONB NOT NULL DEFAULT '{}',
    priority VARCHAR(10) NOT NULL DEFAULT 'normal',  -- 'low', 'normal', 'high', 'critical'
    ttl_seconds INT NOT NULL DEFAULT 30,
    status VARCHAR(20) NOT NULL DEFAULT 'queued',  -- 'queued', 'sent', 'acked', 'failed', 'expired'
    result JSONB,
    error_code VARCHAR(50),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    sent_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    UNIQUE (home_id, idempotency_key)
);

CREATE INDEX idx_commands_device_status ON commands(device_id, status) WHERE status IN ('queued','sent');
```

#### TimescaleDB (Telemetry)
```sql
-- Raw telemetry hypertable
CREATE TABLE telemetry_raw (
    time TIMESTAMPTZ NOT NULL,
    home_id UUID NOT NULL,
    device_id UUID NOT NULL,
    device_type VARCHAR(50) NOT NULL,
    metrics JSONB NOT NULL,  -- {"temperature": 22.5, "humidity": 45, "battery": 85}
    metadata JSONB NOT NULL DEFAULT '{}',  -- seq_num, qos, gateway_id
    seq_num BIGINT  -- device-side sequence for deduplication
);

SELECT create_hypertable('telemetry_raw', 'time', 
    chunk_time_interval => INTERVAL '1 day',
    if_not_exists => TRUE
);

-- Partition by home_id for multi-tenancy
SELECT add_dimension('telemetry_raw', 'home_id', number_partitions => 100);

-- Compression policy (after 7 days)
ALTER TABLE telemetry_raw SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'device_id, device_type'
);
SELECT add_compression_policy('telemetry_raw', INTERVAL '7 days');

-- Continuous aggregates for dashboards
CREATE MATERIALIZED VIEW telemetry_1min
WITH (timescaledb.continuous) AS
SELECT 
    time_bucket('1 minute', time) AS bucket,
    home_id,
    device_id,
    device_type,
    COUNT(*) as sample_count,
    AVG((metrics->>'temperature')::numeric) as temp_avg,
    MIN((metrics->>'temperature')::numeric) as temp_min,
    MAX((metrics->>'temperature')::numeric) as temp_max,
    AVG((metrics->>'humidity')::numeric) as hum_avg,
    -- approx percentiles for latency
    approx_percentile(0.5, (metrics->>'temperature')::numeric) as temp_p50,
    approx_percentile(0.95, (metrics->>'temperature')::numeric) as temp_p95,
    approx_percentile(0.99, (metrics->>'temperature')::numeric) as temp_p99
FROM telemetry_raw
GROUP BY bucket, home_id, device_id, device_type
WITH NO DATA;

SELECT add_continuous_aggregate_policy('telemetry_1min',
    start_offset => INTERVAL '2 minutes',
    end_offset => INTERVAL '1 minute',
    schedule_interval => INTERVAL '1 minute');

-- Retention: raw 30 days, 1-min 2 years, 1-hour 7 years
SELECT add_retention_policy('telemetry_raw', INTERVAL '30 days');
SELECT add_retention_policy('telemetry_1min', INTERVAL '2 years');
```

#### DynamoDB (Shadows, Commands, OTA Status)
```json
// Device Shadow Table
{
  "TableName": "DeviceShadows",
  "KeySchema": [
    {"AttributeName": "deviceId", "KeyType": "HASH"}
  ],
  "AttributeDefinitions": [
    {"AttributeName": "deviceId", "AttributeType": "S"},
    {"AttributeName": "homeId", "AttributeType": "S"}
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "HomeIdIndex",
      "KeySchema": [{"AttributeName": "homeId", "KeyType": "HASH"}],
      "Projection": {"ProjectionType": "ALL"}
    }
  ],
  "BillingMode": "PAY_PER_REQUEST",
  "TTLSpecification": {"AttributeName": "ttl", "Enabled": true}
}

// Item structure
{
  "deviceId": "dev_lock_01hk4m...",
  "homeId": "home_abc123",
  "desired": {"state": "locked", "brightness": null},
  "reported": {"state": "locked", "battery": 85, "firmware": "2.1.0"},
  "delta": {"state": "locked"},
  "version": 142,
  "timestamp": 1705312200,
  "clientToken": "cmd_01hk4m...",
  "metadata": {"desired": {"state": {"timestamp": 1705312200}}, "reported": {"state": {"timestamp": 1705312195}}},
  "ttl": 1707904200  // 30 days from last update
}
```

```json
// OTA Rollout Table
{
  "TableName": "OTARollouts",
  "KeySchema": [
    {"AttributeName": "rolloutId", "KeyType": "HASH"}
  ],
  "AttributeDefinitions": [
    {"AttributeName": "rolloutId", "AttributeType": "S"},
    {"AttributeName": "firmwareId", "AttributeType": "S"},
    {"AttributeName": "status", "AttributeType": "S"}
  ],
  "GlobalSecondaryIndexes": [
    {"IndexName": "FirmwareStatusIndex", "KeySchema": [{"AttributeName": "firmwareId", "KeyType": "HASH"}, {"AttributeName": "status", "KeyType": "RANGE"}], "Projection": {"ProjectionType": "ALL"}}
  ]
}
```

#### Redis (ElastiCache) - Hot Shadow Cache & Pub/Sub
```
# Shadow cache (TTL 1 hour, write-through to DynamoDB)
SHADOW:{deviceId} -> Hash {desired, reported, version, timestamp}
# Pub/Sub for real-time delta sync
PUBLISH shadow:delta:{deviceId} '{"version": 142, "desired": {"state": "unlocked"}}'
# Device connection tracking
CONN:{deviceId} -> {gatewayId, connectedAt, protocol}
# Rate limiting per device/home
RATELIMIT:{homeId}:commands -> token bucket
RATELIMIT:{deviceId}:telemetry -> leaky bucket
```

### Partitioning / Sharding Strategy

| Table | Partition Key | Strategy |
|-------|---------------|----------|
| `telemetry_raw` (TimescaleDB) | `time` (1-day chunks) + `home_id` (100 space partitions) | Native hypertable partitioning; enables partition pruning by time and tenant |
| `devices` (Aurora) | `home_id` (clustered index) | All queries scoped to home; RLS enforces isolation |
| `automations` (Aurora) | `home_id` | Same |
| `commands` (Aurora) | `home_id` + `device_id` (composite) | Partition by home for multi-tenancy |
| `DeviceShadows` (DynamoDB) | `deviceId` (PK) | Uniform distribution; GSI on `homeId` for home-scoped queries |
| `OTARollouts` (DynamoDB) | `rolloutId` | Uniform; GSI on `firmwareId+status` |
| `automation_executions` (Aurora) | `started_at` (range partitioning, monthly) | Time-series audit log |

### Data Lifecycle
| Data | Hot Retention | Cold Retention | Archival |
|------|---------------|----------------|----------|
| Raw telemetry | 30 days (TimescaleDB) | 7 years (S3 Parquet) | Continuous aggregate → S3 via Lambda |
| 1-min aggregates | 2 years (TimescaleDB) | 7 years (S3) | Tiered storage |
| Device shadows | Indefinite (DynamoDB + Redis) | N/A | Deleted on device decommission |
| Commands | 90 days (Aurora) | 7 years (S3) | Partition by month |
| Automation executions | 1 year (Aurora) | 7 years (S3) | Partition by month |
| Audit logs | 1 year (DynamoDB TTL) | 7 years (S3) | Firehose → S3 |
| Firmware images | Current + 2 previous (S3) | Indefinite (S3 Glacier) | Versioned, signed URLs |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph ClientLayer[Client Layer]
        MobileApp[Mobile App\n(iOS/Android)]
        WebDashboard[Web Dashboard]
        VoiceAssistants[Voice Assistants\nAlexa/Google/HomeKit]
        ThirdPartyApps[3rd Party Apps\nIFTTT/Webhooks]
    end

    subgraph EdgeLayer[Edge / Home Layer]
        Hub[Smart Home Hub\n(Bridge/Gateway)]
        Devices[Devices\n(Sensors, Actuators, Cameras)]
        LocalRules[Local Rule Engine\n(Offline Automation)]
    end

    subgraph NetworkLayer[Network & Ingress]
        DNS[DNS / Route 53]
        CDN[CDN / CloudFront]
        LB[Load Balancer\nALB/NLB]
        APIGW[API Gateway\nREST + WebSocket]
        IoTCore[IoT Core / MQTT Broker]
    end

    subgraph ControlPlane[Control Plane Services]
        Provisioning[Device Provisioning\nService]
        Registry[Device Registry\nService]
        ShadowSvc[Device Shadow\nService]
        RuleEngine[Rule Engine\n(Cloud Evaluation)]
        AutomationSvc[Automation\nExecution Service]
        CommandSvc[Command &\nControl Service]
        OTASvc[OTA Firmware\nManagement]
        NotificationSvc[Notification\nService]
        AuthZ[AuthZ / RBAC\nService]
    end

    subgraph DataPlane[Data Plane Services]
        TelemetryIngest[Telemetry\nIngestion Pipeline]
        TimeSeriesDB[(Time-Series DB\nTimescaleDB)]
        ShadowCache[(Redis Cache\n+ DynamoDB)]
        RegistryDB[(Aurora\nPostgreSQL)]
        CommandDB[(DynamoDB /\nAurora)]
        ObjectStore[(S3\nFirmware, Cold Data)]
        SearchIdx[(OpenSearch\nLogs, Audit)]
    end

    subgraph AsyncLayer[Async / Event Layer]
        EventBus[Event Bus\nEventBridge / Kafka]
        Kinesis[Kinesis Data\nStreams]
        SQS[SQS Queues\nCommands, OTA, Notifications]
        DLQ[Dead Letter\nQueues]
    end

    subgraph Observability[Observability]
        Metrics[Metrics\nCloudWatch / Prometheus]
        Logs[Centralized\nLogging]
        Traces[Distributed\nTracing X-Ray]
        Alerts[Alerting\nPagerDuty / OpsGenie]
    end

    %% Connections
    MobileApp --> DNS
    WebDashboard --> DNS
    VoiceAssistants --> DNS
    ThirdPartyApps --> DNS
    
    DNS --> CDN
    CDN --> LB
    LB --> APIGW
    LB --> IoTCore
    
    Hub --> IoTCore
    Hub --> LocalRules
    Devices --> Hub
    Devices -.->|Direct Wi-Fi/Cellular| IoTCore
    
    APIGW --> Provisioning
    APIGW --> Registry
    APIGW --> ShadowSvc
    APIGW --> RuleEngine
    APIGW --> AutomationSvc
    APIGW --> CommandSvc
    APIGW --> OTASvc
    APIGW --> NotificationSvc
    APIGW --> AuthZ
    
    IoTCore --> TelemetryIngest
    IoTCore --> ShadowSvc
    IoTCore --> CommandSvc
    
    Provisioning --> RegistryDB
    Registry --> RegistryDB
    ShadowSvc --> ShadowCache
    ShadowSvc --> EventBus
    RuleEngine --> Kinesis
    RuleEngine --> ShadowCache
    RuleEngine --> RegistryDB
    AutomationSvc --> EventBus
    AutomationSvc --> CommandSvc
    AutomationSvc --> NotificationSvc
    CommandSvc --> IoTCore
    CommandSvc --> CommandDB
    CommandSvc --> ShadowCache
    OTASvc --> ObjectStore
    OTASvc --> EventBus
    OTASvc --> IoTCore
    NotificationSvc --> EventBus
    NotificationSvc --> SQS
    
    TelemetryIngest --> Kinesis
    Kinesis --> TimeSeriesDB
    Kinesis --> RuleEngine
    Kinesis --> EventBus
    Kinesis --> ObjectStore
    
    EventBus --> RuleEngine
    EventBus --> AutomationSvc
    EventBus --> NotificationSvc
    EventBus --> SearchIdx
    
    %% Observability
    ControlPlane --> Metrics
    ControlPlane --> Logs
    ControlPlane --> Traces
    DataPlane --> Metrics
    DataPlane --> Logs
    DataPlane --> Traces
    AsyncLayer --> Metrics
    AsyncLayer --> Logs
    Metrics --> Alerts
    Logs --> Alerts
    Traces --> Alerts
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph ClientLayer[Client Layer]
        MobileApp[Mobile App\n(iOS/Android)]
        WebDashboard[Web Dashboard\n(React/Amplify)]
        VoiceAssistants[Voice Assistants\nAlexa/Google/HomeKit]
        ThirdPartyApps[3rd Party Apps\nIFTTT/Webhooks]
    end

    subgraph EdgeLayer[Edge / Home Layer]
        Greengrass[AWS IoT Greengrass\nv2 Core]
        LocalDevices[Local Devices\n(Matter/Thread/Zigbee/BLE)]
        LocalShadow[Local Shadow\nManager]
        LocalRules[Local Rule Engine\n(Offline-first)]
    end

    subgraph NetworkLayer[AWS Network & Ingress]
        Route53[Route 53\nDNS + Health Checks]
        CloudFront[CloudFront CDN\n+ WAF + Shield]
        ALB[Application Load Balancer\nMulti-AZ]
        NLB[Network Load Balancer\nTLS Passthrough]
        APIGW[API Gateway\nREST + WebSocket + Custom Domain]
        IoTCore[AWS IoT Core\nMQTT/HTTPS/LoRaWAN]
        DeviceDefender[AWS IoT Device\nDefender / Audit]
    end

    subgraph ControlPlane[AWS Control Plane Services]
        ProvisioningLambda[Lambda:\nDevice Provisioning]
        RegistryLambda[Lambda:\nDevice Registry CRUD]
        ShadowLambda[Lambda:\nShadow Sync/Delta]
        RuleEngineLambda[Lambda:\nRule Evaluation]
        AutomationLambda[Lambda:\nAutomation Execution]
        CommandLambda[Lambda:\nCommand Dispatch]
        OTALambda[Lambda:\nOTA Orchestration]
        NotificationLambda[Lambda:\nNotification Fan-out]
        AuthZLambda[Lambda:\nAuthZ / RBAC]
        GreengrassDeploy[Greengrass\nDeployments]
    end

    subgraph DataPlane[AWS Data Plane]
        Kinesis[Kinesis Data Streams\nTelemetry + Events]
        KinesisFirehose[Kinesis Data Firehose\n→ S3 / OpenSearch]
        Timestream[Amazon Timestream\nTime-Series DB]
        ElastiCache[ElastiCache Redis\nCluster Mode\n(Shadow Cache + Pub/Sub)]
        DynamoDB[DynamoDB\n(Shadows, Commands, OTA, Rate Limits)]
        Aurora[Aurora PostgreSQL\nGlobal DB\n(Registry, Automations, Users)]
        S3[S3\nFirmware, Cold Telemetry,\nBackups, Athena Tables]
        OpenSearch[Amazon OpenSearch\nLogs, Audit, Full-text Search]
        SecretsMgr[AWS Secrets Manager\nDevice Certs, Keys]
        ACM[ACM\nTLS Certs for Custom Domains]
    end

    subgraph AsyncLayer[AWS Async / Event Layer]
        EventBridge[EventBridge\nEvent Bus + Rules]
        SQS[SQS\nStandard + FIFO Queues]
        SNS[SNS\nTopics for Fan-out]
        StepFunctions[Step Functions\nOTA Rollout Workflows]
        DLQ[SQS DLQ\nPoison Messages]
    end

    subgraph Observability[AWS Observability]
        CloudWatch[CloudWatch\nMetrics + Logs + Alarms]
        XRay[X-Ray\nDistributed Tracing]
        CloudWatchRUM[CloudWatch RUM\nReal User Monitoring]
        ManagedGrafana[Amazon Managed\nGrafana]
        HealthLake[AWS HealthLake\nDevice Health Analytics]
    end

    subgraph Security[AWS Security]
        IAM[IAM\nRoles + Policies]
        Cognito[Cognito\nUser Pools + Identity Pools]
        KMS[KMS\nEnvelope Encryption]
        WAF[WAF\nRate Limiting, IP Reputation]
        Shield[AWS Shield\nDDoS Protection]
        Config[AWS Config\nCompliance]
        GuardDuty[GuardDuty\nThreat Detection]
    end

    %% Connections
    MobileApp --> Route53
    WebDashboard --> Route53
    VoiceAssistants --> Route53
    ThirdPartyApps --> Route53
    
    Route53 --> CloudFront
    CloudFront --> ALB
    CloudFront --> APIGW
    ALB --> APIGW
    NLB --> IoTCore
    
    Greengrass --> IoTCore
    Greengrass --> LocalShadow
    Greengrass --> LocalRules
    LocalDevices --> Greengrass
    LocalDevices -.->|Direct| IoTCore
    
    APIGW --> ProvisioningLambda
    APIGW --> RegistryLambda
    APIGW --> ShadowLambda
    APIGW --> RuleEngineLambda
    APIGW --> AutomationLambda
    APIGW --> CommandLambda
    APIGW --> OTALambda
    APIGW --> NotificationLambda
    APIGW --> AuthZLambda
    
    IoTCore --> Kinesis
    IoTCore --> ShadowLambda
    IoTCore --> CommandLambda
    IoTCore --> EventBridge
    IoTCore --> DeviceDefender
    
    ProvisioningLambda --> Aurora
    ProvisioningLambda --> SecretsMgr
    ProvisioningLambda --> IoTCore
    RegistryLambda --> Aurora
    ShadowLambda --> ElastiCache
    ShadowLambda --> DynamoDB
    ShadowLambda --> EventBridge
    RuleEngineLambda --> Kinesis
    RuleEngineLambda --> ElastiCache
    RuleEngineLambda --> Aurora
    AutomationLambda --> EventBridge
    AutomationLambda --> CommandLambda
    AutomationLambda --> NotificationLambda
    CommandLambda --> IoTCore
    CommandLambda --> DynamoDB
    CommandLambda --> ElastiCache
    OTALambda --> S3
    OTALambda --> EventBridge
    OTALambda --> IoTCore
    OTALambda --> StepFunctions
    NotificationLambda --> EventBridge
    NotificationLambda --> SNS
    NotificationLambda --> SQS
    
    Kinesis --> Timestream
    Kinesis --> RuleEngineLambda
    Kinesis --> EventBridge
    Kinesis --> KinesisFirehose
    KinesisFirehose --> S3
    KinesisFirehose --> OpenSearch
    
    EventBridge --> RuleEngineLambda
    EventBridge --> AutomationLambda
    EventBridge --> NotificationLambda
    EventBridge --> OpenSearch
    EventBridge --> StepFunctions
    
    SQS --> CommandLambda
    SQS --> OTALambda
    SQS --> NotificationLambda
    SQS --> DLQ
    
    StepFunctions --> OTALambda
    StepFunctions --> IoTCore
    StepFunctions --> SNS
    
    GreengrassDeploy --> Greengrass
    GreengrassDeploy --> S3
    
    %% Observability
    ControlPlane --> CloudWatch
    ControlPlane --> XRay
    DataPlane --> CloudWatch
    DataPlane --> XRay
    AsyncLayer --> CloudWatch
    AsyncLayer --> XRay
    CloudWatch --> ManagedGrafana
    CloudWatch --> CloudWatchRUM
    XRay --> ManagedGrafana
    CloudWatch --> SNS
    SNS --> Alerts[PagerDuty / OpsGenie / Slack]
    
    %% Security
    AllServices[All Services] --> IAM
    AllServices --> KMS
    APIGW --> Cognito
    APIGW --> WAF
    CloudFront --> WAF
    CloudFront --> Shield
    IoTCore --> DeviceDefender
    IoTCore --> Config
    AllServices --> GuardDuty
```

### Component Responsibilities

| Component | Responsibility | AWS Service | Scaling |
|-----------|---------------|-------------|---------|
| **Device Provisioning** | Claim codes, certificate issuance, thing registration, group assignment | Lambda + IoT Core + Secrets Manager | Lambda concurrency (10K), IoT Core managed |
| **Device Registry** | CRUD for device metadata, search, grouping, firmware tracking | Aurora Global DB + Lambda | Aurora read replicas, Lambda |
| **Device Shadow** | Desired/reported state, versioning, delta sync, offline queue, TTL | ElastiCache Redis + DynamoDB + Lambda | Redis cluster (sharded), DynamoDB on-demand |
| **Telemetry Ingestion** | High-throughput ingest, schema validation, enrichment, routing | IoT Core → Kinesis Data Streams | Kinesis shards (1 MB/s in/shard), enhanced fan-out |
| **Rule Engine** | Event-condition-action evaluation, cloud + local hybrid, <1s latency | Lambda (event-driven) + Kinesis + Redis | Lambda concurrency, provisioned concurrency for latency-critical |
| **Automation Execution** | Trigger actions (commands, notifications, webhooks), history, idempotency | Lambda + EventBridge + Step Functions | Lambda, EventBridge managed |
| **Command & Control** | Async command dispatch, ack/timeout, priority lanes, idempotency | Lambda + IoT Core + DynamoDB + Redis | Lambda, IoT Core managed |
| **OTA Firmware** | Staged rollout (canary → progressive), health checks, rollback, scheduling | Step Functions + Lambda + IoT Core + S3 + CloudFront | Step Functions (10K parallel), S3/CloudFront global |
| **Notifications** | Push (FCM/APNs), email (SES), SMS (SNS), webhooks, preferences | Lambda + SNS + SQS + Pinpoint/SES | Lambda, SNS managed |
| **AuthZ/RBAC** | Home-scoped permissions, device-level grants, token validation | Lambda + Cognito + IAM | Lambda, Cognito managed |
| **Time-Series Storage** | Raw telemetry, continuous aggregates, retention, SQL queries | Amazon Timestream (or TimescaleDB on Aurora) | Timestream auto-scales, magnetic/memory stores |
| **Cold Storage/Analytics** | Parquet in S3, Athena/Redshift Spectrum queries | S3 + Kinesis Firehose + Athena | S3 infinite, Firehose auto-scales |
| **Real-time Dashboards** | WebSocket connections, live telemetry, device status | API Gateway WebSocket + AppSync / IoT Core MQTT | API Gateway (10K conn/region), AppSync managed |

### Communication Patterns

| Interaction | Pattern | Protocol | Justification |
|-------------|---------|----------|---------------|
| Device → Cloud (telemetry) | Async, fire-and-forget | MQTT (QoS 1) / HTTPS | High volume, device-initiated, intermittent connectivity |
| Device → Cloud (state report) | Async, acknowledged | MQTT (QoS 1) | Shadow sync, durability |
| Cloud → Device (command) | Async with ack/timeout | MQTT (QoS 1) + shadow desired | Device may be offline, shadow queues desired state |
| Cloud → Device (OTA) | Async, long-running | MQTT + HTTPS (signed URLs) | Large payloads, resume support |
| User → Cloud (API) | Sync request/response | HTTPS (REST) + WebSocket | Standard, cacheable, real-time updates via WS |
| Cloud → User (real-time) | Server push | WebSocket / SSE / MQTT over WS | Low latency, bidirectional |
| Service → Service (events) | Event-driven, pub/sub | EventBridge / Kinesis | Decoupled, replayable, ordered per partition |
| Service → Service (RPC) | Sync gRPC | gRPC (internal) | Low latency, contract-first, streaming |
| Rule Engine → Actions | Async fan-out | EventBridge → Lambda/SQS/SNS | Independent scaling, retry/DLQ |

### Request / Data Flows

#### Flow 1: Device Provisioning (Claim Code)
```
1. User scans QR/enters claim code in mobile app
2. Mobile app → API Gateway → Provisioning Lambda
3. Provisioning Lambda:
   a. Validates claim code (DynamoDB claim_codes table)
   b. Creates IoT Core Thing + Thing Group (home_id)
   c. Generates X.509 cert/key (ACM Private CA or Secrets Manager)
   d. Creates device record in Aurora (home_id, device_type, cert_arn)
   e. Creates shadow entry in DynamoDB + Redis (empty desired/reported)
   f. Publishes "device.provisioned" event to EventBridge
4. Returns cert, private key, MQTT endpoint, shadow topic to app
5. App delivers credentials to device (BLE/SoftAP/Thread)
6. Device connects to IoT Core with cert → IoT Core validates → "device.connected" event
```

#### Flow 2: Telemetry Ingestion → Dashboard
```
1. Device publishes telemetry to IoT Core topic: `dt/{homeId}/{deviceId}/telemetry`
2. IoT Core rule → Kinesis Data Stream (partition key: homeId)
3. Kinesis → Timestream (via Lambda or native integration)
4. Kinesis → Kinesis Firehose → S3 (Parquet, partitioned by homeId/date)
5. Kinesis → Rule Engine Lambda (for automation triggers)
6. Dashboard WebSocket (API Gateway) subscribes to homeId channel
7. Rule Engine / Aggregator Lambda publishes updates to AppSync / API Gateway WS
8. Dashboard receives live updates (<5s end-to-end)
```

#### Flow 3: Command & Control (Lock Door)
```
1. User taps "Lock" in app → API Gateway → Command Lambda
2. Command Lambda:
   a. Validates authZ (home member, device:control scope)
   b. Checks idempotency key (Redis SETNX, TTL 24h)
   c. Creates command record in DynamoDB (status=queued)
   d. Updates shadow desired state in Redis + DynamoDB (version++)
   e. Publishes to IoT Core topic: `$aws/things/{thingName}/shadow/update/desired`
   f. Returns commandId (202 Accepted)
3. Device (online) receives shadow delta via MQTT subscription
4. Device executes lock → publishes reported state to `$aws/things/{thingName}/shadow/update`
5. IoT Core → Shadow Lambda → updates Redis/DynamoDB reported state, version++
6. Shadow Lambda publishes "shadow.updated" to EventBridge
7. Command Lambda (polling or EventBridge) marks command acked/completed
8. Dashboard receives real-time update via WebSocket
```

#### Flow 4: Automation Execution (Motion → Light On)
```
1. Motion sensor publishes event to IoT Core → Kinesis
2. Rule Engine Lambda consumes from Kinesis (enhanced fan-out)
3. Rule Engine evaluates rules for homeId (cached in Redis)
4. Matching rule found: condition=true (motion + dark + armed)
5. Rule Engine publishes "automation.triggered" to EventBridge (with ruleId, triggerEvent)
6. Automation Lambda consumes EventBridge event
6. Automation Lambda:
   a. Creates execution record in Aurora (status=running)
   b. For each action:
      - Device command → Command Lambda (async)
      - Notification → Notification Lambda
      - Webhook → HTTP call with retry
   c. Updates execution record (status=success/partial/failed)
7. EventBridge → OpenSearch (audit log)
8. Dashboard receives execution event via WebSocket
```

#### Flow 5: OTA Firmware Rollout
```
1. Operator uploads firmware to S3 (multipart) → API Gateway → OTA Lambda
2. OTA Lambda: validates signature, creates firmware record, creates rollout in DynamoDB
3. Operator starts rollout via API → Step Functions workflow
4. Step Functions:
   a. Canary phase: select 1% devices (by group/region), create OTA jobs in IoT Core
   b. Wait for health metrics (CloudWatch/HealthLake): success rate > 99%, no critical errors
   c. Progressive phases: 5% → 25% → 100% (configurable steps, bake time)
   d. Each phase: Lambda creates IoT Core OTA jobs, monitors Device Defender metrics
   e. On failure: pause, alert, rollback option (create new rollout with previous version)
4. Devices receive OTA notify via MQTT → download from CloudFront (signed URL) → install → report status
5. Status updates → IoT Core → EventBridge → Step Functions / DynamoDB
6. Rollout complete → notification to operator
```

### Technology Choices Justification

| Decision | Choice | Alternatives Considered | Rationale |
|----------|--------|------------------------|-----------|
| **MQTT Broker** | AWS IoT Core | Self-managed EMQX/Mosquitto on EKS, Azure IoT Hub | Managed, scales to millions, device shadows built-in, Device Defender, LoRaWAN, Matter support |
| **Time-Series DB** | Amazon Timestream | TimescaleDB on Aurora, InfluxDB Cloud | Serverless, auto-tiering (memory/magnetic), built-in interpolation/aggregation, SQL-compatible |
| **Shadow Cache** | ElastiCache Redis Cluster | DynamoDB DAX, In-memory in Lambda | Sub-ms latency, pub/sub for delta sync, cluster mode for horizontal scale |
| **Shadow Durability** | DynamoDB | Aurora, Cassandra | Single-digit ms, on-demand scaling, TTL, Global Tables for multi-region |
| **Relational Data** | Aurora PostgreSQL Global DB | RDS Multi-AZ, Spanner (GCP) | PostgreSQL compatibility, read replicas, Global DB for cross-region reads, RLS |
| **Event Bus** | EventBridge | Kafka (MSK), SNS+SQS | Schema registry, rules/routing, 200+ AWS service integrations, archive/replay |
| **Stream Processing** | Kinesis Data Streams | MSK, Flink (KDA) | Native IoT Core integration, enhanced fan-out, Lambda triggers, Firehose sink |
| **OTA Orchestration** | Step Functions | Custom state machine, Airflow | Visual workflow, built-in retries/wait/catch, 1-year max execution, service integrations |
| **Real-time Push** | API Gateway WebSocket + AppSync | Raw WebSocket on ALB/ECS, MQTT over WS | Managed connections, auth integration, GraphQL subscriptions (AppSync) |
| **Edge/Offline** | AWS IoT Greengrass v2 | Azure IoT Edge, Custom hub firmware | Local shadow, local Lambda, component model, OTA for edge, Matter/Thread support |
| **Firmware Distribution** | S3 + CloudFront + Signed URLs | Direct S3, ECR | Global CDN, signed URLs for auth, versioning, cost-effective |
| **Secrets/Certs** | Secrets Manager + ACM Private CA | HashiCorp Vault, AWS Certificate Manager | Managed rotation, fine-grained access, integration with IoT Core |
| **Observability** | CloudWatch + X-Ray + Managed Grafana | Datadog, Prometheus/Grafana self-managed | Native AWS integration, service map, RUM, cost-effective |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Device Command with Shadow Sync (Detailed)

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Mobile    │────▶│  API GW     │────▶│  Command    │────▶│  DynamoDB   │
│   App       │     │  (REST)     │     │  Lambda     │     │  (Command   │
└─────────────┘     └─────────────┘     └──────┬──────┘     │   Record)   │
                                               │            └─────────────┘
                                               ▼
                                    ┌─────────────────────┐
                                    │  Redis (Shadow)     │
                                    │  HSET desired       │
                                    │  INCR version       │
                                    │  PUBLISH delta      │
                                    └──────────┬──────────┘
                                               │
                                               ▼
                                    ┌─────────────────────┐
                                    │  IoT Core           │
                                    │  MQTT Topic:        │
                                    │  $aws/things/xxx/   │
                                    │  shadow/update/     │
                                    │  desired            │
                                    └──────────┬──────────┘
                                               │
                    ┌──────────────────────────┼──────────────────────────┐
                    ▼                          ▼                          ▼
           ┌───────────────┐          ┌───────────────┐          ┌───────────────┐
           │ Device Online │          │ Device Offline│          │ Device Reconnects│
           └───────┬───────┘          └───────┬───────┘          └───────┬───────┘
                   │                          │                          │
                   ▼                          │                          ▼
           ┌───────────────┐                  │                  ┌───────────────┐
           │ Executes cmd  │                  │                  │ Subscribes to  │
           │ Publishes     │                  │                  │ shadow/delta   │
           │ reported      │                  │                  │ Receives       │
           └───────┬───────┘                  │                  │ desired state  │
                   │                          │                  │ Executes cmd   │
                   ▼                          │                  └───────┬───────┘
           ┌───────────────┐                  │                          │
           │ IoT Core →    │                  │                          ▼
           │ Shadow Lambda │                  │                  ┌───────────────┐
           │ Updates Redis │                  │                  │ ... same as   │
           │ + DynamoDB    │                  │                  │ online path   │
           │ version++     │                  │                  └───────────────┘
           └───────┬───────┘                  │
                   │                          │
                   ▼                          │
           ┌───────────────┐                  │
           │ EventBridge:  │                  │
           │ shadow.updated│                  │
           └───────┬───────┘                  │
                   │                          │
                   ▼                          │
           ┌───────────────┐                  │
           │ Command Lambda│                  │
           │ Marks acked   │                  │
           └───────────────┘                  │
```

**Key Design Points:**
- **Idempotency**: Client provides `idempotencyKey`. Command Lambda checks Redis `SETNX cmd:{key} {commandId} EX 86400`. Duplicate returns existing commandId.
- **Priority Lanes**: Commands have priority (critical/high/normal/low). Critical (safety: unlock fire door) bypasses rate limits, uses dedicated Kinesis shard / SQS FIFO.
- **TTL & Expiry**: Command TTL (default 30s). Shadow desired state has TTL (configurable, default 1h). Expired commands → status=expired, EventBridge event.
- **Acknowledgment**: Device must publish reported state matching desired version. Shadow Lambda correlates version → marks command acked.
- **Failure Handling**: 
  - Device offline: command queued in shadow, delivered on reconnect (MQTT persistent session + shadow delta)
  - Device fails to ack: Command Lambda retries (exponential backoff, max 3) via EventBridge schedule
  - Network partition: Shadow version conflict → last-write-wins with clientToken; client retries with new token

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent commands to same device** | Shadow version vector (optimistic locking). Command includes `expectedVersion`. Shadow Lambda rejects if version mismatch (409). Client retries with latest version. |
| **Concurrent automation actions** | Automation Lambda executes actions sequentially per execution. Device commands use idempotency keys. Parallel automations for different devices → independent. |
| **Rule engine parallel evaluation** | Kinesis partitions by `homeId`. Each shard → dedicated Lambda consumer. Within shard, sequential per home. Cross-home parallel. |
| **Shadow updates from multiple sources** | Last-write-wins on version. `clientToken` correlates command → reported. Desired state updates from app vs automation → both increment version; automation includes `source: automation` in metadata. |
| **OTA rollout concurrent device updates** | Step Functions controls concurrency (Map state with `MaxConcurrency`). IoT Core OTA jobs have rate limiting. |

### Consistency Model

| Data | Consistency | Rationale |
|------|-------------|-----------|
| **Device Shadow (desired/reported)** | Eventual (≤5s cloud), Read-your-writes for commands | Shadow updates async via MQTT; command API returns 202, client polls WebSocket for ack. Local hub: strong consistency (local shadow). |
| **Telemetry** | Eventual, ordered per device (Kinesis partition key = deviceId) | High throughput; ordering per device sufficient for dashboards. |
| **Device Registry** | Strong (Aurora, synchronous replication) | Provisioning, metadata changes require ACID. |
| **Automations** | Strong (Aurora) | Create/update/delete must be consistent; execution history append-only. |
| **Commands** | Eventual (DynamoDB) with idempotency | High volume; idempotency keys provide safety. |
| **OTA Rollout State** | Strong (DynamoDB transactions) | Rollout phase transitions must be atomic. |
| **Billing/Usage** | Eventual (async aggregation) | Non-critical, batch processed. |

### Caching Strategy

| Cache | Data | TTL | Invalidation | Consistency |
|-------|------|-----|--------------|-------------|
| **ElastiCache Redis (Shadow)** | Desired/reported state, version, metadata | 1 hour (sliding) | Write-through: Shadow Lambda updates Redis + DynamoDB atomically (Lua script). Pub/sub notifies subscribers. | Eventual (Redis → DynamoDB async). Read-from-Redis, write-to-both. |
| **Redis (Rule Cache)** | Compiled rules per home (JSONLogic/AST) | 5 min (sliding) | EventBridge `automation.updated` → Lambda invalidates home key. | Eventual (max 5 min stale). |
| **Redis (Device Session)** | Gateway connection mapping, protocol info | 24h (or connection TTL) | Device disconnect → IoT Core lifecycle event → Lambda deletes key. | Strong (source of truth). |
| **Redis (Rate Limits)** | Token buckets per home/device/user | 1 min (refill) | Automatic via Lua script. | Strong (atomic ops). |
| **CloudFront** | Firmware images, static assets | 1 year (immutable versions) | Cache key includes version hash. Invalidation on new version (rare). | Strong (immutable). |
| **API Gateway Cache** | Device metadata (GET /devices/{id}) | 30s | Invalidation on PATCH/DELETE via Lambda. | Eventual (30s). |

### Asynchronous Processing

| Queue/Stream | Purpose | Consumer | Retry/DLQ |
|--------------|---------|----------|-----------|
| **Kinesis (Telemetry)** | Raw telemetry stream | Timestream sink, Rule Engine, Firehose | Kinesis retry (checkpoint), failed records → DLQ (S3) after 24h |
| **Kinesis (Events)** | Device lifecycle, shadow updates, command results | Automation Lambda, Notification Lambda, OpenSearch | Lambda retry (3x, exponential), DLQ → SQS |
| **EventBridge** | Domain events (device.provisioned, automation.triggered, ota.phase_complete) | Multiple targets (Lambda, SQS, SNS, Step Functions) | Rule retry policy (3x), failed → DLQ (SQS) |
| **SQS (Commands)** | High-priority command dispatch (FIFO per device) | Command Lambda | Visibility timeout 60s, maxReceiveCount=5 → DLQ |
| **SQS (OTA)** | OTA job creation per device batch | OTA Lambda | Standard queue, DLQ after 5 failures |
| **SQS (Notifications)** | Push/email/SMS/webhook fan-out | Notification Lambda | Priority lanes (critical/normal), DLQ |
| **SNS (Alerts)** | Critical alerts → PagerDuty/Slack/Email | HTTPS subscribers | N/A (fire-and-forget) |

**Ordering Guarantees:**
- Kinesis: Ordered per partition key (`homeId` or `deviceId`). Rule engine consumes per homeId → ordered per home.
- SQS FIFO: Ordered per `MessageGroupId` (deviceId). Commands for same device ordered.
- EventBridge: No ordering guarantee. Consumers must be idempotent or use sequencing tokens.

### Failure Scenarios & Recovery

| Failure | Detection | Mitigation | Recovery |
|---------|-----------|------------|----------|
| **IoT Core endpoint unavailable** | CloudWatch alarm (5xx, latency), Route 53 health check | Multi-AZ IoT Core (regional), Client SDK auto-reconnect with backoff | DNS failover to healthy region; devices reconnect |
| **Kinesis shard saturation** | IteratorAge > 60s, PutRecord throttling | Auto-scaling (Kinesis On-Demand), split shards proactively | Add shards; consumers catch up |
| **Redis cluster node failure** | ElastiCache events, CloudWatch | Multi-AZ replication, automatic failover | Client retries (Cluster client aware); data in DynamoDB |
| **DynamoDB throttling** | ConsumedCapacity > Provisioned | On-demand mode, adaptive capacity, partition key design | Backoff + retry (SDK default) |
| **Lambda concurrency limit** | Throttles metric, DeadLetterQueue | Reserved concurrency for critical fns, provisioned concurrency for latency-sensitive | Request quota increase; async queue absorbs burst |
| **Device certificate expired** | IoT Core metrics, Device Defender audit | Automated rotation (Lambda + ACM Private CA), 90-day expiry, 30-day warning | Device re-provisions via claim code flow |
| **OTA bricked device** | Device Defender metrics (reboot loop, connection failure), rollout health checks | Canary phase (1%), health gates (success rate, error rate), automatic pause | Rollback: new rollout with previous version; device recovers on next connect |
| **Automation infinite loop** | Execution count spike, recursion detection (max depth 10) | Rule Engine: max actions per trigger, cycle detection in condition graph | Disable automation, alert owner, audit log |
| **Region outage** | Route 53 health checks, CloudWatch cross-region | Aurora Global DB (promote secondary), DynamoDB Global Tables, Timestream multi-region | DNS failover (RTO < 1min), shadow state sync via Global Tables |

### Bottleneck Analysis

| Bottleneck | Cause | Solution |
|------------|-------|----------|
| **MQTT connection count** | 500K+ concurrent TLS connections | IoT Core managed (scales to millions); NLB for custom endpoints; connection draining |
| **Telemetry write throughput** | 5M msg/sec peak | Kinesis On-Demand (auto-scales), partition by homeId, batch PutRecords |
| **Rule evaluation latency** | 10M eval/sec, complex conditions | Pre-compile rules to bytecode (JSONLogic/CEL), cache in Redis, parallel Lambda per Kinesis shard |
| **Shadow read/write contention** | Hot devices (hubs, popular actuators) | Redis Cluster (hash slots), read replicas, local hub shadow for offline |
| **WebSocket connection scaling** | 100M users, real-time dashboards | API Gateway WebSocket (10K/region), AppSync (managed GraphQL subscriptions), connection sharding |
| **OTA firmware download** | 500M devices, large images | CloudFront CDN (edge caching), signed URLs, delta updates (binary diff), staged rollout |
| **Cross-region shadow sync** | DynamoDB Global Tables replication lag | Accept eventual (≤1s); critical commands route to primary region |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism |
|-------|-------------------|
| **IoT Core** | Managed, scales automatically to millions of connections per region |
| **API Gateway** | Regional (10K RPS default, quota increase), Edge-optimized for global |
| **Lambda** | Concurrency scales to 10K+ (account limit), provisioned concurrency for latency-critical (Rule Engine, Command) |
| **Kinesis** | On-Demand mode (auto-scales), or provisioned with split/merge API |
| **Timestream** | Serverless, auto-scales storage and query compute |
| **ElastiCache Redis** | Cluster mode: add shards (hash slots), read replicas per shard |
| **DynamoDB** | On-demand (default), adaptive capacity, Global Tables for multi-region |
| **Aurora** | Read replicas (15 max), Aurora Global DB (5 secondary regions), storage auto-scales |
| **S3/CloudFront** | Infinite scale, global edge network |
| **EventBridge** | Managed, scales with event volume |
| **Step Functions** | 10K parallel executions default, quota increase |
| **Greengrass** | Per-device, scales with fleet |

### Load Balancing
- **External**: Route 53 latency-based routing → CloudFront → ALB (API Gateway) / NLB (IoT Core MQTT)
- **Internal**: ALB for Lambda/ECS services, NLB for gRPC/TLS passthrough, Cloud Map for service discovery
- **MQTT**: IoT Core handles connection distribution; clients use endpoint from `DescribeEndpoint`
- **WebSocket**: API Gateway manages connection mapping; sticky routing via connectionId

### Fault Tolerance
| Component | Redundancy | Failover |
|-----------|------------|----------|
| **IoT Core** | Multi-AZ (regional) | Route 53 failover to secondary region |
| **Kinesis** | 3 AZ replication per shard | Automatic |
| **Timestream** | Multi-AZ storage | Automatic |
| **Redis** | Cluster mode + Multi-AZ replicas | Automatic failover (DNS update) |
| **DynamoDB** | 3 AZ replication | Automatic; Global Tables for cross-region |
| **Aurora** | 6 copies across 3 AZs, Global DB | <30s failover (promote secondary) |
| **Lambda** | Stateless, multi-AZ | Automatic retry |
| **S3** | 3 AZ minimum, CRR for cross-region | Automatic |
| **Greengrass** | Local execution, cloud sync on reconnect | Offline-first design |

### Availability & Disaster Recovery

| Metric | Target | Strategy |
|--------|--------|----------|
| **Control Plane RTO** | < 5 min | Multi-region active-active (Aurora Global DB, DynamoDB Global Tables, EventBridge cross-region) |
| **Control Plane RPO** | < 1 min | Synchronous replication (Aurora), async but fast (DynamoDB Global Tables ~1s) |
| **Data Plane RTO** | < 1 min | IoT Core multi-region (device re-connects), Kinesis/Timestream regional |
| **Data Plane RPO** | < 5 min | Kinesis checkpointing, Timestream continuous backup |
| **Backup** | Daily snapshots | Aurora automated backups (35 days), DynamoDB PITR (35 days), Timestream magnetic store (7y), S3 versioning |
| **Cross-Region DR** | Active-passive for analytics, active-active for control | Secondary region: Aurora Global DB (read-only), DynamoDB Global Tables (read-write), Timestream (separate), S3 CRR |

### Performance Optimization
- **Connection pooling**: Lambda → RDS Proxy for Aurora; IoT Core manages MQTT connections
- **Batch operations**: Telemetry batch PutRecords (500 records/request), Command batch API
- **Compression**: Telemetry JSON → gzip in Kinesis; Parquet in S3 (90% reduction)
- **Downsampling**: Continuous aggregates (1-min, 1-hr) for dashboards; raw data only for forensics
- **Edge caching**: CloudFront for firmware, static assets, device metadata (30s TTL)
- **Local execution**: Greengrass runs rules locally, avoiding cloud round-trip for latency-critical (locks, safety)
- **Database indexing**: TimescaleDB chunk exclusion, Aurora partial indexes, DynamoDB GSI sparse indexes
- **Query optimization**: Partition pruning (time + homeId), materialized views, Athena partition projection

---

## 9. Security & Data Protection

### Authentication
- **Devices**: X.509 certificates (mutual TLS) issued by ACM Private CA. Alternative: JWT with device-scoped claims (for HTTP/MQTT over WS). Certificate rotation every 90 days (automated via Lambda + ACM PCA).
- **Users**: Amazon Cognito User Pools (OIDC/OAuth2). MFA required for owners. Social login (Google, Apple) + email/password.
- **Third-party Apps**: OAuth2 Client Credentials flow. Scopes: `devices:read`, `devices:control`, `automations:read`, `telemetry:read`.
- **Service-to-Service**: IAM roles for Lambda, service-linked roles. mTLS for gRPC (ACM PCA).

### Authorization
- **RBAC Model**:
  - `Owner`: Full access (billing, delete home, manage members, OTA approval)
  - `Admin`: Device control, automation management, member invite (no billing/delete)
  - `Member`: Device control, view dashboards, create personal automations
  - `Guest`: Time-limited, device-scoped (e.g., lock code for 24h)
- **Policy Evaluation**: Lambda authorizer (API Gateway) + IAM policies (service-to-service). Home-scoped resource ARNs: `arn:aws:iot:region:account:thing/home_{homeId}_*`
- **Device-Level Grants**: `home_members.permissions` JSONB overrides (e.g., `{"dev_lock_123": ["unlock"]}`)

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.3 everywhere: IoT Core (MQTT/HTTPS), API Gateway, ALB, inter-service (gRPC + mTLS), CloudFront |
| **At Rest (Aurora)** | AWS KMS managed key (default), or customer-managed key (CMK) per home (envelope encryption) |
| **At Rest (DynamoDB)** | AWS owned key (default) or CMK; encryption at rest enabled by default |
| **At Rest (Timestream)** | AWS KMS (CMK configurable) |
| **At Rest (S3)** | SSE-S3 (default) or SSE-KMS (CMK per home for firmware/telemetry) |
| **At Rest (ElastiCache)** | In-transit encryption (TLS), at-rest encryption (KMS) |
| **Secrets** | Secrets Manager (KMS), ACM Private CA for device certs |

### PII / Sensitive Data Handling
- **Minimization**: No PII in telemetry. Device registry stores only `name`, `room`, `groups` (user-defined). User PII in Cognito (email, name) — not in device data.
- **Encryption**: Home location (GEOGRAPHY) encrypted with CMK. Camera video streams → Kinesis Video Streams (encrypted), not in telemetry.
- **Access Restrictions**: 
  - Device telemetry: home-scoped, member role required
  - Camera streams: owner/admin only, signed URLs (5-min TTL)
  - Audit logs: operator access only (separate IAM role)
- **Retention**: Telemetry 30 days hot / 7 years cold. User account deletion → cascade delete home data (GDPR Art. 17).
- **Data Export**: GDPR/CCPA compliant export (JSON + Parquet) via Bulk Export Service (async, signed S3 URL).

### Abuse Prevention
- **Rate Limiting**: 
  - API Gateway: 10K RPS/account, burst 20K (configurable)
  - Per-home: 1K RPS (Redis token bucket)
  - Per-device: 10 msg/sec telemetry (leaky bucket), 5 commands/sec
  - OTA: 1 rollout/home at a time
- **DDoS**: AWS Shield Standard (free) + Shield Advanced (ALB, CloudFront, Route 53). WAF rules: IP reputation, geo-blocking, rate-based rules.
- **Device Compromise**: Device Defender detects anomalous behavior (unexpected topics, message size, frequency). Auto-quarantine: revoke cert, move to quarantine thing group.
- **Credential Stuffing**: Cognito advanced security (compromised credentials check, adaptive auth).
- **Injection**: Input validation (JSON Schema), parameterized queries, least-privilege IAM.

### Audit Logging
- **Control Plane**: All mutating API calls (CloudTrail data events for IoT Core, DynamoDB, S3, Lambda)
- **Device Actions**: Command history (DynamoDB), shadow updates (EventBridge → OpenSearch)
- **Automation Executions**: Full audit trail in Aurora + OpenSearch
- **Admin Actions**: IAM policy changes, KMS key policies, Secrets Manager access (CloudTrail)
- **Retention**: 7 years in OpenSearch (hot 90 days, cold S3), immutable (S3 Object Lock compliance mode)

---

## 10. Observability & Operations

### Metrics

| Category | Key Metrics | Target / Alert |
|----------|-------------|----------------|
| **Device Connectivity** | `devices.online`, `devices.offline`, `connection.success_rate`, `connection.latency_p99` | Alert: online < 95% expected, latency_p99 > 5s |
| **Telemetry Ingestion** | `telemetry.messages_received`, `telemetry.ingest_latency_p99`, `telemetry.validation_errors`, `kinesis.iterator_age` | Alert: iterator_age > 60s, error_rate > 1% |
| **Command & Control** | `commands.queued`, `commands.acked_p99`, `commands.failed`, `commands.expired`, `shadow.version_conflicts` | Alert: ack_p99 > 200ms, expired > 5% |
| **Rule Engine** | `rules.evaluated_total`, `rules.triggered`, `rules.evaluation_latency_p99`, `rules.errors` | Alert: eval_latency_p99 > 1s, error_rate > 0.1% |
| **Automations** | `automations.executed`, `automations.success_rate`, `automations.duration_p99` | Alert: success_rate < 99%, duration_p99 > 10s |
| **OTA** | `ota.rollouts_active`, `ota.devices_pending`, `ota.success_rate`, `ota.rollback_count` | Alert: success_rate < 95% in canary, rollback_count > 0 |
| **API Gateway** | `api.latency_p99`, `api.error_rate_4xx`, `api.error_rate_5xx`, `api.throttled_requests` | Alert: 5xx > 0.5%, throttled > 100/min |
| **Infrastructure** | `lambda.duration_p99`, `lambda.errors`, `lambda.throttles`, `dynamodb.throttles`, `redis.cpu_utilization`, `aurora.cpu_utilization` | Alert: throttles > 0, cpu > 80% |

### Logging
- **Structured JSON**: All services log JSON with fields: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `home_id`, `device_id`, `user_id`, `operation`, `duration_ms`, `error_code`, `message`
- **Correlation IDs**: `trace_id` propagated via HTTP headers (`X-Amzn-Trace-Id`), MQTT user properties, Lambda context
- **Log Levels**: DEBUG (dev), INFO (prod), WARN (retryable errors), ERROR (failures), CRITICAL (data loss, security)
- **Destinations**: CloudWatch Logs (hot, 30 days), Kinesis Firehose → S3 (Parquet, 7 years), OpenSearch (searchable, 90 days)
- **Sampling**: High-volume paths (telemetry ingest) sample 1% DEBUG, 100% ERROR

### Distributed Tracing
- **AWS X-Ray**: Enabled on all Lambda, API Gateway, ALB, DynamoDB, SQS, SNS, EventBridge, Step Functions
- **Trace Context Propagation**: W3C TraceContext headers (`traceparent`, `tracestate`) across HTTP, gRPC, MQTT 5 user properties
- **Key Spans**: 
  - `device.command` (API → Lambda → IoT Core → Device ack)
  - `telemetry.ingest` (IoT Core → Kinesis → Timestream/Firehose)
  - `automation.execute` (EventBridge → Lambda → Command/Notification)
  - `ota.rollout` (Step Functions → Lambda → IoT Core → Device)
- **Service Map**: X-Ray console for dependency graph, latency distribution, error rates

### Alerting
| Alert | Condition | Severity | Notification | Runbook |
|-------|-----------|----------|--------------|---------|
| **DeviceOfflineSpike** | `devices.offline` > 10% baseline for 5m | Critical | PagerDuty + Slack | Check IoT Core endpoint, cert expiry, region health |
| **TelemetryBacklog** | `kinesis.iterator_age` > 60s for 5m | Critical | PagerDuty | Scale Kinesis, check Lambda consumers |
| **CommandAckLatency** | `commands.acked_p99` > 500ms for 5m | Warning | Slack | Check IoT Core, device connectivity, shadow Lambda |
| **RuleEngineLatency** | `rules.evaluation_latency_p99` > 2s | Warning | Slack | Check Lambda concurrency, Redis cache hit rate |
| **OTACanaryFailure** | `ota.success_rate` < 95% in canary phase | Critical | PagerDuty | Auto-pause rollout, investigate device logs |
| **LambdaThrottles** | `lambda.throttles` > 0 for 5m | Warning | Slack | Request quota increase, check reserved concurrency |
| **DynamoDBThrottles** | `dynamodb.throttles` > 0 | Warning | Slack | Check partition key distribution, enable on-demand |
| **AuroraCPUHigh** | `aurora.cpu_utilization` > 80% for 10m | Warning | Slack | Add read replica, optimize queries |
| **RedisMemoryHigh** | `redis.bytes_used_for_cache` > 85% maxmemory | Warning | Slack | Add shard, increase node size, review TTL |
| **SecurityAnomaly** | GuardDuty / Device Defender finding | Critical | PagerDuty + Security Team | Isolate device, revoke cert, investigate |

### Operational Recovery
| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Region outage** | Route 53 health check fail, CloudWatch cross-region alarms | 1. Promote Aurora Global DB secondary 2. Update Route 53 to secondary 3. Verify DynamoDB Global Tables sync 4. Redirect Greengrass deployments |
| **Kinesis data loss** | Iterator age spike, missing data in Timestream/S3 | 1. Check DLQ (S3) for failed records 2. Replay from Kinesis (trim horizon 7 days) 3. Backfill Timestream via Firehose replay |
| **Shadow inconsistency** | Version conflicts, reported ≠ desired for extended period | 1. Query DynamoDB for latest version 2. Force shadow sync via Lambda (desired=reported) 3. Notify device to re-sync |
| **OTA rollout stuck** | Step Functions execution timed out, devices not reporting | 1. Check IoT Core OTA job status 2. Cancel stuck jobs 3. Create new rollout with same version 4. Investigate device logs (CloudWatch) |
| **Automation storm** | Execution count spike, recursive triggers | 1. Disable offending automation (API) 2. Check rule condition for cycles 3. Add rate limit per automation (max 1/min) 4. Review audit log |
| **Certificate mass expiry** | Device Defender audit shows >10% certs expiring in 7 days | 1. Trigger automated rotation Lambda 2. Monitor rotation success rate 3. Alert homes with failed rotations |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| # | Decision | Rationale | Alternatives Rejected |
|---|----------|-----------|----------------------|
| 1 | **MQTT over IoT Core** vs self-managed broker | Managed scaling to millions, built-in shadows, Device Defender, Matter/Thread support, TLS termination | EMQX on EKS (operational burden), VerneMQ (no shadow), Azure IoT Hub (vendor lock-in) |
| 2 | **Device Shadows (desired/reported)** vs direct RPC | Handles offline devices, eventual consistency model fits IoT, built-in versioning/delta sync | gRPC bidirectional streaming (requires persistent connection), HTTP long-polling (high overhead) |
| 3 | **Timestream** vs TimescaleDB on Aurora | Serverless, auto-tiering (memory/magnetic), built-in interpolation, pay-per-query | TimescaleDB (operational overhead, capacity planning), InfluxDB Cloud (vendor lock-in, cost) |
| 4 | **Hybrid Rule Engine** (cloud + Greengrass local) | Latency-critical rules (locks, safety) run locally <100ms; complex rules in cloud; offline operation | Cloud-only (latency, offline failure), Local-only (no central visibility, limited compute) |
| 5 | **EventBridge + Kinesis** dual event backbone | EventBridge: domain events, routing, schema registry, AWS service integrations. Kinesis: high-throughput ordered telemetry, replay, Firehose sink | Kafka/MSK (operational cost), SNS+SQS (no ordering, no replay), pure EventBridge (cost at 5M msg/sec) |
| 6 | **DynamoDB + Redis** for shadows | Redis: sub-ms reads for dashboards/commands. DynamoDB: durability, TTL, Global Tables, cost-effective for 500M devices | Aurora (connection limits, latency), Cassandra (operational), pure Redis (durability risk) |
| 7 | **Step Functions for OTA** | Visual workflow, built-in wait/catch/retry, 1-year max, service integrations (IoT Core, SNS, Lambda) | Custom state machine (reinventing), Airflow (batch-oriented, not event-driven) |
| 8 | **Greengrass v2 for Edge** | Component model, local Lambda, local shadow, OTA for edge, Matter/Thread support, cloud sync | Azure IoT Edge (vendor), custom hub firmware (maintenance burden), no edge (offline gaps) |
| 9 | **Aurora Global DB** for registry | PostgreSQL compatibility, read replicas, cross-region reads <1s, RLS for multi-tenancy | DynamoDB (no relational queries), Spanner (GCP only), CockroachDB (operational) |
| 10 | **API Gateway WebSocket + AppSync** for real-time | Managed connections, auth integration, GraphQL subscriptions (AppSync) for flexible queries | Raw WebSocket on ECS/ALB (connection management), MQTT over WS (limited browser support) |

### Alternatives Considered (Detailed)

| Area | Alternative | Why Not Selected |
|------|-------------|------------------|
| **Time-Series DB** | InfluxDB Cloud | Vendor lock-in, Flux language, cost at scale, no SQL |
| | TimescaleDB Self-Managed | Operational burden (backups, upgrades, HA), capacity planning |
| | ClickHouse | OLAP-oriented, not optimized for high-cardinality deviceId, no continuous aggregates |
| **Message Queue** | Apache Kafka (MSK) | Operational overhead (broker management, rebalancing), cost for low-throughput control plane |
| | RabbitMQ | No replay, no log retention, clustering complexity at scale |
| | SQS Only | No ordering per device, no replay, 256KB message limit |
| **Edge Runtime** | Azure IoT Edge | Vendor lock-in, less mature Matter/Thread support |
| | Custom Hub Firmware | High maintenance, security patches, no cloud integration framework |
| **Real-Time Push** | Server-Sent Events (SSE) | No bidirectional, connection limits, no binary frames |
| | MQTT over WebSocket | Browser support limited, no managed connection scaling |
| **OTA** | S3 + Lambda Polling | No orchestration, no rollback, no health gates, manual |
| | Balena / Mender | Third-party dependency, cost, less AWS integration |

### Bottlenecks & Limitations

| Bottleneck | Current Limit | Mitigation Path |
|------------|---------------|-----------------|
| **IoT Core per-region connection limit** | ~1M connections/region (soft) | Multi-region deployment, connection sharing via hubs |
| **Kinesis shard throughput** | 1 MB/s in, 2 MB/s out per shard | On-Demand mode, enhanced fan-out, partition by homeId |
| **Lambda concurrency** | 10K/account (soft) | Reserved/provisioned concurrency, quota increase, async queues |
| **DynamoDB partition throughput** | 3K RCU / 1K WCU per partition | Good partition key design (deviceId), on-demand, adaptive capacity |
| **Aurora write throughput** | Single writer (primary) | Read replicas for reads, Global DB for cross-region reads, sharding by homeId if needed |
| **WebSocket connections** | 10K/API Gateway/region | AppSync (higher limits), multiple APIs, connection sharding |
| **OTA bandwidth** | CloudFront egress costs at scale | Delta updates, peer-to-peer (future), staged rollout over weeks |
| **Rule engine complexity** | CEL/JSONLogic evaluation cost | Pre-compilation, caching, JIT (V8 isolates in Lambda) |

### Future Improvements

| Improvement | Description | Effort |
|-------------|-------------|--------|
| **Matter/Thread Native Support** | Full Matter controller in Greengrass, Thread border router | Medium |
| **ML-Based Anomaly Detection** | SageMaker for device behavior baselines, predictive maintenance | High |
| **Peer-to-Peer Firmware Distribution** | Devices share firmware via local mesh (Thread/Bluetooth) | High |
| **Digital Twin / Device Simulation** | Simulate device fleets for testing automations at scale | Medium |
| **Cost Attribution Per Home** | Detailed cost breakdown (telemetry, commands, storage) per tenant | Medium |
| **Advanced Automation DSL** | Visual rule builder, temporal logic (Allen's intervals), state machines | High |
| **Multi-Cloud Device Support** | Device can connect to AWS/Azure/GCP simultaneously for redundancy | High |
| **Zero-Touch Provisioning** | Matter QR code → automatic cloud onboarding without app | Medium |
| **Edge ML Inference** | Greengrass + SageMaker Neo for on-device vision/audio processing | High |
| **Blockchain-Based Device Identity** | Immutable device provenance, supply chain tracking | Research |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **MQTT + IoT Core + Device Shadows** — Managed protocol handling, offline support, built-in desired/reported state pattern eliminates custom sync logic.
2. **Hybrid Rule Engine (Cloud + Greengrass)** — Safety-critical rules execute locally (<100ms) with cloud as source of truth; enables offline operation.
3. **Dual Event Backbone (Kinesis + EventBridge)** — Kinesis for high-throughput ordered telemetry; EventBridge for domain events, routing, AWS integrations.
4. **Timestream + Redis + DynamoDB Tiered Storage** — Timestream for analytical queries, Redis for sub-ms shadow reads, DynamoDB for durable shadow state with Global Tables.
5. **Step Functions for OTA Orchestration** — Visual, auditable, resilient workflow with health gates, automatic rollback, and service integrations.

### Biggest Technical Challenges
1. **Scale of Connections**: 500K+ concurrent MQTT connections with TLS — solved by IoT Core managed service, NLB for custom endpoints.
2. **Offline-First Consistency**: Device shadows with version vectors, delta sync, and conflict resolution — solved by IoT Core shadows + Redis cache + DynamoDB durability.
3. **Rule Engine Latency at Scale**: 10M evaluations/sec with <1s latency — solved by Kinesis partitioning (homeId), pre-compiled rules in Redis, Lambda provisioned concurrency.
4. **OTA Safety at Fleet Scale**: Rolling out to millions without bricking — solved by Step Functions with canary/progressive phases, Device Defender health gates, automatic pause/rollback.
5. **Multi-Region Active-Active for Control Plane**: Shadow state sync across regions with <1s replication — solved by DynamoDB Global Tables + Aurora Global DB + EventBridge cross-region.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Availability (Shadows)** | Eventual (≤5s) for cloud, Strong for local | Real-time "read-your-writes" for cloud commands (mitigated by WebSocket ack) |
| **Latency vs Cost (Rule Engine)** | Provisioned Lambda concurrency for critical rules | Higher baseline cost (~$500/mo per 100 provisioned) |
| **Operational Simplicity vs Flexibility** | Managed services (IoT Core, Timestream, Greengrass) | Vendor lock-in; custom protocol support limited |
| **Storage Cost vs Query Flexibility** | Timestream (pay-per-query) + S3 Parquet | Ad-hoc raw telemetry queries expensive; use continuous aggregates |
| **Edge Autonomy vs Central Control** | Greengrass local execution + cloud sync | Complexity in conflict resolution, version management |

### Potential Follow-up Questions
1. **How would you handle a "bad" OTA that bricks 10% of devices?**
   - Canary phase (1%) with health gates (success rate, error rate, reboot loops). Auto-pause on threshold breach. Rollback via new rollout with previous version. Device Defender detects anomalies pre-deployment.

2. **How do you prevent automation loops (A triggers B triggers A)?**
   - Rule Engine: cycle detection in condition graph (max depth 10). Execution rate limiting per automation (token bucket). Audit log analysis for recursive patterns. Disable automation on detection.

3. **How does the system handle a network partition between home and cloud?**
   - Greengrass runs local shadow + rules. Devices connect to hub locally. Commands queue in local shadow. On reconnect: cloud shadow sync (last-write-wins with version), pending commands flushed, telemetry backfilled via Kinesis.

4. **What if a home has 1000 devices (power user)?**
   - Per-home Kinesis partition (homeId) handles throughput. Rule cache per home. DynamoDB partition by deviceId (uniform). API Gateway rate limits per home. Consider dedicated shard for large homes.

5. **How do you secure device-to-device communication locally (Matter/Thread)?**
   - Matter uses PASE (Passcode-Authenticated Session Establishment) + CASE (Certificate-Authenticated Session Establishment). Thread uses mesh encryption (AES-CCM). Greengrass Matter controller validates attestation certificates. Local traffic never leaves home network.

6. **How would you add support for a new device protocol (e.g., Z-Wave)?**
   - Greengrass component for Z-Wave JS driver. Protocol translation in component → publishes to local shadow / IoT Core. No cloud changes needed. Device registry adds `protocol: zwave`.

7. **How do you handle time-series data for ML training (anomaly detection)?**
   - Kinesis Firehose → S3 Parquet (partitioned by homeId/date). Athena/Redshift Spectrum for feature engineering. SageMaker Pipeline reads from S3. Feature store for online inference.

8. **What's the cost breakdown at 10M homes?**
   - IoT Core: ~$1.25M/mo (connectivity + messaging). Timestream: ~$200K/mo (write + storage + query). Lambda: ~$150K/mo. DynamoDB: ~$100K/mo. Redis: ~$80K/mo. Aurora: ~$60K/mo. CloudFront/S3: ~$50K/mo. Total ~$2M/mo (optimizable with Savings Plans).

---

*Document Version: 1.0*  
*Generated: 2024-12-05*  
*Template: Generic_format.md v1.0*