# System Design: Google Photos

## 1. Problem Understanding

### Problem Statement
Design a cloud-based photo and video storage, organization, and sharing platform (Google Photos) that allows users to upload media from multiple devices, automatically organizes content using ML (face recognition, object detection, location clustering), enables fast search across billions of photos, supports sharing and collaboration, and provides an AI-powered assistant for creations (animations, collages, movies, memories).

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Scale** | 1B+ users, 4T+ photos/videos stored, 28B+ new uploads/week (per Google public stats) |
| **Media types** | Photos (HEIC, JPEG, RAW, PNG), Videos (MP4, MOV, HEVC), Live Photos, Motion Photos |
| **ML features** | Face grouping, object/scene classification, location clustering, text detection (OCR), duplicate detection, quality scoring |
| **Search** | Natural language ("sunset at beach 2023"), face search, object search, location search, text-in-photo search |
| **Sharing** | Partner sharing, shared albums, link sharing, conversation sharing, shared libraries |
| **Assistant** | Auto creations: animations, collages, movies, memories, stylized photos, colorization |
| **Storage tiers** | Original quality (counts against quota), Storage saver (compressed, free/unlimited historically) |
| **Platforms** | Mobile (iOS/Android), Web, Desktop uploader, TV apps, Partner integrations |
| **Privacy** | On-device ML option, face grouping opt-out, regional data residency |

### Scope & Assumptions
**In Scope:**
- Upload pipeline (resumable, chunked, deduplication)
- ML inference pipeline (face, object, location, OCR, quality)
- Search (keyword, face, object, location, text-in-photo, natural language)
- Organization (albums, shared albums, archive, trash, favorites)
- Sharing (partner, albums, links, conversations)
- Assistant creations (memories, animations, collages, movies)
- Multi-device sync, backup, and restore
- Storage management (quota, tiering, compression)

**Out of Scope:**
- Photo editing tools (filters, crop, markup) — covered by separate editor service
- Video editing (trim, stabilize) — separate service
- Printing/photo books — separate commerce service
- Google Lens visual search — separate product
- Family Link parental controls — separate platform feature

### Actors / User Roles
| Role | Description |
|------|-------------|
| **Primary User** | Uploads, views, searches, organizes, shares photos/videos |
| **Partner/Family** | Shared library access, partner sharing, shared albums |
| **Assistant (ML)** | Background processing: face grouping, object detection, creations |
| **Admin/Moderation** | Policy enforcement, copyright, CSAM detection, abuse prevention |
| **Third-party Apps** | API access via Google Photos Library API (read-only for most) |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Upload photos/videos from mobile/web/desktop with resumable, chunked upload | P0 |
| FR2 | Automatic backup from mobile devices (Wi-Fi + charging optional) | P0 |
| FR3 | Deduplication (exact + near-duplicate detection via perceptual hashing) | P0 |
| FR4 | ML pipeline: face detection/grouping, object/scene classification, location clustering, OCR | P0 |
| FR5 | Search: keyword, face, object, location, text-in-photo, natural language queries | P0 |
| FR6 | Organization: albums, shared albums, archive, trash (30-day), favorites, memories | P0 |
| FR7 | Sharing: partner sharing, shared albums, link sharing, conversation sharing | P0 |
| FR8 | Assistant creations: memories, animations, collages, movies, stylized photos | P1 |
| FR9 | Storage tiers: Original quality (quota), Storage saver (compressed) | P0 |
| FR10 | Multi-device sync with conflict resolution (last-write-wins + versioning) | P0 |
| FR11 | Download (original or compressed), bulk export (Takeout) | P0 |
| FR12 | Privacy controls: face grouping opt-out, on-device ML, regional residency | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Availability** | 99.99% (4 nines) for read path; 99.9% for write path |
| NFR2 | **Upload latency** | < 5s for 10MB photo (resumable chunked); < 30s for 1GB video |
| NFR3 | **Search latency** | p50 < 200ms, p99 < 500ms for keyword/face/object search |
| NFR4 | **ML inference latency** | Async pipeline: face grouping < 5 min, object detection < 2 min per photo |
| NFR5 | **Durability** | 99.999999999% (11 nines) for stored media; 99.9999% for metadata |
| NFR6 | **Scalability** | Handle 28B uploads/week peak; 100M+ concurrent users |
| NFR7 | **Consistency** | Eventual consistency for ML metadata (< 5 min); strong consistency for user actions (albums, shares) |
| NFR8 | **Data residency** | User data stored in selected region (US, EU, Asia) per policy |
| NFR9 | **Cost efficiency** | Tiered storage (hot/warm/cold); compression for storage saver; deduplication savings > 20% |

### Out of Scope
- Real-time collaborative editing of photos (not a Google Photos feature)
- Video transcoding for adaptive streaming (stored as-is, served via range requests)
- Social features (likes, comments, follows) — only sharing/conversations
- AR/VR/3D photo formats — not currently supported
- Professional RAW workflow (Lightroom integration) — separate product

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Source/Derivation |
|--------|-------|-------------------|
| **Total Users (MAU)** | 1.5B | Google public stats (2023) |
| **Daily Active Users (DAU)** | 500M | ~33% of MAU |
| **Peak Concurrent Users** | 100M | ~20% of DAU |
| **Photos/Videos Stored** | 4T+ | Google I/O 2023 |
| **Weekly Uploads** | 28B | Google I/O 2023 (~4B/day) |
| **Daily Uploads** | 4B | 28B / 7 |
| **Upload QPS (avg)** | 46,300 | 4B / 86,400s |
| **Upload QPS (peak)** | 150,000 | 3.2x avg (diurnal + events) |
| **Search QPS (avg)** | 500,000 | ~1 search/DAU/day |
| **Search QPS (peak)** | 2M | 4x avg |
| **ML Inference Jobs/day** | 4B (1 per upload) + re-processing | 1:1 with uploads |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| **Read (view, search, thumbnail, metadata)** | 95% | Heavy read: thumbnails, search results, album views |
| **Write (upload, album edits, sharing, ML metadata updates)** | 5% | Uploads dominate writes; ML updates are async background |

### Storage Estimation
| Parameter | Value | Calculation |
|-----------|-------|-------------|
| **Avg photo size (original)** | 5 MB | Mix of phone cameras (12-50MP) |
| **Avg video size (original)** | 200 MB | Mix of 1080p/4K, avg 2 min |
| **Photo:Video ratio** | 90:10 | By count |
| **Daily new storage (original)** | 4B × (0.9×5MB + 0.1×200MB) = 98 PB/day | 4B uploads/day |
| **Daily new storage (storage saver)** | ~30 PB/day | ~70% compression (photos 1.5MB, videos 60MB) |
| **Annual growth (original)** | 35 EB/year | 98 PB × 365 |
| **Annual growth (storage saver)** | 11 EB/year | 30 PB × 365 |
| **Total stored (4T items, mixed tiers)** | ~10-15 EB | Historical accumulation + compression |
| **Deduplication savings** | 20-30% | Perceptual hashing + exact hash matching |
| **Thumbnail storage (3 sizes)** | ~5% of original | 256px, 512px, 1024px variants |

### Bandwidth Estimation
| Direction | Avg | Peak | Notes |
|-----------|-----|------|-------|
| **Ingress (uploads)** | 98 PB/day = 9 Gbps | 30 Gbps | Chunked uploads, resumable |
| **Egress (views, downloads, search thumbnails)** | 500 PB/day = 46 Gbps | 200 Gbps | CDN serves 99%+; origin sees < 1% |
| **Inter-region replication** | 10 PB/day | 20 PB/day | Multi-region active-active for metadata |

### Key Observations Influencing Architecture
1. **Write path is upload-heavy but async-friendly** — ML processing, indexing, thumbnails can be decoupled via queues
2. **Read path is thumbnail/search-heavy** — CDN + edge caching critical; metadata DB must handle 500K QPS
3. **ML pipeline is the compute bottleneck** — 4B inferences/day requires massive GPU/TPU fleet; must be horizontally scalable
4. **Storage cost dominates** — Deduplication, tiering (hot/warm/cold), compression essential
4. **Search requires multi-modal index** — Text (OCR), vector (face/object embeddings), geo (location), temporal
5. **Multi-region active-active needed** — Data residency laws (GDPR) + latency for global users

