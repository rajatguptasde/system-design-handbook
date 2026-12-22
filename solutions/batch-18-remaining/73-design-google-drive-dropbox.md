# Design Google Drive / Dropbox

## 1. Problem Understanding

**Problem Statement:**
Design a cloud storage and file synchronization service like Google Drive or Dropbox that stores user files, syncs changes across devices, and supports file sharing. The system must handle large files efficiently, provide durable storage, and enable collaborative workflows.

**Clarifying Questions:**
- What is the expected scale (number of users, storage per user, file sizes)?
- Must support real-time sync across mobile, web, and desktop clients?
- What are the requirements for file sharing (read-only, edit-access, permission granularity)?
- Must support versioning and conflict resolution for offline editing?
- Are there specific durability or availability targets (e.g., 99.999999999% durability)?

**Scope & Assumptions:**
- **In scope:** File upload/download, sync across devices, file sharing/permissions, versioning, search, offline support with conflict resolution.
- **Out of scope:** Native desktop client implementation, per-file encryption key management, third-party integration APIs, media transcoding, backup/restore UI.

**Actors / User Roles:**
- **End users:** Consume storage, upload/download files, sync across devices, share files/folders.
- **Admin operators:** Manage storage quotas, monitor system health, handle support cases.
- **Sync service:** Propagate changes from metadata service to client devices.

---

## 2. Requirements

### Functional Requirements (FR)
- **FR-1:** Upload files of any size (resumable/chunked upload).
- **FR-2:** Download files with resumable support.
- **FR-3:** Sync file changes across all of a user's devices.
- **FR-4:** Share files and folders with other users (read/write/owner permissions).
- **FR-5:** Version files — preserve history of changes.
- **FR-6:** Search files by name, metadata, and content (OCR).
- **FR-7:** Delete files with move-to-trash and permanent delete.

### Non-Functional Requirements (NFR)
- **NFR-1:** **Durability:** 99.999999999% (11 nines) — never lose user data.
- **NFR-2:** **Availability:** 99.9% — files accessible unless a major region outage.
- **NFR-3:** **Sync latency:** < 30 seconds for typical changes; < 5 minutes for large file changes.
- **NFR-4:** **Upload/download latency:** < 2 seconds for small files (< 10 MB), < 30 seconds for large files (1 GB) over typical internet.
- **NFR-5:** **Strong consistency** for metadata operations; **eventual consistency** for chunk data.
- **NFR-6:** **Scalability:** Support 100M users, 10 TB/user quota, exabytes of total storage.
- **NFR-7:** **Cost efficiency:** Deduplication and compression to reduce storage costs.

### Out of Scope
- Real-time collaborative editing (like Google Docs).
- Media transcoding or format conversion.
- Per-file encryption key rotation service.
- Native file system integration (e.g., macOS Finder, Windows Explorer).

---

## 3. Capacity Estimation

### User / Traffic Estimation
- **DAU:** 100 million daily active users
- **MAU:** 200 million monthly active users
- **Average devices per user:** 3 (phone, laptop, tablet)
- **Files per user:** 500 average, 50 GB total storage

### Storage Estimation
- **Average file size:** 100 MB (heavily skewed by many small files)
- **Total stored data:** 100M users × 50 GB = 5 TB user data
- **With deduplication (estimated 30% reduction):** Effective unique data ≈ 3.5 TB
- **Chunk size:** 4 MB (standard for sync operations)
- **Chunks per user (avg):** 50 GB / 4 MB ≈ 12,500 chunks
- **Total chunks across users:** 100M × 12,500 = 1.25 trillion chunks
- **With deduplication:** Unique chunks ≈ 875 billion

### Bandwidth Estimation
- **Daily egress per user:** ~500 MB (accessing files from cloud)
- **Daily ingress per user:** ~200 MB (syncing new/changed files)
- **Total daily ingress:** 100M × 200 MB = 20 TB/day
- **Total daily egress:** 100M × 500 MB = 50 TB/day
- **Peak traffic (10× baseline):** 500 TB/hour ingress + 800 TB/hour egress

### Read / Write Ratio
- **Write-dominant:** New uploads and syncs generate frequent writes.
- **Read-dominant:** File downloads and metadata queries.
- **Estimated ratio:** 1 write : 4 reads (downloads far outnumber uploads).

### Key Observations
- **Storage is the dominant cost** — deduplication and compression are critical.
- **Metadata is the consistency-critical path** — must be strongly consistent.
- **Chunk storage is large but simpler** — can be eventually consistent.
- **Sync latency vs server load trade-off** — notifications beat constant polling.
- **Small files problem:** Many users have numerous tiny files; consider container/aggregate storage.

---

## 4. API Design

### Core API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/upload` | Resumable file upload — create session, return pre-signed URL |
| `PUT` | `{pre_signed_url}` | Upload chunk directly to object storage |
| `POST` | `/api/v1/files` | Complete upload — register chunks in metadata service |
| `GET` | `/api/v1/files/{file_id}` | Download file metadata |
| `GET` | `/api/v1/files/{file_id}/download` | Generate pre-signed download URL |
| `POST` | `/api/v1/sync` | Get changes since timestamp — for sync protocol |
| `POST` | `/api/v1/share` | Share file/folder — set permissions |
| `POST` | `/api/v1/versions` | Create new version of file |
| `GET` | `/api/v1/search` | Search files by name, content, metadata |
| `DELETE` | `/api/v1/files/{file_id}` | Delete file — move to trash |

