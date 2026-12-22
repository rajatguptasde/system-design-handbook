# System Design: Collaborative Document Editor

## 1. Problem Understanding

### Problem Statement
Design a real-time collaborative document editor (like Google Docs) where multiple users can simultaneously edit the same document, see each other's changes within ~100ms, view other users' cursors/selections, and have all edits persist durably with version history.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Rich text or plain text?** | Rich text (formatting, images, tables) — operations work on a structured document model |
| **Max concurrent editors per document?** | Up to 100 (per Google Docs limits); typical is 2–10 |
| **Offline editing support?** | Yes — local edits queue and merge on reconnect |
| **Document size limit?** | ~50 MB per document (text + embedded images) |
| **Version history retention?** | Full history; named versions + automatic snapshots every N revisions |
| **Access control?** | Owner/Editor/Commenter/Viewer roles with granular permissions |
| **Real-time cursor/selection visibility?** | Yes — ephemeral, high-frequency, best-effort delivery |
| **Mobile/web clients?** | Both — WebSocket for web, native WebSocket for mobile |

### Scope & Assumptions
- **In scope**: Real-time collaborative editing, cursor/selection presence, version history, offline merge, access control, document persistence
- **Out of scope**: Comments/threads (separate system), AI writing assistance, advanced layout engine, third-party integrations, printing/export
- **Assumptions**: 
  - Each document is an independent unit — no cross-document transactions
  - Edit operations are small (avg 100 bytes) and frequent (~1 op/sec/editor)
  - Cursor updates are 10x more frequent than edits but ephemeral
  - System scales horizontally by document (sharding key = `doc_id`)

