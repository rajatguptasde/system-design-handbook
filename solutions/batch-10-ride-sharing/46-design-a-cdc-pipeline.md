# System Design: CDC Pipeline (Change Data Capture)

## 1. Problem Understanding

### Problem Statement
Design a **Change Data Capture (CDC) Pipeline** that captures row-level changes (INSERT, UPDATE, DELETE) from source databases in real-time and delivers them to downstream consumers (analytics warehouses, search indexes, cache invalidation services, audit logs, event-driven microservices) with exactly-once semantics, schema evolution support, and sub-second latency.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Source databases?** | PostgreSQL (primary), MySQL, SQL Server — focus on PostgreSQL with logical replication |
| **Change volume?** | 10K–1M changes/sec per database; 100s of tables |
| **Downstream consumers?** | Data warehouse (Snowflake/Redshift), Elasticsearch, Redis cache invalidation, S3 data lake, Kafka topics for microservices |
| **Latency requirement?** | End-to-end < 500ms (p99 < 1s) from commit to consumer availability |
| **Delivery guarantee?** | Exactly-once (no duplicates, no data loss) |
| **Schema evolution?** | Must handle ADD COLUMN, DROP COLUMN, TYPE CHANGE, RENAME without pipeline downtime |
| **Multi-tenancy?** | Yes — multiple source databases, isolated pipelines per tenant |
| **Backfill / historical replay?** | Yes — support full table snapshots + CDC for initial load and recovery |
| **Ordering guarantees?** | Per-table (primary key) ordering; cross-table ordering not required |

### Scope & Assumptions
| In Scope | Out of Scope |
|----------|--------------|
| Log-based CDC (Debezium-style) from PostgreSQL logical replication | Trigger-based CDC (application-level triggers) |
| Schema registry with Avro/Protobuf, compatibility checks | Custom application-level change tracking |
| Exactly-once delivery via transactional outbox + idempotent consumers | CDC from NoSQL (DynamoDB Streams, MongoDB Change Streams) — different patterns |
| Multi-tenant connector management (create, pause, resume, delete) | Schema migration tooling (Flyway/Liquibase) — separate concern |
| Monitoring, alerting, dead-letter handling, lag metrics | Data transformation/ETL — consumers handle their own transforms |
| Backfill via snapshot + CDC catch-up | Cross-database distributed transactions |

### Actors / User Roles
| Actor | Responsibilities |
|-------|------------------|
| **Platform Engineer** | Deploys/operates CDC platform, manages connectors, monitors health |
| **Data Engineer** | Registers tables, defines schemas, configures destinations, handles backfills |
| **Application Developer** | Consumes change events via Kafka topics, builds downstream services |
| **SRE / On-call** | Responds to lag alerts, connector failures, schema incompatibility incidents |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Capture INSERT/UPDATE/DELETE from PostgreSQL via logical replication slots | P0 |
| FR2 | Publish change events to Kafka with exactly-once semantics | P0 |
| FR3 | Register and manage schemas in Schema Registry (Avro/Protobuf) with compatibility enforcement | P0 |
| FR4 | Support multi-tenant connectors (per database/table) with independent lifecycle | P0 |
| FR5 | Provide REST/gRPC API for connector CRUD, status, metrics, schema retrieval | P0 |
| FR6 | Support full-table snapshot (initial load) + CDC catch-up for backfill/recovery | P1 |
| FR7 | Handle schema evolution: ADD COLUMN, DROP COLUMN, TYPE CHANGE, RENAME with backward/forward compatibility | P1 |
| FR8 | Per-primary-key ordering guarantee within each table's change stream | P1 |
| FR9 | Dead-letter queue for unprocessable events with retry and manual replay | P1 |
| FR10 | Connector pause/resume/restart with offset persistence | P1 |
| FR11 | Multi-database support (PostgreSQL, MySQL) via pluggable source adapters | P2 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **End-to-end latency** (DB commit → consumer available) | p50 < 200ms, p99 < 1s |
| NFR2 | **Throughput** per connector | 100K events/sec sustained, 500K burst |
| NFR3 | **Availability** | 99.95% (≤ 4.38h downtime/year) |
| NFR4 | **Durability** | Zero data loss (exactly-once) |
| NFR5 | **Scalability** | Horizontal scaling to 1000+ connectors, 10M events/sec aggregate |
| NFR6 | **Schema compatibility check latency** | < 50ms per registration |
| NFR7 | **Recovery time objective (RTO)** | < 5 min for connector restart |
| NFR8 | **Recovery point objective (RPO)** | 0 (no committed data loss) |
| NFR9 | **Multi-region** | Active-passive for control plane; active-active for data plane (Kafka mirroring) |

### Out of Scope
- Application-level audit logging (separate concern)
- Complex stream processing (joins, aggregations) — use Flink/kSQL downstream
- CDC from non-relational sources (DynamoDB, MongoDB, Cassandra)
- Schema migration execution (only validation/registry)
- Cross-table transactional consistency (each table independent)

---

## 3. Capacity Estimation

### Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Source databases** | 50 | Typical mid-size org |
| **Tables per database** | 200 | Average |
| **Total tables tracked** | 10,000 | 50 × 200 |
| **Avg changes/sec per table** | 10 | Mixed OLTP workload |
| **Peak changes/sec per table** | 500 | Hot tables (users, orders) |
| **Aggregate sustained throughput** | 100K events/sec | 10K tables × 10 |
| **Aggregate peak throughput** | 500K events/sec | Hot tables dominate |
| **Event size (avg)** | 2 KB | Row + metadata + headers |
| **Event size (max)** | 1 MB | Large JSON/TEXT columns |

### Read / Write Ratio
- **Write-heavy**: CDC is purely a write pipeline (capture → Kafka)
- **Read paths**: Connector status API (low QPS), Schema Registry reads (moderate), Consumer lag monitoring (continuous)
- **Ratio**: ~1000:1 write:read for data plane; control plane ~1:1

### Storage Estimation
| Component | Daily Growth | 30-Day Retention | 1-Year Retention |
|-----------|--------------|------------------|------------------|
| **Kafka (raw events)** | 100K eps × 2 KB × 86,400s = **17.3 TB/day** | 519 TB | 6.3 PB |
| **Kafka (compacted topics for current state)** | ~10% of raw | 52 TB | 630 TB |
| **Schema Registry** | Negligible (< 1 GB) | < 1 GB | < 1 GB |
| **Connector offsets / metadata** | ~10 MB/day | 300 MB | 3.6 GB |
| **Dead-letter queue** | ~0.1% of events = 17 GB/day | 510 GB | 6.2 TB |
| **Snapshots (S3)** | 10K tables × 1 GB avg = 10 TB per full snapshot | 10 TB (incremental) | 10 TB |

> **Key Observation**: Kafka retention is the dominant cost. Use tiered storage (S3) for cold data; compacted topics for current-state lookups.

### Bandwidth Estimation
| Direction | Sustained | Peak |
|-----------|-----------|------|
| **DB → CDC Connector (ingress)** | 100K × 2 KB = **200 MB/s** | 500K × 2 KB = **1 GB/s** |
| **CDC Connector → Kafka (egress)** | 200 MB/s | 1 GB/s |
| **Kafka → Consumers (egress)** | 200 MB/s × 3 consumers = **600 MB/s** | 3 GB/s |
| **Cross-AZ replication (Kafka ISR)** | 200 MB/s × 2 = **400 MB/s** | 2 GB/s |

### Key Observations Influencing Architecture
1. **Partition by table + primary key** — ensures per-key ordering, even distribution
2. **Tiered Kafka storage** — hot data on broker disks (3 days), cold to S3 (cost optimization)
3. **Schema Registry is low-volume but latency-sensitive** — cache schemas in connectors
4. **Snapshot backfill is I/O bound** — run during off-peak, throttle to 10% of CDC throughput
5. **Multi-tenant isolation** — separate Kafka topics per tenant/database; shared connectors with config

