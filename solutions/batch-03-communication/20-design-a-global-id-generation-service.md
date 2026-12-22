# System Design: Global ID Generation Service

## 1. Problem Understanding

### Problem Statement
Design a globally distributed, high-throughput unique ID generation service that produces roughly time-ordered, compact (64-bit) identifiers at scale. The service must be horizontally scalable, fault-tolerant, and provide IDs with no collisions across all regions and nodes.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What is the target throughput? | 100K IDs/second globally, with burst capacity to 1M IDs/second |
| What is the ID format requirement? | 64-bit integer (Snowflake-style), roughly time-sortable |
| How many regions? | 3 primary regions (us-east-1, eu-west-1, ap-southeast-1), expandable to 5+ |
| What are the consistency requirements? | No duplicates ever (strong uniqueness); rough time ordering is a plus |
| What is the failure model? | Single node failure, region failure, network partition, clock skew |
| What is the latency budget? | < 1 ms p99 for ID generation (local), < 5 ms p99 cross-region |
| Is there a single global namespace or per-tenant? | Single global namespace; optional tenant prefix for multi-tenancy |

### Scope & Assumptions
**In Scope:**
- Distributed ID generation with Snowflake-style 64-bit layout
- Machine/worker ID assignment and management
- Clock skew detection and handling
- High availability across regions
- Capacity planning for 100K-1M IDs/sec

**Out of Scope:**
- UUID generation (different use case)
- Application business logic
- Client-side SDK implementation details
- Multi-cloud (AWS-only per requirements)
- Custom ID formats (ULID, KSUID, etc.)

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| Application Services | Internal services requesting IDs (orders, users, events, etc.) |
| Platform Operators | Manage worker pools, monitor health, handle capacity |
| On-Call Engineer | Responds to clock skew alerts, region outages, ID exhaustion |
| Security Auditor | Reviews ID predictability, entropy, audit logs |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Generate globally unique 64-bit IDs at 100K+ IDs/sec sustained | P0 |
| FR2 | IDs must be roughly time-ordered (timestamp prefix) | P0 |
| FR3 | Zero collisions across all nodes, regions, and time | P0 |
| FR4 | Handle clock skew gracefully (pause or reject, never duplicate) | P0 |
| FR5 | Support horizontal scaling by adding worker nodes | P1 |
| FR6 | Survive single-region outage without ID generation interruption | P1 |
| FR7 | Provide machine/worker ID assignment (static or dynamic) | P1 |
| FR8 | Expose metrics: IDs generated, latency, clock drift, sequence overflow | P1 |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Availability** | Global ID generation | 99.999% (five nines) |
| **Latency** | Local ID generation p99 | < 1 ms |
| | Cross-region fallback p99 | < 5 ms |
| **Throughput** | Sustained global | 100,000 IDs/sec |
| | Burst (10 seconds) | 1,000,000 IDs/sec |
| **Uniqueness** | Collision probability | 0 (mathematically guaranteed) |
| **Ordering** | Time-ordering accuracy | Within same millisecond per node |
| **Durability** | Worker ID persistence | Survive restarts, reassignments |
| **Security** | ID predictability | Not cryptographically secure (acceptable for internal IDs) |

### Out of Scope
- Cryptographically secure random IDs (use UUID v4 for that)
- External/public-facing ID generation with rate limiting
- ID recycling or reuse
- Custom encoding (Base62, Base58) — output is raw 64-bit integer

---

## 3. Capacity Estimation

### Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Global sustained QPS | 100,000 | Given requirement |
| Peak burst QPS | 1,000,000 | 10x for flash sales, events |
| Regions | 3 (us-east-1, eu-west-1, ap-southeast-1) | Minimum for HA |
| Per-region sustained QPS | ~33,000 | Even distribution |
| Per-region peak QPS | ~333,000 | Even distribution |
| Workers per region | 100 | 333 IDs/ms/worker at peak |
| Total workers globally | 300 | 100 per region |

### ID Space Analysis (64-bit Snowflake Layout)
```
| 41 bits timestamp | 10 bits worker ID | 12 bits sequence |
|-------------------|-------------------|------------------|
| ms since epoch    | 0-1023            | 0-4095 per ms    |
```

| Component | Bits | Capacity | Notes |
|-----------|------|----------|-------|
| Timestamp | 41 | 69 years from epoch | 2^41 ms ≈ 69 years |
| Worker ID | 10 | 1,024 workers | Supports 1024 concurrent generators |
| Sequence | 12 | 4,096 IDs/ms/worker | 4M IDs/sec/worker theoretical max |

**Longevity Calculation:**
- Epoch: 2024-01-01T00:00:00Z (custom epoch for max lifespan)
- 41 bits = 2,199,023,255,552 ms ≈ 69.7 years
- Expiry: ~2093 — sufficient for foreseeable future

**Per-Worker Throughput:**
- 12-bit sequence = 4,096 IDs per millisecond
- At 1M IDs/sec burst globally / 300 workers = 3,333 IDs/ms/worker
- **Headroom:** 4,096 > 3,333 ✓ (23% margin)

### Storage Estimation
| Data Type | Size | Retention | Total |
|-----------|------|-----------|-------|
| Worker registry | 1 KB/worker × 1,024 | Permanent | ~1 MB |
| ID allocation logs (sampled) | 100 bytes/ID × 0.1% sample | 30 days | ~26 GB/month |
| Metrics/telemetry | 1 KB/worker/min | 90 days | ~13 GB |

