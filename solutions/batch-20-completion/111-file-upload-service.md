# Design a File Upload Service

## 1. Problem Understanding

**Problem Statement:**
Design a scalable, reliable file upload service that handles large files (up to 50 GB), supports resumable uploads, provides direct-to-object-storage uploads via pre-signed URLs, validates file integrity, scans for malware, and integrates with downstream processing pipelines (transcoding, indexing, CDN distribution).

**Clarifying Questions:**
- What is the maximum file size? (Assume 50 GB based on industry standards)
- Must support multipart/chunked uploads for resumability?
- Are pre-signed URLs required for direct client-to-storage uploads?
- What file types are allowed? (Images, videos, documents, archives)
- Is malware scanning required before files become available?
- Must support upload progress tracking and pause/resume?
- What are the durability and availability requirements?
- Is there a need for deduplication across uploads?

**Scope & Assumptions:**
- **In scope:** Chunked/multipart upload, pre-signed URL generation, upload session management, integrity verification (checksums), malware scanning, completion/finalization, abort/cleanup, progress tracking, retry logic.
- **Out of scope:** File download service, sync across devices, sharing/permissions, versioning, search/indexing, media transcoding (handled by downstream pipeline), user authentication (assumed handled by API Gateway).

**Actors / User Roles:**
- **Client applications:** Web, mobile, desktop apps initiating uploads.
- **Upload service:** Orchestrates upload sessions, generates pre-signed URLs, validates completion.
- **Object storage (S3):** Stores file chunks and final assembled objects.
- **Malware scanner:** Async worker that scans uploaded files.
- **Downstream consumers:** Transcoding, indexing, CDN invalidation services.

---

## 2. Requirements

### Functional Requirements (FR)
- **FR-1:** Initiate upload session — returns upload ID, chunk size, and pre-signed URLs for each chunk.
- **FR-2:** Upload chunks directly to object storage via pre-signed URLs (client → S3).
- **FR-3:** Support resumable uploads — client can retry failed chunks, pause and resume.
- **FR-4:** Validate chunk integrity via client-computed checksums (SHA-256).
- **FR-5:** Complete upload — assemble chunks, verify full file checksum, trigger malware scan.
- **FR-6:** Abort upload — clean up partial chunks and session metadata.
- **FR-7:** Track upload progress — return uploaded bytes, remaining bytes, status.
- **FR-8:** Malware scanning — async scan after completion; quarantine or reject infected files.
- **FR-9:** Deduplication — skip upload of chunks already stored (content-addressable).
- **FR-10:** Notify downstream systems (event-driven) on successful upload completion.

### Non-Functional Requirements (NFR)
- **NFR-1:** **Durability:** 99.999999999% (11 nines) — never lose uploaded data.
- **NFR-2:** **Availability:** 99.95% for upload initiation and completion APIs.
- **NFR-3:** **Upload throughput:** Support 10,000 concurrent uploads; 1 GB/s aggregate ingress.
- **NFR-4:** **Latency:** Upload initiation < 200 ms; chunk upload direct to S3 (network-bound).
- **NFR-5:** **Scalability:** Horizontal scaling to 100K concurrent uploads; auto-scale workers.
- **NFR-6:** **Cost efficiency:** Minimize storage via deduplication; use lifecycle policies for partial uploads.
- **NFR-7:** **Security:** Pre-signed URLs expire in 15 minutes; server-side encryption; malware scanning mandatory.

### Out of Scope
- User authentication/authorization (handled by API Gateway).
- File download, sharing, sync, versioning.
- Media transcoding, thumbnail generation (downstream pipeline).
- Per-file encryption key management (optional client-side encryption).

---

## 3. Capacity Estimation

### Traffic Estimation
- **DAU (uploading users):** 10 million daily active uploaders
- **Concurrent uploads (peak):** 50,000
- **Uploads per day:** 50 million
- **Average file size:** 100 MB (heavily skewed: many small, few very large)
- **Max file size:** 50 GB

### Storage Estimation
- **Daily ingress:** 50M uploads × 100 MB = 5 TB/day
- **Monthly ingress:** 150 TB/month
- **Annual ingress:** 1.8 PB/year
- **With deduplication (estimated 20% reduction for user content):** ~1.4 PB/year unique
- **Partial uploads (abandoned):** ~10% of initiated uploads; cleaned up after 7 days via lifecycle policy.

### Bandwidth Estimation
- **Peak ingress bandwidth:** 50,000 concurrent × 20 MB/s avg = 1 TB/s (theoretical max; S3 handles this)
- **Realistic sustained:** 100 GB/s aggregate (S3 scales automatically)
- **Egress (for malware scan, downstream):** ~2× ingress = 200 GB/s peak

### Chunking Parameters
- **Chunk size:** 8 MB (balance between parallelism and overhead; S3 multipart min 5 MB)
- **Max parts per upload:** 10,000 (S3 limit) → supports up to 80 GB files
- **Chunks per 100 MB file:** 13 chunks
- **Chunks per 50 GB file:** 6,250 chunks

### Read / Write Ratio
- **Write-heavy:** Upload initiation, chunk uploads, completion are all writes.
- **Read operations:** Progress checks, status queries, pre-signed URL generation.
- **Estimated ratio:** 10 writes : 1 read (during active upload)

### Key Observations
- **Client → S3 direct upload** eliminates application server bandwidth bottleneck.
- **Pre-signed URL generation** is the only synchronous API call per chunk; must be fast (< 50 ms).
- **Malware scanning** is async and can be a bottleneck; needs horizontal scaling.
- **Deduplication** via content hashing reduces storage but requires hash lookup before upload.
- **S3 multipart upload** handles chunk assembly; we only track metadata.

---

## 4. API Design

### Core API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/uploads` | Initiate upload session — returns upload ID, chunk size, pre-signed URLs |
| `PUT` | `{pre_signed_url}` | Upload chunk directly to S3 (client → S3) |
| `POST` | `/api/v1/uploads/{upload_id}/complete` | Complete upload — verify checksums, trigger malware scan |
| `POST` | `/api/v1/uploads/{upload_id}/abort` | Abort upload — clean up partial chunks and session |
| `GET` | `/api/v1/uploads/{upload_id}` | Get upload status — progress, uploaded chunks, remaining |
| `POST` | `/api/v1/uploads/{upload_id}/presign` | Get additional pre-signed URLs (for resume/large files) |

### Request / Response Examples

**Initiate Upload:**
```json
POST /api/v1/uploads
{
  "filename": "video.mp4",
  "size": 157286400,  // 150 MB
  "content_type": "video/mp4",
  "checksum": "sha256:a3f5...",  // Full file SHA-256 (optional, for dedup)
  "metadata": {
    "source": "web",
    "user_id": "user_123"
  }
}
```
**Response:**
```json
{
  "upload_id": "upload_01H8xYZ...",
  "chunk_size": 8388608,  // 8 MB
  "total_chunks": 19,
  "pre_signed_urls": [
    {
      "chunk_index": 0,
      "url": "https://bucket.s3.amazonaws.com/...?signature=...",
      "expires_at": "2026-12-06T10:30:00Z"
    },
    ...
  ],
  "deduplicated_chunks": [2, 5],  // Indices of chunks already stored
  "status": "initiated"
}
```