---

## 4. API Design

### API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/v1/mediaItems:batchCreate` | Initiate resumable upload session (returns upload tokens) |
| `PUT` | `/v1/upload/{uploadToken}/chunks/{chunkIndex}` | Upload chunk (pre-signed URL to object storage) |
| `POST` | `/v1/mediaItems:commit` | Commit upload, trigger ML pipeline |
| `GET` | `/v1/mediaItems/{mediaItemId}` | Get media metadata + download URLs |
| `GET` | `/v1/mediaItems:search` | Search media (filters: date, mediaType, albumId, features) |
| `POST` | `/v1/mediaItems:search` | Natural language search (body: `{query: "sunset beach 2023"}`) |
| `GET` | `/v1/albums` | List user albums |
| `POST` | `/v1/albums` | Create album |
| `POST` | `/v1/albums/{albumId}:batchAddMediaItems` | Add media to album |
| `POST` | `/v1/sharedAlbums` | Create shared album |
| `POST` | `/v1/sharedAlbums/{albumId}:join` | Join shared album |
| `POST` | `/v1/sharedAlbums/{albumId}:leave` | Leave shared album |
| `POST` | `/v1/partnerSharing:create` | Invite partner for sharing |
| `GET` | `/v1/faceGroups` | List face groups (people/pets) |
| `GET` | `/v1/faceGroups/{faceGroupId}/mediaItems` | Get media for a face group |
| `POST` | `/v1/faceGroups/{faceGroupId}:merge` | Merge two face groups |
| `POST` | `/v1/faceGroups/{faceGroupId}:rename` | Label face group (name) |
| `GET` | `/v1/creations` | List assistant creations (memories, animations, etc.) |
| `POST` | `/v1/creations/{creationId}:save` | Save creation to library |
| `GET` | `/v1/storage` | Get storage usage (quota, used, tier breakdown) |
| `POST` | `/v1/mediaItems:batchDelete` | Move to trash (soft delete) |
| `POST` | `/v1/trash:empty` | Permanently delete trash items |

### Request / Response Examples

**Initiate Upload:**
```json
POST /v1/mediaItems:batchCreate
{
  "newMediaItems": [
    {
      "description": "Vacation photo",
      "simpleMediaItem": { "fileName": "IMG_1234.heic", "uploadToken": "token_abc" }
    }
  ]
}
Response: { "newMediaItemResults": [{ "uploadToken": "token_abc", "status": "READY" }] }
```

**Upload Chunk (to pre-signed S3 URL):**
```
PUT https://photos-upload.s3.amazonaws.com/token_abc/chunks/0?X-Amz-Signature=...
Content-Type: application/octet-stream
[binary chunk data]
```

**Commit Upload:**
```json
POST /v1/mediaItems:commit
{
  "newMediaItems": [
    {
      "description": "Vacation photo",
      "simpleMediaItem": { "uploadToken": "token_abc" }
    }
  ]
}
Response: {
  "newMediaItemResults": [{
    "mediaItem": {
      "id": "media_xyz",
      "productUrl": "https://photos.google.com/...",
      "mimeType": "image/heic",
      "mediaMetadata": {
        "creationTime": "2024-01-15T10:30:00Z",
        "width": "4032",
        "height": "3024",
        "photo": { "cameraMake": "Apple", "cameraModel": "iPhone 15 Pro", "focalLength": 6.86, "apertureFNumber": 1.78, "isoEquivalent": 80 }
      }
    }
  }]
}
```

**Search (Natural Language):**
```json
POST /v1/mediaItems:search
{
  "query": "sunset at beach in Hawaii 2023",
  "pageSize": 50,
  "filters": { "mediaType": "PHOTO", "dateFilter": { "ranges": [{ "startDate": { "year": 2023 }, "endDate": { "year": 2023 } }] } }
}
Response: {
  "mediaItems": [...],
  "nextPageToken": "token_123"
}
```

**Face Group Media:**
```json
GET /v1/faceGroups/face_abc/mediaItems?pageSize=100
Response: {
  "mediaItems": [...],
  "faceGroup": { "id": "face_abc", "displayName": "John Doe", "coverMediaItemId": "media_xyz" }
}
```

### Authentication / Authorization
- **Auth**: OAuth 2.0 with Google Identity; JWT access tokens (short-lived, 1hr)
- **Scopes**: `photoslibrary.readonly`, `photoslibrary.appendonly`, `photoslibrary.edit.appcreateddata`, `photoslibrary.sharing`
- **Authorization**: Resource-level ACLs on albums/shared albums; user owns their media; partner sharing grants read access to partner's library
- **API Keys**: Not used; all calls require user OAuth token

### Pagination / Filtering
- **Cursor-based pagination**: `pageToken` for all list endpoints (mediaItems, albums, faceGroups, creations)
- **Page size**: Default 50, max 100 for media; 500 for albums/faceGroups
- **Filters**: `mediaType` (PHOTO/VIDEO), `dateFilter` (ranges), `featureFilter` (FAVORITES, ARCHIVED), `albumId`, `hasFaceGroup`
- **Sorting**: `creationTime` (default desc), `lastModifiedTime`

### Idempotency
- **Upload sessions**: `uploadToken` is idempotent key; retrying chunk upload with same token+index is safe
- **Commit**: `uploadToken` ensures exactly-once media creation; duplicate commit returns existing mediaItem
- **Album edits**: `mediaItemId` + `albumId` unique constraint; duplicate add is no-op
- **Face group merge/rename**: Idempotent by faceGroupId + targetId

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| `400 INVALID_ARGUMENT` | Bad request (malformed JSON, invalid filter) | No |
| `401 UNAUTHENTICATED` | Token expired/invalid | No (refresh token) |
| `403 PERMISSION_DENIED` | No access to album/media | No |
| `404 NOT_FOUND` | Media/album/faceGroup not found | No |
| `409 CONFLICT` | Concurrent album edit, version mismatch | Yes (with backoff) |
| `429 RESOURCE_EXHAUSTED` | Rate limit (per-user QPS) | Yes (exponential backoff) |
| `500 INTERNAL` | Transient server error | Yes |
| `503 UNAVAILABLE` | Service overloaded/maintenance | Yes |

---

## 5. Data Model & Database Design

### Core Entities & Relationships
```
User (1) ──────< MediaItem (N)
User (1) ──────< Album (N)
Album (N) ─────< MediaItem (N)  [via AlbumMedia join]
User (1) ──────< FaceGroup (N)
FaceGroup (N) ─< MediaItem (N)  [via FaceGroupMedia join]
User (1) ──────< SharedAlbum (N) [owner]
User (N) ──────< SharedAlbum (N) [member, via SharedAlbumMember]
User (1) ──────< Creation (N)
MediaItem (1) ─< Creation (N)   [source media for creation]
User (1) ──────< Device (N)     [for backup/sync]
```

### Database Selection & Justification
| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Media blobs (photos/videos)** | **S3 / GCS (Object Storage)** | Immutable, massive scale (EB), tiered storage (Standard/IA/Glacier), CDN-friendly, 11 nines durability |
| **Media metadata, albums, users, face groups** | **DynamoDB / Spanner (Wide-column / Distributed SQL)** | Single-digit ms latency at scale; strong consistency for user actions; horizontal scaling via partition key (userId); TTL for trash |
| **Search index (keyword, face, object, location, OCR)** | **OpenSearch / Elasticsearch (Inverted + Vector + Geo)** | Full-text + vector (HNSW) + geo search; near-real-time indexing; horizontal sharding |
| **Face/Object embeddings (vectors)** | **OpenSearch (HNSW) + Redis (hot cache)** | Billion-scale vector search; HNSW for ANN; Redis caches hot face groups |
| **ML inference queue / pipeline state** | **SQS / Kafka + DynamoDB (job tracking)** | Durable async processing; exactly-once semantics; dead-letter queues |
| **Thumbnails / processed variants** | **S3 + CloudFront (CDN)** | Multiple sizes (256, 512, 1024, 2048); immutable; edge-cached globally |
| **User sessions / hot metadata cache** | **ElastiCache Redis (Cluster mode)** | Sub-ms latency for feed, search suggestions, face group covers |
| **Analytics / ML training data** | **BigQuery / Redshift (Columnar OLAP)** | Batch analytics, model retraining, usage dashboards |

