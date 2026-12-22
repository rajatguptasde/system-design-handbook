# System Design: Event-Driven Architecture Platform

## 1. Problem Understanding

### Problem Statement
Design a platform that enables services to communicate asynchronously through events. The platform must support event publishing, subscription, schema management, replay, dead-letter handling, and exactly-once semantics. It serves as the central nervous system for a microservices ecosystem, decoupling producers from consumers while providing durability, ordering guarantees, and observability.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What is the expected event throughput? | 1M events/sec peak, 100K events/sec average |
| How many services (producers/consumers)? | 50-200 services, each with multiple topics |
| What ordering guarantees are needed? | Per-entity ordering (e.g., order-id, user-id); global ordering not required |
| What is the schema evolution policy? | Backward/forward compatibility required; breaking changes via new topic versions |
| What replay scenarios are needed? | Full replay for new consumers, point-in-time replay for debugging, selective replay for corrections |
| What is the retention requirement? | 7 days hot (SSD), 90 days cold (S3), 7 years archive for compliance |
| Is exactly-once required end-to-end? | Yes for financial/critical paths; at-least-once with idempotency for others |
| Multi-region? | Active-active in 2 regions (us-east-1, eu-west-1) with cross-region replication |

### Scope & Assumptions
**In Scope:**
- Event ingestion (HTTP, gRPC, Kafka protocol)
- Schema registry with Avro/Protobuf/JSON Schema support
- Topic management (partitions, retention, compaction)
- Consumer group management with offset tracking
- Dead-letter queues with retry policies
- Event replay (full, time-range, key-based)
- Exactly-once semantics via transactional outbox
- Multi-region replication
- Observability (metrics, tracing, alerting)

**Out of Scope:**
- Stream processing (Flink/KSQL) — separate platform
- Business logic in event handlers — owned by services
- UI for event browsing — separate developer portal
- Message transformation/ETL — separate integration layer

### Actors / User Roles
| Role | Responsibilities |
|------|------------------|
| **Service Developer** | Produces/consumes events, defines schemas, configures subscriptions |
| **Platform Operator** | Manages clusters, capacity, upgrades, incident response |
| **Security Engineer** | Defines ACLs, encryption, audit policies |
| **Data Engineer** | Configures replay, exports to data lake, manages retention |
| **SRE** | Monitors health, latency, lag; runs chaos experiments |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Publish events via HTTP/gRPC/Kafka protocol with acknowledgment | P0 |
| FR2 | Subscribe to topics with consumer groups; support partition assignment | P0 |
| FR3 | Register, validate, and evolve schemas (Avro, Protobuf, JSON Schema) | P0 |
| FR4 | Replay events: full, time-range, key-filtered, from offset | P0 |
| FR5 | Dead-letter queue with configurable retry/backoff and max attempts | P0 |
| FR6 | Exactly-once semantics for critical topics via transactional outbox | P0 |
| FR7 | Per-partition ordering guarantee using partition keys | P0 |
| FR8 | Topic management: create, delete, configure partitions/retention/compaction | P1 |
| FR9 | Consumer lag monitoring and alerting | P1 |
| FR10 | Cross-region replication for disaster recovery | P1 |
| FR11 | Schema compatibility checks (BACKWARD, FORWARD, FULL, NONE) | P1 |
| FR12 | Event filtering/routing (content-based routing to multiple topics) | P2 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Availability** | 99.99% (52.6 min/yr downtime) |
| NFR2 | **Publish latency (p99)** | < 50 ms (async ack), < 10 ms (fire-and-forget) |
| NFR3 | **End-to-end latency (produce → consume)** | < 500 ms p99 |
| NFR4 | **Throughput** | 1M events/sec peak, 100K events/sec sustained |
| NFR5 | **Durability** | Zero data loss (acks=all, min.insync.replicas=2) |
| NFR6 | **Retention** | 7 days hot, 90 days cold, 7 years archive |
| NFR7 | **Scalability** | Horizontal: add brokers/partitions without downtime |
| NFR8 | **Consistency** | Per-partition linearizability; eventual across partitions |
| NFR9 | **Recovery (RTO/RPO)** | RTO < 15 min, RPO = 0 (synchronous replication) |
| NFR10 | **Security** | TLS 1.3 in transit, AES-256 at rest, mTLS for service auth |

### Out of Scope
- Stream processing (windowing, joins, aggregations)
- Business rule validation in the platform
- Custom protocol adapters (MQTT, AMQP) — use protocol bridges
- Multi-tenancy with hard isolation — logical isolation via ACLs only

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Services | 200 | Given |
| Topics | 500 | ~2.5 topics/service |
| Partitions per topic | 24 (avg) | 200 services × 24 = 4,800 partitions |
| Peak events/sec | 1,000,000 | Given |
| Average events/sec | 100,000 | Given |
| Peak/average ratio | 10:1 | Typical for event-driven systems |
| Event size (avg) | 2 KB | JSON/Avro with payload |
| Event size (p99) | 100 KB | Large payloads (documents, images) |

### Read / Write Ratio
- **Write-heavy**: 95% writes (publish), 5% reads (consume, replay)
- Replay is bursty: 10-100x normal read rate during rebuilds

### Storage Estimation
| Tier | Retention | Calculation | Total |
|------|-----------|-------------|-------|
| **Hot (SSD, broker local)** | 7 days | 100K eps × 2 KB × 86,400 sec × 7 days = 1.2 PB | 1.2 PB |
| **Cold (S3, tiered storage)** | 90 days | 1.2 PB × (90/7) ≈ 15 PB | 15 PB |
| **Archive (S3 Glacier)** | 7 years | 15 PB × (7×365/90) ≈ 420 PB | 420 PB |
| **Schema Registry (PostgreSQL)** | Forever | 500 topics × 50 versions × 10 KB = 250 MB | < 1 GB |
| **Offsets/Metadata (DynamoDB)** | Forever | 4,800 partitions × 200 consumers × 1 KB = ~1 GB | < 10 GB |

**Total hot storage: ~1.2 PB** (requires ~40 brokers with 30 TB SSD each, replication factor 3)

### Bandwidth Estimation
| Direction | Calculation | Peak |
|-----------|-------------|------|
| **Ingress (publish)** | 1M eps × 2 KB = 2 GB/s | 16 Gbps |
| **Egress (consume)** | 1M eps × 2 KB × 3 consumers (avg fan-out) = 6 GB/s | 48 Gbps |
| **Cross-region replication** | 2 GB/s × 2 regions = 4 GB/s | 32 Gbps |
| **Replay burst** | 100x normal read = 600 GB/s (short) | Requires tiered storage read throughput |

### Key Observations
1. **Partition count drives parallelism**: 4,800 partitions → need ≥ 4,800 consumer instances for full parallelism
2. **Tiered storage is mandatory**: 1.2 PB hot cannot fit on broker disks economically; S3 offload essential
3. **Cross-region bandwidth**: 32 Gbps sustained requires dedicated DX/Transit Gateway
4. **Replay I/O**: Cold reads from S3 must support 10+ GB/s for timely rebuilds
5. **Schema registry is tiny**: Negligible storage; focus on latency and availability

---

## 4. API Design

### API Endpoints

#### Event Publishing
```
POST   /v1/topics/{topic}/events           # Single event (HTTP/JSON)
POST   /v1/topics/{topic}/events/batch     # Batch events (HTTP/JSON)
POST   /v1/topics/{topic}/events/async     # Fire-and-forget (HTTP/JSON)
gRPC   PublishEvents(PublishRequest)       # Streaming gRPC
Kafka  Produce API (native protocol)       # High-throughput path
```

#### Event Consumption
```
GET    /v1/topics/{topic}/partitions/{partition}/events?offset={offset}&limit={n}
gRPC   ConsumeEvents(ConsumeRequest)       # Streaming gRPC
Kafka  Fetch API (native protocol)         # High-throughput path
```

#### Consumer Group Management
```
POST   /v1/consumer-groups                 # Create group
GET    /v1/consumer-groups/{group}         # Get group metadata
POST   /v1/consumer-groups/{group}/offsets # Commit offsets
GET    /v1/consumer-groups/{group}/lag     # Get lag per partition
DELETE /v1/consumer-groups/{group}         # Delete group
```

