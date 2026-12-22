# System Design: Recommendation System Platform

## 1. Problem Understanding

### Problem Statement
Design a scalable, low-latency recommendation platform that serves personalized item recommendations (videos, products, posts, articles) to millions of users in real-time. The system must support candidate generation from a catalog of billions of items, ranking with ML models, A/B testing, online learning signals, and continuous model retraining from user interaction events.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What item types? | Generic: videos, products, posts, articles. Catalog size: 100M–1B items. |
| User scale? | 100M MAU, 30M DAU. |
| Latency budget? | P99 < 100ms for recommendation serving (candidate gen + ranking). |
| Freshness requirement? | New interactions reflected in recommendations within minutes (near-real-time). |
| Model types? | Collaborative filtering (ALS, matrix factorization), content-based (item embeddings), hybrid (two-tower, DeepFM), sequence models (SASRec, GRU4Rec). |
| Cold-start handling? | New users: popularity + demographic fallback. New items: content embeddings + exploration bandits. |
| A/B testing? | Required: multiple model versions, traffic splitting, statistical significance tracking. |
| Explainability? | Optional: feature attribution for top recommendations (SHAP/attention weights). |
| Multi-tenancy? | Single-tenant platform; multi-tenant isolation out of scope. |

### Scope & Assumptions
**In Scope:**
- Two-stage recommendation pipeline: candidate generation → ranking
- Offline training pipeline (batch + streaming) with feature store
- Online serving with feature lookup, model inference, A/B routing
- Event ingestion for interactions (click, view, purchase, dwell, like)
- Model evaluation, A/B experiment management, gradual rollout
- Monitoring, alerting, and observability

**Out of Scope:**
- Model architecture research (assume standard architectures)
- Feature engineering domain specifics (assume feature store provides features)
- Real-time bidding / ad serving (different latency/contract requirements)
- Cross-device identity resolution (assume user_id is resolved upstream)
- Content moderation / policy filtering (separate service)

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| End User | Receives recommendations via client apps (mobile, web, TV) |
| ML Engineer | Develops, trains, evaluates, deploys models |
| Data Engineer | Maintains pipelines, feature store, data quality |
| Product Manager | Defines experiment hypotheses, reviews metrics |
| Platform Operator | On-call, capacity planning, incident response |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Serve top-K personalized recommendations for a user/context | P0 |
| FR2 | Ingest user interaction events (click, view, purchase, dwell, like, share) | P0 |
| FR3 | Generate candidates via collaborative filtering, content-based, and hybrid methods | P0 |
| FR4 | Rank candidates with learned models (pointwise, pairwise, listwise) | P0 |
| FR5 | Support A/B testing with traffic splitting and metric tracking | P0 |
| FR6 | Retrain models periodically (daily/weekly) and on-demand | P1 |
| FR7 | Update user/item embeddings in near-real-time (streaming) | P1 |
| FR8 | Provide feature store for training/serving consistency | P1 |
| FR9 | Support cold-start for new users and new items | P1 |
| FR10 | Export training datasets and evaluation reports | P2 |
| FR11 | Model registry with versioning, lineage, rollback | P2 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | Recommendation latency (P99) | < 100ms (candidate gen + ranking) |
| NFR2 | Event ingestion latency (P99) | < 500ms end-to-end to feature store |
| NFR3 | Availability | 99.95% (multi-AZ deployment) |
| NFR4 | Throughput | 50K recommendations/sec peak; 1M events/sec ingestion |
| NFR5 | Model freshness | Embeddings updated within 5 min of interaction; full retrain daily |
| NFR6 | Scalability | Horizontal scaling to 1B items, 500M users |
| NFR7 | Consistency | Eventual consistency for embeddings; strong consistency for experiment assignment |
| NFR8 | Durability | Zero event loss (exactly-once processing for training data) |
| NFR9 | Security | Encryption at rest (AES-256), in transit (TLS 1.3), PII minimization |
| NFR10 | Cost efficiency | < $0.001 per 1K recommendations served |

### Out of Scope
- Ad auction / real-time bidding
- Cross-device user stitching
- Content moderation / safety filtering
- Model architecture innovation (use proven architectures)
- Multi-region active-active (single region with DR; multi-region in future)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| MAU | 100M | Given |
| DAU | 30M | 30% of MAU typical for consumer apps |
| Peak concurrent users | 5M | DAU × 0.15 (peak hour concentration) |
| Recommendations per user per day | 20 | Feed refreshes, detail pages, search |
| Daily recommendation requests | 600M | 30M DAU × 20 |
| Peak QPS (recommendations) | 50K | 600M / 86400 × 3 (peak factor) × 2 (burst) |
| Items in catalog | 500M | Videos + products + posts |
| Avg items per user history | 500 | Views + clicks + purchases |
| Interaction events per user per day | 50 | Implicit + explicit signals |
| Daily interaction events | 1.5B | 30M DAU × 50 |
| Peak event ingestion QPS | 150K | 1.5B / 86400 × 3 × 2 |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| Recommendation serving (read) | 95% | Candidate gen + ranking + feature lookup |
| Event ingestion (write) | 5% | High-volume append-only stream |
| Model training (batch read) | Periodic | Daily full scan; streaming micro-batches |

### Storage Estimation
| Data Type | Size per Record | Volume | Daily Growth | Total (30-day) |
|-----------|-----------------|--------|--------------|----------------|
| User embeddings (256-dim float32) | 1 KB | 100M users | 100 GB | 100 GB (overwritten) |
| Item embeddings (256-dim float32) | 1 KB | 500M items | 500 GB | 500 GB (overwritten) |
| Interaction events (raw) | 500 B | 1.5B/day | 750 GB | 22.5 TB |
| Training datasets (parquet) | 200 B/row | 1B rows/day | 200 GB | 6 TB |
| Feature store (user + item features) | 2 KB | 600M entities | 1.2 TB | 1.2 TB (overwritten) |
| Model artifacts | 500 MB | 10 versions | 5 GB | 5 GB |
| A/B experiment logs | 1 KB | 50K req/sec | 4.3 GB | 130 GB |
| **Total (hot + warm)** | | | **~2.8 TB/day** | **~30 TB** |

**Storage Tiering:**
- Hot (SSD/NVMe): Embeddings, feature store, recent 7 days events → ~3 TB
- Warm (S3 Standard): 7–30 days events, training datasets → ~15 TB
- Cold (S3 Glacier): >30 days raw events, old model artifacts → ~12 TB

### Bandwidth Estimation
| Direction | Volume | Calculation |
|-----------|--------|-------------|
| Ingress (events) | 750 GB/day = 8.7 MB/s avg, 26 MB/s peak | 1.5B events × 500 B |
| Egress (recommendations) | 600M × 2 KB = 1.2 GB/day = 14 MB/s avg | 50 items × 40 B/item |
| Inter-service (feature lookup) | 50K QPS × 2 KB = 100 MB/s | Redis/ElastiCache |
| Training data shuffle | 200 GB/day = 2.3 MB/s avg | Spark/Flink shuffle |

### Key Observations
1. **Embedding lookup dominates latency** — must be in-memory (ElastiCache Redis) with < 5ms P99.
2. **Event ingestion is write-heavy, append-only** — Kafka + Flink for exactly-once streaming to feature store.
3. **Candidate generation must be sub-10ms** — ANN index (HNSW) on item embeddings in OpenSearch/ElastiCache.
4. **Training is batch + streaming hybrid** — daily full retrain (Spark on EMR/EKS) + hourly streaming updates (Flink).
5. **A/B assignment must be consistent** — deterministic hashing (user_id + experiment_id) in API Gateway.

---

## 4. API Design

### API Endpoints
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/recommendations` | Get top-K recommendations for user/context |
| `POST` | `/v1/events` | Ingest user interaction event (batch supported) |
| `GET` | `/v1/models/{model_id}` | Get model metadata, metrics, status |
| `POST` | `/v1/experiments` | Create A/B experiment |
| `GET` | `/v1/experiments/{exp_id}/results` | Get experiment metrics, significance |
| `POST` | `/v1/training/trigger` | Trigger on-demand model retrain |
| `GET` | `/v1/features/user/{user_id}` | Get user features (for debugging) |
| `GET` | `/v1/features/item/{item_id}` | Get item features (for debugging) |

### Request / Response

#### Get Recommendations
```http
POST /v1/recommendations
Content-Type: application/json
Authorization: Bearer <jwt>
X-Request-Id: <uuid>  # Idempotency key for retry safety

