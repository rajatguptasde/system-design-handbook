# System Design: Design a Message Queue

## 1. Problem Understanding

### Problem Statement
Design a distributed message queue system that enables asynchronous communication between producers and consumers. The system must support high-throughput message ingestion, durable storage, ordered delivery within a key, consumer groups for parallel processing, and replay capability for debugging and recovery.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What is the expected message throughput? | 1M messages/second peak, 100K sustained |
| What message sizes are expected? | 1 KB average, 10 MB max (with chunking for larger) |
| Is strict global ordering required? | No — ordering only within a partition key (e.g., order_id, user_id) |
| How long must messages be retained? | 7 days default, configurable up to 30 days; compacted topics for changelog use cases |
| Must consumers be able to replay history? | Yes — new consumers or bug fixes require rewind to arbitrary offsets |
| What delivery guarantee is required? | At-least-once (exactly-once via idempotent consumers) |
| Is multi-tenancy required? | Yes — isolate topics, quotas, and access per tenant |
| What protocols must be supported? | Native binary protocol (Kafka-compatible), HTTP/REST, gRPC |

### Scope & Assumptions
**In Scope:**
- Core broker: partitioned log storage, replication, leader election
- Producer API: publish with partition key, ack levels, idempotent writes
- Consumer API: subscribe, poll, commit offsets, consumer groups, rebalancing
- Schema Registry: Avro/Protobuf schema evolution and validation
- Multi-tenancy: topic isolation, quotas, RBAC
- Observability: metrics, lag monitoring, alerting

**Out of Scope:**
- Stream processing (KSQL, Flink) — separate compute layer
- Cross-region replication (MirrorMaker) — separate tool
- Message transformation/routing (SMTs) — optional connector feature
- Priority queues or per-message TTL — not a log model

### Actors / User Roles
| Actor | Responsibilities |
|-------|------------------|
| **Producer** | Application services publishing events (orders, clicks, logs) |
| **Consumer** | Worker services processing events (billing, analytics, notifications) |
| **Admin/Operator** | Topic management, partition scaling, quota config, monitoring |
| **Schema Registry** | Validates and stores schemas; enforces compatibility rules |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Producers can publish messages to a named topic with an optional partition key | P0 |
| FR2 | Consumers can subscribe to topics and receive messages in partition order | P0 |
| FR3 | Consumer groups: partitions divided among members; each partition assigned to exactly one member | P0 |
| FR4 | At-least-once delivery: messages persisted until all consumer groups acknowledge | P0 |
| FR5 | Offset management: consumers commit position; rewind/replay supported | P0 |
| FR6 | Schema Registry: register, validate, evolve schemas (Avro/Protobuf) | P1 |
| FR7 | Dead Letter Queue (DLQ): messages exceeding max retries diverted for inspection | P1 |
| FR8 | Multi-tenant isolation: per-tenant quotas (throughput, storage, partitions) | P1 |
| FR9 | Topic operations: create, delete, alter partitions, config (retention, cleanup.policy) | P1 |
| FR10 | Exactly-once semantics: idempotent producers + transactional API | P2 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Throughput** | 1M msg/s produce, 2M msg/s consume (aggregate) |
| NFR2 | **Latency (p99)** | < 10 ms end-to-end (produce → consume) at p99 |
| NFR3 | **Availability** | 99.99% (multi-AZ deployment, ISR quorum) |
| NFR4 | **Durability** | No acknowledged message lost (acks=all, min.insync.replicas=2) |
| NFR5 | **Scalability** | Horizontal: add brokers, partitions; no downtime |
| NFR6 | **Retention** | Configurable: time (default 7d) or size (default 1 TB/partition) |
| NFR7 | **Ordering** | Strict per-partition; total order via single partition or key design |
| NFR8 | **Security** | TLS in transit, SASL/SCRAM auth, ACLs per topic/group |
| NFR9 | **Recoverability** | RTO < 5 min, RPO = 0 (synchronous replication) |

### Out of Scope
- Stream processing / SQL on streams
- Cross-cluster mirroring (separate tool)
- Per-message priority or delay scheduling
- WebSocket/SSE push to browsers (use separate gateway)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Peak produce rate | 1,000,000 msg/s | Black Friday / flash sale event |
| Sustained produce rate | 100,000 msg/s | Daily average |
| Peak consume rate | 2,000,000 msg/s | Fan-out: 1 event → 2 consumer groups avg |
| Message size (avg) | 1 KB | Typical event: order, click, log |
| Message size (max) | 10 MB | With chunking / reference to S3 |
| Topics | 10,000 | Multi-tenant: ~100 topics/tenant × 100 tenants |
| Partitions per topic | 100 (avg) | Scales with consumer parallelism |
| Total partitions | 1,000,000 | 10K topics × 100 partitions |

### Read / Write Ratio
- **Write-heavy**: Produce:Consume ≈ 1:2 (fan-out to multiple consumer groups)
- Each message read by ~2 consumer groups on average
- Internal replication traffic: 3× write (leader + 2 followers)

### Storage Estimation
| Calculation | Value |
|-------------|-------|
| Daily ingress (sustained) | 100K msg/s × 1 KB × 86,400 s = **8.64 TB/day** |
| Daily ingress (peak) | 1M msg/s × 1 KB × 86,400 s = **86.4 TB/day** |
| Retention (7 days, sustained) | 8.64 TB × 7 = **60.5 TB** |
| Retention (7 days, peak) | 86.4 TB × 7 = **605 TB** |
| Replication factor 3 | × 3 = **181 TB – 1.8 PB** |
| Index/offset overhead | ~10% = **18 – 180 TB** |
| **Total cluster storage (7-day retention)** | **200 TB – 2 PB** |

### Bandwidth Estimation
| Direction | Sustained | Peak |
|-----------|-----------|------|
| **Ingress (produce)** | 100 MB/s | 1 GB/s |
| **Egress (consume)** | 200 MB/s | 2 GB/s |
| **Replication (internal)** | 300 MB/s | 3 GB/s |
| **Cross-AZ replication** | 100 MB/s | 1 GB/s |

### Key Observations
1. **Partition count drives parallelism**: 1M partitions → max 1M concurrent consumers per group
2. **Sequential disk I/O is critical**: 1 GB/s sustained write needs NVMe or RAID-0 SSD
3. **Page cache is the real buffer**: 90%+ reads served from OS page cache; size RAM accordingly
4. **Retention is the cost driver**: 7-day retention at peak = 600 TB raw; tier to S3 for older data
5. **ZooKeeper/KRaft metadata**: 1M partitions → ~1 GB metadata; KRaft controller quorum (3–5 nodes) handles it

---

## 4. API Design

### API Endpoints

#### Producer API (Native Binary Protocol — Kafka-compatible)
| Operation | Endpoint | Description |
|-----------|----------|-------------|
| `Produce` | `POST /topics/{topic}/partitions/{partition}/records` | Append batch of records; returns offsets |
| `InitTransactions` | `POST /transactions` | Get transactional ID for exactly-once |
| `BeginTransaction` | `PUT /transactions/{txn_id}/begin` | Start transaction |
| `CommitTransaction` | `PUT /transactions/{txn_id}/commit` | Commit all partitions atomically |
| `AbortTransaction` | `PUT /transactions/{txn_id}/abort` | Abort transaction |
| `FetchMetadata` | `GET /metadata?topics={topics}` | Leader/partition map for client routing |