---

## 4. API Design

### REST API (Control Plane)
Base path: `/api/v1`

#### Connector Management
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/connectors` | Create new connector |
| `GET` | `/connectors` | List connectors (filter: tenant, status, database) |
| `GET` | `/connectors/{id}` | Get connector config + status |
| `PUT` | `/connectors/{id}` | Update connector config (pause/resume, table list) |
| `DELETE` | `/connectors/{id}` | Delete connector (cleanup offsets, topics) |
| `POST` | `/connectors/{id}/restart` | Restart connector (with optional snapshot mode) |
| `POST` | `/connectors/{id}/pause` | Pause consumption |
| `POST` | `/connectors/{id}/resume` | Resume from last offset |

#### Connector Status & Metrics
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/connectors/{id}/status` | Detailed state: RUNNING, PAUSED, FAILED, SNAPSHOTTING |
| `GET` | `/connectors/{id}/metrics` | Prometheus-format metrics: lag, throughput, error rate |
| `GET` | `/connectors/{id}/offsets` | Current committed offsets per partition |
| `GET` | `/connectors/{id}/lag` | Consumer lag per partition (events + time) |

#### Schema Registry
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/schemas` | Register new schema (subject = `{topic}-value`) |
| `GET` | `/schemas/subjects` | List all subjects |
| `GET` | `/schemas/subjects/{subject}/versions` | List versions for subject |
| `GET` | `/schemas/subjects/{subject}/versions/{version}` | Get schema by version |
| `GET` | `/schemas/subjects/{subject}/versions/latest` | Get latest schema |
| `POST` | `/schemas/subjects/{subject}/versions` | Register new version (compatibility check) |
| `PUT` | `/schemas/subjects/{subject}/config` | Set compatibility level (BACKWARD, FORWARD, FULL, NONE) |
| `POST` | `/schemas/compatibility` | Check compatibility without registering |

#### Backfill / Snapshot
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/connectors/{id}/snapshot` | Trigger full table snapshot (async, returns job ID) |
| `GET` | `/snapshots/{jobId}` | Get snapshot job status/progress |
| `POST` | `/snapshots/{jobId}/cancel` | Cancel running snapshot |

#### Dead Letter Queue
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/connectors/{id}/dlq` | List DLQ entries (filter: date, error type) |
| `POST` | `/connectors/{id}/dlq/{entryId}/retry` | Retry specific DLQ entry |
| `POST` | `/connectors/{id}/dlq/retry-all` | Retry all DLQ entries |

### Request / Response Examples

#### Create Connector
```json
POST /api/v1/connectors
{
  "name": "pg-orders-cdc",
  "tenant_id": "tenant-acme",
  "source": {
    "type": "postgresql",
    "host": "pg-primary.acme.internal",
    "port": 5432,
    "database": "orders",
    "username": "cdc_user",
    "password_ref": "secret://cdc/pg/orders",
    "publication": "cdc_publication",
    "slot_name": "cdc_orders_slot"
  },
  "tables": ["orders", "order_items", "customers"],
  "snapshot_mode": "initial",
  "kafka": {
    "bootstrap_servers": "kafka-1:9092,kafka-2:9092,kafka-3:9092",
    "topic_prefix": "cdc.acme",
    "partitions": 48,
    "replication_factor": 3
  },
  "schema_registry": {
    "url": "https://schema-registry.acme.internal",
    "compatibility": "BACKWARD"
  },
  "transforms": [
    { "type": "unwrap", "delete_handling": "rewrite" },
    { "type": "extract_topic", "pattern": "cdc.acme.${database}.${table}" }
  ]
}
```

#### Connector Status Response
```json
GET /api/v1/connectors/pg-orders-cdc/status
{
  "connector_id": "pg-orders-cdc",
  "state": "RUNNING",
  "worker_id": "cdc-worker-3",
  "tasks": [
    {
      "task_id": 0,
      "state": "RUNNING",
      "tables": ["orders", "order_items"],
      "current_offsets": {
        "cdc.acme.orders.orders": 12458923,
        "cdc.acme.orders.order_items": 9823411
      },
      "lag": {
        "cdc.acme.orders.orders": { "events": 42, "ms": 150 },
        "cdc.acme.orders.order_items": { "events": 0, "ms": 12 }
      },
      "metrics": {
        "events_per_sec": 1250,
        "bytes_per_sec": 2500000,
        "error_rate": 0.0001
      }
    }
  ],
  "last_error": null,
  "updated_at": "2026-01-15T10:30:45Z"
}
```

#### Schema Registration
```json
POST /api/v1/schemas/subjects/cdc.acme.orders.orders-value/versions
{
  "schema": "{\"type\":\"record\",\"name\":\"Order\",\"namespace\":\"cdc.acme.orders\",\"fields\":[{\"name\":\"id\",\"type\":\"long\"},{\"name\":\"customer_id\",\"type\":\"long\"},{\"name\":\"status\",\"type\":{\"type\":\"enum\",\"name\":\"OrderStatus\",\"symbols\":[\"PENDING\",\"CONFIRMED\",\"SHIPPED\",\"DELIVERED\",\"CANCELLED\"]}},{\"name\":\"total_cents\",\"type\":\"long\"},{\"name\":\"created_at\",\"type\":{\"type\":\"long\",\"logicalType\":\"timestamp-millis\"}},{\"name\":\"updated_at\",\"type\":{\"type\":\"long\",\"logicalType\":\"timestamp-millis\"}}]}",
  "schemaType": "AVRO"
}
```

### Authentication / Authorization
- **Authentication**: mTLS for connector workers; OAuth2/JWT for API clients
- **Authorization**: RBAC — `cdc.admin` (full), `cdc.operator` (read + pause/resume), `cdc.viewer` (read-only)
- **Tenant isolation**: All resources scoped to `tenant_id`; cross-tenant access denied

### Pagination / Filtering
- List endpoints support `?page=1&size=50&sort=created_at:desc`
- Filter: `?tenant_id=acme&state=RUNNING&database=orders`

### Idempotency
- Connector creation: `Idempotency-Key` header prevents duplicate connectors
- Schema registration: Idempotent by subject+schema hash
- Snapshot trigger: Idempotent by job ID (client-generated UUID)

### Error Handling
| HTTP Code | Scenario | Retryable |
|-----------|----------|-----------|
| `400` | Invalid config, schema compatibility failure | No |
| `401` | Invalid/missing auth | No |
| `403` | Tenant mismatch, insufficient role | No |
| `404` | Connector/schema not found | No |
| `409` | Connector name conflict, concurrent modification | Yes (with backoff) |
| `422` | Schema validation failed | No |
| `429` | Rate limited | Yes (exponential backoff) |
| `500` | Internal error | Yes |
| `503` | Control plane unavailable | Yes |

---

## 5. Data Model & Database Design

### Core Entities

#### 1. Connector
```sql
CREATE TABLE connectors (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(255) NOT NULL,
    source_type     VARCHAR(50) NOT NULL,  -- 'postgresql', 'mysql'
    source_config   JSONB NOT NULL,        -- host, port, db, credentials ref, publication, slot
    table_filter    JSONB NOT NULL,        -- include/exclude lists, regex
    snapshot_mode   VARCHAR(20) NOT NULL DEFAULT 'initial', -- 'initial', 'never', 'schema_only'
    kafka_config    JSONB NOT NULL,        -- bootstrap, topic_prefix, partitions, replication
    schema_registry JSONB NOT NULL,        -- url, compatibility, auth
    transforms      JSONB NOT NULL DEFAULT '[]',
    state           VARCHAR(20) NOT NULL DEFAULT 'CREATED', -- CREATED, RUNNING, PAUSED, FAILED, DELETING
    worker_id       UUID,                  -- assigned worker (for HA)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ,
    UNIQUE (tenant_id, name)
);

