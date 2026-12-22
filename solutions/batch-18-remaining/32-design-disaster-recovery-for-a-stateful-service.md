# System Design: Disaster Recovery for a Stateful Service

## 1. Problem Understanding

### Problem Statement
Design a comprehensive disaster recovery (DR) system for a stateful service that ensures business continuity when a primary region or availability zone becomes unavailable. The system must provide automated failover, data protection with defined Recovery Point Objective (RPO) and Recovery Time Objective (RTO), and the ability to test DR readiness without impacting production.

### Clarifying Questions
- **What type of stateful service?** A relational database-backed service (e.g., order management, user profiles, inventory) with transactional requirements.
- **What are the RPO/RTO targets?** RPO ≤ 1 second (near-zero data loss), RTO ≤ 5 minutes (automated failover).
- **What is the scale?** 10M daily active users, 50K QPS peak, 10 TB primary data, 500 GB/day growth.
- **Multi-region or single-region?** Multi-region active-passive with warm standby in a secondary region.
- **Compliance requirements?** Data residency (GDPR, SOC2), encryption at rest/in-transit, audit logging.
- **Budget constraints?** Cost should be < 30% of primary infrastructure cost for DR.

### Scope & Assumptions
**In Scope:**
- Automated failover orchestration with health checks
- Continuous replication (synchronous within region, asynchronous cross-region)
- Backup and point-in-time recovery (PITR)
- DR testing (non-disruptive failover drills)
- Monitoring, alerting, and runbooks

**Out of Scope:**
- Application-level business logic (assumed stateless, deployed separately)
- Multi-active (active-active) deployment — active-passive only
- Cross-cloud DR (AWS only)
- Ransomware/immutability vault (separate air-gapped backup)

### Actors / User Roles
| Actor | Responsibility |
|-------|----------------|
| **Platform Engineer** | Configures DR policies, runs failover drills, manages runbooks |
| **SRE/On-call** | Responds to failover alerts, validates failover health |
| **Application Service** | Consumes DR status API, handles connection string updates |
| **Auditor/Compliance** | Reviews DR test reports, RPO/RTO compliance evidence |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | Continuous cross-region replication of primary database with < 1s replication lag | P0 |
| FR-2 | Automated failover to standby region within 5 minutes (RTO) | P0 |
| FR-3 | Point-in-time recovery (PITR) to any second within 35-day retention | P0 |
| FR-4 | On-demand backup (full + incremental) with cross-region copy | P0 |
| FR-5 | Non-disruptive DR failover test (read-only validation in standby) | P1 |
| FR-6 | Manual and automatic failover trigger (health check + manual override) | P0 |
| FR-7 | Failback (repatriation) to primary region after recovery | P1 |
| FR-8 | DR status API for application/service discovery | P1 |
| FR-9 | Audit logging of all DR operations (failover, test, config changes) | P0 |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Availability** | Primary region uptime | 99.99% (52 min/yr downtime) |
| **Availability** | DR readiness (standby healthy) | 99.9% |
| **Durability** | Data durability (annual) | 99.999999999% (11 nines) |
| **RPO** | Maximum data loss on failover | ≤ 1 second (async cross-region) |
| **RTO** | Failover completion time | ≤ 5 minutes (automated) |
| **Latency** | Cross-region replication lag (p99) | < 500 ms |
| **Scalability** | Support 10x traffic growth | Horizontal scaling of compute |
| **Security** | Encryption at rest (KMS) | AES-256 |
| **Security** | Encryption in transit | TLS 1.2+ |
| **Compliance** | Audit log retention | 7 years |
| **Cost** | DR infrastructure cost | < 30% of primary |

### Out of Scope
- Active-active multi-master writes
- Cross-cloud (AWS + GCP/Azure) DR
- Application-level state synchronization (session, cache)
- Ransomware-specific immutable vault (separate system)
- Chaos engineering framework (uses DR test but separate)

---

## 3. Capacity Estimation

### Traffic & User Estimation
| Metric | Value | Calculation |
|--------|-------|-------------|
| Daily Active Users (DAU) | 10M | Given |
| Monthly Active Users (MAU) | 50M | 5x DAU |
| Peak QPS (writes) | 50,000 | Given |
| Peak QPS (reads) | 200,000 | 4:1 read:write ratio |
| Average request size | 2 KB | Typical JSON payload |
| Peak write throughput | 100 MB/s | 50K × 2 KB |
| Peak read throughput | 400 MB/s | 200K × 2 KB |

### Storage Estimation
| Component | Primary Region | DR Region (Standby) | Notes |
|-----------|----------------|---------------------|-------|
| Primary Database (Aurora) | 10 TB | 10 TB | Shared storage volume |
| Daily Growth | 500 GB/day | 500 GB/day | Replicated |
| Backup Retention (35 days PITR) | 17.5 TB | 17.5 TB | 500 GB × 35 |
| Full Weekly Backups (4 weeks) | 40 TB | 40 TB | 10 TB × 4 |
| Incremental Daily Backups | 3.5 TB | 3.5 TB | 500 GB × 7 |
| S3 Cross-Region Replication (CRR) | — | 61 TB | All backups + PITR logs |
| **Total DR Storage** | — | **~71 TB** | |

### Bandwidth Estimation
| Flow | Bandwidth | Calculation |
|------|-----------|-------------|
| Cross-region replication (continuous) | 150 MB/s | 500 GB/day ÷ 86400s × 1.5 overhead |
| Backup upload (daily incremental) | 50 MB/s | 500 GB ÷ 3 hrs window |
| Backup cross-region copy | 50 MB/s | Same as upload |
| DR test traffic (monthly) | 100 MB/s | Read-only validation |
| **Peak cross-region egress** | **~250 MB/s** | During backup + replication |

### Key Observations
1. **RPO ≤ 1s requires asynchronous cross-region replication** — synchronous across regions adds 50-150ms latency per write, unacceptable for primary.
2. **Aurora Global Database** provides < 1s typical replication lag with storage-level replication (not logical).
3. **RTO ≤ 5 min requires pre-warmed standby** — Aurora Global DB read replicas in standby region promote in < 1 min.
4. **Storage cost dominated by S3 CRR** — 71 TB in DR region at $0.023/GB = ~$1,633/mo.
5. **Compute cost for standby** — Aurora read replicas (db.r6g.2xlarge × 2) = ~$1,200/mo.

---

## 4. API Design

