# System Design: Bulk Data Export Service

## 1. Problem Understanding

### Problem Statement
Design a **Bulk Data Export Service** that allows users to request exports of their data (or organizational data) in various formats (CSV, JSON, Parquet), processes these potentially large exports asynchronously, and provides secure, resumable downloads with completion notifications. The service must handle exports ranging from megabytes to terabytes, support multiple concurrent exports, and meet regulatory requirements (GDPR, CCPA) for data portability.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Who initiates exports?** | End users (self-serve), admins (org-wide), automated compliance jobs |
| **What data sources?** | Relational (PostgreSQL/MySQL), NoSQL (DynamoDB), object storage (S3), data warehouse (Redshift/Snowflake), event streams (Kafka) |
| **Export formats?** | CSV (default), JSON/JSONL, Parquet (analytics), Avro (schema evolution) |
| **Completion SLA?** | 95th percentile: < 4 hours for ≤10 GB; < 24 hours for ≤1 TB; best-effort beyond |
| **Concurrency limits?** | 5 concurrent exports per user; 100 per organization; 10,000 system-wide |
| **Retention?** | Exports available for 7 days; auto-expire and purge |
| **PII handling?** | Automatic PII detection + configurable redaction/masking per field |
| **Access control?** | RBAC: user owns their export; org admins see all; audit log required |

### Scope & Assumptions
**In Scope:**
- Async export job lifecycle: create → validate → chunk → process → assemble → notify → download
- Chunked, parallel processing with resumability
- Format conversion, compression, encryption
- Webhook + email notifications
- Secure, signed, time-limited download URLs
- Multi-tenant isolation with quotas

**Out of Scope:**
- Real-time/streaming exports (use CDC pipeline instead)
- Cross-region replication of export artifacts (single-region primary)
- Custom transformation logic per export (fixed formatters only)
- Interactive query/preview before export

### Actors / User Roles
| Role | Permissions |
|------|-------------|
| **End User** | Create export for own data; check status; download; cancel |
| **Org Admin** | Create export for any user in org; view all org exports; configure PII policies |
| **Compliance Bot** | Scheduled org-wide exports via API; webhook-only notifications |
| **Platform Operator** | View system metrics; manage quotas; access DLQ for failed jobs |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Create export job specifying data sources, format, filters, date range | P0 |
| FR2 | List export jobs with pagination, filtering (status, date, format) | P0 |
| FR3 | Get export job status (pending, running, completed, failed, expired, cancelled) | P0 |
| FR4 | Download export via signed URL (resumable, multi-part) | P0 |
| FR5 | Cancel in-progress export (best-effort, marks chunks cancelled) | P1 |
| FR6 | Webhook notification on completion/failure (configurable per job) | P1 |
| FR7 | Email notification on completion (user preference) | P1 |
| FR8 | Automatic PII detection and configurable redaction/masking | P0 |
| FR9 | Support CSV, JSONL, Parquet output formats with compression (gzip, zstd) | P0 |
| FR10 | Chunked parallel processing with checkpoint/resume capability | P0 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Availability** | 99.9% for API; 99.99% for download (S3-backed) |
| NFR2 | **Latency (API)** | p99 < 200 ms for create/status/list |
| NFR3 | **Export Completion SLA** | p95: ≤4 hrs (≤10 GB), ≤24 hrs (≤1 TB) |
| NFR4 | **Durability** | 11 nines for export artifacts (S3) |
| NFR5 | **Scalability** | 10,000 concurrent exports; 1 PB/day throughput |
| NFR6 | **Consistency** | Eventual for job status (≤5s); strong for download URL validity |
| NFR7 | **Security** | Encryption at rest (SSE-KMS), in transit (TLS 1.2+), signed URLs (15-min TTL) |
| NFR8 | **Compliance** | GDPR Art. 20 (portability), CCPA §1798.130; audit log retention 7 years |
| NFR9 | **Cost Efficiency** | Spot instances for workers; lifecycle policies for temp data |

### Out of Scope
- Real-time streaming exports
- Custom user-defined transformations (SQL/UDF)
- Cross-region export replication
- Export preview / sampling API
- Incremental/delta exports (full snapshot only)

---

## 3. Capacity Estimation

### Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **MAU** | 50M users | Given |
| **Export request rate** | 0.1% DAU/day = 50K requests/day | Industry benchmark (GDPR portability ~0.1-0.5%) |
| **Peak factor** | 5x (compliance deadlines) | 250K requests/day peak |
| **Concurrent exports (system)** | 10,000 | 250K/day ÷ 86.4K sec × avg 1 hr duration × 5x safety |
| **Concurrent exports (per user)** | 5 | Quota limit |
| **Concurrent exports (per org)** | 100 | Quota limit |

### Data Volume Estimation
| Export Size Tier | % of Requests | Avg Size | Daily Volume | Annual Volume |
|------------------|---------------|----------|--------------|---------------|
| Small (≤100 MB) | 70% | 10 MB | 350 GB | 128 TB |
| Medium (100 MB – 1 GB) | 20% | 300 MB | 3 TB | 1.1 PB |
| Large (1 GB – 10 GB) | 8% | 3 GB | 12 TB | 4.4 PB |
| X-Large (10 GB – 1 TB) | 1.9% | 100 GB | 95 TB | 35 PB |
| XX-Large (>1 TB) | 0.1% | 5 TB | 25 TB | 9 PB |
| **Total** | **100%** | **~1.5 GB weighted avg** | **~135 TB/day** | **~49 PB/year** |

### Storage Estimation
| Component | Calculation | Total |
|-----------|-------------|-------|
| **Active exports (7-day retention)** | 135 TB/day × 7 days | 945 TB |
| **Temp chunk storage (processing, 24-hr TTL)** | 10,000 concurrent × 10 GB avg | 100 TB |
| **Metadata (DynamoDB)** | 250K jobs/day × 2 KB × 7 years | ~1.3 TB |
| **Total (with 2x buffer)** | | **~2.1 PB** |

### Bandwidth Estimation
| Direction | Calculation | Peak |
|-----------|-------------|------|
| **Ingress (source reads)** | 135 TB/day ÷ 86.4K sec × 3x parallelism | ~4.7 GB/s |
| **Egress (downloads)** | 135 TB/day × 1.2 (re-downloads) ÷ 86.4K sec | ~1.9 GB/s |
| **Inter-service (chunk shuffle)** | 135 TB/day × 2 (read+write) | ~3.1 GB/s |

### Read/Write Ratio
- **Write-heavy during processing**: Chunk creation, status updates, artifact writes
- **Read-heavy for downloads**: S3 GET dominates after completion
- **Overall**: ~60% write / 40% read (weighted by bytes)

### Key Observations Influencing Architecture
1. **Highly variable job sizes** → Chunked processing essential; small jobs fast-path, large jobs distributed
2. **Bursty traffic** (compliance deadlines) → Queue-based async with auto-scaling workers
3. **Long-running jobs** (hours) → Checkpointing + resumability mandatory
4. **Large artifact storage** → S3 with lifecycle policies; not database BLOBs
5. **PII handling** → Stream processing with field-level transformers
6. **Multi-tenant quotas** → Token bucket per tenant at API Gateway

---

## 4. API Design

### API Endpoints
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/exports` | Create export job |
| `GET` | `/api/v1/exports` | List export jobs (paginated, filterable) |
| `GET` | `/api/v1/exports/{exportId}` | Get export job status & metadata |
| `GET` | `/api/v1/exports/{exportId}/download` | Get signed download URL(s) |
| `POST` | `/api/v1/exports/{exportId}/cancel` | Cancel in-progress export |
| `GET` | `/api/v1/exports/{exportId}/chunks` | List chunks (for debugging/resume) |
| `POST` | `/api/v1/webhooks/export-complete` | Webhook endpoint (client-registered) |

### Request / Response Payloads

#### Create Export Request
```json
POST /api/v1/exports
Authorization: Bearer <jwt>
Idempotency-Key: <uuid>  // Required for retry safety
Content-Type: application/json