#### Schema Registry
```
POST   /v1/schemas                         # Register schema
GET    /v1/schemas/{subject}/versions/latest
GET    /v1/schemas/{subject}/versions/{version}
POST   /v1/schemas/{subject}/compatibility # Check compatibility
PUT    /v1/schemas/{subject}/config        # Set compatibility level
```

#### Topic Management
```
POST   /v1/topics                          # Create topic
GET    /v1/topics/{topic}                  # Get topic config
PUT    /v1/topics/{topic}                  # Update config (partitions, retention)
DELETE /v1/topics/{topic}                  # Delete topic
POST   /v1/topics/{topic}/replay           # Trigger replay
GET    /v1/topics/{topic}/replay/{jobId}   # Replay status
```

#### Dead Letter Queue
```
GET    /v1/topics/{topic}/dlq/events       # List DLQ events
POST   /v1/topics/{topic}/dlq/retry        # Retry specific events
DELETE /v1/topics/{topic}/dlq/events/{id}  # Discard event
```

### Request / Response Examples

**Publish Event (Single)**
```http
POST /v1/topics/order.created/events
Content-Type: application/json
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000

{
  "key": "order-12345",
  "value": {
    "orderId": "order-12345",
    "customerId": "cust-67890",
    "amount": 99.99,
    "currency": "USD",
    "items": [{"sku": "ABC", "qty": 2}]
  },
  "headers": {
    "source": "order-service",
    "traceId": "abc-123",
    "eventType": "OrderCreated"
  }
}
```

**Response (202 Accepted)**
```json
{
  "eventId": "evt-01HX7Z3K4J8N2P5Q6R7S8T9V0W",
  "topic": "order.created",
  "partition": 7,
  "offset": 123456789,
  "timestamp": "2026-01-15T10:30:45.123Z"
}
```

**Consume Events**
```http
GET /v1/topics/order.created/partitions/7/events?offset=123456789&limit=100
```

**Response (200 OK)**
```json
{
  "events": [
    {
      "eventId": "evt-01HX7Z3K4J8N2P5Q6R7S8T9V0W",
      "key": "order-12345",
      "value": {...},
      "headers": {...},
      "partition": 7,
      "offset": 123456789,
      "timestamp": "2026-01-15T10:30:45.123Z"
    }
  ],
  "nextOffset": 123456889
}
```

**Register Schema**
```http
POST /v1/schemas
Content-Type: application/json

{
  "subject": "order.created-value",
  "schemaType": "AVRO",
  "schema": "{\"type\":\"record\",\"name\":\"OrderCreated\",\"fields\":[{\"name\":\"orderId\",\"type\":\"string\"},{\"name\":\"customerId\",\"type\":\"string\"},{\"name\":\"amount\",\"type\":\"double\"}]}"
}
```

**Response (201 Created)**
```json
{
  "id": 42,
  "subject": "order.created-value",
  "version": 3,
  "schema": {...}
}
```

### Authentication / Authorization
- **Authentication**: mTLS for service-to-service; OAuth2/JWT for HTTP APIs
- **Authorization**: RBAC with resource-level permissions
  - `topic:publish`, `topic:consume`, `topic:manage`, `schema:read`, `schema:write`, `replay:execute`
- **Topic ACLs**: Per-topic allow/deny lists for produce/consume/manage

### Pagination / Filtering
- Consumption: `offset`, `limit` (max 10,000), `timestamp` (start/end)
- Replay: `startOffset`/`startTimestamp`, `endOffset`/`endTimestamp`, `keyPrefix`, `keyRegex`
- Schema versions: `limit`, `offset`

### Idempotency
- **Publish**: Client provides `Idempotency-Key` (UUID). Broker deduplicates within 24-hour window using Redis-backed deduplication cache (key: `idempotency:{topic}:{key}` → eventId).
- **Exactly-once**: For critical topics, use transactional producer (Kafka transactions) + idempotent consumer (dedupe via processed event IDs in DynamoDB).

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| 400 | Invalid schema, missing required fields | No |
| 401 | Invalid/missing auth | No |
| 403 | Insufficient permissions | No |
| 404 | Topic/consumer group not found | No |
| 409 | Schema compatibility violation | No |
| 413 | Event too large (> 10 MB) | No |
| 429 | Rate limited (per-topic quota) | Yes (backoff) |
| 500 | Broker error | Yes |
| 503 | Leader election in progress | Yes |
| 504 | Timeout (replication ack) | Yes |

---

## 5. Data Model & Database Design

### Core Entities

```mermaid
erDiagram
    TOPIC ||--o{ PARTITION : has
    TOPIC ||--o{ SCHEMA : "key/value"
    TOPIC ||--o{ SUBSCRIPTION : has
    CONSUMER_GROUP ||--o{ SUBSCRIPTION : owns
    PARTITION ||--o{ OFFSET : tracks
    CONSUMER_GROUP ||--o{ OFFSET : commits
    EVENT ||--o{ DLQ_ENTRY : "failed ->"
    SCHEMA ||--o{ SCHEMA_VERSION : versions
```

| Entity | Description |
|--------|-------------|
| **Event** | Immutable record: eventId, topic, partition, offset, key, value, headers, timestamp |
| **Topic** | Logical stream: name, partitions, retention, cleanup.policy, replication factor |
| **Partition** | Ordered shard: topic, partitionId, leaderBroker, replicas, ISR |
| **Schema** | Contract: subject (topic-key/value), type (AVRO/PROTOBUF/JSON), compatibility |
| **SchemaVersion** | Immutable schema definition with version number |
| **ConsumerGroup** | Logical group: groupId, protocol (consumer/kafka), state |
| **Subscription** | Group → topic mapping with offset reset policy |
| **Offset** | Consumer position: groupId, topic, partition, offset, metadata, timestamp |
| **DLQEntry** | Failed event: originalEvent, error, attemptCount, firstFailure, lastFailure |

### Database Selection

| Data | Store | Justification |
|------|-------|---------------|
| **Event Log (hot)** | **Apache Kafka / Amazon MSK** | Append-only log, partitioned, replicated, exactly-once semantics, tiered storage to S3 |
| **Event Log (cold/archive)** | **Amazon S3 (Parquet/ORC)** | Cost-effective, queryable by Athena/Trino, lifecycle policies |
| **Schema Registry** | **PostgreSQL (RDS/Aurora)** | Relational, ACID for schema versioning, compatibility checks, low write volume |
| **Consumer Offsets** | **DynamoDB** | High write throughput (millions of commits/sec), single-digit ms latency, TTL for stale groups |
| **DLQ / Metadata** | **DynamoDB** | Sparse, variable attributes, TTL for auto-expiry |
| **Topic/Cluster Metadata** | **etcd / ZooKeeper (KRaft)** | Consistent metadata, leader election, watch notifications |
| **Idempotency Keys** | **ElastiCache Redis** | Sub-ms latency, TTL-based expiry (24h), high throughput |

### Schema Design

#### PostgreSQL: Schema Registry
```sql
CREATE TABLE subjects (
    id          BIGSERIAL PRIMARY KEY,
    name        VARCHAR(255) NOT NULL UNIQUE,  -- e.g., "order.created-value"
    type        VARCHAR(20) NOT NULL,          -- AVRO, PROTOBUF, JSON
    compatibility VARCHAR(20) NOT NULL DEFAULT 'BACKWARD',
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE schema_versions (
    id          BIGSERIAL PRIMARY KEY,
    subject_id  BIGINT NOT NULL REFERENCES subjects(id),
    version     INT NOT NULL,
    schema      JSONB NOT NULL,                -- Canonical form
    fingerprint VARCHAR(64) NOT NULL,          -- SHA-256 for dedupe
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (subject_id, version),
    UNIQUE (subject_id, fingerprint)
);

CREATE INDEX idx_schema_versions_subject ON schema_versions(subject_id, version DESC);
```