### API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/dr/failover` | Trigger manual failover to standby region |
| `POST` | `/api/v1/dr/failback` | Trigger failback to primary region |
| `POST` | `/api/v1/dr/test/start` | Start non-disruptive DR test (read-only) |
| `POST` | `/api/v1/dr/test/stop` | Stop DR test, cleanup test resources |
| `GET` | `/api/v1/dr/status` | Get current DR status (primary/standby, replication lag, health) |
| `GET` | `/api/v1/dr/replication-status` | Detailed replication metrics (lag, last sync, errors) |
| `GET` | `/api/v1/dr/backups` | List available backups with PITR ranges |
| `POST` | `/api/v1/dr/restore` | Initiate point-in-time restore to new cluster |
| `GET` | `/api/v1/dr/events` | Audit log of DR operations (paginated) |
| `PUT` | `/api/v1/dr/config` | Update DR configuration (RPO/RTO, regions, schedules) |

### Request / Response Examples

**Trigger Failover**
```json
POST /api/v1/dr/failover
{
  "reason": "primary_region_outage",
  "force": false,
  "initiated_by": "sre-oncall"
}
```
```json
Response: 202 Accepted
{
  "failover_id": "fo-2024-001234",
  "status": "IN_PROGRESS",
  "estimated_completion": "2024-01-15T10:05:00Z",
  "steps": [
    {"step": "health_check_primary", "status": "COMPLETED"},
    {"step": "promote_standby", "status": "IN_PROGRESS"},
    {"step": "update_dns", "status": "PENDING"},
    {"step": "verify_application", "status": "PENDING"}
  ]
}
```

**DR Status**
```json
GET /api/v1/dr/status
```
```json
Response: 200 OK
{
  "primary_region": "us-east-1",
  "standby_region": "us-west-2",
  "current_state": "NORMAL",
  "replication_lag_ms": 340,
  "rpo_target_ms": 1000,
  "rto_target_seconds": 300,
  "last_failover": "2023-11-20T14:30:00Z",
  "last_dr_test": "2024-01-01T02:00:00Z",
  "standby_health": "HEALTHY",
  "backup_status": {
    "latest_full": "2024-01-14T03:00:00Z",
    "latest_incremental": "2024-01-15T03:00:00Z",
    "pitr_earliest": "2023-12-11T00:00:00Z"
  }
}
```

**Point-in-Time Restore**
```json
POST /api/v1/dr/restore
{
  "restore_time": "2024-01-15T09:30:00Z",
  "target_cluster_id": "restored-cluster-001",
  "vpc_config": {"vpc_id": "vpc-12345", "subnet_ids": ["subnet-1", "subnet-2"]}
}
```
```json
Response: 202 Accepted
{
  "restore_id": "restore-2024-001234",
  "status": "IN_PROGRESS",
  "estimated_completion": "2024-01-15T10:15:00Z"
}
```

### Authentication / Authorization
- **Authentication**: AWS IAM + API Gateway Lambda Authorizer (JWT validation)
- **Authorization**: RBAC with roles:
  - `DRAdmin`: Full access (failover, config, restore)
  - `DROperator`: Failover, test, status (no config changes)
  - `DRViewer`: Read-only status, events, backups
  - `ApplicationService`: Read status, replication-status only

### Idempotency
- All mutating operations (`failover`, `failback`, `test/start`, `restore`) require `Idempotency-Key` header
- Keys valid for 24 hours; duplicate requests return original response
- Prevents duplicate failovers from client retries

### Error Handling
| Error Code | HTTP Status | Description | Retryable |
|------------|-------------|-------------|-----------|
| `DR_PRIMARY_HEALTHY` | 409 | Failover rejected: primary is healthy | No |
| `DR_STANDBY_UNHEALTHY` | 409 | Standby not ready (lag > RPO, replica down) | No |
| `DR_TEST_IN_PROGRESS` | 409 | Cannot failover during active DR test | No |
| `DR_INVALID_RESTORE_TIME` | 400 | Restore time outside PITR window | No |
| `DR_OPERATION_TIMEOUT` | 504 | Failover/test exceeded max duration | Yes (status check) |
| `DR_INSUFFICIENT_PERMISSIONS` | 403 | Caller lacks required RBAC role | No |

---

## 5. Data Model & Database Design

### Core Entities

#### Backup
| Field | Type | Description |
|-------|------|-------------|
| `backup_id` | UUID | Primary key |
| `cluster_id` | String | Source Aurora cluster identifier |
| `backup_type` | Enum | `FULL`, `INCREMENTAL`, `PITR_LOG` |
| `status` | Enum | `CREATING`, `COMPLETED`, `FAILED`, `EXPIRED`, `COPYING`, `COPIED` |
| `start_time` | Timestamp | Backup start (for PITR: log segment start) |
| `end_time` | Timestamp | Backup completion |
| `size_bytes` | BigInt | Compressed size in S3 |
| `s3_location` | String | `s3://bucket/prefix/backup_id/` |
| `dr_s3_location` | String | Cross-region copy location |
| `encryption_key_id` | String | KMS key ARN |
| `retention_expires_at` | Timestamp | TTL for lifecycle policy |
| `created_at` | Timestamp | Record creation |
| `updated_at` | Timestamp | Last update |

#### RecoveryPlan
| Field | Type | Description |
|-------|------|-------------|
| `plan_id` | UUID | Primary key |
| `name` | String | Human-readable name |
| `primary_region` | String | e.g., `us-east-1` |
| `standby_region` | String | e.g., `us-west-2` |
| `rpo_target_ms` | Integer | Target RPO in milliseconds (1000) |
| `rto_target_seconds` | Integer | Target RTO in seconds (300) |
| `failover_mode` | Enum | `AUTOMATIC`, `MANUAL`, `MANUAL_WITH_APPROVAL` |
| `health_check_config` | JSON | Endpoints, thresholds, intervals |
| `notification_targets` | JSON | SNS topics, PagerDuty, Slack webhooks |
| `test_schedule` | String | Cron expression (e.g., `0 2 1 * *` monthly) |
| `enabled` | Boolean | Plan active |
| `created_at` | Timestamp | |
| `updated_at` | Timestamp | |