CREATE INDEX idx_connectors_tenant_state ON connectors(tenant_id, state);
CREATE INDEX idx_connectors_worker ON connectors(worker_id) WHERE worker_id IS NOT NULL;
```

#### 2. Connector Task (Parallelism Unit)
```sql
CREATE TABLE connector_tasks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    connector_id    UUID NOT NULL REFERENCES connectors(id) ON DELETE CASCADE,
    task_index      INT NOT NULL,          -- 0..N-1
    assigned_tables TEXT[] NOT NULL,       -- tables this task owns
    state           VARCHAR(20) NOT NULL DEFAULT 'UNASSIGNED', -- UNASSIGNED, RUNNING, PAUSED, FAILED
    worker_id       UUID,
    current_offsets JSONB NOT NULL DEFAULT '{}', -- { "topic": offset }
    last_heartbeat  TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (connector_id, task_index)
);

CREATE INDEX idx_tasks_connector_state ON connector_tasks(connector_id, state);
```

#### 3. Schema Registry (Avro/Protobuf)
```sql
CREATE TABLE schema_subjects (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id   UUID NOT NULL REFERENCES tenants(id),
    name        VARCHAR(512) NOT NULL,     -- e.g., "cdc.acme.orders.orders-value"
    compatibility VARCHAR(20) NOT NULL DEFAULT 'BACKWARD', -- BACKWARD, FORWARD, FULL, NONE
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, name)
);

CREATE TABLE schema_versions (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subject_id  UUID NOT NULL REFERENCES schema_subjects(id) ON DELETE CASCADE,
    version     INT NOT NULL,              -- 1, 2, 3...
    schema_hash BYTEA NOT NULL,            -- SHA-256 of canonical schema
    schema_def  JSONB NOT NULL,            -- parsed Avro/Protobuf JSON
    schema_type VARCHAR(10) NOT NULL,      -- 'AVRO', 'PROTOBUF'
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (subject_id, version),
    UNIQUE (subject_id, schema_hash)
);

CREATE INDEX idx_schema_versions_subject ON schema_versions(subject_id, version DESC);
```

#### 4. Change Event (Logical — not stored in PostgreSQL, flows through Kafka)
```json
{
  "event_id": "uuid-v4",                    // Unique per change (LSN + table + pk)
  "source": {
    "connector": "pg-orders-cdc",
    "database": "orders",
    "table": "orders",
    "lsn": "0/1A2B3C4D",                    // PostgreSQL LSN for ordering/resume
    "timestamp": "2026-01-15T10:30:45.123Z", // Commit timestamp
    "snapshot": false                       // true for initial snapshot events
  },
  "op": "c",                                // c=create, u=update, d=delete, r=read(snapshot), t=truncate
  "before": null,                           // null for create; pre-image for update/delete
  "after": {                                // null for delete; post-image for create/update
    "id": 12345,
    "customer_id": 678,
    "status": "CONFIRMED",
    "total_cents": 2999,
    "created_at": 1705314645123,
    "updated_at": 1705314645123
  },
  "transaction": null,                      // Optional: { "id": "txn-123", "total_order": 3, "data_collection_order": 1 }
  "schema_version": 3                       // Schema Registry version for 'after' payload
}
```

#### 5. Connector Offsets (Checkpointing)
```sql
CREATE TABLE connector_offsets (
    connector_id  UUID NOT NULL REFERENCES connectors(id) ON DELETE CASCADE,
    task_index    INT NOT NULL,
    partition     VARCHAR(255) NOT NULL,    -- Kafka partition: "cdc.acme.orders.orders-0"
    offset        BIGINT NOT NULL,          // Kafka offset
    lsn           VARCHAR(64),              // Source LSN for precise resume
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (connector_id, task_index, partition)
);
```

#### 6. Dead Letter Queue
```sql
CREATE TABLE dead_letter_entries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    connector_id    UUID NOT NULL REFERENCES connectors(id) ON DELETE CASCADE,
    task_index      INT NOT NULL,
    topic           VARCHAR(255) NOT NULL,
    partition       INT NOT NULL,
    offset          BIGINT NOT NULL,
    event_key       BYTEA,                  // Kafka key (PK bytes)
    event_value     BYTEA NOT NULL,         // Kafka value (Avro bytes)
    event_headers   JSONB,                  // Kafka headers
    error_type      VARCHAR(50) NOT NULL,   // SERIALIZATION, SCHEMA_INCOMPATIBLE, TRANSFORM_ERROR, CONSUMER_ERROR
    error_message   TEXT NOT NULL,
    retry_count     INT NOT NULL DEFAULT 0,
    max_retries     INT NOT NULL DEFAULT 3,
    first_seen_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_retry_at   TIMESTAMPTZ,
    resolved_at     TIMESTAMPTZ,
    resolution      VARCHAR(20)             // RETRIED, SKIPPED, MANUAL_FIX
);

CREATE INDEX idx_dlq_connector_unresolved ON dead_letter_entries(connector_id, resolved_at) WHERE resolved_at IS NULL;
```

#### 7. Snapshot Jobs
```sql
CREATE TABLE snapshot_jobs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    connector_id    UUID NOT NULL REFERENCES connectors(id) ON DELETE CASCADE,
    table_name      VARCHAR(255) NOT NULL,
    state           VARCHAR(20) NOT NULL DEFAULT 'PENDING', -- PENDING, RUNNING, COMPLETED, FAILED, CANCELLED
    progress_rows   BIGINT NOT NULL DEFAULT 0,
    total_rows      BIGINT,
    start_lsn       VARCHAR(64),            // LSN when snapshot started
    end_lsn         VARCHAR(64),            // LSN when snapshot finished
    error_message   TEXT,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_snapshot_jobs_connector ON snapshot_jobs(connector_id, state);
