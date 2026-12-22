# Design a Bulk Data Export Service

*Generated on: 2026-12-06*

---

## 1. Problem Understanding

**Problem Statement:**
Design a Bulk Data Export Service that allows users to export their personal data from a large-scale web application. The service should support exporting user data in multiple formats (CSV, JSON, Parquet), provide status tracking, resumable downloads via web links, and support webhook notifications upon completion. The system must handle privacy constraints (PII filtering), access control, and scale to millions of export requests.

**Clarifying Questions:**
- What user data should be included/excluded in exports? (e.g., should system metadata, logs, or PII be included?)
- What is the expected data volume per user? (e.g., MBs, GBs, TBs per user?)
- How many export requests per day? Peak vs average?
- Should exports include historical data or only recent data?
- What is the SLA for export completion? (e.g., 24 hours, 48 hours, 7 days?)
- Should users be able to cancel in-progress exports?
- What formats are required? (CSV, JSON, XML, Parquet?)
- Should there be limits on export frequency per user?

**Scope & Assumptions:**
- Exports are for personal user data only (GDPR/CCPA compliance use case)
- Exports include user-generated content, preferences, and profile data
- System logs, audit trails, and internal metadata are excluded
- Export format options: CSV and JSON (Parquet as optional)
- Maximum of 3 concurrent exports per user
- Default retention of export jobs: 30 days after completion
- Webhook notifications are optional; polling is the primary status check mechanism

**Actors / User Roles:**
- **End User:** Initiates export, downloads data, cancels exports, receives notifications
- **Admin:** Monitors export system, manages retention policies, overrides access controls
- **Export Processor:** Background workers that assemble and package user data
- **Notification Service:** Sends webhook callbacks or email notifications on job completion

---

## 2. Requirements

### Functional Requirements (FR)
- **FR1:** Create an export job request for a user's data
- **FR2:** Support multiple export formats: CSV, JSON (and optionally Parquet)
- **FR3:** Provide job status tracking (pending, processing, completed, failed, cancelled)
- **FR4:** Generate a secure download URL for completed exports (resumable, time-limited)
- **FR5:** Support webhook notification upon export completion
- **FR6:** Allow users to cancel in-progress export jobs
- **FR7:** Apply PII filtering/filtering based on user preferences
- **FR8:** Enforce per-user export concurrency limits

### Non-Functional Requirements (NFR)
- **NFR1:** Export job creation latency < 200ms
- **NFR2:** Job processing SLA: 95% of jobs complete within 24 hours
- **NFR3:** Download URL availability: 99.9% after job completion
- **NFR4:** System must support 100K+ export requests/day at launch, scaling to 1M+/day
- **NFR5:** Export data must be durably stored (durability > 99.9999999%)
- **NFR6:** Download URLs must be unguessable and time-limited (e.g., signed URLs)

### Out of Scope
- Real-time data export (batch-only)
- Granular PII redaction within exported data (on/off switch per user)
- Export of shared/collaborative data (only personal user data)
- Instant/immediate exports (async processing expected)
- Data transformation or aggregation during export

---

## 3. Capacity Estimation

### User / Traffic Estimation
- **DAU:** 10M daily active users
- **Export request rate:** 1% of DAU initiate exports daily = 100K requests/day
- **Peak factor:** 3x average during business hours → 300K concurrent export requests
- **Average exports per user/month:** 0.5 (some power users export more)

### Data Volume Estimation
- **Average user data per export:** 500MB (range: 10KB - 50GB)
- **Total daily export data:** 100K × 500MB = 50TB/day
- **Total monthly export data:** 15PB/month
- **Per-export storage S3:** 500MB average, with peak up to 50GB

### Bandwidth Estimation
- **Egress bandwidth per export:** 500MB average
- **Peak egress:** 300K × 500MB/24h ≈ 62.5 GB/s (theoretical, not simultaneous)
- **Realistic sustained egress:** ~5 GB/s with staggered completions

### Key Observations
- Chunked processing is essential: 500MB per user is manageable per chunk
- SQS queue decouples request ingestion from processing
- S3 is the natural choice for storing exported data chunks
- DynamoDB for job metadata (low write volume, key-value access pattern)
- ECS Fargate or Lambda for compute (pay-per-use, auto-scaling)

