# System Design: Design a CDC Pipeline

## 1. Problem Understanding

**Problem Statement:**
Design a Change Data Capture (CDC) pipeline that captures database changes (inserts, updates, deletes) in real-time from source databases and delivers them to downstream consumers (data warehouses, search indexes, caches, microservices) with exactly-once semantics, schema evolution support, and multi-tenant isolation. The pipeline must handle high-throughput change streams, support backfill/replay, and provide operational visibility.

**Clarifying Questions:**
- What source databases are supported (PostgreSQL, MySQL, MongoDB, SQL Server, Oracle)?
- What is the expected change event volume (events/sec, peak burst)?
- What downstream targets are required (Kafka, S3, data warehouse, search index, cache)?
- What are the latency requirements (end-to-end: sub-second, seconds, minutes)?
- Is exactly-once delivery required, or is at-least-once with idempotent consumers acceptable?
- What schema evolution policies are needed (backward/forward compatibility, Avro/Protobuf)?
- Are there multi-tenancy requirements (separate connectors, quotas, isolation)?
- What are the compliance requirements (PII handling, encryption, audit logging)?

**Scope & Assumptions:**
- Support PostgreSQL and MySQL as primary sources (logical replication / binlog)
- Deliver to Apache Kafka as the primary event backbone; secondary sinks: S3, OpenSearch, Redis
- Exactly-once semantics via transactional outbox + idempotent consumers
- Schema Registry with Avro for schema evolution and validation
- Multi-tenant: each tenant gets isolated connectors, topics, and quotas
- Backfill/replay capability for historical data and schema migrations
- Retention: 7 days in Kafka, 1 year in S3 (Parquet), 30 days in OpenSearch
- Out of scope: CDC from NoSQL (DynamoDB Streams, MongoDB Change Streams) — can be added as connectors

**Actors / User Roles:**
- **Data Engineer:** Configures connectors, manages schemas, monitors pipeline health
- **Downstream Consumer:** Services reading change events (analytics, search, cache invalidation)
- **Platform Operator:** Manages infrastructure, capacity, upgrades, incident response
- **Compliance Auditor:** Reviews PII handling, access logs, data lineage

## 2. Requirements

### Functional Requirements (FR)
- **FR1:** Capture INSERT, UPDATE, DELETE changes from source databases in real-time (< 1s latency)
- **FR2:** Deliver change events to Kafka with exactly-once semantics
- **FR3:** Support schema evolution (add/remove fields, type changes) with backward/forward compatibility
- **FR4:** Provide Schema Registry for schema validation, versioning, and compatibility checks
- **FR5:** Enable connector lifecycle management (create, pause, resume, delete, restart from offset)
- **FR6:** Support backfill/replay from arbitrary LSN/GTID position or timestamp
- **FR7:** Multi-tenant isolation: separate connectors, topics, quotas, and access control per tenant
- **FR8:** Dead letter queue (DLQ) for unprocessable events with retry and manual replay
- **FR9:** Metrics and alerting for lag, throughput, errors, schema violations
- **FR10:** Snapshot + incremental sync for initial load and recovery

### Non-Functional Requirements (NFR)
- **NFR1:** Availability: 99.95% for ingestion; 99.9% for delivery
- **NFR2:** End-to-end latency: P99 < 500ms (source commit → Kafka available)
- **NFR3:** Throughput: 100K events/sec baseline, 500K events/sec peak per connector
- **NFR4:** Scalability: Horizontal scaling of connectors and consumers; partition by table/tenant
- **NFR5:** Durability: Zero data loss; at-least-once at source, exactly-once at sink
- **NFR6:** Schema compatibility: Enforce BACKWARD compatibility by default; FORWARD/FULL opt-in
- **NFR7:** Multi-region: Active-passive for DR; active-active for geo-distributed tenants (future)

### Out of Scope
- CDC from non-relational sources (DynamoDB, MongoDB, Cassandra) — separate connectors
- Complex event processing / stream transformations (use Flink/KSQL downstream)
- Cross-database distributed transactions (2PC) — not supported by CDC
- Real-time SQL queries on change stream — use materialized views downstream
- Automatic schema migration of source databases — DBA responsibility

## 3. Capacity Estimation

### User / Traffic Estimation
- **Source databases:** 50 databases across 10 tenants
- **Tables per database:** 200 avg (10K total tables)
- **Change rate:** 10K events/sec average, 100K events/sec peak (flash sales, batch jobs)
- **Event size:** 500 bytes avg (before compression), 2 KB max (wide tables with JSONB)
- **Daily event volume:** 864M events/day (10K × 86,400)
- **Peak burst factor:** 10x during batch windows → 100K events/sec sustained for 30 min

### Read / Write Ratio
- **Write (ingestion):** 100% of change events from sources
- **Read (consumption):** 
  - Analytics consumers: 5 consumer groups reading full stream
  - Search indexers: 3 consumer groups (incremental)
  - Cache invalidators: 10 consumer groups (filtered by table)
  - Backfill/replay: Occasional, sequential reads from earliest offset

### Storage Estimation
- **Kafka retention (7 days):** 864M events/day × 500 bytes × 7 days = ~3 TB raw
- **With compression (Snappy, ~3x):** ~1 TB in Kafka
- **S3 Parquet (1 year, partitioned by date/table):** 864M × 500 bytes × 365 / 10 (Parquet compression) = ~15 TB
- **OpenSearch (30 days, indexed):** 864M × 500 bytes × 30 × 3 (index overhead) = ~39 TB
- **Schema Registry:** Negligible (< 1 GB for 10K schemas × 10 versions)

### Bandwidth Estimation
- **Ingress (source → connector):** 100K events/sec × 500 bytes = 50 MB/sec = 400 Mbps sustained
- **Peak ingress:** 500 MB/sec = 4 Gbps
- **Kafka internal replication (3x):** 1.5 GB/sec = 12 Gbps cross-AZ
- **Egress (Kafka → consumers):** 5 consumer groups × 50 MB/sec = 250 MB/sec = 2 Gbps
- **S3 write (daily batch):** 1 TB/day = 12 MB/sec avg, burst 100 MB/sec during compaction

### Key Observations
- **Partition strategy critical:** Partition by `table_name` + `tenant_id` ensures ordering per table and tenant isolation
- **Compression essential:** Snappy/Zstd on Kafka reduces storage 3x and network 3x
- **Schema Registry overhead minimal:** Schema IDs (4 bytes) replace full schema in each event
- **Backfill bandwidth:** Full table scan can saturate DB read replicas; throttle to 10% of replica capacity
- **Multi-tenant quotas:** Enforce per-tenant event rate limits to prevent noisy neighbor

## 4. API Design

### API Endpoints

| Endpoint | Method | Description | Auth |
|---|---|---|---|
| `/api/v1/connectors` | POST | Create a new CDC connector | Bearer Token |
| `/api/v1/connectors` | GET | List connectors (with filters) | Bearer Token |
| `/api/v1/connectors/{id}` | GET | Get connector status, config, metrics | Bearer Token |
| `/api/v1/connectors/{id}` | PUT | Update connector configuration | Bearer Token |
| `/api/v1/connectors/{id}` | DELETE | Delete connector and its offsets | Bearer Token |
| `/api/v1/connectors/{id}/pause` | POST | Pause connector (stop polling) | Bearer Token |
| `/api/v1/connectors/{id}/resume` | POST | Resume connector from last offset | Bearer Token |
| `/api/v1/connectors/{id}/restart` | POST | Restart from specific LSN/GTID/timestamp | Bearer Token |
| `/api/v1/connectors/{id}/offsets` | GET | Get current offsets per partition | Bearer Token |
| `/api/v1/connectors/{id}/offsets` | PUT | Manually set offsets (recovery) | Bearer Token |
| `/api/v1/schemas` | POST | Register new schema version | Bearer Token |
| `/api/v1/schemas/subjects/{subject}/versions` | GET | List schema versions for subject | Bearer Token |
| `/api/v1/schemas/subjects/{subject}/versions/{version}` | GET | Get specific schema version | Bearer Token |
| `/api/v1/schemas/subjects/{subject}/compatibility` | GET/PUT | Get/set compatibility level | Bearer Token |
| `/api/v1/tenants/{tenantId}/quotas` | GET/PUT | Get/set tenant quotas | Admin Token |
| `/api/v1/health` | GET | Pipeline health check | None |