```

### Database Selection Justification

| Data | Store | Rationale |
|------|-------|-----------|
| **Connector metadata, tasks, offsets, schemas, DLQ, snapshots** | **PostgreSQL (RDS/Aurora)** | Relational, transactional, strong consistency for control plane; JSONB for flexible config; advisory locks for leader election; mature ecosystem |
| **Change events (data plane)** | **Apache Kafka (MSK / self-managed)** | Append-only log, replay, exactly-once, partitioning, retention, consumer groups, ecosystem (Connect, Streams, kSQL) |
| **Schema Registry** | **PostgreSQL + in-memory cache** | Low write volume, strong consistency for compatibility checks, ACID for versioning |
| **Snapshots / Backfill exports** | **S3 (Parquet)** | Cost-effective, columnar, partitionable, integrates with Athena/Redshift/Snowflake |
| **Metrics / Time-series** | **Prometheus + Thanos / Cortex** | Standard for observability, long-term retention via object storage |
| **Logs / Traces** | **CloudWatch / Loki + Tempo** | Centralized, correlated with metrics |

### Partitioning / Sharding Strategy

| Entity | Partition Key | Strategy |
|--------|---------------|----------|
| **Kafka Topics** | `table_name` + `primary_key_hash` | One topic per table (or per database.table); partitions = 3× broker count; key = PK bytes for per-key ordering |
| **Connector Tasks** | `table_name` | Hash-based assignment: `hash(table_name) % task_count`; rebalance on task count change |
| **Schema Registry** | `subject_name` (tenant + topic) | Single PostgreSQL table; cached in memory; no sharding needed (low cardinality) |
| **Offsets** | `(connector_id, task_index, partition)` | Composite PK; written transactionally with event processing (exactly-once) |

### Data Lifecycle
| Data | Retention | Disposal |
|------|-----------|----------|
| **Kafka raw events** | 7 days (hot), 1 year (cold in S3 via tiered storage) | Tiered storage → S3 Glacier → delete |
| **Kafka compacted topics** | Indefinite (latest per key) | Log compaction retains latest; manual cleanup for dropped tables |
| **Connector offsets** | Indefinite (until connector deleted) | Cascade delete with connector |
| **Schema versions** | Indefinite | Never delete (consumers may need old versions) |
| **DLQ entries** | 30 days resolved, 7 days unresolved | TTL-based cleanup job |
| **Snapshot exports (S3)** | 90 days | Lifecycle policy → Glacier → delete |
| **Metrics** | 15 months (Thanos) | Compaction + downsampling |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Source["Source Databases"]
        PG1[(PostgreSQL<br/>Logical Replication)]
        PG2[(PostgreSQL<br/>Logical Replication)]
        MY1[(MySQL<br/>Binlog)]
    end

    subgraph CDC_Platform["CDC Platform"]
        subgraph Control_Plane["Control Plane"]
            API[API Gateway<br/>REST/gRPC]
            CM[Connector Manager<br/>Lifecycle, Config, State]
            SR[Schema Registry<br/>Avro/Protobuf, Compatibility]
            SM[State Store<br/>(PostgreSQL)]
        end

        subgraph Data_Plane["Data Plane (Workers)"]
            W1[CDC Worker 1<br/>Connector Tasks]
            W2[CDC Worker 2<br/>Connector Tasks]
            W3[CDC Worker N<br/>Connector Tasks]
        end

        subgraph Coordination["Coordination"]
            LOCK[Distributed Lock<br/>Leader Election]
            OFFSET[Offset Store<br/>(PostgreSQL)]
        end
    end

    subgraph Message_Bus["Message Bus"]
        KAFKA[(Kafka Cluster<br/>Topics per Table)]
    end

    subgraph Consumers["Downstream Consumers"]
        DW[(Data Warehouse<br/>Snowflake/Redshift)]
        ES[(Elasticsearch<br/>Search Index)]
        REDIS[(Redis<br/>Cache Invalidation)]
        S3[(S3 Data Lake<br/>Parquet/Iceberg)]
        MS[Microservices<br/>Event-Driven]
    end

    subgraph Observability["Observability"]
        PROM[Prometheus<br/>Metrics]
        LOKI[Loki<br/>Logs]
        TEMPO[Tempo<br/>Traces]
        ALERT[AlertManager<br/>Paging]
    end

    PG1 -->|Logical Replication<br/>Slot| W1
    PG2 -->|Logical Replication<br/>Slot| W2
    MY1 -->|Binlog| W3

    W1 -->|Produce Events<br/>Avro + Schema ID| KAFKA
    W2 -->|Produce Events<br/>Avro + Schema ID| KAFKA
    W3 -->|Produce Events<br/>Avro + Schema ID| KAFKA

    KAFKA -->|Consume| DW
    KAFKA -->|Consume| ES
    KAFKA -->|Consume| REDIS
    KAFKA -->|Consume| S3
    KAFKA -->|Consume| MS

    API --> CM
    CM --> SM
    CM --> SR
    CM --> LOCK
    W1 --> OFFSET
    W2 --> OFFSET
    W3 --> OFFSET

    CM -.->|Metrics| PROM
    W1 -.->|Metrics/Logs/Traces| PROM
    W1 -.->|Logs| LOKI
    W1 -.->|Traces| TEMPO
    PROM --> ALERT
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph Source_AWS["Source Databases (AWS)"]
        RDS_PG[(RDS PostgreSQL<br/>Logical Replication<br/>pgoutput)]
        RDS_MY[(RDS MySQL<br/>Binlog)]
        AURORA[(Aurora PostgreSQL<br/>Global DB)]
    end

    subgraph Control_Plane_AWS["Control Plane (AWS)"]
        APIGW[API Gateway<br/>REST + WebSocket<br/>Custom Domain + WAF]
        COGNITO[Cognito<br/>OAuth2/OIDC<br/>JWT Authorizer]
        LAMBDA_CTRL[Lambda<br/>Connector CRUD<br/>State Machine]
        DDB_CTRL[(DynamoDB<br/>Connector Metadata<br/>Tasks, Offsets, Schemas)]
        SECRETS[Secrets Manager<br/>DB Credentials<br/>Auto-Rotation]
        EVENTBRIDGE_CTRL[EventBridge<br/>Control Events<br/>Scheduler]
    end

    subgraph Data_Plane_AWS["Data Plane (AWS)"]
        ECS_FARGATE[ECS Fargate<br/>CDC Workers<br/>Auto-Scaling Service]
        ECR[ECR<br/>Worker Container Image]
        MSK[(MSK<br/>Kafka Cluster<br/>Tiered Storage → S3)]
        GLUE_SR[Glue Schema Registry<br/>Avro/Protobuf<br/>Compatibility Checks]
    end

    subgraph Consumers_AWS["Downstream Consumers (AWS)"]
        REDSHIFT[(Redshift<br/>Data Warehouse)]
        OPENSEARCH[(OpenSearch<br/>Search/Analytics)]
        ELASTICACHE[(ElastiCache Redis<br/>Cache Invalidation)]
        S3_LAKE[(S3 Data Lake<br/>Parquet/Iceberg<br/>Athena/Glue)]
        LAMBDA_CONS[Lambda<br/>Event-Driven<br/>Microservices]
        STEP_FN[Step Functions<br/>Orchestration<br/>Saga/Workflows]
        KINESIS_FH[Kinesis Firehose<br/>S3/Redshift<br/>Streaming Ingest]
    end

    subgraph Observability_AWS["Observability (AWS)"]
        CW_METRICS[CloudWatch<br/>Metrics + Alarms]
        CW_LOGS[CloudWatch Logs<br/>Structured JSON]
        XRAY[X-Ray<br/>Distributed Tracing]
        SNS_ALERT[SNS<br/>PagerDuty/Email/Slack]
        EVENTBRIDGE_OPS[EventBridge<br/>Operational Events]
    end

    subgraph Network_Security["Network & Security"]
        VPC[VPC<br/>Multi-AZ Subnets]
        PRIVATE_SUBNET[Private Subnets<br/>Workers, MSK, RDS]
        PUBLIC_SUBNET[Public Subnets<br/>ALB, NAT Gateway]
        TGW[Transit Gateway<br/>Multi-Region]
        IAM[IAM Roles<br/>Least Privilege]
        KMS[KMS<br/>Encryption Keys]
    end

    %% Source to Workers
    RDS_PG -->|Logical Replication Slot| ECS_FARGATE
    RDS_MY -->|Binlog| ECS_FARGATE
    AURORA -->|Logical Replication Slot| ECS_FARGATE

    %% Workers to MSK
    ECS_FARGATE -->|Produce Events<br/>Avro + Schema ID<br/>IAM Auth| MSK
    ECS_FARGATE -->|Fetch/Register Schema| GLUE_SR
    ECS_FARGATE -->|Commit Offsets<br/>Transactional| DDB_CTRL

    %% Control Plane
    APIGW -->|Auth via| COGNITO
    APIGW -->|Invoke| LAMBDA_CTRL
    LAMBDA_CTRL -->|Read/Write| DDB_CTRL
    LAMBDA_CTRL -->|Fetch Secrets| SECRETS
    LAMBDA_CTRL -->|Emit Events| EVENTBRIDGE_CTRL
    EVENTBRIDGE_CTRL -->|Trigger| LAMBDA_CTRL

    %% MSK to Consumers
    MSK -->|Consume| REDSHIFT
    MSK -->|Consume| OPENSEARCH
    MSK -->|Consume| ELASTICACHE
    MSK -->|Consume| S3_LAKE
    MSK -->|Consume| LAMBDA_CONS
    MSK -->|Consume| STEP_FN
    MSK -->|Firehose| KINESIS_FH
    KINESIS_FH -->|Stream| S3_LAKE
    KINESIS_FH -->|Stream| REDSHIFT

    %% Observability
    ECS_FARGATE -.->|Metrics| CW_METRICS
    ECS_FARGATE -.->|Logs| CW_LOGS
    ECS_FARGATE -.->|Traces| XRAY
    LAMBDA_CTRL -.->|Metrics/Logs/Traces| CW_METRICS
    LAMBDA_CTRL -.->|Logs| CW_LOGS
    LAMBDA_CTRL -.->|Traces| XRAY
    MSK -.->|Metrics| CW_METRICS
    CW_METRICS -->|Alarms| SNS_ALERT
    EVENTBRIDGE_OPS -->|Ops Events| SNS_ALERT

    %% Network
    VPC --> PRIVATE_SUBNET
    VPC --> PUBLIC_SUBNET
    ECS_FARGATE -.->|Runs in| PRIVATE_SUBNET
    MSK -.->|Runs in| PRIVATE_SUBNET
    RDS_PG -.->|Runs in| PRIVATE_SUBNET
    DDB_CTRL -.->|Serverless| VPC
    GLUE_SR -.->|Serverless| VPC
    APIGW -.->|Edge| PUBLIC_SUBNET
```