{
  "user_id": "usr_abc123",
  "context": {
    "surface": "home_feed",
    "device": "mobile",
    "locale": "en-US",
    "session_id": "sess_xyz789"
  },
  "params": {
    "k": 20,
    "candidate_pool": 500,
    "filters": ["exclude_watched", "content_rating:PG"],
    "diversity": 0.3
  }
}
```

```json
{
  "recommendations": [
    {
      "item_id": "item_vid_456",
      "score": 0.92,
      "rank": 1,
      "model_version": "rank_v3.2.1",
      "explanation": {"top_features": ["genre:action", "actor:tom_cruise"]}
    }
  ],
  "experiment": {"id": "exp_rank_v3_vs_v4", "variant": "treatment"},
  "request_id": "req_uuid",
  "latency_ms": 42
}
```

#### Ingest Event
```http
POST /v1/events
Content-Type: application/json
Authorization: Bearer <jwt>

{
  "events": [
    {
      "event_id": "evt_uuid_1",
      "user_id": "usr_abc123",
      "item_id": "item_vid_456",
      "event_type": "click",
      "timestamp": "2026-01-15T10:30:00.123Z",
      "context": {"surface": "home_feed", "position": 3},
      "value": 1.0
    },
    {
      "event_id": "evt_uuid_2",
      "user_id": "usr_abc123",
      "item_id": "item_vid_789",
      "event_type": "purchase",
      "timestamp": "2026-01-15T10:31:00.000Z",
      "value": 29.99
    }
  ]
}
```

```json
{
  "accepted": 2,
  "rejected": 0,
  "event_ids": ["evt_uuid_1", "evt_uuid_2"]
}
```

### Authentication / Authorization
- **Authentication**: JWT issued by auth service (Cognito/OIDC). Validated at API Gateway.
- **Authorization**: 
  - `recommendations:read` — client apps, internal services
  - `events:write` — client apps, event collectors
  - `models:read` — ML engineers, internal tools
  - `experiments:write` — PMs, ML engineers
  - `training:trigger` — ML engineers, automation
- **Rate Limiting**: Token bucket per client_id (1000 req/min for recommendations, 5000 events/min).

### Pagination / Filtering
- Recommendations: cursor-based pagination via `next_cursor` in response (opaque token encoding last rank + timestamp).
- Filters: `exclude_item_ids`, `content_categories`, `price_range`, `freshness_hours`.

### Idempotency
- **Event ingestion**: Client-generated `event_id` (UUID v7). Server deduplicates via Redis SETNX with 7-day TTL. Exactly-once semantics for training data.
- **Recommendations**: `X-Request-Id` for retry safety; responses cached 100ms for identical requests.

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| 400 | Invalid request (missing user_id, malformed JSON) | No |
| 401 | Invalid/expired JWT | No (refresh token) |
| 403 | Insufficient scope | No |
| 404 | User/item not found (cold start) | No (fallback to popularity) |
| 429 | Rate limit exceeded | Yes (exponential backoff) |
| 500 | Internal error (model service down) | Yes |
| 503 | Service overloaded (circuit breaker open) | Yes |
| 504 | Upstream timeout (feature store, model) | Yes |

---

## 5. Data Model & Database Design

### Core Entities
```mermaid
erDiagram
    USER ||--o{ INTERACTION : generates
    ITEM ||--o{ INTERACTION : receives
    USER ||--o{ USER_EMBEDDING : has
    ITEM ||--o{ ITEM_EMBEDDING : has
    USER ||--o{ USER_FEATURES : has
    ITEM ||--o{ ITEM_FEATURES : has
    MODEL ||--o{ MODEL_VERSION : versions
    EXPERIMENT ||--o{ EXPERIMENT_VARIANT : contains
    EXPERIMENT_VARIANT ||--o{ MODEL_VERSION : uses
    INTERACTION ||--o{ TRAINING_EXAMPLE : becomes
```

### Database Selection & Justification
| Data Type | Store | Justification |
|-----------|-------|---------------|
| User/Item embeddings (dense vectors) | **ElastiCache Redis** (Hash + HNSW via Redis Stack) | Sub-ms ANN search, in-memory, TTL for freshness |
| User/Item features (sparse + dense) | **ElastiCache Redis** (Hash) + **DynamoDB** (persistent backup) | Low-latency point lookups; DynamoDB for durability |
| Interaction events (raw, immutable) | **Apache Kafka** (stream) → **S3** (Parquet, partitioned by date) | High-throughput append, replayable, cost-effective storage |
| Training datasets | **S3** (Parquet, Hive-partitioned) | Columnar, predicate pushdown, Spark/Flink native |
| Model artifacts & metadata | **S3** (artifacts) + **DynamoDB** (metadata, versioning) | Immutable artifacts; DynamoDB for query by model_id, status |
| A/B experiment config & results | **PostgreSQL (RDS/Aurora)** | Relational, ACID for experiment assignment consistency |
| User/Item catalog metadata | **DynamoDB** (PK: user_id/item_id) | Single-digit ms latency, unlimited scale, sparse attributes |
| Aggregated metrics / dashboards | **ClickHouse** (or Athena on S3) | OLAP for experiment metrics, funnel analysis |

### Schema Design

#### User Embedding (Redis Hash)
```
Key: "uemb:{user_id}"
Fields:
  - vector: BLOB (256 × float32 = 1024 bytes)
  - version: INT (model version that produced this)
  - updated_at: INT (unix ms)
  - norm: FLOAT (precomputed L2 norm for cosine)
TTL: 30 days (refresh on activity)
```

#### Item Embedding (Redis Hash + HNSW Index)
```
Key: "iemb:{item_id}"
Fields:
  - vector: BLOB (256 × float32)
  - version: INT
  - updated_at: INT
  - category: STRING (for filtered ANN)
  - popularity_score: FLOAT
TTL: 60 days (items less volatile)
```
**HNSW Index**: `FT.CREATE idx_items ON HASH PREFIX 1 "iemb:" SCHEMA vector VECTOR HNSW 6 DIM 256 TYPE FLOAT32 DISTANCE_METRIC COSINE category TAG`

#### User Features (Redis Hash)
```
Key: "ufeat:{user_id}"
Fields (sparse map):
  - age_bucket: "18-24"
  - gender: "F"
  - country: "US"
  - tenure_days: 365
  - lifetime_value: 1250.50
  - preferred_categories: ["action", "sci-fi"]
  - avg_session_min: 12.3
  - last_active: 1705312200000
TTL: 7 days
```

#### Item Features (Redis Hash)
```
Key: "ifeat:{item_id}"
Fields:
  - title: "Mission Impossible"
  - category: "action"
  - tags: ["tom_cruise", "spy", "franchise"]
  - release_year: 2023
  - duration_sec: 7200
  - content_rating: "PG-13"
  - language: "en"
  - popularity_rank: 1250
  - revenue_usd: 5000000
TTL: 30 days
```

#### Interaction Event (Kafka → S3 Parquet)
```json
{
  "event_id": "uuid",
  "user_id": "string",
  "item_id": "string",
  "event_type": "enum(view, click, purchase, like, share, dwell)",
  "timestamp": "int64 (ms)",
  "context": {
    "surface": "string",
    "position": "int",
    "session_id": "string",
    "device": "string"
  },
  "value": "float",  // dwell time, purchase amount, or 1.0
  "metadata": "map<string,string>"  // extensible
}
```
**S3 Partitioning**: `s3://recsys-events/date=2026-01-15/hour=10/part-00000.parquet`

#### Training Example (S3 Parquet)
```json
{
  "user_id": "string",
  "item_id": "string",
  "label": "float",  // 1.0 for positive, 0.0 for negative (sampled)
  "user_features": "map<string, float/string>",
  "item_features": "map<string, float/string>",
  "cross_features": "map<string, float>",  // user-item interactions
  "timestamp": "int64",
  "sample_weight": "float"
}
```

#### Model Metadata (DynamoDB)
```
PK: "MODEL#{model_id}"
SK: "VERSION#{version}"
Attributes:
  - model_id: "rank_two_tower"
  - version: "3.2.1"
  - framework: "tensorflow"
  - s3_path: "s3://recsys-models/rank_two_tower/v3.2.1/"
  - metrics: {"auc": 0.82, "ndcg@10": 0.45, "calibration": 0.98}
  - training_date: "2026-01-15"
  - status: "serving" | "staging" | "archived"
  - feature_schema_hash: "sha256"
  - experiment_ids: ["exp_rank_v3_vs_v4"]
```

#### Experiment Config (PostgreSQL)
```sql
CREATE TABLE experiments (
  id UUID PRIMARY KEY,
  name VARCHAR(255),
  hypothesis TEXT,
  status VARCHAR(50),  -- draft, running, completed, stopped
  traffic_allocation JSONB,  -- {"control": 0.5, "treatment": 0.5}
  variants JSONB,  -- [{"name": "control", "model_version": "v3.1"}, {"name": "treatment", "model_version": "v3.2"}]
  assignment_salt VARCHAR(64),  -- for deterministic hashing
  start_time TIMESTAMPTZ,
  end_time TIMESTAMPTZ,
  metrics_config JSONB,  -- primary: "ctr", guardrails: ["latency_p99", "revenue"]
  created_by VARCHAR(128),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE experiment_results (
  experiment_id UUID REFERENCES experiments(id),
  variant_name VARCHAR(128),
  metric_name VARCHAR(128),
  value DOUBLE PRECISION,
  confidence_interval JSONB,  -- {"lower": 0.042, "upper": 0.048}
  p_value DOUBLE PRECISION,
  sample_size BIGINT,
  computed_at TIMESTAMPTZ,
  PRIMARY KEY (experiment_id, variant_name, metric_name)
);
```

### Indexing Strategy
| Store | Index | Purpose |
|-------|-------|---------|
| Redis (embeddings) | HNSW on `vector` | ANN search for candidate generation |
| Redis (embeddings) | TAG on `category` | Filtered ANN (e.g., only "action" movies) |
| DynamoDB (catalog) | PK: user_id / item_id | Point lookups |
| DynamoDB (catalog) | GSI: category + popularity_rank | Trending by category |
| PostgreSQL (experiments) | PK: id | Experiment lookup |
| PostgreSQL (experiments) | Index: status + start_time | Active experiment queries |
| ClickHouse | Partition by date, order by (experiment_id, variant) | Fast experiment metric aggregation |

### Partitioning / Sharding
| Data | Strategy |
|------|----------|
| User embeddings/features | Hash sharding by `user_id` across Redis Cluster (16384 slots) |
| Item embeddings/features | Hash sharding by `item_id` across Redis Cluster |
| Kafka events | 100 partitions (key: `user_id` for ordering per user) |
| S3 events/training data | Hive partitioning: `date=YYYY-MM-DD/hour=HH/` |
| DynamoDB catalog | On-demand capacity; PK = user_id/item_id (natural hash) |
| PostgreSQL experiments | Single primary (low write volume); read replicas for dashboards |

### Data Lifecycle
| Data | Retention | Archival |
|------|-----------|----------|
| Raw Kafka events | 7 days (hot) | S3 Glacier after 30 days |
| Training datasets | 90 days | S3 Glacier after 1 year |
| Embeddings (Redis) | TTL 30/60 days (auto-refresh on activity) | Recomputed from training |
| Model artifacts | Indefinite (versioned) | S3 IA after 90 days |
| Experiment results | Indefinite | — |
| A/B assignment logs | 30 days | S3 for audit |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Layer"]
        App[Mobile/Web/TV Apps]
    end

    subgraph Edge["Edge & Gateway"]
        DNS[DNS / Geo-Routing]
        CDN[CDN]
        GW[API Gateway\nAuth, Rate Limit, Routing]
    end

    subgraph Online["Online Serving (Real-time)"]
        RecSvc[Recommendation Service\nCandidate Gen + Ranking]
        FeatStore[(Feature Store\nRedis Cluster)]
        EmbStore[(Embedding Store\nRedis + HNSW)]
        ModelSvc[Model Inference Service\nTensorFlow Serving / Triton]
        ExpSvc[Experiment Service\nAssignment + Logging]
    end

    subgraph Async["Async Event Processing"]
        Kafka[Event Bus\nKafka]
        Flink[Stream Processor\nFlink]
        Spark[Batch Processor\nSpark on EMR/EKS]
    end

    subgraph Storage["Storage Layer"]
        S3Raw[(S3 Raw Events\nParquet)]
        S3Train[(S3 Training Data\nParquet)]
        S3Model[(S3 Model Artifacts)]
        DDB[(DynamoDB\nCatalog + Model Metadata)]
        PG[(PostgreSQL\nExperiments)]
        CH[(ClickHouse\nMetrics)]
    end

    subgraph ML["ML Lifecycle"]
        Reg[Model Registry]
        Train[Training Pipeline\nDaily + Streaming]
        Eval[Evaluation & Validation]
        Deploy[Deployment Controller\nCanary + Rollback]
    end

    App --> DNS
    DNS --> CDN
    CDN --> GW
    GW --> RecSvc
    GW --> ExpSvc
    RecSvc --> FeatStore
    RecSvc --> EmbStore
    RecSvc --> ModelSvc
    RecSvc --> ExpSvc
    ExpSvc --> PG
    ModelSvc --> S3Model
    App -->|Events| GW
    GW --> Kafka
    Kafka --> Flink
    Flink --> FeatStore
    Flink --> S3Raw
    Kafka --> Spark
    Spark --> S3Train
    Spark --> Train
    Train --> S3Model
    Train --> Reg
    Reg --> Deploy
    Deploy --> ModelSvc
    Eval --> CH
    ExpSvc --> CH
    RecSvc --> CH
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | TLS termination, JWT validation, rate limiting, request routing, experiment assignment cookie | Kong / AWS API Gateway + Lambda@Edge |
| **Recommendation Service** | Orchestrates candidate generation → feature enrichment → ranking → response assembly; < 100ms P99 | Go / Java (Spring Boot) on EKS Fargate |
| **Candidate Generation** | ANN search on item embeddings (HNSW), collaborative filtering (user embedding → top-K items), content-based (item-to-item), popularity fallback | Redis Stack (HNSW), custom Go service |
| **Feature Store** | Low-latency feature lookup for user/item/context; online-offline consistency | Redis Cluster (online), S3/Parquet (offline), Feast-compatible |
| **Embedding Store** | Dense vector storage + ANN index; versioned embeddings per model | Redis Stack (HNSW), TTL-based refresh |
| **Model Inference Service** | Loads model artifacts, runs inference (TF/Torch/ONNX), batching, GPU/CPU autoscaling | Triton Inference Server / TF Serving on EKS (GPU nodes) |
| **Experiment Service** | Deterministic assignment (hash), variant routing, exposure logging, metric aggregation | Go service + PostgreSQL (config) + ClickHouse (metrics) |
| **Event Ingestion** | Validate, enrich, deduplicate, publish to Kafka | API Gateway → Kafka Connect / Lambda → Kafka |
| **Stream Processor (Flink)** | Exactly-once event processing: feature updates, embedding updates, training example generation, real-time metrics | Flink on EKS / EMR Serverless |
| **Batch Processor (Spark)** | Daily full retrain: feature join, negative sampling, training dataset generation, model training | Spark on EKS / EMR |
| **Training Pipeline** | Orchestrates training, validation, model packaging, registration | Kubeflow Pipelines / Airflow / Step Functions |
| **Model Registry** | Versioning, lineage, metadata, promotion gates (metric thresholds) | MLflow / custom on DynamoDB + S3 |
| **Deployment Controller** | Canary deployment, shadow traffic, automated rollback on metric regression | Argo Rollouts / Flagger |
| **Catalog Service** | User/item metadata CRUD, search, category browse | DynamoDB + OpenSearch |

### Communication Patterns
| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| Client → Gateway | Sync | HTTPS/2, gRPC | — |
| Gateway → Rec Service | Sync | gRPC | < 5ms |
| Rec Service → Feature Store | Sync | Redis protocol (pipelined) | < 5ms |
| Rec Service → Embedding Store | Sync | Redis + RediSearch | < 10ms |
| Rec Service → Model Inference | Sync | gRPC (batched) | < 30ms |
| Rec Service → Experiment | Sync | Local cache + gRPC | < 2ms |
| Event Ingestion → Kafka | Async | HTTP → Kafka | < 50ms ack |
| Flink → Feature Store | Async (sink) | Redis pipelined | < 100ms |
| Flink → S3 | Async (sink) | S3 multipart | — |
| Spark → S3 | Batch | S3 | — |
| Training → Model Registry | Async | S3 + DynamoDB | — |

### Request / Data Flow

#### Recommendation Serving (Critical Path)
```
1. Client → API Gateway (TLS, JWT, rate limit)
2. Gateway → Experiment Service: get variant for user (cached hash)
3. Gateway → Recommendation Service (gRPC)
4. Rec Service → Embedding Store: ANN search (user_emb → top-500 item_ids)
   - Parallel: Collaborative (user_emb), Content (seed items), Popularity
5. Rec Service → Feature Store: batch get user_features + item_features for candidates
6. Rec Service → Model Inference: batch score candidates (top-500 → top-20)
7. Rec Service: apply business rules (diversity, filters, deduplication)
8. Rec Service → Experiment Service: log exposure (async)
9. Response → Client (JSON + metadata)
```

#### Event Ingestion & Processing
```
1. Client → API Gateway: POST /events (batch)
2. Gateway: validate schema, deduplicate (Redis SETNX event_id), enrich (session, timestamp)
3. Gateway → Kafka: produce to `interactions` topic (key: user_id)
4. Flink (streaming):
   a. Windowed aggregation (5-min) → update user/item features in Redis
   b. Generate training examples (positive + negative sampling) → S3
   c. Update user embeddings (online ALS / gradient step) → Redis
   d. Emit metrics → ClickHouse
5. Spark (daily batch):
   a. Read events from S3 (last 30 days)
   b. Join with catalog, compute features
   c. Generate full training dataset → S3
   d. Trigger training pipeline
```

#### Model Training & Deployment
```
1. Training Pipeline (Kubeflow/Step Functions):
   a. Read training data from S3
   b. Train candidate gen (ALS, two-tower) + ranker (DeepFM, xgboost)
   c. Validate: offline metrics (AUC, NDCG, calibration), drift checks
   d. Package model + feature schema → S3
   e. Register in Model Registry (DynamoDB)
2. Deployment Controller:
   a. Detect new model version with status="staging"
   b. Deploy to canary (5% traffic) via Model Inference Service
   c. Monitor online metrics (CTR, latency, error rate) for 2 hours
   d. If guardrails pass → promote to 100%; else rollback
3. Experiment Service:
   a. For A/B tests: route per experiment config
   b. Log exposures + outcomes → ClickHouse
   c. Periodic statistical analysis → PostgreSQL results
```

### Technology Choices Justification

| Choice | Alternatives Considered | Rationale |
|--------|------------------------|-----------|
| **Redis Cluster + HNSW** for embeddings | Milvus, Pinecone, Weaviate, FAISS + custom service | Redis Stack provides HNSW natively, sub-ms latency, operational simplicity (already in stack), TTL support, hybrid TAG+vector filtering. Milvus/Pinecone add operational burden for marginal gain at this scale. |
| **Kafka + Flink** for streaming | Kinesis + Flink, Kafka + Spark Structured Streaming, Pulsar | Flink's exactly-once, event-time windows, keyed state (RocksDB), and savepoints are critical for correct feature/embedding updates. Kafka is the durable log standard. |
| **Spark on EKS/EMR** for batch | Flink batch, Databricks, Snowpark | Spark's mature MLlib, Parquet optimization, and EKS integration fit existing infra. Flink batch less mature for ML workloads. |
| **Triton Inference Server** | TF Serving, TorchServe, custom Python | Triton supports multi-framework (TF, PyTorch, ONNX, XGBoost), dynamic batching, model pipelining, GPU multi-instance (MIG). |
| **DynamoDB** for catalog/metadata | Cassandra, PostgreSQL, MongoDB | Single-digit ms at any scale, on-demand capacity, sparse attributes, TTL, global tables for DR. No operational overhead of Cassandra. |
| **PostgreSQL (Aurora)** for experiments | DynamoDB, CockroachDB | Relational schema for experiment config, ACID for assignment consistency, complex queries for analysis. Low write volume. |
| **ClickHouse** for metrics | Athena, Redshift, TimescaleDB | Columnar, fast aggregations, materialized views for experiment dashboards, cost-effective for append-heavy metrics. |
| **S3 + Parquet** for training data | HDFS, Delta Lake, Iceberg | Parquet is universal; Iceberg/Delta add ACID but add complexity. S3 is cheapest durable storage. |
| **Kubeflow Pipelines / Step Functions** for training orchestration | Airflow, Prefect, Dagster | Step Functions integrates natively with AWS (SageMaker, EMR, Lambda); Kubeflow for K8s-native. Both support retries, branching, human approval. |

---

## 7. Deep Dives & Critical Workflows

### 7.1 Core Workflow: Recommendation Serving (Step-by-Step)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ RECOMMENDATION SERVING FLOW (Target: P99 < 100ms)                          │
└─────────────────────────────────────────────────────────────────────────────┘

1. REQUEST RECEIVED
   ├─ API Gateway validates JWT, rate limit, extracts user_id
   ├─ Experiment Service: variant = hash(user_id + exp_salt) % 100
   │   └─ Returns: {model_version: "rank_v3.2", candidate_config: "hybrid_v2"}
   └─ Forward to Recommendation Service (gRPC, 2ms)

2. CANDIDATE GENERATION (Parallel, Target: < 20ms)
   ├─ Collaborative Filtering (User Embedding → ANN)
   │   ├─ Fetch user_emb from Redis (1ms)
   │   ├─ HNSW search on item embeddings: top-200 (5ms)
   │   └─ Filter: exclude_watched, category, freshness
   ├─ Content-Based (Seed Items → Item-to-Item)
   │   ├─ Get user's recent positive items (Redis, 1ms)
   │   ├─ For each seed: ANN search on item_emb (top-50 each, 5ms)
   │   └─ Merge + dedup
   ├─ Popularity / Trending Fallback
   │   └─ Precomputed top-K per category in Redis (1ms)
   └─ Union + Dedup → Candidate Pool (target 500 items)

3. FEATURE ENRICHMENT (Target: < 15ms)
   ├─ Batch fetch user_features (Redis MGET, 2ms)
   ├─ Batch fetch item_features for 500 candidates (Redis MGET, 5ms)
   ├─ Compute cross-features (user_category_affinity, price_sensitivity, 3ms)
   └─ Assemble feature tensor: [500, feature_dim]

4. RANKING (Target: < 30ms)
   ├─ Load model version from Experiment Service response
   ├─ Batch inference on Triton (GPU, dynamic batching, 20ms)
   ├─ Scores: [500] → top-20 by score
   └─ Calibration: Platt scaling / isotonic regression (precomputed)

5. POST-PROCESSING (Target: < 10ms)
   ├─ Diversity re-ranking (MMR, DPP, or category cap)
   ├─ Business rules: boost new items, suppress duplicates, content policy
   ├─ Attach explanations (top attention features / SHAP approx)
   └─ Format response

6. RESPONSE & LOGGING
   ├─ Return JSON to Gateway → Client
   ├─ Async log: exposure (user, item, rank, model_version, experiment)
   └─ Metrics: latency histogram, candidate_pool_size, cache_hit_rate
```

### 7.2 Candidate Generation Strategies (Rationale)

| Strategy | How It Works | When Used | Pros | Cons |
|----------|--------------|-----------|------|------|
| **Collaborative (User Emb → ANN)** | User embedding from ALS/two-tower → HNSW search on item embeddings | Primary for warm users | Captures cross-category preferences; personalized | Cold-start fails; embedding staleness |
| **Content-Based (Item-to-Item)** | Item embedding → ANN search for similar items | Seed from recent watches/purchases | Works for new users (session-based); explains via content | Limited to similar items; filter bubble |
| **Hybrid (Two-Tower)** | Query tower (user + context) → ANN on item tower | Unified candidate gen | Joint optimization; context-aware | Heavier model; needs more training data |
| **Popularity / Trending** | Precomputed top-K per category/time-window | Cold-start, fallback, exploration | Zero latency; covers long-tail | Not personalized; popularity bias |
| **Graph-Based (Random Walk)** | User-item bipartite graph → Personalized PageRank | Social / explicit follow graphs | High recall for connected users | Graph compute expensive; not for implicit only |

**Chosen Approach**: **Hybrid parallel candidate generation** — run collaborative, content-based, and popularity in parallel, union results. This maximizes recall and provides fallback. Weighted merge (collaborative 50%, content 30%, popularity 20%) before ranking.

### 7.3 Ranking Approaches (Rationale)

| Approach | Loss Function | Use Case | Latency |
|----------|---------------|----------|---------|
| **Pointwise** (Logistic/BCE) | `−[y log(p) + (1−y)log(1−p)]` | CTR prediction, calibration critical | Fast (single forward) |
| **Pairwise** (BPR, LambdaRank) | `−∑ log σ(s_i − s_j)` | Ranking quality (NDCG) | Medium (pair sampling) |
| **Listwise** (ListMLE, ApproxNDCG) | Direct NDCG optimization | Top-K quality | Slow (list-level) |

**Chosen Approach**: **Pointwise for serving (calibrated probabilities) + Pairwise/Listwise for training**.
- Serving model: DeepFM / DCNv2 trained with BCE + calibration layer → outputs well-calibrated probabilities for business logic (thresholding, revenue optimization).
- Training: Multi-task (CTR + CVR) with pairwise/listwise auxiliary loss for ranking metric alignment.
- **Why not listwise serving?** Listwise requires full candidate set at inference; pointwise allows independent scoring (parallelizable, cacheable).

### 7.4 Feature Store: Online-Offline Consistency

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ FEATURE STORE ARCHITECTURE                                                  │
└─────────────────────────────────────────────────────────────────────────────┘

OFFLINE (Training)                          ONLINE (Serving)
┌─────────────────────┐                     ┌─────────────────────┐
│ S3 (Parquet)        │                     │ Redis Cluster       │
│ Partitioned by date │                     │ TTL: 7 days         │
│ Full history        │                     │ Latest snapshot     │
└─────────┬───────────┘                     └──────────┬──────────┘
          │                                            │
          │  Feature Registry (Feast-compatible)       │
          │  - Feature definitions (SQL/transform)     │
          │  - Schema versioning                       │
          ▼                                            ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ MATERIALIZATION PIPELINE (Flink → Redis)                                    │
│ • Event-time windows (5-min tumbling)                                       │
│ • Exactly-once sinks (Redis + S3)                                           │
│ • Same transformation logic (shared library) for online/offline             │
└─────────────────────────────────────────────────────────────────────────────┘

CONSISTENCY GUARANTEES:
• Point-in-time correctness: Training uses feature values AS OF event timestamp
• Online serving uses latest materialized value (≤ 5 min stale)
• Schema validation: Feature schema hash stored with model; mismatch → alert
• Drift detection: Daily KS-test on feature distributions (online vs offline)
```

**Key Design Decisions**:
1. **Single transformation library** (Python/Go shared) used by both Flink (streaming) and Spark (batch) → eliminates training-serving skew.
2. **Event-time processing** in Flink with watermarks → correct windowed aggregations despite late events.
3. **Redis as online store** — not a separate "online store" service; Redis Cluster provides sharding, replication, TTL natively.
4. **Feature TTL = 7 days** — if user inactive, features expire; next request triggers on-demand compute (fallback to batch snapshot).

### 7.5 Online Learning / Near-Real-Time Embedding Updates

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ STREAMING EMBEDDING UPDATE (Flink)                                          │
└─────────────────────────────────────────────────────────────────────────────┘

Events (Kafka) → Flink Keyed by user_id
    │
    ├─ Window: 5-min tumbling (event-time, watermark 2-min)
    │
    ├─ State: UserEmbeddingState (RocksDB backend)
    │   └─ Current embedding vector (256-dim), step_count
    │
    ├─ Update Rule (Online ALS / SGD):
    │   For each positive interaction (user, item, value):
    │     1. Fetch item_emb from Redis (async, cached)
    │     2. Compute gradient: ∇ = (user_emb · item_emb - value) * item_emb + λ * user_emb
    │     3. user_emb ← user_emb - η * ∇
    │     4. Write back to Redis (async pipeline)
    │
    ├─ Checkpoint: Every 1 min (Flink distributed snapshot)
    │   └─ Exactly-once: Kafka offset + RocksDB state atomically
    │
    └─ Metrics: embedding_drift (cosine vs batch), update_latency, staleness
```

**Rationale**:
- **Online ALS/SGD** updates embeddings within minutes of interaction → captures session intent.
- **Flink keyed state** ensures per-user ordering; exactly-once prevents duplicate updates.
- **Batch retrain daily** corrects drift, re-optimizes global optimum.
- **Fallback**: If streaming lag > 10 min, serve batch embeddings (staleness metric alerts).

### 7.6 A/B Testing Framework

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ EXPERIMENT LIFECYCLE                                                        │
└─────────────────────────────────────────────────────────────────────────────┘

CREATE (PM/ML Engineer)
  ├─ Define: hypothesis, primary metric (CTR), guardrails (latency, revenue)
  ├─ Variants: control (current model), treatment (new model)
  ├─ Traffic: 50/50 (configurable), deterministic assignment
  └─ Salt: per-experiment random salt (prevents correlation across experiments)

ASSIGNMENT (Experiment Service - Hot Path)
  ├─ Input: user_id, experiment_id
  ├─ Hash: murmur3(user_id + salt) % 100 → bucket
  ├─ Lookup: bucket → variant (cached in Redis, 1ms)
  └─ Return: variant + model_version + config

LOGGING (Async, Fire-and-Forget)
  ├─ Exposure: {user_id, exp_id, variant, timestamp, request_id}
  ├─ Outcome: {user_id, exp_id, variant, metric_value, timestamp}
  └─ Buffered → Kafka → Flink → ClickHouse (aggregated per variant/minute)

ANALYSIS (Daily Batch + Real-time Dashboard)
  ├─ Sequential testing (mSPRT) for early stopping
  ├─ Guardrail checks: latency_p99 < 1.1×control, revenue ≥ control
  ├─ Minimum sample size: power=0.8, MDE=1% relative
  └─ Decision: Ship / Extend / Stop (recorded in PostgreSQL)

ROLLBACK (Automated)
  ├─ If guardrail violated → auto-stop experiment, route 100% to control
  ├─ Alert on-call (PagerDuty)
  └─ Post-mortem template auto-generated
```

**Rationale for Deterministic Hashing**:
- No sticky session / cookie needed → works across devices, stateless.
- Consistent assignment even if experiment service restarts.
- Enables "holdout" analysis (users never exposed to treatment).

### 7.7 Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent recommendation requests for same user** | Stateless Rec Service; Redis read-only for embeddings/features; no locks needed. |
| **Concurrent embedding updates (streaming)** | Flink keyed by `user_id` → single thread per key; exactly-once checkpoint. |
| **Concurrent model deployment** | Deployment Controller uses optimistic locking (DynamoDB condition expression) on model status. |
| **Concurrent experiment config updates** | PostgreSQL row-level locks; version column for optimistic concurrency. |
| **Training pipeline concurrent runs** | Kubeflow/Step Functions: max 1 concurrent run per pipeline; queue others. |

### 7.8 Consistency Model

| Data | Consistency | Rationale |
|------|-------------|-----------|
| Experiment assignment | **Strong** (deterministic hash) | Must be consistent across requests, devices, retries. |
| User/item embeddings | **Eventual** (≤ 5 min staleness) | Slight staleness acceptable; ranking robust to small embedding drift. |
| Feature values | **Eventual** (≤ 5 min) | Windowed aggregation; training uses point-in-time correctness. |
| Model artifacts | **Strong** (immutable S3 objects) | Versioned, never mutated; deployment reads specific version. |
| Interaction events | **Exactly-once** (Flink + Kafka transactions) | Training data correctness critical; deduplication via event_id. |
| A/B exposure logs | **At-least-once** (dedup at analysis) | Minor overcount acceptable; deduplicated by (user, exp, request_id). |

### 7.9 Caching Strategy

| Cache | Key | TTL | Invalidation | Hit Rate Target |
|-------|-----|-----|--------------|-----------------|
| User embedding | `uemb:{user_id}` | 30 days | On streaming update (write-through) | > 99% |
| Item embedding | `iemb:{item_id}` | 60 days | On batch retrain (write-through) | > 99% |
| User features | `ufeat:{user_id}` | 7 days | On streaming update (write-through) | > 95% |
| Item features | `ifeat:{item_id}` | 30 days | On catalog update (CDC → Kafka → Flink) | > 98% |
| Experiment assignment | `exp:{exp_id}:{user_id}` | 1 hour | Config change (pub/sub invalidation) | > 99% |
| Model metadata | `model:{model_id}:{version}` | 1 hour | Deployment (pub/sub) | > 99% |
| Recommendation response | `rec:{user_id}:{context_hash}` | 100 ms | Time-based (short for freshness) | ~30% (burst absorption) |

**Cache-Aside Pattern**: Rec Service reads Redis; on miss, computes/fetches from source (DynamoDB/S3) and populates. For embeddings, source is batch retrain output (S3 → Redis bulk load).

### 7.10 Asynchronous Processing

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ KAFKA TOPIC DESIGN                                                          │
└─────────────────────────────────────────────────────────────────────────────┘

Topic: interactions.raw
  Partitions: 100 (key: user_id)
  Retention: 7 days
  Producers: API Gateway (validated, deduplicated)
  Consumers: Flink (streaming), Spark (batch), S3 Connect (archive)

Topic: interactions.enriched
  Partitions: 100 (key: user_id)
  Retention: 3 days
  Producer: Flink (adds features, sessionization)
  Consumers: Training example generator, real-time dashboards

Topic: training.examples
  Partitions: 50 (key: user_id)
  Retention: 2 days
  Producer: Flink (positive + negative sampling)
  Consumer: Spark (daily dataset compaction)

Topic: model.deployment.events
  Partitions: 10
  Retention: 30 days
  Producer: Deployment Controller
  Consumers: Experiment Service (config reload), Monitoring

Topic: experiment.exposures
  Partitions: 20 (key: experiment_id)
  Retention: 30 days
  Producer: Rec Service (async buffer)
  Consumer: Flink → ClickHouse aggregation

DLQ: interactions.dlq
  Retention: 30 days
  Consumer: Manual replay / alerting
```

**Flink Job Design**:
- **Job 1: Feature Materialization** — Keyed by user_id/item_id, 5-min tumbling windows, Redis sink (exactly-once via two-phase commit).
- **Job 2: Embedding Update** — Keyed by user_id, online SGD, RocksDB state, Redis sink.
- **Job 3: Training Example Gen** — Keyed by user_id, negative sampling (popularity-based), S3 Parquet sink.
- **Job 4: Metrics Aggregation** — Windowed counts (exposures, clicks, revenue) per experiment/variant → ClickHouse.

**Retry / DLQ Strategy**:
- Transient errors (Redis timeout): exponential backoff (max 3 retries) within Flink.
- Poison pills (schema violation): route to DLQ, alert, manual fix + replay.
- Checkpoint interval: 1 min; savepoint on deploy/upgrade.

### 7.11 Failure Scenarios & Recovery

| Failure | Detection | Recovery | RTO | RPO |
|---------|-----------|----------|-----|-----|
| **Rec Service pod OOM/crash** | K8s liveness probe, 5xx spike | K8s restarts pod; request retried by client (idempotent) | < 30s | 0 |
| **Redis node failure** | ElastiCache auto-failover (multi-AZ) | Replica promoted; client retries with exponential backoff | < 60s | 0 (replicated) |
| **Redis AZ outage** | CloudWatch alarm, cross-AZ latency spike | Failover to standby AZ; cold cache rebuild from S3 (bulk load) | 5-10 min | < 5 min (streaming) |
| **Kafka broker loss** | ISR shrink, under-replicated partitions | ISR reassignment; producer acks=all ensures durability | < 2 min | 0 (acks=all) |
| **Flink job failure** | Checkpoint failure, backpressure | Restart from latest savepoint (1 min ago); exactly-once replay | < 5 min | < 1 min |
| **Model Inference GPU OOM** | Triton metrics, 503 errors | Autoscaling (add GPU nodes); request queue + circuit breaker | < 2 min | 0 |
| **Model serving bad version (regression)** | Canary metrics (CTR drop, latency spike) | Automated rollback (Deployment Controller); traffic 100% to previous | < 2 min | 0 |
| **Experiment Service DB outage** | PG connection pool exhaustion | Read from Redis cache (assignment cached 1hr); writes queue | < 1 min | 0 (assignment deterministic) |
| **S3 outage (region)** | API errors, CloudWatch | Cross-region replication (CRR) for model artifacts; training pauses | < 15 min | 0 (CRR) |
| **Training pipeline failure** | Step Functions/Kubeflow alert | Retry (3x); on persistent failure, alert ML engineer; previous model stays | < 30 min | N/A (batch) |

### 7.12 Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **Embedding ANN search latency** | P99 > 10ms at high QPS | - Redis Cluster: add shards (rebalance slots)<br>- HNSW: tune `ef_runtime` (accuracy/latency tradeoff)<br>- GPU-accelerated ANN (Milvus) if > 100K QPS |
| **Model inference latency** | P99 > 30ms, GPU utilization low | - Triton dynamic batching (max batch 32, timeout 1ms)<br>- Model optimization: ONNX Runtime, TensorRT, quantization (INT8)<br>- GPU MIG partitioning for multi-model |
| **Feature store MGET latency** | P99 > 15ms for 500 items | - Pipeline Redis commands (single RTT)<br>- Local cache (Caffeine) for hot user features<br>- Reduce candidate pool size (adaptive) |
| **Kafka consumer lag** | Lag > 1M messages | - Scale Flink parallelism (match partitions)<br>- Increase checkpoint interval (tradeoff: recovery time)<br>- Backpressure: Flink natural backpressure to source |
| **Training data skew** | Spark stragglers, OOM | - Salting for skewed keys (user_id + random)<br>- Adaptive query execution (AQE)<br>- Partition by user_id hash, not date only |
| **Experiment assignment contention** | PG connection pool exhaustion | - Cache assignment in Redis (1hr TTL)<br>- Deterministic hash = no DB read for steady state<br>- Connection pooling (PgBouncer) |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **API Gateway** | AWS API Gateway (managed) / Kong on EKS HPA | CPU > 70%, RPS > 10K/pod |
| **Recommendation Service** | EKS HPA (custom metric: queue_depth + latency) | P99 latency > 80ms, queue > 100 |
| **Model Inference (Triton)** | EKS HPA (GPU utilization + request queue) | GPU util > 70%, queue > 50 |
| **Redis Cluster** | Add shards (online resharding); read replicas | Memory > 70%, CPU > 60% |
| **Kafka** | Add partitions (pre-split to 100); add brokers | Consumer lag > 10K, broker disk > 70% |
| **Flink** | Increase parallelism (savepoint + restart) | Backpressure, checkpoint duration > 60s |
| **Spark** | Dynamic allocation (min/max executors) | Pending tasks > 50, executor idle timeout |
| **DynamoDB** | On-demand (automatic) / Provisioned with autoscaling | Throttled requests > 1% |
| **PostgreSQL (Aurora)** | Read replicas (up to 15); storage auto-scales | CPU > 70%, replica lag > 1s |

### Load Balancing
- **Client → Gateway**: AWS ALB / NLB (TLS termination, WAF)
- **Gateway → Rec Service**: gRPC load balancing (client-side with resolver, or Envoy sidecar)
- **Rec Service → Redis**: Redis Cluster client (slot-aware routing, no proxy)
- **Rec Service → Triton**: gRPC with round-robin + least-request (Envoy)
- **Kafka**: Producer partitioner (key: user_id) → consistent hashing

### Fault Tolerance
- **Multi-AZ Deployment**: All stateful services (Redis, Kafka, Flink, PostgreSQL, DynamoDB) deployed across 3 AZs.
- **Graceful Degradation**:
  - Candidate gen: if ANN fails → fallback to popularity cache
  - Ranking: if Triton fails → fallback to lightweight model (logistic regression on CPU)
  - Features: if Redis fails → serve from local cache (stale) + async refresh
  - Experiments: if PG fails → serve from Redis cache (1hr TTL)
- **Circuit Breakers**: Resilience4j / Go-breaker on all outbound calls (Rec Service → Model, Features, Experiments).
- **Bulkheads**: Separate thread pools / connection pools per downstream dependency.

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 15 min (region) | Cross-region model artifact replication (S3 CRR); Redis Global Datastore; Aurora Global DB |
| **RPO (Recovery Point Objective)** | < 1 min (streaming) | Kafka multi-AZ replication (ISR); Flink checkpoints to S3 (1 min); DynamoDB global tables |
| **Backup** | Daily | S3 versioning (model artifacts, training data); Aurora automated backups (35 days); Redis snapshots (daily) |
| **Failover Testing** | Quarterly | GameDay: simulate AZ loss, region loss, dependency failure |

### Performance Optimization
| Optimization | Impact |
|--------------|--------|
| **gRPC + Protobuf** for inter-service | 3-5× smaller payloads vs JSON; HTTP/2 multiplexing |
| **Redis pipelining** for batch feature lookup | 1 RTT for 500 keys vs 500 RTTs |
| **Triton dynamic batching** | 2-4× throughput on GPU; latency < 1ms overhead |
| **Model quantization (INT8)** | 2-4× latency reduction; < 1% accuracy loss |
| **Candidate pool adaptive sizing** | Reduce from 500 → 200 for high-latency percentiles |
| **Connection pooling** (HikariCP, Redis client) | Eliminate connection overhead |
| **JVM/Go tuning** (GC, GOMAXPROCS) | Reduce tail latency |
| **Placement groups** (EKS) | Co-locate Rec Service + Triton for < 1ms network |

---

## 9. Security & Data Protection

### Authentication
- **End Users**: JWT (RS256) issued by Cognito / OIDC provider. Validated at API Gateway (JWKS caching).
- **Service-to-Service**: mTLS (SPIFFE/SPIRE) or AWS IAM roles for service accounts (IRSA).
- **ML Engineers**: SSO (SAML/OIDC) + RBAC for model registry, experiment config.

### Authorization
| Resource | Policy |
|----------|--------|
| `/v1/recommendations` | `recommendations:read` scope (client apps) |
| `/v1/events` | `events:write` scope (client apps, collectors) |
| `/v1/models/*` | `models:read` (ML engineers), `models:write` (ML engineers + automation) |
| `/v1/experiments/*` | `experiments:read` (PM, ML), `experiments:write` (PM, ML leads) |
| `/v1/training/trigger` | `training:trigger` (ML engineers, automation) |
| Model Registry promotion | Requires approval (CodeOwners + metric gate) |

### Data Encryption
- **In Transit**: TLS 1.3 everywhere (ALB, gRPC, Kafka, Redis, DynamoDB, S3).
- **At Rest**: 
  - S3: SSE-S3 (AES-256) default; SSE-KMS for model artifacts (customer-managed key).
  - DynamoDB: Encryption at rest (AWS managed key).
  - Redis: In-transit TLS; at-rest encryption (ElastiCache encryption at rest).
  - Kafka: Encryption at rest (EBS encryption); in-transit TLS.
  - PostgreSQL (Aurora): Encryption at rest (KMS).

### PII / Sensitive Data
- **Minimization**: Recommendation service never logs raw user_id in plaintext (hashed in logs). Event ingestion hashes user_id for analytics (salted SHA-256).
- **Masking**: Feature store excludes direct identifiers (email, phone, IP). Only derived features (age_bucket, country).
- **Retention**: Raw events with user_id: 30 days hot, 1 year cold (Glacier), then purge. Aggregated metrics: indefinite.
- **Access Control**: 
  - Raw events: Data engineers only (IAM policy + Lake Formation).
  - Model training: Uses anonymized user_ids (consistent hash).
  - Audit: All access to raw events logged (CloudTrail + Lake Formation).

### Abuse Prevention
- **Rate Limiting**: Token bucket at API Gateway (per client_id, per user_id).
- **Event Validation**: Schema validation (Protobuf), size limits (1 MB/batch), deduplication (event_id).
- **Bot Detection**: Client-side signals (reCAPTCHA, device fingerprint) → risk score → throttle/block.
- **Recommendation Manipulation**: Monitor for anomalous patterns (e.g., coordinated clicks); shadow ranking for suspicious users.

### Audit Logging
- **Model Deployment**: Every deployment logged (who, version, metrics, approval).
- **Experiment Changes**: Config changes (who, diff, timestamp) in PostgreSQL audit table.
- **Data Access**: CloudTrail + Lake Formation for S3/DynamoDB; pgAudit for PostgreSQL.
- **Security Events**: Failed auth, rate limit exceeded, schema violations → SIEM (CloudWatch → Security Hub).

---

## 10. Observability & Operations

### Metrics (Business + Infrastructure)

#### Business Metrics (ClickHouse, 1-min granularity)
| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| `rec_requests_total` | Recommendation requests served | — |
| `rec_latency_p50/p95/p99` | End-to-end latency | P99 > 100ms (warn), > 200ms (critical) |
| `candidate_pool_size` | Avg candidates per request | < 100 (warn) |
| `cache_hit_rate` | Redis hit rate (embeddings, features) | < 95% (warn) |
| `ctr` | Click-through rate (per surface) | Drop > 5% vs 7d avg (warn) |
| `cvr` | Conversion rate (purchase/signup) | Drop > 10% vs 7d avg (warn) |
| `revenue_per_session` | Revenue attributed to recs | Drop > 10% (critical) |
| `experiment_exposure` | Users per variant | Imbalance > 10% (warn) |
| `model_version_distribution` | Traffic per model version | Unexpected version > 1% (critical) |

#### Infrastructure Metrics (CloudWatch / Prometheus)
| Component | Key Metrics |
|-----------|-------------|
| **EKS Pods** | CPU, memory, restart count, OOM kills, request latency, queue depth |
| **Redis** | Memory %, CPU %, hit rate, evictions, replication lag, command latency |
| **Kafka** | Consumer lag, under-replicated partitions, request latency, disk usage |
| **Flink** | Checkpoint duration, checkpoint size, backpressure, restart rate, latency |
| **Triton** | GPU utilization, memory, request queue, batch size, inference latency |
| **DynamoDB** | Throttled requests, latency, consumed capacity, storage |
| **Aurora** | CPU, connections, replica lag, deadlocks, query latency |
| **S3** | 5xx errors, latency, request count |

### Logging
- **Format**: JSON, structured fields: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `user_id_hash`, `event_type`, `message`, `context`.
- **Correlation**: `trace_id` propagated via gRPC metadata / HTTP headers (W3C TraceContext).
- **Sampling**: Head-based (100% for errors, 10% for info/debug); tail-based for latency outliers.
- **PII**: Never log raw user_id, item_id, or event content. Use hashed IDs.
- **Destinations**: CloudWatch Logs (hot, 7 days) → S3 (warm, 90 days) → Athena/ClickHouse (analysis).

### Distributed Tracing
- **Instrumentation**: OpenTelemetry (Go, Java, Python) auto-instrumentation + manual spans for critical sections.
- **Trace Flow**: Client → Gateway → Rec Service → (Feature Store, Embedding Store, Model Inference, Experiment) → Response.
- **Key Spans**: 
  - `candidate_generation` (child spans per strategy)
  - `feature_enrichment` (Redis MGET)
  - `model_inference` (Triton)
  - `post_processing`
- **Backend**: AWS X-Ray / Jaeger (EKS) → 30-day retention.
- **Sampling**: 100% for errors, 5% for success, 100% for experiment exposure traces.

### Alerting
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `RecLatencyP99High` | P99 > 200ms for 5 min | Critical | Check Triton queue, Redis CPU, candidate pool size |
| `RecErrorRateHigh` | 5xx > 1% for 2 min | Critical | Check downstream health (Triton, Redis, Kafka) |
| `FlinkCheckpointFailing` | Checkpoint failure > 3 consecutive | Critical | Check RocksDB state size, S3 write latency, Kafka lag |
| `KafkaConsumerLagHigh` | Lag > 100K for 10 min | Warning | Scale Flink parallelism; check backpressure |
| `RedisMemoryHigh` | Memory > 85% | Warning | Add shards; check TTL eviction; check for key leaks |
| `ModelDriftDetected` | KS-test p-value < 0.01 on feature dist | Warning | Trigger retrain; investigate data pipeline |
| `ExperimentGuardrailViolation` | Latency/revenue guardrail breached | Critical | Auto-stop experiment; notify PM/ML lead |
| `TrainingPipelineFailed` | Step Functions/Kubeflow failure | Warning | Check logs; retry; alert ML engineer |

### Operational Recovery
| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **High recommendation latency** | 1. Check Triton queue depth<br>2. Check Redis command latency<br>3. Check candidate pool size | - Scale Triton replicas<br>- Add Redis read replicas/shards<br>- Reduce candidate pool (config) |
| **Flink job stuck / backpressure** | 1. Flink UI: backpressure tab<br>2. Check sink latency (Redis, S3)<br>3. Check Kafka consumer lag | - Increase parallelism (savepoint + restart)<br>- Tune checkpoint interval<br>- Scale Redis/Kafka |
| **Model serving 503s** | 1. Triton metrics: GPU OOM, queue<br>2. Pod events: OOMKill<br>3. Model size vs GPU memory | - Add GPU nodes (autoscaling)<br>- Enable model quantization<br>- Reduce batch size |
| **Experiment assignment broken** | 1. Check PG connectivity<br>2. Check Redis cache hit rate<br>3. Check config version | - Failover to Redis cache (1hr TTL)<br>- Restart Experiment Service<br>- Verify PG failover |
| **Training data quality drop** | 1. Check feature drift alerts<br>2. Check event ingestion lag<br>3. Check negative sampling ratio | - Replay Flink from savepoint<br>- Fix upstream data bug<br>- Trigger manual retrain |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Rejected |
|----------|-----------|----------------------|
| **Two-stage pipeline (candidate gen → ranking)** | Scales to 1B items; candidate gen cheap (ANN), ranking expensive (ML) but on small set | Single-stage (score all items) — infeasible at scale; no candidate gen — recall too low |
| **Hybrid parallel candidate generation** | Maximizes recall; collaborative + content + popularity cover different user states | Single strategy (e.g., only collaborative) — cold-start fails, filter bubble |
| **Pointwise ranking with calibration** | Calibrated probabilities enable business logic (thresholding, revenue opt); fast serving | Pairwise/listwise serving — requires full candidate set, not parallelizable, no calibrated scores |
| **Flink for streaming (exactly-once)** | Correct feature/embedding updates; event-time windows; savepoints for upgrades | Spark Structured Streaming — weaker exactly-once, no keyed state RocksDB, higher latency |
| **Redis Cluster + HNSW for embeddings** | Sub-ms ANN, operational simplicity (existing Redis), TTL, hybrid filtering | Milvus/Pinecone — extra infra, cost; FAISS + custom service — operational burden |
| **Deterministic experiment assignment (hash)** | Stateless, consistent across devices/retries, no cookie/session needed | Random assignment with sticky cookie — breaks on new device, cookie loss, privacy |
| **S3 + Parquet for training data** | Universal format, columnar, predicate pushdown, cheap, Spark/Flink native | Delta Lake / Iceberg — ACID not needed (append-only), added complexity |
| **Triton Inference Server** | Multi-framework, dynamic batching, model pipelining, MIG support | TF Serving only — PyTorch/XGBoost models need conversion; custom — reinvent batching |
| **Online embedding updates (Flink SGD)** | Minutes-level freshness captures session intent; batch corrects drift daily | Batch-only — hours/days stale; pure online — no global convergence, instability |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Single-model end-to-end (retrieval + ranking joint)** | Inference latency too high; cannot scale retrieval to 1B items in model forward pass. |
| **Kinesis instead of Kafka** | Higher cost per GB; weaker ecosystem for Flink (Kafka is native); no transactional producer for exactly-once. |
| **Cassandra for embeddings** | No native ANN; would need custom index; higher latency than Redis. |
| **PostgreSQL for feature store** | Cannot meet < 5ms P99 for 500-item batch lookup; connection overhead. |
| **Airflow for training orchestration** | Less native AWS integration; Step Functions / Kubeflow better for ML pipelines (SageMaker, EMR). |
| **Client-side experiment assignment** | Trust issues; user can manipulate; server-side deterministic hash is tamper-proof. |
| **Real-time ranking model updates (continuous training)** | Operational complexity; risk of model degradation; daily batch + streaming embeddings is sweet spot. |
| **Graph-based candidate gen (PinSage, GraphSAGE)** | Requires explicit graph (follows, co-view); not available for pure implicit feedback; compute heavy. |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation Path |
|------------|--------|-----------------|
| **Redis memory cost at scale** | 500M items × 1 KB = 500 GB + overhead → ~$5K/month | Tiered memory (Redis on Flash / Memorystore tiered); compress embeddings (PQ, 8-bit) |
| **ANN recall vs latency tradeoff** | HNSW `ef_runtime` tunes recall/latency; 95% recall may miss niche items | Hybrid: ANN + exact re-rank for top-50; fallback to content-based for tail |
| **Cold-start for new items** | No interactions → no collaborative signal | Content embeddings (BERT/CLIP) + exploration bandit (Thompson sampling) |
| **Training-serving skew** | Feature transformation drift | Shared transformation library; daily drift detection; schema validation |
| **Experiment interference** | Multiple concurrent experiments bias results | Mutual exclusion groups; factorial design; holdout users |
| **Single-region deployment** | Region outage = total outage | Multi-region active-active (future): Global DynamoDB, Redis Global, Kafka MirrorMaker |

### Future Improvements

1. **Multi-Region Active-Active**: Deploy Rec Service + Triton + Redis Global in 2 regions; Route 53 latency-based routing; Kafka MirrorMaker for event replication.
2. **Learned Index for Candidate Gen**: Replace HNSW with learned index (e.g., RMI) for 10× memory reduction.
3. **AutoML for Model Architecture**: Neural Architecture Search (NAS) for ranking model; automated hyperparameter tuning (Katib/Optuna).
4. **Real-Time Personalization**: Session-based reranking (transformer over recent events) as lightweight second-stage.
5. **Causal Inference for Ranking**: Counterfactual estimation (DR, IPS) to debias position bias in training data.
6. **Feature Store v2**: Materialized views for common feature combinations; feature monitoring UI; automated feature discovery.
7. **Cost Optimization**: Spot instances for Spark/Flink training; Graviton for Rec Service; S3 Intelligent Tiering.

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Two-stage recommendation pipeline** — Candidate generation (ANN on embeddings) narrows 1B → 500; Ranking (DeepFM) scores 500 → 20. Enables sub-100ms latency at massive scale.
2. **Hybrid parallel candidate generation** — Collaborative (user embedding), Content-based (item-to-item), and Popularity run in parallel, unioned. Maximizes recall, handles cold-start, provides fallback.
3. **Flink exactly-once streaming for features/embeddings** — Event-time windows, keyed state (RocksDB), distributed snapshots. Updates embeddings within minutes; generates training examples; exactly-once guarantees correctness.
4. **Deterministic experiment assignment via hashing** — `murmur3(user_id + salt) % 100` → variant. Stateless, consistent across devices/retries, no cookies, tamper-proof.
5. **Redis Cluster + HNSW for embedding store** — Sub-ms ANN search, native TTL, hybrid TAG+vector filtering, operational simplicity (existing Redis infra). Avoids separate vector DB.

### Biggest Technical Challenges
1. **Training-serving consistency** — Solved by shared transformation library (Python/Go) used by both Flink (streaming) and Spark (batch), feature schema versioning hashed into model metadata, daily drift detection.
2. **Near-real-time embedding freshness vs. stability** — Online SGD in Flink updates per-user embeddings every 5 min; daily batch retrain corrects drift. Exactly-once checkpoints prevent duplicate updates.
3. **Latency budget allocation** — 100ms P99 split: 20ms candidate gen (parallel ANN), 15ms feature enrichment (Redis MGET pipeline), 30ms model inference (Triton dynamic batching), 10ms post-processing, 10ms network/overhead. Each component has strict budget and fallback.
4. **Scaling ANN to 500M items** — Redis Cluster shards HNSW index across 16384 slots; `ef_runtime` tuned for 95% recall @ < 5ms; read replicas for read scaling; tiered memory for cost.
5. **A/B testing at scale with guardrails** — Deterministic hashing + async exposure logging → ClickHouse → sequential testing (mSPRT) for early stopping; automated guardrail enforcement (latency, revenue) with instant rollback.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Recall vs Latency** | Hybrid candidate gen (3 strategies parallel) | 20ms budget for candidate gen; more strategies = higher latency |
| **Freshness vs Correctness** | Online SGD (5-min) + Daily batch | Online updates noisy; batch corrects but lags |
| **Consistency vs Availability** | Eventual for embeddings/features; Strong for experiments | Slight staleness acceptable for recs; experiments must be consistent |
| **Operational Simplicity vs Best-of-Breed** | Redis HNSW vs Milvus/Pinecone | Slightly lower recall/latency ceiling; but 10× easier to operate |
| **Model Complexity vs Serving Cost** | Pointwise calibrated (DeepFM) vs Listwise | Listwise better NDCF; but pointwise enables calibrated probabilities, parallel scoring, caching |

### Potential Follow-up Questions
1. **How would you handle a sudden traffic spike (e.g., viral event)?** — Adaptive candidate pool sizing (reduce from 500→200), Triton dynamic batching, EKS HPA with custom metrics, circuit breakers to shed load gracefully.
2. **How do you debug a model regression in production?** — Shadow deployment (log predictions without serving), canary with automated rollback, feature drift alerts, prediction distribution monitoring (KS-test vs training).
3. **How would you add multi-modal recommendations (text + image)?** — Multi-modal embeddings (CLIP) in embedding store; candidate gen uses fused embeddings; ranking model adds cross-modal attention.
4. **How do you ensure fairness / avoid filter bubbles?** — Diversity re-ranking (MMR), exploration bandits (ε-greedy / Thompson sampling on new items), explicit diversity metrics in experiment guardrails.
5. **What changes for a 10× scale (1B users, 10B items)?** — Multi-region active-active, learned indexes for ANN, model distillation for faster inference, hierarchical candidate gen (coarse → fine), feature store sharding by user_id hash with consistent hashing.