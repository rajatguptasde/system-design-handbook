# System Design: Pub/Sub Notification Broker

## 1. Problem Understanding

### Problem Statement
Design a scalable, durable, and multi-tenant publish-subscribe notification broker that allows producers to publish events to topics and consumers to subscribe to those topics for asynchronous event delivery. The broker must support high throughput (millions of messages/second), message replay, exactly-once semantics, schema evolution, and flexible delivery patterns (push/pull).

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **What is the primary use case?** | General-purpose event backbone for microservices: order events, user activity, analytics pipelines, notification fan-out, audit logs |
| **Who are the producers/consumers?** | Internal services (microservices, serverless functions), external partners (webhooks), batch/stream processors |
| **What delivery guarantees are required?** | At-least-once by default; exactly-once for critical paths (payments, inventory) via idempotent consumers + transactional outbox |
| **Is message ordering required?** | Per-key ordering (e.g., order_id, user_id); global ordering not required |
| **What is the retention requirement?** | 7 days default; up to 90 days for audit; compacted topics for latest-state lookup |
| **Multi-tenancy model?** | Shared infrastructure with logical isolation (tenant IDs in topic names, quotas, encryption keys) |
| **Schema management?** | Mandatory schema registry (Avro/Protobuf) with backward/forward compatibility enforcement |
| **Cross-region replication?** | Active-active for disaster recovery; mirror topics across regions |

### Scope & Assumptions
| In Scope | Out of Scope |
|----------|--------------|
| Topic/partition management | Message transformation/ETL (handled by stream processors) |
| Producer/consumer APIs (REST, gRPC, SDKs) | Complex event processing (CEP) rules engine |
| Schema registry with compatibility checks | Business logic workflows (use Step Functions/Temporal) |
| Consumer groups, offset management | Long-term cold storage (archive to S3/Glacier separately) |
| Dead-letter queues, retry policies | Push notifications to mobile devices (FCM/APNs integration separate) |
| Monitoring, alerting, tracing | Custom protocol support (MQTT, AMQP — use protocol adapters) |
| Multi-region replication (MirrorMaker) | |

### Actors / User Roles
| Actor | Responsibilities |
|-------|------------------|
| **Service Producer** | Publishes domain events (OrderCreated, PaymentCompleted) to topics |
| **Stream Consumer** | Processes events in consumer groups (analytics, indexing, notifications) |
| **Platform Operator** | Manages topics, partitions, quotas, retention, schema evolution |
| **Security Admin** | Configures IAM policies, encryption keys, network access |
| **External Partner** | Consumes via webhook push or pull API (rate-limited, authenticated) |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | Create/delete/configure topics with partition count, retention, cleanup policy | P0 |
| FR-2 | Publish messages to a topic with optional key (for partitioning) and headers | P0 |
| FR-3 | Subscribe to topics via consumer groups; each message delivered to one consumer per group | P0 |
| FR-4 | Support consumer offset management (auto-commit, manual commit, reset to timestamp) | P0 |
| FR-5 | Message replay: seek to offset, timestamp, or beginning/end of partition | P0 |
| FR-6 | Schema registry: register, validate, evolve schemas (Avro/Protobuf/JSON Schema) | P0 |
| FR-7 | Dead-letter queue (DLQ) with configurable retry count, backoff, and max retries | P0 |
| FR-8 | Message filtering: consumers receive only messages matching predicate (attributes/headers) | P1 |
| FR-9 | Exactly-once semantics via transactional producer + idempotent consumer | P1 |
| FR-10 | Multi-tenant quotas: max topics, partitions, throughput, storage per tenant | P1 |
| FR-11 | Cross-region replication (active-active or active-passive) | P2 |
| FR-12 | Log compaction for key-based latest-value retention | P2 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR-1 | **Publish latency (p99)** | < 10 ms (async ack), < 50 ms (acks=all) |
| NFR-2 | **End-to-end latency (produce → consume)** | < 100 ms (p99) for same-region |
| NFR-3 | **Throughput** | 10M messages/sec ingest; 50M messages/sec consume |
| NFR-4 | **Availability** | 99.99% (multi-AZ); 99.999% with cross-region |
| NFR-5 | **Durability** | No acknowledged message loss (acks=all, min.insync.replicas=2) |
| NFR-6 | **Retention compliance** | Configurable 1 hour – 7 years; compaction for GDPR right-to-be-forgotten |
| NFR-7 | **Scalability** | Horizontal: add partitions/brokers without downtime |
| NFR-8 | **Security** | TLS 1.3 in transit; AES-256 at rest; IAM authN/authZ; audit logging |
| NFR-9 | **Schema compatibility** | Enforce BACKWARD, FORWARD, FULL, or NONE per subject |
| NFR-10 | **Operational simplicity** | Managed service (AWS MSK) preferred; self-managed only if required |

### Out of Scope
- Message transformation, enrichment, or routing logic (use Kafka Streams/Flink/EventBridge)
- Long-term cold storage tiering (archive to S3 via separate pipeline)
- Mobile push notification delivery (FCM/APNs) — broker delivers to notification service
- Custom protocol gateways (MQTT, AMQP, STOMP) — deploy protocol adapters separately
- Business workflow orchestration (use Step Functions, Temporal, or Cadence)

---

## 3. Capacity Estimation

### Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Tenants** | 1,000 | Multi-tenant SaaS platform |
| **Topics per tenant** | 50 avg | Domain events + internal topics |
| **Total topics** | 50,000 | 1,000 × 50 |
| **Partitions per topic** | 24 avg | 6 brokers × 4 AZs; allows 24-way parallelism |
| **Total partitions** | 1.2M | 50,000 × 24 |
| **Peak publish rate** | 10M msg/sec | Black Friday / flash sale events |
| **Average publish rate** | 2M msg/sec | Daily steady state |
| **Peak consume rate** | 50M msg/sec | Fan-out: 1 event → 5 consumer groups avg |
| **Message size (avg)** | 2 KB | JSON/Avro payload + headers |
| **Message size (p99)** | 100 KB | Large payloads (document events) |

### Read / Write Ratio
- **Write-heavy**: 1:25 (publish:consume) due to fan-out
- Each published message consumed by ~5 consumer groups on average
- Read amplification from replay, rebalancing, and mirror topics

### Storage Estimation
| Parameter | Calculation | Result |
|-----------|-------------|--------|
| **Daily ingress** | 2M msg/sec × 2 KB × 86,400 sec | ~345 TB/day (raw) |
| **Compression (Snappy/Zstd)** | 3:1 typical for JSON/Avro | ~115 TB/day compressed |
| **Retention (7 days default)** | 115 TB × 7 | ~805 TB hot storage |
| **Retention (90 days audit)** | 115 TB × 90 | ~10.3 PB warm storage (tiered) |
| **Replication factor 3** | × 3 | ~2.4 PB (7-day) / ~31 PB (90-day) |
| **Index/offset overhead** | ~10% | +240 TB / +3.1 PB |
| **Total (7-day default)** | | **~2.6 PB** |
| **Total (with 90-day audit topics)** | | **~34 PB** |

> **Key Observation**: Tiered storage (Kafka Tiered Storage / MSK Tiered Storage) is mandatory. Hot data (last 7 days) on NVMe/GP3; cold data on S3. Only ~10% of partitions are actively written; the rest are read-only for replay.

### Bandwidth Estimation
| Direction | Calculation | Result |
|-----------|-------------|--------|
| **Ingress (produce)** | 10M msg/sec × 2 KB × 3 (replication) | 60 GB/sec peak |
| **Egress (consume)** | 50M msg/sec × 2 KB | 100 GB/sec peak |
| **Cross-AZ replication** | 60 GB/sec × 2 (inter-AZ) | 120 GB/sec |
| **Cross-region mirror** | 10% of traffic | 6 GB/sec |

> **Key Observation**: Network is the primary bottleneck. Use placement groups, enhanced networking, and compress at producer (Snappy/Zstd). MSK with EBS GP3 provides 1.6 GB/sec per volume; need ~40 volumes per broker for peak.

### Partition Sizing
- **Target partition size**: 10–50 GB (balance rebalance time vs. parallelism)
- **Partitions per broker**: 4,000 max (MSK limit); 100,000 per cluster
- **Brokers needed**: 1.2M partitions / 4,000 = 300 brokers (for 50K topics × 24 partitions)
- **Practical approach**: Start with 24 partitions/topic; scale partitions per topic independently (add partitions, not brokers)

---

## 4. API Design

### Core Endpoints (REST/gRPC)

