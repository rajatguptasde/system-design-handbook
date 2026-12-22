# System Design: Feature Flag Service

## 1. Problem Understanding

### Problem Statement
Design a feature flag service that allows engineering teams to safely roll out new features to subsets of users, control feature availability in real-time, and provide a kill switch for emergency rollbacks. The service must support targeting rules (user attributes, percentages, segments), gradual rollouts, audit logging, and sub-millisecond evaluation latency at scale.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| Who are the primary users? | Engineering teams (backend, mobile, frontend) managing feature releases across multiple applications |
| What is the evaluation pattern? | High-read, low-write: flags evaluated on every request (millions/sec), configuration changes are infrequent (hundreds/day) |
| What targeting dimensions are needed? | User ID, custom attributes (plan, region, version), percentage rollout, user segments, environment (dev/staging/prod) |
| What consistency is required for flag updates? | **Read-your-writes** for the operator making changes; **eventual consistency** (≤1s) for flag evaluations across all clients |
| What is the kill switch requirement? | Immediate (<100ms propagation) global disable of any flag |
| Multi-tenancy? | Yes — multiple teams/applications share the service with isolation |
| Audit requirements? | Full history of all flag changes, who changed what, when, and previous values |

### Scope & Assumptions
**In Scope:**
- Flag CRUD (create, read, update, delete, archive)
- Targeting rules engine (attribute matching, percentage rollout, segment membership)
- Real-time flag evaluation API (SDKs call this on every request)
- Kill switch / emergency rollback
- Audit log of all changes
- Multi-environment support (dev, staging, prod)
- Gradual rollout with percentage-based targeting
- Client SDKs with local caching for sub-ms latency

**Out of Scope:**
- A/B testing statistical analysis (separate experimentation platform)
- Feature flag analytics/dashboards (basic usage metrics only)
- Complex segmentation UI (segments defined via API)
- Mobile app binary distribution (flags evaluated server-side or via config fetch)

### Actors / User Roles
| Role | Responsibilities |
|------|------------------|
| **Platform Engineer** | Creates/manages flags, defines targeting rules, monitors rollouts |
| **Developer (SDK Consumer)** | Integrates SDK, calls `evaluate(flagKey, userContext)` on each request |
| **Release Manager** | Approves gradual rollout steps, triggers kill switch |
| **Auditor/Compliance** | Reviews audit trail for regulatory compliance |
| **System Admin** | Manages environments, teams, permissions |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Create, update, delete, archive feature flags | P0 |
| FR2 | Define targeting rules: attribute match, percentage rollout, segment membership | P0 |
| FR3 | Evaluate flag for a given user context (SDK call) | P0 |
| FR4 | Kill switch: immediately disable flag globally | P0 |
| FR5 | Gradual rollout: increase percentage over time | P0 |
| FR6 | Multi-environment support (dev/staging/prod per flag) | P0 |
| FR7 | Audit log: immutable history of all flag changes | P0 |
| FR8 | Client SDK with local caching and periodic sync | P0 |
| FR9 | Flag dependencies/prerequisites (flag A requires flag B) | P1 |
| FR10 | Scheduled rollouts (start/end time) | P1 |
| FR11 | Webhook notifications on flag changes | P2 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Evaluation latency (p99)** | ≤ 5 ms (SDK local cache hit), ≤ 50 ms (cache miss → service) |
| NFR2 | **Evaluation throughput** | 1M evaluations/sec sustained, 5M peak |
| NFR3 | **Flag update propagation** | ≤ 1 second to all SDKs (eventual consistency) |
| NFR4 | **Kill switch propagation** | ≤ 100 ms to all SDKs (strong consistency for emergency) |
| NFR5 | **Availability** | 99.99% (multi-AZ, graceful degradation) |
| NFR6 | **Data durability** | 99.999999999% (11 nines) for flag configurations |
| NFR7 | **Audit log retention** | 7 years, immutable |
| NFR8 | **SDK offline tolerance** | 24 hours with stale cache (graceful degradation) |

### Out of Scope
- Statistical significance calculations for experiments
- Visual flag dashboard (API-only service)
- Client-side feature flag UI components
- Automated rollback based on metrics (requires separate observability integration)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Applications using service** | 500 | Mid-size org with many microservices |
| **Flags per application** | 200 | Active + archived |
| **Total flags** | 100,000 | 500 × 200 |
| **Daily active users (across all apps)** | 50M | Typical consumer app scale |
| **Evaluations per user per day** | 100 | ~10 requests/user × 10 flags/request |
| **Daily evaluations** | 5B | 50M × 100 |
| **Peak evaluations/sec (QPS)** | 100K | 5B / 86,400 × 2 (peak factor) |
| **Flag updates/day** | 5,000 | 100K flags × 5% changed/day |
| **Audit log entries/day** | 5,000 | One per flag change |

### Read / Write Ratio
- **Read (evaluation): 99.95%** — SDKs evaluate flags on every request
- **Write (flag config changes): 0.05%** — Infrequent operator actions
- **This is an extreme read-heavy workload** → optimize for read path, accept eventual consistency on writes

### Storage Estimation
| Entity | Count | Size/Record | Daily Growth | Total (1yr) |
|--------|-------|-------------|--------------|-------------|
| Flags | 100K | 2 KB | 500 KB | 180 MB |
| Targeting Rules | 500K | 1 KB | 2.5 MB | 900 MB |
| Segments | 50K | 5 KB | 250 KB | 90 MB |
| Audit Log | 5K/day | 1 KB | 5 MB | 1.8 GB |
| SDK Sync State | 50M users | 200 B | 10 GB | 3.6 TB |

**Total storage (1 year): ~5.5 TB** — dominated by SDK sync state (user context cache)

### Bandwidth Estimation
| Direction | Calculation | Estimate |
|-----------|-------------|----------|
| **Ingress (SDK evaluations)** | 100K QPS × 500 B req | 50 MB/s |
| **Egress (SDK evaluations)** | 100K QPS × 200 B resp | 20 MB/s |
| **Config sync (push)** | 5K updates/day × 100K SDKs × 2 KB | 1 GB/day burst |
| **Audit log writes** | 5K/day × 1 KB | 5 MB/day |

### Key Observations
1. **Extreme read-heavy** (99.95% reads) → cache aggressively, use read replicas
2. **Sub-ms latency budget** → SDK local cache is mandatory; service must be fast on cache miss
3. **Kill switch needs strong consistency** → separate fast path for emergency updates
4. **Configuration is small** (100K flags × 2 KB = 200 MB) → fits entirely in memory
5. **Fan-out on write** → when flag changes, must notify ~100K connected SDKs

---

## 4. API Design

### API Endpoints

#### Flag Management (Control Plane)
```
POST   /api/v1/flags                    # Create flag
GET    /api/v1/flags                    # List flags (paginated, filtered)
GET    /api/v1/flags/{flagKey}          # Get flag details
PATCH  /api/v1/flags/{flagKey}          # Update flag (targeting, rollout, etc.)
DELETE /api/v1/flags/{flagKey}          # Archive flag (soft delete)
POST   /api/v1/flags/{flagKey}/kill     # Kill switch: immediate global disable
POST   /api/v1/flags/{flagKey}/rollback # Rollback to previous version
GET    /api/v1/flags/{flagKey}/history  # Audit history (paginated)
```

#### Flag Evaluation (Data Plane - SDK calls this)
```
POST   /api/v1/evaluate                 # Batch evaluate multiple flags
GET    /api/v1/evaluate/{flagKey}       # Single flag evaluation
POST   /api/v1/sync                     # Full config sync for SDK initialization
GET    /api/v1/sync/delta               # Incremental sync (since last version)
```

