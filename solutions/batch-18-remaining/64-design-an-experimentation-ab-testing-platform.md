# System Design: Design an Experimentation / A-B Testing Platform

## 1. Problem Understanding

**Problem Statement:**
Design a scalable A/B testing platform that allows product teams to create experiments, assign users to variants, collect event data, and analyze results with statistical rigor. The platform must support running multiple simultaneous experiments, precise user segmentation, and reliable result delivery while avoiding common pitfalls like peeking, peeking, and insufficient statistical power.

**Clarifying Questions:**
- What is the expected scale of users and experiments per day?
- What is the typical experiment duration and traffic allocation per variant?
- What types of events need to be tracked (impressions, clicks, conversions)?
- What level of statistical confidence is required (95%, 99%)?
- Are there compliance requirements (GDPR, CCPA) for user data?
- What is the expected ratio of active to archived experiments?

**Scope & Assumptions:**
- **Included:** Experiment creation, user assignment, event tracking, result analysis, traffic allocation, segmentation, holdout groups, ramp-up testing
- **Excluded:** Real-time personalization, multi-arm bandit optimization, predictive modeling, cross-device tracking, offline event batching

**Actors / User Roles:**
- **Product Manager:** Creates and manages experiments, sets traffic allocation, defines success metrics
- **Data Analyst:** Queries experiment results, exports data, creates visualization
- **Engineer:** Integrates SDK/tracking code, configures experiment parameters
- **User:** Randomly assigned to experiment variants (invisible to end user)

---

## 2. Requirements

### Functional Requirements (FR)
- **FR-1:** Create experiments with name, description, variants, traffic allocation, duration, and success metrics
- **FR-2:** Assign incoming users to experiment variants based on randomization rules
- **FR-3:** Track user interaction events (impressions, clicks, conversions, custom events)
- **FR-4:** Retrieve experiment results with statistical significance testing
- **FR-5:** Support traffic ramp-up (gradual increase from 1% to 100%)
- **FR-6:** Support user segmentation by demographics, cohorts, or custom rules
- **FR-7:** Maintain holdout control groups for baseline measurement
- **FR-8:** Support sequential testing with optional early stopping rules
- **FR-9:** Run multiple simultaneous experiments per user with isolation
- **FR-10:** Export results to CSV/BigQuery for external analysis

### Non-Functional Requirements (NFR)
- **Availability:** 99.9% — experiment platform must be highly available; failures should not block product features
- **Latency:** < 10ms for assignment lookup; < 100ms for event tracking
- **Scalability:** Support 10M+ concurrent experiments, 100M+ daily events
- **Consistency:** Event tracking at-least-once; assignment must be deterministic and consistent
- **Durability:** Events must not be lost; retention of at least 90 days for active experiments

### Out of Scope
- Real-time experimentation with < 100ms latency requirements
- Multi-armed bandit traffic optimization
- Integration with feature flag services (though compatibility is desired)
- GDPR/CCPA consent management (assumed handled upstream)

---

## 3. Capacity Estimation

| Metric | Estimate | Derivation |
|---|---|---|
| **Daily Active Users (DAU)** | 10M users | Typical large internet platform |
| **Concurrent Experiments** | 1,000 experiments | Product team capacity |
| **Experiments per User** | 1-3 experiments | Average per user at any time |
| **Impressions per Day** | 500M events | 50 impressions/user × 10M DAU |
| **Clicks/Conversions per Day** | 5M events | ~1% conversion rate |
| **New Experiments per Day** | 20 experiments | Product cadence |
| **Storage per Experiment Metadata** | 5 KB | JSON config + schema |
| **Daily Event Storage** | 5 GB | 500M impressions × ~10 bytes + 5M conversions × ~50 bytes |
| **7-Year Event Storage** | ~12 TB | Regulatory retention for analysis |
| **Peak QPS (Impressions)** | 5,555 QPS | 500M / 86,400s |
| **Peak QPS (Events)** | 56 QPS | 5M / 86,400s |
| **Assignment Lookup QPS** | 2,778 QPS | DAU / 3,600s (hourly bursts) |
| **Redis Memory** | 2 GB | Key per user-experiment assignment |
| **ClickHouse Table Size** | 50 GB/year | Compressed event data |

