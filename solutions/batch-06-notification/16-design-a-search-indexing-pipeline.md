# System Design: Search Indexing Pipeline

## 1. Problem Understanding

### Problem Statement
Design a search indexing pipeline that ingests documents from multiple sources, processes them through an analysis pipeline, and makes them searchable via a distributed search engine (OpenSearch/Elasticsearch) with near-real-time freshness guarantees. The system must handle high-volume document ingestion, support complex search queries with relevance ranking, and provide autocomplete/suggestions.

### Clarifying Questions
| Question | Answer |
|----------|--------|
| What document types? | JSON documents (products, articles, logs, user-generated content) |
| Ingestion sources? | Database CDC, HTTP APIs, message queues, batch file uploads (S3) |
| Freshness SLA? | Near-real-time: documents searchable within 1-5 seconds of ingestion |
| Query types? | Full-text search, filtered search, autocomplete, fuzzy matching, geo-search |
| Multi-tenancy? | Yes, multiple tenants with data isolation and per-tenant quotas |
| Scale? | 10M documents/day ingestion, 50K search QPS peak, 1B total documents |
| Consistency? | Eventual consistency for search index; read-your-writes for critical paths |

### Scope & Assumptions
**In Scope:**
- Document ingestion from multiple sources (CDC, API, batch)
- Analysis pipeline (tokenization, stemming, NER, language detection)
- Distributed search index (OpenSearch/Elasticsearch)
- Search API with relevance ranking, filtering, pagination
- Autocomplete/suggestions service
- Index lifecycle management (rollover, ILM, frozen tier)
- Multi-tenancy with data isolation

**Out of Scope:**
- Web crawling (separate system)
- ML-based semantic/vector search (separate pipeline, but hybrid search mentioned)
- Query understanding/rewriting (handled at API layer)
- Custom analyzer development (uses built-in + standard plugins)

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Data Producers** | Services emitting documents (e-commerce catalog, CMS, logging pipeline) |
| **Search Consumers** | Frontend applications, internal tools, analytics dashboards |
| **Index Administrators** | Manage mappings, ILM policies, cluster scaling, reindexing |
| **Tenant Admins** | Configure per-tenant analyzers, synonyms, boost rules |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Ingest documents via HTTP API, Kafka, and S3 batch upload | P0 |
| FR2 | Support CDC from PostgreSQL/MySQL/DynamoDB via Debezium | P0 |
| FR3 | Apply analysis pipeline: tokenize, stem, lowercase, stopwords, synonyms, NER | P0 |
| FR4 | Index documents into OpenSearch with configurable mappings | P0 |
| FR5 | Search API: full-text, phrase, prefix, wildcard, fuzzy, range, geo | P0 |
| FR6 | Filtered search with boolean combinations (must/should/filter) | P0 |
| FR7 | Autocomplete/suggestions with prefix matching and popularity ranking | P1 |
| FR8 | Per-tenant index isolation with shared cluster (multi-tenancy) | P0 |
| FR9 | Index lifecycle: hot/warm/cold/frozen tiers, rollover, retention | P1 |
| FR10 | Reindexing support (mapping changes, version upgrades) | P1 |
| FR11 | Bulk indexing API with async status tracking | P0 |
| FR12 | Delete-by-query and document-level deletion | P0 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | Indexing latency (ingest → searchable) | ≤ 5 seconds (p99) |
| NFR2 | Search latency (p50 / p99) | ≤ 50ms / ≤ 200ms |
| NFR3 | Indexing throughput | 10M docs/day (≈ 115 docs/sec avg, 1K/sec peak) |
| NFR4 | Search throughput | 50K QPS peak, 10K QPS sustained |
| NFR4 | Availability | 99.9% (multi-AZ deployment) |
| NFR5 | Durability | No acknowledged document loss |
| NFR6 | Multi-tenancy isolation | No cross-tenant data leakage; per-tenant quotas |
| NFR7 | Scalability | Horizontal scaling to 10B documents |
| NFR8 | Security | Encryption at rest (KMS), in transit (TLS 1.3), RBAC |

### Out of Scope
- Semantic/vector search (separate pipeline, but hybrid search architecture noted)
- Query understanding/intent classification
- Real-time analytics/aggregations (use OpenSearch Dashboards / separate OLAP)
- Cross-cluster replication (future: CCR for DR)

---

## 3. Capacity Estimation

### Traffic Estimation
| Metric | Value | Calculation |
|--------|-------|-------------|
| Daily Active Users (DAU) | 5M | Given |
| Documents ingested/day | 10M | Given |
| Peak ingestion rate | 1,000 docs/sec | 10M / (24×3600) × 8.6 (peak factor) |
| Search QPS (peak) | 50,000 | Given |
| Search QPS (avg) | 10,000 | 50K / 5 |
| Read/Write ratio | 100:1 | 10K search / 100 index |

### Document Characteristics
| Parameter | Value |
|-----------|-------|
| Avg document size (JSON) | 2 KB |
| Avg indexed size (with _source) | 3 KB |
| Fields per document | 20-50 |
| Analyzed text fields | 5-10 |

### Storage Estimation
| Calculation | Value |
|-------------|-------|
| Daily raw ingestion | 10M × 2 KB = 20 GB/day |
| Daily indexed size (with replicas) | 20 GB × 1.5 (index overhead) × 2 (1 replica) = 60 GB/day |
| 30-day hot tier | 60 GB × 30 = 1.8 TB |
| 90-day warm tier | 60 GB × 60 = 3.6 TB |
| 1-year cold tier (compressed) | 60 GB × 275 × 0.3 = ~5 TB |
| **Total (1 year)** | **~10.4 TB** |
| With 3x growth buffer | **~31 TB** |

### Index Shard Sizing
| Parameter | Value | Rationale |
|-----------|-------|-----------|
| Target shard size | 30-50 GB | OpenSearch best practice |
| Hot tier shards (1.8 TB / 40 GB) | 45 shards | |
| Warm tier shards (3.6 TB / 40 GB) | 90 shards | |
| Total primary shards | 135 | |
| With 1 replica | 270 shards | |
| Shards per node (max) | 20-25 | Heap pressure limit |
| Minimum data nodes | 14 | 270 / 20 |

### Bandwidth Estimation
| Direction | Calculation | Value |
|-----------|-------------|-------|
| Ingestion ingress | 1,000 docs/sec × 2 KB | 2 MB/sec (16 Mbps) |
| Search egress (results) | 50K QPS × 10 KB avg response | 500 MB/sec (4 Gbps) |
| Cross-AZ replication | 2 MB/sec × 2 | 4 MB/sec |
| **Total network** | | **~5 Gbps peak** |

### Key Observations
1. **Search-heavy workload**: 100:1 read/write ratio → optimize for read throughput (replicas, caching, shard count)
2. **Shard count driven by storage, not write throughput**: 135 primaries for 10.4 TB
3. **Near-real-time requirement**: Refresh interval = 1s; avoid heavy merges during peak
4. **Multi-tenancy**: Shard allocation must respect tenant isolation (dedicated indices or routing)
5. **Autocomplete**: Requires edge-ngram or completion suggester → separate suggest index

---

## 4. API Design

### REST API Endpoints

#### Document Indexing
```
POST   /api/v1/tenants/{tenant_id}/indices/{index_name}/_doc
POST   /api/v1/tenants/{tenant_id}/indices/{index_name}/_bulk
GET    /api/v1/tenants/{tenant_id}/indices/{index_name}/_doc/{doc_id}
DELETE /api/v1/tenants/{tenant_id}/indices/{index_name}/_doc/{doc_id}
POST   /api/v1/tenants/{tenant_id}/indices/{index_name}/_delete_by_query
```