#### Consumer API
| Operation | Endpoint | Description |
|-----------|----------|-------------|
| `Fetch` | `POST /topics/{topic}/partitions/{partition}/fetch` | Pull records from offset; long-poll |
| `ListOffsets` | `POST /topics/{topic}/partitions/{partition}/offsets` | Get earliest/latest offset by timestamp |
| `CommitOffsets` | `POST /consumer-groups/{group}/offsets` | Commit processed offsets |
| `JoinGroup` | `POST /consumer-groups/{group}/members/{member}/join` | Join group, trigger rebalance |
| `Heartbeat` | `PUT /consumer-groups/{group}/members/{member}/heartbeat` | Keep membership alive |
| `LeaveGroup` | `DELETE /consumer-groups/{group}/members/{member}` | Leave group gracefully |

#### Admin API (HTTP/REST)
| Operation | Endpoint | Description |
|-----------|----------|-------------|
| `CreateTopic` | `POST /admin/topics` | Create topic with partitions, replication, config |
| `DeleteTopic` | `DELETE /admin/topics/{topic}` | Delete topic (async, marks for deletion) |
| `AlterTopic` | `PUT /admin/topics/{topic}` | Add partitions, update config (retention, cleanup.policy) |
| `DescribeTopic` | `GET /admin/topics/{topic}` | Get partition map, configs, leader/ISR |
| `CreateQuota` | `POST /admin/quotas` | Set produce/consume quota per tenant/client |
| `DescribeCluster` | `GET /admin/cluster` | Broker list, controller, cluster ID |

#### Schema Registry API
| Operation | Endpoint | Description |
|-----------|----------|-------------|
| `RegisterSchema` | `POST /subjects/{subject}/versions` | Register new schema; returns schema ID |
| `GetSchema` | `GET /schemas/ids/{id}` | Fetch schema by ID |
| `CheckCompatibility` | `POST /compatibility/subjects/{subject}/versions/{version}` | Validate compatibility (BACKWARD, FORWARD, FULL) |
| `GetSubjectConfig` | `GET /config/{subject}` | Get compatibility level, normalization rules |

### Request / Response Examples

#### Produce Request
```json
POST /topics/orders/partitions/3/records
Content-Type: application/vnd.kafka.v2+json
Authorization: Bearer <token>

{
  "records": [
    {
      "key": "order-12345",
      "value": {"order_id": "12345", "amount": 99.99, "currency": "USD", "items": [...]},
      "headers": [{"key": "source", "value": "checkout-service"}, {"key": "trace_id", "value": "abc-123"}],
      "timestamp": 1700000000000
    }
  ],
  "acks": "all",
  "timeout_ms": 5000
}
```

#### Produce Response
```json
{
  "offsets": [{"partition": 3, "base_offset": 10042, "log_append_time": 1700000000123}],
  "errors": []
}
```

#### Fetch Request (Consumer)
```json
POST /topics/orders/partitions/3/fetch
{
  "offset": 10042,
  "max_bytes": 1048576,
  "max_wait_ms": 500,
  "min_bytes": 1
}
```

#### Fetch Response
```json
{
  "records": [
    {"offset": 10042, "key": "order-12345", "value": {...}, "headers": [...], "timestamp": 1700000000123},
    {"offset": 10043, "key": "order-12346", "value": {...}, "headers": [...], "timestamp": 1700000000124}
  ],
  "high_watermark": 10050,
  "last_stable_offset": 10048
}
```

### Authentication / Authorization
- **Authentication**: mTLS (cert-based) or SASL/SCRAM-SHA-512
- **Authorization**: ACLs per resource (Topic, Group, Cluster, TransactionalId)
  - `ALLOW principal=User:producer-service operation=WRITE resource=Topic:orders`
  - `ALLOW principal=User:billing-worker operation=READ resource=Topic:orders`
  - `ALLOW principal=User:billing-worker operation=READ resource=Group:billing-consumers`
- **Tenant isolation**: Prefix topics with `tenant-{id}.`; enforce quotas via client-id prefix

### Pagination / Filtering
- **Fetch**: Continuation via offset; `max_bytes` limits batch size
- **ListOffsets**: By timestamp (earliest, latest, specific ms)
- **Admin ListTopics**: `?page_size=100&page_token=...`

### Idempotency
- **Producer**: Enable `enable.idempotence=true` → broker assigns PID + sequence number per partition; deduplicates on retry
- **Transactional**: `transactional.id` + `transaction.timeout.ms` → atomic multi-partition write
- **Consumer**: Idempotent processing via deduplication key (e.g., `message_id` stored in DB with unique constraint)

### Error Handling
| Error Code | HTTP | Retryable | Description |
|------------|------|-----------|-------------|
| `LEADER_NOT_AVAILABLE` | 503 | Yes | Partition leader election in progress |
| `NOT_ENOUGH_REPLICAS` | 503 | Yes | ISR below `min.insync.replicas` |
| `INVALID_REPLICATION_FACTOR` | 400 | No | RF > broker count |
| `TOPIC_AUTHORIZATION_FAILED` | 403 | No | ACL denies operation |
| `UNKNOWN_TOPIC_OR_PARTITION` | 404 | No | Topic deleted or partition invalid |
| `OFFSET_OUT_OF_RANGE` | 400 | No | Requested offset < earliest or > latest |
| `REBALANCE_IN_PROGRESS` | 503 | Yes | Consumer group rebalancing |
| `TRANSACTION_COORDINATOR_FENCED` | 409 | No | Newer transactional ID epoch |

---

## 5. Data Model & Database Design

### Core Entities

```mermaid
erDiagram
    TENANT ||--o{ TOPIC : owns
    TOPIC ||--o{ PARTITION : contains
    PARTITION ||--o{ SEGMENT : "stored as"
    PARTITION ||--o{ REPLICA : replicated
    PARTITION }|--|| LEADER : "one leader"
    REPLICA }|--|| BROKER : hosted
    CONSUMER_GROUP ||--o{ MEMBER : members
    MEMBER ||--o{ ASSIGNMENT : "assigned"
    ASSIGNMENT }|--|| PARTITION : consumes
    CONSUMER_GROUP ||--o{ OFFSET : tracks
    OFFSET }|--|| PARTITION : "per partition"
    TOPIC ||--o{ SCHEMA : "validated by"
    SCHEMA ||--o{ VERSION : evolves
```