### Request / Response Examples

**Upload Initiation:**
```json
POST /api/v1/upload
{
  "name": "presentation.pdf",
  "size": 157286400,  // 150 MB
  "type": "application/pdf"
}
```
**Response:**
```json
{
  "upload_id": "upload_01H8xYZ...",
  "chunk_size": 4194304,  // 4 MB
  "pre_signed_url": "https://s3.amazonaws.com/...?signature=...",
  "chunks_needed": 38  // 150 MB / 4 MB
}
```

**Sync Changes:**
```json
POST /api/v1/sync
{
  "since_timestamp": 1701446400  // Unix timestamp
}
```
**Response:**
```json
{
  "changes": [
    {
      "file_id": "file_01H8xYZ...",
      "chunk_hashes": ["sha256:abc...", "sha256:def..."],
      "operation": "upload",  // or "delete", "update"
      "chunk_size": 4194304
    }
  ]
}
```

**Share File:**
```json
POST /api/v1/share
{
  "file_id": "file_01H8xYZ...",
  "shared_with_user_id": "user_456",
  "permission": "write"  // or "read", "owner"
}
```
**Response:**
```json
{
  "share_id": "share_01H8xYZ...",
  "permission": "write",
  "expires_at": "2026-12-20T00:00:00Z"
}
```

### Authentication / Authorization
- **JWT** bearer token for all API calls.
- **API Gateway** validates token and routes to appropriate service.
- **Fine-grained permissions** stored in metadata service (ACL per file/folder).

### Pagination / Filtering
- `GET /api/v1/files?page=2&per_page=50&order_by=updated_at&direction=desc`
- `GET /api/v1/search?q=report&path=/Work&type=pdf`

### Idempotency
- **Upload chunks** are idempotent — same chunk hash → same content, overwriting is safe.
- **Sync calls** are idempotent — same since_timestamp returns consistent snapshot.
- **Share operations** use idempotency key to prevent double-booking.

### Error Handling
| Error Code | Meaning | Retryable? |
|---|---|---|
| 400 | Bad request (invalid chunk, path) | No |
| 401 | Unauthorized (invalid/missing JWT) | No |
| 403 | Forbidden (no permission) | No |
| 404 | File not found | No |
| 409 | Conflict (version mismatch, duplicate chunk) | Yes |
| 413 | Payload too large (chunk too big) | Yes |
| 500 | Internal error (transient) | Yes |
| 503 | Service unavailable | Yes |

---

## 5. Data Model & Database Design

### Core Entities

| Entity | Fields | Storage |
|--------|--------|---------|
| **User** | userId, email, displayName, passwordHash, createdAt, storageQuota, usedStorage | PostgreSQL |
| **File** | fileId, name, parentFolderId, ownerId, size, mimeType, status, createdAt, updatedAt | PostgreSQL |
| **Folder** | folderId, name, parentFolderId, ownerId, createdAt | PostgreSQL |
| **Chunk** | chunkId, fileId, hash (SHA-256), size, storageLocation, status, createdAt | DynamoDB |
| **Version** | versionId, fileId, chunkHashes[], metadata, createdAt, isCurrent | PostgreSQL |
| **Share** | shareId, fileId/folderId, ownerId, sharedWithUserId, permission, createdAt, expiresAt | DynamoDB |
| **Device** | deviceId, userId, platform, lastSyncToken, pushToken, lastSeen | Redis |
| **Search Index** | fileId, name, content, tags, lastUpdated | Elasticsearch |

### Database Selection Rationale

| Store | Purpose | Why |
|---|---|---|
| **PostgreSQL / Aurora** | Core metadata (files, folders, versions, shares, users) | Aurora provides MySQL/PostgreSQL-compatible managed database with automatic scaling, failover, and point-in-time recovery. Used when fully managed service is preferred over self-managed PostgreSQL. |
| **DynamoDB** | Chunk metadata, share metadata, device tokens | Single-digit millisecond latency at any scale; on-demand capacity; native support for partition key + sort key patterns; TTL for automatic cleanup. |
| **S3** | Chunk (blob) storage | Unlimited scalability; 99.999999999% durability; low cost; pre-signed URL support for direct client uploads/downloads; event notifications. |
| **Redis** | Device sync tokens, online status, caching frequent metadata | Sub-millisecond read/write; TTL for automatic expiry; pub/sub for change notifications. |
| **Elasticsearch** | Full-text search (file content, OCR, tags) | Powerful query DSL; faceted search; relevance scoring; near real-time indexing. |
| **Kafka / Kinesis** | Change event streaming | High-throughput durable log (Kafka) or managed streaming (Kinesis); fan-out to sync service; exactly-once semantics for critical events; decouples file service from sync service. Kinesis is preferred on AWS for native integration with other AWS services (Lambda, S3 event notifications, Redshift). |