---

## 4. API Design

### REST Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST /v1/exports` | Create a new export job |
| `GET /v1/exports/{jobId}` | Get export job status and details |
| `GET /v1/exports/{jobId}/download` | Generate a signed download URL (time-limited) |
| `POST /v1/exports/{jobId}/cancel` | Cancel an in-progress export job |
| `POST /v1/exports/{jobId}/webhook` | Register/replace webhook URL for notifications |

### Request/Response Models

**Create Export (POST /v1/exports)**
```json
{
  "userId": "string (required)",
  "format": "enum [CSV, JSON, PARQUET] (optional, default: CSV)",
  "includePII": "boolean (optional, default: false)",
  "dateRange": { "start": "ISO date", "end": "ISO date" } (optional)
}
```

**Create Export Response**
```json
{
  "jobId": "string (UUID)",
  "status": "enum [PENDING, PROCESSING, COMPLETED, FAILED, CANCELLED]",
  "createdAt": "ISO timestamp",
  "estimatedCompletion": "ISO timestamp",
  "downloadUrl": "string (optional, available when COMPLETED)",
  "webhookUrl": "string (optional)"
}

**Get Status (GET /v1/exports/{jobId})**
```json
{
  "jobId": "string",
  "status": "enum",
  "progress": "integer (0-100, optional)",
  "format": "enum",
 "dataSizeEstimate": "integer (bytes, optional)",
  "error": "string (optional, when FAILED)",
  "completedAt": "ISO timestamp (optional)",
  "downloadUrl": "string (optional, when COMPLETED)"
}
```

**Cancel Export (POST /v1/exports/{jobId}/cancel)**
```json
{
  "cancelled": "boolean"
}
```

### Authentication & Authorization
- All endpoints require JWT/Bearer token authentication
- `POST /v1/exports`: User can only export their own data (`userId` must match authenticated user's ID, or admin override)
- `GET /v1/exports/{jobId}`: User can only view their own jobs; admin can view all
- `GET /v1/exports/{jobId}/download`: Signed URL with implicit authorization (S3 query string auth)
- `POST /v1/exports/{jobId}/cancel`: User can only cancel their own in-progress jobs

### Error Codes
- `400`: Invalid request parameters, unsupported format, date range invalid
- `401`: Unauthorized - missing/invalid auth token
- `403`: Forbidden - user cannot export another user's data
- `404`: Job not found
- `409`: Job already in a terminal state (cannot cancel completed/failed jobs)
- `422`: Validation error
- `500`: Internal server error, storage failure

---

## 5. Data Model & Database Design

### Core Entities

**ExportJob**
- `jobId` (PK, UUID) - partition key
- `userId` (string) - indexed, not partition key (small query scope)
- `status` (string: PENDING/PROCESSING/COMPLETED/FAILED/CANCELLED)
- `format` (string: CSV/JSON/PARQUET)
- `dataSizeEstimate` (bigint)
- `createdAt` (timestamp)
- `completedAt` (timestamp, nullable)
- `errorMessage` (string, nullable)
- `progress` (int, 0-100, nullable)
- `dateRangeStart` / `dateRangeEnd` (string, ISO date, nullable)
- `piiFiltering` (boolean, default false)
- `webhookUrl` (string, nullable)
- `concurrencyToken` (string, for optimistic locking)

**ExportChunk**
- `chunkId` (PK, UUID)
- `jobId` (FK, not null)
- `chunkIndex` (int, sequential)
- `dataSize` (int)
- `s3Key` (string, the S3 object key)
- `createdAt` (timestamp)
- `status` (string: PROCESSING/COMPLETED/FAILED)

### Database Selection
- **DynamoDB (NoSQL):** Job metadata store. Key access pattern is primarily `GetJobById` (by jobId PK). Very low write throughput (100K writes/day), eventual consistency acceptable for job status. DynamoDB's native UUID support and TTL for automatic job cleanup make it ideal.
- **S3 (Object Storage):** Exported data chunks stored as individual S3 objects. S3 provides durability (11 9's), scalability, and signed URL generation for downloads. Each chunk is an individual object for resumability.
- **SQS (Message Queue):** Decouples export job creation from background processing. Export service pushes a "process job" message to SQS, workers consume and assemble data.

### Schema Design (DynamoDB)
- Table: `ExportJobs`
- PK: `jobId` (String/UUID)
- SK: optional, e.g., `METADATA` for single-item operations
- GSI: `userId-index` (GSI with PK=userId, SK=jobId) to query all jobs for a user
- TTL: `completedAt + 30 days` for automatic cleanup

### Indexing Strategy
- GSI on `userId` to efficiently fetch all export jobs for a user
- Query: `SELECT * FROM ExportJobs WHERE userId = :userId` (using GSI)

### Data Lifecycle
- Export jobs retained for 30 days after completion
- Automatic TTL cleanup in DynamoDB
- S3 objects retained based on bucket lifecycle config (90 days default)
- Failed jobs retained for 7 days for debugging, then cleaned up

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph Client
        U[User / Client App]
    end
    
    subgraph API Layer
        API[API Gateway]
        API -->|JWT Auth| IAM[IAM Auth]
    end
    
    subgraph Queue Layer
        SQS[SQS Export Queue]
    end
    
    subgraph Compute Layer
        ECS[ECS Fargate Service]
        ECS -->|process jobs| WORK[Worker Pool]
    end
    
    subgraph Data Layer
        DYN[DynamoDB: Job Metadata]
        S3[S3: Exported Data Chunks]
    end
    
    subgraph Notification Layer
        EB[EventBridge]
        CW[CloudWatch]
    end
    
    U -->|HTTPS Request| API
    API -->|PutMessage| SQS
    SQS -->|Consume| WORK
    WORK -->|Read User Data| DYN
    WORK -->|Write Chunks| S3
    WORK -->|Update Status| DYN
    WORK -->|Emit Event| EB
    EB -->|Notify| U (via webhook)
    WORK -->|Report Metrics| CW
    
    style SQS fill:#fff,stroke:#333,stroke-width:2px
    style ECS fill:#fff,stroke:#333,stroke-width:2px
    style S3 fill:#fff,stroke:#333,stroke-width:2px
    style DYN fill:#fff,stroke:#333,stroke-width:2px
```