### Component Responsibilities

| Component | Responsibility | Scaling |
|-----------|----------------|---------|
| **API Gateway** | Auth, rate limiting, request routing, TLS termination | Horizontal (stateless) |
| **Connector Manager** | CRUD for connectors, state machine (CREATED→RUNNING→PAUSED/FAILED), task assignment, health checks | Single leader (HA via leader election); reads scale horizontally |
| **Schema Registry** | Schema registration, compatibility validation, versioning, caching | Single writer (PostgreSQL), reads cached in workers |
| **CDC Workers** | Run connector tasks: fetch changes from replication slot/binlog, transform, serialize (Avro), produce to Kafka with exactly-once | Horizontal (task-level parallelism); each worker runs multiple tasks |
| **State Store (PostgreSQL)** | Persistent storage for connectors, tasks, offsets, schemas, DLQ, snapshots | Vertical + read replicas; single writer for control plane |
| **Kafka Cluster** | Durable, ordered, replayable event log per table; consumer groups for fan-out | Partition scaling (add partitions); broker scaling (add brokers); tiered storage |
| **Offset Store** | Transactional checkpoint of Kafka offsets + source LSN per task/partition | Same as State Store (PostgreSQL) |

### Communication Patterns

| Interaction | Pattern | Protocol | Guarantees |
|-------------|---------|----------|------------|
| **API → Connector Manager** | Sync request/response | HTTPS (REST) / gRPC | Strong consistency |
| **Connector Manager → Workers** | Async command (assign/pause/resume) | In-memory queue / PostgreSQL NOTIFY | At-least-once (idempotent handlers) |
| **Worker → Source DB** | Long-lived streaming connection | PostgreSQL replication protocol / MySQL binlog | Ordered, resume from LSN/GTID |
| **Worker → Kafka** | Async produce with callbacks | Kafka protocol (TCP) | Exactly-once (idempotent producer + transactions) |
| **Worker → Offset Store** | Sync commit (per batch) | PostgreSQL (JDBC) | Atomic with Kafka transaction |
| **Worker → Schema Registry** | Sync lookup (cache miss) | HTTPS (REST) | Strong consistency |
| **Kafka → Consumers** | Pull-based consumption | Kafka protocol | At-least-once (consumer commits offset) |
| **Observability** | Push (metrics/logs/traces) | Prometheus remote write / OTLP | Best-effort |

### Request / Data Flow: End-to-End CDC Pipeline

```mermaid
sequenceDiagram
    participant App as Application
    participant PG as PostgreSQL
    participant Slot as Replication Slot
    participant Worker as CDC Worker
    participant SR as Schema Registry
    participant Kafka as Kafka
    participant Offset as Offset Store
    participant Consumer as Downstream Consumer

    App->>PG: BEGIN; UPDATE orders SET status='SHIPPED' WHERE id=123; COMMIT
    PG->>Slot: Write WAL change (LSN=0/1A2B3C4D)
    Worker->>Slot: Read change (streaming)
    Worker->>Worker: Decode WAL → logical change (table, PK, before/after)
    Worker->>SR: GET schema for "cdc.orders.orders-value" (cached)
    Worker->>Worker: Serialize 'after' image to Avro + schema ID
    Worker->>Kafka: Begin transaction
    Worker->>Kafka: Produce to "cdc.orders.orders" partition=hash(123)
    Worker->>Offset: INSERT/UPDATE offset (connector, task, partition, offset, LSN)
    Worker->>Kafka: Commit transaction (offsets + event atomic)
    Kafka-->>Worker: ACK
    Consumer->>Kafka: Poll (offset=12458923)
    Kafka-->>Consumer: Return event (Avro bytes)
    Consumer->>Consumer: Deserialize (schema from SR), process
    Consumer->>Kafka: Commit offset (12458924)
```

### Technology Choices Justification

| Layer | Choice | Why Not Alternative |
|-------|--------|---------------------|
| **Source Capture** | PostgreSQL Logical Replication (pgoutput) | Triggers: overhead, no transaction context, no DDL capture. Debezium: embeds same protocol, adds JVM overhead. |
| **Message Bus** | Kafka (MSK / self-managed) | Kinesis: no replay, per-shard limits, no compaction. Pulsar: operational complexity. SQS: no ordering, no replay. |
| **Serialization** | Avro + Schema Registry | Protobuf: less dynamic schema evolution tooling. JSON: no schema enforcement, larger payloads. |
| **Schema Registry** | Custom (PostgreSQL-backed) | Confluent Schema Registry: ties to Confluent stack. Apicurio: good but extra component. |
| **State Store** | PostgreSQL (Aurora) | etcd/Consul: not relational, no JSONB, no SQL for complex queries. DynamoDB: no transactions across items. |
| **Workers** | Rust/Go (custom) | Kafka Connect (JVM): heavy, slow startup, hard to embed. Debezium Embedded: single-threaded, no HA. |
| **Offset Storage** | PostgreSQL (same as state) | Kafka __consumer_offsets: not transactional with source LSN. File-based: no HA. |

---

## 7. Deep Dives & Critical Workflows

### 7.1 Core Workflow: Change Capture → Kafka (Exactly-Once)

```mermaid
flowchart TD
    A[Worker starts task] --> B{Snapshot mode?}
    B -->|initial| C[Run full table snapshot]
    B -->|never/schema_only| D[Start from saved offset/LSN]
    C --> E[SELECT * FROM table ORDER BY PK]
    E --> F[Serialize each row as 'r' (read) event]
    F --> G[Produce to Kafka in transaction]
    G --> H[Commit offset + LSN]
    H --> I[Switch to CDC streaming]
    D --> I
    I --> J[Read from replication slot]
    J --> K[Decode WAL: INSERT/UPDATE/DELETE]
    K --> L[Map to change event (c/u/d)]
    L --> M[Lookup/Register schema]
    M --> N[Serialize to Avro]
    N --> O[Kafka Transaction Begin]
    O --> P[Produce event]
    P --> Q[Write offset+LSN to PostgreSQL]
    Q --> R[Kafka Transaction Commit]
    R --> S{Success?}
    S -->|Yes| J
    S -->|No| T[Retry with backoff]
    T --> O
```

**Exactly-Once Mechanism:**
1. **Idempotent Producer**: `enable.idempotence=true`, `transactional.id=connector-task-{id}`, `acks=all`
2. **Transactional Outbox Pattern**: Offsets written to PostgreSQL *inside* the Kafka transaction
   - `BEGIN TRANSACTION` (Kafka)
   - `produce(event)`
   - `INSERT INTO connector_offsets ... ON CONFLICT UPDATE` (via Kafka Connect offset storage or custom)
   - `COMMIT TRANSACTION` (Kafka) — atomic: either both event and offset persist, or neither
3. **Consumer Side**: Read-committed isolation (`isolation.level=read_committed`); deduplicate via `event_id` (LSN+table+PK) in consumer's inbox table

