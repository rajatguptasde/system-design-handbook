# System Design: Metrics Monitoring Platform

## 1. Problem Understanding

### Problem Statement
Design a metrics monitoring platform (like Datadog, Prometheus, or Grafana Cloud) that collects, stores, queries, and alerts on time-series metrics from hundreds of thousands of hosts and services. The system must handle millions of metric samples per second, support high-cardinality label sets, provide sub-second dashboard query latency for recent data, and fire alerts within 60 seconds of threshold breach.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Scale**: How many hosts/services? | 500,000 hosts, ~100 metrics/host, 10s scrape interval → 5M samples/sec |
| **Cardinality**: What label dimensions? | Service, host, region, instance, job, custom labels; enforce per-metric series limits (e.g., 100K series/metric) |
| **Retention**: How long to keep data? | Raw (10s resolution): 15 days; 5-min rollups: 90 days; 1-hour rollups: 1 year |
| **Query patterns**: Ad-hoc or predefined? | Both: PromQL-compatible ad-hoc queries + precomputed dashboard panels |
| **Alerting latency**: How fast must alerts fire? | < 60 seconds for threshold breach sustained over `for` duration (e.g., 5 min) |
| **Multi-tenancy**: Single tenant or multi-tenant? | Multi-tenant SaaS with tenant isolation, quotas, and RBAC |
| **Ingestion model**: Pull (scrape) or push? | **Hybrid**: Pull for long-running services (Prometheus-style), Push for serverless/short-lived jobs via agent |
| **Availability vs Consistency**: | Availability > Consistency for ingestion; Eventual consistency acceptable for queries; Alert evaluation must be highly available |

### Scope & Assumptions
**In Scope:**
- Metric ingestion (counters, gauges, histograms)
- Time-series storage with tiered retention (raw + rollups)
- PromQL-compatible query engine
- Alert rule evaluation (cron-based + streaming)
- Dashboard rendering with query caching
- Notification delivery (Slack, PagerDuty, Email, Webhook)
- Multi-tenancy with isolation and quotas

**Out of Scope:**
- Log aggregation (separate logging pipeline)
- Distributed tracing (separate tracing system)
- Synthetic monitoring / uptime checks
- ML-based anomaly detection (can be added as extension)
- Infrastructure provisioning (assumes Kubernetes/ECS/VMs exist)

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Service/Host Agent** | Runs on each host (Telegraf, Prometheus node_exporter, OpenTelemetry Collector); batches and sends metrics |
| **Platform Engineer / SRE** | Creates dashboards, defines alert rules, manages retention policies |
| **Developer** | Queries metrics for debugging; views service-specific dashboards |
| **On-call Engineer** | Receives alert notifications; acknowledges/resolves incidents |
| **Admin** | Manages tenants, quotas, RBAC, global retention policies |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Ingest metrics via HTTP `/api/v1/write` (Prometheus remote write compatible) and `/api/v1/ingest` (custom JSON) | P0 |
| FR2 | Support metric types: Counter, Gauge, Histogram, Summary | P0 |
| FR3 | Store metric as time series: `(metric_name, labels) → [(timestamp, value)]` | P0 |
| FR4 | Execute PromQL queries: instant, range, and subquery | P0 |
| FR5 | Create, update, delete alert rules with `expr`, `threshold`, `for`, `severity`, `labels`, `annotations` | P0 |
| FR6 | Evaluate alert rules on schedule (cron) and via streaming (Flink) for sub-minute latency | P0 |
| FR7 | Send notifications via Slack, PagerDuty, Email, Webhook, Opsgenie | P0 |
| FR8 | Create, share, version dashboards with panels (graph, table, stat, heatmap) | P1 |
| FR9 | Multi-tenant isolation: data, queries, alerts, dashboards per tenant | P0 |
| FR10 | Enforce per-tenant and per-metric series cardinality limits at ingestion | P0 |
| FR11 | Downsample raw data to 5-min and 1-hour rollups automatically | P0 |
| FR12 | Provide `/api/v1/query`, `/api/v1/query_range`, `/api/v1/series`, `/api/v1/labels`, `/api/v1/label/<name>/values` | P0 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Ingest throughput** | 5M samples/sec sustained; 10M/sec peak |
| NFR2 | **Ingest latency (p99)** | < 200ms from agent send to ACK |
| NFR3 | **Query latency (p99)** | < 1s for 1h range; < 3s for 30d range (using rollups) |
| NFR4 | **Alert evaluation latency** | < 60s from threshold breach to notification dispatch |
| NFR5 | **Availability (ingest)** | 99.99% (multi-AZ, no single point of failure) |
| NFR6 | **Availability (query/alert)** | 99.95% |
| NFR6 | **Durability** | No data loss on single-node failure; replication factor 3 |
| NFR7 | **Scalability** | Horizontal scaling to 100M active series |
| NFR8 | **Cost efficiency** | Tiered storage: hot (SSD) for 15d, warm (HDD) for 90d, cold (S3) for 1yr |
| NFR9 | **Multi-tenancy isolation** | No noisy neighbor; per-tenant resource quotas |

### Out of Scope
- Log storage and search (use Loki/ELK)
- Trace storage and search (use Tempo/Jaeger)
- Synthetic monitoring / blackbox probing
- ML-based anomaly detection (future extension)
- Custom metric transformation pipelines (limited to recording rules)

---

## 3. Capacity Estimation

### Assumptions
| Parameter | Value | Source |
|-----------|-------|--------|
| Hosts | 500,000 | Target scale |
| Metrics per host | 100 | Typical (CPU, mem, disk, net, app) |
| Scrape interval | 10 seconds | Prometheus default |
| Active series | 50M (500K × 100) | 500K hosts × 100 metrics |
| Samples per second | 5M (50M / 10s) | 50M series / 10s |
| Peak multiplier | 2x | Burst during rollouts/incidents |
| Label cardinality per metric | ≤ 100K series/metric | Enforced limit |
| Raw point size (compressed) | 2 bytes | Gorilla compression (Facebook) |
| Rollup bucket size | 8 bytes (min, max, sum, count) | 4 × 2 bytes |
| Raw retention | 15 days | Recent data high resolution |
| 5-min rollup retention | 90 days | Medium-term trends |
| 1-hour rollup retention | 365 days | Long-term capacity planning |

### Computed Estimates

#### Ingest Rate
```
Samples/sec (steady) = 50M series / 10s = 5,000,000 samples/sec
Samples/sec (peak)   = 10,000,000 samples/sec
```

#### Daily Data Volume
```
Raw points/day = 5M samples/sec × 86,400 sec = 432 billion points/day
Raw storage/day = 432B × 2 bytes = 864 GB/day ≈ 0.86 TB/day
Raw storage (15 days) = 0.86 TB × 15 = 12.9 TB

5-min rollups: 288 buckets/day per series
Rollup points/day = 50M series × 288 = 14.4 billion buckets/day
Rollup storage/day = 14.4B × 8 bytes = 115 GB/day
Rollup storage (90 days) = 115 GB × 90 = 10.3 TB

1-hour rollups: 24 buckets/day per series
Rollup points/day = 50M × 24 = 1.2 billion buckets/day
Rollup storage/day = 1.2B × 8 bytes = 9.6 GB/day
Rollup storage (365 days) = 9.6 GB × 365 = 3.5 TB
```

