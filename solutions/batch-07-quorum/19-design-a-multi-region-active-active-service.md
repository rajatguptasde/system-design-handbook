# System Design: Multi-Region Active-Active Service

## 1. Problem Understanding

### Problem Statement
Design a globally distributed, multi-region active-active service that allows users in any geographic region to read and write data with low latency, while maintaining data consistency guarantees appropriate to each data type. The system must survive regional outages without data loss for critical operations and without downtime for available operations.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What types of data does the service handle? | Mixed: user profiles, transactional data (orders, payments), high-volume event data (logs, metrics), and cached/derived data (feeds, counters) |
| What are the consistency requirements per data type? | Financial/identity data: strong consistency (linearizable). User-generated content: read-your-writes + eventual. Analytics/counters: eventual. |
| What is the target latency for cross-region operations? | < 100 ms p99 for same-region reads/writes; < 200 ms p99 for cross-region reads (served locally); cross-region writes pay PACELC latency cost |
| How many regions and where? | Minimum 3 regions (e.g., us-east-1, eu-west-1, ap-southeast-1) for quorum; expandable to 5+ |
| What is the failure model? | Single-region outage (AZ or full region), network partition between regions, partial degradation |
| What are the RTO/RPO targets? | Critical data: RPO = 0 (synchronous quorum), RTO < 30 s. Available data: RPO < 1 s (async), RTO < 5 s. |
| Is there a single global namespace or per-region namespaces? | Single global namespace with region-aware routing; data partitioned by tenant/user with configurable home region |

### Scope & Assumptions
**In Scope:**
- Global request routing and failover
- Multi-region data replication with per-data-type consistency
- Conflict detection and resolution for active-active writes
- Capacity planning for 10M DAU, 100K QPS global peak
- Observability, security, and operational tooling

**Out of Scope:**
- Application business logic (specific to each service)
- Client-side SDK implementation details
- Multi-cloud (AWS-only per requirements)
- Real-time collaboration (operational transformation/CRDTs for simultaneous editing)

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| End User | Mobile/web client making API calls; routed to nearest healthy region |
| Service Owner | Operates the platform; defines consistency policies per data type |
| On-Call Engineer | Responds to regional outages, replication lag alerts, capacity events |
| Security Auditor | Reviews encryption, access controls, audit logs |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Accept read/write requests in any region; route to nearest healthy region | P0 |
| FR2 | Replicate writes across regions with configurable consistency per data type | P0 |
| FR3 | Detect and resolve write conflicts for active-active data (last-writer-wins, CRDTs, or application merge) | P0 |
| FR4 | Failover automatically within 30 s for critical data, 5 s for available data | P0 |
| FR5 | Provide read-your-writes consistency for user-owned data | P1 |
| FR6 | Support global unique ID generation (Snowflake-style) | P1 |
| FR7 | Expose per-region and global metrics, traces, and logs | P1 |
| FR8 | Allow operators to drain a region for maintenance without downtime | P1 |
| FR9 | Enforce data residency (e.g., EU data stays in EU regions) | P2 |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Availability** | Critical data (payments, identity) | 99.99% (multi-region quorum) |
| | Available data (feeds, counters) | 99.999% (local reads always succeed) |
| **Latency** | Same-region p99 read | < 50 ms |
| | Same-region p99 write (critical) | < 100 ms (quorum RTT) |
| | Same-region p99 write (available) | < 20 ms (local ack) |
| | Cross-region read (served locally) | < 100 ms |
| **Consistency** | Critical data | Linearizable (R+W > N, sync quorum) |
| | User-owned data | Read-your-writes + causal |
| | Analytics/counters | Eventual (bounded staleness < 1 s) |
| **Durability** | Critical data | 11 nines (multi-AZ + multi-region sync) |
| | Available data | 99.9999999% (async replication) |
| **Scalability** | Horizontal scale to 1M QPS global | Add regions/shards without downtime |
| **Security** | Encryption in transit | TLS 1.3 everywhere |
| | Encryption at rest | AES-256 (AWS KMS managed keys) |
| | AuthZ | Fine-grained IAM + resource policies |

### Out of Scope
- Multi-cloud deployment (AWS only)
- Real-time collaborative editing (OT/CRDT for simultaneous cursors)
- Custom conflict resolution UI for end users
- Edge computing / Cloudflare Workers logic

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| DAU | 10,000,000 | Given |
| MAU | 50,000,000 | 5x DAU typical |
| Peak concurrent users | 2,000,000 | 20% of DAU online at peak |
| Global peak QPS | 100,000 | 50 reads + 50 writes per active user/sec |
| Read/Write ratio | 100:1 (read-heavy) | Typical for content platforms; critical writes are rare |
| Regions | 3 (us-east-1, eu-west-1, ap-southeast-1) | Minimum for quorum; expandable |
| Per-region peak QPS | ~33,000 | Even distribution; can skew 60/20/20 |

### Read / Write Ratio
| Data Type | Read % | Write % | Consistency Model |
|-----------|--------|---------|-------------------|
| User profiles / identity | 95% | 5% | Read-your-writes |
| Orders / payments | 80% | 20% | Linearizable (strong) |
| Feed / timeline | 99.9% | 0.1% | Eventual |
| Counters / analytics | 99% | 1% | Eventual (CRDT) |
| Logs / events | 10% | 90% | Eventual (append-only) |

### Storage Estimation
| Data Type | Record Size | Daily Writes | Daily Growth | 1-Year Total |
|-----------|-------------|--------------|--------------|--------------|
| User profiles | 2 KB | 100K (new users) | 200 MB | 73 GB |
| Orders | 1 KB | 10M | 10 GB | 3.65 TB |
| Feed items | 500 B | 1B | 500 GB | 182 TB |
| Counters | 100 B | 100M | 10 GB | 3.65 TB |
| Logs/events | 1 KB | 10B | 10 TB | 3.65 PB |
| **Total (hot + warm)** | | | **~10.5 TB/day** | **~3.8 PB/year** |

**Tiered Storage Strategy:**
- Hot (last 30 days): SSD/NVMe (DynamoDB, Aurora, ElastiCache) ~ 300 TB
- Warm (30 days - 1 year): S3 Standard-IA ~ 3.5 PB
- Cold (1 year+): S3 Glacier Deep Archive ~ 10 PB

### Bandwidth Estimation
| Direction | Calculation | Peak Bandwidth |
|-----------|-------------|----------------|
| Ingress (writes) | 100K QPS × 1 KB avg × 3 regions (replication) | 300 MB/s = 2.4 Gbps |
| Egress (reads) | 10M QPS × 500 B avg (cache hit 90%) | 5 GB/s = 40 Gbps |
| Cross-region replication | 100K writes × 1 KB × 2 remote regions | 200 MB/s = 1.6 Gbps |
| **Total inter-region** | | **~4 Gbps sustained, 10 Gbps burst** |

### Key Observations
1. **Write path is the bottleneck** — cross-region synchronous quorum adds 70-150 ms RTT per critical write (per latency numbers: cross-continent RTT ~150 ms)
2. **Read path scales via caching** — 90%+ cache hit rate (ElastiCache + CloudFront) reduces origin load
3. **Storage dominated by logs/events** — use S3 + Athena/ClickHouse for analytics, not primary DB
4. **3 regions minimum for quorum** — 5 regions improves latency but increases quorum cost (W=3 of 5 vs W=2 of 3)
5. **Data residency requires partition-by-region** — EU users' critical data stays in EU regions only

---

## 4. API Design

### API Endpoints
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/users/{userId}` | Get user profile (read-your-writes) |
| `PUT` | `/api/v1/users/{userId}` | Update user profile (async replication) |
| `POST` | `/api/v1/orders` | Create order (strong consistency) |
| `GET` | `/api/v1/orders/{orderId}` | Get order details |
| `POST` | `/api/v1/payments` | Process payment (linearizable) |
| `GET` | `/api/v1/feed` | Get personalized feed (eventual, cached) |
| `POST` | `/api/v1/events` | Ingest event (async, high throughput) |
| `GET` | `/api/v1/counters/{counterId}` | Read counter (eventual, CRDT) |
| `POST` | `/api/v1/counters/{counterId}/increment` | Increment counter (CRDT) |

### Request / Response Examples

**Create Order (Strong Consistency)**
```json
// POST /api/v1/orders
// Idempotency-Key: uuid-v4
{
  "userId": "user-123",
  "items": [{"sku": "ABC-123", "qty": 2, "priceCents": 2999}],
  "shippingAddressId": "addr-456",
  "paymentMethodId": "pm-789"
}