#### DynamoDB: Consumer Offsets
```
PK: GROUP#{groupId}                    (Partition Key)
SK: TOPIC#{topic}#PARTITION#{partition} (Sort Key)
Attributes:
  - offset: Number
  - metadata: String (JSON)
  - updatedAt: Number (epoch ms)
  - ttl: Number (epoch secs, 7 days after last commit)
GSI1: TOPIC#{topic}#PARTITION#{partition} (PK) → GROUP#{groupId} (SK)  -- For lag queries
```

#### DynamoDB: DLQ Entries
```
PK: DLQ#{topic}
SK: EVENT#{eventId}                    (eventId = UUID)
Attributes:
  - originalEvent: Map (key, value, headers, partition, offset, timestamp)
  - error: String
  - attemptCount: Number
  - firstFailure: Number (epoch ms)
  - lastFailure: Number (epoch ms)
  - status: String (PENDING, RETRYING, DISCARDED, RESOLVED)
  - ttl: Number (30 days)
GSI1: STATUS#{status} (PK) → lastFailure (SK)  -- For alerting on stuck DLQ
```

#### Redis: Idempotency Keys
```
Key: idemp:{topic}:{idempotencyKey}
Value: eventId (String)
TTL: 86400 seconds (24 hours)
```

### Indexing Strategy
| Store | Index | Purpose |
|-------|-------|---------|
| PostgreSQL | `(subject_id, version DESC)` | Latest version lookup |
| PostgreSQL | `(subject_id, fingerprint)` | Dedupe on register |
| DynamoDB (Offsets) | GSI1 on `TOPIC#...` | Lag dashboard queries |
| DynamoDB (DLQ) | GSI1 on `STATUS#...` | Alert on PENDING > threshold |
| Kafka | Partition key hash | Ordering per entity |

### Partitioning / Sharding
- **Kafka Topics**: 24 partitions default (configurable per topic). Partition key = event key hash (murmur2). Key = entity ID (orderId, userId) for ordering.
- **DynamoDB**: Single-table design with composite keys. Partition by `GROUP#` for offsets, `DLQ#` for dead letters. Even distribution via high-cardinality group/topic IDs.
- **PostgreSQL**: Single instance (Aurora) sufficient; schema registry write QPS < 100. Read replicas for registry API scaling.

### Data Lifecycle
| Data | Hot Retention | Cold Retention | Archive | Disposal |
|------|---------------|----------------|---------|----------|
| Events | 7 days (MSK tiered storage) | 90 days (S3 Standard-IA) | 7 years (S3 Glacier Deep Archive) | Delete after 7 years |
| Schemas | Forever (PostgreSQL) | N/A | N/A | Never (audit) |
| Offsets | 7 days after last commit (DynamoDB TTL) | N/A | N/A | Auto-expire |
| DLQ | 30 days (DynamoDB TTL) | N/A | N/A | Auto-expire or manual resolve |
| Idempotency Keys | 24 hours (Redis TTL) | N/A | N/A | Auto-expire |

---

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    subgraph Clients[Service Clients]
        Producer[Producer Services]
        Consumer[Consumer Services]
        Admin[Admin/Dev Tools]
    end

    subgraph Edge[Edge Layer]
        LB[Load Balancer]
        APIGW[API Gateway]
        Auth[Auth Gateway]
    end

    subgraph ControlPlane[Control Plane]
        TopicMgr[Topic Manager]
        SchemaReg[Schema Registry]
        GroupCoord[Group Coordinator]
        ReplaySvc[Replay Service]
        DLQMgr[DLQ Manager]
    end

    subgraph DataPlane[Data Plane - Event Broker]
        Broker1[Broker 1]
        Broker2[Broker 2]
        BrokerN[Broker N]
        TieredStorage[(Tiered Storage\nS3 / Object Store)]
    end

    subgraph StateStores[State Stores]
        OffsetStore[(Offset Store\nDynamoDB)]
        SchemaStore[(Schema Store\nPostgreSQL)]
        DLQStore[(DLQ Store\nDynamoDB)]
        IdempStore[(Idempotency Cache\nRedis)]
        MetadataStore[(Metadata Store\netcd / KRaft)]
    end

    subgraph Observability[Observability]
        Metrics[Metrics\nPrometheus]
        Logs[Logs\nELK/Loki]
        Traces[Traces\nJaeger/X-Ray]
        Alerts[Alerting\nAlertmanager]
    end

    Producer --> LB
    Consumer --> LB
    Admin --> LB
    LB --> APIGW
    APIGW --> Auth
    Auth --> TopicMgr
    Auth --> SchemaReg
    Auth --> GroupCoord
    Auth --> ReplaySvc
    Auth --> DLQMgr
    Auth --> Broker1
    Auth --> Broker2
    Auth --> BrokerN

    TopicMgr --> MetadataStore
    SchemaReg --> SchemaStore
    GroupCoord --> OffsetStore
    GroupCoord --> MetadataStore
    ReplaySvc --> Broker1
    ReplaySvc --> TieredStorage
    DLQMgr --> DLQStore
    DLQMgr --> Broker1

    Broker1 --> TieredStorage
    Broker2 --> TieredStorage
    BrokerN --> TieredStorage
    Broker1 --> OffsetStore
    Broker2 --> OffsetStore
    BrokerN --> OffsetStore
    Broker1 --> IdempStore
    Broker2 --> IdempStore
    BrokerN --> IdempStore

    Broker1 --> Metrics
    Broker2 --> Metrics
    BrokerN --> Metrics
    TopicMgr --> Metrics
    SchemaReg --> Metrics
    GroupCoord --> Metrics
    ReplaySvc --> Metrics
    DLQMgr --> Metrics

    Broker1 --> Traces
    Broker2 --> Traces
    BrokerN --> Traces