### Bandwidth Estimation
- ID generation request: ~50 bytes (gRPC/HTTP)
- Response: 16 bytes (64-bit ID + metadata)
- At 100K QPS: ~6.6 MB/sec inbound, ~1.6 MB/sec outbound
- Negligible compared to typical service bandwidth

### Key Observations
1. **Worker ID space (10 bits = 1024) is the hard limit** — plan for 300 active workers with room for growth
2. **Sequence overflow is the primary bottleneck** — at 4,096 IDs/ms, a single worker can handle 4M IDs/sec theoretical
3. **Clock skew is the main correctness risk** — must handle NTP drift, VM pause, leap seconds
4. **Timestamp epoch choice matters** — custom epoch (2024) gives 69 years vs Twitter epoch (2010) gives ~40 years remaining

---

## 4. API Design

### API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/v1/ids` | Generate single ID |
| `POST` | `/v1/ids/batch` | Generate batch of IDs (max 10,000) |
| `GET` | `/v1/ids/{id}/decode` | Decode ID into components (debug) |
| `GET` | `/v1/workers` | List registered workers |
| `POST` | `/v1/workers` | Register new worker |
| `DELETE` | `/v1/workers/{worker_id}` | Deregister worker |
| `GET` | `/v1/health` | Health check |
| `GET` | `/v1/metrics` | Prometheus metrics endpoint |

### Request / Response

**Single ID Generation:**
```json
// POST /v1/ids
// Request
{
  "tenant_id": "optional-tenant-prefix",
  "tags": {"service": "order-service", "region": "us-east-1"}
}

// Response (200 OK)
{
  "id": "18446744073709551615",
  "id_hex": "0xFFFFFFFFFFFFFFFF",
  "components": {
    "timestamp_ms": 1704067200000,
    "worker_id": 42,
    "sequence": 123
  },
  "generated_at": "2024-01-01T00:00:00.123Z"
}
```

**Batch ID Generation:**
```json
// POST /v1/ids/batch
// Request
{
  "count": 1000,
  "tenant_id": "optional-tenant-prefix"
}

// Response (200 OK)
{
  "ids": ["18446744073709551615", "18446744073709551616", ...],
  "start_id": "18446744073709551615",
  "count": 1000,
  "components": {
    "timestamp_ms": 1704067200000,
    "worker_id": 42,
    "sequence_start": 123
  }
}
```

### Authentication / Authorization
- **Internal service-to-service:** mTLS with SPIFFE/SPIRE or AWS IAM roles for service accounts
- **Worker registration:** Requires `id-generator:RegisterWorker` permission
- **ID generation:** Requires `id-generator:GenerateId` permission
- **Admin operations:** Requires `id-generator:Admin` permission

### Idempotency
- ID generation is inherently non-idempotent (each call produces new ID)
- Batch generation: client provides `idempotency_key` to safely retry
- Worker registration: idempotent on `worker_id` (upsert semantics)

### Error Handling
| Error Code | HTTP Status | Description | Retryable |
|------------|-------------|-------------|-----------|
| `WORKER_NOT_REGISTERED` | 400 | Worker ID not found in registry | No |
| `SEQUENCE_OVERFLOW` | 429 | Sequence exhausted for current ms | Yes (backoff 1ms) |
| `CLOCK_SKEW_DETECTED` | 429 | Local clock moved backward | Yes (wait for clock sync) |
| `RATE_LIMIT_EXCEEDED` | 429 | Per-worker or per-tenant limit | Yes (exponential backoff) |
| `REGION_UNAVAILABLE` | 503 | Region health check failed | Yes (failover) |
| `INTERNAL_ERROR` | 500 | Unexpected failure | Yes |

---

## 5. Data Model & Database Design

### Core Entities
| Entity | Description | Key Attributes |
|--------|-------------|----------------|
| **Worker** | ID generator instance | `worker_id` (PK), `region`, `host_id`, `status`, `registered_at`, `last_heartbeat`, `assigned_epoch` |
| **ID Allocation Log** | Sampled audit trail | `id`, `worker_id`, `timestamp_ms`, `sequence`, `tenant_id`, `created_at` |
| **Region Config** | Per-region settings | `region` (PK), `max_workers`, `rate_limit`, `epoch_offset` |

### Database Selection
| Data | Store | Justification |
|------|-------|---------------|
| Worker Registry | **DynamoDB Global Table** | Single-digit ms latency, active-active, 1024 items tiny, strong consistency for registration |
| ID Allocation Log (sampled) | **S3 + Athena** | Append-only, cheap storage, analytical queries, 0.1% sampling |
| Region Config | **Parameter Store / DynamoDB** | Small, infrequently changed, needs strong consistency |
| Metrics/Telemetry | **CloudWatch + Prometheus** | Time-series optimized, built-in alerting |

### Schema Design

**DynamoDB: Worker Registry (Global Table)**
```json
{
  "TableName": "id-generator-workers",
  "KeySchema": [{"AttributeName": "worker_id", "KeyType": "HASH"}],
  "AttributeDefinitions": [
    {"AttributeName": "worker_id", "AttributeType": "N"},
    {"AttributeName": "region", "AttributeType": "S"},
    {"AttributeName": "status", "AttributeType": "S"}
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "region-status-index",
      "KeySchema": [
        {"AttributeName": "region", "KeyType": "HASH"},
        {"AttributeName": "status", "KeyType": "RANGE"}
      ],
      "Projection": {"ProjectionType": "ALL"}
    }
  ],
  "BillingMode": "PAY_PER_REQUEST",
  "SSESpecification": {"Enabled": true}
}
```