### Request/Response Models

**Create Connector Request:**
```json
{
  "name": "pg-orders-prod",
  "tenant_id": "tenant-acme",
  "source": {
    "type": "postgresql",
    "host": "pg-prod.acme.internal",
    "port": 5432,
    "database": "orders",
    "username": "cdc_user",
    "password_secret": "arn:aws:secretsmanager:...",
    "publication": "cdc_publication",
    "slot_name": "cdc_slot_orders"
  },
  "tables": {
    "include": ["public.orders", "public.order_items", "public.customers"],
    "exclude": ["public.audit_log"]
  },
  "sink": {
    "type": "kafka",
    "bootstrap_servers": "kafka-prod:9092",
    "topic_prefix": "cdc.tenant-acme",
    "partition_strategy": "table_tenant",
    "key_strategy": "primary_key"
  },
  "schema_registry": {
    "url": "https://schema-registry.prod",
    "compatibility": "BACKWARD"
  },
  "snapshot": {
    "mode": "initial",
    "batch_size": 10000,
    "max_parallelism": 4
  },
  "quotas": {
    "max_events_per_sec": 50000,
    "max_storage_gb": 100
  }
}
```

**Connector Status Response:**
```json
{
  "id": "conn-abc123",
  "name": "pg-orders-prod",
  "state": "RUNNING",
  "health": "HEALTHY",
  "source": { "type": "postgresql", "lsn": "0/1A2B3C4D" },
  "sink": { "type": "kafka", "topic": "cdc.tenant-acme.orders", "lag": 12 },
  "metrics": {
    "events_per_sec": 1250,
    "bytes_per_sec": 625000,
    "latency_ms_p50": 45,
    "latency_ms_p99": 180,
    "errors_last_hour": 0,
    "schema_violations_last_hour": 0
  },
  "offsets": {
    "partition_0": "0/1A2B3C4D",
    "partition_1": "0/1A2B3C00"
  },
  "created_at": "2024-01-15T10:00:00Z",
  "updated_at": "2024-01-15T10:30:00Z"
}
```

**Schema Registration Request:**
```json
{
  "subject": "cdc.tenant-acme.orders-value",
  "schema": {
    "type": "record",
    "name": "Order",
    "namespace": "com.acme.cdc",
    "fields": [
      {"name": "op", "type": "string"},
      {"name": "ts_ms", "type": "long"},
      {"name": "before", "type": ["null", "OrderValue"], "default": null},
      {"name": "after", "type": ["null", "OrderValue"], "default": null},
      {"name": "source", "type": "SourceInfo"},
      {"name": "transaction", "type": ["null", "TransactionInfo"], "default": null}
    ]
  },
  "schema_type": "AVRO"
}
```

### Authentication / Authorization
- **Authentication:** JWT Bearer tokens issued by identity provider (OIDC)
- **Authorization:** RBAC with roles:
  - `cdc.admin`: Full access to all connectors, schemas, tenants
  - `cdc.tenant_admin`: Manage connectors/schemas within own tenant
  - `cdc.operator`: Read-only access to metrics, health; can pause/resume
  - `cdc.consumer`: Read access to Schema Registry for consumer development
- **Tenant isolation:** All API calls scoped to `tenant_id` claim in JWT; cross-tenant access denied

### Pagination / Filtering
- **List connectors:** `?tenant_id=tenant-acme&state=RUNNING&page=1&size=20`
- **List schemas:** `?subject_prefix=cdc.tenant-acme.&page=1&size=50`
- **Cursor-based pagination** for large result sets using `next_token`

### Idempotency
- **Connector creation:** Idempotent via `name` + `tenant_id` unique constraint; repeat POST returns existing
- **Schema registration:** Idempotent — identical schema returns existing version number
- **Offset commits:** Idempotent via Kafka consumer group protocol (exactly-once semantics)
- **Backfill restart:** Idempotent — uses deterministic snapshot chunk boundaries

### Error Handling
- `400`: Invalid configuration (missing required fields, invalid regex, schema parse error)
- `401`: Missing/invalid/expired JWT token
- `403`: Insufficient permissions (cross-tenant access, admin-only operation)
- `404`: Connector/schema/tenant not found
- `409`: Conflict (connector name exists, schema compatibility violation)
- `422`: Unprocessable (source DB unreachable, slot conflict, invalid LSN)
- `429`: Rate limited (per-tenant API quota: 100 req/min)
- `503`: Service unavailable (Kafka/Schema Registry down, maintenance mode)

## 5. Data Model & Database Design

### Core Entities

| Entity | Description | Key Attributes |
|---|---|---|
| **Connector** | CDC pipeline instance for one source database | `id`, `tenant_id`, `name`, `source_config`, `sink_config`, `state`, `offsets`, `created_at` |
| **ChangeEvent** | Single database change (insert/update/delete) | `event_id`, `connector_id`, `table`, `op`, `ts_ms`, `before`, `after`, `source`, `transaction` |
| **Schema** | Avro/Protobuf schema for a subject | `subject`, `version`, `schema_id`, `schema_definition`, `compatibility`, `created_at` |
| **Offset** | Consumer position per partition | `connector_id`, `partition`, `offset`, `lsn`, `updated_at` |
| **Tenant** | Multi-tenant isolation boundary | `id`, `name`, `quotas`, `settings`, `created_at` |
| **DLQEvent** | Failed event for manual inspection | `event_id`, `connector_id`, `original_event`, `error`, `retry_count`, `created_at` |

### Database Selection

| Data | Store | Justification |
|---|---|---|
| **Connector metadata, offsets, tenant config** | **PostgreSQL** (RDS/Aurora) | ACID for connector state transitions; relational queries for dashboards; advisory locks for leader election |
| **Change events (stream)** | **Apache Kafka** (MSK / self-managed) | High-throughput, partitioned, replayable log; exactly-once semantics; consumer groups |
| **Schemas** | **Schema Registry** (Confluent / Apicurio / AWS Glue Schema Registry) | Schema versioning, compatibility checking, ID-based encoding |
| **Cold storage / analytics** | **Amazon S3** (Parquet, partitioned by date/table/tenant) | Cost-effective, columnar, queryable by Athena/Trino/Spark |
| **Search / debugging** | **OpenSearch** (30-day rolling indices) | Full-text search on event payloads; log-style debugging |
| **Hot cache / lookups** | **Redis** (ElastiCache) | Connector health cache, schema ID → schema mapping, rate limit counters |

### Schema Design (PostgreSQL - Connector Metadata)