**Complete Upload:**
```json
POST /api/v1/uploads/upload_01H8xYZ.../complete
{
  "chunk_checksums": [
    "sha256:abc123...",
    "sha256:def456...",
    ...
  ]
}
```
**Response:**
```json
{
  "upload_id": "upload_01H8xYZ...",
  "file_id": "file_01H8xYZ...",
  "status": "scanning",  // or "completed", "quarantined"
  "size": 157286400,
  "checksum": "sha256:a3f5...",
  "location": "s3://bucket/files/file_01H8xYZ...",
  "created_at": "2026-12-06T10:15:00Z"
}
```

**Get Upload Status:**
```json
GET /api/v1/uploads/upload_01H8xYZ...
```
**Response:**
```json
{
  "upload_id": "upload_01H8xYZ...",
  "status": "uploading",  // initiated, uploading, completing, scanning, completed, failed, aborted
  "progress": {
    "total_chunks": 19,
    "uploaded_chunks": 12,
    "uploaded_bytes": 100663296,
    "total_bytes": 157286400,
    "percent": 63.2
  },
  "chunk_status": [
    {"index": 0, "status": "uploaded", "checksum": "sha256:abc..."},
    {"index": 1, "status": "uploaded", "checksum": "sha256:def..."},
    {"index": 2, "status": "deduplicated", "checksum": "sha256:ghi..."},
    {"index": 3, "status": "pending", "checksum": null}
  ]
}
```

### Authentication / Authorization
- **JWT** bearer token validated at API Gateway.
- **Upload ownership:** Upload session tied to user ID; only owner can complete/abort/query.
- **Pre-signed URLs:** Include user ID in S3 object key prefix for isolation; URLs expire in 15 minutes.

### Idempotency
- **Initiate upload:** Idempotent via client-provided `idempotency_key` (max 24h TTL).
- **Chunk upload:** Idempotent by nature — same chunk index + same content → same S3 object.
- **Complete upload:** Idempotent — re-completing with same checksums returns same file_id.
- **Abort upload:** Idempotent — multiple aborts safe.

### Error Handling
| Error Code | Meaning | Retryable? |
|---|---|---|
| 400 | Bad request (invalid size, type, checksum) | No |
| 401 | Unauthorized (invalid/missing JWT) | No |
| 403 | Forbidden (quota exceeded, type not allowed) | No |
| 404 | Upload session not found | No |
| 409 | Conflict (upload already completed/aborted) | No |
| 413 | Payload too large (file > 50 GB) | No |
| 422 | Checksum mismatch (chunk corrupted) | Yes (re-upload chunk) |
| 423 | Locked (malware scan in progress) | Yes (poll) |
| 500 | Internal error (transient) | Yes |
| 503 | Service unavailable (S3, DB down) | Yes |

---

## 5. Data Model & Database Design

### Core Entities

| Entity | Fields | Storage |
|--------|--------|---------|
| **UploadSession** | uploadId, userId, filename, contentType, totalSize, chunkSize, totalChunks, status, createdAt, updatedAt, expiresAt, fileId (on completion) | DynamoDB |
| **ChunkMetadata** | uploadId, chunkIndex, checksum, size, s3Key, status, uploadedAt | DynamoDB |
| **FileRecord** | fileId, uploadId, userId, filename, contentType, size, checksum, s3Location, status, createdAt, scannedAt, scanResult | PostgreSQL |
| **MalwareScanJob** | scanId, fileId, status, result, engineVersion, startedAt, completedAt, details | DynamoDB |
| **DeduplicationIndex** | contentHash (SHA-256), s3Key, referenceCount, firstSeenAt, lastAccessedAt | DynamoDB |

### Database Selection Rationale

| Store | Purpose | Why |
|---|---|---|
| **DynamoDB** | Upload sessions, chunk metadata, deduplication index, malware scan jobs | Single-digit ms latency at any scale; on-demand capacity; TTL for auto-cleanup of abandoned uploads; composite keys for efficient queries. |
| **PostgreSQL** | File records (completed files) | ACID for file metadata; rich queries for admin/dashboard; foreign keys to users; mature tooling. |
| **S3** | Chunk storage (during upload) and final file storage | Unlimited scalability; 11 nines durability; multipart upload API; pre-signed URLs; event notifications; lifecycle policies. |
| **Redis** | Upload progress caching, rate limiting counters, active upload tracking | Sub-ms reads for progress polling; TTL for auto-expiry; pub/sub for real-time progress updates. |
| **Kafka** | Event streaming for upload completion, malware scan results, downstream triggers | Durable log; fan-out to multiple consumers; exactly-once semantics; decouples services. |

### Schema Design (DynamoDB - Upload Sessions Table)

| Partition Key | Sort Key | Attributes |
|---|---|---|
| `UPLOAD#` + uploadId | `META` | userId, filename, contentType, totalSize, chunkSize, totalChunks, status, createdAt, updatedAt, expiresAt, fileId |

**Example item:**
- PK: `UPLOAD#upload_01H8xYZ...`
- SK: `META`
- userId: `user_123`
- filename: `video.mp4`
- contentType: `video/mp4`
- totalSize: 157286400
- chunkSize: 8388608
- totalChunks: 19
- status: `uploading`
- createdAt: `2026-12-06T10:15:00Z`
- expiresAt: `2026-12-07T10:15:00Z` (24h TTL)

### Schema Design (DynamoDB - Chunk Metadata Table)

| Partition Key | Sort Key | Attributes |
|---|---|---|
| `UPLOAD#` + uploadId | `CHUNK#` + chunkIndex | checksum, size, s3Key, status, uploadedAt |

**Example item:**
- PK: `UPLOAD#upload_01H8xYZ...`
- SK: `CHUNK#0`
- checksum: `sha256:abc123...`
- size: 8388608
- s3Key: `uploads/upload_01H8xYZ.../chunks/0`
- status: `uploaded`
- uploadedAt: `2026-12-06T10:15:30Z`

### Schema Design (DynamoDB - Deduplication Index)

| Partition Key | Sort Key | Attributes |
|---|---|---|
| `HASH#` + contentHash | — | s3Key, referenceCount, firstSeenAt, lastAccessedAt |

**Example item:**
- PK: `HASH#sha256:a3f5b2c8...`
- s3Key: `chunks/sha256/a/3/f/a3f5b2c8...`
- referenceCount: 42
- firstSeenAt: `2026-01-15T10:30:00Z`
- lastAccessedAt: `2026-12-06T10:15:00Z`

### Schema Design (PostgreSQL - File Records)

```sql
CREATE TABLE files (
    file_id UUID PRIMARY KEY,
    upload_id UUID NOT NULL UNIQUE,
    user_id UUID NOT NULL,
    filename TEXT NOT NULL,
    content_type TEXT NOT NULL,
    size BIGINT NOT NULL,
    checksum CHAR(64) NOT NULL,  -- SHA-256
    s3_location TEXT NOT NULL,   -- s3://bucket/files/file_id
    status TEXT NOT NULL DEFAULT 'scanning',  -- scanning, completed, quarantined, failed
    scan_result TEXT,            -- clean, infected:trojan.xxx, error
    created_at TIMESTAMP NOT NULL DEFAULT now(),
    scanned_at TIMESTAMP,
    completed_at TIMESTAMP
);

CREATE INDEX idx_files_user ON files(user_id);
CREATE INDEX idx_files_status ON files(status);
CREATE INDEX idx_files_checksum ON files(checksum);
CREATE INDEX idx_files_created ON files(created_at DESC);
```