**Worker Item:**
```json
{
  "worker_id": 42,
  "region": "us-east-1",
  "host_id": "ip-10-0-1-42",
  "status": "ACTIVE",
  "registered_at": "2024-01-01T00:00:00Z",
  "last_heartbeat": "2024-01-01T12:00:00Z",
  "assigned_epoch": 1704067200000,
  "max_sequence_per_ms": 4096,
  "rate_limit_per_sec": 100000,
  "tenant_ids": ["tenant-a", "tenant-b"]
}
```

### Indexing Strategy
- **Primary Key:** `worker_id` (unique, 0-1023)
- **GSI:** `region-status-index` for listing active workers per region
- **No secondary access patterns** — worker lookup is always by ID

### Partitioning / Sharding
- **Worker ID space (0-1023) is the natural partition**
- Each worker owns its ID range exclusively
- No cross-worker coordination needed for ID generation
- DynamoDB Global Table handles multi-region replication automatically

### Data Lifecycle
- **Worker registry:** Permanent (1024 items max)
- **Heartbeat TTL:** Workers marked `UNHEALTHY` after 30s missed heartbeat, `EXPIRED` after 5 min
- **ID allocation logs:** 30-day retention in S3, then Glacier for 1 year
- **Expired worker IDs:** Quarantined for 24 hours before reuse (prevents clock skew issues)

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Layer"]
        APP[Application Services<br/>Order, User, Event, etc.]
        SDK[Client SDK<br/>- Local ID cache<br/>- Retry + backoff<br/>- Circuit breaker]
    end

    subgraph DNS["Global Traffic Management"]
        GTM[Geo DNS / Load Balancer<br/>- Latency-based routing<br/>- Health checks per region<br/>- Failover policies]
    end

    subgraph Region1["Region A (us-east-1)"]
        LB1[Load Balancer]
        subgraph Workers1["Worker Pool (100)"]
            W1_1[Worker 0-32]
            W1_2[Worker 33-65]
            W1_3[Worker 66-99]
        end
        REG1[(Worker Registry<br/>DynamoDB Global Table)]
        CACHE1[(Local Cache<br/>In-memory)]
    end

    subgraph Region2["Region B (eu-west-1)"]
        LB2[Load Balancer]
        subgraph Workers2["Worker Pool (100)"]
            W2_1[Worker 100-132]
            W2_2[Worker 133-165]
            W2_3[Worker 166-199]
        end
        REG2[(Worker Registry<br/>DynamoDB Global Table)]
        CACHE2[(Local Cache)]
    end

    subgraph Region3["Region C (ap-southeast-1)"]
        LB3[Load Balancer]
        subgraph Workers3["Worker Pool (100)"]
            W3_1[Worker 200-232]
            W3_2[Worker 233-265]
            W3_3[Worker 266-299]
        end
        REG3[(Worker Registry<br/>DynamoDB Global Table)]
        CACHE3[(Local Cache)]
    end

    subgraph Control["Control Plane"]
        COORD[Coordination Service<br/>- Worker ID assignment<br/>- Health monitoring<br/>- Config distribution]
        METRICS[Metrics Collection<br/>CloudWatch / Prometheus]
        ALERTS[Alerting<br/>PagerDuty / OpsGenie]
    end

    APP --> SDK
    SDK --> GTM
    GTM --> LB1
    GTM --> LB2
    GTM --> LB3
    
    LB1 --> Workers1
    LB2 --> Workers2
    LB3 --> Workers3
    
    Workers1 --> REG1
    Workers2 --> REG2
    Workers3 --> REG3
    
    REG1 <-->|Active-Active Replication| REG2
    REG2 <-->|Active-Active Replication| REG3
    REG3 <-->|Active-Active Replication| REG1
    
    Workers1 --> CACHE1
    Workers2 --> CACHE2
    Workers3 --> CACHE3
    
    COORD --> REG1
    COORD --> REG2
    COORD --> REG3
    
    Workers1 --> METRICS
    Workers2 --> METRICS
    Workers3 --> METRICS
    
    METRICS --> ALERTS
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client"]
        APP[Application Services<br/>ECS Fargate / Lambda / EC2]
        SDK[AWS SDK v3 + Custom Middleware<br/>- gRPC/HTTP client<br/>- Local sequence cache<br/>- Retry with jitter]
    end

    subgraph DNS["Global Traffic Management"]
        R53[Route 53<br/>- Latency-based records<br/>- Health checks (HTTP /health)<br/>- Failover routing policies<br/>- Geolocation for data residency]
        ALB_GLOBAL[Global Accelerator<br/>- Anycast IPs<br/>- TCP/UDP termination<br/>- Health checks]
    end

    subgraph Edge["Edge Network"]
        CF[CloudFront<br/>- Not used for ID gen (dynamic)<br/>- Used for SDK distribution]
        APIGW[API Gateway (Regional)<br/>- JWT Authorizer (Cognito/IAM)<br/>- Usage plans + API keys<br/>- Request validation<br/>- Custom domain + ACM cert]
    end

    subgraph RegionUSE1["us-east-1 (Primary)"]
        ALB1[ALB<br/>- Target groups per worker pool<br/>- Slow start mode (30s)<br/>- Access logs → S3]
        
        subgraph Compute1["Compute (ECS Fargate)"]
            WPOOL1[Worker Pool Service<br/>- Task def: 1 vCPU, 2 GB<br/>- Min 50, Max 200 tasks<br/>- Deployment: Rolling<br/>- Placement: spread across AZs]
        end
        
        subgraph Data1["Data Layer"]
            DDB_GLOBAL1[DynamoDB Global Table<br/>- Workers registry<br/>- On-demand billing<br/>- PITR enabled<br/>- Strong consistency reads]
            PARAM1[Parameter Store<br/>- Region config<br/>- Epoch offset<br/>- Rate limits]
            S3_LOGS1[S3 Bucket<br/>- ID allocation logs (sampled)<br/>- Versioning + Intelligent Tiering<br/>- Lifecycle to Glacier]
        end
        
        subgraph Observability1["Observability"]
            CW1[CloudWatch<br/>- Custom metrics namespace<br/>- Alarms: clock skew, seq overflow<br/>- Dashboards]
            XRAY1[X-Ray<br/>- Trace sampling 100% (low volume)<br/>- Service map]
            LOGS1[CloudWatch Logs<br/>- Structured JSON<br/>- Correlation IDs]
        end
    end

    subgraph RegionEUW1["eu-west-1"]
        ALB2[ALB]
        
        subgraph Compute2["Compute (ECS Fargate)"]
            WPOOL2[Worker Pool Service]
        end
        
        subgraph Data2["Data Layer"]
            DDB_GLOBAL2[DynamoDB Global Table]
            PARAM2[Parameter Store]
            S3_LOGS2[S3 Bucket]
        end
        
        subgraph Observability2["Observability"]
            CW2[CloudWatch]
            XRAY2[X-Ray]
            LOGS2[CloudWatch Logs]
        end
    end

    subgraph RegionAPSE1["ap-southeast-1"]
        ALB3[ALB]
        
        subgraph Compute3["Compute (ECS Fargate)"]
            WPOOL3[Worker Pool Service]
        end
        
        subgraph Data3["Data Layer"]
            DDB_GLOBAL3[DynamoDB Global Table]
            PARAM3[Parameter Store]
            S3_LOGS3[S3 Bucket]
        end
        
        subgraph Observability3["Observability"]
            CW3[CloudWatch]
            XRAY3[X-Ray]
            LOGS3[CloudWatch Logs]
        end
    end

    subgraph ControlPlane["Control Plane (us-east-1)"]
        COORD[Coordination Service<br/>- ECS Fargate (2 tasks HA)<br/>- Worker ID allocator<br/>- Health monitor<br/>- Config propagator]
        EVENTS[EventBridge<br/>- Worker lifecycle events<br/>- Config changes<br/>- Alert routing]
        STEP[Step Functions<br/>- Worker onboarding workflow<br/>- Region drain workflow]
        SECRETS[Secrets Manager<br/>- Inter-service auth keys<br/>- SDK signing keys]
    end

    APP --> SDK
    SDK --> R53
    R53 --> ALB_GLOBAL
    ALB_GLOBAL --> APIGW
    
    APIGW --> ALB1
    APIGW --> ALB2
    APIGW --> ALB3
    
    ALB1 --> WPOOL1
    ALB2 --> WPOOL2
    ALB3 --> WPOOL3
    
    WPOOL1 --> DDB_GLOBAL1
    WPOOL2 --> DDB_GLOBAL2
    WPOOL3 --> DDB_GLOBAL3
    
    DDB_GLOBAL1 <-->|Active-Active<br/>Last-Writer-Wins| DDB_GLOBAL2
    DDB_GLOBAL2 <-->|Active-Active<br/>Last-Writer-Wins| DDB_GLOBAL3
    DDB_GLOBAL3 <-->|Active-Active<br/>Last-Writer-Wins| DDB_GLOBAL1
    
    WPOOL1 --> PARAM1
    WPOOL2 --> PARAM2
    WPOOL3 --> PARAM3
    
    WPOOL1 --> S3_LOGS1
    WPOOL2 --> S3_LOGS2
    WPOOL3 --> S3_LOGS3
    
    WPOOL1 --> CW1
    WPOOL1 --> XRAY1
    WPOOL1 --> LOGS1
    
    COORD --> DDB_GLOBAL1
    COORD --> EVENTS
    EVENTS --> STEP
    
    CW1 --> ALERT_MGR[Alert Manager<br/>PagerDuty Integration]