#### Search
```
GET  /api/v1/tenants/{tenant_id}/indices/{index_name}/_search
POST /api/v1/tenants/{tenant_id}/indices/{index_name}/_search
GET  /api/v1/tenants/{tenant_id}/indices/{index_name}/_msearch
```

#### Autocomplete / Suggestions
```
GET  /api/v1/tenants/{tenant_id}/indices/{index_name}/_suggest
POST /api/v1/tenants/{tenant_id}/indices/{index_name}/_suggest
```

#### Index Management
```
PUT    /api/v1/tenants/{tenant_id}/indices/{index_name}
GET    /api/v1/tenants/{tenant_id}/indices/{index_name}
DELETE /api/v1/tenants/{tenant_id}/indices/{index_name}
POST   /api/v1/tenants/{tenant_id}/indices/{index_name}/_rollover
POST   /api/v1/tenants/{tenant_id}/indices/{index_name}/_reindex
GET    /api/v1/tenants/{tenant_id}/indices/{index_name}/_stats
```

#### Async Bulk Status
```
POST   /api/v1/tenants/{tenant_id}/_bulk/async
GET    /api/v1/tenants/{tenant_id}/_bulk/async/{task_id}
```

### Request/Response Examples

#### Index Single Document
```http
POST /api/v1/tenants/acme/indices/products/_doc
Authorization: Bearer <jwt>
Content-Type: application/json
Idempotency-Key: idx-abc123

{
  "title": "Wireless Noise-Canceling Headphones",
  "description": "Premium over-ear headphones with 30hr battery",
  "category": "electronics.audio",
  "price": 299.99,
  "tags": ["wireless", "noise-canceling", "bluetooth"],
  "location": {"lat": 37.7749, "lon": -122.4194},
  "created_at": "2025-01-15T10:30:00Z"
}
```

**Response (201 Created):**
```json
{
  "_index": "products-2025.01",
  "_id": "doc_7f8a9b2c",
  "_version": 1,
  "result": "created",
  "_shards": {"total": 2, "successful": 1, "failed": 0},
  "_seq_no": 12345,
  "_primary_term": 1
}
```

#### Bulk Index (NDJSON)
```http
POST /api/v1/tenants/acme/indices/products/_bulk
Content-Type: application/x-ndjson

{ "index": { "_id": "1" } }
{ "title": "Product A", "price": 10.0 }
{ "index": { "_id": "2" } }
{ "title": "Product B", "price": 20.0 }
```

#### Search Request
```http
POST /api/v1/tenants/acme/indices/products/_search
Content-Type: application/json

{
  "query": {
    "bool": {
      "must": [
        {"multi_match": {"query": "wireless headphones", "fields": ["title^3", "description"]}}
      ],
      "filter": [
        {"range": {"price": {"gte": 50, "lte": 500}}},
        {"term": {"category": "electronics.audio"}}
      ]
    }
  },
  "sort": [{"_score": "desc"}, {"created_at": "desc"}],
  "from": 0,
  "size": 20,
  "highlight": {"fields": {"title": {}, "description": {}}},
  "track_total_hits": true
}
```

#### Search Response
```json
{
  "took": 12,
  "timed_out": false,
  "_shards": {"total": 10, "successful": 10, "skipped": 0, "failed": 0},
  "hits": {
    "total": {"value": 1250, "relation": "gte"},
    "max_score": 14.2,
    "hits": [
      {
        "_index": "products-2025.01",
        "_id": "doc_7f8a9b2c",
        "_score": 14.2,
        "_source": {...},
        "highlight": {
          "title": ["Wireless <em>Noise-Canceling</em> <em>Headphones</em>"]
        }
      }
    ]
  }
}
```

#### Autocomplete Request
```http
GET /api/v1/tenants/acme/indices/products/_suggest?prefix=wire&size=5
```

#### Autocomplete Response
```json
{
  "suggest": {
    "product-suggest": [
      {
        "text": "wire",
        "offset": 0,
        "length": 4,
        "options": [
          {"text": "wireless headphones", "_score": 0.95, "freq": 12500},
          {"text": "wireless earbuds", "_score": 0.87, "freq": 8900},
          {"text": "wireless charger", "_score": 0.72, "freq": 5400}
        ]
      }
    ]
  }
}
```

### Authentication & Authorization
- **Authentication**: JWT tokens issued by central auth service (Cognito/OIDC)
- **Authorization**: RBAC with tenant-scoped roles
  - `tenant:admin` — full index management
  - `tenant:writer` — index, bulk, delete
  - `tenant:reader` — search, suggest, get
- **API Gateway** validates JWT, extracts `tenant_id`, enforces quota

### Pagination & Filtering
- **Cursor-based pagination** for deep paging: `search_after` with tiebreaker `_doc`
- **Offset pagination** (`from`/`size`) limited to 10,000 (prevents deep paging OOM)
- **Filter pushdown**: All filter clauses execute in filter context (no scoring, cacheable)

### Idempotency
- **Idempotency-Key** header required for all write operations
- Server stores key → result mapping in DynamoDB (TTL 24h)
- Duplicate key returns original response (no double-indexing)

### Error Handling
| HTTP Code | Scenario | Retryable |
|-----------|----------|-----------|
| 400 | Invalid mapping, malformed query | No |
| 401 | Invalid/expired JWT | No (re-auth) |
| 403 | Tenant quota exceeded, RBAC denial | No |
| 404 | Index/document not found | No |
| 409 | Version conflict (optimistic locking) | Yes (with backoff) |
| 429 | Rate limit exceeded | Yes (exponential backoff) |
| 500 | Internal error | Yes |
| 503 | Cluster unavailable (red status) | Yes |

---

## 5. Data Model & Database Design

### Core Entities

#### Document (Indexed Entity)
| Field | Type | Description |
|-------|------|-------------|
| `_index` | keyword | Index name (tenant + logical index + date suffix) |
| `_id` | keyword | Unique document ID (UUID v7 or producer-provided) |
| `_source` | object | Original JSON document (stored, compressed) |
| `_meta.tenant_id` | keyword | Tenant identifier (for routing/security) |
| `_meta.ingested_at` | date | Pipeline ingestion timestamp |
| `_meta.source` | keyword | Source: `cdc`, `api`, `batch` |
| `_meta.version` | long | Optimistic locking version |

#### Index (Logical)
| Field | Type | Description |
|-------|------|-------------|
| `name` | keyword | Logical name (e.g., `products`) |
| `tenant_id` | keyword | Owning tenant |
| `alias` | keyword | Current write alias (e.g., `products-write`) |
| `mapping` | object | OpenSearch mapping JSON |
| `settings` | object | Index settings (shards, refresh, analysis) |
| `ilm_policy` | keyword | ILM policy name |
| `created_at` | date | Creation timestamp |

#### Mapping (Schema)
```json
{
  "properties": {
    "title": {
      "type": "text",
      "analyzer": "standard",
      "search_analyzer": "standard",
      "fields": {
        "keyword": {"type": "keyword"},
        "suggest": {"type": "completion", "analyzer": "simple"}
      }
    },
    "description": {
      "type": "text",
      "analyzer": "english",
      "search_analyzer": "english"
    },
    "category": {"type": "keyword"},
    "price": {"type": "float"},
    "tags": {"type": "keyword"},
    "location": {"type": "geo_point"},
    "created_at": {"type": "date"}
  },
  "dynamic_templates": [
    {
      "strings_as_keywords": {
        "match_mapping_type": "string",
        "mapping": {"type": "keyword", "ignore_above": 256}
      }
    }
  ]
}
```