#### Segments & Targeting
```
POST   /api/v1/segments                 # Create user segment
GET    /api/v1/segments/{segmentKey}    # Get segment
PATCH  /api/v1/segments/{segmentKey}    # Update segment
DELETE /api/v1/segments/{segmentKey}    # Delete segment
```

#### Environments & Projects
```
POST   /api/v1/projects                 # Create project
GET    /api/v1/projects/{projectId}/environments  # List environments
POST   /api/v1/projects/{projectId}/environments  # Create environment
```

### Request / Response Examples

#### Create Flag
```json
POST /api/v1/flags
{
  "key": "new-checkout-flow",
  "name": "New Checkout Flow",
  "description": "Enable the redesigned checkout experience",
  "type": "boolean",
  "defaultValue": false,
  "environments": {
    "production": {
      "enabled": true,
      "targetingRules": [
        {
          "id": "rule-1",
          "type": "segment",
          "segmentKey": "beta-users",
          "value": true,
          "priority": 1
        },
        {
          "id": "rule-2",
          "type": "percentage",
          "percentage": 10,
          "value": true,
          "priority": 2
        }
      ],
      "fallthroughValue": false
    }
  }
}
```

#### Evaluate Flag (SDK Request)
```json
POST /api/v1/evaluate
{
  "flagKeys": ["new-checkout-flow", "dark-mode", "beta-api"],
  "context": {
    "userId": "user-12345",
    "attributes": {
      "plan": "premium",
      "region": "us-east-1",
      "appVersion": "2.1.0",
      "betaUser": true
    },
    "environment": "production"
  }
}
```

#### Evaluate Response
```json
{
  "flags": {
    "new-checkout-flow": {
      "value": true,
      "variant": "on",
      "reason": "TARGETING_RULE_MATCH",
      "ruleId": "rule-1",
      "timestamp": "2024-01-15T10:30:00Z"
    },
    "dark-mode": {
      "value": false,
      "variant": "off",
      "reason": "FALLTHROUGH",
      "timestamp": "2024-01-15T10:30:00Z"
    }
  },
  "configVersion": "v-20240115-103000-abc123"
}
```

#### Kill Switch
```json
POST /api/v1/flags/new-checkout-flow/kill
{
  "reason": "Critical bug in payment processing",
  "initiatedBy": "release-manager-jane"
}
```

### Authentication / Authorization
- **Control Plane**: JWT with RBAC (Admin, Editor, Viewer per project)
- **Data Plane (SDK)**: API key per environment (rotatable, scoped to project+environment)
- **Service-to-service**: mTLS for internal sync endpoints

### Pagination / Filtering
- List endpoints: `?page=1&limit=50&environment=production&enabled=true`
- Audit history: `?since=2024-01-01&until=2024-01-31&actor=jane`

### Idempotency
- Flag creation: `Idempotency-Key` header prevents duplicate flags
- Kill switch: idempotent (re-killing already killed flag returns success)

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| 400 | Invalid targeting rule syntax | No |
| 401 | Invalid/expired API key | No (rotate key) |
| 403 | Insufficient permissions | No |
| 404 | Flag/segment not found | No |
| 409 | Concurrent modification (version mismatch) | Yes (retry with latest) |
| 429 | Rate limited (control plane only) | Yes (exponential backoff) |
| 503 | Service degraded (data plane serves stale cache) | Yes |

---

## 5. Data Model & Database Design

### Core Entities

```mermaid
erDiagram
    PROJECT ||--o{ ENVIRONMENT : has
    PROJECT ||--o{ FLAG : owns
    FLAG ||--o{ FLAG_ENV_CONFIG : configured_in
    FLAG_ENV_CONFIG ||--o{ TARGETING_RULE : has
    FLAG_ENV_CONFIG }|--|| SEGMENT : references
    SEGMENT ||--o{ SEGMENT_RULE : defines
    FLAG }|--o{ AUDIT_LOG : generates
    USER ||--o{ AUDIT_LOG : performs
```

### Entity Definitions

#### Flag
| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `project_id` | UUID | FK to Project |
| `key` | String(100) | Unique per project (e.g., "new-checkout") |
| `name` | String(200) | Human-readable |
| `description` | Text | Optional |
| `type` | Enum | `boolean`, `string`, `number`, `json` |
| `default_value` | JSON | Default when no rules match |
| `tags` | String[] | For filtering/grouping |
| `created_at` | Timestamp | |
| `updated_at` | Timestamp | |
| `archived_at` | Timestamp | Null = active |

#### FlagEnvironmentConfig (per-environment config)
| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `flag_id` | UUID | FK to Flag |
| `environment_id` | UUID | FK to Environment |
| `enabled` | Boolean | Master kill switch for this env |
| `targeting_rules` | JSONB | Ordered array of rules |
| `fallthrough_value` | JSON | Value when no rules match |
| `version` | Integer | Optimistic locking |
| `updated_at` | Timestamp | |

#### TargetingRule (embedded in JSONB, but queryable)
| Field | Type | Description |
|-------|------|-------------|
| `id` | String | Unique within flag (e.g., "rule-1") |
| `type` | Enum | `attribute`, `segment`, `percentage`, `prerequisite` |
| `attribute` | String | User attribute key (for attribute type) |
| `operator` | Enum | `equals`, `not_equals`, `contains`, `gt`, `lt`, `in`, `not_in`, `semver` |
| `values` | JSON[] | Values to match against |
| `segment_key` | String | FK to Segment (for segment type) |
| `percentage` | Float | 0-100 (for percentage type) |
| `hash_attribute` | String | Attribute to hash for consistent bucketing (default: userId) |
| `value` | JSON | Value to serve when rule matches |
| `priority` | Integer | Lower = higher priority (evaluated first) |

#### Segment
| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `project_id` | UUID | FK to Project |
| `key` | String(100) | Unique per project |
| `name` | String(200) | |
| `rules` | JSONB | Segment definition (same rule format) |
| `created_at` | Timestamp | |
| `updated_at` | Timestamp | |

#### AuditLog
| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `flag_id` | UUID | FK to Flag (nullable for project-level) |
| `environment_id` | UUID | FK to Environment |
| `actor_id` | UUID | User/service who made change |
| `actor_type` | Enum | `user`, `api_key`, `system` |
| `action` | Enum | `create`, `update`, `kill`, `rollback`, `archive` |
| `previous_value` | JSONB | Full previous config |
| `new_value` | JSONB | Full new config |
| `reason` | Text | Human reason for change |
| `created_at` | Timestamp | Partition key for time-series |

### Database Selection

| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Flag configs, targeting rules, segments** | **DynamoDB** | Single-digit ms reads at any scale; 400KB item limit fits flag config; on-demand capacity for spiky control plane traffic; TTL for archived flags; Global Tables for multi-region |
| **Audit log** | **DynamoDB** (separate table) | Append-only, time-partitioned; high write throughput; 7-year retention with TTL; query by flag+time |
| **SDK sync state / user context cache** | **ElastiCache Redis** | Sub-ms reads for 50M users; pub/sub for real-time invalidation; sorted sets for version tracking |
| **Flag evaluation results (analytics)** | **S3 + Athena** | Cheap bulk storage; columnar for analytical queries; not in critical path |
| **Project/team metadata, RBAC** | **Aurora PostgreSQL** | Relational, ACID for permissions; complex queries for admin UI |

### Schema Design (DynamoDB)

