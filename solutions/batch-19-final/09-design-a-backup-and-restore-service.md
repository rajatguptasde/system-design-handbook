# System Design: Backup and Restore Service

## 1. Problem Understanding

### Problem Statement
Design a comprehensive backup and restore service that enables users to protect their data across databases, file systems, and object stores. The service must support scheduled backups, on-demand backups, point-in-time recovery (PITR), cross-region replication for disaster recovery, and automated restore workflows with validation.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What data sources need backup? | RDS/Aurora (MySQL, PostgreSQL), DynamoDB, S3, EFS, EC2 EBS volumes, on-premises databases via agents |
| What are the RTO/RPO targets? | RPO: 15 min for databases (continuous backup), 1 hour for file systems; RTO: < 30 min for critical, < 4 hours for standard |
| Is this multi-tenant or single-tenant? | Multi-tenant SaaS with tenant isolation; each tenant manages their own backup plans |
| What compliance requirements? | SOC 2, HIPAA, GDPR — encryption at rest/in transit, audit logging, data residency controls |
| What restore granularity? | Full restore, table-level, point-in-time, individual file/object, cross-region restore |
| Backup frequency? | Continuous (log-based) for databases; hourly/daily/weekly schedules for file systems |
| Retention policies? | Configurable: daily (30 days), weekly (12 weeks), monthly (12 months), yearly (7 years) |
| Cross-region replication? | Yes, async replication to secondary region for DR; configurable per backup plan |

### Scope & Assumptions
**In Scope:**
- Backup plan management (CRUD, scheduling, retention)
- Backup job execution, monitoring, and lifecycle management
- Restore job orchestration with progress tracking
- Point-in-time recovery for supported databases
- Cross-region replication for disaster recovery
- Backup validation and integrity checks
- Cost optimization via tiered storage (S3 Standard → IA → Glacier → Deep Archive)
- Multi-tenant isolation with RBAC

**Out of Scope:**
- Application-level backup logic (handled by agents/integrations)
- Database migration tools
- Long-term archival beyond 7 years (handled by separate compliance archive service)
- Physical media backup (tape)