#### Tenant Configuration
| Field | Type | Description |
|-------|------|-------------|
| `tenant_id` | keyword | PK |
| `name` | text | Display name |
| `quota_docs_per_day` | long | Daily ingestion limit |
| `quota_storage_gb` | long | Storage quota |
| `quota_search_qps` | long | Search rate limit |
| `custom_analyzers` | object | Tenant-specific analyzer definitions |
| `synonyms_sets` | object | Tenant-specific synonym graphs |
| `boost_rules` | object | Query-time boosting configuration |

### Database Selection

| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Search Index** | **Amazon OpenSearch Service** | Purpose-built for full-text search, inverted index, relevance scoring, near-real-time, horizontal scaling via shards, built-in analyzers, ILM, security |
| **Document Source (durable)** | **Amazon S3** | Immutable raw document storage for replay, reindex, compliance; versioning enabled; lifecycle to Glacier |
| **CDC Event Stream** | **Amazon MSK (Kafka)** | High-throughput, ordered, replayable event log; exactly-once semantics; partitions for parallelism |
| **Tenant Metadata / Quotas** | **Amazon DynamoDB** | Single-digit ms latency, strong consistency, serverless, TTL for idempotency keys |
| **Async Task Tracking** | **DynamoDB** | Bulk indexing job status, reindex progress |
| **Idempotency Keys** | **DynamoDB** | TTL-based deduplication (24h) |
| **Search Analytics / Logs** | **OpenSearch (separate domain)** | Query logs, slow query analysis, usage dashboards |

### Indexing Strategy

#### Shard Strategy
- **Time-based indices**: `tenant-{tenant_id}-{index_name}-{YYYY.MM.dd}` (daily rollover)
- **Primary shards per index**: Calculated by estimated daily volume
  - < 5 GB/day → 1 shard
  - 5-20 GB/day → 3 shards
  - 20-50 GB/day → 5 shards
  - > 50 GB/day → 10 shards
- **Replicas**: 1 for hot/warm, 0 for cold/frozen (restore from snapshot)
- **Routing**: `tenant_id` as routing key for single-shard queries (when tenant has dedicated index)

#### Index Lifecycle Management (ILM)
```
Phase: Hot (0-7 days)     →  SSD nodes, 1 replica, refresh=1s, force_merge=none
Phase: Warm (7-30 days)   →  SSD nodes, 1 replica, refresh=30s, force_merge=1 segment
Phase: Cold (30-365 days) →  HDD/UltraWarm, 0 replicas, readonly, force_merge=1
Phase: Frozen (>365 days) →  S3-backed (Frozen tier), 0 replicas, searchable snapshot
Phase: Delete (>2 years)  →  Snapshot deleted, index removed
```

#### Partitioning / Sharding
- **Document-level**: Hash of `_id` determines shard within index
- **Tenant-level**: Separate index per tenant (isolation) OR shared index with `tenant_id` routing
  - **Dedicated index**: > 100 GB/tenant → own index, own ILM
  - **Shared index**: < 100 GB/tenant → shared index, routing by `tenant_id`
- **Cross-tenant search**: Not supported (security boundary)

### Data Lifecycle
| Policy | Duration | Action |
|--------|----------|--------|
| Raw document retention (S3) | 7 years | Compliance, reindex source |
| Idempotency keys (DynamoDB) | 24 hours | Auto-expire |
| Bulk task metadata (DynamoDB) | 30 days | Auto-expire |
| Search query logs (OpenSearch) | 90 days | ILM rollover |
| Index snapshots (S3) | Per ILM | Daily incremental, weekly full |

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
flowchart TB
    subgraph Producers[Data Producers]
        CDC[CDC Sources\nPostgreSQL/MySQL/DynamoDB]
        API[HTTP API Producers]
        BATCH[Batch Upload\nS3/Files]
    end

    subgraph Ingestion[Ingestion Layer]
        GW[API Gateway\nAuth, Rate Limit, Quota]
        KAFKA[Message Queue\nKafka/MSK]
        DLQ[Dead Letter Queue]
    end

    subgraph Processing[Processing Pipeline]
        INGEST[Ingestion Workers\nValidation, Enrichment]
        ANALYZE[Analysis Pipeline\nTokenize, Stem, NER, LangDetect]
        ROUTE[Router\nTenant/Index Resolution]
    end

    subgraph Storage[Storage Layer]
        OPENSEARCH[(OpenSearch Cluster\nHot/Warm/Cold/Frozen)]
        S3_RAW[(S3 Raw Documents\nVersioned, Immutable)]
        S3_SNAP[(S3 Snapshots\nIncremental/Full)]
        DDB[(DynamoDB\nTenants, Quotas, Idempotency)]
    end

    subgraph Search[Search Layer]
        COORD[Query Coordinator\nRouting, Merge, Cache]
        SUGGEST[Suggest Service\nAutocomplete/Completion]
        CACHE[Query Cache\nRedis/OS Cache]
    end

    subgraph Mgmt[Management]
        ILM[ILM Manager\nRollover, Tiering, Delete]
        REINDEX[Reindex Orchestrator\nMapping Changes, Upgrades]
        MON[Monitoring\nCloudWatch, X-Ray, Dashboards]
    end

    CDC -->|Debezium| KAFKA
    API --> GW --> KAFKA
    BATCH -->|S3 Event| KAFKA

    KAFKA --> INGEST
    INGEST -->|Valid| ANALYZE
    INGEST -->|Invalid| DLQ
    ANALYZE --> ROUTE
    ROUTE --> OPENSEARCH
    ROUTE --> S3_RAW

    OPENSEARCH -->|Snapshot| S3_SNAP
    ILM --> OPENSEARCH
    REINDEX --> OPENSEARCH

    COORD --> OPENSEARCH
    COORD --> CACHE
    SUGGEST --> OPENSEARCH
    GW --> DDB
    INGEST --> DDB

    MON -.-> OPENSEARCH
    MON -.-> KAFKA
    MON -.-> INGEST