```

### Architecture Diagram (AWS-Specific)

```mermaid
graph TB
    subgraph ClientLayer[Service Clients]
        Producer[Producer Services\n(ECS/EKS/Lambda)]
        Consumer[Consumer Services\n(ECS/EKS/Lambda)]
        Admin[Admin Console\n(React/Amplify)]
    end

    subgraph EdgeLayer[Edge Layer]
        Route53[Route 53\nDNS]
        CloudFront[CloudFront\nCDN/WAF]
        ALB[Application Load Balancer]
        APIGW[API Gateway\nREST + WebSocket]
        Cognito[Cognito / IAM\nAuthN/AuthZ]
    end

    subgraph ControlPlane[Control Plane Services]
        TopicMgr[Topic Manager\n(ECS Fargate)]
        SchemaReg[Schema Registry\n(ECS Fargate + RDS)]
        GroupCoord[Group Coordinator\n(ECS Fargate)]
        ReplaySvc[Replay Service\n(ECS Fargate + Step Functions)]
        DLQMgr[DLQ Manager\n(ECS Fargate)]
        ConfigSvc[Config Service\n(AppConfig)]
    end

    subgraph DataPlane[Event Broker - Amazon MSK]
        MSK1[MSK Broker 1\n(m7g.2xlarge)]
        MSK2[MSK Broker 2\n(m7g.2xlarge)]
        MSKN[MSK Broker N\n(m7g.2xlarge)]
        MSKTiered[(MSK Tiered Storage\n→ S3 Standard-IA)]
        MSKArchive[(MSK Archive\n→ S3 Glacier)]
    end

    subgraph StateStores[State Stores]
        DynamoOffsets[(DynamoDB\nConsumer Offsets)]
        DynamoDLQ[(DynamoDB\nDead Letter Queue)]
        RDSRegistry[(RDS PostgreSQL\nSchema Registry)]
        ElastiCacheIdemp[(ElastiCache Redis\nIdempotency Keys)]
        SecretsMgr[Secrets Manager\nCerts, SASL creds]
    end

    subgraph Replication[Cross-Region Replication]
        MirrorMaker[MirrorMaker 2\n(EC2/ECS)]
        S3Replication[S3 Cross-Region Replication]
    end

    subgraph Observability[Observability]
        CloudWatch[CloudWatch Metrics\n+ Container Insights]
        XRay[X-Ray\nDistributed Tracing]
        CWLogs[CloudWatch Logs\nCentralized Logging]
        AlertManager[CloudWatch Alarms\n+ SNS]
        EventBridge[EventBridge\nOperational Events]
    end

    subgraph Security[Security & Compliance]
        KMS[KMS\nEncryption Keys]
        ACM[ACM\nTLS Certificates]
        IAM[IAM Roles/Policies]
        VPC[VPC\nPrivate Subnets, SG, NACL]
        VPCE[VPC Endpoints\nS3, DynamoDB, MSK]
    end

    %% Client to Edge
    Producer --> Route53
    Consumer --> Route53
    Admin --> Route53
    Route53 --> CloudFront
    CloudFront --> ALB
    ALB --> APIGW
    APIGW --> Cognito

    %% Auth to Control Plane
    Cognito --> TopicMgr
    Cognito --> SchemaReg
    Cognito --> GroupCoord
    Cognito --> ReplaySvc
    Cognito --> DLQMgr

    %% Control Plane to Data Plane
    TopicMgr --> MSK1
    TopicMgr --> MSK2
    TopicMgr --> MSKN
    SchemaReg --> RDSRegistry
    GroupCoord --> DynamoOffsets
    GroupCoord --> MSK1
    ReplaySvc --> MSK1
    ReplaySvc --> MSKTiered
    ReplaySvc --> StepFn[Step Functions\nOrchestration]
    DLQMgr --> DynamoDLQ
    DLQMgr --> MSK1

    %% Data Plane Internal
    MSK1 --> MSKTiered
    MSK2 --> MSKTiered
    MSKN --> MSKTiered
    MSKTiered --> MSKArchive
    MSK1 --> DynamoOffsets
    MSK2 --> DynamoOffsets
    MSKN --> DynamoOffsets
    MSK1 --> ElastiCacheIdemp
    MSK2 --> ElastiCacheIdemp
    MSKN --> ElastiCacheIdemp

    %% Cross-Region
    MSK1 --> MirrorMaker
    MSK2 --> MirrorMaker
    MSKN --> MirrorMaker
    MirrorMaker --> MSK1_DR[MSK us-west-2]
    MSKTiered --> S3Replication
    S3Replication --> S3_DR[S3 eu-west-1]

    %% Observability
    MSK1 --> CloudWatch
    MSK2 --> CloudWatch
    MSKN --> CloudWatch
    TopicMgr --> CloudWatch
    SchemaReg --> CloudWatch
    GroupCoord --> CloudWatch
    ReplaySvc --> CloudWatch
    DLQMgr --> CloudWatch

    MSK1 --> XRay
    MSK2 --> XRay
    MSKN --> XRay
    TopicMgr --> XRay
    SchemaReg --> XRay

    MSK1 --> CWLogs
    TopicMgr --> CWLogs
    SchemaReg --> CWLogs

    CloudWatch --> AlertManager
    AlertManager --> SNS[SNS Topics\nPagerDuty/Slack/Email]
    EventBridge --> AlertManager

    %% Security
    KMS -.-> MSK1
    KMS -.-> MSK2
    KMS -.-> MSKN
    KMS -.-> DynamoOffsets
    KMS -.-> DynamoDLQ
    KMS -.-> RDSRegistry
    KMS -.-> S3Replication
    ACM -.-> ALB
    ACM -.-> APIGW
    ACM -.-> MSK1
    IAM -.-> All
    VPC -.-> All
    VPCE -.-> DynamoOffsets
    VPCE -.-> DynamoDLQ
    VPCE -.-> RDSRegistry
    VPCE -.-> MSK1
    VPCE -.-> S3Replication
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | TLS termination, rate limiting, request validation, routing | API Gateway (REST) + ALB (Kafka protocol) |
| **Auth Gateway** | mTLS verification, JWT validation, RBAC enforcement | Cognito + Custom Authorizer Lambda |
| **Topic Manager** | CRUD topics, partition reassignment, config updates, quota enforcement | ECS Fargate + MSK Admin API |
| **Schema Registry** | Register/validate schemas, compatibility checks, versioning | ECS Fargate + RDS PostgreSQL |
| **Group Coordinator** | Consumer group membership, partition assignment, offset commits | ECS Fargate + DynamoDB |
| **Replay Service** | Orchestrate replay jobs (full, time-range, key-filtered), progress tracking | ECS Fargate + Step Functions |
| **DLQ Manager** | Capture failed events, retry with backoff, alerting, manual replay | ECS Fargate + DynamoDB + EventBridge |
| **MSK Brokers** | Event storage, replication, partitioning, tiered storage offload | Amazon MSK (Kafka 3.6+) |
| **MirrorMaker 2** | Cross-region replication, active-active sync | EC2/ECS + Kafka Connect |
| **Offset Store** | Persistent consumer positions, lag calculation | DynamoDB (on-demand) |
| **Schema Store** | Schema definitions, versions, compatibility rules | RDS PostgreSQL (Aurora Serverless v2) |
| **DLQ Store** | Failed events with context, retry state, TTL | DynamoDB (on-demand) |
| **Idempotency Cache** | Deduplication for exactly-once publish | ElastiCache Redis (cluster mode) |

### Communication Patterns

| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| Produce (async) | Fire-and-forget | HTTP 202 / Kafka Produce | < 10 ms |
| Produce (sync) | Request-response | HTTP 202 + poll / Kafka acks=all | < 50 ms |
| Consume | Long-poll / Streaming | Kafka Fetch / gRPC streaming | < 100 ms |
| Schema Register | Request-response | HTTP/gRPC | < 20 ms |
| Offset Commit | Async batch | DynamoDB BatchWrite | < 10 ms |
| Replay Trigger | Async job | HTTP 202 + Step Functions | N/A (minutes-hours) |
| Cross-region Replicate | Async log replication | MirrorMaker 2 | < 5 sec lag |

### Request / Data Flow

**1. Publish Event (Happy Path)**
```
Producer → API Gateway → Auth → Kafka Producer (idempotent) 
  → MSK Leader Partition → Replicate to ISR (acks=all) 
  → Ack to Producer (offset, timestamp)
  → Async: Tiered storage offload to S3 (background)
```

**2. Consume Event (Consumer Group)**
```
Consumer → Group Coordinator (join group) → Partition Assignment (cooperative rebalance)
  → Fetch from Partition Leader → Process Event → Commit Offset (DynamoDB)
  → Heartbeat to Coordinator (health)
```

**3. Schema Registration**
```
Producer → Schema Registry → Compatibility Check (vs latest) 
  → Store in PostgreSQL → Return Schema ID
  → Producer caches schema locally (10 min TTL)
```

**4. Event Replay (Time-Range)**
```
Admin → Replay Service → Step Functions Orchestration
  → Read from MSK (hot) or S3 (cold) → Transform/Filter → Write to Target Topic
  → Progress tracked in DynamoDB → Completion Event → EventBridge
```

**5. Dead Letter Handling**
```
Consumer → Process Fails → Retry (exponential backoff, max 5) 
  → All Retries Exhausted → DLQ Manager → Store in DynamoDB + Alert
  → Operator: Inspect → Fix → Retry (DLQ Manager) → Discard/Resolve
```

### Technology Choices

| Layer | Choice | Rationale |
|-------|--------|-----------|
| **Event Broker** | Amazon MSK (Kafka 3.6+) | Managed, tiered storage, KRaft, exactly-once, enterprise support |
| **Schema Registry** | Custom on RDS PostgreSQL | Full control over compatibility rules, audit trail, SQL queries |
| **Offset Store** | DynamoDB | Serverless, scales to millions of commits/sec, TTL for cleanup |
| **DLQ Store** | DynamoDB | Sparse attributes, GSI for alerting, TTL |
| **Idempotency** | ElastiCache Redis | Sub-ms latency, cluster mode for scale, TTL |
| **Metadata** | KRaft (built-in) | No ZooKeeper operational burden, Raft consensus |
| **Cross-region** | MirrorMaker 2 | Native Kafka replication, exactly-once, topic mapping |
| **Replay Orchestration** | Step Functions | Visual workflow, retry, parallel map, long-running |
| **Compute** | ECS Fargate | Serverless containers, no EC2 management, fine-grained scaling |
| **Observability** | CloudWatch + X-Ray | Native AWS integration, correlated logs/metrics/traces |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Publish → Consume with Exactly-Once

