# System Design: Event Streaming Platform

## 1. Problem Understanding

### Problem Statement
Design a distributed event streaming platform that enables high-throughput, fault-tolerant, ordered event processing across multiple producers and consumers. The platform must support publish-subscribe semantics, event replay, exactly-once processing semantics, schema evolution, and multi-region deployment.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What is the expected event throughput? | 10M events/sec peak, 1M events/sec average |
| What is the retention requirement? | 7 days default, up to 90 days for compliance topics |
| How many topics and partitions? | 10,000 topics, up to 1,000 partitions per topic |
| What ordering guarantees are needed? | Per-partition ordering; global ordering not required |
| What delivery semantics? | At-least-once default; exactly-once for critical workflows |
| Schema management? | Centralized schema registry with Avro/Protobuf, backward/forward compatibility |
| Multi-region? | Active-active for disaster recovery; cross-region replication for DR |
| Consumer patterns? | Consumer groups with rebalancing; static membership for stateful consumers |

### Scope & Assumptions
**In Scope:**
- Core broker cluster (partitioned, replicated commit log)
- Producer/consumer clients with SDKs
- Schema Registry for schema evolution
- Tiered storage (hot: local SSD, cold: S3)
- Multi-region replication (MirrorMaker / KRaft-based)
- Admin APIs (topic management, ACLs, quotas)
- Monitoring, alerting, and observability

**Out of Scope:**
- Stream processing engine (Flink, ksqlDB) — separate platform
- Message transformation/ETL — consumer responsibility
- Custom protocol support beyond Kafka wire protocol
- Managed SaaS control plane — focus on self-hosted/managed service architecture