```

### AWS-Specific Architecture Diagram

```mermaid
flowchart TB
    subgraph DNS[DNS & Edge]
        R53[Route 53\nDNS + Health Checks]
        CF[CloudFront CDN\nWAF + DDoS Protection]
    end

    subgraph Edge[API Layer]
        APIGW[API Gateway\nREST + JWT Authorizer\nRate Limit + Quota]
        WAF[AWS WAF\nBot Control + Rate Rules]
    end

    subgraph Compute[Compute Layer]
        LAMBDA[Lambda\nIngestion Workers\nAsync, Auto-scale]
        FARGATE[ECS Fargate\nHigh-Throughput Workers\nService Auto Scaling]
        STEPFN[Step Functions\nReindex Orchestrator\nZero-Downtime Migration]
    end

    subgraph Streaming[Event Streaming]
        MSK[Amazon MSK\nKafka 3.6+ Multi-AZ\nDebezium CDC + Ingest Topics]
        EB[EventBridge\nILM Scheduler + DLQ Alerts]
        SNS[SNS\nDLQ Notifications\nOps Alerts]
        SQS_DLQ[SQS DLQ\nFailed Record Holding\nManual Reprocess]
    end

    subgraph Search[Search & Analytics]
        OS[OpenSearch Service\nMulti-AZ Domain\nHot/Warm/Cold/Frozen Tiers\nDedicated Masters + UltraWarm]
        OS_DASH[OpenSearch Dashboards\nTenant Analytics + Slowlog]
    end

    subgraph Cache[Caching]
        EC[ElastiCache Redis\nCluster Mode + Multi-AZ\nQuery Result Cache + Pub/Sub]
    end

    subgraph Storage[Storage Layer]
        S3_RAW[S3 Standard\nRaw Documents + Versioning\nLifecycle → Glacier → Deep Archive]
        S3_SNAP[S3 Standard-IA\nOpenSearch Snapshots\nCross-Region Replication]
        DDB[DynamoDB On-Demand\nTenants + Quotas + Idempotency\nTTL + Global Tables Option]
    end

    subgraph Security[Security & Secrets]
        KMS[AWS KMS\nEnvelope Encryption\nOpenSearch + S3 + MSK + DDB]
        SM[Secrets Manager\nDB Credentials + API Keys\nAuto-Rotation]
        IAM[IAM Roles\nLeast-Privilege per Component]
    end

    subgraph Observability[Observability]
        CW[CloudWatch\nMetrics + Alarms + Logs\nCustom Dashboards]
        XRAY[AWS X-Ray\nDistributed Tracing\nW3C TraceContext]
        CT[CloudTrail\nAudit Logs\nManagement + Data Events]
    end

    %% Producer Flows
    CDC_PROD[Debezium on RDS/EC2] -->|CDC| MSK
    API_PROD[Frontend / Services] -->|HTTPS| CF
    BATCH_PROD[ETL / Batch Jobs] -->|S3 Put| S3_RAW

    %% Ingestion Path
    CF --> WAF --> APIGW
    APIGW -->|Produce| MSK
    S3_RAW -->|S3 Event| EB -->|Trigger| LAMBDA
    LAMBDA -->|Consume| MSK
    FARGATE -->|Consume| MSK

    %% Processing
    LAMBDA -->|Validate + Enrich| OS
    LAMBDA -->|Write Raw| S3_RAW
    FARGATE -->|Validate + Enrich| OS
    FARGATE -->|Write Raw| S3_RAW

    %% Search Path
    API_PROD -->|Search| CF --> APIGW --> OS
    OS -->|Cache Miss| EC
    EC -->|Cache Hit| APIGW

    %% Management
    EB -->|Schedule| STEPFN
    STEPFN -->|Reindex| OS
    OS -->|ILM| S3_SNAP
    OS -->|Snapshot| S3_SNAP

    %% Security
    OS -.->|SSE-KMS| KMS
    S3_RAW -.->|SSE-KMS| KMS
    MSK -.->|Encryption| KMS
    DDB -.->|SSE-KMS| KMS
    LAMBDA -.->|Secrets| SM
    FARGATE -.->|Secrets| SM

    %% Observability
    LAMBDA -.->|Metrics/Logs| CW
    FARGATE -.->|Metrics/Logs| CW
    OS -.->|Metrics/Logs| CW
    MSK -.->|Metrics| CW
    APIGW -.->|Access Logs| CW
    LAMBDA -.->|Traces| XRAY
    FARGATE -.->|Traces| XRAY
    OS -.->|Traces| XRAY
    APIGW -.->|Traces| XRAY
    OS -.->|Audit| CT
    MSK -.->|Audit| CT
    DDB -.->|Audit| CT

    %% DLQ Flow
    LAMBDA -->|Failed x3| SQS_DLQ
    SQS_DLQ -->|Alert| SNS -->|Page| OPS[On-Call]
    FARGATE -->|Failed x3| SQS_DLQ

    classDef aws fill:#FF9900,color:#fff,stroke:#232F3E,stroke-width:2px;
    classDef managed fill:#1A73E8,color:#fff,stroke:#232F3E,stroke-width:2px;
    classDef storage fill:#00A86B,color:#fff,stroke:#232F3E,stroke-width:2px;
    classDef security fill:#D42B2B,color:#fff,stroke:#232F3E,stroke-width:2px;
    classDef obs fill:#7B61FF,color:#fff,stroke:#232F3E,stroke-width:2px;

    class R53,CF,APIGW,WAF,LAMBDA,FARGATE,STEPFN,MSK,EB,SNS,SQS_DLQ,OS,OS_DASH,EC,S3_RAW,S3_SNAP,DDB,KMS,SM,IAM,CW,XRAY,CT aws;
    class OS,MSK,DDB,EC,S3_RAW,S3_SNAP managed;
    class S3_RAW,S3_SNAP,DDB storage;
    class KMS,SM,IAM security;
    class CW,XRAY,CT obs;
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | Auth (JWT), rate limiting, quota enforcement, request routing | Amazon API Gateway + Lambda Authorizer |
| **Message Queue (MSK)** | Buffer ingestion events, decouple producers from consumers, replay capability | Amazon MSK (Kafka 3.6+) |
| **Ingestion Workers** | Validate schema, enrich (add metadata), deduplicate (idempotency), emit to analysis | AWS Lambda (async) / ECS Fargate (high throughput) |
| **Analysis Pipeline** | Language detection, tokenization, stemming, stopwords, synonyms, NER, custom analyzers | OpenSearch Ingest Pipelines / Lambda processors |
| **Router** | Resolve target index (alias), apply routing key, handle multi-tenancy | Lambda / Ingest Pipeline processor |
| **OpenSearch Cluster** | Distributed inverted index, search execution, relevance scoring, ILM | Amazon OpenSearch Service (multi-AZ) |
| **S3 Raw Bucket** | Immutable document store for replay, reindex, compliance | S3 Standard + Versioning + Lifecycle |
| **DynamoDB** | Tenant config, quotas, idempotency keys, async task tracking | DynamoDB On-Demand + TTL |
| **Query Coordinator** | Scatter-gather across shards, merge results, apply global ranking, cache | OpenSearch coordinating nodes + Redis cache |
| **Suggest Service** | Autocomplete via completion suggester / edge-ngram | OpenSearch suggest API |
| **ILM Manager** | Automated rollover, tier migration, retention enforcement | OpenSearch ILM + Lambda scheduler |
| **Reindex Orchestrator** | Zero-downtime reindex for mapping changes, version upgrades | Step Functions + Lambda + OpenSearch Reindex API |
| **Monitoring** | Metrics, logs, traces, alerts, dashboards | CloudWatch, X-Ray, OpenSearch Dashboards |

### Communication Patterns

| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Producer → Gateway | Synchronous | HTTPS/REST |
| Gateway → MSK | Async (fire-and-forget) | Kafka Producer API |
| MSK → Ingestion Workers | Async (poll) | Kafka Consumer API |
| Ingestion → Analysis | Sync (in-process) | Function call |
| Ingestion → OpenSearch | Async (bulk) | OpenSearch Bulk API |
| Ingestion → S3 | Async (put) | S3 PutObject |
| Search Client → Gateway | Synchronous | HTTPS/REST |
| Gateway → Query Coordinator | Sync (internal) | OpenSearch Transport/HTTP |
| ILM → OpenSearch | Async (scheduled) | OpenSearch ILM API |
| Reindex → OpenSearch | Async (long-running) | OpenSearch Reindex API |

### Request/Data Flows

#### Flow 1: Document Ingestion (API → Searchable)
```
1. Producer POST /indices/{index}/_doc with JWT + Idempotency-Key
2. API Gateway: Validate JWT → Extract tenant_id → Check quota (DDB) → Verify idempotency (DDB)
3. Gateway: Publish to MSK topic `ingest.{tenant_id}` with document + metadata
4. Ingestion Worker (Lambda): Consume batch from MSK
   a. Validate document against index mapping (cached)
   b. Check idempotency key in DDB (skip if seen)
   c. Enrich: add `_meta.ingested_at`, `_meta.source=api`, `_meta.version=1`
   d. Write raw document to S3 (tenant/date/uuid.json)
   e. Invoke Analysis Pipeline (OpenSearch Ingest Pipeline)
5. Analysis Pipeline:
   a. Language detection (if not specified)
   b. Apply analyzer chain per field (tokenize → lowercase → stopwords → stem → synonyms)
   c. NER extraction (optional, for entity fields)
   d. Generate completion suggester input for autocomplete fields
6. Router: Resolve write alias → target index (e.g., `tenant-acme-products-2025.01.15`)
7. Bulk index to OpenSearch (async, 5MB batches)
8. On success: Commit MSK offset, mark idempotency key done (DDB)
9. Document searchable after refresh_interval (1s default)
```

