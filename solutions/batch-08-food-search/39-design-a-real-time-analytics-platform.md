# System Design: Real-Time Analytics Platform

## 1. Problem Understanding

### Problem Statement
Design a real-time analytics platform that ingests high-volume event streams (clicks, impressions, transactions, IoT telemetry), processes them with sub-second latency, supports ad-hoc analytical queries (aggregations, filters, drill-downs), and powers live dashboards and alerting. The platform must handle millions of events per second, provide SQL-compatible query interfaces, and maintain data freshness within seconds.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Event types?** | Structured events (JSON/Avro/Protobuf) with timestamp, dimensions (user_id, country, device), and measures (revenue, latency, count) |
| **Query patterns?** | Time-range aggregations (count, sum, avg, percentiles), GROUP BY on dimensions, filters, top-K, funnel/retention |
| **Data freshness SLA?** | End-to-end latency ≤ 2 seconds from event ingestion to query visibility |
| **Retention?** | Hot: 7 days (sub-second queries); Warm: 90 days (seconds latency); Cold: 7 years (minutes latency, compliance) |
| **Scale?** | 10M events/sec peak, 100B events/day, 10K concurrent dashboard users |
| **Multi-tenancy?** | Yes — isolate tenants' data, quotas, and access control |
| **Exactly-once?** | Required for billing/revenue metrics; at-least-once acceptable for operational metrics |

### Scope & Assumptions
**In Scope:**
- Event ingestion (HTTP, Kafka, Kinesis, SDKs)
- Stream processing (windowed aggregations, enrichment, anomaly detection)
- Tiered storage (hot/warm/cold) with automatic data lifecycle
- SQL query engine with sub-second latency on hot data
- Live dashboards, alerting, and API access
- Multi-tenant isolation and RBAC

**Out of Scope:**
- Batch/ML feature engineering pipelines (separate platform)
- Ad-hoc data science notebooks (use separate compute)
- Raw event replay/debugging UI (logs go to centralized logging platform)
- Data lake ingestion (CDC pipeline exports to S3/Parquet separately)

### Actors / User Roles
| Role | Responsibilities |
|------|------------------|
| **Data Producer** | Services, SDKs, IoT gateways sending events |
| **Analyst / PM** | Ad-hoc SQL queries, dashboard creation, alert rules |
| **Platform Engineer** | Capacity planning, schema evolution, tenant onboarding |
| **Alerting System** | Consumes evaluation results, triggers PagerDuty/Slack |
| **Downstream Consumer** | ML feature store, experimentation platform, billing |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Ingest events via HTTP, Kafka, Kinesis, and native SDKs with schema validation | P0 |
| FR2 | Process events in real-time: tumbling/sliding/session windows, joins, enrichment | P0 |
| FR3 | Support SQL queries: aggregations, filters, GROUP BY, JOINs, window functions | P0 |
| FR4 | Serve live dashboards with ≤ 2s data freshness and ≤ 500ms query latency (p99) | P0 |
| FR5 | Configure threshold/ML-based alerts with notification webhooks | P0 |
| FR6 | Multi-tenant data isolation, per-tenant quotas, RBAC | P0 |
| FR7 | Schema registry with backward/forward compatibility checks | P1 |
| FR8 | Exactly-once semantics for designated critical metrics | P1 |
| FR9 | Tiered storage with automated hot→warm→cold transitions | P1 |
| FR10 | Export to data lake (Parquet/ORC) for batch/ML workloads | P1 |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Latency** | Ingest-to-query visibility | ≤ 2 seconds (p99) |
| **Latency** | Dashboard query (hot data, < 1M rows scanned) | ≤ 500ms (p99) |
| **Latency** | Ad-hoc query (warm data, < 100M rows) | ≤ 5 seconds (p99) |
| **Throughput** | Event ingestion | 10M events/sec peak, 100B/day |
| **Throughput** | Query concurrency | 10K concurrent dashboard users |
| **Availability** | Ingestion API | 99.99% (≤ 52 min/yr downtime) |
| **Availability** | Query API | 99.95% |
| **Durability** | Event persistence | 99.999999999% (11 nines) |
| **Consistency** | Critical metrics (revenue, billing) | Exactly-once, strong consistency |
| **Consistency** | Operational metrics (counters, gauges) | Eventual consistency (≤ 2s) |
| **Scalability** | Horizontal scale-out | Linear scaling to 100M events/sec |
| **Security** | Encryption | TLS 1.3 in transit, AES-256 at rest |
| **Security** | Access control | OAuth2/OIDC, fine-grained RBAC, audit logs |

### Out of Scope
- Batch ETL/ELT pipelines (use separate Spark/Flink batch cluster)
- Data science notebooks / JupyterHub integration
- Custom ML model training/serving
- Raw event search (use centralized logging: Elasticsearch/OpenSearch)
- Cross-region active-active (single-region with DR; multi-region in future)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Peak events/sec** | 10,000,000 | Given requirement |
| **Avg events/sec** | 1,157,407 | 100B events/day ÷ 86,400 sec |
| **Peak:avg ratio** | 8.6× | Typical diurnal pattern |
| **Concurrent dashboard users** | 10,000 | Given |
| **Queries/sec (dashboards)** | 2,000 | 10K users × 0.2 qps (5s refresh) |
| **Queries/sec (ad-hoc)** | 500 | Analyst workload |
| **Alert evaluations/sec** | 10,000 | 1K rules × 10 eval/min |

### Read / Write Ratio
- **Write-heavy ingestion**: 10M events/sec write vs 2.5K queries/sec read
- **Write:Read ≈ 4000:1** on ingestion path
- **Read-heavy on query path**: Hot data serves 95% of dashboard queries

### Storage Estimation
| Tier | Retention | Events | Avg Event Size | Raw Size/Day | Compressed (3×) | Total |
|------|-----------|--------|----------------|--------------|-----------------|-------|
| **Hot (SSD/NVMe)** | 7 days | 700B | 500 bytes | 350 TB | 117 TB | **819 TB** |
| **Warm (HDD/Object)** | 90 days | 9T | 500 bytes | 4.5 PB | 1.5 PB | **13.5 PB** |
| **Cold (S3/Glacier)** | 7 years | 255T | 500 bytes | 127 PB | 42 PB | **294 PB** |

**Notes:**
- Event size: 500 bytes avg (JSON with 20 dimensions + 5 measures)
- Compression: 3× typical for columnar (ZSTD/LZ4)
- Hot tier: 7 days × 117 TB/day = 819 TB (NVMe/SSD)
- Warm tier: 83 days × 1.5 PB/day = 124.5 PB (HDD/S3 Standard-IA)
- Cold tier: 7 years × 42 PB/day = 106 PB (S3 Glacier Deep Archive)

### Bandwidth Estimation
| Direction | Calculation | Value |
|-----------|-------------|-------|
| **Ingress (ingestion)** | 10M events/sec × 500 bytes | **5 GB/sec (40 Gbps)** |
| **Egress (queries)** | 2.5K qps × 100 KB avg result | **250 MB/sec (2 Gbps)** |
| **Inter-node (processing)** | 10M events × 2× (shuffle) | **10 GB/sec (80 Gbps)** |
| **Cross-AZ replication** | 3× replication factor | **15 GB/sec (120 Gbps)** |

### Key Observations
1. **Ingestion is the bottleneck** — 40 Gbps sustained, 10M events/sec requires partitioned, parallel ingest
2. **Hot storage must be NVMe/SSD** — 819 TB for 7 days; HDD cannot meet 500ms p99 latency
3. **Columnar compression critical** — 3× reduces hot tier from 2.4 PB to 819 TB
4. **Query concurrency manageable** — 2.5K qps is low vs ingestion; optimize for write path
5. **Tiered storage mandatory** — 300+ PB total requires automated lifecycle

---

## 4. API Design

### API Endpoints

#### Ingestion APIs
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/events` | Single event ingest (JSON) |
| `POST` | `/v1/events/batch` | Batch ingest (up to 1000 events) |
| `POST` | `/v1/events/avro` | Avro-encoded batch (high throughput) |
| `GET` | `/v1/health` | Health check for load balancers |

#### Query APIs
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/query` | Execute SQL query (sync, ≤ 30s) |
| `POST` | `/v1/query/async` | Submit long-running query (returns job ID) |
| `GET` | `/v1/query/{job_id}` | Poll async query status/results |
| `GET` | `/v1/query/{job_id}/results` | Stream results (Arrow/CSV/JSON) |
| `POST` | `/v1/query/explain` | Query plan without execution |

