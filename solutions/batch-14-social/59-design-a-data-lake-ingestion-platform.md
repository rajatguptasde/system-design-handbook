# System Design: Data Lake Ingestion Platform

## 1. Problem Understanding

### Problem Statement
Design a scalable, reliable data lake ingestion platform that collects data from diverse sources (databases via CDC, event streams, logs, files, APIs), validates and transforms it, manages schema evolution, and lands it in an open table format (Apache Iceberg) on object storage (S3) for downstream analytics, ML, and BI workloads. The platform must support both batch and streaming ingestion, provide exactly-once semantics, handle schema evolution, and offer governance (catalog, lineage, access control).

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Source types?** | RDBMS (CDC via Debezium), Kafka/Kinesis streams, S3/GCS files (CSV, Parquet, JSON, Avro), REST APIs, application logs |
| **Ingestion modes?** | Both: streaming (sub-minute latency) for CDC/events; batch (scheduled) for files/bulk loads |
| **Target format?** | Apache Iceberg on S3 (primary); also support Delta Lake, Hudi as alternatives |
| **Schema management?** | Central schema registry (Avro/Protobuf); backward/forward compatibility enforcement; schema evolution (add/remove columns, type widening) |
| **Scale?** | 100K events/sec streaming peak; 10 TB/day batch; 1000+ source connectors; 500+ Iceberg tables |
| **Multi-tenancy?** | Yes: isolate tenants' sources, schemas, storage prefixes, compute quotas |
| **Governance?** | Data catalog (Glue/Hive Metastore), column-level lineage, PII tagging, access policies (Lake Formation), audit logging |
| **Processing guarantees?** | Exactly-once for CDC and critical streams; at-least-once with deduplication for others |
| **Latency SLA?** | Streaming: < 2 min end-to-end (source → queryable in Athena/Redshift); Batch: within scheduled window |

### Scope & Assumptions
**In Scope:**
- Source connector framework (CDC, streaming, file, API)
- Schema registry with compatibility checks
- Stream processing (validation, transformation, enrichment, partitioning)
- Iceberg table management (compaction, snapshot expiration, partition evolution)
- Data catalog integration (AWS Glue, Hive Metastore)
- Governance: Lake Formation permissions, PII detection, lineage
- Monitoring, alerting, operational tooling

**Out of Scope:**
- Building source databases or upstream event producers
- Downstream query engines (Athena, Redshift, Trino, Spark) — platform lands data; consumers query it
- ML feature store / model training pipelines (separate platform)
- Real-time dashboards (use real-time analytics platform)
- Cross-region active-active (single-region with DR; multi-region in future)

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Data Engineers** | Configure sources, manage schemas, monitor pipelines, handle incidents |
| **Platform Admins** | Tenant onboarding, quota management, global policies, capacity planning |
| **Data Consumers (Analysts, ML Engineers, BI)** | Query Iceberg tables via Athena/Redshift/Trino; discover via catalog |
| **Source System Owners** | Provide CDC access, Kafka topics, file drops, API credentials |
| **Security/Compliance** | Define PII policies, access controls, audit requirements |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Ingest from RDBMS via CDC (Debezium: MySQL, PostgreSQL, SQL Server, Oracle, MongoDB) | P0 |
| FR2 | Ingest from Kafka/Kinesis streams (Avro/Protobuf/JSON) with exactly-once | P0 |
| FR3 | Ingest from object storage (S3/GCS): CSV, Parquet, JSON, Avro, ORC; batch & incremental | P0 |
| FR4 | Ingest from REST APIs (paginated, authenticated, rate-limited) | P1 |
| FR5 | Schema registry: register, version, validate (BACKWARD/FORWARD/FULL compatibility) | P0 |
| FR6 | Schema evolution: add column, remove column, widen type, rename (with migration) | P0 |
| FR7 | Transformations: filter, map, flatten, enrich (lookup joins), derive columns, PII masking | P0 |
| FR8 | Partitioning: time-based (hour/day), key-based (tenant_id, region), hidden partitioning (Iceberg) | P0 |
| FR9 | Write to Apache Iceberg tables on S3 with ACID transactions, snapshot isolation | P0 |
| FR10 | Table maintenance: compaction (small files), snapshot expiration, orphan file cleanup | P0 |
| FR11 | Register tables in AWS Glue Catalog / Hive Metastore for query engine discovery | P0 |
| FR12 | Column-level lineage: source → transformation → target column | P1 |
| FR13 | PII detection & tagging (regex, ML); integrate with Lake Formation for column-level access | P1 |
| FR14 | Multi-tenant isolation: separate S3 prefixes, Kafka consumer groups, compute quotas | P0 |
| FR15 | Monitoring: ingestion lag, throughput, error rates, data quality metrics (null %, cardinality) | P0 |
| FR16 | Dead letter queue for failed records; replay capability after fix | P1 |
| FR17 | Backfill / historical reload from source (CDC snapshot, file re-ingestion) | P1 |
| FR18 | Alerting: SLA breach (latency, freshness), schema incompatibility, data quality anomalies | P1 |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Latency (Streaming)** | Source → Iceberg queryable | < 2 minutes (p99) |
| **Latency (Batch)** | File drop → queryable | Within scheduled window (e.g., 30 min) |
| **Throughput (Streaming)** | Peak events/sec | 100K events/sec (10M/day avg) |
| **Throughput (Batch)** | Daily volume | 10 TB/day |
| **Availability** | Ingestion API / connectors | 99.95% |
| **Durability** | Event persistence | 99.999999999% (S3 11 nines) |
| **Consistency** | CDC / critical streams | Exactly-once (end-to-end) |
| **Consistency** | Batch / best-effort streams | At-least-once + deduplication |
| **Scalability** | Horizontal scale-out | Linear to 1M events/sec, 100 TB/day |
| **Security** | Encryption | TLS 1.3 in transit, SSE-KMS at rest (per-tenant CMK option) |
| **Security** | Access control | OAuth2/OIDC, Lake Formation RBAC, column-level policies |
| **Governance** | Audit logging | All mutations, access, schema changes (7 years, immutable) |

### Out of Scope
- Building upstream source systems (databases, Kafka clusters, APIs)
- Downstream query execution (Athena, Redshift, Trino, Spark)
- ML feature engineering / model training
- Real-time dashboards / alerting on streaming data (separate platform)
- Cross-region active-active ingestion (DR only)

---

## 3. Capacity Estimation

### Source / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Streaming sources** | 500 connectors | 200 CDC, 200 Kafka, 100 Kinesis |
| **Batch sources** | 200 connectors | 100 S3 prefixes, 50 APIs, 50 file drops |
| **Peak streaming throughput** | 100,000 events/sec | Given |
| **Avg streaming throughput** | 10,000 events/sec | Diurnal pattern, 10× peak:avg |
| **Daily streaming volume** | 864M events | 10K avg × 86,400 sec |
| **Avg event size (streaming)** | 1 KB | JSON/Avro with 50 fields |
| **Daily streaming raw size** | 864 GB | 864M × 1 KB |
| **Daily batch volume** | 10 TB | Given |
| **Total daily ingest** | ~11 TB | 864 GB + 10 TB |
| **Iceberg tables** | 500+ | Growing 10%/month |
| **Partitions per table (avg)** | 1,000 | Daily partitions × 3 years retention |

### Read / Write Ratio
- **Write-heavy**: Ingestion is continuous write path; reads are metadata (catalog, schema) and operational (monitoring)
- **Write:Read ≈ 1000:1** on data path
- **Catalog reads**: High during query planning (Athena/Redshift/Trino hit Glue Catalog)

### Storage Estimation
| Tier | Retention | Daily Ingest | Compression (3× columnar) | Total Size |
|------|-----------|--------------|---------------------------|------------|
| **Hot (Recent, S3 Standard)** | 7 days | 11 TB | 3.7 TB/day | **26 TB** |
| **Warm (S3 Standard-IA)** | 90 days | 11 TB | 3.7 TB/day | **333 TB** |
| **Cold (S3 Glacier Instant Retrieval)** | 2 years | 11 TB | 3.7 TB/day | **2.7 PB** |
| **Archive (S3 Glacier Deep Archive)** | 7 years | 11 TB | 3.7 TB/day | **9.4 PB** |

**Notes:**
- Iceberg compression: ZSTD level 3 (3× typical for structured data)
- Partitioning reduces scan: time + tenant_id + source_type
- Compaction merges small files; target file size 128-256 MB

### Bandwidth Estimation
| Direction | Calculation | Value |
|-----------|-------------|-------|
| **Ingress (streaming)** | 100K events/sec × 1 KB | **100 MB/sec (800 Mbps)** |
| **Ingress (batch)** | 10 TB/day sustained | **115 MB/sec (920 Mbps)** |
| **Total ingress peak** | Streaming + batch overlap | **~215 MB/sec (1.7 Gbps)** |
| **Egress (compaction reads)** | 2× daily ingest (read + rewrite) | **230 MB/sec** |
| **Egress (catalog/query metadata)** | Negligible vs data | < 10 MB/sec |
| **Cross-AZ replication (S3)** | Managed by S3 (CRR if enabled) | Included in S3 cost |

### Key Observations
1. **Batch dominates volume** (10 TB vs 0.86 TB streaming) but streaming drives latency requirements
2. **S3 is the storage backbone** — 12+ PB at 7 years; lifecycle policies mandatory for cost
3. **Compaction is a major compute consumer** — reads/writes 2× daily ingest; schedule off-peak
4. **Schema registry & catalog are low-volume but latency-sensitive** — metadata operations must be fast
5. **Multi-tenancy requires isolation at every layer** — S3 prefixes, Kafka consumer groups, Flink slots, Glue databases

---

## 4. API Design

### API Endpoints

#### Source Management
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/sources` | Register a new source (CDC, Kafka, S3, API) |
| `GET` | `/v1/sources` | List sources (filter by tenant, type, status) |
| `GET` | `/v1/sources/{id}` | Get source configuration & status |
| `PUT` | `/v1/sources/{id}` | Update source config (credentials, schedule, transform) |
| `DELETE` | `/v1/sources/{id}` | Delete source (soft delete; data retained) |
| `POST` | `/v1/sources/{id}/start` | Start ingestion (resume from checkpoint) |
| `POST` | `/v1/sources/{id}/stop` | Stop ingestion gracefully |
| `POST` | `/v1/sources/{id}/backfill` | Trigger historical backfill (date range, snapshot) |

#### Schema Registry
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/schemas` | Register schema (Avro/Protobuf/JSON) |
| `GET` | `/v1/schemas/{subject}/versions/latest` | Get latest schema |
| `GET` | `/v1/schemas/{subject}/versions/{version}` | Get specific version |
| `POST` | `/v1/schemas/{subject}/compatibility` | Check compatibility (BACKWARD/FORWARD/FULL) |
| `PUT` | `/v1/schemas/{subject}/compatibility` | Set compatibility level |
| `GET` | `/v1/schemas/{subject}/evolution` | Get evolution history |

#### Table / Catalog Operations
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/tables` | List Iceberg tables (filter by tenant, database) |
| `GET` | `/v1/tables/{database}.{table}` | Get table metadata (schema, partitions, snapshots, location) |
| `POST` | `/v1/tables/{database}.{table}/compact` | Trigger manual compaction |
| `POST` | `/v1/tables/{database}.{table}/expire-snapshots` | Expire old snapshots (retention policy) |
| `POST` | `/v1/tables/{database}.{table}/remove-orphans` | Clean orphan files |
| `GET` | `/v1/tables/{database}.{table}/lineage` | Column-level lineage graph |

#### Data Quality & Monitoring
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/sources/{id}/metrics` | Ingestion metrics (lag, throughput, errors, data quality) |
| `GET` | `/v1/sources/{id}/dlq` | Dead letter queue records (paginated) |
| `POST` | `/v1/sources/{id}/dlq/replay` | Replay DLQ records after fix |
| `GET` | `/v1/tenants/{id}/usage` | Storage, compute, API quota usage |