### AWS-Specific Diagram

```mermaid
graph TB
    subgraph Client
        U[User / Client App]
    end
    
    subgraph DNS & CDN
        RT53[Route 53 DNS]
        CF[CloudFront CDN]
    end
    
    subgraph API Layer
        ALB[Application Load Balancer]
        APIGW[API Gateway (REST)]
    end
    
    subgraph Auth & Security
        COG[Cognito User Pool]
        KMS[KMS Key Management]
    end
    
    subgraph Queue Layer
        SQS[SQS Export Queue]
    end
    
    subgraph Compute Layer
        FARGATE[ECS Fargate Service]
        FARGATE -->|process jobs| WORK[Worker Pool]
    end
    
    subgraph Data Layer
        DYN[DynamoDB: Job Metadata]
        S3[S3: Exported Data Chunks]
        XRAY[X-Ray Tracing]
    end
    
    subgraph Observability
        CW[CloudWatch Metrics & Logs]
    end
    
    subgraph Notification
        EB[EventBridge]
        SFN[Step Functions (optional orchestration)]
    end
    
    U -->|HTTPS Request| RT53
    RT53 -->|Latency-based| CF
    CF -->|HTTPS| ALB
    ALB -->|JWT Auth| APIGW
    APIGW -->|Token Validation| COG
    APIGW -->|PutMessage| SQS
    SQS -->|Consume| WORK
    WORK -->|Read Job Metadata| DYN
    WORK -->|Write Data Chunks| S3
    WORK -->|Update Job Status| DYN
    WORK -->|Emit Completion Event| EB
    EB -->|Webhook Callback| Webhook[External Webhook Endpoint]
    EB -->|Notify Admin| CW
    S3 -->|Signed URL| U (via Browser)
    S3 -->|Replication| S3-Replica[Cross-Region Replica]
    KMS -->|Encrypt/Decrypt| S3
    KMS -->|Encrypt/Decrypt| DYN
    
    style SQS fill:#fff,stroke:#333,stroke-width:2px
    style FARGATE fill:#fff,stroke:#333,stroke-width:2px
    style S3 fill:#fff,stroke:#333,stroke-width:2px
    style DYN fill:#fff,stroke:#333,stroke-width:2px
    style ALB fill:#fff,stroke:#333,stroke-width:2px
    style APIGW fill:#fff,stroke:#333,stroke-width:2px
    style COG fill:#fff,stroke:#333,stroke-width:2px
    style KMS fill:#fff,stroke:#333,stroke-width:2px
    style XRAY fill:#fff,stroke:#333,stroke-width:2px
```