{
  "dataSources": [
    {
      "type": "postgresql",
      "connectionRef": "prod-users-db",
      "query": "SELECT id, email, created_at, last_login FROM users WHERE org_id = ? AND created_at BETWEEN ? AND ?",
      "parameters": ["org_123", "2024-01-01", "2024-12-31"]
    },
    {
      "type": "dynamodb",
      "tableName": "UserEvents",
      "filter": { "orgId": { "eq": "org_123" }, "timestamp": { "between": ["2024-01-01", "2024-12-31"] } }
    }
  ],
  "format": "parquet",
  "compression": "zstd",
  "piiPolicy": "mask",  // "redact" | "mask" | "include" | "exclude"
  "piiFields": ["email", "phone", "ssn"],
  "dateRange": { "start": "2024-01-01", "end": "2024-12-31" },
  "notification": {
    "webhookUrl": "https://client.example.com/export-webhook",
    "webhookSecret": "whsec_...",
    "email": true
  },
  "output": {
    "singleFile": false,  // true = assemble; false = chunked manifest
    "maxChunkSizeMB": 500
  }
}
```

#### Create Export Response (202 Accepted)
```json
{
  "exportId": "exp_abc123def456",
  "status": "pending",
  "createdAt": "2024-01-15T10:30:00Z",
  "estimatedCompletionAt": "2024-01-15T12:30:00Z",
  "statusUrl": "/api/v1/exports/exp_abc123def456",
  "downloadUrl": null
}
```

#### Get Export Status Response (200 OK)
```json
{
  "exportId": "exp_abc123def456",
  "status": "completed",
  "progress": {
    "totalChunks": 47,
    "completedChunks": 47,
    "failedChunks": 0,
    "bytesProcessed": 12884901888,
    "bytesTotal": 12884901888
  },
  "dataSources": [...],
  "format": "parquet",
  "compression": "zstd",
  "piiPolicy": "mask",
  "createdAt": "2024-01-15T10:30:00Z",
  "startedAt": "2024-01-15T10:30:05Z",
  "completedAt": "2024-01-15T11:45:22Z",
  "expiresAt": "2024-01-22T11:45:22Z",
  "download": {
    "manifestUrl": "https://exports.example.com/exp_abc123def456/manifest.json?sig=...",
    "chunkUrls": [
      "https://exports.example.com/exp_abc123def456/chunk_000.parquet.zst?sig=...",
      "https://exports.example.com/exp_abc123def456/chunk_001.parquet.zst?sig=..."
    ],
    "singleFileUrl": null,
    "checksum": "sha256:a1b2c3d4...",
    "expiresAt": "2024-01-15T11:50:22Z"  // 5-min TTL, refreshable
  },
  "notification": { "webhookDelivered": true, "emailSent": true }
}
```

#### List Exports Response (200 OK)
```json
{
  "exports": [
    { "exportId": "exp_abc123def456", "status": "completed", "format": "parquet", "sizeBytes": 12884901888, "createdAt": "2024-01-15T10:30:00Z", "completedAt": "2024-01-15T11:45:22Z" },
    { "exportId": "exp_xyz789uvw012", "status": "running", "format": "csv", "sizeBytes": null, "createdAt": "2024-01-15T09:15:00Z", "completedAt": null }
  ],
  "pagination": { "nextCursor": "eyJpZCI6ImV4cF94eXo3ODl1dncwMTIifQ==", "limit": 50 }
}
```

#### Webhook Payload (POST to client webhookUrl)
```json
{
  "event": "export.completed",
  "exportId": "exp_abc123def456",
  "status": "completed",
  "completedAt": "2024-01-15T11:45:22Z",
  "downloadManifestUrl": "https://exports.example.com/exp_abc123def456/manifest.json?sig=...",
  "checksum": "sha256:a1b2c3d4...",
  "sizeBytes": 12884901888,
  "signature": "sha256=..."  // HMAC of payload with webhookSecret
}
```

### Authentication / Authorization
- **Authentication**: JWT (RS256) validated at API Gateway; claims: `sub` (user), `org_id`, `roles`
- **Authorization**:
  - User: `exports:create`, `exports:read` (own), `exports:cancel` (own)
  - Org Admin: `exports:read` (all org), `exports:create` (any user in org)
  - Service Account: `exports:create` (bulk), `webhooks:register`
- **Resource-level**: Export ownership checked on every request

### Pagination / Filtering
- **Cursor-based pagination** (opaque base64 cursor)
- **Filters**: `status`, `format`, `dateRange`, `dataSource`, `minSize`, `maxSize`
- **Sort**: `createdAt` (default desc), `completedAt`, `sizeBytes`
- **Default limit**: 50; max 200

### Idempotency
- **Required header**: `Idempotency-Key` on `POST /exports`
- **Key scope**: Per user + 24-hour TTL
- **Behavior**: Duplicate key returns original exportId (200 OK with `X-Idempotent-Replay: true`)
- **Storage**: DynamoDB `IdempotencyKeys` table (PK: `userId#key`, TTL 24h)

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| 400 | Invalid request (bad query, unknown data source) | No |
| 401 | Invalid/expired JWT | No (re-auth) |
| 403 | Insufficient permissions (cross-org access) | No |
| 404 | Export not found | No |
| 409 | Export not cancellable (already completed/failed) | No |
| 422 | Quota exceeded (concurrent exports, org limit) | Yes (backoff) |
| 429 | Rate limited (API Gateway token bucket) | Yes (Retry-After) |
| 500 | Internal error (worker crash, S3 failure) | Yes (exponential backoff) |
| 503 | System overloaded (queue depth > threshold) | Yes (Retry-After) |

---

## 5. Data Model & Database Design

### Core Entities

#### ExportJob
| Field | Type | Description |
|-------|------|-------------|
| `exportId` | String (PK) | ULID: `01ARZ3NDEKTSV4RRFFQ69G5FAV` (time-sortable) |
| `userId` | String (GSI-PK) | Owner user ID |
| `orgId` | String (GSI-PK) | Organization ID |
| `status` | Enum | `pending \| validating \| queued \| running \| assembling \| completed \| failed \| expired \| cancelled` |
| `dataSources` | List<JSON> | Serialized data source specs |
| `format` | Enum | `csv \| jsonl \| parquet \| avro` |
| `compression` | Enum | `none \| gzip \| zstd` |
| `piiPolicy` | Enum | `include \| exclude \| mask \| redact` |
| `piiFields` | List<String> | Field names for PII handling |
| `dateRange` | JSON | `{start, end}` ISO8601 |
| `notification` | JSON | Webhook + email config |
| `output` | JSON | `{singleFile, maxChunkSizeMB}` |
| `progress` | JSON | `{totalChunks, completedChunks, failedChunks, bytesProcessed, bytesTotal}` |
| `result` | JSON | `{manifestUrl, chunkUrls[], singleFileUrl, checksum, sizeBytes}` |
| `error` | JSON | `{code, message, details, failedChunkIds[]}` |
| `createdAt` | Timestamp | ISO8601 |
| `startedAt` | Timestamp | Nullable |
| `completedAt` | Timestamp | Nullable |
| `expiresAt` | Timestamp | TTL for artifact cleanup |
| `cancelRequestedAt` | Timestamp | Nullable |
| `version` | Integer | Optimistic locking |

#### ExportChunk
| Field | Type | Description |
|-------|------|-------------|
| `chunkId` | String (PK) | `exportId#chunk_000` |
| `exportId` | String (GSI-PK) | Parent export |
| `sequence` | Integer | 0-based order |
| `status` | Enum | `pending \| assigned \| running \| completed \| failed \| cancelled` |
| `dataSourceRef` | String | Which source this chunk covers |
| `queryParams` | JSON | Partition-specific query (offset/limit, key range) |
| `assignedWorker` | String | Worker ID (for debugging) |
| `attempt` | Integer | Retry count |
| `startedAt` | Timestamp | Nullable |
| `completedAt` | Timestamp | Nullable |
| `outputLocation` | String | S3 URI: `s3://bucket/exportId/chunk_000.parquet.zst` |
| `bytesWritten` | Integer | Actual size |
| `rowsWritten` | Integer | Row count |
| `checksum` | String | SHA256 of chunk |
| `error` | JSON | Last error if failed |

#### DataSourceConfig (Reference Data)
| Field | Type | Description |
|-------|------|-------------|
| `connectionRef` | String (PK) | Logical name: `prod-users-db` |
| `type` | Enum | `postgresql \| mysql \| dynamodb \| redshift \| snowflake \| s3 \| kafka` |
| `connectionSecretArn` | String | AWS Secrets Manager ARN |
| `region` | String | AWS region |
| `readReplicaArns` | List<String> | For read scaling |
| `maxParallelism` | Integer | Max concurrent readers |
| `piiSchema` | JSON | Field-level PII classification |