#### FailoverEvent
| Field | Type | Description |
|-------|------|-------------|
| `event_id` | UUID | Primary key |
| `plan_id` | UUID | FK to RecoveryPlan |
| `trigger_type` | Enum | `AUTOMATIC_HEALTH_CHECK`, `MANUAL`, `SCHEDULED_TEST`, `FAILBACK` |
| `triggered_by` | String | User ARN or `system` |
| `reason` | String | Free-form reason |
| `source_region` | String | Region failing over from |
| `target_region` | String | Region failing over to |
| `status` | Enum | `INITIATED`, `PROMOTING_STANDBY`, `UPDATING_DNS`, `VERIFYING`, `COMPLETED`, `FAILED`, `ROLLED_BACK` |
| `started_at` | Timestamp | |
| `completed_at` | Timestamp | Null if in progress |
| `duration_seconds` | Integer | Total failover time |
| `data_loss_estimate_bytes` | BigInt | Estimated unreplicated writes |
| `steps` | JSON | Step-by-step execution log |
| `error_details` | JSON | Null on success |

#### ReplicationStatus
| Field | Type | Description |
|-------|------|-------------|
| `status_id` | UUID | Primary key |
| `plan_id` | UUID | FK to RecoveryPlan |
| `primary_cluster_arn` | String | |
| `standby_cluster_arn` | String | |
| `replication_lag_ms` | Integer | Current lag (p99 over 5 min) |
| `replication_lag_max_ms` | Integer | Max lag in last hour |
| `last_replicated_lsn` | String | Log sequence number |
| `last_replicated_at` | Timestamp | |
| `status` | Enum | `HEALTHY`, `DEGRADED`, `CRITICAL`, `STOPPED` |
| `error_message` | String | Null if healthy |
| `measured_at` | Timestamp | |

### Database Selection & Justification

| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Primary Application Data** | **Aurora PostgreSQL (Global Database)** | Relational, ACID, < 1s cross-region replication via storage layer, read replicas share storage volume, PITR native |
| **DR Metadata (Backup, RecoveryPlan, FailoverEvent, ReplicationStatus)** | **DynamoDB Global Tables** | Multi-region active-active for metadata, single-digit ms latency, automatic replication, serverless, TTL for expiry |
| **Backup Files / PITR Logs** | **S3 + Cross-Region Replication (CRR)** | Immutable, durable (11 nines), versioned, lifecycle policies, cost-effective for TB-scale |
| **Audit Logs** | **CloudWatch Logs + S3 (Data Lake)** | Structured logging, queryable via Athena, 7-year retention |
| **DR Test Results** | **S3 + DynamoDB** | Artifacts in S3, metadata/index in DynamoDB |

### Schema Design (DynamoDB Global Tables)

**Table: `DR-Metadata` (Global Table, replicated us-east-1 ↔ us-west-2)**

| PK | SK | GSI1PK | GSI1SK | Attributes |
|----|----|--------|--------|------------|
| `PLAN#<plan_id>` | `METADATA` | `PLAN#<plan_id>` | `METADATA` | RecoveryPlan fields |
| `PLAN#<plan_id>` | `BACKUP#<backup_id>` | `BACKUP#<backup_id>` | `PLAN#<plan_id>` | Backup fields |
| `PLAN#<plan_id>` | `EVENT#<event_id>` | `EVENT#<event_id>` | `PLAN#<plan_id>` | FailoverEvent fields |
| `PLAN#<plan_id>` | `REPLICATION#<timestamp>` | `STATUS#<status>` | `PLAN#<plan_id>` | ReplicationStatus fields |

**Access Patterns:**
1. Get RecoveryPlan by ID → `PK=PLAN#<id>, SK=METADATA`
2. List backups for plan → `PK=PLAN#<id>, SK begins_with BACKUP#`
3. Get latest failover event → `PK=PLAN#<id>, SK begins_with EVENT#, ScanIndexForward=false, Limit=1`
4. Query replication status by health → `GSI1PK=STATUS#CRITICAL, GSI1SK begins_with PLAN#`
5. TTL on `retention_expires_at` for Backup auto-expiry

### Partitioning / Sharding
- **Aurora Global DB**: Storage partitioned into 10 GB segments across 3 AZs × 2 nodes = 6 copies. Write quorum 4/6, read quorum 3/6. No application-level sharding needed.
- **DynamoDB Global Tables**: Partitioned by `PK` (plan_id). Each plan isolated. Max 40K RCU/WCU per partition — sufficient for metadata.
- **S3**: Prefix-based partitioning by `plan_id/year/month/day/` for backup organization.

### Data Lifecycle
| Data | Retention | Disposition |
|------|-----------|-------------|
| PITR Logs (Aurora) | 35 days | Auto-expire |
| Full Backups (S3) | 90 days | Transition to Glacier IR after 30 days |
| Incremental Backups (S3) | 35 days | Expire |
| DR Metadata (DynamoDB) | 7 years | TTL on `retention_expires_at` |
| Audit Logs (CloudWatch/S3) | 7 years | S3 lifecycle to Glacier Deep Archive |
| DR Test Artifacts | 90 days | Auto-delete |

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph PrimaryRegion[Primary Region]
        Client[Clients] --> LB[Load Balancer]
        LB --> API[API Gateway]
        API --> App[Application Services]
        App --> PrimaryDB[(Primary Database\nAurora Writer)]
        PrimaryDB --> SyncRep[Synchronous Replication\nWithin Region]
        SyncRep --> LocalReplicas[(Local Read Replicas)]
        PrimaryDB --> AsyncRep[Asynchronous Replication\nCross-Region]
        App --> Cache[(Cache Cluster)]
        App --> Queue[Message Queue]
    end

    subgraph DRRegion[DR Region (Standby)]
        AsyncRep --> StandbyDB[(Standby Database\nAurora Read Replica)]
        StandbyDB --> LocalReplicasDR[(Local Read Replicas)]
        StandbyDB --> Promote[Promote to Writer\nOn Failover]
    end

    subgraph ControlPlane[DR Control Plane]
        Orchestrator[DR Orchestrator\nStep Functions]
        HealthChecker[Health Checker\nLambda + EventBridge]
        BackupMgr[Backup Manager\nLambda + S3]
        ConfigStore[(Config Store\nDynamoDB Global Tables)]
        AuditLog[(Audit Log\nCloudWatch + S3)]
    end

    HealthChecker --> PrimaryDB
    HealthChecker --> StandbyDB
    HealthChecker --> Orchestrator
    Orchestrator --> Promote
    Orchestrator --> DNS[DNS Failover\nRoute 53]
    Orchestrator --> ConfigStore
    Orchestrator --> AuditLog
    BackupMgr --> PrimaryDB
    BackupMgr --> S3Primary[(S3 Primary)]
    S3Primary --> CRR[Cross-Region Replication]
    CRR --> S3DR[(S3 DR Region)]
    ConfigStore --> Orchestrator
    ConfigStore --> HealthChecker
    ConfigStore --> BackupMgr