### Indexing Strategy
- **DynamoDB:** GSI on `userId` + `status` for listing user's uploads; GSI on `expiresAt` for TTL cleanup of abandoned uploads.
- **PostgreSQL:** B-tree on `user_id`, `status`, `checksum`; BRIN on `created_at` for time-range queries.
- **Deduplication Index:** Primary key is content hash — O(1) lookup.

### Partitioning / Sharding
- **DynamoDB:** Partition key = `uploadId` (high cardinality, uniform distribution). For user queries, GSI on `userId`.
- **PostgreSQL:** Partition `files` table by `created_at` (monthly partitions). Archive partitions older than 1 year to cold storage.
- **S3:** Object key prefix = `uploads/{uploadId}/` for partial uploads; `files/{fileId}` for completed files.

### Data Lifecycle
- **Upload sessions:** TTL 24 hours (configurable). Abandoned sessions auto-deleted via DynamoDB TTL.
- **Partial chunks:** S3 lifecycle rule — delete objects under `uploads/` prefix after 7 days.
- **Completed files:** Permanent retention unless user deletes. S3 versioning enabled.
- **Deduplication index:** Decrement `referenceCount` on file delete; delete index entry when count reaches 0.
- **Malware scan jobs:** Retain 30 days for audit; then archive to S3.

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    style Client fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style Core fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style Storage fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style Async fill:#fff3e0,stroke:#ef6c00,stroke-width:2px

    subgraph Client["Client Applications"]
        C1[Web App]
        C2[Mobile App]
        C3[Desktop App]
    end

    subgraph Core["Core Upload Service"]
        LB[Load Balancer]
        GW[API Gateway]
        US[Upload Service]
        PS[Pre-sign Service]
        MS[Metadata Service]
    end

    subgraph Storage["Storage Layer"]
        S3[(Object Storage)]
        DDB[(DynamoDB)]
        PG[(PostgreSQL)]
        RC[(Redis Cache)]
        DEDUP[(Dedup Index)]
    end

    subgraph Async["Async Processing"]
        KF[Message Queue]
        SCAN[Malware Scanner]
        DS[Downstream Pipeline]
    end

    C1 -->|HTTPS| LB
    C2 -->|HTTPS| LB
    C3 -->|HTTPS| LB

    LB --> GW
    GW --> US
    GW --> PS
    GW --> MS

    US -->|session mgmt| DDB
    US -->|chunk metadata| DDB
    US -->|dedup lookup| DEDUP
    US -->|progress cache| RC
    US -->|publish events| KF

    PS -->|generate URLs| S3
    PS -->|cache URLs| RC

    MS -->|file records| PG
    MS -->|cache| RC

    C1 -.->|Direct chunk upload| S3
    C2 -.->|Direct chunk upload| S3
    C3 -.->|Direct chunk upload| S3

    S3 -->|multipart complete| US
    S3 -->|events| KF

    KF --> SCAN
    KF --> DS

    SCAN -->|update status| MS
    SCAN -->|quarantine| S3

    DS -->|transcode, index, CDN| S3
```

### AWS-Specific Architecture Diagram

```mermaid
graph TB
    style Client fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style Edge fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style Compute fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style Data fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style Async fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style Obs fill:#e0e0e0,stroke:#424242,stroke-width:2px

    subgraph Client["Client Applications"]
        C1[Web / Mobile / Desktop]
    end

    subgraph Edge["Edge & Ingress"]
        RT53[Route 53]
        CF[CloudFront]
        WAF[AWS WAF]
        ALB[Application Load Balancer]
        APIGW[API Gateway REST/HTTP]
    end

    subgraph Compute["Compute Layer"]
        LAMBDA_UP[Lambda: Upload Service]
        LAMBDA_PS[Lambda: Pre-sign Service]
        LAMBDA_MS[Lambda: Metadata Service]
        LAMBDA_SCAN[Lambda: Malware Scanner]
        SFN[Step Functions: Upload Completion]
        ECS_FARGATE[ECS Fargate: Downstream Workers]
    end

    subgraph Data["Data Layer"]
        S3_UPLOADS[S3: uploads/ bucket]
        S3_FILES[S3: files/ bucket]
        S3_QUARANTINE[S3: quarantine/ bucket]
        DDB_SESS[DynamoDB: Upload Sessions]
        DDB_CHUNKS[DynamoDB: Chunk Metadata]
        DDB_DEDUP[DynamoDB: Dedup Index]
        DDB_SCAN[DynamoDB: Scan Jobs]
        RDS[RDS PostgreSQL: File Records]
        ELASTICACHE[ElastiCache Redis: Progress Cache]
        OPENSEARCH[OpenSearch: File Search]
    end

    subgraph Async["Event & Messaging"]
        EVENTBRIDGE[EventBridge]
        SQS_SCAN[SQS: Malware Scan Queue]
        SQS_DOWN[SQS: Downstream Queue]
        SNS[SNS: Notifications]
        KINESIS[Kinesis: Analytics Stream]
    end

    subgraph Obs["Observability"]
        CW[CloudWatch Metrics/Logs]
        XRAY[X-Ray Tracing]
        S3_LOGS[S3 Access Logs]
    end

    C1 -->|DNS| RT53
    RT53 --> CF
    CF --> WAF
    WAF --> ALB
    ALB --> APIGW

    APIGW --> LAMBDA_UP
    APIGW --> LAMBDA_PS
    APIGW --> LAMBDA_MS

    LAMBDA_UP -->|session CRUD| DDB_SESS
    LAMBDA_UP -->|chunk metadata| DDB_CHUNKS
    LAMBDA_UP -->|dedup check| DDB_DEDUP
    LAMBDA_UP -->|progress cache| ELASTICACHE
    LAMBDA_UP -->|publish event| EVENTBRIDGE

    LAMBDA_PS -->|generate presigned| S3_UPLOADS
    LAMBDA_PS -->|cache URLs| ELASTICACHE

    LAMBDA_MS -->|file records| RDS
    LAMBDA_MS -->|search index| OPENSEARCH

    C1 -.->|Direct PUT chunk| S3_UPLOADS
    S3_UPLOADS -->|multipart complete| LAMBDA_UP
    S3_UPLOADS -->|ObjectCreated event| EVENTBRIDGE

    EVENTBRIDGE -->|upload.completed| SFN
    EVENTBRIDGE -->|upload.completed| SQS_SCAN
    EVENTBRIDGE -->|upload.completed| SQS_DOWN
    EVENTBRIDGE -->|analytics| KINESIS

    SFN -->|orchestrate| LAMBDA_UP
    SFN -->|verify checksums| LAMBDA_UP
    SFN -->|assemble file| LAMBDA_UP
    SFN -->|move to files/| S3_FILES

    SQS_SCAN --> LAMBDA_SCAN
    LAMBDA_SCAN -->|scan result| DDB_SCAN
    LAMBDA_SCAN -->|update status| LAMBDA_MS
    LAMBDA_SCAN -->|quarantine| S3_QUARANTINE
    LAMBDA_SCAN -->|clean| S3_FILES

    SQS_DOWN --> ECS_FARGATE
    ECS_FARGATE -->|transcode| S3_FILES
    ECS_FARGATE -->|thumbnails| S3_FILES
    ECS_FARGATE -->|index| OPENSEARCH
    ECS_FARGATE -->|CDN invalidate| CF

    SNS -->|email/push| C1

    CW -->|metrics| LAMBDA_UP
    CW -->|metrics| LAMBDA_PS
    CW -->|metrics| LAMBDA_MS
    XRAY -->|traces| APIGW
    S3_LOGS -->|audit| CW
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| **API Gateway** | TLS termination, JWT auth, rate limiting, request validation, routing, request/response transformation. |
| **Upload Service (Lambda)** | Create/manage upload sessions; track chunk status; handle complete/abort; verify checksums; publish events. |
| **Pre-sign Service (Lambda)** | Generate S3 pre-signed URLs for chunk upload; validate chunk index bounds; enforce expiration (15 min). |
| **Metadata Service (Lambda)** | CRUD for completed file records; search integration; user file listing; permissions (if needed). |
| **S3 (uploads/ bucket)** | Temporary chunk storage during multipart upload; lifecycle policy deletes after 7 days. |
| **S3 (files/ bucket)** | Final assembled file storage; versioning enabled; encryption (SSE-KMS); event notifications. |
| **S3 (quarantine/ bucket)** | Infected files moved here; restricted access; auto-delete after 30 days. |
| **DynamoDB (Sessions)** | Upload session state; TTL for auto-cleanup; high-throughput writes for chunk status updates. |
| **DynamoDB (Chunks)** | Per-chunk metadata (checksum, S3 key, status); queried by uploadId for progress. |
| **DynamoDB (Dedup Index)** | Content hash → S3 key mapping; reference counting for garbage collection. |
| **DynamoDB (Scan Jobs)** | Malware scan job tracking; status, result, engine version. |
| **RDS PostgreSQL** | Completed file records; ACID transactions; admin queries; foreign keys to users. |
| **ElastiCache Redis** | Upload progress caching (sub-ms reads for polling); rate limit counters; pub/sub for real-time updates. |
| **EventBridge** | Event bus for upload.completed, upload.aborted, scan.completed; fan-out to multiple targets. |
| **Step Functions** | Orchestrate upload completion: verify all chunks → compute file checksum → assemble via S3 multipart complete → move to files/ → trigger scan. |
| **Malware Scanner (Lambda)** | Download file from S3; scan with ClamAV/engine; update status; quarantine or release. |
| **Downstream Workers (ECS Fargate)** | Transcoding, thumbnail generation, indexing, CDN invalidation; triggered via SQS. |
| **CloudWatch / X-Ray** | Metrics, logs, alarms, distributed tracing. |

