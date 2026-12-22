# System Design: Fraud Detection Platform

## 1. Problem Understanding

### Problem Statement
Design a real-time fraud detection platform that analyzes financial transactions and events to identify fraudulent activity within sub-100ms latency. The system must process high-throughput transaction streams, apply both rule-based and machine learning scoring, and provide actionable alerts while minimizing false positives. It should support real-time scoring, batch model retraining, and a feedback loop to continuously improve detection accuracy.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What types of transactions are evaluated? | Credit card payments, ACH transfers, P2P transfers, cryptocurrency transactions |
| What is the expected transaction volume? | 50K–200K transactions/sec peak, 5K–20K avg |
| What is the acceptable latency? | Sub-100ms for real-time scoring; batch model retraining daily |
| What fraud types must be detected? | Card testing, account takeover, pattern-based synthetic fraud, mule accounts, velocity-based attacks |
| Are there regulatory constraints? | PCI-DSS compliance, data residency, audit logging requirements |
| What is the false positive tolerance? | Must balance fraud prevention with customer experience; typical 1–5% false positive rate acceptable |
| What channels deliver alerts? | Dashboard, email/SMS, integration with core banking, real-time UI in banking app |

### Scope & Assumptions
**In Scope:**
- Real-time transaction scoring (rule-based + ML model inference)
- Batch model retraining and deployment pipeline
- Feature store for transaction features
- Graph analysis for fraud ring detection
- Case management and investigator workflow
- Feedback loop for model improvement
- API for transaction evaluation and rule/model management
- Monitoring, alerting, and observability

**Out of Scope:**
- Full card network integration (e.g., Visa/Mastercard API)
- Physical card production fraud
- Insurance claim fraud (different data model)
- Money laundering structuring detection (beyond scope)
- End-to-end payment processing

**Actors / User Roles**
| Actor | Responsibilities |
|-------|------------------|
| **Transaction Source** | Emits transaction events (payment gateways, banks, apps) |
| **Fraud Evaluator** | Real-time scoring service (rules + ML) |
| **Model Trainer** | Offline model training, validation, CI/CD deployment |
| **Investigator** | Reviews flagged cases, provides feedback |
| **Case Manager** | Tracks investigation status, resolution |
| **Feature Provider** | Supplies contextual features (user history, device, location) |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Real-time transaction scoring within 100ms p99 | P0 |
| FR2 | Rule engine evaluation with configurable conditions | P0 |
| FR3 | ML model inference (binary classification) for fraud score | P0 |
| FR4 | Graph-based fraud ring detection | P1 |
| FR5 | Case creation for flagged transactions | P0 |
| FR6 | Feedback mechanism: investigator marks case as true/false positive | P1 |
| FR7 | Feature computation from transaction and user history | P1 |
| FR8 | Model versioning and A/B deployment | P1 |
| FR9 | Real-time alerting via webhook/notification | P1 |
| FR10 | Audit log of all scoring decisions | P1 |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Availability** | System uptime | 99.9% (8.8 hr/yr downtime) |
| **Latency (p99)** | Real-time scoring latency | < 100 ms |
| **Throughput** | Peak transaction rate | 200K transactions/sec |
| **Throughput** | Avg transaction rate | 20K transactions/sec |
| **Scalability** | Horizontal scaling via stateless services | Add nodes without downtime |
| **Consistency** | Scoring decision finality | Eventual; real-time score is best-effort |
| **Durability** | Decision audit log retention | 3 years (regulatory) |
| **Scalability** | Feature store capacity | 10M active users' features |
| **Reliability** | False positive rate | < 5% |
| **Reliability** | False negative rate | < 1% (critical transactions) |

### Out of Scope
- Physical card production fraud
- Insurance claim fraud
- Money laundering structuring detection
- End-to-end payment processing pipeline
- Real-time payments (RTP) clearing

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Peak transaction rate | 200K tx/sec | Given requirement (high-volume card processing) |
| Average transaction rate | 20K tx/sec | 10:1 peak:avg ratio typical for e-commerce/retail |
| Daily transactions | 1.73B tx/day | 20K avg * 86,400 sec/day |
| Annual transactions | 632B tx/year | 1.73B * 365 |
| Concurrent real-time evaluations | 50K | 25% of peak in-flight at any moment |
| ML model inferences/sec | 200K | Same as transaction rate (one inference per tx) |
| Rule evaluations/sec | 200K | Same as transaction rate |

### Storage Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Raw transaction storage (hot, 30 days) | 2.1 TB | 1.73B tx/day * 30 days * 400 bytes/tx |
| Fraud scores (hot, 30 days) | 500 GB | 1.73B * 30 * 10 bytes (score + metadata) |
| Case records (hot, 30 days) | 150 MB | ~1% of tx create cases * 30 days * 500 bytes |
| Feature store (hot) | 200 GB | 10M users * 20 features * 1KB |
| ClickHouse historical data | 100 TB | 5 years * daily aggregates |
| Model artifacts | 50 GB | 10 active models * 5 GB each |