```mermaid
sequenceDiagram
    participant Prod as Producer Service
    participant GW as API Gateway
    participant Auth as Auth Gateway
    participant Kafka as MSK Broker
    participant Redis as Idempotency Cache
    participant Dynamo as Offset Store
    participant Cons as Consumer Service
    participant Coord as Group Coordinator

    Note over Prod,Cons: Setup: Producer registers schema, gets schema ID
    Note over Prod,Cons: Consumer joins group, gets partition assignment

    Prod->>GW: POST /topics/orders/events (Idempotency-Key: uuid)
    GW->>Auth: Validate mTLS/JWT, check topic:publish permission
    Auth-->>GW: OK
    GW->>Kafka: Produce (transactional.id=producer-1, key=order-123)
    Kafka->>Redis: CHECK idemp:{orders}:{uuid}
    alt Key exists
        Redis-->>Kafka: EXISTING eventId
        Kafka-->>GW: 200 OK (duplicate, return existing offset)
    else Key not exists
        Kafka->>Redis: SET idemp:{orders}:{uuid} = eventId (TTL 24h)
        Kafka->>Kafka: Append to partition (leader)
        Kafka->>Kafka: Replicate to ISR (min.insync.replicas=2)
        Kafka-->>GW: 200 OK (offset=42, partition=3)
    end
    GW-->>Prod: 202 Accepted {eventId, offset, partition}

    Note over Cons: Consume Loop
    Cons->>Coord: JoinGroup / Heartbeat
    Coord-->>Cons: Assignment: partition 3
    Cons->>Kafka: Fetch(partition=3, offset=42)
    Kafka-->>Cons: Event {key=order-123, value=..., offset=42}
    Cons->>Cons: Process (idempotent: check processed_event_ids in DynamoDB)
    alt Not processed
        Cons->>Dynamo: TransactWrite: {Put processed_event_id, Update offset}
        Dynamo-->>Cons: Success
    else Already processed
        Cons->>Dynamo: Update offset only
    end
    Cons->>Coord: Heartbeat (offset=43)
```

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent publishes to same partition** | Kafka leader serializes appends; producer retries on `LEADER_NOT_AVAILABLE` |
| **Concurrent consumers in same group** | Cooperative rebalancing (Kafka 3.0+): only moving partitions revoked; sticky assignor preserves locality |
| **Concurrent offset commits** | DynamoDB conditional write: `attribute_not_exists(PK) OR updatedAt < :new` |
| **Concurrent schema registration** | PostgreSQL `ON CONFLICT (subject_id, fingerprint) DO NOTHING`; return existing version |
| **Concurrent replay jobs** | Step Functions concurrency limit (max 10 parallel); per-topic lock in DynamoDB |

### Consistency Model

| Operation | Guarantee | Mechanism |
|-----------|-----------|-----------|
| **Publish (acks=all)** | Linearizable per partition | Quorum write to ISR; min.insync.replicas=2 |
| **Publish (idempotent)** | Exactly-once per partition | Producer PID + sequence number; broker deduplicates |
| **Consume (transactional)** | Exactly-once end-to-end | Consumer reads committed offsets; processes in transaction with offset commit |
| **Schema Registration** | Strong consistency | PostgreSQL serializable; single writer per subject |
| **Offset Commit** | Eventual (ms) | DynamoDB eventual consistency; read-after-write via conditional write |
| **Cross-region Replication** | Eventual (seconds) | MirrorMaker 2 async replication; lag monitored |

**Read-your-writes**: Producer receives offset in response; consumer can seek to that offset immediately.

### Caching Strategy

| Cache | What | TTL | Invalidation |
|-------|------|-----|--------------|
| **Producer Schema Cache** | Schema ID → Schema definition | 10 min | On schema registration (pub/sub invalidation) |
| **Consumer Schema Cache** | Schema ID → Schema definition | 10 min | Same |
| **Topic Metadata Cache** | Topic → partitions, leaders | 30 sec | On metadata change (KRaft notification) |
| **Idempotency Keys** | Key → EventId | 24 hr | TTL expiry (auto) |
| **Consumer Group Metadata** | Group → members, assignment | 10 sec | On rebalance (coordinator pushes) |

**Cache Placement**: 
- Producer/Consumer: In-process (local) + Redis for idempotency
- Control Plane: ElastiCache Redis (cluster mode) for shared caches

### Asynchronous Processing

**Dead Letter Queue Flow**
```
Consumer Process Failure
       │
       ▼
┌──────────────────┐
│ Retry Policy     │
│ - Max 5 attempts │
│ - Exp backoff    │
│   (1s, 2s, 4s,   │
│   8s, 16s)       │
│ - Jitter ±25%    │
└────────┬─────────┘
         │
    All retries exhausted
         │
         ▼
┌──────────────────┐
│ DLQ Manager      │
│ - Write to       │
│   DynamoDB       │
│ - Emit EventBridge│
│   event          │
│ - Alert (SNS)    │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Operator Action  │
│ - Inspect payload│
│ - Fix root cause │
│ - Retry (manual) │
│ - Discard        │
└──────────────────┘
```

**Replay Orchestration (Step Functions)**
```json
{
  "Comment": "Event Replay Job",
  "StartAt": "ValidateRequest",
  "States": {
    "ValidateRequest": {
      "Type": "Pass",
      "Next": "CheckSource",
      "Parameters": {
        "topic.$": "$.topic",
        "startTime.$": "$.startTime",
        "endTime.$": "$.endTime",
        "keyFilter.$": "$.keyFilter",
        "targetTopic.$": "$.targetTopic"
      }
    },
    "CheckSource": {
      "Type": "Choice",
      "Choices": [
        {"Variable": "$.startTime", "TimestampLessThan": "$.nowMinus7Days", "Next": "ReadFromS3"},
        {"Variable": "$.startTime", "TimestampGreaterThanOrEqual": "$.nowMinus7Days", "Next": "ReadFromMSK"}
      ],
      "Default": "ReadFromMSK"
    },
    "ReadFromMSK": {
      "Type": "Task",
      "Resource": "arn:aws:states:::ecs:runTask.sync",
      "Parameters": {
        "LaunchType": "FARGATE",
        "TaskDefinition": "replay-worker",
        "Overrides": {
          "ContainerOverrides": [{
            "Name": "worker",
            "Environment": [
              {"Name": "SOURCE", "Value": "MSK"},
              {"Name": "TOPIC", "Value.$": "$.topic"},
              {"Name": "START_OFFSET", "Value.$": "$.startOffset"},
              {"Name": "END_OFFSET", "Value.$": "$.endOffset"}
            ]
          }]
        }
      },
      "Next": "WriteToTarget"
    },
    "ReadFromS3": {
      "Type": "Task",
      "Resource": "arn:aws:states:::ecs:runTask.sync",
      "Parameters": {
        "LaunchType": "FARGATE",
        "TaskDefinition": "replay-worker",
        "Overrides": {
          "ContainerOverrides": [{
            "Name": "worker",
            "Environment": [
              {"Name": "SOURCE", "Value": "S3"},
              {"Name": "BUCKET", "Value": "event-archive"},
              {"Name": "PREFIX", "Value.$": "$.s3Prefix"}
            ]
          }]
        }
      },
      "Next": "WriteToTarget"
    },
    "WriteToTarget": {
      "Type": "Map",
      "Iterator": {
        "StartAt": "ProduceBatch",
        "States": {
          "ProduceBatch": {
            "Type": "Task",
            "Resource": "arn:aws:states:::kafka:produce.sync",
            "Parameters": {
              "Topic.$": "$.targetTopic",
              "Records.$": "$.batch"
            }
          }
        }
      },
      "ItemsPath": "$.batches",
      "MaxConcurrency": 50,
      "Next": "Complete"
    },
    "Complete": {
      "Type": "Pass",
      "Result": "Replay completed",
      "End": true
    }
  }
}
```

### Failure Scenarios