#### Dashboard / Real-time APIs
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/dashboards/{id}/data` | Pre-aggregated dashboard data (cached) |
| `GET` | `/v1/realtime/{metric}` | WebSocket/SSE for live metric updates |
| `POST` | `/v1/dashboards` | Create dashboard definition |
| `GET` | `/v1/dashboards/{id}` | Get dashboard config |

#### Alerting APIs
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/alerts` | Create alert rule |
| `GET` | `/v1/alerts` | List alert rules |
| `PUT` | `/v1/alerts/{id}` | Update alert rule |
| `DELETE` | `/v1/alerts/{id}` | Delete alert rule |
| `GET` | `/v1/alerts/{id}/history` | Alert firing history |

#### Schema / Metadata APIs
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/schemas` | Register schema (Avro/Protobuf) |
| `GET` | `/v1/schemas/{subject}/versions/latest` | Get latest schema |
| `POST` | `/v1/schemas/{subject}/compatibility` | Check compatibility |
| `GET` | `/v1/tables` | List queryable tables/views |
| `GET` | `/v1/tables/{name}/schema` | Get table schema |

#### Tenant / Admin APIs
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/tenants` | Create tenant |
| `PUT` | `/v1/tenants/{id}/quotas` | Set ingestion/query quotas |
| `GET` | `/v1/tenants/{id}/usage` | Current usage stats |

### Request / Response Examples

**Ingest Single Event**
```http
POST /v1/events
Authorization: Bearer <token>
Content-Type: application/json
X-Tenant-ID: tenant_123
Idempotency-Key: <uuid>  # Optional, for exactly-once

{
  "event_type": "purchase",
  "timestamp": "2026-01-15T10:30:00.123Z",
  "dimensions": {
    "user_id": "user_456",
    "country": "US",
    "device": "ios",
    "channel": "organic"
  },
  "measures": {
    "revenue_usd": 29.99,
    "items_count": 2
  }
}
```

**Response (202 Accepted)**
```json
{
  "status": "accepted",
  "event_id": "evt_abc123",
  "ingestion_time": "2026-01-15T10:30:00.125Z"
}
```

**Query Request**
```http
POST /v1/query
Authorization: Bearer <token>
Content-Type: application/json
X-Tenant-ID: tenant_123

{
  "sql": "SELECT country, SUM(revenue_usd) as total_revenue, COUNT(DISTINCT user_id) as unique_users FROM events WHERE event_type = 'purchase' AND timestamp >= NOW() - INTERVAL '1 HOUR' GROUP BY country ORDER BY total_revenue DESC LIMIT 20",
  "format": "json",
  "timeout_ms": 30000
}
```

**Query Response**
```json
{
  "query_id": "qry_xyz789",
  "status": "success",
  "execution_time_ms": 142,
  "rows_scanned": 847291,
  "bytes_scanned": 42364512,
  "data": [
    {"country": "US", "total_revenue": 1245890.50, "unique_users": 45210},
    {"country": "GB", "total_revenue": 342156.75, "unique_users": 12890},
    ...
  ],
  "meta": {
    "freshness_ms": 1200,
    "cache_hit": false
  }
}
```

### Authentication / Authorization
- **Authentication**: OAuth2/OIDC with JWT access tokens (short-lived, 15 min)
- **Authorization**: RBAC with roles: `tenant_admin`, `analyst`, `viewer`, `ingestion_client`
- **Tenant isolation**: `X-Tenant-ID` header validated against token claims; cross-tenant queries rejected
- **API keys**: For server-to-server ingestion (rotated, scoped to tenant)

### Pagination / Filtering
- **Cursor-based pagination** for large result sets: `next_cursor` in response
- **Time-range filtering** mandatory on all queries (prevents full scans)
- **Limit enforcement**: Max 100K rows per query; larger exports use async API

### Idempotency
- **Ingestion**: Client-provided `Idempotency-Key` (UUID) deduplicated within 24h window
- **Exactly-once**: Enabled per-event-type via schema registry; uses transactional sink
- **Query**: Read-only, naturally idempotent

### Error Handling
| HTTP Code | Scenario | Retryable |
|-----------|----------|-----------|
| `400` | Invalid JSON, schema validation failure | No |
| `401` | Invalid/expired token | No (refresh token) |
| `403` | Insufficient permissions, quota exceeded | No |
| `413` | Payload too large (> 10MB) | No (use batch) |
| `429` | Rate limited (per-tenant quota) | Yes (exponential backoff) |
| `500` | Internal error | Yes |
| `503` | Service overloaded / maintenance | Yes |
| `504` | Query timeout | Yes (increase timeout or use async) |

---

## 5. Data Model & Database Design

### Core Entities

```mermaid
erDiagram
    EVENT ||--o{ EVENT_DIMENSION : has
    EVENT ||--o{ EVENT_MEASURE : has
    EVENT }|--|| TENANT : belongs_to
    EVENT }|--|| EVENT_TYPE : classified_as
    EVENT_TYPE ||--o{ SCHEMA_VERSION : has
    TENANT ||--o{ QUOTA : has
    TENANT ||--o{ USER : has
    ALERT_RULE }|--|| TENANT : belongs_to
    ALERT_RULE ||--o{ ALERT_EVALUATION : triggers
    DASHBOARD }|--|| TENANT : belongs_to
    DASHBOARD ||--o{ DASHBOARD_WIDGET : contains
```

### Entity Definitions

| Entity | Description | Key Fields |
|--------|-------------|------------|
| **Event** | Immutable fact record | `event_id` (UUID), `tenant_id`, `event_type`, `timestamp`, `ingestion_time` |
| **EventDimension** | Categorical attributes for grouping/filtering | `event_id`, `name`, `value` (string) |
| **EventMeasure** | Numerical values for aggregation | `event_id`, `name`, `value` (double) |
| **EventType** | Logical event category with schema | `type_name`, `tenant_id`, `schema_version`, `description` |
| **SchemaVersion** | Avro/Protobuf schema with compatibility | `schema_id`, `subject`, `version`, `schema_def`, `compatibility` |
| **Tenant** | Multi-tenant isolation boundary | `tenant_id`, `name`, `tier`, `created_at` |
| **Quota** | Per-tenant resource limits | `tenant_id`, `ingress_mbps`, `query_qps`, `storage_tb` |
| **AlertRule** | Threshold/ML-based alert definition | `rule_id`, `tenant_id`, `sql`, `condition`, `severity`, `webhook_url` |
| **Dashboard** | Collection of widgets | `dashboard_id`, `tenant_id`, `name`, `layout_json`, `refresh_interval_sec` |

### Database Selection & Justification

| Data Type | Technology | Rationale |
|-----------|------------|-----------|
| **Event Stream (Ingestion Buffer)** | **Apache Kafka / Amazon MSK** | Durable, ordered, replayable log; 10M events/sec; exactly-once via transactions; retention 7 days |
| **Stream Processing State** | **Apache Flink (RocksDB backend)** | Keyed state for windowed aggregations; exactly-once checkpoints; scalable to TB state |
| **Hot Storage (Sub-second queries)** | **ClickHouse / Apache Druid** | Columnar, vectorized execution, materialized views, TTL merges; 500ms p99 on 100M rows |
| **Warm Storage (Seconds latency)** | **ClickHouse (tiered) / Apache Iceberg on S3** | Same engine, older partitions on S3 Standard-IA; partition pruning |
| **Cold Storage (Compliance/ML)** | **Apache Iceberg / Parquet on S3 Glacier** | Open table format, schema evolution, time travel, cheap archival |
| **Metadata / Catalog** | **PostgreSQL (RDS/Aurora)** | ACID for schemas, tenants, quotas, alerts, dashboards; low write volume |
| **Real-time Cache** | **Redis Cluster (ElastiCache)** | Dashboard pre-aggregations, session counters, rate limiting, < 1ms latency |
| **Search / Logs (Out of scope)** | **OpenSearch / Elasticsearch** | Raw event search, debugging (separate platform) |

### Schema Design (ClickHouse / Druid)