#### Topic Management
```
POST   /v1/topics                          # Create topic
GET    /v1/topics                          # List topics (paginated, filter by tenant)
GET    /v1/topics/{topic_name}             # Get topic config
PUT    /v1/topics/{topic_name}             # Update topic config (partitions, retention)
DELETE /v1/topics/{topic_name}             # Delete topic (soft delete with grace period)
POST   /v1/topics/{topic_name}/partitions  # Add partitions (increase only)
```

#### Schema Registry
```
POST   /v1/schemas                         # Register schema (subject, type, schema)
GET    /v1/schemas/subjects/{subject}/versions/latest  # Get latest schema
GET    /v1/schemas/subjects/{subject}/versions/{version}  # Get specific version
POST   /v1/schemas/subjects/{subject}/compatibility  # Test compatibility
PUT    /v1/schemas/subjects/{subject}/config         # Set compatibility level
```

#### Producer API
```
POST   /v1/topics/{topic_name}/messages          # Publish single message
POST   /v1/topics/{topic_name}/messages/batch    # Publish batch (up to 1MB)
POST   /v1/transactions/begin                    # Begin transaction
POST   /v1/transactions/{txn_id}/commit          # Commit transaction
POST   /v1/transactions/{txn_id}/abort           # Abort transaction
```

#### Consumer API
```
POST   /v1/consumer-groups                       # Create consumer group
GET    /v1/consumer-groups/{group_id}            # Get group metadata
POST   /v1/consumer-groups/{group_id}/subscribe  # Subscribe to topics/pattern
POST   /v1/consumer-groups/{group_id}/poll       # Poll for messages (long-poll)
POST   /v1/consumer-groups/{group_id}/commit     # Commit offsets
POST   /v1/consumer-groups/{group_id}/seek       # Seek to offset/timestamp
POST   /v1/consumer-groups/{group_id}/pause      # Pause consumption
POST   /v1/consumer-groups/{group_id}/resume     # Resume consumption
DELETE /v1/consumer-groups/{group_id}            # Delete group (with offset cleanup)
```

#### Dead Letter Queue
```
GET    /v1/topics/{topic_name}/dlq               # List DLQ messages
POST   /v1/topics/{topic_name}/dlq/{msg_id}/retry  # Retry single message
POST   /v1/topics/{topic_name}/dlq/replay        # Replay all DLQ messages
```

### Request / Response Examples

#### Publish Message
```json
// POST /v1/topics/orders/events/messages
{
  "key": "order-12345",
  "value": {
    "event_type": "OrderCreated",
    "order_id": "order-12345",
    "customer_id": "cust-789",
    "amount": 99.99,
    "currency": "USD",
    "items": [{"sku": "ABC", "qty": 2}]
  },
  "headers": {
    "trace_id": "abc-123-def",
    "source_service": "order-service",
    "schema_version": "3"
  },
  "idempotency_key": "idem-order-12345-create"  // Optional, for exactly-once
}
```

```json
// Response 202 Accepted
{
  "topic": "orders.events",
  "partition": 7,
  "offset": 142857,
  "timestamp": "2026-12-05T12:34:56.789Z"
}
```

#### Poll Messages
```json
// POST /v1/consumer-groups/analytics-group/poll
{
  "max_records": 500,
  "max_wait_ms": 5000,
  "filter": {
    "header_match": {"event_type": "OrderCreated"}
  }
}
```

```json
// Response 200 OK
{
  "records": [
    {
      "topic": "orders.events",
      "partition": 7,
      "offset": 142857,
      "key": "order-12345",
      "value": {...},
      "headers": {...},
      "timestamp": "2026-12-05T12:34:56.789Z"
    }
  ],
  "next_poll_token": "eyJvZmZzZXQiOjE0Mjg1OH0="
}
```

### Authentication / Authorization
| Layer | Mechanism |
|-------|-----------|
| **Transport** | mTLS (service mesh) or TLS 1.3 with ALPN |
| **Authentication** | IAM roles (AWS), OIDC tokens (external), SASL/SCRAM (legacy) |
| **Authorization** | Resource-based policies: `topic:publish`, `topic:consume`, `topic:manage`, `schema:read`, `schema:write` |
| **Tenant isolation** | Topic prefix enforcement (`tenant-{id}.*`); quota enforcement via API Gateway |

### Pagination / Filtering
- List APIs: `?page_token=&page_size=100&tenant_id=&prefix=`
- Consumer poll: `max_records` (1–10,000), `max_wait_ms` (0–30,000)
- Message filtering: Header-based (exact match, prefix, regex) — evaluated at broker to reduce network

### Idempotency
- **Producer**: `enable.idempotence=true` + `transactional.id` for exactly-once
- **Consumer**: Dedupe using `idempotency_key` header stored in consumer-side dedupe table (Redis/DynamoDB with TTL = retention + 1 day)
- **Broker**: Deduplication via producer ID + sequence number per partition (Kafka native)

### Error Handling
| HTTP Code | Error Code | Meaning | Retryable |
|-----------|------------|---------|-----------|
| 400 | `INVALID_SCHEMA` | Payload fails schema validation | No |
| 400 | `INVALID_PARTITION_KEY` | Key serialization failed | No |
| 401 | `UNAUTHENTICATED` | Invalid/missing credentials | No |
| 403 | `FORBIDDEN` | Insufficient permissions | No |
| 404 | `TOPIC_NOT_FOUND` | Topic doesn't exist | No |
| 409 | `SCHEMA_INCOMPATIBLE` | New schema violates compatibility | No |
| 413 | `MESSAGE_TOO_LARGE` | Exceeds `max.message.bytes` | No |
| 429 | `QUOTA_EXCEEDED` | Tenant/broker quota exceeded | Yes (backoff) |
| 500 | `BROKER_UNAVAILABLE` | Leader not available | Yes |
| 503 | `NOT_ENOUGH_REPLICAS` | `min.insync.replicas` not met | Yes |
| 504 | `REQUEST_TIMEOUT` | Operation timed out | Yes |

---

## 5. Data Model & Database Design

### Core Entities

```mermaid
erDiagram
    TENANT ||--o{ TOPIC : owns
    TOPIC ||--o{ PARTITION : contains
    TOPIC ||--o{ SUBSCRIPTION : has
    PARTITION ||--o{ MESSAGE : stores
    CONSUMER_GROUP ||--o{ SUBSCRIPTION : subscribes
    CONSUMER_GROUP ||--o{ OFFSET : tracks
    MESSAGE ||--o{ HEADER : has
    SCHEMA ||--o{ TOPIC : validates
    SCHEMA_VERSION }|--|| SCHEMA : versions
    DLQ_MESSAGE }|--|| MESSAGE : derived_from
```

### Entity Definitions

| Entity | Key Attributes | Storage |
|--------|----------------|---------|
| **Tenant** | `tenant_id` (PK), `name`, `tier`, `quotas`, `encryption_key_arn`, `created_at` | DynamoDB (PK: tenant_id) |
| **Topic** | `topic_id` (PK), `tenant_id`, `name`, `partition_count`, `retention_ms`, `retention_bytes`, `cleanup_policy` (delete/compact), `compression_type`, `min_insync_replicas`, `created_at` | DynamoDB (PK: topic_id, GSI: tenant_id) |
| **Partition** | `partition_id` (PK), `topic_id`, `partition_number`, `leader_broker_id`, `replica_broker_ids`, `isr_list`, `start_offset`, `end_offset`, `size_bytes` | ZooKeeper/KRaft metadata + MSK managed |
| **Message** | `offset` (PK within partition), `key`, `value` (bytes), `headers[]`, `timestamp`, `producer_id`, `sequence`, `transactional` | Kafka log segments (immutable files on EBS/S3) |
| **Subscription** | `subscription_id` (PK), `topic_id`, `consumer_group_id`, `filter_expression`, `delivery_mode` (push/pull), `push_endpoint`, `ack_deadline_sec` | DynamoDB (PK: subscription_id) |
| **ConsumerGroup** | `group_id` (PK), `tenant_id`, `protocol` (consumer/kafka), `state` (Empty/PreparingRebalance/CompletingRebalance/Stable/Dead), `generation_id`, `protocol_type` | Kafka `__consumer_offsets` topic + DynamoDB for metadata |
| **Offset** | `group_id`, `topic_id`, `partition_number` (composite PK), `offset`, `metadata`, `commit_timestamp` | Kafka `__consumer_offsets` (compacted topic) |
| **Schema** | `subject` (PK), `schema_type` (AVRO/PROTOBUF/JSON), `compatibility` (BACKWARD/FORWARD/FULL/NONE), `owner_tenant_id` | Schema Registry (PostgreSQL backend) |
| **SchemaVersion** | `subject`, `version` (composite PK), `schema_id` (global), `schema_definition`, `referenced_schemas[]` | Schema Registry (PostgreSQL) |
| **DLQMessage** | `dlq_id` (PK), `original_topic`, `original_partition`, `original_offset`, `failure_reason`, `retry_count`, `first_failure_at`, `last_failure_at`, `payload` | DynamoDB (PK: dlq_id, GSI: original_topic) |