```

### AWS-Specific Architecture Diagram

```mermaid
graph TB
    subgraph PrimaryRegion[Primary Region: us-east-1]
        Client[Clients] --> Route53[Route 53\nLatency + Failover Records]
        Route53 --> CloudFront[CloudFront CDN]
        CloudFront --> ALB[Application Load Balancer]
        ALB --> APIGW[API Gateway\nREST/HTTP]
        APIGW --> LambdaAuth[Lambda Authorizer]
        APIGW --> LambdaApp[Lambda / ECS Fargate\nApplication Services]
        
        subgraph DataLayer[Data Layer]
            AuroraPrimary[(Aurora PostgreSQL\nGlobal DB - Writer)]
            AuroraPrimary -->|Storage Replication| AuroraLocalReplicas[(Aurora Read Replicas\nSame Volume)]
            AuroraPrimary -->|Async Cross-Region| GlobalDBReplication[Global DB Replication]
        end
        
        LambdaApp --> ElastiCache[(ElastiCache Redis\nCluster Mode)]
        LambdaApp --> SQS[SQS Queues\nDead Letter Queues]
        LambdaApp --> S3Primary[(S3 Standard\nBackups + Exports)]
    end

    subgraph DRRegion[DR Region: us-west-2]
        GlobalDBReplication --> AuroraStandby[(Aurora Global DB\nRead Replica - Standby)]
        AuroraStandby -->|Promote on Failover| AuroraStandbyWriter[(Aurora Writer\nAfter Promotion)]
        AuroraStandby --> AuroraStandbyReplicas[(Aurora Read Replicas)]
        
        S3Primary -->|CRR| S3DR[(S3 Standard-IA\nCross-Region Replication)]
    end

    subgraph ControlPlane[DR Control Plane (us-east-1 + us-west-2)]
        EventBridge[EventBridge\nCustom Bus: dr-events]
        EventBridge --> StepFn[Step Functions\nDR Orchestrator State Machine]
        EventBridge --> LambdaHealth[Lambda Health Checker]
        EventBridge --> LambdaBackup[Lambda Backup Manager]
        EventBridge --> LambdaNotify[Lambda Notifications]
        
        StepFn -->|Promote| AuroraStandby
        StepFn -->|Update DNS| Route53
        StepFn -->|Verify| LambdaVerify[Lambda Verification]
        StepFn -->|Record| DynamoDBGlobal[(DynamoDB Global Tables\nDR Metadata)]
        
        LambdaHealth -->|Check| AuroraPrimary
        LambdaHealth -->|Check| AuroraStandby
        LambdaHealth -->|Emit| EventBridge
        
        LambdaBackup -->|Snapshot| AuroraPrimary
        LambdaBackup -->|Copy to S3| S3Primary
        LambdaBackup -->|Record| DynamoDBGlobal
        
        CloudWatch[CloudWatch\nMetrics + Alarms] --> EventBridge
        XRay[AWS X-Ray\nDistributed Tracing] --> StepFn
        SecretsMgr[Secrets Manager\nDB Credentials] --> LambdaApp
        SecretsMgr --> LambdaHealth
        KMS[AWS KMS\nEncryption Keys] --> AuroraPrimary
        KMS --> S3Primary
        KMS --> DynamoDBGlobal
    end

    subgraph Observability[Observability]
        CloudWatch --> Grafana[Grafana Dashboards]
        CloudWatch --> AlertManager[AlertManager → PagerDuty/Slack]
        XRay --> ServiceMap[Service Map]
        S3DR --> Athena[Athena\nAudit Queries]
    end
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **Route 53** | DNS failover, health checks, latency routing | Route 53 Failover Records + Health Checks |
| **CloudFront** | CDN, TLS termination, WAF | CloudFront + ACM + WAF |
| **ALB** | Layer 7 load balancing, target group management | Application Load Balancer |
| **API Gateway** | REST API, throttling, auth, request validation | API Gateway HTTP API |
| **Lambda Authorizer** | JWT validation, RBAC enforcement | Lambda + Cognito/IAM |
| **Application Services** | Business logic, stateless | ECS Fargate / Lambda |
| **Aurora Global DB (Primary)** | Primary writer, storage replication | Aurora PostgreSQL Global Database |
| **Aurora Global DB (Standby)** | Warm read replica, promotes to writer | Aurora Global DB Secondary Cluster |
| **ElastiCache** | Session cache, read-through cache | ElastiCache Redis Cluster |
| **SQS** | Async processing, DLQ for failed messages | SQS + DLQ |
| **S3 + CRR** | Backup storage, cross-region durability | S3 Standard → S3 Standard-IA (CRR) |
| **EventBridge** | Event bus for DR events | EventBridge Custom Bus |
| **Step Functions** | DR orchestration (failover, test, failback) | Step Functions Standard |
| **Lambda (Health/Backup/Verify)** | Serverless DR operations | Lambda (Python/Go) |
| **DynamoDB Global Tables** | DR metadata, multi-region active-active | DynamoDB Global Tables |
| **CloudWatch / X-Ray** | Metrics, logs, traces, alarms | CloudWatch + X-Ray |
| **Secrets Manager** | DB credentials, API keys rotation | Secrets Manager |
| **KMS** | Encryption keys for all data stores | AWS KMS |

### Communication Patterns

| Interaction | Pattern | Protocol | Details |
|-------------|---------|----------|---------|
| Client → API | Synchronous | HTTPS/REST | TLS 1.2, JWT auth, rate limited |
| API → App Services | Synchronous | HTTP/gRPC | Internal ALB, mTLS |
| App → Aurora | Synchronous | PostgreSQL Wire | RDS Proxy for connection pooling |
| App → ElastiCache | Synchronous | Redis Protocol | Cluster mode, read/write splitting |
| App → SQS | Asynchronous | AWS SDK | Fire-and-forget, idempotent consumers |
| Aurora Primary → Standby | Asynchronous | Storage Replication | Physical log shipping, < 1s lag |
| S3 Primary → DR | Asynchronous | S3 CRR | Bucket-level, automatic, encrypted |
| Health Checker → EventBridge | Event-driven | EventBridge PutEvents | Custom bus `dr-events` |
| Step Functions → Aurora | API Calls | AWS SDK (RDS Data API) | Promote, describe, modify |
| Step Functions → Route 53 | API Calls | AWS SDK | Update failover records |
| All → CloudWatch | Telemetry | CloudWatch API | Metrics, logs, traces |