#### Hot Table: `events_hot` (MergeTree family)
```sql
CREATE TABLE events_hot (
    event_id        UUID,
    tenant_id       UInt64,
    event_type      LowCardinality(String),
    timestamp       DateTime64(3),
    ingestion_time  DateTime64(3),
    -- Dimensions as separate columns for compression
    user_id         String,
    country         LowCardinality(String),
    device          LowCardinality(String),
    channel         LowCardinality(String),
    -- Measures
    revenue_usd     Float64,
    items_count     UInt32,
    latency_ms      UInt32,
    -- Dynamic dimensions (sparse) as Map
    dimensions      Map(String, String),
    measures        Map(String, Float64)
) ENGINE = MergeTree()
PARTITION BY (tenant_id, toDate(timestamp))
ORDER BY (tenant_id, event_type, timestamp, user_id)
TTL timestamp + INTERVAL 7 DAY TO VOLUME 'warm', timestamp + INTERVAL 90 DAY TO VOLUME 'cold'
SETTINGS index_granularity = 8192, min_bytes_for_wide_part = 0;
```

#### Materialized Views for Pre-aggregation
```sql
-- Hourly rollup per tenant/event_type/country
CREATE MATERIALIZED VIEW events_hourly_mv
ENGINE = SummingMergeTree()
PARTITION BY (tenant_id, toDate(hour))
ORDER BY (tenant_id, event_type, country, hour)
AS SELECT
    tenant_id,
    event_type,
    country,
    toStartOfHour(timestamp) AS hour,
    COUNT() AS event_count,
    SUM(revenue_usd) AS total_revenue,
    UNIQ(user_id) AS unique_users,
    QUANTILE(0.50)(latency_ms) AS p50_latency,
    QUANTILE(0.95)(latency_ms) AS p95_latency,
    QUANTILE(0.99)(latency_ms) AS p99_latency
FROM events_hot
GROUP BY tenant_id, event_type, country, hour;
```

#### Warm Table: `events_warm` (Iceberg on S3)
```sql
-- Same schema, partitioned by month, stored on S3 Standard-IA
CREATE TABLE events_warm (
    -- same columns
) ENGINE = Iceberg('s3://analytics-warm/tenant_{tenant_id}/events/')
PARTITION BY (tenant_id, toYYYYMM(timestamp))
ORDER BY (tenant_id, event_type, timestamp);
```

### Indexing Strategy
| Index Type | Columns | Purpose |
|------------|---------|---------|
| **Primary Key (MergeTree)** | `(tenant_id, event_type, timestamp, user_id)` | Partition pruning, time-range + tenant + type filtering |
| **Skip Index (Bloom)** | `user_id`, `session_id` | Point lookups, funnel analysis |
| **Skip Index (MinMax)** | `revenue_usd`, `latency_ms` | Range filters on measures |
| **Inverted Index** | `dimensions` (Map) | Ad-hoc filter on sparse dimensions |
| **Materialized View** | Pre-aggregated rollups | Dashboard queries, alerting (avoid raw scans) |

### Partitioning / Sharding
| Layer | Strategy | Details |
|-------|----------|---------|
| **Kafka** | Partition by `tenant_id` + `event_type` hash | 1000 partitions; ensures ordering per tenant+type; parallel consumers |
| **Flink** | KeyBy `tenant_id` + `event_type` | Matches Kafka partitioning; local state per key |
| **ClickHouse** | Shard by `tenant_id` (consistent hash) | 10 shards × 3 replicas; tenant isolation; linear scale |
| **ClickHouse** | Partition by `(tenant_id, toDate(timestamp))` | Daily partitions; TTL moves to warm/cold; fast drops |
| **Redis** | Hash slot by `tenant_id` | 16384 slots; cluster mode; tenant isolation |

### Data Lifecycle
| Tier | Retention | Storage Class | Transition Trigger | Query Latency |
|------|-----------|---------------|-------------------|---------------|
| **Hot** | 0-7 days | NVMe SSD (local or EBS gp3) | Immediate on ingest | < 500ms |
| **Warm** | 7-90 days | S3 Standard-IA / ClickHouse tiered | TTL merge (automatic) | 1-5 seconds |
| **Cold** | 90 days - 7 years | S3 Glacier Instant Retrieval → Deep Archive | TTL merge + Iceberg snapshot | Minutes |
| **Deleted** | > 7 years | — | Compliance job (manual approval) | — |

**GDPR/CCPA**: Per-tenant `DELETE FROM events_hot WHERE user_id = ?` supported via `FINAL` modifier; async mutation.

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph Producers["Event Producers"]
        SDK[Mobile/Web SDKs]
        SVC[Backend Services]
        IOT[IoT Gateways]
        KAFKA_PROD[Kafka Producers]
    end

    subgraph Ingestion["Ingestion Layer"]
        LB[Load Balancer]
        GW[API Gateway\nRate Limit, Auth, Schema Validation]
        KAFKA[Apache Kafka / MSK\nPartitioned Log Buffer]
    end

    subgraph Processing["Stream Processing Layer"]
        FLINK[Apache Flink Cluster\nEvent-time, Watermarks, Windows]
        STATE[(RocksDB State Backend\nKeyed State + Timers)]
        ENRICH[Enrichment Service\nDimension Lookups]
    end

    subgraph Storage["Tiered Storage"]
        HOT[(Hot Store\nClickHouse / Druid\nNVMe, 7 days)]
        WARM[(Warm Store\nClickHouse + S3-IA\nIceberg, 90 days)]
        COLD[(Cold Store\nIceberg/Parquet on S3\nGlacier, 7 years)]
    end

    subgraph Query["Query & Serving Layer"]
        QE[Query Engine\nSQL Parser, Planner, Optimizer]
        CACHE[(Redis Cluster\nPre-aggregated Dashboards)]
        DASH[Dashboard Service\nWebSocket/SSE]
        ALERT[Alerting Engine\nContinuous Evaluation]
    end

    subgraph Metadata["Metadata & Control Plane"]
        CATALOG[(PostgreSQL\nSchemas, Tenants, Quotas)]
        SCHEMA[Schema Registry\nAvro/Protobuf, Compatibility]
        QUOTA[Quota Manager\nToken Bucket per Tenant]
    end

    subgraph Export["Data Export"]
        CDC[CDC Connector\nDebezium / Flink CDC]
        LAKE[(Data Lake\nS3 / Parquet / Iceberg)]
    end

    Producers --> LB
    LB --> GW
    GW --> KAFKA
    KAFKA --> FLINK
    FLINK --> STATE
    FLINK --> ENRICH
    FLINK --> HOT
    FLINK --> WARM
    HOT --> WARM
    WARM --> COLD
    HOT --> QE
    WARM --> QE
    COLD --> QE
    QE --> CACHE
    QE --> DASH
    QE --> ALERT
    GW --> CATALOG
    GW --> SCHEMA
    GW --> QUOTA
    FLINK --> CATALOG
    CDC --> HOT
    CDC --> LAKE

    style HOT fill:#e8f5e9,stroke:#2e7d32
    style WARM fill:#fff3e0,stroke:#ef6c00
    style COLD fill:#f3e5f5,stroke:#7b1fa2
    style KAFKA fill:#e3f2fd,stroke:#1565c0
    style FLINK fill:#fce4ec,stroke:#c2185b