#### AuditLog
| Field | Type | Description |
|-------|------|-------------|
| `auditId` | ULID (PK) | Time-sortable |
| `exportId` | String (GSI-PK) | Reference |
| `actor` | String | User/service identity |
| `action` | Enum | `create \| status_check \| download \| cancel \| webhook_deliver \| expire` |
| `details` | JSON | Context (IP, user-agent, chunk IDs, etc.) |
| `timestamp` | Timestamp | ISO8601 |

### Database Selection

| Entity | Store | Justification |
|--------|-------|---------------|
| **ExportJob** | **DynamoDB** | Single-digit ms latency for status checks; flexible JSON for progress/result; TTL for auto-expiry; on-demand scaling for burst traffic; GSI for user/org queries |
| **ExportChunk** | **DynamoDB** | High write throughput during chunk assignment/completion; partition by `exportId` for co-location; TTL for orphaned chunks |
| **DataSourceConfig** | **DynamoDB** | Low volume, read-heavy; strong consistency for config reads |
| **AuditLog** | **OpenSearch** (or **S3 + Athena**) | Append-only, high volume, full-text search, compliance queries; 7-year retention |
| **Export Artifacts (chunks, manifests)** | **S3** | Petabyte-scale, 11 nines durability, lifecycle policies, signed URLs, multipart download, cost-effective (Intelligent-Tiering) |
| **Temp Processing Data** | **S3 (temp prefix)** | Short-lived (24h TTL), high throughput, worker intermediate storage |

### Schema Design (DynamoDB)

#### ExportJobs Table
```
PK: exportId (String)
GSI1: userId (PK) + createdAt (SK)  -- User's exports, newest first
GSI2: orgId (PK) + createdAt (SK)   -- Org admin view
GSI3: status (PK) + createdAt (SK)  -- Operational queries (stuck jobs)
TTL: expiresAt (epoch seconds)
```

#### ExportChunks Table
```
PK: chunkId (String)  -- exportId#chunk_N
GSI1: exportId (PK) + sequence (SK)  -- Ordered chunks for assembly
GSI2: status (PK) + createdAt (SK)   -- Find stuck/failed chunks
TTL: createdAt + 48 hours (orphan cleanup)
```

#### DataSourceConfigs Table
```
PK: connectionRef (String)
-- No GSI needed; low volume, direct lookup
```

### Indexing Strategy
| Query Pattern | Index |
|---------------|-------|
| User's export history | GSI1 on ExportJobs (`userId`, `createdAt` DESC) |
| Org admin view all exports | GSI2 on ExportJobs (`orgId`, `createdAt` DESC) |
| Find stuck running jobs | GSI3 on ExportJobs (`status`='running', `createdAt`) |
| List chunks for assembly | GSI1 on ExportChunks (`exportId`, `sequence`) |
| Find failed chunks for retry | GSI2 on ExportChunks (`status`='failed', `createdAt`) |

### Partitioning / Sharding
- **DynamoDB**: Natural partitioning by `exportId` (ULID = time-sorted, good distribution)
- **S3**: Prefix by `exportId/` → automatic partitioning; chunk keys: `exportId/chunk_{sequence:05d}.{format}.{compression}`
- **Workers**: Partition by `exportId` (affinity) + `dataSource` (connection pooling)