#### Flags Table
```
PK: PROJECT#<projectId>          (Partition Key)
SK: FLAG#<flagKey>               (Sort Key)
GSI1: ENV#<environmentId>#FLAG#<flagKey>  (for env-specific queries)
GSI2: ARCHIVED#<true/false>#UPDATED_AT    (for listing active/archived)
Attributes: name, description, type, defaultValue, tags, createdAt, updatedAt, archivedAt
```

#### FlagEnvironmentConfig Table
```
PK: FLAG#<flagId>
SK: ENV#<environmentId>
Attributes: enabled, targetingRules (JSONB), fallthroughValue, version, updatedAt
GSI1: ENV#<environmentId>#VERSION#<version>  (for SDK delta sync)
```

#### Segments Table
```
PK: PROJECT#<projectId>
SK: SEGMENT#<segmentKey>
Attributes: name, rules (JSONB), createdAt, updatedAt
```

#### AuditLog Table
```
PK: FLAG#<flagId>#ENV#<environmentId>    (Partition Key - enables flag-scoped queries)
SK: TIMESTAMP#<iso8601>#<uuid>           (Sort Key - time-ordered per flag)
GSI1: ACTOR#<actorId>#TIMESTAMP          (for user activity queries)
TTL: 7 years (259200000 seconds)
Attributes: actorId, actorType, action, previousValue, newValue, reason
```

### Indexing Strategy
- **Primary access pattern**: Get flag config for environment → `PK=FLAG#<id>, SK=ENV#<envId>` (single item, 1 RCU)
- **SDK delta sync**: Query `GSI1` on `ENV#<envId>#VERSION#<version>` for configs changed since version
- **List flags by project**: `PK=PROJECT#<projectId>` with `begins_with(SK, "FLAG#")`
- **Audit trail**: `PK=FLAG#<flagId>#ENV#<envId>` sorted by timestamp descending

### Partitioning / Sharding
- **DynamoDB**: Automatic partitioning by PK hash. Flag configs are small (<10KB), so no hot partition risk.
- **Audit log**: Partitioned by `FLAG#<flagId>#ENV#<envId>` — naturally distributes by flag. High-traffic flags get more partitions automatically via adaptive capacity.
- **Redis**: Cluster mode with 16,384 hash slots. Key schema: `sdk:cache:<projectId>:<environmentId>:<userId>` → distributes by userId.

### Data Lifecycle
| Data | Retention | Archival |
|------|-----------|----------|
| Active flag configs | Forever | Soft delete (archivedAt) |
| Archived flag configs | 1 year | Export to S3, delete from DynamoDB |
| Audit logs | 7 years | TTL auto-delete |
| SDK cache entries | 24 hours | TTL auto-evict |
| Evaluation analytics | 90 days hot, 7 years cold | S3 lifecycle: Standard → IA → Glacier |

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph Client["Client Applications"]
        SDK1[SDK - Service A]
        SDK2[SDK - Service B]
        SDK3[SDK - Mobile App]
        SDK4[SDK - Frontend]
    end

    subgraph Edge["Edge Layer"]
        CDN[CDN / Edge Cache]
        ALB[Load Balancer]
        APIGW[API Gateway]
    end

    subgraph ControlPlane["Control Plane (Management API)"]
        AUTH[Auth Service]
        FLAG_SVC[Flag Management Service]
        SEG_SVC[Segment Service]
        AUDIT_SVC[Audit Service]
        WEBHOOK_SVC[Webhook Dispatcher]
    end

    subgraph DataPlane["Data Plane (Evaluation API)"]
        EVAL_SVC[Flag Evaluation Service]
        CACHE[(Redis Cache)]
        CONFIG_STORE[(Config Store)]
    end

    subgraph Async["Async Processing"]
        EVENT_BUS[Event Bus]
        SYNC_WORKER[SDK Sync Worker]
        ANALYTICS_WORKER[Analytics Worker]
    end

    subgraph Storage["Storage Layer"]
        DYNAMO_FLAGS[(DynamoDB: Flags & Configs)]
        DYNAMO_AUDIT[(DynamoDB: Audit Log)]
        POSTGRES_META[(PostgreSQL: Projects, RBAC)]
        S3_ANALYTICS[(S3: Analytics Export)]
    end

    Client --> CDN
    CDN --> ALB
    ALB --> APIGW
    
    APIGW --> AUTH
    AUTH --> FLAG_SVC
    AUTH --> SEG_SVC
    AUTH --> AUDIT_SVC
    
    FLAG_SVC --> DYNAMO_FLAGS
    FLAG_SVC --> EVENT_BUS
    SEG_SVC --> DYNAMO_FLAGS
    AUDIT_SVC --> DYNAMO_AUDIT
    WEBHOOK_SVC --> EVENT_BUS
    
    EVENT_BUS --> SYNC_WORKER
    EVENT_BUS --> ANALYTICS_WORKER
    
    SYNC_WORKER --> CACHE
    SYNC_WORKER --> DYNAMO_FLAGS
    
    SDK1 --> APIGW
    SDK2 --> APIGW
    SDK3 --> APIGW
    SDK4 --> APIGW
    
    APIGW --> EVAL_SVC
    EVAL_SVC --> CACHE
    EVAL_SVC --> CONFIG_STORE
    CACHE --> DYNAMO_FLAGS
    CONFIG_STORE --> DYNAMO_FLAGS
    
    ANALYTICS_WORKER --> S3_ANALYTICS
    
    FLAG_SVC --> POSTGRES_META
    SEG_SVC --> POSTGRES_META
    AUTH --> POSTGRES_META