#### Total Storage
| Tier | Retention | Size | Storage Class |
|------|-----------|------|---------------|
| Raw (10s) | 15 days | ~13 TB | NVMe SSD (hot) |
| 5-min rollup | 90 days | ~10 TB | HDD / gp3 (warm) |
| 1-hour rollup | 365 days | ~3.5 TB | S3 / Glacier (cold) |
| **Total** | | **~26.5 TB** | |
| With 3x replication | | **~80 TB** | |

#### Index & Metadata
- Label index (inverted): ~50M series × avg 10 labels × 50 bytes ≈ 25 GB
- Series metadata (metric name, labels, shard): ~50M × 200 bytes ≈ 10 GB
- Alert rules: ~100K rules × 1 KB ≈ 100 MB
- Dashboards: ~10K × 50 KB ≈ 500 MB

#### Bandwidth
```
Ingress (peak): 10M samples/sec × ~100 bytes/sample (HTTP overhead) = 1 GB/sec = 8 Gbps
Egress (query): 10K concurrent dashboards × 10 panels × 1 KB/panel × 0.5 Hz = 50 MB/sec = 400 Mbps
```

#### Key Observations
1. **Write-heavy workload**: 5M writes/sec vs ~1K queries/sec → optimize for write path
2. **Cardinality is the killer**: 50M series requires sharding by `series_id` (hash of metric+labels)
3. **Rollups are essential**: 30-day query at raw resolution = 259K points/series; at 5-min = 8,640 points (30x reduction)
4. **Compression critical**: Gorilla encoding achieves ~1.37 bytes/point vs 16 bytes naive
5. **Multi-AZ required**: Ingest must survive AZ loss without data loss → synchronous replication to 2+ AZs

---

## 4. API Design

### Authentication & Authorization
- **Auth**: JWT (OIDC) or API Key per tenant
- **Tenant resolution**: `X-Tenant-ID` header or JWT claim
- **RBAC**: Roles: `admin`, `editor`, `viewer`; scoped to tenant

### Core Endpoints

#### Metric Ingestion
```http
POST /api/v1/write
Content-Type: application/x-protobuf (Prometheus remote write) or application/json
X-Tenant-ID: <tenant-id>
Authorization: Bearer <token>

# Prometheus remote write protobuf (preferred)
# JSON alternative:
{
  "series": [
    {
      "metric": "http_requests_total",
      "labels": { "job": "api", "instance": "host-1", "method": "GET", "status": "200" },
      "samples": [
        { "timestamp": 1700000000000, "value": 12345 },
        { "timestamp": 1700000010000, "value": 12350 }
      ]
    }
  ]
}
```
**Response**: `202 Accepted` with `{ "status": "accepted", "ingested": 2 }` or `429 Too Many Requests` with `Retry-After`

#### Query (PromQL Compatible)
```http
GET /api/v1/query?query=rate(http_requests_total[5m])&time=1700000000
GET /api/v1/query_range?query=rate(http_requests_total[5m])&start=1700000000&end=1700003600&step=60
GET /api/v1/series?match[]=http_requests_total{job="api"}&start=1700000000&end=1700003600
GET /api/v1/labels
GET /api/v1/label/job/values
```
**Response**:
```json
{
  "status": "success",
  "data": {
    "resultType": "matrix",
    "result": [
      {
        "metric": { "job": "api", "instance": "host-1", "method": "GET" },
        "values": [[1700000000, "12.5"], [1700000060, "13.1"]]
      }
    ]
  }
}
```

#### Alert Rules
```http
POST /api/v1/alerts/rules
{
  "name": "HighErrorRate",
  "expr": "rate(http_requests_total{status=~\"5..\"}[5m]) > 0.05",
  "for": "5m",
  "severity": "critical",
  "labels": { "team": "backend", "service": "api" },
  "annotations": { "summary": "High 5xx error rate", "runbook": "https://wiki/runbook/5xx" }
}
```
**Response**: `201 Created` with `{ "rule_id": "rule-abc123" }`

```http
GET /api/v1/alerts/rules?tenant=acme
DELETE /api/v1/alerts/rules/rule-abc123
```

#### Alert Evaluation (Internal)
```http
POST /api/v1/alerts/evaluate
# Called by alert evaluator; not user-facing
```

#### Notifications
```http
POST /api/v1/alerts/notifications
{
  "alerts": [
    {
      "rule_id": "rule-abc123",
      "rule_name": "HighErrorRate",
      "state": "firing",
      "value": 0.08,
      "labels": { "job": "api", "instance": "host-1" },
      "annotations": { "summary": "High 5xx error rate" },
      "starts_at": "2024-01-15T10:30:00Z"
    }
  ],
  "receiver": "slack-critical"
}
```

#### Dashboards
```http
POST /api/v1/dashboards
{
  "title": "API Golden Signals",
  "panels": [
    { "type": "graph", "title": "Request Rate", "expr": "sum(rate(http_requests_total[5m])) by (job)" },
    { "type": "graph", "title": "Error Rate", "expr": "sum(rate(http_requests_total{status=~\"5..\"}[5m])) by (job)" },
    { "type": "stat", "title": "P99 Latency", "expr": "histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))" }
  ],
  "variables": [{ "name": "job", "type": "query", "expr": "label_values(http_requests_total, job)" }]
}
```

### Idempotency
- Ingestion: Deduplicate by `(tenant, series_id, timestamp)` within head block window (2h)
- Alert rules: Upsert by `rule_id` (client-generated UUID)
- Dashboards: Upsert by `dashboard_uid`

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| 400 | Invalid payload, label limit exceeded | No |
| 401 | Invalid/missing auth | No |
| 403 | Tenant quota exceeded, RBAC denial | No |
| 429 | Ingest rate limit per tenant | Yes (Retry-After) |
| 503 | Ingest queue full, storage unavailable | Yes |
| 504 | Query timeout (>30s) | Yes |

### Pagination & Filtering
- Series/label queries: `limit`, `offset` (max 10,000)
- Query range: `step` parameter controls resolution (min 10s for raw, 300s for 5-min rollup)

---

## 5. Data Model & Database Design

### Core Entities

#### 1. Time Series (Metric Series)
```
SeriesID = hash(metric_name + sorted_labels)  // 64-bit (xxHash or SipHash)
```
| Field | Type | Description |
|-------|------|-------------|
| `series_id` | UINT64 (PK) | Hash of metric + labels |
| `metric_name` | STRING | e.g., `http_requests_total` |
| `labels` | MAP<STRING, STRING> | `{job="api", instance="host-1", ...}` |
| `metric_type` | ENUM | COUNTER, GAUGE, HISTOGRAM, SUMMARY |
| `created_at` | TIMESTAMP | First ingest time |
| `last_updated` | TIMESTAMP | Last sample time |
| `tenant_id` | STRING | Tenant isolation |

#### 2. Label Index (Inverted Index)
| Field | Type | Description |
|-------|------|-------------|
| `label_name` | STRING | e.g., `job` |
| `label_value` | STRING | e.g., `api` |
| `series_ids` | ARRAY<UINT64> | Sorted series IDs (posting list) |
| `tenant_id` | STRING | Tenant isolation |

