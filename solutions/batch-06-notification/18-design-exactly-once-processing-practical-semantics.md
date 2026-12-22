# System Design: Exactly-Once Processing (Practical Semantics)

## 1. Problem Understanding

### Problem Statement
Design a system that guarantees **exactly-once processing semantics** for event-driven workloads. The system must ensure that every event is processed **exactly once** end-to-end — from producer through message broker, consumer processing, and downstream side effects (database writes, external API calls) — despite network failures, retries, crashes, and rebalances.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What is the event volume? | 100K–1M events/sec sustained; 5M peak |
| What are the event sizes? | 1–10 KB typical; up to 1 MB max |
| What downstream systems are involved? | PostgreSQL (transactional), DynamoDB (high-throughput), external payment APIs, search indexes |
| What latency budget? | End-to-end p99 < 500 ms; processing p99 < 100 ms |
| What is the deduplication window? | 7 days (aligned with Kafka retention) |
| Is ordering required? | Per-key ordering (e.g., per `order_id`, `user_id`) |
| What failure modes must be handled? | Producer retries, broker failures, consumer crashes, rebalances, downstream API timeouts, network partitions |
| Can we use transactional outbox? | Yes — for database-backed services |
| What exactly-once scope? | **Effective exactly-once**: at-least-once delivery + idempotent processing + transactional state commits |

### Scope & Assumptions
- **In scope**: Producer idempotency, broker transactions, consumer deduplication, transactional outbox, checkpointing, exactly-once sinks
- **Out of scope**: Exactly-once for non-transactional external systems (email, SMS) — these use idempotency keys + best-effort
- **Assumptions**: 
  - Kafka (or MSK) as the message backbone
  - Consumers are stateful stream processors (Flink-style) or stateless workers with external state
  - 7-day event retention for deduplication window
  - Clock skew < 100 ms (NTP-synced)

### Actors / User Roles
| Actor | Responsibility |
|-------|----------------|
| **Event Producer** | Services emitting business events (orders, payments, inventory) |
| **Stream Processor** | Consumes, transforms, aggregates, enriches events |
| **Sink Connector** | Writes to databases, calls external APIs, updates search indexes |
| **Platform Operator** | Monitors lag, configures topics, manages schemas |
| **Downstream Consumer** | Reads processed results from read models |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Producer sends events with exactly-once semantics (no duplicates in broker) | P0 |
| FR2 | Consumer processes each event exactly once (no duplicate side effects) | P0 |
| FR3 | Transactional produce: multiple partitions written atomically | P0 |
| FR4 | Consumer offset committed atomically with processing output | P0 |
| FR5 | Deduplication window of 7 days for consumer-side idempotency | P1 |
| FR6 | Per-key ordering preserved (partition key = business key) | P0 |
| FR7 | Schema evolution with backward/forward compatibility | P1 |
| FR8 | Dead letter queue for poison pills after max retries | P1 |
| FR9 | Exactly-once sink connectors for PostgreSQL, DynamoDB, OpenSearch | P0 |
| FR10 | Checkpointing / savepoints for stateful stream processors | P0 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Availability** | 99.99% (multi-AZ brokers, ISR ≥ 2) |
| NFR2 | **End-to-end latency (p99)** | < 500 ms (produce → process → sink commit) |
| NFR3 | **Processing latency (p99)** | < 100 ms (consumer processing only) |
| NFR4 | **Throughput** | 1M events/sec sustained, 5M peak |
| NFR5 | **Durability** | Zero data loss (acks=all, min.insync.replicas=2) |
| NFR6 | **Consistency** | Effective exactly-once; read-your-writes for producer |
| NFR7 | **Scalability** | Horizontal scaling via partition count; add consumers up to partition count |
| NFR8 | **Operability** | Consumer lag alerting; schema registry; offset reset capability |

### Out of Scope
- Exactly-once for non-idempotent external APIs without idempotency key support (email, SMS, push)
- Cross-region active-active exactly-once (requires global transaction coordinator)
- Exactly-once for batch/ETL workloads (different patterns)
- Custom consensus protocols (rely on Kafka/Kinesis/Step Functions)

---

## 3. Capacity Estimation

### Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Peak events/sec** | 5,000,000 | Black Friday / flash sale |
| **Average events/sec** | 1,000,000 | Daily steady state |
| **Daily events** | 86.4 billion | 1M × 86,400 sec |
| **Event size (avg)** | 2 KB | JSON with metadata |
| **Event size (p99)** | 10 KB | Large payloads (order details) |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| **Write (produce)** | 100% | All events are writes to broker |
| **Read (consume)** | 100% | Every event consumed by ≥1 consumer group |
| **Reprocess (replay)** | ~5% | Rebuilds, bug fixes, new projections |

### Storage Estimation
| Component | Calculation | Result |
|-----------|-------------|--------|
| **Kafka raw storage (7 days)** | 1M eps × 2 KB × 86,400 × 7 × 3 (replication) | ~3.6 PB |
| **Kafka compressed (snappy, 3:1)** | 3.6 PB / 3 | ~1.2 PB |
| **Deduplication state (Redis)** | 1M eps × 86,400 × 7 × 100 bytes/key | ~600 GB |
| **Deduplication state (RocksDB)** | 1M eps × 86,400 × 7 × 50 bytes/key | ~300 GB |
| **Consumer offsets** | 10K partitions × 100 consumer groups × 1 KB | ~1 GB |
| **Transactional outbox (PostgreSQL)** | 100K txn/sec × 86,400 × 7 × 500 bytes | ~300 GB |
| **Checkpoint state (S3)** | 10 TB per checkpoint × 24 checkpoints/day | ~240 TB/day |

### Bandwidth Estimation
| Direction | Calculation | Result |
|-----------|-------------|--------|
| **Ingress (producer → broker)** | 1M eps × 2 KB × 3 (replication) | 6 GB/s (48 Gbps) |
| **Egress (broker → consumer)** | 1M eps × 2 KB × 2 (consumer groups) | 4 GB/s (32 Gbps) |
| **Cross-AZ replication** | 1M eps × 2 KB × 2 (follower fetch) | 4 GB/s (32 Gbps) |

### Key Observations
1. **Partition count drives parallelism**: Need ≥ 1,000 partitions for 1M eps (1K eps/partition target)
2. **Deduplication state is the largest memory footprint**: 600 GB in Redis for 7-day window at 1M eps
3. **Checkpoint I/O is significant**: 240 TB/day to S3 for Flink-style checkpoints
4. **Compression is mandatory**: Snappy/ZSTD reduces storage 3× and network 2×
5. **Exactly-once adds ~15-20% latency overhead**: Transaction coordination, deduplication lookups

---

## 4. API Design

### Core APIs

#### 4.1 Producer API
```http
POST /v1/topics/{topic}/events
Idempotency-Key: <uuid-v4>          # Required for exactly-once
Content-Type: application/json
Authorization: Bearer <token>

{
  "key": "order-12345",              # Partition key (business key)
  "value": {                         # Event payload
    "eventType": "OrderCreated",
    "timestamp": "2026-01-15T10:30:00Z",
    "payload": { "orderId": "12345", "amount": 99.99, "currency": "USD" }
  },
  "headers": {                       # Optional metadata
    "correlationId": "corr-abc",
    "schemaVersion": "2"
  }
}
```

**Response (202 Accepted):**
```json
{
  "eventId": "evt-01HX7Z3K9JQ8V2N4",
  "partition": 42,
  "offset": 15847293,
  "timestamp": "2026-01-15T10:30:00.123Z"
}
```

**Error Codes:**
| Code | Meaning | Retryable |
|------|---------|-----------|
| 400 | Invalid schema / missing idempotency key | No |
| 409 | Duplicate idempotency key (different payload) | No |
| 429 | Rate limited / quota exceeded | Yes (backoff) |
| 503 | Broker unavailable / ISR insufficient | Yes (backoff) |