### Schema Design

#### DynamoDB Tables (Primary Metadata)

**Table: `UserMetadata`**
| PK | SK | Attributes |
|----|----|------------|
| `USER#<userId>` | `PROFILE` | email, name, profilePhotoUrl, storageQuotaBytes, storageUsedBytes, tier (ORIGINAL/STORAGE_SAVER), region, createdAt, settings (faceGroupingEnabled, onDeviceML, backupEnabled) |
| `USER#<userId>` | `DEVICE#<deviceId>` | deviceType, lastBackupAt, pushToken, appVersion |
| `USER#<userId>` | `STORAGE#<date>` | dailyUsedBytes (for quota tracking) |

**Table: `MediaMetadata`** (Partitioned by `userId` for user-scoped queries)
| PK | SK | Attributes |
|----|----|------------|
| `USER#<userId>` | `MEDIA#<mediaItemId>` | mediaItemId (UUID), mimeType, sizeBytes, width, height, creationTime, uploadTime, status (ACTIVE/TRASH/ARCHIVED), storageTier, objectKey (S3 path), thumbnailKeys (map<size,key>), checksum (SHA-256), perceptualHash (pHash), location (lat/lng, geohash), exif (camera, settings), faceGroupIds (set), objectLabels (set), textAnnotations (set), qualityScore (0-1), version, updatedAt |
| `USER#<userId>` | `ALBUM#<albumId>` | albumId, title, coverMediaItemId, isShared, memberCount, createdAt, updatedAt |
| `USER#<userId>` | `FACE#<faceGroupId>` | faceGroupId, displayName, coverMediaItemId, mediaCount, isPet, createdAt, updatedAt |
| `USER#<userId>` | `CREATION#<creationId>` | creationId, type (MEMORY/ANIMATION/COLLAGE/MOVIE), status, sourceMediaItemIds, outputMediaItemId, createdAt |

**Table: `AlbumMedia`** (GSI for album→media and media→album)
| PK | SK | Attributes |
|----|----|------------|
| `ALBUM#<albumId>` | `MEDIA#<mediaItemId>` | addedAt, addedBy |
| `MEDIA#<mediaItemId>` | `ALBUM#<albumId>` | (GSI: `MediaAlbumIndex`) |

**Table: `FaceGroupMedia`** (GSI for faceGroup→media and media→faceGroup)
| PK | SK | Attributes |
|----|----|------------|
| `FACE#<faceGroupId>` | `MEDIA#<mediaItemId>` | confidence, boundingBox, addedAt |
| `MEDIA#<mediaItemId>` | `FACE#<faceGroupId>` | (GSI: `MediaFaceIndex`) |

**Table: `SharedAlbum`**
| PK | SK | Attributes |
|----|----|------------|
| `SHARED_ALBUM#<albumId>` | `METADATA` | albumId, ownerId, title, coverMediaItemId, isJoinable, shareToken, createdAt, updatedAt |
| `SHARED_ALBUM#<albumId>` | `MEMBER#<userId>` | role (OWNER/EDITOR/VIEWER), joinedAt, notificationsEnabled |
| `USER#<userId>` | `SHARED_ALBUM#<albumId>` | (GSI: `UserSharedAlbumsIndex`) |

**Table: `PartnerSharing`**
| PK | SK | Attributes |
|----|----|------------|
| `PARTNER#<inviterId>#<inviteeId>` | `METADATA` | status (PENDING/ACTIVE/REVOKED), startDate, endDate, shareAllPhotos, shareFromDate, createdAt |

#### OpenSearch Index: `media-search`
```json
{
  "mappings": {
    "properties": {
      "mediaItemId": { "type": "keyword" },
      "userId": { "type": "keyword" },
      "mimeType": { "type": "keyword" },
      "creationTime": { "type": "date" },
      "location": { "type": "geo_point" },
      "geohash": { "type": "geo_shape" },
      "description": { "type": "text", "analyzer": "standard" },
      "objectLabels": { "type": "keyword" },
      "textAnnotations": { "type": "text", "analyzer": "standard" },
      "faceGroupIds": { "type": "keyword" },
      "faceEmbedding": { "type": "dense_vector", "dims": 512, "index": true, "similarity": "cosine" },
      "objectEmbedding": { "type": "dense_vector", "dims": 768, "index": true, "similarity": "cosine" },
      "qualityScore": { "type": "float" },
      "isFavorite": { "type": "boolean" },
      "isArchived": { "type": "boolean" },
      "storageTier": { "type": "keyword" }
    }
  },
  "settings": {
    "number_of_shards": 100,
    "number_of_replicas": 1,
    "refresh_interval": "5s"
  }
}
```

### Indexing Strategy
| Query Pattern | Index / Strategy |
|---------------|------------------|
| **User's recent photos** | DynamoDB: PK=`USER#<userId>`, SK=`MEDIA#<mediaItemId>` (sorted by creationTime desc via SK prefix) |
| **Album media** | GSI `AlbumMediaIndex` on `ALBUM#<albumId>` |
| **Face group media** | GSI `MediaFaceIndex` on `FACE#<faceGroupId>` |
| **Keyword search (description, OCR)** | OpenSearch: `description`, `textAnnotations` (text analyzer) |
| **Object search ("dog", "sunset")** | OpenSearch: `objectLabels` (keyword) + `objectEmbedding` (vector ANN) |
| **Face search (similar faces)** | OpenSearch: `faceEmbedding` (HNSW vector index, cosine similarity) |
| **Location search ("near Paris")** | OpenSearch: `location` (geo_point) + `geohash` (geo_shape) |
| **Natural language search** | OpenSearch: multi-field BM25 + vector hybrid (text + embedding) |
| **Date range + filters** | OpenSearch: `creationTime` range + filter on `mimeType`, `isFavorite`, `storageTier` |

### Partitioning / Sharding
| Layer | Strategy |
|-------|----------|
| **DynamoDB** | Partition key = `USER#<userId>`; all user data co-located; auto-splits by hash; 40K RCU/WCU per partition |
| **OpenSearch** | 100 primary shards (fixed at creation); routing by `userId` for user-scoped searches; replica=1 for HA |
| **S3** | Object keys: `users/<userId>/media/<mediaItemId>/original` + `/thumbnails/<size>`; prefix-based partitioning |
| **ML Queue (SQS/Kafka)** | Partition by `userId` hash (1000 partitions) for ordering per user; separate DLQ per partition |
| **Redis Cache** | Cluster mode: 500 slots; keys prefixed `user:<userId>:*` for co-location |

### Data Lifecycle
| Data | Retention | Archival/Deletion |
|------|-----------|-------------------|
| **Original media (active)** | Indefinite | User delete → Trash (30 days) → Permanent delete (async, 24h grace) |
| **Trash media** | 30 days | Auto-purge job; `status=TRASH`, TTL=30d in DynamoDB |
| **Storage saver originals** | 30 days after upload | Compressed version kept; original deleted after verification |
| **Thumbnails** | Indefinite | Regenerated on-demand if missing |
| **ML metadata (face/object)** | Indefinite | Updated on re-processing; face groups merged → old IDs tombstoned |
| **Search index** | Near-real-time | Deletes via OpenSearch delete-by-query (async) |
| **Assistant creations** | Indefinite | User can save/discard; unsaved auto-expire after 90 days |
| **Analytics events** | 13 months | Partitioned by month in BigQuery; auto-expire |

