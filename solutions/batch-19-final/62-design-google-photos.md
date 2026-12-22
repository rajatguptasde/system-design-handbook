# 62-design-google-photos

## 1. Problem Understanding

**Problem Statement:**
Design a system similar to Google Photos — a platform for storing, organizing, searching, and sharing personal photos and videos. The system must handle billions of photos, support rich search capabilities (faces, objects, locations), automatic organization into albums, and sharing with friends and family. It should provide an intuitive user experience for managing personal media collections while ensuring privacy and security.

**Clarifying Questions:**
1. What is the expected scale — number of users, photos per user, total photos?
2. What types of search should be supported — face recognition, object detection, location search, text in images?
3. What are the privacy and data retention requirements?
4. Should the system support video content, and if so, what video formats and durations?
5. What is the expected upload rate — photos per second, videos per second?
6. Should the system support real-time collaboration on albums?
7. What are the target latency requirements for search and retrieval?
8. Should the system support live photos and RAW image formats?
9. What level of consistency is required — eventual or strong?
10. Should the system support offline access and sync?

**Scope & Assumptions:**
- **In Scope:** Photo/video storage, face/object/location search, album creation and management, sharing with collaborators, basic editing (crop, filter), AI-assisted features (auto-albums, memories), cross-device sync, trash/backup recovery
- **Out of Scope:** Advanced video editing, professional photo editing workflows, commercial stock photo storage, integration with external printing services, AI video generation, AR/VR media support
- **Assumptions:** Users have 1,000-10,000 photos/videos on average; photos are up to 20MB each; videos up to 1GB each; face recognition is optional/opt-in; location data is GPS-tagged when available

**Actors / User Roles:**
- **End User:** Uploads, organizes, searches, and shares their personal photo collection
- **Admin:** System administration, storage management, policy enforcement
- **Moderator:** Content moderation for shared albums (if applicable)
- **ML Service:** Face recognition, object detection, location enrichment

---

## 2. Requirements

### Functional Requirements (FR)

| # | Requirement |
|---|---|
| FR1 | Users can upload photos and videos from devices |
| FR2 | System automatically extracts metadata (EXIF, faces, objects, locations) |
| FR3 | Users can search by face, object, location, and text within images |
| FR4 | Users can create, rename, and delete albums |
| FR5 | Users can share albums with specific people (collaborative sharing) |
| FR6 | System suggests albums and memories based on time/location/people |
| FR7 | Users can edit photos (crop, filter, adjust) |
| FR8 | System supports trash/backup with recovery |
| FR9 | Users can download their data |
| FR10 | API access for upload, search, and management |

### Non-Functional Requirements (NFR)

| Category | Requirement |
|---|---|
| **Performance** | Photo upload: < 5 seconds for 10MB photo; Search: < 2 seconds |
| **Scalability** | Support 1 billion users, 10+ billion photos; 10M+ daily uploads |
| **Availability** | 99.99% uptime for upload and search; 99.999% for data durability |
| **Latency** | Upload: < 5s; Search: < 2s; Album operations: < 1s |
| **Consistency** | Eventual consistency for search indexes; strong consistency for user data |
| **Durability** | 11 nines (99.999999999%) durability for stored photos |
| **Security** | End-to-end encryption for shared content; PII protection; role-based access |
| **Reliability** | Graceful degradation; no data loss on node failures |

### Out of Scope
- Professional RAW photo editing
- Commercial stock photo marketplace
- Video transcoding to multiple formats
- Real-time collaborative photo editing
- Print order integration

---

## 3. Capacity Estimation

### User / Traffic Estimation

| Metric | Estimate | Calculation |
|---|---|---|
| **DAU** | 500M | 20% of 2.5B monthly active users |
| **MAU** | 2.5B | Based on Google Photos scale |
| **Monthly Active Uploads** | 200M | 80 photos per MAU per month |
| **Daily Active Uploads** | 6.7M | 200M / 30 |
| **Peak Upload Rate** | 100K photos/sec | 10x average during holidays/events |
| **Concurrent Users** | 200M | 40% of DAU |

### Storage Estimation

| Metric | Estimate | Calculation |
|---|---|---|
| **Avg Photo Size** | 5 MB | Mix of mobile photos (3MB) and RAW (20MB) |
| **Avg Video Size** | 200 MB | 1-min video at 1080p |
| **Photos per User** | 5,000 avg | 5 years × 1K/month |
| **Total Daily Data** | 33 TB | 6.7M uploads × 5MB avg |
| **Total Annual Data** | 12 PB | 33 TB × 365 |
| **10-Year Total** | 120 PB | 12 PB × 10 |
| **Storage per User** | 25 GB | 5K photos × 5MB |

### Read / Write Ratio

| Ratio | Value |
|---|---|
| **Write : Read** | 1 : 5 | More reads than writes (browsing, search) |
| **Daily Reads** | 33M | 6.7M writes × 5x read amplification |
| **QPS (Peak)** | 50K | 100K photos/sec ÷ 2 (read/write split) |
| **QPS (Average)** | 10K | 50K ÷ 5 peak factor |