```sql
CREATE TABLE tenants (
    id VARCHAR(64) PRIMARY KEY,
    name VARCHAR(256) NOT NULL,
    quotas JSONB NOT NULL DEFAULT '{"max_events_per_sec": 10000, "max_connectors": 10}',
    settings JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE connectors (
    id VARCHAR(64) PRIMARY KEY,
    tenant_id VARCHAR(64) NOT NULL REFERENCES tenants(id),
    name VARCHAR(256) NOT NULL,
    source_type VARCHAR(32) NOT NULL, -- 'postgresql', 'mysql'
    source_config JSONB NOT NULL,     -- host, port, db, publication, slot, credentials ref
    sink_type VARCHAR(32) NOT NULL,   -- 'kafka'
    sink_config JSONB NOT NULL,       -- bootstrap_servers, topic_prefix, partition_strategy
    schema_registry_config JSONB NOT NULL,
    snapshot_config JSONB NOT NULL,
    state VARCHAR(32) NOT NULL,       -- 'CREATING', 'RUNNING', 'PAUSED', 'ERROR', 'DELETING'
    health VARCHAR(32) NOT NULL,      -- 'HEALTHY', 'DEGRADED', 'UNHEALTHY'
    error_message TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (tenant_id, name)
);

CREATE TABLE connector_offsets (
    connector_id VARCHAR(64) NOT NULL REFERENCES connectors(id) ON DELETE CASCADE,
    partition_id VARCHAR(128) NOT NULL, -- e.g., 'public.orders-0'
    offset_value VARCHAR(256) NOT NULL, -- LSN/GTID/offset
    lsn VARCHAR(64),                    -- PostgreSQL LSN for precise recovery
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (connector_id, partition_id)
);

CREATE TABLE dlq_events (
    id BIGSERIAL PRIMARY KEY,
    connector_id VARCHAR(64) NOT NULL REFERENCES connectors(id),
    partition_id VARCHAR(128) NOT NULL,
    offset_value VARCHAR(256) NOT NULL,
    event_payload JSONB NOT NULL,
    error_type VARCHAR(64) NOT NULL,    -- 'SCHEMA_VIOLATION', 'SERIALIZATION_ERROR', 'SINK_UNAVAILABLE'
    error_message TEXT NOT NULL,
    retry_count INT NOT NULL DEFAULT 0,
    status VARCHAR(32) NOT NULL DEFAULT 'PENDING', -- 'PENDING', 'RETRYING', 'RESOLVED', 'DISCARDED'
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    resolved_at TIMESTAMPTZ
);

CREATE INDEX idx_connectors_tenant_state ON connectors(tenant_id, state);
CREATE INDEX idx_offsets_connector ON connector_offsets(connector_id);
CREATE INDEX idx_dlq_connector_status ON dlq_events(connector_id, status);
```

### Schema Design (Kafka Event Format - Avro)

```json
{
  "type": "record",
  "name": "ChangeEvent",
  "namespace": "com.acme.cdc",
  "fields": [
    {"name": "event_id", "type": "string", "doc": "UUID v7 (timestamp-ordered)"},
    {"name": "connector_id", "type": "string"},
    {"name": "tenant_id", "type": "string"},
    {"name": "table", "type": "string"},
    {"name": "op", "type": {"type": "enum", "name": "Operation", "symbols": ["c", "u", "d", "r", "t"]}},
    {"name": "ts_ms", "type": "long", "logicalType": "timestamp-millis"},
    {"name": "before", "type": ["null", "RecordValue"], "default": null},
    {"name": "after", "type": ["null", "RecordValue"], "default": null},
    {"name": "source", "type": "SourceInfo"},
    {"name": "transaction", "type": ["null", "TransactionInfo"], "default": null}
  ]
}
```

### Indexing Strategy
- **PostgreSQL:** Primary keys on `connectors(id)`, `tenants(id)`; composite index on `(tenant_id, state)` for tenant-scoped listings
- **Kafka:** Partition by `tenant_id + table_name` (consistent hash); key = primary key columns (ensures per-row ordering)
- **S3:** Partitioned by `tenant_id`, `table_name`, `year`, `month`, `day` for Athena/Trino predicate pushdown
- **OpenSearch:** Daily indices `cdc-events-tenant-{tenant_id}-{yyyy.MM.dd}`; routing on `table_name`

### Partitioning / Sharding
- **Kafka partitions:** 100 partitions per tenant (configurable); key = `tenant_id + table_name + primary_key_hash`
- **Connector parallelism:** One connector task per table (or table group); max 4 parallel snapshot tasks
- **PostgreSQL replication slots:** One slot per connector; `pgoutput` plugin for logical decoding
- **Schema Registry:** Subject per `topic-value` and `topic-key`; compatibility per subject

### Data Lifecycle
- **Kafka:** 7-day retention (168 hours); compacted topics for current-state snapshots (key = PK)
- **S3:** Daily Parquet files; lifecycle: Standard (30 days) → IA (90 days) → Glacier (1 year) → Deep Archive (7 years)
- **OpenSearch:** 30-day rolling indices; ILM policy: hot (7 days) → warm (23 days) → delete
- **DLQ:** Retain 30 days; auto-discard after 10 retries; manual replay via API
- **Offsets:** Retained indefinitely in PostgreSQL; Kafka `__consumer_offsets` topic 7-day retention

## 6. High-Level Architecture

### Architecture Diagram (Mermaid - Generic)

```mermaid
graph TB
    direction LR
    
    %% Sources
    subgraph Sources["Source Databases"]
        PG1[(PostgreSQL<br/>Logical Replication)]
        PG2[(PostgreSQL<br/>Logical Replication)]
        MY1[(MySQL<br/>Binlog)]
    end
    
    %% Connectors
    subgraph Connectors["CDC Connectors"]
        Conn1[Connector Task 1<br/>Table Group A]
        Conn2[Connector Task 2<br/>Table Group B]
        Conn3[Connector Task N<br/>Table Group N]
        Snap[Snapshot Worker<br/>Initial Load / Backfill]
    end
    
    %% Processing
    subgraph Processing["Processing Layer"]
        SchemaReg[Schema Registry<br/>Avro/Protobuf]
        Transform[Optional Transform<br/>SMT / Filter / Mask]
    end
    
    %% Event Backbone
    subgraph EventBackbone["Event Backbone"]
        Kafka[(Apache Kafka<br/>Partitioned Topics)]
        DLQ[(Dead Letter Queue)]
    end
    
    %% Sinks
    subgraph Sinks["Downstream Consumers"]
        S3Sink[S3 / Data Lake<br/>Parquet, Partitioned]
        OSSink[OpenSearch<br/>Search & Debug]
        CacheSink[Redis / Cache<br/>Invalidation]
        Analytics[Analytics Engine<br/>Flink / Spark / Trino]
        Custom[Custom Consumers<br/>Microservices]
    end
    
    %% Control Plane
    subgraph ControlPlane["Control Plane"]
        API[Management API]
        MetaDB[(PostgreSQL<br/>Metadata & Offsets)]
        Metrics[Metrics & Alerting<br/>Prometheus / Grafana]
    end
    
    %% Flows
    PG1 -->|pgoutput plugin| Conn1
    PG2 -->|pgoutput plugin| Conn2
    MY1 -->|binlog reader| Conn3
    Snap -.->|Initial snapshot| Conn1
    Snap -.->|Initial snapshot| Conn2
    Snap -.->|Initial snapshot| Conn3
    
    Conn1 -->|Validate & Encode| SchemaReg
    Conn2 -->|Validate & Encode| SchemaReg
    Conn3 -->|Validate & Encode| SchemaReg
    
    SchemaReg -->|Schema ID + Payload| Transform
    Transform -->|Produce| Kafka
    Kafka -->|DLQ on failure| DLQ
    
    Kafka -->|Consumer Group| S3Sink
    Kafka -->|Consumer Group| OSSink
    Kafka -->|Consumer Group| CacheSink
    Kafka -->|Consumer Group| Analytics
    Kafka -->|Consumer Group| Custom
    
    API -->|CRUD| MetaDB
    API -->|Configure| Conn1
    API -->|Configure| Conn2
    API -->|Configure| Conn3
    Conn1 -->|Heartbeat/Offsets| MetaDB
    Conn2 -->|Heartbeat/Offsets| MetaDB
    Conn3 -->|Heartbeat/Offsets| MetaDB
    Kafka -->|Lag Metrics| Metrics
    Conn1 -->|Health Metrics| Metrics
    
    style PG1 fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style Kafka fill:#fff3e0,stroke:#f6e05e,stroke-width:2px
    style SchemaReg fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px
    style MetaDB fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
```

### Architecture Diagram (Mermaid - AWS-Specific)