### Bandwidth Estimation
| Direction | Rate | Derivation |
|-----------|------|------------|
| Ingress (transactions) | 200K tx/sec * 400 bytes = 80 MB/sec | 32 GB/min peak |
| Egress (scores + alerts) | 200K * 50 bytes = 10 MB/sec | 4 GB/min |
| Feature lookups | 200K * 1KB = 200 MB/sec | 12 GB/min (cached) |

### Key Observations
- Sub-100ms latency requirement forces real-time path to be **stateless** and **closely co-located** with input
- 200K tx/sec peak necessitates **parallel processing** and **partitioning** across multiple nodes
- Rule engine and ML model both need low-latency access to features; feature store must be **Redis-backed** with < 1ms latency
- Graph analysis for fraud rings is computationally expensive; should be **asynchronous** and **periodic**, not per-transaction
- 1% false negative target on critical transactions means ML model must have **high recall** even at cost of precision

---

## 4. API Design

### REST Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST /v1/evaluate` | Evaluate a transaction for fraud |
| `POST /v1/rules` | Create/update a rule |
| `GET /v1/rules` | List rules |
| `POST /v1/models` | Register/deploy a model |
| `GET /v1/models` | List models |
| `POST /v1/cases` | Create a fraud case |
| `POST /v1/feedback` | Submit feedback on a case (true/false positive) |
| `GET /v1/features` | Retrieve features for a user/transaction |
| `GET /v1/health` | Health check |

### `POST /v1/evaluate` Request/Response

**Request:**
```json
{
  "transaction_id": "string (UUID)",
  "user_id": "string (UUID)",
  "amount": "float (USD)",
  "currency": "string (ISO 4217)",
  "merchant_id": "string (UUID)",
  "timestamp": "ISO 8601 datetime",
  "channel": "string (online/mobile/pos/api)",
  "features": {
    "device_id": "string",
    "location_country": "string",
    "velocity_5min": "int",
    "velocity_1h": "int",
    "is_new_device": "bool",
    "is_high_risk_country": "bool"
  }
}
```

**Response:**
```json
{
  "transaction_id": "string",
  "fraud_score": "float (0.0–1.0)",
  "risk_level": "string (low/medium/high/critical)",
  "rule_ids_matched": ["string"],
  "model_version": "string",
  "explanation": "string (human-readable reason)",
  "action": "string (allow/review/block)",
  "case_id": "string (null if no case created)",
  "latency_ms": "int"
}
```

### `POST /v1/feedback` Request/Response

**Request:**
```json
{
  "case_id": "string",
  "actual_outcome": "string (fraud/not_fraud)",
  "investigator_notes": "string (optional)"
}
```

**Response:**
```json
{
  "case_id": "string",
  "feedback_accepted": "bool",
  "model_update_queued": "bool",
  "retraining_triggered": "bool"
}
```

### Error Handling
| Error Code | Condition | Response |
|------------|-----------|----------|
| 400 | Invalid transaction data | `{error: "validation_failed", details: [...]}` |
| 408 | Scoring latency exceeded 200ms | `{error: "timeout", retryable: true}` |
| 500 | Model not available | `{error: "model_unavailable", fallback: "rules_only"}` |
| 503 | Service unavailable | `{error: "service_unavailable", retry_after: int}` |

---

## 5. Data Model & Database Design

### Core Entities & Relationships

```
Transaction (1) → Case (1..1)
Rule (1..N) → matches → Transaction
Model (1) → infers → Transaction
FeatureVector (1) → computed from → Transaction + UserHistory
FraudRing (1..N) → detected by → Graph analysis
ModelVersion (1) → deployed → Model
```

### Database Selection & Justification

| Store | Purpose | Why this store |
|-------|---------|----------------|
| **PostgreSQL** | Transaction metadata, cases, rules, model versions, audit log | ACID compliance, rich querying, SQL standards, easy joins for case investigation |
| **Redis** | Real-time feature store, caching latest scores, rate limiting, session state | Sub-1ms latency, TTL for feature expiry, pub/sub for event broadcasting |
| **Kafka** | Transaction event stream, real-time scoring pipeline, feedback stream | High-throughput, durable, replayable, decouples producers/consumers |
| **ClickHouse** | Historical fraud analysis, trend reporting, aggregate metrics | Columnar, high-write ingest, SQL analytics on billions of rows |
| **Neptune** | Graph analysis for fraud ring detection | Native graph storage, traversal for connected components, cycle detection |
| **SageMaker** | Model training, hosting, batch inference | Managed ML lifecycle, A/B deployment, model versioning |

### Schema Design

#### PostgreSQL: `transactions` table
```sql
CREATE TABLE transactions (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    amount NUMERIC(10,2) NOT NULL,
    currency CHAR(3) NOT NULL,
    merchant_id UUID,
    channel VARCHAR(20) NOT NULL,
    timestamp TIMESTAMP NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'pending', -- approved/reviewed/blocked
    fraud_score FLOAT,
    risk_level VARCHAR(20),
    case_id UUID,
    created_at TIMESTAMP DEFAULT now(),
    updated_at TIMESTAMP DEFAULT now()
);
```