**Failure Scenarios & Recovery:**
| Failure Point | Behavior | Recovery |
|---------------|----------|----------|
| Worker crashes after Kafka produce, before offset commit | Kafka transaction aborts (no event visible) | New worker resumes from last committed offset |
| Worker crashes after offset commit, before Kafka commit | Impossible — offset commit is *inside* Kafka transaction | N/A |
| Kafka broker fails mid-transaction | Transaction times out, aborts | Worker retries on new leader |
| Source DB fails | Replication slot stalls, LSN stops advancing | Worker reconnects, resumes from last LSN |
| Schema Registry unavailable | Worker caches schemas; on cache miss, blocks with backoff | Circuit breaker; alert; fallback to last known schema |

### 7.2 Concurrency Handling

**Task-Level Parallelism:**
- Each connector splits tables across `N` tasks (configurable, default: min(48, table_count))
- Assignment: `task_index = hash(table_name) % task_count`
- Rebalance protocol: Connector Manager updates `connector_tasks.assigned_tables`, sends `REBALANCE` signal via PostgreSQL `NOTIFY`; workers drain current tables, commit offsets, claim new tables

**Within-Task Ordering:**
- Single-threaded per task (simplifies ordering, avoids intra-task coordination)
- For high-volume tables: split by PK range (e.g., `orders` → `orders_0`, `orders_1` via regex filter)

**Cross-Task Ordering:** Not guaranteed. Downstream consumers requiring cross-table ordering must use transaction metadata (`transaction.id`) to reassemble.

### 7.3 Consistency Model

| Level | Guarantee | Mechanism |
|-------|-----------|-----------|
| **Source → Kafka** | Exactly-once (no loss, no duplicates) | Idempotent producer + transactional offset commit |
| **Kafka → Consumer** | At-least-once (consumer commits offset after processing) | Consumer deduplication via `event_id` (inbox table) |
| **End-to-End** | **Effectively exactly-once** | Source exactly-once + consumer idempotency |
| **Per-Key Ordering** | Strict (all changes for PK=X in order) | Partition key = PK bytes; single partition per key |
| **Cross-Key Ordering** | None (different partitions) | N/A — design for partition tolerance |
| **Schema Evolution** | Backward/Forward/Full compatibility enforced at registration | Schema Registry compatibility check |

### 7.4 Schema Evolution Deep Dive

**Compatibility Modes (per subject):**
| Mode | Allows | Blocks |
|------|--------|--------|
| `BACKWARD` (default) | Add field with default, remove field | Remove required field, change type incompatibly |
| `FORWARD` | Remove field, add required field | Add field without default, change type incompatibly |
| `FULL` | Both BACKWARD + FORWARD | Any incompatible change |
| `NONE` | Any change | Nothing (dangerous) |

**Schema Evolution Workflow:**
```mermaid
sequenceDiagram
    participant Dev as Developer
    participant API as CDC API
    participant SR as Schema Registry
    participant Worker as CDC Worker
    participant Kafka as Kafka

    Dev->>API: POST /schemas/subjects/orders-value/versions {new_schema}
    API->>SR: Check compatibility (BACKWARD)
    alt Compatible
        SR->>SR: Store new version (v4)
        SR-->>API: 200 OK {version: 4}
        API-->>Dev: Success
        Worker->>SR: Cache miss → fetch v4
        Worker->>Kafka: Produce events with schema_id=4
        Consumer->>SR: Fetch v4, deserialize (ignores unknown fields)
    else Incompatible
        SR-->>API: 422 {error: "Field 'status' removed, required in v3"}
        API-->>Dev: 422 - Fix schema or change compatibility mode
    end
```

**Handling DDL Changes (Source Side):**
- PostgreSQL logical replication **does not** automatically propagate DDL
- **Solution**: Separate DDL capture via `pg_event_trigger` → publish to `cdc.ddl` topic → Schema Registry auto-registers/validates → Workers refresh schema cache
- For `ADD COLUMN`: New column appears as `null` in existing rows; Avro default handles it
- For `DROP COLUMN`: Worker stops sending field; consumers on BACKWARD compatibility ignore missing field
- For `TYPE CHANGE`: Requires compatible conversion (e.g., `INT` → `BIGINT` OK; `VARCHAR` → `INT` blocked)

### 7.5 Asynchronous Processing & Backpressure

**Kafka as Buffer:**
- Workers produce as fast as source allows; Kafka absorbs bursts (disk-backed)
- Consumer lag = health signal; alert if lag > 100K events or > 5 min

**Backpressure Mechanisms:**
| Layer | Mechanism |
|-------|-----------|
| **Source → Worker** | Replication slot flow control: PostgreSQL pauses WAL sender if slot lag > `max_slot_wal_keep_size` (default 1GB) |
| **Worker → Kafka** | Producer `max.block.ms`, `buffer.memory`, `batch.size`; backpressure propagates to replication slot |
| **Kafka → Consumer** | Consumer `max.poll.records`, `max.poll.interval.ms`; lag alerts trigger autoscaling |
| **Control Plane** | Connector Manager pauses task assignment if worker count < task count |

**Dead Letter Queue (DLQ):**
- Events failing serialization, schema validation, or transform go to DLQ topic: `cdl.{tenant}.{connector}.dlq`
- DLQ processor: exponential backoff retry (max 3), then persist to PostgreSQL for manual inspection
- Manual replay: `POST /connectors/{id}/dlq/{entryId}/retry` → re-produces to original topic

### 7.6 Failure Scenarios & Recovery

| Scenario | Detection | Recovery | RTO |
|----------|-----------|----------|-----|
| **Worker crash** | Heartbeat missing > 30s (PostgreSQL `pg_stat_activity` + custom) | Connector Manager reassigns tasks to healthy worker; new worker resumes from committed offsets | < 60s |
| **Kafka broker down** | ISR shrink, controller alerts | MSK/self-managed failover; producer retries with `delivery.timeout.ms` | < 30s |
| **Source DB failover** | Replication slot error, LSN gap | Worker reconnects to new primary; logical replication slot must be recreated (manual or automated via Patroni) | 2-5 min |
| **Schema incompatibility** | Worker logs `SchemaCompatibilityException` | Task pauses; alert; developer fixes schema or changes compatibility mode | Manual |
| **Network partition** | Worker can't reach Kafka/PostgreSQL | Worker pauses consumption; offsets not committed; resumes on connectivity restore | Network-dependent |
| **Full disk (Kafka)** | Disk usage > 85% alert | Tiered storage offload to S3; increase retention.ms; add brokers | < 10 min |

### 7.7 Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **Single-task throughput** | One table > 50K eps, task CPU 100% | Split table by PK range into multiple tasks; increase `batch.size`, `linger.ms` |
| **Schema Registry latency** | Worker cache misses spike latency | Pre-load schemas at task start; increase cache TTL; read replicas for SR |
| **Offset commit contention** | PostgreSQL `connector_offsets` hot rows | Batch commits (every 1000 events or 100ms); use `ON CONFLICT` upsert |
| **Replication slot lag** | `pg_replication_slots` `wal_status` = `reserved` growing | Increase `max_slot_wal_keep_size`; add read replica for CDC; throttle source writes |
| **Kafka partition hot spot** | One partition >> others (celebrity PK) | Use composite key (PK + tenant) or consistent hashing; accept cross-key reordering |
| **Snapshot backfill speed** | Initial load takes hours | Parallel snapshot per table; `COPY TO` + worker parallelism; run off-peak |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Component | Scaling Strategy |
|-----------|------------------|
| **API Gateway** | Stateless; add replicas behind LB; auto-scale on CPU/RPS |
| **Connector Manager** | Single leader (HA via leader election); read replicas for list/get |
| **CDC Workers** | Add worker nodes; Connector Manager rebalances tasks (target: 1 task per CPU core) |
| **Kafka** | Add partitions (max 100K/cluster); add brokers; tiered storage for retention |
| **State Store (PostgreSQL)** | Read replicas for API reads; vertical scale writer; consider Citus for sharding if > 10K connectors |
| **Schema Registry** | In-memory cache in workers; PostgreSQL read replicas for cache misses |