#### 4.2 Transactional Produce API
```http
POST /v1/transactions
Content-Type: application/json
Authorization: Bearer <token>

{
  "transactionalId": "txn-order-service-001",
  "operations": [
    { "topic": "orders", "key": "order-12345", "value": {...} },
    { "topic": "inventory", "key": "item-67890", "value": {...} },
    { "topic": "payments", "key": "payment-11111", "value": {...} }
  ]
}
```

**Response (200 OK):**
```json
{
  "transactionId": "txn-01HX7Z3K9JQ8V2N4",
  "status": "COMMITTED",
  "results": [
    { "topic": "orders", "partition": 42, "offset": 15847293 },
    { "topic": "inventory", "partition": 17, "offset": 892341 },
    { "topic": "payments", "partition": 3, "offset": 44521 }
  ]
}
```

#### 4.3 Consumer API (Pull-based)
```http
POST /v1/consumer-groups/{groupId}/fetch
Content-Type: application/json
Authorization: Bearer <token>

{
  "partitions": [
    { "topic": "orders", "partition": 42, "offset": 15847294, "maxBytes": 1048576 }
  ],
  "maxWaitMs": 500,
  "isolationLevel": "read_committed"  # Exactly-once: skip aborted transactions
}
```

**Response (200 OK):**
```json
{
  "records": [
    {
      "topic": "orders",
      "partition": 42,
      "offset": 15847294,
      "key": "order-12345",
      "value": { "eventType": "OrderCreated", ... },
      "headers": { "transactionalId": "txn-order-service-001", ... },
      "timestamp": "2026-01-15T10:30:00.123Z"
    }
  ],
  "nextOffset": 15847295
}
```

#### 4.4 Commit Offsets API (Transactional)
```http
POST /v1/consumer-groups/{groupId}/commit
Content-Type: application/json
Authorization: Bearer <token>

{
  "offsets": [
    { "topic": "orders", "partition": 42, "offset": 15847295 }
  ],
  "transactionalId": "txn-consumer-001"  # Commit offsets in same transaction as sink writes
}
```

#### 4.5 Idempotent Consumer Registration
```http
PUT /v1/consumer-groups/{groupId}/deduplication
Content-Type: application/json
Authorization: Bearer <token>

{
  "strategy": "event_id",           # or "business_key", "composite"
  "windowDays": 7,
  "store": "redis",                 # or "rocksdb", "dynamodb"
  "keyPrefix": "dedup:orders:"
}
```

### Authentication / Authorization
- **Authentication**: mTLS for service-to-service; OAuth2/JWT for external producers
- **Authorization**: RBAC on topics (produce/consume/manage); ACLs per principal
- **Audit**: All produce/consume/commit operations logged to CloudTrail / audit log

### Idempotency
- **Producer**: Client-generated `Idempotency-Key` (UUID v4) per logical event; broker deduplicates per `transactionalId` + partition + sequence number
- **Consumer**: Deduplication via event ID (Kafka record metadata) or business key; stored in Redis/RocksDB with TTL = deduplication window
- **Sink**: Transactional outbox pattern (database) or idempotency keys (external APIs)

---

## 5. Data Model & Database Design

### Core Entities

#### 5.1 Event Record (Kafka Log)
| Field | Type | Description |
|-------|------|-------------|
| `offset` | INT64 | Monotonic position in partition (immutable) |
| `key` | BYTES | Partition key (business key: order_id, user_id) |
| `value` | BYTES | Serialized payload (Avro/Protobuf/JSON) |
| `headers` | MAP<STRING, BYTES> | Metadata: schema_id, transactionalId, correlationId, traceId |
| `timestamp` | INT64 | Event time (producer wall-clock or log append time) |
| `leader_epoch` | INT32 | For fencing / truncation safety |

#### 5.2 Transaction Record (Kafka Internal)
| Field | Type | Description |
|-------|------|-------------|
| `transactionalId` | STRING | Producer's transactional identity |
| `producerId` | INT64 | Epoch + sequence (fencing) |
| `partitions` | LIST<Partition> | Partitions involved in transaction |
| `state` | ENUM | ONGOING, PREPARE_COMMIT, COMMITTED, ABORTED |
| `commit_marker_offset` | INT64 | Offset of commit/abort marker in each partition |

#### 5.3 Deduplication Key (Consumer Side)
| Field | Type | Description | Store |
|-------|------|-------------|-------|
| `dedup_key` | STRING | Composite: `{topic}:{partition}:{offset}` or business key | Redis / RocksDB / DynamoDB |
| `event_hash` | STRING | SHA-256 of event value (detects payload mutation) | Redis / RocksDB |
| `status` | ENUM | PROCESSING, COMPLETED, FAILED | Redis / RocksDB |
| `result_payload` | BYTES | Serialized processing result (for replay) | Redis / RocksDB (optional) |
| `created_at` | TIMESTAMP | For TTL expiration | Redis / RocksDB |
| `completed_at` | TIMESTAMP | For debugging / lag analysis | Redis / RocksDB |

#### 5.4 Consumer Offset (Committed)
| Field | Type | Description |
|-------|------|-------------|
| `group_id` | STRING | Consumer group identifier |
| `topic` | STRING | Topic name |
| `partition` | INT32 | Partition number |
| `offset` | INT64 | Next offset to consume (committed) |
| `transactional_id` | STRING | If committed transactionally |
| `metadata` | STRING | Consumer instance metadata |
| `updated_at` | TIMESTAMP | Last commit time |

#### 5.5 Transactional Outbox Row (PostgreSQL)
| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key (event ID) |
| `aggregate_id` | STRING | Business entity ID (order_id) — partition key for ordering |
| `event_type` | STRING | Domain event type (OrderCreated, PaymentCaptured) |
| `payload` | JSONB | Full event payload |
| `metadata` | JSONB | Headers, trace context, schema version |
| `created_at` | TIMESTAMPTZ | Transaction commit time |
| `published_at` | TIMESTAMPTZ | Null until relay publishes |
| `published` | BOOLEAN | Index for relay polling |

### Database Selection & Justification

| Data | Store | Rationale |
|------|-------|-----------|
| **Event log (source of truth)** | **Apache Kafka / Amazon MSK** | Append-only, partitioned, replicated, replayable, exactly-once transactions built-in |
| **Deduplication state (hot, low-latency)** | **Redis Cluster / ElastiCache** | Sub-ms lookups, TTL expiration, atomic SETNX for deduplication check |
| **Deduplication state (large, cost-optimized)** | **RocksDB (embedded in Flink/task)** | 10× cheaper than RAM, supports prefix scans, incremental checkpoints to S3 |
| **Transactional outbox** | **PostgreSQL (RDS/Aurora)** | ACID transactions, JSONB, logical replication for CDC, mature tooling |
| **Consumer offsets (committed)** | **Kafka `__consumer_offsets` topic** | Built-in, compacted, replicated, transactional commit support |
| **Checkpoint / savepoint state** | **S3** | Durable, cheap, versioned, integrates with Flink/Spark checkpointing |
| **Schema registry** | **Confluent Schema Registry / AWS Glue Schema Registry** | Avro/Protobuf schema evolution, compatibility checks |

### Schema Design (Key Tables)

#### PostgreSQL: `outbox_events`
```sql
CREATE TABLE outbox_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_id    VARCHAR(255) NOT NULL,
    event_type      VARCHAR(100) NOT NULL,
    payload         JSONB NOT NULL,
    metadata        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    published_at    TIMESTAMPTZ,
    published       BOOLEAN NOT NULL DEFAULT FALSE
);

-- Index for relay polling (unpublished events by aggregate for ordering)
CREATE INDEX idx_outbox_unpublished ON outbox_events (aggregate_id, created_at) 
WHERE NOT published;

-- Index for cleanup (old published events)
CREATE INDEX idx_outbox_cleanup ON outbox_events (published_at) 
WHERE published;
```