### Database Selection
| Data | Store | Justification |
|------|-------|---------------|
| **Message Log (segments)** | Local disk (NVMe/SSD) + Tiered to S3 | Sequential append-only; zero-copy reads; tiered storage for cost |
| **Partition Metadata (leader, ISR, offsets)** | KRaft Controller Quorum (Raft log) | Strong consistency for leadership; no external ZooKeeper |
| **Consumer Offsets** | Internal `__consumer_offsets` topic (compacted) | Replicated, ordered, replayable; same durability as data |
| **Schema Registry** | PostgreSQL (or Aurora) | Relational: subject-version compatibility checks, ACID |
| **ACLs / Quotas / Tenant Config** | etcd / KRaft metadata | Low-latency reads, watch for config changes |
| **Metrics / Lag** | Prometheus + Thanos / VictoriaMetrics | Time-series optimized; long retention for trend analysis |

### Schema Design

#### Topic Metadata (KRaft / etcd)
```protobuf
message TopicMetadata {
  string topic_name = 1;
  int32 partition_count = 2;
  int16 replication_factor = 3;
  map<string, string> configs = 4;  // retention.ms, cleanup.policy, min.insync.replicas
  string tenant_id = 5;
  int64 created_at = 6;
  repeated PartitionMetadata partitions = 7;
}

message PartitionMetadata {
  int32 partition_id = 1;
  int32 leader_broker_id = 2;
  repeated int32 isr_broker_ids = 3;
  repeated int32 replica_broker_ids = 4;
  int64 leader_epoch = 5;
  int64 high_watermark = 6;
  int64 last_stable_offset = 7;
}
```

#### Consumer Offset (`__consumer_offsets` compacted topic)
```protobuf
// Key: group_id + topic + partition
// Value: committed_offset + metadata + commit_timestamp
message OffsetCommit {
  int64 offset = 1;
  string metadata = 2;      // client instance info
  int64 commit_timestamp = 3;
  int32 leader_epoch = 4;   // for fencing
}
```

#### Schema Registry (PostgreSQL)
```sql
CREATE TABLE subjects (
  id          BIGSERIAL PRIMARY KEY,
  name        VARCHAR(255) NOT NULL UNIQUE,  -- e.g., "tenant-1.orders-value"
  tenant_id   VARCHAR(64) NOT NULL,
  compatibility_level VARCHAR(16) NOT NULL DEFAULT 'BACKWARD', -- NONE, BACKWARD, FORWARD, FULL
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE schema_versions (
  id              BIGSERIAL PRIMARY KEY,
  subject_id      BIGINT NOT NULL REFERENCES subjects(id),
  version         INT NOT NULL,
  schema_type     VARCHAR(16) NOT NULL,  -- AVRO, PROTOBUF, JSON
  schema          TEXT NOT NULL,         -- canonical schema string
  fingerprint     CHAR(64) NOT NULL,     -- SHA-256 for dedup
  references      JSONB,                 -- referenced schema IDs
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (subject_id, version)
);

CREATE TABLE schema_references (
  schema_id     BIGINT NOT NULL REFERENCES schema_versions(id),
  ref_name      VARCHAR(255) NOT NULL,
  ref_subject   VARCHAR(255) NOT NULL,
  ref_version   INT NOT NULL,
  PRIMARY KEY (schema_id, ref_name)
);
```

### Indexing Strategy
| Table / Store | Index | Purpose |
|---------------|-------|---------|
| `subjects` | `(tenant_id, name)` | Tenant-scoped lookup |
| `schema_versions` | `(subject_id, version DESC)` | Latest version per subject |
| `schema_versions` | `(fingerprint)` | Deduplicate identical schemas |
| `__consumer_offsets` (compacted) | Key = `(group, topic, partition)` | Single latest offset per partition |
| Segment index (per partition) | Offset → file position (sparse, every 4 KB) | O(log n) offset lookup |

### Partitioning / Sharding
- **Topic → Partitions**: Hash(partition_key) % partition_count
  - Key = `order_id`, `user_id`, `device_id` for ordering guarantees
  - Null key → round-robin (sticky partitioner for batching)
- **Partition → Brokers**: Rack-aware replica placement (1 per AZ)
- **Consumer Group → Partitions**: Cooperative sticky assignor (minimize movement on rebalance)
- **KRaft Controller**: 3–5 nodes, quorum = majority; metadata partitioned by topic