### Actors / User Roles
| Actor | Responsibilities |
|-------|------------------|
| **Producer Applications** | Publish events to topics with partition keys |
| **Consumer Applications** | Subscribe to topics, process events in consumer groups |
| **Platform Operators** | Cluster ops: scaling, upgrades, monitoring, disaster recovery |
| **Schema Owners** | Register, evolve, and validate schemas |
| **Security Admins** | Manage ACLs, encryption, authentication |
| **Data Engineers** | Configure retention, compaction, tiered storage policies |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Publish events to topics with optional partition key | P0 |
| FR2 | Consume events via consumer groups with offset management | P0 |
| FR3 | Per-partition ordering guarantee | P0 |
| FR4 | Event replay from arbitrary offset (time-based or offset-based) | P0 |
| FR5 | Schema registration, validation, and evolution (backward/forward/full compatibility) | P0 |
| FR6 | Exactly-once semantics via idempotent producers + transactional consumers | P1 |
| FR7 | Topic-level retention (time and size) and log compaction | P1 |
| FR8 | Tiered storage: hot data on broker disks, cold data in object storage | P1 |
| FR9 | Cross-region replication for disaster recovery | P1 |
| FR10 | Admin APIs: create/delete topics, alter configs, describe cluster | P1 |
| FR11 | Consumer group rebalancing (cooperative + static membership) | P1 |
| FR12 | Quotas: producer/consumer byte-rate, request-rate per client | P2 |
| FR13 | Audit logging for admin operations and data access | P2 |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Availability** | Cluster uptime (broker-level) | 99.99% (52.6 min/yr downtime) |
| **Durability** | Event durability (acks=all, min.insync.replicas=2) | 99.999999999% (11 9's) |
| **Latency (p99)** | Produce latency (local region) | < 10 ms |
| **Latency (p99)** | Consume latency (local region) | < 5 ms |
| **Throughput** | Peak produce throughput | 10M events/sec |
| **Throughput** | Peak consume throughput | 20M events/sec |
| **Scalability** | Horizontal scaling via partition addition | Add partitions without downtime |
| **Consistency** | Read-your-writes for producer | Immediate after ack |
| **Consistency** | Consumer offset commit durability | Sync to __consumer_offsets (acks=all) |
| **Recovery** | RTO (single broker failure) | < 30 sec |
| **Recovery** | RPO (single broker failure, acks=all) | 0 (no data loss) |
| **Recovery** | RTO (region failure, active-active) | < 5 min |
| **Recovery** | RPO (region failure, async replication) | < 1 sec (configurable) |

### Out of Scope
- Stream processing (joins, windows, aggregations) — use Flink/ksqlDB
- Custom protocol adapters (MQTT, AMQP, HTTP) — gateway layer
- Multi-tenancy with hard isolation — namespace-based soft isolation only
- Geo-fencing / data residency enforcement — policy layer above

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Peak produce rate | 10M events/sec | Given requirement |
| Average produce rate | 1M events/sec | 10:1 peak:avg ratio typical |
| Peak consume rate | 20M events/sec | 2x produce (fan-out to multiple consumer groups) |
| Number of topics | 10,000 | Given |
| Partitions per topic (avg) | 100 | 10,000 topics × 100 = 1M partitions max |
| Max partitions per topic | 1,000 | For high-throughput topics |
| Consumer groups | 5,000 | 2 per topic average |
| Brokers | 100 | 10,000 partitions / broker (10k partition limit per broker) |

### Read / Write Ratio
- **Write-heavy**: 1:2 produce:consume (each event consumed by ~2 consumer groups avg)
- **Read pattern**: Sequential scan from offset (optimal for page cache)
- **Random reads**: Offset lookup for replay (rare, < 1% of reads)

### Storage Estimation
| Parameter | Value | Calculation |
|-----------|-------|-------------|
| Avg event size | 1 KB | Typical JSON/Avro payload |
| Peak daily ingress | 864 TB/day | 10M events/sec × 1 KB × 86,400 sec |
| Average daily ingress | 86.4 TB/day | 1M events/sec × 1 KB × 86,400 sec |
| Retention (default 7 days) | 605 TB | 86.4 TB/day × 7 days |
| Retention (max 90 days) | 7.8 PB | 86.4 TB/day × 90 days |
| Replication factor | 3 | Standard for durability |
| **Raw storage (7-day, RF=3)** | **1.8 PB** | 605 TB × 3 |
| **Raw storage (90-day, RF=3)** | **23.4 PB** | 7.8 PB × 3 |
| Tiered storage offload (90-day) | 90% to S3 | Hot: 7 days local, Cold: 83 days S3 |
| **Local SSD required (per broker)** | **18 TB** | 1.8 PB / 100 brokers |
| **S3 storage (90-day)** | **21 PB** | 23.4 PB × 0.9 |

### Bandwidth Estimation
| Direction | Peak | Average |
|-----------|------|---------|
| **Ingress (produce)** | 10 GB/s | 1 GB/s |
| **Egress (consume)** | 20 GB/s | 2 GB/s |
| **Replication (inter-broker)** | 30 GB/s | 3 GB/s |
| **Cross-region replication** | 1 GB/s | 100 MB/s |
| **Tiered storage offload** | 5 GB/s | 500 MB/s |

### Key Observations
1. **Partition count drives parallelism**: 1M partitions → 100 brokers (10k partitions/broker limit)
2. **Sequential I/O is critical**: 10 GB/s ingress requires NVMe SSDs and page cache optimization
3. **Tiered storage is mandatory**: 23 PB raw → 2.3 PB local SSD (cost-effective)
4. **Cross-region bandwidth**: 1 Gbps dedicated link per region pair for async replication
5. **Consumer lag monitoring**: At 20M events/sec consume, 1M lag = 50ms; alert at > 10M lag

---

## 4. API Design

### API Endpoints

#### Producer API (Kafka Wire Protocol + REST Proxy)
| Operation | Protocol | Description |
|-----------|----------|-------------|
| `Produce` | Kafka TCP / HTTP | Send batch of records to topic partitions |
| `InitProducerId` | Kafka TCP | Get PID for idempotent/transactional producer |
| `AddPartitionsToTxn` | Kafka TCP | Register partitions in transaction |
| `TxnOffsetCommit` | Kafka TCP | Commit consumer offsets within transaction |
| `EndTxn` | Kafka TCP | Commit or abort transaction |

#### Consumer API
| Operation | Protocol | Description |
|-----------|----------|-------------|
| `Fetch` | Kafka TCP | Pull records from partitions (long-poll) |
| `OffsetCommit` | Kafka TCP | Commit consumer group offsets |
| `OffsetFetch` | Kafka TCP | Fetch committed offsets |
| `JoinGroup` / `SyncGroup` | Kafka TCP | Consumer group membership protocol |
| `LeaveGroup` | Kafka TCP | Leave consumer group |
| `DescribeGroups` | Kafka TCP | Inspect group state |

#### Schema Registry API (REST)
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/subjects` | GET | List all subjects |
| `/subjects/{subject}/versions` | GET | List versions for subject |
| `/subjects/{subject}/versions` | POST | Register new schema |
| `/subjects/{subject}/versions/{version}` | GET | Get schema by version |
| `/subjects/{subject}/versions/latest` | GET | Get latest schema |
| `/compatibility/subjects/{subject}/versions/{version}` | POST | Test compatibility |
| `/config` | GET/PUT | Global/per-subject compatibility config |

#### Admin API (REST + Kafka Admin Protocol)
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/topics` | GET | List topics |
| `/topics` | POST | Create topic (partitions, RF, configs) |
| `/topics/{topic}` | GET | Describe topic |
| `/topics/{topic}` | DELETE | Delete topic |
| `/topics/{topic}/partitions` | POST | Add partitions |
| `/topics/{topic}/configs` | PUT | Alter topic configs |
| `/acls` | GET/POST/DELETE | Manage ACLs |
| `/quotas` | GET/POST/DELETE | Manage client quotas |
| `/cluster/metadata` | GET | Cluster metadata (brokers, controller) |

#### Monitoring API
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/metrics/brokers` | GET | Per-broker metrics (JMX/ Prometheus) |
| `/metrics/topics` | GET | Per-topic metrics (bytes in/out, lag) |
| `/metrics/consumer-groups` | GET | Per-group lag, fetch rate, commit rate |
| `/health` | GET | Cluster health (controller, ISR status) |

### Request / Response Examples

#### Produce Request (Kafka Protocol)
```json
// Request
{
  "topic": "orders",
  "partition": 3,
  "records": [
    {
      "key": "user-123",
      "value": {"orderId": "ord-456", "amount": 99.99, "currency": "USD"},
      "timestamp": 1700000000000,
      "headers": [{"key": "trace-id", "value": "abc-123"}]
    }
  ],
  "acks": "all",
  "timeoutMs": 30000
}

// Response
{
  "topic": "orders",
  "partition": 3,
  "baseOffset": 1048576,
  "logAppendTime": 1700000000001,
  "errorCode": 0
}
```

#### Schema Registration
```json
// POST /subjects/orders-value/versions
{
  "schema": "{\"type\":\"record\",\"name\":\"Order\",\"fields\":[{\"name\":\"orderId\",\"type\":\"string\"},{\"name\":\"amount\",\"type\":\"double\"},{\"name\":\"currency\",\"type\":\"string\"}]}",
  "schemaType": "AVRO",
  "references": []
}

// Response
{"id": 42, "version": 3}
```

#### Consumer Fetch
```json
// Request (Fetch API v12)
{
  "maxWaitMs": 500,
  "minBytes": 1,
  "maxBytes": 52428800,
  "isolationLevel": "read_committed",
  "topics": [
    {
      "topic": "orders",
      "partitions": [
        {"partition": 3, "fetchOffset": 1048576, "maxBytes": 1048576}
      ]
    }
  ]
}

// Response
{
  "topics": [
    {
      "topic": "orders",
      "partitions": [
        {
          "partition": 3,
          "highWatermark": 1048600,
          "lastStableOffset": 1048595,
          "records": [/* batch of records */]
        }
      ]
    }
  ]
}
```

### Authentication / Authorization
- **Authentication**: SASL/SCRAM-SHA-512, mTLS, OAuth2/OIDC (via SASL/OAUTHBEARER)
- **Authorization**: ACL-based (Resource: Topic, Group, Cluster, TransactionalId; Operation: Read, Write, Create, Delete, Alter, Describe, ClusterAction)
- **Principal mapping**: DN from mTLS or SASL username → Kafka principal
- **Default deny**: No access unless explicitly granted

### Pagination / Filtering
- **List topics**: `?page=1&page_size=100&pattern=orders-*`
- **List consumer groups**: `?page=1&page_size=50&state=Stable`
- **Metrics**: `?topic=orders&metric=bytes-in-rate&interval=1m`

### Idempotency
- **Producer idempotency**: Enable `enable.idempotence=true` → PID + sequence numbers per partition
- **Transactional producers**: `transactional.id` + `transaction.timeout.ms` → exactly-once across partitions
- **Consumer idempotency**: Dedupe via `message.key` + offset commit in same transaction as processing
- **Admin operations**: Idempotent by design (create topic with `validate_only=false`)

### Error Handling
| Error Code | HTTP/Kafka Code | Retryable | Description |
|------------|-----------------|-----------|-------------|
| `NOT_LEADER_FOR_PARTITION` | 6 / 500 | Yes (with backoff) | Leader changed, refresh metadata |
| `REPLICA_NOT_AVAILABLE` | 9 / 503 | Yes | ISR shrink, wait for replica catch-up |
| `INVALID_REPLICATION_FACTOR` | 20 / 400 | No | RF > broker count |
| `TOPIC_AUTHORIZATION_FAILED` | 29 / 403 | No | ACL missing |
| `SCHEMA_REGISTRY_CONFLICT` | 409 / 409 | No | Incompatible schema evolution |
| `OFFSET_OUT_OF_RANGE` | 34 / 404 | No | Requested offset deleted (retention) |
| `GROUP_LOAD_IN_PROGRESS` | 38 / 503 | Yes | Group coordinator loading state |
| `QUOTA_VIOLATION` | 47 / 429 | Yes (backoff) | Client exceeded byte/rate quota |

---

## 5. Data Model & Database Design

### Core Entities

```mermaid
erDiagram
    TOPIC ||--o{ PARTITION : contains
    PARTITION ||--o{ MESSAGE : stores
    PARTITION ||--o{ REPLICA : replicated_as
    BROKER ||--o{ REPLICA : hosts
    TOPIC ||--o{ TOPIC_CONFIG : configured_by
    CONSUMER_GROUP ||--o{ MEMBER : has
    MEMBER ||--o{ ASSIGNMENT : assigned
    ASSIGNMENT }|--|| PARTITION : consumes
    CONSUMER_GROUP ||--o{ OFFSET : tracks
    OFFSET }|--|| PARTITION : for
    SCHEMA ||--o{ SCHEMA_VERSION : versions
    SUBJECT ||--|| SCHEMA : binds
    TOPIC ||--|| SUBJECT : naming_convention
```

### Entity Definitions

| Entity | Key Attributes | Storage |
|--------|----------------|---------|
| **Topic** | `name` (PK), `partition_count`, `replication_factor`, `configs` (retention.ms, cleanup.policy, min.insync.replicas), `created_at` | ZooKeeper/KRaft metadata log |
| **Partition** | `topic_name`, `partition_id` (PK), `leader_epoch`, `leader_broker_id`, `isr` (list), `offline_replicas` | KRaft metadata partition |
| **Message** | `offset` (PK per partition), `timestamp`, `key`, `value`, `headers`, `leader_epoch` | Segment files (.log, .index, .timeindex) on broker disks / S3 |
| **Replica** | `partition_id`, `broker_id` (PK), `is_leader`, `log_end_offset`, `last_caught_up_ms` | KRaft metadata + broker local state |
| **ConsumerGroup** | `group_id` (PK), `protocol_type`, `protocol`, `state` (Preparing, Stable, Dead), `generation_id` | `__consumer_offsets` topic (compacted) |
| **Member** | `group_id`, `member_id` (PK), `client_id`, `host`, `assignment` (partitions), `metadata` | `__consumer_offsets` + in-memory coordinator |
| **Offset** | `group_id`, `topic`, `partition` (PK), `offset`, `metadata`, `commit_timestamp` | `__consumer_offsets` topic (compacted, key=group+topic+partition) |
| **Schema** | `schema_id` (PK, global), `schema_type` (AVRO/PROTOBUF/JSON), `schema` (text), `references` | Schema Registry DB (PostgreSQL) |
| **Subject** | `name` (PK), `compatibility` (BACKWARD/FORWARD/FULL/NONE), `versions` (list of schema_ids) | Schema Registry DB |
| **ACL** | `resource_type`, `resource_name`, `principal`, `host`, `operation`, `permission_type` (ALLOW/DENY) | KRaft metadata / ZooKeeper |

### Database Selection & Justification

| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Commit Log (Messages)** | **Local broker disks (NVMe) + Tiered S3** | Sequential append-only writes; zero-copy reads via page cache; S3 for cost-effective long retention |
| **Cluster Metadata (Topics, Partitions, Brokers, ACLs, Quotas)** | **KRaft (Raft-based metadata quorum)** | Replaces ZooKeeper; single system; linearizable reads; no external dependency; scales to 1000s of brokers |
| **Consumer Offsets** | **`__consumer_offsets` compacted topic (on brokers)** | Co-located with data; same replication/durability; compacted for latest offset per partition |
| **Schema Registry** | **PostgreSQL (primary) + in-memory cache** | Relational: schema versions, compatibility rules, references; ACID for schema evolution; low write volume |
| **Audit Logs** | **Separate Kafka topic + OpenSearch** | Immutable append-only; searchable for compliance |
| **Metrics/Time-series** | **Prometheus + Thanos (long-term)** | Standard observability stack; high cardinality labels (topic, partition, client) |

### Schema Design (PostgreSQL for Schema Registry)

```sql
-- Schema Registry Tables
CREATE TABLE schemas (
    id          BIGSERIAL PRIMARY KEY,
    schema_type VARCHAR(20) NOT NULL,  -- AVRO, PROTOBUF, JSON
    schema      TEXT        NOT NULL,
    fingerprint VARCHAR(64) NOT NULL,  -- SHA-256 for deduplication
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (schema_type, fingerprint)
);

CREATE TABLE subjects (
    name           VARCHAR(256) PRIMARY KEY,
    compatibility  VARCHAR(20) NOT NULL DEFAULT 'BACKWARD', -- BACKWARD, FORWARD, FULL, NONE
    default_version INT,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE schema_versions (
    subject       VARCHAR(256) NOT NULL REFERENCES subjects(name) ON DELETE CASCADE,
    version       INT          NOT NULL,
    schema_id     BIGINT       NOT NULL REFERENCES schemas(id),
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT now(),
    PRIMARY KEY (subject, version)
);

CREATE TABLE schema_references (
    schema_id     BIGINT NOT NULL REFERENCES schemas(id) ON DELETE CASCADE,
    ref_name      VARCHAR(256) NOT NULL,
    ref_subject   VARCHAR(256) NOT NULL,
    ref_version   INT NOT NULL,
    PRIMARY KEY (schema_id, ref_name)
);

CREATE TABLE global_config (
    key   VARCHAR(64) PRIMARY KEY,
    value VARCHAR(256) NOT NULL
);

-- Indexes
CREATE INDEX idx_schema_versions_schema_id ON schema_versions(schema_id);
CREATE INDEX idx_subjects_compatibility ON subjects(compatibility);
```

### Partitioning / Sharding Strategy

| Layer | Strategy | Rationale |
|-------|----------|-----------|
| **Topic Partitions** | Hash of message key (murmur2) → partition | Deterministic, uniform distribution; same key → same partition → ordering |
| **Partition Assignment** | Rack-aware replica placement (broker.rack) | Fault domain isolation; survive AZ failure |
| **Consumer Group Partition Assignment** | Cooperative sticky assignor (default) | Minimize movement during rebalance; preserve locality |
| **Schema Registry** | Single-primary PostgreSQL (read replicas for scale) | Low write volume; strong consistency for compatibility checks |
| **KRaft Metadata** | Single controller quorum (3-5 brokers) | Linearizable metadata; no sharding needed at 100 brokers |

### Data Lifecycle

| Policy | Configuration | Action |
|--------|---------------|--------|
| **Retention (time)** | `retention.ms=604800000` (7 days) | Delete segments older than threshold |
| **Retention (size)** | `retention.bytes=-1` (unlimited) or per-topic quota | Delete oldest segments when partition exceeds size |
| **Log Compaction** | `cleanup.policy=compact` | Keep latest value per key; tombstone for deletes |
| **Tiered Storage** | `remote.log.storage.system.enable=true` | Offload segments older than `local.retention.ms` to S3 |
| **Schema Versions** | Unlimited (immutable) | Never delete; compatibility checks need history |
| **Consumer Offsets** | `offsets.retention.minutes=10080` (7 days) | Expire offsets for inactive groups |
| **Audit Logs** | 7 years (compliance) | Immutable; separate retention policy |

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph Clients["Client Applications"]
        Prod[Producers\n(Idempotent/Transactional)]
        Cons[Consumers\n(Consumer Groups)]
        Admin[Admin Clients]
        SchemaClient[Schema Registry Clients]
    end

    subgraph Gateway["API Gateway / Load Balancer"]
        LB[Load Balancer\n(L4/L7)]
    end

    subgraph BrokerCluster["Broker Cluster (KRaft Mode)"]
        direction TB
        Controller[Controller Quorum\n(3-5 Brokers)\nMetadata Leadership]
        
        subgraph Brokers["Data Brokers (x100)"]
            Broker1[Broker 1\nPartitions + Replicas]
            Broker2[Broker 2\nPartitions + Replicas]
            BrokerN[Broker N\nPartitions + Replicas]
        end
        
        Brokers -.->|Heartbeats\nMetadata| Controller
    end

    subgraph Storage["Storage Layer"]
        LocalSSD[(Local NVMe SSD\nHot Data\nSegments + Indexes)]
        S3[(Object Storage S3\nCold Data\nTiered Segments)]
        SchemaDB[(PostgreSQL\nSchema Registry)]
        MetricsDB[(Prometheus/Thanos\nMetrics)]
    end

    subgraph Auxiliary["Auxiliary Services"]
        SchemaReg[Schema Registry\n(REST API)]
        MirrorMaker[MirrorMaker 2\nCross-Region Replication]
        Connect[Kafka Connect\nSource/Sink Connectors]
        Monitor[Monitoring Stack\nPrometheus, Grafana, Alertmanager]
        Tracing[Distributed Tracing\nJaeger/Zipkin]
    end

    Prod -->|Produce\n(Fetch Metadata)| LB
    Cons -->|Fetch\n(Commit Offsets)| LB
    Admin -->|Admin API| LB
    SchemaClient -->|Schema API| SchemaReg
    
    LB --> Broker1
    LB --> Broker2
    LB --> BrokerN
    
    Broker1 --> LocalSSD
    Broker2 --> LocalSSD
    BrokerN --> LocalSSD
    
    Broker1 -.->|Tiered Offload| S3
    Broker2 -.->|Tiered Offload| S3
    BrokerN -.->|Tiered Offload| S3
    
    Controller -->|Metadata| Broker1
    Controller -->|Metadata| Broker2
    Controller -->|Metadata| BrokerN
    
    SchemaReg --> SchemaDB
    MirrorMaker --> Broker1
    MirrorMaker --> Broker2
    Connect --> Broker1
    Connect --> Broker2
    
    Broker1 -->|Metrics| Monitor
    Broker2 -->|Metrics| Monitor
    BrokerN -->|Metrics| Monitor
    SchemaReg -->|Metrics| Monitor
    
    Prod -.->|Traces| Tracing
    Cons -.->|Traces| Tracing
    Broker1 -.->|Traces| Tracing
```

### AWS-Specific Architecture Diagram

```mermaid
graph TB
    subgraph ClientVPC["Client VPC"]
        ProdApp[Producer Apps\nECS Fargate / EC2 ASG]
        ConsApp[Consumer Apps\nECS Fargate / EC2 ASG]
        AdminTool[Admin Tools\nBastion / SSM]
    end

    subgraph MSKCluster["Amazon MSK (Provisioned / Serverless)"]
        direction TB
        ControllerAZ[Controller Quorum\n(3 AZs)\nKRaft Metadata]
        
        subgraph BrokerAZs["Broker Nodes (Multi-AZ)"]
            BrokerAZ1[Broker AZ-1a\nm7g.xlarge / Serverless\nEBS gp3 + Tiered S3]
            BrokerAZ2[Broker AZ-1b\nm7g.xlarge / Serverless\nEBS gp3 + Tiered S3]
            BrokerAZ3[Broker AZ-1c\nm7g.xlarge / Serverless\nEBS gp3 + Tiered S3]
        end
        
        BrokerAZs -.->|Heartbeats| ControllerAZ
    end

    subgraph Networking["Networking & Security"]
        NLB[Network Load Balancer\nCross-Zone LB\nTLS Termination]
        VPCE[VPC Endpoints\nS3, Secrets Manager, CloudWatch]
        SG[Security Groups\nBroker: 9092/9098\nClient: Ephemeral]
        IAM[IAM Policies\nMSK Cluster Access\nSchema Registry Access]
        KMS[KMS Keys\nEncryption at Rest\nEncryption in Transit]
        ACM[ACM Certificates\nmTLS / TLS]
    end

    subgraph SchemaRegistry["Schema Registry (Self-Managed on ECS)"]
        SchemaRegECS[Schema Registry\nECS Fargate Service\nALB + Auto Scaling]
        SchemaRegDB[(RDS PostgreSQL\nMulti-AZ\nRead Replicas)]
        SchemaRegCache[(ElastiCache Redis\nSchema Cache)]
    end

    subgraph TieredStorage["Tiered Storage"]
        S3Hot[S3 Standard\nRecent Tiered Data\nLifecycle: 30 days]
        S3Cold[S3 Glacier IR\nLong-term Retention\nLifecycle: 90 days → Glacier]
        S3Replication[S3 Cross-Region Replication\nDR Region]
    end

    subgraph CrossRegion["Cross-Region DR (Active-Passive)"]
        DR_MSK[MSK DR Cluster\nus-west-2]
        MirrorMaker2[MirrorMaker 2\nECS Fargate Tasks\nReplication Flow]
        DR_S3[S3 DR Bucket\nCross-Region Replication]
    end

    subgraph Observability["Observability"]
        CW[CloudWatch\nMetrics + Logs]
        AMP[Amazon Managed Prometheus\nCustom Metrics]
        AMG[Amazon Managed Grafana\nDashboards]
        XRay[AWS X-Ray\nDistributed Tracing]
        Alert[AlertManager\nSNS → PagerDuty/Slack]
        Audit[Audit Logs\nCloudTrail + OpenSearch]
    end

    subgraph Connect["Kafka Connect (Managed)"]
        ConnectECS[Kafka Connect\nECS Fargate\nSource/Sink Connectors]
        Secrets[Secrets Manager\nConnector Credentials]
    end

    %% Connections
    ProdApp -->|Produce (TLS/SASL)| NLB
    ConsApp -->|Consume (TLS/SASL)| NLB
    AdminTool -->|Admin API| NLB
    
    NLB --> BrokerAZ1
    NLB --> BrokerAZ2
    NLB --> BrokerAZ3
    
    BrokerAZ1 -->|EBS gp3| LocalEBS[(EBS gp3\nLocal Log Segments)]
    BrokerAZ2 -->|EBS gp3| LocalEBS
    BrokerAZ3 -->|EBS gp3| LocalEBS
    
    BrokerAZ1 -.->|Tiered Offload| S3Hot
    BrokerAZ2 -.->|Tiered Offload| S3Hot
    BrokerAZ3 -.->|Tiered Offload| S3Hot
    
    S3Hot -->|Lifecycle| S3Cold
    S3Hot -->|CRR| DR_S3
    
    ControllerAZ -->|Metadata| BrokerAZ1
    ControllerAZ -->|Metadata| BrokerAZ2
    ControllerAZ -->|Metadata| BrokerAZ3
    
    SchemaRegECS --> SchemaRegDB
    SchemaRegECS --> SchemaRegCache
    ProdApp -->|Schema Lookup| SchemaRegECS
    ConsApp -->|Schema Lookup| SchemaRegECS
    
    MirrorMaker2 --> BrokerAZ1
    MirrorMaker2 --> DR_MSK
    
    BrokerAZ1 -->|Metrics/Logs| CW
    BrokerAZ2 -->|Metrics/Logs| CW
    BrokerAZ3 -->|Metrics/Logs| CW
    SchemaRegECS -->|Metrics| AMP
    MirrorMaker2 -->|Metrics| AMP
    
    AMP --> AMG
    CW --> Alert
    XRay -->|Traces| ProdApp
    XRay -->|Traces| ConsApp
    XRay -->|Traces| BrokerAZ1
    
    ConnectECS --> BrokerAZ1
    ConnectECS --> Secrets
    
    KMS -.->|Encrypt| LocalEBS
    KMS -.->|Encrypt| S3Hot
    KMS -.->|Encrypt| SchemaRegDB
    ACM -.->|TLS| NLB
    ACM -.->|mTLS| BrokerAZ1
    
    IAM --> ProdApp
    IAM --> ConsApp
    IAM --> SchemaRegECS
    IAM --> MirrorMaker2
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **Producers** | Serialize, partition, batch, compress, send with acks | Kafka Producer SDK (Java, Go, Python, .NET) |
| **Consumers** | Subscribe, poll, deserialize, process, commit offsets | Kafka Consumer SDK + Consumer Group Protocol |
| **Brokers** | Append to log, replicate, serve fetch, manage offsets | Apache Kafka (KRaft mode) on MSK |
| **Controller Quorum** | Metadata leadership, partition leadership election | KRaft (Raft consensus) |
| **Schema Registry** | Schema storage, compatibility validation, serialization | Confluent Schema Registry / Apicurio on ECS |
| **Tiered Storage** | Offload cold segments to S3, fetch on demand | Kafka Tiered Storage (KIP-405) + S3 |
| **MirrorMaker 2** | Cross-cluster replication (active-passive DR) | Kafka Connect MirrorSource/MirrorCheckpoint/MirrorHeartbeat |
| **Kafka Connect** | Source/sink connectors for external systems | Kafka Connect on ECS Fargate |
| **Load Balancer** | Distribute produce/fetch across brokers | NLB (L4, preserves client IP for quotas) |
| **Monitoring** | Metrics, logs, traces, alerts | CloudWatch, AMP, AMG, X-Ray |
| **Security** | AuthN/AuthZ, encryption, audit | IAM, KMS, ACM, SASL/SCRAM, mTLS, ACLs |

### Communication Patterns

| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| Produce | Async request-response (fire-and-forget or wait-for-ack) | Kafka Wire Protocol (TCP) | < 10 ms p99 |
| Fetch (Consume) | Long-poll (consumer pulls) | Kafka Wire Protocol (TCP) | < 5 ms p99 |
| Metadata | Request-response (cached) | Kafka Wire Protocol | < 2 ms |
| Schema Lookup | Request-response (cached) | HTTP/REST | < 5 ms |
| Offset Commit | Async (periodic) or Sync (transactional) | Kafka Wire Protocol | < 10 ms |
| Replication | Leader → Follower pull (async) | Kafka Wire Protocol | < 100 ms (ISR) |
| Cross-region Replication | Async mirror (MirrorMaker 2) | Kafka Wire Protocol | < 1 sec (configurable) |
| Admin Operations | Request-response | Kafka Admin API / REST | < 500 ms |

### Request / Data Flow: Produce Path

```mermaid
sequenceDiagram
    participant P as Producer
    participant LB as NLB
    participant B as Broker (Leader)
    participant F as Followers (ISR)
    participant S3 as Tiered Storage
    
    P->>P: Serialize (Avro + Schema ID)
    P->>P: Partition (hash(key) % partitions)
    P->>P: Batch + Compress (Snappy/ZSTD)
    P->>LB: ProduceRequest (acks=all)
    LB->>B: Forward to Partition Leader
    B->>B: Append to Page Cache (segment.log)
    B->>B: Update Index (offset → position)
    par Replicate to ISR
        B->>F: Replicate (FetchRequest from followers)
        F->>F: Append to Page Cache
        F-->>B: ACK (LEO updated)
    end
    B-->>LB: ProduceResponse (baseOffset, timestamp)
    LB-->>P: Response
    
    Note over B,S3: Async Tiered Offload (background)
    B->>S3: Upload closed segments > local.retention.ms
```

### Request / Data Flow: Consume Path

```mermaid
sequenceDiagram
    participant C as Consumer
    participant LB as NLB
    participant B as Broker (Leader)
    participant CG as Group Coordinator
    participant S3 as Tiered Storage
    
    C->>CG: JoinGroup / SyncGroup (on startup)
    CG-->>C: Partition Assignment
    
    loop Poll Loop
        C->>LB: FetchRequest (partition, offset, maxWait=500ms)
        LB->>B: Forward to Leader
        alt Data in Page Cache
            B->>B: Zero-copy read (sendfile)
        else Data in Tiered Storage
            B->>S3: Fetch segment (range read)
            S3-->>B: Data
            B->>B: Serve from memory
        end
        B-->>LB: FetchResponse (records + HWMark)
        LB-->>C: Records
        C->>C: Deserialize (Schema Registry cache)
        C->>C: Process Business Logic
        C->>CG: OffsetCommit (async periodic or sync transactional)
    end
```

### Technology Choices Justification

| Choice | Alternative | Why Selected |
|--------|-------------|--------------|
| **Kafka (KRaft)** | ZooKeeper + Kafka, Pulsar, Redpanda | KRaft removes ZooKeeper operational burden; mature ecosystem; exactly-once; tiered storage; MSK managed |
| **MSK (Provisioned/Serverless)** | Self-managed EC2, Confluent Cloud | MSK: AWS-native, IAM integration, VPC, Serverless for variable workloads |
| **Schema Registry (Confluent/Apicurio)** | Custom, Karapace | Industry standard; Avro/Protobuf/JSON; compatibility checks; Kafka Connect integration |
| **PostgreSQL (RDS)** | DynamoDB, Cassandra | Relational: schema versions, references, compatibility rules need ACID; low write volume |
| **S3 Tiered Storage** | EBS only, HDFS, GCS | Cost: 10x cheaper than EBS for cold data; infinite scale; CRR for DR |
| **NLB (L4)** | ALB (L7), CLB | Preserves client IP for quotas/ACLs; lower latency; TLS pass-through for mTLS |
| **MirrorMaker 2** | Custom replication, uReplicator | Built-in; exactly-once replication; checkpointing; topic rename/prefix |
| **Prometheus + Grafana** | CloudWatch only, Datadog | High cardinality labels (topic, partition, client); open standard; cost-effective |
| **X-Ray** | Jaeger self-managed | AWS-native; integrates with Lambda/ECS; no ops overhead |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Produce with Exactly-Once Semantics

```mermaid
flowchart TD
    A[Producer Start] --> B[InitProducerId\nGet PID + Epoch]
    B --> C[BeginTransaction]
    C --> D[Send Records\nPartition by Key]
    D --> E{All Sent?}
    E -->|No| D
    E -->|Yes| F[Send Offsets\nTxnOffsetCommit]
    F --> G[EndTxn\nCommit]
    G --> H{Coordinator\nCommits?}
    H -->|Success| I[Transaction Committed\nMarkers in Partitions]
    H -->|Abort| J[Transaction Aborted\nMarkers in Partitions]
    I --> K[Consumer Read-Committed\nSees Committed Only]
    J --> L[Consumer Skips Aborted]
```

**Key Details:**
1. **Idempotent Producer**: `enable.idempotence=true` → PID + sequence number per partition. Broker deduplicates on (PID, partition, seq).
2. **Transactional Producer**: `transactional.id` + `transaction.timeout.ms`. Coordinator (broker) writes `COMMIT`/`ABORT` marker to each partition in transaction.
3. **Consumer Isolation**: `isolation.level=read_committed` → consumer reads up to Last Stable Offset (LSO), skipping uncommitted/aborted transactions.
4. **Offset Commit in Transaction**: `TxnOffsetCommit` atomically commits consumer offsets with output records → exactly-once processing.

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent Produce to Same Partition** | Leader serializes appends; produce requests queued in socket buffer; `linger.ms` batches |
| **Concurrent Consume (Same Group)** | Partition assigned to single consumer; no concurrent fetch per partition |
| **Rebalance During Consume** | Cooperative sticky assignor: only revoke moved partitions; `ConsumerRebalanceListener` for cleanup |
| **Static Membership** | `group.instance.id` → member keeps assignment across restarts; no rebalance on brief outage |
| **Producer Retries** | `max.in.flight.requests.per.connection=5` (idempotent) or `=1` (transactional); `delivery.timeout.ms` bounds total retry time |

### Consistency Model

| Operation | Consistency | Guarantee |
|-----------|-------------|-----------|
| **Produce (acks=all)** | Linearizable (per partition) | Write confirmed only when all ISR replicas acknowledge |
| **Produce (acks=1)** | Eventual | Leader ack only; risk of loss if leader fails before replication |
| **Produce (acks=0)** | None | Fire-and-forget; no durability guarantee |
| **Consume (read_committed)** | Read-your-writes (transactional) | Sees only committed transactions; LSO boundary |
| **Consume (read_uncommitted)** | Eventual | Sees all records including in-flight transactions |
| **Offset Commit** | Linearizable (per partition) | Committed to `__consumer_offsets` with acks=all |
| **Metadata (KRaft)** | Linearizable | Raft consensus on controller quorum |
| **Schema Registration** | Linearizable | PostgreSQL serializable transaction |

### Caching Strategy

| Cache | Location | TTL / Invalidation | Purpose |
|-------|----------|-------------------|---------|
| **Page Cache (OS)** | Broker memory | Automatic (LRU) | Zero-copy reads; serves 95%+ of fetch requests |
| **Producer Metadata** | Producer heap | `metadata.max.age.ms=5min` | Topic/partition → leader mapping |
| **Schema Registry Cache** | Producer/Consumer heap | LRU (default 1000 schemas) | Schema ID → parsed schema; avoids HTTP round-trip |
| **Consumer Offset Cache** | Consumer heap | Flush on commit | Batch offset commits; reduce `__consumer_offsets` writes |
| **ElastiCache (Schema Registry)** | Redis cluster | TTL 1hr + invalidation on schema register | Shared cache across producer/consumer fleet |

### Asynchronous Processing

| Component | Queue/Mechanism | Retry Policy | DLQ |
|-----------|-----------------|--------------|-----|
| **Inter-broker Replication** | Follower pulls from leader | Continuous (no retry limit) | N/A (ISR handles) |
| **MirrorMaker 2 Replication** | Kafka Connect tasks | Exponential backoff (max 5 min) | MirrorMaker dead letter topic |
| **Kafka Connect Sinks** | Connector task queue | `errors.retry.timeout` + `errors.deadletterqueue.topic.name` | Configured DLQ topic |
| **Tiered Storage Offload** | Broker background thread | Retry with backoff; alert on persistent failure | N/A (segment stays local) |
| **Schema Registry Writes** | PostgreSQL (sync) | Client retry with backoff | N/A (ACID) |

### Failure Scenarios & Recovery

| Failure | Detection | Recovery | RTO | RPO |
|---------|-----------|----------|-----|-----|
| **Broker Disk Failure** | Broker metrics (disk error), ISR shrink | Replace broker; rebuild replicas from ISR | < 30 min | 0 (if RF=3, min.insync=2) |
| **Broker Process Crash** | Heartbeat timeout (6 sec default) | Controller elects new leader; ISR promotes | < 30 sec | 0 (acks=all) |
| **AZ Outage** | Broker heartbeats + NLB health checks | Cross-AZ replicas serve traffic; no action needed | 0 (multi-AZ) | 0 |
| **Region Outage** | MSK cluster unreachable | Failover to DR region (MirrorMaker 2) | < 5 min | < 1 sec (async replication lag) |
| **Controller Quorum Loss** | KRaft election timeout | Remaining controllers elect new leader | < 10 sec | 0 (metadata committed) |
| **Schema Registry DB Failure** | Health check / connection pool exhaustion | RDS Multi-AZ failover | < 60 sec | 0 (synchronous replication) |
| **Network Partition** | Broker heartbeats, ISR shrink | Minority partition steps down; majority continues | < 30 sec | 0 (majority) |
| **Consumer Crash** | Heartbeat timeout (3 sec) | Rebalance; new consumer resumes from committed offset | < 30 sec | Uncommitted offsets (at-least-once) |
| **Producer Timeout** | `delivery.timeout.ms` exceeded | Retry with backoff; idempotent dedupe | Configurable | 0 (idempotent) |

### Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **Broker CPU (SSL/TLS)** | High CPU on broker, produce latency spike | Use mTLS only for auth; TLS termination at NLB; enable `ssl.client.auth=none` for internal |
| **Page Cache Pressure** | Fetch latency p99 > 10ms, high `pagecache.miss` | Increase broker memory; add brokers; tiered storage offload |
| **Partition Count Limit** | Cannot create topics; controller overload | Limit partitions/broker to 10k; use topic partitioning wisely; cluster expansion |
| **Controller Overload** | Metadata request latency high | Reduce metadata requests (cache TTL); limit topic configs; KRaft scales better than ZK |
| **Consumer Lag** | `consumer-lag` metric growing | Add consumer instances (up to partition count); optimize processing; backpressure |
| **Schema Registry Latency** | Produce latency spike on first schema use | Pre-register schemas; increase cache size; read replicas for Registry DB |
| **Cross-Region Replication Lag** | MirrorMaker lag > threshold | Increase MirrorMaker tasks; dedicated network (Direct Connect); compression |
| **Tiered Storage Fetch Latency** | Fetch from S3 adds 50-200ms | Keep hot data local (7 days); prefetch; S3 Express One Zone for tiered |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Dimension | Scaling Mechanism | Limit |
|-----------|-------------------|-------|
| **Throughput (Produce)** | Add partitions → more brokers | 10k partitions/broker; 1M partitions/cluster |
| **Throughput (Consume)** | Add consumer instances (≤ partitions) | Partition count = max parallelism |
| **Storage** | Tiered storage to S3 (infinite) | Local: 10k partitions × segment size |
| **Metadata** | KRaft controller quorum (3-5) | Scales to 1000s of brokers |
| **Schema Registry** | Read replicas + Redis cache | Write: single primary (low volume) |
| **MirrorMaker** | Add connector tasks (per partition) | 1 task per partition pair |

### Load Balancing

| Layer | Strategy | Details |
|-------|----------|---------|
| **Produce/Consume** | NLB (L4, cross-zone) | Preserves client IP for quotas; TLS pass-through |
| **Metadata** | Client-side cached metadata | `metadata.max.age.ms`; bootstrap servers list |
| **Schema Registry** | ALB + Target Group (ECS) | Round-robin; health checks on `/health` |
| **MirrorMaker** | Kafka Connect task distribution | One task per source partition group |

### Fault Tolerance

| Mechanism | Configuration | Purpose |
|-----------|---------------|---------|
| **Replication Factor** | 3 (default), 5 (critical) | Survive 2/4 broker failures |
| **Min In-Sync Replicas** | 2 (RF=3), 3 (RF=5) | `acks=all` requires this many acks |
| **Rack Awareness** | `broker.rack=az-id` | Replicas spread across AZs |
| **Unclean Leader Election** | `unclean.leader.election.enable=false` | Prevent data loss; prefer downtime |
| **Controller Quorum** | 3 or 5 controllers | Majority required for metadata writes |
| **Static Membership** | `group.instance.id` | Avoid rebalance storms on rolling restarts |
| **Cooperative Rebalancing** | `partition.assignment.strategy=cooperative-sticky` | Incremental rebalance; no stop-the-world |

### Availability & Disaster Recovery

| Scenario | Strategy | RTO | RPO |
|----------|----------|-----|-----|
| **Single Broker Failure** | ISR promotion; replica rebuild | < 30 sec | 0 |
| **AZ Failure** | Multi-AZ replicas serve traffic | 0 (automatic) | 0 |
| **Region Failure (Active-Passive)** | MirrorMaker 2 → DR cluster; DNS failover (Route 53) | < 5 min | < 1 sec (async) |
| **Region Failure (Active-Active)** | Stretch cluster (not recommended for Kafka) | N/A | N/A |
| **Data Corruption** | Tiered storage (S3) + replication | Restore from S3 | 0 (S3 durability) |
| **Schema Registry Failure** | RDS Multi-AZ failover | < 60 sec | 0 |

**DR Implementation (Active-Passive):**
```mermaid
flowchart LR
    Primary[Primary Region\nus-east-1] -->|MirrorMaker 2\nAsync Replication| DR[DR Region\nus-west-2]
    Primary -->|S3 CRR| DR_S3[(S3 DR Bucket)]
    Client[Clients] -->|Route 53\nFailover| Primary
    Client -.->|Failover| DR
    
    MirrorMaker2[MirrorMaker 2 Tasks] -->|Checkpoint Topic\nOffset Sync| DR
    MirrorMaker2 -->|Heartbeat Topic\nLiveness| DR
```

### Performance Optimization

| Optimization | Impact | Implementation |
|--------------|--------|----------------|
| **Zero-Copy Reads** | 3-5x throughput, lower CPU | `sendfile` (default); disable with TLS |
| **Batch Compression** | 5-10x network reduction | `compression.type=zstd` (best ratio/speed) |
| **Producer Batching** | Higher throughput, lower latency | `linger.ms=5`, `batch.size=64KB` |
| **Fetch Size Tuning** | Reduce round-trips | `fetch.max.bytes=50MB`, `fetch.min.bytes=1` |
| **Page Cache Sizing** | Serve 95%+ reads from memory | Broker heap 6GB; rest for page cache (32GB+ RAM) |
| **Tiered Storage** | 90% storage cost reduction | `remote.log.storage.system.enable=true` |
| **Consumer Fetch Parallelism** | Higher consume throughput | `max.poll.records=500`, `fetch.max.wait.ms=500` |
| **KRaft Metadata** | Faster metadata ops | No ZooKeeper; linearizable reads from local log |

---

## 9. Security & Data Protection

### Authentication
| Method | Use Case | Configuration |
|--------|----------|---------------|
| **SASL/SCRAM-SHA-512** | Service-to-service (default) | `sasl.mechanism=SCRAM-SHA-512`; secrets in Secrets Manager |
| **mTLS** | High-security, cross-account | ACM certificates; `ssl.client.auth=required` |
| **IAM Authentication** | AWS-native clients | `AWS_MSK_IAM` SASL mechanism; IAM policies for access |
| **OAuth2/OIDC** | Enterprise SSO integration | `sasl.mechanism=OAUTHBEARER`; token callback handler |

### Authorization (ACLs)
```bash
# Example ACLs
# Producer access to topic
kafka-acls --add --allow-principal User:producer-svc \
  --producer --topic orders --cluster my-cluster

# Consumer group access
kafka-acls --add --allow-principal User:consumer-svc \
  --consumer --topic orders --group order-processors --cluster my-cluster

# Admin access
kafka-acls --add --allow-principal User:admin \
  --operation ALL --cluster my-cluster

# Schema Registry access
kafka-acls --add --allow-principal User:schema-registry \
  --operation READ --topic _schemas --cluster my-cluster
```

### Data Encryption
| Layer | Mechanism | Key Management |
|-------|-----------|----------------|
| **In Transit (Client-Broker)** | TLS 1.3 | ACM certificates (public) or self-signed (private CA) |
| **In Transit (Inter-Broker)** | TLS 1.3 | MSK managed certificates |
| **At Rest (EBS)** | AES-256 | AWS KMS (CMK per cluster) |
| **At Rest (S3 Tiered)** | AES-256 (SSE-S3 or SSE-KMS) | KMS CMK; bucket key for cost |
| **At Rest (Schema Registry DB)** | AES-256 | RDS encryption (KMS) |
| **At Rest (Connect Secrets)** | Envelope encryption | Secrets Manager (KMS) |

### PII / Sensitive Data Handling
- **Field-level encryption**: Producer encrypts sensitive fields before send (envelope encryption with KMS)
- **Schema-based masking**: Schema Registry rules to redact PII in non-prod environments
- **Log compaction with tombstones**: Delete events for GDPR right-to-erasure (key + null value)
- **Retention enforcement**: Separate topics for PII with shorter retention
- **Audit logging**: All produce/consume/admin to CloudTrail + OpenSearch

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **Producer Flood** | Quotas: `producer_byte_rate`, `producer_request_rate` per client-id |
| **Consumer Lag Attack** | Quotas: `consumer_byte_rate`; monitor lag alerts |
| **Metadata Storm** | `metadata.max.age.ms`; client-side caching; KRaft efficiency |
| **Schema Registry DoS** | Rate limit `/subjects` writes; cache schemas in Redis |
| **Large Message DoS** | `message.max.bytes=10MB`; `replica.fetch.max.bytes` |
| **Zombie Consumers** | `max.poll.interval.ms`; `session.timeout.ms`; static membership |

### Audit Logging
| Event | Log Destination | Retention |
|-------|-----------------|-----------|
| **Admin Operations** (topic create/delete, ACL changes) | CloudTrail + Kafka `__audit` topic | 7 years |
| **Produce/Consume (metadata only)** | Kafka `__audit` topic (sampling 1%) | 90 days |
| **Schema Changes** | Schema Registry audit log → CloudWatch | 7 years |
| **AuthN/AuthZ Failures** | CloudWatch Logs + Security Hub | 1 year |
| **DR Failover Events** | CloudTrail + custom audit topic | 7 years |

---

## 10. Observability & Operations

### Metrics (Key Dashboards)

| Category | Metrics | Alert Threshold |
|----------|---------|-----------------|
| **Cluster Health** | `ActiveControllerCount=1`, `OfflinePartitionsCount=0`, `UnderReplicatedPartitions=0` | > 0 for 1 min |
| **Broker Health** | `CPUUtilization`, `MemoryUtilization`, `DiskUtilization`, `NetworkIn/Out` | CPU > 80%, Disk > 85% |
| **Produce Latency** | `ProduceLatencyMs.p50/p99`, `RequestLatencyMs.p99` | p99 > 10ms |
| **Fetch Latency** | `FetchLatencyMs.p50/p99`, `FetchThrottleTimeMs` | p99 > 5ms |
| **Consumer Lag** | `RecordsLagMax`, `RecordsLagAvg`, `FetchRate` | Lag > 1M for 5 min |
| **Replication** | `ReplicaLagMax`, `IsrExpands/Shrinks`, `LeaderElectionRate` | ReplicaLag > 10k |
| **Tiered Storage** | `RemoteStorageBytesOffloaded`, `RemoteFetchLatencyMs`, `RemoteCopyErrors` | Errors > 0 |
| **Schema Registry** | `SchemaRegistryRequestLatency`, `SchemaCacheHitRatio`, `CompatibilityCheckFailures` | Latency p99 > 100ms |
| **MirrorMaker** | `MirrorLag`, `MirrorCheckpointLag`, `MirrorTaskStatus` | Lag > 100k |

### Logging
- **Structured JSON logs**: All components (brokers, Schema Registry, MirrorMaker, Connect)
- **Correlation IDs**: `trace-id` header propagated through produce/consume; X-Ray trace ID
- **Log Levels**: INFO for lifecycle, WARN for retries, ERROR for failures
- **Key Log Events**: Leader election, ISR changes, rebalance, quota violations, schema registration
- **Retention**: CloudWatch Logs 30 days; OpenSearch 1 year for audit

### Distributed Tracing
```mermaid
flowchart LR
    Producer[Producer] -->|trace-id header| Broker[Broker]
    Broker -->|trace-id| Consumer[Consumer]
    Consumer -->|trace-id| Downstream[Downstream Service]
    Broker -.->|X-Ray Segment| XRay[AWS X-Ray]
    Consumer -.->|X-Ray Segment| XRay
    SchemaReg[Schema Registry] -.->|X-Ray Segment| XRay
```
- **Instrumentation**: OpenTelemetry Java/Go agents; Kafka client interceptors
- **Sampling**: 10% baseline; 100% for errors; tail-based sampling for latency
- **Context Propagation**: W3C TraceContext headers in Kafka record headers

### Alerting (Critical Alerts)

| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| **ControllerDown** | `ActiveControllerCount != 1` | P0 | Check controller logs; verify quorum |
| **UnderReplicatedPartitions** | `UnderReplicatedPartitions > 0` for 5m | P1 | Check broker health; disk/network |
| **OfflinePartitions** | `OfflinePartitionsCount > 0` | P0 | Immediate: check broker, ISR, controller |
| **ConsumerLagHigh** | `RecordsLagMax > 1,000,000` for 5m | P1 | Scale consumers; check processing latency |
| **DiskSpaceCritical** | `DiskUtilization > 90%` | P1 | Trigger tiered offload; add brokers |
| **SchemaRegistryDown** | Health check fails 3x | P1 | Check RDS; ECS service; restart tasks |
| **MirrorMakerLagHigh** | `MirrorLag > 100,000` for 10m | P2 | Check network; scale MirrorMaker tasks |
| **QuotaViolation** | `QuotaExceededRate > 0` | P2 | Identify client; adjust quota or investigate |

### Operational Recovery Procedures

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Broker Down** | CloudWatch alarm + broker logs | 1. Verify AZ health 2. Replace instance (MSK auto) 3. Monitor replica rebuild 4. Verify ISR restored |
| **Consumer Lag Spike** | Lag dashboard + consumer logs | 1. Check consumer errors 2. Scale consumer instances 3. Optimize processing 4. Consider pause/resume |
| **Schema Compatibility Failure** | Schema Registry logs + producer errors | 1. Identify breaking change 2. Register compatible schema 3. Deploy fixed producer |
| **Cross-Region Replication Lag** | MirrorMaker metrics + network | 1. Check Direct Connect health 2. Scale MirrorMaker tasks 3. Increase `replication.factor` |
| **Tiered Storage Fetch Errors** | Broker logs + S3 metrics | 1. Check S3 permissions 2. Verify KMS key 3. Retry offload; monitor `RemoteCopyErrors` |
| **Controller Election Storm** | Controller logs + `LeaderElectionRate` | 1. Check metadata size 2. Reduce topic configs 3. Stabilize cluster |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **Kafka (KRaft) over Pulsar/Redpanda** | Mature ecosystem; exactly-once; tiered storage (KIP-405); MSK managed; largest talent pool | Pulsar: tiered storage native, geo-replication; Redpanda: simpler, WASM transforms; but smaller ecosystem |
| **MSK Provisioned + Serverless** | Provisioned for baseline; Serverless for burst/unknown workloads; IAM integration | Self-managed EC2: full control but high ops burden; Confluent Cloud: multi-cloud but cost |
| **Tiered Storage to S3** | 10x cost savings for cold data; infinite scale; CRR for DR; S3 Express for low-latency tier | EBS only: cost-prohibitive at PB scale; HDFS: operational complexity |
| **Schema Registry (PostgreSQL + Redis)** | ACID for compatibility; low write volume; read replicas for scale | DynamoDB: eventual consistency risks compatibility; etcd: not relational |
| **MirrorMaker 2 for DR** | Built-in; exactly-once; checkpointing; topic rename; active-passive pattern | Custom replication: reinventing wheel; uReplicator: deprecated |
| **NLB (L4) over ALB (L7)** | Preserves client IP for quotas/ACLs; lower latency; TLS pass-through for mTLS | ALB: HTTP/2, WAF integration; but terminates TLS, loses client IP |
| **Cooperative Sticky Rebalancing** | Minimizes disruption; preserves locality; no stop-the-world | Eager rebalance: simpler but causes full pause; range assignor: sticky but not cooperative |
| **Static Membership for Stateful Consumers** | Avoids rebalance on rolling restarts; preserves local state (RocksDB) | Dynamic membership: simpler but causes rebalance storms |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Pulsar** | BookKeeper operational complexity; smaller ecosystem; MSK doesn't support Pulsar |
| **Redpanda** | No tiered storage (yet); no exactly-once transactions; younger ecosystem |
| **RabbitMQ / SQS** | No replay; no ordering at scale; not a log |
| **ZooKeeper + Kafka** | Dual system ops burden; KRaft is production-ready since Kafka 3.3 |
| **Active-Active Multi-Region** | Kafka not designed for multi-master; split-brain risk; async replication preferred |
| **ksqlDB / Flink embedded** | Separation of concerns; stream processing is separate platform |
| **Custom Schema Store** | Reinventing compatibility checks; Confluent/Apicurio battle-tested |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Partition Count Ceiling** | 10k partitions/broker limits max parallelism | Plan partition count upfront; use key design for even distribution |
| **No Per-Message Priority** | Cannot prioritize critical events | Separate high-priority topic; consumer priority logic |
| **No Per-Message TTL/Delay** | Cannot schedule future delivery | Use separate scheduler (Quartz, Temporal) → produce at scheduled time |
| **Rebalance Overhead** | Large consumer groups (1000+) rebalance slowly | Static membership; cooperative assignor; limit group size |
| **Schema Evolution Complexity** | Breaking changes require careful coordination | Strict compatibility policy; CI/CD schema validation; contract testing |
| **Cross-Region Latency** | Async replication lag (100ms-1s) | Accept for DR; active-active not feasible for log |

### Future Improvements

| Improvement | Timeline | Effort |
|-------------|----------|--------|
| **Kafka 4.0 / KRaft Stabilization** | Near-term | Low (MSK managed) |
| **Tiered Storage to S3 Express One Zone** | Near-term | Medium (latency-sensitive tier) |
| **KIP-932: Share Groups (Consumer Groups v2)** | Medium-term | High (new protocol) |
| **KIP-848: Topic/Partition Quotas** | Medium-term | Medium |
| **Schema Registry: Rule-based Evolution (CEL)** | Medium-term | Medium |
| **Active-Active with Cluster Linking (Confluent)** | Long-term | High (requires Confluent) |
| **WASM Transforms on Broker (Redpanda-style)** | Long-term | High (custom fork) |
| **Tiered Compaction (Incremental Compaction)** | Long-term | High (KIP in progress) |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Partitioned Commit Log (Kafka/KRaft)**: Append-only, replicated log as the source of truth — enables replay, ordering per partition, and decouples producers/consumers.
2. **Tiered Storage (Local NVMe + S3)**: Hot data on broker disks for latency; cold data offloaded to S3 for 10x cost savings and infinite retention.
3. **Exactly-Once via Idempotent + Transactional Producers**: PID + sequence numbers for deduplication; transactional markers for atomic multi-partition writes; read_committed isolation for consumers.
4. **Schema Registry with Compatibility Guarantees**: Centralized Avro/Protobuf schemas with backward/forward/full compatibility checks; prevents producer/consumer breakage.
5. **Active-Passive DR with MirrorMaker 2**: Async cross-region replication with checkpointing; Route 53 failover; RPO < 1s, RTO < 5 min.

### Biggest Technical Challenges
1. **Partition Count Management**: 1M partitions at scale requires careful capacity planning; controller metadata overhead; rebalance storms.
2. **Consumer Lag at Scale**: 20M events/sec consume rate means even small processing delays accumulate massive lag quickly; requires horizontal scaling + backpressure.
3. **Schema Evolution Safety**: Ensuring backward/forward compatibility across thousands of schemas and services; requires governance + CI/CD integration.
4. **Cross-Region Replication Consistency**: Async replication means DR region may lag; exactly-once replication with MirrorMaker 2 adds complexity.
5. **Tiered Storage Fetch Latency**: Cold reads from S3 add 50-200ms; requires careful `local.retention.ms` tuning and prefetch strategies.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Availability** | Strong consistency (acks=all, min.insync=2) | Availability during minority partition (unclean election disabled) |
| **Latency vs Cost** | Tiered storage (S3 for cold) | Cold read latency (50-200ms) vs 10x storage cost savings |
| **Ordering vs Parallelism** | Per-partition ordering | Global ordering (requires single partition = no parallelism) |
| **Exactly-Once vs Throughput** | Transactional producers for critical flows | ~20% throughput overhead vs idempotent-only |
| **Operational Simplicity vs Control** | MSK Managed | Custom broker configs; no direct JVM tuning |

### Potential Follow-up Questions
1. **How would you handle a "poison pill" message that crashes consumers repeatedly?**
   - Dead letter queue (DLQ) via Kafka Connect error handling; max retries + DLQ topic; alert on DLQ growth; replay after fix.

2. **How do you migrate a topic from 100 to 1000 partitions without downtime?**
   - `kafka-topics --alter --partitions 1000`; produces new partitions; existing data stays; consumers rebalance incrementally (cooperative sticky); key hash changes for new partitions only.

3. **What happens if Schema Registry is down during produce?**
   - Producers cache schemas locally (default 1000); cache hit → produce continues; cache miss → produce fails; deploy Schema Registry with multi-AZ RDS + Redis cache for HA.

4. **How do you debug a consumer lag spike in production?**
   - Check: consumer errors/logs, processing time per batch, `max.poll.interval.ms`, partition assignment balance, broker fetch latency, GC pauses, downstream dependency latency.

5. **How would you implement "delayed message delivery" (send in 1 hour)?**
   - Not native to Kafka. Options: (a) Separate scheduler (Quartz/Temporal) produces at scheduled time; (b) Delay topic with TTL + compacted "timer" topic + consumer that re-produces; (c) Pulsar/Redpanda have native delay.

6. **How do you handle GDPR "right to be forgotten" in an append-only log?**
   - Log compaction with tombstone (key + null value); encrypt PII fields with per-user key; delete encryption key → data unreadable; retention policy for PII topics.

7. **What metrics would you alert on for a 100-broker cluster?**
   - `OfflinePartitionsCount > 0`, `UnderReplicatedPartitions > 0`, `ActiveControllerCount != 1`, `DiskUtilization > 85%`, `ConsumerLagMax > 1M`, `ReplicaLagMax > 10k`, `RequestLatencyP99 > 10ms`.

8. **How does KRaft metadata quorum differ from ZooKeeper?**
   - Single system (no external ZK); metadata in Kafka log (replicated via Raft); linearizable reads from local log; scales to 1000s brokers; no ZK operational burden.

---

*Document Version: 1.0*  
*Generated: 2026-12-06*  
*Template: Generic_format.md v1.0*  
*Sources: grokking-system-design (Kafka deep-dive, message-queues, event-sourcing-CQRS), awesome-system-design (queues-and-kafka, distributed-message-queue), system-design-explainer NOTES.md, system-design-primer*