### Communication Patterns

- **Synchronous (HTTPS):** Client → API Gateway → Lambda (initiate, complete, abort, status, presign). Target < 200 ms p99.
- **Direct Client → S3:** Chunk upload via pre-signed PUT. Bypasses compute layer entirely. Network-bound.
- **Asynchronous (EventBridge → SQS/Lambda):** Upload completion triggers malware scan, downstream processing. Decouples latency-critical path from heavy processing.
- **S3 Event Notifications:** ObjectCreated events for chunk uploads (optional, for real-time progress).
- **Redis Pub/Sub:** Real-time progress updates to clients (optional; fallback to polling).

### Request / Data Flow: Initiate Upload

```mermaid
flowchart LR
    A[Client: POST /uploads] --> B[API Gateway]
    B --> C[Upload Service Lambda]
    C --> D[DynamoDB: Create session]
    C --> E[Dedup Index: Check full file hash]
    E -->|existing chunks| F[Return dedup list]
    C --> G[Pre-sign Service Lambda]
    G --> H[S3: Generate presigned URLs]
    H -->|URLs| G
    G -->|URLs| C
    C -->|session + URLs| B
    B -->|Response| A
```

### Request / Data Flow: Chunk Upload (Client → S3 Direct)

```mermaid
flowchart LR
    A[Client: PUT chunk to presigned URL] --> B[S3 uploads/ bucket]
    B -->|ObjectCreated| C[EventBridge]
    C --> D[Upload Service Lambda]
    D -->|Update chunk status| E[DynamoDB Chunks]
    D -->|Update progress| F[Redis Cache]
    F -.->|Pub/Sub| G[Client: Progress update]
```

### Request / Data Flow: Complete Upload

```mermaid
flowchart LR
    A[Client: POST /uploads/{id}/complete] --> B[API Gateway]
    B --> C[Upload Service Lambda]
    C --> D[DynamoDB: Verify all chunks uploaded]
    D -->|All present| E[Step Functions: Completion Workflow]
    E --> F[Lambda: Verify chunk checksums]
    F --> G[Lambda: S3 Multipart Complete]
    G --> H[S3: Assemble file in files/ bucket]
    H --> I[Lambda: Compute file checksum]
    I --> J[Lambda: Create FileRecord in RDS]
    J --> K[EventBridge: upload.completed]
    K --> L[SQS: Malware Scan Queue]
    K --> M[SQS: Downstream Queue]
    L --> N[Malware Scanner Lambda]
    M --> O[Downstream Workers]
```

---

## 7. Deep Dives & Critical Workflows

### Core Workflow Deep Dive: Resumable Multipart Upload

**1. Initiation Phase:**
- Client sends file metadata (name, size, type, optional full-file checksum).
- Upload Service creates session in DynamoDB with `status=initiated`, TTL=24h.
- If full-file checksum provided, check Deduplication Index:
  - If exact match exists → return existing `file_id`, skip upload entirely (instant complete).
  - If partial chunk matches exist → return list of deduplicated chunk indices.
- Pre-sign Service generates pre-signed PUT URLs for each non-deduplicated chunk.
  - URL format: `https://bucket.s3.region.amazonaws.com/uploads/{uploadId}/chunks/{chunkIndex}?X-Amz-Signature=...`
  - Expiration: 15 minutes (configurable).
  - Headers enforced: `Content-Length`, `Content-MD5` (optional), `x-amz-server-side-encryption: aws:kms`.
- Response includes `upload_id`, `chunk_size`, `total_chunks`, `pre_signed_urls[]`, `deduplicated_chunks[]`.

**2. Upload Phase (Client → S3 Direct):**
- Client uploads chunks in parallel (recommended: 4-8 concurrent).
- For each chunk:
  - Client computes SHA-256 hash of chunk content.
  - Client PUTs chunk to pre-signed URL with `Content-MD5` header (S3 validates).
  - S3 stores object at `uploads/{uploadId}/chunks/{chunkIndex}`.
  - S3 emits `ObjectCreated` event → EventBridge → Upload Service Lambda.
  - Upload Service updates chunk status in DynamoDB (`uploaded`, with checksum).
  - Upload Service updates progress in Redis (atomic increment).
  - Optional: Redis pub/sub notifies client of progress.
- Client handles retries: On network error, retry same chunk (idempotent).
- Client can pause: Stop uploading; resume later by requesting new pre-signed URLs via `/presign` endpoint.

**3. Completion Phase:**
- Client calls `POST /uploads/{uploadId}/complete` with array of chunk checksums (in order).
- Upload Service verifies:
  - All non-deduplicated chunks marked `uploaded` in DynamoDB.
  - Provided checksums match stored chunk checksums.
  - Total size matches declared size.