#### Flow 2: CDC Ingestion (Database → Searchable)
```
1. Debezium connector on source DB → captures binlog/CDC stream
2. Debezium publishes to MSK topic `cdc.{tenant_id}.{db}.{table}`
3. Ingestion Worker: Consume CDC events
   a. Parse envelope (before/after, op: c/u/d)
   b. Transform to target document schema (field mapping config)
   c. For DELETE: emit OpenSearch delete-by-id
   d. For INSERT/UPDATE: same as Flow 1 steps 4-8
4. Ordering: Partition by primary key → per-key ordering guaranteed
```

#### Flow 3: Search Query
```
1. Client GET/POST /indices/{index}/_search with JWT
2. API Gateway: Validate JWT → Extract tenant_id → Check search quota
3. Query Coordinator (OpenSearch coordinating node):
   a. Resolve search alias → concrete indices (e.g., `tenant-acme-products-*`)
   b. Apply tenant routing (if shared index)
   c. Parse query, apply security filter (tenant_id)
   d. Scatter to relevant shards (all for shared index, routed for dedicated)
   e. Each shard: Execute query → Top-K local results
   f. Coordinator: Merge Top-K → Global Top-K → Apply global rank boosts
   g. Fetch _source for final hits (if not in cache)
   h. Highlight snippets
4. Response cached in Redis (key: hash(query+filters), TTL: 5min)
5. Return to client via Gateway
```

#### Flow 4: Autocomplete
```
1. Client GET /indices/{index}/_suggest?prefix=wir
2. Gateway: Auth, quota
3. Suggest Service: Query OpenSearch completion suggester on `title.suggest` field
4. Results ranked by `weight` (popularity) + prefix match score
5. Return top 5-10 suggestions
```

### Technology Choices Justification

| Choice | Alternatives Considered | Rationale |
|--------|------------------------|-----------|
| **OpenSearch vs Elasticsearch** | Elasticsearch (self-managed), Elastic Cloud | OpenSearch: Apache 2.0, AWS-native, no licensing risk, feature parity, ISM/ILM built-in |
| **MSK vs Kinesis vs SQS** | Kinesis Data Streams, SQS FIFO | MSK: Kafka ecosystem, replay, exactly-once, partitioning, ordering keys, Connect/Debezium support |
| **Lambda vs ECS Fargate** | EC2 Auto Scaling, EKS | Lambda: Serverless, per-invocation billing, scales to zero; Fargate for sustained high throughput |
| **S3 for Raw Docs** | DynamoDB, OpenSearch _source only | S3: Cost-effective, immutable, versioned, lifecycle to Glacier, replay for reindex |
| **DynamoDB for Metadata** | PostgreSQL, Redis | DynamoDB: Serverless, single-digit ms, strong consistency, TTL, on-demand scaling |
| **Redis for Query Cache** | OpenSearch request cache, in-memory | Redis: Shared across coordinators, richer eviction, TTL, cluster mode |
| **Step Functions for Reindex** | Custom orchestrator, Airflow | Step Functions: Visual workflow, error handling, retries, long-running (1yr max), serverless |

---

## 7. Deep Dives & Critical Workflows

### 7.1 Core Workflow: Near-Real-Time Indexing Pipeline

```mermaid
sequenceDiagram
    participant Prod as Producer
    participant GW as API Gateway
    participant MSK as MSK/Kafka
    participant IW as Ingestion Worker
    participant AP as Analysis Pipeline
    participant OS as OpenSearch
    participant S3 as S3 Raw
    participant DDB as DynamoDB

    Prod->>GW: POST /_doc (JWT, Idempotency-Key)
    GW->>DDB: Check quota + idempotency
    GW->>MSK: Produce to ingest.{tenant}
    GW-->>Prod: 202 Accepted (async) or 201 (sync small)
    
    loop Poll Loop
        IW->>MSK: Fetch batch (max 1000 records)
        MSK-->>IW: Records + offsets
        
        par Process Each Record
            IW->>DDB: Check idempotency key
            alt Not Seen
                IW->>IW: Validate schema
                IW->>S3: Put raw document
                IW->>AP: Execute ingest pipeline
                AP-->>IW: Analyzed document
                IW->>OS: Bulk index (5MB batches)
                OS-->>IW: Success/Errors
                IW->>DDB: Mark idempotency done
            else Seen
                IW->>IW: Skip (dedup)
            end
        end
        
        IW->>MSK: Commit offsets
    end
    
    Note over OS: Refresh (1s) → Document searchable
```

**Key Design Decisions:**
- **Async acknowledgment**: Gateway returns `202 Accepted` for bulk/high-volume; `201` for single-doc with `?wait_for=true`
- **Bulk indexing**: 5MB batches, 1000 docs max, reduces network round-trips
- **Idempotency at ingestion**: Prevents duplicate indexing from producer retries
- **S3 raw write before index**: Guarantees durability for replay/reindex

### 7.2 Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent updates to same document** | Optimistic locking via `_version` or `if_seq_no`/`if_primary_term`; retry with backoff on 409 |
| **Concurrent bulk indexing same index** | OpenSearch handles concurrent bulk requests; shard-level locking |
| **Mapping changes during ingestion** | Ingestion workers cache mapping with TTL; on 400 (mapping conflict), refresh cache and retry |
| **CDC ordering per entity** | MSK partition key = primary key → all events for same entity go to same partition → ordered consumption |

### 7.3 Consistency Model

| Operation | Consistency | Notes |
|-----------|-------------|-------|
| **Index document** | Eventual (1-5s) | Visible after `refresh_interval` (default 1s); `?refresh=wait_for` for read-your-writes |
| **Bulk index** | Eventual | Same as single; `refresh=wait_for` waits for all shards |
| **Delete document** | Eventual | Same refresh semantics |
| **Search query** | Eventual | Reads from current segment + translog; may miss docs indexed < 1s ago |
| **Read-your-writes** | Strong (opt-in) | `?refresh=wait_for` on index + immediate search; adds ~50-200ms latency |
| **Cross-shard search** | Eventual | Each shard returns local view; coordinator merges |

**Rationale**: Search is inherently eventual; strong consistency would require synchronous replication across shards, killing write throughput. Read-your-writes via `refresh=wait_for` is the standard pattern for critical paths (e.g., "user just posted, show their post").

### 7.4 Caching Strategy

| Cache Layer | What | TTL | Invalidation |
|-------------|------|-----|--------------|
| **OpenSearch Request Cache** | Filter query results (bitsets) | N/A (LRU) | Auto on segment merge |
| **OpenSearch Query Cache** | Frequently used filter clauses | N/A (LRU, 10% heap) | Auto |
| **Redis Query Result Cache** | Full search responses (top 100) | 5 min | TTL + explicit on index write (pub/sub) |
| **Coordinator Node Filter Cache** | Shard-level filter bitsets | N/A | Segment merge |
| **Mapping Cache (Ingestion)** | Index mappings | 5 min | TTL + on 400 error |

**Cache Key Design (Redis):**
```
search:{tenant_id}:{index_pattern}:{hash(query+sort+filters+size)}
```

**Invalidation Strategy:**
- On successful bulk index → publish `index.{tenant_id}.{index}` event to Redis pub/sub
- Cache workers subscribe → delete matching keys (pattern-based)
- **Trade-off**: Eventual cache invalidation (seconds) acceptable for search; avoids cache stampede