// Response: 201 Created
{
  "orderId": "ord-abc123",
  "status": "CONFIRMED",
  "totalCents": 5998,
  "createdAt": "2026-01-15T10:30:00.123Z",
  "version": 1
}
```

**Get Feed (Eventual, Cached)**
```json
// GET /api/v1/feed?cursor=abc&limit=20
// Response: 200 OK
{
  "items": [
    {"postId": "post-1", "authorId": "user-456", "content": "...", "timestamp": "2026-01-15T10:29:45Z"},
    {"postId": "post-2", "authorId": "user-789", "content": "...", "timestamp": "2026-01-15T10:29:30Z"}
  ],
  "nextCursor": "def",
  "servedFromRegion": "us-east-1",
  "stalenessMs": 45
}
```

### Authentication / Authorization
- **Authentication**: JWT tokens issued by AWS Cognito / OIDC provider; validated at API Gateway
- **Authorization**: IAM policies + resource-based policies per data type
  - Critical data: `orders:Write` requires MFA + approved role
  - User data: `users:ReadOwn` / `users:WriteOwn` scoped to `userId` claim
- **Cross-region**: Token validated locally in each region via replicated Cognito User Pools

### Pagination / Filtering
- Cursor-based pagination for feeds, event streams, order history
- `limit` max 100, default 20
- Filter by `createdAt` range, `status`, `region`

### Idempotency
- **Required for**: `POST /orders`, `POST /payments`, `POST /counters/increment`
- **Mechanism**: Client generates `Idempotency-Key` (UUID v4); server stores key + response in DynamoDB with 24h TTL
- **Behavior**: Duplicate key within TTL returns original response; expired key processes anew

### Error Handling
| HTTP Code | Scenario | Retryable |
|-----------|----------|-----------|
| 400 | Validation error | No |
| 401 | Invalid/expired token | No (refresh token) |
| 403 | Insufficient permissions | No |
| 404 | Resource not found | No |
| 409 | Conflict (optimistic lock failure) | Yes (with backoff) |
| 429 | Rate limited | Yes (exponential backoff + jitter) |
| 500 | Internal error | Yes |
| 503 | Region draining / unhealthy | Yes (client re-routed by DNS) |

---

## 5. Data Model & Database Design

### Core Entities
```mermaid
erDiagram
    USER ||--o{ ORDER : places
    USER ||--o{ PAYMENT_METHOD : owns
    USER ||--o{ ADDRESS : has
    ORDER ||--|| PAYMENT : pays_with
    ORDER ||--o{ ORDER_ITEM : contains
    ORDER_ITEM }|--|| PRODUCT : references
    USER ||--o{ FEED_POST : authors
    FEED_POST ||--o{ FEED_LIKE : receives
    COUNTER ||--o{ COUNTER_SHARD : sharded_into
```

### Database Selection & Justification

| Data Type | Primary Store | Replication | Rationale |
|-----------|---------------|-------------|-----------|
| **User Profiles** | DynamoDB Global Tables | Active-active, async, last-writer-wins | Single-digit ms latency, automatic multi-region, schema-flexible for profile extensions |
| **Orders / Payments** | Aurora Global Database (PostgreSQL) | Primary region + 2 read-only secondaries; **promotable** | ACID transactions, foreign keys, SQL for reporting; Global DB provides < 1s replication lag, fast failover |
| **Feed / Timeline** | DynamoDB (per-region tables) + ElastiCache | Async fan-out via EventBridge | Write-once, read-many; fan-out on write to regional tables; cache at edge |
| **Counters / Analytics** | DynamoDB + CRDT (PN-Counter) | Active-active, merge on read | High write throughput, commutative merges, no coordination |
| **Logs / Events** | Kinesis Data Streams → S3 → Athena/ClickHouse | Multi-region producers, single-region consumers | Append-only, high throughput, cost-effective analytics |
| **Session / Cache** | ElastiCache (Redis Cluster) | Per-region clusters, no cross-region replication | Sub-ms latency, TTL-based eviction, local only |

### Schema Design

#### DynamoDB: User Profiles (Global Table)
```json
{
  "TableName": "UserProfiles",
  "KeySchema": [
    {"AttributeName": "userId", "KeyType": "HASH"}
  ],
  "AttributeDefinitions": [
    {"AttributeName": "userId", "AttributeType": "S"},
    {"AttributeName": "email", "AttributeType": "S"},
    {"AttributeName": "homeRegion", "AttributeType": "S"}
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "EmailIndex",
      "KeySchema": [{"AttributeName": "email", "KeyType": "HASH"}],
      "Projection": {"ProjectionType": "ALL"}
    },
    {
      "IndexName": "HomeRegionIndex",
      "KeySchema": [{"AttributeName": "homeRegion", "KeyType": "HASH"}],
      "Projection": {"ProjectionType": "KEYS_ONLY"}
    }
  ],
  "BillingMode": "PAY_PER_REQUEST",
  "StreamSpecification": {
    "StreamEnabled": true,
    "StreamViewType": "NEW_AND_OLD_IMAGES"
  }
}
```
- **Partition key**: `userId` (UUID v7, time-ordered)
- **Conflict resolution**: Last-writer-wins by `updatedAt` timestamp (client-provided, validated server-side)
- **Home region**: Used for data residency routing; writes prefer home region

#### Aurora Global DB: Orders (PostgreSQL)
```sql
CREATE TABLE orders (
    order_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id        UUID NOT NULL REFERENCES users(user_id),
    status         VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    total_cents    INTEGER NOT NULL CHECK (total_cents >= 0),
    currency       CHAR(3) NOT NULL DEFAULT 'USD',
    version        BIGINT NOT NULL DEFAULT 1,  -- optimistic locking
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    idempotency_key UUID UNIQUE  -- 24h TTL via pg_cron
);

CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_created_at ON orders(created_at DESC);
CREATE INDEX idx_orders_status ON orders(status) WHERE status IN ('PENDING', 'PROCESSING');
```
- **Primary region**: us-east-1 (configurable per tenant)
- **Replication**: Aurora Global Database (physical replication, < 1s lag)
- **Failover**: Promote secondary in < 30s (RTO target)
- **Consistency**: Synchronous within primary region (multi-AZ); async to secondaries

#### DynamoDB: Feed Items (Per-Region Tables)
```json
{
  "TableName": "FeedItems_us_east_1",
  "KeySchema": [
    {"AttributeName": "userId", "KeyType": "HASH"},
    {"AttributeName": "postId", "KeyType": "RANGE"}
  ],
  "AttributeDefinitions": [
    {"AttributeName": "userId", "AttributeType": "S"},
    {"AttributeName": "postId", "AttributeType": "S"},
    {"AttributeName": "authorId", "AttributeType": "S"}
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "AuthorTimeline",
      "KeySchema": [
        {"AttributeName": "authorId", "KeyType": "HASH"},
        {"AttributeName": "postId", "KeyType": "RANGE"}
      ],
      "Projection": {"ProjectionType": "ALL"}
    }
  ],
  "TimeToLiveSpecification": {
    "AttributeName": "ttl",
    "Enabled": true
  }
}
```
- **TTL**: 90 days for feed items
- **Fan-out**: On write, EventBridge → Lambda writes to each region's table
- **Read**: Served from local region table + ElastiCache

#### DynamoDB: CRDT Counters
```json
{
  "TableName": "Counters",
  "KeySchema": [
    {"AttributeName": "counterId", "KeyType": "HASH"},
    {"AttributeName": "shardId", "KeyType": "RANGE"}
  ],
  "AttributeDefinitions": [
    {"AttributeName": "counterId", "AttributeType": "S"},
    {"AttributeName": "shardId", "AttributeType": "N"}
  ]
}
```
- **Sharding**: 100 shards per counter (configurable)
- **Write**: Client picks random shard, increments `P` (positive) or `N` (negative) map
- **Read**: `SUM(P) - SUM(N)` across all shards (parallel reads)
- **Merge**: Commutative, associative, idempotent — no coordination needed

### Indexing Strategy
| Table | Index | Query Pattern |
|-------|-------|---------------|
| UserProfiles | EmailIndex | Login by email |
| UserProfiles | HomeRegionIndex | Data residency scans |
| Orders | user_id + created_at | User order history |
| Orders | status (partial) | Open orders dashboard |
| FeedItems | AuthorTimeline | Author's posts |
| FeedItems | (userId, postId) | Paginated feed |

### Partitioning / Sharding
| Layer | Strategy | Details |
|-------|----------|---------|
| **DynamoDB** | Hash partition on PK | Automatic; adaptive capacity handles hot keys |
| **Aurora** | No sharding (single writer) | Scale-up writer instance; read replicas for read scale |
| **Feed** | Per-region tables | No cross-region queries; fan-out on write |
| **Counters** | Shard by `counterId#shardId` | 100 shards; client-side random selection |
| **Kinesis** | Partition key = `userId` | Ordered per user; 100 shards per stream |

### Data Lifecycle
| Data | Retention | Archival | Deletion |
|------|-----------|----------|----------|
| User profiles | Indefinite | N/A | GDPR/CCPA request → async purge |
| Orders | 7 years (compliance) | S3 Glacier after 1 year | Hard delete after 7 years |
| Feed items | 90 days | N/A | TTL auto-delete |
| Counters | Indefinite | N/A | On counter delete |
| Logs/Events | 1 year hot, 7 years cold | S3 IA → Glacier | Lifecycle policy |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Layer"]
        U[User / Mobile App]
        SDK[Client SDK<br/>- Region affinity<br/>- Retry + backoff<br/>- Idempotency keys]
    end

    subgraph DNS["Global Traffic Management"]
        GTM[Geo DNS / Route 53<br/>- Latency-based routing<br/>- Health checks per region<br/>- Failover policies]
    end

    subgraph Edge["Edge Layer"]
        CDN[CDN / CloudFront<br/>- Static assets<br/>- Cached API responses<br/>- WAF]
        GW[API Gateway<br/>- Auth validation<br/>- Rate limiting<br/>- Request routing]
    end

    subgraph Region1["Region A (e.g., us-east-1)"]
        LB1[Load Balancer]
        SVCA1[Service Fleet A<br/>- Stateless workers<br/>- Auto-scaling]
        CACHE1[(Cache Cluster<br/>ElastiCache Redis)]
        DB1_PRIMARY[(Primary DB<br/>Aurora Writer)]
        DB1_REPLICA[(Read Replicas<br/>Aurora)]
        DDB1[(DynamoDB<br/>Global Table)]
        KINESIS1[Kinesis / EventBridge]
    end

    subgraph Region2["Region B (e.g., eu-west-1)"]
        LB2[Load Balancer]
        SVCA2[Service Fleet B]
        CACHE2[(Cache Cluster)]
        DB2_STANDBY[(Aurora Secondary<br/>Promotable)]
        DDB2[(DynamoDB<br/>Global Table)]
        KINESIS2[Kinesis / EventBridge]
    end

    subgraph Region3["Region C (e.g., ap-southeast-1)"]
        LB3[Load Balancer]
        SVCA3[Service Fleet C]
        CACHE3[(Cache Cluster)]
        DB3_STANDBY[(Aurora Secondary<br/>Promotable)]
        DDB3[(DynamoDB<br/>Global Table)]
        KINESIS3[Kinesis / EventBridge]
    end

    subgraph Async["Async / Event Layer"]
        EB[EventBridge<br/>Global Event Bus]
        SFN[Step Functions<br/>Saga Orchestration]
        DLQ[Dead Letter Queues]
    end

    subgraph Data["Global Data Layer"]
        DDB_GLOBAL[(DynamoDB Global Tables<br/>Active-Active)]
        AURORA_GLOBAL[(Aurora Global DB<br/>Primary + Secondaries)]
        S3_GLOBAL[(S3 Multi-Region<br/>CRR / Replication)]
    end

    subgraph Observability["Observability"]
        CW[CloudWatch Metrics]
        XRAY[X-Ray Tracing]
        LOGS[CloudWatch Logs / OpenSearch]
        ALERT[Alerting / PagerDuty]
    end

    U --> SDK
    SDK --> GTM
    GTM --> CDN
    CDN --> GW
    GW --> LB1
    GW --> LB2
    GW --> LB3
    
    LB1 --> SVCA1
    LB2 --> SVCA2
    LB3 --> SVCA3
    
    SVCA1 --> CACHE1
    SVCA1 --> DB1_PRIMARY
    SVCA1 --> DB1_REPLICA
    SVCA1 --> DDB1
    SVCA1 --> KINESIS1
    
    SVCA2 --> CACHE2
    SVCA2 --> DB2_STANDBY
    SVCA2 --> DDB2
    SVCA2 --> KINESIS2
    
    SVCA3 --> CACHE3
    SVCA3 --> DB3_STANDBY
    SVCA3 --> DDB3
    SVCA3 --> KINESIS3
    
    DDB1 <--> DDB_GLOBAL
    DDB2 <--> DDB_GLOBAL
    DDB3 <--> DDB_GLOBAL
    
    DB1_PRIMARY -.->|Async Replication| DB2_STANDBY
    DB1_PRIMARY -.->|Async Replication| DB3_STANDBY
    
    KINESIS1 --> EB
    KINESIS2 --> EB
    KINESIS3 --> EB
    
    EB --> SFN
    SFN --> DLQ
    
    SVCA1 --> CW
    SVCA1 --> XRAY
    SVCA1 --> LOGS
    CW --> ALERT
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client"]
        APP[Mobile / Web App]
        SDK[AWS SDK v3 + Custom Middleware]
    end

    subgraph DNS["Global Traffic Management"]
        R53[Route 53<br/>- Latency-based records<br/>- Health checks (HTTP 200 /health)<br/>- Failover routing policies<br/>- Geolocation for data residency]
    end

    subgraph Edge["Edge Network"]
        CF[CloudFront<br/>- Edge caching (TTL 0-300s)<br/>- Lambda@Edge for auth<br/>- WAF managed rules<br/>- Origin failover groups]
        APIGW[API Gateway (Regional)<br/>- JWT Authorizer (Cognito)<br/>- Usage plans + API keys<br/>- Request/response mapping<br/>- Custom domain + ACM cert]
    end

    subgraph RegionUSE1["us-east-1 (Primary for Orders)"]
        ALB1[ALB<br/>- Target groups per service<br/>- Slow start mode<br/>- Access logs → S3]
        
        subgraph Compute1["Compute (ECS Fargate)"]
            SVC_ORDER1[Order Service<br/>- Task def: 2 vCPU, 4 GB<br/>- Min 10, Max 500 tasks<br/>- Deployment: Circuit breaker]
            SVC_USER1[User Service]
            SVC_FEED1[Feed Service]
            SVC_COUNTER1[Counter Service]
        end
        
        subgraph Cache1["ElastiCache Redis Cluster"]
            REDIS1_PRIM[Primary Shards (3)<br/>- Cluster mode enabled<br/>- Multi-AZ replicas (1 each)]
            REDIS1_REPL[Read Replicas (3)]
        end
        
        subgraph Data1["Data Layer"]
            AURORA_PRIM[Aurora Global DB<br/>- Writer: db.r6g.4xlarge<br/>- 3 AZs, 2 replicas each<br/>- Global DB: 2 secondaries]
            DDB_GLOBAL1[DynamoDB Global Table<br/>- On-demand billing<br/>- PITR enabled<br/>- TTL on feed items]
            KINESIS1[Kinesis Data Streams<br/>- 100 shards<br/>- Enhanced fan-out<br/>- 7-day retention]
            S3_1[S3 Bucket<br/>- Versioning enabled<br/>- CRR to eu-west-1, ap-se-1<br/>- Intelligent Tiering]
        end
    end

    subgraph RegionEUW1["eu-west-1 (Secondary / EU Primary)"]
        ALB2[ALB]
        
        subgraph Compute2["Compute (ECS Fargate)"]
            SVC_ORDER2[Order Service (Read-only)<br/>- Promotable to writer]
            SVC_USER2[User Service]
            SVC_FEED2[Feed Service]
            SVC_COUNTER2[Counter Service]
        end
        
        subgraph Cache2["ElastiCache Redis Cluster"]
            REDIS2_PRIM[Primary Shards (3)]
            REDIS2_REPL[Read Replicas (3)]
        end
        
        subgraph Data2["Data Layer"]
            AURORA_SEC1[Aurora Global DB Secondary<br/>- db.r6g.4xlarge<br/>- Read-only endpoint<br/>- Promotable in < 30s]
            DDB_GLOBAL2[DynamoDB Global Table<br/>- Same schema]
            KINESIS2[Kinesis Data Streams]
            S3_2[S3 Bucket (CRR target)]
        end
    end

    subgraph RegionAPSE1["ap-southeast-1 (Secondary)"]
        ALB3[ALB]
        
        subgraph Compute3["Compute (ECS Fargate)"]
            SVC_ORDER3[Order Service (Read-only)]
            SVC_USER3[User Service]
            SVC_FEED3[Feed Service]
            SVC_COUNTER3[Counter Service]
        end
        
        subgraph Cache3["ElastiCache Redis Cluster"]
            REDIS3_PRIM[Primary Shards (3)]
            REDIS3_REPL[Read Replicas (3)]
        end
        
        subgraph Data3["Data Layer"]
            AURORA_SEC2[Aurora Global DB Secondary]
            DDB_GLOBAL3[DynamoDB Global Table]
            KINESIS3[Kinesis Data Streams]
            S3_3[S3 Bucket (CRR target)]
        end
    end

    subgraph GlobalEvent["Global Event Fabric"]
        EB[EventBridge<br/>- Global endpoint<br/>- Event replay<br/>- Schema registry]
        SFN[Step Functions<br/>- Express + Standard<br/>- Saga orchestration<br/>- Distributed map]
        SQS_DLQ[SQS Dead Letter Queues<br/>- Per-service DLQ<br/>- Redrive policies]
    end

    subgraph Identity["Identity & Access"]
        COGNITO[Cognito User Pools<br/>- Multi-region replication<br/>- Advanced security<br/>- Custom auth flows]
        IAM[IAM Roles + Policies<br/>- Least privilege<br/>- Condition keys (region)]
        KMS[KMS Multi-Region Keys<br/>- Automatic key sync<br/>- Key policies]
    end

    subgraph Observability["Observability Stack"]
        CW[CloudWatch<br/>- Metrics (1-min granularity)<br/>- Alarms + Composite alarms<br/>- Dashboards]
        XRAY[X-Ray<br/>- Trace sampling 10%<br/>- Service map<br/>- Latency analysis]
        LOGS[CloudWatch Logs → OpenSearch<br/>- Structured JSON logs<br/>- Correlation IDs<br/>- 30-day retention]
        ALERT_MGR[Alert Manager<br/>- PagerDuty integration<br/>- Runbook links<br/>- Auto-remediation SSM]
    end

    APP --> SDK
    SDK --> R53
    R53 --> CF
    CF --> APIGW
    
    APIGW --> ALB1
    APIGW --> ALB2
    APIGW --> ALB3
    
    ALB1 --> SVC_ORDER1
    ALB1 --> SVC_USER1
    ALB1 --> SVC_FEED1
    ALB1 --> SVC_COUNTER1
    
    ALB2 --> SVC_ORDER2
    ALB2 --> SVC_USER2
    ALB2 --> SVC_FEED2
    ALB2 --> SVC_COUNTER2
    
    ALB3 --> SVC_ORDER3
    ALB3 --> SVC_USER3
    ALB3 --> SVC_FEED3
    ALB3 --> SVC_COUNTER3
    
    SVC_ORDER1 --> AURORA_PRIM
    SVC_ORDER1 --> REDIS1_PRIM
    SVC_ORDER1 --> DDB_GLOBAL1
    SVC_ORDER1 --> KINESIS1
    
    SVC_USER1 --> DDB_GLOBAL1
    SVC_USER1 --> REDIS1_PRIM
    
    SVC_FEED1 --> DDB_GLOBAL1
    SVC_FEED1 --> KINESIS1
    SVC_FEED1 --> REDIS1_PRIM
    
    SVC_COUNTER1 --> DDB_GLOBAL1
    
    AURORA_PRIM -.->|Physical Replication<br/>&lt; 1s lag| AURORA_SEC1
    AURORA_PRIM -.->|Physical Replication<br/>&lt; 1s lag| AURORA_SEC2
    
    DDB_GLOBAL1 <-->|Active-Active<br/>Last-Writer-Wins| DDB_GLOBAL2
    DDB_GLOBAL1 <-->|Active-Active<br/>Last-Writer-Wins| DDB_GLOBAL3
    
    KINESIS1 --> EB
    KINESIS2 --> EB
    KINESIS3 --> EB
    
    EB --> SFN
    SFN --> SQS_DLQ
    
    SVC_ORDER1 --> COGNITO
    SVC_ORDER1 --> KMS
    
    SVC_ORDER1 --> CW
    SVC_ORDER1 --> XRAY
    SVC_ORDER1 --> LOGS
    
    CW --> ALERT_MGR
```

### Component Responsibilities

| Component | Responsibility | Technology | Scaling |
|-----------|----------------|------------|---------|
| **Route 53** | Global DNS, latency-based routing, health checks, failover | Route 53 | Managed, global anycast |
| **CloudFront** | Edge caching, TLS termination, WAF, Lambda@Edge | CloudFront | 400+ PoPs, automatic |
| **API Gateway** | Auth, rate limiting, request validation, routing | API Gateway Regional | 10K RPS default, quota increase |
| **ALB** | L7 load balancing, target health, slow start, TLS | Application Load Balancer | Per-AZ, scales with targets |
| **ECS Fargate** | Stateless service compute, zero-server ops | ECS Fargate + Service Auto Scaling | Tasks scale on CPU/memory/custom |
| **ElastiCache Redis** | Sub-ms caching, session store, rate limit counters | Redis Cluster (cluster mode) | Shards + replicas, online reshard |
| **Aurora Global DB** | Relational data with ACID, multi-region replication | Aurora PostgreSQL Global DB | Writer scales up; readers scale out |
| **DynamoDB Global Tables** | Active-active key-value, automatic replication | DynamoDB Global Tables | On-demand, adaptive capacity |
| **Kinesis Data Streams** | High-throughput event ingestion, ordered per key | Kinesis (enhanced fan-out) | Shard splitting, 1 MB/s/shard |
| **EventBridge** | Global event bus, schema registry, replay | EventBridge | Managed, 400K events/sec default |
| **Step Functions** | Saga orchestration, retries, compensation | Step Functions Express/Standard | 100K+ executions/sec |
| **Cognito** | User auth, tokens, MFA, multi-region sync | Cognito User Pools | Managed, regional endpoints |
| **KMS** | Encryption keys, multi-region key sync | KMS Multi-Region Keys | Automatic replication |
| **S3 + CRR** | Object storage, cross-region replication | S3 Multi-Region | Automatic, async |

### Communication Patterns

| Pattern | Use Case | Technology | Consistency |
|---------|----------|------------|-------------|
| **Sync RPC** | Order creation, payment, user profile reads | HTTPS/REST (ALB → Fargate) | Linearizable (Aurora) / Read-your-writes (DDB) |
| **Async Event** | Feed fan-out, analytics, notifications | Kinesis → EventBridge → Lambda | Eventual (< 1s) |
| **Saga Orchestration** | Multi-service transactions (order → payment → inventory) | Step Functions | Eventual with compensation |
| **Cache-Aside** | Feed reads, user profiles, rate limits | ElastiCache (Redis) | Eventual (TTL-based) |
| **Pub/Sub** | Real-time updates (WebSocket push) | API Gateway WebSocket + Redis Pub/Sub | Eventual |

### Request / Data Flow: Create Order (Critical Path)
```mermaid
sequenceDiagram
    participant Client
    participant R53 as Route 53
    participant CF as CloudFront
    participant APIGW as API Gateway
    participant ALB as ALB (us-east-1)
    participant SVC as Order Service
    participant AURORA as Aurora Primary
    participant REDIS as ElastiCache
    participant EB as EventBridge
    participant SFN as Step Functions

    Client->>R53: DNS query (latency-based)
    R53-->>Client: us-east-1 ALB IP (healthy)
    Client->>CF: HTTPS POST /orders
    CF->>APIGW: Forward (cached auth)
    APIGW->>ALB: Validate JWT, rate limit
    ALB->>SVC: Route to healthy task
    SVC->>REDIS: Check idempotency key (GET)
    alt Key exists
        REDIS-->>SVC: Return cached response
        SVC-->>Client: 200 OK (cached)
    else Key missing
        SVC->>AURORA: BEGIN; INSERT order; COMMIT (sync quorum)
        AURORA-->>SVC: Order created (linearizable)
        SVC->>REDIS: SET idempotency key + response (TTL 24h)
        SVC->>EB: PutEvent OrderCreated
        EB->>SFN: Start fulfillment saga
        SVC-->>Client: 201 Created
    end
```

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Multi-Region Write with Conflict Resolution

#### Write Path by Data Type

**1. Strong Consistency (Orders, Payments) — Aurora Global DB**
```
Client (eu-west-1) 
  → Route 53 routes to us-east-1 (primary) for writes
  → ALB → Order Service (us-east-1)
  → Aurora Primary (us-east-1) — synchronous commit (4 of 6 quorum)
  → Async replication to eu-west-1, ap-se-1 secondaries (< 1s lag)
  → Response to client
```
- **Why primary-region writes?** Linearizability requires single writer per data item. Cross-region sync quorum would add 150 ms RTT per write (PACELC: E+L). Aurora Global DB gives < 1s async replication with fast failover.
- **Failover**: If us-east-1 fails, promote eu-west-1 in < 30s. RPO = 0 for committed writes (sync quorum within primary region).

**2. Read-Your-Writes (User Profiles) — DynamoDB Global Tables**
```
Client (ap-se-1) 
  → Route 53 routes to ap-se-1 (local)
  → ALB → User Service (ap-se-1)
  → DynamoDB Global Table (ap-se-1) — local write, async replicate
  → Response (acknowledged locally)
  → Background: replicate to us-east-1, eu-west-1 (typically < 500ms)
  → Subsequent read from same client → routed to ap-se-1 → sees own write
```
- **Conflict resolution**: Last-writer-wins by `updatedAt` (client timestamp, validated server-side with clock skew tolerance ±5s)
- **Why active-active?** User profile updates are rare, low contention, user expects local latency. LWW acceptable for "last update wins".

**3. Eventual Consistency (Feed, Counters) — Per-Region Tables + Fan-out**
```
Client (eu-west-1) creates post
  → Feed Service (eu-west-1) writes to FeedItems_eu_west_1
  → EventBridge: PostCreated event
  → Lambda fan-out: write to FeedItems_us_east_1, FeedItems_ap_southeast_1
  → Each region serves reads locally from its table + ElastiCache
```
- **Why per-region tables?** Avoids cross-region read latency; fan-out is async but bounded (< 1s).
- **Counters**: CRDT (PN-Counter) with 100 shards. Write picks random shard; read sums all shards. No coordination, commutative merge.

### Concurrency Handling

| Scenario | Mechanism | Guarantee |
|----------|-----------|-----------|
| **Concurrent order updates** | Optimistic locking (`version` column) | Lost update prevented; 409 Conflict on retry |
| **Concurrent profile updates** | LWW by `updatedAt` + conditional write | Last writer wins; no lost updates if clocks synced |
| **Concurrent counter increments** | CRDT (PN-Counter) | All increments preserved; commutative merge |
| **Concurrent feed fan-out** | Idempotent Lambda (dedupe by postId) | Exactly-once delivery to each region |
| **Saga step concurrency** | Step Functions: sequential by default, parallel branches explicit | Isolation via status field (PENDING/CONFIRMED) |

### Consistency Model

| Data Type | Model | Implementation | Staleness Bound |
|-----------|-------|----------------|-----------------|
| Orders / Payments | **Linearizable** | Aurora Primary (sync quorum 4/6) + promotable secondaries | 0 (within primary region) |
| User Profiles | **Read-Your-Writes + Causal** | DynamoDB Global Tables (local write, async replicate) + client session affinity | < 500 ms cross-region |
| Feed / Timeline | **Eventual** | Per-region tables + async fan-out + ElastiCache | < 1 s (typically < 200 ms) |
| Counters / Analytics | **Eventual (CRDT)** | PN-Counter shards, merge on read | < 1 s (merge is instant) |
| Logs / Events | **Eventual (Append-only)** | Kinesis → S3 → Athena | < 1 min (batch) |

**PACELC Analysis:**
- **During Partition (P)**: 
  - Critical data (Aurora): **PC** — minority region rejects writes, serves stale reads
  - Available data (DynamoDB Global Tables): **PA** — all regions accept writes, LWW on merge
- **Else (E - Normal)**:
  - Critical data: **EC** — writes go to primary, pay cross-region latency if client far
  - Available data: **EL** — local writes, async replication, low latency

### Caching Strategy

| Cache Layer | What | TTL | Invalidation | Consistency Impact |
|-------------|------|-----|--------------|-------------------|
| **CloudFront** | Static assets, GET /feed (public) | 60-300s | Cache key includes version; purge API | Eventual (stale feed OK) |
| **ElastiCache (Redis)** | User profiles, session data, rate limit counters | 5-60 min | Write-through on update; TTL fallback | Read-your-writes via write-through |
| **Application Memory** | Hot config, feature flags | 1-5 min | Pub/Sub invalidation (Redis) | Eventual |
| **DynamoDB DAX** | (Not used) — Global Tables already single-digit ms | — | — | — |

**Cache-Aside Pattern (Feed Read):**
```
GET /feed
  → Check ElastiCache (key: feed:{userId}:{cursor})
  → Hit: Return cached (staleness < TTL)
  → Miss: Query DynamoDB (local region table)
       → Store in ElastiCache (TTL 60s)
       → Return
```

### Asynchronous Processing

| Pipeline | Source | Processor | Destination | Guarantees |
|----------|--------|-----------|-------------|------------|
| **Feed Fan-out** | EventBridge (PostCreated) | Lambda (fan-out) | Per-region DynamoDB | At-least-once; idempotent by postId |
| **Order Fulfillment** | EventBridge (OrderCreated) | Step Functions (Saga) | Payment, Inventory, Shipping | Exactly-once via idempotency keys + compensation |
| **Analytics Ingestion** | Kinesis (Events) | Kinesis Data Firehose | S3 → Athena/ClickHouse | At-least-once; dedupe in Athena |
| **Notification Delivery** | EventBridge (UserAction) | Lambda → SNS/SES/Push | Email, SMS, Push | At-least-once; dedupe by notificationId |

**Saga: Order Fulfillment**
```mermaid
stateDiagram-v2
    [*] --> ORDER_CREATED
    ORDER_CREATED --> PAYMENT_AUTHORIZED: Charge payment
    PAYMENT_AUTHORIZED --> INVENTORY_RESERVED: Reserve items
    INVENTORY_RESERVED --> SHIPMENT_CREATED: Create shipment
    SHIPMENT_CREATED --> ORDER_CONFIRMED: Complete
    
    PAYMENT_AUTHORIZED --> PAYMENT_FAILED: Decline
    PAYMENT_FAILED --> ORDER_CANCELLED: Compensate (none)
    
    INVENTORY_RESERVED --> INVENTORY_FAILED: OOS
    INVENTORY_FAILED --> PAYMENT_REFUNDED: Refund payment
    PAYMENT_REFUNDED --> ORDER_CANCELLED: Compensate
    
    SHIPMENT_CREATED --> SHIPMENT_FAILED: Carrier error
    SHIPMENT_FAILED --> INVENTORY_RELEASED: Release items
    INVENTORY_RELEASED --> PAYMENT_REFUNDED: Refund
    PAYMENT_REFUNDED --> ORDER_CANCELLED
```

### Failure Scenarios

| Failure | Detection | Mitigation | RTO | RPO |
|---------|-----------|------------|-----|-----|
| **Single AZ outage** | ALB health checks, Aurora replica lag | Multi-AZ deployment; Aurora fails over in < 30s | < 30s | 0 (sync quorum) |
| **Full region outage (us-east-1)** | Route 53 health checks (30s interval) | Promote Aurora secondary (eu-west-1); Route 53 failover | < 2 min | 0 (committed); < 1s (async) |
| **Network partition (us-east-1 ↔ eu-west-1)** | Aurora replication lag alarm; DynamoDB replication metrics | Aurora: primary continues, secondary pauses; DDB: both accept writes, LWW merge | N/A (degraded) | 0 (Aurora); < 1s (DDB) |
| **DynamoDB Global Table replication lag > 10s** | CloudWatch alarm on `ReplicationLatency` | Alert on-call; investigate; consider manual failover | N/A | < 10s |
| **ElastiCache node failure** | Redis replication lag / node health | Multi-AZ replicas; auto-failover; client retry | < 5s | N/A (cache) |
| **Kinesis shard saturation** | `WriteProvisionedThroughputExceeded` | Auto-scaling (shard split); backpressure | < 1 min | 0 (buffered) |
| **Step Functions execution stuck** | Execution timeout alarm (1 hr default) | Dead letter queue; manual intervention; idempotent retry | < 15 min | 0 (state persisted) |

### Bottleneck Analysis

| Bottleneck | Cause | Mitigation |
|------------|-------|------------|
| **Aurora Primary write throughput** | Single writer; 4/6 quorum; cross-AZ sync | Scale-up instance (db.r6g.8xlarge); batch writes; read replicas for reads |
| **Cross-region replication lag (Aurora)** | Physical replication over internet | Provisioned bandwidth; monitor `AuroraGlobalDBReplicationLag`; consider dedicated DX |
| **DynamoDB hot partition** | Celebrity user / viral content | Add random suffix to PK; adaptive capacity; DAX for extreme read hot spots |
| **Feed fan-out latency** | Lambda cold starts; 3 regions × 100K followers | Provisioned concurrency; batch fan-out; SQS buffer |
| **ElastiCache memory pressure** | Large feed items cached | TTL tuning; size-based eviction; compress values (LZ4) |
| **API Gateway throttling** | Burst traffic > 10K RPS | Request quota increase; usage plans; regional endpoints |
| **Route 53 failover time** | Health check interval (10s min) + TTL (60s default) | Reduce TTL to 30s; use latency-based + failover combo; client-side retry |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **ECS Fargate Services** | Service Auto Scaling (target tracking) | CPU > 70%, Memory > 70%, Custom metric (RPS/task) |
| **Aurora Read Replicas** | Add replicas (max 15 per cluster) | Read replica CPU > 70%, Replica lag > 1s |
| **DynamoDB** | On-demand (automatic) / Provisioned + Auto Scaling | Consumed capacity > 70% |
| **ElastiCache Redis** | Online resharding (add shards) | Memory > 70%, CPU > 70% |
| **Kinesis** | Shard splitting (UpdateShardCount) | IncomingBytes > 80% of 1 MB/s/shard |
| **API Gateway** | Quota increase request | 429 errors > 1% |
| **Route 53** | Managed (anycast) | N/A |

**Scaling Orders (Aurora Writer):**
- Vertical scale only (single writer)
- Current: db.r6g.4xlarge (16 vCPU, 128 GB) → supports ~5K writes/s
- Next: db.r6g.8xlarge (32 vCPU, 256 GB) → ~10K writes/s
- Beyond: Shard by `tenantId` or `userId` (application-level federation)

### Load Balancing

| Level | Technology | Algorithm | Health Check |
|-------|------------|-----------|--------------|
| **Global (DNS)** | Route 53 | Latency-based + Failover | HTTP GET /health (10s interval) |
| **Regional (L7)** | ALB | Round-robin + Least Outstanding Requests | HTTP GET /health (5s interval) |
| **Service Mesh** | (Not used) — ALB + ECS Service Discovery | — | — |
| **Cache** | Client-side (Redis Cluster client) | Hash slot (CRC16) | MOVED/ASK redirection |

**Overload Handling:**
- ALB: Target group `slow_start` (30s) for new tasks
- ECS: Deployment circuit breaker (rollback on 50% failure)
- API Gateway: Account-level burst limit (5K RPS) + per-client usage plans
- DynamoDB: Adaptive capacity + on-demand mode
- Kinesis: Enhanced fan-out consumers (dedicated throughput)

### Fault Tolerance

| Component | Redundancy | Failover Time | Data Loss |
|-----------|------------|---------------|-----------|
| **Route 53** | Anycast, 100+ edge locations | Instant (DNS) | None |
| **CloudFront** | 400+ PoPs | Instant | None (cache) |
| **API Gateway** | Regional, managed | < 1 min (AWS) | None |
| **ALB** | Multi-AZ (3 AZs) | < 30s | None |
| **ECS Fargate** | Multi-AZ tasks (min 3 AZs) | < 30s (task replacement) | None (stateless) |
| **ElastiCache** | Multi-AZ replicas (1 per shard) | < 5s (automatic) | None (replica has data) |
| **Aurora Primary** | Multi-AZ (3 AZs, 2 replicas each) | < 30s (promote replica) | 0 (sync quorum 4/6) |
| **Aurora Global DB** | 2 secondaries (different regions) | < 30s (promote) | < 1s (async) |
| **DynamoDB Global Tables** | 3 regions, active-active | Instant (client retries) | < 1s (async, LWW) |
| **Kinesis** | 3 AZs per stream | < 1 min | 0 (7-day retention) |
| **S3** | 3 AZs + CRR | Instant | 0 (CRR async, < 15 min) |

### Availability & Disaster Recovery

| Tier | RTO | RPO | Strategy |
|------|-----|-----|----------|
| **Critical (Orders, Payments)** | < 30s | 0 | Aurora Global DB (sync quorum in primary region); promote secondary |
| **User Data (Profiles)** | < 5s | < 1s | DynamoDB Global Tables (active-active); client retries to healthy region |
| **Available (Feed, Counters)** | < 5s | < 1s | Per-region tables; local reads always work; fan-out catches up |
| **Analytics (Logs, Events)** | < 1 hr | < 15 min | Kinesis → S3 CRR; Athena cross-region queries |

**DR Testing:**
- Monthly: Simulated region failover (GameDay)
- Quarterly: Full DR drill (promote secondary, validate data integrity)
- Automated: Chaos Engineering (AWS Fault Injection Simulator) weekly

### Performance Optimization

| Optimization | Target | Implementation |
|--------------|--------|----------------|
| **Connection Pooling** | Reduce handshake latency | RDS Proxy (Aurora); HTTP/2 keep-alive (ALB); Redis connection pool |
| **Request Batching** | Reduce per-request overhead | DynamoDB BatchWriteItem; Kinesis PutRecords; SQS SendMessageBatch |
| **Compression** | Reduce bandwidth | gzip/br at CloudFront; LZ4 for Redis values > 1 KB |
| **Prefetching** | Hide latency | Feed: pre-fetch next cursor; User: pre-load profile on login |
| **Edge Compute** | Move logic closer | Lambda@Edge: auth validation, A/B testing, header normalization |
| **Database Indexing** | Query latency | Partial indexes (status); covering indexes; pg_stat_statements review |
| **Query Optimization** | Reduce DB load | EXPLAIN ANALYZE; avoid N+1; use DataLoader pattern in services |

---

## 9. Security & Data Protection

### Authentication
- **Primary**: JWT tokens from Cognito User Pools (OIDC compliant)
- **Token validation**: API Gateway JWT Authorizer (cached 5 min)
- **MFA**: Required for admin actions, payment methods, account recovery
- **Session**: Short-lived access tokens (15 min) + refresh tokens (30 days, rotating)
- **Multi-region**: Cognito User Pool replication (configurable); tokens valid globally

### Authorization
| Resource | Policy | Enforcement |
|----------|--------|-------------|
| `orders:*` | `orders:Write` requires `mfa_authenticated=true` | API Gateway + IAM condition |
| `users:ReadOwn` | `userId` claim matches resource | Service-level check |
| `payments:*` | `payments:Write` requires `role=PaymentProcessor` | IAM role on service task |
| `admin:*` | `admin:Access` + `aws:PrincipalTag/Department=Engineering` | IAM condition keys |
| **Data residency** | `eu-west-1` only for EU users | Route 53 geolocation + service check |

### Data Encryption
| State | Mechanism | Key Management |
|-------|-----------|----------------|
| **In Transit** | TLS 1.3 (all external + internal) | ACM public certs (CloudFront, API Gateway, ALB); Private CA for service-to-service (mTLS via SPIFFE) |
| **At Rest (Aurora)** | AES-256 | KMS Multi-Region Key (automatic sync) |
| **At Rest (DynamoDB)** | AES-256 | AWS-owned key (default) or KMS CMK |
| **At Rest (ElastiCache)** | AES-256 (in-transit + at-rest) | KMS CMK |
| **At Rest (S3)** | SSE-S3 (default) / SSE-KMS | KMS Multi-Region Key for CRR |
| **At Rest (Kinesis)** | SSE-KMS | KMS CMK |

### PII / Sensitive Data
| Data | Classification | Handling |
|------|----------------|----------|
| User email, name, address | PII | Encrypted at rest; field-level encryption for SSN/PII; access logging |
| Payment card tokens | PCI DSS | Never stored; tokenized via Stripe/Adyen; only token reference in DB |
| Authentication secrets | Secrets | Stored in Secrets Manager; rotated automatically; never in logs |
| Audit logs | Sensitive | Encrypted; access-controlled; 7-year retention; no PII in log messages |

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **DDoS** | CloudFront + WAF (managed rules + rate-based rules); Shield Advanced |
| **Bot traffic** | WAF Bot Control; CAPTCHA on auth endpoints |
| **API abuse** | API Gateway usage plans (per-client quotas); API keys + JWT |
| **Credential stuffing** | Cognito advanced security (compromised credentials, adaptive auth) |
| **Injection** | Parameterized queries (Aurora); input validation (API Gateway models); WAF SQLi/XSS rules |

### Audit Logging
| Event | Logged To | Retention |
|-------|-----------|-----------|
| Authentication (login, MFA, token refresh) | CloudWatch Logs → OpenSearch | 2 years |
| Authorization decisions (allow/deny) | CloudTrail (data events) | 7 years |
| Data access (read/write PII) | Application audit log (structured) | 7 years |
| Admin actions (config changes, deployments) | CloudTrail (management events) | 7 years |
| Security findings (GuardDuty, Inspector) | Security Hub | 2 years |

---

## 10. Observability & Operations

### Metrics

| Category | Key Metrics | Target / Alert |
|----------|-------------|----------------|
| **Availability** | `ALB.TargetResponseTime.p99`, `ALB.HTTPCode_Target_5XX_Count` | p99 < 200ms; 5xx < 0.1% |
| **Latency** | `APIGateway.Latency.p99`, `Aurora.CommitLatency.p99`, `DynamoDB.SuccessfulRequestLatency.p99` | API p99 < 100ms; Aurora commit < 50ms; DDB < 10ms |
| **Throughput** | `APIGateway.Count`, `Aurora.CommitThroughput`, `DynamoDB.ConsumedWriteCapacityUnits` | Track vs capacity; alert > 80% |
| **Errors** | `Lambda.Errors`, `StepFunctions.ExecutionFailed`, `Kinesis.PutRecords.Failed` | Error rate < 0.1% |
| **Replication** | `AuroraGlobalDB.ReplicationLag`, `DynamoDB.ReplicationLatency` | Aurora < 1s; DDB < 500ms |
| **Cache** | `ElastiCache.CacheHitRate`, `ElastiCache.CPUUtilization` | Hit rate > 90%; CPU < 70% |
| **Business** | `OrdersCreated`, `PaymentsSucceeded`, `FeedItemsPublished` | Anomaly detection (seasonal) |

### Logging
- **Format**: Structured JSON (ECS FireLens → CloudWatch Logs)
- **Fields**: `timestamp`, `level`, `service`, `traceId`, `spanId`, `userId`, `region`, `message`, `attrs`
- **Correlation**: `traceId` propagated via `X-Amzn-Trace-Id` header (X-Ray) + `X-Request-Id`
- **Sampling**: 100% errors/warn; 10% info/debug (adaptive via X-Ray)
- **PII Scrubbing**: FireLens filter removes `email`, `ssn`, `cardToken` from logs

### Distributed Tracing
- **Tool**: AWS X-Ray (integrated with ALB, API Gateway, Lambda, ECS, DynamoDB, Aurora)
- **Sampling**: 10% default; 100% for errors; custom rules for critical paths
- **Annotations**: `region`, `operation`, `consistencyLevel`, `cacheHit`
- **Service Map**: Auto-generated; used for bottleneck identification

### Alerting
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| **RegionUnhealthy** | Route 53 health check failing > 2 min | P1 (Page) | `runbook-region-failover.md` |
| **AuroraReplicationLag** | `ReplicationLag` > 5s for 5 min | P2 (Ticket) | `runbook-aurora-lag.md` |
| **DynamoDBReplicationLag** | `ReplicationLatency` > 2s for 5 min | P2 | `runbook-ddb-lag.md` |
| **HighErrorRate** | 5xx > 1% for 2 min | P1 | `runbook-high-errors.md` |
| **CacheHitRateLow** | Hit rate < 80% for 10 min | P3 | `runbook-cache-miss.md` |
| **CapacityNearLimit** | Any resource > 80% utilization | P3 | `runbook-capacity.md` |
| **SagaStuck** | Step Functions execution > 1 hr | P2 | `runbook-saga-stuck.md` |

### Operational Recovery

| Incident Type | Diagnosis | Recovery |
|---------------|-----------|----------|
| **Region outage** | Route 53 health checks + CloudWatch dashboards | 1. Confirm via AWS Health Dashboard<br>2. Execute failover runbook (promote Aurora secondary)<br>3. Update Route 53 (auto or manual)<br>4. Validate data integrity (checksums)<br>5. Communicate status |
| **Replication lag spike** | `AuroraGlobalDBReplicationLag` / `DynamoDBReplicationLatency` | 1. Check network (DX/VPN health)<br>2. Check source region load<br>3. Scale up replication instances if needed<br>4. Consider temporary read-only mode |
| **Cache stampede** | ElastiCache CPU spike + miss rate spike | 1. Enable `lazy-free` / `lazy-expire`<br>2. Increase TTL temporarily<br>3. Pre-warm cache from DB |
| **Saga stuck in compensation** | Step Functions console + CloudWatch Logs | 1. Identify failed step<br>2. Manual compensation (runbook)<br>3. Redrive from DLQ<br>4. Update idempotency keys if needed |
| **Data corruption** | Checksum mismatch / application errors | 1. Point-in-time restore (Aurora: < 5 min; DDB: PITR)<br>2. Validate restored data<br>3. Cut over traffic |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **Aurora Global DB for critical data (not Spanner/CockroachDB)** | Native AWS, PostgreSQL compatible, < 1s replication lag, < 30s failover, managed operations. Spanner not on AWS; CockroachDB adds operational complexity. | Spanner (external), CockroachDB (self-managed), DynamoDB Transactions (limited to 10 items, no FK) |
| **DynamoDB Global Tables for user profiles (active-active)** | Automatic multi-region, single-digit ms, no infrastructure. LWW acceptable for profiles. | Aurora multi-master (not GA), Cassandra (self-managed), custom sync (complex) |
| **Per-region feed tables + async fan-out (not global table)** | Avoids cross-region read latency; fan-out < 1s; simpler than global table with high write fan-out. | DynamoDB Global Table for feed (hot partitions on viral posts), Cassandra (self-managed) |
| **CRDT (PN-Counter) for counters** | No coordination, commutative, high write throughput, merge on read. | Single counter with DynamoDB atomic increment (hot partition), Redis INCR (single region) |
| **Route 53 latency-based + failover (not Global Accelerator)** | Lower cost, integrates with health checks, sufficient for HTTP. Global Accelerator better for TCP/UDP, static IPs. | Global Accelerator (higher cost, anycast), CloudFront Functions (limited) |
| **ECS Fargate (not EKS/EC2)** | Serverless containers, per-task IAM, no node management, integrates with ALB/Service Discovery. | EKS (more control, more ops), EC2 ASG (more ops), Lambda (cold starts, 15 min limit) |
| **Step Functions for sagas (not choreography)** | Centralized visibility, retry/timeout built-in, visual debugging, exactly-once via idempotency. | Choreography (EventBridge only — hard to debug, no central state), custom orchestrator |
| **Kinesis + EventBridge (not Kafka/MSK)** | Managed, serverless, integrates with Lambda/Step Functions, cross-account. MSK adds broker management. | MSK (Kafka compatibility), SQS+SNS (lower throughput, no ordering) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Single-region with DR** | Doesn't meet latency requirements for global users; RPO > 0 for async DR |
| **Multi-master Aurora** | Not generally available; limited to 2 regions; conflict resolution complex |
| **Cassandra (self-managed)** | Operational burden; no managed multi-region on AWS (Keyspaces is single-region) |
| **Global DynamoDB for all data** | No foreign keys, no ACID transactions > 10 items, expensive for high-write analytics |
| **Client-side conflict resolution** | Pushes complexity to clients; inconsistent UX; security risk |
| **Synchronous cross-region quorum for all writes** | PACELC: E+L cost ~150ms per write; unacceptable for high-throughput paths |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Aurora single writer** | Write throughput capped at ~10K/s (db.r6g.8xlarge) | Application-level sharding by tenant; read replicas for read scale |
| **DynamoDB Global Tables LWW** | Silent data loss on concurrent updates | Acceptable for profiles; use conditional writes for critical fields |
| **Feed fan-out latency** | Viral post → 100K followers × 3 regions = 300K writes | Batch fan-out; SQS buffer; provisioned Lambda concurrency |
| **Cross-region bandwidth cost** | ~$0.02/GB inter-region; 10 TB/day = $6K/mo | Compression; S3 Intelligent Tiering; reduce replication frequency for cold data |
| **Route 53 failover time** | 30-60s (health check + TTL) | Reduce TTL to 30s; client-side retry with exponential backoff |
| **Schema changes** | Aurora: online DDL but locks; DynamoDB: new GSI only | Blue-green deployments; backward-compatible schemas; migration scripts |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **Global Accelerator for TCP/UDP** | Medium | Better performance for non-HTTP traffic (WebRTC, gaming) |
| **Aurora Limitless Database** | High (preview) | Automatic sharding; removes single-writer bottleneck |
| **DynamoDB Global Tables with strong consistency** | High (not available) | Eliminate LWW for user profiles |
| **EventBridge Pipes for fan-out** | Low | Replace Lambda fan-out; lower cost, built-in filtering |
| **S3 Express One Zone for hot analytics** | Medium | Sub-ms latency for recent events; tier to S3 Standard |
| **Client-side predictive prefetch** | Medium | ML-based feed preloading; reduce perceived latency |
| **Automated chaos engineering** | Medium | Continuous resilience validation; FIS integration |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Split consistency by data type** — Aurora Global DB (linearizable) for payments/orders; DynamoDB Global Tables (active-active, LWW) for profiles; per-region tables + async fan-out for feeds; CRDTs for counters. *This is the single most important decision — it matches consistency cost to business value.*
2. **Primary-region writes for critical data** — Avoids cross-region synchronous quorum latency (PACELC E+L = 150ms). Async replication (< 1s) with fast failover (< 30s) gives RPO=0 for committed writes.
3. **Active-active for available data** — DynamoDB Global Tables + per-region feed tables allow local reads/writes everywhere. No single region is a bottleneck or SPOF for these workloads.
4. **Saga orchestration via Step Functions** — Centralized visibility, built-in retries/timeouts, exactly-once via idempotency keys + compensation. Choreography rejected for operational clarity.
5. **Route 53 latency-based routing + health checks** — Simple, cost-effective global traffic management. Failover in 30-60s; client-side retry handles the gap.

### Biggest Technical Challenges
1. **Cross-region replication lag monitoring & alerting** — Aurora < 1s typical but can spike; DynamoDB Global Tables usually < 500ms but no SLA. Need composite alarms + runbooks.
2. **Conflict resolution for active-active writes** — LWW is simple but loses data. CRDTs work for counters but not general objects. Application-level merge needed for complex types.
3. **Feed fan-out at scale** — Viral content creates write amplification (1 write → 300K regional writes). Requires batching, buffering, and provisioned concurrency.
4. **Aurora single-writer bottleneck** — Vertical scaling only; sharding requires application changes. Limitless Database (preview) may solve this.
5. **Data residency compliance** — Routing EU users to EU regions for critical data while allowing global access for available data. Requires careful partition strategy.

### Key Trade-offs
| Traded | For | Why |
|--------|-----|-----|
| **Strong consistency (global)** | **Low latency + high availability** | PACELC: cross-region sync quorum adds 150ms per write; not acceptable for user-facing writes |
| **Zero RPO globally** | **RPO=0 only in primary region** | Async replication to secondaries (< 1s) is the cost of multi-region availability |
| **Single global table** | **Per-region tables for feeds** | Avoids hot partitions on viral content; local reads always fast |
| **Operational simplicity (managed services)** | **Control (no self-managed Kafka/Cassandra)** | Fargate, Aurora, DynamoDB, Step Functions reduce ops burden; accept vendor lock-in |
| **Immediate global consistency** | **Read-your-writes + eventual** | User sees own writes instantly; others see < 1s staleness; acceptable for social features |

### Potential Follow-up Questions
1. **How would you handle a "transfer money between users in different regions" use case?**
   - Saga with Step Functions: reserve in both regions → commit/compensate. Or single-region ledger (user's home region) with async notification.

2. **What if DynamoDB Global Tables replication lag exceeds 10s?**
   - Alert on-call; investigate network/health; consider manual failover for affected users; application degrades to read-only for cross-region reads.

3. **How do you test multi-region failover without impacting production?**
   - GameDays in staging (mirror prod); Route 53 weighted records for canary; Chaos Engineering (FIS) to inject region failure.

4. **What's the cost model at 10x scale?**
   - Aurora: vertical scale → sharding. DynamoDB: on-demand scales linearly. Fargate: linear. Biggest cost: cross-region data transfer (~$0.02/GB) and Aurora storage.

5. **How would you add a 4th region (e.g., sa-east-1)?**
   - Add to Route 53, Aurora Global DB (new secondary), DynamoDB Global Table (new replica), deploy Fargate services, update EventBridge rules, run DR test.

---

*Document Version: 1.0*  
*Generated: 2026-12-06*  
*Template: Generic_format.md v1.0*  
*Sources: grokking-system-design (replication, CAP, PACELC, consistency models, quorum, leader election, Spanner, DynamoDB, Aurora), awesome-system-design (distributed cache, distributed consistency, multi-step processes, high-load architecture, cloud design patterns), system-design-primer (scaling AWS), system-design-explainer/NOTES.md*