- Step Functions workflow starts:
  1. **VerifyChunks:** Lambda reads all chunk metadata, validates checksums match.
  2. **AssembleFile:** Lambda calls S3 `CompleteMultipartUpload` (or copies chunks to new object in `files/` bucket).
  3. **ComputeFileChecksum:** Lambda streams assembled file, computes SHA-256, verifies against client-provided full-file checksum (if provided).
  4. **CreateFileRecord:** Lambda inserts record in PostgreSQL with `status=scanning`.
  5. **PublishEvent:** EventBridge emits `upload.completed` with `file_id`, `s3_location`, `checksum`.
- Response returns `file_id`, `status=scanning`, `location`.

**4. Malware Scanning Phase (Async):**
- SQS queue receives `upload.completed` event.
- Malware Scanner Lambda (concurrency limited, e.g., 100 concurrent):
  - Downloads file from S3 `files/` bucket to `/tmp` (max 10 GB in Lambda, else use ECS Fargate).
  - Runs ClamAV or commercial engine (e.g., Sophos, McAfee).
  - Updates DynamoDB scan job record.
  - If **clean**: Updates PostgreSQL `status=completed`, `scan_result=clean`.
  - If **infected**: Moves S3 object to `quarantine/` bucket; updates PostgreSQL `status=quarantined`, `scan_result=infected:Trojan.X`; publishes `scan.infected` event; sends notification via SNS.
  - If **error**: Retries (max 3); then marks `scan_result=error`, alerts ops.

**5. Downstream Processing (Async):**
- Separate SQS queue for downstream consumers.
- ECS Fargate workers process:
  - **Transcoding:** Video → HLS/DASH; Audio → multiple bitrates.
  - **Thumbnails:** Generate at multiple resolutions.
  - **Indexing:** Extract text, metadata → OpenSearch.
  - **CDN Invalidation:** CloudFront invalidation for new/updated files.
- Each worker publishes completion events for chaining.

### Deduplication Strategy

**Content-Addressable Storage:**
- Each chunk identified by SHA-256 hash of its content.
- Deduplication Index (DynamoDB) maps `hash → {s3Key, referenceCount}`.
- On chunk upload completion:
  - If hash exists in index: Increment `referenceCount`; return existing `s3Key` (client skips upload).
  - If hash new: Client uploads; on completion, add to index with `referenceCount=1`.
- On file deletion: Decrement `referenceCount` for each chunk; if reaches 0, delete chunk from S3 and index entry.

**Cross-User Deduplication:**
- Enabled by default for identical content (e.g., common installers, shared documents).
- Privacy consideration: Users cannot enumerate other users' files via dedup (only skip upload).
- Optional: Per-tenant isolation (disable cross-tenant dedup) for compliance.

**Estimated Savings:**
- Typical user content: 15-25% deduplication rate.
- Enterprise/shared content: 40-60% deduplication rate.

### Malware Scanning Architecture

**Scanner Options:**

| Option | Pros | Cons |
|---|---|---|
| **ClamAV (Lambda)** | Free, open-source, runs in Lambda (with layer) | Limited to 10 GB file (Lambda /tmp); slower; signature updates needed. |
| **ClamAV (ECS Fargate)** | No size limit; persistent signature DB; scalable | Higher cost; cold start for tasks. |
| **Commercial (Sophos, McAfee, CrowdStrike)** | Better detection; cloud APIs; managed updates | Licensing cost; API latency; vendor lock-in. |
| **AWS GuardDuty Malware Protection** | Managed; integrates with S3; no ops | Limited to EC2/EBS; not for S3 objects directly. |

**Recommended: Hybrid Approach**
- **Small files (< 500 MB):** ClamAV in Lambda (fast, cheap).
- **Large files (≥ 500 MB):** ClamAV in ECS Fargate task (no size limit).
- **Signature updates:** Daily Lambda cron pulls latest CVD signatures to EFS; scanners mount EFS.

**Quarantine Flow:**
1. Scanner detects threat → moves S3 object from `files/` to `quarantine/{fileId}`.
2. Updates PostgreSQL `status=quarantined`, `scan_result=infected:...`.
3. Publishes `scan.infected` event → SNS → email/user notification.
4. Admin can review in quarantine bucket; restore or permanent delete.
5. Lifecycle policy: Auto-delete quarantine objects after 30 days.

### Consistency Model

| Operation | Consistency | Rationale |
|---|---|---|
| **Upload session creation** | Strong (DynamoDB) | Must not create duplicate sessions; idempotency key check. |
| **Chunk status updates** | Eventual (DynamoDB) | Brief staleness acceptable; progress polling tolerates < 1s delay. |
| **Pre-signed URL generation** | Strong (S3) | URL must be valid immediately; S3 generates synchronously. |
| **Upload completion** | Strong (Step Functions + RDS) | File record must be durable; exactly-once assembly. |
| **File metadata (PostgreSQL)** | Strong (ACID) | Admin queries, user file lists must be accurate. |
| **Deduplication index** | Eventual (DynamoDB) | Race condition: two uploads same chunk → both may upload; reference count handles. |
| **Malware scan result** | Eventual (async) | Scan takes seconds-minutes; file stays in `scanning` state until done. |

### Caching Strategy

- **Redis (ElastiCache):**
  - **Upload progress:** Key `progress:{uploadId}` → JSON with uploaded chunks, bytes, percent. TTL: 1 hour (or session TTL). Updated on each chunk upload.
  - **Pre-signed URLs:** Key `presign:{uploadId}:{chunkIndex}` → URL. TTL: 14 minutes (slightly less than URL expiry).
  - **Rate limiting:** Key `ratelimit:{userId}:{window}` → counter. Sliding window via sorted set.
  - **Active uploads:** Set `active_uploads:{userId}` → {uploadId} for listing.
- **Cache-Aside Pattern:** Check Redis → miss → DynamoDB/S3 → populate Redis.
- **Invalidation:** On chunk upload, invalidate progress cache (or update atomically via Lua script).

### Asynchronous Processing

**EventBridge Event Schema:**
```json
{
  "version": "0",
  "id": "event-id",
  "detail-type": "Upload Completed",
  "source": "upload.service",
  "account": "123456789012",
  "time": "2026-12-06T10:15:00Z",
  "region": "us-east-1",
  "detail": {
    "uploadId": "upload_01H8xYZ...",
    "fileId": "file_01H8xYZ...",
    "userId": "user_123",
    "filename": "video.mp4",
    "size": 157286400,
    "checksum": "sha256:a3f5...",
    "s3Location": "s3://bucket/files/file_01H8xYZ...",
    "contentType": "video/mp4"
  }
}
```

**Dead Letter Queues:**
- Each SQS queue has DLQ (maxReceiveCount=3).
- DLQ messages → CloudWatch alarm → ops investigation.
- Poison pill handling: Malformed events logged, skipped.

**Retry Policy:**
- Exponential backoff: 1 min, 2 min, 4 min, 8 min, 16 min (max 5 retries).
- Jitter: ±10% to prevent thundering herd.

### Failure Scenarios