### Database Selection Justification

| Data Type | Store | Rationale |
|-----------|-------|-----------|
| **Message log (immutable, append-only, high throughput)** | **Apache Kafka / AWS MSK** | Partitioned commit log; sequential I/O; zero-copy reads; native replication; consumer groups; exactly-once; tiered storage to S3 |
| **Schema registry (relational, versioned, ACID)** | **PostgreSQL (RDS/Aurora)** | Complex queries (compatibility checks, lineage); ACID for schema evolution; low write volume |
| **Tenant/Topic/Subscription metadata (key-value, low latency)** | **DynamoDB** | Single-digit ms latency; auto-scaling; TTL for cleanup; global tables for multi-region |
| **Consumer offsets (high write, compacted)** | **Kafka `__consumer_offsets` topic** | Native integration; compacted by group+topic+partition; replayable |
| **DLQ messages (random access, retry tracking)** | **DynamoDB** | Per-message retry state; TTL for auto-expiry; query by topic/failure reason |
| **Audit logs / compliance** | **S3 + Athena / OpenSearch** | Immutable; cost-effective; queryable for investigations |

### Schema Design (DynamoDB Tables)

#### Tenants Table
```json
{
  "TableName": "pubsub-tenants",
  "KeySchema": [{"AttributeName": "tenant_id", "KeyType": "HASH"}],
  "AttributeDefinitions": [{"AttributeName": "tenant_id", "AttributeType": "S"}],
  "BillingMode": "PAY_PER_REQUEST",
  "TTL": {"AttributeName": "expires_at", "Enabled": true}
}
```
Item: `{tenant_id, name, tier, quotas: {max_topics, max_partitions, max_throughput_mbps, max_storage_gb}, encryption_key_arn, created_at, status}`

#### Topics Table
```json
{
  "TableName": "pubsub-topics",
  "KeySchema": [{"AttributeName": "topic_id", "KeyType": "HASH"}],
  "AttributeDefinitions": [
    {"AttributeName": "topic_id", "AttributeType": "S"},
    {"AttributeName": "tenant_id", "AttributeType": "S"}
  ],
  "GlobalSecondaryIndexes": [{
    "IndexName": "tenant-id-index",
    "KeySchema": [{"AttributeName": "tenant_id", "KeyType": "HASH"}],
    "Projection": {"ProjectionType": "ALL"}
  }],
  "BillingMode": "PAY_PER_REQUEST"
}
```
Item: `{topic_id, tenant_id, name, partition_count, retention_ms, retention_bytes, cleanup_policy, compression_type, min_insync_replicas, status, created_at, updated_at}`

#### Subscriptions Table
```json
{
  "TableName": "pubsub-subscriptions",
  "KeySchema": [{"AttributeName": "subscription_id", "KeyType": "HASH"}],
  "AttributeDefinitions": [
    {"AttributeName": "subscription_id", "AttributeType": "S"},
    {"AttributeName": "topic_id", "AttributeType": "S"},
    {"AttributeName": "consumer_group_id", "AttributeType": "S"}
  ],
  "GlobalSecondaryIndexes": [
    {"IndexName": "topic-id-index", "KeySchema": [{"AttributeName": "topic_id", "KeyType": "HASH"}], "Projection": {"ProjectionType": "ALL"}},
    {"IndexName": "consumer-group-index", "KeySchema": [{"AttributeName": "consumer_group_id", "KeyType": "HASH"}], "Projection": {"ProjectionType": "ALL"}}
  ],
  "BillingMode": "PAY_PER_REQUEST"
}
```

#### DLQ Table
```json
{
  "TableName": "pubsub-dlq",
  "KeySchema": [{"AttributeName": "dlq_id", "KeyType": "HASH"}],
  "AttributeDefinitions": [
    {"AttributeName": "dlq_id", "AttributeType": "S"},
    {"AttributeName": "original_topic", "AttributeType": "S"},
    {"AttributeName": "tenant_id", "AttributeType": "S"}
  ],
  "GlobalSecondaryIndexes": [
    {"IndexName": "topic-index", "KeySchema": [{"AttributeName": "original_topic", "KeyType": "HASH"}], "Projection": {"ProjectionType": "ALL"}},
    {"IndexName": "tenant-index", "KeySchema": [{"AttributeName": "tenant_id", "KeyType": "HASH"}], "Projection": {"ProjectionType": "ALL"}}
  ],
  "TTL": {"AttributeName": "expires_at", "Enabled": true},
  "BillingMode": "PAY_PER_REQUEST"
}
```

### Indexing Strategy
| Query Pattern | Index |
|---------------|-------|
| List topics by tenant | GSI: `tenant_id` (Topics table) |
| Get subscriptions for topic | GSI: `topic_id` (Subscriptions table) |
| Get subscriptions for consumer group | GSI: `consumer_group_id` (Subscriptions table) |
| Query DLQ by topic | GSI: `original_topic` (DLQ table) |
| Query DLQ by tenant | GSI: `tenant_id` (DLQ table) |
| Schema lookup by subject | PK: `subject` (PostgreSQL) |
| Schema compatibility check | PK: `subject` + version ordering (PostgreSQL) |

### Partitioning / Sharding Strategy

| Layer | Strategy |
|-------|----------|
| **Kafka Partitions** | Hash of message key (`murmur2(key) % partition_count`); `null` key → round-robin with sticky partitioning |
| **Topic-level** | Each topic independently partitioned; partition count set at creation, can only increase |
| **Consumer Group** | Partitions assigned to consumers via cooperative sticky assignor (minimizes movement on rebalance) |
| **DynamoDB** | Natural partitioning by PK (`tenant_id`, `topic_id`, `subscription_id`); no hot keys expected |
| **Schema Registry** | Single PostgreSQL instance (low write volume); read replicas for scale |
| **Multi-region** | MirrorMaker 2 replicates topics across clusters; topic prefix `region-{code}.` for isolation |

### Data Lifecycle