### Key Observations
- **Write-heavy but low QPS:** Most operations are assignment reads (2,778 QPS) and event ingestion (~56 QPS)
- **Read-heavy during analysis:** Result queries during experiment lifecycle are less frequent but may involve large scans
- **Storage grows linearly:** 5 GB/day → plan for long-term retention
- **ClickHouse ideal for:** Large-scale event storage with efficient aggregation for statistical analysis

---

## 4. API Design

| Endpoint | Method | Description | Request Payload | Response Payload |
|---|---|---|---|---|
| `POST /v1/experiments` | Create | Create a new experiment | `{name, description, variants: [{name, metrics}], traffic_allocation, duration_days, success_metrics, segmentation_rules, holdout}` | `{experiment_id, status, created_at}` |
| `GET /v1/experiments/{id}` | Read | Get experiment status and config | — | `{id, name, variants, traffic_allocation, start_date, end_date, status, current_allocation}` |
| `POST /v1/experiments/{id}/assign` | Assign | Assign user to variant | `{user_id, experiment_id}` | `{variant_id, assignment_timestamp, keepalive_ttl}` |
| `POST /v1/events` | Track | Record a user event | `{event_id, user_id, experiment_id, event_type, timestamp, properties}` | `{event_id, status}` |
| `GET /v1/experiments/{id}/results` | Analyze | Get experiment results with stats | `{min_confidence: 0.95, min_sample_size: 1000}` | `{variant, conversions, uplift, p_value, confidence_interval, significant}` |
| `POST /v1/experiments/{id}/ramp` | Ramp | Adjust traffic allocation gradually | `{target_percentage}` | `{current_percentage, updated_at}` |
| `POST /v1/experiments/{id}/stop` | Stop | Early stop an experiment | — | `{experiment_id, status, stopped_at}` |
| `GET /v1/users/{id}/assignments` | Read | Get user's current experiment assignments | — | `{experiment_id: variant_id, ...}` |

### Authentication / Authorization (Optional)
- API keys or JWT for service-to-service authentication
- RBAC: Product managers can create/edit experiments; data analysts can read results
- Experiment-level access control: Users can only manage their own experiments

### Pagination / Filtering
- `GET /v1/experiments?status=active&page=1&page_size=20`
- `GET /v1/experiments/{id}/results?metric=conversions&direction=desc&cursor=cursor_token`

### Idempotency
- `POST /v1/events` must be idempotent — include `event_id`; duplicate event IDs are deduplicated
- `POST /v1/experiments` supports idempotency-key header

### Error Handling
- `400`: Invalid experiment config, bad request payload
- `404`: Experiment not found
- `409`: Experiment already active/inactive transition conflict
- `429`: Rate limit exceeded for assignment/events
- `500`: Internal error; retryable with exponential backoff

---

## 5. Data Model & Database Design

### Core Entities & Relationships

```
Experiment (1) → (N) Variant
Experiment (1) → (N) Assignment
Experiment (1) → (N) Event
Variant (1) → (N) Event
User (N) → (N) Assignment
```

### Database Selection (Polyglot Persistence)

| Store | Purpose | Justification |
|---|---|---|
| **PostgreSQL** | Experiment metadata, variant config, results | Strong ACID guarantees for schema changes; complex queries for result analysis; mature ecosystem for joins |
| **Redis** | User-to-variant assignments, active experiment state, traffic allocation | Sub-millisecond lookup for assignment; TTL for automatic expiration; Lua scripting for atomic operations |
| **ClickHouse** | Event storage, aggregate analysis | Massive write throughput (500M/day); efficient GROUP BY and window functions for statistical aggregation; compressed storage |
| **Kafka** | Event streaming, real-time pipelines | Durable log of all events; fan-out to real-time dashboards; decouples tracking from analysis |

### Schema Design