### Request / Data Flow: Normal Operation

1. **Client Request** → Route 53 (latency routing to primary) → CloudFront → ALB → API Gateway
2. **Auth** → Lambda Authorizer validates JWT, checks RBAC → API Gateway
3. **Business Logic** → Application Service (ECS Fargate) processes request
4. **Read** → ElastiCache (cache-aside) → Aurora Read Replica (if miss)
5. **Write** → Aurora Primary Writer → Synchronous replication to local replicas (4/6 quorum) → Acknowledge
6. **Cross-Region Replication** → Aurora Storage Layer ships redo logs to standby region → Standby applies logs → Replication lag < 1s typical
7. **Async Events** → SQS → Lambda Consumers (idempotent, DLQ on failure)
8. **Backup** → Daily Lambda triggers Aurora snapshot → Export to S3 → CRR to DR region

### Request / Data Flow: Automated Failover

1. **Health Check Failure** → Lambda Health Checker (runs every 30s) detects primary unhealthy (3 consecutive failures)
2. **Event Emission** → Lambda emits `DR.FailoverTriggered` to EventBridge `dr-events` bus
3. **Orchestration Start** → EventBridge triggers Step Functions `DRFailoverStateMachine`
4. **Pre-Failover Validation** → Step Functions:
   - Checks standby replication lag < RPO (1s)
   - Verifies standby cluster healthy
   - Confirms no active DR test
5. **Promote Standby** → Step Functions calls `PromoteReadReplica` on Aurora Standby → Becomes writer (~60s)
6. **DNS Failover** → Step Functions updates Route 53 failover records → Primary record disabled, Standby enabled (TTL 60s)
7. **Application Verification** → Lambda Verification runs smoke tests against new primary
8. **Notification** → Lambda Notify sends success/failure to SNS, PagerDuty, Slack
9. **Audit** → FailoverEvent recorded in DynamoDB Global Tables
10. **Completion** → Step Functions marks `COMPLETED` or `FAILED` with rollback

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Automated Failover (Step-by-Step)

```mermaid
sequenceDiagram
    participant HC as Health Checker Lambda
    participant EB as EventBridge
    participant SF as Step Functions
    participant R53 as Route 53
    participant AuroraS as Aurora Standby
    participant AuroraP as Aurora Primary
    participant Verify as Verification Lambda
    participant DDB as DynamoDB Global Tables
    participant Notify as Notification Lambda

    HC->>EB: DR.FailoverTriggered (primary unhealthy x3)
    EB->>SF: Start DRFailoverStateMachine
    SF->>SF: Validate: standby lag < 1s, healthy, no test
    SF->>AuroraS: PromoteReadReplica()
    AuroraS-->>SF: Promotion complete (new writer)
    SF->>R53: Update failover records (primary→standby)
    R53-->>SF: DNS propagation (60s TTL)
    SF->>Verify: Run smoke tests (health, read, write)
    Verify-->>SF: Tests passed
    SF->>DDB: Record FailoverEvent (COMPLETED)
    SF->>Notify: Send success notification
    Notify->>SNS: Alert: Failover complete
```

**Timing Breakdown (Target RTO ≤ 300s):**
| Step | Duration | Notes |
|------|----------|-------|
| Health check detection | 90s | 3 × 30s intervals |
| EventBridge → Step Functions | < 5s | Near real-time |
| Pre-failover validation | 10s | API calls parallel |
| Aurora promotion | 60-120s | Storage-level, no data copy |
| Route 53 update + propagation | 60-120s | TTL 60s, client cache |
| Verification tests | 30s | Parallel health/read/write |
| **Total** | **~255-375s** | Within 5 min RTO |

### Concurrency Handling
- **Single Active Failover**: Step Functions state machine ensures only one execution per plan (idempotency key = plan_id + timestamp)
- **Concurrent Health Checks**: Lambda runs in parallel per region; uses DynamoDB conditional write to emit single trigger
- **Failover During Test**: State machine checks `DRTestInProgress` flag in DynamoDB; rejects failover with `DR_TEST_IN_PROGRESS` error
- **Split-Brain Prevention**: 
  - Aurora Global DB uses storage-level quorum (4/6) — only one region can be writer
  - Route 53 failover records ensure single active endpoint
  - Fencing: Promotion increments `cluster_epoch` in DynamoDB; old primary rejects writes if it recovers

### Consistency Model
| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| Primary Writes | **Strong** (synchronous quorum 4/6) | Financial/transactional data |
| Standby Reads (Normal) | **Eventual** (< 1s lag) | Read replicas for scaling |
| Standby Reads (Post-Failover) | **Strong** | Promoted to writer, synchronous local |
| Cross-Region Replication | **Async, Near-Sync** | Physical log shipping, RPO ≤ 1s |
| DR Metadata (DynamoDB) | **Strong** (Global Tables) | Last-writer-wins with vector clocks; metadata is low-conflict |
| Backup/Restore | **Point-in-Time** | Aurora PITR to any second in 35-day window |

### Caching Strategy
| Cache Layer | Strategy | TTL | Invalidation |
|-------------|----------|-----|--------------|
| **ElastiCache (App Data)** | Cache-aside (read-through) | 5 min (configurable) | Write-through on update; pub/sub invalidation |
| **CloudFront (Static Assets)** | Edge caching | 1 year (immutable) | Cache-busting via versioned URLs |
| **API Gateway Response Cache** | Full response caching | 30s (GET only) | Key includes auth context; purged on config change |
| **Route 53 DNS** | Failover records | 60s TTL | Updated by Step Functions on failover |

### Asynchronous Processing
| Queue | Purpose | Consumer | Retry/DLQ |
|-------|---------|----------|-----------|
| `dr-backup-queue` | Backup export tasks | Lambda Backup Exporter | 3 retries, exponential backoff → DLQ |
| `dr-notification-queue` | Alert delivery | Lambda Notifier | 5 retries → DLQ (PagerDuty fallback) |
| `dr-verification-queue` | Post-failover smoke tests | Lambda Verifier | 2 retries → DLQ (manual intervention) |
| `dr-audit-queue` | Audit log shipping | Lambda → S3/CloudWatch | Batch, 1 retry → DLQ |

**Ordering**: Failover steps strictly ordered in Step Functions (no queue). Backup/notification ordering not critical.

### Failure Scenarios & Recovery