| Policy | Implementation |
|--------|----------------|
| **Retention (time)** | `retention.ms` (default 7 days); segment rolling + deletion |
| **Retention (size)** | `retention.bytes` per partition; deletes oldest segments first |
| **Log compaction** | `cleanup.policy=compact`; keeps latest value per key; tombstones for deletes |
| **Tiered storage** | MSK Tiered Storage / Kafka Tiered Storage: offload segments > 7 days to S3 (Glacier IR for 90-day) |
| **DLQ retention** | 30 days default; TTL in DynamoDB; manual replay or purge |
| **Schema versions** | Never deleted; compatibility enforced on register; soft-delete via `deleted=true` flag |
| **Consumer offsets** | `__consumer_offsets` compacted; expires after `offsets.retention.minutes` (default 24h) for inactive groups |
| **GDPR / Right to be forgotten** | Compact topic with tombstone for user key; purge from DLQ; schema registry no PII |

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph Producers
        P1[Service A\n(Order Service)]
        P2[Service B\n(Payment Service)]
        P3[External Partner\n(Webhook)]
    end

    subgraph ClientLayer[Client SDKs / Protocol Adapters]
        SDK1[Java/Go/Python SDK]
        SDK2[REST/gRPC Gateway]
        SDK3[MQTT/AMQP Adapter]
    end

    subgraph Ingress[Ingress Layer]
        LB[Load Balancer\n(Layer 7)]
        GW[API Gateway\n(Auth, Rate Limit, Schema Validation)]
    end

    subgraph BrokerCluster[Broker Cluster]
        direction TB
        ZK[(Metadata Store\nZooKeeper / KRaft)]
        
        subgraph BrokerAZ1[AZ-1]
            B1[Broker 1\nPartitions: 0,3,6...]
            B2[Broker 2\nPartitions: 1,4,7...]
        end
        
        subgraph BrokerAZ2[AZ-2]
            B3[Broker 3\nPartitions: 2,5,8...]
            B4[Broker 4\nPartitions: 0,3,6... (Replica)]
        end
        
        subgraph BrokerAZ3[AZ-3]
            B5[Broker 5\nPartitions: 1,4,7... (Replica)]
            B6[Broker 6\nPartitions: 2,5,8... (Replica)]
        end
    end

    subgraph Storage[Storage Layer]
        EBS[(Local NVMe / EBS GP3\nHot Data: 7 days)]
        S3[(Object Storage\nTiered: 90 days + Archive)]
    end

    subgraph Consumers
        CG1[Consumer Group: Analytics\n(Flink/Spark)]
        CG2[Consumer Group: Notifications\n(Lambda/ECS)]
        CG3[Consumer Group: Search Index\n(OpenSearch)]
        CG4[Consumer Group: Audit\n(S3 Sink)]
    end

    subgraph ControlPlane[Control Plane]
        CM[Cluster Manager\n(Topic/Partition Mgmt)]
        SR[Schema Registry\n(PostgreSQL)]
        QM[Quota Manager\n(DynamoDB)]
        DLQ[Dead Letter Queue\n(DynamoDB + S3)]
    end

    subgraph Observability[Observability]
        CW[Metrics\n(CloudWatch/Prometheus)]
        XL[Distributed Tracing\n(X-Ray/Jaeger)]
        AL[Alerting\n(PagerDuty/Slack)]
        LG[Structured Logging\n(ELK/Loki)]
    end

    P1 --> SDK1
    P2 --> SDK1
    P3 --> SDK3
    SDK1 --> LB
    SDK2 --> LB
    SDK3 --> LB
    LB --> GW
    GW --> B1
    GW --> B2
    GW --> B3
    
    B1 <--> ZK
    B2 <--> ZK
    B3 <--> ZK
    B4 <--> ZK
    B5 <--> ZK
    B6 <--> ZK
    
    B1 --> EBS
    B2 --> EBS
    B3 --> EBS
    B4 --> EBS
    B5 --> EBS
    B6 --> EBS
    
    EBS --> S3
    
    B1 --> CG1
    B2 --> CG2
    B3 --> CG3
    B4 --> CG4
    
    CM --> ZK
    CM --> B1
    CM --> B2
    SR --> GW
    QM --> GW
    DLQ --> B1
    
    B1 --> CW
    B1 --> XL
    B1 --> LG
    CG1 --> CW
    CG1 --> XL
```

### AWS-Specific Architecture Diagram

```mermaid
graph TB
    subgraph Producers
        P1[Order Service\n(ECS Fargate)]
        P2[Payment Service\n(Lambda)]
        P3[External Partner\n(API Gateway + WAF)]
    end

    subgraph Ingress[Ingress Layer]
        NLB[Network Load Balancer\n(Cross-zone, TLS termination)]
        APIGW[API Gateway\n(REST/gRPC, AuthZ, Rate Limit)]
        VPC[VPC Endpoints\n(Interface: MSK, Schema Registry)]
    end

    subgraph MSKCluster[AWS MSK Cluster (Provisioned/Serverless)]
        direction TB
        subgraph AZ1[us-east-1a]
            B1[Broker 1\n(m7g.large/kafka.m7g)]
            B4[Broker 4 (Replica)]
        end
        subgraph AZ2[us-east-1b]
            B2[Broker 2]
            B5[Broker 5 (Replica)]
        end
        subgraph AZ3[us-east-1c]
            B3[Broker 3]
            B6[Broker 6 (Replica)]
        end
        KRaft[KRaft Controller Quorum\n(3 controllers)]
        TieredStorage[(Tiered Storage\nEBS GP3 → S3 Standard-IA → Glacier IR)]
    end

    subgraph SchemaRegistry[Schema Registry]
        SR[Schema Registry\n(ECS Fargate + RDS PostgreSQL)]
        SRCache[ElastiCache Redis\n(Schema caching)]
    end

    subgraph Consumers
        CG1[Analytics Consumer\n(EMR Serverless / Flink)]
        CG2[Notification Consumer\n(Lambda + SQS DLQ)]
        CG3[Search Index Consumer\n(OpenSearch Ingestion)]
        CG4[Audit Consumer\n(Kinesis Firehose → S3)]
        CG5[Partner Webhook\n(EventBridge → Lambda → HTTPS)]
    end

    subgraph ControlPlane[Control Plane]
        CM[Custom Controller\n(ECS Fargate)]
        QM[Quota Manager\n(DynamoDB + Lambda)]
        DLQMgr[DLQ Manager\n(Step Functions + Lambda)]
        MirrorMaker[MirrorMaker 2\n(EC2/ECS for cross-region)]
    end

    subgraph Security[Security & Auth]
        IAM[IAM Policies\n(Topic-level RBAC)]
        KMS[KMS Keys\n(Per-tenant encryption)]
        Secrets[Secrets Manager\n(SASL/SCRAM credentials)]
        ACM[ACM\n(TLS Certificates)]
    end

    subgraph Observability[Observability]
        CW[CloudWatch Metrics\n(MSK, Lambda, ECS)]
        XRay[AWS X-Ray\n(Distributed Tracing)]
        CL[CloudWatch Logs\n(Structured JSON)]
        SNS[SNS Alerts\n(PagerDuty/Slack/Email)]
        EV[EventBridge\n(Audit Events)]
    end

    P1 --> NLB
    P2 --> NLB
    P3 --> APIGW
    NLB --> B1
    NLB --> B2
    NLB --> B3
    APIGW --> VPC
    VPC --> B1
    VPC --> B2
    VPC --> B3
    
    B1 <--> KRaft
    B2 <--> KRaft
    B3 <--> KRaft
    B4 <--> KRaft
    B5 <--> KRaft
    B6 <--> KRaft
    
    B1 --> TieredStorage
    B2 --> TieredStorage
    B3 --> TieredStorage
    
    SR --> SRCache
    SR --> RDS[(RDS PostgreSQL\nMulti-AZ)]
    
    B1 --> CG1
    B2 --> CG2
    B3 --> CG3
    B4 --> CG4
    B5 --> CG5
    
    CM --> KRaft
    CM --> QM
    QM --> DDB[(DynamoDB\nQuotas, Topics, Subscriptions)]
    DLQMgr --> DDB
    DLQMgr --> S3DLQ[(S3 DLQ Archive)]
    MirrorMaker --> B1
    MirrorMaker --> MSKWest[MSK us-west-2]
    
    IAM --> APIGW
    IAM --> NLB
    KMS --> B1
    KMS --> B2
    KMS --> B3
    Secrets --> APIGW
    ACM --> NLB
    ACM --> APIGW
    
    B1 --> CW
    B1 --> XRay
    B1 --> CL
    CG1 --> CW
    CG1 --> XRay
    CM --> EV
    EV --> SNS
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | AuthN/AuthZ, rate limiting, request validation, schema check, protocol translation | AWS API Gateway (REST/gRPC) + Lambda authorizers |
| **Network Load Balancer** | TLS termination, cross-AZ load balancing, static IPs for producers | AWS NLB (Layer 4, preserves source IP) |
| **MSK Brokers** | Message storage, replication, partition leadership, consumer group coordination | AWS MSK (Kafka 3.6+), KRaft mode, Tiered Storage |
| **KRaft Controllers** | Metadata management (topics, partitions, leadership), no ZooKeeper dependency | Built-in Kafka KRaft (3 controllers) |
| **Schema Registry** | Schema registration, validation, compatibility enforcement, caching | Confluent Schema Registry on ECS Fargate + RDS PostgreSQL |
| **ElastiCache Redis** | Schema cache (L2), consumer group metadata cache, rate limit counters | ElastiCache Redis Cluster (multi-AZ) |
| **Consumer Groups** | Offset management, rebalancing, partition assignment | Kafka native (`__consumer_offsets` topic) |
| **Tiered Storage** | Hot data on EBS GP3 (7 days), warm on S3 Standard-IA (90 days), cold on Glacier IR | MSK Tiered Storage / Kafka Tiered Storage |
| **MirrorMaker 2** | Cross-region replication (active-active), topic rename/prefix, offset translation | MirrorMaker 2 on ECS/EC2 |
| **DLQ Manager** | Retry with exponential backoff, max retries, manual replay, alerting | Step Functions + Lambda + DynamoDB + S3 |
| **Quota Manager** | Tenant-level throughput, storage, partition quotas; enforcement at API Gateway | DynamoDB + Lambda (token bucket) |
| **Observability** | Metrics, logs, traces, alerts, audit | CloudWatch, X-Ray, EventBridge, SNS |

### Communication Patterns

| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| Producer → Broker | Async request/response (fire-and-forget or wait-for-ack) | Kafka protocol (TCP) / HTTP (gateway) | < 10 ms (async), < 50 ms (acks=all) |
| Broker → Consumer | Long-poll (consumer pulls) | Kafka protocol (TCP) | < 100 ms end-to-end |
| Consumer → Broker (offset commit) | Async (auto) / Sync (manual) | Kafka protocol | < 5 ms |
| Schema Registry ↔ Producer/Consumer | Sync request/response | HTTP/2 (gRPC) | < 20 ms (cached), < 50 ms (uncached) |
| Control Plane → Brokers | Async (controller → broker) | Kafka protocol (KRaft) | < 100 ms |
| MirrorMaker → Remote Cluster | Async replication | Kafka protocol (cross-region) | < 500 ms (inter-region) |
| DLQ → Retry Processor | Event-driven (poll) | SQS / Kafka | Configurable (min 1 min) |

### Request / Data Flow

#### Happy Path: Publish → Consume
```
1. Producer SDK serializes message (Avro) using schema from Registry (cached)
2. Producer sends ProduceRequest to NLB → Broker (leader for partition)
3. Broker validates: schema ID matches, size < max, quota not exceeded
4. Broker appends to partition log (page cache), replicates to ISR
5. Broker responds with (partition, offset) when acks satisfied
6. Consumer polls; Broker returns FetchResponse with batches
7. Consumer processes, commits offset (auto or manual)
8. Offset written to __consumer_offsets (compacted topic)
```

#### Schema Registration Flow
```
1. Producer attempts to serialize with new schema
2. Schema Registry checks compatibility against latest version (BACKWARD default)
3. If compatible: registers new version, returns schema ID
4. Producer caches schema ID → includes in message header
5. Consumer fetches schema by ID from Registry (cached) for deserialization
```

#### Rebalance Flow (Cooperative Sticky Assignor)
```
1. Consumer joins/leaves/fails → sends JoinGroup to coordinator
2. Coordinator computes new assignment (minimizes partition movement)
3. Coordinator sends SyncGroup with new assignment
4. Consumers revoke only moved partitions (not all)
5. Consumers fetch from new partitions; commit offsets
```

#### DLQ Flow
```
1. Consumer fails processing (exception, timeout, max retries)
2. Consumer sends to DLQ topic (or broker auto-DLQ on max retries)
3. DLQ Manager (Step Functions) picks up:
   - Waits backoff (exponential: 1m, 2m, 4m, 8m, 16m)
   - Retries up to max_attempts (default 5)
   - On success: commits original offset, deletes DLQ entry
   - On final failure: archives to S3, alerts on-call
4. Operator can manual replay via API
```

### Technology Choices Justification

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Message backbone** | Apache Kafka (AWS MSK) | Industry standard for event streaming; replay; exactly-once; tiered storage; ecosystem |
| **Metadata** | KRaft (no ZooKeeper) | Simpler operations; no separate ZK cluster; Kafka 3.3+ stable |
| **Schema registry** | Confluent Schema Registry (self-managed on ECS) | Avro/Protobuf/JSON Schema; compatibility rules; Maven/Gradle plugins; widely adopted |
| **Metadata store (schemas)** | RDS PostgreSQL Multi-AZ | ACID for schema evolution; low write volume; point-in-time recovery |
| **Tenant/Topic metadata** | DynamoDB | Single-digit ms; auto-scaling; TTL; global tables for DR |
| **Consumer offsets** | Kafka `__consumer_offsets` | Native; compacted; no extra infrastructure |
| **DLQ storage** | DynamoDB + S3 | Random access for retry state; S3 for large payload archive |
| **Cross-region replication** | MirrorMaker 2 | Active-active; offset translation; topic filtering; exactly-once support |
| **Compute (consumers)** | Lambda (event-driven), ECS Fargate (long-running), EMR Serverless (analytics) | Match workload to compute model; serverless preferred |
| **Search indexing** | OpenSearch Ingestion | Managed pipeline from Kafka to OpenSearch |
| **Audit/Archive** | Kinesis Firehose → S3 → Athena | Serverless; compression; partitioning; SQL query |
| **Observability** | CloudWatch + X-Ray + EventBridge | Native AWS integration; correlated traces; cost-effective |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Publish with Exactly-Once Semantics

```mermaid
sequenceDiagram
    participant Prod as Producer
    participant SR as Schema Registry
    participant GW as API Gateway
    participant Broker as MSK Broker (Leader)
    participant ISR as In-Sync Replicas
    participant Cons as Consumer

    Prod->>SR: Get/Register Schema (Avro)
    SR-->>Prod: Schema ID (cached)
    Prod->>Prod: Serialize: [Magic Byte][Schema ID][Payload]
    Prod->>GW: HTTP POST /messages (with idempotency_key)
    GW->>GW: AuthZ, Rate Limit, Quota Check
    GW->>Broker: Kafka ProduceRequest (transactional)
    Note over Broker: Partition = hash(key) % partitions
    Broker->>Broker: Append to log (page cache)
    Broker->>ISR: Replicate to followers
    ISR-->>Broker: ACK (when min.insync.replicas met)
    Broker-->>GW: ProduceResponse (partition, offset)
    GW-->>Prod: 202 Accepted {partition, offset}
    
    Note over Cons: Consumer polls
    Cons->>Broker: FetchRequest (offset)
    Broker-->>Cons: FetchResponse (batch)
    Cons->>Cons: Deserialize (schema from Registry)
    Cons->>Cons: Process (idempotent: check dedupe table)
    Cons->>Broker: Commit Offset (transactional)
    Broker->>Broker: Write to __consumer_offsets
```

**Key Guarantees:**
- **Producer idempotence**: `enable.idempotence=true` + `transactional.id` → broker deduplicates by (PID, partition, sequence)
- **Transactional produce**: Multiple partitions + offset commit in single atomic transaction
- **Consumer idempotence**: Dedupe table (Redis/DynamoDB) keyed by `idempotency_key` or (topic, partition, offset)
- **Exactly-once = Idempotent Producer + Transactional Offset Commit + Idempotent Consumer**

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent producers to same partition** | Leader serializes appends; each gets monotonic offset |
| **Concurrent consumers in same group** | Partition assigned to exactly one consumer; rebalance on membership change |
| **Concurrent schema registration** | PostgreSQL row lock on `subject`; compatibility check in transaction |
| **Concurrent topic config updates** | DynamoDB conditional write (`expected_version`) |
| **Rebalance during consumption** | Cooperative sticky assignor: only revoke moved partitions; incremental rebalance |

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **Produce (acks=0)** | Eventual (fire-and-forget) | Lowest latency; possible loss |
| **Produce (acks=1)** | Leader durability | Leader ack; possible loss if leader fails before replication |
| **Produce (acks=all)** | **Strong** (within ISR) | All ISR replicas ack; no acknowledged loss if min.insync.replicas ≥ 2 |
| **Consume (auto-commit)** | At-least-once | Offset committed before processing; reprocess on crash |
| **Consume (manual commit)** | At-least-once / Exactly-once | Commit after processing; exactly-once with idempotent consumer |
| **Schema read** | Strong (cached) | Registry is source of truth; cache TTL = 10 min |
| **Offset read** | Strong | `__consumer_offsets` is compacted topic; latest value |

> **Design Decision**: Default `acks=all` with `min.insync.replicas=2` for all production topics. This provides strong durability with only one additional network hop (leader → follower).

### Caching Strategy

| Cache Layer | What | TTL | Invalidation |
|-------------|------|-----|--------------|
| **Producer SDK (local)** | Schema ID → Schema definition | 10 min | On serialization error (schema not found) |
| **ElastiCache Redis (L2)** | Schema ID → Schema definition | 1 hour | Schema Registry publishes invalidation event |
| **API Gateway** | Tenant quotas, topic config | 30 sec | DynamoDB Streams → Lambda → cache purge |
| **Consumer SDK** | Partition → Leader broker mapping | 30 sec | On `NotLeaderForPartition` error |
| **Schema Registry** | Compatibility check results | 5 min | On new schema version registration |

### Asynchronous Processing