```mermaid
graph TB
    direction LR
    
    %% Sources
    subgraph Sources["Source Databases (AWS)"]
        RDS_PG[(RDS PostgreSQL<br/>Logical Replication<br/>rds.logical_replication=1)]
        RDS_MY[(RDS MySQL<br/>Binlog<br/>binlog_format=ROW)]
        Aurora_PG[(Aurora PostgreSQL<br/>Logical Replication)]
    end
    
    %% Connectors (MSK Connect / Custom on ECS)
    subgraph Connectors["CDC Connectors (MSK Connect / ECS Fargate)"]
        ConnTask[Connector Tasks<br/>Debezium / Custom<br/>Auto-scaled]
        SnapWorker[Snapshot Workers<br/>Fargate Spot<br/>Parallel Initial Load]
    end
    
    %% Processing
    subgraph Processing["Processing & Governance"]
        GlueSchema[AWS Glue Schema Registry<br/>Avro/Protobuf/JSON]
        LambdaTransform[Lambda@Edge / Lambda<br/>SMT / PII Masking / Filter]
        EventBridge[EventBridge<br/>Schema Change Events]
    end
    
    %% Event Backbone
    subgraph EventBackbone["Event Backbone"]
        MSK[(Amazon MSK<br/>Kafka Clusters<br/>3-AZ, IAM Auth)]
        MSK_DLQ[(MSK Topic: DLQ<br/>Retention 30 days)]
    end
    
    %% Sinks
    subgraph Sinks["Downstream Consumers"]
        S3[S3 Data Lake<br/>Parquet, Hive Partitioning<br/>Athena / Redshift Spectrum]
        OpenSearch[Amazon OpenSearch Service<br/>30-day Rolling Indices]
        ElastiCache[ElastiCache Redis<br/>Cache Invalidation]
        Kinesis[Kinesis Data Analytics<br/>Flink for Real-time ETL]
        StepFn[Step Functions<br/>Orchestrated Workflows]
        LambdaConsumers[Lambda Consumers<br/>Event-driven Microservices]
    end
    
    %% Control Plane
    subgraph ControlPlane["Control Plane & Observability"]
        APIGW[API Gateway<br/>REST + WebSocket]
        LambdaAPI[Lambda: Connector Mgmt]
        RDS_Meta[(RDS PostgreSQL<br/>Metadata, Offsets, Tenants)]
        Secrets[Secrets Manager<br/>DB Credentials]
        CW[CloudWatch<br/>Metrics, Logs, Alarms]
        XRay[X-Ray<br/>Distributed Tracing]
        IAM[IAM / Lake Formation<br/>Fine-grained Access]
    end
    
    %% Flows
    RDS_PG -->|pgoutput| ConnTask
    RDS_MY -->|binlog| ConnTask
    Aurora_PG -->|pgoutput| ConnTask
    SnapWorker -.->|Snapshot| ConnTask
    
    ConnTask -->|Register/Validate| GlueSchema
    GlueSchema -->|Schema ID| LambdaTransform
    LambdaTransform -->|Produce| MSK
    MSK -->|Failed| MSK_DLQ
    
    MSK -->|Consumer| S3
    MSK -->|Consumer| OpenSearch
    MSK -->|Consumer| ElastiCache
    MSK -->|Consumer| Kinesis
    MSK -->|EventBridge| StepFn
    MSK -->|Direct| LambdaConsumers
    
    APIGW -->|Route| LambdaAPI
    LambdaAPI -->|CRUD| RDS_Meta
    LambdaAPI -->|Read| Secrets
    LambdaAPI -->|Configure| ConnTask
    ConnTask -->|Heartbeat| RDS_Meta
    ConnTask -->|Offsets| RDS_Meta
    MSK -->|Metrics| CW
    ConnTask -->|Metrics| CW
    LambdaAPI -->|Traces| XRay
    ConnTask -->|Traces| XRay
    
    style RDS_PG fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style MSK fill:#fff3e0,stroke:#f6e05e,stroke-width:2px
    style GlueSchema fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px
    style S3 fill:#fff3e0,stroke:#f6e05e,stroke-width:2px
    style RDS_Meta fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| **Source Databases (RDS/Aurora)** | Enable logical replication (PostgreSQL) or row-based binlog (MySQL); create publication/slot; grant replication role to CDC user |
| **Connector Tasks (MSK Connect / ECS Fargate)** | Run Debezium engine; read changes from replication slot/binlog; transform to Avro; validate against Schema Registry; produce to Kafka with transactional.id for exactly-once |
| **Snapshot Workers (Fargate Spot)** | Perform initial consistent snapshot (SELECT ... FOR SHARE); chunk large tables; emit snapshot events with `op='r'` (read); coordinate with incremental stream via LSN |
| **AWS Glue Schema Registry** | Store Avro/Protobuf schemas; enforce compatibility (BACKWARD default); assign global schema IDs; serve schemas to producers/consumers |
| **Lambda Transform** | Optional Single Message Transforms: field masking (PII), filtering, routing, enrichment; runs inline before Kafka produce |
| **Amazon MSK** | Durable, partitioned event log; 3-AZ replication; IAM authentication; tiered storage (S3) for cost optimization; exactly-once via idempotent producers + transactions |
| **S3 Data Lake** | Landing zone for Parquet files; partitioned by tenant/table/date; compaction via Athena CTAS or Spark; queryable by Athena/Redshift Spectrum/Trino |
| **OpenSearch Service** | Real-time search/debugging; 30-day rolling indices; ISM policies for tiering; dashboards for data quality |
| **ElastiCache Redis** | Low-latency cache invalidation; consumer reads change events and invalidates/updates cache entries |
| **Kinesis Data Analytics (Flink)** | Complex stream processing: aggregations, joins, windowing, materialized views |
| **Step Functions** | Orchestrate multi-step workflows: backfill, schema migration, connector recovery |
| **API Gateway + Lambda** | Management plane: connector CRUD, schema registration, tenant quotas, offset management |
| **RDS PostgreSQL (Metadata)** | Connector configs, offsets, tenant quotas, DLQ records; advisory locks for leader election |
| **Secrets Manager** | Database credentials, Schema Registry auth, Kafka SASL/SCRAM secrets |
| **CloudWatch / X-Ray** | Metrics (lag, throughput, errors), logs, alarms, distributed traces |

### Communication Patterns

| Pattern | Use Case | Technology |
|---|---|---|
| **Synchronous (Request/Response)** | Connector management, schema registration, offset queries | API Gateway → Lambda → RDS |
| **Asynchronous (Event Streaming)** | Change event flow from source to sinks | Debezium → Kafka → Consumers |
| **Polling (Long-running)** | Connector tasks reading replication slot/binlog | Debezium engine polling PG/MySQL |
| **Event-Driven (Push)** | Schema change notifications, DLQ alerts, connector health | EventBridge → Lambda / Step Functions |
| **Batch (Scheduled)** | S3 compaction, Parquet conversion, snapshot coordination | Step Functions → Fargate / EMR Serverless |

### Request / Data Flow: End-to-End Change Capture

1. **Source Commit:** Application commits transaction on PostgreSQL (LSN `0/1A2B3C4D`)
2. **Logical Decoding:** PostgreSQL `pgoutput` plugin decodes WAL, sends changes to replication slot
3. **Connector Poll:** Debezium connector task reads from slot (batch size 1000, poll interval 100ms)
4. **Event Assembly:** Debezium builds change event with `before`/`after` images, source metadata, transaction ID
5. **Schema Validation:** Connector sends schema + payload to Glue Schema Registry; gets schema ID (or registers new version)
6. **Serialization:** Event serialized to Avro binary with 4-byte schema ID prefix (Confluent wire format)
7. **Transform (Optional):** Lambda Transform applies SMTs: mask PII fields, filter tables, add metadata
8. **Kafka Produce:** Connector produces to partition `hash(tenant_id + table + pk) % partitions` with `transactional.id` for exactly-once
9. **Offset Commit:** Connector commits offset (LSN) to Kafka `__consumer_offsets` AND PostgreSQL metadata DB (dual write for recovery)
10. **Consumer Processing:** Downstream consumers (S3 sink, OpenSearch, Flink, Cache) process events in consumer groups
11. **S3 Sink:** Batches events (1000 or 5 min), converts to Parquet, writes to `s3://cdc-lake/tenant-acme/orders/year=2024/month=01/day=15/`
12. **OpenSearch:** Indexes events for search; ILM manages hot/warm/cold tiers
13. **Cache Invalidation:** Redis consumer reads events, extracts PK, invalidates `cache:orders:{pk}` keys