---

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    subgraph Client["Client Layer"]
        Mobile[Mobile App iOS/Android]
        Web[Web App]
        Desktop[Desktop Uploader]
        TV[TV Apps]
    end

    subgraph Edge["Edge / Ingress"]
        DNS[DNS / Geo-Routing]
        CDN[CDN / Edge Cache]
        LB[Load Balancer]
        APIGW[API Gateway]
    end

    subgraph Auth["Auth & Identity"]
        AuthSvc[Auth Service\nOAuth 2.0 / JWT]
        IAM[IAM / ACL Service]
    end

    subgraph Upload["Upload Pipeline"]
        UploadSvc[Upload Service\nResumable, Chunked]
        ChunkStore[(Object Storage\nS3/GCS - Raw Chunks)]
        Dedup[Deduplication Service\npHash + Exact Hash]
    end

    subgraph Metadata["Metadata Layer"]
        MetaSvc[Metadata Service\nCRUD, Albums, Sharing]
        MetaDB[(Distributed DB\nDynamoDB/Spanner)]
        Cache[(Redis Cache\nHot Metadata)]
    end

    subgraph ML["ML Inference Pipeline"]
        MLQueue[Message Queue\nSQS/Kafka]
        FaceWorker[Face Detection/Grouping\nTPU/GPU Workers]
        ObjectWorker[Object/Scene Classification\nTPU/GPU Workers]
        OCRWorker[OCR / Text Detection\nTPU/GPU Workers]
        LocationWorker[Location Clustering\nGeohash + Reverse Geocode]
        QualityWorker[Quality Scoring\nAesthetic/Technical]
        EmbeddingSvc[Embedding Service\nFace/Object Vectors]
    end

    subgraph Search["Search & Discovery"]
        SearchSvc[Search Service\nQuery Parsing, Ranking]
        SearchIndex[(Search Index\nOpenSearch: Text + Vector + Geo)]
        VectorCache[(Redis\nHot Face/Object Vectors)]
    end

    subgraph Assistant["Assistant Creations"]
        AssistantSvc[Assistant Service\nMemories, Animations, Collages, Movies]
        CreationQueue[Creation Queue\nStep Functions / Workflow]
        RenderWorker[Rendering Workers\nFFmpeg + ML Stylization]
    end

    subgraph Sync["Sync & Notification"]
        SyncSvc[Sync Service\nLong-poll / WebSocket]
        PushSvc[Push Notification\nFCM/APNs]
        ChangeLog[Change Log\nCDC from Metadata DB]
    end

    subgraph Storage["Storage Tiering"]
        HotStore[(Hot Storage\nS3 Standard)]
        WarmStore[(Warm Storage\nS3 IA)]
        ColdStore[(Cold Storage\nS3 Glacier/Deep Archive)]
        TieringSvc[Tiering Service\nAccess Pattern Analysis]
    end

    subgraph Analytics["Analytics & Monitoring"]
        Analytics[Analytics Pipeline\nBigQuery/Redshift]
        Monitoring[Monitoring\nCloudWatch/Prometheus/Grafana]
        Tracing[Distributed Tracing\nX-Ray/Jaeger]
    end

    %% Connections
    Client --> DNS
    DNS --> CDN
    CDN --> LB
    LB --> APIGW
    APIGW --> AuthSvc
    APIGW --> UploadSvc
    APIGW --> MetaSvc
    APIGW --> SearchSvc
    APIGW --> SyncSvc

    UploadSvc --> ChunkStore
    UploadSvc --> Dedup
    Dedup --> ChunkStore
    UploadSvc --> MLQueue
    UploadSvc --> MetaSvc

    MLQueue --> FaceWorker
    MLQueue --> ObjectWorker
    MLQueue --> OCRWorker
    MLQueue --> LocationWorker
    MLQueue --> QualityWorker
    FaceWorker --> EmbeddingSvc
    ObjectWorker --> EmbeddingSvc
    EmbeddingSvc --> SearchIndex
    FaceWorker --> MetaSvc
    ObjectWorker --> MetaSvc
    OCRWorker --> MetaSvc
    LocationWorker --> MetaSvc
    QualityWorker --> MetaSvc

    MetaSvc --> MetaDB
    MetaSvc --> Cache
    MetaSvc --> ChangeLog
    ChangeLog --> SyncSvc
    ChangeLog --> SearchIndex
    ChangeLog --> Analytics

    SearchSvc --> SearchIndex
    SearchSvc --> VectorCache
    SearchSvc --> MetaSvc

    AssistantSvc --> CreationQueue
    CreationQueue --> RenderWorker
    RenderWorker --> HotStore
    RenderWorker --> MetaSvc

    SyncSvc --> PushSvc
    SyncSvc --> Client

    MetaSvc --> TieringSvc
    TieringSvc --> HotStore
    TieringSvc --> WarmStore
    TieringSvc --> ColdStore

    HotStore --> CDN
    WarmStore --> CDN
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | Auth validation, rate limiting, request routing, TLS termination | AWS API Gateway / Kong / Envoy |
| **Auth Service** | OAuth 2.0 token validation, scope checking, user identity resolution | Google Identity / AWS Cognito / Custom |
| **Upload Service** | Resumable chunked upload, pre-signed URL generation, dedup check, commit coordination | Stateless workers (ECS Fargate / K8s) |
| **Deduplication Service** | Perceptual hash (pHash) + exact hash (SHA-256) lookup; near-duplicate clustering | Redis (pHash index) + S3 (hash manifest) |
| **Metadata Service** | CRUD for media, albums, face groups, sharing; strong consistency for user actions | DynamoDB/Spanner + Redis cache |
| **ML Inference Workers** | Face detection/grouping (MediaPipe/FaceNet), Object classification (EfficientNet), OCR (Tesseract/Cloud Vision), Location clustering (DBSCAN on geohash), Quality scoring (NIMA) | TPU/GPU fleet (GKE/EKS), batch + streaming |
| **Embedding Service** | Generate/store face (512-d) and object (768-d) embeddings; update vector index | ONNX/TensorRT optimized models |
| **Search Service** | Query parsing (NLU), hybrid retrieval (BM25 + vector + geo), ranking, pagination | OpenSearch + custom ranker |
| **Assistant Service** | Memory curation (temporal/clustering), animation (frame interpolation), collage (layout engine), movie (template + music), stylization (GAN) | Step Functions orchestration, FFmpeg, ML workers |
| **Sync Service** | Long-poll/WebSocket for real-time changes; change log consumption; push notifications | Redis Pub/Sub + FCM/APNs |
| **Tiering Service** | Access pattern analysis; automated transitions Standard→IA→Glacier; restore requests | S3 Intelligent-Tiering + custom policies |
| **CDN** | Global edge caching for thumbnails, media downloads, search result images | CloudFront / Cloudflare / Akamai |

### Communication Patterns

| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| Client → API Gateway | Synchronous | HTTPS/2, gRPC | < 100ms |
| Upload Service → Object Storage | Synchronous (pre-signed) | HTTPS (direct client→S3) | < 5s/chunk |
| Upload Service → ML Queue | Asynchronous (fire-and-forget) | SQS/Kafka | < 10ms enqueue |
| ML Workers → Metadata DB | Asynchronous (batch writes) | DynamoDB BatchWrite | < 500ms/batch |
| ML Workers → Search Index | Asynchronous (bulk indexing) | OpenSearch Bulk API | < 1s/batch |
| Metadata Service → Cache | Write-through / Invalidate | Redis | < 5ms |
| Change Log → Sync/Search/Analytics | Asynchronous (CDC) | Kafka / Kinesis | < 1s |
| Search Service → Search Index | Synchronous | OpenSearch REST | < 200ms |
| Assistant → Creation Queue | Asynchronous (workflow) | Step Functions / EventBridge | < 1min start |
| Render Workers → Storage | Synchronous | S3 Multipart | < 30s |

### Request / Data Flow: Key Workflows