```

### Component Responsibilities
| Component | Responsibility |
|-----------|----------------|
| **Client SDK** | Local sequence caching, retry/backoff, circuit breaker, batch API |
| **Route 53 / Global Accelerator** | Latency-based routing, health checks, failover |
| **API Gateway** | Auth, rate limiting, request validation, quota enforcement |
| **ALB** | Load balancing across worker tasks, slow start for new deployments |
| **Worker Pool (ECS Fargate)** | Stateless ID generation, heartbeat, sequence management, clock monitoring |
| **DynamoDB Global Table** | Worker registry (active-active), region config, strong consistency for registration |
| **Parameter Store** | Runtime config (epoch, rate limits, max workers per region) |
| **S3** | Sampled ID allocation audit logs, long-term retention |
| **Coordination Service** | Worker ID assignment, health monitoring, config propagation, region drain |
| **EventBridge + Step Functions** | Worker lifecycle events, onboarding workflows, automated remediation |
| **CloudWatch / X-Ray / Logs** | Metrics, tracing, structured logging, alerting |

### Communication Patterns
| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Client → ID Generator | Synchronous RPC | gRPC (preferred) / HTTP/JSON |
| Worker → DynamoDB | Synchronous | AWS SDK (DynamoDB) |
| Worker → Parameter Store | Synchronous (startup) | AWS SDK |
| Worker → S3 | Asynchronous (batched) | AWS SDK (multipart upload) |
| Coordination → DynamoDB | Synchronous | AWS SDK |
| Coordination → EventBridge | Asynchronous | EventBridge PutEvents |
| Metrics → CloudWatch | Asynchronous (batched) | CloudWatch PutMetricData |

### Request / Data Flow: Generate ID
```mermaid
sequenceDiagram
    participant Client
    participant SDK
    participant Route53
    participant APIGW
    participant ALB
    participant Worker
    participant DynamoDB
    participant CloudWatch

    Client->>SDK: generate_id()
    SDK->>Route53: Resolve endpoint (latency-based)
    Route53-->>SDK: Regional API Gateway URL
    SDK->>APIGW: POST /v1/ids (mTLS auth)
    APIGW->>ALB: Forward to healthy worker
    ALB->>Worker: Route to least-loaded task
    
    Note over Worker: ID Generation Logic
    Worker->>Worker: Read local clock (ms since epoch)
    Worker->>Worker: Check clock skew (vs last timestamp)
    Worker->>Worker: Increment sequence (atomic)
    Worker->>Worker: Pack: (timestamp << 22) | (worker_id << 12) | sequence
    
    alt Sequence overflow (>4095)
        Worker->>Worker: Busy-wait / sleep until next ms
    end
    
    alt Clock skew detected (clock went backward)
        Worker->>Worker: Reject request, return CLOCK_SKEW_DETECTED
        Worker->>CloudWatch: Emit clock_skew_detected metric
    end
    
    Worker-->>ALB: Return 64-bit ID
    ALB-->>APIGW: Forward response
    APIGW-->>SDK: Return ID + metadata
    SDK-->>Client: Return ID
    
    Worker->>DynamoDB: Heartbeat (async, every 10s)
    Worker->>CloudWatch: Emit latency, throughput metrics