#### Tenant / Admin
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/tenants` | Create tenant |
| `PUT` | `/v1/tenants/{id}/quotas` | Set storage/compute/API quotas |
| `GET` | `/v1/tenants/{id}/audit` | Audit log (schema changes, access, config) |

### Request / Response Examples

**Register CDC Source (MySQL → Iceberg)**
```http
POST /v1/sources
Authorization: Bearer <token>
Content-Type: application/json
X-Tenant-ID: tenant_acme

{
  "name": "mysql-orders-cdc",
  "type": "cdc",
  "tenant_id": "tenant_acme",
  "config": {
    "connector": "debezium-mysql",
    "database": {
      "host": "prod-mysql.cluster-xyz.us-east-1.rds.amazonaws.com",
      "port": 3306,
      "name": "orders_db",
      "user": "cdc_user",
      "password_secret": "arn:aws:secretsmanager:us-east-1:123456789:secret:mysql-cdc-password"
    },
    "tables": [
      "orders",
      "order_items",
      "customers"
    ],
    "snapshot_mode": "initial",
    "slot_name": "debezium_orders"
  },
  "target": {
    "catalog": "glue",
    "database": "acme_raw",
    "table_prefix": "mysql_",
    "partition_strategy": "time_day",
    "iceberg_properties": {
      "write.target-file-size-bytes": "134217728",
      "write.delete.target-file-size-bytes": "134217728"
    }
  },
  "transforms": [
    { "type": "mask_pii", "columns": ["email", "phone", "ssn"] },
    { "type": "add_column", "name": "ingestion_time", "expression": "current_timestamp()" },
    { "type": "add_column", "name": "source_system", "expression": "'mysql-orders'" }
  ],
  "schedule": "continuous",
  "monitoring": {
    "lag_alert_threshold_sec": 300,
    "data_quality_checks": true
  }
}
```

**Response (201 Created)**
```json
{
  "source_id": "src_abc123",
  "status": "starting",
  "created_at": "2026-01-15T10:30:00Z",
  "checkpoint_location": "s3://acme-data-lake/checkpoints/src_abc123/"
}
```

**Register Kafka Stream Source**
```http
POST /v1/sources
Authorization: Bearer <token>
Content-Type: application/json
X-Tenant-ID: tenant_acme

{
  "name": "kafka-clickstream",
  "type": "kafka",
  "tenant_id": "tenant_acme",
  "config": {
    "bootstrap_servers": "b-1.cluster.xyz.us-east-1.amazonaws.com:9092,b-2...",
    "topics": ["clicks", "impressions", "pageviews"],
    "consumer_group": "datalake-ingestion-clickstream",
    "security_protocol": "SASL_SSL",
    "sasl_mechanism": "AWS_MSK_IAM",
    "schema_registry": "glue",
    "subject_name_strategy": "topic-name"
  },
  "target": {
    "catalog": "glue",
    "database": "acme_events",
    "table_mapping": {
      "clicks": "clicks_raw",
      "impressions": "impressions_raw",
      "pageviews": "pageviews_raw"
    },
    "partition_strategy": "time_hour,tenant_id",
    "exactly_once": true
  },
  "transforms": [
    { "type": "flatten", "field": "event_data" },
    { "type": "cast", "column": "timestamp", "to": "timestamp_ntz" },
    { "type": "derive", "name": "event_date", "expression": "date(timestamp)" }
  ]
}
```

**Schema Registration (Avro)**
```http
POST /v1/schemas
Authorization: Bearer <token>
Content-Type: application/json