#### PostgreSQL: `cases` table
```sql
CREATE TABLE cases (
    id UUID PRIMARY KEY,
    transaction_id UUID REFERENCES transactions(id),
    user_id UUID NOT NULL,
    fraud_score FLOAT NOT NULL,
    rule_ids JSONB,
    model_version VARCHAR(50) NOT NULL,
    status VARCHAR(20) DEFAULT 'open', -- open/investigating/resolved
    actual_outcome VARCHAR(20), -- fraud/not_fraud
    investigator_id UUID,
    created_at TIMESTAMP DEFAULT now(),
    resolved_at TIMESTAMP
);
```

#### Redis: Feature cache
- Key: `fraud:features:{user_id}`
- Value: JSON {velocity_5min, velocity_1h, device_fingerprint, location_risk, ...}
- TTL: 24 hours (features expire after a day)
- Used by real-time scoring path for O(1) feature lookup

#### ClickHouse: `fraud_events` table
```sql
CREATE TABLE fraud_events (
    transaction_id UUID,
    user_id UUID,
    fraud_score FLOAT,
    risk_level VARCHAR(20),
    event_time TIMESTAMP,
    event_type VARCHAR(50), -- 'score', 'case_created', 'feedback'
    PRIMARY KEY (event_time, transaction_id)
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(event_time)
ORDER BY user_id;
```

#### Neptune: `fraud_rings` graph
- Node types: `User`, `Merchant`, `Account`, `Device`
- Edge types: `transacts_with`, `shared_device`, `same_ip`, `linked_account`
- Algorithms: connected component detection, cycle finding, k-hop neighborhood expansion

### Indexing Strategy
- **PostgreSQL**: Primary key UUID indexes; secondary indexes on `user_id`, `created_at`, `fraud_score`, `status`
- **Redis**: Hash structure for feature storage; automatic TTL expiration
- **ClickHouse**: Primary key on `(event_time, user_id)` for time-range queries; materialized aggregates for daily counts
- **Neptune**: Edge indices for out/in degree; property keys for labels (`:USER`, `:MERCHANT`, `:DEVICE`)

### Partitioning / Sharding
- **PostgreSQL**: Partition by `created_at` range (monthly partitions) for large table management; shard by `user_id` hash for write scaling
- **Kafka**: Partition transactions by `user_id` hash key to ensure related transactions for same user go to same partition; enable per-user ordering
- **ClickHouse**: Partition by month; no sharding needed for analytics workload
- **Neptune**: Partition graph by node type; distributed graph queries across clusters

### Data Lifecycle
- **Transactions**: Hot data 30 days in PostgreSQL + Redis; archive to ClickHouse after 30 days; purge after 3 years
- **Cases**: Retain for investigation lifecycle (typically 30 days SLA); archive resolved cases after 90 days
- **Feature store**: TTL-based expiry (24h); recompute from transaction history if missed
- **Model versions**: Keep all versions; default to latest; rollback capability
- **Audit logs**: Write-ahead log in Kafka; persistent in ClickHouse; summary in PostgreSQL

---

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    Client[Client / Payment Gateway] -->|Transaction Events| LB[Load Balancer]
    LB --> API[API Gateway]
    API --> SE[Scoring Service]
    SE -->|Rule Engine| RE[Rule Engine]
    SE -->|ML Inference| MI[ML Inference Service]
    RE --> Features[Feature Store (Redis)]
    MI --> Features
    Features -->|Transaction Features| KG[Graph Analysis (Neptune)]
    RE -->|Matched Rules| RuleDB[(PostgreSQL Rules)]
    MI -->|Model Artifacts| ModelStore[(SageMaker)]
    SE -->|Score + Action| Kafka[Kafka Topic: fraud-scores]
    Kafka --> CS[Case Service]
    CS --> Cases[(PostgreSQL Cases)]
    Kafka --> DLQ[Dead Letter Queue]
    Style Client fill:#e1f5fe,stroke:#01579b
    Style LB fill:#e1f5fe,stroke:#01579b
    Style API fill:#e1f5fe,stroke:#01579b
    Style SE fill:#fff3e0,stroke:#ef6c00
    Style RE fill:#fff3e0,stroke:#ef6c00
    Style MI fill:#fff3e0,stroke:#ef6c00
    Style Kafka fill:#e8f5e9,stroke:#2e7d32