#### 3. Data Chunks (Raw + Rollups)
```
ChunkID = (series_id, chunk_start_time)  // 2-hour chunks for raw
```
| Field | Type | Description |
|-------|------|-------------|
| `series_id` | UINT64 (PK) | Partition key |
| `chunk_start` | TIMESTAMP (PK) | Chunk boundary (2h for raw) |
| `resolution` | ENUM | RAW_10S, ROLLUP_5M, ROLLUP_1H |
| `data` | BLOB | Compressed Gorilla blocks |
| `min_val` | DOUBLE | For query optimization |
| `max_val` | DOUBLE | For query optimization |
| `sample_count` | UINT32 | Number of points |

#### 4. Alert Rules
| Field | Type | Description |
|-------|------|-------------|
| `rule_id` | STRING (PK) | UUID |
| `tenant_id` | STRING | Tenant isolation |
| `name` | STRING | Human-readable |
| `expr` | STRING | PromQL expression |
| `for_duration` | INTERVAL | e.g., 5m |
| `severity` | ENUM | info, warning, critical |
| `labels` | MAP | Additional labels for routing |
| `annotations` | MAP | summary, description, runbook_url |
| `enabled` | BOOLEAN | |
| `created_by` | STRING | User ID |
| `created_at` | TIMESTAMP | |
| `updated_at` | TIMESTAMP | |

#### 5. Alert State (Runtime)
| Field | Type | Description |
|-------|------|-------------|
| `rule_id` | STRING (PK) | |
| `series_fingerprint` | STRING (PK) | Labels hash for this alert instance |
| `state` | ENUM | inactive, pending, firing, resolved |
| `value` | DOUBLE | Current evaluated value |
| `fired_at` | TIMESTAMP | When entered firing |
| `resolved_at` | TIMESTAMP | When resolved |
| `notification_sent` | BOOLEAN | Deduplication |

#### 6. Dashboards
| Field | Type | Description |
|-------|------|-------------|
| `dashboard_uid` | STRING (PK) | Unique ID |
| `tenant_id` | STRING | |
| `title` | STRING | |
| `panels` | JSONB | Array of panel definitions |
| `variables` | JSONB | Template variables |
| `version` | INT | Optimistic locking |
| `created_at` | TIMESTAMP | |
| `updated_at` | TIMESTAMP | |

### Database Selection & Justification

| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Raw time-series (hot)** | **Custom TSDB on NVMe** (like VictoriaMetrics/Thanos) | 5M writes/sec requires LSM-tree + Gorilla compression; B-tree (PostgreSQL) cannot sustain write throughput |
| **Rollups (warm/cold)** | **ClickHouse / Apache Parquet on S3** | Columnar, excellent for analytical queries over large time ranges; cheap object storage |
| **Label index** | **Redis Cluster / RocksDB** | Inverted index needs fast point lookups and posting list merges; fits in memory |
| **Alert rules & state** | **PostgreSQL (Aurora)** | ACID for rule CRUD, low write volume, complex queries (JOINs for routing) |
| **Dashboards** | **PostgreSQL (Aurora)** | JSONB for flexible panels, versioning, low write volume |
| **Notification config** | **PostgreSQL (Aurora)** | Relational: receivers, templates, routing trees |
| **Query cache** | **Redis Cluster** | Sub-second dashboard loads; TTL 30-300s |
| **Ingest buffer** | **Apache Kafka / Redpanda** | Decouple ingest from storage; replay on failure; backpressure |

### Schema Design (ClickHouse for Rollups)
```sql
CREATE TABLE metrics_rollup_5m (
    tenant_id String,
    series_id UInt64,
    metric_name LowCardinality(String),
    labels Map(String, String),
    bucket_start DateTime64(3),
    min_val Float64,
    max_val Float64,
    sum_val Float64,
    count_val UInt64
) ENGINE = MergeTree()
PARTITION BY (tenant_id, toDate(bucket_start))
ORDER BY (tenant_id, series_id, bucket_start)
TTL bucket_start + INTERVAL 90 DAY
SETTINGS index_granularity = 8192;
```

### Partitioning / Sharding Strategy
| Layer | Strategy |
|-------|----------|
| **Ingest Kafka** | Partition by `series_id % N` (N = 100-1000 partitions) |
| **TSDB Shards** | Consistent hashing on `series_id` → 64-256 virtual nodes per physical node |
| **Rollup ClickHouse** | Partition by `(tenant_id, date)`; Order by `(tenant_id, series_id, bucket_start)` |
| **Label Index** | Shard by `label_name` + `label_value` hash |
| **Alert Evaluation** | Shard by `rule_id` (cron) and `series_fingerprint` (streaming) |

### Data Lifecycle
```
Ingest (Kafka) → Head Block (memory, 2h) → WAL (disk) → Raw Chunks (NVMe, 15d)
                                                              ↓
                                              Downsample Job (Flink/Spark)
                                                              ↓
                                              5-min Rollups (ClickHouse/S3, 90d)
                                                              ↓
                                              1-hour Rollups (ClickHouse/S3, 365d)
                                                              ↓
                                              Delete / Archive to Glacier
```

---

## 6. High-Level Architecture

### Generic Architecture Diagram (Technology-Agnostic)

```mermaid
graph TB
    subgraph "Clients"
        Agent[Host Agents<br/>Telegraf / OTEL Collector]
        SDK[Application SDKs<br/>Push Gateway]
        UI[Web UI / Grafana]
    end

    subgraph "Edge Layer"
        LB[Load Balancer<br/>L4/L7]
        GW[API Gateway<br/>Auth, Rate Limit, Tenant Resolution]
    end

    subgraph "Ingestion Pipeline"
        IngestSvc[Ingestion Service<br/>Validate, Enrich, Cardinality Check]
        Kafka[Message Queue<br/>Kafka / Redpanda<br/>Partitioned by series_id]
    end

    subgraph "Storage Layer"
        TSDB[TSDB Cluster<br/>Sharded by series_id<br/>Head Blocks + WAL + Chunks]
        RollupStore[Rollup Store<br/>ClickHouse / Parquet on S3<br/>5m & 1h resolutions]
        LabelIdx[Label Index<br/>Inverted Index<br/>Redis / RocksDB]
    end

    subgraph "Processing"
        Downsample[Downsample Workers<br/>Flink / Spark Streaming<br/>Raw → 5m → 1h]
        AlertCron[Alert Evaluator (Cron)<br/>Scheduled PromQL Evaluation]
        AlertStream[Alert Evaluator (Streaming)<br/>Flink CEP / Flink SQL<br/>Sub-minute latency]
    end

    subgraph "Query & API"
        QuerySvc[Query Service<br/>PromQL Engine<br/>Executes against TSDB + Rollups]
        Cache[Query Cache<br/>Redis Cluster<br/>TTL 30-300s]
        DashSvc[Dashboard Service<br/>Panel orchestration]
    end

    subgraph "AWS Diagram"
        AWS_Diagram[<br/>AWS Managed Prometheus (AMP)<br/>CloudWatch Metrics]
    end

    subgraph "AWS Integration"
        CloudWatch[Amazon CloudWatch<br/>Custom Metrics, Logs]
        Lambda[Lambda Functions<br/>Metric Processing]
        SQS[Amazon SQS<br/>Event Buffer]
        S3[Amazon S3<br/>Metric Archives]
        EventBridge[Amazon EventBridge<br/>Metric Events]
        StepFn[Step Functions<br/>Metric Workflows]
        XRay[Amazon X-Ray<br/>Trace Integration]
        OpenSearch[Amazon OpenSearch<br/>Metric Search]
    end

    subgraph "Alerting & Notification"
        AlertMgr[Alert Manager<br/>Deduplication, Grouping,<br/>Inhibition, Silencing]
        NotifSvc[Notification Service<br/>Slack, PagerDuty, Email, Webhook]
    end

    subgraph "Metadata & Control"
        MetaDB[(Metadata DB<br/>PostgreSQL / Aurora<br/>Rules, Dashboards, Tenants)]
        ConfigSvc[Config Service<br/>etcd / Consul<br/>Tenant quotas, limits]
    end

    Agent --> LB
    SDK --> LB
    UI --> LB
    LB --> GW
    GW --> IngestSvc
    GW --> QuerySvc
    GW --> DashSvc
    GW --> MetaDB
    
    IngestSvc --> Kafka
    Kafka --> TSDB
    Kafka --> AlertStream
    
    TSDB --> LabelIdx
    TSDB --> Downsample
    Downsample --> RollupStore
    
    QuerySvc --> TSDB
    QuerySvc --> RollupStore
    QuerySvc --> LabelIdx
    QuerySvc --> Cache
    
    DashSvc --> QuerySvc
    
    AlertCron --> QuerySvc
    AlertCron --> AlertMgr
    AlertStream --> AlertMgr
    AlertMgr --> NotifSvc
    
    MetaDB -.-> ConfigSvc
    TSDB -.-> ConfigSvc
```