### Component Responsibilities
- **API Gateway:** Entry point, request validation, JWT auth, rate limiting, signed URL generation
- **SQS:** Managed message queue, decouples API from processing, buffers spikes, at-least-once delivery
- **ECS Fargate:** Serverless container compute, runs export workers, auto-scales based on SQS depth, pay-per-use
- **DynamoDB:** Job metadata store, strong consistency for status reads, TTL for auto-cleanup
- **S3:** Exported data durability, signed URL generation, multipart upload for large files, versioning
- **EventBridge:** Event routing from workers to webhook endpoints, fan-out to notification services
- **CloudWatch:** Metrics, logs, alarms, dashboards

### Communication Patterns
- **Synchronous (API → SQS → API):** Export creation is synchronous (API returns job ID immediately), processing is async
- **Async (SQS → Worker → DynamoDB → S3):** Background data assembly and storage
- **Event-Driven (Worker → EventBridge → Webhook):** Completion notification

### Technology Choices Rationale
- **ECS Fargate over Lambda:** Export processing may need long-running time (>15 min Lambda limit), Fargate supports arbitrary duration; also better for chunked data processing with local state
- **DynamoDB over RDS:** Key-value access pattern, no joins needed, auto-scaling, on-demand capacity, TTL built-in
- **S3 over traditional object store:** Infinite scalability, 99.999999999% durability, native signed URLs, integration with AWS ecosystem
- **SQS over Kafka/RabbitMQ:** Managed service, no ops overhead, exactly-once processing possible with deduplication, sufficient for <100K req/day

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Create Export Job

1. **User initiates export** via `POST /v1/exports` with userId, format, options
2. **API Gateway validates** request, checks auth, verifies userId matches authenticated user
3. **Create ExportJob entry** in DynamoDB with status=PENDING, progress=0
4. **Push to SQS:** API sends `ProcessExportJob` message with jobId to SQS queue
5. **API returns** jobId and initial status to user

### Processing Workflow: Export Data Assembly

1. **Worker polls SQS** for pending `ProcessExportJob` messages
2. **Fetch user data** from various data stores (RDS, Elasticsearch, etc.) based on userId
3. **Chunk data** into manageable pieces (e.g., 5MB per chunk for S3 upload)
4. **Apply PII filtering** if `includePII=false` per user preference
5. **Format data** according to requested format (CSV/JSON/Parquet)
6. **Write each chunk** to S3 as separate object with key: `exports/{jobId}/chunk-{chunkIndex}.{ext}`
7. **Update DynamoDB** after each chunk: increment progress, store S3 key reference
8. **On completion:** Set status=COMPLETED, set `downloadUrl` generation trigger

### Resumable Download Workflow

1. **User requests download** via `GET /v1/exports/{jobId}/download`
2. **API generates signed URL** using S3's `getObject` with expiration (e.g., 24 hours)
3. **API returns** signed URL to user
4. **User downloads** directly from S3 via signed URL
5. **Partial download support:** User can re-download; S3 handles byte-range requests
6. **If interrupted:** User can resume from same URL within expiration window

### Webhook Notification Workflow

1. **Worker completes export** and updates DynamoDB status=COMPLETED
2. **Worker publishes event** to EventBridge with detail: `{jobId, status, s3Bucket, s3Key}`
3. **EventBridge routes** to configured webhook URL via HTTPS POST
4. **Webhook receiver** acknowledges with 2xx status
5. **Dead-letter handling:** EventBridge retries with exponential backoff (max 5 attempts)
6. **Failed webhook:** Job status shows COMPLETED but notification may be lost; user can re-poll