### Data Lifecycle
| Data | Retention | Cleanup Mechanism |
|------|-----------|-------------------|
| Export artifacts (S3) | 7 days (configurable 1-30) | S3 Lifecycle Rule → ExpireObject |
| Temp processing files | 24 hours | S3 Lifecycle Rule → AbortIncompleteMultipartUpload + ExpireObject |
| ExportJob metadata | 7 years (compliance) | No auto-delete; archival to Glacier after 90 days |
| ExportChunk metadata | 48 hours post-completion | DynamoDB TTL |
| AuditLog | 7 years | OpenSearch ILM → hot/warm/cold/frozen → delete |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Layer"]
        UI[Web UI / CLI]
        API_Client[API Client / SDK]
        Webhook_Receiver[Webhook Receiver]
    end

    subgraph Edge["Edge / Ingress"]
        DNS[DNS / Route53]
        CDN[CDN / CloudFront]
        WAF[WAF]
        API_GW[API Gateway]
        Auth[Auth / JWT Validation]
        RateLimit[Rate Limiter / Token Bucket]
    end

    subgraph Control["Control Plane"]
        Export_API[Export API Service]
        Job_Manager[Job Manager]
        Quota_Svc[Quota Service]
        Config_Svc[Data Source Config Service]
    end

    subgraph Async["Async Processing"]
        Job_Queue[Job Queue]
        Chunk_Queue[Chunk Queue]
        DLQ[Dead Letter Queue]
        Scheduler[Scheduler / Cron]
    end

    subgraph Workers["Worker Pool"]
        Validator[Validator Workers]
        Chunker[Chunker Workers]
        Extractor[Extractor Workers]
        Transformer[Transformer Workers]
        Assembler[Assembler Workers]
        Notifier[Notifier Workers]
    end

    subgraph Storage["Storage Layer"]
        Meta_DB[(Metadata DB)]
        Chunk_DB[(Chunk Metadata DB)]
        Config_DB[(Config DB)]
        Audit_Store[(Audit Log Store)]
        Object_Store[(Object Storage)]
        Temp_Store[(Temp Storage)]
    end

    subgraph DataSources["Data Sources"]
        PG[(PostgreSQL)]
        MySQL[(MySQL)]
        DDB[(DynamoDB)]
        RS[(Redshift)]
        S3_Src[(S3)]
        Kafka_Src[(Kafka)]
    end

    subgraph Observability["Observability"]
        Metrics[Metrics / Prometheus]
        Logs[Structured Logs]
        Traces[Distributed Traces]
        Alerts[Alerting]
    end

    UI --> DNS
    API_Client --> DNS
    DNS --> CDN
    CDN --> WAF
    WAF --> API_GW
    API_GW --> Auth
    Auth --> RateLimit
    RateLimit --> Export_API

    Export_API --> Job_Manager
    Export_API --> Quota_Svc
    Export_API --> Config_Svc
    Export_API --> Meta_DB
    Export_API --> Job_Queue

    Job_Manager --> Job_Queue
    Job_Manager --> Chunk_Queue
    Job_Manager --> Meta_DB
    Job_Manager --> Chunk_DB

    Job_Queue --> Validator
    Chunk_Queue --> Chunker
    Chunk_Queue --> Extractor
    Chunk_Queue --> Transformer
    Chunk_Queue --> Assembler
    Job_Queue --> Notifier

    Validator --> Meta_DB
    Validator --> Config_DB
    Validator --> DataSources

    Chunker --> Meta_DB
    Chunker --> Chunk_DB
    Chunker --> Chunk_Queue

    Extractor --> DataSources
    Extractor --> Temp_Store
    Extractor --> Chunk_DB

    Transformer --> Temp_Store
    Transformer --> Object_Store
    Transformer --> Chunk_DB

    Assembler --> Object_Store
    Assembler --> Meta_DB
    Assembler --> Chunk_DB

    Notifier --> Meta_DB
    Notifier --> Webhook_Receiver
    Notifier --> Email_Svc[Email Service]

    Export_API --> Object_Store
    API_Client --> Object_Store

    Scheduler --> Job_Queue
    Scheduler --> Chunk_Queue

    %% Observability connections
    Export_API -.-> Metrics
    Export_API -.-> Logs
    Export_API -.-> Traces
    Job_Manager -.-> Metrics
    Job_Manager -.-> Logs
    Job_Manager -.-> Traces
    Validator -.-> Metrics
    Validator -.-> Logs
    Validator -.-> Traces
    Chunker -.-> Metrics
    Chunker -.-> Logs
    Chunker -.-> Traces
    Extractor -.-> Metrics
    Extractor -.-> Logs
    Extractor -.-> Traces
    Transformer -.-> Metrics
    Transformer -.-> Logs
    Transformer -.-> Traces
    Assembler -.-> Metrics
    Assembler -.-> Logs
    Assembler -.-> Traces
    Notifier -.-> Metrics
    Notifier -.-> Logs
    Notifier -.-> Traces

    %% Audit
    Export_API --> Audit_Store
    Job_Manager --> Audit_Store
    Validator --> Audit_Store
    Assembler --> Audit_Store
    Notifier --> Audit_Store
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Layer"]
        UI[Web UI / CLI / SDK]
        Webhook_Receiver[Client Webhook Endpoint]
    end

    subgraph Edge["Edge / Ingress (AWS)"]
        Route53[Route 53]
        CloudFront[CloudFront CDN]
        WAF[AWS WAF]
        APIGW[API Gateway REST/HTTP]
        Cognito[Cognito / Lambda Authorizer]
        UsagePlan[Usage Plans + API Keys]
    end

    subgraph Control["Control Plane (AWS)"]
        ExportAPI[Export API - Lambda / ECS Fargate]
        JobManager[Job Manager - Step Functions]
        QuotaSvc[Quota Service - DynamoDB + Lambda]
        ConfigSvc[Config Service - DynamoDB + Lambda]
    end

    subgraph Async["Async Processing (AWS)"]
        JobQueue[SQS Standard - Job Queue]
        ChunkQueue[SQS FIFO - Chunk Queue]
        DLQ[SQS - Dead Letter Queue]
        EventBridge[EventBridge - Event Bus]
        Scheduler[EventBridge Scheduler]
    end

    subgraph Workers["Worker Pool (AWS)"]
        ValidatorW[Validator - Lambda]
        ChunkerW[Chunker - Lambda]
        ExtractorW[Extractor - ECS Fargate Spot]
        TransformerW[Transformer - ECS Fargate Spot]
        AssemblerW[Assembler - ECS Fargate]
        NotifierW[Notifier - Lambda]
    end

    subgraph Storage["Storage Layer (AWS)"]
        JobsTable[(DynamoDB - ExportJobs)]
        ChunksTable[(DynamoDB - ExportChunks)]
        ConfigTable[(DynamoDB - DataSourceConfigs)]
        AuditDomain[(OpenSearch Serverless)]
        ArtifactsBucket[(S3 - Export Artifacts)]
        TempBucket[(S3 - Temp Processing)]
        SecretsMgr[Secrets Manager]
    end

    subgraph DataSources["Data Sources (AWS)"]
        RDS[(RDS PostgreSQL/MySQL)]
        DDB_Src[(DynamoDB)]
        Redshift[(Redshift Serverless)]
        S3_Src[(S3)]
        MSK[(MSK / Kafka)]
    end

    subgraph Observability["Observability (AWS)"]
        CloudWatch[CloudWatch Metrics]
        CWLogs[CloudWatch Logs]
        XRay[AWS X-Ray]
        SNS[SNS - Alerts]
        EventBridgeOps[EventBridge - Ops Events]
    end

    subgraph Security["Security (AWS)"]
        KMS[KMS - Encryption Keys]
        IAM[IAM Roles / Policies]
        VPC[VPC / Private Subnets]
        VPCE[VPC Endpoints]
    end

    UI --> Route53
    Route53 --> CloudFront
    CloudFront --> WAF
    WAF --> APIGW
    APIGW --> Cognito
    Cognito --> UsagePlan
    UsagePlan --> ExportAPI

    ExportAPI --> JobManager
    ExportAPI --> QuotaSvc
    ExportAPI --> ConfigSvc
    ExportAPI --> JobsTable
    ExportAPI --> JobQueue
    ExportAPI --> EventBridge
    ExportAPI --> AuditDomain
    ExportAPI --> KMS

    JobManager --> JobQueue
    JobManager --> ChunkQueue
    JobManager --> JobsTable
    JobManager --> ChunksTable
    JobManager --> EventBridge

    JobQueue --> ValidatorW
    ChunkQueue --> ChunkerW
    ChunkQueue --> ExtractorW
    ChunkQueue --> TransformerW
    ChunkQueue --> AssemblerW
    JobQueue --> NotifierW

    ValidatorW --> JobsTable
    ValidatorW --> ConfigTable
    ValidatorW --> SecretsMgr
    ValidatorW --> RDS
    ValidatorW --> DDB_Src
    ValidatorW --> Redshift
    ValidatorW --> S3_Src
    ValidatorW --> MSK
    ValidatorW --> AuditDomain

    ChunkerW --> JobsTable
    ChunkerW --> ChunksTable
    ChunkerW --> ChunkQueue

    ExtractorW --> RDS
    ExtractorW --> DDB_Src
    ExtractorW --> Redshift
    ExtractorW --> S3_Src
    ExtractorW --> MSK
    ExtractorW --> TempBucket
    ExtractorW --> ChunksTable

    TransformerW --> TempBucket
    TransformerW --> ArtifactsBucket
    TransformerW --> ChunksTable
    TransformerW --> KMS

    AssemblerW --> ArtifactsBucket
    AssemblerW --> JobsTable
    AssemblerW --> ChunksTable
    AssemblerW --> KMS

    NotifierW --> JobsTable
    NotifierW --> Webhook_Receiver
    NotifierW --> SES[SES - Email]
    NotifierW --> AuditDomain

    ExportAPI --> ArtifactsBucket
    UI --> ArtifactsBucket

    Scheduler --> JobQueue
    Scheduler --> ChunkQueue

    %% Observability
    ExportAPI -.-> CloudWatch
    ExportAPI -.-> CWLogs
    ExportAPI -.-> XRay
    JobManager -.-> CloudWatch
    JobManager -.-> CWLogs
    JobManager -.-> XRay
    ValidatorW -.-> CloudWatch
    ValidatorW -.-> CWLogs
    ValidatorW -.-> XRay
    ChunkerW -.-> CloudWatch
    ChunkerW -.-> CWLogs
    ChunkerW -.-> XRay
    ExtractorW -.-> CloudWatch
    ExtractorW -.-> CWLogs
    ExtractorW -.-> XRay
    TransformerW -.-> CloudWatch
    TransformerW -.-> CWLogs
    TransformerW -.-> XRay
    AssemblerW -.-> CloudWatch
    AssemblerW -.-> CWLogs
    AssemblerW -.-> XRay
    NotifierW -.-> CloudWatch
    NotifierW -.-> CWLogs
    NotifierW -.-> XRay

    %% Security
    ExportAPI -.-> IAM
    ExportAPI -.-> VPC
    ExportAPI -.-> VPCE
    JobManager -.-> IAM
    JobManager -.-> VPC
    ValidatorW -.-> IAM
    ValidatorW -.-> VPC
    ValidatorW -.-> VPCE
    ExtractorW -.-> IAM
    ExtractorW -.-> VPC
    ExtractorW -.-> VPCE
    TransformerW -.-> IAM
    TransformerW -.-> VPC
    TransformerW -.-> VPCE
    ArtifactsBucket -.-> KMS
    TempBucket -.-> KMS
    JobsTable -.-> KMS
    ChunksTable -.-> KMS