### AWS-Specific Architecture Diagram

```mermaid
graph TB
    subgraph "Clients"
        Agent[Host Agents<br/>CloudWatch Agent / OTEL Collector]
        SDK[Lambda Extensions<br/>Push Gateway]
        UI[Grafana Cloud / Console]
    end

    subgraph "Edge Layer (Global)"
        Route53[Route 53<br/>Latency-based Routing]
        CloudFront[CloudFront CDN<br/>Dashboard Assets, Query Cache]
        WAF[AWS WAF<br/>Rate Limiting, IP Reputation]
        ALB[Application Load Balancer<br/>TLS Termination, Auth]
    end

    subgraph "Ingestion Pipeline"
        APIGW[API Gateway<br/>REST + WebSocket<br/>JWT Authorizer, Usage Plans]
        Kinesis[Kinesis Data Streams<br/>Ingest Buffer<br/>Shards = 500-1000]
        Firehose[Kinesis Data Firehose<br/>Batch → S3 Raw Archive]
    end

    subgraph "Compute - Ingestion"
        LambdaIngest[Lambda (Ingest)<br/>Validate, Cardinality Check<br/>Write to AMP]
        EC2TSDB[EC2 Auto Scaling Group<br/>Custom TSDB (VictoriaMetrics)<br/>NVMe Instance Store]
    end

    subgraph "Storage Layer"
        AMP[Amazon Managed Service for Prometheus<br/>Remote Write Compatible<br/>Multi-AZ, 150M series]
        S3Raw[S3 Standard<br/>Raw Chunks Archive<br/>15-day lifecycle]
        S3Rollup[S3 Intelligent-Tiering<br/>5m/1h Rollups (Parquet)<br/>90d/365d lifecycle]
        Athena[Athena / Redshift Spectrum<br/>Rollup Queries]
        ElastiCache[ElastiCache Redis<br/>Label Index + Query Cache<br/>Cluster Mode]
        Aurora[Aurora PostgreSQL<br/>Alert Rules, Dashboards, Tenants<br/>Multi-AZ, Global DB]
    end

    subgraph "Processing"
        Flink[Kinesis Data Analytics (Flink)<br/>Downsample: Raw → 5m → 1h<br/>Streaming Alert Evaluation]
        StepFn[Step Functions<br/>Downsample Orchestration<br/>Compaction, Retention]
        EventBridge[EventBridge<br/>Scheduled Alert Evaluation (Cron)<br/>Rule → Lambda]
    end

    subgraph "Query & API"
        LambdaQuery[Lambda (Query)<br/>PromQL Engine<br/>AMP + Athena Federation]
        LambdaDash[Lambda (Dashboard)<br/>Panel Orchestration]
    end

    subgraph "Alerting & Notification"
        LambdaAlert[Lambda (Alert Eval)<br/>Cron Path: PromQL via AMP]
        AlertMgr[AWS Managed Grafana Alerting<br/>or Custom Alertmanager on ECS<br/>Dedup, Group, Inhibit]
        SNS[SNS Topics<br/>Fan-out to Channels]
        Slack[Slack / PagerDuty / Email<br/>Webhook / SES]
    end

    subgraph "Observability"
        CW[CloudWatch<br/>Infrastructure Metrics]
        XRay[X-Ray<br/>Distributed Tracing]
        CWLogs[CloudWatch Logs<br/>Structured JSON Logs]
    end

    Agent --> Route53
    SDK --> Route53
    UI --> CloudFront
    
    Route53 --> CloudFront
    CloudFront --> WAF
    WAF --> ALB
    ALB --> APIGW
    
    APIGW --> Kinesis
    Kinesis --> LambdaIngest
    Kinesis --> Firehose
    Firehose --> S3Raw
    
    LambdaIngest --> AMP
    LambdaIngest --> ElastiCache
    
    AMP --> Flink
    Flink --> S3Rollup
    Flink --> SNS
    Flink --> Athena
    
    EventBridge --> LambdaAlert
    LambdaAlert --> AMP
    LambdaAlert --> AlertMgr
    
    StepFn --> Flink
    StepFn --> Athena
    
    UI --> APIGW
    APIGW --> LambdaQuery
    APIGW --> LambdaDash
    
    LambdaQuery --> AMP
    LambdaQuery --> Athena
    LambdaQuery --> ElastiCache
    
    AlertMgr --> SNS
    SNS --> Slack
    
    EC2TSDB -.-> AMP
    EC2TSDB -.-> S3Raw
    
    CW -.-> All
    XRay -.-> All
    CWLogs -.-> All
```

### Component Responsibilities