```

### AWS-Specific Architecture Diagram

```mermaid
graph TB
    subgraph Producers["Event Producers"]
        SDK[Mobile/Web SDKs]
        SVC[Backend Services\nECS/EKS/Lambda]
        IOT[IoT Core / Greengrass]
        KINESIS_PROD[Kinesis Producer Library]
    end

    subgraph Edge["Edge & Ingestion"]
        CF[CloudFront\nTLS Termination, WAF]
        ALB[Application Load Balancer\nCross-AZ]
        APIGW[API Gateway REST/HTTP\nAuth, Rate Limit, Schema Validation]
        KINESIS[Kinesis Data Streams\n1000 Shards, Enhanced Fan-out]
        MSK[Amazon MSK\nKafka Compatible, 3-AZ]
    end

    subgraph Processing["Stream Processing"]
        EMR_FLINK[EMR Serverless / EKS\nFlink 1.18+\nEvent-time, Watermarks, Checkpoints]
        FLINK_STATE[(EBS gp3 / Instance Store\nRocksDB State Backend)]
        LAMBDA_ENRICH[Lambda Functions\nDimension Enrichment\nDynamoDB Lookups]
    end

    subgraph Storage["Tiered Analytics Storage"]
        CH_HOT[ClickHouse on EKS/EC2\nNVMe Instance Store (i3en)\n7-day Hot Tier]
        CH_WARM[ClickHouse Tiered Storage\nS3 Standard-IA\n90-day Warm Tier]
        ICEBERG_COLD[Apache Iceberg on S3\nGlacier Instant Retrieval → Deep Archive\n7-year Cold Tier]
    end

    subgraph Query["Query & Serving"]
        CH_QUERY[ClickHouse Query Layer\nDistributed Tables, MergeTree]
        REDIS[ElastiCache Redis Cluster\nDashboard Cache, Session State]
        QUICKSIGHT[Amazon QuickSight\nDashboards, Embedded Analytics]
        LAMBDA_QUERY[Lambda / Fargate\nAsync Query Execution, Export]
    end

    subgraph Alerting["Alerting & Real-time"]
        EVENTBRIDGE[EventBridge\nAlert Evaluation Events]
        STEPFN[Step Functions\nAlert Workflow, Escalation]
        SNS[SNS Topics\nPagerDuty, Slack, Email]
        CW[CloudWatch Metrics/Alarms\nInfrastructure Health]
    end

    subgraph Metadata["Metadata & Control Plane"]
        AURORA[Aurora PostgreSQL\nSchemas, Tenants, Quotas, Alerts]
        GLUE[Glue Schema Registry\nAvro/Protobuf, Compatibility]
        SECRETS[Secrets Manager\nAPI Keys, DB Credentials]
        PARAM[Parameter Store\nConfig, Feature Flags]
    end

    subgraph Observability["Observability"]
        XRAY[X-Ray\nDistributed Tracing]
        CW_LOGS[CloudWatch Logs\nStructured JSON Logs]
        CW_METRICS[CloudWatch Metrics\nCustom Business Metrics]
        GRAFANA[Grafana / Managed Prometheus\nDashboards, Alerting]
    end

    subgraph Export["Data Lake Export"]
        KINESIS_FIREHOSE[Kinesis Data Firehose\nParquet, Partitioned by Hour]
        S3_LAKE[S3 Data Lake\nIceberg Tables, Athena/Redshift Spectrum]
    end

    Producers --> CF
    CF --> ALB
    ALB --> APIGW
    APIGW --> KINESIS
    APIGW --> MSK
    KINESIS --> EMR_FLINK
    MSK --> EMR_FLINK
    EMR_FLINK --> FLINK_STATE
    EMR_FLINK --> LAMBDA_ENRICH
    EMR_FLINK --> CH_HOT
    EMR_FLINK --> CH_WARM
    CH_HOT --> CH_WARM
    CH_WARM --> ICEBERG_COLD
    CH_HOT --> CH_QUERY
    CH_WARM --> CH_QUERY
    ICEBERG_COLD --> CH_QUERY
    CH_QUERY --> REDIS
    CH_QUERY --> QUICKSIGHT
    CH_QUERY --> LAMBDA_QUERY
    CH_QUERY --> EVENTBRIDGE
    EVENTBRIDGE --> STEPFN
    STEPFN --> SNS
    APIGW --> AURORA
    APIGW --> GLUE
    APIGW --> SECRETS
    EMR_FLINK --> AURORA
    EMR_FLINK --> XRAY
    EMR_FLINK --> CW_LOGS
    EMR_FLINK --> CW_METRICS
    EMR_FLINK --> KINESIS_FIREHOSE
    KINESIS_FIREHOSE --> S3_LAKE

    style CH_HOT fill:#e8f5e9,stroke:#2e7d32
    style CH_WARM fill:#fff3e0,stroke:#ef6c00
    style ICEBERG_COLD fill:#f3e5f5,stroke:#7b1fa2
    style KINESIS fill:#e3f2fd,stroke:#1565c0
    style MSK fill:#e3f2fd,stroke:#1565c0
    style EMR_FLINK fill:#fce4ec,stroke:#c2185b
    style REDIS fill:#fff8e1,stroke:#f57f17
    style QUICKSIGHT fill:#e0f2f1,stroke:#00695c
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | TLS termination, auth (JWT/OIDC), rate limiting, schema validation, request routing | Kong / AWS API Gateway / Envoy |
| **Kafka / Kinesis** | Durable, partitioned event buffer; replay for reprocessing; exactly-once source | Apache Kafka (MSK) / Kinesis Data Streams |
| **Flink Cluster** | Event-time processing, watermarks, windowed aggregations, joins, enrichment, exactly-once sinks | Apache Flink on EMR Serverless / EKS |
| **RocksDB State** | Keyed operator state (windows, sessions, joins); incremental checkpoints to S3 | Embedded in Flink TaskManagers |
| **ClickHouse (Hot)** | Sub-second analytical queries on recent data; materialized views; TTL merges | ClickHouse on EKS/EC2 (i3en NVMe) |
| **ClickHouse (Warm)** | Same engine, older partitions on S3 Standard-IA; partition pruning | ClickHouse Tiered Storage |
| **Iceberg on S3** | Open table format for cold data; schema evolution; time travel; Athena/Redshift Spectrum | S3 + Iceberg + Glue Catalog |
| **Redis Cluster** | Pre-aggregated dashboard caches, session counters, rate limiting, < 1ms latency | ElastiCache Redis Cluster Mode |
| **Query Engine** | SQL parsing, planning, optimization, federated execution across tiers | ClickHouse distributed queries + custom router |
| **Dashboard Service** | Widget definitions, real-time updates (WebSocket/SSE), embedding | Custom + QuickSight |
| **Alerting Engine** | Continuous SQL evaluation, stateful alerting, escalation, notification routing | Flink SQL + Step Functions + SNS |
| **Schema Registry** | Avro/Protobuf schema storage, compatibility checks (BACKWARD/FORWARD/FULL) | Confluent Schema Registry / AWS Glue |
| **Metadata DB** | Tenants, quotas, alert rules, dashboards, users, audit logs | Aurora PostgreSQL |
| **CDC Export** | Change data capture from hot store to data lake (Parquet/Iceberg) | Flink CDC / Debezium → Kinesis Firehose → S3 |

### Communication Patterns

| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| Producer → Ingestion | Async, fire-and-forget | HTTP/2, gRPC, Kafka Producer API | < 50ms (p99) |
| Ingestion → Kafka | Async, buffered | Kafka Protocol (TCP) | < 10ms |
| Kafka → Flink | Pull-based, consumer groups | Kafka Protocol | Continuous |
| Flink → State | Local embedded | RocksDB (local) | < 1ms |
| Flink → Enrichment | Async I/O (lookup join) | gRPC / HTTP | < 50ms (p99) |
| Flink → ClickHouse | Batch inserts (async) | ClickHouse HTTP / Native | < 500ms batch |
| Query → ClickHouse | Synchronous | HTTP / Native Protocol | < 500ms (hot) |
| Query → Redis | Synchronous | RESP3 | < 5ms |
| Dashboard → Client | Push (WebSocket/SSE) | WebSocket / SSE | < 100ms |
| Alert → Notification | Async, fire-and-forget | HTTP Webhook / SNS | < 1s |

### Request / Data Flow

#### 1. Event Ingestion Flow
```
Producer → API Gateway (auth, rate limit, schema validate)
    → Kafka/Kinesis (partitioned by tenant+type)
    → ACK to producer (202 Accepted)
```
- **Latency**: < 50ms p99
- **Throughput**: 10M events/sec via partitioned topics + producer batching

#### 2. Stream Processing Flow
```
Kafka → Flink Source (event-time, watermarks)
    → KeyBy(tenant_id, event_type)
    → Window Operators (tumbling/sliding/session)
    → Enrichment (async lookup: Redis/DynamoDB for dimensions)
    → Aggregation (SummingMergeTree-compatible pre-aggregates)
    → Sink: ClickHouse (batch, exactly-once via 2PC or idempotent writes)
    → Sink: Redis (pre-aggregated dashboard counters)
```
- **Latency**: < 2s end-to-end (watermark + window + sink)
- **Exactly-once**: Flink checkpoints + transactional ClickHouse sink / idempotent deduplication

#### 3. Query Flow (Dashboard)
```
Client → API Gateway → Query Router
    → Check Redis cache (pre-aggregated)
    → If miss: ClickHouse distributed query (hot → warm fallback)
    → Return results + cache in Redis (TTL = refresh interval)
```
- **Latency**: < 500ms p99 (hot), < 5s (warm)

#### 4. Ad-hoc Query Flow
```
Analyst → API Gateway → Query Router
    → Parse/Validate SQL → Optimize (partition pruning, predicate pushdown)
    → Execute on ClickHouse (distributed)
    → Stream results (Arrow/JSON)
```
- **Latency**: < 5s p99 for < 100M rows scanned

