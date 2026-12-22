# System Design: Configuration Management Service

## 1. Problem Understanding

### Problem Statement
Design a Configuration Management Service that allows applications and services to store, retrieve, version, and dynamically update configuration values across multiple environments (dev, staging, prod) with real-time propagation, audit trails, and rollback capabilities.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| Who are the primary consumers? | Microservices, serverless functions, mobile apps, CI/CD pipelines |
| What is the scale? | 10,000+ services, 1M+ config keys, 100K reads/sec, 1K writes/sec |
| How many environments? | 5-10 (dev, staging, prod, canary, regional) |
| Real-time updates required? | Yes, sub-second propagation to all connected clients |
| Schema validation needed? | Yes, JSON Schema / OpenAPI validation on write |
| Encryption requirements? | Secrets encrypted at rest (KMS), in transit (TLS 1.3) |
| Audit trail retention? | 7 years for compliance (SOX, GDPR) |
| Multi-region? | Active-active in 3 regions (us-east-1, eu-west-1, ap-southeast-1) |

### Scope & Assumptions
**In Scope:**
- Configuration CRUD with semantic versioning (MAJOR.MINOR.PATCH)
- Real-time watch/notify via WebSocket/SSE
- Environment-scoped namespaces with inheritance
- Schema validation, encryption, audit logging
- Rollback to any previous version
- Feature flag support (boolean, percentage rollout, targeting rules)

**Out of Scope:**
- Secret rotation automation (handled by Secrets Manager)
- Service discovery (separate system)
- Distributed tracing (integrates with X-Ray)
- CI/CD pipeline execution (integrates via webhooks)