| Component | Responsibility | Scaling |
|-----------|---------------|---------|
| **API Gateway** | TLS termination, auth (JWT/API key), tenant resolution, rate limiting (token bucket per tenant), request routing | Horizontal (stateless) |
| **Ingestion Service** | Validate payload, enforce label/series limits, enrich with tenant metadata, write to Kafka | Horizontal (stateless); partition by tenant |
| **Kafka/Redpanda** | Durable buffer between ingest and storage; replay on failure; backpressure absorption | Partition by `series_id`; 100-1000 partitions |
| **TSDB Cluster** | Write path: WAL → head block (mem) → flush to chunks (disk); Read path: merge head + chunks; Label index maintenance | Shard by `series_id` (consistent hashing); 3x replication |
| **Downsample Workers** | Read raw chunks, compute min/max/sum/count per bucket, write to rollup store | Horizontal; partition by time range + series_id |
| **Rollup Store (ClickHouse/S3)** | Columnar storage for analytical queries; tiered retention | ClickHouse cluster for hot/warm; S3 for cold |
| **Label Index** | Inverted index: (label_name, label_value) → posting list of series_ids; supports series matching for queries | Sharded by label_name hash; Redis for hot, RocksDB for full |
| **Query Service** | PromQL parser, planner, executor; routes to TSDB (recent) or Rollup Store (older); merges results | Horizontal (stateless); read replicas |
| **Query Cache** | Cache query results by (tenant, query_hash, time_range); TTL based on data freshness | Redis Cluster; LRU eviction |
| **Alert Evaluator (Cron)** | Runs every 30-60s; executes PromQL for each rule; checks `for` duration; fires to Alert Manager | Shard by rule_id; leader election per shard |
| **Alert Evaluator (Streaming)** | Flink job consuming Kafka; CEP pattern matching for sub-minute alerting; emits to Alert Manager | Parallel by rule_id; exactly-once |
| **Alert Manager** | Deduplication, grouping, inhibition, silencing; routes to receivers | Horizontal; state in PostgreSQL |
| **Notification Service** | Template rendering, delivery to Slack/PagerDuty/Email/Webhook; retry with exponential backoff | Horizontal; idempotent sends |
| **Metadata DB (Aurora)** | Alert rules, dashboards, tenants, users, notification configs; ACID transactions | Read replicas; multi-AZ |

### Communication Patterns
| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Agent → Gateway | Sync HTTP/2 | Prometheus Remote Write / JSON |
| Gateway → Ingest | Sync gRPC | Internal protobuf |
| Ingest → Kafka | Async produce | Kafka protocol |
| Kafka → TSDB | Async consume | Kafka consumer groups |
| Kafka → Stream Alert | Async consume | Flink Kafka connector |
| TSDB → Downsample | Async (scheduled) | Internal gRPC / object store events |
| Query → TSDB/Rollup | Sync gRPC | Internal protobuf |
| Query → Label Index | Sync | Redis/ROCKSDB protocol |
| Alert Cron → Query | Sync HTTP | PromQL over HTTP |
| Alert Manager → Notif | Async | Internal queue → HTTP webhooks |

### Request / Data Flows

#### 1. Metric Ingestion Flow
```
Agent (batch every 10s)
    → POST /api/v1/write (TLS, JWT)
    → API Gateway (auth, rate limit, tenant_id)
    → Ingestion Service (validate labels, check cardinality limits)
    → Kafka (partition = hash(series_id) % partitions)
    → TSDB Consumer (per partition)
        → WAL append (fsync)
        → Head Block (in-memory, 2h window)
        → Label Index update (async, fire-and-forget)
    → 202 Accepted to Agent
```

#### 2. Query Flow (Dashboard Panel)
```
UI → GET /api/v1/query_range?query=...&start=...&end=...&step=60s
    → API Gateway (auth, tenant)
    → Query Service
        → Parse PromQL → Logical Plan
        → Label Index: match[] → series_ids
        → Determine storage: recent → TSDB; older → Rollup Store
        → Execute: TSDB (head + chunks) + Rollup (ClickHouse)
        → Merge & align to step
        → Cache result (Redis, key = hash(tenant+query+range))
    → JSON response
```

#### 3. Alert Evaluation (Cron Path)
```
Scheduler (every 30s per shard)
    → For each active rule in shard:
        → Query Service: instant query at now()
        → For each series result:
            → Check threshold
            → Update Alert State (pending → firing after `for` duration)
            → If firing: send to Alert Manager
    → Alert Manager: group, inhibit, silence → Notification Service
```

#### 4. Alert Evaluation (Streaming Path)
```
Kafka (raw samples)
    → Flink Job (keyed by rule_id)
        → CEP Pattern: (value > threshold) within `for` window
        → Watermark: event time - 1min (handles late data)
        → On match: emit AlertEvent to Alert Manager
    → Alert Manager → Notification Service
```

#### 5. Downsample Flow
```
Scheduled (every 5 min for 5m rollup; hourly for 1h)
    → Downsample Coordinator
        → List TSDB chunks completed > 2h ago
        → For each chunk: read series, compute buckets
        → Write to ClickHouse (5m) / S3 Parquet (1h)
        → Mark chunk as "rolled up" (can be deleted after verification)
```

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Metric Ingestion to Queryable

```
1. Agent collects metrics locally (counter increments, gauge values, histogram buckets)
2. Agent batches (1-10KB) and sends via HTTP/2 to /api/v1/write every 10s
3. API Gateway: terminates TLS, validates JWT, extracts tenant_id, checks rate limit (token bucket: 100K req/min/tenant)
4. Ingestion Service:
   a. Parse protobuf/JSON
   b. For each series: compute series_id = hash(metric + sorted labels)
   c. Check cardinality: Redis counter per (tenant, metric) < limit (default 100K)
   d. Reject samples exceeding limit with 429 + label name causing overflow
   e. Write batch to Kafka (key = series_id for ordering per series)
5. TSDB Consumer (one per Kafka partition):
   a. Consume batch
   b. Append to WAL (segment file, fsync per batch)
   c. Insert into Head Block (in-memory time-series structure per series)
   d. Head Block: Gorilla-compressed timestamps + XOR-compressed values
   e. Every 2h or 128MB: seal Head Block → flush to immutable Chunk on NVMe
   e. Update Label Index: add series_id to posting lists for each (label_name, label_value)
6. Downsample Worker (scheduled):
   a. Scan sealed chunks older than 2h
   b. For each series: compute 5-min buckets (min, max, sum, count)
   c. Write to ClickHouse (partitioned by date, ordered by series_id)
   d. After 90d: aggregate 5-min → 1-hour buckets → write to S3 Parquet
```

### Concurrency Handling
- **Ingestion**: Kafka partitions provide per-series ordering; TSDB consumers are single-threaded per partition → no write conflicts
- **Head Block**: Single writer per series (partition ownership); readers (queries) use MVCC snapshot of head block
- **Label Index**: Redis `SADD` for posting lists (atomic); periodic compaction merges posting lists
- **Alert State**: PostgreSQL `SELECT ... FOR UPDATE` on `(rule_id, fingerprint)` for state transitions
- **Downsample**: Coordinator assigns disjoint time-range + series_id ranges to workers (no overlap)

### Consistency Model
| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **Ingest ACK** | Eventual (async Kafka → TSDB) | High throughput; 202 Accepted after Kafka ack |
| **Query (recent)** | Read-your-writes (head block visible immediately) | Head block in memory; queries merge head + chunks |
| **Query (historical)** | Eventual (rollups lag by 5-10 min) | Downsample is async; acceptable for dashboards |
| **Alert Evaluation** | Eventual (cron: 30-60s lag; streaming: <10s) | Streaming path for critical alerts |
| **Alert State** | Strong (PostgreSQL ACID) | Prevents duplicate notifications |
| **Dashboard Save** | Strong (PostgreSQL) | User-facing; versioning prevents lost updates |