#### Redis: Deduplication Keys
```
# Key pattern: dedup:{topic}:{partition}:{offset}  OR  dedup:{business_key}:{event_id}
# Value: JSON { "hash": "sha256...", "status": "COMPLETED", "result": "...", "completed_at": "..." }
# TTL: 7 days (604800 seconds)

SET dedup:orders:42:15847294 '{"hash":"abc123","status":"COMPLETED","result":"...","completed_at":"2026-01-15T10:30:01Z"}' EX 604800 NX
```

#### RocksDB (Flink State Backend): Keyed State
```
# Key: {keyed_state_namespace}#{business_key}#{event_id}
# Value: Serialized processing result + timestamp
# Compaction: TTL-based (7 days), incremental checkpoints to S3
```

### Partitioning / Sharding Strategy

| Layer | Strategy | Details |
|-------|----------|---------|
| **Kafka Topics** | Hash partition by business key | `partition = hash(key) % num_partitions`; 1,000+ partitions for 1M eps |
| **Redis Cluster** | Hash slot by dedup key | 16,384 slots; key = `{topic}:{partition}:{offset}` ensures co-location |
| **RocksDB (Flink)** | Key groups (default 1024) | Key group = `hash(key) % key_groups`; rescaling redistributes key groups |
| **PostgreSQL Outbox** | Partition by `aggregate_id` hash | `CREATE TABLE outbox_events PARTITION BY HASH (aggregate_id)`; 64 partitions |
| **DynamoDB Sink** | Partition key = business key | Single-digit ms latency; adaptive capacity for hot keys |

### Data Lifecycle
| Data | Retention | Cleanup Mechanism |
|------|-----------|-------------------|
| Kafka events | 7 days (configurable per topic) | Segment deletion by time/size; log compaction for keyed topics |
| Deduplication keys | 7 days (aligned with Kafka) | Redis TTL / RocksDB TTL compaction |
| Consumer offsets | Indefinite (compacted topic) | Kafka log compaction keeps latest per group+partition |
| Outbox events | 30 days published | Daily batch job: `DELETE WHERE published AND published_at < now() - 30d` |
| Checkpoints | 7 days (configurable) | S3 lifecycle policy; retain last N savepoints indefinitely |

---

## 6. High-Level Architecture

### 6.1 Generic Architecture Diagram

```mermaid
graph TB
    subgraph Producers["Event Producers"]
        P1[Order Service]
        P2[Payment Service]
        P3[Inventory Service]
    end

    subgraph MessageLayer["Message Backbone (Kafka/MSK)"]
        direction TB
        TopicOrders[(orders topic\n1000 partitions)]
        TopicPayments[(payments topic\n500 partitions)]
        TopicInventory[(inventory topic\n500 partitions)]
        TopicDLQ[(dead-letter topic)]
        Offsets[(__consumer_offsets\ncompacted)]
        Transactions[(__transaction_state\ncompacted)]
    end

    subgraph Consumers["Stream Consumers"]
        direction TB
        CG1[Consumer Group: order-processor\nFlink / Kafka Streams]
        CG2[Consumer Group: payment-processor]
        CG3[Consumer Group: analytics-aggregator]
    end

    subgraph StateStores["Deduplication & State Stores"]
        Redis[(Redis Cluster\nDedup Keys + Cache)]
        RocksDB[(RocksDB\nEmbedded Keyed State)]
        Postgres[(PostgreSQL/Aurora\nTransactional Outbox)]
    end

    subgraph Sinks["Exactly-Once Sinks"]
        PG[(PostgreSQL\nOrders, Payments)]
        DDB[(DynamoDB\nInventory, Counters)]
        OS[(OpenSearch\nSearch Index)]
        ExtAPI[External APIs\nIdempotency Keys]
    end

    subgraph Coordination["Coordination & Ops"]
        SchemaReg[Schema Registry]
        Monitor[Monitoring: Lag, Latency, Errors]
        Alert[Alerting: PagerDuty, Slack]
    end

    P1 -->|Transactional Produce\n(Idempotent Producer)| TopicOrders
    P2 -->|Transactional Produce| TopicPayments
    P3 -->|Transactional Produce| TopicInventory

    TopicOrders -->|read_committed| CG1
    TopicPayments -->|read_committed| CG2
    TopicInventory -->|read_committed| CG3

    CG1 -->|Dedup Check + Process| Redis
    CG1 -->|Keyed State| RocksDB
    CG1 -->|Transactional Outbox| Postgres
    CG2 -->|Dedup Check + Process| Redis
    CG2 -->|Transactional Outbox| Postgres
    CG3 -->|Aggregations| RocksDB

    CG1 -->|Commit Offsets +\nSink Writes (Transactional)| Offsets
    CG1 -->|Exactly-Once Write| PG
    CG1 -->|Exactly-Once Write| DDB
    CG2 -->|Exactly-Once Write| PG
    CG3 -->|Exactly-Once Write| OS

    Postgres -->|CDC Relay (Debezium)| TopicOrders
    Postgres -->|CDC Relay| TopicPayments

    CG1 -.->|Poison Pill| TopicDLQ
    CG2 -.->|Poison Pill| TopicDLQ

    SchemaReg -.->|Schema Validation| P1
    SchemaReg -.->|Schema Validation| P2
    SchemaReg -.->|Schema Validation| CG1

    Monitor -->|Metrics| CG1
    Monitor -->|Metrics| CG2
    Monitor -->|Metrics| TopicOrders
    Alert -->|Lag > Threshold| Monitor
```

### 6.2 AWS-Specific Architecture Diagram