#### PostgreSQL: `experiments` Table
```sql
CREATE TABLE experiments (
    id UUID PRIMARY KEY,
    name TEXT NOT NULL,
    description TEXT,
    status TEXT NOT NULL DEFAULT 'draft', -- draft, active, paused, completed, stopped
    variants JSONB NOT NULL DEFAULT '[]', -- [{"name":"control","metrics":["conversions"]}]
    traffic_allocation INTEGER NOT NULL DEFAULT 100, -- percentage
    start_date TIMESTAMP,
    end_date TIMESTAMP,
    success_metrics JSONB NOT NULL DEFAULT '[]',
    segmentation_rules JSONB,
    holdout_group BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE experiment_results (
    experiment_id UUID REFERENCES experiments(id),
    variant_id TEXT NOT NULL,
    conversions BIGINT NOT NULL DEFAULT 0,
    impressions BIGINT NOT NULL DEFAULT 0,
    uplift_percent DECIMAL(10,4),
    p_value DECIMAL(10,4),
    confidence_interval_lower DECIMAL(10,4),
    confidence_interval_upper DECIMAL(10,4),
    significant BOOLEAN NOT NULL DEFAULT FALSE,
    sample_size BIGINT NOT NULL DEFAULT 0,
    calculated_at TIMESTAMP NOT NULL DEFAULT NOW(),
    PRIMARY KEY (experiment_id, variant_id)
);
```

#### Redis: `assignments` Key-Value
```
Key: `exp:{experiment_id}:user:{user_id}` 
Value: `{"variant_id":"v1","assigned_at":"2025-01-15T10:30:00Z","ttl":30d}`
EXPIRE key 30 days (or duration of experiment)
```
- **Atomic get-and-set** using Lua script for deterministic assignment
- **TTL-based auto-expiration** when experiment ends

#### ClickHouse: `events` Table
```sql
CREATE TABLE events (
    experiment_id UUID NOT NULL,
    user_id UUID NOT NULL,
    variant_id String NOT NULL,
    event_type String NOT NULL, -- impression, click, conversion, custom
    event_timestamp DateTime NOT NULL,
    properties String, -- JSON string
    PRIMARY KEY (experiment_id, event_timestamp)
) ENGINE = MergeTree()
PARTITION BY toStartOfDay(event_timestamp)
ORDER BY (experiment_id, user_id, event_type)
TTL +30d;
```

#### Kafka: `experiment-events` Topic
- **Key:** `experiment_id`
- **Value:** JSON `{event_id, user_id, variant_id, event_type, timestamp, properties}`
- **Retention:** 90 days
- **Partitions:** 50 (parallel consumers for real-time dashboards)

### Indexing Strategy
- **PostgreSQL:** Primary key on `id`; GIN index on `variants` JSONB for variant lookup; partial indexes on `status`
- **ClickHouse:** Primary key ordering by `(experiment_id, event_timestamp)` for time-range queries; secondary indexes on `event_type`
- **Redis:** Key prefix pattern `exp:{id}:user:{id}` for fast lookup; TTL auto-expiration

### Partitioning / Sharding
- **PostgreSQL:** Hash-shard `experiments` table on `id`; 16 shards for write scalability
- **ClickHouse:** Natural partitioning by date; no manual sharding needed due to MergeTree
- **Redis:** Hash slot distribution; 64 hash slots for assignment keys

### Data Lifecycle
- **Experiment metadata:** Retain 7 years after completion (archived)
- **Event data:** Retain 90 days for active experiments; 7 years for completed experiments in ClickHouse with TTL
- **Assignment data:** Auto-expire after experiment end + 30 days for debugging
- **Daily cleanup:** ClickHouse TTL compacts old data; Redis keys expire naturally

---

## 6. High-Level Architecture

```mermaid
graph TB
    style Client fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style API_GW fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style Redis fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style PostgreSQL fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style ClickHouse fill:#f3e5f5,rgba:#7b1fa2,stroke-width:2px
    style Kafka fill:#fafafa,stroke:#6a1b9a,stroke-width:2px

    Client[Client SDKs / Browser] -->|HTTP/gRPC| API_GW[API Gateway]
    API_GW -->|Assign| Redis[Redis - Assignments]
    API_GW -->|Track Event| Redis
    API_GW -->|Query Metadata| PostgreSQL[PostgreSQL - Metadata]
    API_GW -->|Insert Event| Kafka[Kafka - Event Log]
    Kafka -->|Stream| ClickHouse[ClickHouse - Event Store]
    Kafka -->|Stream| RealTime[Real-time Dashboard]
    ClickHouse -->|SQL/BI| Analysis[Analysis Tools]
    style Event_Flow fill:#ffeb3b,stroke:#fbc02d,stroke-width:2px
    Event_Flow -->|Batch| DataLake[Data Lake / S3]
```