```

### Architecture Diagram (AWS)

```mermaid
graph TB
    Client[Client / Payment Gateway] -->|HTTPS Events| Route53[Route 53]
    Route53 --> CloudFront[CloudFront CDN]
    CloudFront --> ALB[Application Load Balancer]
    ALB --> APIGW[API Gateway (REST)]
    APIGW --> Lambda[Lambda Function: Scoring]
    Lambda --> ElastiCache[(ElastiCache Redis)]
    Lambda --> SageMaker[SageMaker Endpoint: ML Model]
    Lambda --> Neptune[(Neptune Graph)]
    Lambda --> SQS[SQS Queue: fraud-scores]
    SQS --> LambdaWorker[Lambda Worker: Case Creation]
    Lambda --> EventBridge[EventBridge Rules]
    EventBridge --> StepFn[Step Functions: Batch Retraining]
    Lambda --> CloudWatch[CloudWatch Metrics]
    Lambda --> XRay[X-Ray Tracing]
    Style Client fill:#e1f5fe,stroke:#064e3b
    Style Route53 fill:#e1f5fe,stroke:#064e3b
    Style CloudFront fill:#e1f5fe,stroke:#064e3b
    Style ALB fill:#e1f5fe,stroke:#064e3b
    Style APIGW fill:#fff3e0,stroke:#ef6c00
    Style Lambda fill:#fff3e0,stroke:#ef6c00
    Style ElastiCache fill:#e0f7fa,stroke:#00bcd4
    Style SageMaker fill:#e8f5e9,stroke:#2e7d32
    Style Neptune fill:#e0f7fa,stroke:#00bcd4
    Style SQS fill:#e8f5e9,stroke:#2e7d32
    Style EventBridge fill:#e8f5e9,stroke:#2e7d32
    Style StepFn fill:#e8f5e9,stroke:#2e7d32
    Style CloudWatch fill:#fffde7,stroke:#f57c00
    Style XRay fill:#fffde7,stroke:#f57c00