### Cancellation Workflow

1. **User cancels via** `POST /v1/exports/{jobId}/cancel`
2. **API sets** job status=CANCELLED in DynamoDB
3. **Worker (if polling)** checks status before processing next chunk; if CANCELLED, stops
4. **In-progress chunks** may be partially written to S3; bucket versioning preserves prior state
5. **Cleanup:** Optional S3 partial chunk cleanup after 24h or on admin request

### Concurrency Handling
- **Optimistic locking** via `concurrencyToken` in DynamoDB: worker updates only if token matches
- **SQS visibility timeout:** 10 minutes; if worker crashes, message becomes visible for re-processing
- **DLQ (Dead Letter Queue):** Messages failing >5 retries move to DLQ for manual investigation

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
- **API Gateway:** Auto-scales with request rate; managed service, no capacity planning needed
- **SQS:** Unlimited throughput; standard queue handles 30K+ messages/sec per region
- **ECS Fargate:** Auto-scales based on SQS `ApproximateNumberOfMessages` metric; add/remove capacity automatically
- **DynamoDB:** On-demand mode; scales automatically to any request rate; strong/Eventual consistency configured per read
- **S3:** Infinite scalability; request rate 35K+ GET/POST per second per prefix (sufficient for our load)

### Load Balancing
- **API Gateway** distributes requests across available endpoints
- **ECS Fargate** tasks are distributed across available AZs; internal load balancer optional
- **SQS** distributes messages across consumers; multiple workers can process in parallel

### Fault Tolerance
- **SQS:** Message retention 14 days; if worker crashes, message becomes visible after visibility timeout
- **DynamoDB:** Multi-AZ by default; TTL auto-cleans old jobs; on-demand mode handles spikes
- **S3:** 99.999999999% durability; cross-region replication optional for DR
- **ECS Fargate:** Tasks lost on AZ failure; auto-recovery; multiple tasks provide redundancy

### Availability & Disaster Recovery
- **RTO (Recovery Time Objective):** < 1 hour for service restoration
- **RPO (Recovery Point Objective):** < 1 hour of data loss max (S3 replication)
- **Multi-region:** S3 buckets in multiple regions; DynamoDB global tables for cross-region
- **Backup:** DynamoDB on-demand snapshots; S3 versioning + lifecycle policies
- **Failover:** EventBridge rules can route to secondary webhook endpoint

### Performance Optimization
- **Chunk size:** 5MB per S3 object balances upload parallelism and overhead
- **Batch gets:** DynamoDB batchGetItem for fetching user data in chunks
- **S3 multipart upload:** For large exports (>100MB), use multipart upload API
- **Worker concurrency:** Each worker processes multiple chunks in parallel (controlled by concurrency limit)
- **Pre-signed URL caching:** Cache recently generated download URLs for quick user access

---

## 9. Security & Data Protection

### Authentication
- **JWT/Bearer tokens** issued by Cognito or auth service
- All API endpoints require valid token in `Authorization: Bearer <jwt>` header
- Token validation at API Gateway; userId extracted from token claims

### Authorization
- **Role-Based Access Control (RBAC):**
  - Regular users: Can create exports of their own data, view their own jobs, download their own exports
  - Admin users: Can view all jobs, manage retention, override user data filters
- **Attribute-based checks:** `userId` from token must match `userId` in export request, or admin must have `export-admin` scope

### Data Encryption
- **S3:** SSE-S3 (AES-256 S3-managed) or SSE-KMS for exported chunks
- **In transit:** TLS 1.2+ for all API/SQS/S3 communications
- **At rest:** DynamoDB encryption at rest (KMS); S3 SSE-KMS or SSE-S3

### PII / Sensitive Data
- **User-controlled PII filtering:** `includePII` flag in export request
- When `includePII=false`: Mask or exclude fields like email, phone, address, SSN from export
- **Data minimization:** Only export data explicitly requested; exclude system logs, internal metrics
- **PII redaction:** Post-process export to remove fields marked as sensitive in user profile