{
  "subject": "acme_orders-value",
  "schema_type": "AVRO",
  "schema": {
    "type": "record",
    "name": "Order",
    "namespace": "com.acme.orders",
    "fields": [
      {"name": "order_id", "type": "string"},
      {"name": "customer_id", "type": "string"},
      {"name": "amount_usd", "type": "double"},
      {"name": "currency", "type": {"type": "string", "avro.java.string": "String"}},
      {"name": "items", "type": {"type": "array", "items": "OrderItem"}},
      {"name": "created_at", "type": {"type": "long", "logicalType": "timestamp-millis"}},
      {"name": "updated_at", "type": ["null", {"type": "long", "logicalType": "timestamp-millis"}], "default": null}
    ]
  },
  "compatibility": "BACKWARD",
  "metadata": {
    "owner": "orders-team",
    "description": "Order events from MySQL CDC",
    "pii_fields": ["customer_id"]
  }
}
```

**Query Table Metadata**
```http
GET /v1/tables/acme_raw.mysql_orders?include=snapshots,partitions,stats
Authorization: Bearer <token>
X-Tenant-ID: tenant_acme
```

**Response**
```json
{
  "table": "acme_raw.mysql_orders",
  "format": "iceberg",
  "location": "s3://acme-data-lake/acme_raw/mysql_orders/",
  "schema": {
    "fields": [
      {"id": 1, "name": "order_id", "type": "string", "required": true},
      {"id": 2, "name": "customer_id", "type": "string", "required": true},
      {"id": 3, "name": "amount_usd", "type": "double", "required": false},
      {"id": 4, "name": "currency", "type": "string", "required": false},
      {"id": 5, "name": "items", "type": "array<OrderItem>", "required": false},
      {"id": 6, "name": "created_at", "type": "timestamp", "required": true},
      {"id": 7, "name": "updated_at", "type": "timestamp", "required": false},
      {"id": 8, "name": "ingestion_time", "type": "timestamp", "required": true},
      {"id": 9, "name": "source_system", "type": "string", "required": true}
    ],
    "partition_spec": [
      {"source_id": 1000, "field_id": 6, "transform": "day", "name": "created_at_day"}
    ],
    "sort_order": [
      {"source_id": 1, "direction": "asc", "null_order": "nulls_first"}
    ]
  },
  "snapshots": [
    {"snapshot_id": 1234567890, "timestamp": "2026-01-15T10:29:00Z", "operation": "append", "summary": {"added-files-count": "42", "added-records": "1250000"}}
  ],
  "partitions": 1095,
  "stats": {
    "total_files": 4380,
    "total_size_bytes": 524288000000,
    "total_records": 1250000000
  }
}
```

### Authentication / Authorization
- **Authentication**: OAuth2/OIDC (Okta, Auth0, Azure AD, Cognito) → JWT (RS256, 15 min expiry)
- **Service-to-Service**: mTLS (SPIFFE/SPIRE) or API Keys (HMAC-SHA256, rotated 90 days)
- **Authorization (RBAC)**:
  | Role | Permissions |
  |------|-------------|
  | `tenant_admin` | Full tenant access: sources, schemas, tables, quotas, audit |
  | `data_engineer` | Create/update sources, schemas, transforms; trigger backfill/compaction |
  | `data_consumer` | Read-only: table metadata, lineage, catalog; no ingestion control |
  | `platform_admin` | Cross-tenant: capacity, global policies, schema registry admin |
  | `security_auditor` | Read audit logs, PII reports, access policies |
- **Enforcement**: API Gateway (OPA/Rego policies) + Lake Formation (column-level) + IAM (S3/Glue)

### Pagination / Filtering
- **Cursor-based pagination** for large lists: `next_cursor` in response
- **Filtering**: `?tenant_id=X&type=cdc&status=running&created_after=2026-01-01`
- **Sorting**: `?sort=-created_at` (default), `?sort=name`

### Idempotency
- **Source registration**: Client-provided `Idempotency-Key` (UUID) deduplicated within 24h
- **Backfill/Replay**: Idempotent by design (Iceberg snapshot isolation + deterministic transforms)
- **Schema registration**: Subject + schema hash = natural idempotency key

### Error Handling
| HTTP Code | Scenario | Retryable |
|-----------|----------|-----------|
| `400` | Invalid config, schema validation failure, incompatible schema | No |
| `401` | Invalid/expired token | No (refresh token) |
| `403` | Insufficient permissions, quota exceeded, cross-tenant access | No |
| `404` | Source/table/schema not found | No |
| `409` | Conflict (source name exists, schema version exists) | No |
| `422` | Schema compatibility check failed | No |
| `429` | Rate limited (per-tenant quota) | Yes (exponential backoff) |
| `500` | Internal error | Yes |
| `503` | Service overloaded / maintenance | Yes |
| `504` | Operation timeout (backfill, compaction) | Yes (poll status endpoint) |

---

## 5. Data Model & Database Design

### Core Entities

```mermaid
erDiagram
    TENANT ||--o{ SOURCE : owns
    TENANT ||--o{ SCHEMA_SUBJECT : owns
    TENANT ||--o{ ICEBERG_TABLE : owns
    TENANT ||--o{ QUOTA : has
    SOURCE ||--|| SOURCE_CONFIG : has
    SOURCE ||--o{ TRANSFORM : applies
    SOURCE ||--o{ CHECKPOINT : tracks
    SOURCE ||--o{ DLQ_RECORD : produces
    SCHEMA_SUBJECT ||--o{ SCHEMA_VERSION : has
    SCHEMA_VERSION ||--o{ COMPATIBILITY_CHECK : validates
    ICEBERG_TABLE ||--o{ PARTITION : partitioned_by
    ICEBERG_TABLE ||--o{ SNAPSHOT : versioned_by
    ICEBERG_TABLE ||--o{ LINEAGE_EDGE : has_lineage
    CATALOG_ENTRY }|--|| ICEBERG_TABLE : registers
```

### Entity Definitions

| Entity | Description | Key Fields |
|--------|-------------|------------|
| **Tenant** | Multi-tenant isolation boundary | `tenant_id` (UUID), `name`, `tier`, `created_at`, `status` |
| **Source** | Ingestion pipeline definition | `source_id` (UUID), `tenant_id`, `name`, `type` (cdc/kafka/kinesis/s3/api), `status`, `config_json`, `target_json`, `transforms_json`, `schedule`, `created_at`, `updated_at` |
| **SourceConfig** | Type-specific configuration | `source_id`, `connector_type`, `connection_json`, `credentials_secret_arn`, `tables_or_topics`, `consumer_group`, `snapshot_mode` |
| **Transform** | Data transformation step | `transform_id`, `source_id`, `order`, `type` (mask_pii/flatten/cast/derive/filter/enrich), `config_json` |
| **Checkpoint** | Ingestion progress tracker | `checkpoint_id`, `source_id`, `partition`, `offset`/`lsn`/`file_position`, `timestamp`, `status` |
| **DLQRecord** | Failed record for replay | `dlq_id`, `source_id`, `partition`, `offset`, `payload`, `error`, `attempts`, `created_at`, `resolved_at` |
| **SchemaSubject** | Logical schema name (e.g., `acme_orders-value`) | `subject_id`, `tenant_id`, `subject`, `schema_type` (AVRO/PROTOBUF/JSON), `compatibility` (BACKWARD/FORWARD/FULL/NONE), `owner` |
| **SchemaVersion** | Immutable schema version | `version_id`, `subject_id`, `version`, `schema_hash`, `schema_json`, `created_at`, `created_by` |
| **IcebergTable** | Target table in data lake | `table_id`, `tenant_id`, `catalog` (glue/hive), `database`, `table_name`, `location` (s3://...), `format_version` (v1/v2), `partition_spec_id`, `sort_order_id`, `properties_json` |
| **Partition** | Iceberg partition metadata | `partition_id`, `table_id`, `spec_id`, `partition_data` (JSON), `file_count`, `record_count`, `size_bytes`, `min/max_values` |
| **Snapshot** | Iceberg snapshot metadata | `snapshot_id`, `table_id`, `parent_snapshot_id`, `sequence_number`, `timestamp_ms`, `operation` (append/replace/overwrite/delete), `summary_json`, `manifest_list_location` |
| **LineageEdge** | Column-level lineage | `edge_id`, `source_table`, `source_column`, `target_table`, `target_column`, `transform_type`, `transform_logic` |
| **Quota** | Per-tenant resource limits | `quota_id`, `tenant_id`, `storage_tb`, `compute_slots`, `api_qps`, `ingress_mbps` |

### Database Selection & Justification

| Data Type | Technology | Rationale |
|-----------|------------|-----------|
| **Metadata (Sources, Schemas, Tables, Tenants, Quotas, Lineage, Audit)** | **Aurora PostgreSQL** | ACID transactions for multi-entity operations (e.g., source + checkpoint + DLQ); JSONB for flexible config; low write volume (< 1K QPS); mature, SQL, rich indexing |
| **Schema Registry** | **AWS Glue Schema Registry** | Native Avro/Protobuf/JSON support; compatibility checks (BACKWARD/FORWARD/FULL); integrated with Lake Formation; free tier; serverless |
| **Checkpoints / Offsets (High-volume, append-only)** | **DynamoDB** | Single-digit ms latency; infinite scale; TTL for old checkpoints; partition by `source_id` |
| **DLQ Storage** | **S3 (Parquet) + DynamoDB Index** | Cheap bulk storage; Parquet for analytics; DynamoDB for fast lookup by `source_id` + `partition` + `offset` |
| **Iceberg Metadata (Manifests, Snapshots, Stats)** | **S3 (Iceberg native)** | Iceberg manages its own metadata in object storage; no separate metastore needed for data |
| **Catalog (Table Discovery)** | **AWS Glue Data Catalog** | Native Iceberg support (since 2023); integrates with Athena, Redshift, EMR, Lake Formation; serverless |
| **Metrics / Time-series** | **Prometheus / CloudWatch / Timestream** | High-cardinality labels (tenant, source, partition); long retention for capacity planning |
| **Audit Logs** | **S3 (Iceberg) + CloudTrail** | Immutable (WORM via S3 Object Lock); 7-year retention; queryable via Athena |

### Schema Design (Aurora PostgreSQL)

```sql
-- Tenants
CREATE TABLE tenants (
    tenant_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL UNIQUE,
    tier            VARCHAR(50) NOT NULL DEFAULT 'standard', -- standard, premium, enterprise
    status          VARCHAR(50) NOT NULL DEFAULT 'active',   -- active, suspended, deleted
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Sources
CREATE TABLE sources (
    source_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id),
    name            VARCHAR(255) NOT NULL,
    type            VARCHAR(50) NOT NULL, -- cdc, kafka, kinesis, s3, api
    status          VARCHAR(50) NOT NULL DEFAULT 'created', -- created, starting, running, stopping, stopped, error, deleting
    config_json     JSONB NOT NULL,       -- connector-specific config
    target_json     JSONB NOT NULL,       -- catalog, database, table mapping, partition strategy
    transforms_json JSONB NOT NULL DEFAULT '[]',
    schedule        VARCHAR(100) NOT NULL DEFAULT 'continuous', -- continuous, cron expression
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ,
    UNIQUE (tenant_id, name)
);

CREATE INDEX idx_sources_tenant_status ON sources(tenant_id, status);
CREATE INDEX idx_sources_type ON sources(type);

-- Transforms (extracted for queryability)
CREATE TABLE transforms (
    transform_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_id       UUID NOT NULL REFERENCES sources(source_id) ON DELETE CASCADE,
    order_idx       INT NOT NULL,
    type            VARCHAR(50) NOT NULL, -- mask_pii, flatten, cast, derive, filter, enrich, rename
    config_json     JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Checkpoints (high volume → DynamoDB in prod; PG for metadata)
CREATE TABLE checkpoints (
    checkpoint_id   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_id       UUID NOT NULL REFERENCES sources(source_id) ON DELETE CASCADE,
    partition_key   VARCHAR(500) NOT NULL, -- e.g., "mysql.orders", "clicks-0", "s3://bucket/prefix/2026/01/15/"
    offset_value    VARCHAR(500) NOT NULL, -- LSN, Kafka offset, file byte position, API cursor
    metadata_json   JSONB,                 -- additional context (schema version, etc.)
    status          VARCHAR(50) NOT NULL DEFAULT 'committed', -- committed, pending
    committed_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (source_id, partition_key)
);

CREATE INDEX idx_checkpoints_source ON checkpoints(source_id);

-- Dead Letter Queue
CREATE TABLE dlq_records (
    dlq_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_id       UUID NOT NULL REFERENCES sources(source_id) ON DELETE CASCADE,
    partition_key   VARCHAR(500) NOT NULL,
    offset_value    VARCHAR(500) NOT NULL,
    payload         BYTEA NOT NULL,        -- original record (Avro/JSON bytes)
    error_message   TEXT NOT NULL,
    error_type      VARCHAR(100) NOT NULL, -- schema_validation, transform_failure, sink_failure, pii_violation
    attempts        INT NOT NULL DEFAULT 0,
    max_attempts    INT NOT NULL DEFAULT 5,
    status          VARCHAR(50) NOT NULL DEFAULT 'pending', -- pending, replaying, resolved, dead
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    resolved_at     TIMESTAMPTZ,
    resolved_by     UUID
);

CREATE INDEX idx_dlq_source_status ON dlq_records(source_id, status);
CREATE INDEX idx_dlq_created ON dlq_records(created_at);

-- Schema Registry (metadata; actual schemas in Glue)
CREATE TABLE schema_subjects (
    subject_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id),
    subject         VARCHAR(500) NOT NULL, -- e.g., "acme_orders-value"
    schema_type     VARCHAR(20) NOT NULL,  -- AVRO, PROTOBUF, JSON
    compatibility   VARCHAR(20) NOT NULL DEFAULT 'BACKWARD', -- BACKWARD, FORWARD, FULL, NONE
    owner           VARCHAR(255),
    description     TEXT,
    pii_fields      TEXT[],                -- field names tagged as PII
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, subject)
);

CREATE TABLE schema_versions (
    version_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subject_id      UUID NOT NULL REFERENCES schema_subjects(subject_id) ON DELETE CASCADE,
    version         INT NOT NULL,
    schema_hash     CHAR(64) NOT NULL,     -- SHA-256 of canonical schema
    schema_json     JSONB NOT NULL,        -- full schema definition
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by      UUID NOT NULL,
    UNIQUE (subject_id, version)
);

-- Iceberg Tables (metadata; actual data in S3)
CREATE TABLE iceberg_tables (
    table_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id),
    catalog         VARCHAR(50) NOT NULL DEFAULT 'glue', -- glue, hive
    database_name   VARCHAR(255) NOT NULL,
    table_name      VARCHAR(255) NOT NULL,
    location        VARCHAR(1000) NOT NULL, -- s3://bucket/prefix/database/table/
    format_version  INT NOT NULL DEFAULT 2, -- 1 or 2
    partition_spec_id INT NOT NULL DEFAULT 0,
    sort_order_id   INT NOT NULL DEFAULT 0,
    properties_json JSONB NOT NULL DEFAULT '{}', -- Iceberg table properties
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (catalog, database_name, table_name)
);

CREATE INDEX idx_iceberg_tenant ON iceberg_tables(tenant_id);
CREATE INDEX idx_iceberg_location ON iceberg_tables(location);

-- Partitions (metadata sync from Iceberg)
CREATE TABLE iceberg_partitions (
    partition_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    table_id        UUID NOT NULL REFERENCES iceberg_tables(table_id) ON DELETE CASCADE,
    spec_id         INT NOT NULL,
    partition_data  JSONB NOT NULL, -- e.g., {"created_at_day": "2026-01-15", "tenant_id": "acme"}
    file_count      BIGINT NOT NULL DEFAULT 0,
    record_count    BIGINT NOT NULL DEFAULT 0,
    size_bytes      BIGINT NOT NULL DEFAULT 0,
    min_values      JSONB,          -- per-column min for pruning
    max_values      JSONB,          -- per-column max for pruning
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (table_id, spec_id, partition_data)
);

-- Snapshots (metadata sync from Iceberg)
CREATE TABLE iceberg_snapshots (
    snapshot_id     BIGINT PRIMARY KEY, -- Iceberg snapshot ID (long)
    table_id        UUID NOT NULL REFERENCES iceberg_tables(table_id) ON DELETE CASCADE,
    parent_snapshot_id BIGINT,
    sequence_number BIGINT NOT NULL,
    timestamp_ms    BIGINT NOT NULL,
    operation       VARCHAR(50) NOT NULL, -- append, replace, overwrite, delete
    summary_json    JSONB NOT NULL,       -- Iceberg summary (added-files-count, etc.)
    manifest_list   VARCHAR(1000) NOT NULL, -- S3 location of manifest list
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_snapshots_table_time ON iceberg_snapshots(table_id, timestamp_ms DESC);

-- Column-level Lineage
CREATE TABLE lineage_edges (
    edge_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_table    VARCHAR(500) NOT NULL, -- catalog.database.table
    source_column   VARCHAR(255) NOT NULL,
    target_table    VARCHAR(500) NOT NULL,
    target_column   VARCHAR(255) NOT NULL,
    transform_type  VARCHAR(50) NOT NULL, -- direct, cast, derive, mask, flatten, enrich
    transform_logic TEXT,                 -- SQL expression or description
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (source_table, source_column, target_table, target_column)
);

CREATE INDEX idx_lineage_source ON lineage_edges(source_table, source_column);
CREATE INDEX idx_lineage_target ON lineage_edges(target_table, target_column);

-- Quotas
CREATE TABLE quotas (
    quota_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id) ON DELETE CASCADE,
    storage_tb      NUMERIC(10,2) NOT NULL DEFAULT 10,
    compute_slots   INT NOT NULL DEFAULT 100,   -- Flink parallelism slots
    api_qps         INT NOT NULL DEFAULT 1000,
    ingress_mbps    INT NOT NULL DEFAULT 100,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id)
);

-- Audit Log (append-only)
CREATE TABLE audit_log (
    audit_id        BIGSERIAL PRIMARY KEY,
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id),
    actor_id        UUID NOT NULL, -- user or service
    actor_type      VARCHAR(50) NOT NULL, -- user, service, system
    action          VARCHAR(100) NOT NULL, -- create_source, update_schema, delete_table, grant_access, etc.
    resource_type   VARCHAR(50) NOT NULL, -- source, schema, table, tenant, quota
    resource_id     VARCHAR(500) NOT NULL,
    before_json     JSONB,
    after_json      JSONB,
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_tenant_time ON audit_log(tenant_id, created_at DESC);
CREATE INDEX idx_audit_resource ON audit_log(resource_type, resource_id);
```

### Iceberg Table Design (Target)

#### Partitioning Strategy
| Source Type | Partition Spec | Rationale |
|-------------|----------------|-----------|
| **CDC (RDBMS)** | `day(created_at)`, `bucket(tenant_id, 10)` | Time-range queries + tenant isolation; hidden partitioning |
| **Kafka/Kinesis Events** | `hour(event_time)`, `bucket(source_topic, 10)` | Hourly granularity for high-volume streams; topic-based bucketing |
| **S3 Batch Files** | `day(ingestion_date)`, `truncate(source_file, 4)` | Daily partitions; source file prefix for traceability |
| **API Sources** | `day(request_date)`, `bucket(endpoint, 10)` | Daily; endpoint-based bucketing |

**Iceberg Hidden Partitioning**: Transforms (day, hour, bucket, truncate) are applied automatically; queries need not know partition columns.

#### Sort Order
```json
{
  "sort-order": [
    {"source-id": 1, "direction": "asc", "null-order": "nulls-first"},  -- tenant_id
    {"source-id": 2, "direction": "asc", "null-order": "nulls-first"},  -- event_time / created_at
    {"source-id": 3, "direction": "asc", "null-order": "nulls-first"}   -- source_system / topic
  ]
}
```
Enables predicate pushdown and min/max pruning on tenant + time.

#### Table Properties
```json
{
  "write.target-file-size-bytes": "134217728",           // 128 MB target
  "write.delete.target-file-size-bytes": "134217728",
  "write.metadata.compression-codec": "zstd",
  "write.parquet.compression-codec": "zstd",
  "write.parquet.row-group-size-bytes": "134217728",
  "write.parquet.page-size-bytes": "1048576",
  "write.parquet.dict-size-bytes": "1048576",
  "commit.manifest.target-size-bytes": "8388608",        // 8 MB manifest
  "commit.manifest.min-merges-to-force": "10",
  "gc.enabled": "true",
  "gc.interval-seconds": "3600",
  "gc.max-snapshot-age-ms": "604800000",                 // 7 days
  "gc.max-snapshot-count": "100"
}
```

### Indexing Strategy
| Index | Columns | Purpose |
|-------|---------|---------|
| **PG: sources** | `(tenant_id, status)` | List running sources per tenant |
| **PG: checkpoints** | `(source_id)` | Fast checkpoint lookup by source |
| **PG: dlq_records** | `(source_id, status)` | DLQ dashboard queries |
| **PG: schema_versions** | `(subject_id, version)` | Schema lookup |
| **PG: iceberg_tables** | `(tenant_id)`, `(location)` | Tenant tables; location-based discovery |
| **PG: iceberg_partitions** | `(table_id, spec_id, partition_data)` | Partition pruning metadata |
| **PG: iceberg_snapshots** | `(table_id, timestamp_ms DESC)` | Time travel, snapshot expiration |
| **PG: lineage_edges** | `(source_table, source_column)`, `(target_table, target_column)` | Bidirectional lineage traversal |
| **DynamoDB: checkpoints** | PK: `source_id`, SK: `partition_key` | High-throughput checkpoint writes |
| **DynamoDB: dlq_index** | PK: `source_id`, SK: `partition_key#offset` | Fast DLQ record retrieval |
| **Glue Catalog** | Database + Table name | Query engine discovery (Athena/Redshift/Trino) |

### Partitioning / Sharding
| Layer | Strategy | Details |
|-------|----------|---------|
| **Aurora PG** | Single writer, read replicas | Metadata volume low; no sharding needed |
| **DynamoDB (Checkpoints/DLQ)** | Partition by `source_id` | Even distribution; 1000s of sources |
| **Kafka (CDC/Streams)** | Partition by `tenant_id + table/topic` | Ordering per tenant+entity; 1000 partitions |
| **Flink (Processing)** | KeyBy `tenant_id + source_id` | Matches Kafka; local state per key |
| **S3 (Iceberg Data)** | Prefix: `s3://bucket/{tenant_id}/{database}/{table}/` | Tenant isolation; partition pruning via Iceberg |
| **Glue Catalog** | Database per tenant (`{tenant_id}_raw`, `{tenant_id}_curated`) | Logical isolation; Lake Formation permissions per database |

### Data Lifecycle
| Data Type | Retention | Transition | Cleanup |
|-----------|-----------|------------|---------|
| **Iceberg Snapshots** | 7 days / 100 snapshots | Iceberg GC (automatic) | Expire snapshots → delete manifests → orphan file removal |
| **Iceberg Data Files** | Per table policy (default 7 years) | S3 Lifecycle: Standard → IA (30d) → Glacier IR (90d) → Deep Archive (365d) | Compaction merges small files; orphan cleanup removes unreferenced |
| **Checkpoints** | 30 days | DynamoDB TTL | Auto-expire |
| **DLQ Records** | 90 days | S3 Lifecycle | Auto-expire; resolved records deleted immediately |
| **Schema Versions** | Forever (immutable) | — | Never deleted; compatibility ensures readability |
| **Audit Logs** | 7 years | S3 Object Lock (WORM) | Immutable; compliance |
| **Metrics** | 13 months | Prometheus/CloudWatch retention | Downsample after 30 days |

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph Sources["Data Sources"]
        CDC_SRC[RDBMS\nMySQL/PG/SQL Server/Oracle]
        KAFKA_SRC[Kafka / MSK\nEvent Streams]
        KINESIS_SRC[Kinesis Data Streams]
        S3_SRC[S3 / GCS\nFiles: CSV, Parquet, JSON, Avro]
        API_SRC[REST APIs\nPaginated, Authenticated]
    end

    subgraph Ingestion["Ingestion Layer"]
        CDC_CONN[Debezium Connectors\nCDC Source Connectors]
        KAFKA_CONN[Kafka Connect / Flink\nKafka/Kinesis Source]
        FILE_CONN[File Listener / S3 Event\nBatch Source Connectors]
        API_CONN[API Poller / Webhook\nAPI Source Connectors]
        GATEWAY[API Gateway\nAuth, Rate Limit, Validation]
    end

    subgraph Processing["Stream Processing Layer"]
        FLINK[Apache Flink Cluster\nEvent-time, Watermarks, Exactly-once]
        STATE[(RocksDB State Backend\nKeyed State, Timers)]
        SCHEMA_REG[Schema Registry\nAvro/Protobuf, Compatibility]
        TRANSFORMS[Transform Engine\nFilter, Map, Enrich, Mask, Derive]
        PARTITIONER[Partition Router\nTime + Key-based]
    end

    subgraph Storage["Data Lake Storage"]
        ICEBERG[(Apache Iceberg on S3\nACID, Time Travel, Schema Evolution)]
        CATALOG[(AWS Glue Catalog /\nHive Metastore)]
    end

    subgraph Governance["Governance & Metadata"]
        LAKE_FORM[AWS Lake Formation\nColumn-level Access, PII Policies]
        LINEAGE[Lineage Tracker\nColumn-level Graph]
        QUALITY[Data Quality\nNull %, Cardinality, Freshness]
        AUDIT[Audit Log\nImmutable, 7-year]
    end

    subgraph Operations["Operations & Control Plane"]
        ORCHESTRATOR[Orchestrator\nSource Lifecycle, Scheduling]
        METRICS[Metrics & Alerting\nLag, Throughput, Errors, Quality]
        COMPACTION[Compaction Service\nSmall File Merge, Snapshot Expiry]
        DLQ_MGR[DLQ Manager\nReplay, Alert, Resolution]
    end

    subgraph Consumers["Downstream Consumers"]
        ATHENA[Athena / Trino\nAd-hoc SQL]
        REDSHIFT[Redshift Spectrum\nBI / Dashboards]
        SPARK[Spark / EMR\nML Feature Engineering]
        CUSTOM[Custom Apps\nIceberg SDK]
    end

    Sources --> Ingestion
    Ingestion --> Processing
    Processing --> Storage
    Storage --> Catalog
    Catalog --> Consumers
    Processing --> Governance
    Governance --> Storage
    Operations --> Ingestion
    Operations --> Processing
    Operations --> Storage
    Processing --> SCHEMA_REG
    FLINK --> STATE

    style ICEBERG fill:#e8f5e9,stroke:#2e7d32
    style FLINK fill:#fce4ec,stroke:#c2185b
    style CATALOG fill:#e3f2fd,stroke:#1565c0
    style LAKE_FORM fill:#fff3e0,stroke:#ef6c00
```

### AWS-Specific Architecture Diagram

```mermaid
graph TB
    subgraph Sources["Data Sources"]
        RDS[RDS / Aurora\nMySQL, PostgreSQL, SQL Server]
        DOCUMENTDB[DocumentDB\nMongoDB-compatible]
        MSK[Amazon MSK\nKafka Clusters]
        KINESIS_SRC[Kinesis Data Streams]
        S3_SRC[S3\nFiles: CSV, Parquet, JSON, Avro, ORC]
        API_GW_SRC[API Gateway / ALB\nREST APIs]
        EC2_SRC[EC2 / On-prem\nDatabases via DMS/VPN]
    end

    subgraph Edge["Edge & Ingestion"]
        CF[CloudFront\nTLS, WAF]
        ALB[Application Load Balancer\nCross-AZ]
        APIGW[API Gateway REST/HTTP\nAuth, Rate Limit, Schema Validation]
        DMS[AWS DMS\nCDC Replication Tasks]
        KINESIS_AGENT[Kinesis Agent / Firehose\nLog/File Ingestion]
    end

    subgraph Connectors["Source Connectors (Managed)"]
        DEBEZIUM[Debezium on ECS Fargate /\nMSK Connect\nMySQL, PG, SQL Server, Oracle, MongoDB]
        KAFKA_CONNECT[Kafka Connect on MSK Connect /\nECS Fargate\nKinesis, HTTP, S3, JDBC Sources]
        FLINK_SOURCES[Flink SQL / DataStream\nKinesis, Kafka, Pulsar Sources]
        BATCH_SOURCES[Lambda / Step Functions\nS3 Event → Flink Batch / Spark Batch]
    end

    subgraph Processing["Stream Processing (Flink on EMR Serverless / EKS)"]
        EMR_FLINK[EMR Serverless / EKS\nFlink 1.18+\nEvent-time, Watermarks, Checkpoints]
        FLINK_STATE[(EBS gp3 / Instance Store\nRocksDB State Backend)]
        GLUE_REGISTRY[Glue Schema Registry\nAvro/Protobuf/JSON, Compatibility]
        ENRICHMENT[Lambda / DynamoDB\nDimension Lookups\nReference Data Joins]
    end

    subgraph Storage["Data Lake (S3 + Iceberg)"]
        S3_LAKE[S3\nIceberg Tables\nPartitioned, ZSTD Compressed]
        S3_CHECKPOINTS[S3\nFlink Checkpoints /\nSavepoints]
        S3_DLQ[S3\nDLQ Parquet Files]
    end

    subgraph Catalog["Catalog & Governance"]
        GLUE_CATALOG[Glue Data Catalog\nIceberg Tables, Partitions, Schema]
        LAKE_FORMATION[Lake Formation\nColumn-level Permissions, PII Tags]
        GLUE_CRAWLERS[Glue Crawlers /\nIceberg Catalog Sync\nAuto-register partitions]
    end

    subgraph Query["Query Engines (Consumers)"]
        ATHENA[Athena\nServerless SQL, Iceberg Native]
        REDSHIFT[Redshift Spectrum /\nRedshift Serverless\nIceberg Support]
        EMR_SPARK[EMR Serverless / EKS\nSpark 3.4+ Iceberg]
        TRINO[Trino on EKS\nFederated Iceberg]
    end

    subgraph Operations["Operations & Control Plane"]
        STEP_FN[Step Functions\nOrchestration: Backfill, Compaction, Schema Migration]
        LAMBDA_OPS[Lambda\nScheduler, Health Checks, Alerts]
        CW[CloudWatch\nMetrics, Logs, Alarms]
        XRAY[X-Ray\nDistributed Tracing]
        GRAFANA[Grafana / AMP\nDashboards, Alerting]
        EVENTBRIDGE[EventBridge\nEvent-driven Automation]
    end

    subgraph Security["Security & Compliance"]
        IAM[IAM Roles / Policies\nLeast Privilege]
        KMS[KMS\nPer-tenant CMK Option]
        SECRETS[Secrets Manager\nDB Credentials, API Keys]
        TRAIL[CloudTrail\nAudit Logging]
        VPC[VPC Endpoints\nNo Internet Egress]
    end

    Sources --> Edge
    Edge --> Connectors
    Connectors --> Processing
    Processing --> Storage
    Storage --> Catalog
    Catalog --> Query
    Processing --> GLUE_REGISTRY
    Processing --> ENRICHMENT
    EMR_FLINK --> FLINK_STATE
    EMR_FLINK --> S3_CHECKPOINTS
    EMR_FLINK --> S3_DLQ
    GLUE_CRAWLERS --> GLUE_CATALOG
    LAKE_FORMATION --> GLUE_CATALOG
    Operations --> Connectors
    Operations --> Processing
    Operations --> Storage
    Operations --> Catalog
    Security --> All

    style S3_LAKE fill:#e8f5e9,stroke:#2e7d32
    style EMR_FLINK fill:#fce4ec,stroke:#c2185b
    style GLUE_CATALOG fill:#e3f2fd,stroke:#1565c0
    style LAKE_FORMATION fill:#fff3e0,stroke:#ef6c00
    style GLUE_REGISTRY fill:#f3e5f5,stroke:#7b1fa2
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | Auth (JWT/OIDC), rate limiting, request validation, routing | Kong / AWS API Gateway / Envoy |
| **Debezium (MSK Connect / ECS)** | CDC from RDBMS: snapshot + binlog streaming; exactly-once via Kafka transactions | Debezium on MSK Connect / ECS Fargate |
| **Kafka Connect / Flink Sources** | Kafka/Kinesis/S3/API ingestion; schema-aware deserialization | Kafka Connect (MSK Connect), Flink SQL/DataStream |
| **Flink Cluster** | Event-time processing, watermarks, windowing, transforms, enrichment, exactly-once sinks | Apache Flink on EMR Serverless / EKS |
| **RocksDB State Backend** | Keyed operator state (windows, sessions, lookups); incremental checkpoints to S3 | Embedded in Flink TaskManagers |
| **Glue Schema Registry** | Schema storage, versioning, compatibility checks (BACKWARD/FORWARD/FULL) | AWS Glue Schema Registry |
| **Transform Engine** | Filter, map, flatten, cast, derive, mask PII, enrich (lookup joins) | Flink SQL UDFs / DataStream ProcessFunctions |
| **Partition Router** | Time-based (day/hour) + key-based (tenant_id, source) partitioning for Iceberg | Flink Iceberg Sink partition spec |
| **Iceberg Sink (Flink)** | ACID writes to Iceberg tables; commit via Flink checkpoint + Iceberg commit | Flink Iceberg Sink (v1.18+) |
| **S3 (Iceberg Data)** | Object storage for data files, manifests, snapshots; lifecycle policies | S3 Standard → IA → Glacier IR → Deep Archive |
| **Glue Data Catalog** | Table metadata, partitions, schema; query engine discovery | AWS Glue Data Catalog (Iceberg native) |
| **Lake Formation** | Column-level access control, PII tagging, row-level filters | AWS Lake Formation |
| **Glue Crawlers / Iceberg Sync** | Auto-register new partitions, sync Iceberg metadata to Glue | Glue Crawlers + custom Iceberg Catalog Sync Lambda |
| **Compaction Service** | Rewrite small files (target 128 MB), expire snapshots, remove orphans | Flink Batch / Spark Structured Streaming / Iceberg Actions |
| **DLQ Manager** | Capture failed records, store in S3 Parquet, provide replay API | Flink side output → S3 → Lambda replay |
| **Orchestrator** | Source lifecycle (start/stop), scheduling, backfill coordination | Step Functions + Lambda |
| **Metrics & Alerting** | Ingestion lag, throughput, error rates, data quality, freshness | CloudWatch / Prometheus / Grafana / X-Ray |

### Communication Patterns

| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| Source → Connector | Async, pull (CDC) / push (Kinesis) | Kafka Protocol, Kinesis API, S3 Events, HTTP | Continuous |
| Connector → Flink | Pull-based, consumer groups | Kafka Protocol, Kinesis Enhanced Fan-out | Continuous |
| Flink → State | Local embedded | RocksDB (local) | < 1 ms |
| Flink → Enrichment | Async I/O (lookup join) | gRPC / HTTP (Lambda/DynamoDB) | < 50 ms p99 |
| Flink → Iceberg Sink | Batch commits (per checkpoint) | S3 API (multipart upload) | < 30 sec (checkpoint interval) |
| Flink → Glue Registry | Schema lookup (cached) | gRPC / REST | < 10 ms (cached) |
| API Gateway → Aurora | Synchronous | PostgreSQL Protocol (TLS) | < 50 ms |
| API Gateway → DynamoDB | Synchronous | DynamoDB API | < 10 ms |
| Compaction → S3 | Batch read/write | S3 API | Minutes-hours |
| Query Engine → Glue | Synchronous | Glue API / Hive Metastore Thrift | < 100 ms |
| Query Engine → S3 | Synchronous | S3 Select / Parquet Reader | Query-dependent |

### Request / Data Flow

#### 1. CDC Ingestion Flow (RDBMS → Iceberg)
```
RDBMS (MySQL/PG) → Debezium (MSK Connect)
    → Kafka Topic (partitioned by table, key=PK)
    → Flink Source (Kafka Consumer, exactly-once)
    → Flink: Deserialize (Glue Schema Registry)
    → Flink: Transform (mask PII, add metadata, derive columns)
    → Flink: KeyBy(tenant_id, table) → Window (1 min tumbling)
    → Flink Iceberg Sink: Batch write to Iceberg (partitioned by day, bucket tenant)
    → Flink Checkpoint (S3) + Kafka Offset Commit (transactional)
    → Iceberg Commit (new snapshot)
    → Glue Crawler / Sync Lambda: Register new partitions in Glue Catalog
```
- **Latency**: < 2 min end-to-end (p99)
- **Exactly-once**: Kafka transactions + Flink 2PC checkpoint + Iceberg commit

#### 2. Kafka/Kinesis Stream Ingestion Flow
```
Kafka / Kinesis → Flink Source (Consumer Group)
    → Flink: Event-time assignment, Watermark (allowed lateness 5 min)
    → Flink: KeyBy(tenant_id, topic) → Session/Tumbling Window
    → Flink: Enrichment (Async I/O: Lambda → DynamoDB for dimension lookups)
    → Flink: Transform (flatten, cast, derive)
    → Flink Iceberg Sink: Partitioned by hour(event_time), bucket(tenant_id)
    → Checkpoint + Commit
```
- **Latency**: < 2 min (watermark + window + sink)
- **Late Events**: Side output → separate "late" Iceberg table → merged at query time

#### 3. Batch File Ingestion Flow (S3 → Iceberg)
```
S3 ObjectCreated Event → EventBridge → Step Functions
    → Lambda: List new files, validate schema (Glue Registry)
    → Flink Batch Job / Spark Batch (EMR Serverless)
    → Read files (Parquet/CSV/JSON/Avro) → Validate → Transform
    → Write to Iceberg (append, partitioned by ingestion_date)
    → Register partitions in Glue
    → Move processed files to archive prefix
```
- **Latency**: Within scheduled window (e.g., 30 min after file drop)
- **Exactly-once**: Idempotent by file path + Iceberg snapshot isolation

#### 4. API Polling Ingestion Flow
```
Step Functions (cron) → Lambda: Paginate API, handle auth/rate limits
    → Write raw responses to S3 staging (JSON Lines)
    → Flink Batch / Spark: Read staging → Transform → Iceberg
    → Update API cursor/checkpoint in DynamoDB
```
- **Latency**: Per schedule (hourly/daily)
- **Resumability**: Checkpoint = last cursor + page token

#### 5. Schema Evolution Flow
```
Producer registers new schema (Glue Registry)
    → Compatibility check (BACKWARD default)
    → If PASS: New version stored; Flink picks up on next checkpoint/restart
    → If FAIL: Reject (400); alert producer team
    → Iceberg: ALTER TABLE ADD COLUMN (automatic on next write)
    → Glue Catalog: Schema updated automatically via Iceberg sync
```
- **Backward Compatibility**: Consumers (Flink, Athena) read old + new data seamlessly
- **Column Addition**: Iceberg adds column with default null; no rewrite needed

#### 6. Compaction & Maintenance Flow
```
Scheduled (daily 2 AM) → Step Functions
    → For each table: Iceberg `rewriteDataFiles` (target 128 MB)
    → Iceberg `expireSnapshots` (retention: 7 days / 100 snapshots)
    → Iceberg `removeOrphanFiles` (older than 3 days)
    → Update partition stats in Aurora (for monitoring)
    → Emit metrics: files compacted, bytes rewritten, duration
```
- **Impact**: Read-only during compaction; Iceberg snapshot isolation ensures consistency

### Technology Choices Justification

| Decision | Chosen | Alternatives Considered | Why Rejected |
|----------|--------|------------------------|--------------|
| **CDC Framework** | Debezium on MSK Connect | DMS CDC, Custom binlog readers, Striim | Debezium: mature, exactly-once, wide DB support, Kafka-native, open source. DMS: limited exactly-once, higher latency, less flexible. |
| **Stream Processor** | Flink (EMR Serverless/EKS) | Spark Structured Streaming, Kafka Streams, RisingWave, Materialize | Flink: true event-time, watermarks, large keyed state (RocksDB), exactly-once, savepoints, SQL+DataStream. Spark: micro-batch, higher latency. Kafka Streams: embedded, no SQL, limited state. RisingWave: early stage. |
| **Table Format** | Apache Iceberg | Delta Lake, Hudi, Raw Parquet | Iceberg: hidden partitioning, time travel, schema evolution, partition evolution, broad engine support (Flink, Spark, Trino, ClickHouse, Athena, Redshift). Delta: Databricks-centric. Hudi: write-optimized, more complex. Raw Parquet: no ACID, no schema evolution, no time travel. |
| **Object Storage** | S3 | GCS, Azure Blob, MinIO | S3: 11 nines durability, lifecycle policies, Glacier tiers, Iceberg native support, Athena/Redshift integration, VPC endpoints. |
| **Catalog** | AWS Glue Data Catalog | Hive Metastore (self-managed), Nessie, Polaris | Glue: serverless, Iceberg native (since 2023), Lake Formation integration, Athena/Redshift/EMR native, free tier. Hive Metastore: operational burden. Nessie: Git-like but less adopted. |
| **Schema Registry** | Glue Schema Registry | Confluent Schema Registry, Apicurio | Glue: integrated with AWS, free tier, Avro/Protobuf/JSON, compatibility checks, Lake Formation integration. Confluent: cost, separate cluster. |
| **Governance** | Lake Formation | Ranger, Custom RBAC | Lake Formation: column-level permissions, row filters, PII tagging, integrated with Glue/Athena/Redshift, managed. Ranger: self-managed, Hadoop-centric. |
| **Compaction** | Iceberg Actions (Flink/Spark) | Custom compaction service, Delta Lake OPTIMIZE | Iceberg Actions: built-in, declarative, supports rewriteDataFiles, expireSnapshots, removeOrphanFiles. |
| **Orchestration** | Step Functions + Lambda | Airflow, Temporal, Custom | Step Functions: serverless, visual, integrated with AWS, retry/catch, Express workflows for high throughput. Airflow: operational burden. |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: CDC Ingestion to Queryable Iceberg Table

```mermaid
sequenceDiagram
    participant MySQL
    participant Debezium
    participant Kafka
    participant Flink
    participant Iceberg
    participant Glue
    participant Athena

    MySQL->>Debezium: Binlog events (INSERT/UPDATE/DELETE)
    Debezium->>Kafka: Produce (topic: mysql.orders, key=order_id, transactional)
    Kafka-->>Debezium: ACK (acks=all)
    Kafka->>Flink: Consume (consumer group, isolation.level=read_committed)
    Flink->>Glue Registry: Get schema (cached)
    Flink->>Flink: Deserialize (Avro)
    Flink->>Flink: Transform (mask PII, add ingestion_time, source_system)
    Flink->>Flink: KeyBy(tenant_id, table)
    Flink->>Flink: Tumbling Window (1 min, event-time)
    Flink->>Iceberg: Write batch (partition: day(created_at), bucket(tenant_id))
    Flink->>Flink: Checkpoint (S3) + Commit Kafka Offsets (transactional)
    Flink->>Iceberg: Commit (new snapshot, manifest list)
    Iceberg->>Glue: Sync Lambda (EventBridge) → Update partitions
    Glue-->>Athena: Table metadata (partitions, schema)
    Athena->>Iceberg: Query (partition pruning, predicate pushdown)
```

**Key Timings:**
| Stage | Latency (p99) | Notes |
|-------|---------------|-------|
| MySQL → Kafka | 500 ms | Debezium batch.size, linger.ms |
| Kafka → Flink Process | 30 sec | Watermark delay (allowed lateness 5 min) |
| Flink Window Close | 10 sec | 1-min tumbling, emit on watermark |
| Flink → Iceberg Write | 20 sec | Batch insert (1000 rows, async multipart) |
| Flink Checkpoint + Commit | 15 sec | Incremental checkpoint, 2PC |
| Iceberg Commit → Glue Sync | 30 sec | EventBridge → Lambda → Glue API |
| **Total Ingest → Queryable** | **~2 min** | Meets SLA |

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent CDC Connectors** | Each table → own Kafka topic/partition; Debezium task per table; Flink KeyBy matches |
| **Concurrent Flink Jobs** | Per-tenant Flink jobs (isolation); shared job with KeyBy(tenant_id) for small tenants |
| **Concurrent Writes to Same Table** | Iceberg optimistic concurrency: snapshot ID check; retry on conflict (rare, append-only) |
| **Concurrent Schema Changes** | Glue Registry serializes compatibility check; Flink picks up new schema on restart/savepoint |
| **Concurrent Compaction** | Iceberg `rewriteDataFiles` uses snapshot isolation; only one compaction per table at a time |
| **Tenant Isolation** | Separate Kafka consumer groups, Flink slots, S3 prefixes, Glue databases, Lake Formation policies |

### Consistency Model

| Data Path | Consistency | Mechanism |
|-----------|-------------|-----------|
| **CDC (RDBMS)** | **Exactly-once, Strong** | Debezium transactional producer + Flink 2PC checkpoint + Iceberg commit |
| **Kafka/Kinesis Streams** | **Exactly-once (configurable)** | Flink Kafka source (read_committed) + 2PC sink; or at-least-once + deduplication |
| **Batch Files (S3)** | **At-least-once + Idempotent** | File-level idempotency (path + size + checksum); Iceberg snapshot isolation |
| **API Polling** | **At-least-once + Idempotent** | Cursor checkpoint in DynamoDB; deterministic transforms |
| **Schema Evolution** | **Eventual (backward compatible)** | Glue Registry compatibility; Iceberg adds columns on write; readers see new schema |
| **Catalog Updates** | **Eventual (seconds)** | Glue Crawler / Sync Lambda; Athena/Redshift cache TTL (configurable) |
| **Compaction** | **Snapshot Isolation** | Readers see old snapshot until new snapshot committed; no blocking |

### Caching Strategy

| Cache Layer | What | TTL | Invalidation | Consistency |
|-------------|------|-----|--------------|-------------|
| **Flink Schema Cache** | Glue Schema Registry schemas | 1 hour (config) | On schema version change (cache key includes version) | Eventual (max 1h stale) |
| **Flink Enrichment Cache** | Dimension lookups (DynamoDB/Redis) | 10 min / LRU | TTL expiry; explicit invalidation on reference data change | Eventual |
| **Glue Catalog Cache (Athena/Redshift)** | Table metadata, partitions | 1-5 min (engine config) | On partition registration (invalidate via API) | Eventual |
| **S3 Metadata Cache** | File listings, partition discovery | N/A (Iceberg manifest lists) | Manifest list updated on commit | Strong (manifest list = source of truth) |
| **API Gateway Config Cache** | Tenant quotas, source configs | 5 min | Invalidation on update (EventBridge) | Eventual |

**Cache Stampede Prevention**: Random jitter on TTL (±10%); single-flight pattern for cache misses.

### Asynchronous Processing

| Queue/Stream | Purpose | Consumer | Retry/DLQ |
|--------------|---------|----------|-----------|
| **Kafka (CDC Topics)** | Event buffer, replay | Flink | N/A (replay from offset) |
| **Kafka (Stream Topics)** | Event buffer, replay | Flink | N/A (replay from offset) |
| **Kinesis (Streams)** | Event buffer, replay | Flink | N/A (replay from iterator) |
| **S3 EventBridge** | File drop trigger | Step Functions → Lambda | Exponential backoff (max 3), then DLQ |
| **Flink Side Output (Late Events)** | Events past watermark | Separate Flink sink → "late" Iceberg table | N/A (merged at query time) |
| **Flink Side Output (Invalid Records)** | Schema validation failures | DLQ Sink → S3 Parquet | Manual replay via API |
| **DLQ Replay Queue (SQS)** | Replay failed records | Lambda (Flink batch job) | Max 5 retries, then dead |
| **Compaction Trigger (EventBridge)** | Scheduled maintenance | Step Functions | Retry on failure; alert on repeated failure |
| **Schema Change Events** | Notify downstream | EventBridge → Lambda (cache invalidation) | At-least-once |

**Ordering Guarantees**: Per `tenant_id + source_entity` (CDC table / Kafka topic). Cross-entity ordering not guaranteed.

### Failure Scenarios & Recovery

| Failure | Detection | Recovery | RTO | RPO |
|---------|-----------|----------|-----|-----|
| **Debezium Connector Crash** | MSK Connect health check, Kafka lag | Auto-restart (ECS/Fargate); resume from last LSN | < 2 min | 0 (LSN checkpointed) |
| **Kafka Broker Loss** | MSK monitoring, ISR shrink | ISR promotion; Flink rebalances | < 1 min | 0 (acks=all, min.insync=2) |
| **Flink TaskManager Crash** | Heartbeat timeout, YARN/K8s | Restart from latest checkpoint (S3) | 1-5 min | 0 (exactly-once checkpoint) |
| **Flink JobManager HA Failover** | ZooKeeper/KRaft election | Standby JM takes over; jobs restart from checkpoint | < 30 sec | 0 |
| **Iceberg Commit Conflict** | Concurrent append (rare) | Flink retry with new snapshot ID (optimistic) | < 10 sec | 0 |
| **S3 Partitioned Write Failure** | Flink sink error, partial upload | Multipart upload abort; retry from checkpoint | < 1 min | 0 |
| **Glue Catalog Outage** | API errors, CloudWatch | Read from Iceberg manifest list directly (Athena/Redshift support) | N/A (degraded) | 0 |
| **Lake Formation Policy Propagation Delay** | Access denied errors | Cache TTL expiry; max 5 min | < 5 min | 0 |
| **Schema Incompatibility** | Registry check on produce | Reject at source (400); alert producer; no bad data lands | Immediate | 0 |
| **Compaction Failure** | Step Functions error, CloudWatch | Alert; manual retry; skip to next cycle | Hours | 0 (data intact) |
| **DLQ Overflow** | DLQ size > threshold | Alert; pause source; investigate root cause | N/A | 0 (data in DLQ) |
| **Network Partition (AZ)** | Health checks, quorum loss | Majority partition continues; minority pauses | < 2 min | 0 (strong consistency) |
| **Accidental Table Drop** | Audit log, Iceberg time travel | Iceberg `ROLLBACK TO SNAPSHOT` (metadata) + S3 versioning (data) | Minutes | 0 (snapshot) |

### Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **Debezium Throughput** | Kafka lag ↑, connector lag ↑ | Increase `batch.size`, `linger.ms`; add connector tasks; split tables across connectors |
| **Flink State Size** | Checkpoint duration ↑, RocksDB compaction ↑ | Incremental checkpoints; TTL on state; unaligned checkpoints; larger TM heap; keyed state TTL |
| **Flink Watermark Lag** | Event-time lag ↑, late events ↑ | Increase allowed lateness; side outputs for late events; monitor `currentProcessingTime - watermark` |
| **Iceberg Small Files** | File count ↑, query planning slow | Compaction (rewriteDataFiles); increase `target-file-size-bytes`; tune partition granularity |
| **Iceberg Commit Contention** | Concurrent writes → snapshot conflicts | Single writer per table (Flink job); batch commits per checkpoint; reduce checkpoint interval |
| **Glue Catalog API Limits** | Throttling on partition registration | Batch partition updates; use Iceberg manifest list directly (Athena/Redshift) |
| **Lake Formation Policy Evaluation** | Query latency ↑ | Simplify policies; use LF tags; cache decisions |
| **S3 Request Rate** | 503 Slow Down | S3 prefix partitioning (Iceberg handles); request rate auto-scales |
| **Enrichment Lookup Latency** | Flink async I/O timeout ↑ | Cache dimensions in Flink state (RocksDB); increase async timeout; provisioned DynamoDB capacity |
| **Tenant Skew (Noisy Neighbor)** | One tenant dominates resources | Per-tenant Flink slots; dedicated job for large tenants; quota enforcement at API Gateway |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **API Gateway** | HPA (CPU > 70%, RPS > 10K/pod) | K8s HPA / ALB target tracking |
| **Debezium (MSK Connect)** | Add connector tasks (max 1 per partition) | Connector lag > 1000; CPU > 70% |
| **Kafka / MSK** | Add partitions (max 100K/cluster); add brokers | Partition count ceiling; broker CPU/disk |
| **Kinesis** | Split/merge shards (API) | `IncomingBytes` > 80% of shard limit |
| **Flink (EMR Serverless)** | Auto-scale workers (min/max configured) | `checkpointDuration` > 60s; `heapUsage` > 80%; backpressure |
| **Flink (EKS)** | Increase parallelism (savepoint + rescale); add TaskManagers | Same as above |
| **S3** | Automatic (prefix partitioning) | N/A (managed) |
| **Glue Catalog** | Automatic (serverless) | N/A |
| **DynamoDB (Checkpoints/DLQ)** | On-demand / Provisioned with auto-scale | Consumed capacity > 70% |
| **Aurora** | Read replicas (auto-scale); storage auto-scale | Connections > 80% max; replica lag > 1s |
| **Lambda** | Automatic concurrency | N/A (reserved concurrency for critical) |

**Scaling Limits:**
- Kafka: 100K partitions/cluster (add clusters beyond)
- Flink: 10K parallelism (key groups); state backend I/O bound
- S3: 3,500 PUT/5,500 GET per prefix (Iceberg partitions = prefixes)
- DynamoDB: 40K RCU/WCU per partition (design PK for even distribution)
- Aurora: 15 read replicas; storage 128 TB

### Load Balancing

| Layer | Strategy | Algorithm |
|-------|----------|-----------|
| **External (Client → API)** | ALB + Route 53 Latency-based | Round-robin (ALB) + Geo DNS |
| **Debezium → Kafka** | Producer partitioner | `hash(table_pk) % partitions` |
| **Flink → Kafka** | Consumer group rebalance | Cooperative sticky assignor (KIP-429) |
| **Flink → Iceberg Sink** | Partitioned by `tenant_id + time` | Iceberg partition spec |
| **Flink → Enrichment** | Async I/O (unordered) | Flink `AsyncFunction` with capacity limit |
| **Lambda (Batch/Replay)** | SQS / EventBridge trigger | Poll-based / Event-driven |

### Fault Tolerance

| Component | Redundancy | Failover Mechanism |
|-----------|------------|-------------------|
| **API Gateway** | 3+ AZs, min 3 replicas | ALB health check → drain → replace |
| **MSK Connect (Debezium)** | 3 AZs, tasks distributed | ECS/Fargate task replacement; offset in Kafka |
| **Kafka/MSK** | 3 AZs, RF=3, min.insync=2 | Controller election (KRaft); ISR promotion |
| **Kinesis** | 3 AZs, managed | AWS managed; shard rebalancing |
| **Flink (EMR Serverless)** | Managed HA (multi-AZ) | AWS managed; job restart from checkpoint |
| **Flink (EKS)** | HA: K8s + S3 checkpoints | JobManager HA (KRaft); TaskManager restart from checkpoint |
| **S3** | 11 nines, multi-AZ | Managed by AWS |
| **Glue Catalog** | Multi-AZ, managed | Managed by AWS |
| **DynamoDB** | 3 AZs, managed | Managed by AWS |
| **Aurora** | Multi-AZ, 2+ read replicas | Automatic failover (< 30s); read endpoint |
| **Lambda** | Multi-AZ, managed | Managed by AWS |

### Availability & Disaster Recovery

| Tier | RTO | RPO | Strategy |
|------|-----|-----|----------|
| **Ingestion (Kafka/Kinesis)** | < 1 min | 0 | Multi-AZ, ISR, acks=all |
| **Processing (Flink)** | 5 min | 0 | Checkpoints to S3 (every 30s); savepoints for upgrades |
| **Storage (S3/Iceberg)** | < 5 min | 0 | S3 11 nines; Iceberg snapshot isolation |
| **Catalog (Glue)** | < 5 min | 0 | Multi-AZ managed; Athena/Redshift read manifest list directly |
| **Metadata (Aurora)** | < 30 min | < 1s | Multi-AZ; point-in-time recovery (PITR); backup retention 30d |
| **Full Region DR** | 4 hours | 1 hour | Pilot light: Kafka MirrorMaker2 → standby region; Flink savepoints to S3 (cross-region); S3 CRR for Iceberg data; Aurora Global Database; Glue Catalog export/import |

**DR Testing**: Quarterly failover drills; automated runbooks in Step Functions.

### Performance Optimization

| Optimization | Impact | Implementation |
|--------------|--------|----------------|
| **Debezium Batching** | 10× throughput | `batch.size=64KB`, `linger.ms=5`, `compression.type=zstd` |
| **Flink Unaligned Checkpoints** | 50% faster checkpoints | `execution.checkpointing.unaligned: true` |
| **Flink Incremental Checkpoints** | 90% less checkpoint data | `execution.checkpointing.incremental: true` (RocksDB) |
| **Iceberg Target File Size** | 10× fewer files, faster queries | `write.target-file-size-bytes=134217728` (128 MB) |
| **Iceberg Hidden Partitioning** | Partition pruning without query changes | `partition.transform(day, created_at)` |
| **Iceberg Sort Order** | Min/max pruning, predicate pushdown | Sort by `tenant_id, event_time` |
| **ZSTD Compression** | 3× size reduction, fast decompress | `write.parquet.compression-codec=zstd` |
| **Async Inserts (Flink → Iceberg)** | 2× ingest throughput | Flink `sink.parallelism` + `sink.batch-size` tuning |
| **Enrichment Caching** | 100× lookup speed | Flink keyed state (RocksDB) for dimension tables; TTL 1h |
| **Tiered Storage (S3 Lifecycle)** | 90% cost reduction | Standard → IA (30d) → Glacier IR (90d) → Deep Archive (365d) |
| **Compaction Scheduling** | Prevent small file explosion | Daily `rewriteDataFiles`; weekly `expireSnapshots` + `removeOrphanFiles` |

---

## 9. Security & Data Protection

### Authentication
- **Human Users**: OAuth2/OIDC (Okta, Auth0, Azure AD, Cognito) → JWT (RS256, 15 min expiry)
- **Service-to-Service**: mTLS (SPIFFE/SPIRE) or API Keys (HMAC-SHA256, rotated 90 days)
- **Source Connectors**: IAM Roles for Service Accounts (IRSA) / AWS Secrets Manager for credentials

### Authorization (RBAC + Lake Formation)
| Role | Permissions |
|------|-------------|
| `tenant_admin` | Full tenant access: sources, schemas, tables, quotas, audit, Lake Formation policies |
| `data_engineer` | Create/update sources, schemas, transforms; trigger backfill/compaction; read data |
| `data_consumer` | Read-only: query tables via Athena/Redshift; view lineage, catalog; no ingestion control |
| `platform_admin` | Cross-tenant: capacity, global policies, schema registry admin, Lake Formation admin |
| `security_auditor` | Read audit logs, PII reports, access policies, compliance dashboards |

**Enforcement Layers:**
1. **API Gateway**: OPA/Rego policies on REST API (tenant isolation, role checks)
2. **Lake Formation**: Column-level grants, row filters, PII tags on Glue tables
3. **IAM**: S3 bucket policies (tenant prefix), Glue database permissions, KMS key policies
4. **KMS**: Per-tenant CMK option for regulated data (encryption at rest)

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.3 everywhere (ALB, API Gateway, Kafka SSL, Kinesis, S3, Flink RPC, Glue, DynamoDB) |
| **At Rest (Kafka/MSK)** | MSK encryption (AWS KMS, CMK per tenant optional) |
| **At Rest (Kinesis)** | AWS managed encryption (KMS) |
| **At Rest (S3/Iceberg)** | SSE-KMS (CMK per tenant) or SSE-S3 (default) |
| **At Rest (DynamoDB/Aurora)** | AWS managed encryption (KMS) |
| **At Rest (Flink Checkpoints)** | S3 SSE-KMS + Flink state backend encryption (AES-256) |
| **Key Management** | AWS KMS (automatic rotation yearly); tenant CMK option; key policies enforce least privilege |

### PII / Sensitive Data
- **Data Minimization**: Schema registry rejects fields tagged `PII` unless explicitly approved with justification
- **Detection**: Regex patterns (email, phone, SSN, credit card) + ML model (AWS Macie / custom) on sample data
- **Masking**: Transform `mask_pii` (hash, tokenize, redact, nullify) applied at ingestion; original never lands in lake
- **Tokenization**: PII fields tokenized at ingestion (Lambda + Vault/Secrets Manager); token map in separate encrypted store
- **Lake Formation Tags**: `PII=true` tag on columns → column-level deny for non-privileged roles
- **Retention**: PII auto-expire via TTL (configurable per field); GDPR `DELETE` supported via Iceberg `DELETE` statements (positional deletes)
- **Access Logging**: All PII column accesses logged to audit trail (CloudTrail + custom Athena queries)

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **Ingestion Flood** | Per-tenant token bucket (Redis/DynamoDB); API Gateway rate limit (10K req/s default); auto-throttle on 429 |
| **Schema Spam** | Schema Registry rate limit; compatibility check blocks breaking changes; approval workflow for new subjects |
| **Large File Upload** | S3 pre-signed URLs with size limit; Lambda validation before Flink job; max file size 5 GB |
| **Credential Stuffing** | WAF (AWS Managed Rules); IP reputation; failed auth alerting; MFA enforcement |
| **Data Exfiltration** | VPC endpoints (no internet egress); S3 bucket policies (deny non-VPC); IAM conditions; DLP scanning on export |
| **Noisy Neighbor** | Per-tenant quotas (storage, compute, API, ingress); dedicated Flink job for large tenants; priority scheduling |

### Audit Logging
- **All Mutations**: Source CRUD, schema changes, quota updates, Lake Formation policy changes → Aurora `audit_log` + CloudTrail
- **Data Access**: Query execution (user, SQL, partitions scanned, bytes) → Athena/Redshift query logs → exported to audit lake (Iceberg)
- **Admin Actions**: IAM, KMS, network, Lake Formation changes → CloudTrail (organization trail)
- **Connector Activity**: Debezium/Flink metrics, checkpoint history, DLQ events → CloudWatch Logs → audit lake
- **Retention**: 7 years (compliance); immutable (WORM) on S3 Object Lock; queryable via Athena

---

## 10. Observability & Operations

### Metrics (Key SLIs/SLOs)

| SLI | SLO | Measurement |
|-----|-----|-------------|
| **Ingestion Availability** | 99.95% | `sum(rate(source_health{status="running"}[5m])) / count(sources)` |
| **End-to-End Freshness (Streaming)** | < 2 min (p99) | `max(now() - event_time) per source` via Flink metrics |
| **End-to-End Freshness (Batch)** | Within schedule window | `file_drop_time → table_partition_registered_time` |
| **Throughput (Streaming)** | 100K events/sec peak | `rate(kafka_consumer_records_consumed_total[1m])` |
| **Throughput (Batch)** | 10 TB/day | `sum(s3_bytes_ingested_daily)` |
| **Data Quality: Null % (Critical Columns)** | < 0.1% | Flink data quality metrics → CloudWatch |
| **Data Quality: Cardinality Drift** | Alert on > 2× baseline | Flink `approx_count_distinct` per partition |
| **Schema Compatibility** | 100% backward compatible | Glue Registry check result (pass/fail) |
| **Compaction Health** | Files < 128 MB avg | `iceberg_table_avg_file_size` daily |
| **DLQ Growth** | < 1000 records/day per source | `dlq_records_created_total` |
| **Query Engine Freshness** | < 5 min catalog sync | `glue_partition_create_time - iceberg_commit_time` |

**Infrastructure Metrics**: CPU, Memory, Disk, Network, GC pause, Thread pools, Connection pools (Prometheus + Grafana / CloudWatch)

### Logging
- **Format**: Structured JSON (ECS/OTel compatible)
- **Fields**: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `tenant_id`, `source_id`, `message`, `attrs`
- **Aggregation**: Fluent Bit / FireLens → CloudWatch Logs / Loki → Grafana
- **Retention**: Hot 30 days (Loki/CloudWatch), Cold 7 years (S3 Iceberg audit table)
- **Sampling**: Tail-based (always keep errors/warnings); head-based 10% for debug/info

### Distributed Tracing
- **Instrumentation**: OpenTelemetry (Java, Go, Python, Node SDKs)
- **Propagation**: W3C TraceContext (HTTP headers), Kafka headers, Flink operator chaining
- **Backend**: AWS X-Ray / Tempo / Jaeger
- **Key Spans**: 
  - Ingestion: API GW → Connector → Kafka/Kinesis
  - Processing: Flink Source → Transforms → Sink → Checkpoint
  - Batch: EventBridge → Step Functions → Lambda → Flink Batch → Iceberg
  - Governance: Schema Registry → Glue Catalog → Lake Formation
- **Sampling**: 100% for errors, 10% for success, adaptive for high-throughput (Flink)

### Alerting (Platform Health)
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `SourceLagHigh` | `consumer_lag > 10000` for 5m | Warning | Check Flink backpressure, TM resources, Kafka ISR |
| `SourceDown` | Source status != running for 2m | Critical | Check connector logs, credentials, network, source DB |
| `FlinkCheckpointFailing` | Last 3 checkpoints failed | Critical | Check S3 access, RocksDB disk, TM memory, state size |
| `FlinkProcessingLag` | `currentProcessingTime - watermark` > 300s | Warning | Increase parallelism; check backpressure; scale TM |
| `IcebergSmallFiles` | Avg file size < 32 MB for 1h | Warning | Trigger compaction; check partition granularity |
| `IcebergCommitConflict` | > 5 conflicts/hour | Warning | Reduce checkpoint interval; single writer per table |
| `GlueCatalogThrottled` | API throttling > 10/min | Warning | Batch partition updates; use manifest list directly |
| `DLQGrowing` | DLQ records > 1000 in 1h | Critical | Pause source; investigate error pattern; fix & replay |
| `SchemaIncompatibility` | Producer schema rejected | Warning | Contact producer team; check compatibility config |
| `TenantQuotaExhausted` | Storage/compute/API > 90% | Warning | Notify tenant; auto-throttle at 100% |
| `CompactionFailed` | Step Functions execution failed | Warning | Check logs; manual retry; alert if repeated |
| `PIIDetectionAlert` | New PII field detected without tag | Critical | Block ingestion; notify data engineer; review schema |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Flink Job Stuck/Backpressure** | Flink UI: backpressure tab, checkpoint history, TM logs, metrics | 1. Cancel with savepoint 2. Fix root cause (OOM, skew, state size) 3. Resume from savepoint with adjusted parallelism |
| **Debezium Connector Lag** | Kafka consumer lag, Debezium metrics, MySQL binlog position | 1. Increase `batch.size`, `linger.ms` 2. Add connector tasks 3. Check source DB load (long-running txns) |
| **Iceberg Query Slow** | Athena/Redshift query profile: partitions scanned, files read, bytes | 1. Check partition pruning (predicate pushdown) 2. Run compaction 3. Verify sort order 4. Check file size distribution |
| **Glue Catalog Out of Sync** | Partitions missing in Athena vs Iceberg | 1. Run Glue Crawler / Sync Lambda manually 2. Check EventBridge rule 3. Verify IAM permissions |
| **Schema Migration Failure** | Flink deserialization errors after schema change | 1. Rollback producer to compatible schema 2. Flink savepoint 3. Update schema with compatibility 4. Resume from savepoint |
| **Compaction Stuck** | Step Functions timeout, Iceberg commit conflict | 1. Cancel compaction 2. Check for concurrent writers 3. Retry with higher `target-file-size-bytes` 4. Monitor |
| **DLQ Replay Failure** | Replay job fails on same records | 1. Inspect DLQ payload & error 2. Fix transform/schema 3. Replay with corrected logic 4. Update monitoring |
| **Tenant "Noisy Neighbor"** | One tenant > 80% cluster resources | 1. Throttle at API GW 2. Provision dedicated Flink job 3. Add dedicated S3 prefix 4. Update quotas |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| # | Decision | Rationale | Alternatives Considered |
|---|----------|-----------|------------------------|
| **1** | **Debezium + Kafka + Flink + Iceberg** as core stack | Battle-tested at scale (Netflix, Uber, Airbnb, Shopify); exactly-once end-to-end; replay; schema evolution; open formats | DMS + Kinesis + Firehose + Parquet: no exactly-once, no replay, no schema evolution, vendor lock-in |
| **2** | **Apache Iceberg** as table format (not Delta, Hudi, raw Parquet) | Hidden partitioning, time travel, schema evolution, partition evolution, broad engine support (Flink, Spark, Trino, ClickHouse, Athena, Redshift) | Delta: Databricks-centric. Hudi: write-optimized, more complex. Raw Parquet: no ACID, no schema evolution, no time travel. |
| **3** | **Flink** for stream processing (not Spark Streaming, Kafka Streams, RisingWave) | True event-time + watermarks, large keyed state (RocksDB), exactly-once, savepoints, SQL + DataStream API, mature | Spark: micro-batch (≥ 100ms latency), no native watermarks. Kafka Streams: embedded, no SQL, limited state. RisingWave: promising but less production-hardened. |
| **4** | **Glue Schema Registry + Glue Catalog + Lake Formation** for metadata/governance | Serverless, integrated, Iceberg native, free tier, column-level permissions, PII tagging, Athena/Redshift native | Confluent Schema Registry + Hive Metastore + Ranger: operational burden, separate clusters, cost |
| **5** | **S3 + Lifecycle Policies** for tiered storage (not HDFS, EBS, custom tiering) | 11 nines durability, infinite scale, Glacier tiers, Iceberg native, VPC endpoints, cost-effective | HDFS: operational burden, no tiering. EBS: not shared, no tiering. Custom: reinventing S3. |
| **6** | **Exactly-once for CDC/critical; At-least-once + dedup for batch** | Performance: exactly-once adds 2PC overhead; most batch sources are naturally idempotent by file path | All exactly-once: 30% throughput reduction, higher latency, complexity |
| **7** | **Hidden Partitioning (Iceberg)** over explicit partition columns | Queries don't need partition columns; partition evolution without rewrite; automatic pruning | Explicit partitions: query must know partition cols; evolution requires rewrite |
| **8** | **Per-tenant isolation via prefixes + quotas** (not separate clusters) | Cost efficiency (shared infra), operational simplicity, linear scale | Separate clusters: complete isolation but 10× cost, operational burden |
| **9** | **Schema Registry with BACKWARD compatibility default** | Safe evolution: consumers read old/new; producers add optional fields | FORWARD: consumers break on new fields. FULL: too restrictive. NONE: dangerous. |
| **10** | **Compaction as scheduled batch (not continuous)** | Predictable resource usage; avoids write amplification; Iceberg snapshot isolation ensures consistency | Continuous compaction: resource contention, complex scheduling, write amplification |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **AWS DMS + Kinesis Firehose → S3 (Parquet) → Athena** | No exactly-once; no schema evolution; no replay; no CDC for all DBs; limited transforms; vendor lock-in |
| **Custom Go/Rust Ingestion Service → S3** | Reinventing Kafka/Flink; no replay, no durability guarantees, no exactly-once, operational burden |
| **Delta Lake on S3** | Databricks-centric; limited engine support outside Databricks/Spark; no hidden partitioning; time travel less flexible |
| **Hudi on S3** | Write-optimized (good for upserts); more complex; smaller community; merge-on-read complexity |
| **Raw Parquet + Hive Metastore** | No ACID (concurrent writes corrupt); no schema evolution; no time travel; no partition evolution |
| **Kafka Streams for Processing** | Embedded (coupled to services); no SQL; limited state; no savepoints for upgrades; no multi-tenancy |
| **Spark Structured Streaming** | Micro-batch (latency floor ~100ms); no true event-time watermarks; checkpointing less flexible |
| **RisingWave / Materialize** | Early stage; limited window semantics; no large state support; smaller ecosystem; SQL-only |
| **Separate Cluster per Tenant** | 10× infrastructure cost; operational nightmare; cannot share capacity; over-provisioning |
| **Continuous Compaction (Iceberg Streaming Write)** | Write amplification; resource contention with ingestion; complex to tune; snapshot isolation harder |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation Path |
|------------|--------|-----------------|
| **Flink State Size** | Large keyed state (sessions, joins, lookups) → slow checkpoints, long recovery | Incremental checkpoints, TTL on state, unaligned checkpoints, RocksDB tuning, keyed state TTL |
| **Iceberg Small Files** | High ingest rate + fine partitioning → many small files → slow query planning | Compaction (rewriteDataFiles); increase `target-file-size-bytes`; coarser partitioning; bucket partitioning |
| **Iceberg Commit Contention** | Concurrent writers → snapshot conflicts → retries | Single Flink job per table; batch commits per checkpoint; reduce checkpoint interval |
| **Hot Tenant Skew** | One tenant dominates Kafka partitions, Flink slots, S3 requests | Tenant-aware scheduling; per-tenant quotas; dedicated Flink job + S3 prefix for large tenants |
| **Schema Evolution Complexity** | Nested schemas, backward compatibility across Flink + Iceberg + Glue + Athena | Schema Registry enforcement, automated compatibility tests in CI, migration runbooks, schema version pinning |
| **Cross-Region DR** | Single-region design; RPO=1hr for cold, RTO=4hr | Pilot light in standby region (MirrorMaker2, Flink savepoints, S3 CRR, Aurora Global DB) |
| **Glue Catalog API Limits** | Throttling on high partition count (100K+ partitions) | Batch partition updates; use Iceberg manifest list directly (Athena/Redshift support) |
| **Lake Formation Policy Latency** | Policy propagation delay (up to 5 min) | Cache TTL tuning; pre-warm policies; simplify policy structure |
| **Enrichment Lookup Scale** | High-cardinality dimension tables → Flink state size / DynamoDB cost | Cache hot keys in Flink state; use Redis for ultra-low latency; partition dimension tables |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **Multi-Region Active-Active** | High | Zero RPO/RTO; geo-local ingestion/query; requires CRDTs for aggregates |
| **Serverless Flink (EMR Serverless) for All** | Medium | Cost optimization for variable workloads; no cluster management |
| **Iceberg REST Catalog** | Medium | Standardized catalog API; multi-engine support; replaces Glue dependency |
| **Data Contracts / Governance** | Medium | Schema as contract; breaking change detection; lineage; quality scores; data mesh |
| **Automated Capacity Planning** | Low | ML-based forecasting from usage trends; auto-scale recommendations |
| **Vector Search / Embeddings on Iceberg** | High | Semantic search on event payloads; Iceberg + Lance/Parquet + HNSW |
| **Streaming Joins with Reference Data (CDC)** | Medium | Flink lookup join with CDC from PostgreSQL/DynamoDB; versioned dimension tables |
| **Natural Language Query (Text-to-SQL)** | Medium | Analyst productivity; LLM + schema context + guardrails |
| **ML-Powered Anomaly Detection** | Medium | Replace static thresholds with learned baselines; Flink ML + TensorFlow Serving |
| **Zero-Copy Iceberg Reads (Arrow/Flight)** | High | Sub-ms query latency for dashboards; Arrow Flight SQL + Iceberg |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Debezium + Kafka + Flink + Iceberg** as the core ingestion trilogy: CDC capture → durable log → stateful stream processing → open table format. This combination is battle-tested at scale (Netflix, Uber, Airbnb, Shopify, Apple).
2. **Event-time processing with watermarks** for correctness: handles late/out-of-order data from CDC and streams; tumbling/session windows map to business needs; exactly-once via Flink 2PC + Iceberg commit.
3. **Apache Iceberg with hidden partitioning** as the table format: time travel, schema evolution, partition evolution, automatic partition pruning, broad engine support (Flink, Spark, Trino, ClickHouse, Athena, Redshift). No vendor lock-in.
4. **Tiered storage with S3 Lifecycle**: Hot (Standard, 7d) → Warm (IA, 90d) → Cold (Glacier IR, 2yr) → Archive (Deep Archive, 7yr). 90% cost reduction vs all-hot; Iceberg manages file layout.
5. **Governance built-in**: Glue Schema Registry (compatibility), Glue Catalog (discovery), Lake Formation (column-level access, PII tags), Audit (immutable). Compliance by design, not afterthought.

### Biggest Technical Challenges
1. **Exactly-once end-to-end**: Requires coordination across Debezium transactional producer, Kafka transactions, Flink 2PC checkpoints, and Iceberg commit. Most teams settle for "effectively-once" with deduplication for non-critical paths.
2. **Hot tenant skew**: A single large tenant can monopolize Kafka partitions, Flink slots, S3 request rate, Glue API quota. Requires tenant-aware scheduling, dedicated resources, and quota enforcement at every layer.
3. **Schema evolution across 4 systems**: Debezium schema → Glue Registry → Flink deserialization → Iceberg schema → Glue Catalog → Athena/Redshift. All must stay compatible. Schema Registry with automated CI checks is essential.
4. **Flink state management at scale**: RocksDB state for 10M+ keys with session windows, lookups, aggregations → checkpoint duration, recovery time, memory pressure. Incremental checkpoints + TTL + unaligned checkpoints are mandatory.
5. **Compaction at scale**: 10 TB/day → millions of files. Daily `rewriteDataFiles` must complete within maintenance window. Requires tuning target file size, partition granularity, and parallelism.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Latency vs Cost** | Sub-minute streaming on Flink + Iceberg | Higher compute cost vs batch-only; mitigated by serverless Flink |
| **Exactly-once vs Throughput** | Only for CDC/critical streams | Batch/best-effort streams are eventual; simpler, 30% higher throughput |
| **Shared vs Dedicated Infra** | Shared with quotas + tenant-aware scheduling | Noisy neighbor risk; mitigated by dedicated resources for large tenants |
| **Hidden vs Explicit Partitioning** | Iceberg hidden partitioning | Query engines must support Iceberg partition transforms (all modern ones do) |
| **Operational Simplicity vs Best-of-Breed** | AWS managed services (MSK Connect, EMR Serverless, Glue, Lake Formation) | Less control vs self-managed; accepted for operational velocity |

### Potential Follow-up Questions
1. **How would you handle a tenant that suddenly grows 100×?**
   - Detect via quota metrics → provision dedicated Flink job + dedicated S3 prefix → migrate tenant's Kafka partitions → update routing in API Gateway → adjust quotas
2. **What if Flink checkpoints take 10 minutes?**
   - Enable unaligned checkpoints, incremental checkpoints, reduce state TTL, increase parallelism, tune RocksDB (compaction, write buffer), split job by tenant
3. **How do you ensure no data loss during Flink upgrade?**
   - Savepoint before upgrade → upgrade Flink version → restore from savepoint → Kafka offsets committed in checkpoint → exactly-once preserved
4. **How would you implement a "top-K per dimension" enrichment (e.g., top 10 products by category)?**
   - Flink: `TopK` state per window → write to Iceberg dimension table → enrich via lookup join (async I/O cached in Flink state)
5. **What changes for multi-region active-active ingestion?**
   - Kafka MirrorMaker2 (active-active), Flink savepoints to both regions, S3 CRR for Iceberg data, Aurora Global Database, Glue Catalog export/import, Route 53 latency routing, conflict resolution for tenant config
6. **How do you handle late-arriving CDC events (e.g., MySQL replica lag hours)?**
   - Watermark allowed lateness (e.g., 24h), side output for late events → separate "late" Iceberg table → merged at query time via `UNION ALL` with main table; compaction merges eventually
7. **How would you migrate from this architecture to a pure Iceberg REST Catalog?**
   - Deploy Iceberg REST Catalog (e.g., Project Nessie, Polaris, or custom) → point Flink/Iceberg sink to REST Catalog → migrate Glue Catalog metadata → update Athena/Redshift to use REST Catalog → decommission Glue dependency
8. **How do you handle PII in existing data (retroactive tagging)?**
   - Scan existing Iceberg tables (Spark/Flink batch) → detect PII → add Lake Formation tags → generate positional delete files for PII columns → rewrite via compaction → audit log

---

*Document Version: 1.0*  
*Generated: 2026-01-15*  
*Template: Generic_format.md v1.0*  
*Sources: system-design-explainer/NOTES.md, grokking-system-design (Kafka, Flink, patterns: batch-vs-stream, message-queues, sharding, outbox, replication, object-vs-block), awesome-system-design (real-time-analytics, news-feed, scaling-reads), system-design-primer (Twitter, AWS scaling, storage)*