### Data Lifecycle
| Policy | Mechanism | Trigger |
|--------|-----------|---------|
| **Time-based retention** | Delete segments older than `retention.ms` (default 7d) | Background log cleaner |
| **Size-based retention** | Delete oldest segments when partition > `retention.bytes` | Background log cleaner |
| **Log compaction** | Keep latest value per key; tombstones for deletes | `cleanup.policy=compact` (changelog topics) |
| **Tiered storage** | Move segments > `local.retention.ms` to S3 | `remote.storage.enable=true` |
| **Offset expiration** | Remove offsets uncommitted for `offsets.retention.minutes` (default 24h) | Offset manager |
| **Schema versioning** | Never delete; mark deprecated via compatibility config | Admin API |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Producers
        P1[Producer: Checkout Service]
        P2[Producer: Click Tracker]
        P3[Producer: Log Aggregator]
    end

    subgraph Consumers
        CG1[Consumer Group: Billing]
        CG2[Consumer Group: Analytics]
        CG3[Consumer Group: Notifications]
        CG4[Consumer Group: Fraud Detection]
    end

    subgraph MessageQueue[Message Queue Cluster]
        LB[Load Balancer / VIP]
        
        subgraph Brokers[Broker Nodes]
            B1[Broker 1\nLeader: P0, P2\nFollower: P1, P3]
            B2[Broker 2\nLeader: P1, P3\nFollower: P0, P2]
            B3[Broker 3\nLeader: P4\nFollower: P5]
            B4[Broker 4\nLeader: P5\nFollower: P4]
        end
        
        subgraph Storage[Partitioned Log Storage]
            P0[(Partition 0\nSegments + Index)]
            P1[(Partition 1\nSegments + Index)]
            P2[(Partition 2\nSegments + Index)]
            P3[(Partition 3\nSegments + Index)]
            P4[(Partition 4\nSegments + Index)]
            P5[(Partition 5\nSegments + Index)]
        end
        
        subgraph Coordination[Coordination Layer]
            KRaft[KRaft Controller Quorum\n(3-5 nodes)\nMetadata + Leader Election]
            SchemaReg[Schema Registry\n(Avro/Protobuf\nCompatibility Checks)]
            OffsetMgr[Offset Manager\n__consumer_offsets Topic]
        end
    end

    subgraph External
        S3[(S3 Tiered Storage\nCold Segments)]
        Prom[Prometheus +\nGrafana]
        Alert[AlertManager]
    end

    P1 -->|Produce| LB
    P2 -->|Produce| LB
    P3 -->|Produce| LB
    LB --> B1
    LB --> B2
    LB --> B3
    LB --> B4
    
    B1 <-->|Replicate| B2
    B1 <-->|Replicate| B3
    B2 <-->|Replicate| B4
    
    B1 --> P0
    B1 --> P2
    B2 --> P1
    B2 --> P3
    B3 --> P4
    B4 --> P5
    
    P0 -.->|Tiered| S3
    P1 -.->|Tiered| S3
    
    CG1 -->|Fetch + Commit| B1
    CG2 -->|Fetch + Commit| B2
    CG3 -->|Fetch + Commit| B3
    CG4 -->|Fetch + Commit| B4
    
    B1 <-->|Metadata| KRaft
    B2 <-->|Metadata| KRaft
    B3 <-->|Metadata| KRaft
    B4 <-->|Metadata| KRaft
    
    P1 -.->|Schema Check| SchemaReg
    CG1 -.->|Schema Fetch| SchemaReg
    
    CG1 -->|Commit Offset| OffsetMgr
    CG2 -->|Commit Offset| OffsetMgr
    
    B1 -->|Metrics| Prom
    B2 -->|Metrics| Prom
    B3 -->|Metrics| Prom
    B4 -->|Metrics| Prom
    Prom --> Alert
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph ClientVPC[Client VPC]
        P1[Producer: ECS Fargate\nCheckout Service]
        P2[Producer: Lambda\nClick Tracker]
        P3[Producer: EC2 ASG\nLog Aggregator]
    end

    subgraph AWS[AWS Managed Services]
        subgraph Network[Network Layer]
            Route53[Route 53\nPrivate Hosted Zone]
            NLB[Network Load Balancer\nCross-AZ, TLS Termination]
            VPCEndpoints[VPC Endpoints\nS3, MSK, Secrets Manager]
        end
        
        subgraph MSK[Amazon MSK (Kafka)]
            Broker1[Broker 1 (m7g.xlarge)\nAZ-a: Leader P0,P2]
            Broker2[Broker 2 (m7g.xlarge)\nAZ-b: Leader P1,P3]
            Broker3[Broker 3 (m7g.xlarge)\nAZ-c: Leader P4]
            Broker4[Broker 4 (m7g.xlarge)\nAZ-a: Leader P5]
            
            KRaftController[KRaft Controller Quorum\n3 Controllers (t3.medium)\nMetadata + Leader Election]
            
            TieredStorage[MSK Tiered Storage\n→ S3 Standard-IA\nRetention: 7d local, 90d S3]
        end
        
        subgraph Consumers[Consumer Workers]
            CG1[Consumer Group: Billing\nECS Fargate Service\nAuto-scale on lag]
            CG2[Consumer Group: Analytics\nEMR Serverless / Flink\nStream Processing]
            CG3[Consumer Group: Notifications\nLambda (Event Source Mapping)\nSQS DLQ]
            CG4[Consumer Group: Fraud\nEC2 ASG (GPU)\nReal-time Scoring]
        end
        
        subgraph SchemaRegistry[Schema Registry]
            SchemaReg[Schema Registry\nECS Fargate (3 tasks)\nAurora PostgreSQL Backend]
        end
        
        subgraph Observability[Observability]
            CloudWatch[CloudWatch Metrics\nMSK Built-in + Custom]
            XRay[AWS X-Ray\nDistributed Tracing]
            Prometheus[Prometheus (AMP)\nLong-term Metrics]
            Grafana[Grafana Workspace\nDashboards]
            AlertManager[AlertManager\nPagerDuty / SNS]
        end
        
        subgraph Security[Security & Auth]
            SecretsMgr[Secrets Manager\nSASL/SCRAM Credentials]
            IAM[IAM Policies\nTopic/Group ACLs via MSK ACLs]
            KMS[KMS\nEncryption at Rest + Transit]
            ACM[ACM\nTLS Certificates]
        end
    end

    subgraph External[External Integrations]
        EventBridge[EventBridge\nSchema Registry Events]
        StepFn[Step Functions\nDLQ Replay Workflow]
        S3Archive[S3 Glacier\nLong-term Audit Archive]
    end

    %% Connections
    P1 -->|Produce (TLS/SASL)| NLB
    P2 -->|Produce (TLS/SASL)| NLB
    P3 -->|Produce (TLS/SASL)| NLB
    
    NLB --> Broker1
    NLB --> Broker2
    NLB --> Broker3
    NLB --> Broker4
    
    Broker1 <-->|ISR Replication| Broker2
    Broker1 <-->|ISR Replication| Broker3
    Broker2 <-->|ISR Replication| Broker4
    
    Broker1 <-->|Metadata| KRaftController
    Broker2 <-->|Metadata| KRaftController
    Broker3 <-->|Metadata| KRaftController
    Broker4 <-->|Metadata| KRaftController
    
    Broker1 -->|Tiered| TieredStorage
    Broker2 -->|Tiered| TieredStorage
    Broker3 -->|Tiered| TieredStorage
    Broker4 -->|Tiered| TieredStorage
    
    CG1 -->|Fetch| NLB
    CG2 -->|Fetch| NLB
    CG3 -->|Event Source| NLB
    CG4 -->|Fetch| NLB
    
    P1 -.->|Schema Register| SchemaReg
    P2 -.->|Schema Register| SchemaReg
    CG1 -.->|Schema Fetch| SchemaReg
    CG2 -.->|Schema Fetch| SchemaReg
    
    CG3 -.->|Failed → DLQ| SQS[SQS DLQ]
    SQS -->|Replay| StepFn
    StepFn -->|Reproduce| NLB
    
    Broker1 -->|Metrics| CloudWatch
    Broker2 -->|Metrics| CloudWatch
    Broker3 -->|Metrics| CloudWatch
    Broker4 -->|Metrics| CloudWatch
    
    CloudWatch --> Prometheus
    Prometheus --> Grafana
    Grafana --> AlertManager
    AlertManager --> PagerDuty[PagerDuty]
    AlertManager --> SNS[SNS Topic]
    
    SchemaReg -->|Schema Changes| EventBridge
    EventBridge --> StepFn
    
    TieredStorage -.->|Archive| S3Archive
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **Producer Client** | Serialize, partition, batch, compress, retry with idempotence | Kafka Producer API (Java/Go/Python) |
| **Load Balancer / VIP** | Distribute produce/fetch across brokers; TLS termination | NLB (AWS) / HAProxy / Envoy |
| **Broker** | Accept produce, append to log, replicate, serve fetch, manage offsets | Custom (Kafka-compatible) / MSK |
| **Partition Leader** | Handle all reads/writes for partition; track HW/LEO | Broker role |
| **Follower Replica** | Fetch from leader; maintain ISR; eligible for election | Broker role |
| **KRaft Controller** | Cluster metadata, leader election, partition reassignment | Raft consensus (3–5 nodes) |
| **Schema Registry** | Store schemas, validate compatibility, serve schema IDs | Confluent Schema Registry / custom on Aurora |
| **Offset Manager** | Compacted `__consumer_offsets` topic; commit/fetch offsets | Internal topic |
| **Consumer Client** | Subscribe, poll, process, commit offsets, handle rebalance | Kafka Consumer API |
| **Consumer Group Coordinator** | Group membership, partition assignment, rebalance protocol | Broker (embedded) |
| **Tiered Storage** | Offload cold segments to S3; transparent fetch | MSK Tiered Storage / custom |
| **Dead Letter Queue** | Capture failed messages after max retries; alert + replay | SQS + Step Functions |
| **Observability** | Metrics, logs, traces, alerts | CloudWatch, X-Ray, Prometheus, Grafana |