#### 5. Alerting Flow
```
Flink SQL (continuous) → EventBridge (alert state changes)
    → Step Functions (evaluation, deduplication, escalation)
    → SNS → PagerDuty / Slack / Email
```
- **Latency**: < 30s from threshold breach to notification

### Technology Choices Justification

| Decision | Chosen | Alternatives Considered | Why Rejected |
|----------|--------|------------------------|--------------|
| **Event Log** | Kafka (MSK) | Kinesis, Pulsar, Redpanda | Kafka: mature exactly-once, ecosystem, replay, tiered storage (KIP-405). Kinesis: lower throughput/shard, no replay beyond 365 days. |
| **Stream Processor** | Flink | Spark Structured Streaming, Kafka Streams, RisingWave | Flink: true event-time, watermarks, large state (RocksDB), exactly-once, savepoints. Spark: micro-batch, higher latency. Kafka Streams: embedded, no SQL, limited state. |
| **Hot OLAP** | ClickHouse | Druid, Apache Pinot, Trino, Snowflake | ClickHouse: vectorized, MergeTree, materialized views, TTL, cost-effective on NVMe. Druid: better for high-cardinality dims but heavier ops. Pinot: similar but smaller community. Trino: federation, not storage. Snowflake: expensive, not real-time. |
| **Warm/Cold Format** | Iceberg on S3 | Delta Lake, Hudi, Parquet partitions | Iceberg: hidden partitioning, time travel, schema evolution, broad engine support (Flink, Spark, Trino, ClickHouse). |
| **Cache** | Redis Cluster | Memcached, KeyDB, Dragonfly | Redis: data structures (sorted sets for top-K), pub/sub, Lua scripting, Cluster mode. |
| **Metadata** | Aurora PostgreSQL | DynamoDB, CockroachDB, etcd | PostgreSQL: ACID, SQL, JSONB, mature, low write volume. DynamoDB: no transactions across entities. |
| **Schema Registry** | Glue Schema Registry | Confluent, Apicurio | Glue: integrated with AWS, free tier, supports Avro/Protobuf/JSON. |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Event Ingestion to Query Visibility

```mermaid
sequenceDiagram
    participant Producer
    participant APIGW as API Gateway
    participant Kafka
    participant Flink
    participant CH as ClickHouse Hot
    participant Redis
    participant Client

    Producer->>APIGW: POST /v1/events (JSON + Idempotency-Key)
    APIGW->>APIGW: Validate JWT, Rate Limit, Schema Check
    APIGW->>Kafka: Produce (partition: hash(tenant, type))
    Kafka-->>APIGW: ACK (acks=all, min.insync=2)
    APIGW-->>Producer: 202 Accepted {event_id, ingestion_time}

    Kafka->>Flink: Consume (consumer group, exactly-once)
    Flink->>Flink: Assign Event Time, Generate Watermark
    Flink->>Flink: KeyBy(tenant, event_type)
    Flink->>Flink: Tumbling Window (1 min) + Aggregation
    Flink->>Flink: Async Enrichment (dimension lookups)
    Flink->>CH: Batch Insert (pre-aggregated rows)
    Flink->>Redis: INCRBY / ZINCRBY (dashboard counters)
    Flink->>Flink: Checkpoint (S3) + Commit Kafka Offsets

    Client->>APIGW: GET /v1/realtime/metric?tenant=X
    APIGW->>Redis: GET pre-aggregated
    Redis-->>APIGW: Cached value (freshness < 2s)
    APIGW-->>Client: WebSocket push / SSE
```

**Key Timings:**
| Stage | Latency (p99) | Notes |
|-------|---------------|-------|
| Producer → Kafka ACK | 30ms | Async produce, batch.size=64KB, linger.ms=5 |
| Kafka → Flink Process | 500ms | Watermark delay (allowed lateness 60s) |
| Flink Window Close | 100ms | Tumbling 1-min, emit on watermark |
| Flink → ClickHouse | 200ms | Batch insert (1000 rows, async) |
| Flink → Redis | 10ms | Pipeline, async |
| **Total Ingest → Queryable** | **~1.5s** | Meets 2s SLA |

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent Ingestion** | Kafka partitions = parallelism unit; producer `partition.key = tenant_id + event_type` ensures ordering per key; Flink `KeyBy` matches |
| **Concurrent Queries** | ClickHouse distributed query execution; max concurrent queries per tenant enforced by quota manager |
| **Concurrent Alert Evaluation** | Flink continuous SQL (one operator per rule); Step Functions for orchestration (concurrency limit per tenant) |
| **Schema Evolution** | Schema Registry compatibility check (BACKWARD default); Flink uses latest schema for deserialization; ClickHouse `ALTER TABLE ADD COLUMN` for new fields |
| **Tenant Isolation** | Separate Kafka consumer groups per tenant tier; ClickHouse shard by tenant; Redis hash slots by tenant; Quota enforcement at API Gateway |

### Consistency Model

| Data Path | Consistency | Mechanism |
|-----------|-------------|-----------|
| **Critical Metrics (Revenue, Billing)** | **Exactly-once, Strong** | Flink 2PC sink (ClickHouse transactional) + Kafka transactions + Idempotency-Key deduplication |
| **Operational Metrics (Counters, Gauges)** | **Eventual (≤ 2s)** | Flink at-least-once + ClickHouse `ReplacingMergeTree` deduplication on `event_id` |
| **Dashboard Pre-aggregates** | **Eventual (≤ 2s)** | Redis `INCRBY` (atomic); Flink checkpoints ensure no double-count on restart |
| **Ad-hoc Queries** | **Read Committed** | ClickHouse `MergeTree` (no MVCC); queries see committed parts only |
| **Schema Changes** | **Eventual** | Schema Registry compatibility; Flink rolling upgrade with savepoint; ClickHouse `ALTER` async |

### Caching Strategy

| Cache Layer | What | TTL | Invalidation | Consistency |
|-------------|------|-----|--------------|-------------|
| **Redis (Dashboard)** | Pre-aggregated counters (hourly/daily rollups) | = Dashboard refresh interval (30-300s) | Auto-expiry; Flink writes new values | Eventual (Flink → Redis async) |
| **Redis (Session/Rate Limit)** | Token buckets, session counters | Configurable (1h-24h) | TTL expiry | Strong (Redis atomic ops) |
| **ClickHouse Query Cache** | Query result cache (optional) | 60s | LRU + TTL | Eventual (stale reads possible) |
| **API Gateway Response Cache** | Schema metadata, tenant config | 5 min | Invalidation on update | Eventual |
| **Client SDK Buffer** | Local batch buffer | 5s or 1000 events | Flush on timeout/size | At-least-once (retry with idempotency key) |

**Cache Stampede Prevention**: Random jitter on TTL (TTL ± 10%); Redis `SETNX` for recomputation lock.

### Asynchronous Processing

| Queue/Stream | Purpose | Consumer | Retry/DLQ |
|--------------|---------|----------|-----------|
| **Kafka (Ingestion)** | Event buffer, replay | Flink | N/A (replay from offset) |
| **Kafka (Dead Letter)** | Invalid schema, poison pills | DLQ Consumer (Lambda) | Manual replay after fix |
| **Kinesis Firehose** | CDC export to Data Lake | S3 (auto) | Automatic retry, then DLQ |
| **SQS (Alert Notifications)** | Webhook delivery | Lambda (Step Functions) | Exponential backoff (max 5), then DLQ |
| **Redis Streams (Internal)** | Inter-service events (cache invalidation) | Consumers | Max retries 3, then log |

**Ordering Guarantees**: Per `tenant_id + event_type` (Kafka partition key). Cross-type ordering not guaranteed.

### Failure Scenarios & Recovery