| Scenario | Detection | Automated Response | Manual Fallback |
|----------|-----------|-------------------|-----------------|
| **Primary AZ Failure** | Health checker (30s interval) | Failover to standby region | N/A (automated) |
| **Primary Region Failure** | Health checker + CloudWatch alarms | Full region failover | N/A (automated) |
| **Standby Replication Lag > RPO** | ReplicationStatus CRITICAL alarm | Alert only (no auto-failover) | SRE investigates, manual failover if needed |
| **Standby Region Unhealthy** | Health checker | Alert, disable auto-failover | SRE restores standby from backup |
| **Network Partition (Split-Brain)** | Aurora quorum loss (4/6) | Primary stops accepting writes | SRE confirms, forces promotion |
| **Backup Corruption** | Restore test failure (monthly) | Alert, create new backup | SRE triggers manual backup |
| **Failover Stuck (Promotion Timeout)** | Step Functions timeout (10 min) | Rollback: revert DNS, alert | SRE manual promotion + DNS |
| **Failback Primary Data Divergence** | Pre-failback validation | Block failback, alert | SRE: PITR restore or manual merge |

### Bottleneck Analysis

| Bottleneck | Impact | Mitigation |
|------------|--------|------------|
| **Aurora Promotion Time** | Dominates RTO (60-120s) | Pre-warmed standby; consider Aurora Serverless v2 for faster scale-up |
| **Route 53 DNS Propagation** | 60-120s due to TTL/caching | TTL 60s; client-side retry with exponential backoff |
| **Cross-Region Replication Lag** | Risk of RPO breach | Monitor p99 lag; alert at 500ms; provisioned IOPS on storage |
| **Backup Export Window** | Daily 3-hr window for 500GB | Parallel export tasks; S3 multipart upload |
| **DynamoDB Global Table Replication** | Metadata lag (typically < 1s) | Not on critical path; eventual acceptable |
| **Step Functions Execution History** | 25K event limit per execution | Use Express for simple workflows; Standard for failover |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **Application (ECS Fargate)** | Service Auto Scaling | CPU > 70%, RPS > 1000/task |
| **Aurora Read Replicas** | Add replicas (max 15) | Read latency p99 > 100ms, CPU > 70% |
| **ElastiCache** | Add shards (cluster mode) | Memory > 80%, CPU > 70% |
| **SQS Consumers** | Lambda concurrency | Queue depth > 100 msg/consumer |
| **Step Functions** | Parallel executions | Per-plan limit (1 concurrent failover) |

### Load Balancing
- **External**: CloudFront → ALB (round-robin, least outstanding requests)
- **Internal**: ALB → ECS Fargate (target group, health checks /health)
- **Database**: RDS Proxy → Aurora (connection pooling, read/write splitting)
- **Failover**: Route 53 Failover Records (primary/secondary, health check driven)

### Fault Tolerance
| Component | Redundancy | Failure Mode | Recovery |
|-----------|------------|--------------|----------|
| **Aurora Primary** | 3 AZs, 6 storage nodes (4/6 write quorum) | 1 AZ loss = 2 nodes lost, writes continue | Automatic (storage self-heals) |
| **Aurora Standby** | 3 AZs, read replica | 1 AZ loss = replica down, lag increases | Auto-repair from peers |
| **Application** | 3 AZs, min 3 tasks | AZ loss = 1/3 capacity | Auto-scaling replaces |
| **ElastiCache** | Cluster mode, 3 AZs | Node loss = failover to replica | Automatic (< 30s) |
| **S3** | 3+ AZs, 11 nines durability | N/A | N/A |
| **DynamoDB Global Tables** | 3+ regions, active-active | Region loss = local reads/writes | Automatic |
| **Route 53** | Global anycast | N/A | N/A |

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **Primary Region Uptime** | 99.99% | Multi-AZ, auto-failover, health checks |
| **DR Readiness** | 99.9% | Continuous replication, weekly DR tests |
| **RPO** | ≤ 1 second | Aurora Global DB async replication |
| **RTO** | ≤ 5 minutes | Automated Step Functions orchestration |
| **Backup Retention** | 35 days PITR + 90 days full | Aurora PITR + S3 lifecycle |
| **Multi-Region** | Active-Passive | us-east-1 primary, us-west-2 standby |
| **Failback** | Manual, validated | PITR sync + verification before cutover |

### Performance Optimization
- **Aurora**: Provisioned IOPS (50K IOPS), instance class db.r6g.4xlarge, query plan caching
- **ElastiCache**: Cluster mode enabled, pipelining, connection pooling
- **S3**: Multipart upload for backups, S3 Transfer Acceleration for CRR
- **Lambda**: Provisioned concurrency for health checker (10), verification (5)
- **Step Functions**: Express workflows for simple ops, Standard for failover
- **Network**: VPC endpoints for S3/DynamoDB, Transit Gateway for cross-region

---

## 9. Security & Data Protection

### Authentication
- **API Access**: JWT tokens issued by Cognito/OIDC provider, validated by Lambda Authorizer
- **Service-to-Service**: mTLS via ALB + ACM Private CA, or IAM roles for service accounts (IRSA)
- **Database**: IAM Database Authentication (no passwords), Secrets Manager rotation (30 days)

### Authorization
- **RBAC Model**:
  - `DRAdmin`: `dr:*` (failover, config, restore, test)
  - `DROperator`: `dr:failover`, `dr:test`, `dr:status`
  - `DRViewer`: `dr:status`, `dr:events`, `dr:backups`
  - `ApplicationService`: `dr:status`, `dr:replication-status`
- **Resource-Level**: Conditions on `plan_id`, `region` in IAM policies

### Data Encryption
| Data at Rest | Encryption | Key Management |
|--------------|------------|----------------|
| Aurora Storage | AES-256 | AWS Managed Key (aws/rds) or Customer KMS |
| Aurora Backups (S3) | SSE-S3 / SSE-KMS | Customer KMS Key (annual rotation) |
| S3 CRR Objects | SSE-KMS | Same KMS Key (cross-region key policy) |
| DynamoDB Global Tables | AES-256 | AWS Managed Key (aws/dynamodb) or Customer KMS |
| ElastiCache | In-transit TLS, At-rest AES-256 | Customer KMS |
| CloudWatch Logs | SSE-KMS | Customer KMS |

| Data in Transit | Protocol |
|-----------------|----------|
| Client ↔ CloudFront | TLS 1.2+ (ACM cert) |
| CloudFront ↔ ALB | TLS 1.2+ |
| ALB ↔ ECS | TLS 1.2+ (mTLS) |
| ECS ↔ Aurora | TLS 1.2+ (RDS Proxy) |
| ECS ↔ ElastiCache | TLS 1.2+ |
| Cross-Region Replication | TLS 1.2+ (AWS backbone) |