### Communication Patterns
| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Producer → Broker | Async request/response (batch) | Kafka Binary Protocol (TCP) |
| Broker ↔ Follower | Async replication (fetch) | Kafka Binary Protocol |
| Broker ↔ Controller | Raft RPC (leader election, metadata) | KRaft Protocol |
| Consumer → Broker | Long-poll fetch (blocking) | Kafka Binary Protocol |
| Consumer ↔ Coordinator | Heartbeat, join, sync group | Kafka Binary Protocol |
| Client → Schema Registry | Sync REST (register, fetch) | HTTP/2 + gRPC |
| Admin → Cluster | Sync REST (topic ops, quotas) | HTTP/2 |
| Broker → Tiered Storage | Async upload (segment close) | S3 API |
| Broker → Monitoring | Push metrics (periodic) | Prometheus Pushgateway / CloudWatch |

### Request / Data Flow

#### Produce Flow (Happy Path)
```
1. Producer serializes message (Avro + Schema ID)
2. Producer partitions: hash(key) % partitions → target partition
3. Producer batches records (linger.ms, batch.size)
4. Producer sends ProduceRequest to partition leader (via LB)
5. Leader validates: topic exists, authz, schema compatibility
6. Leader appends to local log (page cache), assigns offset
7. Leader replicates to ISR followers (parallel fetch)
8. Followers append, send ACK
9. Leader waits for min.insync.replicas ACKs (acks=all)
10. Leader updates High Watermark (HW)
11. Leader responds with base_offset + log_append_time
12. Producer receives success; callback fires
```

#### Consume Flow (Happy Path)
```
1. Consumer joins group (JoinGroup → SyncGroup)
2. Coordinator assigns partitions (cooperative sticky assignor)
3. Consumer sends FetchRequest for assigned partitions (offset = committed + 1)
4. Broker reads from page cache (zero-copy sendfile)
5. Broker returns records up to max_bytes / max_wait_ms
6. Consumer processes batch (business logic)
7. Consumer commits offsets (CommitOffsetsRequest)
8. Coordinator appends to __consumer_offsets (compacted)
9. Coordinator responds success
10. Consumer loops to step 3
```

#### Rebalance Flow
```
1. Member joins/leaves/heartbeat timeout
2. Coordinator triggers PrepareRebalance
3. Members revoke partitions (commit offsets)
4. Coordinator computes new assignment (sticky)
5. Coordinator sends SyncGroup with new assignment
6. Members fetch from new partitions (may need to seek)
7. Processing resumes
```

### Technology Choices

| Layer | Choice | Rationale |
|-------|--------|-----------|
| **Message Log** | Partitioned append-only log (Kafka model) | Replay, ordering per key, horizontal scale, zero-copy reads |
| **Replication** | Leader + ISR followers (Raft-style) | Strong durability (acks=all), fast failover, no split-brain |
| **Coordination** | KRaft (built-in Raft) | No external ZooKeeper; simpler ops; metadata in same log |
| **Schema** | Avro + Schema Registry (PostgreSQL) | Evolution rules, wire-format efficiency, multi-language |
| **Consumer Offsets** | Compacted internal topic | Same durability as data; replayable; no separate store |
| **Tiered Storage** | S3 (Standard-IA → Glacier) | Cost: 10× cheaper than NVMe for cold data |
| **Compute (Producers/Consumers)** | ECS Fargate / Lambda / EC2 ASG | Serverless for burst; EC2 for steady high-throughput |
| **Orchestration (DLQ)** | Step Functions | Visual retry/replay workflow; human-in-the-loop |
| **Observability** | CloudWatch + X-Ray + AMP (Prometheus) | Native AWS integration; open standards |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Produce → Replicate → Consume → Commit

```mermaid
sequenceDiagram
    participant Prod as Producer
    participant LB as NLB
    participant Leader as Partition Leader
    participant Follower as ISR Follower
    participant Controller as KRaft Controller
    participant Consumer as Consumer
    participant OffsetMgr as Offset Manager

    Prod->>LB: ProduceRequest (batch, acks=all)
    LB->>Leader: Forward
    Leader->>Leader: Validate, assign offset, append to log
    Leader->>Follower: Replicate (FetchRequest)
    Follower->>Leader: ACK (offset)
    Leader->>Leader: Update HW (min ISR offset)
    Leader->>LB: ProduceResponse (base_offset)
    LB->>Prod: Success

    Consumer->>LB: FetchRequest (offset)
    LB->>Leader: Forward
    Leader->>Consumer: FetchResponse (records, HW)
    Consumer->>Consumer: Process batch (idempotent)
    Consumer->>LB: CommitOffsetsRequest
    LB->>OffsetMgr: Append to __consumer_offsets
    OffsetMgr->>Consumer: CommitResponse
```

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent produces to same partition** | Single leader serializes appends; total order by offset |
| **Concurrent consumes from same partition** | Impossible: one partition → one consumer per group |
| **Concurrent consumes across partitions** | Parallel: each consumer thread owns disjoint partitions |
| **Rebalance during processing** | Cooperative sticky assignor: only moving partitions revoke; others continue |
| **Producer retries** | Idempotent producer: PID + sequence number; broker deduplicates |
| **Transactional produce** | Two-phase commit: write to partitions + commit marker; consumer read_committed isolation |

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **Produce (acks=all)** | Linearizable (per partition) | Leader waits for ISR quorum; no acknowledged write lost |
| **Produce (acks=1)** | Eventual | Leader ACKs before followers; risk of loss on leader fail |
| **Consume (committed offset)** | Read-your-writes (per consumer) | Consumer only sees up to HW; own commits visible immediately |
| **Consume (read_uncommitted)** | Eventual | Sees records before HW; may read aborted transactions |
| **Consume (read_committed)** | Transactional | Skips aborted transactions; waits for commit markers |
| **Offset commit** | At-least-once | Commit after process → duplicate on crash; idempotent consumer required |
| **Schema registration** | Strong (PostgreSQL) | ACID; compatibility check before register |

### Caching Strategy

| Cache | Location | TTL / Invalidation | Purpose |
|-------|----------|-------------------|---------|
| **Page Cache (OS)** | Broker memory | Automatic (LRU) | 90%+ reads served without disk I/O |
| **Producer Metadata Cache** | Producer client | `metadata.max.age.ms` (5 min) | Topic→partition→leader mapping |
| **Schema Cache** | Producer/Consumer | LRU (1000 schemas) | Avoid Schema Registry round-trip |
| **Consumer Offset Cache** | Consumer client | Flush on commit / rebalance | Batch commits; reduce broker load |
| **KRaft Metadata Cache** | Broker | Watch-based invalidation | Partition→leader, topic configs |

### Asynchronous Processing

| Aspect | Design |
|--------|--------|
| **Queue Model** | Partitioned log (not destructive queue) — enables replay, multi-consumer |
| **Delivery Guarantee** | At-least-once (default); exactly-once via idempotent consumer + transactional produce |
| **Ordering** | Per-partition; key = `order_id` for order events, `user_id` for user events |
| **Consumer Groups** | Partitions divided among members; rebalance on join/leave/failure |
| **Retries** | Producer: exponential backoff + idempotence; Consumer: seek to committed offset |
| **Dead Letter Queue** | Max retries (5) → produce to `{topic}.DLQ` with error headers; Step Functions replay |
| **Backpressure** | Consumer lag metric → alert → auto-scale consumers; producer `max.block.ms` timeout |
| **Flow Control** | `fetch.max.bytes`, `max.poll.records`, `max.poll.interval.ms` |