```

### Component Responsibilities

| Component | Responsibility | Technology | Scaling |
|-----------|---------------|------------|---------|
| **API Gateway** | TLS termination, auth, rate limiting, request routing | API Gateway HTTP API + Lambda Authorizer | Managed, auto-scales |
| **Export API (Lambda)** | Request validation, quota check, job creation, status/download | Lambda (Node.js/Python) | Concurrency = 10K+ |
| **Job Manager (Step Functions)** | Orchestrate job lifecycle: validate → chunk → extract → transform → assemble → notify | Step Functions Standard | 1M+ executions/day |
| **Quota Service** | Token bucket per user/org; concurrent export limits | DynamoDB + Lambda | Single-digit ms |
| **Config Service** | Data source registry, connection secrets, PII schemas | DynamoDB + Lambda | Read-heavy, cached |
| **Validator Workers (Lambda)** | Validate data sources, test connectivity, estimate row counts | Lambda (short, < 15 min) | Event-driven, auto-scale |
| **Chunker Workers (Lambda)** | Partition export into chunks by key range / offset / time | Lambda | Fan-out per export |
| **Extractor Workers (Fargate Spot)** | Read from sources, write raw chunks to temp S3 | ECS Fargate Spot (cost-optimized) | Horizontal, per-chunk |
| **Transformer Workers (Fargate Spot)** | Format conversion, compression, PII masking, encryption | ECS Fargate Spot | Horizontal, per-chunk |
| **Assembler Workers (Fargate)** | Merge chunks, generate manifest, compute checksums | ECS Fargate (reliable) | Per-job, sequential |
| **Notifier Workers (Lambda)** | Webhook delivery (with retry), email via SES, status update | Lambda + SES | Event-driven |
| **Metadata DB (DynamoDB)** | ExportJob, ExportChunk, Config, Quota state | DynamoDB On-Demand | Auto-scales |
| **Artifacts (S3)** | Final export files, manifests, checksums | S3 Intelligent-Tiering + KMS | Unlimited |
| **Temp Storage (S3)** | Intermediate raw chunks during processing | S3 Standard + 24h Lifecycle | High throughput |
| **Audit Log (OpenSearch Serverless)** | Immutable audit trail for compliance | OpenSearch Serverless | Auto-scales |

### Communication Patterns

| Interaction | Pattern | Protocol | Guarantees |
|-------------|---------|----------|------------|
| Client → API | Sync request/response | HTTPS/REST | Strong consistency (job created) |
| API → Job Queue | Async fire-and-forget | SQS SendMessage | At-least-once |
| Job Manager → Chunk Queue | Async fan-out | SQS FIFO SendMessageBatch | Ordering per exportId |
| Workers → Queues | Poll + process + ack | SQS ReceiveMessage/DeleteMessage | At-least-once + visibility timeout |
| Workers → S3 | Direct upload/download | S3 SDK (multipart) | Strong consistency |
| Workers → Data Sources | Direct query | Native drivers (JDBC, SDK) | Source-dependent |
| Notifier → Webhook | Async HTTP POST + retry | HTTPS + HMAC | At-least-once, idempotent receiver |
| All → Observability | Async emit | CloudWatch, X-Ray, CW Logs | Best-effort |

### Request / Data Flow

#### 1. Export Creation Flow
```
Client → API Gateway → Lambda Authorizer (JWT) → Usage Plan (rate limit)
    → Export API Lambda
        → Quota Service (check/consume token)
        → Config Service (resolve data sources)
        → DynamoDB (write ExportJob: status=pending)
        → SQS Job Queue (send job message)
        → Return 202 Accepted + exportId
```

#### 2. Job Processing Flow (Step Functions Orchestration)
```
SQS Job Queue → Step Functions (Job Manager)
    → Validate State (Lambda): test connections, estimate size, check permissions
    → Chunk State (Lambda): partition into N chunks, write ExportChunk records, send to Chunk Queue
    → Map State (Parallel): for each chunk → Extractor → Transformer
    → Assembler State (Fargate): wait for all chunks, merge, manifest, checksum
    → Notify State (Lambda): webhook + email
    → Complete: update ExportJob status=completed, set expiresAt
```

#### 3. Chunk Processing Flow (Per Chunk)
```
SQS Chunk Queue (FIFO, groupId=exportId) → Extractor Worker (Fargate Spot)
    → Read data source partition (key range / offset-limit / time window)
    → Write raw data to Temp S3 (Parquet intermediate)
    → Update Chunk status=extracted, outputLocation=temp URI
    → SQS Chunk Queue → Transformer Worker (Fargate Spot)
        → Read temp file, apply format/compression/PII policy
        → Write final chunk to Artifacts S3 (KMS encrypted)
        → Update Chunk status=completed, bytesWritten, checksum
        → Delete temp file
```

#### 4. Download Flow
```
Client → GET /exports/{id}/download → Export API Lambda
    → Verify ownership, status=completed, not expired
    → Generate signed S3 URLs (15-min TTL) for manifest + chunks
    → Return URLs + checksum
Client → Parallel GET to S3 (resumable, multipart)
    → Verify checksum on complete