```mermaid
graph TB
    subgraph ClientLayer["Clients & Ingress"]
        Client[Client Applications]
        APIGW[Amazon API Gateway\nREST/HTTP/WebSocket]
        ALB[Application Load Balancer\nLayer 7 Routing]
        NLB[Network Load Balancer\nLayer 4 / TLS Termination]
    end

    subgraph ProducerLayer["Event Producers (ECS Fargate / EKS)"]
        OrderSvc[Order Service\nJava/Go + Kafka Producer]
        PaymentSvc[Payment Service\nIdempotent + Transactional Producer]
        InventorySvc[Inventory Service]
    end

    subgraph MSKLayer["Amazon MSK (Kafka 3.6+)"]
        direction TB
        MSKBrokers[MSK Brokers\n3 AZs, ISR ≥ 2, RF=3]
        TopicOrders[(orders topic\n1000 partitions)]
        TopicPayments[(payments topic\n500 partitions)]
        TopicInventory[(inventory topic\n500 partitions)]
        TopicDLQ[(dead-letter topic)]
        OffsetsTopic[(__consumer_offsets\ncompacted)]
        TxnStateTopic[(__transaction_state\ncompacted)]
        TxnCoordinator[Transaction Coordinator\nKRaft Controller Quorum]
    end

    subgraph ConsumerLayer["Stream Consumers (EMR Serverless / EKS)"]
        direction TB
        FlinkApp[Apache Flink Application\nExactly-Once Checkpoints]
        KStreamsApp[Kafka Streams App\nLightweight Exactly-Once]
        CG1[Consumer Group: order-processor]
        CG2[Consumer Group: payment-processor]
        CG3[Consumer Group: analytics-aggregator]
    end

    subgraph StateLayer["State & Deduplication Stores"]
        ElastiCache[Amazon ElastiCache Redis Cluster\nCluster Mode, Multi-AZ, TTL=7d]
        RocksDBLocal[RocksDB Local SSD\nFlink State Backend]
        S3Checkpoints[Amazon S3\nIncremental Checkpoints + Savepoints]
        AuroraPG[Amazon Aurora PostgreSQL\nProvisioned/Serverless v2, Multi-AZ]
        OutboxTable[(outbox_events table\nPartitioned by aggregate_id)]
    end

    subgraph SinkLayer["Exactly-Once Sinks"]
        AuroraSinks[Aurora PostgreSQL\nOrders, Payments, ACID Transactions]
        DynamoDB[Amazon DynamoDB\nOn-Demand + DAX, Conditional Writes]
        OpenSearch[Amazon OpenSearch Service\nConditional Updates (if_seq_no)]
        EventBridge[Amazon EventBridge\nEvent Bus for Downstream]
        StepFn[AWS Step Functions\nWorkflow Orchestration]
        Lambda[Lambda Functions\nIdempotency Keys for External APIs]
        SNS[Amazon SNS\nAlerting / Notifications]
    end

    subgraph CoordinationLayer["Coordination, Schema & Observability"]
        GlueRegistry[AWS Glue Schema Registry\nAvro/Protobuf, Compatibility Rules]
        MSKConnect[MSK Connect (Debezium)\nCDC from Aurora → MSK]
        CloudWatch[Amazon CloudWatch\nMetrics, Logs, Alarms]
        XRay[AWS X-Ray\nDistributed Tracing]
        PromGrafana[Prometheus + Grafana\nCustom Dashboards]
        IAM[AWS IAM / IAM Roles for Service Accounts\nmTLS, SASL/SCRAM, Resource Policies]
    end

    %% Client to Producer
    Client --> APIGW
    Client --> ALB
    APIGW --> OrderSvc
    ALB --> OrderSvc
    NLB --> PaymentSvc

    %% Producers to MSK
    OrderSvc -->|Transactional Produce\n(Idempotent Producer, acks=all)| MSKBrokers
    PaymentSvc -->|Transactional Produce| MSKBrokers
    InventorySvc -->|Transactional Produce| MSKBrokers

    %% MSK Internal
    MSKBrokers --> TopicOrders
    MSKBrokers --> TopicPayments
    MSKBrokers --> TopicInventory
    MSKBrokers --> TopicDLQ
    MSKBrokers --> OffsetsTopic
    MSKBrokers --> TxnStateTopic
    TxnCoordinator -.->|Manages| MSKBrokers

    %% MSK to Consumers
    TopicOrders -->|read_committed| CG1
    TopicPayments -->|read_committed| CG2
    TopicInventory -->|read_committed| CG3

    %% Consumers to State
    CG1 -->|Dedup Check (SETNX)| ElastiCache
    CG1 -->|Keyed State| RocksDBLocal
    CG1 -->|Transactional Outbox| AuroraPG
    CG2 -->|Dedup Check (SETNX)| ElastiCache
    CG2 -->|Transactional Outbox| AuroraPG
    CG3 -->|Aggregations| RocksDBLocal

    %% Checkpoints
    FlinkApp -->|Incremental Checkpoints| S3Checkpoints
    KStreamsApp -->|Changelog Topics| MSKBrokers

    %% Consumers to Sinks (Transactional)
    CG1 -->|Commit Offsets + Sink Writes\n(KafkaProducer.sendOffsetsToTransaction)| OffsetsTopic
    CG1 -->|Exactly-Once Write| AuroraSinks
    CG1 -->|Exactly-Once Write (Conditional)| DynamoDB
    CG2 -->|Exactly-Once Write| AuroraSinks
    CG3 -->|Exactly-Once Write (Conditional)| OpenSearch

    %% CDC Pipeline
    AuroraPG -->|Logical Replication (WAL)| MSKConnect
    MSKConnect -->|Idempotent Produce| TopicOrders
    MSKConnect -->|Idempotent Produce| TopicPayments

    %% Async / Event-Driven
    CG1 -.->|Poison Pill| TopicDLQ
    CG2 -.->|Poison Pill| TopicDLQ
    EventBridge -->|Rule-based Routing| StepFn
    EventBridge -->|Fan-out| Lambda
    Lambda -->|Idempotency Key| ExtAPI[External APIs\nStripe, Twilio, etc.]

    %% Schema & Security
    GlueRegistry -.->|Schema Validation| OrderSvc
    GlueRegistry -.->|Schema Validation| PaymentSvc
    GlueRegistry -.->|Schema Validation| CG1
    IAM -.->|AuthZ/AuthN| MSKBrokers
    IAM -.->|AuthZ/AuthN| ElastiCache
    IAM -.->|AuthZ/AuthN| AuroraPG
    IAM -.->|AuthZ/AuthN| DynamoDB

    %% Observability
    CloudWatch -->|Metrics| MSKBrokers
    CloudWatch -->|Metrics| FlinkApp
    CloudWatch -->|Metrics| CG1
    CloudWatch -->|Metrics| CG2
    CloudWatch -->|Alarms| SNS
    XRay -->|Traces| OrderSvc
    XRay -->|Traces| CG1
    XRay -->|Traces| AuroraPG
    PromGrafana -->|Dashboards| CloudWatch
```

### 6.3 Component Responsibilities

| Component | Responsibility | Exactly-Once Role |
|-----------|----------------|-------------------|
| **Idempotent Producer** | Assigns PID + sequence per partition; broker deduplicates | Eliminates duplicates at ingress |
| **Transactional Producer** | Writes to multiple partitions atomically; commit/abort markers | All-or-nothing across partitions |
| **Kafka Broker (MSK)** | Replicated log (ISR ≥ 2); transaction coordinator; log compaction | Durability, ordering, transaction state |
| **Consumer (Flink/KStreams)** | `read_committed` isolation; checkpointing; keyed state | Processes only committed data; state consistency |
| **Deduplication Store (Redis/RocksDB)** | Atomic check-and-set for event IDs; TTL expiration | Consumer-side exactly-once |
| **Transactional Outbox (PostgreSQL)** | Single DB transaction: state change + outbox row | Eliminates dual-write problem |
| **CDC Relay (Debezium)** | Tails WAL → publishes to Kafka | Reliable event propagation from DB |
| **Exactly-Once Sinks** | Transactional writes (PG), idempotent writes (DDB), conditional writes (OS) | End-to-end exactly-once |
| **Schema Registry** | Avro/Protobuf schemas; compatibility enforcement | Prevents poison pills from schema drift |

### 6.4 Communication Patterns

| Interaction | Pattern | Protocol | Exactly-Once Mechanism |
|-------------|---------|----------|------------------------|
| Producer → Kafka | Sync (ack=all) | Kafka Protocol (TCP) | Idempotent producer (PID + seq) |
| Producer → Kafka (txn) | Sync (2PC-like) | Kafka Protocol | Transaction coordinator; commit markers |
| Kafka → Consumer | Pull (long-poll) | Kafka Protocol | `read_committed` isolation; offset management |
| Consumer → State Store | Sync (local/remote) | Redis Protocol / RocksDB API | Atomic CAS (SETNX) / local transaction |
| Consumer → Sink (DB) | Sync (transactional) | JDBC / pgx / AWS SDK | DB transaction + outbox row |
| Consumer → Sink (API) | Async (idempotent) | HTTP + Idempotency-Key | Idempotency key + retry |
| CDC Relay → Kafka | Async (at-least-once) | Kafka Protocol | Kafka idempotent producer |
| Consumer → Offsets | Sync (transactional) | Kafka Protocol | Offsets committed in same txn as sink |

### 6.5 Request / Data Flow (Core Workflow)

**Flow 1: Order Placement (Transactional Produce)**
```
1. Order Service receives POST /orders
2. Starts Kafka transaction (transactionalId: "order-svc-1")
3. Produces to "orders" topic (key: order_id)
4. Produces to "inventory" topic (key: item_id) — reserve stock
5. Produces to "payments" topic (key: payment_id) — authorize
6. Commits transaction → broker writes commit markers to all 3 partitions
7. Returns 201 Created with order_id
```