```mermaid
graph TB
    style Client fill:#fff8e1,stroke:#f57f17,stroke-width:2px
    style Route53 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style CloudFront fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style ALB fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style APIGW fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style Lambda fill:#f3e5f5,rgba:#7b1fa2,stroke-width:2px
    style ElastiCache fill:#e0f7fa,rgba:#00bcd4,stroke-width:2px
    style DynamoDB fill:#f1f8e9,rgba:#388e3c,stroke-width:2px
    style SQS fill:#fafafa,stroke:#6a1b9a,stroke-width:2px
    style Kinesis fill:#eceff1,rgba:#5d6d7e,stroke-width:2px
    style QuickSight fill:#fffde7,rgba:#fbc02d,stroke-width:2px
    style CloudWatch fill:#f2f2f2,rgba:#777777,stroke-width:2px
    style X-Ray fill:#f44336,rgba:#b71c1c,stroke-width:2px

    Client[Client SDKs] -->|HTTPS| Route53[Route 53]
    Route53 -->|DNS Failover| CloudFront[CloudFront CDN]
    CloudFront -->|HTTPS| ALB[Application Load Balancer]
    ALB -->|HTTPS| APIGW[API Gateway (REST)]
    APIGW -->|Invoke| Lambda[Lambda Functions]
    Lambda -->|Read/Write| ElastiCache[(ElastiCache Redis)]
    Lambda -->|Read/Write| DynamoDB[(DynamoDB)]
    Lambda -->|Publish| SQS[SQS Queue]
    SQS -->|Batch Poll| Lambda[Lambda Workers]
    Lambda -->|Persist| S3[(S3)]
    Lambda -->|Event| EventBridge[EventBridge]
    EventBridge -->|Orchestrate| StepFn[Step Functions]
    Lambda -->|Analytics| QuickSight[QuickSight]
    Lambda -->|Traces| X-Ray[X-Ray]
    style Tracing fill:#bbdefb,stroke:#0d47a1,stroke-width:2px
    Tracing -->|Subsegment| Lambda
    Tracing -->|Subsegment| ElastiCache
    Tracing -->|Subsegment| DynamoDB
```
- **Client SDKs:** Expose `assign()` and `track()` methods; handle randomization on-device or in-process
- **API Gateway:** Entry point for all experiment operations; rate limiting; authn/authz
- **Redis:** Deterministic user-to-variant assignment; cache experiment metadata; TTL management
- **PostgreSQL:** Experiment definitions, variant configs, computed results
- **Kafka:** Durable event log; fan-out to real-time processors and batch consumers
- **ClickHouse:** Large-scale event storage; fast aggregation for result computation

### Communication Patterns
- **Synchronous:** Assignment lookup (Redis → API GW → client); event tracking (API GW → Kafka)
- **Asynchronous:** Event processing → ClickHouse; result computation → PostgreSQL; dashboard updates → real-time consumers

### Technology Choices Rationale
- **Redis for assignments:** Sub-ms lookup critical for user experience; Lua scripts ensure atomicity; TTL handles experiment lifecycle
- **ClickHouse for events:** Unmatched write throughput for event ingestion; SQL-like query language for analysis; columnar compression reduces storage 5-10x
- **PostgreSQL for metadata:** ACID guarantees for schema evolution; rich JSONB for flexible variant/config storage; familiar SQL for result queries
- **Kafka for event streaming:** Exactly-once semantics with idempotent producers; durable replay for retries; decouples tracking pipeline from storage

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: User Assignment & Event Tracking

**1. User arrives at product page**
```
Client SDK initializes → calls getAssignment(userId, experimentId)
```

**2. Assignment lookup**
```
API Gateway → Redis KEY: exp:{experiment_id}:user:{user_id}
- If key exists → return cached variant_id
- If key missing → execute deterministic assignment algorithm
```