| Component | Queue/Topic | Consumer | Retry Policy | DLQ |
|-----------|-------------|----------|--------------|-----|
| **Message ingestion** | Kafka topic (partitioned) | Broker (internal) | N/A (sync ack) | N/A |
| **Schema validation** | Sync (HTTP) | API Gateway | 3 retries, 100ms backoff | 400 error to producer |
| **DLQ retry** | `topic.dlq.retry` (Kafka) | Step Functions + Lambda | Exponential: 1m, 2m, 4m, 8m, 16m (max 5) | S3 archive + alert |
| **Cross-region mirror** | MirrorMaker internal topics | MirrorMaker 2 | Continuous; checkpoint every 10 sec | Alert on lag > 10 min |
| **Quota enforcement** | Token bucket (Redis) | API Gateway (sync) | N/A (reject at ingress) | 429 response |
| **Audit logging** | `audit.events` (Kafka) | Firehose → S3 | Batch 60 sec / 1 MB | N/A (best effort) |

### Failure Scenarios & Recovery

| Failure | Detection | Recovery | RTO | RPO |
|---------|-----------|----------|-----|-----|
| **Broker disk failure** | CloudWatch disk metrics, broker health check | MSK replaces broker; ISR reassignment; replica catches up from leader | < 5 min (MSK managed) | 0 (acks=all) |
| **AZ outage** | NLB health checks, CloudWatch | Remaining AZs serve traffic; ISR shrinks; new replicas elected | < 2 min | 0 (if min.insync.replicas=2 across AZs) |
| **Leader broker failure** | Controller detects missing heartbeat | Controller elects new leader from ISR; producers/consumers refresh metadata | < 10 sec | 0 (acks=all) |
| **Network partition** | Controller quorum loss (KRaft) | Minority partition steps down; majority continues | < 30 sec | 0 (majority) |
| **Consumer crash** | Heartbeat timeout (default 3 sec) | Rebalance; new consumer takes partitions; resumes from committed offset | < 30 sec | Uncommitted messages reprocessed |
| **Schema Registry DB failure** | RDS Multi-AZ failover | Automatic failover (< 60 sec); cached schemas serve reads | < 60 sec | 0 (schemas immutable) |
| **Producer idempotence violation** | Duplicate sequence number detected | Broker drops duplicate; returns existing offset | Immediate | 0 |
| **DLQ processing bug** | Alert on DLQ age > 1 hour | Manual replay after fix; Step Functions replay API | Manual | N/A |
| **Cross-region replication lag** | CloudWatch `ReplicationLag` metric | Alert at 5 min; auto-scale MirrorMaker tasks | < 10 min | Lag-dependent |

### Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **Network bandwidth (inter-broker replication)** | `ReplicationBytesOutPerSec` saturates NIC | Enable compression (Zstd); increase `replica.fetch.max.bytes`; use placement groups |
| **Hot partition (celebrity key)** | One partition lag >> others; consumer lag alerts | Increase partitions; use composite key; split topic; sticky partitioning |
| **Controller overload (metadata ops)** | Slow topic creation; rebalance delays | KRaft (no ZK); batch metadata ops; limit concurrent topic changes |
| **Schema Registry contention** | High latency on schema registration | Cache aggressively; batch compatibility checks; read replicas |
| **Consumer group rebalance storm** | Frequent rebalances; processing pauses | Static membership; cooperative assignor; increase `session.timeout.ms` |
| **DLQ backlog growth** | DLQ size > 10K messages | Alert; auto-scale retry workers; circuit breaker on downstream |
| **Tiered storage fetch latency** | Consume latency spikes for old data | Pre-fetch; keep 7 days hot; use S3 Express One Zone for warm tier |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Dimension | Scaling Mechanism | Trigger |
|-----------|-------------------|---------|
| **Throughput (partitions)** | Add partitions to topic (`alter --partitions`) | Partition lag > 10K messages or throughput > 70% capacity |
| **Broker count** | Add MSK broker nodes (storage + compute) | Broker CPU > 70%, disk > 70%, network > 70% |
| **Consumer parallelism** | Add consumers to group (up to partition count) | Consumer lag growing; `max.poll.interval.ms` exceeded |
| **Schema Registry** | Add ECS tasks (stateless) + RDS read replicas | CPU > 70%, latency p99 > 100ms |
| **API Gateway** | Auto-scales (managed) | N/A |
| **DLQ processors** | Step Functions concurrency + Lambda scaling | DLQ queue depth > 1000 |
| **MirrorMaker** | Add tasks (per topic/partition) | Replication lag > 5 min |

> **Partition Count Ceiling**: Max consumers per group = partition count. Over-partition (2-3x expected consumers) to allow growth. MSK limit: 100K partitions/cluster, 4K/broker.

### Load Balancing

| Layer | Strategy |
|-------|----------|
| **Producer → Broker** | NLB distributes TCP connections across brokers; producer SDK uses `bootstrap.servers` + metadata to find leader |
| **Partition leadership** | KRaft controller assigns leaders evenly across brokers/AZs; preferred leader election |
| **Consumer fetch** | Consumer connects directly to partition leader; no load balancer in path |
| **API Gateway** | Managed; distributes HTTP requests across Lambda/ECS backends |
| **Schema Registry** | ALB in front of ECS service; round-robin with least outstanding requests |

### Fault Tolerance

| Mechanism | Configuration |
|-----------|---------------|
| **Replication Factor** | 3 (across 3 AZs) |
| **Min In-Sync Replicas** | 2 (allows 1 broker loss without blocking writes) |
| **Broker Failure** | MSK auto-replaces; new broker catches up from ISR |
| **AZ Failure** | 2 AZs remain; ISR still has 2 replicas; writes continue |
| **Controller Failure** | KRaft: 3 controllers; majority (2) required; auto-failover |
| **Consumer Failure** | Heartbeat → rebalance; static membership avoids unnecessary rebalances |
| **Data Corruption** | CRC32C on every record; broker validates on read; tiered storage has S3 checksums |
| **Split Brain** | KRaft quorum (3 controllers); minority partition steps down |

### Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Single AZ)** | < 2 min | MSK multi-AZ; NLB cross-zone; consumer static membership |
| **RTO (Region)** | < 15 min | Active-active MirrorMaker 2; Route 53 failover; pre-warmed consumers in DR region |
| **RPO (Single AZ)** | 0 | `acks=all`, `min.insync.replicas=2` across AZs |
| **RPO (Region)** | < 1 min | MirrorMaker 2 sync replication; checkpoint every 10 sec |
| **Backup** | Continuous | Tiered storage to S3 (99.999999999% durability); cross-region replication |
| **Point-in-time Recovery** | Yes | Kafka log retention + tiered storage; Schema Registry PITR (RDS) |

**DR Strategy**: Active-active with MirrorMaker 2. Topics prefixed by region (`us-east-1.orders`, `us-west-2.orders`). Consumers in each region consume local prefix. On region failure, Route 53 fails over producers to healthy region; consumers resume from replicated offsets.

### Performance Optimization

| Optimization | Impact |
|--------------|--------|
| **Producer batching** | `linger.ms=5`, `batch.size=64KB` → 10x throughput vs single sends |
| **Compression** | Zstd level 3 → 3-4x size reduction; CPU cost < 5% |
| **Zero-copy transfer** | `sendfile` / `zero.copy.enable=true` → 30% CPU reduction |
| **Page cache utilization** | Sequential writes + reads from page cache → sub-ms latency |
| **Consumer fetch tuning** | `fetch.min.bytes=1MB`, `fetch.max.wait.ms=500` → fewer round trips |
| **Tiered storage** | Hot data on NVMe/GP3; cold on S3 → 80% cost reduction for 90-day retention |
| **Connection pooling** | Producer: 1 connection per broker; Consumer: 1 per partition leader |
| **Schema caching** | Local (10 min) + Redis (1 hour) → 99% cache hit rate |

---

## 9. Security & Data Protection

### Authentication
| Client Type | Mechanism |
|-------------|-----------|
| **Internal Services** | IAM roles (AWS) → SASL/OAUTHBEARER; mTLS via service mesh (App Mesh / Istio) |
| **External Partners** | API Keys (API Gateway) → mapped to IAM roles; OAuth 2.0 / OIDC |
| **Legacy Systems** | SASL/SCRAM (credentials in Secrets Manager) |
| **Schema Registry** | mTLS + IAM; mutual auth between Registry and clients |

### Authorization
| Resource | Policy Model | Example |
|----------|--------------|---------|
| **Topic** | Resource-based (like S3 bucket policy) | `{"Effect":"Allow","Principal":{"AWS":"arn:aws:iam::12345:role/ProducerRole"},"Action":["kafka:Produce"],"Resource":"arn:aws:kafka:us-east-1:12345:topic/orders/*"}` |
| **Consumer Group** | Group-based | `kafka:Consume` on `arn:aws:kafka:...:group/analytics-*` |
| **Schema Registry** | Subject-level | `schemas:Read` on `subject=orders-value` |
| **Admin Operations** | IAM policies | `kafka:CreateTopic`, `kafka:DeleteTopic`, `kafka:AlterConfig` |