```

### Technology Choices
| Layer | Choice | Justification |
|-------|--------|---------------|
| **Compute** | ECS Fargate | Serverless containers, per-task IAM, fast scaling, no EC2 management |
| **Service Discovery** | Route 53 + ALB | Native AWS, health checks, latency routing, Global Accelerator integration |
| **Worker Registry** | DynamoDB Global Table | Active-active, single-digit ms, 1024 items trivial, strong consistency |
| **Config** | Parameter Store | Hierarchical, versioned, free tier sufficient, IAM integration |
| **Audit Logs** | S3 + Athena | Cheap, scalable, SQL queries, lifecycle policies |
| **Coordination** | ECS Fargate + EventBridge | Serverless, event-driven, Step Functions for workflows |
| **Observability** | CloudWatch + X-Ray | Native integration, no agents, cost-effective at this scale |
| **Auth** | IAM + Cognito | Native AWS, mTLS for service-to-service, fine-grained policies |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: ID Generation (Snowflake Algorithm)
```python
# Pseudocode for ID generation (per worker)
class SnowflakeGenerator:
    EPOCH_MS = 1704067200000  # 2024-01-01T00:00:00Z
    WORKER_ID_BITS = 10
    SEQUENCE_BITS = 12
    MAX_SEQUENCE = (1 << SEQUENCE_BITS) - 1  # 4095
    WORKER_ID_SHIFT = SEQUENCE_BITS
    TIMESTAMP_SHIFT = SEQUENCE_BITS + WORKER_ID_BITS
    
    def __init__(self, worker_id: int):
        assert 0 <= worker_id < (1 << WORKER_ID_BITS)
        self.worker_id = worker_id
        self.last_timestamp = -1
        self.sequence = 0
        self.lock = threading.Lock()
    
    def generate(self) -> int:
        with self.lock:
            timestamp = self._current_timestamp()
            
            # Clock skew detection
            if timestamp < self.last_timestamp:
                skew_ms = self.last_timestamp - timestamp
                if skew_ms > MAX_TOLERABLE_SKEW_MS:  # e.g., 100ms
                    raise ClockSkewError(f"Clock moved backward by {skew_ms}ms")
                # Small skew: wait for clock to catch up
                timestamp = self._wait_for_timestamp(self.last_timestamp)
            
            # Same millisecond: increment sequence
            if timestamp == self.last_timestamp:
                self.sequence = (self.sequence + 1) & self.MAX_SEQUENCE
                if self.sequence == 0:
                    # Sequence overflow: wait for next millisecond
                    timestamp = self._wait_for_next_ms(self.last_timestamp)
            else:
                # New millisecond: reset sequence
                self.sequence = 0
            
            self.last_timestamp = timestamp
            
            # Pack 64-bit ID
            id = ((timestamp - self.EPOCH_MS) << self.TIMESTAMP_SHIFT) | \
                 (self.worker_id << self.WORKER_ID_SHIFT) | \
                 self.sequence
            return id
    
    def _wait_for_next_ms(self, last_ts: int) -> int:
        ts = self._current_timestamp()
        while ts <= last_ts:
            time.sleep(0.0001)  # 100 microseconds
            ts = self._current_timestamp()
        return ts