| Failure | Detection | Recovery | RTO |
|---------|-----------|----------|-----|
| **Broker disk failure** | CloudWatch disk metrics, broker health check | MSK auto-replaces broker; ISR rebuilds from leader | < 10 min |
| **AZ outage** | Health checks, replica lag | ISR in other AZs promoted; clients reconnect | < 5 min |
| **Region outage** | Route 53 health checks, CloudWatch | Failover to standby region (Route 53 weighted); MirrorMaker 2 catches up | < 15 min |
| **Consumer crash** | Heartbeat timeout (3 sec) | Rebalance; new consumer resumes from committed offset | < 30 sec |
| **Schema incompatibility** | Registry rejects registration | Block deploy; require compatibility fix | N/A (prevented) |
| **Replay job failure** | Step Functions execution status | Auto-retry (3x); manual restart from checkpoint | < 1 hr |
| **DLQ overflow** | CloudWatch alarm on DLQ size | Page on-call; auto-scale DLQ consumers | < 30 min |
| **Network partition** | Kafka controller election, client timeouts | KRaft quorum (3/5); minority partition steps down | < 30 sec |

### Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **Partition count too low** | Consumer lag grows, can't scale consumers | Increase partitions (online); use key-based partitioning |
| **Hot partition (skewed key)** | One partition 10x others; consumer lag | Add salt to key; use sticky partitioner; split topic |
| **Tiered storage read latency** | Replay from S3 slow | Pre-warm S3; use S3 Express One Zone; parallel readers |
| **Schema registry latency** | Produce latency spikes on cache miss | Longer TTL; pre-warm on deploy; read replicas |
| **Offset commit contention** | DynamoDB throttling on hot groups | Batch commits (100ms windows); increase RCU |
| **Cross-region replication lag** | MirrorMaker lag > 5 min | Dedicated network (DX); increase MM2 tasks; compress |
| **Idempotency cache miss** | Redis latency on cold start | Warm cache on deploy; larger cluster |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Component | Scaling Mechanism | Trigger |
|-----------|-------------------|---------|
| **MSK Brokers** | Add brokers; reassign partitions (cruise control) | CPU > 70%, disk > 80%, network > 60% |
| **Partitions** | Increase partition count (online) | Consumer lag > 10K, throughput/partition > 10 MB/s |
| **Control Plane (ECS)** | Fargate auto-scaling (target tracking) | CPU > 60%, RPS > 1000/task |
| **Schema Registry (RDS)** | Aurora Serverless v2 auto-scale | ACU utilization > 70% |
| **DynamoDB** | On-demand (automatic) | N/A |
| **ElastiCache Redis** | Add shards (cluster mode) | Memory > 70%, CPU > 60% |
| **MirrorMaker 2** | Add tasks; increase `tasks.max` | Replication lag > 1 min |

### Load Balancing
- **API Gateway**: Round-robin across control plane tasks; sticky sessions not needed (stateless)
- **MSK**: Client-side partition awareness (bootstrap.servers); producer uses key hash; consumer fetches from leader
- **Cross-region**: Route 53 latency-based routing for control plane; MirrorMaker 2 for data plane

### Fault Tolerance
- **MSK**: 3 AZs, replication factor 3, min.insync.replicas=2, KRaft quorum (5 controllers)
- **Control Plane**: ECS Fargate multi-AZ; ALB health checks; graceful shutdown (SIGTERM 30s)
- **State Stores**: DynamoDB (3 AZ), RDS Multi-AZ, ElastiCache Multi-AZ
- **Degraded Modes**:
  - Schema Registry down → Producers use cached schemas (10 min); new deploys blocked
  - Offset Store down → Consumers commit to Kafka `__consumer_offsets` topic (fallback)
  - DLQ Store down → Events logged to CloudWatch; alert; retry on recovery

### Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **Availability** | 99.99% | Multi-AZ MSK, multi-AZ control plane, no single points of failure |
| **RTO (Region)** | < 15 min | Route 53 failover (60 sec TTL); standby MSK in warm state; MirrorMaker 2 sync |
| **RPO (Region)** | 0 (sync) / < 5 sec (async) | MirrorMaker 2 exactly-once; S3 CRR for tiered storage |
| **Backup** | Daily | MSK: tiered storage to S3 (continuous); RDS: automated snapshots; DynamoDB: PITR |
| **Restore Test** | Quarterly | Full region failover drill; replay validation; schema registry restore |

**Multi-Region Architecture (Active-Active)**:
```
us-east-1 (Primary)          eu-west-1 (Standby)
┌─────────────────┐          ┌─────────────────┐
│ MSK Cluster     │◄────────►│ MSK Cluster     │
│ MirrorMaker 2   │  MM2     │ MirrorMaker 2   │
│ Control Plane   │          │ Control Plane   │
│ (Active)        │          │ (Warm Standby)  │
└─────────────────┘          └─────────────────┘
       │                            │
       └──────────────┬─────────────┘
                      ▼
            ┌─────────────────┐
            │ Route 53        │
            │ Latency-based   │
            │ + Health Checks │
            └─────────────────┘
```
- **Traffic Split**: 90/10 or 50/50 based on latency
- **Schema Sync**: Cross-region RDS read replica + async schema replication
- **Offset Sync**: Not replicated (consumer groups are region-local); on failover, consumers restart from latest committed offset

### Performance Optimization
- **Produce Path**: 
  - Batching: `linger.ms=5`, `batch.size=64KB`
  - Compression: ZSTD (level 3) — 3-4x ratio, low CPU
  - Zero-copy: `sendfile` via Kafka zero-copy transfer
- **Consume Path**:
  - Fetch: `fetch.min.bytes=1MB`, `fetch.max.wait.ms=500`
  - Parallel: One consumer thread per partition
- **Tiered Storage**:
  - Local retention: 7 days (SSD)
  - Remote: S3 Standard-IA (90 days), Glacier (7 years)
  - Prefetch: Consumer hints for sequential reads
- **Network**:
  - VPC Endpoints for S3, DynamoDB, MSK (no NAT)
  - Enhanced networking (ENA) on broker instances
  - Placement groups for broker AZ affinity

---

## 9. Security & Data Protection

### Authentication
- **Service-to-Service**: mTLS (X.509 certs from ACM Private CA) — enforced at ALB/API Gateway
- **Human/Admin**: OAuth2/OIDC via Cognito + corporate IdP (SAML/OIDC federation)
- **Kafka Protocol**: SASL/SCRAM-SHA-512 (credentials in Secrets Manager, rotated 90 days)

### Authorization
- **RBAC Model**:
  - Roles: `PlatformAdmin`, `TopicOwner`, `Producer`, `Consumer`, `SchemaManager`, `ReplayOperator`
  - Permissions: `topic:create`, `topic:delete`, `topic:publish`, `topic:consume`, `topic:manage`, `schema:read`, `schema:write`, `replay:execute`, `dlq:manage`
- **Resource Policies**: Attached to topics, consumer groups, schemas
- **Evaluation**: API Gateway Lambda Authorizer + Kafka ACLs (authorizer plugin)

### Data Encryption
| State | Mechanism | Key Management |
|-------|-----------|----------------|
| **In Transit (Client→Edge)** | TLS 1.3 | ACM public certs |
| **In Transit (Edge→MSK)** | TLS 1.3 (mutual) | ACM Private CA |
| **In Transit (MSK↔MSK)** | TLS 1.3 | ACM Private CA |
| **In Transit (Control Plane)** | TLS 1.3 (mTLS) | ACM Private CA |
| **At Rest (MSK)** | AES-256 | AWS KMS (CMK per cluster) |
| **At Rest (S3 Tiered)** | AES-256 (SSE-S3) | AWS managed |
| **At Rest (DynamoDB)** | AES-256 | AWS KMS (CMK per table) |
| **At Rest (RDS)** | AES-256 | AWS KMS (CMK per instance) |
| **At Rest (ElastiCache)** | AES-256 | AWS KMS (CMK per cluster) |