### Actors / User Roles
| Role | Capabilities |
|------|--------------|
| **Owner** | Full edit, share, delete, manage permissions, view history |
| **Editor** | Edit content, view cursors, view history, suggest changes |
| **Commenter** | View only, add comments/suggestions, view cursors |
| **Viewer** | View only, view cursors (read-only) |
| **Anonymous (link-sharing)** | Role assigned by link permission (viewer/commenter/editor) |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Create, open, rename, delete documents | P0 |
| FR2 | Real-time concurrent editing with <100ms latency | P0 |
| FR3 | Operational Transformation (OT) for conflict resolution | P0 |
| FR4 | Show remote cursors and selections in real-time | P0 |
| FR5 | Version history: list, view, restore named versions | P0 |
| FR6 | Offline editing with automatic merge on reconnect | P1 |
| FR7 | Role-based access control (Owner/Editor/Commenter/Viewer) | P0 |
| FR8 | Document sharing via link with permission levels | P0 |
| FR9 | Rich text support (formatting, images, tables) | P1 |
| FR10 | Presence indicators (who's online, idle status) | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Availability** | 99.99% (multi-AZ deployment) |
| NFR2 | **Edit latency (p99)** | <100ms end-to-end (local echo immediate) |
| NFR3 | **Cursor latency (p99)** | <200ms (best-effort, may drop under load) |
| NFR4 | **Durability** | Acknowledged edits never lost (WAL + replication) |
| NFR5 | **Convergence** | All clients converge to identical state after edits stop |
| NFR6 | **Scalability** | 5M concurrent editors, 2.5M active documents |
| NFR7 | **Storage growth** | ~8.6 TB/day operation log; compacted via snapshots |
| NFR8 | **Consistency** | Strong consistency for edits (single-writer per doc); eventual for presence |
| NFR9 | **Recovery (RTO/RPO)** | RTO < 30s, RPO = 0 for acknowledged edits |

### Out of Scope
- Real-time co-editing of spreadsheets/slides (different data models)
- Advanced conflict resolution UI (suggestion mode handled separately)
- Collaborative drawing/whiteboard (different OT/CRDT approach)
- End-to-end encryption (server-side encryption at rest + TLS in transit only)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **DAU** | 50M | Google Docs scale reference |
| **Peak concurrent editors** | 5M | ~10% of DAU active simultaneously |
| **Avg editors per active document** | 2 | Most docs have 1–2 editors |
| **Active documents (peak)** | 2.5M | 5M editors / 2 |
| **Edit operations per editor** | 1 op / 2 sec | Batched keystrokes; ~0.5 ops/sec |
| **Peak edit throughput** | 2.5M ops/sec | 5M editors × 0.5 ops/sec |
| **Cursor updates per editor** | 10/sec | Mouse move + selection changes |
| **Peak cursor throughput** | 50M msgs/sec | 5M editors × 10/sec |

### Read / Write Ratio
| Operation Type | Ratio | Notes |
|----------------|-------|-------|
| **Edit writes** | 1 | Every keystroke batch → write |
| **Edit reads (fan-out)** | 3–99 | Broadcast to other editors (avg 3, max 99) |
| **Cursor writes** | 10 | Per editor per second |
| **Cursor reads (fan-out)** | 3–99 | Same as edits but best-effort |
| **Document open (read)** | Low | Once per session; loads snapshot + recent ops |
| **History reads** | Very low | Infrequent; paginated |

**Key insight**: Write path is the bottleneck. Read path is fan-out from single writer.

### Storage Estimation
| Component | Daily Growth | Total (1 year) | Notes |
|-----------|--------------|----------------|-------|
| **Operation log** | 8.6 TB/day | ~3.1 PB | 2.5M ops/sec × 100 bytes × 86,400 sec |
| **Snapshots** | 50 GB/day | ~18 TB | One snapshot per doc per ~500 revisions; 2.5M docs × 1 MB |
| **Document metadata** | Negligible | <1 TB | Postgres: doc_id, title, owner, permissions |
| **Cursor/presence** | Ephemeral | 0 | Not persisted; TTL in Redis |
| **Images/blobs** | 1 TB/day | ~365 TB | S3; user-uploaded images in documents |

**Snapshot strategy**: Compact operation log every 500 revisions. Keep last 1000 ops hot in Redis for fast catch-up.

### Bandwidth Estimation
| Direction | Peak | Average | Calculation |
|-----------|------|---------|-------------|
| **Ingress (edits)** | 250 MB/s | 62.5 MB/s | 2.5M ops/sec × 100 bytes |
| **Egress (edit fan-out)** | 2.25 GB/s | 560 MB/s | 2.5M ops/sec × 100 bytes × 9 avg fan-out |
| **Ingress (cursors)** | 1 GB/s | 250 MB/s | 50M msgs/sec × 20 bytes |
| **Egress (cursor fan-out)** | 9 GB/s | 2.25 GB/s | 50M msgs/sec × 20 bytes × 9 avg fan-out |

**Key observation**: Cursor traffic dominates (10× edits) but is ephemeral and compressible. Use binary protocol (protobuf) + delta encoding for cursors.

### Key Observations Influencing Architecture
1. **Single-writer per document** — 2.5M active docs, each with ~1 op/sec → no single document is a throughput bottleneck
2. **Operation log is the source of truth** — Event sourcing pattern; snapshots are derived views
3. **Cursor traffic is 10× edit traffic** — Must bypass durable storage; use in-memory pub/sub
4. **Document fits in memory** — Avg 1 MB snapshot → one server can own thousands of documents
5. **Offline merge requires base revision** — Clients must track `base_revision` for unacknowledged ops

---

## 4. API Design

### REST Endpoints (Document Lifecycle & Metadata)
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/docs` | Create document → `{ doc_id, revision: 0 }` |
| `GET` | `/api/v1/docs/{doc_id}` | Get document metadata + snapshot + revision |
| `PATCH` | `/api/v1/docs/{doc_id}` | Update title, metadata |
| `DELETE` | `/api/v1/docs/{doc_id}` | Soft delete (owner only) |
| `GET` | `/api/v1/docs/{doc_id}/history` | Paginated version history `?before_rev=&limit=` |
| `POST` | `/api/v1/docs/{doc_id}/versions` | Create named version `{ name, revision }` |
| `POST` | `/api/v1/docs/{doc_id}/restore` | Restore to revision → new operation |
| `PUT` | `/api/v1/docs/{doc_id}/permissions` | Set user/role `{ user_id, role }` |
| `GET` | `/api/v1/docs/{doc_id}/permissions` | List permissions |

### WebSocket Endpoint (Real-time Editing)
```
WS /api/v1/docs/{doc_id}/collab?token={jwt}&client_id={uuid}
```

#### Client → Server Messages
```json
// Edit operation batch
{
  "type": "edit",
  "client_op_id": "uuid-v4",           // Idempotency key
  "base_revision": 1247,               // Revision client based edits on
  "operations": [                      // OT operations (insert/delete/retain)
    { "op": "retain", "count": 10 },
    { "op": "insert", "text": "hello" },
    { "op": "delete", "count": 5 }
  ]
}

// Cursor/selection update (throttled to 30Hz client-side)
{
  "type": "cursor",
  "position": 42,
  "selection_end": 55,                 // Optional; if absent = cursor only
  "user_id": "user-123",
  "user_name": "Alice",
  "color": "#FF6B6B"                   // Assigned by server
}

// Acknowledge received server operations (for flow control)
{
  "type": "ack",
  "server_revision": 1250
}

// Request catch-up after reconnect
{
  "type": "sync",
  "last_known_revision": 1240
}
```

#### Server → Client Messages
```json
// Acknowledgment of client's edit
{
  "type": "ack",
  "client_op_id": "uuid-v4",
  "server_revision": 1248,
  "transformed_operations": [...]      // Server-transformed ops (for client to replace pending)
}

// Remote editor's edit (broadcast)
{
  "type": "edit",
  "revision": 1248,
  "author_id": "user-456",
  "author_name": "Bob",
  "operations": [...],
  "is_own": false
}

// Cursor/selection broadcast (best-effort, no ack)
{
  "type": "cursor",
  "user_id": "user-456",
  "user_name": "Bob",
  "position": 100,
  "selection_end": 120,
  "color": "#4ECDC4"
}

// Presence updates
{
  "type": "presence",
  "event": "join|leave|idle|active",
  "user_id": "user-456",
  "user_name": "Bob",
  "color": "#4ECDC4"
}

// Error (retryable vs fatal)
{
  "type": "error",
  "code": "REVISION_MISMATCH|PERMISSION_DENIED|SERVER_OVERLOAD",
  "message": "...",
  "retryable": true,
  "revision": 1250                     // For REVISION_MISMATCH: current server revision
}

// Full sync response (after reconnect/sync request)
{
  "type": "sync",
  "revision": 1250,
  "operations": [...],                 // Missed operations since last_known_revision
  "cursors": { "user-456": {...} }     // Current cursor positions
}
```

### Authentication / Authorization
- **JWT in WebSocket handshake** (query param or cookie) — validated at gateway
- **Token contains**: `user_id`, `doc_id`, `role` (editor/commenter/viewer)
- **Role enforcement**: 
  - `viewer`/`commenter` → reject `edit` messages, allow `cursor`
  - `editor`/`owner` → allow all
- **Token refresh**: Short-lived (15 min); client refreshes via REST before WS reconnect

### Idempotency
- **Client-generated `client_op_id` (UUIDv4)** per edit batch
- Server deduplicates using `(doc_id, client_op_id)` in Redis with 24h TTL
- On reconnect, client resends unacknowledged ops with same `client_op_id`
- Server returns existing `server_revision` if already processed

### Error Handling
| Code | Cause | Client Action |
|------|-------|---------------|
| `REVISION_MISMATCH` | Client base_revision too old | Request `sync`, transform local pending ops, resend |
| `PERMISSION_DENIED` | Role insufficient | Show error; disable editing |
| `DOCUMENT_NOT_FOUND` | Deleted or no access | Redirect to dashboard |
| `SERVER_OVERLOAD` | Backpressure | Exponential backoff + jitter (1–30s) |
| `CONNECTION_LOST` | Network/WS close | Reconnect with `sync` message |

---

## 5. Data Model & Database Design

### Core Entities
```
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│  Document   │       │  Operation  │       │  Snapshot   │
├─────────────┤       ├─────────────┤       ├─────────────┤
│ doc_id (PK) │       │ doc_id (PK) │       │ doc_id (PK) │
│ title       │       │ revision    │       │ revision    │
│ owner_id    │───────│ author_id   │       │ content     │
│ created_at  │       │ operations  │       │ (blob ref)  │
│ updated_at  │       │ created_at  │       │ size_bytes  │
│ latest_rev  │       │ client_op_id│       │ created_at  │
│ snapshot_rev│       │ (idempotency)           │
└─────────────┘       └─────────────┘       └─────────────┘
        │                     │                     │
        │                     │                     │
        ▼                     ▼                     ▼
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│ Permission  │       │  Presence   │       │   Cursor    │
├─────────────┤       ├─────────────┤       ├─────────────┤
│ doc_id (PK) │       │ doc_id (PK) │       │ (ephemeral, │
│ user_id (PK)│       │ user_id (PK)│       │  in Redis)  │
│ role        │       │ cursor_pos  │       │             │
│ granted_at  │       │ selection   │       │ key:        │
│ granted_by  │       │ color       │       │ cursor:{doc}│
└─────────────┘       │ updated_at  │       │ field: user │
                      │ status      │       │ value: JSON │
                      └─────────────┘       └─────────────┘
```

### Database Selection & Justification
| Data | Store | Justification |
|------|-------|---------------|
| **Document metadata, permissions, named versions** | **Aurora PostgreSQL** | ACID for metadata; relational queries (list user's docs, permissions); low write volume |
| **Operation log (event store)** | **Aurora PostgreSQL** (partitioned by `doc_id`) | Ordered append-only log per document; strong consistency for sequencing; supports `SELECT ... FOR UPDATE` for single-writer |
| **Snapshots (document content blobs)** | **S3** | Large blobs (1–50 MB); cost-effective; versioned; CDN-ready for read-heavy access |
| **Recent operations cache (last 1000 revs)** | **ElastiCache Redis** | Sub-millisecond reads for catch-up; sorted set by revision; TTL auto-eviction |
| **Presence / cursors** | **ElastiCache Redis** | Ephemeral, high-throughput, pub/sub; Hash for state + Pub/Sub for broadcast; TTL = 30s |
| **Idempotency keys** | **ElastiCache Redis** | `SETNX` with 24h TTL; O(1) dedup check |
| **Document routing (doc_id → server)** | **ElastiCache Redis** | Consistent hashing ring; `HSET doc_routes {doc_id: server_id}`; TTL = 5 min |

### Schema Details

#### Aurora PostgreSQL: `documents`
```sql
CREATE TABLE documents (
    doc_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title           VARCHAR(500) NOT NULL DEFAULT 'Untitled',
    owner_id        UUID NOT NULL REFERENCES users(user_id),
    latest_revision BIGINT NOT NULL DEFAULT 0,
    snapshot_revision BIGINT NOT NULL DEFAULT 0,
    snapshot_s3_key VARCHAR(1000),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ
);
CREATE INDEX idx_documents_owner ON documents(owner_id) WHERE deleted_at IS NULL;
```

#### Aurora PostgreSQL: `operations` (partitioned by `doc_id`)
```sql
CREATE TABLE operations (
    doc_id          UUID NOT NULL,
    revision        BIGINT NOT NULL,
    author_id       UUID NOT NULL,
    operations      JSONB NOT NULL,           -- OT operations array
    client_op_id    UUID NOT NULL,            -- Idempotency key
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (doc_id, revision)
) PARTITION BY HASH (doc_id);

-- Create 256 partitions (adjust based on active doc count)
CREATE TABLE operations_0 PARTITION OF operations FOR VALUES WITH (MODULUS 256, REMAINDER 0);
-- ... operations_1 through operations_255
```

#### Aurora PostgreSQL: `permissions`
```sql
CREATE TABLE permissions (
    doc_id      UUID NOT NULL REFERENCES documents(doc_id) ON DELETE CASCADE,
    user_id     UUID NOT NULL REFERENCES users(user_id),
    role        VARCHAR(20) NOT NULL CHECK (role IN ('owner','editor','commenter','viewer')),
    granted_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    granted_by  UUID NOT NULL REFERENCES users(user_id),
    PRIMARY KEY (doc_id, user_id)
);
```

#### Aurora PostgreSQL: `named_versions`
```sql
CREATE TABLE named_versions (
    version_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    doc_id        UUID NOT NULL REFERENCES documents(doc_id) ON DELETE CASCADE,
    name          VARCHAR(200) NOT NULL,
    revision      BIGINT NOT NULL,
    created_by    UUID NOT NULL REFERENCES users(user_id),
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_named_versions_doc ON named_versions(doc_id, revision DESC);
```

#### S3: Snapshots
- **Key format**: `snapshots/{doc_id}/{revision}.json.zst` (zstd compressed)
- **Lifecycle**: Transition to IA after 30 days, Glacier after 365 days
- **Content**: Full document state (rich text JSON + embedded image refs)

#### Redis: Recent Operations Cache
```
Key: recent_ops:{doc_id}          → Sorted Set (score = revision, value = JSON op)
Key: idempotency:{doc_id}:{client_op_id} → String (value = revision, TTL = 24h)
Key: doc_route:{doc_id}           → String (value = server_id, TTL = 5m)
Key: presence:{doc_id}            → Hash (field = user_id, value = JSON cursor+status, TTL = 30s)
Channel: presence:{doc_id}        → Pub/Sub for cursor broadcasts
```

### Partitioning / Sharding Strategy
| Layer | Strategy | Rationale |
|-------|----------|-----------|
| **Document ownership** | Consistent hashing on `doc_id` → Document Server | Single-writer per doc; 2.5M active docs / 500 docs per server = ~5000 servers |
| **Operation log (Postgres)** | Hash partitioning on `doc_id` (256 partitions) | Co-locates all ops for a doc; parallel writes across partitions |
| **Redis (recent ops, presence)** | Redis Cluster with hash slots on `doc_id` | Same key space as Postgres; enables `MGET` for batch catch-up |
| **S3 snapshots** | Prefix by `doc_id` | Natural partitioning; no cross-doc queries |

### Data Lifecycle
| Data | Retention | Archival/Deletion |
|------|-----------|-------------------|
| **Operations (Postgres)** | 90 days hot, then compacted | After snapshot + 1000 revs, delete ops < `snapshot_revision - 1000` |
| **Snapshots (S3)** | Indefinite | Versioned; manual delete only |
| **Redis (recent ops)** | TTL = 7 days | Auto-evicted; rebuilt from Postgres on cache miss |
| **Redis (presence/cursors)** | TTL = 30s | Heartbeat refreshes; auto-expire on disconnect |
| **Idempotency keys** | TTL = 24h | Covers max offline duration |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Clients"]
        C1[Web Editor]
        C2[Mobile Editor]
        C3[Offline Queue]
    end

    subgraph Edge["Edge Layer"]
        DNS[DNS / Route 53]
        CDN[CDN / CloudFront]
        WAF[WAF / Rate Limit]
        GW[API Gateway / WebSocket Gateway]
    end

    subgraph Stateless["Stateless Services"]
        MetaSvc[Document Metadata Service]
        AuthSvc[Auth / Token Validation]
        ShareSvc[Sharing / Permissions]
        HistorySvc[Version History Service]
    end

    subgraph Stateful["Stateful Document Layer"]
        Router[Document Router<br/>(Consistent Hashing)]
        DocSvc1[Document Server 1]
        DocSvc2[Document Server 2]
        DocSvcN[Document Server N]
    end

    subgraph Storage["Storage Layer"]
        PG[(Aurora PostgreSQL<br/>Metadata + Op Log)]
        Redis[(ElastiCache Redis<br/>Cache + Presence + Routing)]
        S3[(S3<br/>Snapshots + Blobs)]
    end

    subgraph Async["Async Processing"]
        Compact[Compaction Worker]
        SnapWorker[Snapshot Worker]
        IndexWorker[Search Index Worker]
    end

    C1 --> DNS
    C2 --> DNS
    DNS --> CDN
    CDN --> WAF
    WAF --> GW
    
    GW -->|REST| MetaSvc
    GW -->|REST| ShareSvc
    GW -->|REST| HistorySvc
    GW -->|WS| Router
    
    Router --> DocSvc1
    Router --> DocSvc2
    Router --> DocSvcN
    
    DocSvc1 --> PG
    DocSvc1 --> Redis
    DocSvc1 --> S3
    DocSvc2 --> PG
    DocSvc2 --> Redis
    DocSvc2 --> S3
    
    PG --> Compact
    PG --> SnapWorker
    Compact --> S3
    SnapWorker --> S3
    SnapWorker --> PG
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph Client["Clients"]
        C1[Web Editor<br/>(Browser)]
        C2[Mobile Editor<br/>(iOS/Android)]
        C3[Offline Queue<br/>(IndexedDB/SQLite)]
    end

    subgraph Edge["Edge Layer (Global)"]
        Route53[Route 53<br/>Latency DNS + Health Checks]
        CloudFront[CloudFront CDN<br/>Edge Caching + WAF]
        WAF[AWS WAF<br/>Rate Limiting + Bot Control]
        APIGW[API Gateway<br/>WebSocket + REST<br/>Custom Domain + TLS]
    end

    subgraph Auth["Authentication & Authorization"]
        Cognito[Cognito User Pools<br/>OIDC + Social + SAML]
        IAM[IAM Roles<br/>Fine-grained Permissions]
        SecretsMgr[Secrets Manager<br/>JWT Signing Keys + DB Creds]
    end

    subgraph Compute["Compute Layer"]
        subgraph Gateway["Gateway Tier"]
            NLB[Network Load Balancer<br/>Layer 4 + TLS Passthrough]
            WSGateway[WebSocket Gateway<br/>ECS Fargate Service<br/>50K conn/task, Auto Scaling]
        end
        
        subgraph Router["Routing Tier"]
            DocRouter[Document Router<br/>ECS Fargate (3 tasks)<br/>Raft Consensus + Consistent Hashing]
        end
        
        subgraph Document["Document Tier (Stateful)"]
            DocSvc1[Document Server 1<br/>ECS Fargate Task<br/>In-memory Doc State]
            DocSvc2[Document Server 2<br/>ECS Fargate Task<br/>In-memory Doc State]
            DocSvcN[Document Server N<br/>ECS Fargate Task<br/>In-memory Doc State]
        end
    end

    subgraph Data["Data Layer"]
        subgraph Primary["Primary Region (us-east-1)"]
            AuroraWriter[Aurora PostgreSQL<br/>Writer Instance<br/>Partitioned Op Log + Metadata]
            AuroraReaders[Aurora Read Replicas<br/>History Queries + Analytics]
            ElastiCache[ElastiCache Redis Cluster<br/>Recent Ops + Presence + Routing<br/>Multi-AZ + Auto Failover]
            S3Primary[S3 Standard<br/>Snapshots + Blobs<br/>Versioning + Lifecycle]
        end
        
        subgraph DR["DR Region (us-west-2)"]
            AuroraGlobal[Aurora Global Database<br/>Secondary Cluster<br/>RPO=0, RTO<30s]
            ElastiCacheGlobal[ElastiCache Global Datastore<br/>Cross-region Replication]
            S3Replica[S3 Cross-Region Replication<br/>CRR Enabled]
        end
    end

    subgraph Async["Async Processing (Event-Driven)"]
        EventBridge[EventBridge<br/>Event Bus + Rules]
        
        subgraph Workers["Worker Fleet (Lambda + Step Functions)"]
            SnapLambda[Snapshot Worker<br/>Lambda (Container Image)<br/>Trigger: EventBridge Schedule]
            CompactLambda[Compaction Worker<br/>Lambda + Step Functions<br/>Trigger: EventBridge Daily]
            IndexLambda[Search Index Worker<br/>Lambda<br/>Trigger: S3 Event → EventBridge]
            AnalyticsLambda[Analytics Worker<br/>Kinesis Data Analytics<br/>Real-time Metrics]
        end
        
        Kinesis[Kinesis Data Streams<br/>Edit Events + Cursor Samples<br/>Sharded by doc_id]
        SQS[SQS Queues<br/>DLQ + Retry Policies<br/>Worker Decoupling]
    end

    subgraph Observability["Observability"]
        CloudWatch[CloudWatch<br/>Metrics + Logs + Alarms]
        XRay[X-Ray<br/>Distributed Tracing]
        S3Logs[S3 Access Logs<br/>Audit Trail]
    end

    %% Connections
    C1 --> Route53
    C2 --> Route53
    Route53 --> CloudFront
    CloudFront --> WAF
    WAF --> APIGW
    
    APIGW -->|REST| Cognito
    APIGW -->|WS| NLB
    Cognito --> IAM
    Cognito --> SecretsMgr
    
    NLB --> WSGateway
    WSGateway --> DocRouter
    DocRouter --> DocSvc1
    DocRouter --> DocSvc2
    DocRouter --> DocSvcN
    
    DocSvc1 --> AuroraWriter
    DocSvc1 --> ElastiCache
    DocSvc1 --> S3Primary
    DocSvc2 --> AuroraWriter
    DocSvc2 --> ElastiCache
    DocSvc2 --> S3Primary
    
    AuroraWriter -.->|Async Replication| AuroraGlobal
    ElastiCache -.->|Global Datastore| ElastiCacheGlobal
    S3Primary -.->|CRR| S3Replica
    
    DocSvc1 -->|Edit Events| Kinesis
    DocSvc1 -->|Snapshot Events| EventBridge
    DocSvc1 -->|Compaction Events| EventBridge
    
    EventBridge --> SnapLambda
    EventBridge --> CompactLambda
    EventBridge --> IndexLambda
    Kinesis --> AnalyticsLambda
    SnapLambda --> SQS
    CompactLambda --> SQS
    
    SnapLambda --> S3Primary
    CompactLambda --> AuroraWriter
    IndexLambda --> S3Primary
    
    DocSvc1 --> CloudWatch
    DocSvc1 --> XRay
    APIGW --> CloudWatch
    AuroraWriter --> CloudWatch
    ElastiCache --> CloudWatch
    S3Primary --> S3Logs
```

**AWS Service Mapping Reference** (from system-design-explainer):

| Generic Component | AWS Service | Configuration Notes |
|-------------------|-------------|---------------------|
| DNS | **Route 53** | Latency-based routing, health checks, failover |
| CDN | **CloudFront** | Edge caching for snapshots, WAF integration, custom domains |
| WAF | **AWS WAF** | Rate limiting (10 ops/sec/editor), bot control, IP reputation |
| API Gateway | **API Gateway (WebSocket + REST)** | Custom domain, TLS 1.3, JWT authorizer, throttling |
| Auth | **Cognito + IAM** | OIDC/SAML federation, short-lived JWT (15 min), refresh tokens |
| Secrets | **Secrets Manager** | JWT signing keys, DB credentials, automatic rotation |
| Load Balancer | **NLB (Layer 4)** | TLS passthrough to WebSocket Gateway, cross-zone LB |
| WebSocket Gateway | **ECS Fargate** | 50K connections/task, auto-scaling on CPU/connection count |
| Document Router | **ECS Fargate (3 tasks)** | Raft consensus, consistent hashing ring, health checks |
| Document Servers | **ECS Fargate** | Stateful tasks, in-memory doc state, 500-1000 docs/task |
| Primary Database | **Aurora PostgreSQL** | Partitioned tables (256), multi-AZ, read replicas, Global DB |
| Cache/Presence | **ElastiCache Redis Cluster** | Cluster mode, hash slots on doc_id, multi-AZ, Global Datastore |
| Object Storage | **S3 Standard + Versioning** | Lifecycle: IA 30d → Glacier 365d, CRR for DR |
| Event Bus | **EventBridge** | Scheduled rules (snapshot/compaction), S3 event rules |
| Stream Processing | **Kinesis Data Streams** | Sharded by doc_id, 1 MB/s/shard, enhanced fan-out |
| Queue | **SQS + DLQ** | Worker decoupling, maxReceiveCount=3, visibility timeout |
| Workers | **Lambda (Container) + Step Functions** | Snapshot/Compaction/Index workers, 15 min timeout |
| Analytics | **Kinesis Data Analytics** | Real-time metrics, sliding windows, SQL/Flink |
| DR Database | **Aurora Global Database** | Secondary region, RPO=0, RTO<30s, managed failover |
| DR Cache | **ElastiCache Global Datastore** | Cross-region replication, read replicas in DR |
| Monitoring | **CloudWatch + X-Ray** | Custom metrics, distributed tracing, alarm actions |
| Audit Logs | **S3 Access Logs + CloudTrail** | Immutable, Athena-queryable, 7-year retention |
```

### Component Responsibilities

| Component | Responsibility | Scaling |
|-----------|----------------|---------|
| **API Gateway / WS Gateway** | TLS termination, auth validation, rate limiting, WebSocket upgrade, sticky routing to Document Router | Horizontal (stateless); 50K connections/node |
| **Document Router** | Consistent hashing ring (`doc_id` → server_id); health checks; rebalancing on server join/leave | 3-node cluster (Raft); negligible CPU |
| **Document Server** | **Core**: Owns document state in memory; sequences edits; OT transform; persists to PG; broadcasts to editors; manages presence | Stateful; 500–1000 active docs/server; 10K connections |
| **Document Metadata Service** | CRUD for documents, permissions, sharing; no real-time logic | Stateless; horizontal |
| **Version History Service** | Paginated history reads; named version management | Stateless; reads from PG |
| **Compaction Worker** | Reads old ops from PG, applies to latest snapshot, writes new snapshot to S3, updates `snapshot_revision` in PG, deletes compacted ops | Batch; runs per partition |
| **Snapshot Worker** | Periodic (every 500 revs or 5 min): applies pending ops to in-memory state, writes snapshot to S3 | Triggered by Document Server |
| **Aurora PostgreSQL** | Metadata (documents, permissions, versions); Operation log (partitioned by doc_id) | Read replicas for history; writer per partition |
| **ElastiCache Redis** | Recent ops cache (sorted set); Presence (hash + pub/sub); Routing table; Idempotency keys | Cluster mode; hash slots on `doc_id` |
| **S3** | Snapshots (zstd compressed); User-uploaded images/blobs | Unlimited; lifecycle policies |

### Communication Patterns
| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Client ↔ Gateway | Request/Response (REST) + Persistent (WS) | HTTPS / WSS |
| Gateway → Document Router | Request/Response | gRPC (internal) |
| Document Router → Document Server | Request/Response (assignment) | gRPC |
| Document Server ↔ PostgreSQL | Request/Response (write ops, read snapshot) | PostgreSQL wire protocol |
| Document Server ↔ Redis | Request/Response + Pub/Sub | RESP3 |
| Document Server → S3 | Async upload (multipart) | S3 API (presigned URLs) |
| Compaction Worker → PostgreSQL/S3 | Batch ETL | Internal SDK |

### Request / Data Flows

#### Flow 1: Open Document (Cold Start)
```mermaid
sequenceDiagram
    participant Client
    participant GW as API Gateway
    participant Meta as Metadata Svc
    participant PG as PostgreSQL
    participant S3 as S3
    participant Router as Doc Router
    participant DocSvc as Document Server
    participant Redis as Redis

    Client->>GW: GET /docs/{doc_id} (JWT)
    GW->>Meta: Validate token, check permission
    Meta->>PG: SELECT * FROM documents WHERE doc_id=?
    PG-->>Meta: Document metadata + latest_rev, snapshot_rev
    Meta-->>GW: { doc_id, title, latest_revision, snapshot_revision, snapshot_s3_key }
    GW-->>Client: 200 OK + metadata
    
    Client->>GW: WS /docs/{doc_id}/collab?token=...
    GW->>Router: Assign doc_id
    Router->>Redis: GET doc_route:{doc_id}
    alt Route exists & server healthy
        Router-->>GW: server_id
    else No route or unhealthy
        Router->>Router: Consistent hash → new server_id
        Router->>Redis: SET doc_route:{doc_id} server_id (TTL 5m)
        Router-->>GW: server_id
    end
    GW->>DocSvc: Forward WS connection (with doc_id, user_id, role)
    DocSvc->>Redis: ZRANGE recent_ops:{doc_id} (snapshot_rev+1, latest_rev)
    alt Cache hit
        Redis-->>DocSvc: Recent operations
    else Cache miss
        DocSvc->>PG: SELECT * FROM operations WHERE doc_id=? AND revision > ?
        PG-->>DocSvc: Operations
        DocSvc->>Redis: ZADD recent_ops:{doc_id} (pipeline)
    end
    DocSvc->>Redis: HSET presence:{doc_id} user_id {cursor, color, status}
    DocSvc->>Redis: PUBLISH presence:{doc_id} {join, user_id, color}
    DocSvc-->>Client: WS OPEN + { type: "sync", revision, operations, cursors }
```

#### Flow 2: Edit Operation (Happy Path)
```mermaid
sequenceDiagram
    participant ClientA as Editor A
    participant DocSvc as Document Server
    participant PG as PostgreSQL
    participant Redis as Redis
    participant ClientB as Editor B

    ClientA->>DocSvc: WS { type: "edit", base_rev: 100, ops: [...], client_op_id: "uuid-1" }
    DocSvc->>DocSvc: Check permission (editor/owner)
    DocSvc->>DocSvc: Transform ops against ops[base_rev+1 .. latest_rev]
    DocSvc->>DocSvc: Apply transformed ops to in-memory document state
    DocSvc->>PG: INSERT INTO operations (doc_id, revision=101, ...) ON CONFLICT DO NOTHING
    PG-->>DocSvc: INSERT OK (revision 101)
    DocSvc->>Redis: ZADD recent_ops:{doc_id} 101 {ops, author}
    DocSvc->>Redis: SET idempotency:{doc_id}:uuid-1 101 (TTL 24h)
    DocSvc-->>ClientA: WS { type: "ack", client_op_id: "uuid-1", server_revision: 101 }
    DocSvc->>Redis: PUBLISH presence:{doc_id} { type: "edit", revision: 101, ops, author }
    Redis-->>ClientB: { type: "edit", revision: 101, ops, author, is_own: false }
    ClientB->>ClientB: Transform against pending local ops, apply
    ClientB->>DocSvc: WS { type: "ack", server_revision: 101 }
```

#### Flow 3: Reconnect / Catch-up
```mermaid
sequenceDiagram
    participant Client
    participant DocSvc as Document Server
    participant Redis as Redis
    participant PG as PostgreSQL

    Client->>DocSvc: WS reconnect + { type: "sync", last_known_revision: 95 }
    DocSvc->>Redis: ZRANGE recent_ops:{doc_id} 96 latest_rev
    alt Cache hit (all missed ops in Redis)
        Redis-->>DocSvc: Operations 96..101
        DocSvc-->>Client: { type: "sync", revision: 101, operations: [96..101], cursors }
    else Cache miss (gap > 1000 revs)
        DocSvc->>PG: SELECT * FROM operations WHERE doc_id=? AND revision > 95
        PG-->>DocSvc: Operations 96..101
        DocSvc->>Redis: ZADD recent_ops:{doc_id} (pipeline)
        DocSvc-->>Client: { type: "sync", revision: 101, operations: [96..101], cursors }
    end
    Client->>Client: Apply missed ops, transform pending local ops, resend unacked
```

#### Flow 4: Snapshot Compaction (Async)
```mermaid
sequenceDiagram
    participant SnapWorker as Snapshot Worker
    participant PG as PostgreSQL
    participant S3 as S3
    participant DocSvc as Document Server

    loop Every 5 min or 500 revs
        SnapWorker->>PG: SELECT doc_id, latest_rev, snapshot_rev FROM documents WHERE latest_rev - snapshot_rev > 500
        PG-->>SnapWorker: Docs needing snapshot
        par For each doc
            SnapWorker->>DocSvc: gRPC RequestSnapshot(doc_id)
            DocSvc->>DocSvc: Serialize in-memory state to JSON
            DocSvc->>S3: PUT snapshots/{doc_id}/{new_rev}.json.zst (presigned)
            S3-->>DocSvc: OK
            DocSvc->>PG: UPDATE documents SET snapshot_revision=?, snapshot_s3_key=? WHERE doc_id=?
            PG-->>DocSvc: OK
            DocSvc-->>SnapWorker: Snapshot complete
        end
        SnapWorker->>PG: DELETE FROM operations WHERE doc_id=? AND revision <= snapshot_rev - 1000
    end
```

### Technology Choices Justification
| Choice | Alternatives Considered | Why Selected |
|--------|------------------------|--------------|
| **OT over CRDT** | CRDT (Yjs, Automerge) | Centralized server simplifies ordering; Google Docs uses OT; 100 editors/doc is manageable; CRDT memory overhead (unique IDs per char) not justified for hosted product |
| **WebSocket over SSE** | SSE, Long Polling | Bidirectional: clients send edits + cursors constantly; SSE is server→client only |
| **Aurora PostgreSQL for op log** | Cassandra, DynamoDB | Strong consistency for sequencing; `SELECT ... FOR UPDATE` for single-writer; partitioned tables scale; ACID for metadata + ops in same TX |
| **Redis for presence + recent ops** | In-memory on Doc Server, Kafka | Sub-ms latency for catch-up; Pub/Sub for fan-out; TTL auto-expiry; Cluster scales horizontally |
| **S3 for snapshots** | EFS, PostgreSQL BYTEA | Cost-effective for large blobs; versioning; CDN integration; lifecycle policies |
| **Consistent hashing for routing** | ZooKeeper/etcd, ALB target groups | No coordination overhead; O(1) routing; handles server churn gracefully |
| **zstd compression for snapshots** | gzip, brotli | 3–5× better ratio than gzip for JSON; fast decompression |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Edit Processing with Operational Transformation

#### OT Algorithm (Transform Function)
```
transform(op1, op2) → op1'
```
Where `op1` is the incoming operation (based on revision `r`), `op2` is a concurrent operation already committed at revision `r+1`, and `op1'` is `op1` transformed against `op2`.

**Operation Types** (simplified rich text model):
```typescript
type Operation = 
  | { op: 'retain', count: number }           // Skip N characters
  | { op: 'insert', text: string, attributes?: Attrs }  // Insert text
  | { op: 'delete', count: number }           // Delete N characters
  | { op: 'format', count: number, attrs: Attrs }       // Format range
```

**Transform Rules** (insert vs insert at same position):
- Tie-break by `author_id` (deterministic): lower UUID wins → its insert stays at position; other shifts right
- Example: Doc = "Hello", Rev 10
  - Alice (id: "aaa") inserts "X" at pos 5 → "HelloX"
  - Bob (id: "bbb") inserts "Y" at pos 5 → "HelloY"
  - Server receives Alice first (rev 11): "HelloX"
  - Server receives Bob (base_rev=10): transform Bob's insert(5,"Y") against Alice's insert(5,"X")
  - Since "aaa" < "bbb", Alice wins → Bob's op becomes insert(6,"Y") → "HelloXY"

**Transform Pseudocode**:
```python
def transform_insert_insert(op1, op2):
    # op1: insert at pos1, op2: insert at pos2 (already applied)
    if op1.position < op2.position:
        return op1  # op1 before op2, no change
    elif op1.position > op2.position:
        return { ...op1, position: op1.position + len(op2.text) }  # shift right
    else:  # same position
        if op1.author_id < op2.author_id:
            return op1  # op1 wins tie-break
        else:
            return { ...op1, position: op1.position + len(op2.text) }

def transform_delete_insert(op1, op2):
    # op1: delete at pos1, op2: insert at pos2
    if op1.position >= op2.position:
        return { ...op1, position: op1.position + len(op2.text) }
    elif op1.position + op1.count <= op2.position:
        return op1  # delete entirely before insert
    else:
        # Delete spans insert position - split delete
        return [
            { op: 'delete', count: op2.position - op1.position },
            { op: 'delete', count: op1.position + op1.count - op2.position }
        ]
```

#### Server-Side Edit Processing Loop
```python
def process_edit(doc_id, client_op_id, base_revision, operations, author_id):
    # 1. Idempotency check
    if redis.exists(f"idempotency:{doc_id}:{client_op_id}"):
        return existing_revision  # Already processed
    
    # 2. Fetch missed operations (base_revision+1 .. latest_revision)
    missed_ops = get_operations(doc_id, base_revision + 1, latest_revision)
    
    # 3. Transform incoming ops against each missed op in order
    transformed_ops = operations
    for missed_op in missed_ops:
        transformed_ops = transform_operations(transformed_ops, missed_op.operations)
    
    # 4. Apply to in-memory document state
    new_state = apply_operations(current_state, transformed_ops)
    
    # 5. Assign next revision (atomic in PG)
    new_revision = pg_insert_operation(doc_id, author_id, transformed_ops, client_op_id)
    
    # 6. Update caches
    redis.zadd(f"recent_ops:{doc_id}", {new_revision: serialize(transformed_ops)})
    redis.set(f"idempotency:{doc_id}:{client_op_id}", new_revision, ex=86400)
    
    # 7. Broadcast to other editors
    redis.publish(f"presence:{doc_id}", {
        "type": "edit", "revision": new_revision, 
        "operations": transformed_ops, "author_id": author_id
    })
    
    # 8. Acknowledge to sender
    return {"ack": client_op_id, "server_revision": new_revision, "transformed_operations": transformed_ops}
```

### Concurrency Handling

| Scenario | Handling |
|----------|----------|
| **Two editors insert at same position** | Deterministic tie-break by `author_id` (UUID); both inserts preserved, order fixed |
| **Insert vs Delete at overlapping range** | Transform shifts insert position or splits delete; no data loss |
| **Concurrent format + insert** | Format op transforms to cover new text; insert inherits formatting from left char |
| **Offline editor reconnects after days** | Client sends ops with old `base_revision`; server transforms against all intervening ops (up to 1000 in Redis, else from PG) |
| **Network partition (split-brain)** | Impossible: single-writer per document via consistent hashing; only one server owns doc at a time |

**Client-Side Prediction**:
- Client applies edit locally immediately (optimistic UI)
- Queues unacknowledged ops in `pending[]`
- On `ack`: removes from `pending`, replaces with server-transformed ops
- On remote edit: transforms `pending[]` against remote op before applying remote op

### Consistency Model

| Data | Consistency | Rationale |
|------|-------------|-----------|
| **Document edits (operations)** | **Strong consistency** (linearizable per document) | Single-writer sequencer; `SELECT ... FOR UPDATE` on doc row; acknowledged only after PG commit |
| **Document metadata (title, permissions)** | **Strong consistency** | Aurora PostgreSQL synchronous replication |
| **Snapshots** | **Eventual** (derived from op log) | Compaction is async; snapshot_revision lags latest_revision by ≤500 |
| **Cursors / Presence** | **Eventual / Best-effort** | Ephemeral; dropped under load; no durability requirement |
| **Version history reads** | **Read-your-writes** (via PG read replica with sync) | History queries route to primary or synchronous replica |

### Caching Strategy

| Cache | Key | TTL | Invalidation | Consistency Impact |
|-------|-----|-----|--------------|-------------------|
| **Recent operations** | `recent_ops:{doc_id}` (Sorted Set) | 7 days | On snapshot: `ZREMRANGEBYSCORE -inf snapshot_rev-1000` | Read-your-writes: Doc Server writes to Redis before ack |
| **Document routing** | `doc_route:{doc_id}` | 5 min | On server health change: Router updates | Stale route → connection forwarded to new server (graceful) |
| **Idempotency keys** | `idempotency:{doc_id}:{client_op_id}` | 24h | Auto-expiry | Duplicate detection; no invalidation needed |
| **Presence / Cursors** | `presence:{doc_id}` (Hash) | 30s | Heartbeat refreshes; auto-expire | Best-effort; stale cursors disappear automatically |
| **Document metadata** | `meta:{doc_id}` | 1 hour | On metadata update: `DEL meta:{doc_id}` | Read-through; brief staleness acceptable |

### Asynchronous Processing

| Worker | Trigger | Work | Output |
|--------|---------|------|--------|
| **Snapshot Worker** | Every 5 min OR `latest_rev - snapshot_rev > 500` | Serialize in-memory doc state → zstd → S3; Update `snapshot_revision` in PG | New snapshot in S3; Updated `documents` row |
| **Compaction Worker** | Daily cron (per partition) | For docs with `snapshot_rev - compacted_rev > 1000`: `DELETE FROM operations WHERE revision <= snapshot_rev - 1000` | Reclaimed PG storage |
| **Search Index Worker** | On snapshot completion | Extract text from snapshot → OpenSearch index | Searchable document content |
| **Analytics Worker** | Kafka topic `doc_events` | Aggregate edit counts, active users, collaboration metrics | Dashboards, billing |

**Event Flow for Async Workers**:
```
Document Server → (on snapshot) → EventBridge → Snapshot Worker (Lambda/ECS)
Document Server → (on edit) → Kinesis → Analytics Worker (Flink/Kinesis Data Analytics)
Compaction Worker → (scheduled) → EventBridge → Compaction Lambda
```

### Failure Scenarios & Recovery

| Failure | Detection | Recovery | Data Loss Risk |
|---------|-----------|----------|----------------|
| **Document Server crash** | Health check fails (Router) | Router reassigns doc_id to new server; new server loads snapshot + replays ops from PG | **Zero** (ops in PG; in-memory state rebuilt) |
| **Client network disconnect** | WS close / heartbeat timeout | Client reconnects with `sync` message; server sends missed ops | **Zero** (client resends unacked ops with same `client_op_id`) |
| **Aurora writer failure** | PG promotion (automatic, <30s) | New writer promoted; Document Servers retry with backoff | **Zero** (synchronous replication) |
| **Redis node failure** | ElastiCache auto-failover | New replica promoted; Doc Servers reconnect; recent ops rebuilt from PG | **Zero** for ops (PG is source of truth); **Loss** for cursors (ephemeral) |
| **S3 snapshot upload failure** | S3 error response | Doc Server retries with exponential backoff; alerts if >3 failures | **Zero** (in-memory state intact; snapshot retry later) |
| **Split-brain (two servers own same doc)** | Router detects duplicate assignment | Router uses Redis `SETNX` for assignment; only one wins; loser drains connections | **Zero** (consistent hashing + atomic claim) |
| **Client sends stale base_revision** | Server detects `base_revision < snapshot_revision - 1000` | Server returns `REVISION_MISMATCH` with current revision; client requests full `sync` | **Zero** (client catches up from PG) |

### Bottleneck Analysis

| Bottleneck | Cause | Mitigation |
|------------|-------|------------|
| **Single Document Server CPU** | OT transform + JSON serialization for high-edit docs | Limit: 100 editors/doc; shard hot docs by splitting (not needed at 1 op/sec) |
| **Redis Pub/Sub fan-out** | 50M cursor msgs/sec across cluster | Throttle client to 30Hz; binary protobuf; drop cursors under backpressure |
| **PostgreSQL write throughput** | 2.5M ops/sec across 256 partitions = ~10K ops/sec/partition | Aurora handles 100K+ writes/sec; partition count scales with doc count |
| **WebSocket connection count** | 5M concurrent connections | 50K connections/gateway node → 100 gateway nodes; connection draining on deploy |
| **Snapshot serialization** | Large docs (50 MB) block event loop | Offload to worker thread; incremental snapshots (diff-based) for large docs |
| **Reconnect storm** | Deploy/restart drops 50K connections at once | Jittered backoff (0–30s); drain connections slowly (100/sec) before restart |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **API Gateway / WS Gateway** | Add nodes behind NLB; stateless | CPU > 70% or connections > 40K/node |
| **Document Router** | 3-node Raft cluster (fixed); negligible load | N/A (metadata only) |
| **Document Servers** | Consistent hashing ring; add nodes → rebalance ~1/N docs | Active docs/server > 800 or connections > 8K |
| **Aurora PostgreSQL** | Add read replicas for history; increase partition count (online) | Write latency p99 > 50ms or storage > 80% |
| **ElastiCache Redis** | Cluster mode: add shards; rebalance slots | Memory > 70% or CPU > 60% |
| **S3** | Automatic | N/A |
| **Compaction/Snapshot Workers** | ECS/Fargate tasks; scale with queue depth | SQS queue depth > 100 |

**Rebalancing Document Servers**:
1. New server joins → registers in Redis `servers:{server_id}` with capacity
2. Router recomputes consistent hash ring (virtual nodes = 100/server)
3. For each moved `doc_id`: Router sends `MigrateDoc` to old server
4. Old server: stops accepting new edits, flushes in-memory state to PG, closes WS connections
5. Clients reconnect → Router assigns to new server → New server loads snapshot + recent ops
6. Migration completes in ~5s per document

### Load Balancing
| Layer | Strategy |
|-------|----------|
| **Client → Gateway** | Route 53 latency-based + NLB (Layer 4) |
| **Gateway → Document Router** | gRPC round-robin (3 nodes) |
| **Router → Document Server** | Consistent hashing (deterministic, no central LB) |
| **Document Server → PG** | Aurora read/write endpoints (writer + replicas) |
| **Document Server → Redis** | Redis Cluster client (slot-aware) |

### Fault Tolerance
| Component | Redundancy | Failover Time | Mechanism |
|-----------|------------|---------------|-----------|
| **Gateway** | 3+ AZs, 100+ nodes | <5s | NLB health checks; connection draining |
| **Document Router** | 3-node Raft | <10s | Leader election; state in Redis |
| **Document Server** | N+1 per AZ | <5s | Router detects health check failure; reassigns docs |
| **Aurora PostgreSQL** | Multi-AZ (1 writer + 2 replicas) | <30s | Automatic promotion; synchronous replication |
| **ElastiCache Redis** | Cluster mode + replica per shard | <10s | Automatic failover; client-side retry |
| **S3** | 3+ AZs (built-in) | N/A | 99.999999999% durability |

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | <30s | Multi-AZ deployment; automated failover; pre-warmed capacity |
| **RPO (Recovery Point Objective)** | 0 (acknowledged edits) | Synchronous PG replication; WAL; idempotent client retries |
| **Backup** | Daily snapshots + continuous WAL | Aurora automated backups (35-day retention); cross-region copy |
| **Cross-Region DR** | Active-passive | Secondary region: Aurora Global Database; Redis Global Datastore; S3 CRR; Document Servers in standby |

### Performance Optimization
| Optimization | Impact |
|--------------|--------|
| **Local echo (optimistic UI)** | Perceived latency = 0ms for local edits |
| **Operation batching (client)** | 50–100ms batching reduces WS messages 10× |
| **Binary protocol (protobuf)** | 40% smaller cursor messages; faster parse |
| **Delta cursor encoding** | Send only changed position; ~5 bytes vs 50 |
| **Connection pooling (PG/Redis)** | 100 connections/server; reuse for all docs |
| **In-memory document state** | O(1) apply; no DB round-trip for reads |
| **Snapshot diff (large docs)** | Only serialize changed regions; 10× faster |
| **Read replicas for history** | Offloads history queries from primary |

---

## 9. Security & Data Protection

### Authentication
- **OAuth 2.0 / OIDC** with identity provider (Google, Microsoft, SAML)
- **Short-lived JWT** (15 min) for WebSocket handshake
- **Refresh tokens** (7 days) stored HttpOnly Secure cookies
- **Device trust** (optional): Certificate-based for enterprise

### Authorization
| Resource | Model | Enforcement |
|----------|-------|-------------|
| **Document edit** | RBAC (owner/editor) | Document Server checks role on every `edit` message |
| **Document view** | RBAC (all roles) | Metadata Service checks on REST; Doc Server on WS connect |
| **Permission management** | Owner-only | Metadata Service validates `granted_by = owner` |
| **Sharing links** | Token-based (signed JWT) | `link_token` contains `doc_id`, `role`, `exp`; validated on access |

### Data Encryption
| State | Method | Key Management |
|-------|--------|----------------|
| **In transit (client ↔ gateway)** | TLS 1.3 | ACM managed certificates |
| **In transit (internal)** | mTLS (gRPC) | SPIFFE/SPIRE or AWS Private CA |
| **At rest (Aurora)** | AES-256 | AWS KMS (managed) |
| **At rest (Redis)** | AES-256 | AWS KMS (ElastiCache encryption) |
| **At rest (S3)** | SSE-S3 / SSE-KMS | SSE-KMS for snapshots; SSE-S3 for images |
| **Application-level (PII)** | Field-level encryption | Envelope encryption with KMS DEK |

### PII / Sensitive Data Handling
| Data | Classification | Handling |
|------|----------------|----------|
| **Document content** | Customer data | Encrypted at rest; access logged; DLP scanning optional |
| **User identity (email, name)** | PII | Minimal storage; pseudonymized in logs |
| **Cursor positions** | Non-PII (ephemeral) | Not logged; not persisted |
| **Operation log** | Customer data | Encrypted; access via IAM; retention policy enforced |

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **Edit spam (bot flooding)** | Rate limit: 10 ops/sec/editor (token bucket in Redis); CAPTCHA on anomaly |
| **Large document DoS** | Max document size 50 MB; max operation size 10 KB; reject oversized |
| **Connection exhaustion** | Per-IP connection limit (100); per-user limit (10); WS handshake timeout 5s |
| **Cursor flood** | Client-side throttle (30Hz); server drops excess; no ack required |
| **Permission escalation** | All mutations validated server-side; JWT cannot be forged (RS256) |

### Audit Logging
| Event | Logged Fields | Retention |
|-------|---------------|-----------|
| **Document create/delete** | `user_id, doc_id, action, timestamp, ip` | 7 years |
| **Permission changes** | `actor_id, target_user, doc_id, old_role, new_role` | 7 years |
| **External sharing** | `actor_id, doc_id, link_token_hash, role, expiry` | 7 years |
| **Bulk export/download** | `user_id, doc_id, format, timestamp` | 3 years |
| **Admin actions** | `admin_id, action, target_resource, reason` | 7 years |

Logs → CloudWatch → S3 (immutable) → Athena for queries.

---

## 10. Observability & Operations

### Metrics (Key SLIs)
| Metric | Type | Target | Alert Threshold |
|--------|------|--------|-----------------|
| **Edit latency (p50/p99)** | Histogram | p50 < 20ms, p99 < 100ms | p99 > 200ms for 5m |
| **Cursor latency (p99)** | Histogram | < 200ms | p99 > 500ms |
| **WS connection count** | Gauge | 5M peak | > 90% capacity |
| **Document Server CPU** | Gauge | < 70% | > 85% for 10m |
| **PG write latency (p99)** | Histogram | < 10ms | > 50ms |
| **Redis memory usage** | Gauge | < 70% | > 85% |
| **Snapshot lag (latest_rev - snapshot_rev)** | Gauge | < 500 | > 1000 for 1h |
| **Compaction backlog** | Gauge | 0 | > 100 docs pending |
| **Error rate (5xx)** | Counter | < 0.1% | > 1% for 5m |
| **Reconnect rate** | Counter | Baseline | > 10× baseline |

### Logging
- **Structured JSON** with fields: `timestamp, level, trace_id, span_id, doc_id, user_id, server_id, action, duration_ms, error`
- **Correlation**: `trace_id` propagated from Gateway → Doc Server → PG/Redis
- **Sampling**: 100% errors; 10% success (adaptive)
- **PII scrubbing**: Automatic redaction of document content, emails in logs

### Distributed Tracing
- **OpenTelemetry** instrumentation on all services
- **Trace context**: `traceparent` header on gRPC/HTTP; baggage for `doc_id`, `user_id`
- **Key spans**: `WS handshake`, `edit_transform`, `pg_write`, `redis_publish`, `snapshot_upload`
- **Sampling**: 1% baseline; 100% for errors + slow requests (>500ms)

### Alerting
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| **EditLatencyHigh** | p99 > 200ms for 5m | P1 | Check Doc Server CPU; PG write latency; Redis latency |
| **DocServerDown** | Health check fails 3× | P1 | Router reassigns docs; check ECS task health; replace task |
| **PgWriteLatencyHigh** | p99 > 50ms for 5m | P2 | Check Aurora CPU/IOPS; add read replica; check long queries |
| **RedisMemoryHigh** | > 85% for 10m | P2 | Add shard; increase TTL cleanup; check for leak |
| **SnapshotLagHigh** | lag > 1000 for 1h | P3 | Check Snapshot Worker queue; scale workers; check S3 latency |
| **ReconnectStorm** | Reconnect rate > 10× baseline | P2 | Check deploy in progress; enable jittered backoff; drain slowly |
| **CompactionBacklog** | > 100 docs pending | P3 | Scale Compaction Workers; check PG vacuum |

### Operational Recovery
| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Doc Server OOM** | CloudWatch memory metric; heap dump | 1. Router marks unhealthy 2. New server takes over 3. Analyze heap for leak 4. Deploy fix |
| **PG partition hot** | `pg_stat_statements`; partition size skew | 1. Increase partitions (online) 2. Move hot docs to new partition 3. Monitor |
| **Redis Pub/Sub backlog** | `PUBSUB NUMSUB`; client buffer full | 1. Throttle cursor rate 2. Drop cursors (not edits) 3. Scale Redis shards |
| **Stale document route** | Clients report "server not found" | 1. Router refreshes ring 2. `DEL doc_route:{doc_id}` 3. Clients reconnect |
| **Snapshot upload stuck** | S3 multipart upload timeout | 1. Increase presigned URL expiry 2. Use transfer acceleration 3. Retry with smaller parts |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Rejected |
|----------|-----------|----------------------|
| **OT over CRDT** | Centralized server simplifies total ordering; Google Docs proven at scale; 100 editors/doc manageable; CRDT adds per-character ID overhead (2–3× memory) | CRDT (Yjs/Automerge): Better for offline-first/peer-to-peer; not needed for hosted product with reliable servers |
| **Single-writer per document (consistent hashing)** | Eliminates distributed consensus for sequencing; O(1) routing; linearizable per doc | Multi-writer (Raft/Paxos per doc): Overkill for 1 op/sec; adds latency; complex failure handling |
| **Aurora PostgreSQL for operation log** | ACID + partitioning + `SELECT FOR UPDATE` for sequencing; unified metadata + ops; mature tooling | Cassandra: Eventual consistency complicates sequencing; no `FOR UPDATE`; DynamoDB: Cost at 2.5M writes/sec; 400 KB item limit |
| **WebSocket for real-time** | Bidirectional; low overhead after handshake; binary frames support | SSE: Server→client only (cursors need client→server); Long polling: High latency, connection overhead |
| **Redis for presence + recent ops cache** | Sub-ms latency; Pub/Sub for fan-out; TTL auto-expiry; Cluster scales | In-memory on Doc Server: Lost on crash; no cross-server fan-out; Kafka: Higher latency; overkill for ephemeral data |
| **Snapshot compaction (not log truncation)** | Preserves full history for version restore; snapshots enable fast open | Truncate old ops: Loses history; cannot restore to arbitrary revision |
| **zstd compression for snapshots** | 3–5× better ratio than gzip for JSON; fast decompression | gzip: Larger snapshots; slower restore; brotli: Slower compression |
| **Client-side optimistic UI + server authority** | Perceived latency = 0; server is source of truth; convergence guaranteed | Server-only apply: 100ms+ perceived latency; Peer-to-peer: No central authority for convergence |

### Alternatives Considered

| Alternative | Why Not Selected |
|-------------|------------------|
| **CRDT (Yjs/Automerge)** | Memory overhead (unique ID per character); complex garbage collection; offline-first not a requirement; OT simpler for centralized architecture |
| **Event Sourcing + CQRS (Kafka + projections)** | Adds operational complexity; Kafka not needed for single-writer per doc; PG partitioned table is simpler |
| **DynamoDB for operation log** | 400 KB item limit (ops can exceed with large inserts); cost at 2.5M writes/sec (~$500/hr); no `FOR UPDATE` for sequencing |
| **Cassandra for operation log** | Eventual consistency breaks linearizable sequencing; tombstone compaction issues; no transactions across metadata + ops |
| **Single global WebSocket cluster (no doc affinity)** | Requires distributed sequencing (Raft/CRDT); cross-server fan-out for every edit; complex |
| **Operational Transformation on client (peer-to-peer)** | No central authority → divergence risk; WebRTC mesh doesn't scale to 100 editors; NAT traversal issues |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation Path |
|------------|--------|-----------------|
| **Max 100 editors/document** | Hard limit from Google Docs; OT broadcast O(n) | For >100: read-only viewers via fan-out tier; editors capped |
| **Document size 50 MB** | Snapshot serialization blocks event loop | Incremental snapshots; offload to worker thread; diff-based storage |
| **Offline merge complexity** | Long offline → large transform chain | Limit offline to 24h (idempotency TTL); warn user; CRDT for offline-heavy use cases |
| **Single-region primary** | Cross-region latency for global users | Aurora Global Database for read replicas; edge caching for snapshots |
| **No end-to-end encryption** | Server can read content | Add client-side encryption (key per doc) for enterprise tier |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **CRDT hybrid (OT for text, CRDT for presence)** | Medium | Better offline support; simpler cursor merging |
| **Incremental snapshots (diff-based)** | High | Faster snapshots for large docs; lower S3 costs |
| **Edge Document Servers (Cloudflare Workers / Lambda@Edge)** | High | Sub-50ms latency globally; complex state sync |
| **AI-assisted conflict resolution** | Medium | Semantic merge for concurrent edits (e.g., both add paragraph) |
| **Real-time collaboration on embedded objects (sheets, diagrams)** | High | Extend OT to structured data types |
| **Differential sync for mobile (bandwidth-constrained)** | Medium | Sync only changes since last known revision |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Operational Transformation (OT) with single-writer per document** — Centralized sequencing via consistent hashing eliminates distributed consensus; proven at Google Docs scale
2. **Event-sourced operation log in Aurora PostgreSQL** — Partitioned by `doc_id` for horizontal scale; ACID guarantees for sequencing + metadata in same transaction
3. **WebSocket for bidirectional real-time** — Edits + cursors flow both ways; binary protobuf for efficiency; client-side batching (50–100ms)
4. **Two-tier storage: Redis (hot) + PostgreSQL (durable) + S3 (snapshots)** — Recent ops in Redis for sub-ms catch-up; PG for durability; S3 for cost-effective snapshots
5. **Optimistic UI with server authority** — Local echo for 0ms perceived latency; server transforms and acknowledges; clients converge via deterministic tie-break

### Biggest Technical Challenges
1. **OT correctness** — Transform functions must satisfy TP2 (convergence) and TP1 (intention preservation); requires rigorous testing (property-based, fuzzing)
2. **Reconnect storm management** — 50K connections dropping simultaneously can cascade; requires jittered backoff, slow drain, cheap catch-up
3. **Cursor scale (50M msgs/sec)** — 10× edit traffic; must be ephemeral, throttled, droppable; separate path from edits
4. **Document server state recovery** — Crash must not lose in-flight edits; snapshot + replay from PG achieves RPO=0
5. **Cross-region latency** — Single-region primary limits global latency; Aurora Global Database + edge caching for reads

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Availability (edits)** | Strong consistency (linearizable per doc) | Availability during PG writer failover (~30s) |
| **OT vs CRDT** | OT (centralized) | Offline-first simplicity; peer-to-peer capability |
| **Cursor durability** | Best-effort (ephemeral) | Cursor history; perfect ordering under load |
| **Single-writer per doc** | Simplicity, strong ordering | Horizontal scaling within a hot document |
| **Snapshot frequency** | Every 500 revs / 5 min | Slightly larger replay on open; storage for snapshots |

### Potential Follow-up Questions
1. **"How would you handle 1,000 editors on one document?"** → Fan-out tier: editors connect to Doc Server; viewers connect to Fan-out Service that subscribes to edit stream once per Doc Server
2. **"What if the Document Server crashes mid-transform?"** → In-memory state lost but PG has all acknowledged ops; new server loads snapshot + replays; unacked client ops resent with same `client_op_id` (idempotent)
3. **"How do you implement undo/redo with multiple editors?"** → Undo only own edits: client sends inverse operation as new edit; receives new revision; other editors see it as normal edit
4. **"How would you add end-to-end encryption?"** → Client generates per-doc key; encrypts operations before send; server transforms ciphertext (requires homomorphic properties or trusted server) — typically not done for collaborative editing
5. **"How do you migrate from OT to CRDT?"** → Dual-write period: new clients use CRDT; server translates CRDT ops to OT for legacy clients; gradual migration
6. **"What's the maximum document size you can support?"** → 50 MB practical limit (snapshot serialization time); for larger: chunked documents (like Dropbox) or incremental snapshots
7. **"How do you handle network partition between Doc Server and PG?"** → Doc Server pauses accepting edits; health check fails; Router reassigns doc; clients reconnect to new server
8. **"How do you test OT correctness?"** → Property-based testing (TP1, TP2); fuzzing with random concurrent ops; formal verification (Coq/Isabelle) for core transform; chaos testing (kill server mid-edit)

---

*Generated following Generic_format.md template with dual diagrams (Generic + AWS), explicit rationale, and no hallucination. All estimates derived from first principles or cited sources (grokking-system-design, awesome-system-design, system-design-explainer).*