| Failure | Impact | Mitigation |
|---|---|---|
| **Pre-signed URL expires mid-upload** | Chunk upload fails (403) | Client requests new URLs via `/presign` endpoint; retry chunk. |
| **Chunk checksum mismatch** | Completion fails (422) | Client re-uploads mismatched chunks; server returns list of bad indices. |
| **S3 multipart upload abandoned** | Orphaned parts in `uploads/` | S3 lifecycle rule: abort incomplete multipart uploads after 1 day; delete objects after 7 days. |
| **Upload Service Lambda timeout** | Session creation fails | Lambda timeout 30s; simple ops only; complex work in Step Functions. |
| **DynamoDB throttling** | Chunk status updates delayed | On-demand mode; retry with exponential backoff; batch writes. |
| **Malware scanner OOM (large file)** | Scan fails | Large files routed to ECS Fargate; Lambda only for < 500 MB. |
| **Step Functions execution failure** | Completion workflow stuck | Retry policies on each state; catch-all → DLQ → alert; manual replay. |
| **EventBridge delivery failure** | Downstream not triggered | EventBridge retry (185 days); DLQ via SQS; replay from archive. |
| **Redis cache loss** | Progress polling falls back to DynamoDB | Cache-aside pattern; DynamoDB is source of truth; no data loss. |
| **PostgreSQL primary failover** | File record writes paused | RDS Multi-AZ; automatic failover < 60s; Lambda retries with backoff. |

### Bottleneck Analysis

- **Pre-signed URL generation:** Lambda cold starts + S3 API latency. Mitigation: Provisioned concurrency; cache URLs in Redis.
- **DynamoDB chunk status writes:** 50K concurrent uploads × 13 chunks = 650K writes/sec. Mitigation: On-demand capacity; batch chunk status updates (client reports multiple chunks at once).
- **Malware scanning throughput:** CPU-bound. Mitigation: Horizontal scaling (ECS Fargate); priority queue for small files; sampling for known-safe types.
- **Step Functions state transitions:** 50K completions/day = ~0.6/sec average, but bursty. Mitigation: Express Workflows for high-volume; standard for reliability.
- **S3 multipart complete:** Single API call per completion; S3 handles internally. No bottleneck.

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Strategy |
|---|---|
| **API Gateway** | Managed; scales automatically to 10K RPS burst, higher with quota increase. |
| **Lambda (Upload, Pre-sign, Metadata)** | Concurrent executions scale to account limit (default 1K, request increase). Provisioned concurrency for latency-sensitive paths. |
| **Step Functions** | Express Workflows: 100K+ executions/sec; Standard: 2K/sec (burst higher). |
| **DynamoDB** | On-demand: instant scale to 40K+ RCU/WCU; provisioned with auto-scaling for predictable workloads. |
| **RDS PostgreSQL** | Read replicas (up to 15) for read scaling; vertical scaling for write; connection pooling (RDS Proxy). |
| **ElastiCache Redis** | Cluster mode: add shards; read replicas per shard. |
| **S3** | Automatic; no provisioning. Multi-part upload parallelizes across partitions. |
| **ECS Fargate (Scanners, Downstream)** | Service auto-scaling based on SQS queue depth (target tracking). |
| **EventBridge** | Managed; scales automatically. |

### Load Balancing

- **API Gateway + ALB:** Distributes across Lambda invocations (no sticky sessions needed).
- **Client → S3:** Pre-signed URLs hit S3 directly; S3 handles load balancing across partitions.
- **SQS Consumers:** Each consumer polls independently; competing consumers pattern.

### Fault Tolerance

| Component | Failure Mode | Tolerance |
|---|---|---|
| **Lambda** | Instance failure | Stateless; retried automatically; idempotent operations. |
| **DynamoDB** | AZ outage | Multi-AZ by default; global tables for multi-region. |
| **RDS PostgreSQL** | Primary failure | Multi-AZ failover < 60s; RDS Proxy maintains connections. |
| **S3** | Region outage | Cross-Region Replication (CRR); failover to secondary bucket. |
| **ElastiCache** | Node failure | Replica promotion; data persisted via RDB/AOF. |
| **EventBridge** | Event loss | At-least-once delivery; 185-day retry; archive to S3 for replay. |
| **SQS** | Message loss | Durable queue; messages persisted across AZs. |
| **Step Functions** | Execution failure | Retry/catch policies; execution history for replay. |

### Availability & Disaster Recovery

- **RTO (Recovery Time Objective):** < 5 minutes for upload API; < 30 minutes for full region failover.
- **RPO (Recovery Point Objective):** < 1 minute (DynamoDB, S3 synchronous replication); < 5 minutes (RDS async replica).
- **Multi-Region Strategy:**
  - **Primary:** us-east-1
  - **Secondary:** us-west-2 (active-passive for RDS; active-active for DynamoDB Global Tables, S3 CRR)
  - **Route 53:** Health checks on API Gateway; failover routing policy.
  - **Data:** DynamoDB Global Tables for sessions/chunks; S3 CRR for files; RDS read replica promoted on failover.
  - **EventBridge:** Global endpoints; events replicated via EventBridge global endpoints (or dual-region buses).

### Performance Optimization

- **Pre-signed URL caching:** Redis cache with 14-min TTL avoids Lambda invocation for repeat requests.
- **Batch chunk status:** Client reports multiple chunks in single `/complete` call; server validates in batch.
- **Parallel chunk upload:** Client uploads 4-8 chunks concurrently; S3 handles parallelism.
- **S3 Transfer Acceleration:** For global users, use Transfer Acceleration endpoint (extra cost, lower latency).
- **Lambda provisioned concurrency:** For Upload Service and Pre-sign Service (latency-critical).
- **RDS Proxy:** Connection pooling for PostgreSQL; reduces connection overhead.
- **Compression:** Client compresses chunks (gzip) before upload for compressible content; `Content-Encoding: gzip` header.
- **Checksum validation:** Client computes SHA-256; server verifies on completion (not per-chunk to reduce overhead).

---

## 9. Security & Data Protection

### Authentication
- **JWT** validated at API Gateway (authorizer Lambda or Cognito).
- Token claims: `sub` (userId), `scope` (upload:write), `exp`, `iat`.
- API Gateway rejects expired/invalid tokens before reaching Lambda.

### Authorization
- **Upload ownership:** Session record includes `userId`; all operations verify caller matches owner.
- **Pre-signed URL scope:** URL includes `userId` prefix in S3 key (`uploads/{userId}/{uploadId}/...`); S3 bucket policy restricts access.
- **Rate limiting:** Per-user (token bucket: 100 requests/min) and per-IP (1000 requests/min) at API Gateway.

### Data Encryption
- **Encryption at rest:**
  - **S3:** SSE-KMS with customer-managed key (CMK) per environment; key rotation annually.
  - **DynamoDB:** AWS managed encryption (default).
  - **RDS:** TDE with AWS KMS.
  - **ElastiCache:** In-transit encryption (TLS) + at-rest encryption.
- **Encryption in transit:**
  - **TLS 1.3** for all external connections (API Gateway, CloudFront, S3).
  - **TLS 1.2+** for service-to-service (Lambda → DynamoDB, RDS, ElastiCache via VPC endpoints).
- **Client-side encryption (optional):** For high-security tenants, client encrypts chunks with per-file key; key wrapped with tenant's KMS key; server never sees plaintext.

### PII / Sensitive Data
- **Minimization:** Upload service stores only filename, size, type, checksum — no file content.
- **Metadata sanitization:** Strip EXIF from images in downstream pipeline (not in upload path).
- **Access logging:** S3 access logs to dedicated bucket; CloudTrail for API calls.