**3. Deterministic assignment (Lua script)**
```lua
-- Hash user_id to [0, 1)
h = tonumber(crc32(user_id) % 2^32) / 2^32
-- Map to variant based on traffic allocation
-- e.g., 100% allocation with 4 variants → h ranges: [0,0.25), [0.25,0.5), [0.5,0.75), [0.75,1)
variant = floor(h * num_variants) + 1
-- Store in Redis with TTL
redis.call('SET', KEYS[1], variant_id, 'EX', ttl)
return variant_id
```
**4. Client receives variant assignment**
```
SDK stores variant locally; all subsequent feature calls use this variant
```

**5. Event tracking**
```
Client SDK → POST /v1/events {event_id, user_id, experiment_id, event_type, properties}
API Gateway → validates event_id (idempotency) → writes to Kafka
Kafka → consumer → ClickHouse → real-time dashboard updates
```

### Randomization & Rationale
- **Deterministic hashing** ensures same user always gets same variant across restarts
- **CRC32 hash** provides good distribution; `h = hash(user_id) % 2^32 / 2^32`
- **Traffic allocation** respects specified percentages; fencing tokens prevent oversubscription
- **Session consistency:** Assignment is sticky per user-session; changes only on new session or experiment reset

### Statistical Tests & Significance
- **Two-sample z-test for proportions:** Compare conversion rates between control and variant
  - `p_pool = (c1 + c2) / (n1 + n2)`
  - `z = (p1 - p2) / sqrt(p_pool * (1 - p_pool) * (1/n1 + 1/n2))`
  - `p_value = 2 * (1 - Φ(|z|))`
- **Minimum sample size:** Pre-calculated based on MDE (Minimum Detectable Effect)
  - 80% power, 95% confidence, baseline conversion 10%:
    - MDE 5% → ~1,000 conversions per variant
    - MDE 2% → ~4,000 conversions per variant
- **One-tailed vs two-tailed:** Two-tailed for general experimentation; one-tailed for directional hypotheses

### Sequential Testing & Early Stopping
- **SPRT (Sequential Probability Ratio Test):** Accumulate evidence over time; stop early when confidence threshold crossed
- **Optional boundaries:** 
  - Upper bound: Stop if variant significantly better than control
  - Lower bound: Stop if variant significantly worse (futility)
- **Peeking control:** Fixed sample size or maximum look frequency (e.g., every 24h) to avoid inflation of Type I error

### Ramp-Up Testing
- **Gradual allocation:** Start at 1% traffic, monitor for 2-4 hours, ramp to 5%, then 10%, 25%, 50%, 100%
- **Watchpoints at each ramp:**
  - Error rate spike (> 2x baseline)
  - Conversion rate anomaly
  - Unexpected error patterns
- **Rollback:** If any watchpoint triggered, immediately reduce to previous ramp level

### Segmentation
- **Rule engine:** Store segmentation rules as JSONB in PostgreSQL
- **Common segments:**
  - `new_users`: First-time visitors
  - `returning_users`: > 7 days since last visit
  - `high_value`: Top 10% by lifetime revenue
  - `geography`: US, EU, APAC regions
  - `device_type`: Mobile, Desktop, Tablet
- **Segment evaluation:** Client SDK or server-side evaluate rules; assignments respect segment constraints

### Holdout Groups
- **Purpose:** Establish baseline; measure incremental lift of always-on experiments
- **Allocation:** 5-10% of traffic permanently held out from all experiments
- **Analysis:** Compare metrics of holdout vs. exposed groups to measure cannibalization effects

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
- **Redis:** Scale out with cluster mode; 3+ replicas for high availability; hash slots distribute assignment keys
- **PostgreSQL:** Read replicas for result queries; connection pooling (PgBouncer); shard experiments across instances
- **ClickHouse:** Add nodes to cluster; data automatically rebalances via distributed DDL; linear scalability
- **Kafka:** Add partitions; increase consumer group size; retention.ms or retention.bytes config

### Load Balancing
- **API Gateway:** Round-robin or least-connections routing across experiment service instances
- **Redis:** Client-side hashing or proxy-based; consistent hashing for key distribution
- **Kafka:** Partition-based load balancing across consumer group members