### Bandwidth Estimation

| Direction | Estimate |
|---|---|
| **Ingress (Daily)** | 33 TB | Upload data |
| **Egress (Daily)** | 165 TB | Downloads + search results × 5x |
| **Monthly Ingress** | ~1 PB | 33 TB × 30 |
| **Monthly Egress** | ~5 PB | 165 TB × 30 |

### Key Observations
- Storage grows linearly with user base; 12 PB/year requires distributed object storage
- Read-heavy workload (5:1 ratio) favors read replicas and caching
- Peak uploads during holidays require auto-scaling ingest pipeline
- Bandwidth egress is 5x ingress due to frequent photo browsing

---

## 4. API Design

### API Endpoints

| Endpoint | Method | Description | Auth |
|---|---|---|---|
| `/upload` | POST | Upload photo/video with metadata | OAuth 2.0 |
| `/search` | POST | Search photos by face, object, location, text | OAuth 2.0 |
| `/albums` | GET | List user's albums | OAuth 2.0 |
| `/albums` | POST | Create new album | OAuth 2.0 |
| `/albums/{albumId}` | GET | Get album details | OAuth 2.0 |
| `/albums/{albumId}/photos` | GET | List photos in album | OAuth 2.0 |
| `/albums/{albumId}/photos` | POST | Add photo to album | OAuth 2.0 |
| `/share` | POST | Share album with users | OAuth 2.0 |
| `/share/{shareId}` | GET | View shared album | OAuth 2.0 / Public token |
| `/assistant` | POST | Ask photo-related questions | OAuth 2.0 |
| `/photos/{photoId}` | GET | Get photo metadata | OAuth 2.0 |
| `/photos/{photoId}` | PUT | Update photo metadata (tags, location) | OAuth 2.0 |
| `/photos/{photoId}/edit` | POST | Apply edit/crop/filter | OAuth 2.0 |
| `/faces/{faceId}` | GET | Find all photos with this face | OAuth 2.0 |
| `/locations/{locationId}` | GET | Find photos from this location | OAuth 2.0 |

### Request/Response Examples

**Upload Request:**
```json
{
  "userId": "user_123",
  "title": "Beach sunset",
  "fileSize": 4500000,
  "mimeType": "image/jpeg",
  "location": {"lat": 37.7749, "lon": -122.4194},
  "timestamp": "2024-01-15T10:30:00Z"
}
```

**Upload Response:**
```json
{
  "photoId": "photo_98765",
  "uploadUrl": "https://s3.amazonaws.com/...",
  "metadata": {
    "width": 3000,
    "height": 2000,
    "sha256": "abc123..."
  }
}
```

**Search Request:**
```json
{
  "query": "people: John, location: Paris, object: cat",
  "filters": {"dateRange": {"start": "2024-01-01", "end": "2024-12-31"}},
  "pageSize": 20,
  "pageToken": "next_page_token"
}
```

**Search Response:**
```json
{
  "results": [
    {"photoId": "photo_98765", "score": 0.95, "highlights": ["John", "Paris"]},
    {"photoId": "photo_11223", "score": 0.87, "highlights": ["cat"]}
  ],
  "nextPageToken": "next_page_token"
}
```

**Share Request:**
```json
{
  "albumId": "album_456",
  "emails": ["friend1@example.com", "friend2@example.com"],
  "permissions": ["view", "contribute"]
}
```

### Authentication / Authorization
- **OAuth 2.0** with Google ID tokens for user authentication
- **Fine-grained access control:** Users can only access their own photos unless shared
- **Share tokens:** Time-limited, single-use URLs for shared albums
- **Rate limiting:** 100 requests/min per user, 1000 requests/min per IP

### Pagination / Filtering
- **Cursor-based pagination** using last seen photo timestamp/ID
- **Filters:** dateRange, mediaType (photo/video), faceId, objectId, locationId
- **Sort:** recency, relevance, oldest, most shared

### Idempotency
- **Upload:** Client-generated `clientToken` ensures exactly-once upload
- **Search:** Stateless queries; idempotent by nature
- **Share:** Idempotent share creation with duplicate email detection

### Error Handling

| Error Code | Situation | Response |
|---|---|---|
| 400 | Invalid request payload | Error details, validation errors |
| 401 | Unauthorized / Invalid token | "Authentication required" |
| 403 | Forbidden - user cannot access resource | "Access denied" |
| 404 | Photo/album not found | "Resource not found" |
| 409 | Conflict - duplicate album name | "Album name already exists" |
| 413 | Payload too large | "File size exceeds limit" |
| 429 | Rate limit exceeded | "Too many requests, retry after X seconds" |
| 500 | Internal server error | "Service unavailable, retry" |
| 503 | Service maintenance | "Service temporarily unavailable" |

---

## 5. Data Model & Database Design

### Core Entities