**Flow 2: Order Processing (Exactly-Once Consume + Sink)**
```
1. Consumer (order-processor) polls "orders" with read_committed
2. Receives batch of records (offsets 1000-1050)
3. For each record:
   a. Compute dedup_key = "orders:42:1000"
   b. Redis: SETNX dedup_key with status=PROCESSING (atomic)
   c. If SETNX fails (key exists):
      - If status=COMPLETED → skip, return saved result
      - If status=PROCESSING → wait/backoff (concurrent processing)
   d. Process event: validate, enrich, compute
   e. Write to PostgreSQL (order row) + outbox row in SAME transaction
   f. Redis: UPDATE dedup_key status=COMPLETED, result=...
4. Commit offsets transactionally (same txn as sink writes via Kafka transaction)
5. Next poll starts from committed offset
```

**Flow 3: CDC from Outbox (Reliable Event Propagation)**
```
1. Application writes order + outbox row in single PG transaction
2. Debezium CDC connector tails PG WAL (logical replication)
3. Debezium produces outbox events to Kafka (idempotent producer)
4. Downstream consumers process with same exactly-once guarantees
```

### 6.6 Technology Choices

| Layer | Choice | Justification |
|-------|--------|---------------|
| **Message Backbone** | **Amazon MSK (Kafka 3.6+)** | Managed, exactly-once transactions, tiered storage, IAM auth, multi-AZ |
| **Stream Processing** | **Apache Flink (on EMR/EKS) / Kafka Streams** | True exactly-once checkpoints, keyed state, event-time, watermarks, savepoints |
| **Deduplication Cache** | **ElastiCache Redis Cluster (cluster mode)** | Sub-ms latency, atomic ops, TTL, multi-AZ, scales to 500+ shards |
| **Embedded State** | **RocksDB (Flink state backend)** | Cost-effective for large state, incremental checkpoints to S3 |
| **Transactional DB** | **Aurora PostgreSQL (Provisioned/Serverless v2)** | ACID, JSONB, logical replication for CDC, read replicas |
| **High-Throughput KV** | **DynamoDB (On-Demand + DAX)** | Single-digit ms, adaptive capacity, conditional writes for idempotency |
| **Search Index** | **OpenSearch (Managed)** | Exactly-once via conditional updates (if_seq_no + if_primary_term) |
| **Schema Registry** | **AWS Glue Schema Registry / Confluent Cloud** | Avro/Protobuf, compatibility rules, schema evolution |
| **CDC** | **Debezium (on Kafka Connect / MSK Connect)** | Log-based, no polling lag, exactly-once with transactional outbox |
| **Monitoring** | **CloudWatch + Prometheus/Grafana + X-Ray** | Metrics, logs, traces, alerting, distributed tracing |

---

## 7. Deep Dives & Critical Workflows

### 7.1 Core Workflow: Exactly-Once Event Processing (Step by Step)

```mermaid
sequenceDiagram
    participant Prod as Producer\n(Idempotent + Transactional)
    participant Kafka as Kafka Broker\n(MSK, ISR≥2)
    participant Coord as Transaction\nCoordinator
    participant Cons as Consumer\n(Flink/KStreams)
    participant Redis as Redis Cluster\n(Dedup Store)
    participant PG as Aurora PG\n(Outbox + State)
    participant Sink as Downstream\nSinks (DDB, OS, API)

    Note over Prod, Kafka: 1. PRODUCE PHASE
    Prod->>Kafka: InitTransactions(transactionalId)
    Kafka->>Coord: Register producer epoch
    Coord-->>Kafka: ProducerId (PID) + Epoch
    Prod->>Kafka: Produce(partition=42, key=order-123, seq=5)
    Kafka->>Kafka: Check PID+seq not seen → append to log
    Kafka-->>Prod: ACK (offset=1000)
    Prod->>Kafka: Produce(partition=17, key=item-456, seq=3)
    Kafka-->>Prod: ACK (offset=500)
    Prod->>Kafka: CommitTransaction()
    Kafka->>Coord: PrepareCommit(partitions=[42,17])
    Coord->>Kafka: Write COMMIT marker to partition 42
    Coord->>Kafka: Write COMMIT marker to partition 17
    Kafka-->>Prod: Transaction COMMITTED

    Note over Cons, Sink: 2. CONSUME PHASE (read_committed)
    Cons->>Kafka: Fetch(partition=42, offset=1000, isolation=read_committed)
    Kafka-->>Cons: Record (offset=1000, key=order-123, value=...)
    Cons->>Redis: SETNX dedup:orders:42:1000 {status:PROCESSING} NX EX 604800
    alt Dedup key exists
        Redis-->>Cons: EXIST
        Cons->>Redis: GET dedup:orders:42:1000
        alt status=COMPLETED
            Redis-->>Cons: {result: "order_created", ...}
            Cons->>Cons: Skip processing, use saved result
        else status=PROCESSING
            Cons->>Cons: Wait/backoff (concurrent processor)
        end
    else Dedup key created
        Redis-->>Cons: OK
        Cons->>Cons: Process event (validate, enrich, transform)
        Cons->>PG: BEGIN TRANSACTION
        Cons->>PG: INSERT INTO orders (...) VALUES (...)
        Cons->>PG: INSERT INTO outbox_events (aggregate_id, event_type, payload) VALUES (...)
        Cons->>PG: COMMIT
        Cons->>Redis: SET dedup:orders:42:1000 {status:COMPLETED, result:...} EX 604800
        Cons->>Kafka: CommitOffsets(partition=42, offset=1001) -- in same txn via KafkaProducer.sendOffsetsToTransaction
    end

    Note over PG, Sink: 3. CDC PROPAGATION
    PG->>Debezium: WAL logical replication (outbox_events)
    Debezium->>Kafka: Produce(idempotent) to downstream topics
    Kafka->>DownstreamConsumers: read_committed fetch
```

### 7.2 Concurrency Handling

| Scenario | Mechanism | Guarantee |
|----------|-----------|-----------|
| **Concurrent producers same key** | Kafka partition = hash(key); single partition ordering | Per-key linearizability |
| **Concurrent consumers same partition** | Consumer group: 1 partition → 1 consumer | No concurrent processing per partition |
| **Concurrent consumers different partitions** | Independent; dedup key includes partition | No cross-partition conflicts |
| **Rebalance during processing** | Incremental cooperative rebalance; checkpoint before revoke | No duplicate processing (offsets committed) |
| **Dual consumer processing same event** | Redis SETNX (atomic); only one wins | Exactly-once via deduplication |
| **Flink parallel operators** | Keyed state partitioned by key group; each key → 1 subtask | Per-key exactly-once |

### 7.3 Consistency Model

| Layer | Consistency | Rationale |
|-------|-------------|-----------|
| **Kafka Log** | **Strong (per partition)** | Total order, replicated (ISR), acks=all |
| **Transactional Produce** | **Atomic across partitions** | All partitions commit or all abort |
| **Consumer Processing** | **Read-committed isolation** | Sees only committed transactions |
| **Deduplication Check** | **Linearizable (Redis SETNX)** | Single-threaded per key in Redis |
| **Database Sink (PG)** | **Serializable (transaction)** | ACID; outbox in same transaction |
| **DynamoDB Sink** | **Strong (conditional write)** | `attribute_not_exists(id)` or `id = :expected` |
| **External API** | **Eventual (idempotency key)** | Best-effort; caller retries with same key |
| **End-to-End** | **Effective Exactly-Once** | At-least-once delivery + idempotent processing + transactional commits |

> **Critical Distinction**: "Exactly-once delivery" is impossible in distributed systems. We achieve **effective exactly-once** (exactly-once *effect*) by combining:
> 1. **At-least-once delivery** (Kafka acks=all + consumer retries)
> 2. **Idempotent processing** (deduplication keys)
> 3. **Transactional state commits** (offsets + sinks in same transaction)