### PII / Sensitive Data
- **Data Classification**: All application data treated as PII (user profiles, orders)
- **Minimization**: DR metadata excludes PII (only operational metadata)
- **Access Control**: KMS key policies restrict decrypt to specific roles
- **Audit**: All decrypt operations logged to CloudTrail
- **Retention**: PII in backups follows same 35-day PITR, 90-day full backup

### Abuse Prevention
- **API Gateway**: Rate limiting (1000 req/min per client), WAF rules (SQLi, XSS)
- **Failover API**: Requires `Idempotency-Key`, RBAC, MFA for manual trigger
- **Health Checker**: Runs in isolated VPC, no public endpoint
- **Secrets**: Rotated every 30 days, no hardcoded credentials

### Audit Logging
| Event | Log Destination | Retention |
|-------|-----------------|-----------|
| Failover Trigger/Complete | CloudWatch Logs + DynamoDB + S3 | 7 years |
| Config Changes | CloudTrail + DynamoDB | 7 years |
| Backup Create/Restore | CloudWatch Logs + DynamoDB | 7 years |
| DR Test Start/Stop | CloudWatch Logs + DynamoDB | 7 years |
| AuthZ Decisions | CloudTrail (API Gateway) | 7 years |
| KMS Decrypt | CloudTrail | 7 years |

---

## 10. Observability & Operations

### Metrics
| Metric | Source | Alert Threshold | Dashboard |
|--------|--------|-----------------|-----------|
| `ReplicationLagMs` | CloudWatch (Aurora) | > 500ms (warn), > 1000ms (critical) | DR Overview |
| `PrimaryHealthCheckFailures` | Lambda → CloudWatch | ≥ 3 consecutive | DR Overview |
| `StandbyHealthCheckFailures` | Lambda → CloudWatch | ≥ 1 | DR Overview |
| `FailoverDurationSeconds` | Step Functions → CloudWatch | > 300s | DR Operations |
| `BackupSuccessRate` | Lambda → CloudWatch | < 100% (any failure) | Backup Health |
| `BackupSizeBytes` | S3 → CloudWatch | > 1.5x expected | Backup Health |
| `DRTestSuccessRate` | Step Functions → CloudWatch | < 100% | DR Operations |
| `DynamoDBReplicationLag` | CloudWatch | > 5s | DR Metadata |
| `Route53HealthCheckStatus` | Route 53 | Unhealthy > 1 min | DNS Health |

### Logging
- **Structured JSON**: All Lambda/ECS logs via CloudWatch Logs with `request_id`, `trace_id`, `plan_id`
- **Correlation IDs**: X-Ray trace ID propagated through all services
- **Log Levels**: ERROR (failures), WARN (degraded), INFO (state changes), DEBUG (verbose)
- **Retention**: CloudWatch 30 days → S3 (Athena) 7 years

### Distributed Tracing
- **AWS X-Ray**: Enabled on API Gateway, Lambda, ECS, Step Functions
- **Trace Context**: Propagated via `X-Amzn-Trace-Id` header
- **Service Map**: Visualizes failover flow (Health Check → EventBridge → Step Functions → Aurora → Route 53)
- **Latency Analysis**: Identifies bottlenecks in failover path

### Alerting
| Alert | Severity | Channel | Runbook |
|-------|----------|---------|---------|
| `PrimaryRegionUnhealthy` | CRITICAL | PagerDuty + Slack | `runbook-failover.md` |
| `ReplicationLagCritical` | CRITICAL | PagerDuty + Slack | `runbook-replication-lag.md` |
| `StandbyRegionUnhealthy` | HIGH | Slack | `runbook-standby-recovery.md` |
| `BackupFailed` | HIGH | Slack | `runbook-backup-failure.md` |
| `DRTestFailed` | HIGH | Slack | `runbook-dr-test-failure.md` |
| `FailoverTriggered` | INFO | Slack | `runbook-failover.md` (auto) |
| `FailoverCompleted` | INFO | Slack | `runbook-post-failover.md` |
| `FailoverFailed` | CRITICAL | PagerDuty + Slack | `runbook-failover-failed.md` |

### Operational Recovery
| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Failover Stuck** | Step Functions execution history, Aurora promotion status | 1. Check Step Functions error<br>2. Manual `PromoteReadReplica` if needed<br>3. Manual Route 53 update<br>4. Verify & notify |
| **Replication Lag Spike** | CloudWatch metrics, Aurora `ReplicaLag` | 1. Check network/IOPS<br>2. Scale standby instance<br>3. Pause non-critical writes<br>4. Monitor recovery |
| **Backup Corruption** | Restore test failure, S3 checksum mismatch | 1. Trigger manual snapshot<br>2. Verify new backup<br>3. Update backup metadata<br>4. Alert compliance |
| **Split-Brain Detected** | Aurora quorum loss, dual writers | 1. Force primary read-only<br>2. Verify standby promoted<br>3. Complete DNS failover<br>4. Investigate root cause |
| **Failback Data Divergence** | Pre-failback validation checksum mismatch | 1. Block failback<br>2. PITR restore primary from standby<br>3. Verify consistency<br>4. Schedule failback |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale | Alternatives Considered |
|----------|--------|-----------|-------------------------|
| **Replication Technology** | Aurora Global Database (storage-level) | < 1s RPO, no logical replication lag, shared storage volume, automatic repair | Logical replication (pglogical), GoldenGate, custom CDC — higher lag, operational complexity |
| **Failover Orchestration** | Step Functions (Standard) | Visual workflow, built-in retries, error handling, audit trail, 1-year history | Lambda orchestrator (custom state mgmt), Airflow (overkill), custom state machine |
| **DNS Failover** | Route 53 Failover Records | Native health checks, global anycast, 60s TTL, no proxy latency | Global Accelerator (higher cost), custom DNS (operational burden), ALB cross-zone |
| **DR Metadata Store** | DynamoDB Global Tables | Active-active, single-digit ms, serverless, TTL, multi-region | Aurora Global DB (overkill for metadata), RDS Multi-AZ (single region), etcd (self-managed) |
| **Backup Storage** | S3 + CRR | 11 nines durability, lifecycle policies, versioning, Athena queryable | EBS Snapshots (single region), Glacier Direct (no CRR), Third-party (vendor lock-in) |
| **Active-Passive vs Active-Active** | Active-Passive | Simpler consistency, lower cost, clear failover semantics, matches RPO/RTO | Active-Active (complex conflict resolution, higher cost, not needed for RPO=1s) |
| **Health Check Frequency** | 30 seconds | Balances detection time (90s) vs false positives | 10s (more false positives), 60s (slower detection) |
| **RPO Target** | 1 second | Business requirement for near-zero data loss; achievable with Aurora Global DB | 5s (relaxed), 0s (sync cross-region — 50-150ms write latency penalty) |
| **RTO Target** | 5 minutes | Business continuity requirement; achievable with automation | 1 min (requires active-active), 15 min (manual steps) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Synchronous Cross-Region Replication** | Adds 50-150ms latency to every write; violates primary region latency SLO |
| **Active-Active (Multi-Master)** | Conflict resolution complexity (last-writer-wins loses data); not needed for RPO=1s |
| **Custom CDC + Kafka Replication** | Operational burden (Kafka across regions), higher lag (seconds), schema evolution complexity |
| **RDS Multi-AZ Only (Single Region)** | No regional disaster protection; AZ failure only |
| **Manual Failover Only** | RTO > 30 min; human error risk; doesn't meet 5-min RTO |
| **Third-Party DR Tools (e.g., Zerto, Veeam)** | Vendor lock-in, cost, less cloud-native integration |
| **Pilot Light / Warm Standby (No Replication)** | RPO = hours (backup restore); doesn't meet 1s RPO |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Aurora Promotion Time (60-120s)** | Largest RTO component | Pre-warmed standby; monitor promotion metrics; consider Aurora Serverless v2 |
| **DNS Propagation (60-120s)** | Client cache delays | TTL 60s; client-side retry logic; consider Global Accelerator for instant failover |
| **Single Writer (Aurora)** | Write throughput capped at primary instance | Vertical scaling (db.r6g.8xlarge); application-level sharding if needed |
| **Cross-Region Cost** | ~$3K/mo for DR infrastructure | Reserved instances for standby; S3 Intelligent-Tiering; stop standby compute during test-only periods |
| **Failback Complexity** | Data divergence risk | Mandatory PITR sync + validation; automated failback pipeline |
| **Global Tables Eventual Consistency** | Metadata lag (typically < 1s) | Not on critical path; read-after-write handled by application |