| Entity | Fields | Store |
|---|---|---|
| **Photo** | `photoId`, `userId`, `title`, `mimeType`, `width`, `height`, `sha256`, `fileSize`, `uploadTimestamp`, `exifData`, `status` (active/trash) | DynamoDB |
| **Album** | `albumId`, `userId`, `name`, `description`, `coverPhotoId`, `isPublic`, `collaborators` | DynamoDB |
| **Face** | `faceId`, `photoId`, `userId`, `boundingBox`, `embedding` (128-dim float) | DynamoDB + SageMaker |
| **Object** | `objectId`, `photoId`, `userId`, `bbox`, `label`, `confidence` | Elasticsearch |
| **Location** | `locationId`, `lat`, `lon`, `accuracy`, `photoCount` | DynamoDB |
| **Share** | `shareId`, `albumId`, `ownerId`, `email`, `permission`, `createdAt`, `expiresAt` | DynamoDB |
| **SearchIndex** | `photoId`, `embedding` (512-dim), `objectLabels`, `locationId`, `textTokens` | OpenSearch |
| **UserPreference** | `userId`, `autoAlbum`, `memoriesEnabled`, `privacySettings` | Redis / DynamoDB |

### Database Selection Rationale

| Store | Purpose | Why |
|---|---|---|
| **DynamoDB** | Primary data (photos, albums, faces, locations, shares) | Single-digit millisecond latency, automatic scaling, strong consistency for user data, TTL for trash recovery |
| **Elasticsearch** | Full-text and vector search | Powerful relevance scoring (BM25), faceted search, hybrid keyword+vector search, near real-time |
| **S3** | Raw photo/video storage | Unlimited scalability, 11 nines durability, cost-effective, pre-signed URLs for upload/download |
| **Redis** | Caching, session management, TTL operations | Sub-millisecond latency, pub/sub for invalidation, auto-expiry for temp data |
| **SageMaker** | ML model training/hosting | Managed TensorFlow/PyTorch, batch inference for face recognition, model versioning |
| **OpenSearch** | Hybrid search (keyword + vector) | HNSW vector search, BM25 full-text, filtering, aggregation, percolation |

### Schema Design

**Photo Table (DynamoDB):**
| Partition Key | Sort Key | Attributes |
|---|---|---|
| `userId` | `photoId` | `title`, `mimeType`, `width`, `height`, `sha256`, `fileSize`, `uploadTimestamp`, `exifData` (map), `status`, `trashAt` |

**GSI for Search:**
- `GSI1PK`: `searchIndex`
- `GSI1SK`: `photoId::timestamp`
- Attributes: `embedding` (stored as vector), `objectLabels`, `locationId`, `textTokens`

**Album Table (DynamoDB):**
| Partition Key | Sort Key | Attributes |
|---|---|---|
| `userId` | `albumId` | `name`, `description`, `coverPhotoId`, `isPublic`, `collaborators` (set), `createdAt` |

**Face Embeddings:**
- 128-dimensional float vectors extracted by Rekognition/MobileNet
- Stored in DynamoDB as binary attribute
- Used for nearest-neighbor search via OpenSearch

**Object Labels:**
- Extracted by TensorFlow Lite / Rekognition
- Stored as tags in Elasticsearch with confidence scores
- Enables object-based search (e.g., "find all photos with cats")

### Indexing Strategy