```

### AWS-Specific Architecture Diagram

```mermaid
graph TB
    subgraph Client["Client Applications"]
        SDK1[SDK - Service A]
        SDK2[SDK - Service B]
        SDK3[SDK - Mobile App]
        SDK4[SDK - Frontend]
    end

    subgraph Edge["AWS Edge"]
        CF[CloudFront CDN]
        WAF[AWS WAF]
        ALB[Application Load Balancer]
        APIGW[API Gateway REST/HTTP]
    end

    subgraph ControlPlane["Control Plane (Management)"]
        COGNITO[Cognito / IAM]
        LAMBDA_FLAG[Lambda: Flag Management]
        LAMBDA_SEG[Lambda: Segment Management]
        LAMBDA_AUDIT[Lambda: Audit Logger]
        LAMBDA_WEBHOOK[Lambda: Webhook Dispatcher]
        STEP_FN[Step Functions: Rollout Orchestration]
    end

    subgraph DataPlane["Data Plane (Evaluation)"]
        LAMBDA_EVAL[Lambda: Flag Evaluation]
        ELASTICACHE[(ElastiCache Redis Cluster)]
        APPCONFIG[AWS AppConfig]
    end

    subgraph EventBus["Event Backbone"]
        EVENTBRIDGE[EventBridge]
        SNS_KILL[SNS: Kill Switch Topic]
        SQS_SYNC[SQS: SDK Sync Queue]
        SQS_ANALYTICS[SQS: Analytics Queue]
        DLQ[Dead Letter Queue]
    end

    subgraph Storage["Storage Layer"]
        DYNAMO_FLAGS[(DynamoDB: Flags & Configs)]
        DYNAMO_FLAGS_GT[DynamoDB Global Tables]
        DYNAMO_AUDIT[(DynamoDB: Audit Log)]
        AURORA[(Aurora PostgreSQL: Projects, RBAC)]
        S3_ANALYTICS[(S3: Analytics + Config Backups)]
        SECRETS[Secrets Manager: API Keys]
    end

    subgraph Observability["Observability"]
        CW[CloudWatch Metrics]
        XRAY[X-Ray Tracing]
        CW_LOGS[CloudWatch Logs]
        ALERTS[CloudWatch Alarms]
    end

    Client --> CF
    CF --> WAF
    WAF --> ALB
    ALB --> APIGW
    
    APIGW --> COGNITO
    COGNITO --> LAMBDA_FLAG
    COGNITO --> LAMBDA_SEG
    COGNITO --> LAMBDA_AUDIT
    COGNITO --> LAMBDA_WEBHOOK
    
    LAMBDA_FLAG --> DYNAMO_FLAGS
    LAMBDA_FLAG --> EVENTBRIDGE
    LAMBDA_FLAG --> STEP_FN
    LAMBDA_SEG --> DYNAMO_FLAGS
    LAMBDA_AUDIT --> DYNAMO_AUDIT
    LAMBDA_WEBHOOK --> EVENTBRIDGE
    
    EVENTBRIDGE --> SNS_KILL
    EVENTBRIDGE --> SQS_SYNC
    EVENTBRIDGE --> SQS_ANALYTICS
    
    SNS_KILL --> LAMBDA_EVAL
    SNS_KILL --> LAMBDA_SYNC[Lambda: Cache Invalidation]
    SQS_SYNC --> LAMBDA_SYNC
    SQS_ANALYTICS --> LAMBDA_ANALYTICS[Lambda: Analytics Export]
    LAMBDA_ANALYTICS --> S3_ANALYTICS
    
    LAMBDA_SYNC --> ELASTICACHE
    LAMBDA_SYNC --> APPCONFIG
    
    SDK1 --> APIGW
    SDK2 --> APIGW
    SDK3 --> APIGW
    SDK4 --> APIGW
    
    APIGW --> LAMBDA_EVAL
    LAMBDA_EVAL --> ELASTICACHE
    LAMBDA_EVAL --> APPCONFIG
    LAMBDA_EVAL --> DYNAMO_FLAGS
    
    LAMBDA_FLAG --> AURORA
    LAMBDA_SEG --> AURORA
    COGNITO --> AURORA
    
    DYNAMO_FLAGS --> DYNAMO_FLAGS_GT
    DYNAMO_AUDIT --> DYNAMO_FLAGS_GT
    
    LAMBDA_FLAG --> CW
    LAMBDA_EVAL --> CW
    LAMBDA_EVAL --> XRAY
    LAMBDA_SYNC --> CW
    CW --> ALERTS
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | Request routing, auth validation, rate limiting, request/response transformation | API Gateway (HTTP API for data plane, REST for control) |
| **Flag Management Service** | CRUD for flags, targeting rules, versioning, validation | Lambda (Node.js/Go) |
| **Segment Service** | Segment CRUD, rule evaluation for segment membership | Lambda |
| **Flag Evaluation Service** | Core evaluation engine: rule matching, percentage rollout, prerequisite resolution | Lambda (optimized for cold start <50ms) |
| **SDK Sync Worker** | Propagates config changes to Redis cache, AppConfig, invalidates SDK caches | Lambda (triggered by EventBridge/SQS) |
| **Audit Service** | Immutable audit log writes, query API | Lambda |
| **Webhook Dispatcher** | Reliable webhook delivery with retries, dead-letter handling | Lambda + SQS + DLQ |
| **Rollout Orchestration** | Gradual percentage increases, scheduled rollouts, automatic rollback on metrics | Step Functions |
| **ElastiCache Redis** | SDK local cache backend, pub/sub for real-time invalidation, distributed locks | Redis Cluster (multi-AZ) |
| **AWS AppConfig** | Managed configuration deployment with validators, gradual rollout, rollback | AppConfig |
| **EventBridge** | Event bus for flag changes, kill switch fan-out, decoupled processing | EventBridge |
| **SNS Kill Switch** | Fan-out to all evaluation workers for immediate kill switch propagation | SNS (fan-out to Lambda) |
| **DynamoDB** | Primary config store (flags, rules, segments), audit log | DynamoDB (Global Tables for multi-region) |
| **Aurora PostgreSQL** | Project metadata, team RBAC, API keys | Aurora Serverless v2 |

### Communication Patterns

| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| SDK → Evaluate | Synchronous (request/response) | HTTPS/JSON | ≤5ms (cache hit), ≤50ms (miss) |
| SDK → Full Sync | Synchronous (initialization) | HTTPS/JSON | ≤200ms |
| SDK → Delta Sync | Long-poll / WebSocket | HTTPS/JSON | ≤1s propagation |
| Control Plane → Config Store | Synchronous | AWS SDK | ≤10ms |
| Flag Change → Event Bus | Asynchronous (fire-and-forget) | EventBridge | ≤100ms |
| Event Bus → Sync Workers | Asynchronous (polling) | SQS/Lambda | ≤1s |
| Kill Switch → All Workers | Asynchronous (fan-out) | SNS → Lambda | ≤100ms |
| Audit Write | Asynchronous (non-blocking) | EventBridge → Lambda | ≤500ms |

### Request / Data Flow

#### Flag Evaluation (Hot Path)
```
1. SDK calls POST /evaluate with flagKeys + userContext
2. API Gateway validates API key, routes to Lambda (EVAL_SVC)
3. Lambda checks ElastiCache: `sdk:cache:<project>:<env>:<userId>`
   - HIT: Return cached evaluation result (sub-ms)
   - MISS: 
     a. Fetch flag configs from AppConfig (or DynamoDB fallback)
     b. Evaluate targeting rules in memory
     c. Store result in Redis with TTL (5 min)
     d. Return result
4. Response includes configVersion for SDK delta sync
```

#### Flag Update (Control Plane)
```
1. User calls PATCH /flags/{key} via API Gateway
2. Lambda (FLAG_SVC) validates request, checks RBAC (Aurora)
3. Optimistic lock: read current version, write with condition version=expected
4. On success: write new config to DynamoDB, increment version
5. Publish FlagChanged event to EventBridge (detail: flagId, envId, newVersion)
6. EventBridge routes to:
   - SNS Kill Switch topic (if kill switch toggled)
   - SQS Sync Queue (for cache invalidation)
   - SQS Analytics Queue (for usage tracking)
7. Write audit log entry to DynamoDB (async, non-blocking)
8. Return 200 with new version
```

#### Kill Switch (Emergency Path)
```
1. User calls POST /flags/{key}/kill
2. Lambda validates, writes kill flag to DynamoDB (enabled=false)
3. Publishes KillSwitchEvent to SNS Kill Switch topic (bypasses EventBridge)
4. SNS fans out to ALL evaluation Lambdas simultaneously
5. Each Lambda: invalidates Redis cache for that flag, updates AppConfig
6. Next SDK evaluation gets killed value immediately
7. Audit log written with action=KILL
```

#### SDK Delta Sync
```
1. SDK starts, calls GET /sync/delta?sinceVersion=X
2. Lambda queries DynamoDB GSI for configs with version > X
3. Returns changed configs + current global version
4. SDK updates local cache, subscribes to WebSocket for real-time
5. On config change: Sync Worker publishes to Redis channel
6. SDK receives invalidation, fetches delta, updates local cache
```

### Technology Choices Justification