### Schema Design (PostgreSQL - Files Table)

```sql
CREATE TABLE files (
    file_id UUID PRIMARY KEY,
    owner_id UUID NOT NULL,
    parent_folder_id UUID,
    name TEXT NOT NULL,
    mime_type TEXT,
    size BIGINT NOT NULL,
    status TEXT NOT NULL DEFAULT 'active',  -- active, deleted, archived
    content_hash CHAR(64) NOT NULL,  -- SHA-256 of all chunks
    created_at TIMESTAMP NOT NULL DEFAULT now(),
    updated_at TIMESTAMP NOT NULL DEFAULT now()
);

CREATE INDEX idx_files_owner ON files(owner_id);
CREATE INDEX idx_files_parent ON files(parent_folder_id);
CREATE INDEX idx_files_hash ON files(content_hash);
```

### Schema Design (DynamoDB - Chunks Table)

| Partition Key | Sort Key | Attributes |
|---|---|---|
| `fileId#` + fileId | `chunkId#` + chunkId | hash, size, storageLocation, status |

**Example item:**
- PK: `FILE#file_01H8xYZ...`
- SK: `CHUNK#abc123...`
- hash: `sha256:a3f5...`
- size: 4194304
- storageLocation: `s3://bucket/chunks/a/3/f/abc123...`
- status: `active`

### Schema Design (DynamoDB - Shares Table)

| Partition Key | Sort Key | Attributes |
|---|---|---|
| `shareId#` + shareId | — | permission, sharedWithUserId, ownerId, createdAt, expiresAt |

**Example item:**
- PK: `SHARE#share_01H8xYZ...`
- permission: `write`
- sharedWithUserId: `user_456`
- ownerId: `user_01H8xYZ...`
- createdAt: `2026-01-15T10:30:00Z`
- expiresAt: `2026-12-20T00:00:00Z` (or null for no expiry)

### Indexing Strategy
- **PostgreSQL:** GIN index on `name` and `mime_type`; BRIN index for large tables; partial indexes for active-only queries.
- **DynamoDB:** Global Secondary Index on `sharedWithUserId` + `permission` for finding all shares for a user; Global Secondary Index on `expiresAt` for cleanup.
- **Elasticsearch:** Inverted index on `name`, `content` (text); keyword field on `mime_type`, `tags`.

### Partitioning / Sharding
- **PostgreSQL:** Partition by `ownerId` range or hash. Each partition holds ~1M users' metadata. Use connection pooling (PgBouncer) per partition.
- **DynamoDB:** Partition key = `userId#` for chunks and shares. With 100M users and ~12,500 chunks/user, total ~1.25B items — well within DynamoDB's scale. Use composite partition key `userId#fileId` for hot-spot avoidance.
- **Elasticsearch:** Index sharding based on cluster size; daily index rotation for hot/warm/cold management.

### Data Lifecycle
- **Chunks:** Retain for 30 days after file deletion (grace period). S3 lifecycle rule: transition to Infrequent Access after 30 days, Glacier after 90 days, delete after 365 days.
- **File versions:** Keep last 100 versions or 30 days, whichever comes first. Older versions archived to S3 Glacier.
- **Metadata:** Permanent retention unless user deletes account.

---

## 6. High-Level Architecture