### Fault Tolerance
- **Redis failure:** Fallback to client-side deterministic assignment (hash on client); degrade to last-known variant
- **PostgreSQL failure:** Read replicas promote to primary; write operations queued; eventual consistency window
- **Kafka failure:** Buffer events locally with retry; eventual durability; no data loss with replication factor ≥ 3
- **ClickHouse failure:** Distributed engine continues querying remaining replicas; eventual consistency

### Availability & Disaster Recovery
- **RTO (Recovery Time Objective):** < 30 minutes for experiment platform
- **RPO (Recovery Point Objective):** < 5 minutes of event data (Kafka retention)
- **Multi-region:** Deploy Redis clusters in primary/secondary; replicate Kafka topics across regions; PostgreSQL cross-region replication
- **Backup:** PostgreSQL snapshots daily; ClickHouse data on S3; Kafka topic exports to S3 weekly

### Performance Optimization
- **Assignment latency:** < 10ms p99 (Redis in-memory)
- **Event ingestion:** < 100ms from SDK to ClickHouse (Kafka batching)
- **Result computation:** < 5 seconds for standard experiment (pre-aggregated in PostgreSQL)
- **Cache warm-up:** Pre-load experiment metadata on startup; watch for cold-start assignment latency

---

## 9. Security & Data Protection

### Authentication
- **Service-to-service:** mTLS between components; JWT tokens for API gateway
- **Client SDKs:** API key embedded; rotate periodically; scope-limited to experiment operations

### Authorization
- **Experiment-level RBAC:** 
  - Product managers: Create, edit, stop experiments they own
  - Data analysts: Read results, export data
  - Engineers: Integrate SDK, configure tracking
- **Feature flag compatibility:** Experiments should not override feature flag gates

### Data Encryption
- **In transit:** TLS 1.3 for all API calls; mutual TLS between services
- **At rest:** 
  - PostgreSQL: pgcrypto for sensitive fields; AWS KMS for key management
  - ClickHouse: Encrypted disk; KMS-managed encryption keys
  - Redis: In-transit TLS; at-rest encryption enabled

### PII / Sensitive Data
- **Data minimization:** Store only `user_id` (hashed), not PII directly
- **Hashing:** `SHA-256(user_id || salt)` for internal identifiers; salt rotated quarterly
- **Masking:** Event properties containing PII are masked before ClickHouse ingestion
- **Retention:** Automatic expiration; no PII retained beyond 90 days

### Abuse Prevention
- **Rate limiting:** 10,000 assignment lookups/min per API key; 1,000 events/min per client
- **Idempotent event tracking:** `event_id` deduplication prevents replay attacks
- **Bot detection:** Integrate with existing bot detection service; exclude non-human traffic from experiment results
- **Sandbox mode:** Draft experiments never route real traffic; validate in isolation

### Audit Logging
- **Immutable logs:** All experiment creation, modification, and assignment events logged to Kafka
- **Retention:** 1 year minimum; S3 Glacier for older archives
- **Fields captured:** User ID (hashed), experiment ID, variant, timestamp, IP address (anonymized), action type

---

## 10. Observability & Operations

### Metrics
| Metric | Type | Description |
|---|---|---|
| `experiments.active` | Gauge | Number of currently active experiments |
| `experiments.assignments_total` | Counter | Total assignment lookups served |
| `experiments.assignments_latency_ms` | Histogram | P99 latency for assignment lookups |
| `events.ingested_total` | Counter | Total events ingested per day |
| `events.ingestion_latency_ms` | Histogram | Latency from SDK to ClickHouse |
| `kafka.lag_consumers` | Gauge | Consumer lag for event processing |
| `redis.evictions_total` | Counter | Redis memory eviction events |
| `postgres.connections_active` | Gauge | Active database connections |
| `experiments.significant_total` | Counter | Number of experiments with statistically significant results |
| `experiments.peeking_violations` | Counter | Count of peeking/early-stopping policy violations |

### Logging
- **Structured JSON logs** with correlation IDs per request
- **Key fields:** `request_id`, `user_id` (hashed), `experiment_id`, `variant_id`, `operation`, `status`, `latency_ms`
- **Log aggregation:** Elasticsearch + Kibana for search and analysis