| Failure | Detection | Recovery | RTO | RPO |
|---------|-----------|----------|-----|-----|
| **API Gateway AZ Outage** | ALB health checks, CloudWatch | Route53 failover to healthy AZ | < 30s | 0 (stateless) |
| **Kafka Broker Loss** | MSK monitoring, ISR shrink | ISR promotion, replica fetch | < 60s | 0 (acks=all, min.insync=2) |
| **Flink TaskManager Crash** | Heartbeat timeout, YARN/K8s | Restart from latest checkpoint (S3) | 1-5 min | 0 (exactly-once checkpoint) |
| **ClickHouse Node Failure** | Keeper/ZooKeeper, replica lag | Replica promotion, data fetch from healthy | < 2 min | 0 (3x replication) |
| **Redis Node Failure** | ElastiCache auto-failover | Replica promotion, slot migration | < 30s | < 1s (async replication) |
| **Network Partition** | Health checks, quorum loss | Majority partition continues; minority pauses | Depends | 0 (strong consistency) |
| **Schema Incompatibility** | Registry check on produce | Reject at API Gateway (400); alert producer | Immediate | 0 |
| **Data Corruption (ClickHouse)** | Checksum mismatch, query errors | `SYSTEM REPAIR`, restore from replica | Hours | 0 (replica) |
| **Accidental Data Deletion** | Audit log, Iceberg time travel | Iceberg `ROLLBACK TO SNAPSHOT` | Minutes | 0 (snapshot) |

### Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **Kafka Ingress Throughput** | Producer latency ↑, `queue.time` ↑ | Add partitions; increase `batch.size`, `linger.ms`; compress (ZSTD); use Kinesis enhanced fan-out |
| **Flink State Size** | Checkpoint duration ↑, RocksDB compaction ↑ | Incremental checkpoints; TTL on state; unaligned checkpoints; larger TM heap |
| **Flink Watermark Lag** | Event-time lag ↑, late events ↑ | Increase allowed lateness; side outputs for late events; monitor `currentProcessingTime - watermark` |
| **ClickHouse Insert Throughput** | `Insert` queue ↑, merge lag ↑ | Batch inserts (1000+ rows); `async_insert=1`; `wait_for_async_insert=0`; tune `max_insert_block_size` |
| **ClickHouse Merge Lag** | `SELECT` latency ↑, `parts` count ↑ | Tune `merge_max_block_size`; `ttl_only_drop_parts=1`; dedicated merge threads |
| **Hot Key (Celebrity Tenant)** | One tenant dominates resources | Tenant-aware scheduling; per-tenant quotas; separate Flink job for large tenants; consistent hashing |
| **Query Concurrency** | Queue wait ↑, memory pressure ↑ | Query queue with priorities; result cache; read replicas; limit concurrent per tenant |
| **Redis Memory** | Eviction rate ↑, latency ↑ | Cluster mode (sharding); TTL on all keys; `allkeys-lfu` eviction; separate clusters per tier |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **API Gateway** | HPA (CPU > 70%, RPS > 10K/pod) | K8s HPA / ALB target tracking |
| **Kafka / MSK** | Add partitions (max 100K/cluster); add brokers | Partition count ceiling; broker CPU/disk |
| **Kinesis** | Split/merge shards (API) | `IncomingBytes` > 80% of shard limit |
| **Flink** | Increase parallelism (savepoint + rescale); add TaskManagers | `checkpointDuration` > 60s; `heapUsage` > 80%; backpressure |
| **ClickHouse** | Add shards (rebalance via `RESHARD`); add replicas | Query latency p99 > 500ms; insert queue > 1000 |
| **Redis** | Add shards (Cluster mode); `RESHARDING` | Memory > 80%; CPU > 70% |
| **Aurora** | Read replicas (auto-scale); storage auto-scale | Connections > 80% max; replica lag > 1s |

**Scaling Limits:**
- Kafka: 100K partitions/cluster (add clusters beyond)
- Flink: 10K parallelism (key groups); state backend I/O bound
- ClickHouse: 100+ shards practical; distributed query coordination overhead
- Redis: 1000 nodes (16384 slots); proxy-assisted for larger

### Load Balancing

| Layer | Strategy | Algorithm |
|-------|----------|-----------|
| **External (Client → API)** | ALB + Route 53 Latency-based | Round-robin (ALB) + Geo DNS |
| **Internal (API → Kafka)** | Producer partitioner | `hash(tenant_id + event_type) % partitions` |
| **Flink → ClickHouse** | ClickHouse distributed table | `shard_key = tenant_id` (consistent hash) |
| **Query Router** | Custom (tenant-aware) | Least connections + tenant affinity |
| **Redis** | Cluster client (slot map) | `CRC16(key) % 16384` |

### Fault Tolerance

| Component | Redundancy | Failover Mechanism |
|-----------|------------|-------------------|
| **API Gateway** | 3+ AZs, min 3 replicas | ALB health check → drain → replace |
| **Kafka/MSK** | 3 AZs, RF=3, min.insync=2 | Controller election (KRaft); ISR promotion |
| **Kinesis** | 3 AZs, managed | AWS managed; shard rebalancing |
| **Flink** | HA: Kubernetes/EMR + S3 checkpoints | JobManager HA (ZooKeeper/KRaft); TaskManager restart from checkpoint |
| **ClickHouse** | 3 replicas per shard (Keeper) | Automatic leader election; quorum reads |
| **Redis** | Cluster mode, 3 replicas/shard | Automatic failover (Sentinel/Cluster) |
| **Aurora** | Multi-AZ, 2+ read replicas | Automatic failover (< 30s); read endpoint |
| **S3** | 11 nines durability, multi-AZ | Managed by AWS |

### Availability & Disaster Recovery

| Tier | RTO | RPO | Strategy |
|------|-----|-----|----------|
| **Ingestion (Kafka/Kinesis)** | < 1 min | 0 | Multi-AZ, ISR, acks=all |
| **Processing (Flink)** | 5 min | 0 | Checkpoints to S3 (every 30s); savepoints for upgrades |
| **Hot Storage (ClickHouse)** | < 5 min | 0 | 3x replication; Keeper quorum; replica promotion |
| **Warm/Cold (S3/Iceberg)** | < 15 min | 0 | S3 cross-region replication (CRR); Iceberg snapshots |
| **Metadata (Aurora)** | < 30 min | < 1s | Multi-AZ; point-in-time recovery (PITR); backup retention 30d |
| **Full Region DR** | 4 hours | 1 hour | Pilot light: Kafka MirrorMaker2 → standby region; Flink savepoints to S3; ClickHouse backup to S3; Aurora global database |

**DR Testing**: Quarterly failover drills; automated runbooks in Step Functions.

### Performance Optimization

| Optimization | Impact | Implementation |
|--------------|--------|----------------|
| **Producer Batching** | 10× throughput | `batch.size=64KB`, `linger.ms=5`, `compression.type=zstd` |
| **Flink Unaligned Checkpoints** | 50% faster checkpoints | `execution.checkpointing.unaligned: true` |
| **ClickHouse Vectorized Execution** | 5-10× query speed | Native SIMD; `max_threads` = CPU cores |
| **Materialized Views** | 100× dashboard speed | Pre-aggregate in Flink → ClickHouse `SummingMergeTree` |
| **Partition Pruning** | 10× less data scanned | `PARTITION BY (tenant_id, toDate(timestamp))`; query `WHERE timestamp >= ...` |
| **Predicate Pushdown** | 5× less I/O | ClickHouse `WHERE` pushed to storage layer |
| **Redis Pipelining** | 10× throughput | Batch `MGET`/`MSET`; Lua scripts for atomic multi-op |
| **Async Inserts (ClickHouse)** | 2× ingest throughput | `async_insert=1`, `wait_for_async_insert=0` |
| **Tiered Storage (ClickHouse)** | 90% cost reduction | Hot on NVMe, Warm on S3-IA, Cold on Glacier |

---

## 9. Security & Data Protection

### Authentication
- **Human Users**: OAuth2/OIDC (Okta, Auth0, Azure AD, Cognito) → JWT (RS256, 15 min expiry)
- **Service-to-Service**: mTLS (SPIFFE/SPIRE) or API Keys (HMAC-SHA256, rotated 90 days)
- **Ingestion Clients**: JWT (short-lived) or API Keys (scoped to `ingest` permission)

### Authorization (RBAC)
| Role | Permissions |
|------|-------------|
| `tenant_admin` | Full tenant access: schemas, quotas, alerts, dashboards, users |
| `analyst` | Read/query, create dashboards/alerts, manage own queries |
| `viewer` | Read/query, view dashboards (no create) |
| `ingestion_client` | Write events only (no read, no metadata) |
| `platform_admin` | Cross-tenant: capacity, schemas, global quotas, audit |