### Failure Scenarios

| Failure | Detection | Recovery | Data Loss Risk |
|---------|-----------|----------|----------------|
| **Broker crash (leader)** | Controller: heartbeat timeout (6s) | Elect new leader from ISR; clients refresh metadata | None (acks=all, min.insync=2) |
| **Broker crash (follower)** | Leader: fetch timeout (replica.lag.time.max.ms) | Remove from ISR; continue with remaining ISR | None if ISR ≥ 2 |
| **Network partition** | Controller: quorum loss | Minority partition steps down; majority continues | None if majority survives |
| **Disk failure** | Broker: I/O error | Replace broker; rebuild replicas from ISR | None if RF=3, ISR=2 |
| **Consumer crash** | Coordinator: heartbeat timeout (3s) | Rebalance; new consumer seeks to committed offset | Duplicate processing (at-least-once) |
| **Slow consumer (lag)** | Lag metric > threshold | Alert → auto-scale consumers; backpressure producers | Messages expire if lag > retention |
| **Poison message** | Consumer: exception on process | Retry (exponential) → DLQ after max retries | Blocked partition if not DLQ'd |
| **Schema incompatibility** | Producer: Schema Registry 409 | Block deploy; fix schema or adjust compatibility | N/A (prevented at produce) |
| **Controller failure** | Raft: leader lease expiry | New controller elected; metadata continues | Brief metadata unavailability (~1s) |

### Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **Hot partition** | One partition >> others in bytes/sec; consumer lag | Increase partitions; better key distribution; split topic |
| **Small I/O (random reads)** | High iowait; fetch latency spikes | Increase page cache; tiered storage; larger fetch batches |
| **Controller overload** | Metadata requests queue; rebalance storms | Limit partition count; cooperative rebalance; static membership |
| **Schema Registry latency** | Produce latency p99 > 50ms | Client schema cache; read replicas for Registry DB |
| **Offset commit contention** | `__consumer_offsets` partition hot | Increase offset topic partitions (50+); batch commits |
| **Tiered storage fetch** | Cold read latency > 500ms | Prefetch; keep hot partitions local; S3 Express One Zone |
| **Rebalance storm** | Frequent rebalances; processing pauses | Static membership; increase `session.timeout.ms`; cooperative assignor |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Dimension | Scaling Mechanism | Limit |
|-----------|-------------------|-------|
| **Throughput (produce)** | Add partitions; add brokers; batch/compress | Partition count ~1M per cluster |
| **Throughput (consume)** | Add consumer group members (≤ partitions) | 1 consumer per partition |
| **Storage** | Add brokers; tiered storage to S3 | S3: virtually unlimited |
| **Topics/Tenants** | Metadata in KRaft; partition topics | 100K topics tested |
| **Consumer Groups** | Independent offset tracking | 10K+ groups |
| **Geo-distribution** | Separate clusters + MirrorMaker2 | Cross-region async |

### Load Balancing
- **Produce**: Client-side partitioner (sticky + adaptive) → direct to leader (metadata cache)
- **Fetch**: Consumer pulls from leader; no load balancer in data path
- **Metadata**: NLB distributes metadata requests to any broker (forward to controller)
- **Rebalance**: Cooperative sticky assignor minimizes partition movement

### Fault Tolerance
| Layer | Mechanism |
|-------|-----------|
| **Broker** | RF=3, min.insync.replicas=2; ISR-based failover; rack-aware placement |
| **Controller** | KRaft quorum (3/5); Raft leader lease; metadata replicated |
| **Consumer** | Offset commit + rebalance; static membership for zero-downtime rolling restart |
| **Network** | Multi-AZ deployment; VPC endpoints for S3/MSK; client retry with backoff |
| **Disk** | RAID-0 NVMe (performance) or replication (durability); disk health monitoring |
| **Schema Registry** | Multi-AZ Aurora (writer + 2 readers); client cache |

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 5 min | Auto-failover (ISR promotion); static membership avoids rebalance |
| **RPO (Recovery Point Objective)** | 0 (sync) | `acks=all`, `min.insync.replicas=2`; no acknowledged data lost |
| **Multi-AZ** | 3 AZs | Brokers spread 1:1:1; RF=3; ISR requires 2 AZs |
| **Backup** | Continuous | Tiered storage to S3 (cross-region replication optional) |
| **DR Region** | Pilot light | MirrorMaker2 → standby cluster; promote on failure |

### Performance Optimization
| Technique | Impact |
|-----------|--------|
| **Zero-copy (sendfile)** | Broker → network without user-space copy; 2-3× throughput |
| **Batching (producer)** | `linger.ms=5`, `batch.size=64KB`; 10× throughput vs single sends |
| **Compression** | `zstd` (default): 3-5× size reduction; CPU trade-off |
| **Page cache sizing** | 70% RAM for page cache; 90%+ read hit rate |
| **Fetch optimization** | `fetch.min.bytes=1`, `fetch.max.wait.ms=500`; reduce round-trips |
| **Consumer parallelism** | Match partitions; `max.poll.records=500`; process in thread pool |
| **Tiered storage** | Cold data on S3; local SSD for hot 10-20% |
| **KRaft metadata** | In-memory metadata cache; watch-based updates |

---

## 9. Security & Data Protection

### Authentication
- **mTLS**: Client certs issued by private CA (ACM Private CA); mutual verification
- **SASL/SCRAM-SHA-512**: Username/password in Secrets Manager; rotated every 90 days
- **IAM Authentication (MSK)**: IAM roles for EC2/ECS/Lambda; no secrets in code

### Authorization
- **ACLs (Kafka-native)**: Resource-pattern based (Topic, Group, Cluster, TransactionalId)
  ```properties
  # Example ACLs
  User:producer-service  ALLOW  WRITE  TOPIC  tenant-1.orders
  User:billing-worker    ALLOW  READ   TOPIC  tenant-1.orders
  User:billing-worker    ALLOW  READ   GROUP  billing-consumers
  User:admin             ALLOW  ALL    CLUSTER
  ```
- **RBAC (Confluent/Enterprise)**: Role bindings (Developer, Operator, Admin) per scope

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.3 (all client-broker, broker-broker, broker-controller) |
| **At Rest** | AES-256 via KMS (MSK managed) or LUKS (self-managed) |
| **Tiered Storage** | S3 SSE-KMS (bucket key) |
| **Schema Registry DB** | Aurora encryption at rest (KMS) |
| **Offsets Topic** | Same as data (replicated log) |