**Tenant Isolation**: Topic names prefixed with `tenant-{id}.`; API Gateway enforces prefix match via Lambda authorizer. Quotas enforced per tenant in DynamoDB.

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.3 (all connections: producer, consumer, inter-broker, Schema Registry, API Gateway) |
| **At Rest (Kafka)** | AWS KMS (SSE-KMS) for EBS volumes; per-tenant KMS keys optional |
| **At Rest (Tiered Storage)** | S3 SSE-S3 (default) or SSE-KMS (per-tenant) |
| **At Rest (DynamoDB/RDS/Redis)** | AWS managed encryption (KMS) |
| **Schema Registry DB** | RDS encryption at rest + TLS in transit |

### PII / Sensitive Data
| Protection | Implementation |
|------------|----------------|
| **Data Minimization** | Producers encouraged to send event IDs only; consumers fetch details via API |
| **Field-level Encryption** | Schema Registry supports `ENCRYPT` transform for sensitive fields (PII, PCI) |
| **Key Management** | Per-tenant KMS keys; envelope encryption for field-level |
| **Retention** | PII topics: `cleanup.policy=compact` + short retention (24h) + GDPR purge API |
| **Access Logging** | All produce/consume/admin logged to CloudTrail + EventBridge |

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **Tenant noisy neighbor** | Per-tenant quotas (throughput, storage, partitions) enforced at API Gateway + broker |
| **Large message DoS** | `max.message.bytes=1MB` (configurable); reject at gateway |
| **Unauthenticated access** | All endpoints require auth; NLB security groups restrict to VPC endpoints |
| **Schema registry spam** | Rate limit schema registration (10/min/tenant); compatibility check required |
| **Consumer group hijacking** | Group ID must match tenant prefix; static membership prevents takeover |

### Audit Logging
| Event | Logged To | Retention |
|-------|-----------|-----------|
| Topic create/delete/alter | CloudTrail + EventBridge | 7 years |
| Schema register/evolve | CloudTrail + EventBridge | 7 years |
| Produce/consume (metadata only) | Kafka authorizer logs → CloudWatch | 90 days |
| Quota changes | DynamoDB Streams → EventBridge | 7 years |
| DLQ access/replay | Step Functions execution history | 90 days |
| Cross-region replication config | CloudTrail | 7 years |

---

## 10. Observability & Operations

### Metrics (Key SLIs)

| Category | Metric | Target | Alert Threshold |
|----------|--------|--------|-----------------|
| **Availability** | `ProduceSuccessRate` | > 99.99% | < 99.9% for 5 min |
| **Availability** | `ConsumeSuccessRate` | > 99.99% | < 99.9% for 5 min |
| **Latency** | `ProduceLatencyP99` | < 50 ms (acks=all) | > 100 ms for 5 min |
| **Latency** | `EndToEndLatencyP99` | < 500 ms | > 1 sec for 5 min |
| **Throughput** | `MessagesInPerSec` | N/A (capacity) | > 80% quota for 10 min |
| **Lag** | `ConsumerLagMax` (per group) | < 10,000 | > 100,000 for 10 min |
| **Lag** | `ReplicationLag` (MirrorMaker) | < 30 sec | > 5 min for 10 min |
| **Storage** | `DiskUsagePercent` | < 70% | > 80% for 15 min |
| **Storage** | `TieredStorageOffloadLag` | < 1 hour | > 4 hours |
| **Errors** | `ProduceErrorRate` | < 0.01% | > 0.1% for 5 min |
| **Errors** | `DLQSize` | < 1,000 | > 10,000 |
| **Schema** | `SchemaRegistryLatencyP99` | < 50 ms | > 200 ms |

### Logging
- **Format**: Structured JSON (ECS pattern)
- **Correlation IDs**: `trace_id` propagated via headers (W3C TraceContext)
- **Log Levels**: ERROR (failures), WARN (retries, throttling), INFO (key lifecycle), DEBUG (troubleshooting)
- **Key Fields**: `timestamp`, `level`, `service`, `tenant_id`, `topic`, `partition`, `offset`, `trace_id`, `span_id`, `message`
- **Destinations**: CloudWatch Logs (hot, 30 days) → S3 (cold, 7 years) → Athena queryable

### Distributed Tracing
| Span | Service | Attributes |
|------|---------|------------|
| `produce` | Producer SDK | `topic`, `partition`, `key`, `message_size`, `schema_id` |
| `validate_schema` | API Gateway | `schema_id`, `compatibility`, `latency_ms` |
| `append_log` | Broker | `partition`, `offset`, `isr_size`, `latency_ms` |
| `replicate` | Broker (follower) | `leader`, `partition`, `bytes`, `latency_ms` |
| `fetch` | Consumer | `topic`, `partition`, `offset`, `batch_size`, `lag` |
| `process` | Consumer App | `handler`, `duration_ms`, `success` |
| `commit_offset` | Consumer | `topic`, `partition`, `offset` |
| `dlq_retry` | Step Functions | `attempt`, `original_offset`, `error` |

**Implementation**: AWS X-Ray SDK in all services; Kafka client interceptors inject trace headers; sampling rate 10% (100% for errors).

### Alerting

| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| **BrokerDown** | Broker not reporting metrics > 2 min | P1 (Page) | `runbook-broker-down.md` |
| **ISRShrink** | `InSyncReplicas < min.insync.replicas` | P1 (Page) | `runbook-isr-shrink.md` |
| **ConsumerLagHigh** | `ConsumerLagMax > 100K` for 10 min | P2 (Ticket) | `runbook-consumer-lag.md` |
| **DiskSpaceCritical** | `DiskUsage > 85%` | P1 (Page) | `runbook-disk-space.md` |
| **DLQBacklog** | `DLQSize > 10K` | P2 (Ticket) | `runbook-dlq-backlog.md` |
| **ReplicationLagHigh** | `MirrorMakerLag > 5 min` | P2 (Ticket) | `runbook-replication-lag.md` |
| **SchemaRegistryDown** | Health check fails > 1 min | P1 (Page) | `runbook-schema-registry.md` |
| **QuotaExhausted** | Tenant at > 90% quota | P3 (Notify) | `runbook-quota-exhausted.md` |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Broker disk full** | `DiskUsage > 90%`; `LogDir` alerts | 1. Add storage (MSK: modify cluster) 2. Increase retention cleanup 3. Offload to tiered storage |
| **Consumer stuck (poison message)** | `ConsumerLag` growing; `Fetch` errors in logs | 1. Pause consumption 2. Inspect DLQ 3. Fix bug / skip message 4. Resume |
| **Rebalance storm** | Frequent `Rebalance` metrics; consumer logs show `Revoking partitions` | 1. Enable static membership 2. Increase `session.timeout.ms` 3. Check consumer GC pauses |
| **Schema incompatibility** | Producer `SCHEMA_INCOMPATIBLE` errors | 1. Check compatibility level 2. Register compatible schema 3. Deploy producer with new schema |
| **Cross-region lag** | `MirrorMakerLag` increasing | 1. Check network/bandwidth 2. Scale MirrorMaker tasks 3. Check target cluster health |
| **Controller election loop** | Frequent `ControllerChange` metrics | 1. Check KRaft quorum health 2. Restart minority controllers 3. Verify ZooKeeper (if legacy) |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| # | Decision | Rationale | Alternatives Considered |
|---|----------|-----------|-------------------------|
| 1 | **Kafka (MSK) as backbone** vs. RabbitMQ/SQS/EventBridge | Replay, exactly-once, high throughput, tiered storage, ecosystem | RabbitMQ: no replay, lower throughput; SQS: no ordering, no replay; EventBridge: no consumer groups, limited retention |
| 2 | **Partitioned log (Kafka)** vs. **Traditional queue** | Log enables replay, multiple consumer groups, audit trail; queue deletes on ack | Queue simpler for pure work distribution; but we need event streaming + replay |
| 3 | **KRaft (no ZooKeeper)** vs. **ZooKeeper** | Simpler ops; no separate ZK cluster; Kafka 3.3+ stable; MSK supports it | ZK: mature but operational burden; dual system |
| 4 | **Schema Registry (Avro/Protobuf)** vs. **JSON only** | Schema evolution, compatibility enforcement, 40-50% size reduction, code generation | JSON: flexible but no contracts; breaks silently; larger payloads |
| 5 | **Consumer groups + offset management** vs. **Push-based (SNS/EventBridge)** | Pull model: consumer controls rate, backpressure natural, replay trivial | Push: simpler for simple fan-out; but no replay, no rate control, harder exactly-once |
| 6 | **Tiered Storage (EBS → S3 → Glacier)** vs. **All local** | 80% cost savings for 90-day retention; infinite retention feasible | All local: cost-prohibitive beyond 7 days; no archive |
| 7 | **MirrorMaker 2 (active-active)** vs. **Active-passive** | RPO < 1 min; both regions serve traffic; no failover delay | Active-passive: simpler but RPO = replication lag; failover takes minutes |
| 8 | **Per-tenant KMS keys** vs. **Single key** | Crypto-shredding for GDPR; blast radius limitation; compliance | Single key: simpler but all-or-nothing key rotation |
| 9 | **Cooperative Sticky Assignor** vs. **Eager Assignor** | Minimizes partition movement on rebalance; incremental; no stop-the-world | Eager: simpler but all consumers pause during rebalance |
| 10 | **DLQ via Step Functions** vs. **Kafka retry topic** | Visual workflow; built-in retry/backoff; human approval steps; observability | Retry topic: simpler but no orchestration; manual replay harder |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Amazon EventBridge** | No consumer groups; max 14-day retention; no replay to arbitrary offset; limited throughput (400K events/sec default); no exactly-once |
| **Amazon SQS + SNS** | SNS for fan-out + SQS for queues; no ordering across fan-out; no replay; no consumer groups; DLQ per-queue not per-message |
| **Apache Pulsar** | Strong contender (tiered storage built-in, geo-replication, multi-tenancy); but smaller ecosystem, fewer managed options (no MSK equivalent), team expertise in Kafka |
| **Redpanda** | Kafka-compatible, simpler (no JVM, no ZK/KRaft), faster; but younger ecosystem, no managed AWS offering, Schema Registry less mature |
| **NATS JetStream** | Lightweight, fast, native streaming; but smaller ecosystem, no tiered storage to S3, limited managed offering |
| **Custom log on S3 + DynamoDB** | Reinventing Kafka; immense operational burden; no consumer groups, no exactly-once, no ecosystem |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Partition count ceiling** | Max 100K partitions/cluster (MSK); 4K/broker | Over-partition judiciously; use topic hierarchy; migrate to new cluster if needed |
| **No global ordering** | Only per-partition ordering | Design keys so ordering only needed within entity (order_id, user_id) |
| **Rebalance latency** | Consumers pause during rebalance (even cooperative) | Static membership; increase `session.timeout.ms`; pre-warm consumers |
| **Schema evolution complexity** | Backward/Forward/FULL rules can be restrictive | Document patterns; use optional fields with defaults; avoid breaking changes |
| **Cold read latency** | Tiered storage fetch adds 50-200ms | Keep 7 days hot; pre-fetch for known replay; S3 Express One Zone for warm |
| **Cross-region cost** | Inter-region data transfer + MirrorMaker compute | Compress at source; replicate only critical topics; use async for non-critical |