### Technology Choices Justification

| Choice | Rationale |
|---|---|
| **Debezium** | Mature, supports PG/MySQL/Mongo/SQL Server; exactly-once via Kafka transactions; active community |
| **Kafka (MSK)** | Industry standard for event streaming; exactly-once semantics; replay; consumer groups; ecosystem |
| **Glue Schema Registry** | Managed, integrates with AWS IAM/Lake Formation; supports Avro/Protobuf/JSON; compatibility enforcement |
| **Parquet on S3** | Columnar, compressed, predicate pushdown; standard for analytics; Athena/Redshift/Trino native |
| **PostgreSQL for Metadata** | ACID for connector state machine; advisory locks for leader election; familiar operational model |
| **MSK Connect / ECS Fargate** | Serverless connector runtime; auto-scaling; IAM integration; no EC2 management |
| **Lambda Transform** | Low-latency inline transforms; pay-per-use; no separate stream processing cluster for simple SMTs |

## 7. Deep Dives & Critical Workflows

### Core Workflow: Incremental Change Capture (Steady State)

```mermaid
sequenceDiagram
    participant App as Application
    participant PG as PostgreSQL
    participant Slot as Replication Slot
    participant Conn as Connector Task
    participant SchemaReg as Schema Registry
    participant Kafka as Kafka (MSK)
    participant Consumer as Downstream Consumer
    participant MetaDB as Metadata DB
    
    App->>PG: BEGIN; UPDATE orders SET status='shipped' WHERE id=123; COMMIT
    PG->>PG: Write to WAL (LSN 0/1A2B3C4D)
    PG->>Slot: pgoutput decodes & sends to slot
    Conn->>Slot: Poll (batch=1000, timeout=100ms)
    Slot-->>Conn: Change event (table=orders, op=u, before={...}, after={...}, lsn=0/1A2B3C4D)
    Conn->>SchemaReg: Validate schema for subject "cdc.tenant-acme.orders-value"
    SchemaReg-->>Conn: Schema ID 42 (cached after first call)
    Conn->>Conn: Serialize to Avro (schema ID 42 + payload)
    Conn->>Kafka: Produce with transactional.id="conn-abc123", key="123"
    Kafka-->>Conn: ACK (partition 5, offset 10042)
    Conn->>MetaDB: UPDATE connector_offsets SET offset='0/1A2B3C4D' WHERE connector_id='conn-abc123'
    Conn->>Kafka: Commit transaction (offsets + data atomic)
    Consumer->>Kafka: Poll (consumer group "analytics")
    Kafka-->>Consumer: Change event (offset 10042)
    Consumer->>Consumer: Process (write to S3, update cache, etc.)
    Consumer->>Kafka: Commit offset 10042
```

### Core Workflow: Initial Snapshot + Incremental Sync

```mermaid
sequenceDiagram
    participant Admin as Data Engineer
    participant API as Management API
    participant Snap as Snapshot Worker
    participant PG as PostgreSQL
    participant Conn as Connector Task
    participant Kafka as Kafka
    participant MetaDB as Metadata DB
    
    Admin->>API: POST /connectors {snapshot.mode: "initial"}
    API->>MetaDB: INSERT connector (state=CREATING)
    API->>Snap: Trigger snapshot job (async)
    Snap->>PG: SET TRANSACTION ISOLATION LEVEL REPEATABLE READ
    Snap->>PG: SELECT pg_current_wal_lsn() → snapshot_lsn = '0/1A2B0000'
    Snap->>PG: SELECT * FROM orders FOR SHARE SKIP LOCKED (chunked by PK ranges)
    Snap->>Kafka: Produce snapshot events (op='r', snapshot_lsn='0/1A2B0000')
    Snap->>MetaDB: Record snapshot progress (table, chunk, rows)
    Snap->>API: Snapshot complete
    API->>Conn: Start incremental from snapshot_lsn
    Conn->>PG: Create replication slot at snapshot_lsn
    Conn->>PG: START_REPLICATION SLOT cdc_slot LOGICAL 0/1A2B0000
    PG-->>Conn: Changes after snapshot_lsn
    Note over Conn,PG: No duplicates: snapshot has 'r', incremental has 'c'/'u'/'d'
```

### Concurrency Handling

| Scenario | Mechanism |
|---|---|
| **Multiple connector tasks for same database** | Each task owns disjoint table set; single replication slot per connector (not per task); tasks coordinate via metadata DB |
| **Concurrent snapshot + incremental** | Snapshot runs at `REPEATABLE READ` with `FOR SHARE`; records `snapshot_lsn`; incremental starts exactly at that LSN |
| **Parallel snapshot chunks** | Table split by PK ranges (e.g., `id BETWEEN 1 AND 10000`); each chunk separate Kafka produce; ordered by PK within chunk |
| **Consumer group rebalance** | Kafka cooperative sticky assignor; exactly-once via transactional consumers; offset commits atomic with processing |
| **Schema Registry concurrent registration** | Optimistic locking on schema version; compatibility check before register; 409 if violated |

### Consistency Model

| Layer | Guarantee | Mechanism |
|---|---|---|
| **Source → Connector** | At-least-once (WAL never loses committed data) | Replication slot retains WAL until acknowledged |
| **Connector → Kafka** | Exactly-once | Idempotent producer (`enable.idempotence=true`) + transactional.id + `acks=all` |
| **Kafka → Consumer** | Exactly-once (end-to-end) | Transactional consumer (`isolation.level=read_committed`) + idempotent sink writes |
| **Schema Evolution** | Backward compatibility (default) | Schema Registry enforces: new schema reads old data; consumers can upgrade independently |
| **Offset Persistence** | At-least-once (dual write) | Offsets committed to Kafka `__consumer_offsets` AND PostgreSQL metadata DB |
| **Snapshot + Incremental** | No duplicates, no gaps | Snapshot at consistent LSN; incremental starts at same LSN; `op='r'` vs `op='c'/'u'/'d'` distinguishes |

### Caching Strategy

| Cache | Purpose | TTL / Invalidation |
|---|---|---|
| **Schema ID → Schema (Connector)** | Avoid Schema Registry round-trip per event | In-memory LRU (1000 entries); invalidated on schema change notification via EventBridge |
| **Schema ID → Schema (Consumer)** | Deserialize without Registry call | In-memory LRU; fetch on cache miss |
| **Connector Health/Status** | API read performance | Redis, TTL 10s; invalidated on connector state change |
| **Tenant Quotas** | Rate limiting decisions | Redis, TTL 60s; updated on quota change |
| **Offset Lookup (Recovery)** | Fast restart position | PostgreSQL (authoritative); Redis cache for hot connectors |

### Asynchronous Processing

| Component | Queue/Topic | Consumer | Retry / DLQ |
|---|---|---|---|
| **Change Events** | Kafka topic `cdc.{tenant}.{table}` | S3 Sink, OpenSearch, Flink, Cache | N/A (exactly-once via transactions) |
| **DLQ Events** | Kafka topic `cdc.{tenant}.dlq` | DLQ Processor (Lambda) | Exponential backoff (1m, 5m, 15m, 1h); max 10 retries → manual |
| **Schema Change Events** | EventBridge `aws.glue` | Lambda: notify connectors, invalidate caches | Retry 3x → alert |
| **Connector Health Checks** | CloudWatch Metrics | Alarm → SNS → PagerDuty | N/A (alerting only) |
| **Backfill Jobs** | Step Functions | Fargate Tasks | Checkpoint per chunk; resume from failed chunk |

### Failure Scenarios

