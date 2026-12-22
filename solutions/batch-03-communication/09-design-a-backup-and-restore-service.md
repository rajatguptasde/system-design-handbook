# System Design: Backup and Restore Service

## 1. Problem Understanding

### Problem Statement
Design a **Backup and Restore Service** that enables users to protect their data across databases, file systems, and object stores by creating scheduled or on-demand backups, and restoring data to any point in time with configurable Recovery Time Objective (RTO) and Recovery Point Objective (RPO) targets. The service must support cross-region replication for disaster recovery, incremental and full backup strategies, point-in-time recovery (PITR), and automated retention policies.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What data sources need backup? | Relational databases (RDS/Aurora, PostgreSQL, MySQL), NoSQL (DynamoDB, MongoDB), file systems (EFS, S3), and object storage |
| What backup types are required? | Full, incremental, differential, and continuous (CDP) backups |
| What are the RTO/RPO targets? | RPO: 15 min (databases), 1 hour (files); RTO: 30 min (critical), 4 hours (standard) |
| Is cross-region replication required? | Yes, for disaster recovery; async replication to secondary region |
| Who are the users? | Application developers, DBAs, platform engineers, compliance teams |
| What restore granularity is needed? | Full restore, table/collection level, file-level, point-in-time |
| What compliance requirements exist? | Encryption at rest/in transit, immutability (WORM), audit logging, retention locks |
| What is the scale? | 10,000+ backup jobs/day, 100 PB+ total protected data, multi-region |

### Scope & Assumptions
**In Scope:**
- Backup job scheduling, execution, monitoring, and lifecycle management
- Restore orchestration with progress tracking and validation
- Point-in-time recovery (PITR) for supported data sources
- Cross-region replication for disaster recovery
- Retention policies with tiered storage (hot/warm/cold/glacier)
- Encryption, immutability, and compliance features
- API for programmatic access and integration with IaC tools

**Out of Scope:**
- Application-level backup logic (handled by agents/connectors)
- Database-specific replication (handled by native DB features)
- Long-term archival beyond 7 years (handled by separate archive service)
- Physical media management (tape, offline storage)