### Future Improvements

1. **Active-Active with CRDTs** — For services needing multi-region writes, implement conflict-free replicated data types
2. **Chaos Engineering Integration** — Automated fault injection (Gremlin, AWS FIS) integrated with DR test schedule
3. **ML-Based Anomaly Detection** — Predict replication lag spikes before RPO breach using CloudWatch Metric Math + Lookout for Metrics
4. **Cross-Cloud DR** — Extend to GCP/Azure for cloud-provider-level disaster (multi-cloud strategy)
5. **Immutable Backup Vault** — S3 Object Lock + Glacier Vault Lock for ransomware protection (WORM)
6. **Automated Failback** — After primary recovery, automated validation + cutback with blue/green deployment
7. **Cost Optimization Dashboard** — Real-time DR cost tracking with recommendations (Compute Savings Plans, S3 tiering)

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Aurora Global Database for Cross-Region Replication** — Storage-level physical replication achieves < 1s RPO without logical replication complexity; shared storage volume eliminates data copy on promotion.
2. **Step Functions for Failover Orchestration** — Declarative, auditable, retryable workflow with visual debugging; replaces custom orchestration code.
3. **Route 53 Failover Records for DNS Cutover** — Native health checks, global anycast, no proxy layer; 60s TTL balances propagation speed vs cache efficiency.
4. **DynamoDB Global Tables for DR Metadata** — Active-active multi-region for control plane metadata; survives regional outage that takes down primary.
5. **S3 Cross-Region Replication for Backup Durability** — 11 nines durability, automatic encryption, lifecycle policies; decouples backup from database engine.

### Biggest Technical Challenges
1. **RPO ≤ 1s with Async Replication** — Solved by Aurora's storage-layer replication (redo log shipping) rather than logical replication; physical logs are smaller and ordered.
2. **Split-Brain Prevention During Network Partition** — Aurora's 4/6 write quorum ensures only one region can accept writes; Route 53 failover records provide single endpoint; fencing tokens (cluster epoch) in DynamoDB prevent zombie writer.
3. **Sub-5-Minute RTO with DNS Propagation** — Parallel execution in Step Functions (promotion + DNS update concurrent); pre-warmed standby; 60s TTL; client retry logic.
4. **DR Testing Without Production Impact** — Read-only promotion of standby to isolated test cluster; production primary unaffected; automated cleanup.
5. **Cross-Region Cost Control** — Standby compute at minimum capacity; S3 Intelligent-Tiering; Aurora Serverless v2 for variable workloads; Reserved Instances.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Latency** | Async cross-region (RPO 1s) | Sync cross-region (RPO 0, +100ms write latency) |
| **Cost vs Readiness** | Warm standby (running replicas) | Cold standby (lower cost, RTO > 30 min) |
| **Simplicity vs Flexibility** | Active-Passive | Active-Active (multi-master writes) |
| **Automation vs Control** | Fully automated failover | Manual approval gate (adds 2-5 min) |

### Potential Follow-up Questions
1. **How would you handle a scenario where the primary region recovers but has diverged data?**
   - Answer: Block automated failback; run PITR validation; if divergence detected, restore primary from standby's latest consistent point; manual reconciliation for conflicting writes.

2. **What if Aurora Global Database replication lag spikes to 10s during peak load?**
   - Answer: Alert at 500ms; auto-scale standby instance IOPS; throttle non-critical writes; if sustained, page SRE for manual intervention (failover decision).

3. **How do you ensure the DR test doesn't accidentally promote the real standby?**
   - Answer: Test uses `CreateCluster` from snapshot in isolated VPC; real standby remains read replica; DynamoDB flag `DRTestInProgress` blocks real failover.

4. **What's the cost difference between this design and a pilot-light approach?**
   - Answer: Pilot light (~$500/mo) vs Warm standby (~$3,000/mo); 6x cost for 300x RTO improvement (30 min → 5 min) and 3600x RPO improvement (1 hr → 1s).

5. **How would you extend this for multi-cloud DR (AWS + GCP)?**
   - Answer: Replace Aurora Global DB with CockroachDB/Spanner/Yugabyte for multi-cloud SQL; use Cloudflare/Route 53 for global DNS; replicate S3 to GCS via transfer service; DynamoDB → Cloud Spanner/Firestore; Step Functions → Temporal/Cloud Workflows.