```mermaid
graph TB
    style Client fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style AWS fill:#fff3e0,stroke:#ef6c00,stroke-width:2px

    subgraph Client["Client Devices"]
        C1[Mobile App (iOS/Android)]
        C2[Desktop App (Mac/Win)]
        C3[Web Browser]
    end

    subgraph AWS["AWS Cloud"]
        LB[Application Load Balancer]
        GW[API Gateway]
        FS[File Service]
        MS[Metadata Service]
        DB[(PostgreSQL)]
        DD[(DynamoDB)]
        S3[(S3 - Chunk Storage)]
        RC[(ElastiCache Redis)]
        ES[(OpenSearch)]
        KF[Kinesis Stream]
        SF[Step Functions]
        CW[CloudWatch]
    end

    C1 -->|HTTPS| LB
    C2 -->|HTTPS| LB
    C3 -->|HTTPS| LB

    LB --> GW
    GW --> FS
    GW --> MS

    FS -->|pre-signed URLs| S3
    FS -->|metadata ops| DB
    FS -->|publish events| KF
    FS -->|cache ops| RC

    MS -->|metadata queries| DB
    MS -->|cache reads| RC

    KF -->|fan-out| DD
    KF -->|sync service| RC

    S3 -->|download| GW
    DD -->|metadata| MS
    ES -->|search queries| GW

    style Client fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style AWS fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| **API Gateway** | TLS termination, auth (JWT), rate limiting, request validation, routing to services. |
| **File Service** | Handle upload/download workflows, create pre-signed URLs, orchestrate chunking, publish change events. |
| **Metadata Service** | CRUD for files, folders, versions, shares, permissions; strong consistency for all metadata ops. |
| **Chunk Service** (within File Service) | Manage chunk lifecycle: verify hash, track upload status, coordinate multipart upload. |
| **S3** | Durable object storage for file chunks; event notifications on new objects. |
| **PostgreSQL** | Source of truth for all metadata; ACID transactions for version creation. |
| **DynamoDB** | Fast lookup of chunk metadata, share metadata, device tokens; TTL for automatic cleanup. |
| **ElastiCache Redis** | Device sync tokens, online/offline status, frequently accessed metadata cache; pub/sub for change notifications. |
| **OpenSearch** | Full-text and faceted search across file names, content (OCR), tags, authors. |
| **Kafka** | Durable event log for file changes; fan-out to sync service and other consumers; decouples services. |
| **Step Functions** | Orchestrate multi-step workflows: upload completion, version creation, share permission propagation. |
| **CloudWatch** | Metrics, logs, alarms; integration with Step Functions for error handling. |

### Communication Patterns

- **Synchronous (HTTP/HTTPS):** All client-facing API calls go through API Gateway → File/Meta service. Low latency critical.
- **Asynchronous (Kafka):** File service publishes `ChunkUploaded`, `FileSynced`, `SharePermissionChanged` events. Sync service subscribes and updates device state. Decouples upload latency from sync propagation.
- **Long-polling / WebSocket:** Clients maintain connection with sync service for real-time change notifications (optional; fallback to polling via `/api/v1/sync`).
- **Direct client-S3:** Chunk upload/download bypasses app servers via pre-signed URLs. Reduces load on app tier and leverages S3's scalable throughput.

### Request / Data Flow: Upload a New File

```mermaid
flowchart LR
    A[Client: Initiate upload] --> B[API Gateway]
    B --> C[File Service]
    C --> D[Metadata Service: create file record]
    D -->|return fileId| C
    C --> E[S3: generate pre-signed URL]
    E -->|pre-signed URL| F[Client: upload chunks directly to S3]
    F -->|chunk data| G[S3]
    G -->|upload complete| E
    E -->|register chunks| C
    C -->|update metadata| D
    D -->|publish event| KF[Kafka: ChunkUploaded]
    KF --> H[Sync Service]
    H -->|update device state| RC[Redis]
    H -->|notify other devices| RC
```

### Request / Data Flow: Sync Changes Across Devices

```mermaid
flowchart LR
    A[Client A: Edit file offline] -->|local change| B[Client A: Compute chunk hashes]
    B --> C[Client A: POST /sync?since=T1]
    C --> D[File Service: query changes since T1]
    D -->|return chunk diff| E[Client A: Upload new chunks to S3]
    E -->|chunks to S3| F[S3]
    F -->|event| KF[Kafka: ChunkUploaded]
    KF --> G[Sync Service]
    G -->|update metadata| D2[Metadata Service]
    G -->|push to RC| RC[Redis: sync tokens]
    RC -->|long-poll / notify| H[Client B: receive change]
    H -->|update UI| Client B
```

### Request / Data Flow: Share a File

```mermaid
flowchart LR
    A[Client: Share file with user@domain] --> B[API Gateway]
    B --> C[File Service]
    C --> D[Metadata Service: create share record]
    D -->|return shareId| C
    C -->|propagate permission| KF[Kafka: SharePermissionChanged]
    KF --> G[Sync Service]
    G -->|update ACL| RC[Redis]
    G -->|notify recipient| RC
    RC -->|email notification| Recipient Client
    RC -->|check permission| D2[Metadata Service]
    D2 -->|allow/deny| C
    C -->|return updated metadata| A