### PII / Sensitive Data
- **Data Minimization**: Events should not contain PII; use token references (userId → token)
- **Field-Level Encryption**: For sensitive fields (PII, PCI), encrypt at producer using envelope encryption (KMS data key + AES-GCM)
- **Schema Annotations**: Mark sensitive fields in schema (`{"pii": true}`); registry enforces encryption policy
- **Retention**: PII events → shorter retention (30 days hot, 1 year archive)
- **Access**: Audit log all schema reads for PII-marked subjects

### Abuse Prevention
- **Rate Limiting**: Per-topic quota (produce/consume RPS, MB/s) via API Gateway + Kafka quotas
- **Payload Size**: Max 10 MB/event; reject larger with 413
- **Schema Validation**: Reject events not matching registered schema (strict mode)
- **Consumer Lag Protection**: Alert on lag > 100K; auto-pause produce if lag > 1M (backpressure)
- **DDoS**: WAF on API Gateway; Shield Advanced for ALB

### Audit Logging
| Event | Logged To | Retention |
|-------|-----------|-----------|
| Topic create/delete/config change | CloudTrail + EventBridge | 7 years |
| Schema register/version change | CloudTrail + PostgreSQL audit table | 7 years |
| Consumer group create/delete | CloudTrail | 7 years |
| Replay job start/complete/fail | Step Functions + CloudWatch | 2 years |
| DLQ write/retry/discard | CloudWatch + DynamoDB stream | 2 years |
| AuthZ decisions (allow/deny) | CloudWatch (sampled 10%) | 90 days |
| Data access (produce/consume) | Kafka audit log (if enabled) | 90 days |

---

## 10. Observability & Operations

### Metrics

| Category | Metric | Target/Alert |
|----------|--------|--------------|
| **Produce** | `produce_latency_p99` | < 50 ms |
| **Produce** | `produce_throughput` (events/sec) | Track capacity |
| **Produce** | `produce_error_rate` | < 0.1% |
| **Consume** | `consumer_lag_max` (per partition) | < 10,000 |
| **Consume** | `consumer_lag_max` (per group) | < 100,000 |
| **Consume** | `consume_latency_p99` | < 500 ms |
| **Consume** | `rebalance_rate` | < 1/hour |
| **Broker** | `cpu_utilization` | < 70% |
| **Broker** | `disk_usage` | < 80% |
| **Broker** | `network_bytes_in/out` | Track capacity |
| **Broker** | `isr_shrink_rate` | = 0 |
| **Broker** | `under_replicated_partitions` | = 0 |
| **Broker** | `offline_partitions` | = 0 |
| **Tiered Storage** | `tiered_storage_offload_lag` | < 1 hour |
| **Tiered Storage** | `remote_fetch_latency_p99` | < 200 ms |
| **Schema Registry** | `schema_register_latency_p99` | < 20 ms |
| **Schema Registry** | `compatibility_check_failures` | Alert on any |
| **Offsets** | `offset_commit_latency_p99` | < 10 ms |
| **Offsets** | `offset_commit_throttles` | = 0 |
| **DLQ** | `dlq_size` (per topic) | < 1,000 |
| **DLQ** | `dlq_age_max` | < 1 hour |
| **Replay** | `replay_job_duration` | Track |
| **Replay** | `replay_throughput` (events/sec) | > 100K |
| **Cross-Region** | `mirror_maker_lag` | < 30 sec |
| **Cross-Region** | `mirror_maker_throughput` | Track |

### Logging
- **Format**: JSON with structured fields
- **Correlation IDs**: `traceId` (W3C traceparent), `eventId`, `consumerGroupId`
- **Levels**: ERROR (failures), WARN (retries, throttling), INFO (key lifecycle), DEBUG (verbose)
- **Sampling**: 100% ERROR/WARN; 10% INFO; 1% DEBUG
- **Destinations**: CloudWatch Logs (real-time), S3 (archive, partitioned by date/service)

**Log Entry Example**:
```json
{
  "timestamp": "2026-01-15T10:30:45.123Z",
  "level": "INFO",
  "service": "topic-manager",
  "traceId": "00-abc123def456-7890123456789012-01",
  "eventId": "evt-01HX7Z3K4J8N2P5Q6R7S8T9V0W",
  "topic": "order.created",
  "partition": 7,
  "offset": 123456789,
  "action": "topic_config_updated",
  "details": {"config": {"retention.ms": 604800000}, "requestedBy": "user-123"}
}
```

### Distributed Tracing
- **Propagation**: W3C TraceContext (`traceparent`, `tracestate`) via HTTP headers and Kafka message headers
- **Instrumentation**: 
  - Producer: Span on produce (start at serialize, end at ack)
  - Broker: Not instrumented (closed source); infer from client spans
  - Consumer: Span on consume (start at fetch, end at offset commit)
  - Control Plane: All API calls traced
- **Backend**: AWS X-Ray (native) + Jaeger (open source option)
- **Sampling**: 10% baseline; 100% for errors; adaptive for high-throughput

### Alerting

| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| **BrokerDown** | `kafka_server_brokerstate != 3` for > 1 min | P1 (Page) | Check MSK console; replace broker |
| **UnderReplicated** | `under_replicated_partitions > 0` for > 5 min | P1 (Page) | Check ISR; wait for catch-up; add broker |
| **OfflinePartitions** | `offline_partitions > 0` | P0 (Page) | Controller election; check ZooKeeper/KRaft |
| **ConsumerLagHigh** | `consumer_lag_max > 100,000` for > 10 min | P2 (Ticket) | Scale consumers; check processing errors |
| **DLQGrowing** | `dlq_size > 1,000` or `dlq_age_max > 1 hour` | P2 (Ticket) | Investigate root cause; retry/discard |
| **SchemaIncompatible** | `compatibility_check_failures > 0` | P2 (Ticket) | Block deploy; fix schema |
| **TieredStorageLag** | `tiered_storage_offload_lag > 1 hour` | P2 (Ticket) | Check S3 throughput; add broker |
| **MirrorMakerLag** | `mirror_maker_lag > 5 min` | P1 (Page) | Check network; scale MM2 tasks |
| **OffsetCommitThrottle** | `offset_commit_throttles > 0` | P2 (Ticket) | Increase DynamoDB RCU; batch commits |
| **DiskSpaceCritical** | `disk_usage > 90%` | P1 (Page) | Add brokers; increase tiered offload |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Consumer lag spike** | Check `consumer_lag_max`, processing errors, consumer count | 1. Scale consumer tasks 2. Check DLQ for errors 3. Pause produce if critical |
| **Broker offline** | MSK console, CloudWatch `kafka_server_brokerstate` | 1. Wait for auto-replace (MSK) 2. Verify ISR recovery 3. Check partition leadership |
| **Schema deploy blocked** | Registry returns 409 compatibility error | 1. Identify breaking change 2. Fix schema (add defaults, new optional fields) 3. Re-register |
| **Replay job stuck** | Step Functions execution history, worker logs | 1. Check worker health 2. Resume from checkpoint 3. Increase parallelism |
| **Cross-region lag** | MirrorMaker 2 metrics, network throughput | 1. Check DX/Transit Gateway health 2. Scale MM2 tasks 3. Enable compression |
| **DLQ explosion** | DLQ size alarm, EventBridge events | 1. Identify failing consumer 2. Fix bug 3. Bulk retry from DLQ 4. Alert on-call |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale | Alternatives Considered |
|----------|--------|-----------|-------------------------|
| **Event Broker** | Amazon MSK (Kafka) | Managed, tiered storage, exactly-once, enterprise ecosystem, KRaft | Self-managed Kafka (ops burden), Kinesis (no replay, 7-day limit), Pulsar (less AWS-native), EventBridge (no ordering, lower throughput) |
| **Schema Registry** | Custom on PostgreSQL | Full control over compatibility rules, audit trail, SQL queries, low write volume | Confluent Schema Registry (coupled to Confluent), Apicurio (extra component), Glue Schema Registry (limited compatibility modes) |
| **Offset Store** | DynamoDB | Serverless, scales to millions commits/sec, TTL, GSI for lag queries | Kafka `__consumer_offsets` (operational coupling, no lag queries), Cassandra (ops burden), Redis (no persistence) |
| **Idempotency** | Redis + Producer PID | Sub-ms deduplication, works with Kafka transactions | Database unique constraint (higher latency), in-memory only (not distributed) |
| **Replay Orchestration** | Step Functions | Visual, retry, parallel map, long-running (hours), integrates with ECS | Custom orchestrator (reinvent wheel), Airflow (batch-oriented, not event-driven), Temporal (extra cluster) |
| **Cross-Region** | MirrorMaker 2 | Native Kafka, exactly-once, topic mapping, active-active | MSK Replicator (preview, less control), Custom consumer-producer (reinvent), S3 batch sync (high latency) |
| **Control Plane Compute** | ECS Fargate | Serverless containers, no EC2 patching, fine-grained scaling, VPC native | Lambda (cold starts, 15-min limit, no gRPC streaming), EKS (node management), EC2 ASG (ops burden) |
| **Tiered Storage** | MSK → S3 Standard-IA → Glacier | Native, automatic, cost-effective, queryable via Athena | Custom tiering (complex), Kafka log compaction only (no cold storage), HDFS (not cloud-native) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **EventBridge as primary broker** | No per-partition ordering, 10 MB payload limit, no replay, higher cost at scale |
| **Kinesis Data Streams** | 7-day retention max, no exactly-once, shard splitting manual, no tiered storage |
| **Pulsar on EKS** | Operational complexity (BookKeeper), less AWS integration, smaller talent pool |
| **RabbitMQ / SQS** | No log retention/replay, no ordering guarantees at scale, different semantics |
| **Confluent Cloud** | Vendor lock-in, cost at scale, less control over infrastructure |
| **Custom schema registry on etcd** | No SQL for compatibility queries, no audit trail, operational burden |
| **Offsets in Kafka only** | No cross-group lag queries, no TTL cleanup, coupling to broker version |
| **Lambda for replay workers** | 15-min timeout, payload limits, cold starts, cost at high throughput |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Partition count ceiling** | Max parallelism = partition count; can't reduce partitions | Over-partition initially (24-100); use key salting for hot keys |
| **Replay from cold storage** | Hours for full replay of 1 PB | Parallel readers; S3 Express One Zone; selective key-range replay |
| **Schema evolution complexity** | Breaking changes require new topic version | Strict compatibility enforcement; migration tooling; deprecation policy |
| **Cross-region latency** | 50-100 ms RTT affects produce acks | Async replication for non-critical; sync only for financial |
| **Consumer group rebalances** | Brief unavailability during rebalance | Cooperative rebalancing; static membership; sticky assignor |
| **Exactly-once overhead** | 2-3x latency vs at-least-once | Use only for critical topics; idempotent consumers for rest |