**Enforcement**: API Gateway (OPA/Rego policies) + ClickHouse `ROW POLICY` + Redis ACLs.

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.3 everywhere (ALB, API Gateway, Kafka SSL, ClickHouse Native TLS, Redis TLS) |
| **At Rest (Kafka)** | MSK encryption (AWS KMS, CMK per tenant optional) |
| **At Rest (ClickHouse)** | EBS encryption (KMS) + ClickHouse disk encryption (AES-256) |
| **At Rest (S3/Iceberg)** | SSE-S3 (default) or SSE-KMS (CMK per tenant) |
| **At Rest (Aurora/Redis)** | AWS managed encryption (KMS) |
| **Key Management** | AWS KMS (automatic rotation yearly); tenant CMK option for regulated data |

### PII / Sensitive Data
- **Data Minimization**: Schema registry rejects fields tagged `PII` unless explicitly approved
- **Masking**: ClickHouse `masking_functions` (e.g., `maskEmail`, `maskIP`) for non-admin roles
- **Tokenization**: PII fields tokenized at ingestion (Lambda + Vault/Secrets Manager); original in separate encrypted store
- **Retention**: PII auto-expire via TTL (configurable per field); GDPR `DELETE` supported via ClickHouse mutations + Iceberg `DELETE` statements
- **Access Logging**: All PII column accesses logged to audit trail (CloudTrail + custom)

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **Ingestion Flood** | Per-tenant token bucket (Redis); API Gateway rate limit (10K req/s default); auto-throttle on 429 |
| **Query DoS** | Query timeout (30s default); max rows scanned (100M); max concurrent queries per tenant; query cost estimation |
| **Schema Spam** | Schema Registry rate limit; compatibility check blocks breaking changes |
| **Credential Stuffing** | WAF (AWS Managed Rules); IP reputation; failed auth alerting |
| **Data Exfiltration** | VPC endpoints (no internet egress); S3 bucket policies; IAM conditions; DLP scanning on export |

### Audit Logging
- **All Mutations**: Schema changes, quota updates, alert rule changes, tenant config → Aurora `audit_log` table + CloudTrail
- **Data Access**: Query execution (user, SQL, rows scanned, bytes) → ClickHouse `system.query_log` → exported to audit lake
- **Admin Actions**: IAM, KMS, network changes → CloudTrail (organization trail)
- **Retention**: 7 years (compliance); immutable (WORM) on S3 Object Lock

---

## 10. Observability & Operations

### Metrics (Key SLIs/SLOs)

| SLI | SLO | Measurement |
|-----|-----|-------------|
| **Ingestion Availability** | 99.99% | `sum(rate(http_requests_total{code=~"2.."}[5m])) / sum(rate(http_requests_total[5m]))` |
| **Ingestion Latency (p99)** | < 50ms | `histogram_quantile(0.99, rate(http_request_duration_seconds_bucket{handler="/v1/events"}[5m]))` |
| **End-to-End Freshness** | < 2s (p99) | `max(timestamp) - now()` in ClickHouse per tenant |
| **Query Latency (p99, hot)** | < 500ms | `histogram_quantile(0.99, rate(query_duration_seconds_bucket{tier="hot"}[5m]))` |
| **Query Latency (p99, warm)** | < 5s | Same, `tier="warm"` |
| **Alert Detection Latency** | < 30s | `alert_fired_timestamp - threshold_breach_timestamp` |
| **System Durability** | 11 nines | Kafka `acks=all`, ClickHouse 3x replication, S3 11 nines |

**Infrastructure Metrics**: CPU, Memory, Disk, Network, GC pause, Thread pool queues, Connection pools (Prometheus + Grafana)

### Logging
- **Format**: Structured JSON (ECS/OTel compatible)
- **Fields**: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `tenant_id`, `user_id`, `message`, `attrs`
- **Aggregation**: Fluent Bit → CloudWatch Logs / Loki → Grafana
- **Retention**: Hot 30 days (Loki), Cold 7 years (S3)
- **Sampling**: Tail-based (always keep errors); head-based 10% for debug

### Distributed Tracing
- **Instrumentation**: OpenTelemetry (Java, Go, Python, Node SDKs)
- **Propagation**: W3C TraceContext (HTTP headers), Kafka headers
- **Backend**: AWS X-Ray / Tempo / Jaeger
- **Key Spans**: Ingestion (API GW → Kafka), Processing (Flink operators), Query (Router → ClickHouse), Alert (Flink → Step Functions)
- **Sampling**: 100% for errors, 10% for success, adaptive for high-throughput