### Actors / User Roles
| Role | Responsibilities |
|------|------------------|
| **Tenant Admin** | Create/manage backup plans, configure retention, initiate restores, view reports |
| **Backup Operator** | Monitor backup jobs, investigate failures, trigger manual backups |
| **Security Auditor** | Review audit logs, verify encryption, compliance reporting |
| **System (Automated)** | Execute scheduled backups, manage lifecycle transitions, run validation jobs |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | Create, read, update, delete backup plans with schedule, retention, and target resources | P0 |
| FR-2 | Execute scheduled and on-demand backup jobs for all supported resource types | P0 |
| FR-3 | Support continuous backup (log-based) for RDS/Aurora/DynamoDB with PITR | P0 |
| FR-4 | Support snapshot-based backup for EBS, EFS, S3 | P0 |
| FR-5 | Orchestrate restore jobs: full, table-level, point-in-time, cross-region | P0 |
| FR-6 | Cross-region replication of backups for DR (async, configurable lag) | P0 |
| FR-7 | Backup validation: checksum verification, test restore sampling | P1 |
| FR-8 | Lifecycle management: transition to IA/Glacier/Deep Archive per retention policy | P1 |
| FR-9 | Backup job monitoring: status, progress, duration, size, throughput | P0 |
| FR-10 | Alerting on backup failures, SLA breaches, validation failures | P0 |
| FR-11 | RBAC for tenant isolation and role-based access | P0 |
| FR-12 | Audit logging for all backup/restore operations | P0 |
| FR-13 | Cost estimation and reporting per backup plan | P1 |
| FR-14 | Backup encryption: SSE-S3, SSE-KMS (customer-managed keys), SSE-C | P0 |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Availability** | Control plane availability | 99.99% (multi-AZ) |
| **Availability** | Data plane (backup execution) | 99.9% per job |
| **Durability** | Backup data durability | 99.999999999% (11 9's via S3) |
| **RPO** | Continuous backup (databases) | ≤ 15 minutes |
| **RPO** | Scheduled backup (file systems) | ≤ 1 hour |
| **RTO** | Critical workload restore | < 30 minutes |
| **RTO** | Standard workload restore | < 4 hours |
| **Latency** | API response (control plane) | p99 < 200ms |
| **Latency** | Backup job start (scheduled) | Within 5 min of schedule |
| **Scalability** | Concurrent backup jobs per tenant | 100+ |
| **Scalability** | Total backup storage per tenant | 100 PB+ |
| **Security** | Encryption at rest | AES-256 (SSE-S3/KMS) |
| **Security** | Encryption in transit | TLS 1.2+ |
| **Compliance** | Audit log retention | 7 years |

### Out of Scope
- Application-consistent backup orchestration (handled by pre/post scripts in agents)
- Bare-metal server backup
- Tape/offline media management
- Cross-cloud backup (AWS only in v1)
- Real-time replication (use database native replication)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Basis |
|--------|-------|-------|
| Tenants | 10,000 | Multi-tenant SaaS |
| Resources per tenant (avg) | 500 | Databases, volumes, buckets |
| Total resources | 5M | 10K × 500 |
| Backup plans per tenant | 50 | Multiple schedules per resource |
| Total backup plans | 500K | 10K × 50 |
| Scheduled backups/day | 2M | 500K plans × 4/day avg |
| On-demand backups/day | 50K | 1% of resources |
| Restore requests/day | 5K | 0.1% of resources |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| Backup plan CRUD | 1:100 | Write-heavy during setup, then read-heavy |
| Backup job status polls | 1000:1 | High read for monitoring dashboards |
| Restore job tracking | 100:1 | Polling during restore |
| Audit log writes | 100:1 | Append-only, high volume |

### Storage Estimation
**Assumptions:**
- Average resource size: 500 GB (databases), 1 TB (file systems)
- Daily change rate: 5% (databases), 2% (file systems)
- Compression ratio: 2:1 (databases), 1.5:1 (files)
- Deduplication: 30% savings across incremental backups

| Tier | Daily Ingest | Retention | Total Storage |
|------|--------------|-----------|---------------|
| **Hot (S3 Standard)** | 500 TB | 30 days | 15 PB |
| **Warm (S3 IA)** | 500 TB | 90 days | 45 PB |
| **Cold (Glacier)** | 500 TB | 1 year | 180 PB |
| **Archive (Deep Archive)** | 500 TB | 7 years | 1.26 EB |
| **Cross-region replica** | 500 TB | Same | 2× above |

**Total raw storage (single region): ~1.5 EB**
**With cross-region: ~3 EB**

### Bandwidth Estimation
| Direction | Volume | Calculation |
|-----------|--------|-------------|
| **Ingress (backup)** | 500 TB/day = 46 Gbps | 5M resources × 500 GB × 5% change / 86400s |
| **Egress (restore)** | 50 TB/day = 4.6 Gbps | 5K restores × 10 TB avg |
| **Cross-region replication** | 500 TB/day = 46 Gbps | Async, same as ingress |
| **Validation reads** | 50 TB/day = 4.6 Gbps | 10% sampling of backups |

### Key Observations
1. **Write-heavy ingestion** — Backup data flows continuously; optimize for sequential writes to S3
2. **Tiered storage critical** — 99% of data moves to Glacier/Deep Archive; cost optimization via lifecycle policies is essential
3. **Cross-region bandwidth** — Dedicated VPC endpoints or Direct Connect for replication traffic
4. **Restore parallelism** — RTO targets require parallel restore streams (multipart download, parallel table restore)
5. **Metadata scale** — 500K plans × 2M jobs/day = 2M job records/day; DynamoDB with TTL for job metadata

---

## 4. API Design

### API Endpoints

#### Backup Plan Management
```
POST   /v1/tenants/{tenantId}/backup-plans              # Create backup plan
GET    /v1/tenants/{tenantId}/backup-plans              # List backup plans (paginated)
GET    /v1/tenants/{tenantId}/backup-plans/{planId}     # Get backup plan details
PUT    /v1/tenants/{tenantId}/backup-plans/{planId}     # Update backup plan
DELETE /v1/tenants/{tenantId}/backup-plans/{planId}     # Delete backup plan
POST   /v1/tenants/{tenantId}/backup-plans/{planId}/execute  # Trigger on-demand backup
```

#### Backup Job Management
```
GET    /v1/tenants/{tenantId}/backup-jobs               # List jobs (filter: status, plan, time range)
GET    /v1/tenants/{tenantId}/backup-jobs/{jobId}       # Get job details + progress
GET    /v1/tenants/{tenantId}/backup-jobs/{jobId}/logs  # Get job execution logs
POST   /v1/tenants/{tenantId}/backup-jobs/{jobId}/cancel # Cancel running job
POST   /v1/tenants/{tenantId}/backup-jobs/{jobId}/retry  # Retry failed job
```

#### Restore Job Management
```
POST   /v1/tenants/{tenantId}/restore-jobs              # Create restore job
GET    /v1/tenants/{tenantId}/restore-jobs              # List restore jobs
GET    /v1/tenants/{tenantId}/restore-jobs/{jobId}      # Get restore job details + progress
GET    /v1/tenants/{tenantId}/restore-jobs/{jobId}/logs # Get restore logs
POST   /v1/tenants/{tenantId}/restore-jobs/{jobId}/cancel # Cancel restore
```

#### Point-in-Time Recovery
```
GET    /v1/tenants/{tenantId}/resources/{resourceId}/recovery-points  # List recoverable timestamps
POST   /v1/tenants/{tenantId}/resources/{resourceId}/pitr             # Initiate PITR restore
```

#### Cross-Region Replication
```
POST   /v1/tenants/{tenantId}/backup-plans/{planId}/replication       # Enable cross-region replication
GET    /v1/tenants/{tenantId}/backup-plans/{planId}/replication       # Get replication status
DELETE /v1/tenants/{tenantId}/backup-plans/{planId}/replication       # Disable replication
```

#### Validation & Compliance
```
POST   /v1/tenants/{tenantId}/backup-jobs/{jobId}/validate            # Trigger validation
GET    /v1/tenants/{tenantId}/validation-reports                      # List validation reports
GET    /v1/tenants/{tenantId}/compliance/report                       # Generate compliance report
```

### Request / Response Examples

#### Create Backup Plan
```json
POST /v1/tenants/tenant-123/backup-plans
{
  "name": "prod-database-daily",
  "description": "Daily backup for production Aurora cluster",
  "resourceArns": [
    "arn:aws:rds:us-east-1:123456789:cluster:prod-aurora"
  ],
  "schedule": {
    "type": "cron",
    "expression": "0 2 * * *",  // 2 AM UTC daily
    "timezone": "UTC"
  },
  "backupType": "CONTINUOUS",  // or SNAPSHOT
  "retentionPolicy": {
    "daily": { "count": 30, "storageClass": "STANDARD" },
    "weekly": { "count": 12, "storageClass": "INTELLIGENT_TIERING" },
    "monthly": { "count": 12, "storageClass": "GLACIER" },
    "yearly": { "count": 7, "storageClass": "DEEP_ARCHIVE" }
  },
  "encryption": {
    "type": "SSE_KMS",
    "kmsKeyId": "arn:aws:kms:us-east-1:123456789:key/abcd-efgh"
  },
  "crossRegionReplication": {
    "enabled": true,
    "destinationRegion": "us-west-2",
    "storageClass": "GLACIER_IR",
    "replicationLagTargetMinutes": 60
  },
  "validation": {
    "enabled": true,
    "frequency": "WEEKLY",
    "samplePercent": 10
  },
  "tags": {
    "environment": "production",
    "owner": "platform-team"
  }
}
```

**Response (201 Created):**
```json
{
  "planId": "plan-abc123",
  "name": "prod-database-daily",
  "status": "ACTIVE",
  "createdAt": "2024-01-15T10:30:00Z",
  "nextScheduledRun": "2024-01-16T02:00:00Z",
  "estimatedMonthlyCost": 2450.75
}
```

#### Initiate Restore Job
```json
POST /v1/tenants/tenant-123/restore-jobs
{
  "name": "restore-prod-to-staging",
  "sourceBackupJobId": "job-xyz789",
  "restoreType": "FULL",
  "target": {
    "type": "RDS_CLUSTER",
    "identifier": "staging-aurora",
    "region": "us-east-1",
    "parameterGroup": "staging-params",
    "subnetGroup": "staging-subnets",
    "securityGroups": ["sg-staging"]
  },
  "options": {
    "pointInTime": "2024-01-15T14:30:00Z",  // For PITR
    "tables": ["users", "orders", "products"],  // For table-level
    "renamePrefix": "restored_",
    "validateAfterRestore": true
  }
}
```

**Response (202 Accepted):**
```json
{
  "jobId": "restore-job-456",
  "status": "QUEUED",
  "estimatedDurationMinutes": 45,
  "createdAt": "2024-01-15T16:00:00Z"
}
```

#### List Recovery Points (PITR)
```json
GET /v1/tenants/tenant-123/resources/arn:aws:rds:us-east-1:123456789:cluster:prod-aurora/recovery-points?startTime=2024-01-10T00:00:00Z&endTime=2024-01-15T23:59:59Z
```

**Response:**
```json
{
  "recoveryPoints": [
    {
      "timestamp": "2024-01-15T14:30:00Z",
      "backupJobId": "job-abc",
      "earliestRestorableTime": "2024-01-15T00:00:00Z",
      "latestRestorableTime": "2024-01-15T14:30:00Z"
    }
  ],
  "continuousBackupEnabled": true,
  "retentionDays": 35
}
```

### Authentication / Authorization
- **Authentication**: AWS SigV4 / JWT (OIDC) for API access
- **Authorization**: RBAC with roles:
  - `BackupAdmin` — Full CRUD on plans, jobs, restores
  - `BackupOperator` — Read plans, trigger on-demand, view jobs, initiate restores
  - `BackupViewer` — Read-only access to plans, jobs, reports
  - `SecurityAuditor` — Read audit logs, compliance reports
- **Resource-level permissions**: Tenant isolation enforced at API gateway + service layer

### Pagination / Filtering
- **List endpoints**: `?pageSize=50&pageToken=abc&status=COMPLETED&startTime=2024-01-01T00:00:00Z`
- **Sorting**: `?sortBy=createdAt&sortOrder=desc`
- **Filtering**: By resource ARN, plan ID, status, date range, tags

### Idempotency
- **Create operations**: Client-generated `idempotencyKey` (UUID) in header `Idempotency-Key`
- **On-demand backup execute**: Idempotent per plan per 5-minute window
- **Restore job creation**: Idempotent with same `sourceBackupJobId` + `target` + `options`

### Error Handling
| HTTP Code | Error Code | Description | Retryable |
|-----------|------------|-------------|-----------|
| 400 | `INVALID_REQUEST` | Validation failed | No |
| 401 | `UNAUTHORIZED` | Invalid/missing auth | No |
| 403 | `FORBIDDEN` | Insufficient permissions | No |
| 404 | `NOT_FOUND` | Resource not found | No |
| 409 | `CONFLICT` | Duplicate plan name, job in progress | No |
| 429 | `RATE_LIMITED` | API rate limit exceeded | Yes (exponential backoff) |
| 500 | `INTERNAL_ERROR` | Service error | Yes |
| 503 | `SERVICE_UNAVAILABLE` | Maintenance/overload | Yes |
| 504 | `JOB_TIMEOUT` | Backup/restore exceeded max duration | Yes (retry job) |

---

## 5. Data Model & Database Design

### Core Entities

#### BackupPlan
| Field | Type | Description |
|-------|------|-------------|
| planId | UUID (PK) | Unique identifier |
| tenantId | UUID | Tenant isolation |
| name | String | User-defined name (unique per tenant) |
| description | String | Optional description |
| resourceArns | String[] | Target resource ARNs |
| schedule | JSON | Cron expression, timezone, type |
| backupType | Enum | CONTINUOUS, SNAPSHOT |
| retentionPolicy | JSON | Daily/weekly/monthly/yearly counts + storage classes |
| encryption | JSON | Type (SSE_S3, SSE_KMS, SSE_C), KMS key ID |
| crossRegionReplication | JSON | Enabled, destination region, storage class, lag target |
| validationConfig | JSON | Enabled, frequency, sample percent |
| tags | Map<String,String> | User tags |
| status | Enum | ACTIVE, PAUSED, DELETING |
| createdAt | Timestamp | Creation time |
| updatedAt | Timestamp | Last update |
| nextScheduledRun | Timestamp | Next cron execution |

#### BackupJob
| Field | Type | Description |
|-------|------|-------------|
| jobId | UUID (PK) | Unique identifier |
| tenantId | UUID | Tenant isolation |
| planId | UUID (FK) | Parent backup plan |
| resourceArn | String | Specific resource backed up |
| backupType | Enum | FULL, INCREMENTAL, CONTINUOUS_LOG |
| status | Enum | QUEUED, RUNNING, COMPLETED, FAILED, CANCELLED, VALIDATING |
| startTime | Timestamp | Job start |
| endTime | Timestamp | Job completion |
| durationSeconds | Integer | Execution duration |
| dataSizeBytes | Long | Raw data size |
| compressedSizeBytes | Long | Compressed size |
| deduplicatedSizeBytes | Long | After dedup |
| storageLocation | String | S3 URI (s3://bucket/prefix/jobId/) |
| storageClass | Enum | STANDARD, IA, GLACIER, DEEP_ARCHIVE |
| encryption | JSON | Encryption details |
| checksum | String | SHA-256 of backup manifest |
| errorMessage | String | If failed |
| retryCount | Integer | Number of retries |
| parentJobId | UUID | For incremental chain |
| createdAt | Timestamp | Record creation |

#### RestoreJob
| Field | Type | Description |
|-------|------|-------------|
| jobId | UUID (PK) | Unique identifier |
| tenantId | UUID | Tenant isolation |
| sourceBackupJobId | UUID (FK) | Source backup |
| restoreType | Enum | FULL, TABLE_LEVEL, PITR, FILE_LEVEL |
| targetConfig | JSON | Target resource config (type, identifier, region, params) |
| restoreOptions | JSON | Point-in-time, tables, rename prefix, validation |
| status | Enum | QUEUED, RUNNING, COMPLETED, FAILED, CANCELLED, VALIDATING |
| progressPercent | Integer | 0-100 |
| startTime | Timestamp | Restore start |
| endTime | Timestamp | Restore completion |
| durationSeconds | Integer | Execution duration |
| restoredSizeBytes | Long | Data restored |
| errorMessage | String | If failed |
| validationResult | JSON | Post-restore validation outcome |
| createdAt | Timestamp | Record creation |

#### RetentionPolicy (Embedded in BackupPlan)
| Field | Type | Description |
|-------|------|-------------|
| daily | Object | { count: 30, storageClass: "STANDARD" } |
| weekly | Object | { count: 12, storageClass: "INTELLIGENT_TIERING" } |
| monthly | Object | { count: 12, storageClass: "GLACIER" } |
| yearly | Object | { count: 7, storageClass: "DEEP_ARCHIVE" } |
| customRules | Array | [{ tag: "compliance", count: 2555, storageClass: "DEEP_ARCHIVE" }] |

#### ValidationReport
| Field | Type | Description |
|-------|------|-------------|
| reportId | UUID (PK) | Unique identifier |
| tenantId | UUID | Tenant isolation |
| backupJobId | UUID (FK) | Validated backup |
| validationType | Enum | CHECKSUM, TEST_RESTORE, SCHEMA_VALIDATION |
| status | Enum | PASSED, FAILED, PARTIAL |
| details | JSON | Checksums, restored row counts, errors |
| startedAt | Timestamp | Validation start |
| completedAt | Timestamp | Validation end |

#### CrossRegionReplicationStatus
| Field | Type | Description |
|-------|------|-------------|
| replicationId | UUID (PK) | Unique identifier |
| tenantId | UUID | Tenant isolation |
| planId | UUID (FK) | Source plan |
| destinationRegion | String | Target region |
| status | Enum | ENABLED, DISABLED, SYNCING, ERROR |
| lastReplicatedJobId | UUID | Last successfully replicated job |
| lastReplicatedAt | Timestamp | Time of last replication |
| replicationLagMinutes | Integer | Current lag |
| errorMessage | String | If error state |

### Database Selection

| Data Type | Store | Justification |
|-----------|-------|---------------|
| **BackupPlan, BackupJob, RestoreJob, ValidationReport, ReplicationStatus** | **DynamoDB** | High write throughput (2M jobs/day), single-digit ms latency for job status, flexible schema for JSON configs, TTL for auto-expiry of old job records, global tables for cross-region metadata |
| **Audit Logs** | **OpenSearch (Amazon OpenSearch Service)** | Full-text search, time-range queries, compliance reporting, 7-year retention with tiered storage (UltraWarm/Cold) |
| **Backup Manifests / Catalog** | **S3 + Athena/Glue** | Immutable, cost-effective, queryable via SQL for compliance/audit, partition by tenant/date |
| **Resource Inventory (cached)** | **ElastiCache Redis** | Fast lookup of resource metadata during backup scheduling, TTL-based refresh |
| **Cross-region Metadata Sync** | **DynamoDB Global Tables** | Active-active metadata replication for DR control plane |

### Schema Design (DynamoDB)

**Table: BackupPlans**
```
PK: tenantId (String)
SK: planId (String)
GSI1: tenantId-status-index (PK: tenantId, SK: status#updatedAt)
GSI2: resourceArn-index (PK: resourceArn, SK: tenantId)  -- For finding plans by resource
Attributes: name, description, resourceArns, schedule, backupType, retentionPolicy, encryption, crossRegionReplication, validationConfig, tags, status, createdAt, updatedAt, nextScheduledRun
TTL: None (plans persist until deleted)
```

**Table: BackupJobs**
```
PK: tenantId (String)
SK: jobId (String)  -- UUID with timestamp prefix for time-ordered scans
GSI1: tenantId-planId-index (PK: tenantId, SK: planId#startTime)
GSI2: tenantId-status-index (PK: tenantId, SK: status#startTime)
GSI3: resourceArn-index (PK: resourceArn, SK: startTime)
Attributes: planId, resourceArn, backupType, status, startTime, endTime, durationSeconds, dataSizeBytes, compressedSizeBytes, deduplicatedSizeBytes, storageLocation, storageClass, encryption, checksum, errorMessage, retryCount, parentJobId, createdAt
TTL: 90 days (auto-expire completed/failed job metadata; manifests in S3 retained per policy)
```

**Table: RestoreJobs**
```
PK: tenantId (String)
SK: jobId (String)
GSI1: tenantId-sourceJobId-index (PK: tenantId, SK: sourceBackupJobId#startTime)
GSI2: tenantId-status-index (PK: tenantId, SK: status#startTime)
Attributes: sourceBackupJobId, restoreType, targetConfig, restoreOptions, status, progressPercent, startTime, endTime, durationSeconds, restoredSizeBytes, errorMessage, validationResult, createdAt
TTL: 30 days
```

**Table: CrossRegionReplicationStatus**
```
PK: tenantId (String)
SK: replicationId (String)
GSI1: tenantId-planId-index (PK: tenantId, SK: planId)
Attributes: planId, destinationRegion, status, lastReplicatedJobId, lastReplicatedAt, replicationLagMinutes, errorMessage
TTL: None
```

### Indexing Strategy
| Query Pattern | Index |
|---------------|-------|
| List plans for tenant (active) | GSI1 on BackupPlans (tenantId, status#updatedAt) |
| Find plans targeting a resource | GSI2 on BackupPlans (resourceArn, tenantId) |
| List jobs for a plan (recent first) | GSI1 on BackupJobs (tenantId, planId#startTime) |
| List jobs by status for monitoring | GSI2 on BackupJobs (tenantId, status#startTime) |
| Find all jobs for a resource | GSI3 on BackupJobs (resourceArn, startTime) |
| List restores for a source backup | GSI1 on RestoreJobs (tenantId, sourceBackupJobId#startTime) |
| List restores by status | GSI2 on RestoreJobs (tenantId, status#startTime) |

### Partitioning / Sharding
- **DynamoDB**: Natural partitioning by `tenantId` (PK) — scales to 10K tenants with even distribution
- **S3 Backup Data**: Partitioned by `tenantId/year/month/day/planId/jobId/` — enables lifecycle policies per prefix, parallel restore via multipart
- **OpenSearch**: Index per month (`audit-logs-2024-01`), rollover at 50 GB, tier to UltraWarm after 30 days, Cold after 90 days

### Data Lifecycle
| Data | Hot Retention | Warm Retention | Cold Retention | Archive | Deletion |
|------|---------------|----------------|----------------|---------|----------|
| Backup job metadata (DynamoDB) | 90 days | — | — | — | TTL auto-delete |
| Restore job metadata (DynamoDB) | 30 days | — | — | — | TTL auto-delete |
| Backup manifests (S3) | 30 days (STANDARD) | 90 days (IA) | 1 year (Glacier) | 7 years (Deep Archive) | Lifecycle policy |
| Audit logs (OpenSearch) | 30 days (Hot) | 90 days (UltraWarm) | 1 year (Cold) | 7 years (Frozen) | ILM policy |
| Cross-region replica metadata | Same as primary | Same | Same | Same | Sync with primary |

---

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    subgraph Client["Clients"]
        UI[Web Console]
        CLI[CLI / SDK]
        API[REST API Consumers]
    end

    subgraph Edge["Edge Layer"]
        CF[CloudFront CDN]
        WAF[WAF]
        APIGW[API Gateway]
        AUTH[Auth Service]
    end

    subgraph ControlPlane["Control Plane (Multi-AZ)"]
        PLAN[Backup Plan Service]
        JOB[Backup Job Scheduler]
        RESTORE[Restore Orchestrator]
        REPL[Replication Manager]
        VALID[Validation Service]
        CATALOG[Catalog Service]
        METRICS[Metrics Collector]
    end

    subgraph DataPlane["Data Plane (Workers)"]
        AGENT[Backup Agents]
        WORKER[Backup Workers]
        RESTORE_WORKER[Restore Workers]
        VALID_WORKER[Validation Workers]
    end

    subgraph Storage["Storage Layer"]
        S3_PRIMARY[(S3 Primary Region)]
        S3_DR[(S3 DR Region)]
        DDB[(DynamoDB Global Tables)]
        REDIS[(ElastiCache Redis)]
        OS[(OpenSearch)]
    end

    subgraph Async["Async Processing"]
        SQS_JOB[SQS: Job Queue]
        SQS_RESTORE[SQS: Restore Queue]
        SQS_VALID[SQS: Validation Queue]
        SQS_REPL[SQS: Replication Queue]
        EB[EventBridge]
        SFN[Step Functions]
    end

    subgraph Monitoring["Observability"]
        CW[CloudWatch]
        XRAY[X-Ray]
        SNS[SNS Alerts]
    end

    UI --> CF
    CLI --> CF
    API --> CF
    CF --> WAF
    WAF --> APIGW
    APIGW --> AUTH
    AUTH --> PLAN
    AUTH --> JOB
    AUTH --> RESTORE
    AUTH --> REPL
    AUTH --> VALID
    AUTH --> CATALOG

    PLAN --> DDB
    PLAN --> EB
    JOB --> SQS_JOB
    JOB --> DDB
    JOB --> EB
    RESTORE --> SQS_RESTORE
    RESTORE --> DDB
    REPL --> SQS_REPL
    REPL --> DDB
    VALID --> SQS_VALID
    VALID --> DDB
    CATALOG --> S3_PRIMARY
    CATALOG --> DDB
    CATALOG --> OS

    SQS_JOB --> WORKER
    SQS_RESTORE --> RESTORE_WORKER
    SQS_VALID --> VALID_WORKER
    SQS_REPL --> WORKER

    WORKER --> AGENT
    WORKER --> S3_PRIMARY
    WORKER --> DDB
    RESTORE_WORKER --> S3_PRIMARY
    RESTORE_WORKER --> DDB
    VALID_WORKER --> S3_PRIMARY
    VALID_WORKER --> DDB

    S3_PRIMARY -->|Cross-Region Replication| S3_DR
    DDB <-->|Global Tables| DDB_DR[(DynamoDB DR Region)]

    EB --> SFN
    SFN --> WORKER
    SFN --> RESTORE_WORKER
    SFN --> VALID_WORKER

    WORKER --> CW
    RESTORE_WORKER --> CW
    VALID_WORKER --> CW
    PLAN --> CW
    JOB --> CW
    RESTORE --> CW
    REPL --> CW
    VALID --> CW
    CATALOG --> CW

    CW --> SNS
    XRAY --> CW
```

### Component Responsibilities

| Component | Responsibility | Scaling |
|-----------|----------------|---------|
| **API Gateway** | Request routing, auth, rate limiting, request/response transformation | Managed, auto-scales |
| **Auth Service** | JWT validation, RBAC evaluation, tenant context injection | Lambda (stateless) |
| **Backup Plan Service** | CRUD for plans, schedule validation, cost estimation, next-run calculation | ECS Fargate (stateless) |
| **Backup Job Scheduler** | Cron evaluation, job creation, idempotency, queue submission | EventBridge Scheduler + Lambda |
| **Backup Workers** | Execute backup: snapshot, log streaming, compression, encryption, upload to S3 | ECS Fargate (auto-scale on SQS depth) |
| **Backup Agents** | Resource-specific logic: RDS (pg_basebackup/xtrabackup), DynamoDB (export), EBS (snapshot), S3 (inventory) | Sidecar containers / Lambda |
| **Restore Orchestrator** | Restore job creation, target validation, progress tracking, cleanup | ECS Fargate |
| **Restore Workers** | Download from S3, decompress, decrypt, restore to target (parallel streams) | ECS Fargate (auto-scale) |
| **Replication Manager** | Cross-region copy orchestration, lag monitoring, failover coordination | Step Functions + Lambda |
| **Validation Service** | Checksum verification, test restore sampling, schema validation | Step Functions + Lambda |
| **Catalog Service** | Backup manifest generation, S3 inventory, Athena/Glue integration | Lambda + Athena |
| **Metrics Collector** | Aggregate job metrics, SLA tracking, cost calculation | Lambda + CloudWatch |

### Communication Patterns

| Interaction | Pattern | Technology |
|-------------|---------|------------|
| Client → API | Synchronous REST | HTTPS/JSON |
| API → Services | Synchronous gRPC | Internal ALB + gRPC |
| Scheduler → Workers | Asynchronous | SQS (FIFO for ordering) |
| Workers → Storage | Streaming upload | S3 Multipart Upload |
| Cross-region replication | Asynchronous | S3 CRR + SQS + Step Functions |
| Event notifications | Event-driven | EventBridge |
| Long-running workflows | Orchestration | Step Functions |
| Inter-service async | Event-driven | EventBridge |

### Request / Data Flow

#### 1. Scheduled Backup Execution
```
EventBridge Scheduler (cron) 
  → Lambda (create job record in DynamoDB, enqueue to SQS)
  → SQS (FIFO queue per tenant/plan)
  → ECS Fargate Workers (poll SQS)
    → Backup Agent (resource-specific)
      → RDS: pg_basebackup / xtrabackup stream → S3 multipart
      → DynamoDB: Export to S3 → S3
      → EBS: Create snapshot → Copy to S3 (via EBS direct API)
      → S3: S3 Inventory / Batch Operations
    → Compress (zstd) + Encrypt (SSE-KMS) → S3
    → Write manifest (JSON) → S3
    → Update DynamoDB job record (COMPLETED, size, checksum, location)
    → EventBridge: BackupJobCompleted event
  → Validation Service (async, sampled)
    → Download manifest + sample objects → Verify checksums
    → Test restore to ephemeral target (optional)
    → Write ValidationReport → DynamoDB + OpenSearch
```

#### 2. Continuous Backup (PITR) for Databases
```
RDS/Aurora: Native continuous backup → Transaction logs streamed to S3 (managed by RDS)
DynamoDB: PITR enabled → Change stream → S3 (managed by DynamoDB)
Our Service: 
  → Catalog Service polls RDS/DDB for recovery points
  → Stores recovery point metadata in DynamoDB
  → PITR Restore API: 
      → Calculate required log segments + base backup
      → Restore Orchestrator coordinates parallel log replay
      → Restore Workers download base + logs → Replay to target
```

#### 3. Cross-Region Replication
```
Backup Job Completed (EventBridge)
  → Replication Manager (Step Function)
    → Check replication config for plan
    → S3 Batch Replication (or CRR) to DR region bucket
    → Wait for replication completion (S3 Event Notifications → SQS → Lambda)
    → Update CrossRegionReplicationStatus in DynamoDB Global Tables
    → If lag > threshold: Alert via SNS
```

#### 4. Restore Execution
```
Client → Create Restore Job (API)
  → Restore Orchestrator validates target, creates job record
  → Enqueue to Restore SQS (priority queue for critical)
  → Restore Workers (auto-scaled)
    → Download backup manifest from S3
    → Parallel multipart download of backup segments
    → Decrypt (KMS) + Decompress (zstd)
    → Resource-specific restore:
        → RDS: Restore snapshot + apply logs (PITR)
        → DynamoDB: Import from S3
        → EBS: Create volume from snapshot → Attach
        → S3: Copy objects with prefix
    → Progress updates → DynamoDB (progressPercent)
    → Post-restore validation (if enabled)
    → EventBridge: RestoreJobCompleted
```

### Technology Choices

| Layer | Choice | Rationale |
|-------|--------|-----------|
| **API Gateway** | Amazon API Gateway (REST) | Managed, auth integration, throttling, custom domains |
| **Auth** | AWS Cognito + Lambda Authorizer | OIDC, RBAC, tenant context |
| **Compute (Control Plane)** | ECS Fargate | Serverless containers, no EC2 management, fine-grained scaling |
| **Compute (Workers)** | ECS Fargate + EC2 Auto Scaling (GPU for compression) | Burstable workloads, spot instances for cost |
| **Job Queue** | SQS FIFO | Ordering per resource, exactly-once, DLQ for failures |
| **Orchestration** | Step Functions | Visual workflows, error handling, retries, parallelism |
| **Scheduler** | EventBridge Scheduler | Managed cron, timezone support, high availability |
| **Metadata DB** | DynamoDB Global Tables | Single-digit ms, active-active multi-region, TTL, streams |
| **Cache** | ElastiCache Redis (Cluster Mode) | Resource inventory, rate limiting, session cache |
| **Object Storage** | S3 (Standard, IA, Glacier, Deep Archive) | 11 9's durability, lifecycle policies, CRR, Batch Operations |
| **Search/Analytics** | OpenSearch Service | Audit log search, compliance dashboards |
| **Event Bus** | EventBridge | Decoupled events, schema registry, replay |
| **Monitoring** | CloudWatch + X-Ray | Metrics, logs, traces, alarms, dashboards |
| **Alerting** | SNS + ChatOps (Slack/PagerDuty) | Multi-channel notifications |
| **Secrets** | Secrets Manager | KMS keys, DB passwords, API keys |
| **IaC** | CDK / CloudFormation | GitOps deployment |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Scheduled Backup Execution (Step-by-Step)

```mermaid
sequenceDiagram
    participant Scheduler as EventBridge Scheduler
    participant Lambda as Job Creator Lambda
    participant DDB as DynamoDB
    participant SQS as SQS FIFO Queue
    participant Worker as Backup Worker (Fargate)
    participant Agent as Backup Agent
    participant S3 as S3 Primary
    participant KMS as KMS
    participant EB as EventBridge
    participant Validation as Validation Service

    Scheduler->>Lambda: Trigger (cron expression)
    Lambda->>DDB: PutItem BackupJob (status=QUEUED)
    Lambda->>SQS: SendMessage (jobId, planId, resourceArn)
    Worker->>SQS: ReceiveMessage (long poll)
    Worker->>DDB: UpdateItem (status=RUNNING, startTime)
    Worker->>Agent: Execute backup (resource-specific)
    alt RDS/Aurora
        Agent->>RDS: pg_basebackup / xtrabackup stream
    else DynamoDB
        Agent->>DDB: StartExportTableToS3
    else EBS
        Agent->>EC2: CreateSnapshot + Copy to S3
    else S3
        Agent->>S3: S3 Batch Operations COPY
    end
    Agent-->>Worker: Stream of backup data
    Worker->>Worker: Compress (zstd level 3)
    Worker->>KMS: GenerateDataKey (for SSE-KMS)
    Worker->>S3: Multipart Upload (parallel parts)
    Worker->>S3: PutObject Manifest (JSON)
    Worker->>DDB: UpdateItem (status=COMPLETED, size, checksum, location)
    Worker->>EB: PutEvent BackupJobCompleted
    EB->>Validation: Trigger (sampled)
    Validation->>S3: GetObject (manifest + samples)
    Validation->>Validation: Verify checksums
    Validation->>DDB: PutItem ValidationReport
```

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent backups for same resource** | SQS FIFO queue with `MessageGroupId = resourceArn` ensures sequential execution; on-demand backup waits for scheduled to complete |
| **Concurrent restores to same target** | Restore Orchestrator acquires distributed lock (DynamoDB conditional write) on target resource; second restore queued or rejected |
| **Worker scaling race** | SQS `ApproximateNumberOfMessages` metric drives target tracking scaling policy; max workers capped per tenant |
| **Duplicate job submission** | Idempotency key in DynamoDB (PK: tenantId, SK: idempotencyKey) with TTL 5 min; duplicate returns existing jobId |

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **Backup Plan CRUD** | Strong (DynamoDB) | Immediate visibility for subsequent operations |
| **Backup Job Status** | Strong (DynamoDB) | Real-time progress polling requires latest state |
| **Restore Job Progress** | Strong (DynamoDB) | User-facing progress bar |
| **Cross-region Replication Status** | Eventual (Global Tables) | Async replication; lag typically < 1s |
| **Audit Logs** | Eventual (OpenSearch) | Near-real-time (seconds); acceptable for compliance |
| **Catalog/Manifests** | Eventual (S3) | S3 strong read-after-write for new objects; manifests immutable |

### Caching Strategy

| Cache | TTL | Invalidation | Use Case |
|-------|-----|--------------|----------|
| **Resource Inventory** | 5 min | EventBridge on resource tag change | Scheduler needs resource metadata |
| **Backup Plan Config** | 1 min | DynamoDB Stream → Lambda → Redis DEL | Workers fetch plan config |
| **KMS Data Keys** | 5 min | Auto-expiry | Workers cache plaintext data keys for encryption |
| **Tenant Quotas** | 10 min | Admin API → Redis SET | Rate limiting, concurrent job limits |
| **Recovery Points (PITR)** | 30 sec | RDS/DDB native | PITR API reads latest restorable time |

### Asynchronous Processing

| Queue | Pattern | Retry Policy | DLQ |
|-------|---------|--------------|-----|
| **Backup Job Queue (SQS FIFO)** | Competing consumers | 3 retries, exponential backoff (2, 4, 8 min) | Yes (after 3 failures) |
| **Restore Job Queue (SQS Standard + Priority)** | Priority by RTO tier | 2 retries, 5 min backoff | Yes |
| **Validation Queue (SQS Standard)** | Batch processing (10 msgs) | 1 retry | Yes |
| **Replication Queue (SQS Standard)** | Ordered per plan | 5 retries, 10 min backoff | Yes |
| **EventBridge → Step Functions** | Orchestration | Built-in retry/catch | Failed execution history |

**Dead Letter Queue Handling:**
- DLQ messages → Lambda → Alert (SNS) + Write to DDB `FailedJobs` table
- Manual retry via API: `POST /jobs/{jobId}/retry` re-drives from DLQ

### Failure Scenarios & Recovery

| Failure Point | Detection | Recovery Mechanism |
|---------------|-----------|-------------------|
| **Worker crashes mid-backup** | Heartbeat timeout (30s) in DDB job record | SQS message visibility timeout → another worker picks up; manifest tracks uploaded parts; resume multipart upload |
| **S3 upload fails (network)** | Worker catches SDK exception | Retry with exponential backoff; multipart upload resume via upload ID |
| **KMS throttling** | `ThrottlingException` | Client-side retry with jitter; cache data keys |
| **RDS snapshot fails** | RDS event `snapshot-failed` | EventBridge → Lambda → Retry job (increment retryCount) |
| **Cross-region replication lag > threshold** | CloudWatch metric `ReplicationLag` | SNS alert; Replication Manager Step Function investigates |
| **Restore target unavailable** | Pre-flight check fails | Job marked FAILED; user notified; manual intervention |
| **Validation checksum mismatch** | Validation Worker compares manifest | ValidationReport = FAILED; SNS alert; quarantine backup (tag) |
| **DynamoDB Global Tables conflict** | `TransactionCanceledException` | Last-writer-wins with vector clock; manual resolution for plans |
| **AZ outage (control plane)** | Health check failures | Multi-AZ ECS Fargate; API Gateway failover; DDB Global Tables serve from other region |
| **Region outage (data plane)** | S3 CRR lag, DDB Global Tables | DR failover: promote DR region control plane; restore from DR region S3 |

### Bottleneck Analysis

| Bottleneck | Impact | Mitigation |
|------------|--------|------------|
| **S3 multipart upload throughput** | Large backups (>10 TB) take hours | Parallel parts (100+), S3 Transfer Acceleration, Direct Connect |
| **KMS encryption throughput** | Encrypting 500 TB/day | Cache data keys (5 min), use AES-GCM hardware acceleration, request KMS quota increase |
| **DynamoDB write capacity (job metadata)** | 2M jobs/day = ~23 writes/sec avg, bursts higher | On-demand capacity mode; batch writes via `BatchWriteItem` |
| **Worker container startup latency** | Cold start adds 30-60s per job | Pre-warmed pool (min 10 workers), Fargate Spot for burst |
| **Cross-region replication bandwidth** | 46 Gbps sustained | S3 CRR (managed), dedicated VPC endpoints, schedule large backups off-peak |
| **PITR log replay time** | Replaying days of logs for point-in-time | Parallel log application, pre-warmed restore instances, Aurora clone for fast PITR |
| **Validation sampling overhead** | 10% sample of 500 TB = 50 TB reads/day | Intelligent sampling (changed blocks only), Glacier Instant Retrieval for validation |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Component | Scaling Mechanism | Limits |
|-----------|-------------------|--------|
| **API Gateway** | Managed, automatic | 10K RPS default (quotable) |
| **Control Plane Services (ECS Fargate)** | Target tracking (CPU > 70%, RequestCountPerTarget > 100) | 1000 tasks/service (quotable) |
| **Backup Workers (ECS Fargate)** | SQS queue depth (1 msg per 2 vCPU) + custom metric `JobsPending` | 5000 concurrent tasks (quotable); Spot fleet for cost |
| **Restore Workers** | Priority queue depth + RTO tier | Same as backup workers |
| **DynamoDB** | On-demand capacity / Provisioned with autoscaling | 40K RCU/WCU per table (quotable) |
| **ElastiCache Redis** | Cluster mode: add shards | 500 nodes/cluster |
| **S3** | Unlimited (partitioned by prefix) | 3,500 PUT/5,500 GET per prefix (use hash prefix) |
| **Step Functions** | Express workflows for high volume | 100K executions/sec (standard), 1M (express) |

**S3 Prefix Strategy for Scale:**
```
s3://backup-bucket/{tenantId}/{year}/{month}/{day}/{planId}/{jobId}/{partNumber}
```
- Hash `tenantId` first 2 chars as top-level prefix to distribute partitions
- Enables parallel restore via `ListObjectsV2` with delimiter

### Load Balancing
- **API Gateway** → **ALB** → **ECS Fargate Services** (target groups)
- **ALB** config: Least outstanding requests, slow start mode (30s), deregistration delay (30s)
- **Cross-zone load balancing** enabled
- **Health checks**: `/health` endpoint (checks DDB, Redis, S3 connectivity)

### Fault Tolerance

| Layer | Redundancy | Failover |
|-------|------------|----------|
| **Control Plane** | 3 AZs, ECS Fargate (managed AZ spread) | Automatic (ALB health checks) |
| **Metadata (DynamoDB)** | Global Tables (3 regions) | Automatic (client-side retry with endpoint discovery) |
| **Cache (Redis)** | Cluster mode with replicas (1 primary + 2 replicas per shard) | Automatic (ElastiCache failover) |
| **Object Storage (S3)** | 3 AZs within region + CRR to DR region | Automatic (S3 CRR); manual DR promotion |
| **Job Queue (SQS)** | Standard: 3 AZs; FIFO: 3 AZs | Automatic |
| **Workers** | Spot + On-Demand mix; multiple AZs | ASG replaces unhealthy; SQS visibility timeout handles in-flight |

### Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **Control Plane Availability** | 99.99% | Multi-AZ ECS, ALB, API Gateway, DDB Global Tables |
| **Data Plane Availability** | 99.9% per job | Worker retries, SQS DLQ, Spot interruption handling (2-min notice) |
| **RPO (Continuous Backup)** | ≤ 15 min | RDS/DDB native PITR + our catalog sync every 5 min |
| **RPO (Scheduled Backup)** | ≤ 1 hour | EventBridge Scheduler precision + job queue latency |
| **RTO (Critical Restore)** | < 30 min | Pre-warmed restore workers, parallel download, Aurora clone |
| **RTO (Standard Restore)** | < 4 hours | Standard worker pool, Glacier retrieval (Expedited: 1-5 min, Standard: 3-5 hrs) |
| **DR Failover Time** | < 15 min | DDB Global Tables active-active; S3 CRR; Route 53 failover; Runbook automation |

**DR Architecture:**
```
Primary Region (us-east-1)          DR Region (us-west-2)
┌─────────────────────────┐         ┌─────────────────────────┐
│ API Gateway (Active)    │         │ API Gateway (Passive)   │
│ ECS Fargate (Active)    │         │ ECS Fargate (Standby)   │
│ DynamoDB Global Table   │◄───────►│ DynamoDB Global Table   │
│ S3 Primary              │────CRR─►│ S3 Replica              │
│ EventBridge             │         │ EventBridge (Replica)   │
└─────────────────────────┘         └─────────────────────────┘
         │                                    │
         └──── Route 53 Failover (Health Check) ┘
```

### Performance Optimization

| Optimization | Technique | Impact |
|--------------|-----------|--------|
| **Backup Throughput** | zstd compression (level 3: 300 MB/s/core), parallel S3 multipart (100 parts) | 2-3× faster upload |
| **Restore Throughput** | Parallel multipart download (S3 byte-range), parallel table restore (DDB import) | 5-10× faster restore |
| **PITR Speed** | Aurora clone (copy-on-write) for base + parallel log replay | < 5 min for 10 TB |
| **Metadata Queries** | DynamoDB GSI + projection expressions; Redis cache for hot plans | p99 < 10ms |
| **Cost Optimization** | S3 Intelligent-Tiering for unknown access; Lifecycle to Glacier/Deep Archive | 40-60% storage cost reduction |
| **Network** | VPC Endpoints (Gateway for S3/DDB, Interface for KMS/Secrets); Transfer Acceleration for cross-region | Eliminate NAT costs, reduce latency |

---

## 9. Security & Data Protection

### Authentication
- **API Access**: AWS SigV4 (for AWS callers) + JWT/OIDC (for console/CLI)
- **Token Validation**: Lambda Authorizer at API Gateway (validates JWT, extracts tenantId, roles)
- **Service-to-Service**: mTLS via AWS PrivateLink + IAM roles for service accounts (IRSA)

### Authorization (RBAC)
| Role | Backup Plans | Backup Jobs | Restore Jobs | Replication | Validation | Audit Logs |
|------|--------------|-------------|--------------|-------------|------------|------------|
| BackupAdmin | CRUD | Read, Execute, Cancel | CRUD | CRUD | Read, Trigger | Read |
| BackupOperator | Read | Read, Execute, Cancel, Retry | Create, Read, Cancel | Read | Read, Trigger | Read |
| BackupViewer | Read | Read | Read | Read | Read | Read |
| SecurityAuditor | Read | Read | Read | Read | Read | Read, Export |

**Implementation**: Policy evaluation in Lambda Authorizer + service-layer checks (defense in depth)

### Data Encryption

| State | Mechanism | Key Management |
|-------|-----------|----------------|
| **In Transit (Client→API)** | TLS 1.2+ (API Gateway managed cert) | AWS Certificate Manager |
| **In Transit (Service→Service)** | mTLS (ALB + target group) | ACM Private CA |
| **In Transit (Worker→S3)** | TLS 1.2+ (S3 endpoint) | AWS managed |
| **At Rest (S3 Backup Data)** | SSE-S3 (default) / SSE-KMS (customer) / SSE-C (customer provided) | KMS (AWS managed or CMK) |
| **At Rest (DynamoDB)** | AWS managed encryption (AES-256) | AWS owned key |
| **At Rest (OpenSearch)** | Encryption at rest (EBS encrypted volumes) | KMS CMK |
| **At Rest (Redis)** | In-transit encryption (TLS) + at-rest (EBS) | KMS CMK |
| **Secrets (DB passwords, API keys)** | Secrets Manager | KMS CMK |

**Key Hierarchy:**
```
Root KMS Key (per tenant, per region)
  ├── Backup Data Key (DEK) - generated per job, encrypted by root
  ├── Manifest Key - encrypts manifest metadata
  └── Catalog Key - encrypts catalog indexes
```
- DEK cached in worker memory (5 min TTL)
- Key rotation: Annual for root; per-job for DEK

### PII / Sensitive Data Handling
- **Data Minimization**: Backup service never logs actual backup content; only metadata (size, checksum, location)
- **Masking**: Resource ARNs in logs; tenant IDs hashed in metrics
- **Access Restrictions**: 
  - Backup data in S3: Bucket policies restrict to backup service role + tenant-specific KMS key
  - Cross-tenant access denied by IAM conditions (`aws:ResourceTag/tenantId`)
- **Retention**: Configurable per compliance tag; legal hold prevents deletion

### Abuse Prevention
- **Rate Limiting**: API Gateway usage plans (1000 req/min/tenant burst, 100 req/min sustained)
- **Concurrent Job Limits**: Per-tenant quota (default 100 concurrent backups, 10 concurrent restores)
- **Resource Quotas**: Max backup storage per tenant (configurable, default 1 PB)
- **Anomaly Detection**: CloudWatch metric math on `BackupDataIngressBytes` — alert on 3σ spike
- **Malicious Delete Protection**: MFA Delete on S3 buckets; `DeleteMarker` retention 30 days

### Audit Logging
| Event | Logged Fields | Destination |
|-------|---------------|-------------|
| Backup Plan CRUD | tenantId, userId, planId, action, before/after state | OpenSearch (audit-logs index) |
| Backup Job Start/Complete/Fail | tenantId, jobId, planId, resourceArn, size, duration, status | OpenSearch + CloudWatch |
| Restore Job CRUD | tenantId, jobId, sourceJobId, target, options, status | OpenSearch |
| Replication Enable/Disable/Fail | tenantId, planId, destinationRegion, status | OpenSearch |
| Validation Trigger/Result | tenantId, jobId, type, status, details | OpenSearch |
| AuthZ Decisions | tenantId, userId, resource, action, allow/deny | OpenSearch |
| Data Access (restore download) | tenantId, userId, jobId, bytes, sourceRegion | OpenSearch |

**Log Format**: Structured JSON with `traceId` (X-Ray), `spanId`, `timestamp`, `serviceName`
**Retention**: 7 years (OpenSearch ILM: Hot 30d → UltraWarm 90d → Cold 1y → Frozen 7y)

---

## 10. Observability & Operations

### Metrics

#### Business Metrics
| Metric | Dimensions | Target | Alert Threshold |
|--------|------------|--------|-----------------|
| `BackupJobsSucceeded` | tenantId, planId, resourceType | 100% | < 99.9% per hour |
| `BackupJobsFailed` | tenantId, planId, errorCode | 0 | > 0 for 5 min |
| `RestoreJobsSucceeded` | tenantId, restoreType | 100% | < 99.5% per day |
| `RestoreJobsFailed` | tenantId, errorCode | 0 | > 0 |
| `RPOCompliance` | tenantId, planId | 100% | < 100% (any breach) |
| `RTOCompliance` | tenantId, restoreType, tier | 100% | < 100% |
| `CrossRegionReplicationLag` | tenantId, planId, destinationRegion | < 60 min | > 120 min |
| `BackupStorageBytes` | tenantId, storageClass | — | > 80% quota |
| `ValidationPassRate` | tenantId, validationType | > 99% | < 95% |

#### Infrastructure Metrics
| Metric | Source | Alert Threshold |
|--------|--------|-----------------|
| `APILatencyP99` | API Gateway | > 500ms |
| `WorkerCPUUtilization` | ECS/CloudWatch | > 80% for 10 min |
| `WorkerMemoryUtilization` | ECS/CloudWatch | > 85% |
| `SQSQueueDepth` | SQS | > 1000 for 15 min |
| `DynamoDBThrottledRequests` | DynamoDB | > 0 for 5 min |
| `S3ReplicationLatency` | S3 | > 30 min |
| `KMSThrottles` | KMS | > 10/min |

### Logging
- **Format**: JSON with fields: `timestamp`, `level`, `service`, `traceId`, `spanId`, `tenantId`, `message`, `structuredData`
- **Levels**: DEBUG (dev), INFO (production), WARN, ERROR
- **Correlation**: X-Ray trace ID propagated via `X-Amzn-Trace-Id` header
- **Destinations**: CloudWatch Logs (real-time), S3 (archival via Firehose), OpenSearch (search/analytics)
- **Sampling**: 100% for ERROR/WARN; 10% for INFO (high-volume services)

### Distributed Tracing
- **Instrumentation**: AWS X-Ray SDK (Go/Python/Node) in all services
- **Trace Context**: Propagated via HTTP headers (`X-Amzn-Trace-Id`), SQS message attributes, EventBridge event fields
- **Key Spans**: 
  - API Gateway → Auth → Service
  - Scheduler → Job Creation → SQS Enqueue
  - Worker → Agent → S3 Upload → DDB Update
  - Restore Orchestrator → Worker → S3 Download → Target Restore
- **Sampling**: 5% default; 100% for errors; configurable per tenant

### Alerting

| Alert | Condition | Severity | Notification | Runbook |
|-------|-----------|----------|--------------|---------|
| `BackupJobFailureRate` | > 1% failures in 15 min | Critical | PagerDuty + Slack | [Runbook: Backup Failures](runbooks/backup-failures.md) |
| `RPOBreach` | Any plan exceeds RPO target | Critical | PagerDuty + Slack | [Runbook: RPO Breach](runbooks/rpo-breach.md) |
| `RTOBreach` | Restore exceeds RTO target | Critical | PagerDuty + Slack | [Runbook: RTO Breach](runbooks/rto-breach.md) |
| `ReplicationLagHigh` | Lag > 2× target for 30 min | Warning | Slack | [Runbook: Replication Lag](runbooks/replication-lag.md) |
| `WorkerPoolExhausted` | Queue depth > 5000 for 10 min | Warning | Slack | [Runbook: Scale Workers](runbooks/scale-workers.md) |
| `DDBThrottling` | Throttled requests > 0 for 5 min | Warning | Slack | [Runbook: DDB Throttling](runbooks/ddb-throttling.md) |
| `KMSThrottling` | Throttles > 10/min | Warning | Slack | [Runbook: KMS Quota](runbooks/kms-quota.md) |
| `StorageQuotaNearLimit` | > 80% tenant quota used | Info | Email (daily digest) | [Runbook: Quota Management](runbooks/quota.md) |
| `ValidationFailure` | Any validation FAILED | Warning | Slack + Email | [Runbook: Validation Failure](runbooks/validation-failure.md) |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Backup job stuck RUNNING** | Check worker logs (CloudWatch), SQS visibility timeout, DDB job record | 1. Cancel job via API 2. Investigate worker 3. Retry with increased timeout |
| **Restore fails with checksum error** | ValidationReport details, S3 object integrity | 1. Verify source backup manifest 2. Re-download with checksum verification 3. If corrupt: alert, use previous backup |
| **Cross-region replication stuck** | S3 replication metrics, ReplicationStatus in DDB | 1. Check S3 replication rules 2. Verify bucket permissions 3. Manual `s3 cp` for failed objects 4. Update ReplicationStatus |
| **DynamoDB Global Tables conflict** | `TransactionCanceledException` in logs | 1. Identify conflicting writes 2. Use `LastWriteWins` with vector clock 3. Manual merge for plans |
| **Worker OOM kills** | CloudWatch ContainerInsights memory metrics | 1. Increase task memory 2. Reduce parallel parts 3. Use streaming compression |
| **KMS throttling during peak** | KMS `Throttles` metric, worker logs | 1. Request quota increase 2. Increase DEK cache TTL 3. Batch encryption calls |
| **DR failover needed** | Primary region health checks failing | 1. Route 53 failover (automatic) 2. Promote DR control plane 3. Verify DDB Global Tables 4. Resume jobs from DR S3 |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale | Alternatives Considered |
|----------|--------|-----------|-------------------------|
| **Metadata Store** | DynamoDB Global Tables | Single-digit ms latency, active-active multi-region, TTL, streams for change capture | Aurora PostgreSQL (higher latency, single-primary), Cassandra (operational complexity) |
| **Backup Data Store** | S3 with tiered storage | 11 9's durability, infinite scale, native lifecycle, CRR, Batch Operations, Athena queryable | EBS volumes (no tiering, no CRR), Glacier directly (no random access), Azure Blob (cross-cloud) |
| **Job Queue** | SQS FIFO | Exactly-once, ordering per resource, managed, DLQ, visibility timeout for retries | Kafka (operational overhead), RabbitMQ (not managed), Kinesis (no FIFO) |
| **Orchestration** | Step Functions | Visual workflows, built-in retries/catch/parallel, service integrations, express mode for high volume | Airflow (self-managed), Temporal (not managed), custom state machine |
| **Scheduler** | EventBridge Scheduler | Managed cron, timezone, high availability, integrates with targets | Cron on EC2 (single point of failure), Quartz (library, not managed) |
| **Compression** | zstd (level 3) | 300 MB/s/core, 2-3× ratio, streaming, parallelizable | gzip (slower), lz4 (lower ratio), Snappy (lower ratio) |
| **Encryption** | SSE-KMS with cached DEK | Per-job keys, audit trail, automatic rotation, hardware-backed | SSE-S3 (no key control), SSE-C (key management burden), client-side (complexity) |
| **PITR Approach** | Native RDS/DDB + Catalog sync | Leverages cloud provider's battle-tested implementation; we add metadata layer | Custom log streaming (reinventing wheel, high complexity) |
| **Cross-Region Replication** | S3 CRR + Step Functions | Managed, asynchronous, configurable storage class, S3 events for completion | Custom replication workers (operational burden), DDB Global Tables for data (cost) |
| **Validation** | Sampled checksum + optional test restore | Cost-effective (10% sample), catches corruption, test restore for critical | Full checksum (expensive), no validation (risk) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Single-region only** | Doesn't meet DR requirements; RPO/RTO impossible for region loss |
| **Kafka for job queue** | Operational overhead; SQS FIFO provides exactly-once + ordering natively |
| **Custom backup agents for all resources** | RDS/DDB/EBS/S3 have native backup; we orchestrate, not reimplement |
| **PostgreSQL for metadata** | Connection pooling, failover complexity, no native TTL, single-primary write bottleneck |
| **Glacier for all backups** | Restore latency (hours) violates RTO; tiered approach balances cost/speed |
| **Synchronous cross-region replication** | Latency impact on backup completion; async with lag monitoring is standard |
| **Full validation on every backup** | 500 TB/day read cost prohibitive; sampled + critical full is pragmatic |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Single-writer per resource (SQS FIFO)** | Limits backup parallelism for large resources | Partition large resources (e.g., DDB table per partition key range) |
| **S3 prefix partition limits** | 3,500 PUT/5,500 GET per prefix | Hash-based prefix (`tenantId` hash sharding) |
| **DynamoDB item size (400 KB)** | Large job manifests may exceed | Store manifest in S3; DDB holds only reference + key metadata |
| **Step Functions execution history (25K events)** | Complex workflows may hit limit | Use Express workflows for high-volume; split into child workflows |
| **KMS request quotas** | Encryption at scale may throttle | Cache DEKs (5 min), request quota increase, use AES-GCM hardware |
| **Glacier restore latency** | Standard: 3-5 hrs; Bulk: 5-12 hrs | Intelligent-Tiering for unknown access; Expedited for critical (1-5 min) |
| **PITR granularity** | Limited to 1-second (RDS) / 1-minute (DDB) | Acceptable for most; sub-second requires custom log streaming |

### Future Improvements

| Improvement | Description | Effort |
|-------------|-------------|--------|
| **Application-Consistent Snapshots** | Integrate with VSS (Windows) / fsfreeze (Linux) via SSM | Medium |
| **Cross-Cloud Backup** | Replicate to Azure Blob / GCS via Storage Gateway | Large |
| **ML-Based Anomaly Detection** | Detect unusual backup size/duration patterns | Medium |
| **Instant Restore via Aurora Clone** | Leverage Aurora zero-copy clone for <1 min PITR | Small |
| **Backup Policy as Code** | GitOps: backup plans defined in YAML, synced via controller | Medium |
| **Cost Attribution per Resource** | Chargeback model: allocate storage/compute cost to resource tags | Small |
| **Ransomware Detection** | Honeytoken files + entropy analysis on backup streams | Large |
| **Immutable Backup Vault** | WORM-compliant vault (S3 Object Lock) for regulatory | Medium |

---

## Interview Summary

### Core Architectural Decisions (Top 5)

1. **DynamoDB Global Tables for Metadata** — Provides active-active multi-region control plane with single-digit ms latency, native TTL for job expiry, and streams for change capture. Chosen over Aurora for write scalability and operational simplicity.

2. **S3 as Universal Backup Store with Tiered Lifecycle** — Single storage abstraction for all resource types (databases, volumes, objects). Lifecycle policies (Standard → IA → Glacier → Deep Archive) optimize cost automatically. CRR handles cross-region DR.

3. **SQS FIFO + ECS Fargate Workers for Data Plane** — Decouples scheduling from execution. FIFO guarantees per-resource ordering (critical for incremental chains). Fargate provides serverless scaling with Spot integration for cost.

4. **Native Cloud Backup + Catalog Layer** — Leverage RDS/DDB/EBS/S3 native backup capabilities rather than reimplementing. Our service adds orchestration, metadata catalog, unified API, and cross-region management.

5. **Step Functions for Complex Workflows** — Restore orchestration, cross-region replication, and validation are multi-step with retries/parallelism. Step Functions provides visual debugging, built-in error handling, and service integrations.

### Biggest Technical Challenges

1. **PITR at Scale** — Coordinating base backup + transaction log replay across TB-scale databases within RTO. Solved by Aurora clone (copy-on-write) for near-instant base + parallel log application.

2. **Cross-Region Replication Lag Monitoring** — S3 CRR is async with no SLA. Built custom lag tracking via `ReplicationStatus` table updated by S3 Event Notifications → Lambda, with CloudWatch alarms on lag threshold.

3. **Cost Optimization at Exabyte Scale** — 1.5 EB raw storage requires intelligent tiering. Solution: S3 Intelligent-Tiering for unknown access patterns, lifecycle policies driven by retention config, Glacier Instant Retrieval for validation sampling.

4. **Multi-Tenant Isolation with Shared Workers** — Prevent noisy neighbor (one tenant's large backup starving others). Solved by per-tenant SQS queue priority, worker CPU/memory limits, and tenant quotas enforced at scheduler.

5. **Validation Without Full Restore** — Validating 500 TB/day is cost-prohibitive. Solution: Manifest checksum verification (metadata only) + 10% sampled object checksum + optional test restore for critical tier.

### Key Trade-offs

| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Availability (Metadata)** | Strong (DDB) | Slightly higher latency vs eventual; but required for job status |
| **RTO vs Cost (Storage Tier)** | Tiered (Hot→Cold) | Cold restores take hours; mitigated by tier assignment per criticality |
| **Validation Coverage vs Cost** | Sampled (10%) | Small chance of undetected corruption; mitigated by manifest checksums on 100% |
| **Cross-Region Sync vs Async** | Async (S3 CRR) | Potential data loss up to replication lag; monitored and alerted |
| **Operational Simplicity vs Control** | Managed services (S3, DDB, SQS, SFN) | Less control over internals; accepted for reliability and team velocity |

### Potential Follow-up Questions

1. **How would you handle a tenant requesting RPO < 5 minutes for a 50 TB database?**
   - Answer: Use Aurora Global Database with synchronous replication to secondary region (RPO ~0), or implement custom log streaming with Kinesis + parallel apply. Our current 15-min RPO uses native RDS continuous backup.

2. **What happens if S3 CRR fails for 24 hours?**
   - Answer: ReplicationStatus shows ERROR, lag grows. Alert fires. Manual intervention: verify bucket policies, check S3 service health, use `s3 cp` for failed objects, or failover to DR region using last successful replica.

3. **How do you prevent backup data from being encrypted by ransomware?**
   - Answer: S3 Object Lock (WORM) on backup buckets, IAM conditions preventing `DeleteObject` without MFA, separate KMS key per tenant with key rotation, immutable manifests, honeytoken objects monitored for access.

4. **How would you implement backup for Kubernetes etcd / stateful workloads?**
   - Answer: Add Velero integration as backup agent; schedule etcd snapshots to S3; restore via Velero CRDs. Our agent framework supports custom executables.

5. **What's the recovery process if DynamoDB Global Tables has a regional outage?**
   - Answer: DDB Global Tables is multi-active; other regions continue serving. Control plane in affected region fails over to healthy region via Route 53. In-flight jobs in affected region: SQS messages remain, workers in healthy regions pick up (visibility timeout).

6. **How do you handle schema evolution in backup manifests?**
   - Answer: Manifest version field; Catalog Service reads multiple versions; Athena tables use partition projection; backward-compatible JSON schema (optional fields only).

7. **What's the maximum backup size you can handle?**
   - Answer: S3 multipart supports 10,000 parts × 5 GB = 50 TB per object. For larger: split into multiple manifests (segmented backup). Workers handle segmentation automatically for resources > 50 TB.

8. **How do you test disaster recovery regularly?**
   - Answer: Automated DR drills via Step Function: monthly, restore sample resources to isolated VPC in DR region, validate data integrity, measure RTO, generate report. Non-disruptive to production.

---

*Document Version: 1.0*  
*Generated: 2024*  
*Template: Generic_format.md v1.0*