### Abuse Prevention
- **File type validation:** Allowlist by MIME type and extension; reject executables, scripts.
- **Size limits:** Max 50 GB per file; per-user daily quota (e.g., 500 GB/day).
- **Malware scanning:** Mandatory for all completed uploads; infected files quarantined.
- **Anomaly detection:** CloudWatch metric on upload size/rate per user; alert on outliers.
- **Presigned URL abuse:** Short expiry (15 min); bound to specific chunk index and upload session.

### Audit Logging
- **CloudTrail:** All API Gateway, S3, DynamoDB, Lambda, KMS API calls.
- **Application logs:** Structured JSON with `requestId`, `userId`, `uploadId`, `action`, `result`.
- **Immutable audit trail:** Critical events (upload.completed, scan.infected, file.deleted) written to append-only S3 bucket with Object Lock (WORM).
- **Retention:** 7 years for compliance; 90 days hot, then Glacier.

---

## 10. Observability & Operations

### Metrics (CloudWatch)

| Metric | Namespace | Dimensions | Target |
|---|---|---|---|
| `UploadInitiationLatency` | Custom/Upload | Service=UploadService | p99 < 200 ms |
| `PresignUrlLatency` | Custom/Upload | Service=PresignService | p99 < 100 ms |
| `UploadCompletionLatency` | Custom/Upload | Service=UploadService | p99 < 5 s |
| `ChunkUploadSuccessRate` | Custom/Upload | Bucket=uploads | > 99.9% |
| `ChunkUploadFailureRate` | Custom/Upload | Bucket=uploads | < 0.1% |
| `MalwareScanDuration` | Custom/Upload | Scanner=ClamAV | p99 < 60 s (small), < 300 s (large) |
| `MalwareDetectionRate` | Custom/Upload | Result=infected | Alert on > 0.1% |
| `ActiveUploadSessions` | Custom/Upload | — | Monitor for capacity |
| `DynamoDBThrottledRequests` | AWS/DynamoDB | TableName | < 1% |
| `LambdaErrors` | AWS/Lambda | FunctionName | < 0.1% |
| `StepFunctionsExecutionFailures` | AWS/States | StateMachineArn | < 0.5% |
| `SQSQueueDepth` | AWS/SQS | QueueName | < 1000 (scan), < 10000 (downstream) |
| `RedisCacheHitRate` | Custom/Upload | Cache=progress | > 95% |

### Logging
- **Format:** Structured JSON: `{timestamp, level, service, requestId, uploadId, userId, action, durationMs, result, error}`.
- **Correlation ID:** `requestId` generated at API Gateway; passed via `X-Request-ID` header to all services.
- **Log Groups:** `/aws/lambda/upload-service`, `/aws/lambda/presign-service`, `/aws/stepfunctions/upload-completion`, `/aws/ecs/malware-scanner`.
- **Sensitive data:** Never log pre-signed URLs, checksums, or file content. Log only metadata.

### Distributed Tracing
- **AWS X-Ray:** Enabled on API Gateway, Lambda, DynamoDB, RDS, SQS, EventBridge.
- **Trace propagation:** `X-Amzn-Trace-Id` header passed through all hops.
- **Key traces:**
  - Upload initiation: API Gateway → Upload Lambda → DynamoDB → Pre-sign Lambda → S3.
  - Chunk upload: Client → S3 (no trace, but S3 access logs).
  - Completion: API Gateway → Upload Lambda → Step Functions → Lambdas → RDS → EventBridge → SQS.
  - Malware scan: SQS → Scanner Lambda → S3 → DynamoDB → RDS → SNS.

### Alerting

| Alert | Condition | Severity | Runbook |
|---|---|---|---|
| `UploadInitiationHighLatency` | p99 > 500 ms for 5 min | Warning | Check Lambda cold starts, DynamoDB throttling, provisioned concurrency. |
| `PresignUrlHighLatency` | p99 > 200 ms for 5 min | Warning | Check S3 API latency, Lambda concurrency. |
| `UploadCompletionFailures` | Failure rate > 1% for 10 min | Critical | Check Step Functions executions, S3 multipart complete errors, RDS connectivity. |
| `MalwareScanQueueBacklog` | Queue depth > 5000 for 15 min | Warning | Scale ECS Fargate scanner tasks; check for large file backlog. |
| `MalwareDetected` | Any infected file | Critical | Auto-quarantine; notify security team; investigate source. |
| `DynamoDBThrottling` | Throttled requests > 5% | Warning | Enable on-demand or increase provisioned capacity. |
| `LambdaErrorRate` | Error rate > 1% | Critical | Check CloudWatch Logs for stack traces; rollback if deployment-related. |
| `S3UploadFailures` | 5xx rate > 0.5% | Critical | Check S3 service health; retry logic; circuit breaker. |
| `RedisMemoryHigh` | Memory > 85% | Warning | Increase cluster size; reduce TTL; check for memory leaks. |
| `RDSReplicaLag` | Lag > 60 seconds | Warning | Check network, promote replica if needed. |

### Operational Recovery
- **Runbooks:** Documented in internal wiki; linked from CloudWatch alarms.
- **Common procedures:**
  - **Stuck upload completion:** Check Step Functions execution history; retry failed state; or manual `CompleteMultipartUpload` via CLI.
  - **Malware scanner down:** Disable scan queue consumer; alert; files remain in `scanning` state; restart scanner tasks.
  - **DynamoDB hot partition:** Identify uploadId causing heat; if bug, fix; else wait for partition split.
  - **S3 region outage:** Failover Route 53 to secondary region; promote RDS replica; enable S3 CRR bucket.
- **Chaos Engineering:** Monthly GameDay — terminate Lambda, throttle DynamoDB, fail RDS, delete SQS messages.
- **Backup Validation:** Weekly restore of RDS snapshot to staging; verify file record integrity. Monthly S3 checksum verification (S3 Inventory + Lambda).

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|---|---|---|
| **Client → S3 direct upload (pre-signed URLs)** | Eliminates app server bandwidth bottleneck; leverages S3's massive scale; reduces latency; lowers cost. | Proxy through app servers (simpler auth, but limits throughput, increases latency, higher cost). |
| **Multipart upload with 8 MB chunks** | Balances parallelism (more chunks = more parallel) vs overhead (S3 10K part limit, metadata per part). 8 MB supports 80 GB files. | 5 MB (S3 minimum) → more parts, more metadata, more parallelism. 64 MB → fewer parts, less parallelism, harder resume. |
| **Step Functions for completion workflow** | Visual workflow; built-in retry/catch; exactly-once semantics; observability; handles long-running assembly. | Lambda-only orchestration (callback hell, harder retry logic, no visual debugging). SQS + Lambda (manual state management). |
| **Deduplication via content hash (SHA-256)** | Automatic cross-user dedup; no client coordination; reference counting for GC. | No dedup (higher storage cost). Client-side dedup (complex, trust issues). File-level dedup only (misses partial overlap). |
| **Async malware scanning (SQS + Lambda/ECS)** | Decouples upload latency from scan time; scales independently; handles large files via ECS. | Synchronous scan in completion (blocks completion for minutes; poor UX; timeout risk). |
| **DynamoDB for session/chunk metadata** | Single-digit ms latency; on-demand scaling; TTL for auto-cleanup; composite keys for progress queries. | PostgreSQL (connection overhead, slower writes at scale, no native TTL). Redis only (no durability, no query). |
| **PostgreSQL for completed file records** | ACID for metadata; rich queries (user files, admin dashboards); foreign keys; mature tooling. | DynamoDB only (complex queries require GSIs, no joins, no transactions across entities). |
| **EventBridge for event fan-out** | Multiple targets (SQS, Lambda, SNS, Kinesis); schema registry; replay; dead-lettering. | SNS only (no replay, limited filtering). Kafka (self-managed ops overhead). Direct Lambda invoke (tight coupling). |