#### 1. Photo Upload Flow
```
1. Client → API Gateway: POST /mediaItems:batchCreate (metadata + file info)
2. API Gateway → Auth: Validate JWT, extract userId
3. API Gateway → Upload Service: Create upload session
4. Upload Service → DynamoDB: Write MediaMetadata (status=UPLOADING)
5. Upload Service → Client: Return uploadToken + pre-signed URLs (per chunk)
6. Client → S3 (direct): PUT chunks to pre-signed URLs (parallel, resumable)
7. Client → Upload Service: POST /mediaItems:commit (uploadToken)
8. Upload Service → Dedup Service: Check exact hash (SHA-256) + pHash
   - If exact duplicate: Return existing mediaItemId, skip ML
   - If near-duplicate: Link to existing, still run ML for new context
9. Upload Service → DynamoDB: Update MediaMetadata (status=ACTIVE, objectKey, checksum)
10. Upload Service → ML Queue: Publish MediaUploaded event (userId, mediaItemId, objectKey)
11. Upload Service → Client: Return mediaItem (id, productUrl, metadata)
12. ML Workers (async): Process face, object, OCR, location, quality → update DynamoDB + OpenSearch
13. Change Log (CDC) → Sync Service: Notify client of new media
14. Change Log → Search Index: Index new document (near-real-time)
```

#### 2. Search Flow (Natural Language: "sunset beach Hawaii 2023")
```
1. Client → API Gateway: POST /mediaItems:search {query, filters, pageSize}
2. API Gateway → Search Service: Parse query (NLU: intent=media_search, entities=[sunset, beach, Hawaii, 2023])
3. Search Service → OpenSearch: Hybrid query
   - Text: BM25 on description, textAnnotations (sunset, beach, Hawaii)
   - Vector: Embedding of query → ANN search on objectEmbedding (sunset, beach)
   - Geo: Geocode "Hawaii" → geo_distance filter
   - Date: creationTime range 2023-01-01 to 2023-12-31
   - Filters: mediaType=PHOTO, userId=current_user
4. OpenSearch → Search Service: Top-K results (mediaItemIds + scores)
5. Search Service → Redis: Fetch hot metadata (thumbnails, face group covers) for top results
6. Search Service → DynamoDB: Fallback for missing metadata
7. Search Service → Ranker: Re-rank with personalization (favorites, recent views, face groups)
8. Search Service → Client: Paginated results (mediaItems + nextPageToken)
```

#### 3. Face Grouping Flow
```
1. Face Worker ← ML Queue: MediaUploaded event
2. Face Worker → S3: Download media (original or thumbnail)
3. Face Worker → MediaPipe: Detect faces → bounding boxes + 512-d embeddings (FaceNet)
4. Face Worker → Embedding Service: For each face embedding:
   - Query OpenSearch (HNSW) for similar faces (cosine > 0.85) in user's face groups
   - If match found: Assign to existing faceGroupId
   - If no match: Create new faceGroupId
5. Face Worker → DynamoDB: Batch write FaceGroupMedia + update MediaMetadata.faceGroupIds
6. Face Worker → OpenSearch: Bulk index face embeddings + update faceGroupId in media docs
7. Change Log → Sync Service: Notify client of face group updates
```

#### 4. Assistant Memory Creation Flow
```
1. Scheduler (EventBridge cron daily) → Assistant Service: Trigger memory generation for user
2. Assistant Service → DynamoDB: Query recent media (last 30 days), cluster by:
   - Temporal gaps (events)
   - Location clusters (geohash)
   - Face groups (people)
   - Object themes (beach, birthday, hiking)
3. Assistant Service → Creation Queue: Submit MemoryCreation job (userId, clusterId, template)
4. Render Worker ← Creation Queue: Pick job
5. Render Worker → Media Selection: Pick best photos (qualityScore, diversity, face coverage)
6. Render Worker → Layout Engine: Arrange in grid/carousel; apply transitions
7. Render Worker → FFmpeg: Render video (MP4, 1080p, H.264) + music track
8. Render Worker → S3: Upload creation output
9. Render Worker → DynamoDB: Write Creation record (status=READY, outputMediaItemId)
10. Change Log → Push Service: Notify user "New memory: Hawaii Trip"
```

### Technology Choices Justification

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Object Storage** | S3 / GCS | Industry standard for EB-scale immutable blobs; tiered storage; CDN integration; 11 nines durability |
| **Metadata DB** | DynamoDB (or Spanner) | Single-digit ms at any scale; partition by userId matches access patterns; strong consistency for user actions; TTL for trash |
| **Search Index** | OpenSearch | Mature inverted index (Lucene) + HNSW vector + geo; horizontal scaling; near-real-time; hybrid search |
| **Vector Search** | HNSW in OpenSearch | Sub-linear ANN at billion-scale; recall/latency tunable via efSearch; supports filtered ANN |
| **ML Compute** | TPU/GPU on GKE/EKS | Cost-efficient for tensor ops; autoscaling via KEDA on queue depth; batch + streaming support |
| **Message Queue** | SQS (FIFO) + Kafka | SQS for per-user ordering + exactly-once; Kafka for high-throughput CDC + analytics |
| **Cache** | ElastiCache Redis Cluster | Sub-ms latency; cluster mode for horizontal scaling; pub/sub for sync; Lua for atomic ops |
| **CDN** | CloudFront | Global edge (400+ PoPs); signed URLs for private media; Lambda@Edge for auth; integrates with S3 |
| **Workflow** | Step Functions | Visual orchestration for assistant creations; retry/catch/error handling; integrates with Lambda/ECS |
| **Analytics** | BigQuery | Columnar, petabyte-scale, SQL interface, ML integration (BigQuery ML), streaming inserts |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Upload to Searchable Media (End-to-End)

**Step-by-step with failure handling:**

| Step | Action | Service | Failure Mode | Mitigation |
|------|--------|---------|--------------|------------|
| 1 | Client initiates upload | Upload Service | Network timeout | Retry with exponential backoff; idempotent session creation |
| 2 | Generate pre-signed URLs | Upload Service | S3 throttling | Retry; cache URL templates |
| 3 | Client uploads chunks | S3 (direct) | Chunk failure / disconnect | Resumable: client re-requests missing chunks via uploadToken |
| 4 | Commit upload | Upload Service | Duplicate commit | Idempotent by uploadToken; return existing mediaItem |
| 5 | Deduplication check | Dedup Service | False positive/negative | Exact hash (SHA-256) = definitive; pHash = probabilistic (tunable threshold) |
| 6 | Write metadata | DynamoDB | Conditional write failure | Retry with backoff; optimistic locking via version |
| 7 | Enqueue ML job | SQS/Kafka | Queue unavailable | Local buffer + retry; dead-letter after 3 attempts |
| 8 | ML inference | Workers | Worker crash / OOM | Task returns to queue (visibility timeout); checkpoint model loading |
| 9 | Update metadata + index | DynamoDB + OpenSearch | Partial failure | Dual-write with compensation: if OpenSearch fails, re-index job from DynamoDB stream |
| 10 | Notify client | Sync Service | Client offline | Change log retains cursor; client polls on reconnect |

**Consistency Model:**
- **User actions (upload commit, album edit, share)**: Strong consistency (DynamoDB conditional writes, synchronous)
- **ML metadata (face groups, object labels)**: Eventual consistency (< 5 min); user sees "Processing..." badge
- **Search index**: Near-real-time (OpenSearch refresh_interval=5s); acceptable staleness for search
- **Assistant creations**: Eventual (hours); user notified when ready

### Concurrency Handling

| Scenario | Strategy |
|----------|----------|
| **Concurrent uploads same file** | UploadToken ensures single commit; chunks written to same S3 keys (idempotent PUT) |
| **Concurrent album edits** | Optimistic locking: `version` attribute in DynamoDB; `ConditionExpression: version = :expected` |
| **Concurrent face group merges** | Single-writer per face group: merge requests queued via SQS FIFO (faceGroupId as message group) |
| **Concurrent search index updates** | OpenSearch handles concurrent bulk writes; version conflicts resolved by timestamp |
| **ML worker duplicate processing** | Idempotent by mediaItemId: workers check `processingStatus` in DynamoDB before starting |

### Caching Strategy