```

### Component Responsibilities

| Component | Responsibility |
|-----------|----------------|
| **API Gateway** | Entry point; request validation; auth/authorize; rate limiting; request routing |
| **Scoring Service (Lambda)** | Real-time transaction scoring; rule engine; ML model inference; feature lookup; produce score to Kafka |
| **ElastiCache Redis** | Feature store; low-latency feature retrieval; caching recent scores; pub/sub for event broadcasting |
| **SageMaker** | Model hosting (real-time inference); batch retraining; model versioning; A/B deployment |
| **Neptune** | Graph storage for fraud ring detection; traversal queries; cycle detection; sub-graph extraction |
| **Kafka** | Transaction event stream; real-time scoring pipeline; decoupling; replayability; DLQ for failed records |
| **SQS** | Decoupling scoring from case creation; buffering; at-least-once delivery; dead-letter handling |
| **Step Functions** | Orchestrate batch model retraining; feature engineering pipeline; model validation; deployment |
| **PostgreSQL** | Transaction metadata; cases; rules management; audit log; ACID guarantees |
| **ClickHouse** | Historical fraud analytics; trend dashboards; aggregate metrics; ad-hoc SQL queries |
| **CloudWatch** | Metrics; logs; alarms; dashboards; anomaly detection |
| **X-Ray** | Distributed tracing; request latency; service map; subsegment analysis |

### Communication Patterns

**Synchronous Path (Request-Response, < 100ms):**
1. Payment gateway → API Gateway → Lambda (Scoring)
2. Lambda reads features from Redis (sub-1ms)
3. Lambda evaluates rule engine (in-memory, < 10ms)
4. Lambda invokes SageMaker model endpoint (network + inference < 50ms)
5. Lambda combines rule + ML scores; outputs fraud score + action
6. Lambda writes score to Kafka (async, fire-and-forget)
7. Lambda returns response to caller

**Asynchronous Path (Event-Driven):**
1. Kafka score topic → SQS queue (fan-out)
2. SQS → Lambda Worker (case creation)
3. Lambda Worker creates case in PostgreSQL
4. Case assigned to investigator dashboard
5. Investigator provides feedback → Kafka feedback topic
6. Feedback → Step Functions (batch retraining pipeline)
7. Retrained model → SageMaker deployment

**Graph Analysis Path (Periodic):**
1. Kafka streams transaction events → Neptune (continuous loading)
2. Neptune scheduled queries detect fraud rings
3. Detected rings → PostgreSQL cases; alerts to investigator dashboard

---

## 7. Deep Dives & Critical Workflows

### Core Workflow Deep Dive: Real-Time Transaction Scoring

**Step 1: Transaction Ingestion**
- Payment gateway publishes transaction event to Kafka topic `transactions.raw`
- Event includes: transaction_id, user_id, amount, currency, merchant_id, timestamp, channel, and raw features
- Kafka retains events for 24 hours for replay/reprocessing

**Step 2: Feature Retrieval (Parallel)**
- Scoring service Lambda retrieves features from ElastiCache Redis keyed by `user_id`
- Features include: velocity checks, device fingerprint, location risk, historical fraud rate, time-of-day patterns
- If feature not in cache, fallback to on-demand computation from PostgreSQL (adds ~20ms latency)

**Step 3: Rule Engine Evaluation**
- In-memory rule engine evaluates 50–200 configurable rules per transaction
- Rule conditions: amount thresholds, velocity limits, geographic restrictions, time-of-day, merchant risk rating
- Each rule produces a boolean result; matched rules recorded for audit and explanation
- Example rules:
  - `AMOUNT_GT_10K`: amount > $10,000 → high risk
  - `VELOCITY_5MIN_GT_5`: > 5 transactions in 5 min → suspicious
  - `NEW_DEVICE_HIGH_AMOUNT`: new device + amount > $5,000 → review
  - `COUNTRY_RISK`: transaction in high-risk country → medium risk

**Step 4: ML Model Inference**
- SageMaker model endpoint receives feature vector (50–100 dimensional)
- Model outputs fraud probability score (0.0–1.0)
- Model version is A/B tested; current production version handles traffic
- Latency budget: ~30ms for SageMaker inference (network + model forward pass)
- Fallback: if model unavailable, rely on rule engine only

**Step 5: Score Combination & Action**
- Final fraud score = weighted combination: `0.6 * ML_score + 0.4 * rule_score`
- Risk level mapping:
  - Score >= 0.8: critical → block immediately
  - Score >= 0.6: high → review with friction (MFA, additional verification)
  - Score >= 0.3: medium → allow with monitoring
  - Score < 0.3: low → allow normally
- Action decided and returned to caller

**Step 6: Output Production**
- Publish scoring result to Kafka topic `fraud.scores`
- Message includes: transaction_id, fraud_score, risk_level, rule_ids_matched, model_version, action, latency_ms
- Lambda returns response to caller within 100ms budget

**Step 7: Case Creation (Conditional)**
- If action = "block" OR risk_level = "high" OR investigator flagged → create case
- Lambda writes case to PostgreSQL `cases` table
- Case ID returned in response; investigator dashboard notified via webhook

### Concurrency Handling
- **Stateless Lambda**: Each invocation independent; no shared state; horizontal scaling via concurrency limits
- **Redis feature cache**: TTL-based; concurrent reads safe; write-through from feature computation service
- **Kafka partitioning**: By `user_id` hash ensures related transactions for same user sequenced correctly
- **PostgreSQL row-level locking**: Case creation uses `INSERT ... ON CONFLICT`; unique constraint on `transaction_id`
- **SageMaker endpoint concurrency**: Managed by AWS; provisioned concurrency for cold-start mitigation

### Consistency Model
- **Real-time score**: Eventual consistency; score is "best effort" at request time; not transactionally consistent with historical data
- **Case creation**: Strong consistency via PostgreSQL ACID; each case uniquely tied to transaction
- **Feature store**: Read-your-writes via Redis session affinity; features written with TTL; recompute on miss
- **Model version**: Explicit versioning; A/B deployment with traffic splitting; rollback on demand
- **Kafka offsets**: Consumer groups track offsets; at-least-once processing; idempotent writing to PostgreSQL

### Caching Strategy
- **Feature cache (Redis)**: Key per user_id; TTL 24h; LRU eviction; warm-up on service startup
- **Rule cache**: Static rules loaded at startup; dynamic rules refreshed via PostgreSQL watch/notify or periodic reload
- **Model cache**: SageMaker endpoint URL; cached for duration of deployment; refreshed on version switch
- **Score cache**: Recent scores (last hour) for duplicate detection; TTL 1h; prevents double-blocking same tx

### Asynchronous Processing
- **Kafka → SQS fan-out**: Decouples real-time scoring from case creation; SQS buffers spikes; Lambda workers process at own pace
- **Dead Letter Queue**: Failed records go to DLQ for manual inspection; non-blocking for main pipeline
- **Step Functions orchestration**: Coordinates batch retraining; retries on transient failures; state persistence in Amazon States Language
- **Feedback loop**: Investigator marks case → feedback topic → feature importance update → retraining pipeline

### Failure Scenarios & Recovery

| Failure | Impact | Recovery |
|---------|--------|----------|
| Redis cache miss | +20ms latency; feature recompute from DB | Cache warm-up; increase TTL; feature computation service |
| SageMaker timeout | Fallback to rules-only scoring; score reduced but not blocked | Circuit breaker; retry with exponential backoff; alert on model slowness |
| Kafka lag > 5 min | Consumer restart; data loss risk | Increase consumer group capacity; adjust retention; reprocess from offsets |
| PostgreSQL connection exhaustion | Scoring degrades; may block transactions | Connection pool resize; circuit breaker; degrade to rules-only mode |
| Neptune query timeout | Graph analysis delayed; no real-time ring detection | Fallback to batch analysis; increase timeout; cache recent results |
| Lambda concurrency limit | Throttling; some transactions delayed | Increase account concurrency limit; provisioned concurrency; auto-scaling |

### Bottleneck Analysis
- **SageMaker inference latency**: Network round-trip + model forward pass; mitigate with provisioned concurrency, model optimization (quantization, pruning)
- **Redis feature lookup**: Contention on hot users; mitigate with sharded Redis clusters; per-user key prefixes; read replicas
- **Rule engine evaluation**: Rule explosion (many conditions); mitigate with rule prioritization; compile to DAG; cache frequently evaluated rules
- **Kafka throughput**: 200K messages/sec; mitigate with partition scaling; increase broker count; batch compression
- **PostgreSQL write throughput**: Case creation; mitigate with connection pooling; batch inserts; partitioning by time

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
- **Lambda**: Concurrency-based auto-scaling; each invocation independent; scale to 200K+ concurrent executions
- **Redis**: Cluster mode; shard hash by user_id; add shards to increase capacity linearly
- **Kafka**: Add partitions to scale throughput; add brokers for storage; consumer group rebalancing
- **SageMaker**: Endpoint auto-scaling; instance type scaling; provisioned concurrency for predictable traffic
- **PostgreSQL**: Read replicas for read-heavy queries; partitioning; connection pooling (PgBouncer)

### Load Balancing
- **API Gateway / ALB**: Distribute traffic across Lambda instances; health checks; target group routing
- **Kafka**: Partition leader election; ISR (in-sync replicas) for durability; consumer group load distribution
- **Redis Cluster**: Hash slot distribution; rebalancing on add/remove of shards
- **SageMaker**: Internal load balancer; request distribution across deployed instances

### Fault Tolerance
- **Lambda**: Stateless; automatic retries (configurable max attempts); DLQ for exhausted retries
- **Redis**: Cluster mode with replication (primary+replicas); failover promoted replica automatically
- **Kafka**: Replication factor >= 3; ISR ensures no data loss; consumer offset commit durability
- **SageMaker**: Multi-AZ deployment; health checks; automatic replacement of unhealthy instances
- **PostgreSQL**: Replica set with failover; streaming replication; patroni/patroni for HA management
- **End-to-end**: Circuit breakers at each layer; graceful degradation (rules-only mode if ML unavailable)

### Availability & Disaster Recovery
| Metric | Target | Strategy |
|--------|--------|----------|
| **RTO (single AZ failure)** | < 5 min | Lambda auto-scaling; Redis replica failover; Kafka consumer rebalance |
| **RPO (single AZ failure)** | < 1 min | Kafka replication; PostgreSQL WAL archiving; S3 snapshots |
| **RTO (region failure)** | < 30 min | Multi-region deployment; Route 53 DNS failover; Cross-region Kafka mirroring |
| **RPO (region failure)** | < 5 min | Cross-region Kafka replication (async); S3 cross-region replication; PostgreSQL snapshots |
| **Backup frequency** | PostgreSQL: hourly snapshots to S3; ClickHouse: daily; Redis: point-in-time every 5 min | Automated snapshots; point-in-time recovery |

### Performance Optimization
- **Latency budget**: 100ms total allocated as: Redis 5ms + Rule engine 10ms + SageMaker 30ms + Combination 20ms + I/O 35ms
- **Batch compression**: Kafka messages compressed with Snappy/ZSTD; reduces bandwidth ~50%
- **Model optimization**: SageMaker model quantized to float16; input feature reduction; warm containers
- **Rule compilation**: Rules compiled to efficient DAG at deployment; runtime evaluation is simple pattern matching
- **Connection pooling**: Redis connection pool (8–20 connections per Lambda container); PgBouncer for PostgreSQL

---

## 9. Security & Data Protection

### Authentication
- **API Gateway**: JWT validation; OAuth 2.0 / OpenID Connect; mTLS for internal service-to-service
- **Lambda**: IAM roles per function; least-privilege permissions; resource-based policies for SageMaker, Neptune, Redis
- **Kafka**: SASL/SCRAM or mTLS for producer/consumer authentication; ACLs per principal

### Authorization (AuthZ)
- **Role-Based Access Control (RBAC)**:
  - **Investigator**: Can view/update cases assigned to them; cannot change scoring rules or models
  - **Model Trainer**: Can train, register, and deploy models; cannot access transaction PII without audit
  - **Platform Operator**: Can view metrics, configure rules, manage clusters; cannot override fraud decisions
  - **Payment Gateway**: Can publish transactions; cannot read scores or cases
- **Resource-level permissions**: Each Lambda function's IAM role restricts access to specific AWS resources

### Data Encryption
- **In transit**: TLS 1.3 for all external traffic; mTLS for internal service-to-service; Kafka encryption via SSL
- **At rest**: 
  - PostgreSQL: Transparent Data Encryption (TDE) or AWS KMS-managed encryption
  - Redis: In-transit TLS; at-rest encryption via AWS KMS (AES-256)
  - Kafka: Disk encryption via AWS managed storage; encryption at topic level
  - S3: SSE-KMS for snapshots and backups
- **Key management**: AWS KMS for all encryption keys; key rotation every 90 days; separate keys per environment

### PII / Sensitive Data
- **Data minimization**: Store only essential PII; mask/sensitive fields in non-production environments
- **Tokenization**: Credit card numbers never stored in Redis or application logic; tokenized via PCI-compliant vault
- **Masking**: In PostgreSQL queries, mask `user_id`, `card_number` (last 4 only) for non-admin roles
- **Retention**: Transaction data retained 3 years; cases retained 30 days active + 90 days archived; features TTL 24h

### Abuse Prevention
- **Rate limiting**: API Gateway rate limits per API key; per-IP and per-user quotas; burst allowed for legitimate traffic
- **Input validation**: Schema validation (JSON Schema) on all inbound transactions; reject malformed data early
- **Abuse detection**: Score your own system; flag accounts with repeated false positives; CAPTCHA for high-risk actions
- **Sandboxing**: Development/test environments isolated; no production data; limited throughput

### Audit Logging
- **Immutable audit log**: All scoring decisions written to Kafka + PostgreSQL `audit_log` table
- **Log fields**: transaction_id, user_id, fraud_score, risk_level, action (allow/review/block), rule_ids, model_version, latency_ms, investigator_id (if case created), timestamp
- **Retention**: 3 years (regulatory); append-only; tamper-evident (hash chain or AWS CloudTrail integration)
- **Access**: Read-only for auditors; restricted for engineers; exported to SIEM for monitoring

---

## 10. Observability & Operations

### Metrics (Prometheus-style)
| Metric Name | Type | Description |
|-------------|------|-------------|
| `fraud.scoring.latency_ms` | Histogram | End-to-end scoring latency distribution |
| `fraud.scoring.ml_inference_latency_ms` | Histogram | SageMaker inference latency |
| `fraud.scoring.rule_evaluations_total` | Counter | Number of rule evaluations per transaction |
| `fraud.scoring.rules_matched_total` | Counter | Count of rules matched per transaction |
| `fraud.score.distribution` | Gauge | Distribution of fraud scores (0–1) |
| `fraud.cases.created_total` | Counter | Total cases created (by outcome: true_pos/false_pos) |
| `fraud.cases.resolved_total` | Counter | Total cases resolved |
| `fraud.cases.false_positive_rate` | Gauge | False positive rate = FP / (FP + TP) |
| `fraud.cases.false_negative_rate` | Gauge | False negative rate = FN / (FN + TN) |
| `kafka.producer.lag` | Gauge | Consumer group lag per partition |
| `redis.cache.hit_rate` | Gauge | Feature cache hit rate |
| `sagemaker.invocations_total` | Counter | Model inference invocation count |
| `sagemaker.error_rate` | Gauge | Model inference error rate |
| `system.cpu_utilization` | Gauge | CPU usage per Lambda/container |
| `system.memory_utilization` | Gauge | Memory usage per Lambda/container |

### Logging
- **Structured JSON logs** from all services (Lambda, Redis, Kafka, PostgreSQL, SageMaker)
- **Correlation ID**: `trace_id` passed through all layers; enables end-to-end trace
- **Log fields**: service name, operation, latency, success/failure, error codes, user_id (hashed), transaction_id (hashed)
- **Log aggregation**: CloudWatch Logs; export to Elasticsearch/OpenSearch for search; Splunk integration optional

### Distributed Tracing
- **X-Ray**: AWS X-Ray for end-to-end tracing; subsegments for Redis lookup, rule engine, SageMaker inference
- **Trace IDs**: UUID v4 generated at API Gateway; propagated via headers across all services
- **Service map**: Automatic service map in X-Ray; identify latency hotspots; error rates per service
- **Subsegment details**: Rule engine matched rules, ML model version, feature keys retrieved, Kafka produce latency

### Alerting
| Alert | Condition | Severity |
|-------|-----------|----------|
| **Scoring latency p99 > 150ms** | 5-min sustained breach | critical |
| **Model inference error rate > 5%** | 5-min sustained breach | critical |
| **Redis cache hit rate < 70%** | 10-min sustained breach | warning |
| **Kafka consumer lag > 10K messages/partition** | 5-min sustained breach | warning |
| **Case false positive rate spike > 2x baseline** | 10-min sustained breach | warning |
| **SageMaker endpoint throttling** | Concurrent invocations > 80% of limit | warning |
| **PostgreSQL replica lag > 5 min** | 5-min sustained breach | critical |

### Operational Recovery
- **Runbooks**: Documented runbooks for common incidents (Redis failover, Kafka lag, model degradation, DB connection pool exhaustion)
- **Chaos testing**: Regular chaos engineering experiments (Latency injection, instance termination, partition loss) to validate fault tolerance
- **Incident triage**: On-call rotation; PagerDuty alerts; initial triage within 10 minutes; severity classification
- **Rollback procedures**: Model version rollback (traffic split); rule set rollback (feature flag); Redis cache flush + warm-up; PostgreSQL point-in-time recovery

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|------------------------|
| **Rule engine + ML hybrid** | Combines deterministic rule-based filtering (low latency, interpretable) with ML model (catches complex patterns) | Pure rule-based (misses novel patterns); pure ML (high latency, black-box, high false positives) |
| **Redis feature store** | Sub-1ms feature lookup latency critical for 100ms budget; TTL-based expiry keeps features fresh | In-memory compute-only (no persistence); DynamoDB (higher latency, costlier for high-read workload) |
| **Kafka as event backbone** | Durable, replayable stream; decouples scoring from case creation; enables downstream analytics | Direct database writes (tight coupling); SNS/SQS only (lower throughput, no replay) |
| **Neptune for graph analysis** | Native graph traversal; efficient cycle detection for fraud rings; managed service reduces ops overhead | Redis Graph (limited traversal); custom Cypher in PostgreSQL (complex, slow for deep hops) |
| **SageMaker for model hosting** | Managed model lifecycle; A/B deployment; built-in monitoring; scales with traffic | Self-hosted TensorFlow Serving (more ops overhead); ONNX Runtime (less model management features) |
| **Kafka + SQS fan-out** | Decouples real-time from batch; SQS buffers spikes; at-least-once semantics acceptable for case creation | Direct Kafka → PostgreSQL (tighter coupling); SNS push (lower throughput, no buffering) |

### Alternatives Considered

1. **Pure rule-based scoring**: 
   - Pros: Zero latency, fully interpretable, no model dependency
   - Cons: Misses sophisticated fraud patterns; rules become unmanageable at scale; high false negatives

2. **ML-only scoring (no rules)**:
   - Pros: Can capture complex non-linear patterns; single model to maintain
   - Cons: High latency (model inference); black-box explanations; high false positives; requires large labeled dataset

3. **DynamoDB instead of Redis for features**:
   - Pros: Fully managed; strong consistency; automatic scaling
   - Cons: Higher latency (typically 5–15ms vs Redis 0.5–1ms); costlier at 200K reads/sec; eventual consistency complicates real-time path

4. **Elasticsearch instead of ClickHouse for historical analysis**:
   - Pros: Full-text search; good for ad-hoc queries
   - Cons: Write throughput lower than ClickHouse; not optimized for time-series aggregations; higher storage cost

5. **No graph analysis (flat rules only)**:
   - Pros: Simpler architecture; no Neptune cost/complexity
   - Cons: Cannot detect organized fraud rings; misses coordinated attack patterns; higher false negatives on syndicated fraud

### Bottlenecks & Limitations
- **SageMaker inference latency**: Network round-trip adds ~20–30ms; cold starts can add 100ms+ (mitigated with provisioned concurrency)
- **Redis cluster cost**: High-throughput Redis cluster for 200K QPS; mitigated with caching tier + warm-up
- **Model drift**: Fraud patterns evolve; retraining pipeline every 24h may miss rapid changes; mitigated with online learning feedback loop
- **Graph traversal latency**: Deep Neptune queries can exceed 100ms; mitigated with limited hop depth (2–3 hops) and cached results
- **Rule explosion**: 200+ rules per transaction; mitigated with rule prioritization and compilation to DAG

### Future Improvements
- **Online ML learning**: incremental model updates per feedback; reinforcement learning from investigator decisions
- **Real-time graph alerts**: Neptune continuous queries for immediate fraud ring detection; WebSocket alerts to investigator dashboard
- **Multi-region active-active**: Deploy across regions with DynamoDB Global Tables + Kafka MirrorMaker; RTO < 1 min
- **Explainable AI**: SHAP values per transaction; human-readable explanations integrated into investigator workflow
- **Feature store evolution**: Dedicated feature store (Feast, Tecton) with feature versioning and materialization pipelines
- **Cost optimization**: Serverless Kafka (MSK Serverless); spot instances for batch retraining; reserved capacity for Redis/Lambda

---

## Interview Summary

### Core Architectural Decisions
1. **Hybrid rule + ML scoring**: Balances latency, interpretability, and detection power; rules handle known patterns, ML catches novel fraud
2. **Redis-backed feature store**: Sub-1ms feature lookup essential for sub-100ms scoring budget; TTL ensures freshness
3. **Kafka + SQS decoupling**: Enables real-time scoring path to stay fast while asynchronous paths handle case creation and feedback
4. **Neptune for graph analysis**: Specialized graph database for fraud ring detection; more efficient than general-purpose DBs for this use case
5. **SageMaker managed model hosting**: Reduces ops overhead; enables A/B testing and rapid model deployment/rollback

### Biggest Technical Challenges
- **Sub-100ms latency at 200K tx/sec**: Requires careful resource provisioning, caching, and parallelism; SageMaker network latency is the biggest unpredictable factor
- **Model drift and concept evolution**: Fraud patterns change rapidly; balancing retraining frequency vs. operational stability
- **Explainability requirements**: ML models are black-box; need human-understandable reasons for each scoring decision (regulatory and UX requirements)
- **False positive/negative trade-off**: Blocking too aggressively hurts customer experience; too lenient loses money; requires continuous calibration

### Key Trade-offs
- **Latency vs. completeness**: Real-time scoring sacrifices some detection depth for speed; batch/periodic analysis catches what real-time misses
- **Model complexity vs. interpretability**: More complex models may detect more fraud but provide weaker explanations for investigators
- **False positive rate vs. customer experience**: Each 1% reduction in false positives improves customer satisfaction but may increase false negatives
- **Real-time vs. batch**: Real-time scoring catches fraud in-progress; batch analysis with full feature set catches sophisticated multi-transaction attacks

### Potential Follow-up Questions
1. How would you handle a sudden surge in a new fraud pattern not seen in training data?
2. What online learning mechanisms would you implement for continuous model improvement?
3. How do you balance the cost of Redis cluster vs. the latency benefit for feature lookups?
4. How would you design the system to be PCI-DSS compliant while still enabling effective fraud detection?
5. What metrics would you use to determine when to retrain a model vs. when to add a new rule?
6. How would you modify the design for a decentralized/tokenized payment network (e.g., crypto)?
7. What would you do if the ML model inference latency consistently exceeds the 100ms budget?
8. How does the feedback loop integrate with model retraining, and what is the typical latency from feedback to deployed model?