### Alternatives Considered

1. **Single-part upload for small files (< 50 MB):**
   - Pros: Simpler; one PUT; no multipart overhead.
   - Cons: No resumability; no parallelism; inconsistent API. Decision: Use multipart for all sizes (uniform code path).

2. **Server-side chunk assembly (download chunks, combine, upload):**
   - Pros: Centralized control; easier validation.
   - Cons: High bandwidth through app servers; latency; cost; doesn't scale. Decision: S3 `CompleteMultipartUpload` or `CopyObject` server-side.

3. **Kafka instead of EventBridge + SQS:**
   - Pros: Higher throughput; exactly-once; log retention; replay.
   - Cons: Operational complexity (brokers, partitions, ISR); overkill for event fan-out. Decision: EventBridge + SQS for managed simplicity.

4. **Redis-only for upload progress (no DynamoDB chunks table):**
   - Pros: Faster writes; simpler.
   - Cons: No durability (progress lost on Redis restart); no query by uploadId; TTL management complex. Decision: DynamoDB source of truth, Redis cache.

5. **ClamAV only (no commercial engine):**
   - Pros: Free; open-source; runs in Lambda.
   - Cons: Lower detection rate for zero-day; signature updates lag; 10 GB Lambda limit. Decision: Hybrid (Lambda for small, ECS for large; evaluate commercial for enterprise).

### Bottlenecks & Limitations

- **Pre-signed URL generation latency:** Adds ~50-100 ms per initiation. Mitigation: Provisioned concurrency; cache URLs.
- **DynamoDB write throughput on chunk status:** At 50K concurrent uploads × 13 chunks = 650K writes/sec. Mitigation: On-demand mode; batch updates; client reports chunks in batches.
- **Malware scanning large files:** 50 GB file takes minutes to scan. Mitigation: ECS Fargate with streaming scan; priority queue; sampling for known types.
- **Step Functions cost at scale:** Express Workflows ~$1.00/million executions; Standard ~$25/million. At 50M uploads/month: ~$50-1250/month. Acceptable.
- **Cross-region replication lag:** S3 CRR typically < 15 min; RDS replica lag < 5 min. Acceptable for DR.

### Future Improvements

- **Tus protocol support:** Open standard for resumable uploads; interoperable with existing clients.
- **Upload acceleration via CloudFront:** Use CloudFront signed URLs for global low-latency upload.
- **Intelligent chunking:** Variable chunk sizes based on file type (larger for video, smaller for documents).
- **Delta uploads:** For modified files, upload only changed byte ranges (rsync-style).
- **Client-side encryption SDK:** Provide library for zero-knowledge encryption.
- **Upload policies:** Per-folder/type policies (max size, allowed types, scan requirements).
- **Cost attribution:** Per-user/upload storage and bandwidth metrics for chargeback.
- **ML-based malware detection:** Supplement signatures with ML models for zero-day detection.

---

## Interview Summary

### Core Architectural Decisions
1. **Direct client-to-S3 upload via pre-signed URLs** — Removes application servers from the data path, enabling massive scale and low latency. The only synchronous API calls are initiation, completion, and pre-signed URL generation.
2. **Multipart upload with 8 MB chunks** — Enables resumability, parallelism, and progress tracking. Chunk size balances S3's 10,000 part limit (supports 80 GB) with parallelism.
3. **Step Functions for completion orchestration** — Provides reliable, observable, exactly-once workflow for chunk verification, assembly, checksum validation, and file record creation.
4. **Async malware scanning via SQS + Lambda/ECS** — Decouples upload completion latency (seconds) from scan time (minutes). Hybrid Lambda/ECS handles all file sizes.
5. **Content-addressable deduplication (SHA-256)** — Automatic cross-user deduplication reduces storage 15-25% with reference counting for garbage collection.

### Biggest Technical Challenges
1. **Ensuring exactly-once file assembly** — Step Functions with idempotent Lambda steps and S3's `CompleteMultipartUpload` guarantees atomic assembly.
2. **Handling partial upload cleanup** — S3 lifecycle policies (abort incomplete multipart after 1 day, delete objects after 7 days) + DynamoDB TTL on sessions.
3. **Malware scanning at scale** — Hybrid Lambda (small files) + ECS Fargate (large files) with priority queues and streaming scan to avoid /tmp limits.
4. **Deduplication race conditions** — Two simultaneous uploads of same chunk may both upload; reference counting handles this gracefully (increment on each completion).
5. **Progress tracking at high concurrency** — Redis cache for sub-ms reads; DynamoDB as source of truth; atomic increments via Lua scripts.

### Key Trade-offs
- **Consistency vs. Performance:** Eventual consistency for chunk status/progress (acceptable staleness < 1s); strong consistency for session creation, completion, and file records.
- **Managed Services vs. Control:** Full AWS managed stack (Lambda, DynamoDB, S3, Step Functions, EventBridge) minimizes ops but limits customization (e.g., ClamAV signature updates via EFS).
- **Cost vs. Features:** Deduplication saves storage but adds DynamoDB reads/writes; malware scanning adds compute cost but is mandatory for security.
- **Simplicity vs. Flexibility:** Uniform multipart API for all file sizes simplifies client code but adds overhead for tiny files (< 1 MB).

### Potential Follow-up Questions
1. **How would you handle uploads from unreliable mobile networks?**
   - Smaller chunks (1-2 MB), exponential backoff retry, background upload queue in client, prioritize recent chunks.
2. **How to prevent pre-signed URL leakage?**
   - Short expiry (15 min), bound to specific chunk index and upload session, S3 bucket policy restricts by key prefix, rotate KMS keys.
3. **How to support pause/resume across app restarts?**
   - Client persists upload session (uploadId, uploaded chunk indices) locally; on restart, calls `/uploads/{id}` to get status, requests new pre-signed URLs for remaining chunks.
4. **How to handle multi-region uploads for global users?**
   - S3 Transfer Acceleration or CloudFront signed URLs; Route 53 latency-based routing to nearest region; DynamoDB Global Tables for session metadata.
5. **What if malware scanner is down for hours?**
   - Files accumulate in `scanning` state; queue depth alerts trigger auto-scaling; optional: allow download with warning after 24h (configurable policy).
6. **How to implement per-user storage quotas?**
   - DynamoDB atomic counter on user's total storage; check on initiation; update on completion; decrement on delete; cached in Redis for fast reads.
7. **How to migrate from this design to support Tus protocol?**
   - Add Tus endpoint (Lambda@Edge or ALB + Lambda) that maps Tus PATCH/HEAD to pre-signed URLs and S3 multipart; maintain compatibility with existing API.