### Distributed Tracing
- **OpenTelemetry** instrumentation across all services
- **Trace context:** Propagate `trace_id` from assignment → event tracking → result analysis
- **Service map:** Visualize assignment → Kafka → ClickHouse → PostgreSQL flow
- **Latency breakdown:** Identify bottlenecks in assignment lookup vs. event ingestion

### Alerting
- **Critical:** Redis cluster down, Kafka consumer lag > 10k events, PostgreSQL write errors
- **Warning:** Assignment latency p99 > 50ms, event ingestion failure rate > 1%, experiment assignment errors > 0.1%
- **Informational:** New experiment created, experiment stopped, ramp-up completed, significant result detected

### Operational Recovery
- **Assignment recovery:** If Redis lost, recompute assignments client-side using stored hash seed; re-populate Redis from PostgreSQL metadata
- **Event recovery:** Replay from Kafka topic with earliest offset; idempotent consumer ensures no duplicates
- **Experiment reset:** Manual re-assignment tool to re-randomize users if needed; clear Redis keys, re-run assignment
- **Runbooks:** Documented procedures for common incidents (Redis failover, Kafka lag, PostgreSQL primary swap)

---

## 11. Trade-offs & Design Decisions

| Decision | Alternative Considered | Rationale |
|---|---|---|
| **Redis for assignments vs. PostgreSQL lookups** | Pure PostgreSQL SELECT per assignment | Redis provides sub-ms latency critical for user experience; Lua scripts ensure atomicity; trade-off: added operational complexity of Redis cluster |
| **ClickHouse for events vs. PostgreSQL** | Store all events in PostgreSQL | ClickHouse offers 10-50x better compression and 100x faster aggregation for analytical queries; trade-off: no transactional guarantees for individual inserts (use Kafka as buffer) |
| **Deterministic hashing vs. true random per session** | Per-session random assignment | Deterministic ensures consistency across restarts and enables holdout group management; trade-off: slight complexity in hash collision handling |
| **Two-tailed z-test vs. Bayesian A/B** | Bayesian posterior probability | Frequentist z-test is well-understood, deterministic, and widely adopted; trade-off: Bayesian offers sequential updating but requires priors and more computation |
| **Kafka vs. direct ClickHouse writes** | SDK writes directly to ClickHouse | Kafka provides durability, replay capability, and decouples production from consumption; trade-off: added latency and operational overhead |
| **Holdout 5-10% vs. no holdout** | Full exposure to experiments | Holdout provides baseline for incremental measurement; trade-off: reduced experiment traffic, but essential for accurate lift measurement |
| **Ramp-up testing vs. full traffic immediately** | Immediate 100% traffic | Ramp-up catches catastrophic failures early; trade-off: longer time to full statistical power, but prevents user-impacting bugs |
| **Eventual consistency for assignments vs. strong consistency** | Two-phase commit across services | Eventual consistency acceptable; assignment is idempotent and deterministic; trade-off: brief window where user may see inconsistent state across services |

### Key Design Decisions (3-5 most important)
1. **Deterministic hashing in Redis** for user-to-variant assignment — ensures consistency, enables holdout, and supports client-side fallback
2. **Polyglot persistence** (PostgreSQL + Redis + ClickHouse + Kafka) — each store optimized for its access pattern; trade-off: increased operational complexity
3. **Ramp-up testing protocol** with watchpoints — prevents user-impacting failures from reaching full traffic
4. **Two-tailed z-test with minimum sample size** — provides statistically rigorous results without over-engineering
5. **5-10% holdout group** — essential for measuring incremental lift and avoiding cannibalization

### Biggest Technical Challenges
1. **Ensuring deterministic assignment at scale** — consistent hashing across distributed Redis instances; handling cluster rebalancing without re-assigning users
2. **Statistical rigor with early stopping** — avoiding peeking-induced false positives; designing sequential testing that preserves Type I error rate
3. **Multi-experiment isolation per user** — ensuring a user assigned to one experiment doesn't inadvertently affect another experiment's results
4. **Long-term data retention and cost** — storing 7 years of event data cost-effectively; balancing query performance vs. storage cost in ClickHouse