### Alerting (Platform Health)
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `IngestionLatencyHigh` | p99 > 100ms for 5m | Warning | Check Kafka producer metrics, API GW CPU |
| `IngestionErrorsHigh` | 5xx rate > 1% for 2m | Critical | Check Kafka ISR, schema registry, downstream |
| `FlinkCheckpointFailing` | Last 3 checkpoints failed | Critical | Check S3 access, RocksDB disk, TM memory |
| `FlinkProcessingLag` | `currentProcessingTime - watermark` > 60s | Warning | Increase parallelism; check backpressure |
| `ClickHouseMergeLag` | `merges_pending` > 1000 | Warning | Check disk I/O, merge threads, part count |
| `ClickHouseReplicaLag` | `replica_max_delay` > 60s | Critical | Check network, disk, ZooKeeper/Keeper |
| `RedisMemoryHigh` | `used_memory` > 85% maxmemory | Warning | Check eviction rate, add shards, review TTLs |
| `TenantQuotaExhausted` | Ingestion/query quota > 90% | Warning | Notify tenant; auto-throttle at 100% |
| `SchemaIncompatibility` | Producer schema rejected | Warning | Contact producer team; check compatibility config |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Flink Job Stuck** | Check Flink UI: backpressure, checkpoint history, TM logs | 1. Cancel with savepoint 2. Fix root cause (OOM, skew) 3. Resume from savepoint |
| **ClickHouse Outage** | Check Keeper logs, replica status, system tables | 1. Identify failed replica 2. `SYSTEM RESTART REPLICA` 3. If data loss: restore from healthy replica |
| **Kafka Under-replicated** | `under_replicated_partitions` > 0 | 1. Check broker logs 2. Restart broker 3. If disk full: add disks / rebalance |
| **Tenant "Noisy Neighbor"** | One tenant > 80% cluster resources | 1. Throttle at API GW 2. Move to dedicated Flink job 3. Add ClickHouse shard |
| **Data Corruption** | Checksum errors, query crashes | 1. `SYSTEM REPAIR` 2. If unrecoverable: drop partition, replay from Kafka |
| **Schema Migration Failure** | Flink deserialization errors after schema change | 1. Rollback producer 2. Flink savepoint 3. Update schema with compatibility 4. Resume |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| # | Decision | Rationale | Alternatives Considered |
|---|----------|-----------|------------------------|
| **1** | **Kafka as ingestion backbone** (not direct to Flink/Kinesis) | Durability, replay, exactly-once, ecosystem, tiered storage (KIP-405), multi-consumer | Kinesis: lower throughput ceiling, 365-day retention limit, no replay beyond. Pulsar: smaller talent pool, tiered storage less mature. |
| **2** | **Flink for stream processing** (not Spark Streaming, Kafka Streams, RisingWave) | True event-time + watermarks, large keyed state (RocksDB), exactly-once, savepoints, SQL + DataStream API, mature | Spark: micro-batch (≥ 100ms latency), no native watermarks. Kafka Streams: embedded, no SQL, limited state. RisingWave: promising but less production-hardened. |
| **3** | **ClickHouse for hot/warm OLAP** (not Druid, Pinot, Trino, Snowflake) | Vectorized execution, MergeTree + materialized views, TTL merges, cost-effective on NVMe, SQL dialect, broad adoption | Druid: better for high-cardinality dimensions but heavier ops, no TTL merges. Pinot: similar but smaller community. Trino: federation only, not storage. Snowflake: expensive, not real-time. |
| **4** | **Iceberg on S3 for cold tier** (not Delta, Hudi, raw Parquet) | Hidden partitioning, time travel, schema evolution, partition pruning, broad engine support (Flink, Spark, Trino, ClickHouse) | Delta: Databricks-centric. Hudi: more complex, write-optimized. Raw Parquet: no ACID, no schema evolution, no time travel. |
| **5** | **Pre-aggregation in Flink → ClickHouse SummingMergeTree** (not raw events only) | 100× query speed for dashboards/alerts; reduces hot storage scan; matches Flink window semantics | Raw events only: simpler but 100× slower queries, higher storage cost. Druid rollup: less flexible, tied to Druid. |
| **6** | **Tenant isolation via sharding (not separate clusters)** | Cost efficiency (shared infra), operational simplicity, linear scale | Separate clusters: complete isolation but 10× cost, operational burden. |
| **7** | **Exactly-once only for critical metrics** (not all) | Performance: exactly-once adds 2PC overhead, checkpoint coordination; most metrics tolerate eventual | All exactly-once: 30% throughput reduction, higher latency, complexity. |
| **8** | **Redis for dashboard cache** (not ClickHouse query cache) | Sub-millisecond latency, atomic counters for real-time, pub/sub for push, TTL auto-expiry | ClickHouse query cache: higher latency, no push, manual invalidation. |
| **9** | **Schema Registry with BACKWARD compatibility default** | Safe evolution: consumers can read old/new; producers can add optional fields | FORWARD: consumers break on new fields. FULL: too restrictive. NONE: dangerous. |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Direct Kinesis → Lambda → S3 → Athena** | High latency (minutes), no real-time dashboards, no exactly-once, expensive at scale |
| **TimescaleDB / PostgreSQL for hot storage** | Cannot handle 10M inserts/sec; no columnar compression; no vectorized execution |
| **Apache Pinot for hot storage** | Smaller community, less mature TTL/merge, operational complexity similar to ClickHouse |
| **Snowflake / BigQuery for all tiers** | Cost-prohibitive at 100B events/day; not real-time (ingestion latency minutes); no tiered storage control |
| **Custom Go/Rust ingestion service** | Reinventing Kafka; no replay, no durability guarantees, operational burden |
| **Kafka Streams for processing** | No SQL, embedded (coupled to services), limited state, no savepoints for upgrades |
| **Materialize / RisingWave for SQL streaming** | Early stage; limited window semantics; no large state support; smaller ecosystem |
| **Separate cluster per tenant** | 10× infrastructure cost; operational nightmare; cannot share capacity |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation Path |
|------------|--------|-----------------|
| **Flink State Size** | Large keyed state (sessions, joins) → slow checkpoints, long recovery | Incremental checkpoints, TTL on state, unaligned checkpoints, RocksDB tuning |
| **ClickHouse Merge Lag** | High insert rate → merge backlog → query latency spikes | Dedicated merge threads, `ttl_only_drop_parts`, tiered storage, horizontal sharding |
| **Hot Tenant Skew** | One tenant dominates resources | Tenant-aware scheduling, per-tenant quotas, dedicated Flink job + ClickHouse shard |
| **Schema Evolution Complexity** | Nested schemas, backward compatibility across Flink + ClickHouse + Iceberg | Schema Registry enforcement, automated compatibility tests in CI, migration runbooks |
| **Cross-Region DR** | Single-region design; RPO=1hr for cold, RTO=4hr | Pilot light in standby region (MirrorMaker2, Flink savepoints, ClickHouse backup) |
| **Exactly-Once Cost** | 2PC sink adds latency, complexity | Limit to critical metrics; use idempotent writes + deduplication for rest |
| **Query Federation Across Tiers** | Hot/Warm/Cold have different latencies; query planner complexity | Tier-aware router; async query for cold; materialized views for common patterns |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **Multi-Region Active-Active** | High | Zero RPO/RTO; geo-local ingestion/query; requires conflict-free replicated data types (CRDTs) for aggregates |
| **Tiered Compute (Serverless Flink)** | Medium | Cost optimization for variable workloads; EMR Serverless / Flink on Lambda |
| **ML-Powered Anomaly Detection** | Medium | Replace static thresholds with learned baselines; Flink ML + TensorFlow Serving |
| **Natural Language Query (Text-to-SQL)** | Medium | Analyst productivity; LLM + schema context + guardrails |
| **Automated Capacity Planning** | Low | ML-based forecasting from usage trends; auto-scale recommendations |
| **Data Contracts / Governance** | Medium | Schema as contract; breaking change detection; lineage; quality scores |
| **Vector Search / Embeddings** | High | Semantic search on event payloads; ClickHouse vector index + HNSW |
| **Streaming Joins with Reference Data** | Medium | Flink lookup join with CDC from PostgreSQL/DynamoDB; versioned dimension tables |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Kafka + Flink + ClickHouse** as the core trilogy: durable log → stateful stream processing → columnar OLAP. This combination is battle-tested at scale (Uber, Lyft, Cloudflare, Disney).
2. **Event-time processing with watermarks** for correctness: handles late/out-of-order data; tumbling/sliding/session windows map to business needs.
3. **Tiered storage with automated lifecycle**: Hot (NVMe, 7d) → Warm (S3-IA, 90d) → Cold (Glacier, 7y) via ClickHouse TTL + Iceberg. 90% cost reduction vs all-hot.
4. **Pre-aggregation in Flink → SummingMergeTree**: Materialized views computed at write time; dashboards/alerts read pre-aggregated counters (100× faster, 10× less storage).
5. **Tenant isolation via sharding + quotas**: Shared infrastructure with logical isolation (Kafka partitions, ClickHouse shards, Redis slots) + enforced quotas at API Gateway.

### Biggest Technical Challenges
1. **Exactly-once end-to-end**: Requires coordination across Kafka transactions, Flink 2PC checkpoints, and ClickHouse transactional sink (or idempotent deduplication). Most teams settle for "effectively-once" with deduplication.
2. **Hot tenant skew**: A single large tenant can monopolize Kafka partitions, Flink slots, ClickHouse merges. Requires tenant-aware scheduling and dedicated resources.
3. **Schema evolution across 3 systems**: Flink deserialization, ClickHouse `ALTER TABLE`, Iceberg schema evolution must stay compatible. Schema Registry with automated CI checks is essential.
4. **Flink state management at scale**: RocksDB state for 10M keys with session windows → checkpoint duration, recovery time. Incremental checkpoints + TTL + unaligned checkpoints are mandatory.
5. **Query federation across tiers**: Hot/Warm/Cold have 100× latency difference. Router must push predicates, choose tier, and handle partial failures gracefully.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Latency vs Cost** | Sub-second hot queries on NVMe | 10× storage cost vs HDD; mitigated by tiering |
| **Exactly-once vs Throughput** | Only for critical metrics (revenue) | Operational metrics are eventual; simpler, 30% higher throughput |
| **Shared vs Dedicated Infra** | Shared with quotas | Noisy neighbor risk; mitigated by tenant-aware scheduling |
| **Pre-aggregation vs Flexibility** | Flink → SummingMergeTree | Ad-hoc drill-down on raw events requires warm/cold scan; mitigated by keeping raw for 7d hot |
| **Operational Simplicity vs Best-of-Breed** | ClickHouse for hot+warm (single engine) | Druid might be better for high-cardinality dims; accepted for operational simplicity |

### Potential Follow-up Questions
1. **How would you handle a tenant that suddenly grows 100×?**
   - Detect via quota metrics → provision dedicated Flink job + ClickHouse shard → migrate tenant's Kafka partitions → update routing
2. **What if Flink checkpoints take 10 minutes?**
   - Enable unaligned checkpoints, incremental checkpoints, reduce state TTL, increase parallelism, tune RocksDB (compaction, write buffer)
3. **How do you ensure no data loss during ClickHouse node failure?**
   - 3x replication (Keeper quorum), synchronous replica writes (`insert_quorum=2`), Kafka retention 7d allows replay
4. **How would you implement a "top-K per dimension" widget (e.g., top 10 countries by revenue)?**
   - Flink: `TopK` state per window → Redis sorted set (`ZINCRBY`) → Dashboard reads from Redis (sub-ms)
5. **What changes for multi-region active-active?**
   - Kafka MirrorMaker2 (active-active), Flink savepoints to both regions, ClickHouse multi-master (experimental) or CRDT-based aggregates, Route 53 latency routing, conflict resolution for tenant config
6. **How do you handle late-arriving events (e.g., mobile offline for days)?**
   - Watermark allowed lateness (e.g., 24h), side output for late events → separate "late" aggregation → merge at query time via `UNION ALL` with main table
7. **How do you migrate from this architecture to a lakehouse (Iceberg-only)?**
   - Flink writes directly to Iceberg (streaming write), deprecate ClickHouse hot tier, use Trino/StarRocks for sub-second queries on Iceberg (requires predicate pushdown, file pruning, caching)

---

*Document Version: 1.0*  
*Generated: 2026-01-15*  
*Template: Generic_format.md v1.0*  
*Sources: system-design-explainer/NOTES.md, grokking-system-design (Kafka, Flink, patterns), awesome-system-design (monitoring, news-feed, scaling-reads), system-design-primer (Twitter, AWS scaling)*