```

---

## 7. Deep Dives & Critical Workflows

### Core Workflow Deep Dive: Resumable File Upload

1. **Client initiates upload** — calls `POST /api/v1/upload` with file name and size.
2. **File service creates upload session** — generates `upload_id`, determines chunk count (`ceil(size / chunk_size)`), returns pre-signed URL for each chunk.
3. **Client uploads chunks directly to S3** — each chunk is PUT to its pre-signed URL. Client computes SHA-256 hash of chunk content.
4. **S3 stores chunk** — stores object at key `chunks/{upload_id}/{chunk_index}/{hash}`. S3 sends event to Kafka topic `file-changes`.
5. **Client signals completion** — after all chunks uploaded, client calls `POST /api/v1/files` with `upload_id` and file metadata.
6. **File service registers chunks** — stores chunk metadata in DynamoDB (fileId → chunkId → hash → S3 location). Updates file record in PostgreSQL with `content_hash` (hash of all chunk hashes concatenated).
7. **Publish change event** — Kafka publishes `FileCreated` event with `file_id`, `owner_id`, `chunk_count`.
8. **Sync service consumes event** — updates Redis sync tokens for all devices owned by `owner_id`. Long-polling clients receive new-changes notification.

**Key decisions:**
- **Client → S3 direct:** Bypasses app servers, reduces latency and cost. Pre-signed URLs are time-limited (15 min).
- **Chunk hash as identity:** Same content → same hash → deduplication. Client never re-uploads identical chunks.
- **Multipart upload in S3:** Tracks individual chunk parts; S3 completes multipart upload after all chunks registered.

### Sync Protocol: Offline-First with Conflict Resolution

**Problem:** Users edit files on multiple devices offline; changes must be merged when reconnected.

**Protocol:**
1. **Client computes chunk hashes** — SHA-256 of each 4 MB chunk in local modified file.
2. **Client calls `/api/v1/sync?since={timestamp}`** — metadata service returns list of chunk hashes that changed since timestamp, per file.
3. **Client uploads new/changed chunks** — via pre-signed URLs to S3. Kafka events propagate to sync service.
4. **Sync service updates metadata** — DynamoDB/PostgreSQL updated with new chunk hashes.
5. **Conflict resolution:**
   - **Last-write-wins:** If same chunk modified on multiple devices, the chunk that was synced last (by timestamp) wins.
   - **Conflict copy:** If chunks differ and timestamps are within a short window (< 5 min), create a "conflict copy" version of the file (e.g., `filename.conflict.ext`) and preserve both versions.
   - **User resolution:** For text-based files, present merge UI to user.

**Why not vector clocks?** Too complex for consumer product. Last-write-wins with conflict copy is sufficient for most use cases (spreadsheets, documents). Users can always manually recover earlier versions from version history.

### Consistency Model

| Operation | Consistency | Rationale |
|---|---|---|
| **Metadata reads/writes** (file creation, share permission) | **Strong** | PostgreSQL with RDBMS transactions; must be correct (no lost updates, no stale permissions). |
| **Chunk metadata** (hash, location, status) | **Eventual** | DynamoDB read-replicas; chunk data is large and non-critical if briefly stale. |
| **File content (via hash)** | **Strong** (via content hash) | Content hash verifies integrity; even if chunk location eventually consistent, hash always correct. |
| **Sync token propagation** | **Eventual** | Redis pub/sub with TTL; small delay acceptable — user sees changes within 30 sec. |

### Caching Strategy

- **Redis cache:** Frequently accessed metadata (file list for a folder, share permissions, device online status) cached with 30-second TTL. Cache-aside pattern: check Redis → miss → PostgreSQL → populate Redis.
- **Edge caching:** API Gateway responses cached at CloudFront for read-only operations (file list, search results) with 1-minute TTL.
- **S3 Transfer Acceleration:** For global users, use S3 Transfer Acceleration to reduce upload latency across regions.

### Asynchronous Processing

- **Kafka event pipeline:** All state changes (file created, chunk uploaded, share permission updated) published to Kafka. Consumers include:
  - **Sync service:** Update device sync tokens, notify offline devices.
  - **Search index:** Update OpenSearch index for new files.
  - **Analytics:** Event counting, usage metrics.
  - **Notification service:** Email/push notifications.
- **Step Functions:** Orchestrate multi-step workflows (e.g., upload completion → version creation → share propagation → audit log).
- **Dead-letter queue:** Kafka DLQ for failed events; retry policy with exponential backoff.

### Failure Scenarios

| Failure | Impact | Mitigation |
|---|---|---|
| **Chunk upload failure** (network) | Chunk partially uploaded; client retries from beginning of chunk. | S3 multipart upload tracks completed parts; only missing parts re-uploaded. |
| **Metadata service outage** | Cannot create new files or update shares. | PostgreSQL failover with read-replicas; writes paused until primary restored. |
| **S3 region outage** | Chunk storage unavailable in region. | Cross-region replication; other regions serve chunks via global acceleration. |
| **DynamoDB throttling** | Metadata writes delayed. | Auto-scaling; exponential backoff; provisioned capacity with burst. |
| **Redis eviction** | Sync tokens lost; clients fall back to full sync. | Increase Redis memory; persist tokens to PostgreSQL with shorter TTL. |
| **Kafka consumer lag** | Sync events delayed. | Consumer group rebalancing; increase partition count; alert on lag > 5 min. |
| **Network partition** | Devices offline; changes queued locally. | Local DB on client; sync resumes when connection restored; conflict resolution on reconnect. |

### Bottleneck Analysis

- **Metadata service (PostgreSQL):** Hotspot for all file operations. Mitigation: read-replicas for queries, connection pooling, partition by userId, cache hot data in Redis.
- **S3 put-object rate:** High concurrent uploads. Mitigation: pre-signed URLs, multipart upload, S3 Transfer Acceleration, regional buckets.
- **Kafka throughput:** Event fan-out. Mitigation: partition by userId, adequate broker count, monitor consumer lag.
- **OpenSearch indexing:** Search performance at scale. Mitigation: index lifecycle management (hot/warm/cold), shard per tenant, read-replicas.

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Strategy |
|---|---|
| **API Gateway / Load Balancer** | Add more instances; AWS ALB scales automatically. |
| **File / Metadata Services** | Stateless app servers behind ALB; auto-scaling based on CPU/RPS. Horizontal pods/containers. |
| **PostgreSQL** | Read replicas (up to 5-10 for read-heavy workloads); connection pooling; partition by userId; eventual sharding if needed. |
| **DynamoDB** | On-demand capacity auto-scales; partition key design avoids hot spots. |
| **ElastiCache Redis** | Cluster mode enabled; add more shards as data grows; read replicas. |
| **OpenSearch** | Add data nodes; index per tenant; hot-warm-cold tiering. |
| **Kafka** | Add brokers; increase partition count; consumer group scaling. |

### Load Balancing

- **AWS ALB** distributes traffic across File service instances.
- **Client → S3:** Pre-signed URLs eliminate per-request load balancing for chunk transfer.
- **Kafka:** Partition key (`userId`) ensures related events go to same partition; consumer groups scale horizontally.

### Fault Tolerance

| Component | Failure Mode | Tolerance |
|---|---|---|
| **File service** | Single instance down | Other instances take over; stateless, no in-memory state. |
| **Metadata PostgreSQL** | Primary down | Promote read-replica to primary via Patroni/Consul; automatic failover. |
| **DynamoDB** | Table unavailable | On-demand mode; automatic recovery; multi-AZ by default. |
| **Elasticsearch** | Node down | Replica shards take over; cluster rebalances automatically. |
| **S3** | Region outage | Cross-region replication; failover to another region's bucket. |
| **Kafka** | Broker down | Replicated partitions (factor 3); ISR (in-sync replicas) handles failover. |
| **Redis** | Node down | Replica nodes promote; data persists to disk with RDB/AOF. |

### Availability & Disaster Recovery

- **RTO (Recovery Time Objective):** < 15 minutes for metadata services; < 1 hour for full region failover.
- **RPO (Recovery Point Objective):** < 5 minutes of data loss tolerated (Kafka log retention). Chunk data: S3 versioning + cross-region replication provides near-zero RPO.
- **Multi-region strategy:**
  - **Primary region:** us-east-1 (N. Virginia) — default AWS region.
  - **Secondary region:** us-west-2 — active-active for metadata with DynamoDB Global Tables.
  - **S3:** Cross-region replication (CRR) enabled; buckets in multiple regions.
  - **Route 53:** DNS failover with health checks.
  - **User data:** Each user's data replicated across primary and secondary; seamless region switch.

### Performance Optimization

- **Pre-signed URLs:** Chunk upload/download bypass app servers → lower latency.
- **Connection pooling:** PgBouncer for PostgreSQL; HTTP keep-alive for external APIs.
- **Batch sync:** Clients fetch changes in batches (since timestamp) rather than per-file notifications.
- **Compression:** Chunks compressed before upload (reduces S3 storage and transfer cost). Decompress on download.
- **Lazy chunk loading:** Only download chunks needed for viewed file portion (for large files).
- **CDN for public files:** Frequently accessed files served via CloudFront in front of S3.

---

## 9. Security & Data Protection

### Authentication
- **JWT** (JSON Web Token) issued by auth service after user login.
- Token includes: `sub` (userId), `roles`, `permissions`, `iat`, `exp`.
- API Gateway validates signature and expiration on every request.
- **OAuth 2.0** for third-party login (Google, Apple, Facebook).

### Authorization
- **ACL-based permissions:** Each file/folder has an access control list.
- **Permission checks** on every metadata operation:
  - `canRead`: user is owner, or share permits read.
  - `canWrite`: user is owner, or share permits write, or is collaborator.
  - `canDelete`: user is owner, or trash permission.
- **Folder-level permissions:** Inherited by children unless explicitly overridden.

### Data Encryption
- **Encryption at rest:**
  - **S3:** SSE-S3 (AES-256 managed by S3) or SSE-KMS (CMK per user or per account).
  - **PostgreSQL:** Transparent data encryption (TDE) at database level.
  - **DynamoDB:** AWS managed encryption.
- **Encryption in transit:**
  - **TLS 1.3** for all client-facing connections.
  - **TLS 1.3** between services within AWS (via VPC endpoints or private links).
- **Client-side encryption (optional):** For high-security use cases, encrypt chunks on client before upload; server stores ciphertext. Decryption key never leaves client.

### PII / Sensitive Data
- **Data minimization:** Store only essential PII (email, display name). Avoid storing government IDs unless necessary.
- **Masking:** Hide email addresses in UI; show only first/last characters.
- **Retention:** Delete user data per GDPR "right to be forgotten" — 30-day grace period before permanent deletion.

### Abuse Prevention
- **Rate limiting:** API Gateway per-user and per-IP rate limits (token bucket).
- **Upload quotas:** Per-user storage quota enforced (soft limit → warning, hard limit → reject upload).
- **Virus scanning:** Scan uploaded chunks via ClamAV or AWS Macie before making available.
- **Abuse monitoring:** Flag accounts with unusual upload patterns (e.g., 100 GB in 1 minute).

### Audit Logging
- **Immutable audit log:** Every metadata operation (create, update, delete, share, unshare) logged to append-only table in PostgreSQL or S3.
- **Fields logged:** timestamp, userId, operation, resourceId, outcome (success/failure), IP address, user-agent.
- **Retention:** 1 year online, then archived to S3 Glacier.
- **Use cases:** Security investigation, compliance, abuse investigation, cost allocation.

---

## 10. Observability & Operations

### Metrics (Prometheus-style)

| Metric | Type | Description |
|---|---|---|
| `http_requests_total` | Counter | Total HTTP requests by method, endpoint, status code. |
| `http_request_duration_seconds` | Histogram | Request latency by endpoint (p95, p99). |
| `active_uploads` | Gauge | Number of concurrent chunk uploads. |
| `sync_lag_seconds` | Gauge | Time since last sync for each device. |
| `chunk_upload_success_total` | Counter | Successful chunk uploads. |
| `chunk_upload_failure_total` | Counter | Failed chunk uploads (retries). |
| `metadata_db_query_duration` | Histogram | PostgreSQL query latency. |
| `dynamodb_read_latency_ms` | Histogram | DynamoDB read latency. |
| `s3_put_object_duration` | Histogram | S3 put-object latency. |
| `kafka_consumer_lag` | Gauge | Consumer group lag per topic partition. |
| `search_latency_ms` | Histogram | OpenSearch query latency. |
| `error_rate` | Counter | Error rate by error code category. |

### Logging
- **Structured JSON logs** from all services: `{timestamp, service, level, requestId, message, ...}`.
- **Correlation ID:** Pass `requestId` through all hops (client → API Gateway → service → DB) for end-to-end tracing.
- **Log aggregation:** CloudWatch Logs or ELK stack (Elasticsearch + Logstash + Kibana).
- **Error logs:** Include stack trace, request payload (sanitized), and context for debugging.

### Distributed Tracing
- **OpenTelemetry** or **X-Ray** for end-to-end trace propagation.
- **Trace IDs** generated at API Gateway; propagated via headers to all downstream services.
- **Visualize:** Step Functions execution, Kafka consumer lag, service latency waterfall.
- **Key workflows traced:** Upload flow, sync flow, share flow, search flow.

### Alerting
| Condition | Severity | Action |
|---|---|---|
| p99 request latency > 5s | Critical | Page on-call, check service autoscaling, investigate DB slow queries. |
| Kafka consumer lag > 5 min | Warning | Restart consumers, add broker, investigate producer rate. |
| DynamoDB throttled requests > 10% | Warning | Auto-scaling check, consider on-demand mode. |
| S3 put-object failure rate > 5% | Critical | Check bucket permissions, network issues, retry logic. |
| Redis memory > 80% | Warning | Increase cluster size, evict keys, persist to PostgreSQL. |
| PostgreSQL replica lag > 30s | Warning | Check network, promote replica, investigate lag source. |
| Audit log write failure | Critical | Page on-call, investigate, ensure compliance logging. |

### Operational Recovery
- **Runbooks:** Documented procedures for common incidents (metadata failover, S3 bucket recovery, Kafka consumer restart).
- **Chaos testing:** Regularly terminate random instances to verify fault tolerance.
- **Backup validation:** Restore PostgreSQL from daily snapshots in staging; verify chunk integrity from S3 checksums.
- **Disaster recovery drill:** Failover to secondary region monthly; verify data consistency and DNS switch.

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|---|---|---|
| **Chunk-based sync** instead of whole-file transfer | Reduces bandwidth by 70-95% for incremental changes; enables resumable upload; enables deduplication. | Whole-file upload/download; simpler but wasteful for large files with small changes. |
| **Content-addressable chunks (SHA-256)** | Natural deduplication; same content → same chunk hash; eliminates redundant storage. | Random chunk IDs; no deduplication; higher storage cost. |
| **Client → S3 direct upload** (pre-signed URLs) | Offloads app servers; leverages S3 scalability; reduces cost; better latency for clients. | All chunks through app servers; adds hop, increases latency, limits S3 throughput. |
| **Strong consistency for metadata, eventual for chunks** | Metadata must be correct (permissions, versions); chunk data is large and can tolerate brief staleness. | Strong consistency for everything; much higher cost and complexity for chunk storage. |
| **DynamoDB for chunk metadata, PostgreSQL for file metadata** | DynamoDB: sub-ms latency at any scale, on-demand, no schema constraints. PostgreSQL: rich queries, ACID, mature tooling. | All in PostgreSQL; doesn't scale to 1.25B chunks. All in DynamoDB; loses ACID transactions for version creation. |
| **Last-write-wins conflict resolution** | Simple, sufficient for consumer use cases; users can recover from version history. | Vector clocks, operational transformation, merge UI for every edit; overkill for file storage. |
| **Kafka as event backbone** | Durable log, fan-out to multiple consumers, exactly-once semantics possible. | SNS/SQS simpler but less flexible; no replay capability; fan-out limited. |

### Alternatives Considered

1. **Entire file sync (no chunking):**
   - Pros: Simpler implementation, no chunk management.
   - Cons: Must re-upload entire file for any change; bandwidth waste; poor UX on slow connections; no resumability.

2. **Server-side chunk management vs client-side:**
   - Pros of server-side: Centralized control, easier auditing.
   - Cons: Higher latency (client waits for server to compute hashes); more compute on server; harder to parallelize.

3. **MySQL vs PostgreSQL for metadata:**
   - Pros of MySQL: Familiar, simpler deployments.
   - Cons: Less rich JSON support, weaker ACID for complex version graphs, fewer extensions for large-scale metadata.

4. **Redis-only metadata (no persistent DB):**
   - Pros: Extremely fast.
   - Cons: No durability; data lost on restart; no query capabilities; not suitable as system of record.

5. **Erasure coding vs replication (3x) for chunk storage:**
   - Pros of erasure coding: 50% storage savings vs 3x replication.
   - Cons: Higher CPU for encode/decode; slower read (must reconstruct missing pieces); complex recovery.

6. **Real-time WebSocket sync vs polling:**
   - Pros of WebSocket: Instant notifications, lower latency.
   - Cons: More complex infrastructure (long-lived connections, scaling); network overhead; fallback needed for unreliable networks.

### Bottlenecks & Limitations

- **Metadata write throughput:** PostgreSQL can become bottleneck for high-create workloads (many new files). Mitigation: batch writes, connection pooling, partitioning, eventual move to specialized DB.
- **Small file overhead:** 100B chunks of 4 MB minimum means even 1 KB file uses 4 MB storage. Mitigation: aggregate small files into containers (ZIP/TAR) before storing as single chunk.
- **Cross-region latency:** Sync latency higher across regions. Mitigation: regional metadata caches, accept eventual consistency across regions.
- **Search on large binary content:** OCR and full-text search on terabytes of files. Mitigation: index only metadata + file names; use OpenSearch with ILM; offload to specialized service for content search.

### Future Improvements

- **Client-side encryption:** Zero-knowledge privacy; user holds decryption keys.
- **Federated sharing:** Share files with users on other cloud storage platforms (Open standard).
- **AI-powered search:** Automatic tagging, OCR, content summarization.
- **Block-level deduplication:** Beyond content hash — detect similar files, delta encoding for sync.
- **Global namespace:** Unified file IDs across all users (like Google Drive's internal namespace).
- **Immutable file versions:** Legal hold, compliance retention policies.
- **Serverless-native:** Entirely on Lambda + Step Functions + DynamoDB + S3 (event-driven architecture).

---

## Interview Summary

### Core Architectural Decisions

1. **Chunk-based content-addressable storage** — Enables deduplication, resumable sync, and efficient bandwidth usage. The 4 MB chunk size balances overhead and granularity for typical file modifications.

2. **Dual-database pattern** — PostgreSQL for ACID metadata (files, versions, shares) + DynamoDB for fast chunk metadata and scale. Each stores what it's best at.

3. **Client → S3 direct upload via pre-signed URLs** — Bypasses application servers, reduces costs, improves latency, and leverages S3's inherent scalability and durability.

4. **Strong metadata consistency + eventual chunk consistency** — Ensures correct permissions and versioning while allowing the system to scale to exabytes of chunk data without consistency becoming the bottleneck.

5. **Kafka event backbone** — Decouples services, enables fan-out to sync/search/analytics, provides replay capability for recovery, and supports the offline-first sync protocol.

### Biggest Technical Challenges

1. **Offline conflict resolution** — When users edit the same file on different devices without network connectivity, determining which changes win without complex merge UIs. The chosen approach (last-write-wins + conflict copy) balances simplicity with user control.

2. **Sync latency vs server load** — Notifications vs polling trade-off. Real-time WebSocket sync provides instant updates but adds infrastructure complexity; polling is simpler but introduces latency. The hybrid approach (push when online, pull on sync API) works well.

3. **Global scalability of metadata** — Supporting 100M users with billions of chunks requires careful data model design and database partitioning. The DynamoDB + PostgreSQL split, combined with content-hash-based routing, scales horizontally.

4. **Durability at massive scale** — 11 nines of durability across exabytes of data requires thoughtful replication, erasure coding considerations, and cross-region protection.

### Key Trade-offs

1. **Sync complexity vs simplicity** — Chunk-based content-addressable storage adds implementation complexity but saves massive bandwidth and enables offline-first experiences.

2. **Consistency model** — Strong consistency for metadata ensures correctness but adds coordination cost; eventual consistency for chunks reduces latency and cost but requires client-side hash verification.

3. **Search capability vs storage cost** — Full-text search (OpenSearch) adds infrastructure cost and complexity; keyword-only search is simpler but less powerful.

4. **Real-time sync vs operational complexity** — WebSocket-based instant notifications vs periodic polling. The added infrastructure for WebSocket management must be weighed against the UX benefit.

### Potential Follow-up Questions

1. **How do you handle version conflicts in collaborative editing scenarios?**
   - Currently, conflict copies are created and users manually resolve. For real-time collaborative editing, would need OT or CRDT approach.

2. **What is the cost per user at scale, and how does deduplication impact it?**
   - With 30% deduplication, effective storage per user drops from 50 GB to ~35 GB. At $0.023/GB/month S3, that's ~$8/user/year vs $11.50 without dedupe.

3. **How would you modify this design for ransomware recovery?**
   - Immutable snapshots of S3 (Object Lock), daily PostgreSQL snapshots, version history retention > 30 days, and rapid restore playbook.

4. **Can this design support FUSE-like mountable file system?**
   - Yes, a FUSE client could use the sync API to present cloud files as local filesystem, with on-demand chunk fetching. Would need cache and offline support.

5. **How does the design change for video/media files specifically?**
   - Video files use larger chunk sizes (e.g., 10 MB), pre-processing (transcoding), and CDN delivery (CloudFront) instead of direct download from S3. Metadata includes duration, format, thumbnail.