### Actors / User Roles
| Role | Responsibilities |
|------|------------------|
| **Application Developer** | Define backup plans, trigger on-demand backups, restore data |
| **Platform Engineer / DBA** | Configure policies, monitor health, manage cross-region DR |
| **Compliance Officer** | Audit backup compliance, verify retention, approve restores |
| **Backup Service (System)** | Execute jobs, manage storage lifecycle, replicate data, validate restores |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | Create, update, delete backup plans with schedule, retention, and target resources | P0 |
| FR-2 | Execute full, incremental, and differential backups on schedule or on-demand | P0 |
| FR-3 | Support point-in-time recovery (PITR) to any second within retention window | P0 |
| FR-4 | Restore to original location, alternate location, or new resource | P0 |
| FR-5 | Cross-region replication of backup data for disaster recovery | P0 |
| FR-6 | Automated retention enforcement with tiered storage transitions | P0 |
| FR-7 | Backup job monitoring: status, progress, duration, size, errors | P0 |
| FR-8 | Restore job tracking with validation (checksum, row count, file count) | P0 |
| FR-9 | Encryption at rest (SSE-KMS) and in transit (TLS 1.2+) | P0 |
| FR-10 | Immutability / WORM compliance for regulatory requirements | P1 |
| FR-11 | Backup vault access policies (RBAC, resource-based policies) | P1 |
| FR-12 | Integration with CloudWatch/EventBridge for alerting and automation | P1 |
| FR-13 | Cost estimation and reporting per backup plan / resource | P2 |
| FR-14 | Backup consistency groups for multi-resource atomic snapshots | P2 |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Availability** | Backup control plane availability | 99.99% (multi-AZ) |
| **Durability** | Backup data durability (S3 standard) | 99.999999999% (11 9's) |
| **RPO** | Database PITR | ≤ 15 minutes |
| **RPO** | File/Object backup | ≤ 1 hour |
| **RTO** | Critical restore (database) | ≤ 30 minutes |
| **RTO** | Standard restore (files) | ≤ 4 hours |
| **Scalability** | Concurrent backup jobs | 10,000+ |
| **Scalability** | Protected data volume | 100 PB+ |
| **Latency** | API response (control plane) | p99 < 200 ms |
| **Consistency** | Backup catalog metadata | Strong consistency |
| **Security** | Encryption at rest | AES-256 (SSE-KMS) |
| **Security** | Encryption in transit | TLS 1.2+ |
| **Compliance** | SOC 2, ISO 27001, HIPAA, GDPR | Certified |

### Out of Scope
- Application-consistent snapshots without agent cooperation
- Bare-metal / on-premises backup (separate hybrid offering)
- Tape/offline media management
- Cross-cloud backup (AWS-only for v1)
- Real-time continuous replication (use native DB replication)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Total protected resources | 500,000 | 10,000 customers × 50 resources avg |
| Daily scheduled backup jobs | 50,000 | 500K resources × 0.1 daily freq (most weekly) |
| On-demand backup jobs/day | 5,000 | 10% of resources × ad-hoc |
| Restore jobs/day | 500 | 0.1% of resources restored daily |
| Peak concurrent backup jobs | 10,000 | Scheduled window (2 AM - 6 AM UTC) |
| Peak concurrent restore jobs | 200 | Incident-driven bursts |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| Backup job creation (write) | 5% | Plan CRUD, job initiation |
| Backup job status polling (read) | 40% | High during backup windows |
| Restore initiation (write) | 1% | Low frequency |
| Restore progress tracking (read) | 15% | Long-running operations |
| Catalog queries (read) | 35% | List backups, search, compliance reports |
| Retention enforcement (write) | 4% | Tier transitions, deletions |

**Overall: ~90% read, ~10% write** on control plane metadata.

### Storage Estimation
| Tier | Data Volume | Growth Rate | Retention |
|------|-------------|-------------|-----------|
| **Hot (S3 Standard)** | 10 PB | 50 TB/day | 0-30 days |
| **Warm (S3 Standard-IA)** | 25 PB | 30 TB/day | 30-90 days |
| **Cold (S3 Glacier Instant Retrieval)** | 40 PB | 20 TB/day | 90-365 days |
| **Archive (S3 Glacier Deep Archive)** | 25 PB | 10 TB/day | 1-7 years |
| **Total Protected** | **100 PB** | **~110 TB/day** | — |

**Incremental backup ratio:** 3-5% daily change rate for databases, 1-2% for files.
**Full backup frequency:** Weekly for databases, monthly for files.
**Deduplication savings:** 40-60% for databases (block-level), 20-30% for files.

### Bandwidth Estimation
| Direction | Volume | Peak |
|-----------|--------|------|
| **Ingress (backup)** | 110 TB/day avg | 500 TB/day (weekly fulls) |
| **Egress (restore)** | 5 TB/day avg | 50 TB/day (disaster recovery) |
| **Cross-region replication** | 110 TB/day | Async, 15-min RPO |

**Network:** 100 Gbps aggregate ingress capacity per region; cross-region via AWS backbone.

### Key Observations
1. **Write-heavy during backup windows** — control plane must handle 10K concurrent job starts
2. **Storage tiering is critical** — 75% of data moves to cold/archive within 90 days
3. **Cross-region replication bandwidth** — must sustain 1.3 Gbps continuous per region pair
4. **Restore parallelism** — large restores need 100+ parallel streams to meet RTO
5. **Catalog metadata** — ~500M backup records, needs partitioned, indexed storage

---

## 4. API Design

### API Endpoints
```
# Backup Plans
POST   /v1/backup-plans                    # Create backup plan
GET    /v1/backup-plans                    # List backup plans (paginated)
GET    /v1/backup-plans/{planId}           # Get backup plan details
PUT    /v1/backup-plans/{planId}           # Update backup plan
DELETE /v1/backup-plans/{planId}           # Delete backup plan
POST   /v1/backup-plans/{planId}/execute   # Trigger on-demand backup

# Backup Jobs
GET    /v1/backup-jobs                     # List jobs (filter: plan, resource, status, time)
GET    /v1/backup-jobs/{jobId}             # Get job details + progress
DELETE /v1/backup-jobs/{jobId}             # Cancel running job
GET    /v1/backup-jobs/{jobId}/logs        # Get job execution logs

# Restore Jobs
POST   /v1/restore-jobs                    # Initiate restore
GET    /v1/restore-jobs                    # List restore jobs
GET    /v1/restore-jobs/{jobId}            # Get restore details + progress
POST   /v1/restore-jobs/{jobId}/validate   # Trigger validation
DELETE /v1/restore-jobs/{jobId}            # Cancel restore

# Point-in-Time Recovery
GET    /v1/resources/{resourceId}/recovery-points  # List available recovery points
POST   /v1/resources/{resourceId}/pitr-restore     # Initiate PITR

# Backup Vaults (Storage Containers)
POST   /v1/vaults                          # Create backup vault
GET    /v1/vaults                          # List vaults
GET    /v1/vaults/{vaultId}                # Get vault details
PUT    /v1/vaults/{vaultId}/policy         # Update access policy
PUT    /v1/vaults/{vaultId}/lock           # Enable compliance lock (WORM)

# Retention Policies
POST   /v1/retention-policies              # Create retention policy
GET    /v1/retention-policies              # List policies
PUT    /v1/retention-policies/{policyId}   # Update policy

# Cross-Region Replication
POST   /v1/replication-configs             # Create replication config
GET    /v1/replication-configs             # List configs
PUT    /v1/replication-configs/{configId}  # Update config
```

### Request / Response Examples

**Create Backup Plan**
```json
POST /v1/backup-plans
{
  "name": "prod-database-daily",
  "description": "Daily incremental, weekly full for production Aurora cluster",
  "resourceArns": [
    "arn:aws:rds:us-east-1:123456789012:cluster:prod-aurora"
  ],
  "schedule": {
    "type": "CRON",
    "expression": "0 2 * * *",  // Daily 2 AM UTC
    "timezone": "UTC"
  },
  "backupType": "INCREMENTAL",
  "fullBackupSchedule": {
    "type": "CRON",
    "expression": "0 2 * * 0"  // Weekly Sunday 2 AM
  },
  "retentionPolicy": {
    "hotDays": 30,
    "warmDays": 60,
    "coldDays": 180,
    "archiveDays": 2555,  // 7 years
    "minBackupsToRetain": 3
  },
  "replicationConfig": {
    "enabled": true,
    "destinationRegion": "us-west-2",
    "destinationVaultArn": "arn:aws:backup:us-west-2:123456789012:vault:dr-vault",
    "rpoMinutes": 15
  },
  "encryption": {
    "kmsKeyArn": "arn:aws:kms:us-east-1:123456789012:key/abcd-efgh",
    "encryptionType": "SSE_KMS"
  },
  "tags": {
    "Environment": "Production",
    "Owner": "PlatformTeam"
  }
}
```

**Response (201 Created)**
```json
{
  "planId": "plan-01abc234def567",
  "name": "prod-database-daily",
  "arn": "arn:aws:backup:us-east-1:123456789012:backup-plan:plan-01abc234def567",
  "versionId": "v1",
  "createdAt": "2026-01-15T10:30:00Z",
  "status": "ACTIVE"
}
```

**Initiate Restore**
```json
POST /v1/restore-jobs
{
  "recoveryPointArn": "arn:aws:backup:us-east-1:123456789012:recovery-point:rp-01abc234",
  "restoreTarget": {
    "type": "NEW_RESOURCE",
    "resourceType": "RDS_CLUSTER",
    "newResourceConfig": {
      "clusterIdentifier": "prod-aurora-restored-20260115",
      "engine": "aurora-postgresql",
      "instanceClass": "db.r6g.xlarge",
      "vpcSecurityGroupIds": ["sg-0123456789"],
      "dbSubnetGroupName": "prod-db-subnet-group"
    }
  },
  "restoreType": "FULL",
  "pitrTimestamp": "2026-01-15T14:30:00Z",  // Optional for PITR
  "validation": {
    "enabled": true,
    "checksumAlgorithm": "SHA256",
    "rowCountValidation": true
  },
  "iamRoleArn": "arn:aws:iam::123456789012:role/BackupRestoreRole"
}
```

**List Recovery Points (PITR)**
```json
GET /v1/resources/arn:aws:rds:us-east-1:123456789012:cluster:prod-aurora/recovery-points?startTime=2026-01-10T00:00:00Z&endTime=2026-01-15T23:59:59Z
```

```json
{
  "recoveryPoints": [
    {
      "recoveryPointArn": "arn:aws:backup:us-east-1:123456789012:recovery-point:rp-01abc234",
      "resourceArn": "arn:aws:rds:us-east-1:123456789012:cluster:prod-aurora",
      "backupType": "INCREMENTAL",
      "createdAt": "2026-01-15T02:00:05Z",
      "completedAt": "2026-01-15T02:15:30Z",
      "sizeBytes": 107374182400,
      "encrypted": true,
      "kmsKeyArn": "arn:aws:kms:us-east-1:123456789012:key/abcd-efgh",
      "isContinuous": true,
      "earliestRestoreTime": "2026-01-15T02:00:00Z",
      "latestRestoreTime": "2026-01-15T02:15:30Z"
    }
  ],
  "nextToken": "eyJ..."
}
```

### Authentication / Authorization
- **Authentication:** AWS SigV4 / IAM credentials
- **Authorization:** IAM policies + resource-based policies on vaults
- **Key permissions:**
  - `backup:CreateBackupPlan`, `backup:StartBackupJob`
  - `backup:StartRestoreJob`, `backup:GetRecoveryPointRestoreMetadata`
  - `backup:DeleteRecoveryPoint` (requires MFA for compliance-locked vaults)
  - `backup:PutBackupVaultAccessPolicy`, `backup:PutBackupVaultLockConfiguration`

### Pagination / Filtering
- All list endpoints support `maxResults` (1-1000), `nextToken`
- Filtering: `resourceType`, `status`, `startTime`, `endTime`, `backupType`, `vaultName`
- Sorting: `createdAt` (asc/desc), `sizeBytes` (asc/desc)

### Idempotency
- **Create operations:** Client-generated `clientToken` (UUID) for idempotent creation
- **Start backup/restore:** Idempotency key prevents duplicate job initiation
- **Delete operations:** Idempotent by design (deleting non-existent returns 200/404)

### Error Handling
| HTTP Code | Error Code | Scenario | Retryable |
|-----------|------------|----------|-----------|
| 400 | `ValidationException` | Invalid input, cron expression, ARN format | No |
| 403 | `AccessDeniedException` | Missing IAM permissions, vault lock | No |
| 404 | `ResourceNotFoundException` | Plan, job, vault, recovery point not found | No |
| 409 | `ConflictException` | Concurrent modification, vault locked | Yes (with backoff) |
| 429 | `ThrottlingException` | API rate limit exceeded | Yes (exponential backoff) |
| 500 | `InternalServerException` | Service error | Yes |
| 503 | `ServiceUnavailableException` | Maintenance, capacity | Yes |

---

## 5. Data Model & Database Design

### Core Entities
```
┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
│  BackupPlan     │       │  BackupJob      │       │ RecoveryPoint   │
├─────────────────┤       ├─────────────────┤       ├─────────────────┤
│ planId (PK)     │ 1:N   │ jobId (PK)      │ 1:N   │ recoveryPointId │
│ name            │───────│ planId (FK)     │───────│ (PK)            │
│ versionId       │       │ resourceArn     │       │ jobId (FK)      │
│ schedule        │       │ resourceType    │       │ resourceArn     │
│ backupType      │       │ backupType      │       │ backupType      │
│ retentionPolicy │       │ status          │       │ status          │
│ replicationCfg  │       │ startTime       │       │ createdAt       │
│ encryption      │       │ endTime         │       │ completedAt     │
│ vaultArn        │       │ sizeBytes       │       │ sizeBytes       │
│ tags            │       │ errorMessage    │       │ encrypted       │
│ createdAt       │       │ progressPct     │       │ kmsKeyArn       │
│ updatedAt       │       │ parentJobId     │       │ isContinuous    │
└─────────────────┘       └─────────────────┘       │ earliestRestore │
                                                     │ latestRestore   │
                                                     └─────────────────┘
                                                             │
                                                             │ 1:N
                                                     ┌───────▼────────┐
                                                     │ RestoreJob     │
                                                     ├──────────────┤
                                                     │ restoreJobId   │
                                                     │ (PK)           │
                                                     │ recoveryPointId│
                                                     │ (FK)           │
                                                     │ targetConfig   │
                                                     │ status         │
                                                     │ progressPct    │
                                                     │ validation     │
                                                     │ startedAt      │
                                                     │ completedAt    │
                                                     └────────────────┘
```

### Database Selection
| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Backup Plans, Jobs, Recovery Points, Restore Jobs** | **Amazon DynamoDB** | Single-digit ms latency, unlimited scale, strong consistency for metadata, TTL for auto-expiry of completed jobs |
| **Backup Catalog (search, compliance reports)** | **Amazon OpenSearch Service** | Full-text search, aggregations, time-series analytics, compliance dashboards |
| **Backup Data (actual blobs)** | **Amazon S3** | 11 9's durability, infinite scale, tiered storage (S3 Standard → IA → Glacier → Deep Archive), versioning, Object Lock |
| **Cross-region Replication Metadata** | **DynamoDB Global Tables** | Multi-region active-active for replication config, automatic failover |
| **Audit Logs** | **Amazon CloudWatch Logs + S3** | Immutable, queryable, 10-year retention for compliance |

### Schema Design (DynamoDB)

**Table: BackupPlans**
| Attribute | Type | Key | Notes |
|-----------|------|-----|-------|
| `planId` | String | PK | UUID |
| `versionId` | String | SK | Version (v1, v2...) for optimistic locking |
| `name` | String | GSI1-PK | For name-based lookup |
| `accountId` | String | GSI1-SK | Tenant isolation |
| `status` | String | GSI2-PK | ACTIVE, DEPRECATED, DELETED |
| `schedule` | Map | — | Cron expression, timezone |
| `backupType` | String | — | FULL, INCREMENTAL, DIFFERENTIAL |
| `fullBackupSchedule` | Map | — | Optional |
| `retentionPolicy` | Map | — | Nested: hotDays, warmDays, coldDays, archiveDays |
| `replicationConfig` | Map | — | Nested: enabled, destinationRegion, rpoMinutes |
| `encryption` | Map | — | Nested: kmsKeyArn, encryptionType |
| `vaultArn` | String | — | Target vault |
| `tags` | Map | — | String → String |
| `createdAt` | Number | — | Unix epoch ms |
| `updatedAt` | Number | — | Unix epoch ms |
| `ttl` | Number | — | Auto-delete deprecated versions after 90 days |

**GSI1:** `name` (PK) + `accountId` (SK) — List plans by name per account
**GSI2:** `status` (PK) + `updatedAt` (SK) — Find active plans for scheduler

**Table: BackupJobs**
| Attribute | Type | Key | Notes |
|-----------|------|-----|-------|
| `jobId` | String | PK | UUID |
| `planId` | String | GSI1-PK | Query jobs by plan |
| `startTime` | Number | GSI1-SK | Sort by time |
| `resourceArn` | String | GSI2-PK | Query jobs by resource |
| `startTime` | Number | GSI2-SK | Sort by time |
| `resourceType` | String | — | RDS_CLUSTER, DYNAMODB_TABLE, S3_BUCKET, EFS_FILE_SYSTEM |
| `backupType` | String | — | FULL, INCREMENTAL, DIFFERENTIAL, CONTINUOUS |
| `status` | String | GSI3-PK | PENDING, RUNNING, COMPLETED, FAILED, CANCELLED, EXPIRED |
| `endTime` | Number | GSI3-SK | For status+time queries |
| `sizeBytes` | Number | — | Actual backup size |
| `dedupSizeBytes` | Number | — | Logical size before dedup |
| `errorMessage` | String | — | If failed |
| `progressPct` | Number | — | 0-100 |
| `parentJobId` | String | — | For incremental chain |
| `recoveryPointId` | String | — | Set on completion |
| `checksum` | String | — | SHA256 of backup |
| `createdAt` | Number | — | Unix epoch ms |
| `ttl` | Number | — | Auto-delete after 1 year (completed/failed) |

**GSI1:** `planId` (PK) + `startTime` (SK) — Job history per plan
**GSI2:** `resourceArn` (PK) + `startTime` (SK) — Job history per resource
**GSI3:** `status` (PK) + `endTime` (SK) — Find running/failed jobs

**Table: RecoveryPoints**
| Attribute | Type | Key | Notes |
|-----------|------|-----|-------|
| `recoveryPointId` | String | PK | UUID |
| `resourceArn` | String | GSI1-PK | Query by resource |
| `completedAt` | Number | GSI1-SK | Sort by completion time |
| `jobId` | String | GSI2-PK | Link to job |
| `backupType` | String | — | FULL, INCREMENTAL, DIFFERENTIAL, CONTINUOUS |
| `status` | String | — | AVAILABLE, EXPIRED, DELETED, CORRUPT |
| `createdAt` | Number | — | Backup start time |
| `completedAt` | Number | — | Backup completion time |
| `sizeBytes` | Number | — | Physical size in S3 |
| `logicalSizeBytes` | Number | — | Logical data size |
| `encrypted` | Boolean | — | Always true for v1 |
| `kmsKeyArn` | String | — | KMS key used |
| `isContinuous` | Boolean | — | True for PITR-enabled |
| `earliestRestoreTime` | Number | — | For PITR |
| `latestRestoreTime` | Number | — | For PITR |
| `s3Location` | Map | — | bucket, key, versionId, region |
| `replicationStatus` | Map | — | Per-region: PENDING, COMPLETED, FAILED |
| `retentionExpiry` | Number | — | When retention expires |
| `tags` | Map | — | Inherited from plan |
| `ttl` | Number | — | Auto-delete at retentionExpiry |

**GSI1:** `resourceArn` (PK) + `completedAt` (SK) — List recovery points for restore
**GSI2:** `jobId` (PK) — Direct lookup from job

**Table: RestoreJobs**
| Attribute | Type | Key | Notes |
|-----------|------|-----|-------|
| `restoreJobId` | String | PK | UUID |
| `recoveryPointId` | String | GSI1-PK | Query by recovery point |
| `startedAt` | Number | GSI1-SK | Sort by time |
| `accountId` | String | GSI2-PK | Tenant isolation |
| `startedAt` | Number | GSI2-SK | Sort by time |
| `targetConfig` | Map | — | Type, resource config, new identifiers |
| `restoreType` | String | — | FULL, TABLE_LEVEL, FILE_LEVEL, PITR |
| `pitrTimestamp` | Number | — | For PITR |
| `status` | String | GSI3-PK | PENDING, RUNNING, COMPLETED, FAILED, CANCELLED, VALIDATING |
| `completedAt` | Number | GSI3-SK | For status+time |
| `progressPct` | Number | — | 0-100 |
| `validationConfig` | Map | — | Enabled, checksum, rowCount |
| `validationResult` | Map | — | Pass/fail, details |
| `errorMessage` | String | — | If failed |
| `iamRoleArn` | String | — | Role for restore |
| `createdAt` | Number | — | Unix epoch ms |
| `ttl` | Number | — | Auto-delete after 90 days |

**GSI1:** `recoveryPointId` (PK) + `startedAt` (SK) — Restore history per recovery point
**GSI2:** `accountId` (PK) + `startedAt` (SK) — All restores per account
**GSI3:** `status` (PK) + `completedAt` (SK) — Find running/failed restores

### Indexing Strategy
| Query Pattern | Index | Attributes |
|---------------|-------|------------|
| List plans by account + name | GSI1 (Plans) | name, accountId |
| Find active plans for scheduler | GSI2 (Plans) | status, updatedAt |
| Job history per plan | GSI1 (Jobs) | planId, startTime |
| Job history per resource | GSI2 (Jobs) | resourceArn, startTime |
| Running/failed jobs | GSI3 (Jobs) | status, endTime |
| Recovery points per resource (for restore) | GSI1 (RecoveryPoints) | resourceArn, completedAt |
| Recovery point by job | GSI2 (RecoveryPoints) | jobId |
| Restore history per recovery point | GSI1 (RestoreJobs) | recoveryPointId, startedAt |
| All restores per account | GSI2 (RestoreJobs) | accountId, startedAt |
| Running/failed restores | GSI3 (RestoreJobs) | status, completedAt |

### Partitioning / Sharding
- **DynamoDB:** Native partitioning by PK hash; no manual sharding needed
- **PK design:** UUIDs ensure uniform distribution
- **Hot partitions:** `status` GSI can have hot "RUNNING" partition during backup windows → mitigate by adding random suffix to status for GSI3 (e.g., `RUNNING#<random-0-9>`) or use TTL-based cleanup
- **S3:** Prefix-based partitioning: `s3://vault/{accountId}/{resourceType}/{year}/{month}/{day}/{recoveryPointId}/`

### Data Lifecycle
| Entity | Hot Retention | Warm Retention | Cold Retention | Archive Retention | Deletion |
|--------|---------------|----------------|----------------|-------------------|----------|
| Backup Plans | Active + 90 days deprecated | — | — | — | Manual |
| Backup Jobs | 30 days | 90 days | 1 year | — | TTL (1 year) |
| Recovery Points | Per policy (hotDays) | Per policy (warmDays) | Per policy (coldDays) | Per policy (archiveDays) | TTL at retentionExpiry |
| Restore Jobs | 30 days | 90 days | — | — | TTL (90 days) |
| Audit Logs | 90 days | 1 year | 7 years | 10 years | S3 lifecycle |

**S3 Lifecycle Policy (per vault):**
```json
{
  "Rules": [
    {"ID": "ToIA", "Filter": {"Prefix": ""}, "Status": "Enabled",
     "Transitions": [{"Days": 30, "StorageClass": "STANDARD_IA"}]},
    {"ID": "ToGlacierIR", "Filter": {"Prefix": ""}, "Status": "Enabled",
     "Transitions": [{"Days": 90, "StorageClass": "GLACIER_IR"}]},
    {"ID": "ToGlacierDA", "Filter": {"Prefix": ""}, "Status": "Enabled",
     "Transitions": [{"Days": 365, "StorageClass": "DEEP_ARCHIVE"}]},
    {"ID": "Expire", "Filter": {"Prefix": ""}, "Status": "Enabled",
     "Expiration": {"Days": 2555}}  // 7 years max
  ]
}
```

---

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    subgraph Client["Clients"]
        CLI[CLI / SDK]
        CONSOLE[Console UI]
        IAC[IaC / Terraform]
        AGENT[Backup Agents]
    end

    subgraph ControlPlane["Control Plane (Multi-AZ)"]
        APIGW[API Gateway]
        AUTH[AuthZ / AuthN]
        PLAN_SVC[Backup Plan Service]
        JOB_SVC[Backup Job Service]
        RESTORE_SVC[Restore Service]
        CATALOG[Catalog Service]
        RETENTION[Retention Engine]
        REPLICATION[Replication Manager]
    end

    subgraph DataPlane["Data Plane"]
        SCHEDULER[Job Scheduler]
        WORKER_POOL[Worker Pool<br/>(ECS Fargate / Lambda)]
        AGENT_MGR[Agent Manager]
    end

    subgraph Storage["Storage Layer"]
        VAULT_PRIMARY[(Primary Vault<br/>S3 + DynamoDB)]
        VAULT_DR[(DR Vault<br/>S3 Cross-Region)]
        CATALOG_DB[(Catalog DB<br/>DynamoDB)]
        OPEN_SEARCH[(OpenSearch<br/>Search/Analytics)]
    end

    subgraph Observability["Observability"]
        CW[CloudWatch Metrics/Logs]
        XRAY[X-Ray Tracing]
        EVENTS[EventBridge]
        SNS[SNS Alerts]
    end

    CLI --> APIGW
    CONSOLE --> APIGW
    IAC --> APIGW
    AGENT --> AGENT_MGR

    APIGW --> AUTH
    AUTH --> PLAN_SVC
    AUTH --> JOB_SVC
    AUTH --> RESTORE_SVC
    AUTH --> CATALOG

    PLAN_SVC --> CATALOG_DB
    JOB_SVC --> CATALOG_DB
    JOB_SVC --> SCHEDULER
    RESTORE_SVC --> CATALOG_DB
    CATALOG --> CATALOG_DB
    CATALOG --> OPEN_SEARCH

    SCHEDULER --> WORKER_POOL
    WORKER_POOL --> AGENT_MGR
    WORKER_POOL --> VAULT_PRIMARY
    WORKER_POOL --> VAULT_DR

    RETENTION --> VAULT_PRIMARY
    RETENTION --> CATALOG_DB
    REPLICATION --> VAULT_PRIMARY
    REPLICATION --> VAULT_DR

    JOB_SVC --> EVENTS
    RESTORE_SVC --> EVENTS
    RETENTION --> EVENTS
    REPLICATION --> EVENTS
    EVENTS --> CW
    EVENTS --> SNS
    EVENTS --> XRAY
```

### Architecture Diagram (AWS-Specific)

```mermaid
graph TB
    subgraph Users["Users & Integrations"]
        CLI[AWS CLI / SDKs]
        CONSOLE[AWS Console]
        TERRAFORM[Terraform / CloudFormation]
        AGENTS[Backup Agents<br/>(RDS, DynamoDB, EFS, FSx)]
    end

    subgraph Edge["Edge & Auth"]
        RT53[Route 53]
        CF[CloudFront]
        WAF[WAF]
        APIGW[API Gateway<br/>REST + WebSocket]
        COGNITO[Cognito / IAM]
    end

    subgraph ControlPlane["Control Plane (us-east-1, Multi-AZ)"]
        PLAN_SVC[Backup Plan Service<br/>Lambda + Step Functions]
        JOB_SVC[Backup Job Service<br/>Lambda + Step Functions]
        RESTORE_SVC[Restore Service<br/>Lambda + Step Functions]
        CATALOG_SVC[Catalog Service<br/>Lambda]
        SCHEDULER[EventBridge Scheduler]
        RETENTION[Retention Engine<br/>Lambda + Step Functions]
        REPL_MGR[Replication Manager<br/>Lambda + S3 Replication]
        VAULT_MGR[Vault Manager<br/>Lambda]
    end

    subgraph DataPlane["Data Plane (Per Region)"]
        WORKER_FARGATE[ECS Fargate Workers<br/>Auto-scaling]
        WORKER_LAMBDA[Lambda Workers<br/>Small jobs]
        AGENT_COORD[Agent Coordinator<br/>Lambda]
        SSM[Systems Manager<br/>Run Command]
    end

    subgraph StoragePrimary["Primary Region Storage (us-east-1)"]
        S3_PRIMARY[(S3 Standard/IA/Glacier<br/>Object Lock Enabled)]
        DDB_PRIMARY[(DynamoDB<br/>Backup Plans, Jobs, RPs)]
        DDB_GLOBAL[(DynamoDB Global Tables<br/>Replication Config)]
        OS_PRIMARY[(OpenSearch<br/>Catalog Search/Analytics)]
        KMS[KMS<br/>Encryption Keys]
    end

    subgraph StorageDR["DR Region Storage (us-west-2)"]
        S3_DR[(S3 Cross-Region Replication<br/>Same Tiering)]
        DDB_DR[(DynamoDB Global Tables<br/>Read Replica)]
        OS_DR[(OpenSearch<br/>Cross-Cluster Replication)]
    end

    subgraph Observability["Observability & Ops"]
        CW[CloudWatch<br/>Metrics, Logs, Alarms]
        XRAY[AWS X-Ray<br/>Distributed Tracing]
        EB[EventBridge<br/>Event Bus]
        SNS[SNS<br/>Alerts & Notifications]
        CT[CloudTrail<br/>Audit Logging]
        CONFIG[AWS Config<br/>Compliance]
    end

    subgraph Network["Network & Security"]
        VPC[VPC + Private Subnets]
        VPCE[VPC Endpoints<br/>S3, DynamoDB, KMS, etc.]
        TGW[Transit Gateway<br/>Cross-Region]
        SG[Security Groups]
        NACL[NACLs]
    end

    %% Connections
    CLI --> RT53
    CONSOLE --> RT53
    TERRAFORM --> RT53
    RT53 --> CF
    CF --> WAF
    WAF --> APIGW
    APIGW --> COGNITO

    COGNITO --> PLAN_SVC
    COGNITO --> JOB_SVC
    COGNITO --> RESTORE_SVC
    COGNITO --> CATALOG_SVC

    PLAN_SVC --> DDB_PRIMARY
    PLAN_SVC --> DDB_GLOBAL
    PLAN_SVC --> VAULT_MGR
    PLAN_SVC --> EB

    JOB_SVC --> DDB_PRIMARY
    JOB_SVC --> SCHEDULER
    JOB_SVC --> WORKER_FARGATE
    JOB_SVC --> WORKER_LAMBDA
    JOB_SVC --> EB

    RESTORE_SVC --> DDB_PRIMARY
    RESTORE_SVC --> WORKER_FARGATE
    RESTORE_SVC --> EB

    CATALOG_SVC --> DDB_PRIMARY
    CATALOG_SVC --> OS_PRIMARY

    SCHEDULER --> JOB_SVC

    WORKER_FARGATE --> AGENT_COORD
    WORKER_FARGATE --> S3_PRIMARY
    WORKER_FARGATE --> DDB_PRIMARY
    WORKER_LAMBDA --> S3_PRIMARY
    WORKER_LAMBDA --> DDB_PRIMARY
    AGENT_COORD --> SSM
    AGENT_COORD --> AGENTS

    RETENTION --> S3_PRIMARY
    RETENTION --> DDB_PRIMARY
    RETENTION --> EB

    REPL_MGR --> S3_PRIMARY
    REPL_MGR --> S3_DR
    REPL_MGR --> DDB_GLOBAL
    REPL_MGR --> EB

    VAULT_MGR --> S3_PRIMARY
    VAULT_MGR --> DDB_PRIMARY
    VAULT_MGR --> KMS

    %% Cross-region
    S3_PRIMARY -.->|CRR| S3_DR
    DDB_PRIMARY -.->|Global Tables| DDB_DR
    OS_PRIMARY -.->|Cross-Cluster| OS_DR
    TGW -.->|Private Connectivity| VPC

    %% Observability
    PLAN_SVC --> CW
    JOB_SVC --> CW
    RESTORE_SVC --> CW
    WORKER_FARGATE --> CW
    WORKER_FARGATE --> XRAY
    EB --> CW
    EB --> SNS
    EB --> XRAY
    CT --> S3_PRIMARY
    CONFIG --> CW
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | REST API entry point, throttling, validation, auth | API Gateway (REST) |
| **AuthZ/AuthN** | IAM integration, resource policies, vault locks | IAM, Cognito (optional) |
| **Backup Plan Service** | CRUD for plans, versioning, validation, scheduling config | Lambda + Step Functions |
| **Backup Job Service** | Job lifecycle: create, start, track, cancel, retry | Lambda + Step Functions |
| **Restore Service** | Restore orchestration, target provisioning, validation | Lambda + Step Functions |
| **Catalog Service** | Metadata queries, search, compliance reports | Lambda + OpenSearch |
| **Job Scheduler** | Cron-based triggering, distributed locking | EventBridge Scheduler |
| **Worker Pool** | Execute backup/restore tasks, stream data to S3 | ECS Fargate (large), Lambda (small) |
| **Agent Coordinator** | Communicate with source-specific agents via SSM | Lambda + SSM Run Command |
| **Retention Engine** | Enforce tier transitions, expire recovery points | Lambda + Step Functions + S3 Lifecycle |
| **Replication Manager** | Configure/manage S3 CRR, monitor replication lag | Lambda + S3 Replication + CloudWatch |
| **Vault Manager** | Create/configure vaults, policies, locks, KMS keys | Lambda |
| **Primary Vault (S3)** | Store backup blobs with tiering, versioning, Object Lock | S3 + S3 Lifecycle + Object Lock |
| **Metadata Store (DynamoDB)** | Plans, jobs, recovery points, restores | DynamoDB + Global Tables |
| **Search/Analytics (OpenSearch)** | Full-text search, aggregations, dashboards | OpenSearch Service |
| **Encryption (KMS)** | Key management, envelope encryption | KMS (multi-region keys) |

### Communication Patterns

| Interaction | Pattern | Protocol | Details |
|-------------|---------|----------|---------|
| Client → API | Synchronous | HTTPS/REST | Request-response, 30s timeout |
| API → Services | Asynchronous | EventBridge | Event-driven, decoupled |
| Scheduler → Job Service | Asynchronous | EventBridge Scheduler | Cron triggers |
| Job Service → Workers | Asynchronous | SQS + SNS | Job commands, progress updates |
| Workers → Storage | Streaming | S3 Multipart Upload | Parallel parts, checksum |
| Workers → Agents | Synchronous | SSM Run Command | Agent execution, status polling |
| Retention → S3 | Batch | S3 Lifecycle + Lambda | Tier transitions, expiry |
| Replication → S3 DR | Asynchronous | S3 CRR | Automatic, 15-min RPO |
| Services → Observability | Async (fire-and-forget) | CloudWatch, X-Ray, EventBridge | Metrics, traces, events |

### Request / Data Flow

**1. Scheduled Backup Flow**
```
EventBridge Scheduler (cron)
    → EventBridge (BackupJobScheduled event)
    → Backup Job Service (Lambda)
        → Create Job record in DynamoDB (status=PENDING)
        → Dispatch to Worker Pool via SQS
    → Worker (Fargate/Lambda) picks up job
        → Update status=RUNNING, progress=0
        → Agent Coordinator invokes source agent via SSM
        → Agent streams data to S3 (multipart, encrypted)
        → Worker tracks progress, updates DynamoDB
        → On completion: create RecoveryPoint record
        → Emit BackupJobCompleted event
    → Replication Manager detects new RP
        → S3 CRR automatically replicates to DR region
    → Retention Engine evaluates (async)
```

**2. On-Demand Backup Flow**
```
Client → API Gateway → Backup Job Service
    → Validate plan/resource exists
    → Create Job record (status=PENDING)
    → Dispatch to Worker Pool (priority queue)
    → Same as scheduled from Worker onward
```

**3. Point-in-Time Recovery Flow**
```
Client → API Gateway → Restore Service
    → Validate recovery point exists, PITR window
    → Create RestoreJob record (status=PENDING)
    → For databases: Provision new cluster via RDS API
    → Dispatch restore worker
    → Worker streams from S3 to target
    → Progress updates via DynamoDB
    → On completion: Run validation (checksum, row count)
    → Update RestoreJob status=COMPLETED/VALIDATED
    → Emit RestoreJobCompleted event
```

**4. Cross-Region Replication Flow**
```
S3 PutObject (Primary)
    → S3 CRR (async, managed by S3)
    → Object replicated to DR bucket (same key, version)
    → S3 Replication metrics → CloudWatch
    → Replication Manager polls lag
    → If lag > threshold: Alert via SNS
    → RecoveryPoint record updated with replicationStatus
```

### Technology Choices

| Layer | Choice | Rationale |
|-------|--------|-----------|
| **API Gateway** | API Gateway REST | Native AWS, IAM auth, throttling, custom domains |
| **Compute (Control)** | Lambda + Step Functions | Serverless, pay-per-use, built-in retries, state machines |
| **Compute (Data Plane)** | ECS Fargate + Lambda | Fargate for long-running streams; Lambda for small jobs |
| **Metadata DB** | DynamoDB | Single-digit ms, unlimited scale, strong consistency, TTL |
| **Global Config** | DynamoDB Global Tables | Multi-region active-active for replication config |
| **Object Storage** | S3 + Lifecycle + Object Lock | 11 9's durability, tiering, WORM, CRR |
| **Search/Analytics** | OpenSearch Service | Full-text, aggregations, dashboards, cross-cluster replication |
| **Scheduling** | EventBridge Scheduler | Managed, distributed, 1-min granularity, timezone support |
| **Queue/Events** | SQS + SNS + EventBridge | Decoupling, DLQ, fan-out, replay |
| **Agent Comm** | SSM Run Command | No open inbound ports, IAM auth, output capture |
| **Encryption** | KMS (Multi-Region Keys) | Envelope encryption, automatic key rotation, cross-region |
| **Observability** | CloudWatch + X-Ray + EventBridge | Native integration, correlated traces, metrics, logs |
| **Network** | VPC + VPCE + TGW | Private connectivity, no internet egress for data plane |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Incremental Backup with PITR

**Step-by-step for Aurora PostgreSQL (representative):**

1. **Scheduler Trigger**
   - EventBridge Scheduler fires at 02:00 UTC daily
   - Emits `BackupJobScheduled` event to EventBridge

2. **Job Initialization (Lambda)**
   - Backup Job Service creates `BackupJob` record: `jobId`, `planId`, `resourceArn`, `backupType=INCREMENTAL`, `status=PENDING`
   - Determines parent recovery point (last successful backup for this resource)
   - Dispatches `StartBackupJob` command to SQS (priority queue for on-demand)

3. **Worker Assignment (Fargate)**
   - ECS Fargate service (auto-scaled) pulls from SQS
   - Worker updates job: `status=RUNNING`, `progressPct=0`, `startTime=now`

4. **Agent Coordination**
   - Worker invokes `AgentCoordinator` Lambda
   - Coordinator uses SSM Run Command to execute backup script on DB instance (or uses RDS native snapshot + binlog streaming)
   - For Aurora: Uses **Aurora Backtrack** / **PITR** capability — streams redo log records since last checkpoint

5. **Data Transfer (Streaming to S3)**
   - Agent streams backup data in **chunks (64 MB)** via **S3 Multipart Upload**
   - Each chunk: SHA256 checksum calculated client-side
   - Worker aggregates checksums, updates progress every 5%
   - **Encryption:** Envelope encryption — DEK generated per job, encrypted with KMS key, stored in object metadata

6. **Completion & Recovery Point Creation**
   - Worker finalizes multipart upload
   - Creates `RecoveryPoint` record:
     - `backupType=INCREMENTAL`
     - `parentRecoveryPointId` = previous RP
     - `earliestRestoreTime` = parent's `latestRestoreTime` + 1ms
     - `latestRestoreTime` = backup completion time
     - `isContinuous=true` (PITR enabled)
     - `s3Location` = bucket, key prefix, versionId
   - Updates `BackupJob`: `status=COMPLETED`, `progressPct=100`, `recoveryPointId`
   - Emits `BackupJobCompleted` event

7. **Post-Completion (Async)**
   - **Replication:** S3 CRR automatically replicates to DR region (target RPO 15 min)
   - **Retention:** Retention Engine evaluates tier transition eligibility
   - **Catalog:** Catalog Service indexes recovery point in OpenSearch
   - **Notifications:** EventBridge → SNS → Email/Slack/PagerDuty

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent backups same resource** | DynamoDB conditional write on `BackupJob` creation: `attribute_not_exists(resourceArn) AND status IN (RUNNING, PENDING)` — prevents overlapping backups |
| **Concurrent restores to same target** | Target resource ARN locked via DynamoDB `RestoreJob` conditional write |
| **Worker scaling** | ECS Fargate: target tracking on SQS queue depth (1 task per 5 messages); Lambda: reserved concurrency per account |
| **Incremental chain integrity** | Each incremental RP references parent; validation verifies chain completeness on restore |
| **Optimistic locking on plans** | `versionId` in PK; update fails if version mismatch |

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **Backup Plan CRUD** | Strong (DynamoDB) | Immediate visibility for scheduler |
| **Job Status Updates** | Strong (DynamoDB) | Real-time progress for users |
| **Recovery Point Creation** | Strong (DynamoDB) | Must be immediately restorable |
| **Cross-Region Replication** | Eventual (S3 CRR) | 15-min RPO acceptable for DR |
| **Catalog Search (OpenSearch)** | Eventual (~1 min) | Async indexing, acceptable for search |
| **Retention Enforcement** | Eventual (S3 Lifecycle) | Background process, hours-level delay |

**Read-Your-Writes:** After `StartBackupJob` returns, subsequent `GetBackupJob` reflects `RUNNING` status (strong consistency on DynamoDB).

### Caching Strategy

| Cache | TTL | Invalidation | Use Case |
|-------|-----|--------------|----------|
| **Plan Config (Lambda)** | 5 min | EventBridge on plan update | Scheduler, Job Service |
| **Vault Config (Worker)** | 10 min | EventBridge on vault update | Worker S3 destination, KMS key |
| **KMS Key Metadata** | 1 hour | On key rotation event | Encryption/decryption |
| **Recovery Point List (Console)** | 30 sec | Manual refresh / WebSocket | Restore UI |
| **Agent Version/Config** | 15 min | SSM parameter change | Agent Coordinator |

**Cache Layer:** In-memory (Lambda/ECS) + DynamoDB DAX for high-read paths (catalog queries).

### Asynchronous Processing

**Queue Architecture:**
```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Job Commands   │     │  Progress       │     │  Events         │
│  SQS (FIFO)     │     │  Updates SQS    │     │  EventBridge    │
├─────────────────┤     ├─────────────────┤     ├─────────────────┤
│ StartBackupJob  │     │ ProgressUpdate  │     │ JobCompleted    │
│ StartRestoreJob │     │ Heartbeat       │     │ JobFailed       │
│ CancelJob       │     │ Checkpoint      │     │ RPCreated       │
│ ValidateRP      │     │                 │     │ RetentionDue    │
└────────┬────────┘     └────────┬────────┘     └────────┬────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│ Worker Pool     │     │ Job Service     │     │ Consumers:      │
│ (Fargate/Lambda)│     │ (Lambda)        │     │ - Retention     │
│                 │     │                 │     │ - Replication   │
│                 │     │                 │     │ - Catalog       │
│                 │     │                 │     │ - Notifications │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

**Retry Policy:**
- **Job Commands:** 3 retries, exponential backoff (2s, 4s, 8s), then DLQ
- **Progress Updates:** Fire-and-forget (best effort), worker re-sends on heartbeat
- **Events:** EventBridge retry (185 attempts over 24h), then DLQ

**Dead Letter Queues:** Separate DLQ per queue; alarm on DLQ depth > 0.

**Ordering:** FIFO queue for job commands per resource (MessageGroupId = resourceArn).

### Failure Scenarios & Recovery

| Failure Point | Detection | Recovery Mechanism | Data Loss Risk |
|---------------|-----------|-------------------|----------------|
| **Worker crashes mid-backup** | Heartbeat timeout (5 min) | Job Service re-queues; new worker resumes from last checkpoint (S3 multipart upload ID) | None (checkpointed) |
| **Agent fails / times out** | SSM command status = Failed/TimedOut | Retry up to 3x; alert on-call; mark job FAILED | Partial backup (not exposed as RP) |
| **S3 upload fails (network)** | Multipart upload part failure | Worker retries part (3x); aborts upload on persistent failure | None (atomic multipart) |
| **DynamoDB throttle** | 429 on writes | Exponential backoff + jitter; provisioned capacity auto-scaling | None (retried) |
| **KMS key unavailable** | AccessDenied / Throttling | Retry with backoff; fallback to regional key if multi-region key down | Job delayed |
| **Cross-region replication lag > 30 min** | CloudWatch metric `ReplicationLatency` | Alert → Replication Manager investigates; manual failover if needed | Up to lag window (15 min target) |
| **DR region outage** | Health checks fail | Replication Manager pauses CRR; queues replication; resumes on recovery | None (source intact) |
| **Accidental vault deletion** | Vault lock (WORM) prevents | Compliance lock requires 2-person approval + 7-day wait | None (prevented) |
| **Retention engine deletes wrong RP** | Dry-run mode + audit log | Soft-delete (mark EXPIRED, retain 30 days); restore from DR vault | Recoverable within 30 days |

### Bottleneck Analysis

| Bottleneck | Impact | Mitigation |
|------------|--------|------------|
| **S3 Multipart Upload throughput** | Large backups (>1 TB) take hours | Parallel parts (100+), S3 Transfer Acceleration, multi-part threshold 64 MB |
| **DynamoDB hot partition (status=RUNNING)** | Throttling during backup window | Add random suffix to status GSI key; use `status#<shard>` |
| **Agent network bandwidth** | Slow backup from on-prem / cross-VPC | VPC Endpoints, Direct Connect, compression (zstd) |
| **Restore single-stream** | RTO missed for large DB | Parallel restore streams (10+), provisioned IOPS on target |
| **OpenSearch indexing lag** | Stale search results | Dedicated indexing pipeline; async acceptable |
| **KMS request rate** | Throttling on encrypt/decrypt | Envelope encryption (1 KMS call per job, not per chunk); request quota increase |
| **EventBridge scheduler precision** | Jobs start late at scale | Distributed scheduler; jitter tolerance in workers |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Component | Scaling Mechanism | Trigger |
|-----------|-------------------|---------|
| **API Gateway** | Managed (auto) | Request rate |
| **Lambda (Control)** | Reserved + Provisioned Concurrency | Queue depth, schedule |
| **ECS Fargate Workers** | Target Tracking (SQS depth) | `messagesPerTask > 5` |
| **DynamoDB** | On-Demand / Provisioned + Auto-scaling | Consumed RCU/WCU > 70% |
| **S3** | Unlimited (managed) | N/A |
| **OpenSearch** | Instance count + UltraWarm | CPU > 70%, storage > 80% |
| **EventBridge** | Managed | N/A |
| **SQS/SNS** | Managed | N/A |

**Worker Pool Sizing:**
- Baseline: 100 Fargate tasks (handles ~500 concurrent jobs)
- Peak: Auto-scale to 2,000 tasks (10K concurrent jobs)
- Scale-in cooldown: 15 min to avoid thrashing

### Load Balancing
- **API Gateway:** Built-in load balancing across AZs
- **Worker → S3:** Direct (no LB); S3 handles request distribution
- **Worker → DynamoDB:** Client-side partitioning via PK hash
- **Cross-region:** Route 53 latency-based routing for API endpoints

### Fault Tolerance

| Layer | Redundancy | Failover |
|-------|------------|----------|
| **Control Plane** | Multi-AZ (3 AZs) | Automatic (Lambda/Step Functions regional) |
| **API Gateway** | Regional + Edge-optimized | Route 53 failover to standby region |
| **DynamoDB** | 3 AZ synchronous replication | Automatic (single-digit ms) |
| **DynamoDB Global Tables** | Multi-region active-active | Automatic (client redirects) |
| **S3** | 3 AZ + Cross-Region Replication | Automatic (CRR) |
| **OpenSearch** | 3 AZ + Cross-Cluster Replication | Manual (promote DR cluster) |
| **Workers** | Multi-AZ Fargate | Automatic (ECS service) |
| **KMS** | Multi-Region Keys | Automatic (cryptographic failover) |

### Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **Control Plane Availability** | 99.99% | Multi-AZ, stateless Lambda, managed services |
| **Data Durability** | 99.999999999% (11 9's) | S3 Standard + CRR + Object Lock |
| **RPO (Database PITR)** | ≤ 15 min | Continuous log streaming, Aurora Backtrack |
| **RPO (File/Object)** | ≤ 1 hour | Scheduled incremental + change detection |
| **RTO (Critical Restore)** | ≤ 30 min | Pre-warmed restore workers, parallel streams |
| **RTO (Standard Restore)** | ≤ 4 hours | Batch restore, validation optional |
| **DR Failover Time** | ≤ 1 hour | Automated promotion, DNS failover, runbooks |

**Multi-Region Strategy:**
- **Active-Passive for Data Plane:** Primary region handles all backups; DR region receives CRR
- **Active-Active for Control Plane:** DynamoDB Global Tables for replication config; API Gateway in both regions
- **Failover Process:**
  1. Detect primary region impairment (CloudWatch + health checks)
  2. Promote DR vault (remove replication config, enable writes)
  3. Update Route 53 to DR API endpoint
  4. Redirect workers to DR region (config update)
  5. Validate restore capability in DR

### Performance Optimization

| Optimization | Technique | Impact |
|--------------|-----------|--------|
| **Backup Throughput** | Parallel S3 multipart (100 parts), 64 MB chunks, zstd compression | 2-5x faster upload |
| **Restore Throughput** | Parallel download streams, provisioned IOPS on target, read-ahead | Meet 30-min RTO for 1 TB DB |
| **Incremental Efficiency** | Block-level deduplication (source-side), changed block tracking | 95%+ reduction vs full |
| **Metadata Latency** | DynamoDB DAX for catalog reads, strong consistency for writes | p99 < 10 ms |
| **Search Performance** | OpenSearch index per account, time-based indices, UltraWarm for cold | Sub-second dashboard queries |
| **Cross-Region Replication** | S3 CRR (managed), multi-part upload replication, replication metrics | 15-min RPO sustained |
| **Cost Optimization** | S3 Intelligent-Tiering for unpredictable access, lifecycle to Glacier | 40-60% storage cost reduction |

---

## 9. Security & Data Protection

### Authentication
- **Primary:** AWS IAM (SigV4) — all API calls authenticated via IAM users/roles
- **Console:** AWS Console (federated via Identity Center / SAML / OIDC)
- **Agents:** IAM roles for EC2/ECS tasks + SSM permissions
- **Cross-Account:** Resource-based policies on vaults + IAM roles

### Authorization
| Resource | Policy Type | Example |
|----------|-------------|---------|
| **Backup Plans** | IAM Identity Policies | `backup:CreateBackupPlan` on `arn:aws:backup:*:*:backup-plan/*` |
| **Backup Vaults** | Vault Access Policies (Resource-based) | `{"Effect":"Allow","Principal":{"AWS":"arn:aws:iam::123456789012:role/BackupAdmin"},"Action":["backup:DeleteRecoveryPoint"],"Resource":"*"}` |
| **Vault Lock (WORM)** | Vault Lock Configuration | `{"ChangeableForDays": 7, "MinRetentionDays": 365, "MaxRetentionDays": 2555}` |
| **Recovery Points** | Inherited from Vault + Tags | Tag-based access: `backup:ResourceTag/Environment=Production` |
| **KMS Keys** | Key Policies + Grants | `kms:Encrypt`, `kms:Decrypt`, `kms:GenerateDataKey` for backup role |

**Principle of Least Privilege:** Separate roles for:
- `BackupOperator` (create jobs, restore)
- `BackupAdmin` (manage plans, vaults, policies)
- `ComplianceAuditor` (read-only, list, describe)
- `BackupAgent` (SSM + S3 PutObject on vault prefix)

### Data Encryption

| State | Mechanism | Key Management |
|-------|-----------|----------------|
| **At Rest (S3)** | SSE-KMS (Envelope Encryption) | Per-vault KMS key (Multi-Region Key for DR) |
| **At Rest (DynamoDB)** | SSE-KMS (AWS managed or customer) | Table-level KMS key |
| **At Rest (OpenSearch)** | Encryption at rest (KMS) | Domain-level KMS key |
| **In Transit (API)** | TLS 1.2+ (API Gateway managed cert) | AWS Certificate Manager |
| **In Transit (Data Plane)** | TLS 1.2+ (S3, DynamoDB, KMS endpoints) | VPC Endpoints (no internet) |
| **In Transit (Agent)** | TLS 1.2+ (SSM Session Manager) | AWS managed |

**Envelope Encryption Flow:**
```
1. Worker requests DEK from KMS (GenerateDataKey)
2. KMS returns: Plaintext DEK + Ciphertext DEK (encrypted with KEK)
3. Worker encrypts backup chunk with Plaintext DEK (AES-256-GCM)
4. Worker stores Ciphertext DEK in S3 object metadata
5. Worker discards Plaintext DEK
6. On restore: Worker calls KMS Decrypt(Ciphertext DEK) → Plaintext DEK → decrypt chunks
```

### PII / Sensitive Data
- **Data Minimization:** Backup service never inspects backup content (opaque blobs)
- **Metadata Only:** Catalog stores metadata (size, checksum, timestamps) — no data content
- **Tag-Based Classification:** Resources tagged `DataClassification=PII` → enforce stricter policies
- **Access Restrictions:** PII-tagged vaults require MFA for delete, dual-approval for lock changes
- **Retention Override:** Legal hold tag prevents expiration (`LegalHold=true`)

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **API Abuse / DoS** | API Gateway throttling (10K req/min/account), WAF rate rules |
| **Runaway Backup Jobs** | Max job duration (24h), max concurrent jobs per account (1000), resource quotas |
| **Storage Exhaustion** | Vault capacity limits, retention enforcement, cost allocation tags |
| **Unauthorized Restore** | Vault access policies, IAM conditions (`aws:RequestTag`), audit logging |
| **Ransomware (Delete Backups)** | Vault Lock (WORM), MFA Delete, 7-day compliance wait period |
| **Credential Theft** | Short-lived STS tokens, permission boundaries, CloudTrail monitoring |

### Audit Logging
- **CloudTrail:** All control plane API calls (management events + data events on vaults)
- **S3 Access Logs:** All object-level access (PUT, GET, DELETE) on vault buckets
- **DynamoDB Streams:** Changes to plans, jobs, recovery points (for compliance replay)
- **EventBridge Archive:** All events retained 90 days for replay
- **Immutable Log Storage:** CloudTrail → S3 (Object Lock, 7-year retention)

---

## 10. Observability & Operations

### Metrics

| Category | Metric | Target / Alert |
|----------|--------|----------------|
| **Backup Success** | `BackupJobSuccessRate` | > 99.5% (alert < 99%) |
| **Backup Duration** | `BackupJobDuration.p95` | < 4 hours (alert > 6 hours) |
| **Backup Throughput** | `BackupThroughputMBps` | > 500 MB/s per job |
| **RPO Compliance** | `ReplicationLagMinutes` | < 15 min (alert > 30 min) |
| **Restore Success** | `RestoreJobSuccessRate` | > 99% |
| **Restore Duration** | `RestoreJobDuration.p95` | < 30 min (critical), < 4 hours (standard) |
| **Validation Pass Rate** | `RestoreValidationPassRate` | 100% (alert on any failure) |
| **Retention Compliance** | `ExpiredRecoveryPointsNotDeleted` | 0 (alert > 0) |
| **System Health** | `WorkerPoolUtilization` | < 80% (scale out), > 20% (scale in) |
| **API Latency** | `APILatency.p99` | < 200 ms |
| **Error Rates** | `APIErrorRate` | < 0.1% (5xx), < 1% (4xx) |
| **Queue Depth** | `SQSQueueDepth` | < 1000 (alert > 5000) |
| **DLQ Depth** | `DLQMessageCount` | 0 (alert > 0) |

### Logging
- **Structured JSON Logs:** All services emit JSON to CloudWatch Logs
- **Correlation IDs:** `X-Amzn-RequestId` propagated via EventBridge, SQS, Lambda
- **Log Levels:** ERROR (failures), WARN (retries, throttling), INFO (milestones), DEBUG (verbose)
- **Key Fields:** `timestamp`, `service`, `operation`, `resourceArn`, `jobId`, `accountId`, `durationMs`, `status`, `errorCode`
- **Retention:** 90 days hot (CloudWatch), 7 years archive (S3 Object Lock)

### Distributed Tracing
- **X-Ray Integration:** All Lambda, Step Functions, API Gateway, ECS Fargate
- **Trace Context:** Propagated via `X-Amzn-Trace-Id` header through EventBridge, SQS, SNS
- **Key Segments:** API Request → Job Creation → Worker Execution → S3 Upload → RP Creation → Replication
- **Sampling:** 10% default, 100% for errors, configurable per account

### Alerting

| Alert | Condition | Severity | Notification |
|-------|-----------|----------|--------------|
| **BackupJobFailed** | Job status = FAILED | Critical (P1) | PagerDuty + Slack + Email |
| **BackupJobStuck** | Status = RUNNING > 6 hours | High (P2) | Slack + Email |
| **ReplicationLagHigh** | `ReplicationLagMinutes` > 30 | High (P2) | PagerDuty + Slack |
| **RestoreValidationFailed** | Validation result = FAILED | Critical (P1) | PagerDuty + Slack + Email |
| **VaultCapacityNearLimit** | Vault usage > 85% | Medium (P3) | Slack + Email |
| **WorkerPoolScalingMaxed** | Desired = MaxCapacity | Medium (P3) | Slack |
| **DLQMessages** | DLQ depth > 0 | Critical (P1) | PagerDuty |
| **KMSThrottling** | KMS Throttles > 10/min | High (P2) | Slack + Email |
| **RetentionPolicyViolation** | Expired RP not deleted > 24h | High (P2) | Slack + Email |

### Operational Recovery

| Incident | Runbook |
|----------|---------|
| **Backup Job Stuck** | 1. Check worker logs (CloudWatch) 2. Check SQS queue depth 3. Cancel job via API 4. Re-queue with higher priority 5. Investigate agent/SSM issues |
| **Replication Lag Spike** | 1. Check S3 CRR metrics 2. Verify DR region health 3. Check TGW/VPCE connectivity 4. If DR down: pause CRR, queue locally 5. On DR recovery: monitor catch-up |
| **Restore Validation Failure** | 1. Compare checksums (source vs target) 2. Check row counts / file counts 3. Verify target resource config matches source 4. Retry restore with different target 5. Escalate to storage team if S3 corruption suspected |
| **Vault Lock Emergency** | 1. Verify legal/compliance approval 2. Two-person authorization (IAM condition `aws:MultiFactorAuthPresent`) 3. Wait 7-day compliance window 4. Execute unlock via CLI with audit trail |
| **DR Failover** | 1. Confirm primary region impairment 2. Promote DR vault (remove replication) 3. Update Route 53 to DR API 4. Redirect workers (config map) 5. Validate backup/restore in DR 6. Communicate status to stakeholders |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale | Alternatives Considered |
|----------|--------|-----------|-------------------------|
| **Metadata Store** | DynamoDB | Single-digit ms, unlimited scale, strong consistency, TTL, Global Tables for DR config | Aurora PostgreSQL (higher latency, connection mgmt), Cassandra (operational complexity) |
| **Object Storage** | S3 + Lifecycle + Object Lock | 11 9's durability, native tiering, CRR, WORM, cost-effective | EBS Snapshots (no tiering, no cross-region), Custom object store (reinventing wheel) |
| **Compute (Control)** | Lambda + Step Functions | Serverless, pay-per-use, built-in retries, state machines for workflows | ECS Fargate (always-on cost), EC2 (ops burden) |
| **Compute (Data Plane)** | ECS Fargate + Lambda | Fargate for long streams; Lambda for small jobs; no server mgmt | EC2 Auto Scaling (patch management), Batch (higher latency startup) |
| **Scheduling** | EventBridge Scheduler | Managed, distributed, timezone-aware, 1-min granularity | Cron on EC2 (single point of failure), Quartz (self-managed) |
| **Cross-Region Replication** | S3 CRR (Managed) | Zero-code, 15-min RPO, automatic failover, encryption preserved | Custom replication (Lambda + S3 events), Database native replication (not all sources) |
| **PITR Implementation** | Source-native (Aurora Backtrack, DynamoDB PITR) + Continuous Backup | Leverages DB engine guarantees, no log parsing | Custom log shipping (complex, error-prone) |
| **Agent Communication** | SSM Run Command | No inbound ports, IAM auth, output capture, cross-account | SSH (key mgmt, open ports), Custom agent protocol (TLS cert mgmt) |
| **Encryption** | Envelope Encryption (KMS) | Scales (1 KMS call/job), key rotation, audit trail, multi-region keys | Client-side only (key distribution), S3 SSE-S3 (no key control) |
| **Search/Analytics** | OpenSearch | Full-text, aggregations, dashboards, cross-cluster replication | Athena (query latency), CloudWatch Logs Insights (limited analytics) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Single-region only** | Fails DR requirements; RPO/RTO unachievable for region loss |
| **Synchronous cross-region replication** | Adds 50-100ms latency per write; cost-prohibitive; not needed for backup (RPO 15 min OK) |
| **Single worker type (Lambda only)** | 15-min timeout insufficient for TB-scale backups; payload limits |
| **Single worker type (Fargate only)** | Cold start + cost overhead for small jobs (<100 MB) |
| **DynamoDB for catalog search** | No full-text, no aggregations; scan-based queries too slow |
| **Custom deduplication service** | Source-side (agent) deduplication sufficient; adds complexity |
| **Kafka for event bus** | EventBridge managed, integrates natively, schema registry, replay |
| **Self-managed OpenSearch on EC2** | Operational burden; managed service handles upgrades, scaling, AZ distribution |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation Path |
|------------|--------|-----------------|
| **S3 CRR RPO ~15 min** | Not suitable for zero-RPO requirements | Use database native synchronous replication for zero-RPO; backup for DR |
| **Single writer per resource** | Cannot parallelize backup of single large table | Partition-level backup (future); parallel file backup supported |
| **Restore single-stream by default** | Large restores may exceed RTO | Parallel restore streams (configurable); pre-provisioned target |
| **DynamoDB item size 400 KB** | Large job metadata may exceed | Store large payloads in S3, reference in DynamoDB |
| **EventBridge Scheduler 1-min granularity** | Sub-minute scheduling not supported | Use Step Functions wait + Lambda for sub-minute |
| **Vault Lock immutable after 7 days** | Cannot adjust retention for compliance changes | Plan retention carefully; use legal hold tags for exceptions |

### Future Improvements

| Improvement | Description | Effort |
|-------------|-------------|--------|
| **Application-Consistent Snapshots** | VSS/fsfreeze integration for VMs, quiesce for DBs | Medium |
| **Cross-Cloud Backup** | Replicate to Azure Blob / GCS | High |
| **ML-Based Anomaly Detection** | Detect unusual backup size/duration patterns | Medium |
| **Instant Restore (Mount)** | Mount S3 backup as read-only filesystem for instant access | High |
| **Backup Policy as Code** | GitOps integration, drift detection | Low |
| **Cost Optimization Recommendations** | Analyze access patterns, suggest tiering changes | Low |
| **Ransomware Detection** | Honeytoken files, entropy analysis on backup streams | Medium |
| **Chaos Engineering Integration** | Automated restore drills, failure injection | Medium |

---

## Interview Summary

### Core Architectural Decisions
1. **Dual Compute Model:** Lambda + Step Functions for control plane (serverless, event-driven); ECS Fargate + Lambda for data plane (handles TB-scale streams with parallel S3 multipart upload).
2. **Source-Native PITR:** Leverage Aurora Backtrack, DynamoDB PITR, RDS snapshots instead of building custom log replication — reduces complexity, inherits engine guarantees.
3. **S3 as Universal Backup Target:** Single storage layer for all sources with intelligent tiering (Standard → IA → Glacier IR → Deep Archive) and Object Lock for WORM compliance.
4. **Managed Cross-Region Replication:** S3 CRR for 15-min RPO DR without custom replication logic; DynamoDB Global Tables for control plane config.
5. **Event-Driven Decoupling:** EventBridge + SQS + SNS for all async flows — enables independent scaling, retries, DLQ, and observability.

### Biggest Technical Challenges
1. **Incremental Backup Consistency:** Ensuring incremental chains are complete and restorable — solved by parent RP references, chain validation on restore, and source-native changed-block tracking.
2. **Restore Performance at Scale:** Meeting 30-min RTO for multi-TB databases — solved by parallel restore streams (10+), provisioned IOPS on target, and pre-warmed worker pool.
3. **Cross-Region Replication Monitoring:** Detecting and alerting on S3 CRR lag — solved by CloudWatch replication metrics + Replication Manager Lambda polling.
4. **Cost Control at 100 PB:** Tiering, deduplication, and Intelligent-Tiering — solved by S3 Lifecycle policies, source-side dedup, and per-vault cost allocation tags.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **RPO vs Latency** | Async CRR (15 min RPO) | Synchronous replication (zero RPO, high latency/cost) |
| **Simplicity vs Flexibility** | Source-native PITR | Universal custom log replication (supports any DB) |
| **Cost vs Restore Speed** | Glacier tiers for cold data | Instant restore from archive (hours to retrieve) |
| **Consistency vs Availability** | Strong consistency on metadata | Eventual consistency on search/catalog (acceptable) |

### Potential Follow-up Questions
1. **How do you handle backup of a 50 TB database with 4-hour backup window?**
   - Parallel streams, changed-block tracking, synthetic fulls, dedicated bandwidth (Direct Connect)
2. **What happens if the KMS key in primary region is unavailable during backup?**
   - Multi-Region KMS keys; envelope encryption means only 1 KMS call per job; retry with backoff
3. **How do you prevent a malicious admin from deleting all backups?**
   - Vault Lock (WORM), MFA Delete, dual-approval IAM conditions, 7-day compliance wait, CloudTrail alerting
4. **How do you test DR failover without disrupting production?**
   - Isolated DR vault, read-only validation restores, automated restore drills via Step Functions
5. **How would you add support for on-premises servers?**
   - Hybrid agent (SSM hybrid activation), DataSync for initial seed, VPN/Direct Connect for ongoing
6. **What's the recovery process if DynamoDB Global Tables has a conflict?**
   - Last-writer-wins per attribute; replication config is low-churn; conflicts rare; manual resolution runbook
7. **How do you handle backup of encrypted databases where you don't have the key?**
   - Backup service never decrypts; stores encrypted blobs; restore provisions target with same KMS key
8. **How would you implement "backup once, restore many" for dev/test environments?**
   - Single recovery point → multiple restore jobs → each provisions isolated target (RDS, DynamoDB, etc.)

---

*Document Version: 1.0*  
*Generated: 2026-01-15*  
*Template: Generic_format.md v1.0*