### PII / Sensitive Data
- **Data Minimization**: Producers strip PII before publish; use tokenization
- **Field-Level Encryption**: Schema Registry supports `ENCRYPT` transform for sensitive fields
- **Retention**: PII topics → shorter retention (24h) + compacted cleanup
- **Access**: Separate consumer groups with restricted ACLs; audit log all access

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **Producer DoS** | Quotas: `produce.bytes.rate`, `request.rate` per client-id/tenant |
| **Consumer Lag DoS** | Quotas: `fetch.bytes.rate`; lag alerts → throttle producers |
| **Topic Explosion** | Admin API rate limit; topic creation requires approval |
| **Large Messages** | `message.max.bytes=10MB`; reject oversized; chunking for larger |
| **Unauthorized Access** | mTLS + ACL default deny; audit all authz decisions |

### Audit Logging
- **Controller Audit**: All metadata changes (topic create/delete, config alter, ACL changes)
- **Produce/Consume Audit**: Sampled (1%) or full for sensitive topics → CloudWatch Logs / S3
- **Schema Changes**: Every registration, compatibility change, deprecation
- **Offset Commits**: For financial topics, log every commit with consumer identity

---

## 10. Observability & Operations

### Metrics

#### Cluster Health
| Metric | Source | Alert Threshold |
|--------|--------|-----------------|
| `ActiveControllerCount` | KRaft | != 1 |
| `OfflinePartitionsCount` | Controller | > 0 for > 1 min |
| `UnderReplicatedPartitions` | Controller | > 0 for > 5 min |
| `LeaderElectionRate` | Controller | > 10/min (flapping) |
| `BrokerCount` | Controller | < expected |

#### Throughput & Latency
| Metric | Source | Alert Threshold |
|--------|--------|-----------------|
| `MessagesInPerSec` | Broker | Drop > 50% from baseline |
| `BytesInPerSec` / `BytesOutPerSec` | Broker | Sustained > 80% NIC |
| `ProduceLatencyMs` (p50/p99) | Broker | p99 > 50ms |
| `FetchLatencyMs` (p50/p99) | Broker | p99 > 100ms |
| `RequestQueueTimeMs` | Broker | > 10ms (backpressure) |

#### Consumer Lag (Critical)
| Metric | Source | Alert Threshold |
|--------|--------|-----------------|
| `ConsumerLag` (per partition) | Consumer / Exporter | > 100K messages or > 5 min |
| `MaxLag` (per group) | Consumer / Exporter | > 1M messages |
| `FetchRate` | Consumer | < 100 msg/s (stalled) |
| `CommitLatencyMs` | Consumer | p99 > 500ms |

#### Storage
| Metric | Source | Alert Threshold |
|--------|--------|-----------------|
| `LogDirUsagePercent` | Broker | > 80% |
| `TieredStorageOffloadLag` | Broker | > 1 hour behind |
| `SegmentCount` | Broker | Sudden spike (compaction issue) |

### Logging
- **Structured JSON**: All logs include `trace_id`, `span_id`, `cluster_id`, `broker_id`
- **Levels**: ERROR (failures), WARN (retries, throttling), INFO (lifecycle), DEBUG (troubleshooting)
- **Key Log Events**:
  - Leader election (partition, old/new leader, epoch)
  - ISR changes (partition, added/removed, reason)
  - Rebalance (group, generation, member, assignment)
  - Quota throttling (client, quota type, duration)
  - Schema Registry: registration, compatibility check result

### Distributed Tracing
- **Propagation**: W3C TraceContext headers in Kafka records (`traceparent`, `tracestate`)
- **Instrumentation**:
  - Producer: span per `send()` batch (attributes: topic, partition, key, batch_size)
  - Broker: span per request (produce, fetch, metadata) — via OpenTelemetry collector sidecar
  - Consumer: span per `poll()` batch (attributes: topic, partition, offset_range, lag)
- **Backend**: AWS X-Ray / Jaeger / Tempo (Grafana)
- **Sampling**: 10% baseline; 100% for errors; tail-based for high-latency

### Alerting
| Alert | Severity | Runbook |
|-------|----------|---------|
| `OfflinePartitions > 0` | P1 (Critical) | Check broker health; restart follower; verify ISR |
| `UnderReplicatedPartitions > 0 for 5m` | P1 | Check disk/network on lagging broker; add broker if needed |
| `ConsumerLag > 100K for 10m` | P2 | Scale consumer; check processing errors; check backpressure |
| `LogDirUsage > 80%` | P2 | Add brokers; increase tiered storage offload; delete old topics |
| `ControllerElectionRate > 10/min` | P2 | Check network between controllers; verify quorum |
| `SchemaRegistryErrors > 0` | P2 | Check compatibility failures; review schema changes |
| `DLQSize > 1000` | P3 | Investigate poison messages; fix consumer; replay via Step Functions |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Broker down** | CloudWatch: `BrokerCount` drop; NLB health check fail | 1. Replace instance (ASG) 2. Wait for replica rebuild 3. Verify ISR restored |
| **Partition offline** | `OfflinePartitionsCount > 0` | 1. Check controller logs 2. Force leader election if stuck 3. Verify replica sync |
| **Consumer lag spike** | `ConsumerLag` metric; consumer logs | 1. Check consumer errors 2. Scale consumer group 3. Pause produce if critical |
| **Disk full** | `LogDirUsage > 90%` | 1. Enable tiered storage offload 2. Delete expired topics 3. Add broker + rebalance |
| **Schema incompatibility** | Schema Registry 409 errors | 1. Block deploy 2. Fix schema (backward compat) 3. Re-register |
| **Poison message loop** | DLQ growth; consumer crash logs | 1. Pause consumer 2. Inspect DLQ 3. Fix bug 4. Replay via Step Functions |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale | Alternatives Considered |
|----------|--------|-----------|------------------------|
| **Log vs Queue** | Partitioned log (Kafka model) | Replay, multi-consumer, ordering per key, audit trail | RabbitMQ (smart broker), SQS (managed queue) — no replay, no ordering |
| **Coordination** | KRaft (built-in Raft) | No ZooKeeper; simpler ops; metadata in same log | ZooKeeper (legacy), etcd (external) — extra cluster |
| **Replication** | Leader + ISR (sync quorum) | Strong durability (acks=all); fast failover from ISR | Async replication (lower latency, risk loss), Chain replication (complex) |
| **Consumer Offsets** | Compacted internal topic | Same durability as data; no separate store; replayable | ZooKeeper/etcd (separate system), Redis (not durable) |
| **Schema Format** | Avro + Schema Registry | Compact binary; evolution rules; multi-language | Protobuf (similar), JSON Schema (verbose), raw bytes (no validation) |
| **Tiered Storage** | S3 (Standard-IA → Glacier) | 10× cost savings for cold data; transparent fetch | Local only (expensive), HDFS (operational burden) |
| **Partition Assignment** | Cooperative Sticky Assignor | Minimize rebalance disruption; incremental | Range (legacy), RoundRobin (legacy), Sticky (non-cooperative) |
| **Delivery Guarantee** | At-least-once + idempotent consumer | Practical; exactly-once via app-level dedupe | Exactly-once broker (complex, limited), At-most-once (data loss) |
| **Multi-tenancy** | Topic prefix + quotas + ACLs | Logical isolation; shared cluster economics | Separate clusters (costly), Namespace (Pulsar model) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **RabbitMQ** | No replay; per-message state doesn't scale to 1M msg/s; clustering complex |
| **Amazon SQS** | No ordering beyond FIFO group; no replay; 256 KB max message; higher latency |
| **Pulsar** | BookKeeper adds latency; tiered storage built-in but more complex; smaller ecosystem |
| **Redis Streams** | Not durable by default; memory-bound; no native replay to arbitrary offset |
| **Custom Queue (DB-backed)** | Random I/O kills throughput; no zero-copy; partitioning/rebalancing manual |
| **ZooKeeper for Coordination** | Operational burden; split-brain risk; KRaft is native replacement |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Partition count ceiling** | ~1M partitions/cluster (metadata, controller load) | Split clusters by tenant/domain; hierarchical topics |
| **No global ordering** | Cross-partition order not guaranteed | Single partition for strict order; or application-level sequencing |
| **Head-of-line blocking** | Slow message blocks partition | Small messages; idempotent skip; DLQ after retries |
| **Rebalance pause** | All consumers in group pause during rebalance | Cooperative assignor; static membership; increase session.timeout |
| **Cold read latency** | Tiered storage fetch ~100-500ms | Prefetch; keep hot data local; S3 Express One Zone |
| **Schema Registry single-writer** | Aurora writer bottleneck at high schema churn | Cache aggressively; batch registrations; read replicas for fetch |