### Future Improvements

| Improvement | Description | Effort |
|-------------|-------------|--------|
| **Schema-on-read for S3** | Athena/Trino tables over Parquet events for ad-hoc queries | Medium |
| **Event catalog/discovery** | Searchable UI for topics, schemas, owners, SLAs | Medium |
| **Automated partition rebalancing** | Cruise Control integration for continuous optimization | Low |
| **Consumer lag prediction** | ML-based forecast for capacity planning | High |
| **Policy-as-code for ACLs** | Terraform/OpenPolicyAgent for declarative authZ | Medium |
| **Cost attribution** | Per-topic/team cost breakdown (broker, storage, network) | Medium |
| **Chaos engineering integration** | Automated fault injection (broker kill, network partition) | Low |
| **WASM-based transforms** | Lightweight event filtering/enrichment at broker | High |

---

## Interview Summary

### Core Architectural Decisions
1. **Kafka (MSK) as the event backbone** — Provides durable, ordered, replayable log with exactly-once semantics and tiered storage. Chosen over Kinesis/EventBridge for ordering, retention, and replay requirements.
2. **Separate control plane from data plane** — Topic management, schema registry, group coordination, replay, and DLQ handling run as independent services (ECS Fargate), not on brokers. Enables independent scaling, deployment, and failure isolation.
3. **DynamoDB for consumer offsets** — Serverless, handles millions of commits/sec, supports lag queries via GSI, TTL for stale group cleanup. Avoids coupling to Kafka `__consumer_offsets` topic.
4. **PostgreSQL for schema registry** — Relational model fits schema versioning and compatibility checks; ACID guarantees for concurrent registration; SQL for audit queries.
5. **Step Functions for replay orchestration** — Handles long-running, parallel, checkpointed replay jobs with visual debugging and built-in retry. Avoids custom orchestrator.

### Biggest Technical Challenges
1. **Exactly-once end-to-end** — Requires coordination across producer (transactional ID), broker (idempotent writes, acks=all), and consumer (idempotent processing + atomic offset commit). Solved with Kafka transactions + DynamoDB conditional writes + Redis deduplication.
2. **Cross-region active-active with zero RPO** — MirrorMaker 2 provides exactly-once replication but adds operational complexity. Network latency (50-100 ms) affects synchronous produce paths. Mitigated by async replication for non-critical topics.
3. **Replay at scale (PB-level)** — Reading from S3 cold storage is slow. Solved by parallel Step Functions Map state (50 concurrent workers), S3 Express One Zone for recent cold data, and key-range filtering to limit scope.
4. **Schema evolution without downtime** — Backward/forward compatibility checks must be enforced at registration time. Custom registry on PostgreSQL provides full control over compatibility modes (BACKWARD, FORWARD, FULL, NONE) and audit trail.
5. **Consumer group rebalances at scale** — 4,800 partitions across 200 services. Cooperative rebalancing (Kafka 3.0+) + sticky assignor + static membership minimizes disruption.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Latency** | `acks=all`, `min.insync.replicas=2` | ~10-20 ms higher produce latency vs `acks=1` |
| **Exactly-once vs Throughput** | Transactional producers for critical topics | 2-3x CPU/latency; only 20% of topics use it |
| **Partition count vs Operational complexity** | 24-100 partitions/topic (over-provisioned) | More metadata, longer rebalances, more file handles |
| **Tiered storage vs Replay speed** | S3 Standard-IA for 90-day cold | Replay from cold takes hours vs minutes from hot |
| **Custom schema registry vs Confluent** | Full control, PostgreSQL backend | More development effort; no Confluent tooling integration |

### Potential Follow-up Questions
1. **How would you handle a "poison pill" event that crashes every consumer?**
   - DLQ with max retry (5), exponential backoff, alerting. Operator inspects, fixes consumer code, replays from DLQ. Circuit breaker on consumer side to pause consumption for that partition.

2. **How do you migrate a topic to a new schema with breaking changes?**
   - Create new topic version (e.g., `order.created.v2`), run dual-write for transition period, replay historical events to new topic with transformation, switch consumers, deprecate old topic.

3. **What if a consumer group falls behind permanently (processing slower than produce)?**
   - Alert on lag growth rate. Options: scale consumers, optimize processing, increase partitions, shed load (drop non-critical events), or accept higher latency.

4. **How do you ensure ordering for related events across different topics?**
   - Use same partition key (entity ID) across topics; consumer joins streams by key. Or use transactional outbox pattern: single topic with multiple event types, ordered by entity.

5. **How would you implement event sourcing on top of this platform?**
   - Use compacted topics for current state, regular topics for event log. Projectors consume and build read models. Snapshots stored in separate store (DynamoDB/S3). Replay from snapshot + events.

6. **What changes for a 10x scale increase (10M events/sec)?**
   - More partitions (100-500/topic), larger MSK cluster (100+ brokers), dedicated MirrorMaker clusters, S3 Express One Zone for tiered storage, separate control plane per domain, consider Kafka on EKS for control.

7. **How do you handle multi-tenancy with noisy neighbors?**
   - Per-tenant quotas (produce/consume RPS, MB/s, partition count), priority classes, separate topics per tenant, resource isolation via Kafka quotas and control plane rate limiting.

8. **What's the disaster recovery plan for schema registry corruption?**
   - RDS automated backups + point-in-time recovery (PITR). Cross-region read replica. Schema definitions also stored in Git (schema-as-code) for reconstruction.

---

*Document Version: 1.0*  
*Last Updated: 2026-01-15*  
*Author: System Design Designer Agent*