| Failure | Detection | Recovery | Data Loss Risk |
|---|---|---|---|
| **Connector task crashes** | Heartbeat missing (30s) in metadata DB | New task starts from last offset in PostgreSQL | None (offsets persisted) |
| **Replication slot lag / disk full** | `pg_replication_slots` `active=false` or `restart_lsn` lag | Alert; increase `max_slot_wal_keep_size`; restart connector | Possible if WAL recycled before read |
| **Kafka broker down** | ISR shrink, under-replicated partitions | MSK auto-rebalance; producer retries with `delivery.timeout.ms` | None (acks=all, min.insync.replicas=2) |
| **Schema Registry unavailable** | Connector health check fails | Connector pauses produce; caches schema IDs; resumes when Registry back | None (events buffered in connector memory) |
| **Schema compatibility violation** | Schema Registry returns 409 on register | Connector logs error; sends event to DLQ; alerts Data Engineer | Event in DLQ (not lost) |
| **Consumer processing failure** | Consumer throws exception | Retry with backoff; after max retries → DLQ topic | None (offset not committed until success) |
| **Network partition (split-brain)** | Connector loses DB connection | Connector stops; metadata DB state=ERROR; manual intervention | None (no partial commits) |
| **Snapshot worker fails mid-table** | Step Functions task failure | Resume from last completed chunk (PK range tracked in MetaDB) | None (chunk boundaries deterministic) |
| **PII detected in event** | Lambda Transform regex match | Field masked; original event to DLQ for audit; alert Compliance | None (masked event continues) |

### Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|---|---|---|
| **Single replication slot throughput** | Connector lag > 10s; `pg_stat_replication` `flush_lsn` lag | Split tables across multiple connectors (each with own slot); use `pgoutput` binary protocol |
| **Kafka partition skew** | Some partitions 10x larger; consumer lag on hot partitions | Partition by `tenant_id + table + pk_hash`; increase partitions; use consistent hashing |
| **Schema Registry latency** | Connector produce latency spikes | Client-side schema caching (1000 entries); async registration; pre-register schemas |
| **Snapshot table scan** | Source DB CPU spike; replication lag | Throttle snapshot rate (rows/sec); run on read replica; `FOR SHARE SKIP LOCKED` |
| **S3 sink small files** | Too many small Parquet files; Athena slow | Batch by 1000 events or 5 min; target 128-256 MB files; compact daily via Spark |
| **OpenSearch indexing pressure** | High CPU, slow searches | Reduce refresh interval (30s); bulk indexing; warm nodes for older indices |
| **DLQ growth** | DLQ topic lag increasing | Alert on DLQ lag; automated retry for transient errors; root-cause analysis dashboard |

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism |
|---|---|
| **Connector Tasks** | Add tasks up to partition count; each task owns subset of tables; MSK Connect auto-scales task count |
| **Kafka Partitions** | Pre-create 100 partitions per tenant; can increase (not decrease); rebalance via `kafka-reassign-partitions` |
| **Snapshot Workers** | Parallelize by table + PK chunks; Fargate Spot fleet scales to 100+ concurrent tasks |
| **Consumers** | Add consumer instances up to partition count; sticky assignor minimizes rebalance impact |
| **Schema Registry** | Glue Schema Registry is managed; scales automatically |
| **Metadata DB** | Read replicas for API queries; connection pooling (PgBouncer); vertical scale for write primary |

### Load Balancing

| Component | Strategy |
|---|---|
| **API Gateway → Lambda** | Built-in ALB; Lambda concurrency scales automatically (reserved concurrency for priority) |
| **Connector → Kafka** | Producer partitioner: `hash(tenant_id + table + pk) % partitions`; adaptive partitioning for skew |
| **Consumer → Kafka** | Cooperative sticky assignor; incremental rebalances; static membership for fast restart |
| **Snapshot Workers** | Step Functions distributes chunks; each worker pulls next chunk from DynamoDB queue |

### Fault Tolerance

| Component | Redundancy | Failover |
|---|---|---|
| **Source DB** | Multi-AZ RDS/Aurora; read replicas for snapshots | Automatic failover (< 60s); replication slot recreated on new primary |
| **Connector Tasks** | MSK Connect runs 2+ tasks per connector (standby) | Task restart on healthy worker; offset resume from metadata DB |
| **Kafka (MSK)** | 3-AZ, replication factor 3; min.insync.replicas=2 | Controller failover; partition leader election; tiered storage to S3 |
| **Schema Registry** | Glue Schema Registry: managed, multi-AZ | Automatic; clients cache schemas |
| **Metadata DB** | Multi-AZ RDS; read replicas | Automatic failover; advisory locks re-acquired |
| **S3 / OpenSearch / Redis** | Managed services with built-in HA | Automatic |

### Availability & Disaster Recovery

| Metric | Target | Mechanism |
|---|---|---|
| **RTO (Recovery Time Objective)** | < 15 minutes | Connector restart from offsets; Kafka consumer group rebalance; S3/OS available immediately |
| **RPO (Recovery Point Objective)** | < 1 minute | Offsets committed every 10s; Kafka acks=all; dual-write to metadata DB |
| **Multi-Region (Active-Passive)** | Primary: us-east-1; DR: us-west-2 | MSK cross-cluster replication (MirrorMaker 2); S3 CRR; RDS cross-region replica; Schema Registry sync |
| **Backup** | Daily | RDS automated backups (35 days); Kafka topic replication; S3 versioning; Metadata DB point-in-time recovery |
| **Failover Testing** | Quarterly | Chaos engineering: kill connector, failover RDS, lose AZ; validate RTO/RPO |

### Performance Optimization

| Area | Optimization |
|---|---|
| **Connector Polling** | Batch size 1000, poll interval 100ms; `max.batch.size` tuned to target latency |
| **Kafka Produce** | `linger.ms=5`, `batch.size=64KB`, `compression.type=snappy`; transactional batching |
| **Serialization** | Schema ID caching (avoid Registry call); Avro binary encoding; avoid JSON in hot path |
| **Snapshot** | Parallel chunks (4 per table); `COPY TO` for bulk export; run on read replica |
| **S3 Sink** | Buffer 1000 events or 5 min; target 256 MB Parquet files; dictionary encoding for low-cardinality |
| **OpenSearch** | Bulk API (5000 docs/request); `refresh_interval=30s`; disable `_source` for non-search fields |
| **Consumer Lag** | Monitor `consumer-lag` metric; alert > 10000; auto-scale consumer instances |
| **Network** | VPC endpoints for S3/Kinesis/DynamoDB; placement groups for MSK brokers; enable ENA |

## 9. Security & Data Protection

### Authentication
- **API Gateway:** JWT authorizer (OIDC); validates `tenant_id` claim
- **MSK:** IAM authentication (no SASL/SCRAM); policies restrict produce/consume per tenant
- **Schema Registry:** IAM-based resource policies; `glue:GetSchemaVersion` per tenant prefix
- **Metadata DB:** IAM database authentication; Lambda uses execution role
- **Secrets Manager:** Database credentials rotated every 30 days; accessed via IAM role

### Authorization
- **RBAC Roles:**
  - `cdc.admin`: Full access (cross-tenant)
  - `cdc.tenant_admin`: Manage connectors/schemas within tenant
  - `cdc.operator`: Read metrics, pause/resume connectors
  - `cdc.consumer`: Read schemas, consume from Kafka (via IAM policy)
- **Tenant Isolation:** 
  - Kafka topics prefixed `cdc.{tenant_id}.*`; IAM policy restricts `kafka-cluster:Connect` to tenant prefix
  - Schema Registry subjects prefixed `cdc.{tenant_id}.*`; resource policy enforces
  - Metadata DB: Row-level security (RLS) on `tenant_id`; all queries auto-filter
  - S3: Bucket policies restrict `s3:GetObject` to tenant prefix

### Data Encryption
- **In Transit:** TLS 1.3 everywhere (RDS, MSK, API Gateway, Glue, S3, OpenSearch, Redis)
- **At Rest:**
  - RDS/Aurora: AWS KMS (CMK per tenant or shared)
  - MSK: AWS KMS (broker encryption + tiered storage encryption)
  - S3: SSE-KMS (bucket key); tenant-specific KMS keys optional
  - OpenSearch: Encryption at rest (KMS)
  - Redis: In-transit TLS; at-rest encryption (ElastiCache)
  - Glue Schema Registry: Managed encryption