| Cache Layer | Key Pattern | TTL | Invalidation | Consistency |
|-------------|-------------|-----|--------------|-------------|
| **CDN (CloudFront)** | `/thumbnails/<userId>/<mediaItemId>/<size>` | 1 year (immutable) | None (new size = new key) | Eventual (cache miss → origin) |
| **Redis (Metadata)** | `user:<userId>:media:<mediaItemId>` | 1 hour | Write-through on metadata update | Strong (write-through) |
| **Redis (Face Vectors)** | `face:vector:<faceGroupId>` | 24 hours | On face group merge/rename | Eventual (TTL + async invalidate) |
| **Redis (Search Suggestions)** | `search:suggest:<userId>:<prefix>` | 6 hours | On new media/index rebuild | Eventual |
| **Redis (Sync Cursor)** | `sync:cursor:<userId>:<deviceId>` | 30 days | On each sync | Strong (atomic increment) |

**Cache-Aside Pattern for Metadata:**
```
GET mediaItem:
  1. Check Redis (user:<userId>:media:<mediaItemId>)
  2. If hit: return
  3. If miss: Query DynamoDB
  4. Write to Redis (SET EX 3600)
  5. Return
```

**Write-Through on Update:**
```
UPDATE mediaItem (e.g., add to album):
  1. DynamoDB UpdateItem (conditional on version)
  2. On success: Redis SET (new value) + EXPIRE
  3. Publish cache invalidation event (Redis Pub/Sub) for other nodes
```

### Asynchronous Processing

**ML Inference Pipeline (SQS + Workers):**
```
Queue: media-ml-inference (FIFO, messageGroupId=userId)
Message: { mediaItemId, userId, objectKey, priority, attempt }

Worker Pool (Auto-scaled by KEDA on queue depth):
  - Face Workers: 500+ TPU cores
  - Object Workers: 300+ GPU instances
  - OCR Workers: 200+ CPU instances
  - Location/Quality: 100+ CPU instances

Retry Policy:
  - Max 3 attempts (exponential backoff: 1m, 5m, 15m)
  - Dead Letter Queue: media-ml-dlq (alert on > 100 messages)
  - Poison pill detection: same mediaItemId fails 3x → quarantine + alert

Ordering Guarantee:
  - Per-user ordering via FIFO messageGroupId=userId
  - Cross-user: no ordering needed
```

**Change Data Capture (DynamoDB Streams → Kinesis → Consumers):**
```
DynamoDB Stream (NEW_AND_OLD_IMAGES) 
  → Kinesis (partitionKey=userId, 100 shards)
  → Consumer 1: Sync Service (real-time push)
  → Consumer 2: Search Indexer (OpenSearch bulk)
  → Consumer 3: Analytics (Firehose → S3 → BigQuery)
  → Consumer 4: Tiering Service (access pattern tracking)

Failure Handling:
  - Kinesis checkpointing (per shard)
  - Consumer lag alert (> 5 min)
  - Replay capability: reset checkpoint + reprocess
```

### Failure Scenarios & Recovery