### 7.4 Caching Strategy

| Cache | Purpose | TTL | Invalidation |
|-------|---------|-----|--------------|
| **Redis Dedup Keys** | Consumer-side deduplication | 7 days (aligned with Kafka retention) | Auto-expiry; explicit DEL on manual reset |
| **Redis Hot Counters** | Real-time aggregates (e.g., order counts) | 1 hour | Write-through on update; TTL fallback |
| **DAX (DynamoDB)** | Read acceleration for sink lookups | N/A (write-through) | Automatic on write |
| **Flink Queryable State** | Expose keyed state for lookups | N/A (checkpointed) | State updated via checkpoints |
| **Schema Registry Cache** | Schema ID → schema mapping | 24 hours | Invalidate on schema registration |

### 7.5 Asynchronous Processing

| Component | Queue/Topic | Consumer | Retry Policy | DLQ |
|-----------|-------------|----------|--------------|-----|
| **CDC Relay** | Kafka (outbox topic) | Debezium → Kafka | Exponential backoff (max 5 min) | `outbox.dlq` |
| **Sink Connectors** | Kafka (sink topics) | Kafka Connect / Custom | Exponential backoff + jitter | `sink.dlq.{sink}` |
| **External API Calls** | Internal retry topic | Async worker | 3 retries, then DLQ | `api.dlq` |
| **Reprocessing Jobs** | Ad-hoc (offset reset) | Flink savepoint restore | N/A (controlled) | N/A |

**Ordering Guarantees in Async Flows:**
- Per-`aggregate_id` ordering preserved via partition key
- CDC relay uses `aggregate_id` as Kafka partition key
- Sink connectors configure `partition.key` = business key

### 7.6 Failure Scenarios & Recovery

| Failure | Detection | Recovery | Data Loss Risk |
|---------|-----------|----------|----------------|
| **Producer timeout (ACK lost)** | Client retry with same PID+seq | Broker deduplicates via PID+seq | None (idempotent producer) |
| **Broker leader failure** | ISR shrink; controller election | New leader from ISR; clients refresh metadata | None (acks=all, min.insync=2) |
| **Transaction coordinator failure** | Coordinator epoch fencing | New coordinator elected; recovers from `__transaction_state` | None (transaction log replicated) |
| **Consumer crash mid-batch** | Heartbeat timeout → rebalance | Rebalance; new consumer starts from last committed offset | None (offsets committed transactionally) |
| **Consumer crash after sink write, before offset commit** | Offset not committed | Rebalance; reprocess from last offset; dedup catches duplicate | None (deduplication) |
| **Redis dedup store unavailable** | Client timeout / circuit breaker | Fail fast; consumer pauses; alert | Processing stalls (no data loss) |
| **PG outbox write fails** | Transaction rollback | Producer retries; Kafka transaction aborts | None (atomic with business write) |
| **CDC relay lag / crash** | Lag metric > threshold | Restart from last checkpoint; Debezium resumes from WAL LSN | None (WAL is durable) |
| **Network partition (split-brain)** | ISR loss; controller quorum loss | Cluster pauses writes until quorum restored | None (availability sacrificed for consistency) |
| **Poison pill (deserialization error)** | Deserializer exception | Skip + send to DLQ; alert; manual fix | Single event (isolated) |

### 7.7 Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **Kafka controller / transaction coordinator** | High `TransactionQueueTimeMs` | Increase `transaction.state.log.replication.factor`; dedicated coordinator nodes (KRaft) |
| **Redis dedup hot keys** | High latency on specific keys | Local cache (Caffeine) in consumer; batch dedup checks; increase Redis shards |
| **PG outbox table bloat** | Vacuum lag; index size growth | Partition by day; batch delete published rows; `pg_repack` |
| **Flink checkpoint duration** | Checkpoint > interval; backpressure | Incremental checkpoints; RocksDB local SSD; tune `execution.checkpointing.interval` |
| **Consumer lag growth** | `records-lag-max` increasing | Scale consumer group (add partitions); optimize processing; backpressure to producer |
| **DynamoDB hot partition** | Throttling on specific PK | Adaptive capacity; write sharding (add random suffix); DAX |
| **Schema registry contention** | High latency on schema lookup | Client-side caching; increase registry capacity |

---

## 8. Scalability, Reliability & Performance

### 8.1 Horizontal Scaling

| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **Kafka Partitions** | Pre-split (1,000+); add partitions (reassign) | Throughput > 1 MB/s/partition or consumer lag |
| **Consumer Groups** | Add consumers up to partition count | Lag > threshold; CPU > 70% |
| **Flink Parallelism** | Increase parallelism; rescale via savepoint | Processing latency > SLA; state size per task > 10 GB |
| **Redis Cluster** | Add shards (rebalance slots) | Memory > 70%; command latency > 5 ms |
| **Aurora Read Replicas** | Add replicas (up to 15) | Read latency > 50 ms; replica lag > 1 s |
| **DynamoDB** | On-demand (automatic) / Provisioned + autoscaling | Throttling > 1%; consumed capacity > 70% |

### 8.2 Load Balancing

| Component | Strategy |
|-----------|----------|
| **Producer → Kafka** | Sticky partitioner (key hash); `linger.ms=5`, `batch.size=64KB` for batching |
| **Consumer → Partitions** | Cooperative sticky assignor; preserves partition ownership on rebalance |
| **Flink → Key Groups** | Key group range assignment; rescaling moves whole key groups |
| **Redis Cluster** | Client-side slot cache; MOVED/ASK redirection |
| **Aurora** | Reader endpoint (round-robin across replicas); writer endpoint (single writer) |

### 8.3 Fault Tolerance

| Layer | Redundancy | Failover Time | Data Loss |
|-------|------------|---------------|-----------|
| **Kafka (MSK)** | 3 AZs, ISR ≥ 2, RF=3 | < 30 sec (controller election) | Zero (acks=all) |
| **Flink** | HA: Kubernetes / YARN; savepoints to S3 | < 2 min (restore from checkpoint) | Zero (checkpointed state) |
| **Redis** | Cluster mode: 3 replicas per shard; multi-AZ | < 10 sec (replica promotion) | Zero (WAIT for replicas) |
| **Aurora** | 3 AZs, 2+ replicas; storage replicated 6 ways | < 30 sec (promotion) | Zero (storage durability) |
| **DynamoDB** | 3 AZs, synchronous replication | < 1 sec (internal) | Zero |

### 8.4 Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 15 min | Multi-AZ active-active; automated failover; pre-warmed consumers |
| **RPO (Recovery Point Objective)** | 0 (zero data loss) | Synchronous replication (Kafka ISR, Aurora storage, DynamoDB) |
| **Backup** | Daily snapshots + continuous | Aurora: continuous backup + point-in-time restore; Kafka: tiered storage to S3; Redis: RDB/AOF to S3 |
| **Cross-Region DR** | Pilot light / warm standby | MSK cross-cluster replication (MirrorMaker 2); Aurora Global DB; DynamoDB Global Tables |
| **Chaos Engineering** | Monthly | Inject: broker kill, network partition, consumer crash, clock skew; verify exactly-once |

### 8.5 Performance Optimization

| Optimization | Impact |
|--------------|--------|
| **Producer batching** (`linger.ms=5`, `batch.size=64KB`) | 3-5× throughput increase |
| **Compression (ZSTD level 3)** | 2-3× network/storage reduction |
| **Consumer fetch tuning** (`fetch.min.bytes=1MB`, `fetch.max.wait.ms=500`) | Reduced request overhead |
| **Flink incremental checkpoints (RocksDB)** | 10× faster checkpoints for large state |
| **Redis pipelining / Lua scripts** | Atomic dedup check + set in 1 RTT |
| **PG outbox partitioning + batch delete** | Prevents bloat; maintains insert performance |
| **DynamoDB conditional writes** | Idempotent sinks without distributed locks |
| **Schema registry client caching** | Eliminates registry lookup on hot path |