### Abuse Prevention
- **Rate limiting:** 5 export requests/minute per user (API Gateway throttling)
- **Concurrency limits:** Max 3 concurrent exports per user (DynamoDB condition expression)
- **Quota enforcement:** Monthly export limit per user configurable by admin
- **Cost guard:** Export data size limits; oversized exports require admin approval

### Audit Logging
- **CloudTrail:** All S3 bucket accesses, DynamoDB operations, SQS sends logged
- **Custom audit table:** Export job lifecycle events (create, start, complete, cancel, webhook delivered)
- **Immutable logs:** CloudTrail event history cannot be modified; S3 bucket with MFA delete enabled

---

## 10. Observability & Operations

### Metrics (CloudWatch)
| Metric | Description | Dimensions |
|---|---|---|
| `ExportJobsCreated` | Total export job creations | UserId, Format |
| `ExportJobsCompleted` | Jobs that reached COMPLETED status | UserId, Format |
| `ExportJobsFailed` | Jobs that failed | UserId, ErrorType |
| `ExportJobsCancelled` | Jobs cancelled by user | UserId |
| `ExportChunksProcessed` | Number of data chunks processed | JobId, ChunkIndex |
| `ExportDownloadURLsGenerated` | Signed URLs generated | JobId |
| `SQSMessageDepth` | Approximate messages in queue | QueueName |
| `WorkerProcessingTime` | Time from SQS receive to completion | WorkerId |
| `WebhookDeliveryAttempts` | Number of webhook delivery tries | WebhookUrl, Status |

### Key Alarms
- `SQSDepthHigh`: > 50K messages in queue (sustained 5 min) → scale workers
- `WorkerErrorRate`: > 5% failures → investigate data source issues
- `ExportCompletionTimeP99`: > 48h → investigate large user data issues
- `WebhookFailureRate`: > 2% → alert on notification system issues

### Logging
- **Structured JSON logs** from API Gateway, ECS workers, DynamoDB
- **Correlation ID:** `jobId` propagated across all logs for a given export
- **Log groups:** `/aws/ecs/export-service`, `/aws/api-gateway/export-api`, `/aws/dynamodb/export-jobs`
- **Key log fields:** jobId, userId, chunkIndex, status, errorMessage, s3Key, duration

### Distributed Tracing
- **X-Ray enabled** on API Gateway and ECS service
- **Trace IDs** generated at API entry, propagated to SQS message attributes, to workers, to DynamoDB/S3 operations
- **Visualization:** End-to-end request flow from user initiation to data completion

### Alerting
- **PagerDuty/Slack alerts** for: sustained queue depth > 100K, worker crash rate > 10%, webhook delivery failure > 5%, DynamoDB throttling events

### Operational Recovery
- **Runbook:** Steps to manually trigger export for a specific user, cancel stuck jobs, clean up S3 partial objects
- **Incident response:** If SQS stuck, reset visibility timeout; if workers down, restart ECS service; if DynamoDB throttled, increase on-demand capacity or add GSI
- **Disaster recovery:** Failover to secondary region using DynamoDB Global Tables + S3 cross-region replication

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|---|---|---|
| **S3 + DynamoDB over RDS + EBS** | S3 offers infinite scalability, lower cost per GB, native signed URLs; DynamoDB offers TTL and on-demand scaling vs RDS provisioning | RDS with blob storage is simpler for small scale but doesn't scale to 100K+ daily exports cost-effectively |
| **ECS Fargate over Lambda** | Fargate supports arbitrary duration workers needed for large exports; Lambda 15-min limit too restrictive; Fargate better for chunked processing with local state | Lambda + Step Functions would work for simpler workflows but costs more at scale and has duration limits |
| **SQS over Kafka** | SQS is managed, no ops overhead, sufficient for 100K/day; Kafka needed for >1M/day with complex ordering | Kafka provides stronger ordering and exactly-once semantics but adds significant ops complexity for our scale |
| **Chunked S3 uploads over single large object** | Resumable downloads, parallel processing, better fault isolation; single object > 5GB requires multipart anyway | Single large S3 object simplifies code but makes resumable downloads and partial failures harder |
| **DynamoDB over PostgreSQL** | DynamoDB on-demand auto-scales, no schema management, TTL for auto-cleanup; PostgreSQL requires provisioning, migrations, backups | PostgreSQL with proper indexing is viable for <10K exports/day but operational overhead increases at scale |