| Failure | Detection | Recovery | RTO | RPO |
|---------|-----------|----------|-----|-----|
| **S3 Regional Outage** | Health checks + CloudWatch alarms | Cross-region replication (CRR) active-active; DNS failover to healthy region | < 5 min | 0 (synchronous CRR) |
| **DynamoDB Partition Hot Key** | Throttling metrics (ConsumedCapacity) | Adaptive capacity (on-demand); split hot user via sub-partition (userId#shard) | < 1 min | 0 |
| **OpenSearch Node Failure** | Cluster health (red/yellow) | Auto-replica promotion; shard rebalancing; warm standby nodes | < 2 min | 0 (replica) |
| **ML Worker Fleet OOM** | Queue depth + worker health | KEDA scale-up; task re-queue; model quantization fallback | < 5 min | 0 (re-queue) |
| **Redis Cache Full Eviction** | Eviction rate + hit ratio drop | Cluster resize (online); increase maxmemory; TTL tuning | < 10 min | N/A (cache) |
| **CDN Origin Overload** | 5xx rate + latency spike | Shield cache (regional edge cache); origin scaling; rate limiting at API GW | < 2 min | N/A |
| **Upload Service Deployment Bug** | Canary metrics (error rate) | Blue/green deploy; instant rollback; feature flag kill switch | < 1 min | 0 |
| **Accidental Bulk Delete** | Audit log + anomaly detection | Trash (30-day) + point-in-time recovery (PITR) on DynamoDB; S3 versioning | < 1 hour | < 1 hour (PITR) |

### Bottleneck Analysis

| Bottleneck | Current Limit | Mitigation |
|------------|---------------|------------|
| **ML Inference Throughput** | GPU/TPU availability; 4B jobs/day | Model distillation (smaller models); batch inference; quantization (INT8); priority queue (recent uploads first) |
| **Search Index Write Rate** | OpenSearch bulk indexing throughput | Async bulk (5k docs/request); increase refresh_interval during peaks; dedicated indexing nodes |
| **Face Grouping at Scale** | HNSW graph memory (billions of vectors) | Shard by userId; compress vectors (PQ); tier old face groups to disk-backed index |
| **Metadata Write Contention** | Hot user partitions (celebrity/influencer) | Sub-partition: `userId#<hash(mediaItemId)>`; batch writes; async for non-critical |
| **CDN Egress Cost** | 100+ Tbps peak | Tiered caching (regional shield); adaptive bitrate for video; WebP/AVIF for thumbnails |
| **Storage Cost (EB-scale)** | $0.023/GB/month (S3 Standard) = $230M/month per EB | Intelligent-Tiering; deduplication (20-30% savings); cold storage for inactive (> 1 year) |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **API Gateway** | Managed (AWS API Gateway) / Horizontal (Kong/Envoy on K8s) | CPU > 70%, latency p99 > 200ms |
| **Upload Service** | Stateless pods (HPA on K8s) | Queue depth (S3 multipart pending), request latency |
| **Metadata Service** | DynamoDB on-demand / Spanner auto-split | Consumed RCU/WCU > 80% of provisioned |
| **ML Workers** | KEDA on SQS queue depth | Messages > 1000 per worker; scale to 0 when idle |
| **Search Service** | OpenSearch data nodes + dedicated coordinating nodes | CPU > 60%, search latency p99 > 500ms |
| **Sync Service** | WebSocket connections per pod (10K); Redis Pub/Sub fanout | Connection count > 8K/pod |
| **Redis Cache** | Cluster mode: add shards (online resharding) | Memory > 70%, CPU > 60% |
| **CDN** | Automatic (edge PoPs scale with demand) | N/A |

### Load Balancing
- **Global**: Route 53 latency-based routing + geo-proximity → nearest healthy region
- **Regional**: ALB (Layer 7) → target groups (API Gateway, Upload, Search, Sync)
- **Service Mesh**: Envoy sidecars for mTLS, retries, timeouts, circuit breaking
- **Sticky Sessions**: Only for Sync Service (WebSocket); cookie-based affinity via ALB

### Fault Tolerance
| Component | Redundancy | Failover |
|-----------|------------|----------|
| **API Gateway** | Multi-AZ (3+ AZs) | Automatic (ALB health checks) |
| **DynamoDB** | 3 AZ synchronous replication | Automatic (single-digit ms) |
| **OpenSearch** | 3 AZ, replica=1 | Automatic (primary→replica promotion) |
| **S3** | 3 AZ + Cross-Region Replication | Automatic (CRR) |
| **Redis** | Cluster mode: replica per shard (3 AZ) | Automatic (replica promotion) |
| **ML Workers** | Stateless; multiple instances per type | Task re-queue (visibility timeout) |
| **Kinesis/SQS** | 3 AZ; FIFO queues per user | Automatic |

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 15 min (metadata), < 1 hour (full region) | Multi-region active-active; automated failover |
| **RPO (Recovery Point Objective)** | 0 (metadata), < 5 min (ML index) | Synchronous replication (DynamoDB, S3 CRR); async for OpenSearch |
| **Backup** | Daily PITR (DynamoDB), Continuous (S3 versioning) | Point-in-time recovery to any second (35 days) |
| **Region Evacuation** | < 30 min | DNS weighted routing; traffic shifting via Route 53 |
| **Data Residency** | Per-user region pinning | User metadata includes `region`; all writes routed to home region |

### Performance Optimization
| Optimization | Impact |
|--------------|--------|
| **Client-side: Chunked parallel upload (4 chunks)** | 3-5x faster upload on high-latency networks |
| **Client-side: Thumbnail pre-fetch (next 20)** | Perceived instant scroll in grid view |
| **Server-side: Adaptive thumbnail sizing (srcset)** | 60% bandwidth reduction on mobile |
| **ML: Cascade inference (face detect → embed only if face)** | 70% compute savings on non-face photos |
| **ML: Batch inference (accumulate 32 images)** | 4x GPU utilization vs single-image |
| **Search: Hybrid retrieval (BM25 + vector) + re-rank** | 15% recall improvement vs single modality |
| **Cache: Write-through + read-aside** | 95%+ cache hit rate for metadata |
| **Storage: Intelligent-Tiering + custom lifecycle** | 40% storage cost reduction vs all-Standard |

---

## 9. Security & Data Protection

### Authentication
- **OAuth 2.0 / OpenID Connect** with Google Identity Platform
- **Short-lived access tokens** (1 hour) + refresh tokens (rotation)
- **PKCE** for mobile/desktop apps
- **Device-bound tokens** for high-value operations (sharing, deletion)

### Authorization
- **Resource-level ACLs**: User owns media; albums have explicit members
- **Shared Album Roles**: OWNER (full), EDITOR (add/remove media), VIEWER (read only)
- **Partner Sharing**: Granular (all photos, from date, specific face groups)
- **API Scopes**: `read`, `append`, `edit`, `sharing` — least privilege
- **Service-to-Service**: mTLS + SPIFFE identities; IAM roles for AWS services

### Data Encryption
| State | Method | Key Management |
|-------|--------|----------------|
| **In Transit** | TLS 1.3 (all internal + external) | AWS ACM / Google Managed Certs |
| **At Rest (S3)** | SSE-S3 (AES-256) + optional SSE-KMS | AWS KMS / Cloud KMS (customer-managed keys optional) |
| **At Rest (DynamoDB)** | Encryption at rest (AES-256) | AWS KMS (default) |
| **At Rest (OpenSearch)** | EBS encryption (AES-256) | AWS KMS |
| **At Rest (Redis)** | In-transit TLS + at-rest encryption | AWS KMS |
| **ML Model Artifacts** | S3 SSE-KMS | Customer-managed keys for proprietary models |

### PII / Sensitive Data Handling
| Data Type | Classification | Handling |
|-----------|----------------|----------|
| **Face Embeddings** | Biometric (PII) | Encrypted at rest; access logged; user can delete face groups; on-device ML option |
| **Location (GPS)** | Precise location (PII) | Fuzzed in analytics (geohash precision 5); user can disable location |
| **OCR Text** | Potentially sensitive (documents, screenshots) | Not used for ads; user can disable; encrypted |
| **EXIF Metadata** | Camera serial, GPS, timestamps | Stripped from shared links (optional); retained for user |
| **Media Content** | User content | Never used for training without explicit consent; CSAM scanning (NCMEC) |

### Abuse Prevention
- **Rate Limiting**: Token bucket per user (API Gateway): 100 req/s burst, 20 req/s sustained
- **Upload Quotas**: Daily upload limit per tier (free: 5GB/day, paid: 50GB/day)
- **Content Safety**: ML-based CSAM detection (hash matching + classifier); violence/extremism classifiers
- **Spam Sharing**: Link sharing requires captcha after 10 shares/hour; shared album invite rate limits
- **Bot Detection**: reCAPTCHA Enterprise on web; device attestation on mobile
- **DDoS Protection**: AWS Shield Advanced / Cloudflare; WAF rules for known attack patterns

### Audit Logging
| Event | Logged Fields | Retention |
|-------|---------------|-----------|
| **Media Access** | userId, mediaItemId, action (view/download/share), IP, userAgent, timestamp | 13 months |
| **Sharing Changes** | inviterId, inviteeId, albumId, permission, timestamp | 13 months |
| **Face Group Ops** | userId, faceGroupId, action (merge/rename/delete), timestamp | 13 months |
| **Deletion** | userId, mediaItemIds, initiatedBy (user/admin/auto), timestamp | 13 months |
| **Admin Actions** | adminId, targetUserId, action, reason, timestamp | 7 years |
| **ML Pipeline** | mediaItemId, modelVersion, inferenceTime, resultHash | 90 days |

---

## 10. Observability & Operations

### Metrics (Key SLIs/SLOs)

| SLI | SLO | Measurement |
|-----|-----|-------------|
| **Upload Success Rate** | 99.9% | Successful commits / initiated uploads (5-min window) |
| **Upload Latency (p99)** | < 30s (10MB photo) | Client-reported end-to-end |
| **Search Latency (p99)** | < 500ms | Server-side (API Gateway → Search Service → response) |
| **Search Availability** | 99.99% | Successful responses / total requests |
| **ML Processing Latency (p95)** | < 5 min | MediaUploaded event → face/object metadata written |
| **Sync Notification Latency (p99)** | < 2s | Metadata change → client notification received |
| **Storage Durability** | 11 nines | S3 design target (verified via annual audit) |
| **Cache Hit Rate** | > 95% | Redis hits / (hits + misses) |

### Business Metrics
- **DAU / MAU / WAU** (by region, platform)
- **Uploads/day** (by media type, quality tier)
- **Search queries/day** (by type: keyword, face, object, NL)
- **Sharing actions/day** (partner, album, link)
- **Assistant creations saved/day** (by type)
- **Storage usage** (by tier, region, user cohort)
- **Deduplication rate** (exact + near-duplicate %)

### Logging
- **Structured JSON** (Cloud Logging / CloudWatch Logs)
- **Correlation IDs**: `traceId` (W3C TraceContext) propagated across all services
- **Log Levels**: ERROR (alert), WARN (degraded), INFO (key milestones), DEBUG (sampling 0.1%)
- **Key Fields**: `service`, `version`, `userId` (hashed), `mediaItemId`, `operation`, `latencyMs`, `statusCode`, `errorCode`

### Distributed Tracing
- **OpenTelemetry** instrumentation (auto + manual spans)
- **Trace Sampling**: 10% baseline; 100% for errors; 100% for upload/search critical paths
- **Key Spans**: API Gateway → Auth → Service → DB/Cache/Queue → External
- **Backend**: AWS X-Ray / Jaeger / Zipkin
- **Critical Paths Traced**: Upload commit, Search query, ML inference, Assistant creation

### Alerting (Critical Alerts)
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| **UploadFailureRateHigh** | > 1% for 5 min | P1 | Check S3 health, Upload Service logs, queue depth |
| **SearchLatencyP99High** | > 1s for 5 min | P1 | Check OpenSearch CPU, shard health, cache hit rate |
| **MLQueueBacklogGrowing** | > 100K messages for 10 min | P2 | Scale workers; check for poison pills; model loading issues |
| **DynamoDBThrottling** | > 5% throttled requests | P2 | Check hot partitions; enable on-demand; split keys |
| **RedisMemoryPressure** | > 85% used | P2 | Add shards; increase maxmemory; check TTL compliance |
| **CDNOriginErrorRate** | > 2% 5xx for 5 min | P1 | Check origin health; shield cache; WAF rules |
| **StorageTieringStuck** | Objects not transitioning per policy | P3 | Check S3 lifecycle rules; Tiering Service logs |
| **FaceGroupingAccuracyDrop** | User reports > threshold | P2 | Check model version; embedding drift; re-index |

### Operational Recovery
| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **Search Index Corruption** | Check OpenSearch cluster health; verify doc counts vs DynamoDB | Re-index from DynamoDB stream (full or incremental by date range) |
| **Face Group Merge Storm** | Sudden spike in merge requests (bug/abuse) | Rate limit merges; quarantine suspicious accounts; audit logs |
| **Upload Stuck in Processing** | ML queue DLQ growing; mediaItem status=PROCESSING > 1 hour | Re-queue stuck items; check worker health; fallback to CPU inference |
| **Region Failover** | Route 53 health check fails; ALB targets unhealthy | Automated DNS failover; verify cross-region replication lag < 1 min |
| **Cache Invalidation Storm** | Redis CPU spike from mass invalidation | Throttle invalidation rate; use versioned keys instead of DELETE |
| **Accidental Data Deletion** | Audit log shows bulk delete by user/admin | Restore from Trash (if < 30 days); PITR DynamoDB; S3 versioning restore |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| # | Decision | Rationale | Alternatives Considered |
|---|----------|-----------|-------------------------|
| 1 | **Object Storage (S3) for all media blobs** | EB-scale, immutable, tiered storage, CDN-native, 11 nines durability, cost-effective | HDFS (operational burden), Cassandra blobs (not designed for large objects), custom distributed FS (reinventing S3) |
| 2 | **DynamoDB for metadata (partition by userId)** | Single-digit ms at any scale; user-scoped queries match partition key; strong consistency for user actions; TTL for trash | Spanner (stronger consistency but higher latency/cost), Cassandra (eventual consistency default), PostgreSQL (sharding complexity) |
| 3 | **OpenSearch for search (inverted + HNSW vector + geo)** | Unified index for text, vector, geo; mature Lucene core; horizontal scaling; near-real-time; hybrid search | Separate systems (Elasticsearch + Milvus + PostGIS) — operational complexity; pgvector (not billion-scale); custom (reinventing) |
| 4 | **Async ML pipeline via SQS/Kafka** | Decouples upload latency from ML compute; handles burst (28B/week); enables prioritization; exactly-once semantics | Synchronous ML in upload path (blocks upload, timeout risk); batch nightly (stale metadata, poor UX) |
| 5 | **Face grouping via embedding + HNSW ANN** | Sub-linear search at billion-scale; tunable recall/latency; supports merge/split operations | Exact k-NN (too slow), clustering offline (not real-time), locality-sensitive hashing (lower recall) |
| 6 | **Storage Saver tier (compressed) + Original tier** | User choice; cost optimization; 70% compression savings; backward compatible | Single tier (no choice), client-side compression only (no server verification), HEIC-only (format lock-in) |
| 7 | **Deduplication: exact hash + perceptual hash (pHash)** | Exact = definitive (bit-identical); pHash = near-duplicate (edited, resized); 20-30% storage savings | Exact only (misses edited copies), pHash only (false positives), no dedup (higher cost) |
| 8 | **Multi-region active-active for metadata** | Data residency (GDPR), latency, disaster recovery | Single region (lower cost, higher latency, residency violation), active-passive (RPO > 0) |
| 9 | **Assistant creations via Step Functions workflow** | Visual orchestration; built-in retry/catch; integrates with Lambda/ECS; human-readable | Custom workflow engine (reinventing), Airflow (batch-oriented, not event-driven), direct Lambda chaining (spaghetti) |
| 10 | **CDN for all thumbnail/media delivery** | 99%+ cache hit; global latency < 50ms; origin protection; signed URLs for private media | Direct S3 (high latency, no edge cache), custom edge (operational burden) |

### Bottlenecks & Limitations
1. **Face embedding index memory** — HNSW graphs for billions of vectors require massive RAM; mitigation: product quantization, disk-backed tiers, user sharding
2. **ML inference cost** — TPU/GPU fleet is major OpEx; mitigation: model distillation, quantization, cascade inference, spot instances for batch
3. **Search index write amplification** — OpenSearch segment merging under heavy indexing; mitigation: dedicated indexing nodes, larger refresh_interval during peaks
4. **Hot user partitions** — Influencers with millions of followers/photos; mitigation: sub-partitioning, read replicas, aggressive caching
5. **Cross-region consistency** — Active-active metadata requires conflict resolution; mitigation: last-write-wins + version vectors; user data pinned to home region
6. **Assistant creation rendering bottleneck** — FFmpeg rendering is CPU-intensive; mitigation: GPU-accelerated encoding (NVENC), template pre-rendering

### Future Improvements
| Area | Improvement | Effort |
|------|-------------|--------|
| **Search** | Multimodal CLIP embeddings (text+image unified); conversational search with LLM | High |
| **ML** | On-device inference (CoreML/TFLite) for face/object; federated learning for model improvement | High |
| **Storage** | Erasure coding for warm/cold tiers (lower cost than 3x replication); DNA storage research | Medium |
| **Assistant** | Generative AI creations (text-to-video memories, style transfer); personalized highlight reels | High |
| **Sharing** | Real-time collaborative albums (OT/CRDT); shared editing suggestions | Medium |
| **Privacy** | End-to-end encryption option (keys on device); private compute for ML | High |
| **Cost** | ML model serving optimization (TensorRT, Triton); spot fleet for batch re-indexing | Medium |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Object Storage + CDN for media** — EB-scale immutable blobs, global delivery, tiered cost optimization
2. **DynamoDB (user-partitioned) for metadata** — Strong consistency for user actions, horizontal scale, single-digit ms
3. **OpenSearch with hybrid indexes (text + HNSW vector + geo)** — Unified search for keyword, face, object, location, OCR
4. **Async ML pipeline (SQS/Kafka + TPU workers)** — Decouples upload from compute; handles 28B/week bursts; exactly-once
5. **Multi-region active-active with data residency** — GDPR compliance, < 50ms global latency, RPO=0 for metadata

### Biggest Technical Challenges
1. **Billion-scale face recognition** — HNSW memory footprint, real-time grouping, merge/split consistency
2. **Multi-modal search fusion** — Combining BM25, vector ANN, geo, and personalization signals with < 500ms p99
3. **ML inference at 4B/day** — Cost-efficient TPU utilization, model freshness, cascade/quantization trade-offs
4. **Deduplication at scale** — Perceptual hashing index updates, near-duplicate clustering, false positive rate
5. **Cross-region active-active metadata** — Conflict resolution, replication lag, region evacuation procedures

### Key Trade-offs
| Sacrificed | Gained |
|------------|--------|
| **Strong consistency for ML metadata** | Upload latency < 5s (vs minutes if synchronous ML) |
| **Exact nearest-neighbor search** | Sub-linear vector search at billion-scale (HNSW ~95% recall) |
| **Single-region simplicity** | Global latency < 50ms, GDPR compliance, disaster recovery |
| **Storage cost (3x replication)** | 11 nines durability, immediate availability, no rebuild on failure |
| **Operational complexity (many services)** | Independent scaling, failure isolation, technology fit per workload |

### Potential Follow-up Questions
1. **How would you handle a celebrity user with 100M photos?** — Sub-partitioning (`userId#shard`), dedicated read replicas, aggressive CDN pre-warming, separate ML priority queue
2. **How does face grouping handle twins/lookalikes?** — Higher embedding threshold (0.9 vs 0.85), temporal/spatial context (same photo), user correction feedback loop
3. **How do you re-index 4T photos when upgrading the face model?** — Batch job via Spark/Flink on S3; priority by recency; shadow index validation; blue/green cutover
4. **How does the assistant pick "best" photos for a memory?** — QualityScore (NIMA), face coverage (diversity), temporal clustering, landmark detection, user favorites signal
5. **What happens if S3 us-east-1 goes down?** — CRR to us-west-2 active; Route 53 failover (< 5 min); DynamoDB global tables serve metadata; OpenSearch cross-cluster search
6. **How do you prevent abuse of unlimited storage saver?** — ML-based content classification (screenshots, docs), per-user daily upload quotas, hash-based dedup across users
7. **How would you add video understanding (action recognition, chaptering)?** — Video-specific ML pipeline (frame sampling + transformer), separate search index for video segments, assistant "video highlights" creation
8. **How do you handle user deletion (GDPR right to be forgotten)?** — Async deletion pipeline: mark user tombstone → delete media (S3) → delete metadata (DynamoDB) → remove from search index → purge ML embeddings → audit log retention only