### Caching Strategy
| Cache Layer | What | TTL | Invalidation |
|-------------|------|-----|--------------|
| **Query Cache (Redis)** | Full query result (matrix/vector) | 30s (1h range), 5m (30d range) | Time-based; explicit purge on config change |
| **Label Values Cache (Redis)** | `label_values(job)` for dropdowns | 10 min | On new label value ingest (pub/sub) |
| **Series Metadata (TSDB memory)** | Series ID → metric name, labels | Always hot (LRU) | Evict on memory pressure |
| **Dashboard Panels (CDN/Redis)** | Rendered panel PNG/JSON | 1 min | Manual refresh or data change detection |

### Asynchronous Processing
| Pipeline | Queue | Consumer | Retry / DLQ |
|----------|-------|----------|-------------|
| **Ingest → TSDB** | Kafka (retention 7 days) | TSDB Consumer Group | Rebalance on failure; offset commit after WAL fsync |
| **Ingest → Stream Alert** | Kafka (same topic) | Flink Job | Checkpointing (exactly-once); restart from checkpoint |
| **Downsample** | Internal scheduler (etcd) | Flink/Spark Batch | Idempotent by (series_id, bucket_start); retry on failure |
| **Notifications** | Redis Streams / Kafka | Notification Workers | Exponential backoff (1m, 5m, 15m, 1h); DLQ after 5 retries |

### Failure Scenarios & Recovery

| Failure | Detection | Recovery | Data Loss Risk |
|---------|-----------|----------|----------------|
| **TSDB Node Crash** | Health check / Kafka lag | Replica takes over (consistent hashing); replay WAL from last checkpoint | None (WAL + 3x replication) |
| **Kafka Broker Loss** | ISR shrink | ISR reassignment; producer acks=all | None (min.insync.replicas=2) |
| **Ingest Service OOM** | Metrics / health endpoint | K8s restart; Kafka buffers for ~7 days | None (Kafka retention) |
| **Downsample Worker Fail** | Scheduler timeout | Retry with same time range (idempotent) | None (reprocessable) |
| **Query Service Overload** | Latency p99 > 5s | Circuit breaker; shed load (return 503); auto-scale | Query failure only |
| **Alert Evaluator Lag** | Rule evaluation timestamp > 2min | Scale evaluator shards; streaming path as backup | Delayed alerts |
| **Label Index Corruption** | Query returns incomplete series | Rebuild from TSDB chunks (background job) | Temporary incomplete results |
| **AZ Outage** | Multi-AZ health checks | Failover to healthy AZ; Kafka/TSDB replicated across AZs | None (synchronous replication) |

### Bottleneck Analysis

| Bottleneck | Cause | Mitigation |
|------------|-------|------------|
| **Ingest Write Throughput** | 5M samples/sec → disk I/O, compression CPU | Batch in head block; Gorilla compression (SIMD); NVMe; shard by series_id |
| **Cardinality Explosion** | Unbounded labels (user_id, request_id) | Enforce per-metric series limit at ingest; cardinality estimator; alert on top creators |
| **Query Latency (High Cardinality)** | `sum by (user_id)` → millions of series | Pre-aggregate via recording rules; limit `group by` cardinality; use rollups |
| **Label Index Size** | 50M series × 10 labels = 500M postings | Roaring bitmaps for posting lists; compress in RocksDB; shard by label_name |
| **Alert Evaluation Fan-out** | 100K rules × 1000 series each = 100M queries/30s | Streaming path for critical rules; recording rules for complex expr; shard evaluators |
| **Downsample Backlog** | Chunk flush rate > downsample rate | Priority queue (recent first); parallel Flink jobs; scale workers |
| **Notification Storm** | Single incident → 10K firing alerts | Alert Manager grouping/inhibition; notification rate limits per receiver |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Component | Scaling Mechanism | Trigger |
|-----------|-------------------|---------|
| **API Gateway** | K8s HPA (CPU > 70%, RPS > 10K/pod) | Request latency, error rate |
| **Ingestion Service** | K8s HPA (Kafka produce latency, queue lag) | Kafka consumer lag > 10K |
| **TSDB** | Add shards; consistent hashing moves ~1/N series | Disk > 70%, CPU > 80%, ingest latency p99 > 500ms |
| **Kafka** | Add partitions (pre-split to 1000); add brokers | Partition lag, disk usage |
| **Query Service** | K8s HPA (concurrent queries, p99 latency) | Query queue depth, latency |
| **Downsample** | Flink parallelism = partitions; K8s job scaling | Backlog > 1h |
| **Alert Evaluator (Cron)** | Shard count = rule_count / 1000; leader election | Evaluation lag > 60s |
| **Alert Evaluator (Stream)** | Flink parallelism = rule_shards | Checkpoint duration, backpressure |
| **Label Index** | Redis Cluster add shards (reshard) | Memory > 80%, command latency |

### Load Balancing
- **Ingest**: DNS round-robin → NLB → API Gateway (stateless) → Ingestion Service (stateless)
- **Query**: API Gateway → Query Service (stateless, read replicas)
- **Kafka**: Client-side partition awareness (sticky partitioner by series_id)
- **TSDB**: Consistent hashing ring (gossip protocol); clients cache ring

### Fault Tolerance
- **Replication**: TSDB 3x (cross-AZ); Kafka 3x (min.insync.replicas=2); ClickHouse 3x; Aurora multi-AZ
- **Failover**: TSDB replica promotion < 30s (WAL replay); Kafka controller election < 10s; Aurora failover < 60s
- **Graceful Degradation**: 
  - Ingest queue full → 429 with `Retry-After` (backpressure to agents)
  - Query timeout → partial results + `X-Partial-Result: true`
  - Alert evaluator lag → streaming path covers critical rules
  - Label index unavailable → fallback to full series scan (slow but works)

### Availability & Disaster Recovery
| Metric | Target | Strategy |
|--------|--------|----------|
| **Ingest Availability** | 99.99% | Multi-AZ (3 AZs); Kafka acks=all; TSDB 3x cross-AZ |
| **Query Availability** | 99.95% | Read replicas; circuit breaker; cached dashboards serve during outage |
| **Alert Availability** | 99.99% | Dual-path (cron + streaming); separate monitoring cluster in different region |
| **RTO (Recovery Time Objective)** | < 15 min | Automated failover; pre-warmed replicas |
| **RPO (Recovery Point Objective)** | < 1 min | Kafka retention 7 days; WAL fsync per batch; synchronous replication |
| **Backup** | Daily | ClickHouse/S3 snapshots; Aurora automated backups; etcd snapshots |
| **DR Region** | Active-passive | Cross-region Kafka MirrorMaker; S3 Cross-Region Replication; Aurora Global Database |

### Performance Optimization
- **Write Path**: 
  - Gorilla compression (SIMD-optimized Go/Rust)
  - Batch WAL writes (group commit)
  - Head block in memory (no disk I/O for recent writes)
  - Lock-free head block (single writer per series)
- **Read Path**:
  - Chunk metadata (min/max/time range) in memory for pruning
  - Columnar rollups (ClickHouse) for range aggregations
  - Query cache for repeated dashboards
  - Parallel execution across shards (scatter-gather)
- **Cardinality Control**:
  - Per-metric series limit (default 100K) at ingest
  - Cardinality estimator (HyperLogLog) per metric
  - Top-series report for capacity planning
  - Drop/aggregate high-cardinality labels (e.g., `request_id` → drop)

---

## 9. Security & Data Protection