```

### Technology Choices Justification

| Decision | Rationale |
|----------|-----------|
| **Step Functions for orchestration** | Visual workflow, built-in retry/catch, exactly-once state transitions, handles long-running (1yr max), integrates with SQS/Lambda/Fargate |
| **SQS FIFO for chunk queue** | Per-export ordering (groupId=exportId), exactly-once processing, high throughput, DLQ support |
| **Fargate Spot for extractors/transformers** | 70% cost savings vs On-Demand; interruptible work fits chunk retry model; no EC2 management |
| **Lambda for validators/chunkers/notifiers** | Short-lived (<15 min), event-driven, zero idle cost, auto-scales to 10K+ concurrent |
| **DynamoDB for metadata** | Single-digit ms latency, on-demand scaling, TTL for auto-cleanup, GSI for query patterns |
| **S3 for artifacts** | 11 nines durability, signed URLs, multipart download, lifecycle policies, Intelligent-Tiering |
| **KMS for encryption** | Envelope encryption, automatic key rotation, audit trail, FIPS 140-2 |
| **OpenSearch Serverless for audit** | No cluster management, auto-scales, SQL/DSL queries for compliance, 7-year retention |
| **EventBridge for events** | Decoupled event bus, schema registry, replay, cross-account, integrates with Step Functions |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Export Job Lifecycle (Step Functions Definition)

```json
{
  "Comment": "Bulk Export Job Orchestration",
  "StartAt": "ValidateJob",
  "States": {
    "ValidateJob": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:ExportValidator",
      "Retry": [{ "ErrorEquals": ["States.ALL"], "IntervalSeconds": 10, "MaxAttempts": 3, "BackoffRate": 2 }],
      "Catch": [{ "ErrorEquals": ["States.ALL"], "Next": "JobFailed", "ResultPath": "$.error" }],
      "Next": "ChunkJob"
    },
    "ChunkJob": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:ExportChunker",
      "Next": "ProcessChunks"
    },
    "ProcessChunks": {
      "Type": "Map",
      "InputPath": "$.chunks",
      "ItemsPath": "$",
      "MaxConcurrency": 100,
      "ItemProcessor": {
        "ProcessorConfig": {
          "Type": "Distributed",
          "ExecutionType": "STANDARD"
        },
        "StartAt": "ExtractChunk",
        "States": {
          "ExtractChunk": {
            "Type": "Task",
            "Resource": "arn:aws:ecs:...:task-definition:ExportExtractor",
            "Retry": [{ "ErrorEquals": ["States.ALL"], "IntervalSeconds": 30, "MaxAttempts": 3, "BackoffRate": 2 }],
            "Catch": [{ "ErrorEquals": ["States.ALL"], "Next": "ChunkFailed", "ResultPath": "$.error" }],
            "Next": "TransformChunk"
          },
          "TransformChunk": {
            "Type": "Task",
            "Resource": "arn:aws:ecs:...:task-definition:ExportTransformer",
            "Retry": [{ "ErrorEquals": ["States.ALL"], "IntervalSeconds": 30, "MaxAttempts": 3, "BackoffRate": 2 }],
            "Catch": [{ "ErrorEquals": ["States.ALL"], "Next": "ChunkFailed", "ResultPath": "$.error" }],
            "Next": "ChunkSucceeded"
          },
          "ChunkSucceeded": { "Type": "Pass", "End": true },
          "ChunkFailed": { "Type": "Fail", "Error": "ChunkProcessingFailed", "Cause": "$.error" }
        }
      },
      "Next": "AssembleExport"
    },
    "AssembleExport": {
      "Type": "Task",
      "Resource": "arn:aws:ecs:...:task-definition:ExportAssembler",
      "Retry": [{ "ErrorEquals": ["States.ALL"], "IntervalSeconds": 60, "MaxAttempts": 2 }],
      "Catch": [{ "ErrorEquals": ["States.ALL"], "Next": "JobFailed", "ResultPath": "$.error" }],
      "Next": "NotifyComplete"
    },
    "NotifyComplete": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:ExportNotifier",
      "Next": "JobSucceeded"
    },
    "JobSucceeded": {
      "Type": "Pass",
      "Result": { "status": "completed" },
      "End": true
    },
    "JobFailed": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:ExportFailureHandler",
      "Next": "NotifyFailure"
    },
    "NotifyFailure": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:ExportNotifier",
      "End": true
    }
  },
  "TimeoutSeconds": 86400
}
```

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Multiple exports same user** | Quota service token bucket (5 concurrent); excess returns 422 |
| **Chunk-level parallelism** | Step Functions Map state `MaxConcurrency: 100`; SQS FIFO groupId=exportId ensures per-export ordering |
| **Worker scaling** | Fargate Spot auto-scaling on SQS `ApproximateNumberOfMessagesVisible`; target 10 msg/worker |
| **Optimistic locking** | `version` field on ExportJob/ExportChunk; CAS updates prevent lost updates |
| **Idempotent chunk processing** | Chunk `attempt` counter; deterministic output path `exportId/chunk_N`; overwrite safe |

### Consistency Model

| Operation | Consistency | Mechanism |
|-----------|-------------|-----------|
| **Create export** | Strong | DynamoDB `PutItem` + SQS `SendMessage` (transactional outbox via Step Functions) |
| **Status read** | Eventual (≤5s) | DynamoDB eventually consistent read (default); strong read on download |
| **Chunk completion** | Eventual | DynamoDB `UpdateItem` with condition `attribute_not_exists(completedAt)` |
| **Download URL** | Strong | S3 signed URL generated on-demand; validates current job status |
| **Webhook delivery** | At-least-once | Lambda retries with exponential backoff; client must be idempotent |

### Caching Strategy

| Cache | What | TTL | Invalidation |
|-------|------|-----|--------------|
| **Data Source Config** | Connection details, PII schema | 5 min | EventBridge on config update → Lambda cache purge |
| **Quota Tokens** | Available tokens per user/org | 10 sec | Local in-memory (Lambda) + DynamoDB sync |
| **Signed URLs** | Not cached (generated on-demand, 15-min TTL) | N/A | N/A |
| **Export Status (read-heavy)** | Recent job statuses | 30 sec | Write-through on status change (DynamoDB Streams → Lambda) |

### Asynchronous Processing

#### Queue Design
| Queue | Type | Visibility Timeout | Retention | DLQ Threshold |
|-------|------|-------------------|-----------|---------------|
| **Job Queue** | Standard | 5 min (validator < 15 min) | 14 days | 3 attempts |
| **Chunk Queue** | FIFO (groupId=exportId) | 30 min (extractor+transformer) | 14 days | 3 attempts |
| **Notification Queue** | Standard | 1 min | 7 days | 5 attempts |

#### Retry & Backoff
- **Validator/Chunker (Lambda)**: 3 attempts, 10s/20s/40s (Step Functions retry)
- **Extractor/Transformer (Fargate)**: 3 attempts, 30s/60s/120s (Step Functions retry + container restart)
- **Assembler (Fargate)**: 2 attempts, 60s/120s (heavier, less retry)
- **Notifier (Lambda)**: 5 attempts, 1m/2m/4m/8m/16m (webhook may be temporarily down)

#### Dead Letter Queue Handling
- **Job DLQ**: Alert on-call; manual inspection; replay via `aws sqs receive-message` + re-drive
- **Chunk DLQ**: Auto-create "retry export" job with only failed chunks; alert if >10 chunks fail
- **Notification DLQ**: Log to audit; fallback to email-only; alert if webhook fails 5x

#### Ordering Guarantees
- **Per-export chunk ordering**: SQS FIFO `MessageGroupId = exportId` ensures chunks processed in sequence
- **Inter-chunk**: No ordering required (independent partitions)
- **Assembly**: Waits for all chunks (Step Functions Map `ItemProcessor` completes all)

### Failure Scenarios & Recovery

| Failure Point | Detection | Recovery | RTO | RPO |
|---------------|-----------|----------|-----|-----|
| **Validator Lambda crash** | Step Functions timeout/retry | Retry (3x); then JobFailed | < 5 min | 0 (no data written) |
| **Extractor Fargate Spot interruption** | Task stopped (SIGTERM) | SQS visibility timeout expires → redeliver to new task | < 2 min | 0 (temp file incomplete, overwritten) |
| **Transformer OOM / crash** | Container exit code ≠ 0 | Retry (3x); chunk marked failed → DLQ | < 5 min | 0 (temp file preserved) |
| **Assembler failure** | Step Functions catch | Retry (2x); manual intervention if persistent | < 30 min | 0 (chunks intact in S3) |
| **S3 write failure (artifact)** | SDK exception | Retry with exponential backoff (SDK default); alert | < 1 min | 0 |
| **DynamoDB throttle** | `ProvisionedThroughputExceeded` | SDK retry + backoff; on-demand mode prevents | < 1 sec | 0 |
| **Data source unavailable** | Connection timeout / error | Validator catches early; if mid-extract: retry + alert | < 10 min | 0 (chunk re-read) |
| **Webhook endpoint down** | HTTP 5xx / timeout | Notifier retry (5x, exp backoff); DLQ → alert | < 30 min | 0 (status in DB) |
| **KMS key inaccessible** | `AccessDenied` / `KMSInvalidState` | Alert on-call; manual key policy fix | < 1 hr | 0 (data encrypted at rest) |
| **Region outage** | Multi-AZ design; no cross-region | Failover to standby region (manual DNS switch) | < 4 hr | < 1 hr (async replication not in scope) |

### Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **Data source read throughput** | Extractor lag, high queue depth | Read replicas; partition by key range; increase `MaxConcurrency`; predicate pushdown |
| **Transformer CPU (compression/PII)** | High CPU, slow chunks | Fargate Spot with 4 vCPU; zstd level 3 (fast); SIMD-accelerated PII regex |
| **Assembler merge (single-threaded)** | Large exports stall at assembly | Parallel merge: assembler reads chunk manifests, writes manifest.json; no data merge needed for chunked output |
| **S3 PUT throughput** | `SlowDown` 503 errors | Multi-part upload; S3 prefix partitioning (auto); request rate auto-scales |
| **DynamoDB hot partition (status updates)** | Throttling on popular exports | Chunk status updates batched (Transformer writes batch of 25 via `BatchWriteItem`) |
| **Step Functions history limit** | 25,000 event history limit | Large exports: use `Distributed` Map mode; separate child workflows per 1000 chunks |
| **Webhook delivery backlog** | Notifier queue depth growing | Horizontal Lambda scaling; prioritize recent; circuit breaker on failing endpoints |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **API Gateway** | Managed | Automatic |
| **Export API (Lambda)** | Concurrency scaling | Request rate; reserved concurrency for baseline |
| **Step Functions** | Managed | Automatic (1M+ executions) |
| **Validator/Chunker/Notifier (Lambda)** | Event-driven | SQS queue depth + Lambda event source mapping |
| **Extractor/Transformer (Fargate Spot)** | ECS Service Auto Scaling | `ApproximateNumberOfMessagesVisible` > 10 per task; scale-out 2 min, scale-in 10 min |
| **Assembler (Fargate)** | Per-job task | One task per export; no auto-scaling needed |
| **DynamoDB** | On-demand / Provisioned + Auto Scaling | Consumed capacity > 70% |
| **S3** | Managed | Automatic (prefix partitioning) |
| **OpenSearch Serverless** | Managed | Automatic (OCU scaling) |

### Load Balancing
- **API Gateway**: Built-in load balancing across Lambda/Fargate
- **SQS**: Natural load distribution via polling consumers
- **Fargate**: AWS Service Discovery + Cloud Map (internal) or ALB (if HTTP)
- **Data Sources**: Read replicas + connection pooling (RDS Proxy for PostgreSQL/MySQL)

### Fault Tolerance
| Component | Redundancy | Failover |
|-----------|------------|----------|
| **API Gateway** | Multi-AZ | Automatic |
| **Lambda** | Multi-AZ | Automatic (retries in another AZ) |
| **Step Functions** | Regional service | Manual region failover |
| **Fargate Spot** | Multiple AZs + capacity providers | Spot interruption → reschedule on On-Demand/Spot in other AZ |
| **DynamoDB** | 3 AZs synchronous replication | Automatic |
| **S3** | 3 AZs | Automatic |
| **OpenSearch Serverless** | 3 AZs | Automatic |
| **RDS/Redshift** | Multi-AZ deployment | Automatic (60-120s) |

### Availability & Disaster Recovery
| Metric | Target | Strategy |
|--------|--------|----------|
| **API Availability** | 99.9% | Multi-AZ Lambda + API Gateway; health checks |
| **Export Completion** | 99.95% | Retry + DLQ + manual replay; idempotent chunks |
| **Artifact Durability** | 99.999999999% (11 nines) | S3 Standard |
| **RTO (API)** | < 5 min | Multi-AZ; no stateful components |
| **RTO (Processing)** | < 30 min | Chunk re-processing from source; temp S3 24h TTL |
| **RPO** | 0 (metadata) / < 1 hr (artifacts) | DynamoDB synchronous replication; S3 CRR not enabled (cost) |
| **Backup** | Daily | DynamoDB PITR (35 days); S3 versioning; OpenSearch snapshots |

### Performance Optimization
| Optimization | Impact |
|--------------|--------|
| **Predicate pushdown** | Extractor pushes filters to source (SQL WHERE, DynamoDB FilterExpression) |
| **Columnar intermediate format** | Parquet temp files → efficient transformer reads |
| **zstd compression level 3** | 3x faster than gzip, comparable ratio |
| **S3 multipart upload** | Parallel parts; resume on failure; >5 GB required |
| **S3 byte-range downloads** | Resumable downloads; parallel chunk fetch |
| **DynamoDB batch writes** | Chunk status updates batched (25/item) |
| **Connection pooling** | RDS Proxy (PostgreSQL/MySQL); SDK connection reuse (DynamoDB) |
| **Lambda provisioned concurrency** | Eliminate cold starts for validator/chunker/notifier |
| **Fargate Spot grace period** | 2-min SIGTERM → checkpoint progress to DynamoDB |

---

## 9. Security & Data Protection

### Authentication
- **Primary**: JWT (RS256) issued by identity provider (Cognito / Auth0 / custom)
- **Validation**: Lambda Authorizer at API Gateway (cached 5 min)
- **Claims used**: `sub` (userId), `org_id`, `roles`, `permissions`
- **Service-to-service**: IAM roles + SigV4 (AWS SDK) or mTLS (non-AWS)

### Authorization
| Resource | Policy |
|----------|--------|
| `POST /exports` | `exports:create` + quota available |
| `GET /exports/{id}` | Owner OR `org_admin` OR `exports:read_all` |
| `GET /exports/{id}/download` | Owner OR `org_admin` + status=completed |
| `POST /exports/{id}/cancel` | Owner OR `org_admin` + status∈{pending,running} |
| `GET /exports` | Owner (filtered) OR `org_admin` (all org) |
| Data source access | Per-source IAM role assumed by Extractor (least privilege) |

### Data Encryption
| State | Mechanism | Key Management |
|-------|-----------|----------------|
| **In transit (client ↔ API)** | TLS 1.2+ (API Gateway managed cert) | ACM |
| **In transit (service ↔ service)** | TLS 1.2+ (VPC endpoints, ALB) | ACM / Private CA |
| **At rest (S3 artifacts)** | SSE-KMS (bucket default) | Customer-managed KMS key (annual rotation) |
| **At rest (S3 temp)** | SSE-S3 (AES-256) | AWS-managed |
| **At rest (DynamoDB)** | SSE-KMS (table default) | AWS-managed key (or CMK) |
| **At rest (OpenSearch)** | Encryption at rest (KMS) | Customer-managed KMS key |
| **In memory (worker)** | Not encrypted (ephemeral) | N/A; Spot interruption wipes memory |

### PII / Sensitive Data Handling
| Layer | Control |
|-------|---------|
| **Detection** | DataSourceConfig `piiSchema` defines field classifications (email, phone, SSN, IP, etc.) |
| **Policy enforcement** | Transformer applies per-export `piiPolicy`: `include` (raw), `exclude` (drop column), `mask` (hash/tokenize), `redact` (replace with `***`) |
| **Masking functions** | Email → `u***@domain.com`; Phone → `+1-***-***-1234`; SSN → `***-**-1234`; Hash → SHA256(salt+value) |
| **Access restriction** | Export artifacts encrypted with per-export DEK (envelope encryption); DEK wrapped by KMS |
| **Audit** | Every export creation/download logged with PII policy applied |
| **Data minimization** | Default `piiPolicy=mask`; user must explicitly request `include` with justification |

### Abuse Prevention
| Vector | Mitigation |
|--------|------------|
| **API rate limiting** | API Gateway Usage Plans: 100 req/min/user; 1000 req/min/org |
| **Export quota** | Token bucket: 5 concurrent/user, 100/org, 10K system |
| **Large export DoS** | Max 1 TB per export; max 30-day date range; estimated size validated before queue |
| **Webhook abuse** | Validate URL (HTTPS, no localhost, allowlist domains); HMAC signature; timeout 10s |
| **Download abuse** | Signed URLs 15-min TTL; max 3 refreshes; CloudFront signed cookies for bulk |
| **Credential stuffing** | WAF rate-based rules; CAPTCHA on auth endpoints |

### Audit Logging
| Event | Fields Logged |
|-------|---------------|
| Export created | `exportId, userId, orgId, dataSources, format, piiPolicy, ip, userAgent` |
| Status checked | `exportId, actor, ip` |
| Download initiated | `exportId, actor, chunkIds, ip, userAgent` |
| Export cancelled | `exportId, actor, reason` |
| Webhook delivered | `exportId, webhookUrl, statusCode, latencyMs, attempt` |
| Artifact expired | `exportId, sizeBytes, chunkCount` |
| Config changed | `connectionRef, actor, oldValue, newValue` |
| **Storage** | OpenSearch Serverless (hot 30d, warm 1y, cold 7y) + S3 archive (JSONL, Glacier) |

---

## 10. Observability & Operations

### Metrics (CloudWatch + Prometheus)

| Metric | Dimension | Alert Threshold |
|--------|-----------|-----------------|
| `ExportJobsCreated` | Count, by format, org | — |
| `ExportJobsCompleted` | Count, by format, org | — |
| `ExportJobsFailed` | Count, by error code | > 1% of created in 5 min |
| `ExportJobDuration` | Histogram (p50, p95, p99) | p95 > SLA (4h/24h) |
| `ExportJobSizeBytes` | Histogram | — |
| `ChunkQueueDepth` | Gauge, by exportId | > 1000 for 10 min |
| `ChunkProcessingDuration` | Histogram (p50, p95, p99) | p95 > 30 min |
| `ExtractorReadThroughput` | Bytes/sec, by source | < 10 MB/s sustained |
| `TransformerThroughput` | Bytes/sec | < 50 MB/s |
| `AssemblerDuration` | Histogram | > 30 min |
| `WebhookDeliveryLatency` | Histogram | p99 > 30 sec |
| `WebhookDeliveryFailures` | Count | > 5 in 5 min |
| `QuotaExhausted` | Count, by user/org | Any |
| `SpotInterruptions` | Count | > 10/min |
| `DynamoDBThrottles` | Count | Any |
| `S3Errors` | Count, by error code | > 0.1% of requests |

### Logging
- **Format**: JSON structured logs (CloudWatch Logs / OpenSearch)
- **Correlation ID**: `exportId` propagated via `X-Request-ID` header and Step Functions `ExecutionId`
- **Log Levels**:
  - `ERROR`: Failures requiring intervention (DLQ, data source down)
  - `WARN`: Retries, throttling, quota near-limit
  - `INFO`: State transitions (created, chunked, extracting, transforming, assembling, completed)
  - `DEBUG`: Chunk boundaries, query plans, transformer stats
- **Sampling**: DEBUG 1% (configurable); others 100%

### Distributed Tracing (AWS X-Ray)
- **Trace propagation**: `X-Amzn-Trace-Id` header through API Gateway → Lambda → Step Functions → Fargate → S3 → DynamoDB
- **Segments**: Each Lambda invocation, Step Functions state, Fargate task, SDK call
- **Annotations**: `exportId`, `chunkId`, `dataSource`, `status`
- **Sampling**: 10% of requests; 100% of errors

### Alerting (CloudWatch Alarms → SNS → PagerDuty / Slack)

| Alarm | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `HighJobFailureRate` | `ExportJobsFailed` > 1% of `ExportJobsCreated` (5m) | P1 | Check DLQ; verify data source health |
| `JobSLAExceeded` | `ExportJobDuration.p95` > 4h (small) / 24h (large) | P2 | Check queue depth; scale workers; check source latency |
| `ChunkQueueBacklog` | `ChunkQueueDepth` > 1000 for 10 min | P2 | Scale Fargate; check Spot capacity |
| `WebhookFailures` | `WebhookDeliveryFailures` > 5 in 5 min | P3 | Check endpoint health; review DLQ |
| `SpotInterruptionSpike` | `SpotInterruptions` > 10/min | P3 | Increase On-Demand capacity provider weight |
| `DynamoDBThrottle` | `DynamoDBThrottles` > 0 | P2 | Check hot partition; enable on-demand |
| `S3ErrorRate` | `S3Errors` > 0.1% | P2 | Check KMS, VPC endpoint, S3 status page |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Stuck export (running > SLA)** | Check Step Functions execution history; find failed chunk | 1. Check Chunk DLQ 2. Re-drive failed chunks 3. If assembler stuck, restart Assembler task |
| **Chunk DLQ growing** | `aws sqs receive-message --queue-url <dlq>` | 1. Inspect error 2. Fix root cause (schema, permissions) 3. Re-drive to Chunk Queue |
| **Webhook endpoint down** | Notifier logs show 5xx/timeout | 1. Contact client 2. Disable webhook for export 3. Fallback to email 4. Replay after recovery |
| **Data source credentials rotated** | Validator/Extractor auth failures | 1. Update Secrets Manager 2. Invalidate Config cache 3. Re-drive failed chunks |
| **KMS key disabled** | `AccessDenied` on S3/DynamoDB | 1. Enable key 2. Re-drive failed chunks (auto-retry works) |
| **Region degradation** | CloudWatch alarms + AWS Health Dashboard | 1. Failover DNS to standby region 2. Restore from S3 CRR (if enabled) / reprocess |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **Step Functions for orchestration** | Visual, durable, built-in retry/catch, exactly-once state, integrates with all AWS compute | Custom state machine (DynamoDB + Lambda); Temporal; Airflow (too heavy) |
| **SQS FIFO for chunk queue** | Per-export ordering, exactly-once, high throughput, native DLQ | Kafka (operational burden); SQS Standard (no ordering); Kinesis (no per-message ack) |
| **Fargate Spot for extractors/transformers** | 70% cost savings; interruptible work fits retry model; no EC2 management | EC2 Spot Fleet (more ops); Lambda (15-min timeout, 10 GB memory limit); Batch (higher latency) |
| **Chunked output (manifest + chunks)** | Resumable downloads; parallel fetch; no single-file size limit; streaming assembly | Single assembled file (S3 multipart upload, but no resume; assembler bottleneck) |
| **Parquet intermediate format** | Columnar, predicate pushdown, efficient compression, schema evolution | CSV (no types, slow parse); Avro (row-based, less analytic-friendly) |
| **DynamoDB for metadata** | Single-digit ms, on-demand scaling, TTL, GSI, streams for cache invalidation | PostgreSQL (connection pooling, scaling limits); Cassandra (operational burden) |
| **S3 for artifacts** | 11 nines durability, signed URLs, lifecycle, Intelligent-Tiering, cost-effective | EFS (expensive, no signed URLs); DynamoDB (400 KB item limit); FSx (overkill) |
| **KMS envelope encryption** | Per-export DEK, automatic rotation, audit trail, FIPS 140-2 | Client-side encryption (key management burden); SSE-S3 (no key control) |
| **OpenSearch Serverless for audit** | No cluster management, auto-scales, SQL/DSL, compliance-ready | CloudWatch Logs Insights (retention cost, query limits); Athena + S3 (slow, no real-time) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Synchronous export (streaming response)** | Fails for >10 min; no resume; ties up API Gateway; no durability |
| **Kafka as job queue** | Operational complexity; overkill for fire-and-forget job queue; SQS FIFO sufficient |
| **Lambda for extractors** | 15-min timeout too short for large partitions; 10 GB memory limit; cold starts |
| **EC2 Auto Scaling Group for workers** | Patch management, AMI baking, longer scale-up (5-10 min vs 1-2 min Fargate) |
| **Single assembled file in S3** | Assembler becomes bottleneck; no resumable download; 5 TB single-object limit |
| **Redshift UNLOAD to S3 directly** | Only works for Redshift source; not universal; no PII transformation |
| **Custom worker framework (Celery, RQ)** | Reinventing SQS + Step Functions; no visual debugging; operational burden |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Step Functions 25K event history** | Very large exports (>10K chunks) hit limit | Use `Distributed` Map mode; child workflows per 1000 chunks |
| **Fargate Spot interruption rate** | ~5-10% tasks interrupted; adds latency | Checkpoint progress to DynamoDB; mixed capacity providers (Spot + On-Demand) |
| **S3 PUT `SlowDown` under extreme load** | 503 errors during massive parallel uploads | Exponential backoff (SDK default); prefix partitioning (auto); batch chunks |
| **DynamoDB hot partition on popular exports** | Status updates for viral export | Batch writes; shard `exportId` with random suffix for status-only table |
| **Webhook delivery at-least-once** | Client must handle duplicates | Document idempotency key in webhook payload; recommend deduplication |
| **No cross-region replication** | Region outage = data unavailable | Document RPO/RTO; manual failover; future: S3 CRR + DynamoDB Global Tables |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **Incremental/delta exports** | Medium | Reduce repeat export volume; CDC-based |
| **Export preview / sampling API** | Low | UX improvement; validate before full export |
| **Custom transformation pipeline (SQL/UDF)** | High | Flexibility; power users |
| **Cross-region artifact replication** | Medium | DR compliance; lower latency downloads |
| **Cost attribution per export** | Low | Chargeback/showback; FinOps |
| **ML-based PII detection** | High | Auto-discover PII fields; reduce config burden |
| **Export compression format negotiation** | Low | Client chooses via `Accept-Encoding` |
| **Webhook retry with exponential backoff + jitter** | Done | Already implemented |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Async two-phase API** (202 Accepted + webhook) — decouples long-running work from request latency; enables horizontal scaling
2. **Chunked, parallel processing with Step Functions orchestration** — handles variable job sizes (MB to TB), provides exactly-once state, visual debugging
3. **SQS FIFO per-export chunk queue** — guarantees ordering, exactly-once, natural backpressure, DLQ for poison chunks
4. **Fargate Spot for compute-intensive extractors/transformers** — 70% cost savings vs On-Demand; interruptible work fits retry model
5. **S3 artifacts with signed URLs + manifest** — 11 nines durability, resumable parallel downloads, no single-file bottleneck, lifecycle management

### Biggest Technical Challenges
1. **Variable job sizes (MB to TB)** — Solved by chunking strategy: small jobs fast-path (few chunks), large jobs distributed (100s of chunks) with dynamic parallelism
2. **Exactly-once semantics on Spot instances** — Solved by idempotent chunk processing (deterministic output path, `attempt` counter, DynamoDB CAS) + Step Functions exactly-once state transitions
3. **PII handling at scale** — Solved by schema-driven Transformer with streaming Parquet read/write; field-level policies applied without full deserialization
4. **Backpressure during compliance bursts** — Solved by SQS buffering + Fargate Spot auto-scaling on queue depth + quota token bucket at API Gateway
5. **Resumable downloads for large exports** — Solved by chunked manifest + S3 byte-range requests + 15-min signed URL refresh

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Cost vs. Latency** | Fargate Spot (cheap, interruptible) | Predictable latency (Spot interruptions add ~2 min retry) |
| **Simplicity vs. Flexibility** | Fixed formatters (CSV/JSON/Parquet) | No custom UDF/SQL transforms |
| **Consistency vs. Availability** | Eventual status reads (5s) | Strong consistency only for download URL generation |
| **Operational burden vs. Control** | Managed services (Step Functions, Fargate, SQS) | Less control over scheduling, placement, kernel tuning |

### Potential Follow-up Questions
1. **How would you handle exports larger than 1 TB?** → Multi-part manifest; hierarchical chunking; parallel assemblers per partition; consider Snowball for physical transfer
2. **What if a data source doesn't support partitioning?** → Single-chunk fallback; sequential extraction; warn on SLA impact
3. **How to support GDPR "right to be forgotten" alongside exports?** → Separate deletion service (see `delete-users-data.md`); export service reads only; deletion uses same data source configs
4. **How to reduce cost for many small exports?** → Batch small exports into shared Fargate tasks; Lambda for <100 MB; S3 Intelligent-Tiering auto-archives
5. **What if webhook endpoint is permanently gone?** → DLQ after 5 retries; alert ops; fallback to email + console notification; manual replay API
6. **How to handle schema changes in data sources?** → Versioned `DataSourceConfig`; Transformer reads schema from Parquet footer; backward-compatible readers
7. **Can this support streaming/real-time exports?** → No — different architecture (Kinesis + Firehose + OpenSearch); this is batch-only
8. **How to test disaster recovery?** → Chaos engineering: terminate Fargate tasks, disable KMS key, throttle DynamoDB, failover RDS; verify RTO/RPO

---

*Document Version: 1.0*  
*Generated: 2024-12-05*  
*Template: Generic_format.md v1.0*  
*Sources: system-design-explainer/NOTES.md, grokking-system-design/patterns/, awesome-system-design/case-studies/user-data-export.md, awesome-system-design/patterns/long-running-tasks.md, system-design-primer/scaling_aws/README.md*