### Future Improvements

| Improvement | Description | Effort |
|-------------|-------------|--------|
| **KIP-405: Tiered Storage for Compacted Topics** | Extend tiering to compacted logs (changelogs) | Medium |
| **KIP-500/590: KRaft Stabilization** | Remove ZooKeeper entirely; production-ready | Done (Kafka 3.3+) |
| **KIP-736: Share Groups** | Multiple consumers share partition (work queue mode) | Medium |
| **KIP-848: Consumer Group Rebalance Protocol v2** | Faster, less disruptive rebalances | Medium |
| **Geo-replication (MirrorMaker2)** | Active-active cross-region | High |
| **Tiered Storage to S3 Express One Zone** | Sub-10ms cold reads | Low |
| **WASM-based Transforms** | In-broker filtering/enrichment (Redpanda style) | High |
| **Raft-based Quorum for Produce** | Replace ISR with Raft quorum (KIP-692) | High |

---

## Interview Summary

### Core Architectural Decisions
1. **Partitioned Log over Queue**: Chose Kafka-style log for replay, multi-consumer fan-out, and per-key ordering — essential for event-driven architectures.
2. **KRaft for Coordination**: Eliminated ZooKeeper; metadata and leader election in Raft log on controller quorum — simpler operations, no split-brain.
3. **ISR-based Replication with `acks=all`**: Strong durability (RPO=0) with fast failover from in-sync replicas — balances latency and safety.
4. **Consumer Offsets in Compacted Topic**: Same durability as data; no separate store; enables replay and exactly-once via transactional offset commit.
5. **Tiered Storage to S3**: 10× cost reduction for cold data; transparent to consumers; enables 7-day hot + 90-day warm retention.

### Biggest Technical Challenges
1. **Hot Partitions**: Skewed keys (e.g., celebrity user, popular product) concentrate load. Solution: better key design, partition splitting, or separate topic.
2. **Rebalance Storms**: Frequent consumer joins/leaves cause processing pauses. Solution: cooperative sticky assignor, static membership, longer session timeouts.
3. **Cold Read Latency**: Tiered storage fetches from S3 add 100-500ms. Solution: prefetch, keep hot partitions local, S3 Express One Zone.
4. **Schema Evolution Safety**: Breaking changes block producers. Solution: enforced compatibility (BACKWARD default), CI/CD schema checks, canary deployments.
5. **Exactly-Once Semantics**: Requires idempotent producers + transactional API + idempotent consumers — end-to-end discipline, not a broker checkbox.

### Key Trade-offs
| Trade-off | Chose | Sacrificed |
|-----------|-------|------------|
| **Durability vs Latency** | `acks=all` (sync replication) | ~2-5ms extra produce latency |
| **Replay vs Storage Cost** | 7-day retention + tiered storage | Higher storage cost vs queue (delete-on-consume) |
| **Ordering vs Parallelism** | Per-partition ordering | No global order; partition count limits consumer parallelism |
| **Operational Simplicity vs Features** | KRaft (no ZooKeeper) | Lost some ZooKeeper features (ephemeral nodes, watches) — not needed |
| **Multi-tenancy Isolation** | Shared cluster + quotas/ACLs | Noisy neighbor risk; mitigated by quotas and monitoring |

### Potential Follow-up Questions
1. **How would you handle a topic with 100M messages/day and strict ordering per user?**
   - Partition by `user_id`; ensure partition count > peak concurrent users; monitor hot partitions.

2. **What happens if a consumer crashes mid-batch?**
   - At-least-once: uncommitted offsets lost → rebalance → new consumer seeks to last committed offset → reprocesses batch. Idempotent consumer prevents duplicate effects.

3. **How do you achieve exactly-once end-to-end?**
   - Idempotent producer (PID + sequence) + transactional produce (multi-partition atomic) + consumer reads `read_committed` + consumer deduplicates via message ID in DB transaction.

4. **How would you migrate from ZooKeeper to KRaft?**
   - Rolling upgrade: enable KRaft in ZooKeeper mode → migrate metadata → switch to KRaft mode → decommission ZooKeeper. Zero downtime.

5. **How do you handle schema evolution for a critical topic?**
   - BACKWARD compatibility (default): new schema reads old data. Add optional fields only. Never delete/rename fields. CI gate: `schema-registry-cli` compatibility check.

6. **What metrics would you alert on for a production cluster?**
   - `OfflinePartitionsCount > 0`, `UnderReplicatedPartitions > 0`, `ConsumerLag > threshold`, `LogDirUsage > 80%`, `ControllerElectionRate > 10/min`, `DLQSize > 0`.

7. **How would you design the DLQ replay workflow?**
   - Step Functions: read DLQ → filter by error type → fix payload (Lambda) → reproduce to original topic → delete from DLQ. Manual approval for data-corruption cases.

8. **How does tiered storage work and what are the trade-offs?**
   - Segments older than `local.retention.ms` uploaded to S3. Fetch: broker checks local → if missing, fetches from S3 (cached locally). Trade-off: cold read latency vs 10× cost savings.

---

*Document Version: 1.0*  
*Generated: 2026-12-06*  
*Template: Generic_format.md v1.0*  
*Sources: grokking-system-design (patterns/message-queues.md, deep-dives/kafka-distributed-messaging.md, cheat-sheets/kafka-vs-rabbitmq-vs-sqs.md, cheat-sheets/kafka-vs-kinesis-vs-pubsub.md, questions/design-distributed-message-queue.md), awesome-system-design (fundamentals/queues-and-kafka.md, case-studies/distributed-message-queue.md, patterns/long-running-tasks.md), system-design-explainer/docs/NOTES.md, system-design-primer/README.md*