### Actors / User Roles
| Role | Permissions |
|------|-------------|
| **Platform Admin** | Full access: create namespaces, manage encryption keys, view all audit logs |
| **Service Owner** | Read/write configs in owned namespaces, manage feature flags |
| **Developer** | Read configs in dev/staging, propose changes via PR workflow |
| **CI/CD Pipeline** | Read-only access to prod configs during deployment |
| **Auditor** | Read-only access to audit logs and config history |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Create, read, update, delete configuration keys with versioning | P0 |
| FR2 | Namespace isolation per environment/service/team | P0 |
| FR3 | Real-time push notifications on config changes (watch API) | P0 |
| FR4 | Schema validation (JSON Schema) on write | P0 |
| FR5 | Encryption at rest for sensitive values (secrets) | P0 |
| FR6 | Audit log for all mutations (who, what, when, diff) | P0 |
| FR7 | Rollback to any previous version | P0 |
| FR8 | Feature flags with targeting rules (user %, attributes) | P1 |
| FR9 | Config inheritance (base → env → region overrides) | P1 |
| FR10 | Import/export (YAML, JSON, .env) | P1 |
| FR11 | Webhook notifications for external systems | P2 |
| FR12 | Config diff API between versions/environments | P2 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | Read latency (p99) | < 10 ms (cached), < 50 ms (uncached) |
| NFR2 | Write latency (p99) | < 100 ms |
| NFR3 | Real-time propagation latency | < 500 ms end-to-end |
| NFR4 | Availability | 99.99% (multi-AZ, multi-region) |
| NFR5 | Read throughput | 100,000 RPS sustained |
| NFR6 | Write throughput | 1,000 WPS sustained |
| NFR7 | Consistency model | Read-your-writes for writes; eventual for reads |
| NFR8 | Durability | 99.999999999% (11 9's) |
| NFR9 | Audit log retention | 7 years, immutable |
| NFR10 | Encryption | AES-256 at rest, TLS 1.3 in transit |

### Out of Scope
- Automated secret rotation (delegated to AWS Secrets Manager)
- Service mesh integration (Istio/Linkerd config sync)
- Kubernetes ConfigMap/Secret direct sync (via operator)
- ML-based config recommendation

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Calculation |
|--------|-------|-------------|
| Services | 10,000 | Microservices + Lambda functions |
| Config keys per service | 100 | Average |
| Total config keys | 1,000,000 | 10K × 100 |
| Environments | 8 | dev, staging, prod, canary, 4 regional |
| Total key-env combinations | 8,000,000 | 1M × 8 |
| Daily active services | 8,000 | 80% active daily |
| Read QPS (steady) | 50,000 | 8K services × 6 reads/sec |
| Read QPS (peak) | 100,000 | Deployments, scaling events |
| Write QPS (steady) | 100 | Config changes |
| Write QPS (peak) | 1,000 | Bulk updates, feature flag rolls |
| Watch connections | 50,000 | 1 per service instance |

### Read / Write Ratio
- **Read:Write = 500:1** (heavily read-optimized)
- Reads: `GetConfig`, `ListConfigs`, `Watch` (long-lived)
- Writes: `PutConfig`, `DeleteConfig`, `Rollback`, `ValidateSchema`

### Storage Estimation
| Component | Size per Item | Count | Total |
|-----------|---------------|-------|-------|
| Config value (avg) | 2 KB | 8M | 16 GB |
| Version history (10 versions/key) | 2 KB | 80M | 160 GB |
| Audit log entry | 500 B | 10M/day | 5 GB/day → 18 TB/7yr |
| Schema definitions | 5 KB | 10K | 50 MB |
| Feature flag rules | 1 KB | 100K | 100 MB |
| **Total (hot)** | | | **~200 GB** |
| **Total (cold/audit)** | | | **~20 TB** |

### Bandwidth Estimation
- **Read egress**: 100K RPS × 2 KB = 200 MB/s = 1.6 Gbps
- **Write ingress**: 1K WPS × 2 KB = 2 MB/s = 16 Mbps
- **Watch push**: 50K conns × 10 updates/sec × 500 B = 25 MB/s = 200 Mbps
- **Cross-region replication**: 1K WPS × 2 KB × 2 regions = 4 MB/s = 32 Mbps

### Key Observations
1. **Read-heavy workload** → aggressive caching (ElastiCache Redis) with cache-aside pattern
2. **Real-time watches** → persistent connections (WebSocket/SSE) via API Gateway + Lambda
3. **Audit log volume** → append-only, write-once → S3 + Athena for querying
4. **Multi-region active-active** → DynamoDB Global Tables for config data; EventBridge for change propagation
5. **Schema validation** → synchronous on write path, cached compiled schemas

---

## 4. API Design

### API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/v1/namespaces/{ns}/configs/{key}` | Get config value (with version) |
| `GET` | `/v1/namespaces/{ns}/configs` | List configs (paginated, filtered) |
| `PUT` | `/v1/namespaces/{ns}/configs/{key}` | Create/update config (validates schema) |
| `DELETE` | `/v1/namespaces/{ns}/configs/{key}` | Delete config (soft delete, versioned) |
| `POST` | `/v1/namespaces/{ns}/configs/{key}:rollback` | Rollback to specific version |
| `GET` | `/v1/namespaces/{ns}/configs/{key}/versions` | List version history |
| `GET` | `/v1/namespaces/{ns}/configs/{key}/versions/{ver}` | Get specific version |
| `GET` | `/v1/namespaces/{ns}/configs/{key}/watch` | Watch for changes (WebSocket/SSE) |
| `POST` | `/v1/namespaces/{ns}/configs:batch-get` | Batch get multiple keys |
| `POST` | `/v1/namespaces/{ns}/configs:diff` | Diff between versions/envs |
| `POST` | `/v1/namespaces/{ns}/schemas` | Register JSON schema |
| `GET` | `/v1/namespaces/{ns}/schemas/{name}` | Get schema |
| `POST` | `/v1/namespaces/{ns}/feature-flags` | Create feature flag |
| `PUT` | `/v1/namespaces/{ns}/feature-flags/{key}` | Update feature flag |
| `GET` | `/v1/namespaces/{ns}/feature-flags/{key}/evaluate` | Evaluate flag for context |
| `GET` | `/v1/audit/logs` | Query audit logs (paginated) |
| `POST` | `/v1/namespaces/{ns}/configs:import` | Import configs (YAML/JSON/.env) |
| `GET` | `/v1/namespaces/{ns}/configs:export` | Export configs |

### Request / Response Examples

**Get Config**
```http
GET /v1/namespaces/prod/orders-service/configs/database.url?v=5
Authorization: Bearer <token>
Accept: application/json
```
```json
{
  "key": "database.url",
  "value": "postgres://prod-db:5432/orders",
  "version": 5,
  "namespace": "prod/orders-service",
  "schema": "database-connection-string",
  "encrypted": false,
  "createdAt": "2024-01-15T10:30:00Z",
  "updatedAt": "2024-01-20T14:22:00Z",
  "updatedBy": "user:jane.doe",
  "etag": "v5-abc123"
}
```

**Put Config (with schema validation)**
```http
PUT /v1/namespaces/staging/orders-service/configs/feature.new-checkout
Authorization: Bearer <token>
Content-Type: application/json
If-Match: v3-abc123
```
```json
{
  "value": true,
  "schema": "boolean-feature-flag",
  "metadata": {
    "description": "Enable new checkout flow",
    "owner": "team-payments",
    "ticket": "PAY-1234"
  }
}
```
```json
{
  "key": "feature.new-checkout",
  "value": true,
  "version": 4,
  "namespace": "staging/orders-service",
  "schema": "boolean-feature-flag",
  "encrypted": false,
  "createdAt": "2024-01-15T10:30:00Z",
  "updatedAt": "2024-01-20T14:22:00Z",
  "updatedBy": "user:jane.doe",
  "etag": "v4-def456"
}
```

**Watch (WebSocket)**
```http
GET /v1/namespaces/prod/orders-service/configs/watch?keys=database.url,feature.new-checkout
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: <key>
Sec-WebSocket-Version: 13
```
```json
// Server → Client push
{
  "type": "CONFIG_CHANGED",
  "key": "feature.new-checkout",
  "value": false,
  "version": 5,
  "timestamp": "2024-01-21T09:15:00Z",
  "changedBy": "user:john.smith",
  "diff": { "old": true, "new": false }
}
```

**Evaluate Feature Flag**
```http
GET /v1/namespaces/prod/orders-service/feature-flags/new-checkout/evaluate?userId=user-123&attrs={"tier":"premium","region":"us-east"}
```
```json
{
  "key": "new-checkout",
  "enabled": true,
  "variant": "treatment",
  "reason": "USER_MATCH: userId in allowlist",
  "evaluatedAt": "2024-01-21T09:15:00Z"
}
```

### Authentication / Authorization
- **Authentication**: AWS IAM / OIDC (Cognito, Okta, Azure AD) → JWT validated at API Gateway
- **Authorization**: 
  - Namespace-level RBAC (Admin, Owner, Developer, Viewer)
  - Attribute-based access control (ABAC) for feature flag evaluation
  - Resource policies for cross-account access
- **Service-to-service**: mTLS + IAM roles for service accounts

### Pagination / Filtering
- `ListConfigs`: `?pageSize=100&pageToken=xyz&prefix=database.&labelSelector=team=payments`
- `AuditLogs`: `?startTime=...&endTime=...&action=PUT&user=jane.doe&namespace=prod/*`

### Idempotency
- `PUT` with `If-Match: <etag>` for optimistic concurrency control
- `POST /rollback` with `Idempotency-Key` header for safe retries
- Feature flag evaluation is idempotent (pure function of context + flag state)

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| 400 | Schema validation failed | No |
| 401 | Invalid/expired token | No |
| 403 | Insufficient permissions | No |
| 404 | Namespace/key not found | No |
| 409 | Version conflict (etag mismatch) | Yes (re-read + retry) |
| 412 | Precondition failed | Yes |
| 429 | Rate limited | Yes (exponential backoff) |
| 500 | Internal error | Yes |
| 503 | Service unavailable | Yes |

---

## 5. Data Model & Database Design

### Core Entities
```mermaid
erDiagram
    NAMESPACE ||--o{ CONFIG : contains
    CONFIG ||--o{ CONFIG_VERSION : has
    CONFIG_VERSION }|--|| SCHEMA : validates
    NAMESPACE ||--o{ FEATURE_FLAG : contains
    FEATURE_FLAG ||--o{ TARGETING_RULE : has
    CONFIG_CHANGE ||--o{ AUDIT_LOG : generates
    USER ||--o{ AUDIT_LOG : performs
```

### Database Selection
| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Config values + versions** | **DynamoDB** (Global Tables) | Single-digit ms latency, active-active multi-region, automatic scaling, TTL for cache invalidation |
| **Schema definitions** | **DynamoDB** | Low volume, strong consistency for validation |
| **Feature flags + rules** | **DynamoDB** | Fast reads, complex query patterns (GSI on targeting attributes) |
| **Audit logs** | **S3** (append-only, partitioned by date/namespace) + **Athena** | Immutable, cost-effective, 7-year retention, SQL querying |
| **Watch subscriptions** | **ElastiCache Redis** (clustered) | Pub/Sub for real-time push, connection registry, TTL-based cleanup |
| **Compiled schemas** | **ElastiCache Redis** | In-memory cache for validation hot path |
| **Config snapshots/exports** | **S3** | Large objects, versioned, lifecycle to Glacier |

### Schema Design (DynamoDB)

**Table: `ConfigStore` (Global Table, PK: `namespace#key`, SK: `version`)**
| Attribute | Type | Description |
|-----------|------|-------------|
| `pk` (PK) | String | `NAMESPACE#<namespace>` (e.g., `NAMESPACE#prod/orders-service`) |
| `sk` (SK) | String | `CONFIG#<key>#v<version>` (e.g., `CONFIG#database.url#v5`) |
| `key` | String | Config key (e.g., `database.url`) |
| `value` | String | Config value (encrypted if secret) |
| `version` | Number | Semantic version (monotonic integer) |
| `schemaRef` | String | Schema name/ARN |
| `encrypted` | Boolean | Whether value is KMS-encrypted |
| `metadata` | Map | Description, owner, ticket, labels |
| `createdAt` | String | ISO8601 timestamp |
| `updatedAt` | String | ISO8601 timestamp |
| `updatedBy` | String | Principal ID |
| `etag` | String | `v<version>-<hash>` for optimistic locking |
| `isDeleted` | Boolean | Soft delete marker |
| `ttl` | Number | Unix timestamp for auto-expiry (optional) |

**GSI1: `SchemaIndex` (PK: `schemaRef`, SK: `updatedAt`)** — Find all configs using a schema
**GSI2: `LabelIndex` (PK: `labelKey`, SK: `labelValue`)** — Query by labels (team, tier)

**Table: `SchemaStore` (PK: `namespace`, SK: `schemaName`)**
| Attribute | Type | Description |
|-----------|------|-------------|
| `pk` | String | `NAMESPACE#<namespace>` |
| `sk` | String | `SCHEMA#<name>` |
| `name` | String | Schema identifier |
| `definition` | String | JSON Schema draft-07 |
| `compiledHash` | String | Hash of compiled validator |
| `version` | Number | Schema version |

**Table: `FeatureFlagStore` (PK: `namespace`, SK: `flagKey`)**
| Attribute | Type | Description |
|-----------|------|-------------|
| `pk` | String | `NAMESPACE#<namespace>` |
| `sk` | String | `FLAG#<key>` |
| `key` | String | Flag key |
| `enabled` | Boolean | Global on/off |
| `defaultVariant` | String | `control` or `treatment` |
| `rules` | List<Map> | Targeting rules (ordered) |
| `rolloutPercent` | Number | 0-100 |
| `salt` | String | For consistent hashing |
| `version` | Number | Flag version |
| `updatedAt` | String | ISO8601 |
| `updatedBy` | String | Principal ID |

**Table: `AuditLog` (S3, partitioned: `s3://config-audit-logs/namespace=<ns>/year=<yyyy>/month=<mm>/day=<dd>/<uuid>.json`)**
```json
{
  "eventId": "uuid",
  "timestamp": "2024-01-21T09:15:00.123Z",
  "namespace": "prod/orders-service",
  "action": "PUT_CONFIG",
  "key": "feature.new-checkout",
  "oldVersion": 4,
  "newVersion": 5,
  "diff": { "value": { "old": true, "new": false } },
  "principal": "user:jane.doe",
  "principalType": "IAM_USER",
  "sourceIp": "10.0.1.45",
  "userAgent": "config-cli/2.1.0",
  "requestId": "api-gw-request-id",
  "result": "SUCCESS",
  "errorCode": null
}
```

### Indexing Strategy
| Query Pattern | Index |
|---------------|-------|
| Get latest config by key | PK lookup (SK = `CONFIG#key#v<latest>`) |
| Get specific version | PK + SK exact match |
| List all configs in namespace | PK query (SK begins_with `CONFIG#`) |
| List versions for a key | PK query (SK begins_with `CONFIG#key#v`) |
| Find configs by schema | GSI1 (PK = schemaRef) |
| Find configs by label | GSI2 (PK = labelKey, SK = labelValue) |
| Evaluate feature flag | PK lookup (SK = `FLAG#key`) |
| Audit log query | Athena (partitioned by namespace, date) |

### Partitioning / Sharding
- **DynamoDB**: Automatic partitioning by `pk` (namespace#key). Hot keys mitigated by:
  - Read replicas via Global Tables
  - ElastiCache read-through caching
  - Request coalescing for stampede prevention
- **S3 Audit Logs**: Partitioned by `namespace/year/month/day` for Athena pruning
- **ElastiCache Redis**: Clustered with hash slots; connection registry sharded by `namespace#key`

### Data Lifecycle
| Data | Retention | Archival |
|------|-----------|----------|
| Current config versions | Indefinite | N/A |
| Historical versions (last 100) | Indefinite | N/A |
| Historical versions (>100) | 2 years | S3 Glacier Instant Retrieval |
| Audit logs | 7 years | S3 Glacier Deep Archive after 1 year |
| Feature flag evaluations (analytics) | 90 days | S3 Standard-IA |
| Watch connection metadata | TTL 1 hour | Auto-expired in Redis |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Clients"]
        CLI[CLI / SDK]
        CI[CI/CD Pipeline]
        SVC[Microservices / Lambda]
        UI[Admin Console]
    end

    subgraph Edge["Edge Layer"]
        DNS[DNS / Route53]
        CDN[CDN / CloudFront]
        LB[Load Balancer]
        GW[API Gateway]
    end

    subgraph Auth["Auth Layer"]
        AUTH[Auth Service / OIDC]
        AUTHZ[Authorization / RBAC]
    end

    subgraph API["API Layer"]
        CFG_API[Config API Service]
        FF_API[Feature Flag Service]
        WATCH[Watch Service]
        AUDIT_API[Audit API Service]
    end

    subgraph Cache["Cache Layer"]
        REDIS[(Redis Cluster)]
        REDIS_PUBSUB[Redis Pub/Sub]
    end

    subgraph Storage["Storage Layer"]
        DYNAMO[(DynamoDB Global Tables)]
        S3_AUDIT[(S3 Audit Logs)]
        S3_EXPORT[(S3 Exports)]
        SCHEMA_CACHE[(Compiled Schema Cache)]
    end

    subgraph Async["Async Layer"]
        EVENT_BRIDGE[Event Bridge]
        DLQ[Dead Letter Queue]
        WEBHOOK[Webhook Dispatcher]
    end

    subgraph Observability["Observability"]
        CW[CloudWatch Metrics]
        XRAY[X-Ray Tracing]
        LOGS[Centralized Logs]
        ALERTS[Alerting]
    end

    Client --> DNS
    DNS --> CDN
    CDN --> LB
    LB --> GW
    GW --> AUTH
    AUTH --> AUTHZ
    AUTHZ --> CFG_API
    AUTHZ --> FF_API
    AUTHZ --> WATCH
    AUTHZ --> AUDIT_API

    CFG_API --> REDIS
    CFG_API --> DYNAMO
    CFG_API --> SCHEMA_CACHE
    FF_API --> REDIS
    FF_API --> DYNAMO
    WATCH --> REDIS_PUBSUB
    WATCH --> REDIS
    AUDIT_API --> S3_AUDIT

    CFG_API --> EVENT_BRIDGE
    FF_API --> EVENT_BRIDGE
    EVENT_BRIDGE --> WEBHOOK
    EVENT_BRIDGE --> DLQ
    EVENT_BRIDGE --> REDIS_PUBSUB

    CFG_API -.-> CW
    FF_API -.-> CW
    WATCH -.-> CW
    CFG_API -.-> XRAY
    FF_API -.-> XRAY
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph Client["Clients"]
        CLI[CLI / SDK]
        CI[CI/CD Pipeline]
        LAMBDA_CLIENT[Lambda Functions]
        ECS_SVC[ECS Services]
        CONSOLE[Admin Console]
    end

    subgraph Edge["Edge Layer"]
        R53[Route 53]
        CF[CloudFront]
        ALB[Application Load Balancer]
        APIGW[API Gateway REST + WebSocket]
        WAF[WAF]
    end

    subgraph Auth["Auth Layer"]
        COGNITO[Cognito User Pools]
        IAM[IAM Roles / STS]
        AUTHZ_LAMBDA[Lambda Authorizer]
    end

    subgraph API["API Layer (Lambda)"]
        CFG_GET[GetConfig Lambda]
        CFG_PUT[PutConfig Lambda]
        CFG_LIST[ListConfigs Lambda]
        CFG_WATCH[Watch Lambda]
        FF_EVAL[EvaluateFlag Lambda]
        FF_MGMT[FlagMgmt Lambda]
        AUDIT_Q[AuditQuery Lambda]
        IMPORT_EXPORT[ImportExport Lambda]
    end

    subgraph Cache["Cache Layer"]
        ELASTICACHE[ElastiCache Redis Cluster<br/>Multi-AZ, Cluster Mode]
        PUBSUB[Redis Pub/Sub<br/>Watch Notifications]
        CONN_REG[Connection Registry<br/>Hash Slot Sharded]
    end

    subgraph Storage["Storage Layer"]
        DDB_GLOBAL[DynamoDB Global Tables<br/>us-east-1, eu-west-1, ap-southeast-1]
        DDB_CONFIG[Config Table]
        DDB_SCHEMA[Schema Table]
        DDB_FLAG[FeatureFlag Table]
        S3_AUDIT[S3 Audit Bucket<br/>Versioned, Lifecycle to Glacier]
        S3_EXPORT[S3 Export Bucket]
        KMS[KMS Keys<br/>Per-namespace encryption]
    end

    subgraph Async["Async Layer"]
        EB[EventBridge<br/>Config Change Bus]
        EB_RULES[EventBridge Rules]
        SNS[SNS Topics<br/>Webhook Fan-out]
        SQS_DLQ[SQS Dead Letter Queues]
        STEP_FN[Step Functions<br/>Bulk Import/Export]
        LAMBDA_WEBHOOK[Webhook Dispatcher Lambda]
    end

    subgraph Observability["Observability"]
        CW_METRICS[CloudWatch Metrics<br/>Custom + Embedded]
        CW_LOGS[CloudWatch Logs<br/>Structured JSON]
        XRAY[X-Ray Tracing<br/>API Gateway + Lambda]
        EVIDENTLY[CloudWatch Evidently<br/>Feature Flag Analytics]
        ALARMS[CloudWatch Alarms<br/>SNS → PagerDuty]
        DASHBOARDS[CloudWatch Dashboards]
    end

    Client --> R53
    R53 --> CF
    CF --> WAF
    WAF --> ALB
    ALB --> APIGW
    APIGW --> AUTHZ_LAMBDA
    AUTHZ_LAMBDA --> COGNITO
    AUTHZ_LAMBDA --> IAM

    APIGW --> CFG_GET
    APIGW --> CFG_PUT
    APIGW --> CFG_LIST
    APIGW --> CFG_WATCH
    APIGW --> FF_EVAL
    APIGW --> FF_MGMT
    APIGW --> AUDIT_Q
    APIGW --> IMPORT_EXPORT

    CFG_GET --> ELASTICACHE
    CFG_GET --> DDB_CONFIG
    CFG_PUT --> DDB_CONFIG
    CFG_PUT --> KMS
    CFG_PUT --> EB
    CFG_LIST --> ELASTICACHE
    CFG_LIST --> DDB_CONFIG
    CFG_WATCH --> CONN_REG
    CFG_WATCH --> PUBSUB
    FF_EVAL --> ELASTICACHE
    FF_EVAL --> DDB_FLAG
    FF_MGMT --> DDB_FLAG
    FF_MGMT --> EB
    AUDIT_Q --> S3_AUDIT
    IMPORT_EXPORT --> STEP_FN
    IMPORT_EXPORT --> S3_EXPORT

    CFG_PUT --> DDB_SCHEMA
    CFG_PUT --> ELASTICACHE

    EB --> EB_RULES
    EB_RULES --> PUBSUB
    EB_RULES --> SNS
    EB_RULES --> SQS_DLQ
    EB_RULES --> LAMBDA_WEBHOOK
    SNS --> LAMBDA_WEBHOOK

    CFG_GET -.-> XRAY
    CFG_PUT -.-> XRAY
    FF_EVAL -.-> XRAY
    CFG_GET -.-> CW_METRICS
    CFG_PUT -.-> CW_METRICS
    FF_EVAL -.-> CW_METRICS
    FF_EVAL -.-> EVIDENTLY
    CW_METRICS --> ALARMS
    ALARMS --> SNS
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | Request routing, auth validation, rate limiting, WebSocket upgrade | AWS API Gateway (REST + WebSocket) |
| **Lambda Authorizer** | JWT validation, namespace-scoped policy generation | Lambda (Node.js/Python) |
| **GetConfig Lambda** | Read path: cache-aside from ElastiCache → DynamoDB | Lambda (Go/Rust) |
| **PutConfig Lambda** | Write path: schema validation → KMS encrypt → DynamoDB → EventBridge | Lambda (Go/Rust) |
| **Watch Lambda** | Manage WebSocket connections, Redis Pub/Sub subscription | Lambda (Node.js) + API Gateway WebSocket |
| **EvaluateFlag Lambda** | Feature flag evaluation with targeting rules, consistent hashing | Lambda (Rust) |
| **EventBridge** | Config change event bus, fan-out to Pub/Sub, webhooks, analytics | EventBridge |
| **ElastiCache Redis** | L2 cache, Pub/Sub for watches, connection registry, compiled schemas | Redis 7.x Cluster Mode |
| **DynamoDB Global Tables** | Multi-region active-active config storage, version history | DynamoDB |
| **KMS** | Envelope encryption for secret config values | AWS KMS (multi-region keys) |
| **S3 + Athena** | Immutable audit log storage, SQL querying | S3, Athena |
| **Step Functions** | Orchestrate bulk import/export, schema migration | Step Functions |
| **CloudWatch + X-Ray** | Metrics, logs, traces, alerts, dashboards | CloudWatch, X-Ray |

### Communication Patterns
| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Client → API | Synchronous request/response | HTTPS (REST), WSS (WebSocket) |
| API → Cache | Synchronous | Redis protocol (TLS) |
| API → DynamoDB | Synchronous | AWS SDK (HTTPS) |
| API → EventBridge | Asynchronous (fire-and-forget) | AWS SDK |
| EventBridge → Redis Pub/Sub | Asynchronous (push) | Lambda → Redis PUBLISH |
| EventBridge → Webhooks | Asynchronous (retry + DLQ) | HTTPS |
| Cross-region replication | Asynchronous (DynamoDB managed) | DynamoDB Global Tables |

### Request / Data Flow

**Read Path (GetConfig):**
```
Client → API Gateway → Lambda Authorizer → GetConfig Lambda
    → Check ElastiCache (cache hit: return)
    → Cache miss: Query DynamoDB (strong consistent read)
    → Decrypt if encrypted (KMS)
    → Populate ElastiCache (TTL: 60s)
    → Return response
```

**Write Path (PutConfig):**
```
Client → API Gateway → Lambda Authorizer → PutConfig Lambda
    → Validate JSON Schema (cached compiled validator)
    → Encrypt value if marked secret (KMS GenerateDataKey)
    → Optimistic lock: ConditionExpression on etag
    → Write new version to DynamoDB (transactWrite for version + audit)
    → Invalidate ElastiCache key
    → Publish ConfigChanged event to EventBridge
    → Return new version + etag
```

**Watch Path (Real-time Updates):**
```
Client → API Gateway (WebSocket upgrade) → Watch Lambda
    → Register connection in Redis (connectionId → namespace#keys)
    → Subscribe to Redis Pub/Sub channels (namespace#key)
    → On ConfigChanged event from EventBridge → Lambda publishes to Redis channel
    → Redis pushes to subscribed connections
    → Watch Lambda forwards to client via WebSocket
```

**Feature Flag Evaluation:**
```
Client → API Gateway → EvaluateFlag Lambda
    → Check ElastiCache for flag definition (TTL: 30s)
    → Cache miss: Get from DynamoDB
    → Evaluate targeting rules in order:
        1. User allowlist/blocklist
        2. Attribute matching (tier, region, custom)
        3. Percentage rollout (consistent hash: userId + salt)
    → Return {enabled, variant, reason}
    → Emit evaluation event to EventBridge (async, sampled 10%)
```

### Technology Choices Justification

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Compute** | Lambda | Zero-ops, per-request billing, auto-scales to 100K RPS, native API Gateway integration |
| **Config Store** | DynamoDB Global Tables | Single-digit ms latency, active-active multi-region, automatic scaling, TTL support |
| **Cache** | ElastiCache Redis Cluster | Sub-ms latency, Pub/Sub for watches, Lua scripting for atomic ops, cluster mode for scale |
| **Real-time** | API Gateway WebSocket + Redis Pub/Sub | Managed WebSocket scaling (10K connections/integration), Redis fan-out |
| **Encryption** | KMS Envelope Encryption | Per-namespace keys, automatic rotation, FIPS 140-2, cross-region |
| **Audit Logs** | S3 + Athena | Immutable, cost-effective ($0.023/GB), SQL queries, 7-year retention via lifecycle |
| **Event Bus** | EventBridge | Schema registry, 20+ targets, retry/DLQ, cross-account, 1M events/sec |
| **Feature Flags** | Custom (DynamoDB + Lambda) | Full control over targeting, consistent hashing, integration with config versioning |
| **Observability** | CloudWatch + X-Ray | Native Lambda integration, service map, anomaly detection |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Config Change Propagation

```mermaid
sequenceDiagram
    participant Client
    participant APIGW as API Gateway
    participant Auth as Lambda Authorizer
    participant PutLambda as PutConfig Lambda
    participant KMS
    participant DDB as DynamoDB
    participant Redis as ElastiCache
    participant EB as EventBridge
    participant PubSub as Redis Pub/Sub
    participant WatchLambda as Watch Lambda
    participant Client2 as Watching Client

    Client->>APIGW: PUT /configs/feature.x
    APIGW->>Auth: Validate JWT, check namespace permissions
    Auth-->>APIGW: Allow + namespace scope
    APIGW->>PutLambda: Invoke with payload
    PutLambda->>Redis: Get compiled schema (cache)
    alt Schema not cached
        PutLambda->>DDB: Get schema definition
        PutLambda->>Redis: Cache compiled validator
    end
    PutLambda->>PutLambda: Validate value against schema
    PutLambda->>KMS: GenerateDataKey (if secret)
    PutLambda->>DDB: TransactWrite: new version + audit record
    PutLambda->>Redis: DEL cache key (invalidate)
    PutLambda->>EB: PutEvents(ConfigChanged)
    PutLambda-->>APIGW: Return new version + etag
    APIGW-->>Client: 200 OK

    EB->>PubSub: Lambda target: PUBLISH namespace#key
    PubSub-->>WatchLambda: Push notification
    WatchLambda->>Client2: WebSocket push
```

**Key Guarantees:**
- **Read-your-writes**: PutConfig invalidates cache before returning; subsequent GetConfig reads from DynamoDB
- **Ordering**: EventBridge preserves order per namespace (FIFO via `namespace` as partition key)
- **At-least-once delivery**: Watch Lambda tracks last event ID per connection; reconnection resumes from last ID

### Concurrency Handling

**Optimistic Concurrency Control (OCC):**
- Every `PutConfig` requires `If-Match: <etag>` header
- DynamoDB `ConditionExpression: etag = :expected`
- On conflict (409), client re-reads, merges, retries
- **Rationale**: Config writes are low-frequency (1K WPS); OCC avoids distributed locks

**Feature Flag Evaluation Concurrency:**
- Read-only, no locks needed
- Consistent hashing ensures deterministic evaluation across replicas
- Cache TTL (30s) bounds staleness

**Watch Connection Management:**
- Connection registry in Redis: `HSET connections <connectionId> <namespace#keys>`
- Heartbeat every 30s (ping/pong); stale connections cleaned by TTL
- On Lambda scale-in: connections drain via `onDisconnect` route → rebalance to healthy Lambdas

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| `PutConfig` | **Strong** (linearizable) | Single-writer per key via OCC; DynamoDB strong consistent write |
| `GetConfig` (uncached) | **Strong** | `ConsistentRead: true` on DynamoDB |
| `GetConfig` (cached) | **Eventual** (≤60s TTL) | Cache-aside; invalidated on write |
| `Watch` | **Eventual** (≤500ms) | EventBridge → Redis Pub/Sub → WebSocket |
| `EvaluateFlag` | **Eventual** (≤30s TTL) | Cached flag definition; rollout changes propagate via cache invalidation |
| `Rollback` | **Strong** | Implemented as `PutConfig` with previous value |

**Staleness Budget:**
- Config reads: 60 seconds (cache TTL)
- Feature flag evaluations: 30 seconds (cache TTL)
- Watch notifications: 500 ms (EventBridge + Redis + WebSocket)

### Caching Strategy

| Cache Layer | What | TTL | Invalidation |
|-------------|------|-----|--------------|
| **ElastiCache (L2)** | Config values (decrypted) | 60s | `DEL` on `PutConfig`/`Rollback` |
| **ElastiCache (L2)** | Compiled JSON Schema validators | 24h | `DEL` on schema update |
| **ElastiCache (L2)** | Feature flag definitions | 30s | `DEL` on flag update |
| **API Gateway** | None (pass-through) | N/A | N/A |
| **Client SDK** | In-memory (optional) | Configurable | `Watch` subscription |

**Cache Stampede Prevention:**
- **Request coalescing**: Lua script in Redis `GET` → if miss, one loader fetches, others wait
- **Staggered TTL**: Add random jitter ±10% to TTL
- **Early recomputation**: Background Lambda refreshes hot keys at 50% TTL

### Asynchronous Processing

**EventBridge → Redis Pub/Sub:**
```json
// EventBridge Rule: "ConfigChanges"
{
  "source": "config.service",
  "detail-type": "ConfigChanged",
  "detail": {
    "namespace": "prod/orders-service",
    "key": "feature.new-checkout",
    "version": 5,
    "action": "PUT",
    "timestamp": "2024-01-21T09:15:00Z"
  }
}
```
- **Target**: Lambda `PublishToRedis` (batched, 10 events/invoke)
- **Lambda**: `PUBLISH` to Redis channel `config:{namespace}:{key}`
- **Retry**: 3 attempts, exponential backoff (1s, 2s, 4s)
- **DLQ**: SQS for failed publishes (alert on depth > 0)

**Webhook Dispatch:**
- EventBridge → SNS (fan-out) → Lambda `DispatchWebhook`
- Per-webhook: retry 5x (1m, 5m, 15m, 1h, 6h), signature verification (HMAC-SHA256)
- DLQ after max retries → manual replay via admin API

**Bulk Import/Export (Step Functions):**
```
Import: S3 (YAML) → Validate (Lambda) → Transform → BatchWrite (DDB) → Audit → Notify
Export: Scan DDB (parallel segments) → Serialize → S3 multipart → Presigned URL → Notify
```

### Failure Scenarios

| Scenario | Detection | Mitigation | Recovery |
|----------|-----------|------------|----------|
| **DynamoDB regional outage** | CloudWatch alarm (Throttles, Errors) | Global Tables: reads/writes route to healthy region | Automatic (DynamoDB managed) |
| **ElastiCache node failure** | Redis `CLUSTER FAIL` / CloudWatch | Multi-AZ replication; client retries with new endpoint | Auto-failover (<30s) |
| **Lambda throttling** | `Throttles` metric | Provisioned concurrency (500 baseline) + reserved concurrency | Auto-scale (1K burst) |
| **WebSocket connection storm** | `ConnectionCount` spike | Jittered reconnect (client SDK); drain API Gateway stage | Gradual reconnect over 5min |
| **KMS key unavailable** | `KMSThrottling` / `AccessDenied` | Cache data keys (5min); fallback to regional key | Retry with backoff |
| **EventBridge delay** | `EventDeliveryLatency` > 1s | Alert; fallback polling for watches (30s interval) | Auto-recovers |
| **Schema validation bug** | 400 errors spike | Canary deploy; schema versioning; rollback via admin API | Hotfix deploy |

### Bottleneck Analysis

| Bottleneck | Cause | Solution |
|------------|-------|----------|
| **Hot config key** (e.g., `feature.maintenance-mode`) | 100K RPS on single key | 1. ElastiCache read replicas (read-only endpoints)<br>2. Client SDK local cache (10s TTL)<br>3. Request coalescing in Redis Lua |
| **Watch connection scale** | 50K+ persistent connections | 1. API Gateway WebSocket (10K/integration, multi-stage)<br>2. Connection registry sharding in Redis<br>3. Lambda provisioned concurrency for `onConnect`/`onDisconnect` |
| **Audit log write volume** | 10M events/day | 1. Async fire-and-forget to EventBridge → S3<br>2. Batch writes (100 events/putObject)<br>3. Partition by namespace/date for Athena |
| **Schema validation latency** | Complex JSON Schema (regex, dependencies) | 1. Pre-compile validators (ajv) cached in Redis<br>2. Async validation for non-blocking paths (audit only) |
| **Cross-region replication lag** | DynamoDB Global Tables async | 1. Accept eventual consistency (typically <1s)<br>2. Read-your-writes via sticky region (client affinity)<br>3. `ConsistentRead` for critical paths |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism | Limits |
|-------|-------------------|--------|
| **API Gateway** | Automatic (10K RPS default, quota increase to 100K+) | Regional soft limit |
| **Lambda** | Automatic (1K concurrent default, quota to 100K+) | Account concurrency limit |
| **ElastiCache** | Add shards (cluster mode); read replicas | 500 nodes/cluster, 90 shards |
| **DynamoDB** | Automatic (on-demand) or provisioned + autoscaling | 40K RCU/WCU per partition |
| **EventBridge** | Automatic (1M events/sec default) | PutEvents quota |
| **S3** | Unlimited | 3,500 PUT/5,500 GET per prefix |

**Scaling Triggers:**
- Lambda: Provisioned concurrency for `GetConfig` (500), `PutConfig` (100), `Watch` (200)
- ElastiCache: Target 70% CPU / 60% memory; add shard when exceeded
- DynamoDB: On-demand mode (pay-per-request) for unpredictable traffic

### Load Balancing
- **API Gateway**: Built-in load balancing across Lambda invocations
- **ElastiCache**: Client-side (SDK) smart routing via cluster slots
- **DynamoDB**: Request router partitions by PK hash
- **Cross-region**: Route53 latency-based routing + health checks

### Fault Tolerance

| Component | Redundancy | Failover Time | Data Loss |
|-----------|------------|---------------|-----------|
| **API Gateway** | Multi-AZ (3+) | < 1 min | None |
| **Lambda** | Multi-AZ (runs in 3 AZs) | Immediate (stateless) | None |
| **ElastiCache** | Multi-AZ replication group | < 30s (automatic) | None (sync replication) |
| **DynamoDB Global Tables** | 3 regions, multi-AZ each | < 1 min (DNS) | < 1s (async replication) |
| **EventBridge** | Multi-AZ | < 1 min | None (durable) |
| **S3** | 3 AZs + cross-region replication | Immediate | None |

**Graceful Degradation:**
- Cache unavailable → Direct DynamoDB reads (latency +5ms, capacity OK)
- Watch unavailable → Client falls back to polling (30s interval)
- EventBridge delayed → Config writes succeed; watches eventually consistent
- KMS unavailable → Cached data keys (5min TTL); new encrypts queue locally

### Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 5 min | Multi-region active-active; Route53 failover |
| **RPO (Recovery Point Objective)** | < 1 sec | DynamoDB Global Tables async replication |
| **Backup** | Daily | DynamoDB PITR (35 days); S3 versioning + Cross-Region Replication |
| **DR Drill** | Quarterly | Failover to secondary region; validate reads/writes/watches |

**Multi-Region Strategy:**
- **Primary**: us-east-1 (writes preferred for lower latency to CI/CD)
- **Secondary**: eu-west-1, ap-southeast-1 (read replicas + failover)
- **Routing**: Route53 latency-based + health checks on `/health` endpoint
- **Data**: DynamoDB Global Tables (last-writer-wins by timestamp)
- **Conflict Resolution**: Vector clocks in config metadata (future enhancement)

### Performance Optimization

| Optimization | Impact |
|--------------|--------|
| **Lambda SnapStart** (Java/Python) | Cold start < 500ms → < 100ms |
| **Provisioned Concurrency** | Eliminates cold starts for hot paths |
| **ElastiCache Read Replicas** | 5x read throughput for hot keys |
| **DynamoDB On-Demand** | No capacity planning; handles spikes |
| **Request Coalescing (Redis Lua)** | Prevents stampede on cache miss |
| **Compiled Schema Cache** | Validation < 1ms vs 10ms interpreted |
| **Connection Pooling (SDK)** | Reuses HTTP/2 connections |
| **Compression (gzip)** | 70% payload reduction for large configs |

---

## 9. Security & Data Protection

### Authentication
- **Human users**: OIDC (Cognito, Okta, Azure AD) → JWT with `namespace` claims
- **Services**: IAM roles for service accounts (IRSA) → STS AssumeRole → JWT
- **CI/CD**: OIDC token exchange (GitHub Actions, GitLab) → short-lived credentials
- **Token validation**: Lambda Authorizer (cached 5min) → JWKS verification

### Authorization
**RBAC Model:**
| Role | Namespaces | Actions |
|------|------------|---------|
| `PlatformAdmin` | `*` | `*` |
| `ServiceOwner` | `owned/*` | `read`, `write`, `delete`, `manageFlags` |
| `Developer` | `dev/*, staging/*` | `read`, `proposeWrite` (PR workflow) |
| `Viewer` | `assigned/*` | `read` |
| `CICDPipeline` | `prod/*` | `read` (deploy-time only) |

**ABAC for Feature Flags:**
- Policies evaluate `principal.tags`, `resource.tags`, `context.attributes`
- Example: `allow evaluate if principal.team == resource.ownerTeam`

### Data Encryption
| State | Mechanism | Key Management |
|-------|-----------|----------------|
| **In Transit** | TLS 1.3 (API Gateway, ALB, ElastiCache, DynamoDB) | AWS managed certs (ACM) |
| **At Rest (Config Values)** | Envelope Encryption: AES-256-GCM | KMS Customer Managed Keys (per namespace) |
| **At Rest (Audit Logs)** | SSE-S3 (AES-256) | AWS managed key |
| **At Rest (DynamoDB)** | SSE-DynamoDB (AES-256) | AWS managed key + optional CMK |
| **At Rest (ElastiCache)** | In-transit encryption + at-rest (EBS) | AWS managed |

**Secret Handling:**
- Config values marked `encrypted: true` → KMS `GenerateDataKey` → encrypt value → store ciphertext + encrypted DEK
- Decryption: KMS `Decrypt` (DEK) → AES-GCM decrypt (value)
- Data keys cached in Lambda memory (5min TTL) to reduce KMS calls

### PII / Sensitive Data
- **Config values**: May contain connection strings, API keys → encrypted at rest
- **Audit logs**: Principal IDs, IPs → pseudonymized after 90 days (hash + salt)
- **Feature flag contexts**: User attributes → not logged; only flag key + variant + reason
- **Data minimization**: Only store what's needed for evaluation; no raw PII in configs

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **Rate limiting** | API Gateway usage plans: 10K req/min per client; burst 5K |
| **DDoS** | WAF rate rules + Shield Advanced |
| **Config spam** | Write quota: 100 writes/min per namespace; schema validation rejects large values (>100KB) |
| **Watch abuse** | Max 100 connections per client IP; idle timeout 5min |
| **Schema DoS** | Max schema size 50KB; compilation timeout 100ms; regex complexity limit |

### Audit Logging
- **All mutations**: `PutConfig`, `DeleteConfig`, `Rollback`, `PutSchema`, `PutFlag`, `EvaluateFlag` (sampled)
- **Immutable**: Written to S3 via EventBridge → Firehose → S3 (append-only)
- **Integrity**: SHA-256 hash chain per namespace; verified on read
- **Retention**: 7 years (S3 Object Lock compliance mode)
- **Query**: Athena (partitioned by namespace, date); CloudWatch Logs Insights for recent

---

## 10. Observability & Operations

### Metrics
| Metric | Dimension | Target | Alert |
|--------|-----------|--------|-------|
| `GetConfig.Latency.p99` | namespace, region | < 50ms | > 100ms for 5min |
| `PutConfig.Latency.p99` | namespace, region | < 100ms | > 200ms for 5min |
| `Watch.PropagationLatency` | namespace | < 500ms | > 1s for 5min |
| `Cache.HitRate` | cacheType (config, schema, flag) | > 95% | < 90% for 10min |
| `DynamoDB.Throttles` | table, operation | 0 | > 0 for 1min |
| `Lambda.Errors` | function, errorType | < 0.1% | > 1% for 5min |
| `Lambda.Throttles` | function | 0 | > 0 for 1min |
| `EventBridge.DeliveryLatency` | rule | < 200ms | > 1s for 5min |
| `WebSocket.Connections` | stage | < 80% quota | > 90% quota |
| `KMS.Throttles` | key | 0 | > 0 for 1min |
| `AuditLog.Lag` | namespace | < 1min | > 5min |

### Logging
- **Format**: Structured JSON (ECS format)
- **Fields**: `timestamp`, `level`, `service`, `traceId`, `spanId`, `namespace`, `key`, `version`, `principal`, `action`, `durationMs`, `result`
- **Sampling**: 100% errors/warn; 10% info/debug (adaptive via X-Ray)
- **Correlation**: `traceId` propagated via `X-Amzn-Trace-Id` header
- **Retention**: CloudWatch Logs 30 days → S3 1 year → Glacier 7 years

### Distributed Tracing
- **X-Ray**: Enabled on API Gateway, Lambda, DynamoDB, ElastiCache
- **Annotations**: `namespace`, `key`, `version`, `cacheHit`, `encrypted`
- **Service Map**: Visualize config service → dependencies
- **Trace Retention**: 30 days (extended for error traces)

### Alerting
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `ConfigReadLatencyHigh` | p99 > 100ms for 5min | Warning | Check ElastiCache health, DynamoDB throttles |
| `ConfigWriteLatencyHigh` | p99 > 200ms for 5min | Warning | Check KMS, DynamoDB, Lambda concurrency |
| `WatchPropagationDelayed` | p99 > 1s for 5min | Critical | Check EventBridge, Redis Pub/Sub, Lambda errors |
| `CacheHitRateLow` | < 90% for 10min | Warning | Check cache invalidation storms, TTL settings |
| `DynamoDBThrottled` | > 0 for 1min | Critical | Check on-demand vs provisioned, hot keys |
| `LambdaThrottled` | > 0 for 1min | Critical | Increase concurrency quota, provisioned concurrency |
| `WebSocketConnectionsHigh` | > 90% quota | Warning | Add API Gateway stage, check connection leaks |
| `AuditLogLagHigh` | > 5min | Warning | Check Firehose/S3, EventBridge DLQ |

### Operational Recovery
| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **Stale config served** | Check cache invalidation event in EventBridge; verify Redis DEL | Manual `FLUSHDB` on affected shard; verify version |
| **Watch not receiving updates** | Check connection registry; verify Redis Pub/Sub subscription | Reconnect client; check Lambda `onDisconnect` cleanup |
| **Feature flag not evaluating** | Check flag definition in DynamoDB; verify cache TTL | Invalidate flag cache; check targeting rule syntax |
| **Schema validation failing** | Check compiled validator cache; verify schema definition | Recompile schema; check JSON Schema draft compliance |
| **Cross-region inconsistency** | Compare versions across regions via `ListVersions` | Force sync via admin API; check Global Table replication metrics |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale | Alternatives Considered |
|----------|--------|-----------|-------------------------|
| **Config Store** | DynamoDB Global Tables | Active-active multi-region, single-digit ms, serverless, TTL | Cassandra (ops burden), Aurora (cross-region lag), etcd (no multi-region) |
| **Real-time Push** | API Gateway WebSocket + Redis Pub/Sub | Managed scaling, native auth integration, 10K conn/integration | AppSync (GraphQL overhead), self-managed WebSocket on ECS (ops) |
| **Cache** | ElastiCache Redis Cluster | Sub-ms, Pub/Sub, Lua scripting, cluster mode | DAX (DynamoDB only, no Pub/Sub), self-managed Redis (ops) |
| **Schema Validation** | Pre-compiled AJV validators in Redis | <1ms validation, cached, versioned | Inline validation (slow), sidecar validator (complexity) |
| **Encryption** | KMS Envelope Encryption per namespace | Key isolation, automatic rotation, audit trail | Client-side encryption (key distribution), single key (blast radius) |
| **Audit Logs** | S3 + Athena | Immutable, cost-effective, SQL queries, 7yr retention | CloudWatch Logs (expensive retention), DynamoDB (cost), Kafka (ops) |
| **Feature Flags** | Custom (DynamoDB + Lambda) | Full targeting control, consistent hashing, config integration | LaunchDarkly (cost), Unleash (self-hosted), AWS AppConfig (limited targeting) |
| **Versioning** | Monotonic integer per key (not semver in DB) | Simple ordering, OCC support, efficient storage | Semantic version strings (complex comparison), Git-style SHA (no ordering) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **etcd / Consul** | No native multi-region active-active; operational complexity; not serverless |
| **AWS AppConfig** | Limited targeting rules; no schema validation; no version history/rollback; no watch API |
| **GitOps (config in Git)** | No real-time propagation; PR latency; no runtime feature flag evaluation |
| **ZooKeeper** | Operational burden; no multi-region; Java heap issues at scale |
| **PostgreSQL + Logical Replication** | Cross-region lag; connection pooling complexity; no native TTL |
| **gRPC streaming instead of WebSocket** | Browser support; API Gateway native WebSocket; firewall/proxy compatibility |
| **Polling instead of Push** | 50K clients × 30s = 1.6K QPS baseline; push is 10x more efficient |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **DynamoDB 400KB item limit** | Config values > 400KB not supported | Chunk large configs; reference S3 for blobs |
| **API Gateway 10K WebSocket/integration** | Requires multiple stages for >10K connections | Shard by namespace; Route53 weighted routing |
| **EventBridge 1MB event limit** | Large config diffs truncated | Send key+version only; clients fetch full value |
| **Lambda 15min timeout** | Bulk import/export may exceed | Use Step Functions with Lambda workers |
| **KMS 10K req/sec quota** | High encrypt/decrypt volume | Data key caching (5min); request quota increase |
| **ElastiCache Redis single-threaded** | CPU bottleneck on complex Lua | Offload to Lambda; use Redis 7.2+ multi-threaded I/O |

### Future Improvements

1. **GitOps Integration**: Bidirectional sync with Git repos (ArgoCD/Flux webhook)
2. **Config Drift Detection**: Periodic scan of running services vs desired config
3. **ML-based Anomaly Detection**: Flag unusual config changes (entropy, frequency)
4. **Progressive Delivery**: Native canary/blue-green config rollout with metrics gates
5. **Policy Engine (OPA)**: Admission control for config changes (e.g., "no prod DB password changes without approval")
6. **Config Lineage**: Track which service owns which config; impact analysis on change
7. **Edge Caching**: CloudFront Functions for ultra-low-latency config reads at edge
8. **WebAssembly Validators**: Custom validation logic (CEL, Rego) compiled to WASM

---

## Interview Summary

### Core Architectural Decisions
1. **DynamoDB Global Tables** for multi-region active-active config storage with single-digit ms latency and automatic failover
2. **API Gateway WebSocket + ElastiCache Redis Pub/Sub** for managed real-time push to 50K+ concurrent connections
3. **KMS Envelope Encryption per namespace** for secret isolation with automatic key rotation and audit trail
4. **EventBridge as central event bus** for decoupled change propagation to watches, webhooks, audit logs, analytics
5. **Cache-aside with request coalescing** (Redis Lua) for 95%+ hit rate and stampede prevention on hot keys

### Biggest Technical Challenges
1. **Real-time propagation at scale**: 50K WebSocket connections with sub-500ms fan-out → solved by Redis Pub/Sub sharding + EventBridge partitioning
2. **Read-your-writes consistency with caching**: Cache invalidation race conditions → solved by synchronous DEL before write acknowledgment
3. **Multi-region conflict resolution**: Last-writer-wins by timestamp → vector clocks planned for future
4. **Schema validation performance**: Complex JSON Schema → pre-compiled AJV validators cached in Redis (24h TTL)
5. **Audit log volume**: 10M events/day → async Firehose → S3 + Athena partitioning

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Latency** | Eventual for reads (60s TTL), Strong for writes | Stale reads possible; mitigated by watch for critical paths |
| **Push vs Pull** | Push (WebSocket) for watches | Connection management complexity; mitigated by managed API Gateway |
| **Build vs Buy (Feature Flags)** | Custom (DynamoDB + Lambda) | Vendor features (experimentation, UI); gained full control + cost savings |
| **Serverless vs Containers** | Lambda for all compute | Cold starts (mitigated by SnapStart + Provisioned Concurrency); 15min timeout |

### Potential Follow-up Questions
1. **How would you handle a "config storm" where 1000 services update configs simultaneously?**
   - Rate limiting per namespace (100 writes/min), batch API, priority queue for critical updates
2. **What if a service reads a stale config and crashes?**
   - Watch API for critical configs; client SDK local cache with TTL; health checks detect drift
3. **How do you prevent a bad config from taking down all services?**
   - Schema validation, canary deployment (feature flags), rollback API, config diff preview
4. **How would you implement "config inheritance" (base → env → region)?**
   - Resolve at read time: merge base + env + region overrides; cache merged result
5. **What's the disaster recovery plan for a region loss?**
   - Route53 failover to healthy region; DynamoDB Global Tables serve reads/writes; RTO < 5min, RPO < 1s
6. **How do you handle schema evolution without breaking existing configs?**
   - Schema versioning; backward-compatible changes only; migration via Step Functions
7. **How would you add support for "config templates" with variable substitution?**
   - Template engine (Jinja2/Handlebars) in PutConfig Lambda; resolve secrets via KMS at render time
8. **What metrics would you use to detect "config drift" across services?**
   - Compare desired config (in service) vs actual config (in store) via periodic agent scan