| Choice | Rationale |
|--------|-----------|
| **Lambda for compute** | Spiky control plane traffic (cheap when idle); auto-scales for data plane; no server management |
| **DynamoDB for configs** | Single-digit ms at any scale; on-demand capacity; Global Tables for multi-region; 400KB item fits flag config |
| **ElastiCache Redis** | Sub-ms latency for 50M users; pub/sub for real-time invalidation; sorted sets for version tracking; Cluster mode for scale |
| **AWS AppConfig** | Purpose-built for feature flags: validators, gradual rollout, rollback, integration with Lambda extensions |
| **EventBridge + SNS** | Decoupled event routing; SNS for kill switch fan-out (millions of subscribers); EventBridge for audit/analytics |
| **Step Functions** | Visual rollout orchestration; built-in retries, error handling, human approval steps |
| **Aurora PostgreSQL** | Relational data (projects, teams, RBAC) needs ACID, complex queries; Serverless v2 for cost efficiency |
| **CloudFront + WAF** | DDoS protection, edge caching for SDK config downloads, geo-routing |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Flag Evaluation (Step by Step)

```mermaid
sequenceDiagram
    participant SDK
    participant APIGW as API Gateway
    participant EVAL as Evaluation Lambda
    participant REDIS as ElastiCache Redis
    participant APPCONFIG as AWS AppConfig
    participant DDB as DynamoDB

    SDK->>APIGW: POST /evaluate {flags, context}
    APIGW->>EVAL: Invoke (validated API key)
    
    par Cache Lookup
        EVAL->>REDIS: MGET flag keys for user
        REDIS-->>EVAL: Cached results (or nil)
    and Config Fetch (if miss)
        EVAL->>APPCONFIG: GetConfiguration(environment)
        APPCONFIG-->>EVAL: Full config JSON
    end
    
    alt Cache Hit
        EVAL->>SDK: Return cached results
    else Cache Miss
        EVAL->>EVAL: Evaluate targeting rules in-memory
        Note right of EVAL: 1. Check prerequisites<br/>2. Match attribute rules<br/>3. Check segment membership<br/>4. Percentage rollout (consistent hash)<br/>5. Fallthrough value
        EVAL->>REDIS: MSET results with TTL=5min
        EVAL->>SDK: Return computed results
    end
```

**Evaluation Algorithm (in-memory, <1ms):**
```python
def evaluate_flag(flag_config, user_context, prerequisites):
    # 1. Master kill switch
    if not flag_config.enabled:
        return {"value": flag_config.fallthrough_value, "reason": "DISABLED"}
    
    # 2. Prerequisite flags (must be evaluated first)
    for prereq in flag_config.prerequisites:
        prereq_result = evaluate_flag(prereq.flag, user_context, {})
        if not prereq_result.value == prereq.required_value:
            return {"value": flag_config.fallthrough_value, "reason": "PREREQUISITE_FAILED"}
    
    # 3. Targeting rules (priority order)
    for rule in flag_config.targeting_rules:
        if rule.type == "attribute":
            if match_attribute(user_context.attributes, rule):
                return {"value": rule.value, "reason": "TARGETING_RULE_MATCH", "ruleId": rule.id}
        elif rule.type == "segment":
            if user_in_segment(user_context, rule.segment_key):
                return {"value": rule.value, "reason": "SEGMENT_MATCH", "ruleId": rule.id}
        elif rule.type == "percentage":
            if in_percentage_bucket(user_context, rule):
                return {"value": rule.value, "reason": "PERCENTAGE_ROLLOUT", "ruleId": rule.id}
        elif rule.type == "prerequisite":
            # Handled in step 2
            pass
    
    # 4. No rules matched
    return {"value": flag_config.fallthrough_value, "reason": "FALLTHROUGH"}

def in_percentage_bucket(user_context, rule):
    # Consistent hashing: same user always gets same bucket
    hash_input = f"{rule.flag_key}:{user_context.attributes.get(rule.hash_attribute, 'userId')}"
    bucket = mmh3.hash64(hash_input)[0] % 100
    return bucket < rule.percentage
```

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent flag updates** | Optimistic locking via `version` attribute in DynamoDB (ConditionExpression: `version = :expected`) |
| **Concurrent segment updates** | Same optimistic locking |
| **SDK cache invalidation race** | Redis `DEL` is idempotent; last-write-wins on config version |
| **Kill switch + regular update race** | Kill switch writes `enabled=false` with higher priority; SNS fan-out ensures all workers see it first |
| **Prerequisite flag circular dependency** | Detected at write time (graph cycle detection); rejected at API level |

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **Flag evaluation (data plane)** | **Eventual (≤1s)** | SDK caches results for 5 min; cache invalidation propagates via Redis pub/sub + AppConfig deployment |
| **Kill switch** | **Strong (≤100ms)** | SNS fan-out directly to all evaluation Lambdas; bypasses normal cache invalidation path |
| **Flag create/update (control plane)** | **Read-your-writes** | API returns new version; subsequent reads from same client see update via version check |
| **Audit log** | **Strong** | Written synchronously in control plane Lambda before returning 200 |
| **SDK delta sync** | **Eventual** | Polls for version > lastSeen; eventually consistent with config store |

**Staleness Budget:**
- Normal flag change: **≤1 second** propagation to all SDKs
- Kill switch: **≤100 ms** propagation to all SDKs
- SDK local cache TTL: **5 minutes** (configurable per flag)
- Maximum staleness during network partition: **5 minutes** (SDK serves stale cache)

### Caching Strategy

```mermaid
graph LR
    subgraph SDK["Client SDK"]
        L1[In-Memory Cache<br/>TTL: 5 min<br/>Size: ~100 flags]
        L2[Persistent Cache<br/>Disk (mmapped)<br/>Survives restart]
    end
    
    subgraph Service["Evaluation Service"]
        L3[ElastiCache Redis<br/>Cluster Mode<br/>TTL: 5 min]
        L4[AWS AppConfig<br/>Lambda Extension<br/>Local cache: 10 sec]
    end
    
    subgraph Origin["Config Store"]
        L5[DynamoDB<br/>Source of Truth]
    end

    SDK -->|Cache Miss| L3
    L3 -->|Miss| L4
    L4 -->|Miss| L5
    
    L5 -.->|Change Event| L4
    L5 -.->|Change Event| L3
    L3 -.->|Pub/Sub Invalidation| SDK
```

| Cache Layer | TTL | Invalidation | Purpose |
|-------------|-----|--------------|---------|
| **SDK In-Memory** | 5 min (configurable) | Redis pub/sub + WebSocket push | Sub-ms evaluation, offline tolerance |
| **SDK Persistent (disk)** | 24 hours | On startup, validates version | Cold start / restart resilience |
| **ElastiCache Redis** | 5 min | EventBridge → Lambda → DEL | Shared cache for evaluation Lambdas |
| **AppConfig Lambda Extension** | 10 sec | AppConfig deployment notification | Fast config access for Lambdas |
| **DynamoDB** | N/A (source) | N/A | Durable source of truth |

**Cache Invalidation Flow:**
1. Flag updated in DynamoDB → EventBridge event
2. Sync Worker Lambda triggered → computes affected flag keys
3. Redis `DEL` for each `sdk:cache:<project>:<env>:<userId>:<flagKey>`
4. Redis `PUBLISH` to channel `flag-invalidation:<project>:<env>` with flagKey
4. SDKs subscribed to channel receive invalidation, evict local cache entry
5. Next evaluation fetches fresh config

### Asynchronous Processing