---

## 9. Security & Data Protection

### 9.1 Authentication
- **Service-to-Service**: mTLS (Kafka, Redis, PG, Flink); SPIFFE/SPIRE for identity
- **External Producers**: OAuth2/JWT with JWKS validation at API Gateway
- **Consumer Groups**: SASL/SCRAM or IAM (MSK) for Kafka authentication

### 9.2 Authorization
- **Kafka ACLs**: `Topic:PRODUCE`, `Topic:CONSUME`, `Group:READ` per principal
- **RBAC**: Roles: `producer`, `consumer`, `admin`, `schema-registry-user`
- **Schema Registry**: Subject-level compatibility rules; only admins register schemas

### 9.3 Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.3 everywhere (Kafka, Redis, PG, Flink, HTTP APIs) |
| **At Rest (Kafka)** | MSK encryption at rest (AWS KMS managed keys) |
| **At Rest (Redis)** | ElastiCache encryption at rest (KMS) |
| **At Rest (PG)** | Aurora encryption at rest (KMS) |
| **At Rest (S3 Checkpoints)** | SSE-KMS with bucket keys |
| **At Rest (DynamoDB)** | AWS owned key / KMS customer managed key |

### 9.4 PII / Sensitive Data
- **Field-level encryption**: Encrypt PII (email, SSN) before producing to Kafka
- **Schema annotations**: Mark PII fields in Avro schema; enforce via policy
- **Data minimization**: Consumers project only needed fields; drop PII early
- **Retention**: PII topics: 30 days max; auto-compaction with tombstones

### 9.5 Abuse Prevention
- **Rate limiting**: Token bucket per producer (API Gateway + Redis)
- **Quota enforcement**: Kafka quota (bytes/sec, requests/sec) per client-id
- **Schema validation**: Reject invalid payloads at producer (schema registry)
- **Poison pill isolation**: DLQ + alert; automatic quarantine of bad partitions

### 9.6 Audit Logging
- **Kafka**: Authorizer logs every produce/consume/describe to CloudWatch
- **Schema Registry**: Audit log of schema registrations/changes
- **PG**: `pgaudit` for DML/DDL on outbox and business tables
- **IAM**: CloudTrail for all MSK, ElastiCache, Aurora, DynamoDB API calls

---

## 10. Observability & Operations

### 10.1 Metrics (Key SLIs)

| Metric | Source | Alert Threshold | Dashboard |
|--------|--------|-----------------|-----------|
| **End-to-end latency (p99)** | Producer timestamp → Sink commit | > 500 ms | Business |
| **Consumer lag (max)** | Kafka `records-lag-max` | > 10,000 or > 5 min | Operations |
| **Consumer lag (avg)** | Kafka `records-lag-avg` | > 1,000 | Operations |
| **Processing latency (p99)** | Consumer internal timer | > 100 ms | Business |
| **Dedup hit rate** | Redis `keyspace_hits / (hits+misses)` | < 99.9% (unexpected duplicates) | Quality |
| **Transaction abort rate** | Kafka `transaction-abort-rate` | > 1% | Reliability |
| **Checkpoint duration** | Flink `checkpoint_duration` | > 60 sec | Operations |
| **Checkpoint size** | Flink `checkpoint_size` | > 10 GB/task | Capacity |
| **Outbox publish lag** | `now() - published_at` (unpublished) | > 30 sec | Reliability |
| **DLQ size** | Kafka topic `dlq` partition count | > 100 events | Quality |
| **Error rate (5xx)** | API Gateway / Consumer logs | > 0.1% | Reliability |

### 10.2 Logging
- **Structured JSON**: All services emit JSON logs with `trace_id`, `span_id`, `event_id`, `partition`, `offset`
- **Correlation IDs**: Propagated via Kafka headers (`traceparent`, `correlationId`)
- **Log Levels**: `ERROR` (data loss, crash), `WARN` (retry, lag), `INFO` (checkpoint, commit), `DEBUG` (per-event)
- **Sampling**: 100% for errors; 10% for info; 1% for debug (adaptive)

### 10.3 Distributed Tracing
- **Instrumentation**: OpenTelemetry (Java, Go, Python, Rust)
- **Trace Context**: W3C `traceparent` header propagated through Kafka headers
- **Spans**: Produce → Broker Append → Consumer Fetch → Process → Sink Write → Offset Commit
- **Backend**: AWS X-Ray / Jaeger / Tempo (Grafana)
- **Sampling**: Tail-based (keep traces with errors/latency > p99)

### 10.4 Alerting

| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| **ConsumerLagCritical** | `max_lag > 100,000` for 5 min | P1 (page) | Scale consumers; check processing errors; pause non-critical producers |
| **ProcessingLatencyHigh** | `p99_latency > 500ms` for 10 min | P2 (ticket) | Profile Flink job; check GC; scale parallelism |
| **TransactionAbortRateHigh** | `abort_rate > 5%` for 5 min | P2 | Check coordinator logs; verify ISR health; check producer timeouts |
| **CheckpointFailure** | Flink checkpoint failed 3x in a row | P1 | Check S3 access; RocksDB disk; state size; restart from savepoint |
| **OutboxPublishLag** | `unpublished_count > 10,000` or `max_age > 60s` | P2 | Check Debezium connector; PG replication slot; Kafka connectivity |
| **DLQGrowth** | `dlq_topic_size > 1,000` events | P2 | Inspect DLQ; fix deserializer; replay after fix |
| **RedisMemoryHigh** | `used_memory > 80% maxmemory` | P2 | Increase shards; reduce TTL; check for key leaks |
| **SchemaCompatibilityViolation** | Registry rejects schema | P1 | Block deployment; fix schema; coordinate with consumers |

### 10.5 Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Consumer lag spike** | Check: processing errors, GC pauses, sink latency, partition skew | 1. Scale consumers 2. Fix hot partition 3. Pause low-priority producers |
| **Flink job stuck** | Check: checkpoint alignment, RocksDB compaction, backpressure | 1. Cancel + restore from latest savepoint 2. Increase checkpoint interval |
| **Kafka broker down** | MSK console: broker status, ISR, controller | 1. Wait for auto-recovery 2. If stuck, reboot broker via MSK API |
| **Redis failover** | ElastiCache events: primary election | 1. Verify client reconnect 2. Check for split-brain (rare) |
| **PG outbox bloat** | `pg_stat_user_tables`: dead tuples, last vacuum | 1. Manual `VACUUM (ANALYZE)` 2. Partition maintenance 3. Increase autovacuum |
| **Data corruption (poison pill)** | DLQ inspection; deserializer logs | 1. Fix schema/code 2. Replay from offset before poison 3. Skip via offset reset |

---

## 11. Trade-offs & Design Decisions

### 11.1 Key Design Decisions

| Decision | Choice | Rationale | Alternatives Rejected |
|----------|--------|-----------|----------------------|
| **Message Backbone** | Kafka (MSK) | Native transactions, exactly-once semantics, replay, ecosystem | Kinesis (no transactions), Pulsar (operational complexity), SQS (no ordering/replay) |
| **Exactly-Once Scope** | Effective exactly-once (at-least-once + idempotency) | Only achievable model; true exactly-once delivery impossible | 2PC across all systems (blocks, unavailable), "exactly-once delivery" marketing |
| **Deduplication Store** | Redis (hot) + RocksDB (large state) | Redis: sub-ms latency for dedup check; RocksDB: cost-effective for Flink state | Pure Redis (cost at scale), Pure RocksDB (latency), DynamoDB (latency, cost) |
| **Transactional Sink** | Outbox pattern (PG) + CDC | Eliminates dual-write; leverages DB ACID; replayable | Direct sink writes (dual-write risk), 2PC (unavailable), async without outbox (data loss) |
| **Stream Processor** | Flink (stateful) / Kafka Streams (lightweight) | True exactly-once checkpoints, event-time, watermarks, keyed state | Spark Structured Streaming (micro-batch latency), custom consumers (reinventing wheel) |
| **Schema Format** | Avro (primary) + Protobuf (gRPC services) | Schema evolution, compact binary, code generation, registry integration | JSON (no schema, verbose), Thrift (less tooling) |
| **Partitioning Key** | Business key (order_id, user_id) | Per-key ordering; natural sharding; aligns with downstream | Random (no ordering), timestamp (hot partitions) |
| **Offset Commit** | Transactional (with sink writes) | Atomic: offset + sink = exactly-once | Auto-commit (duplicates), manual sync commit (gaps), async commit (duplicates) |