### PII / Sensitive Data
- **Detection:** Lambda Transform scans `after` image for PII patterns (regex: SSN, credit card, email, API keys, PII column names)
- **Masking:** Detected fields replaced with `[REDACTED]` or hash (SHA-256 with salt) before Kafka produce
- **Original Event:** Unmasked event sent to DLQ topic `cdc.{tenant}.pii-dlq` (encrypted, restricted access)
- **Audit:** PII detection events logged to CloudTrail; Compliance team alerted via SNS
- **Column-Level:** Connector config can declare `pii_columns: ["email", "ssn"]` for deterministic masking

### Abuse Prevention
- **Rate Limiting:** API Gateway usage plans (100 req/min per tenant); Kafka quota (produce/consume bytes/sec per tenant)
- **Connector Quotas:** Max events/sec, max storage/tenant enforced in connector config; monitored via CloudWatch
- **Schema Protection:** Compatibility enforcement prevents breaking changes; `FORWARD`/`FULL` require admin approval
- **Resource Limits:** MSK Connect max tasks per connector; Fargate CPU/memory limits; S3 bucket quotas

### Audit Logging
- **Management API:** All CRUD operations logged to CloudTrail (via API Gateway + CloudWatch Logs)
- **Connector Actions:** Pause/resume/restart/offset-change logged to metadata DB `audit_log` table
- **Schema Changes:** Registration, compatibility changes, deletions logged to Glue Schema Registry + CloudTrail
- **Data Access:** Kafka produce/consume authorized via IAM; CloudTrail logs `kafka-cluster:Connect` actions
- **PII Events:** Every detection logged with connector, table, column, timestamp; immutable S3 audit bucket

## 10. Observability & Operations

### Metrics

| Category | Key Metrics | Target / Alert |
|---|---|---|
| **Ingestion** | `events_per_sec`, `bytes_per_sec`, `poll_latency_ms`, `batch_size` | Alert if `events_per_sec` < 100 for 5m (stall) |
| **Latency** | `end_to_end_latency_ms` (source commit → Kafka), `produce_latency_ms`, `consumer_lag_ms` | P99 < 500ms; Alert if `consumer_lag_ms` > 30000 |
| **Throughput** | `records_produced_per_sec`, `records_consumed_per_sec` | Track per tenant/table |
| **Errors** | `produce_errors_total`, `deserialization_errors`, `schema_violations`, `dlq_events_total` | Alert on any `schema_violations` > 0 |
| **Connector Health** | `connector_state` (RUNNING=1, PAUSED=0, ERROR=-1), `last_heartbeat_age_sec` | Alert if `last_heartbeat_age_sec` > 60 |
| **Kafka** | `under_replicated_partitions`, `offline_partitions_count`, `request_latency_ms` | Alert if `under_replicated_partitions` > 0 |
| **Schema Registry** | `schema_registration_latency_ms`, `compatibility_check_failures` | Alert on compatibility failures |
| **Storage** | `kafka_disk_usage_percent`, `s3_storage_bytes`, `opensearch_disk_usage_percent` | Alert at 70% capacity |
| **Snapshot** | `snapshot_progress_percent`, `snapshot_rows_per_sec`, `snapshot_duration_sec` | Alert if snapshot > 4 hours |

### Logging
- **Structured JSON:** All components emit JSON logs with `timestamp`, `level`, `trace_id`, `span_id`, `connector_id`, `tenant_id`
- **Correlation IDs:** `trace_id` propagated from source (if available) → connector → Kafka headers → consumers
- **Log Levels:** 
  - `ERROR`: Data loss, connector crash, schema violation, DLQ
  - `WARN`: Lag threshold, retry, schema compatibility warning
  - `INFO`: Connector start/stop, offset commit, snapshot milestones
  - `DEBUG`: Event payload (sampled 0.1%), poll cycles
- **Centralized:** CloudWatch Logs → OpenSearch (30 days) → S3 (1 year)

### Distributed Tracing
- **OpenTelemetry:** Instrumented in Connector (Java agent), Lambda Transform, API Lambda, Consumers
- **Trace Context:** W3C `traceparent` header propagated via Kafka message headers
- **Spans:** 
  - `cdc.poll` (connector reading slot)
  - `cdc.schema.validate` (Registry call)
  - `cdc.produce` (Kafka send)
  - `cdc.transform` (Lambda)
  - `cdc.consume` (downstream processing)
- **Visualization:** AWS X-Ray / Grafana Tempo; service map shows connector → Kafka → consumers

### Alerting
| Alert | Condition | Severity | Runbook |
|---|---|---|---|
| `ConnectorDown` | `connector_state != RUNNING` for 2m | Critical | Check task logs; restart task; verify source DB connectivity |
| `ReplicationLagHigh` | `consumer_lag_ms > 60000` for 5m | Warning | Scale consumer; check for backpressure; verify Kafka health |
| `SchemaViolation` | `schema_violations_total > 0` | Critical | Check DLQ; fix schema or data; replay from DLQ |
| `ReplicationSlotLag` | `pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) > 1GB` | Warning | Increase `max_slot_wal_keep_size`; restart connector |
| `DLQGrowing` | `dlq_events_total` increasing for 10m | Warning | Inspect DLQ; fix root cause; replay |
| `DiskPressure` | `kafka_disk_usage > 80%` | Critical | Increase retention; add brokers; enable tiered storage |
| `SnapshotStalled` | `snapshot_progress_percent` unchanged for 30m | Warning | Check worker logs; resume from last chunk |

### Operational Recovery
- **Connector Restart:** `POST /connectors/{id}/restart` with optional `lsn`/`timestamp`; resumes from offset
- **Offset Reset:** `PUT /connectors/{id}/offsets` to manually set position (recovery from corruption)
- **DLQ Replay:** `POST /dlq/{id}/replay` — re-processes event after fix; idempotent consumer handles duplicates
- **Schema Rollback:** Register new compatible version; consumers auto-pick up; no connector restart needed
- **Full Disaster Recovery:** 
  1. Restore metadata DB from PITR
  2. Recreate connectors from metadata (auto-provision via Lambda)
  3. Connectors resume from stored offsets
  4. Consumers replay from Kafka (7-day retention) or S3 (Parquet)
- **Chaos Testing:** Monthly: kill connector task, failover RDS primary, lose AZ, throttle Kafka; validate RTO/RPO

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|---|---|---|
| **Log-based CDC (Debezium) vs Trigger-based** | Log-based: zero app changes, captures all DML, low overhead, transactional consistency. Trigger-based: invasive, misses bulk ops, performance impact. | Trigger-based (legacy systems), Query-based (polling `updated_at` — misses deletes, no transactionality) |
| **Kafka as Event Backbone** | Exactly-once, replay, consumer groups, ecosystem, durability, partitioning. | Kinesis (less ecosystem, no exactly-once), Pulsar (multi-tenancy built-in but smaller ecosystem), Direct DB→Sink (no replay, tight coupling) |
| **Schema Registry with Avro** | Schema evolution, compatibility enforcement, compact wire format (schema ID), multi-language support. | Protobuf (similar, less tooling), JSON Schema (verbose, no ID), No registry (fragile, breaking changes) |
| **Exactly-Once via Transactions** | End-to-end correctness for financial/inventory data; no duplicate orders, no lost updates. | At-least-once + idempotent consumers (simpler, but requires careful sink design), At-most-once (data loss) |
| **Partition by Tenant + Table + PK** | Ordering per table per tenant; isolation; scalable; supports tenant-level consumer groups. | Partition by table only (no tenant isolation), Partition by PK only (cross-tenant ordering issues) |
| **Dual Offset Commit (Kafka + PostgreSQL)** | Recovery without Kafka dependency; precise LSN for PostgreSQL; audit trail. | Kafka-only (simpler, but LSN not stored), PostgreSQL-only (no consumer group protocol) |
| **Snapshot + Incremental (LSN-based)** | Consistent point-in-time; no duplicates; resumable; works for large tables. | Timestamp-based (clock skew, misses concurrent updates), Lock-based (blocks writes) |
| **Lambda Transform for SMTs** | Serverless, low-latency, pay-per-use, no separate cluster for simple transforms. | Kafka Streams / Flink (overkill for masking/filtering), Connector-side (couples logic to connector) |
| **Tiered Storage (Kafka → S3 → Glacier)** | Cost optimization: hot data fast, cold data cheap; 7-day Kafka covers most replay needs. | Infinite Kafka retention (expensive), No cold storage (compliance risk) |