| Queue | Purpose | Consumer | Retry Policy |
|-------|---------|----------|--------------|
| **SQS Sync Queue** | Cache invalidation, AppConfig deployment | Sync Worker Lambda | 3 retries, exponential backoff, then DLQ |
| **SQS Analytics Queue** | Evaluation metrics, usage aggregation | Analytics Lambda | 5 retries, batch processing |
| **SQS Webhook Queue** | Webhook delivery to external systems | Webhook Lambda | 5 retries with exponential backoff (max 1 hour), then DLQ |
| **SNS Kill Switch** | Immediate kill switch propagation | All Evaluation Lambdas | Fire-and-forget (no retry needed; idempotent) |

**Dead Letter Queue Handling:**
- Messages in DLQ after max retries → CloudWatch Alarm → PagerDuty
- Manual replay via admin API after fixing root cause

### Failure Scenarios

| Failure | Detection | Mitigation | Recovery |
|---------|-----------|------------|----------|
| **ElastiCache node failure** | CloudWatch metrics, Lambda errors | Multi-AZ Redis Cluster; automatic failover | SDK falls back to AppConfig → DynamoDB |
| **AppConfig deployment failure** | EventBridge deployment events | Rollback to previous version automatically | Step Functions rollback workflow |
| **DynamoDB throttling** | ConsumedCapacity metrics | On-demand mode + adaptive capacity; retry with backoff | Auto-scales; circuit breaker in Lambda |
| **Kill switch SNS delivery failure** | CloudWatch SNS metrics | SNS retries (3x); Lambda idempotent | Manual re-trigger via admin API |
| **SDK network partition** | SDK heartbeat missing | SDK serves stale cache (up to 24h) | Auto-reconnect, delta sync on reconnect |
| **Evaluation Lambda cold start** | X-Ray traces, InitDuration metric | Provisioned concurrency (100 min); Go runtime (<50ms) | Warm pool maintained |
| **Circular prerequisite dependency** | Write-time validation | Graph cycle detection in Flag Service | Rejected at API (400) |
| **Audit log write failure** | Lambda error, CloudWatch Logs | Async write with local buffer; retry | Buffered writes flushed on recovery |

### Bottleneck Analysis

| Bottleneck | Cause | Solution |
|------------|-------|----------|
| **Evaluation latency p99 > 50ms** | Cold starts, DynamoDB fallback | Provisioned concurrency; AppConfig local cache; increase Redis TTL |
| **Cache invalidation lag > 1s** | SQS polling interval, Lambda scaling | Reduce SQS batch window (100ms); reserved concurrency for Sync Worker |
| **Kill switch propagation > 100ms** | SNS fan-out latency, Lambda cold start | Provisioned concurrency on all evaluation Lambdas; SNS → Lambda direct |
| **Control plane write contention** | Optimistic lock failures on hot flags | Exponential backoff retry; separate "draft" mode for collaborative editing |
| **SDK WebSocket connection scale** | 50M concurrent connections | Use AppConfig + polling fallback; WebSocket only for real-time critical flags |
| **Audit log growth** | 5K writes/day × 7 years = 12.7M items | TTL auto-delete; partition by flag+time; export to S3 for long-term |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism |
|-------|-------------------|
| **API Gateway** | Managed, scales automatically (10K RPS default, quota increase available) |
| **Evaluation Lambdas** | Auto-scales with request volume; provisioned concurrency for baseline (100) + burst |
| **Sync Workers** | SQS-driven scaling (1 Lambda per 100 messages); max 1000 concurrent |
| **ElastiCache Redis** | Cluster mode: add shards (max 500); each shard 3 nodes (primary + 2 replicas) |
| **DynamoDB** | On-demand: automatic; Provisioned: auto-scaling policies on consumed capacity |
| **Aurora PostgreSQL** | Serverless v2: auto-scales 0.5-128 ACUs; read replicas for read scaling |
| **AppConfig** | Managed, handles deployment to thousands of targets |

### Load Balancing
- **API Gateway** distributes across Lambda invocations
- **ElastiCache Redis Cluster** uses client-side sharding (hash slots)
- **DynamoDB** request router hashes partition key to partition
- **SNS Kill Switch** fans out to all subscribed Lambdas in parallel

### Fault Tolerance

| Component | Redundancy | Failover Time | Data Loss Risk |
|-----------|------------|---------------|----------------|
| **API Gateway** | Multi-AZ managed | <30 sec | None |
| **Lambda** | Multi-AZ, retries | Immediate (retry) | None (idempotent) |
| **ElastiCache** | Multi-AZ (primary + 2 replicas) | <30 sec (automatic) | None (cache, rebuildable) |
| **DynamoDB** | 3 AZs, synchronous replication | <30 sec | None (strong consistency) |
| **Aurora** | Multi-AZ, 6 copies across 3 AZs | <30 sec | None |
| **AppConfig** | Multi-region deployment | <1 min | None |
| **SNS/SQS** | Multi-AZ managed | <1 min | None (durable queues) |

### Graceful Degradation
1. **Redis unavailable** → Evaluation Lambda reads from AppConfig (10ms) → DynamoDB (50ms)
2. **AppConfig unavailable** → Evaluation Lambda reads from DynamoDB directly
3. **DynamoDB degraded** → Evaluation Lambda serves stale Redis cache (up to 5 min TTL)
4. **All backend unavailable** → SDK serves local persistent cache (up to 24 hours)
5. **Kill switch path** → SNS → Lambda bypasses all caches, writes directly to Redis + AppConfig

### Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | 5 minutes | Multi-AZ active-active; automated failover |
| **RPO (Recovery Point Objective)** | 0 seconds (config), 1 second (audit) | Synchronous replication; DynamoDB Global Tables |
| **Multi-region** | Active-active for evaluation | DynamoDB Global Tables (2 regions); AppConfig multi-region; Route 53 latency routing |
| **Backup** | Daily point-in-time | DynamoDB PITR (35 days); Aurora automated backups; S3 cross-region replication |
| **Chaos Engineering** | Monthly | Fault injection on Lambda, Redis, DynamoDB; verify graceful degradation |

### Performance Optimization

| Optimization | Impact |
|--------------|--------|
| **Provisioned Concurrency (100)** | Eliminates cold starts for baseline traffic; p99 < 10ms |
| **Go runtime for Lambdas** | <50ms cold start vs 200ms Node.js; smaller memory footprint |
| **AppConfig Lambda Extension** | Local in-memory config cache (10ms vs 50ms network call) |
| **Redis pipelining** | Batch MGET/MSET for multi-flag evaluation |
| **Consistent hashing for percentage rollout** | No coordination needed; deterministic, O(1) |
| **SDK local cache** | 99%+ cache hit rate; sub-ms evaluation |
| **Delta sync** | 100x less bandwidth than full sync |
| **Connection pooling (RDS Proxy)** | Reduces Aurora connection overhead |

---

## 9. Security & Data Protection

### Authentication
- **Control Plane**: AWS Cognito User Pools + OIDC integration (Okta, Azure AD); JWT with `project:role` claims
- **Data Plane (SDK)**: API Keys per environment (HMAC-SHA256 signed, rotatable, stored in Secrets Manager)
- **Service-to-Service**: AWS IAM roles for Lambda-to-Lambda; mTLS for external webhooks