### Authentication
- **Primary**: OIDC (Okta, Auth0, Azure AD, Google) → JWT with `tenant_id`, `roles`, `scopes`
- **Service-to-Service**: mTLS (SPIFFE/SPIRE) or API Keys (rotated quarterly)
- **Agents**: Per-host API Key (scoped to `metrics:write` only)

### Authorization (RBAC)
| Role | Permissions |
|------|-------------|
| `admin` | Tenant settings, user management, global quotas, all data |
| `editor` | Create/update dashboards, alert rules, recording rules |
| `viewer` | Read dashboards, query metrics, view alerts |
| `agent` | Write metrics only (no read) |

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.3 everywhere (public API, inter-service, Kafka, DB) |
| **At Rest (TSDB)** | AES-256 (NVMe self-encrypting drives) + application-level envelope encryption for WAL |
| **At Rest (ClickHouse/S3)** | SSE-S3 (AES-256) + customer-managed keys (KMS) |
| **At Rest (Aurora/Redis)** | AWS KMS managed keys |

### PII / Sensitive Data
- **Metric labels**: May contain PII (user_id, email in labels) → **Block at ingest**: label name deny-list (`user_id`, `email`, `ip`, `session_id`)
- **Label value sanitization**: Hash high-cardinality IDs (SHA-256 truncate to 8 chars) if needed
- **Audit Log**: All admin actions (rule create/delete, quota change, user invite) → immutable log (CloudTrail / custom)

### Abuse Prevention
- **Rate Limiting**: Token bucket per tenant (configurable: default 100K req/min write, 10K req/min query)
- **Cardinality Quotas**: Per-tenant series limit (default 1M); per-metric limit (default 100K)
- **Query Limits**: Max series per query (100K); max time range (365d); max step (1h); timeout (30s)
- **Tenant Isolation**: Separate Kafka consumer groups, TSDB shard affinity, query resource pools

### Audit Logging
- **Events**: Auth (login, token issue), Config (rule CRUD, quota change), Data (bulk delete, retention change)
- **Storage**: Append-only (Kafka topic → S3/ClickHouse); 7-year retention
- **Query**: Admin UI + API for compliance

---

## 10. Observability & Operations

### Metrics (The System Monitoring Itself)
| Category | Key Metrics |
|----------|-------------|
| **Ingest** | `ingest_samples_total`, `ingest_samples_dropped_total`, `ingest_latency_seconds`, `kafka_produce_latency`, `tsdb_head_block_series` |
| **Storage** | `tsdb_chunks_total`, `tsdb_disk_usage_bytes`, `tsdb_compaction_duration`, `rollup_lag_seconds` |
| **Query** | `query_duration_seconds`, `query_series_scanned`, `query_cache_hit_ratio`, `query_errors_total` |
| **Alerting** | `alert_evaluation_duration_seconds`, `alert_evaluation_lag_seconds`, `alerts_firing_total`, `notification_latency_seconds` |
| **System** | `cpu_usage`, `memory_usage`, `disk_io`, `network_throughput`, `gc_pause_seconds` |

### Logging
- **Format**: JSON (structured) with `timestamp`, `level`, `service`, `trace_id`, `span_id`, `tenant_id`
- **Correlation**: W3C TraceContext headers propagated through all services
- **Sampling**: Head-based (100% for errors, 10% for info) + tail-based (keep all traces with errors)
- **Storage**: Loki (recent 30d) + S3 (archived 1yr)

### Distributed Tracing
- **Instrumentation**: OpenTelemetry (Go, Java, Python SDKs)
- **Spans**: HTTP/gRPC/Kafka produce/consume, DB queries, cache ops
- **Backend**: Tempo (object storage) + Grafana
- **Key Traces**: Ingest path, Query path, Alert evaluation, Downsample job

### Alerting (On the Monitoring System)
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `IngestLatencyHigh` | p99 > 500ms for 5m | Critical | Scale ingestion; check Kafka lag |
| `IngestDropRate` | dropped > 1% for 5m | Critical | Check cardinality limits; scale TSDB |
| `TSDBDiskSpace` | > 80% | Warning | Add shards; trigger compaction |
| `RollupLag` | > 30 min | Warning | Scale downsample workers |
| `QueryLatencyHigh` | p99 > 5s for 5m | Warning | Scale query service; check cache hit rate |
| `AlertEvaluationLag` | > 120s | Critical | Scale evaluator; check streaming path |
| `NotificationFailureRate` | > 5% for 10m | Critical | Check receiver endpoints; DLQ |
| `HeartbeatMissing` | No `monitoring_heartbeat` for 2m | Critical | **Dead man's switch** - separate cluster |

### Operational Recovery
| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **Ingest Backlog** | Kafka consumer lag > 1M | Scale TSDB consumers; check WAL fsync latency; add partitions |
| **Query OOM** | Query scans too many series | Kill query; add series limit; use recording rules |
| **Cardinality Spike** | New label value creates 100K+ series | Identify metric+label; block label at ingest; drop existing series |
| **TSDB Node Down** | Health check fails | Auto-failover to replica; rebuild from peers |
| **Alert Storm** | 10K+ alerts firing | Alert Manager inhibition; group by service; silence root cause |
| **Rollup Backlog** | Lag > 2h | Pause non-critical downsample; prioritize recent; scale Flink |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale | Alternatives Considered |
|----------|--------|-----------|-------------------------|
| **Ingestion Model** | Hybrid (Pull for services, Push for serverless) | Pull gives target health visibility; Push needed for Lambda/Fargate | Pure Pull (Prometheus) - fails for short-lived; Pure Push - loses up/down signal |
| **Time-Series Storage** | Custom TSDB (LSM + Gorilla) on NVMe | 5M writes/sec requires write-optimized structure; B-tree too slow | PostgreSQL/TimescaleDB (write bottleneck); InfluxDB IOx (less mature); Cassandra (no compression) |
| **Rollup Store** | ClickHouse + S3 Parquet | Columnar for analytical queries; S3 for cost-effective cold tier | TimescaleDB continuous aggregates (less flexible); Druid (operational complexity) |
| **Label Index** | Inverted index (Redis + RocksDB) | Fast series matching for PromQL label matchers | PostgreSQL GIN index (too slow at 50M series); Elasticsearch (overkill) |
| **Alert Evaluation** | Dual-path (Cron + Flink Streaming) | Cron: simple, reliable for all rules; Streaming: sub-minute for critical | Cron only (latency > 1m); Streaming only (complex, exactly-once hard) |
| **Cardinality Control** | Hard limit at ingest (per-metric) | Prevents OOM/crash; predictable capacity | Soft limit with warning (still crashes); No limit (unbounded risk) |
| **Multi-Tenancy** | Shared infrastructure, logical isolation | Cost efficiency; operational simplicity | Dedicated clusters per tenant (costly); Separate databases (schema mgmt) |
| **Query Cache** | Redis with TTL by data age | Sub-second dashboards; cache invalidation by time | No cache (slow dashboards); Materialized views (stale data) |
| **Downsampling** | Async Flink jobs (5m → 1h) | Decouples from write path; exactly-once; scalable | In-TSDB continuous aggregates (couples write/read); Cron batch (laggy) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **TimescaleDB for all storage** | Write throughput limited by PostgreSQL WAL; compression not as good as Gorilla; hypertables don't solve cardinality |
| **Cassandra for raw metrics** | No native compression for time-series; read path requires merging many SSTables; tombstone issues on updates |
| **Elasticsearch for metrics** | Optimized for text search, not numeric time-series; heap pressure from fielddata; expensive at scale |
| **Pure Streaming Alerts (no cron)** | Flink CEP cannot express all PromQL (subqueries, histogram_quantile); operational complexity |
| **Agentless (eBPF only)** | Limited to kernel metrics; no application metrics; language-specific runtimes need user-space |
| **Single-region only** | Violates DR requirements; AZ outage = data loss risk |