### Alternatives Considered

| Alternative | Why Not Selected |
|---|---|
| **AWS DMS (Database Migration Service)** | Limited to replication; no schema registry, no exactly-once, no custom transforms, vendor lock-in, higher cost at scale |
| **Confluent Cloud / Self-managed Kafka** | MSK reduces operational burden; Confluent Cloud for advanced features (ksqlDB, Schema Registry) if needed |
| **Debezium Embedded vs Server** | Embedded (in connector task) chosen for simplicity; Server mode adds HTTP layer, extra hop |
| **PostgreSQL `pgoutput` vs `decoderbufs`** | `pgoutput` is native (PG 10+), no extra extension, binary protocol, lower latency |
| **MySQL Binlog vs XA Transactions** | Binlog is standard; XA not needed for CDC (source is single DB) |
| **Change Event Format: Debezium Envelope vs Custom** | Debezium envelope is standard, includes metadata (source, transaction, op), widely supported by sinks |
| **S3 Sink: Parquet vs ORC vs Avro** | Parquet: best for analytics (columnar, predicate pushdown, Athena/Redshift/Trino native) |
| **OpenSearch vs Elasticsearch** | OpenSearch: open-source, no licensing risk, AWS managed service, feature parity |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|---|---|---|
| **Single replication slot per connector** | Throughput capped by single-threaded WAL decoding (~50-100K events/sec) | Multiple connectors per database (disjoint table sets); each with own slot |
| **Kafka partition count fixed at creation** | Cannot decrease; increasing changes partitioning (breaks ordering) | Pre-provision 100 partitions/tenant; monitor skew; rebalance during maintenance |
| **Schema evolution: BACKWARD only by default** | Cannot remove fields without FORWARD/FULL; breaking changes require coordination | Document process: add optional fields, deprecate, remove after consumer migration |
| **No cross-table transactionality in Kafka** | Multi-table transactions split across partitions/topics; consumers see partial | Transaction metadata in event (`transaction.id`); consumers can reassemble if needed |
| **Large table snapshot time** | 1B row table takes hours; source DB load | Parallel chunks; read replica; `COPY TO` + S3 load; throttle rate |
| **PII detection false positives/negatives** | Regex-based; may miss encoded PII or flag false | ML-based detection (future); allow-list columns; audit DLQ regularly |
| **Multi-region active-active not supported** | Conflict resolution for same PK updates in two regions complex | Active-passive DR; future: CRDTs or application-level conflict resolution |

### Future Improvements

| Improvement | Description |
|---|---|
| **Multi-Region Active-Active** | Conflict-free replicated data types (CRDTs) or last-writer-wins with application semantics |
| **Schema Inference from DDL** | Auto-register schemas from `ALTER TABLE` events via PostgreSQL event triggers |
| **Column-Level Lineage** | Track column transformations across pipeline; data catalog integration (DataHub, Amundsen) |
| **ML-Based Anomaly Detection** | Detect schema drift, data quality issues, volume anomalies automatically |
| **Zero-Copy Connector** | Direct WAL → Kafka via shared memory (e.g., `pg_wal2json` + custom) for ultra-low latency |
| **Iceberg / Delta Lake Sink** | ACID table format with time travel, partition evolution, merge-on-read |
| **Connector-as-Code (GitOps)** | Connector configs in Git; ArgoCD sync to platform; drift detection |
| **Cost Attribution** | Per-tenant cost breakdown (Kafka storage, S3, compute) for chargeback |

---

## Interview Summary

### Core Architectural Decisions
1. **Log-based CDC (Debezium) over trigger/query-based:** Captures all changes (including deletes, truncates) with transactional consistency, zero application changes, and minimal source DB overhead.
2. **Kafka as the central event backbone:** Provides exactly-once semantics, replay capability, consumer groups, partitioning for ordering/isolation, and a rich ecosystem for downstream consumers.
3. **Schema Registry (Avro) with enforced compatibility:** Guarantees producer/consumer contract safety; schema evolution without downtime; compact wire format via schema IDs.
4. **Dual offset persistence (Kafka + PostgreSQL):** Enables precise recovery using PostgreSQL LSN; survives Kafka metadata loss; supports audit and debugging.
5. **Tiered storage (Kafka 7d → S3 Parquet 1y → Glacier):** Balances replay latency, analytics performance, and cost; covers 99% of replay needs in Kafka, long-term compliance in S3.

### Biggest Technical Challenges
- **Exactly-once end-to-end:** Requires coordination across source (LSN), connector (transactional producer), Kafka (idempotent + transactions), and consumers (transactional + idempotent sinks). Any break in the chain loses the guarantee.
- **Schema evolution at scale:** 10K tables × 10 versions = 100K schemas; compatibility checks must be fast; breaking changes require coordinated consumer migration.
- **Multi-tenant isolation with shared infrastructure:** Noisy neighbor prevention (quotas, partition strategy), data isolation (topic prefixes, RLS, IAM), fair scheduling.
- **Large table snapshots without blocking:** Consistent point-in-time read on 1B+ row tables; parallel chunking; read replica offload; resumability.
- **PII detection and masking in real-time:** Sub-millisecond regex/ML scanning per event; false positive/negative trade-offs; audit trail for compliance.

### Key Trade-offs
- **Latency vs. Throughput:** `linger.ms=5` batches for throughput but adds ~5ms latency; acceptable for CDC (target P99 < 500ms).
- **Operational Simplicity vs. Control:** MSK Connect manages connector lifecycle but limits custom Debezium configurations; self-managed on ECS gives full control.
- **Schema Strictness vs. Flexibility:** BACKWARD compatibility default prevents breaking changes but requires discipline; FORWARD/FULL opt-in for advanced cases.
- **Cost vs. Retention:** 7-day Kafka retention covers most operational replay; 1-year S3 covers compliance; Glacier for 7-year legal hold.
- **Ordering vs. Parallelism:** Partition by `tenant+table+PK` gives per-table ordering but limits parallelism to partition count; 100 partitions balances both.

### Potential Follow-up Questions
1. **How would you handle a source database that doesn't support logical replication (e.g., legacy Oracle)?**
   - Use trigger-based CDC or query-based polling with `ORA_ROWSCN`; accept higher latency and operational complexity.
2. **What if a downstream consumer needs a different event format (e.g., flattened, enriched)?**
   - Use Flink/KSQL for stream transformation; write derived stream to new topic; original CDC topic unchanged.
3. **How do you handle DDL changes (ALTER TABLE) that break schema compatibility?**
   - DDL captured as separate event; Schema Registry rejects incompatible schema; connector pauses; Data Engineer coordinates migration.
4. **What happens if the replication slot is lost (WAL recycled)?**
   - Connector detects gap via `restart_lsn`; triggers full re-snapshot; alerts for manual intervention; RPO = time since last offset commit.
5. **How would you design this for 10x scale (1M events/sec)?**
   - More connectors (shard by database), more Kafka partitions, dedicated MSK clusters per tenant tier, Flink for preprocessing, Iceberg sink for analytics.
6. **How do you ensure ordering for related tables (e.g., orders → order_items)?**
   - Same partition key (order_id) for both tables; single connector task; transaction metadata allows consumer to reassemble.
7. **What's your strategy for connector upgrades (Debezium version) without downtime?**
   - Rolling restart: pause task, upgrade image, resume from offset; dual-write offsets ensure no data loss; test in staging first.
8. **How do you handle backpressure when downstream sinks are slow?**
   - Kafka buffers (7-day retention); connector pauses produce on `delivery.timeout.ms`; alert on lag; auto-scale consumers; DLQ for permanent failures.