### 7.5 Asynchronous Processing

#### MSK Topic Design
| Topic | Partitions | Retention | Key | Consumers |
|-------|------------|-----------|-----|-----------|
| `ingest.{tenant_id}` | 24 (6 per AZ) | 7 days | `doc_id` hash | Ingestion Workers |
| `cdc.{tenant_id}.{db}.{table}` | 48 | 7 days | Primary key | CDC Workers |
| `batch.{tenant_id}` | 12 | 30 days | `file_id` | Batch Workers |
| `dlq.ingest.{tenant_id}` | 6 | 30 days | `doc_id` | DLQ Processor |

#### Consumer Groups
- **Ingestion Workers**: One consumer group per tenant (or shared with tenant routing)
- **Parallelism**: Match partition count; scale consumers horizontally
- **Offset Management**: Auto-commit disabled; manual commit after successful OpenSearch bulk + S3 write

#### Retry & Dead Letter Queue
```mermaid
flowchart TB
    REC[Record] --> PROC[Process]
    PROC -->|Success| COMMIT[Commit Offset]
    PROC -->|Transient Error| RETRY{Retry < 3?}
    RETRY -->|Yes| BACKOFF[Exponential Backoff\n1s, 4s, 15s]
    BACKOFF --> PROC
    RETRY -->|No| DLQ[Send to DLQ Topic]
    DLQ --> ALERT[Alert On-Call]
    DLQ --> REPROCESS[Manual Reprocess\nAfter Fix]
```

**Idempotent Consumers**: Every record has unique `doc_id` + `tenant_id`; OpenSearch upsert (`index` op) is idempotent; DDB idempotency key prevents double-processing.

#### Ordering Guarantees
- **Per-document ordering**: Guaranteed by MSK partition key = `doc_id`
- **Cross-document ordering**: Not guaranteed (not needed for search)
- **CDC ordering**: Guaranteed per primary key (Debezium + MSK partition by PK)

### 7.6 Failure Scenarios & Recovery

| Failure | Detection | Recovery | RTO | RPO |
|---------|-----------|----------|-----|-----|
| **Ingestion Worker crash** | MSK consumer lag alert | Auto-restart (Lambda/ECS); resume from committed offset | < 1 min | 0 (committed offsets) |
| **OpenSearch node failure** | Cluster health = yellow/red | Auto-replica promotion; shard rebalance | < 5 min | 0 (replicas) |
| **OpenSearch AZ failure** | Cross-AZ health checks | Failover to surviving AZ; promote replicas | < 2 min | 0 |
| **MSK broker failure** | Controller election | ISR reassignment; producer retries | < 30 sec | 0 (acks=all) |
| **S3 write failure** | SDK exception | Retry with backoff; dead letter if persistent | < 1 min | 0 (retry) |
| **Mapping conflict** | 400 response | Refresh mapping cache; retry; alert if persistent | < 1 min | 0 |
| **Bulk indexing partial failure** | Bulk response errors | Retry failed items individually; DLQ after 3 retries | < 5 min | 0 |
| **Reindex job failure** | Step Functions failure | Resume from checkpoint; manual intervention if needed | < 30 min | 0 |
| **Cache stampede** | High latency, cache miss spike | Circuit breaker; fallback to OpenSearch; pre-warm | < 1 min | N/A |

### 7.7 Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **OpenSearch indexing throughput** | High indexing latency, queue buildup | Increase refresh_interval to 30s during bulk; use `wait_for_active_shards=1`; add data nodes; increase shard count |
| **Search latency (tail)** | p99 > 200ms | Add replicas; enable request cache; optimize mappings (disable norms on non-scored fields); use `terminate_after` |
| **MSK consumer lag** | Lag > 100K messages | Scale consumers; increase partition count; optimize processing (batch, async) |
| **Analysis pipeline CPU** | High Lambda duration / Fargate CPU | Pre-compile analyzers; avoid heavy NER on all docs; offload to async enrichment |
| **Shard count too high** | Cluster state large, slow master | Force merge warm/cold indices; reduce shards via shrink API; use fewer larger shards |
| **Hot shard (tenant skew)** | One shard 10x load | Dedicated index for large tenants; routing by tenant_id; key salting for hot keys |
| **Deep pagination** | High CPU, OOM | Enforce `search_after` cursor; limit `from+size` to 10K |
| **Large _source fetch** | High network, slow search | Use `stored_fields` / `docvalue_fields` for minimal fetch; disable `_source` for logging indices |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **API Gateway** | Managed (auto) | Request rate |
| **MSK** | Add partitions (online) | Consumer lag, throughput |
| **Ingestion Workers (Lambda)** | Concurrency auto-scale | Queue depth |
| **Ingestion Workers (Fargate)** | Service Auto Scaling | CPU > 70%, Memory > 80% |
| **OpenSearch Data Nodes** | Add nodes + rebalance | Disk > 75%, CPU > 70%, JVM heap > 75% |
| **OpenSearch Shards** | Split API (downtime) / Rollover (new index) | Shard > 50GB |
| **Replicas** | Update index settings | Search QPS > replica capacity |
| **Redis Cache** | Cluster mode (shards) | Memory > 80%, CPU > 70% |
| **DynamoDB** | On-demand (auto) | Request rate |

### Load Balancing
- **API Gateway**: Managed load balancing across Lambda/Fargate
- **OpenSearch**: Coordinating nodes distribute search requests across shard replicas (round-robin with adaptive replica selection)
- **MSK**: Producer partitioner (key hash) → even distribution; consumer group rebalance on scale