### Future Improvements

| Improvement | Description | Effort |
|-------------|-------------|--------|
| **Kafka 4.0 / KRaft migration** | Full KRaft (no ZK dependency); improved controller scalability | Medium |
| **Tiered storage to S3 Express One Zone** | Sub-10ms latency for warm data; 50% cost vs Standard | Low |
| **Kafka Share Groups (KIP-932)** | Cooperative consumption without consumer groups; better for serverless | Medium |
| **Schema Registry on Aurora Serverless v2** | Auto-scaling DB for schema registry; pay-per-use | Low |
| **WASM-based message transforms** | In-broker filtering/transformation (Redpanda style) | High |
| **Multi-region active-active with conflict-free replicated data types (CRDTs)** | For globally distributed stateful consumers | High |
| **Cost attribution per tenant** | Detailed chargeback: storage, throughput, replication | Medium |
| **Automated partition rebalancing** | Cruise Control / Kafka Auto Rebalancer for optimal leader distribution | Medium |

---

## Interview Summary

### Core Architectural Decisions
1. **Kafka (AWS MSK) as the event backbone** — provides replay, exactly-once, high throughput, tiered storage, and a mature ecosystem. Chosen over SQS/SNS/EventBridge because we need consumer groups, replay, and ordering guarantees.
2. **Partitioned log model with consumer groups** — enables horizontal scaling, multiple independent consumers per topic, and offset-based replay. Partition key design (hash of entity ID) ensures per-entity ordering.
3. **Schema Registry with Avro/Protobuf + compatibility enforcement** — prevents producer/consumer breakage; 40-50% payload reduction; code generation for type safety.
4. **Tiered storage (EBS → S3 → Glacier IR)** — makes 90-day retention economically viable (80% cost reduction vs all-local).
5. **Active-active cross-region replication via MirrorMaker 2** — RPO < 1 min, no failover delay, both regions serve traffic.

### Biggest Technical Challenges
1. **Hot partition mitigation** — celebrity keys (e.g., `user_id=celebrity`) concentrate load. Solved by composite keys, over-partitioning, and sticky partitioning.
2. **Exactly-once end-to-end** — requires idempotent producer + transactional offset commit + idempotent consumer (dedupe table). Many teams miss the consumer side.
3. **Rebalance storms at scale** — thousands of consumers joining/leaving. Solved by cooperative sticky assignor, static membership, and tuned timeouts.
4. **Schema evolution governance** — backward/forward compatibility rules are subtle. Requires CI/CD integration (schema compatibility check in pipeline).
5. **Cross-region replication lag monitoring** — MirrorMaker lag is the DR RPO. Requires dedicated dashboards and auto-scaling of MirrorMaker tasks.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Latency vs. Durability** | `acks=all` (strong durability) | ~20-30ms additional latency vs `acks=1` |
| **Cost vs. Retention** | Tiered storage to S3/Glacier | Cold reads 50-200ms slower |
| **Operational simplicity vs. Control** | MSK (managed) | Less control over broker config; version upgrade windows |
| **Ordering vs. Parallelism** | Per-partition ordering | No global ordering; must design keys carefully |
| **Exactly-once vs. Complexity** | Full exactly-once stack | Producer idempotence + transactions + consumer dedupe = more code |

### Potential Follow-up Questions
1. **How would you handle a topic that needs 1M partitions?** — Kafka doesn't support this directly. Options: split into multiple topics, use a different system (Pulsar), or shard at application layer.
2. **What if a consumer needs to process messages in strict timestamp order across partitions?** — Not possible in Kafka. Options: single partition (throughput limit), or use a stream processor (Flink) to reorder via watermarks.
3. **How do you migrate schemas without downtime?** — Register new schema (BACKWARD compatible) → deploy consumers → deploy producers → (optional) migrate old data via compacted topic replay.
4. **What happens if MirrorMaker falls behind by hours?** — Alert at 5 min; auto-scale MirrorMaker tasks; if persistent, investigate target cluster health / network; consider pausing non-critical topic replication.
5. **How do you implement per-message TTL (e.g., expire after 1 hour)?** — Kafka doesn't support per-message TTL. Options: consumer-side filter (check timestamp), or use a separate TTL index (Redis) with background cleanup job.
6. **How would you add message deduplication at the broker level without producer idempotence?** — Not feasible at scale. Broker would need to store all message IDs forever. Producer idempotence is the correct design.
7. **What's the impact of enabling TLS on zero-copy?** — TLS breaks zero-copy (encryption in user space). Mitigation: use TLS only at edges (NLB, API Gateway); inter-broker can use PLAINTEXT in private VPC (or TLS with AES-NI hardware acceleration).
8. **How do you handle "large message" problem (> 1MB)?** — Claim check pattern: store payload in S3, send S3 reference in Kafka message. Or use Kafka's `max.message.bytes` increase + compression (but broker memory pressure).

---

*Document Version: 1.0*  
*Generated: 2026-12-05*  
*Template: Generic_format.md v1.0*  
*Sources: Generic_format.md, system-design-explainer/docs/NOTES.md, grokking-system-design (patterns/message-queues.md, patterns/event-sourcing-cqrs.md, deep-dives/kafka-distributed-messaging.md, cheat-sheets/kafka-vs-rabbitmq-vs-sqs.md, cheat-sheets/kafka-vs-kinesis-vs-pubsub.md), awesome-system-design (fundamentals/queues-and-kafka.md, case-studies/distributed-message-queue.md, patterns/real-time-updates.md), system-design-primer (async, message queues, communication)*