### Bottlenecks & Limitations
1. **Cardinality is the hard limit**: No amount of sharding fixes unbounded label values; must enforce at ingest
2. **Query fan-out**: High-cardinality `group by` scans millions of series → mitigate with recording rules
3. **Alert evaluation cost**: 100K rules × complex PromQL = heavy query load → streaming path for critical only
4. **Downsample latency**: 5-10 min lag for rollups → not suitable for real-time alerting on aggregated data
5. **Label index rebuild**: Corruption requires full rebuild from chunks (hours at 50M series)
6. **Cross-tenant query isolation**: Noisy neighbor can consume query resources → need per-tenant query queues

### Future Improvements
1. **Native Histogram Support**: Native Prometheus histogram type (exponential buckets) for better quantization
2. **Remote Read/Write Federation**: Query across clusters (Thanos-style) for global view
3. **ML-Based Anomaly Detection**: Seasonal decomposition + forecasting for baseline alerts
4. **Adaptive Downsampling**: Variable resolution based on query patterns (keep high-res for queried series)
5. **Streaming SQL for Alerts**: Apache Flink SQL with PromQL UDF for unified evaluation
6. **Cost Attribution**: Per-team/per-service storage and query cost breakdown
7. **GitOps for Rules/Dashboards**: Sync from Git (ArgoCD/Flux) with validation

---

## Optional Specialized Deep Dives

### Multi-Tenancy
- **Data Isolation**: `tenant_id` in every table/partition; row-level security in PostgreSQL; separate Kafka consumer groups
- **Resource Quotas**: Per-tenant: max series (1M default), max ingest rate (100K/s), max query concurrency (10), max alert rules (1000)
- **Noisy Neighbor Prevention**: 
  - Ingest: Token bucket per tenant at API Gateway
  - Query: Per-tenant query queue with fair scheduling; max series scanned per query
  - Storage: TSDB shards shared but series tagged; compaction prioritizes by tenant quota usage
- **Cross-Tenant Queries**: Not allowed (security); federation via separate read-only cluster if needed

### Geo-Distribution
- **Active-Passive DR**: Primary region (us-east-1); DR region (us-west-2) with async replication
- **Kafka**: MirrorMaker 2 for cross-region replication (RPO < 1 min)
- **TSDB**: Cross-region replica (async WAL shipping); promote on failover
- **ClickHouse/S3**: Cross-Region Replication (CRR) for rollups
- **Aurora**: Global Database (RPO < 1s, RTO < 1 min)
- **Query Routing**: Route to nearest region; DR region read-only until failover

### Cost Optimization
| Component | Optimization |
|-----------|--------------|
| **TSDB (Hot)** | NVMe local SSD (i3en) vs EBS gp3; 3x replication only for hot 15d |
| **Rollup (Warm)** | ClickHouse on HDD (d3en) or gp3; 90d retention |
| **Rollup (Cold)** | S3 Standard-IA → Glacier Instant Retrieval → Glacier Deep Archive |
| **Query Cache** | Redis Cluster (cache.r6g) with TTL; evict cold dashboards |
| **Kafka** | Tiered storage (Confluent/Redpanda) to S3 for older segments |
| **Downsample** | Spot instances for Flink workers (fault-tolerant, interruptible) |
| **Cardinality** | Aggressive limits reduce series count → linear cost savings |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Hybrid Pull/Push Ingestion** — Pull for service health visibility; Push for serverless/ephemeral workloads
2. **Custom TSDB with Gorilla Compression** — LSM-tree + in-memory head blocks + WAL for 5M writes/sec on NVMe
3. **Tiered Storage with Async Downsampling** — Raw (15d, NVMe) → 5-min rollups (90d, ClickHouse) → 1-hour rollups (1yr, S3)
4. **Dual-Path Alert Evaluation** — Cron-based (reliable, all rules) + Flink Streaming (sub-minute, critical rules)
5. **Cardinality Enforcement at Ingest** — Hard per-metric series limits prevent unbounded memory/disk growth

### Biggest Technical Challenges
1. **Cardinality Explosion**: A single `user_id` label can create millions of series → solved by ingest-time limits + cardinality estimator + top-series reporting
2. **Write Throughput vs Durability**: 5M samples/sec with no data loss → solved by Kafka buffering + WAL + 3x cross-AZ replication
3. **Query Latency at Scale**: High-cardinality PromQL over 50M series → solved by label index pruning, rollup routing, query cache, recording rules
4. **Alerting Latency vs Correctness**: Sub-minute alerts with `for` duration semantics → solved by dual-path (streaming for speed, cron for correctness)
5. **Multi-Tenant Isolation on Shared Infra**: Noisy neighbor problem → solved by per-tenant quotas, fair scheduling, resource pools

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Availability (Ingest)** | Availability (async ack) | Strong durability guarantee per write (mitigated by Kafka acks=all) |
| **Query Freshness vs Cost** | Rollups for older data | Sub-minute granularity beyond 15d |
| **Alert Latency vs Complexity** | Dual-path | Operational complexity of Flink + cron |
| **Multi-Tenancy vs Isolation** | Logical isolation | No hard hardware isolation (cost) |
| **Cardinality Flexibility vs Stability** | Hard limits | User freedom to add arbitrary labels |

### Potential Follow-up Questions
1. **How would you handle a sudden 10x cardinality spike from a bad deploy?**
   - Ingest-time rejection with 429; identify offending label; emergency label drop via config push; alert on-call
2. **How do you compute p99 latency across 1000 hosts correctly?**
   - Client-side histograms with fixed buckets; server-side sum bucket counts; compute quantile from merged histogram
3. **What happens if the downsample job falls behind by 24 hours?**
   - Priority queue (recent first); scale Flink workers; temporarily reduce rollup resolution (15m instead of 5m); alert
4. **How do you prevent alert storms during a major outage?**
   - Alert Manager: grouping by service/region; inhibition (suppress child alerts when parent fires); silencing; notification rate limits
5. **How would you migrate from this design to a multi-region active-active setup?**
   - Thanos/Querier pattern: sidecars upload to S3; global querier fans out; deduplication via external labels; consistent hashing for ingest
6. **How do you handle late-arriving data (e.g., agent restart sends 1 hour of backlog)?**
   - Head block accepts out-of-order within 2h window; older data → separate "out-of-order" chunks merged at compaction; rejected if > 2h
7. **What's your strategy for schema evolution (new label, metric type)?**
   - Labels are schemaless (map); metric type stored per series; new types added to enum; backward compatible
8. **How do you test the system at scale before production?**
   - Synthetic load generator (5M samples/sec); chaos engineering (kill TSDB nodes, partition network); cardinality stress test; alert firing simulation