### Load Balancing
- **API**: AWS ALB / NGINX — round-robin, health checks
- **Worker → Kafka**: Producer `partitioner.adaptive` (sticky partitioner) + `linger.ms=5` for batching
- **Worker → PostgreSQL**: PgBouncer (transaction pooling) for offset commits

### Fault Tolerance
| Layer | Mechanism |
|-------|-----------|
| **Worker** | Process supervision (systemd/K8s); task checkpointing every 100ms; graceful drain on SIGTERM |
| **Kafka** | `replication.factor=3`, `min.insync.replicas=2`, `acks=all`; multi-AZ brokers |
| **State Store** | Aurora Multi-AZ (auto-failover < 30s); automated backups + point-in-time recovery |
| **Source DB** | Logical replication slots on primary; for HA, use `pg_failover_slots` (PostgreSQL 17+) or external tooling |
| **Schema Registry** | PostgreSQL Multi-AZ; workers cache schemas locally (survives SR outage) |

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Control Plane)** | < 5 min | Multi-AZ PostgreSQL; K8s pod disruption budgets; pre-warmed worker pool |
| **RTO (Data Plane)** | < 2 min | Worker restart + offset resume; Kafka ISR failover |
| **RPO** | 0 (no committed data loss) | `acks=all`, `min.insync.replicas=2`, synchronous offset commit |
| **Multi-Region** | Active-passive (control), Active-active (data) | Kafka MirrorMaker 2 for cross-region replication; PostgreSQL global tables (Aurora Global DB) |

### Performance Optimization
| Optimization | Impact |
|--------------|--------|
| **Batching** | `linger.ms=5`, `batch.size=64KB` → 10× throughput vs single sends |
| **Compression** | `compression.type=zstd` → 3-5× size reduction, minimal CPU |
| **Zero-copy** | Kafka `transferTo` (Linux `sendfile`) → lower CPU, higher throughput |
| **Schema caching** | Workers cache schemas in LRU (10K entries) → eliminates SR round-trip |
| **Parallel snapshot** | `COPY (SELECT * FROM table) TO STDOUT` + multi-threaded workers → 100MB/s per table |
| **Connection pooling** | PgBouncer for offset commits → 100× connection efficiency |

---

## 9. Security & Data Protection

### Authentication
- **Control Plane API**: OAuth2/OIDC (Okta/Auth0) → JWT validation at API Gateway
- **Worker ↔ Kafka**: mTLS (certificates rotated via cert-manager)
- **Worker ↔ PostgreSQL**: IAM authentication (AWS) / SCRAM-SHA-256
- **Worker ↔ Source DB**: Dedicated CDC user with `REPLICATION` role, password in Secrets Manager

### Authorization
```rego
# OPA/Rego policy example
package cdc.auth

allow {
    input.method == "GET"
    input.path == ["connectors", id]
    data.tenants[input.user.tenant_id].connectors[id]
}

allow {
    input.method == "POST"
    input.path == ["connectors"]
    input.user.role == "cdc.admin"
}
```

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.3 everywhere (API, Kafka, PostgreSQL, Schema Registry) |
| **At Rest (Kafka)** | AES-256 (MSK encryption at rest / self-managed disk encryption) |
| **At Rest (PostgreSQL)** | AWS KMS / LUKS |
| **At Rest (S3 Snapshots)** | SSE-S3 / SSE-KMS |
| **Secrets** | AWS Secrets Manager / HashiCorp Vault; never in config files |

### PII / Sensitive Data Handling
- **Column-level filtering**: Connector config `pii_columns: ["email", "ssn"]` → transform replaces with hash/token
- **Schema-based masking**: Avro logical types + consumer-side field-level encryption
- **Data minimization**: Only capture columns needed by downstream (configurable `column_include_list`)
- **Retention**: PII events follow same retention; DLQ entries encrypted separately

### Abuse Prevention
- **Rate limiting**: API Gateway (1000 req/min per tenant); Worker produce rate limited by Kafka quotas
- **Connector quotas**: Max 100 connectors/tenant, 1000 tasks/tenant, 1MB/s per task
- **Resource quotas**: Kafka quota API (byte-rate, request-rate per client-id)

### Audit Logging
| Event | Logged Fields |
|-------|---------------|
| Connector CRUD | `user_id`, `tenant_id`, `connector_id`, `action`, `timestamp`, `diff` |
| Schema registration | `user_id`, `subject`, `version`, `compatibility`, `schema_hash` |
| Connector pause/resume | `user_id`, `connector_id`, `previous_state`, `new_state` |
| DLQ manual retry | `user_id`, `dlq_entry_id`, `resolution` |
| Snapshot trigger | `user_id`, `connector_id`, `table`, `mode` |

---

## 10. Observability & Operations

### Metrics (Prometheus)
| Metric | Type | Labels | Alert Threshold |
|--------|------|--------|-----------------|
| `cdc_events_produced_total` | Counter | `connector`, `task`, `table`, `op` | — |
| `cdc_events_consumed_total` | Counter | `consumer_group`, `topic` | — |
| `cdc_lag_events` | Gauge | `connector`, `task`, `partition` | > 100K for 5m |
| `cdc_lag_seconds` | Gauge | `connector`, `task`, `partition` | > 300s for 5m |
| `cdc_throughput_eps` | Gauge | `connector`, `task` | < 100 for 10m (stuck) |
| `cdc_worker_heartbeat_age_seconds` | Gauge | `worker_id` | > 60s |
| `cdc_schema_registry_latency_seconds` | Histogram | `operation` | p99 > 1s |
| `cdc_offset_commit_latency_seconds` | Histogram | `connector` | p99 > 5s |
| `cdc_dlq_size` | Gauge | `connector` | > 1000 |
| `cdc_snapshot_progress` | Gauge | `job_id`, `table` | Stalled > 30m |

### Logging (Structured JSON)
```json
{
  "timestamp": "2026-01-15T10:30:45.123Z",
  "level": "INFO",
  "logger": "cdc.worker.task",
  "connector_id": "pg-orders-cdc",
  "task_index": 0,
  "table": "orders",
  "event": "offset_committed",
  "offset": 12458923,
  "lsn": "0/1A2B3C4D",
  "batch_size": 500,
  "duration_ms": 12
}
```
- **Correlation ID**: `X-Request-ID` propagated from API → Worker → Kafka headers → Consumer

### Distributed Tracing (OpenTelemetry)
| Span | Attributes |
|------|------------|
| `cdc.capture` | `db.system=postgresql`, `db.table`, `db.operation`, `lsn` |
| `cdc.serialize` | `schema.subject`, `schema.version`, `payload.size` |
| `cdc.produce` | `messaging.system=kafka`, `messaging.destination`, `messaging.batch.size` |
| `cdc.offset_commit` | `db.system=postgresql`, `db.operation=upsert` |

### Alerting (AlertManager)
| Alert | Severity | Condition | Runbook |
|-------|----------|-----------|---------|
| `CDCLagHigh` | Critical | `cdc_lag_seconds > 300` for 5m | Check worker health, source DB load, Kafka capacity |
| `CDCWorkerDown` | Critical | `cdc_worker_heartbeat_age_seconds > 60` | K8s restarts pod; check logs for OOM/crash |
| `CDCDLQGrowing` | Warning | `cdc_dlq_size > 1000` | Inspect DLQ entries; fix schema/transform |
| `CDCSchemaIncompatible` | Critical | Worker logs `SchemaCompatibilityException` | Developer must fix schema or change compatibility |
| `CDCSnapshotStalled` | Warning | `cdc_snapshot_progress` unchanged > 30m | Check source DB locks, worker resources |
| `CDCReplicationSlotLag` | Warning | `pg_replication_slots.wal_status = 'reserved'` > 1GB | Increase `max_slot_wal_keep_size`; check worker consumption |