### 11.2 Alternatives Considered

| Alternative | Why Rejected |
|-------------|--------------|
| **Kinesis + Lambda** | No transactional produce; exactly-once requires custom dedup; Lambda 15-min timeout |
| **Pulsar** | Transactions newer/less mature; fewer managed offerings; team expertise in Kafka |
| **RabbitMQ + Quorum Queues** | No replay; no log retention; exactly-once limited to single queue |
| **Custom 2PC Coordinator** | Reinventing Spanner; operational nightmare; blocks on coordinator failure |
| **Event Sourcing (full)** | Overkill for this use case; adds complexity (projections, snapshots, schema evolution) |
| **Dual-write (DB + Kafka directly)** | Guaranteed data loss on crash between writes; outbox pattern is the fix |
| **Consumer-side only dedup (no transactional offsets)** | Risk: sink writes commit, offset commit fails → reprocess → duplicate sink write |

### 11.3 Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Partition count ceiling** | Max parallelism = partition count; adding partitions breaks key ordering | Pre-provision 2-3× peak; use key groups (Flink) for rescaling |
| **Deduplication window = retention** | Events older than 7 days cannot be deduplicated | Extend retention for critical topics; archive to S3 + rebuild dedup on replay |
| **Transactional produce latency** | ~2-5 ms overhead per transaction (coordinator round-trip) | Batch multiple events per transaction; async produce with callback |
| **Flink checkpoint pauses** | Large state → long checkpoints → backpressure | Incremental checkpoints; local SSD; unaligned checkpoints (Flink 1.11+) |
| **Redis memory cost** | 7-day dedup at 1M eps = ~600 GB RAM = ~$15K/month | Tiered: hot keys in Redis, cold in RocksDB; compress keys; reduce window for low-value topics |
| **Cross-region exactly-once** | Not supported natively; requires global coordinator | Accept eventual consistency across regions; use active-passive with async replication |

### 11.4 Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **Kafka KRaft (no ZooKeeper)** | Medium | Simpler operations; faster controller failover |
| **Tiered Storage (MSK)** | Low | Infinite retention at S3 cost; faster broker recovery |
| **Flink Stateful Functions** | High | Unified event-driven + stateful; exactly-once for async I/O |
| **Exactly-Once HTTP Sink** | Medium | Generic connector for idempotent APIs (Stripe, Twilio, etc.) |
| **Automated Partition Rebalancing** | Medium | Cruise Control / Kafka Auto Rebalancer for load distribution |
| **Schema-Driven Dedup Keys** | Low | Auto-generate dedup key from schema (primary key fields) |
| **Cost Attribution per Topic** | Medium | Chargeback; optimize retention/partitioning per business value |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Effective Exactly-Once via At-Least-Once + Idempotency**: True exactly-once delivery is impossible; we achieve exactly-once *effects* by combining Kafka's at-least-once delivery with consumer-side deduplication (Redis/RocksDB) and transactional sink commits (outbox pattern).
2. **Transactional Produce + Read-Committed Consume**: Producers use `transactional.id` for atomic multi-partition writes; consumers use `isolation.level=read_committed` to see only committed data. This eliminates duplicates at both ingress and egress.
3. **Transactional Outbox for Database Sinks**: The dual-write problem (DB + Kafka) is solved by writing the event to an outbox table in the *same transaction* as the business state. CDC (Debezium) reliably propagates to Kafka.
4. **Partitioning by Business Key for Ordering**: `order_id`, `user_id` as partition keys ensure per-entity ordering, natural sharding, and alignment with downstream systems (DynamoDB PG, OpenSearch).
5. **Flink for Stateful Exactly-Once Processing**: Flink's distributed snapshots (Chandy-Lamport) provide exactly-once guarantees for keyed state, event-time windows, and checkpointed offsets — all without stopping the stream.

### Biggest Technical Challenges
1. **Deduplication State at Scale**: 1M eps × 7 days = 600 GB dedup state. Solved by tiered storage: hot keys in Redis (sub-ms), cold/large state in RocksDB (incremental checkpoints to S3).
2. **End-to-End Transactional Boundaries**: Committing Kafka offsets *atomically* with PostgreSQL writes requires `KafkaProducer.sendOffsetsToTransaction()` — a subtle but critical API. Missing this causes duplicates or gaps.
3. **Rebalance Without Duplicates**: Cooperative sticky assignor + incremental checkpoints + transactional offsets ensure rebalances don't cause reprocessing. The "process → dedup → sink → commit offset" order is essential.
4. **Schema Evolution Without Poison Pills**: Backward/forward compatibility enforced at registry; consumers handle unknown fields gracefully; DLQ isolates deserialization failures.
5. **Operational Complexity of Exactly-Once**: Many moving parts (transaction coordinator, CDC, checkpoints, dedup stores). Requires comprehensive observability (lag, latency, abort rates, checkpoint health) and runbooks.

### Key Trade-offs
| Sacrificed | Gained |
|------------|--------|
| **Latency (~15-20% overhead)** | Exactly-once correctness (no duplicate charges, no lost orders) |
| **Operational complexity** | Auditability, replayability, debugging via event log |
| **Availability during partition** (CP) | Consistency (zero data loss, no duplicates) |
| **Cost (Redis + RocksDB + 3× replication)** | Correctness at scale; cheaper than business impact of duplicates |
| **Cross-region exactly-once** | Simplicity; accept eventual consistency for DR |

### Potential Follow-up Questions
1. **"How would you handle exactly-once for a non-idempotent external API (e.g., sending email)?"** → Idempotency key passed to API; if API doesn't support it, use "at-least-once + deduplication log + manual reconciliation" pattern.
2. **"What if the deduplication window (7 days) isn't enough?"** → Extend Kafka retention; use compacted topics for key-based dedup; rebuild dedup state from log on replay.
3. **"How does Flink's checkpoint interact with Kafka transactions?"** → Flink checkpoints Kafka offsets *inside* its snapshot; on restore, Flink resets consumer to checkpointed offset and resumes. The Kafka transaction for offset commit is separate from Flink's checkpoint.
4. **"What happens if the transaction coordinator fails mid-commit?"** → New coordinator elected from `__transaction_state` topic; recovers by reading commit/abort markers; fences old producer via epoch bump.
5. **"How do you test exactly-once guarantees?"** → Chaos testing: kill brokers, consumers, network partitions; inject duplicates; verify sink state matches event count; use Jepsen-style testing.
6. **"When would you NOT use exactly-once?"** → High-throughput, low-value events (metrics, clicks) where duplicates are tolerable; latency-critical paths where 20% overhead is unacceptable; fire-and-forget notifications.

---

*Document Version: 1.0*  
*Generated: 2026-12-05*  
*Template: Generic_format.md v1.0*  
*Sources: grokking-system-design (idempotency, distributed-transactions, event-sourcing-cqrs, kafka, flink), awesome-system-design (multi-step-processes, queues-and-kafka, auth-system), system-design-explainer/NOTES.md, system-design-primer*