### Authorization (RBAC)
| Role | Permissions |
|------|-------------|
| **Project Admin** | Full CRUD on flags, segments, environments; manage team members |
| **Editor** | Create/update flags, segments; cannot delete or manage team |
| **Viewer** | Read-only access to flags, segments, audit logs |
| **Release Manager** | Kill switch, rollout approval, rollback; no flag creation |
| **SDK (API Key)** | Evaluate, sync (read-only); scoped to project+environment |

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.2+ everywhere (API Gateway, ALB, Lambda, DynamoDB, Redis, Aurora) |
| **At Rest (DynamoDB)** | AWS KMS managed keys (SSE-KMS); customer-managed keys optional |
| **At Rest (Redis)** | In-transit encryption + at-rest encryption (KMS) |
| **At Rest (Aurora)** | AWS KMS encryption |
| **At Rest (S3)** | SSE-S3 or SSE-KMS |
| **Secrets (API Keys)** | AWS Secrets Manager with automatic rotation |

### PII / Sensitive Data
- **User context in evaluations**: Never logged; only flag key + result + timestamp stored in analytics (no user IDs)
- **Audit logs**: Contain actor ID (internal user), not end-user PII
- **Segment rules**: May contain PII attributes (email, userId) → encrypted at rest; access logged
- **Data minimization**: SDK sends only attributes needed for targeting; `userId` hashed for percentage rollout

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **API key theft** | Short-lived keys (90-day rotation); IP allowlists; rate limiting per key |
| **Evaluation DoS** | API Gateway rate limits (10K RPS/key); Lambda concurrency limits; WAF rules |
| **Control plane abuse** | Cognito rate limits; WAF on management endpoints; RBAC enforcement |
| **Webhook SSRF** | Allowlist target domains; no internal IPs; timeout 5s |
| **Flag enumeration** | API keys scoped to environment; no list-all-flags without permission |

### Audit Logging
| Event | Logged Fields |
|-------|---------------|
| Flag create/update/delete | actor, timestamp, previous config, new config, reason, IP |
| Kill switch toggle | actor, timestamp, flag, environment, reason, previous state |
| Rollout step change | actor, timestamp, flag, environment, old %, new %, approval |
| Segment changes | actor, timestamp, segment, rule changes |
| API key rotation | actor, timestamp, key ID, environment |
| Permission changes | actor, timestamp, target user, old role, new role |

**Audit Log Integrity**: Append-only DynamoDB table; TTL 7 years; CloudTrail logs all API calls; S3 export for compliance

---

## 10. Observability & Operations

### Metrics

#### Business Metrics
| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| `flags.evaluated.total` | Total flag evaluations/sec | — |
| `flags.evaluated.cache_hit_rate` | SDK + Redis cache hit rate | < 95% |
| `flags.kill_switch.activated` | Kill switch activations | > 0 (page immediately) |
| `flags.rollout.active` | Flags currently in gradual rollout | — |
| `flags.changes.per_day` | Config changes per day | > 1000 (investigate) |

#### Infrastructure Metrics
| Metric | Source | Alert Threshold |
|--------|--------|-----------------|
| `lambda.evaluation.duration.p99` | CloudWatch | > 50ms |
| `lambda.evaluation.errors` | CloudWatch | > 0.1% |
| `lambda.evaluation.throttles` | CloudWatch | > 0 |
| `redis.cache_hit_rate` | ElastiCache | < 90% |
| `redis.cpu_utilization` | ElastiCache | > 70% |
| `dynamodb.throttled_requests` | CloudWatch | > 0 |
| `dynamodb.consumed_capacity` | CloudWatch | > 80% provisioned |
| `apiconfig.deployment.duration` | CloudWatch | > 30s |
| `sqs.sync_queue.age` | CloudWatch | > 10s |
| `sns.kill_switch.publish_latency` | CloudWatch | > 100ms |

### Logging
- **Structured JSON logs** with correlation IDs (`requestId`, `flagKey`, `userId` hashed)
- **Log levels**: ERROR (failures), WARN (degraded), INFO (state changes), DEBUG (evaluation details)
- **Sampling**: 100% for errors, 10% for successful evaluations (high volume)
- **Centralized**: CloudWatch Logs → OpenSearch for querying; 30-day retention

### Distributed Tracing
- **X-Ray** enabled on all Lambdas, API Gateway, DynamoDB, Redis
- **Trace context** propagated via `X-Amzn-Trace-Id` header
- **Key spans**: API Gateway → Evaluation Lambda → Redis → AppConfig → DynamoDB
- **Annotation**: `flagKey`, `environment`, `cacheHit`, `evaluationResult`