### Operational Recovery Procedures
| Incident | Procedure |
|----------|-----------|
| **Connector stuck (lag growing)** | 1. Check worker logs for errors 2. Verify source DB not blocked 3. Restart task: `POST /connectors/{id}/tasks/{task}/restart` 4. If persistent, increase task count |
| **Schema incompatibility** | 1. Identify failing event in DLQ 2. Register compatible schema version 3. Retry DLQ entries 4. Update compatibility mode if intentional |
| **Source DB failover** | 1. Verify replication slot exists on new primary 2. If not, recreate slot with same name 3. Restart connector tasks 4. Verify LSN continuity |
| **Kafka broker loss** | 1. MSK handles auto-failover 2. Verify ISR recovery 3. Check producer `delivery.timeout.ms` not exceeded 4. Monitor `under_replicated_partitions` |
| **Full disaster recovery** | 1. Restore PostgreSQL from snapshot (RPO=0 via WAL-G) 2. Recreate Kafka topics from compacted data 3. Restart connectors with `snapshot_mode=never` 4. Verify offsets match |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **Log-based CDC (pgoutput) vs Trigger-based** | Log-based: zero app overhead, captures all changes (including admin), transactional context, DDL via event triggers. Trigger-based: invasive, misses TRUNCATE, no transaction boundary, performance tax. | Trigger-based (audit tables), Application-level outbox (requires code changes) |
| **Kafka vs Kinesis vs Pulsar** | Kafka: mature ecosystem, exactly-once transactions, log compaction, tiered storage, replay, partitioning model fits per-table topics. Kinesis: no replay, shard limits. Pulsar: tiered storage native but smaller ecosystem, more complex ops. | Kinesis (AWS-native, simpler ops), Pulsar (multi-tenancy, geo-replication) |
| **Custom Workers vs Kafka Connect** | Custom (Rust/Go): lower resource usage, faster startup, embedded in K8s, full control over exactly-once, no JVM GC pauses. Kafka Connect: JVM overhead, slow rebalance, limited HA, hard to customize. | Kafka Connect (connector ecosystem), Debezium Embedded (single-threaded) |
| **PostgreSQL for State vs etcd/Consul** | PostgreSQL: relational queries for dashboards, JSONB for flexible config, transactions for offset+event atomicity, mature tooling. etcd: no SQL, no JSONB, watch-based not query-based. | etcd (simpler HA), Consul (service mesh integration) |
| **Per-Table Topics vs Single Topic** | Per-table: independent retention, partitioning, consumer groups, schema evolution, access control. Single topic: simpler topic management but coupling. | Single topic with `table` field (requires consumer filtering) |
| **Schema Registry in PostgreSQL vs Confluent SR** | Custom: no extra component, ACID schema versioning, integrated with control plane, multi-tenant native. Confluent SR: proven, but ties to Confluent stack, separate deployment. | Confluent Schema Registry, Apicurio Registry |
| **Exactly-Once via Transactional Offsets** | Only way to achieve true exactly-once without consumer-side deduplication complexity. Offset commit inside Kafka transaction = atomic. | At-least-once + consumer dedupe (simpler producer, shifts burden) |
| **Pull-based Consumption (Kafka) vs Push** | Pull: consumer controls rate, natural backpressure, replay from offset. Push: broker pushes, harder to control, no replay. | Push (WebSocket/SSE for real-time dashboards) |

### Bottlenecks & Limitations
1. **Single-threaded per task** — limits max throughput per table to ~50K eps; mitigation: PK-range splitting
2. **PostgreSQL logical replication slot WAL retention** — if worker down > `max_slot_wal_keep_size`, slot invalidated; mitigation: monitoring, standby slots
3. **Schema Registry as single writer** — not a bottleneck (low QPS) but SPOF; mitigation: Multi-AZ PostgreSQL, worker schema cache
4. **No cross-table transactional consistency** — each table independent; consumers needing atomic multi-table views must use transaction metadata
5. **DDL propagation lag** — DDL captured via event trigger, not in same transaction as DML; brief window where new column not in schema

### Future Improvements
| Improvement | Effort | Value |
|-------------|--------|-------|
| **Native MySQL binlog support** | Medium | Expand source coverage |
| **Iceberg/Hudi sink connectors** | Medium | Direct data lake writes without separate consumer |
| **Schema inference from DDL** | High | Auto-register schemas from `ALTER TABLE` |
| **Cross-region active-active** | High | Multi-region write availability |
| **CDC for MongoDB/DynamoDB** | High | Unified change capture platform |
| **Stream processing (Flink) integration** | Medium | Built-in transformations, joins, aggregations |
| **Automatic partition rebalancing** | Medium | Reduce hot partitions without manual intervention |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Log-based CDC via PostgreSQL logical replication** — zero application changes, captures all DML + transaction boundaries, foundation for exactly-once
2. **Kafka as the backbone** — partitioned log per table, exactly-once transactions, replay, compaction, tiered storage, ecosystem
3. **Transactional offset commit (Kafka + PostgreSQL atomic)** — true exactly-once without consumer-side complexity; offsets and events commit together
4. **Per-table topics with PK partitioning** — strict per-key ordering, independent scaling/retention/schema evolution, natural tenant isolation
5. **Custom lightweight workers (Rust/Go) over Kafka Connect** — 10× lower memory, sub-second startup, full control over exactly-once, no JVM GC pauses

### Biggest Technical Challenges
1. **Exactly-once end-to-end** — requires coordination across source DB, worker, Kafka, and offset store; solved by Kafka transactions + offset-in-transaction
2. **Schema evolution with zero downtime** — compatibility enforcement at registry, worker cache refresh, consumer graceful upgrade; BACKWARD default balances safety/velocity
3. **Replication slot management** — WAL retention vs worker downtime; solved by monitoring, `max_slot_wal_keep_size`, standby slots (PG17)
4. **Multi-tenant isolation with shared infrastructure** — topic naming, quotas, RBAC, separate connectors per tenant
5. **Snapshot + CDC catch-up without duplicates** — snapshot runs at consistent LSN, CDC resumes from that LSN; events marked `snapshot=true` for consumer dedupe

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Latency** | Exactly-once (sync offset commit) | ~5-10ms added latency per batch vs async |
| **Operational Simplicity vs Control** | Custom workers | More code to maintain vs Kafka Connect ecosystem |
| **Schema Safety vs Velocity** | BACKWARD compatibility default | Developers must add defaults for new fields |
| **Per-Table Topics vs Topic Count** | Per-table (10K topics) | More metadata, but independent lifecycle |
| **Pull vs Push** | Pull (Kafka) | Consumer controls rate; no push for real-time dashboards (separate WebSocket service) |

### Potential Follow-up Questions
1. **How do you handle a 10TB table initial snapshot without blocking the database?**
   - `COPY TO STDOUT` with parallel workers, run on read replica, throttle to 10% IOPS, mark start LSN, CDC catches up from that LSN
2. **What happens if a schema change is incompatible but required?**
   - Create new topic (`orders_v2`), dual-write during migration, switch consumers, deprecate old topic
3. **How do you prevent a single hot table from starving other tables?**
   - Per-table tasks, PK-range splitting, Kafka partition isolation, worker CPU quotas
4. **How does the system behave during a network partition between worker and Kafka?**
   - Worker pauses consumption (backpressure to replication slot), offsets not committed, resumes on heal; source DB WAL retained via `max_slot_wal_keep_size`
5. **How would you add support for MongoDB change streams?**
   - New source adapter (resume token instead of LSN), same worker framework, same Kafka sink, same schema registry
6. **What's the recovery process if the PostgreSQL state store loses data?**
   - Restore from WAL-G backup (RPO=0), recreate Kafka topics from compacted data, restart connectors with `snapshot_mode=never`, verify offsets
7. **How do you handle a consumer that needs cross-table transactional consistency?**
   - Use `transaction.id` in events to group changes; consumer buffers until `data_collection_order == total_order`; or use transactional outbox pattern at source
8. **How do you test exactly-once guarantees?**
   - Chaos testing: kill workers mid-batch, verify no duplicates in Kafka (idempotent producer), verify offsets match; inject network partitions; verify DLQ stays empty