### Fault Tolerance
| Component | Redundancy | Failover |
|-----------|------------|----------|
| **OpenSearch** | 3 dedicated master nodes (multi-AZ); 1+ replicas per shard | Automatic master election; replica promotion |
| **MSK** | 3 AZs; ISR (In-Sync Replicas) min=2 | Controller failover; partition leader election |
| **Ingestion Workers** | Stateless; multiple instances | Auto-replace; offset commit ensures no loss |
| **S3** | 99.999999999% durability (11 9's) | Multi-AZ by default |
| **DynamoDB** | 3 AZs; global tables optional | Automatic failover |
| **Redis (ElastiCache)** | Multi-AZ with replica | Automatic failover (DNS switch) |

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 15 min | Multi-AZ OpenSearch; automated failover; warm standby in secondary region |
| **RPO (Recovery Point Objective)** | < 1 min | MSK replication (sync); OpenSearch replica sync; S3 cross-region replication (CRR) |
| **Backup** | Daily incremental, weekly full | OpenSearch snapshots to S3 (CRR to DR region) |
| **DR Region** | Warm standby (OpenSearch domain, MSK cluster) | Pilot light: domain exists, no data; restore from snapshot on failover |
| **Cross-Region Replication** | S3 CRR for raw docs + snapshots | Async, ~15 min lag |

### Performance Optimization

| Optimization | Impact |
|--------------|--------|
| **Index-time: `index_options: freqs` (not positions/offsets)** | 20-30% smaller index, faster indexing (if no phrase/span queries) |
| **Disable norms on non-scored fields** | Saves memory, faster scoring |
| **Use `keyword` not `text` for exact match** | No analysis, exact match, doc values for sorting/aggregations |
| **Force merge to 1 segment (warm/cold)** | Faster search, less memory |
| **Request cache for filters** | Sub-ms filter execution |
| **Shard request cache + query cache** | Reduces CPU on hot filters |
| **Adaptive replica selection** | Routes to least-loaded replica |
| **Search shard routing (tenant_id)** | Single-shard query for dedicated indices |
| **Async search for heavy queries** | Offloads long-running queries |
| **Fielddata off (use doc_values)** | Heap savings, off-heap storage |

---

## 9. Security & Data Protection

### Authentication
- **API Gateway**: Lambda Authorizer validates JWT (RS256) against JWKS endpoint
- **Token Claims**: `tenant_id`, `roles`, `scopes`, `exp`
- **Service-to-Service**: mTLS or IAM auth for internal calls (MSK, OpenSearch)

### Authorization (RBAC)
| Role | Permissions |
|------|-------------|
| `tenant:admin` | Index CRUD, mapping, ILM, reindex, quota config |
| `tenant:writer` | Index, bulk, delete, update |
| `tenant:reader` | Search, suggest, get, msearch |
| `tenant:analyst` | Search, aggregations, export (no write) |

**Enforcement**: API Gateway → OpenSearch Document Level Security (DLS) + Field Level Security (FLS) + tenant routing

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.3 everywhere: Client→Gateway, Gateway→MSK, Workers→OpenSearch, Workers→S3, OpenSearch internode |
| **At Rest (OpenSearch)** | AWS KMS managed keys (SSE-KMS); envelope encryption |
| **At Rest (S3)** | SSE-S3 (default) or SSE-KMS (compliance) |
| **At Rest (DynamoDB)** | AWS owned key (default) or KMS CMK |
| **At Rest (MSK)** | AWS KMS (broker storage) |
| **At Rest (ElastiCache)** | In-transit TLS + at-rest encryption (KMS) |

### PII / Sensitive Data Handling
- **Field-level encryption**: Client-side encryption for PII fields before indexing (OpenSearch sees ciphertext)
- **Data minimization**: Only index searchable fields; store full doc in S3 (encrypted)
- **Retention**: ILM delete phase enforces retention policy
- **Right to erasure**: Delete-by-query on `user_id` field; S3 object delete; purge from snapshots (manual)

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **Rate limiting** | API Gateway: 10K req/min per tenant (configurable); burst 2x |
| **Large payloads** | Max 10MB per request; bulk max 100MB |
| **Expensive queries** | Timeout 30s; `terminate_after` 10K; circuit breaker on queue |
| **Index explosion** | Quota on indices/tenant; shard count validation on create |
| **Malicious mappings** | Mapping validation regex; block dynamic mapping by default |

### Audit Logging
- **CloudTrail**: All API Gateway, OpenSearch, MSK, S3, DynamoDB management events
- **OpenSearch Audit Logs**: Indexing, search, authz decisions → separate OpenSearch domain
- **Retention**: 2 years (compliance)
- **Alerting**: Failed authz, bulk delete, mapping changes, snapshot restore

---

## 10. Observability & Operations

### Metrics (CloudWatch + OpenSearch Dashboards)

#### Ingestion Pipeline
| Metric | Target | Alert |
|--------|--------|-------|
| `ingest.latency.p99` | < 5s | > 10s |
| `ingest.throughput` | 1K docs/sec | < 100/sec for 5min |
| `msk.consumer.lag` | < 10K | > 100K |
| `ingest.errors.rate` | < 0.1% | > 1% |
| `ingest.dlq.size` | 0 | > 100 |

#### Search Performance
| Metric | Target | Alert |
|--------|--------|-------|
| `search.latency.p50` | < 50ms | > 100ms |
| `search.latency.p99` | < 200ms | > 500ms |
| `search.qps` | 50K peak | > 60K (capacity) |
| `search.errors.rate` | < 0.01% | > 0.1% |
| `search.cache.hit_rate` | > 80% | < 50% |

#### OpenSearch Cluster Health
| Metric | Target | Alert |
|--------|--------|-------|
| `cluster.status` | Green | Yellow > 5min, Red > 1min |
| `jvm.heap.usage` | < 75% | > 85% |
| `disk.usage` | < 75% | > 85% |
| `cpu.utilization` | < 70% | > 85% |
| `search.queue.size` | < 100 | > 500 |
| `indexing.queue.size` | < 200 | > 1000 |
| `segment.count` | Stable | Growing unbounded |

#### Business Metrics
| Metric | Description |
|--------|-------------|
| `documents.indexed.daily` | Per tenant, total |
| `search.queries.daily` | Per tenant, total |
| `unique.search.terms` | Vocabulary growth |
| `zero.result.rate` | Query quality indicator |
| `autocomplete.usage` | Suggest API calls |

### Logging
- **Structured JSON logs** (ECS format) from all components
- **Correlation IDs**: `x-request-id` propagated through Gateway → Workers → OpenSearch
- **Log Levels**: ERROR (failures), WARN (retries, throttling), INFO (key milestones), DEBUG (payload sampling 1%)
- **Centralized**: CloudWatch Logs → OpenSearch (observability domain) for querying
- **Key Log Events**: Ingestion start/end, bulk response, search query (sanitized), reindex progress, ILM transitions

### Distributed Tracing (AWS X-Ray)
- **Trace Context**: W3C TraceContext headers propagated end-to-end
- **Segments**: Gateway → MSK produce → Worker consume → Analysis → OpenSearch bulk → S3 put
- **Annotations**: `tenant_id`, `index_name`, `doc_count`, `error`
- **Sampling**: 10% of requests; 100% of errors
- **Use Cases**: Latency breakdown, bottleneck identification, error root cause

### Alerting (CloudWatch Alarms + SNS → PagerDuty/Slack)

| Alarm | Severity | Runbook |
|-------|----------|---------|
| `ClusterStatusRed` | P1 (Critical) | Check master nodes, disk, network; restart if needed |
| `HighConsumerLag` | P2 (High) | Scale consumers; check processing errors; pause producers if needed |
| `HighSearchLatencyP99` | P2 | Check queue size, CPU, hot shards; add replicas; enable cache |
| `DiskUsageHigh` | P2 | Trigger ILM force merge; add nodes; delete old indices |
| `DLQGrowing` | P2 | Inspect DLQ; fix root cause; reprocess |
| `QuotaExhausted` | P3 (Medium) | Notify tenant; auto-scale if configured |
| `SnapshotFailed` | P2 | Retry; check S3 permissions, disk space |

### Operational Recovery Procedures

| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **Search latency spike** | 1. Check cluster health<br>2. Check hot threads (`_nodes/hot_threads`)<br>3. Check queue sizes<br>4. Identify slow queries (slowlog) | Cancel heavy queries; add replicas; increase cache; scale nodes |
| **Ingestion pipeline stalled** | 1. Check MSK lag<br>2. Check worker logs/errors<br>3. Check OpenSearch indexing queue<br>4. Check DLQ | Restart workers; increase partitions; pause producers; fix mapping errors |
| **Index corruption / red shards** | 1. Check `_cluster/health`<br>2. Check shard allocation explain<br>3. Check disk/IO errors | Restore from snapshot; force allocate; reindex from S3 raw |
| **Tenant noisy neighbor** | 1. Identify high-usage tenant<br>2. Check quota config | Throttle tenant; move to dedicated index; increase cluster |
| **Mapping conflict epidemic** | 1. Check ingestion errors<br>2. Compare mapping vs documents | Fix mapping; reindex affected docs; update validation |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|------------------------|
| **OpenSearch over Elasticsearch** | Apache 2.0 license, AWS-native, no vendor lock-in, ISM/ILM built-in, security features free | Elasticsearch (SSPL license risk, paid features), self-managed ES (ops burden) |
| **MSK (Kafka) over Kinesis/SQS** | Replay capability, exactly-once, partitioning/ordering keys, Debezium CDC ecosystem, multi-consumer | Kinesis (shard limits, no replay beyond retention), SQS (no ordering, no replay) |
| **Time-based indices + ILM** | Natural alignment with retention, efficient tiering, easy delete-by-time, rollover manages shard size | Single index with delete-by-query (expensive, fragmentation), fixed indices (manual management) |
| **Async ingestion (202 Accepted)** | Decouples producer latency from indexing; absorbs bursts; enables bulk optimization | Synchronous (201) — blocks producer, limits throughput, no backpressure absorption |
| **S3 raw document store** | Immutable source of truth for replay/reindex/compliance; cost-effective; versioned | DynamoDB (costly at scale), OpenSearch _source only (no replay if index corrupted) |
| **Dedicated index per large tenant** | Isolation (noisy neighbor), custom mapping/analyzers, independent ILM, security boundary | Shared index with routing (simpler ops, but cross-tenant risk, shared mapping) |
| **Completion suggester for autocomplete** | Sub-ms prefix lookup, in-memory FST, built-in ranking by weight | Edge-ngram (larger index, slower), prefix query (scans terms, not real-time) |
| **Optimistic locking for updates** | No distributed lock overhead; retry on conflict is rare for search docs | Pessimistic locking (bottleneck), last-write-wins (data loss) |
| **Step Functions for reindex** | Visual workflow, built-in retries/checkpoints, long-running (1yr), serverless | Custom orchestrator (reinvent wheel), Airflow (ops overhead) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Elasticsearch on EC2/EKS** | Operational burden (upgrades, security, scaling); licensing uncertainty |
| **Kinesis Data Streams** | 1MB/sec/shard write limit; 7-day max retention (extendable but costly); no native replay to arbitrary offset; no Debezium sink |
| **SQS FIFO for ingestion** | No replay; 300K msg/s limit per queue; no ordering across groups; no exactly-once |
| **Single large index for all tenants** | Security risk (DLS/FLS complex), noisy neighbor, mapping conflicts, single ILM policy |
| **Synchronous indexing (wait_for)** | Adds 50-200ms per request; kills throughput; no burst absorption |
| **Redis as primary search index** | No full-text search, no relevance scoring, no distributed search |
| **PostgreSQL full-text search** | Not distributed, limited relevance, no horizontal scaling, no near-real-time at scale |
| **Custom analyzer service** | Reinventing OpenSearch analysis; adds latency, complexity, failure domain |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Shard count fixed at index creation** | Cannot reshard without reindex | Over-shard initially (use rollover); shrink API for downsizing |
| **Near-real-time = 1s minimum** | Not true real-time | `refresh=wait_for` for critical paths; accept for search |
| **Deep pagination limited** | `from+size` max 10K | Enforce `search_after` cursor pagination |
| **Cross-index search limited to 1000 indices** | Many daily indices over years | Use index aliases + date math; rollup/transform for old data |
| **Mapping changes require reindex** | Downtime or dual-write complexity | Zero-downtime reindex via alias swap; plan schema carefully |
| **JVM heap pressure** | Limits shards/node, fielddata | Doc values over fielddata; limit shards; monitor heap |
| **No native vector search (pre-2.9)** | Semantic search needs separate pipeline | Hybrid: OpenSearch 2.9+ k-NN + BM25; or separate vector DB |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **Hybrid BM25 + k-NN search** | Medium | Semantic + keyword in single query |
| **Query understanding/rewriting** | High | Intent detection, synonym expansion, spell correction |
| **Cross-cluster replication (CCR)** | Medium | Multi-region active-active for DR |
| **ML-powered relevance tuning** | High | Learning-to-rank from click logs |
| **Streaming SQL / OpenSearch Dashboards Lens** | Low | Self-service analytics for tenants |
| **Autoscaling based on search queue** | Medium | Predictive scaling for traffic spikes |
| **Tenant-aware circuit breakers** | Medium | Isolate noisy tenants automatically |

---

## Interview Summary

### Core Architectural Decisions (Top 5)

1. **OpenSearch + MSK + S3 + DynamoDB** — Purpose-built stack: OpenSearch for search, MSK for durable ordered event log with replay, S3 for immutable raw storage, DynamoDB for low-latency metadata. Each component does one thing well.

2. **Time-based indices with ILM (Hot/Warm/Cold/Frozen)** — Aligns storage cost with data value. Hot (SSD, 1s refresh) for recent, Warm (force-merged) for frequent access, Cold (HDD/UltraWarm) for occasional, Frozen (S3-backed) for compliance. Automated, no manual intervention.

3. **Async ingestion with idempotency** — Producers get `202 Accepted`; workers deduplicate via DynamoDB idempotency keys. Absorbs bursts, enables bulk optimization, guarantees exactly-once semantics end-to-end.

4. **Multi-tenancy via dedicated indices (large) + routing (small)** — Large tenants get isolation (security, noisy neighbor, custom analyzers). Small tenants share index with `tenant_id` routing for cost efficiency. API Gateway enforces quotas per tenant.

5. **Completion suggester for autocomplete** — In-memory FST (Finite State Transducer) gives sub-millisecond prefix lookup with weight-based ranking. Separate from main search index, optimized for prefix matching.

### Biggest Technical Challenges

1. **Near-real-time at scale**: Balancing `refresh_interval` (indexing throughput) vs freshness. Solution: 1s default, `wait_for` for read-your-writes, 30s during bulk loads.

2. **Tenant isolation without cost explosion**: Dedicated indices for large tenants, shared with routing for small. Quota enforcement at Gateway + OpenSearch DLS/FLS.

3. **Reindexing without downtime**: Step Functions orchestrates: create new index → reindex → alias swap → delete old. Checkpointed, resumable, handles mapping changes.

4. **Hot shard / noisy neighbor**: Per-tenant monitoring; dedicated index migration path; key salting for hot keys; circuit breakers.

5. **CDC ordering + exactly-once**: MSK partition by primary key + idempotent consumers (DDB dedup + OpenSearch upsert) = exactly-once per entity.

### Key Trade-offs

| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Latency** | Eventual (1-5s) | Strong consistency; read-your-writes requires opt-in latency |
| **Cost vs Isolation** | Tiered tenancy | Small tenants share resources; large tenants pay for isolation |
| **Flexibility vs Performance** | Fixed mappings (dynamic: false) | Schema-on-read flexibility; requires upfront schema design |
| **Operational Simplicity vs Control** | Managed OpenSearch/MSK | Fine-grained cluster tuning (JVM, circuit breakers) |

### Potential Follow-up Questions

1. **How would you handle a tenant requesting a custom analyzer not in the allowlist?**
   - Validate security/performance impact → add to tenant config → rolling index update via reindex

2. **What if a single document is 50MB (exceeds 10MB limit)?**
   - Reject at Gateway; suggest chunking or external storage (S3) with metadata indexing only

3. **How do you migrate from daily to hourly indices for a high-volume tenant?**
   - Update ILM policy → rollover triggers on size/age → new indices hourly → alias update

4. **How would you implement "search as you type" with sub-100ms latency?**
   - Completion suggester (already designed) + edge-ngram for infix + Redis cache for top prefixes

5. **What happens when OpenSearch cluster hits circuit breaker during traffic spike?**
   - Gateway returns 503 with retry-after; ingestion workers back off (MSK pause); alert fires; auto-scale triggers

6. **How do you handle GDPR "right to be forgotten" across all indices and snapshots?**
   - Delete-by-query on `user_id` across all tenant indices → S3 object delete → snapshot purge (manual, tracked)

7. **How would you add semantic/vector search to this pipeline?**
   - Add embedding generation step in Analysis Pipeline → k-NN index in OpenSearch 2.9+ → hybrid BM25 + k-NN query with reciprocal rank fusion

8. **What's your strategy for handling a "thundering herd" when a popular index is rebuilt?**
   - Reindex to new index with alias swap (zero-downtime); pre-warm cache; stagger reindex across shards; read from old index during transition