| Index Type | Purpose |
|---|---|
| **Local Secondary Index (LSI)** | Queries within same userId (e.g., user's albums) |
| **Global Secondary Index (GSI)** | Cross-user search, sharing queries |
| **OpenSearch Inverted Index** | Full-text search on labels, locations, dates |
| **OpenSearch HNSW Vector Index** | Nearest-neighbor search on face embeddings |
| **DynamoDB GSI on status** | Trash/active photo filtering |

### Partitioning / Sharding Strategy

- **Photo partitioning by `userId`**: Each user's photos are co-located in DynamoDB
- **Search index sharding by hash of embedding space**: Distributes vector space across OpenSearch nodes
- **Album metadata partitioned by `userId`**: Ensures user's albums on single node (typically)
- **Cross-user queries**: Fan-out to all shards, merge results with score normalization

### Data Lifecycle

- **Upload:** Photo written to S3, metadata to DynamoDB, triggers metadata extraction
- **Active Period:** Photo visible in all searches, albums
- **Trash:** Photo marked `status=trash`, `trashAt` timestamp set
- **30-day retention:** Photos in trash auto-deleted after 30 days
- **Backup:** Daily S3 snapshot; DynamoDB point-in-time recovery
- **Archival:** Photos not accessed for 2 years moved to S3 Glacier

---

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    Client[Client / Mobile App] -->|HTTPS/API Gateway| API[API Gateway]
    API -->|Auth & Rate Limit| Auth[Auth Service]
    API -->|Route| ML[ML Service]
    API -->|Route| StorageSvc[Storage Service]
    API -->|Route| SearchSvc[Search Service]
    API -->|Route| AlbumSvc[Album Service]
    API -->|Route| ShareSvc[Share Service]
    
    ML -->|Face Embeddings| EmbeddingGen[Embedding Generator]
    ML -->|Object Labels| LabelGen[Label Generator]
    ML -->|Location Enrichment| LocationSvc[Location Service]
    
    StorageSvc -->|Store| S3[S3 Object Storage]
    StorageSvc -->|Metadata| DynamoDB[(DynamoDB)]
    
    SearchSvc -->|Vector Search| OpenSearch[(OpenSearch)]
    SearchSvc -->|Text Search| OpenSearch
    
    AlbumSvc -->|Manage| DynamoDB
    ShareSvc -->|Manage| DynamoDB
    
    Auth -->|Tokens| Redis[(Redis Cache)]
    SearchSvc -->|Cache| Redis
    StorageSvc -->|Cache| Redis
    
    ML -->|Model Training| SageMaker[SageMaker]
    SageMaker -->|Deployed Models| MLService
    
    Note[Notifications] -->|Push| FCM[FCM / APNs]
    FCM -->|Notify| Client
```

### Architecture Diagram (AWS-Specific)

```mermaid
graph TB
    Client[Mobile/Web Client] -->|HTTPS| APIGW[API Gateway]
    APIGW -->|Cognito Auth| Auth[Cognito User Pool]
    APIGW -->|Route Requests| Service[Lambda + Service Mesh]
    
    Service -->|Upload| S3[S3: Photo/Video Storage]
    Service -->|Metadata| DynamoDB[(DynamoDB: Photos, Albums, Faces, Shares)]
    Service -->|Search| OpenSearch[(OpenSearch: Vector + Text Search)]
    Service -->|Cache| ElastiCache[(ElastiCache Redis: Session, Frequently Accessed)]
    Service -->|ML| SageMaker[SageMaker: Face/Object Inference]
    Service -->|Events| EventBridge[EventBridge]
    Service -->|Workflow| StepFn[Step Functions]
    
    S3 -->|CDN| CloudFront[CloudFront: Global Content Delivery]
    CloudFront -->|Cache Hit| Client
    
    OpenSearch -->|Hybrid Search| OpenSearchDomain
    OpenSearch -->|Cache| ElastiCache
    
    SageMaker -->|Batch Inference| ModelEndpoint[SageMaker Endpoint]
    ModelEndpoint -->|Embeddings| Service
    
    EventBridge -->|Route| Lambda[Lambda Functions]
    StepFn -->|Orchestrate| Lambda
    
    Auth -->|Tokens| Cognito
    
    Note[Monitoring] -->|Metrics| CloudWatch
    Note[Logging] -->|Logs| CloudWatch Logs
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| **API Gateway** | Entry point, request validation, auth, rate limiting, routing |
| **Cognito** | User authentication, token issuance, MFA, social login |
| **Lambda** | Request processing, metadata extraction, trigger handlers |
| **S3** | Durable object storage, serving via CloudFront, pre-signed URLs |
| **DynamoDB** | Photo metadata, album management, face embeddings, shares |
| **OpenSearch** | Hybrid search (keyword + vector), faceted search, ranking |
| **ElastiCache Redis** | Session cache, frequently accessed photo metadata, TTL operations |
| **SageMaker** | Face recognition training, batch inference, model hosting |
| **EventBridge** | Event routing, cross-service communication |
| **Step Functions** | Workflow orchestration (upload pipeline, share workflow) |
| **CloudFront** | Global CDN for fast photo delivery, cache invalidation |
| **FCM/APNs** | Push notifications for shares, memories, collaborations |

### Communication Patterns

- **Synchronous (API calls):** Upload confirmation, search queries, album operations
- **Asynchronous (Events):** Photo processing completion, face detection results, share notifications
- **Streaming:** Real-time updates for collaborative albums (via WebSocket / SSE)
- **Polling:** Thumbnail preview generation status (every 5 seconds)

### Request / Data Flow: Photo Upload

```
Client --> API Gateway --> Lambda (UploadHandler)
  |
  |-- S3 Presigned URL --> Client uploads directly to S3
  |
  |-- DynamoDB Write (photo metadata)
  |
  |-- S3 Event --> EventBridge --> Step Functions (ProcessingWorkflow)
  |
  |-- Rekognition (async) --> Face embeddings --> OpenSearch
  |
  |-- TensorFlow Lite (async) --> Object labels --> Elasticsearch
  |
  |-- Response: photoId, uploadUrl
```

**Upload Flow Details:**
1. Client requests upload URL from API Gateway → Lambda
2. Lambda generates pre-signed S3 URL (valid 5 min) and writes minimal metadata to DynamoDB
3. Client uploads photo directly to S3 (multipart upload for >5MB)
4. S3 event notification → EventBridge → Step Functions workflow
5. Workflow triggers:
   - Rekognition async analysis → face embeddings → stored in DynamoDB + OpenSearch
   - TensorFlow Lite inference → object labels → stored in Elasticsearch
   - EXIF metadata extraction → location enrichment
6. Completion notification → client notified (FCM/APNs)
7. Search index updated; album suggestions computed

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Photo Search by Face

```
User enters search: "Find photos of John"
       |
       v
API Gateway → Lambda (SearchHandler)
       |
       v
OpenSearch Hybrid Search:
  1. Keyword search on "John" in text tokens
  2. Vector search on face embedding of query (if user provides sample)
  3. Merge results with reciprocal rank fusion
       |
       v
DynamoDB fetch photo metadata for matched photoIds
       |
       v
Return thumbnails + scores to client
```

**Search Algorithm:**
- **Keyword match:** BM25 scoring on object labels, location names, album titles
- **Vector search:** HNSW index on 512-dim embeddings (projected from 128-dim face embeddings)
- **Hybrid scoring:** `finalScore = 0.6 * vectorScore + 0.4 * BM25Score`
- **Filtering:** Date range, media type, user ownership
- **Pagination:** Cursor-based after initial K=20 results

**Latency Breakdown:**
- OpenSearch query: 40-60ms (local shard) + 20-40ms (merge)
- DynamoDB get: 5-10ms per photo
- Total: ~200ms for 20 results (well under 2s SLA)

### Core Workflow: Album Sharing

```
User shares album with email: friend@example.com
       |
       v
API Gateway → Lambda (ShareHandler)
       |
       v
1. Validate owner permission (DynamoDB check)
2. Create Share record in DynamoDB:
   - shareId, albumId, ownerId, email, permission (view/contribute)
   - expiresAt (optional, e.g., 90 days)
3. Publish EventBridge event: "album_shared"
       |
       v
EventBridge → Lambda (NotificationHandler)
       |
       v
1. Look up friend's Cognito identity
2. Send push notification via FCM/APNs
3. Email invitation with share link
       |
       v
Friend clicks link → API Gateway → Share token validation
       |
       v
DynamoDB check: shareId exists, not expired, permission granted
       |
       v
Friend can view/contribute to album
```

**Share Flow Details:**
- Share tokens are UUIDs, time-limited (default 90 days)
- Permissions: `view` (read-only), `contribute` (add/remove photos)
- Collaborative albums: Multiple contributors can add photos
- Owner can revoke share at any time → EventBridge → delete share record
- Expired shares automatically cleaned by DynamoDB TTL

### Core Workflow: Face Recognition Pipeline

```
Photo uploaded to S3
       |
       v
S3 Event → EventBridge → Step Functions
       |
       +-- Route 1: Rekognition (async)
       |     |
       |     |-- Detect faces in image
       |     |-- Generate 128-dim embedding per face
       |     |-- Store embedding in DynamoDB (photoId → faceId, embedding)
       |     |-- Index embedding in OpenSearch HNSW
       |
       +-- Route 2: TensorFlow Lite
             |
             |-- Object detection (cats, cars, etc.)
             |-- Store labels in Elasticsearch
             |-- Extract location from EXIF/GPS
             |
             +-- Route 3: Text extraction (OCR)
                   |
                   |-- Store text tokens in OpenSearch
                   |-- Enable "search within image" capability
```

**Face Recognition Details:**
- **Model:** MobileNetV2 / Rekognition Custom Model (trained on millions of faces)
- **Embedding:** 128-dimensional float vector; L2-normalized
- **Index:** OpenSearch HNSW with M=16, efSearch=50 (recall ~95%)
- **Update frequency:** Batch update every 5 minutes for new uploads
- **Fallback:** If Rekognition fails, user can manually tag faces
- **Privacy:** Embeddings stored encrypted; opt-in face grouping

### Core Workflow: Multi-Region Replication

```
Primary Region (us-east-1)
       |
       v
S3 Cross-Region Replication → Secondary Region (eu-west-1)
       |
       v
DynamoDB Global Table → us-east-1 ↔ eu-west-1 ↔ ap-southeast-1
       |
       v
OpenSearch Cross-Cluster Replication → Sync search index
       |
       v
EventBridge → Lambda → Sync workflow state
```

**Multi-Region Strategy:**
- **S3 CRR:** Automatic cross-region replication of new objects (RPO < 15 min)
- **DynamoDB Global Tables:** Multi-master with eventual consistency (RTO < 30 sec)
- **OpenSearch:** Cross-cluster replication with 1-min lag; reindex on failure
- **EventBridge:** Regional bus + cross-region routing for critical events
- **DNS-based routing:** Route 53 latency-based routing to nearest region
- **Data residency:** User can select primary region; replicas for DR only

**Failure Scenarios:**
- Region outage: Global Tables failover in < 30 sec; users redirected via Route 53
- S3 bucket corruption: Versioning + cross-region replica restores data
- DynamoDB partition failure: Global table promotion; eventual consistency window ~1 min
- OpenSearch node failure: Replica shard takes over; rebalancing during off-peak

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Strategy |
|---|---|
| **API Gateway** | Fully managed; scales to millions of req/min |
| **Lambda** | Auto-scaling based on concurrent executions (target: 1000/min) |
| **S3** | Horizontally scalable; per-prefix throughput increases automatically |
| **DynamoDB** | On-demand mode; scales linearly with traffic; partition key distribution |
| **OpenSearch** | Add nodes; shard auto-balancing; increase M/efSearch parameters |
| **ElastiCache Redis** | Cluster mode; add read replicas; scale connections |
| **SageMaker** | Auto-scaling endpoint instances; batch transform for offline |
| **CloudFront** | Edge locations globally; add more origin connections as needed |

### Load Balancing

- **API Gateway:** Regional distribution; Cognito auth at edge
- **Lambda:** Regional endpoint; internal load balancer for concurrent executions
- **S3:** Anycast DNS; request routing to nearest edge location
- **OpenSearch:** Round-robin shard allocation; awareness of node health
- **DynamoDB:** Partition key distribution; auto-split/merge partitions

### Fault Tolerance

| Failure | Mitigation |
|---|---|
| **Lambda function failure** | Retry with exponential backoff (max 3 attempts); DLQ for analysis |
| **S3 unavailability** | Multi-region replica; fallback to secondary region |
| **DynamoDB partition failure** | Global table failover; eventual consistency during switchover |
| **OpenSearch node crash** | Replica shards take over; automatic rebalancing |
| **Redis eviction** | Cache-aside pattern; always read from DB as fallback |
| **SageMaker endpoint failure** | Auto-scaling replaces instances; fallback to batch inference |
| **Region outage** | Route 53 failover; DynamoDB Global Tables; S3 CRR |

### Availability & Disaster Recovery

| Metric | Target |
|---|---|
| **RTO (Recovery Time Objective)** | < 30 minutes (region failover) |
| **RPO (Recovery Point Objective)** | < 15 minutes (S3 CRR), < 1 min (DynamoDB Global Tables) |
| **Region Failure** | Automatic failover via Route 53 + Global Tables |
| **Availability** | 99.99% (service level); 99.999% (data durability) |
| **Backup Strategy** | Daily S3 snapshots; DynamoDB PITR; OpenSearch snapshot repository |
| **DR Drill** | Monthly failover test; validate data consistency across regions |

### Performance Optimization

- **Cache Warm-up:** Frequently accessed photos pre-loaded into Redis on startup
- **Connection Pooling:** HTTP keep-alive, connection reuse across Lambda invocations
- **Batch Operations:** Bulk get/write for batch album operations (25 items per batch)
- **Prefetching:** Search suggestions pre-computed on upload (async, within 5 min)
- **Compression:** JPEG optimization on upload; WebP for thumbnails
- **Connection Multiplexing:** gRPC internal services; reduce TCP handshake overhead

### Bottleneck Analysis

| Potential Bottleneck | Mitigation |
|---|---|
| **Vector search latency** | HNSW parameter tuning; shard replication; increase efSearch for higher recall |
| **DynamoDB throttling** | Adjust partition key distribution; use on-demand mode; warm-up reads |
| **S3 request rate** | Pre-signed URLs reduce gateway bottleneck; multipart upload |
| **Elasticsearch segment merge** | Forced merge during low-traffic windows; manage indexing rate |
| **Face detection CPU** | SageMaker batch processing; async pipeline; GPU-accelerated endpoints |
| **Cross-region sync lag** | EventBridge replay; incremental sync; accept ~1-min eventual consistency |

---

## 9. Security & Data Protection

### Authentication

- **OAuth 2.0 / OpenID Connect** with Google ID tokens
- **Cognito User Pool** for social login (Apple, Facebook, Google)
- **MFA support** for high-security accounts
- **Session tokens** valid for 1 hour; refresh via OAuth refresh grant

### Authorization

- **Resource-level ACLs:** Each photo/album/share has ownerId; access checked on every request
- **Permission model:**
  - `OWNER`: Full control (create, edit, delete, share)
  - `CONTRIBUTOR`: Add/remove photos from shared album
  - `VIEWER`: Read-only access to shared album
- **Public share links:** Time-limited, single-use tokens; no authentication required

### Data Encryption

| State | Encryption |
|---|---|
| **At Rest** | S3 SSE-KMS (AWS KMS key per region); DynamoDB encryption at rest; OpenSearch TLS + index encryption |
| **In Transit** | TLS 1.3 for all client-facing connections; internal mTLS between services |
| **Client-Side** | Optional optional: photos encrypted on device before upload (AES-256); decryption key never sent to server |

### PII / Sensitive Data

- **Face embeddings:** Stored encrypted; used only for internal search; never exposed in APIs
- **Location data:** GPS coordinates; users can opt-out of location tagging
- **Email addresses:** Hashed in DynamoDB; used only for share invitations
- **Metadata:** EXIF data stripped of GPS before storage; users can opt-in

### Abuse Prevention

- **Rate limiting:** 100 uploads/min per user, 1000 searches/min per user
- **Spam prevention:** Limit shared albums to 100 collaborators per album
- **Content moderation:** Automated detection of inappropriate content (Rekognition moderation labels)
- **Upload limits:** Max 100 photos per batch; max 10GB per user per day
- **Bot detection:** CAPTCHA on suspicious activity; IP-based throttling

### Audit Logging

- **CloudTrail:** All API calls logged with caller identity, timestamp, event name
- **Custom audit table:** DynamoDB table tracking:
  - Photo uploads/deletions
  - Share creation/revocation
  - Search queries (anonymized, no PII)
  - Failed auth attempts
- **Retention:** 1 year for audit logs; 30 days for operational logs
- **Immutable:** Logs write-once to S3 with Object Lock; cannot be altered

---

## 10. Observability & Operations

### Metrics

| Category | Metric | Unit | Description |
|---|---|---|---|
| **Traffic** | `photos_uploaded_total` | counter | Total photos uploaded (per day) |
| | `search_queries_total` | counter | Total search queries (per hour) |
| | `album_operations_total` | counter | Create, rename, delete, share operations |
| | `active_users_daily` | gauge | DAU count |
| **Latency** | `upload_latency_seconds` | histogram | Photo upload end-to-end latency |
| | `search_latency_seconds` | histogram | Search query latency (p95 < 2s) |
| | `api_latency_seconds` | histogram | API gateway request latency |
| **Error Rates** | `upload_errors_total` | counter | Upload failures (4xx + 5xx) |
| | `search_errors_total` | counter | Search failures, index errors |
| | `auth_errors_total` | counter | Authentication/authorization failures |
| **Business** | `daily_active_users` | gauge | DAU trend |
| | `storage_used_gb` | gauge | Total storage consumed |
| | `search_relevance` | gauge | User click-through rate on search results |

### Logging

- **Structured JSON logs** with correlation IDs for request tracing
- **Log categories:**
  - `api-gateway`: Incoming requests, response status, latency
  - `lambda`: Function execution, errors, duration
  - `s3`: Object operations, storage class changes
  - `dynamodb`: Read/write capacity units, throttling, errors
  - `opensearch`: Query latency, shard health, index events
  - `sagemaker`: Model inference latency, errors, resource usage
- **Correlation ID:** Generated at API Gateway; propagated through all services
- **Retention:** 30 days hot storage (CloudWatch), 1 year archived (S3 Glacier)

### Distributed Tracing

- **X-Ray enabled** for all Lambda functions and API Gateway requests
- **Trace IDs** propagated across service boundaries (Lambda → DynamoDB, OpenSearch)
- **Subsegments** for:
  - S3 object operations
  - DynamoDB get/write calls
  - OpenSearch search queries
  - SageMaker inference calls
  - EventBridge event processing
- **Visualization:** CloudWatch Dashboards; can also export to Jaeger/Grafana

### Alerting

| Condition | Alert | Severity |
|---|---|---|
| **Error rate > 1%** | "High error rate in service" | Critical |
| **P95 latency > 2s** | "Search latency degradation" | Warning |
| **DynamoDB throttling > 50%** | "DynamoDB capacity pressure" | Warning |
| **S3 error rate > 0.1%** | "Storage service issues" | Critical |
| **OpenSearch cluster health red** | "Search index unavailable" | Critical |
| **Redis memory > 80%** | "Cache memory pressure" | Warning |
| **Custom:** No uploads for 10 min (off-hours) | "Possible outage" | Info |

### Operational Recovery

- **Runbooks** for common incidents:
  - *High search latency:* Check OpenSearch cluster health, shard allocation, recent index changes
  - *Upload failures:* Verify S3 bucket permissions, Lambda concurrency, DLQ messages
  - *DynamoDB throttling:* Review partition key distribution, consider on-demand mode
  - *Region failover:* Route 53 configuration check, Global Tables promotion validation
- **Chaos testing** monthly: Terminate random Lambda instances, simulate S3 latency, verify resilience
- **Disaster recovery drill** quarterly: Full region failover, data consistency validation, cutover plan execution

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| # | Decision | Rationale |
|---|---|---|
| **1** | **S3 + DynamoDB + OpenSearch split** | S3 for cheap durable storage, DynamoDB for low-latency metadata, OpenSearch for rich search. Each excels at its domain; integration via events. |
| **2** | **HNSW vector search in OpenSearch** | HNSW gives sub-linear search over billions of vectors with controllable recall. Combined with BM25 for hybrid keyword+vector search (better than either alone). |
| **3** | **Eventual consistency for search** | Face/object indexing is async (via EventBridge); search may miss newest photos for up to 5 min. Acceptable trade-off for high write throughput. |
| **4** | **DynamoDB per-user partitioning** | Guarantees single-user data on few partitions; simplifies reasoning. Cross-user queries fan-out but are less common. |
| **5** | **SageMaker for ML, not inline** | Face recognition is CPU-intensive; offloading to managed service avoids Lambda time limits and scaling issues. |
| **6** | **Pre-signed URLs for upload** | Avoids API gateway bottleneck; clients upload directly to S3. Simpler architecture; no need for proprietary upload service. |
| **7** | **Time-limited share tokens** | Secure sharing without requiring recipient to have account; revocable; aligns with Google Photos UX. |

### Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Pure DynamoDB search** (GSIs + filtering) | Doesn't scale for vector/ similarity search; no BM25 relevance; poor UX for face/object search. |
| **Pure Elasticsearch for metadata** | Higher write latency (~50ms) vs DynamoDB (~5ms); higher cost for metadata-only workload; no per-user isolation without complex auth. |
| **Inline face recognition in Lambda** | Lambda 15-min timeout insufficient for Rekognition on large photos; cold starts add latency; scaling limits. |
| **MySQL/PostgreSQL for photo metadata** | Doesn't scale to billions of rows; write bottlenecks; no native vector search; harder horizontal scaling. |
| **Redis-only for caching** | Volatile storage; data loss risk; not suitable as primary metadata store; too expensive at scale for persistence. |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|---|---|---|
| **Search staleness (5 min)** | Newest photos may not appear in search immediately | User can "refresh" search; explicit "re-index" action; accept trade-off for write throughput |
| **Vector recall ~95%** | ~5% of face searches miss true matches | Increase efSearch parameter; periodic index rebuild; user can manually tag missed faces |
| **Cross-region lag (~1 min)** | DR region has slightly stale data | Acceptable for DR; not for active use in multiple regions simultaneously |
| **128-dim embedding space** | Limited discriminative power for very large datasets | Periodic model retraining; increase to 512-dim for power users; combine with location/text filters |
| **No real-time collaboration** | Collaborative albums have eventual consistency | Optimistic UI updates; conflict resolution on photo removal; accept ~10s lag |

### Future Improvements

- **Client-side encryption** with server-side decryption on-demand (enhanced privacy)
- **Real-time collaborative albums** with WebSocket sync (optimistic concurrency)
- **Video support improvements** - adaptive streaming thumbnails, chapter markers
- **Advanced AI features** - photo stories, automatic album creation from events, style transfer
- **Geospatial indexing** - S2 cells for faster location-based queries; heatmap generation
- **Model personalization** - user-specific face embeddings improve recall for frequent subjects
- **Cost optimization** - tiered storage (hot/warm/cold); intelligent lifecycle policies; compression formats

---

## Interview Summary

### Core Architectural Decisions

1. **S3 + DynamoDB + OpenSearch split:** Each storage service specializes in its domain (durable storage, low-latency metadata, rich search), avoiding the jack-of-all-trades anti-pattern. Integration via EventBridge enables async pipelines.

2. **HNSW vector search in OpenSearch:** Enables scalable face/object search over billions of photos. Hybrid keyword+vector search (60/40 split) gives better relevance than pure vector or pure text search.

3. **Async ML pipeline via EventBridge + Step Functions:** Offloads expensive face/object recognition to managed services (SageMaker/rekognition), keeping the critical path fast and avoiding Lambda time/cost limits.

4. **DynamoDB per-user partitioning with Global Tables:** Simplifies single-user latency guarantees while multi-region Global Tables provide DR with < 30 sec failover.

5. **Pre-signed S3 upload URLs:** Eliminates API gateway bottleneck for large file uploads; clients upload directly to S3. Simpler, more scalable, and more reliable.

### Biggest Technical Challenges

- **Vector search at scale:** Managing HNSW index memory (embeddings stored in RAM); balancing recall vs latency; handling 10M+ new embeddings daily.
- **Async indexing consistency:** Ensuring new photos become searchable within an acceptable window without blocking the upload path.
- **Cross-region data consistency:** DynamoDB Global Tables eventual consistency; OpenSearch cross-cluster replication lag; designing UX that handles stale data gracefully.
- **ML pipeline at scale:** Processing 10M+ daily uploads through face/object detection; managing SageMaker compute costs; handling model drift and retraining.

### Key Trade-offs

1. **Search staleness vs write throughput:** Async indexing means newest photos aren't immediately searchable; accepted 5-min window for >2x upload throughput.
2. **Vector recall vs cost:** Higher M/efSearch parameters increase recall but memory/cost; 95% recall chosen as product decision.
3. **Strong vs eventual consistency:** User data (albums, shares) uses strong consistency (DynamoDB); search/index data uses eventual consistency; different guarantees for different operations.
4. **Client convenience vs privacy:** Optional face grouping and location tagging; users can opt-out, reducing data quality but enhancing privacy.

### Potential Follow-up Questions

1. "How would you handle 10x traffic during Google I/O or holiday peaks?"
2. "What if users demand real-time face recognition (sub-second latency)?"
3. "How do you ensure face recognition accuracy across different ethnicities and lighting?"
4. "What if encryption keys are lost — can photos be recovered?"
5. "How would you modify this design for a 100M user vs 2B user scale?"
6. "How do you handle HEIC/RAW format photos with varying metadata?"
7. "What's the cost model at 10B photos vs 100B photos?"
8. "How would you implement people-level privacy (block someone from being tagged)?"
9. "How do you handle photo merging when users merge accounts?"
10. "What's the fallback if SageMaker becomes unavailable?"