### Potential Follow-up Questions
1. How do you handle users in multiple overlapping experiments with conflicting segment rules?
2. What is the minimum detectable effect (MDE) you target, and how do you power the experiment?
3. How do you prevent carryover effects in repeated experiments on the same user?
4. What mechanisms exist for handling user opt-out or privacy-driven data deletion?
5. How does the platform integrate with feature flag systems for conditional experiment activation?

---

## Optional Specialized Deep Dives

### Sequential Testing & SPRT
- **SPRT algorithm:** Accumulate likelihood ratio; stop when `A < LR < B` where `A = (1-β)/α` and `B = β/(1-α)`
- **Optional early stopping:** Stop for superiority (variant > control) or futility (variant unlikely to beat control)
- **Type I/II error control:** α = 0.05 (false positive), β = 0.20 (false negative / MDE)
- **Implementation:** Maintain running conversion counts; compute SPRT statistic after each batch of events

### Multi-Experiment Isolation Per User
- **Per-experiment assignment key:** `exp:{experiment_id}:user:{user_id}` in Redis
- **User experiment map:** `user:{user_id}:exps` → set of experiment IDs user is enrolled in
- **Segment intersection:** Evaluate all experiment segment rules; user only enrolled in experiments where all segment conditions met
- **Conflict resolution:** If user qualifies for multiple variants in same experiment, deterministic hash decides; across experiments, all independent

### Real-time Dashboard Pipeline
- **Kafka → Flink/SQL stream:** Real-time conversion counting per variant
- **Update PostgreSQL:** `experiment_results` table refreshed every 5 minutes
- **Frontend:** Grafana dashboard with live updates; confidence interval shading as sample size grows
- **Alert:** Trigger if variant conversion rate exceeds control by > 20% with < 100 conversions (potential confounding)

### Cost Optimization
- **ClickHouse TTL:** Automated compaction and expiration; move old data to compressed partitions; S3 export for archival
- **Redis memory policy:** `allkeys-lru` eviction; assign TTL to limit memory growth; purge completed experiment assignments
- **Kafka retention:** 90 days for active experiments; export and delete older topics; compacted topics for key-only data
- **PostgreSQL partitioning:** Partition `experiments` by creation date; archive completed experiments to separate schema or read replica

---

## Interview Summary

**Core Architectural Decisions:**
1. **Polyglot persistence** (PostgreSQL + Redis + ClickHouse + Kafka) — each store optimized for its access pattern (metadata, assignments, events, streaming)
2. **Deterministic hashing for assignments** — ensures consistency across restarts, enables holdout groups, and supports client-side fallback
3. **Ramp-up testing protocol** — gradual traffic increase with watchpoints prevents user-impacting failures
4. **Statistical rigor with z-test + minimum sample size** — provides rigorous A/B results without Bayesian complexity
5. **5-10% holdout group** — essential for measuring incremental lift and avoiding cannibalization

**Biggest Technical Challenges:**
1. Ensuring deterministic assignment at scale with distributed Redis — consistent hashing across cluster rebalancing
2. Designing sequential testing that preserves Type I error rate without peeking-induced false positives
3. Multi-experiment isolation per user — preventing confounding across overlapping experiments
4. Long-term data retention cost — 7 years of event data at scale while maintaining query performance

**Key Trade-offs:**
1. Redis overhead vs. PostgreSQL-only simplicity — added operational complexity for latency gains
2. ClickHouse vs. PostgreSQL for events — specialized storage vs. unified platform
3. Full traffic vs. ramp-up — slower statistical power vs. risk of user-impacting failures
4. Two-tailed frequentist test vs. Bayesian — simplicity vs. sequential updating capability
5. Holdout traffic vs. experiment reach — accurate measurement vs. reduced experiment audience

**Potential Follow-up Questions:**
1. How do you handle users in multiple overlapping experiments with conflicting segment rules?
2. What is the minimum detectable effect (MDE) you target, and how do you power the experiment?
3. How do you prevent carryover effects in repeated experiments on the same user?
4. What mechanisms exist for handling user opt-out or privacy-driven data deletion?
5. How does the platform integrate with feature flag systems for conditional experiment activation?