```

### Concurrency Handling
- **Per-worker mutex:** Single-threaded ID generation per worker (no contention across workers)
- **Sequence counter:** Atomic integer with bitmask (lock-free within worker)
- **Batch generation:** Pre-allocate sequence range, return contiguous IDs without lock per ID
- **Horizontal scaling:** Add workers (each gets unique worker_id), no coordination needed

### Consistency Model
| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| ID Generation | **Linearizable per worker** | Single-threaded, sequence strictly increasing |
| Worker Registration | **Strong (DynamoDB)** | Prevents duplicate worker_id assignment |
| Worker Heartbeat | **Eventual** | 10s interval, 30s timeout acceptable |
| Config Updates | **Eventual (Parameter Store)** | Seconds propagation, cached locally |

**Uniqueness Guarantee:** Mathematical — (timestamp, worker_id, sequence) tuple is globally unique by construction. No two workers share worker_id; sequence resets per ms per worker; timestamp only moves forward.

### Caching Strategy
| Cache | Location | TTL | Invalidation |
|-------|----------|-----|--------------|
| Worker ID → Endpoint | Client SDK | 5 min | On 404/503, refresh from Route 53 |
| Region Config | Worker (in-memory) | 60 sec | Parameter Store watch / TTL |
| Sequence Range (batch) | Worker (in-memory) | N/A | Consumed on use |
| DynamoDB Worker Registry | N/A | N/A | Strong consistency reads for registration |

**No distributed cache needed** — ID generation is stateless per worker, no shared hot data.

### Asynchronous Processing
| Process | Mechanism | Ordering |
|---------|-----------|----------|
| Worker Heartbeat | Async DynamoDB UpdateItem | N/A (last-write-wins on timestamp) |
| ID Allocation Logs | Batched S3 PutObject (1000 records) | Per-worker timestamp order |
| Metrics Emission | Batched CloudWatch PutMetricData | N/A |
| Config Propagation | EventBridge → Worker SNS/SQS | Event order per config key |

### Failure Scenarios
| Scenario | Detection | Mitigation | Recovery |
|----------|-----------|------------|----------|
| **Worker crash** | Missing heartbeat (30s) | Mark UNHEALTHY, deregister after 5 min | New worker gets new ID (or recycled after quarantine) |
| **Clock skew (NTP step back)** | `timestamp < last_timestamp` | Reject requests, emit metric, alert | Wait for NTP sync, resume |
| **Clock skew (VM pause)** | Large `timestamp - last_timestamp` gap | Detect gap > threshold, alert | No ID loss, sequence resets |
| **Sequence overflow** | `sequence == MAX_SEQUENCE` | Busy-wait for next ms | Auto-recovers at ms boundary |
| **Region outage** | Route 53 health check fails | Failover to healthy regions | Clients auto-redirect via DNS |
| **DynamoDB Global Table partition loss** | AWS event / CloudWatch alarm | Read from other regions (active-active) | AWS restores partition |
| **Worker ID exhaustion** | Registry shows 1024 active | Alert, prevent new registrations | Recycle EXPIRED workers after 24h quarantine |
| **Network partition** | Health check failures | Route 53 fails over | Clients use healthy region |

### Bottleneck Analysis
| Bottleneck | Limit | Mitigation |
|------------|-------|------------|
| **Worker ID space (10 bits = 1024)** | Hard limit | Monitor usage, recycle expired, plan 13-bit extension if needed |
| **Sequence per ms (12 bits = 4096)** | 4M IDs/sec/worker | Batch API, add workers, 13-bit sequence extension |
| **Timestamp granularity (1 ms)** | Burst concentration | Batch API spreads load, client-side local cache |
| **DynamoDB registration latency** | ~5-10 ms | Cache worker metadata locally, async heartbeats |
| **Clock synchronization** | NTP accuracy ~1-10 ms | Use `chrony` with local PTP/NTP, monitor offset |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
- **Add workers:** Register new worker_id (0-1023), deploy ECS tasks, auto-scale based on CPU/latency
- **Add regions:** Deploy worker pool, register in DynamoDB Global Table, update Route 53 records
- **Scale per region:** ECS Fargate auto-scaling (target tracking: CPU 70%, latency p99 < 1ms)
- **No rebalancing needed:** Each worker owns its ID space independently

### Load Balancing
- **Route 53 Latency-Based Routing:** Clients hit nearest healthy region
- **ALB Least Outstanding Requests:** Distributes within region
- **Global Accelerator:** Anycast IPs, connection-level failover (< 30s)
- **Client SDK:** Caches endpoint, retries with exponential backoff + jitter

### Fault Tolerance
| Layer | Mechanism |
|-------|-----------|
| **Worker** | Stateless, crash-only, heartbeat-based health |
| **Region** | Active-active, Route 53 failover, Global Accelerator |
| **Registry** | DynamoDB Global Table (multi-region, multi-AZ) |
| **Config** | Parameter Store (multi-AZ), cached locally |
| **Network** | VPC endpoints for DynamoDB/S3, no internet dependency |

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 30 seconds | Route 53 failover + Global Accelerator |
| **RPO (Recovery Point Objective)** | 0 (no data loss) | IDs generated in-memory, no persistence needed |
| **Worker Failure** | < 5 seconds | ECS task replacement + ALB deregistration |
| **Region Failure** | < 30 seconds | DNS failover (TTL 60s) + client retry |
| **Data Durability** | 11 nines | DynamoDB Global Table (3 regions × 3 AZs) |

**Region Drain Procedure (for maintenance):**
1. Coordination service marks region `DRAINING` in Parameter Store
2. Route 53 health check fails → traffic shifts to other regions
3. Workers finish in-flight requests, stop accepting new (drain timeout 60s)
4. Workers deregister from DynamoDB
4. Region marked `OFFLINE`, safe for deployment

### Performance Optimization
- **Local sequence cache (batch API):** Client requests 1000 IDs, worker returns contiguous range, client serves locally
- **Lock-free sequence:** Atomic integer with bitmask, single-threaded per worker
- **Connection pooling:** SDK reuses gRPC/HTTP connections, ALB slow start for new tasks
- **JVM/Go runtime tuning:** G1GC/ZGC for Java, GOMAXPROCS for Go, avoid GC pauses > 1ms
- **CPU pinning:** Fargate tasks on dedicated cores for consistent latency

---

## 9. Security & Data Protection

### Authentication
- **Service-to-service:** mTLS with SPIFFE/SPIRE (or AWS IAM roles for service accounts)
- **API Gateway:** JWT authorizer (Cognito) + API keys for external consumers
- **Worker registration:** IAM role with `id-generator:RegisterWorker` permission

### Authorization
| Resource | Policy |
|----------|--------|
| `POST /v1/ids` | `id-generator:GenerateId` on tenant/resource |
| `POST /v1/ids/batch` | `id-generator:GenerateId` + `id-generator:BatchGenerate` |
| `POST /v1/workers` | `id-generator:RegisterWorker` (admin only) |
| `GET /v1/workers` | `id-generator:ListWorkers` (read-only) |

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.3 (ALB, API Gateway, DynamoDB, S3) |
| **At Rest (DynamoDB)** | AWS KMS managed keys (SSE-KMS) |
| **At Rest (S3)** | SSE-S3 (AES-256) |
| **At Rest (Parameter Store)** | AWS KMS (SecureString) |

### PII / Sensitive Data
- **No PII in IDs** — IDs are opaque integers, no embedded user data
- **Tenant isolation** — Optional `tenant_id` prefix in ID (high bits), separate rate limits
- **Audit logs** — Sampled (0.1%), no request payload, only ID metadata

### Abuse Prevention
- **Per-worker rate limit:** 100K IDs/sec (configurable via Parameter Store)
- **Per-tenant quota:** Configurable daily/monthly limits
- **API Gateway usage plans:** Throttle at edge
- **Worker registration approval:** Manual or automated with quotas

### Audit Logging
| Event | Logged |
|-------|--------|
| Worker registration/deregistration | Yes (CloudTrail + DynamoDB Stream) |
| ID generation (sampled 0.1%) | Yes (S3 + Athena) |
| Config changes | Yes (Parameter Store + CloudTrail) |
| Clock skew events | Yes (CloudWatch metric + alert) |
| Auth failures | Yes (API Gateway + CloudWatch) |

---

## 10. Observability & Operations

### Metrics
| Metric | Type | Dimensions | Alert Threshold |
|--------|------|------------|-----------------|
| `ids_generated_total` | Counter | region, worker_id, tenant | N/A |
| `id_generation_latency_ms` | Histogram | region, worker_id | p99 > 1ms |
| `sequence_overflow_total` | Counter | region, worker_id | > 10/min |
| `clock_skew_detected_total` | Counter | region, worker_id, skew_ms | > 0 |
| `worker_heartbeat_age_seconds` | Gauge | region, worker_id | > 30s |
| `active_workers` | Gauge | region | < expected * 0.8 |
| `worker_id_utilization` | Gauge | global | > 90% |
| `batch_request_size` | Histogram | region | N/A |
| `error_rate` | Counter | region, error_code | > 1% |

### Logging
- **Format:** Structured JSON (CloudWatch Logs)
- **Fields:** `timestamp`, `level`, `worker_id`, `region`, `trace_id`, `span_id`, `message`, `attributes`
- **Correlation:** X-Ray trace ID propagated through SDK → API Gateway → Worker
- **Sampling:** 100% for errors, 10% for success (low volume)

### Distributed Tracing
- **X-Ray:** Enabled on API Gateway, ALB, ECS tasks
- **Annotations:** `worker_id`, `region`, `tenant_id`, `batch_size`
- **Sampling:** 100% (ID generation is low volume, high value)

### Alerting
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `ClockSkewDetected` | `clock_skew_detected_total > 0` | Critical | Check NTP, VM pause, leap second |
| `SequenceOverflowHigh` | `sequence_overflow_total > 10/min` | Warning | Add workers, check burst pattern |
| `WorkerUnhealthy` | `worker_heartbeat_age_seconds > 30` | Warning | Check ECS task health, replace |
| `WorkerIDExhaustion` | `worker_id_utilization > 90%` | Warning | Recycle expired, plan expansion |
| `RegionUnhealthy` | Route 53 health check failing | Critical | Failover, investigate region |
| `HighLatency` | `id_generation_latency_ms p99 > 1ms` | Warning | Check CPU, GC, network |

### Operational Recovery
| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **Clock skew storm** | Check CloudWatch `clock_skew_detected`, NTP status | Wait for NTP sync, restart affected workers |
| **Sequence overflow cascade** | Check `sequence_overflow_total`, burst traffic | Scale workers, enable batch API, check client retry storms |
| **Region isolation** | Route 53 health checks, Global Accelerator | Confirm failover, investigate AZ/network |
| **Worker ID leak** | `active_workers` > expected, `worker_id_utilization` high | Audit registrations, force-expire stale workers |
| **DynamoDB throttle** | `ConsumedWriteCapacityUnits` near limit | On-demand mode, check hot partition (worker_id) |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions
| Decision | Rationale | Alternative Considered |
|----------|-----------|------------------------|
| **Snowflake (64-bit) over UUID** | Compact, time-ordered, 10x smaller than UUID, better for DB indexing | UUID v4 (random) — no ordering, 128-bit, higher collision risk at scale |
| **Custom epoch (2024) over Twitter epoch (2010)** | 69 years vs ~40 years remaining lifespan | Twitter epoch — standard but wastes 14 years of timestamp bits |
| **10-bit worker ID (1024) over 12-bit (4096)** | Leaves 12 bits for sequence (4096/ms) — better throughput | 12-bit worker ID — only 10 bits sequence (1024/ms), limits burst |
| **DynamoDB Global Table for registry** | Active-active, strong consistency, serverless, 1024 items trivial | etcd/Consul — operational overhead, not needed for tiny dataset |
| **ECS Fargate over EC2/ECS-EC2** | Serverless, per-task IAM, fast scaling, no patching | EC2 Auto Scaling — more control but operational burden |
| **Client SDK with local batch cache** | Reduces RPC overhead 1000x for batch consumers | Direct RPC per ID — 100K QPS = 100K RPC/sec, unnecessary load |
| **Reject on clock skew (not wait indefinitely)** | Prevents duplicate IDs, fails fast | Wait indefinitely — risks hanging callers, cascading timeouts |
| **Sampled audit logs (0.1%)** | 100K IDs/sec = 8.6B/day, full logging = 430 GB/day | Full logging — cost prohibitive, sampling sufficient for audit |

### Alternatives Considered & Rejected
| Alternative | Why Rejected |
|-------------|--------------|
| **Centralized ID service (single writer)** | Single point of failure, latency bottleneck, doesn't scale |
| **Database auto-increment / sequences** | Single writer bottleneck, not multi-region, hard to scale |
| **Ticket server (range allocation)** | Adds coordination hop, ticket server becomes bottleneck |
| **UUID v1 (time-based)** | 128-bit, MAC address privacy concerns, not sortable as integer |
| **ULID / KSUID** | 128-bit, lexicographic sort only, larger than needed |
| **Redis-based sequence** | Adds dependency, single-threaded Redis limits throughput |
| **ZooKeeper/etcd for worker coordination** | Operational complexity for 1024 static assignments |

### Bottlenecks & Limitations
1. **Worker ID space (1024)** — Hard limit; mitigation: 24-hour quarantine before reuse, monitor utilization
2. **Sequence per ms (4096)** — Limits single-worker burst; mitigation: batch API, add workers
3. **Clock dependency** — NTP/chrony required; mitigation: monitor offset, alert on skew > 10ms
4. **Timestamp granularity (1ms)** — Limits ordering precision; acceptable for most use cases
5. **No cryptographic randomness** — IDs predictable; not suitable for security tokens (use UUID v4)

### Future Improvements
| Improvement | Effort | Impact |
|-------------|--------|--------|
| **13-bit worker ID + 11-bit sequence** | Medium | 8192 workers, 2048 seq/ms — doubles both dimensions |
| **Hybrid logical clocks (HLC)** | High | Better ordering under clock skew, causal consistency |
| **gRPC streaming for batch** | Low | Persistent connection, lower latency for high-volume consumers |
| **Client-side ID pre-generation** | Medium | Zero-RPC ID generation for known workloads |
| **Multi-cloud (GCP/Azure) support** | High | Disaster recovery beyond AWS regions |
| **ID recycling for ephemeral entities** | Medium | Reuse IDs for short-lived objects (sessions, temp files) |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Snowflake 64-bit layout** — Timestamp (41b) + Worker (10b) + Sequence (12b) for compact, time-ordered, collision-free IDs
2. **Decentralized generation** — Each worker generates independently, no coordination on hot path
3. **DynamoDB Global Table for worker registry** — Active-active, strong consistency for registration, trivial scale
4. **Clock skew rejection** — Fail fast on backward clock, never risk duplicates
5. **Client SDK with batch API** — 1000x RPC reduction for high-volume consumers

### Biggest Technical Challenges
1. **Clock skew handling** — The only correctness risk; requires robust NTP, monitoring, and clear fail-fast semantics
2. **Worker ID lifecycle** — Assignment, health, quarantine, and recycling without collisions
3. **Multi-region active-active** — Route 53 failover, Global Accelerator, DynamoDB Global Table consistency
4. **Burst absorption** — Sequence overflow at 4096/ms/worker; batch API and horizontal scaling essential
5. **Observability at scale** — 100K IDs/sec requires sampled logging, aggregated metrics, efficient tracing

### Key Trade-offs
| Chose | Sacrificed |
|-------|------------|
| Time-ordered, compact 64-bit IDs | Cryptographic unpredictability (not a requirement) |
| Decentralized generation (no coordination) | Centralized visibility into all IDs (sampled audit log instead) |
| Fail-fast on clock skew | Availability during clock issues (correctness > availability) |
| 10-bit worker ID (1024 max) | Unlimited workers (sufficient with quarantine recycling) |
| Active-active multi-region | Strong consistency across regions (eventual for registry, acceptable) |

### Potential Follow-up Questions
1. **How would you handle a leap second?**
   - Leap second smearing (Google/AWS approach) or pause ID generation for 1 second
2. **What if you need 10M IDs/sec?**
   - 13-bit worker ID (8192 workers), 11-bit sequence (2048/ms), or multiple ID namespaces
3. **How do you prevent ID prediction attacks?**
   - Not a requirement for internal IDs; for external use, add random padding or use UUID v4
4. **What happens during a network partition between regions?**
   - Each region continues generating (disjoint worker IDs), DynamoDB Global Table resolves on heal
5. **How would you implement ID recycling for temporary objects?**
   - Separate namespace with TTL, return to pool after expiry + quarantine period
6. **Can you support custom epochs per tenant?**
   - Yes, high bits of worker_id or separate epoch offset in Parameter Store
7. **How do you test clock skew handling?**
   - Chaos engineering: `ntpdate -b` backward, VM pause simulation, leap second injection