### Alternatives Considered
- **Pull-based model (user polls API):** Simpler implementation, but worse UX; push via webhook/polling is standard
- **Single-format only (CSV):** Reduces complexity but limits usability; supporting multiple formats adds modest overhead
- **Immediate export (sync processing):** User waits for completion; not suitable for large data volumes (>100MB)
- **No PII filtering:** Simpler implementation but fails GDPR/CCPA compliance requirements; user-controlled flag adds flexibility

### Bottlenecks & Limitations
- **Large user data exports (>10GB):** May take >24h; consider dividing into multiple exports or prioritizing critical data
- **Webhook delivery failures:** Receiver server may be down; DLQ and re-polling mitigate this
- **Concurrent exports per user:** Limit of 3 prevents resource exhaustion; power users may request more
- **Cross-region data transfer:** Export data may reside in one region; users in other regions experience higher download latency

### Future Improvements
- **Incremental exports:** Support for exporting only changed data since last export (delta exports)
- **Geo-partitioning:** S3 buckets in user's region for lower download latency
- **Format auto-detection:** Infer optimal format based on data type (JSON for nested, CSV for tabular)
- **Export analytics:** Dashboard showing export patterns, popular formats, storage costs per user
- **AI-assisted data summary:** Generate summary statistics from exported data for user insights

---

## Optional Deep Dives

### Multi-tenancy
- Each user's data is isolated via `userId` in DynamoDB PK and S3 key prefix
- No cross-user data leakage possible due to authz checks
- Admin can query across tenants via GSI for compliance/debugging

### Cost Optimization
- **S3 Intelligent-Tiering:** Automatically moves infrequently accessed export chunks to lower-cost storage
- **DynamoDB on-demand:** Pay-per-request; no wasted capacity during low-export periods
- **Worker concurrency limits:** Control costs by limiting parallel processing per user
- **Job cleanup TTL:** Automatic DynamoDB/S3 cleanup prevents unbounded growth

### Geo-distribution
- **S3 Cross-Region Replication:** Export data replicated to EU/APAC regions for local downloads
- **Route 53 latency-based routing:** Users directed to nearest region for download URL
- **DynamoDB Global Tables:** Cross-region job metadata for globally distributed users

---

## Interview Summary

### Core Architectural Decisions
1. **S3 + DynamoDB + SQS + ECS Fargate** stack: Each component chosen for its scalability model matching the access pattern (object storage for data, key-value metadata, message queue for decoupling, serverless compute for workers)
2. **Chunked, resumable exports:** Breaking large user data into 5MB S3 objects enables parallel processing, fault isolation, and resumable downloads — critical for GDPR-scale user data exports
3. **Two-phase API design:** Immediate job creation with async processing via SQS; user polls or receives webhook for completion — balances latency expectations with processing time

### Biggest Technical Challenges
- **PII filtering at scale:** Ensuring sensitive data is properly masked or excluded without manual review; requires coordination with data catalog and user preference service
- **Resumable download reliability:** Handling interrupted downloads, partial S3 objects, and re-generation of signed URLs while maintaining data integrity
- **Webhook reliability:** Ensuring notification delivery despite receiver downtime; DLQ + retry with exponential backoff pattern

### Key Trade-offs
- **Cost vs simplicity:** DynamoDB on-demand is more expensive at very high scale but eliminates capacity management; provisioned mode requires capacity forecasting
- **Real-time vs batch:** True real-time export is impossible for large datasets; the 24h SLA balances user expectations with engineering reality
- **Feature completeness vs scope:** Supporting CSV, JSON, and Parquet formats adds value but increases worker complexity; starting with CSV+JSON is a reasonable MVP

### Potential Follow-up Questions
- How would you handle a user with 100GB+ of data to export?
- What happens if a user's data changes while an export is in progress?
- How do you ensure the export is truly complete and includes all user data?
- Can you explain the cost difference between on-demand and provisioned DynamoDB at 1M exports/day?
- How would you modify this design for real-time data export requirements?