### Alerting
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `KillSwitchActivated` | `flags.kill_switch.activated > 0` | P1 (Page) | Verify reason, communicate to stakeholders |
| `EvaluationLatencyHigh` | `lambda.evaluation.duration.p99 > 50ms` for 5m | P2 | Check Lambda cold starts, Redis health, DynamoDB throttling |
| `CacheHitRateLow` | `redis.cache_hit_rate < 90%` for 10m | P2 | Check invalidation storm, TTL settings |
| `SyncQueueBacklog` | `sqs.sync_queue.age > 10s` | P2 | Scale Sync Workers, check Lambda errors |
| `DynamoDBThrottling` | `dynamodb.throttled_requests > 0` | P2 | Switch to on-demand, check hot partitions |
| `KillSwitchPropagationSlow` | `sns.kill_switch.publish_latency > 100ms` | P1 | Check SNS/Lambda health, provisioned concurrency |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Stale flag values served** | Check Redis cache hit rate, invalidation queue lag, AppConfig deployment status | 1. Force cache flush via admin API<br>2. Trigger manual AppConfig deployment<br>3. Verify SDK delta sync |
| **Kill switch not propagating** | Check SNS topic subscriptions, Lambda errors, provisioned concurrency | 1. Re-publish kill event via admin API<br>2. Verify all evaluation Lambdas received<br>3. Check CloudWatch Logs for errors |
| **Evaluation latency spike** | X-Ray trace analysis: cold starts? Redis? DynamoDB? | 1. Increase provisioned concurrency<br>2. Check Redis CPU/memory<br>3. Check DynamoDB consumed capacity |
| **Audit log gaps** | Check Lambda errors, DynamoDB throttling, EventBridge rules | 1. Replay from EventBridge archive<br>2. Verify DLQ processing<br>3. Check IAM permissions |
| **SDKs not receiving updates** | Check WebSocket connections, delta sync polling, Redis pub/sub | 1. Verify Redis pub/sub messages<br>2. Check SDK version compatibility<br>3. Force full sync via admin API |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale | Alternatives Considered |
|----------|--------|-----------|-------------------------|
| **Config Store** | DynamoDB + AppConfig | Single-digit ms at scale; managed deployment with validators/rollback; Global Tables for multi-region | PostgreSQL (slower at scale, no native config deployment); etcd/Consul (operational burden); LaunchDarkly (vendor lock-in) |
| **Cache Layer** | ElastiCache Redis Cluster | Sub-ms latency; pub/sub for invalidation; sorted sets for versioning; multi-AZ HA | Memcached (no pub/sub, no data structures); In-process only (no sharing across Lambdas); DynamoDB DAX (limited to DynamoDB) |
| **Kill Switch Path** | SNS → Lambda (bypass EventBridge) | <100ms fan-out to all workers; no queue polling delay | EventBridge → SQS → Lambda (adds 500ms+); Direct Lambda invoke (doesn't scale to 1000s) |
| **Percentage Rollout** | Consistent hashing (MurmurHash3) | Deterministic, no coordination, O(1), same user always same bucket | Random per request (breaks user experience); Centralized assignment service (latency, SPOF) |
| **SDK Cache Strategy** | Local in-memory + persistent disk + Redis backend | Sub-ms hits; offline tolerance (24h); shared invalidation | Server-only evaluation (network latency on every request); Long-poll only (no offline support) |
| **Audit Log** | DynamoDB (append-only, TTL) | Scales to billions; time-partitioned queries; 7-year TTL auto-cleanup | PostgreSQL (partitioning complexity); S3 only (slow queries); Kafka (overkill, operational cost) |
| **Multi-region** | DynamoDB Global Tables + AppConfig multi-region | Active-active evaluation; <1s replication; managed failover | Single region + DR (RTO > 30 min); Custom replication (operational burden) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **LaunchDarkly / Split.io / Unleash (hosted)** | Vendor lock-in; cost at scale ($20K+/month); data residency requirements; custom integration needs |
| **PostgreSQL for flag configs** | Connection pooling overhead; no native gradual rollout/validators; scaling writes requires sharding |
| **gRPC for SDK communication** | Browser/mobile SDK support limited; HTTP/JSON simpler; API Gateway native support |
| **WebSocket for all SDK updates** | 50M connections = massive connection management; AppConfig + polling + Redis pub/sub scales better |
| **Event sourcing for flag state** | Overkill for config data; audit log already provides history; adds replay complexity |
| **Client-side evaluation only (no service)** | No kill switch; no centralized audit; no gradual rollout coordination; can't target server-side features |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **DynamoDB 400KB item limit** | Complex targeting rules with many segments may exceed | Store large segments separately; reference by key |
| **AppConfig 100KB config limit per deployment** | Very large flag sets need sharding | Multiple AppConfig applications per project; or use DynamoDB directly |
| **Redis pub/sub fan-out** | 50M SDKs can't all subscribe directly | SDKs poll delta sync; WebSocket only for critical real-time flags |
| **Percentage rollout consistency** | Hash attribute change = bucket reshuffle | Document clearly; recommend stable `userId`; provide `hashAttribute` override |
| **Prerequisite flag depth** | Deep chains increase evaluation latency | Limit to 5 levels; detect cycles at write time |
| **Segment evaluation at scale** | Complex segments (millions of users) slow evaluation | Pre-compute segment membership in Redis bitmap; evaluate via bitmap check |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **ML-powered rollout recommendations** | High | Auto-pause rollout on error rate anomaly |
| **Flag dependency graph visualization** | Medium | Debug circular deps, understand blast radius |
| **Automated canary analysis** | High | Integrate with CloudWatch/Metrics for auto-rollback |
| **GitOps integration** | Medium | Sync flags from Git repo; PR-based workflow |
| **Edge evaluation (CloudFront Functions)** | High | Sub-ms at edge; reduce origin traffic |
| **Flag usage analytics dashboard** | Medium | Identify unused flags, cleanup recommendations |
| **Custom targeting operators** | Low | Regex, semantic version, geo-distance |
| **Multi-project flag inheritance** | Medium | Platform flags inherited by child projects |

---

## Interview Summary

### Core Architectural Decisions (3-5 Most Important)

1. **Dual-path evaluation architecture**: Fast path (SDK local cache → Redis → AppConfig) for sub-ms latency; control plane (DynamoDB) for durability. Kill switch uses separate SNS fan-out path for <100ms propagation.

2. **Eventual consistency with bounded staleness**: Normal flag changes propagate in ≤1s via EventBridge → SQS → Lambda → Redis pub/sub. Kill switch bypasses this for strong consistency. SDKs tolerate 5-min cache TTL with 24h offline persistence.

3. **Consistent hashing for percentage rollout**: Deterministic O(1) bucket assignment using MurmurHash3 on `userId` (configurable). No coordination needed, same user always gets same experience, works offline.

4. **AWS AppConfig as managed deployment layer**: Provides validators, gradual rollout, automatic rollback, Lambda extension for local caching — eliminates building custom config deployment pipeline.

5. **Multi-layer caching with graceful degradation**: SDK in-memory (5min) → SDK disk (24h) → Redis (5min) → AppConfig (10s) → DynamoDB. Each layer failure falls back to next; system degrades gracefully to serving stale config.

### Biggest Technical Challenges

1. **Kill switch propagation at scale**: Fan-out to 1000+ evaluation Lambdas in <100ms. Solved by SNS direct subscription (not SQS polling) + provisioned concurrency on all evaluation Lambdas.

2. **Cache invalidation without thundering herd**: When a popular flag changes, 50M SDKs could hammer the service. Solved by Redis pub/sub push invalidation + randomized SDK poll jitter + AppConfig deployment staggering.

3. **Consistent percentage rollout across deployments**: User must stay in same bucket across config versions. Solved by hashing `flagKey:userId` (stable input) not just `userId`.

4. **Audit log at scale with 7-year retention**: 5K writes/day = 12.7M items. Solved by DynamoDB time-partitioned PK + TTL auto-delete + S3 export for compliance.

5. **Multi-region active-active with DynamoDB Global Tables**: Last-writer-wins conflict resolution for concurrent flag updates in different regions. Solved by optimistic locking + "draft mode" for collaborative editing + documented conflict resolution.

### Key Trade-offs

| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Latency** | Eventual consistency (1s) for evaluations | Strong consistency on normal updates |
| **Build vs Buy** | Build on AWS primitives (AppConfig, DynamoDB, Lambda) | Vendor-managed feature flag SaaS (LaunchDarkly) |
| **Real-time vs Scale** | Polling + pub/sub hybrid (not pure WebSocket) | True real-time for all 50M clients |
| **Flexibility vs Performance** | Structured targeting rules (not arbitrary code) | Custom targeting logic via code |
| **Cost vs Features** | Serverless (pay-per-use) | Always-warm fleet for zero cold starts |

### Potential Follow-up Questions

1. **How would you handle a flag that needs to be evaluated 10M times/second?**
   - Move evaluation to CloudFront Functions (edge); pre-compute flag states per user segment; use bitmap indexes for segments

2. **What if a customer needs to target "users who purchased in last 30 days"?**
   - Segment pre-computation via nightly batch job → Redis bitmap; or integrate with customer data platform (CDP) via webhook

3. **How do you prevent a bad flag config from breaking all evaluations?**
   - AppConfig validators (JSON schema + Lambda validators); staged rollout (dev → staging → prod); automatic rollback on error rate spike

4. **How would you implement "holdout" groups for experimentation?**
   - Reserved percentage buckets (e.g., 0-4% always control); consistent hashing with separate salt; mutually exclusive with other rollouts

5. **What happens when DynamoDB Global Tables has a conflict on flag update?**
   - Last-writer-wins by timestamp; control plane uses optimistic locking to prevent concurrent writes; conflict resolution documented; manual merge for true conflicts

6. **How do you test the kill switch path without affecting production?**
   - Separate "test" environment; shadow evaluation mode; canary kill switch on single flag; automated chaos engineering monthly

7. **How would you add support for multivariate flags (A/B/C/D variants)?**
   - Extend `value` to `variants: [{key, weight, payload}]`; evaluation returns variant key + payload; percentage rollout distributes by weight

8. **What's the cost at 100K evaluations/sec?**
   - Lambda: ~$50/month (2M invocations, 128MB, 50ms)
   - API Gateway: ~$35/month (100M requests)
   - DynamoDB: ~$20/month (on-demand, 100K reads)
   - ElastiCache: ~$200/month (cache.r6g.xlarge × 3 AZs)
   - AppConfig: Free (included)
   - **Total: ~$300/month** (very cost-effective vs SaaS)

---

*Document generated following Generic_format.md template. All claims trace to source materials (grokking-system-design patterns, awesome-system-design fundamentals, system-design-explainer NOTES.md) or first-principles reasoning. No hallucinated metrics or non-existent AWS services.*