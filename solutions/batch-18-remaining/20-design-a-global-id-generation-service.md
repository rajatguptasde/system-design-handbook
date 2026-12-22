# System Design: Global ID Generation Service

## 1. Problem Understanding

### Problem Statement
Design a globally distributed, high-throughput unique ID generation service that produces 64-bit integer IDs that are:
- **Globally unique** across all data centers and nodes
- **Roughly time-ordered** (monotonically increasing with time) for efficient database indexing and pagination
- **Compact** (64-bit) for storage efficiency and network transmission
- **Highly available** with no single point of failure
- **Low latency** (sub-millisecond generation)

### Clarifying Questions & Answers
| Question | Answer |
|----------|--------|
| What is the required throughput? | 100,000+ IDs/second per region, 1M+ globally |
| What is the ID format requirement? | 64-bit unsigned integer (fits in signed 64-bit for languages without unsigned) |
| Must IDs be strictly monotonic? | Roughly time-ordered is sufficient; strict monotonicity per node, not globally |
| What is the expected lifetime? | 10+ years without epoch rollover |
| How many data centers / nodes? | Up to 32 data centers, 1024 nodes per DC (32,768 total) |
| Is clock synchronization guaranteed? | NTP with bounded drift (±10ms typical, ±100ms worst case) |
| Do we need to decode IDs? | Yes, for debugging, analytics, and partitioning |
| What are the failure modes? | Clock drift backward, node ID exhaustion, network partitions |

### Scope & Assumptions
**In Scope:**
- Core ID generation (single, batch)
- Node ID allocation and management
- Clock drift detection and mitigation
- ID decoding/validation API
- Multi-region deployment with local generation

**Out of Scope:**
- UUID v1/v4/v7 generation (different use case)
- Centralized ticket server (single point of failure)
- Database auto-increment (doesn't scale)
- Application-level business logic (tenant IDs, sharding keys)

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Application Services** | Microservices needing unique IDs for entities (orders, users, events) |
| **Data Pipeline** | Batch jobs generating IDs for bulk inserts |
| **DevOps / SRE** | Monitoring ID generation health, capacity, drift |
| **Client SDKs** | Language-specific libraries (Go, Java, Python, Node.js) |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | Generate a single globally unique 64-bit ID | P0 |
| FR-2 | Generate a batch of N unique IDs atomically | P0 |
| FR-3 | Decode an ID into timestamp, datacenter, node, sequence | P1 |
| FR-4 | Validate an ID format and extract metadata | P1 |
| FR-5 | Allocate/renew node IDs at startup | P0 |
| FR-6 | Detect and handle clock drift (backward) | P0 |
| FR-7 | Report generation metrics (rate, latency, errors) | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR-1 | **Availability** | 99.999% (five nines) |
| NFR-2 | **Latency (p99)** | < 1 ms local, < 5 ms cross-region |
| NFR-3 | **Throughput** | 1M IDs/sec globally, 100K/sec per node |
| NFR-4 | **Uniqueness guarantee** | Zero collisions for 10+ years |
| NFR-5 | **Clock drift tolerance** | Handle up to 100ms backward drift |
| NFR-6 | **Horizontal scalability** | Add nodes without coordination |
| NFR-7 | **Durability** | No ID loss on node restart |
| NFR-8 | **Observability** | Metrics, tracing, alerting on drift |

### Out of Scope
- Cryptographically secure random IDs
- Human-readable IDs (Base62 encoding is a client concern)
- Multi-tenant ID namespaces (handled by application prefix)
- Audit logging of every ID generated (too high volume)

---

## 3. Capacity Estimation

### Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Peak QPS (global) | 1,000,000 IDs/sec | 100 services × 10K QPS each |
| Peak QPS (per node) | 100,000 IDs/sec | 1M / 10 nodes per service |
| Batch request ratio | 20% of requests | Bulk inserts, data pipelines |
| Average batch size | 100 IDs | Typical bulk insert chunk |
| Effective ID rate | 1.2M IDs/sec | Including batch expansion |

### Storage Estimation
| Component | Calculation | Result |
|-----------|-------------|--------|
| Node registry (DynamoDB) | 32,768 nodes × 500 bytes | ~16 MB |
| Allocation history | 1M allocations/day × 200 bytes | ~200 MB/day |
| Metrics (CloudWatch) | 10 metrics × 1M data points/day | ~1 GB/month |
| **Total (1 year)** | | **~100 GB** |

### Bandwidth Estimation
| Direction | Calculation | Result |
|-----------|-------------|--------|
| Ingress (generate requests) | 1M req/sec × 200 bytes | 200 MB/sec |
| Egress (ID responses) | 1.2M IDs/sec × 16 bytes | 19 MB/sec |
| Control plane (node registration) | 32K nodes × 1 KB/day | 32 MB/day |

### Key Observations
1. **Compute-bound, not I/O-bound**: ID generation is pure CPU (bit manipulation), no disk I/O in hot path
2. **Memory-only hot path**: Node state (timestamp, sequence) fits in L1 cache
3. **Control plane is rare**: Node registration happens once at startup (~32K events total)
4. **Clock drift is the main risk**: Not throughput — NTP drift can cause collisions if unhandled

---

## 4. API Design

### REST Endpoints (via API Gateway)

#### Generate Single ID
```http
POST /v1/ids/generate
Content-Type: application/json
Authorization: Bearer <token>

{
  "namespace": "orders",        // optional, for metrics grouping
  "count": 1                    // default 1, max 10000
}
```

**Response (200 OK):**
```json
{
  "ids": ["1748392012345678901"],
  "metadata": {
    "timestamp_ms": 1704067200123,
    "datacenter_id": 3,
    "node_id": 42,
    "sequence": 15
  }
}
```

#### Generate Batch IDs
```http
POST /v1/ids/generate
Content-Type: application/json
Authorization: Bearer <token>

{
  "namespace": "events",
  "count": 5000
}
```

**Response (200 OK):**
```json
{
  "ids: ["1748392012345678901", "1748392012345678902", ...],
  "metadata": {
    "start_timestamp_ms": 1704067200123,
    "end_timestamp_ms": 1704067200123,
    "datacenter_id": 3,
    "node_id": 42,
    "start_sequence": 15,
    "count": 5000
  }
}
```

#### Decode ID
```http
GET /v1/ids/decode/1748392012345678901
Authorization: Bearer <token>
```

**Response (200 OK):**
```json
{
  "id": "1748392012345678901",
  "decoded": {
    "timestamp_ms": 1704067200123,
    "datetime_utc": "2024-01-01T00:00:00.123Z",
    "datacenter_id": 3,
    "node_id": 42,
    "sequence": 15,
    "epoch_used": "2024-01-01T00:00:00Z"
  }
}
```

#### Validate ID
```http
POST /v1/ids/validate
Content-Type: application/json
Authorization: Bearer <token>

{
  "ids": ["1748392012345678901", "invalid-id"]
}
```

**Response (200 OK):**
```json
{
  "results": [
    {"id": "1748392012345678901", "valid": true, "reason": null},
    {"id": "invalid-id", "valid": false, "reason": "not_a_64bit_integer"}
  ]
}
```

#### Node Registration (Internal)
```http
POST /v1/nodes/register
Content-Type: application/json

{
  "datacenter": "us-east-1",
  "hostname": "id-gen-042",
  "pid": 12345,
  "version": "2.1.0"
}
```

**Response (200 OK):**
```json
{
  "node_id": 42,
  "datacenter_id": 3,
  "epoch_ms": 1704067200000,
  "max_sequence": 4095,
  "ttl_seconds": 3600
}
```

### gRPC Service Definition (for internal low-latency)
```protobuf
service IdGenerator {
  rpc Generate(GenerateRequest) returns (GenerateResponse);
  rpc GenerateBatch(BatchRequest) returns (BatchResponse);
  rpc Decode(DecodeRequest) returns (DecodeResponse);
  rpc Validate(ValidateRequest) returns (ValidateResponse);
  rpc RegisterNode(RegisterRequest) returns (RegisterResponse);
  rpc Heartbeat(HeartbeatRequest) returns (HeartbeatResponse);
}

message GenerateRequest {
  string namespace = 1;
  int32 count = 2;  // 1-10000
}

message GenerateResponse {
  repeated uint64 ids = 1;
  IdMetadata metadata = 2;
}

message IdMetadata {
  int64 timestamp_ms = 1;
  int32 datacenter_id = 2;
  int32 node_id = 3;
  int32 sequence = 4;
}
```

### Authentication & Authorization
- **Service-to-service**: mTLS with SPIFFE identities (AWS IAM roles for service accounts)
- **API Gateway**: JWT validation (issued by auth service), scope `ids:generate`
- **Rate limiting**: 100K req/sec per client (token bucket, enforced at API Gateway)

### Idempotency
- **Generate**: Not idempotent by design (each call produces new IDs)
- **Batch**: Client provides `idempotency_key` (UUID) for exactly-once batch generation
- **Decode/Validate**: Read-only, naturally idempotent

### Error Codes
| Code | HTTP | gRPC | Description |
|------|------|------|-------------|
| `CLOCK_DRIFT_BACKWARD` | 503 | UNAVAILABLE | Local clock moved backward; waiting for catch-up |
| `SEQUENCE_EXHAUSTED` | 503 | RESOURCE_EXHAUSTED | >4096 IDs requested in 1ms; retry with backoff |
| `NODE_NOT_REGISTERED` | 401 | UNAUTHENTICATED | Node ID not allocated or expired |
| `INVALID_ID_FORMAT` | 400 | INVALID_ARGUMENT | ID not a valid 64-bit unsigned integer |
| `BATCH_TOO_LARGE` | 400 | INVALID_ARGUMENT | Count > 10,000 |
| `RATE_LIMITED` | 429 | RESOURCE_EXHAUSTED | Client exceeded quota |

---

## 5. Data Model & Database Design

### Core Entities

#### Node Registration (DynamoDB)
```json
{
  "PK": "NODE#us-east-1#42",
  "SK": "METADATA",
  "datacenter": "us-east-1",
  "datacenter_id": 3,
  "node_id": 42,
  "hostname": "id-gen-042",
  "pid": 12345,
  "version": "2.1.0",
  "registered_at": 1704067200,
  "last_heartbeat": 1704067500,
  "ttl": 1704070800,
  "status": "ACTIVE"
}
```

#### Allocation Log (DynamoDB - for audit/debugging)
```json
{
  "PK": "ALLOC#us-east-1#42",
  "SK": "1704067200123#15",
  "timestamp_ms": 1704067200123,
  "datacenter_id": 3,
  "node_id": 42,
  "start_sequence": 15,
  "count": 100,
  "namespace": "orders",
  "request_id": "req-abc123"
}
```

#### Epoch Configuration (Parameter Store / DynamoDB)
```json
{
  "PK": "CONFIG#EPOCH",
  "SK": "CURRENT",
  "epoch_ms": 1704067200000,
  "epoch_name": "2024-01-01",
  "bits_timestamp": 41,
  "bits_datacenter": 5,
  "bits_node": 10,
  "bits_sequence": 12,
  "max_datacenters": 32,
  "max_nodes_per_dc": 1024,
  "max_sequence": 4095,
  "valid_until_year": 2093
}
```

### Database Selection Rationale

| Data | Store | Justification |
|------|-------|---------------|
| Node registry | **DynamoDB** | Single-digit ms latency, auto-scaling, TTL for heartbeat expiry, strong consistency for registration |
| Allocation log | **DynamoDB** | Append-only, time-series access pattern, TTL for 90-day retention |
| Epoch config | **Parameter Store** | Infrequent reads, versioned, secure, no DB connection needed |
| Metrics | **CloudWatch** | Native integration, alarms, dashboards, no separate infra |
| Distributed lock (node allocation) | **DynamoDB** | Conditional writes for atomic allocation, no separate ZooKeeper/etcd |

### Partitioning Strategy
- **Node registry**: Partition by `datacenter#node_id` (PK) — uniform, no hot partitions
- **Allocation log**: Partition by `datacenter#node_id` (PK), sort by timestamp (SK) — time-range queries for debugging
- **No cross-partition queries** — all access is single-item or single-partition

### Indexing Strategy
| Table | GSI | Purpose |
|-------|-----|---------|
| NodeRegistry | `StatusIndex` (status, last_heartbeat) | Find stale/expired nodes for cleanup |
| AllocationLog | `NamespaceIndex` (namespace, timestamp_ms) | Audit IDs by business namespace |

### Data Lifecycle
| Data | Retention | Disposal |
|------|-----------|----------|
| Node registration | TTL = 1 hour after last heartbeat | Auto-expired by DynamoDB |
| Allocation log | 90 days | TTL attribute, auto-expired |
| Epoch config | Permanent | Manual update only |
| Metrics | 15 months (CloudWatch default) | Auto-expired |

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph Client["Client Applications"]
        SDK1[SDK: Go]
        SDK2[SDK: Java]
        SDK3[SDK: Python]
        SDK4[SDK: Node.js]
    end

    subgraph Edge["Edge Layer"]
        LB[Load Balancer]
        GW[API Gateway]
        Auth[Auth / Rate Limit]
    end

    subgraph ControlPlane["Control Plane"]
        RegSvc[Node Registry Service]
        AllocSvc[Node Allocator]
        ConfigSvc[Config Service]
    end

    subgraph DataPlane["Data Plane (Per Region)"]
        Gen1[ID Generator Node 1]
        Gen2[ID Generator Node 2]
        GenN[ID Generator Node N]
        Cache[(Local Cache: Node Config)]
    end

    subgraph Storage["Storage Layer"]
        DynamoDB[(DynamoDB: Node Registry + Alloc Log)]
        ParamStore[(Parameter Store: Epoch Config)]
        CloudWatch[(CloudWatch: Metrics)]
    end

    subgraph Observability["Observability"]
        XRay[X-Ray Tracing]
        Alerts[CloudWatch Alarms]
        Dash[Grafana Dashboards]
    end

    Client --> LB
    LB --> GW
    GW --> Auth
    Auth --> Gen1
    Auth --> Gen2
    Auth --> GenN
    
    Gen1 --> Cache
    Gen2 --> Cache
    GenN --> Cache
    
    Cache --> DynamoDB
    RegSvc --> DynamoDB
    AllocSvc --> DynamoDB
    ConfigSvc --> ParamStore
    
    Gen1 --> CloudWatch
    Gen2 --> CloudWatch
    GenN --> CloudWatch
    Gen1 --> XRay
    Gen2 --> XRay
    GenN --> XRay
    
    CloudWatch --> Alerts
    CloudWatch --> Dash
    XRay --> Dash
```

### AWS-Specific Architecture Diagram

```mermaid
graph TB
    subgraph Client["Clients"]
        SDK[Client SDKs<br/>(Go, Java, Python, Node)]
    end

    subgraph Global["Global (Route 53 + CloudFront)"]
        Route53[Route 53<br/>Latency-based Routing]
        CloudFront[CloudFront<br/>Edge Cache for Config]
    end

    subgraph Region["Region: us-east-1 (Primary)"]
        subgraph EdgeLayer["Edge Layer"]
            ALB[ALB<br/>TLS Termination]
            APIGW[API Gateway<br/>REST + gRPC<br/>JWT Auth, Rate Limit]
            WAF[WAF<br/>DDoS Protection]
        end

        subgraph ControlPlane["Control Plane (ECS Fargate)"]
            RegSvc[Node Registry Service<br/>ECS Service]
            AllocSvc[Node Allocator<br/>Lambda + Step Functions]
            ConfigSvc[Config Service<br/>Lambda]
        end

        subgraph DataPlane["Data Plane (ECS Fargate / Lambda)"]
            GenSvc[ID Generator Service<br/>ECS Service (DAEMON)<br/>or Lambda (on-demand)]
            LocalCache[(In-Memory Cache<br/>Node Config + Epoch)]
        end

        subgraph Storage["Storage"]
            DDB[(DynamoDB<br/>NodeRegistry + AllocLog<br/>Global Tables: Multi-Region)]
            ParamStore[(Parameter Store<br/>Epoch Config)]
            S3[(S3<br/>Allocation Log Archive)]
        end

        subgraph Observability["Observability"]
            CW[CloudWatch<br/>Metrics + Logs + Alarms]
            XRay[AWS X-Ray<br/>Distributed Tracing]
            EventBridge[EventBridge<br/>Drift Alerts, Node Events]
            SNS[SNS<br/>PagerDuty / Slack]
        end
    end

    subgraph Region2["Region: eu-west-1 (Replica)"]
        ALB2[ALB]
        APIGW2[API Gateway]
        GenSvc2[ID Generator Service]
        DDB2[(DynamoDB Global Table Replica)]
    end

    SDK --> Route53
    Route53 --> CloudFront
    CloudFront --> ALB
    ALB --> WAF
    WAF --> APIGW
    APIGW --> GenSvc
    APIGW --> RegSvc
    APIGW --> AllocSvc
    
    GenSvc --> LocalCache
    LocalCache --> DDB
    LocalCache --> ParamStore
    
    RegSvc --> DDB
    AllocSvc --> DDB
    AllocSvc --> EventBridge
    ConfigSvc --> ParamStore
    
    GenSvc --> CW
    GenSvc --> XRay
    RegSvc --> CW
    AllocSvc --> CW
    
    CW --> EventBridge
    EventBridge --> SNS
    SNS --> PagerDuty[PagerDuty]
    SNS --> Slack[Slack]
    
    DDB -.->|Global Table<br/>Replication| DDB2
    Route53 -.->|Health Check| ALB2
```

### Component Responsibilities

| Component | Responsibility | Technology |
|---------|----------------|------------|
| **Client SDK** | Local ID generation (preferred), fallback to HTTP/gRPC, retry/backoff, metrics | Go, Java, Python, Node.js |
| **Route 53** | Latency-based routing to nearest healthy region | AWS Route 53 |
| **CloudFront** | Cache epoch config, node allocation at edge | AWS CloudFront |
| **ALB** | TLS termination, health checks, target group routing | AWS ALB |
| **API Gateway** | REST/gRPC proxy, JWT auth, rate limiting, request validation | AWS API Gateway |
| **WAF** | DDoS protection, IP blocking | AWS WAF |
| **ID Generator Service** | Core ID generation (timestamp + node + sequence), clock drift handling | ECS Fargate (DAEMON) or Lambda |
| **Node Registry Service** | Node registration, heartbeat, health status, cleanup | ECS Fargate |
| **Node Allocator** | Atomic node ID assignment via DynamoDB conditional write | Lambda + Step Functions |
| **Config Service** | Epoch config distribution, versioning | Lambda |
| **DynamoDB** | Node registry, allocation log, global table for multi-region | DynamoDB Global Tables |
| **Parameter Store** | Epoch configuration (secure, versioned) | AWS Systems Manager |
| **CloudWatch** | Metrics, logs, alarms | CloudWatch |
| **X-Ray** | Distributed tracing | AWS X-Ray |
| **EventBridge** | Event bus for drift alerts, node lifecycle | EventBridge |
| **SNS** | Alert notification fan-out | SNS |

### Communication Patterns

| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| Client → ID Gen | Sync (RPC) | gRPC / HTTP/2 | < 1 ms (local) |
| Client → ID Gen (fallback) | Sync (HTTP) | REST/JSON | < 5 ms |
| ID Gen → DynamoDB (config) | Async (cache refresh) | AWS SDK | Background (TTL-based) |
| Node → Registry | Sync (heartbeat) | gRPC | 10 sec interval |
| Allocator → DynamoDB | Sync (conditional write) | AWS SDK | < 10 ms |
| Metrics → CloudWatch | Async (batched) | EMF / StatsD | Non-blocking |
| Traces → X-Ray | Async (batched) | UDP daemon | Non-blocking |
| Alerts → EventBridge | Async (event) | EventBridge | < 1 sec |

### Request / Data Flow

#### Happy Path: Generate ID (Local SDK - Preferred)
```
1. Client SDK starts, fetches node config from Parameter Store (cached)
2. Client calls Generate() → SDK generates ID locally:
   - Read local clock (monotonic)
   - Check sequence overflow
   - Compose: (timestamp << 22) | (datacenter_id << 17) | (node_id << 12) | sequence
   - Increment sequence atomically (CAS loop)
3. Return ID to caller (sub-microsecond)
4. Async: Batch metrics to CloudWatch
```

#### Fallback Path: Generate ID (Remote Service)
```
1. Client SDK calls POST /v1/ids/generate via API Gateway
2. API Gateway validates JWT, checks rate limit
3. Request routed to ID Generator Service (ECS Fargate)
4. Service reads node config from in-memory cache (refreshed from DynamoDB/ParamStore)
5. Service generates ID (same algorithm as SDK)
6. Service writes allocation log to DynamoDB (async, fire-and-forget)
7. Response returned with ID + metadata
8. Metrics emitted to CloudWatch, trace to X-Ray
```

#### Node Registration Flow
```
1. ID Generator container starts (ECS task)
2. Calls Node Allocator (Lambda via API Gateway)
3. Allocator: 
   - Scan DynamoDB for free node_id in datacenter
   - Conditional write: PUT if attribute_not_exists(PK)
   - On conflict: retry with next node_id
4. Returns assigned node_id, datacenter_id, epoch
5. Generator registers with Node Registry Service (heartbeat)
6. Generator begins serving requests
```

### Technology Choices Justification

| Choice | Alternative | Why Chosen |
|--------|-------------|------------|
| **Snowflake-style 64-bit** | UUID v7, ULID, KSUID | 64-bit fits requirement, time-ordered, compact, proven at Twitter/Discord/Snowflake |
| **Local SDK generation** | Remote-only service | Eliminates network latency, 1000x throughput, no SPOF |
| **DynamoDB Global Tables** | Cassandra, CockroachDB, Aurora Global | Managed, multi-region active-active, single-digit ms, TTL support |
| **ECS Fargate (DAEMON)** | EC2, Lambda, EKS | No node management, per-host placement (1 task/host), fast startup |
| **Parameter Store** | DynamoDB, S3, ConfigMap | Secure, versioned, no VPC needed, free tier |
| **CloudWatch + X-Ray** | Prometheus/Grafana, Jaeger | Native AWS, zero ops, integrated alarms |
| **EventBridge** | SNS, Kafka, Kinesis | Serverless, schema registry, replay, 100+ targets |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: ID Generation Algorithm

```go
// Snowflake-style 64-bit ID composition
// Bit layout (MSB → LSB):
// | 1 bit sign (always 0) | 41 bits timestamp | 5 bits datacenter | 10 bits node | 12 bits sequence |
// Total: 1 + 41 + 5 + 10 + 12 = 69 bits → fits in signed 64-bit (max 2^63-1)

const (
    EpochMs           = 1704067200000 // 2024-01-01T00:00:00Z
    TimestampBits     = 41
    DatacenterBits    = 5
    NodeBits          = 10
    SequenceBits      = 12
    
    MaxDatacenterID   = (1 << DatacenterBits) - 1  // 31
    MaxNodeID         = (1 << NodeBits) - 1        // 1023
    MaxSequence       = (1 << SequenceBits) - 1    // 4095
    
    TimestampShift    = DatacenterBits + NodeBits + SequenceBits  // 27
    DatacenterShift   = NodeBits + SequenceBits                   // 22
    NodeShift         = SequenceBits                              // 12
)

type Generator struct {
    datacenterID int64
    nodeID       int64
    lastTimestamp int64
    sequence     int64
    mu           sync.Mutex
}

func (g *Generator) NextID() (uint64, error) {
    g.mu.Lock()
    defer g.mu.Unlock()
    
    now := time.Now().UnixMilli()
    
    // Clock drift backward detection
    if now < g.lastTimestamp {
        drift := g.lastTimestamp - now
        if drift > MaxDriftToleranceMs { // 100ms
            return 0, ErrClockDriftBackward
        }
        // Spin wait for clock to catch up
        time.Sleep(time.Duration(drift) * time.Millisecond)
        now = time.Now().UnixMilli()
    }
    
    // Same millisecond: increment sequence
    if now == g.lastTimestamp {
        g.sequence = (g.sequence + 1) & MaxSequence
        if g.sequence == 0 {
            // Sequence exhausted, wait for next ms
            for now <= g.lastTimestamp {
                time.Sleep(time.Microsecond)
                now = time.Now().UnixMilli()
            }
        }
    } else {
        // New millisecond: reset sequence
        g.sequence = 0
    }
    
    g.lastTimestamp = now
    
    // Compose ID
    id := uint64(now-EpochMs) << TimestampShift
    id |= uint64(g.datacenterID) << DatacenterShift
    id |= uint64(g.nodeID) << NodeShift
    id |= uint64(g.sequence)
    
    return id, nil
}
```

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Multiple goroutines calling NextID()** | Mutex protects `lastTimestamp` and `sequence`; lock held < 1µs |
| **Batch generation (N IDs)** | Single lock acquisition, loop N times, return slice |
| **Multiple processes on same host** | Each gets unique `node_id` via allocator; no shared memory |
| **Container restart** | New `node_id` allocated; old IDs remain valid (timestamp ensures uniqueness) |

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **ID Generation (local)** | **Strong per-node** | Single-threaded sequence per node; mutex serializes |
| **ID Generation (remote)** | **Strong per-node** | Service is single-threaded per container (DAEMON) |
| **Node Allocation** | **Strong (linearizable)** | DynamoDB conditional write: `attribute_not_exists(PK)` |
| **Node Registry Read** | **Eventual (1s)** | Heartbeat TTL; stale reads acceptable for monitoring |
| **Config (Epoch) Read** | **Eventual (TTL)** | Parameter Store cache; changes are rare (years) |

**Why not stronger?** ID generation must be lock-free in hot path. Node allocation happens once at startup — linearizable is fine there.

### Caching Strategy

| Cache | Location | TTL | Invalidation |
|-------|----------|-----|--------------|
| **Node Config (datacenter_id, node_id, epoch)** | In-process (SDK & Service) | 1 hour | On startup + periodic refresh |
| **Epoch Config** | Parameter Store client cache | 24 hours | Version check on refresh |
| **Node Registry (for allocator)** | DynamoDB DAX (optional) | N/A | Strong read for allocation |

**No distributed cache (Redis/ElastiCache) in hot path** — adds latency, complexity, failure mode. Local in-memory is sufficient because config changes are extremely rare.

### Asynchronous Processing

| Async Task | Queue | Consumer | Retry | DLQ |
|------------|-------|----------|-------|-----|
| Allocation log write | Direct (fire-and-forget) | DynamoDB | 3× exponential backoff | CloudWatch Logs |
| Metrics emission | Buffered (EMF) | CloudWatch | Automatic | N/A |
| Trace emission | Buffered (UDP) | X-Ray Daemon | Automatic | N/A |
| Node expiry cleanup | EventBridge (schedule) | Lambda | 3× | EventBridge DLQ |
| Drift alert | EventBridge (event) | SNS → PagerDuty | N/A | N/A |

### Failure Scenarios & Recovery

| Failure | Detection | Mitigation | Recovery |
|---------|-----------|------------|----------|
| **Clock moves backward >100ms** | Generator compares `now < lastTimestamp` | Reject requests with `CLOCK_DRIFT_BACKWARD`; spin-wait for small drift | NTP sync; alert on repeated drift |
| **Sequence exhausted (4096/ms)** | `sequence == 0` after increment | Wait for next millisecond (busy-wait < 1ms) | Auto-recovers; alert if sustained |
| **Node ID collision** | Allocator conditional write fails | Retry with next node_id (max 1024) | Allocator ensures uniqueness |
| **DynamoDB unavailable** | SDK/service health check fails | Local SDK: continue generating (config cached)<br>Remote: fail fast, client retries | Multi-AZ DynamoDB; Global Tables |
| **Network partition (region isolated)** | Route 53 health check fails | Route 53 routes to healthy region | Global Tables keep serving |
| **Container crash** | ECS task health check fails | ECS restarts task; new node_id allocated | Old IDs valid; no gap in timeline |
| **Epoch rollover (year 2093)** | Config `valid_until_year` check | Deploy new epoch config years in advance | Blue-green epoch migration |

### Bottleneck Analysis

| Bottleneck | Limit | Mitigation |
|------------|-------|------------|
| **Single-node throughput** | ~4M IDs/sec (4096/ms × 1000) | Add more nodes (1024 per DC) |
| **Mutex contention** | ~1M ops/sec per core | Batch API; lock-free ring buffer (future) |
| **DynamoDB allocation** | 1000 writes/sec (on-demand) | Allocation is rare (startup only); use provisioned if needed |
| **API Gateway quota** | 10K req/sec default | Request quota increase; use local SDK primarily |
| **Clock granularity** | 1ms (system clock) | Use `clock_gettime(CLOCK_MONOTONIC)`; hardware timestamp (future) |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism |
|-------|-------------------|
| **Client SDK** | Embedded in each service; scales with service replicas |
| **ID Generator Service** | ECS DAEMON: 1 task per host; add hosts → add generators |
| **Node Allocator** | Lambda: scales automatically with registration requests |
| **DynamoDB** | On-demand capacity; Global Tables add read replicas |
| **API Gateway** | Managed; handles 10K+ RPS per region |

**Scaling trigger**: CloudWatch alarm on `GenerateLatencyP99 > 5ms` or `ThrottleCount > 0` → scale ECS service / increase Lambda concurrency.

### Load Balancing
- **Route 53**: Latency-based routing to nearest healthy region
- **ALB**: Round-robin across ECS tasks in target group
- **Client SDK**: No load balancer — generates locally

### Fault Tolerance

| Component | Redundancy | Failover |
|-----------|------------|----------|
| **ID Generator** | 1 per host (DAEMON); multiple hosts per AZ | Host failure → ECS reschedules; new node_id |
| **DynamoDB** | 3 AZs per region; Global Tables multi-region | Automatic; no manual failover |
| **API Gateway** | Regional endpoint + custom domain | Route 53 health check → failover |
| **Parameter Store** | Regional; replicated by AWS | Automatic |
| **CloudWatch/X-Ray** | Regional | Regional failure → local buffering |

### Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 30 sec | ECS task restart + new node allocation |
| **RPO (Recovery Point Objective)** | 0 (no data loss) | IDs generated locally; allocation log is audit-only |
| **Multi-Region** | Active-Active | DynamoDB Global Tables; Route 53 latency routing |
| **Backup** | Continuous | DynamoDB PITR (35 days); Parameter Store versioning |
| **Chaos Testing** | Monthly | Simulate clock drift, network partition, AZ loss |

### Performance Optimization

| Optimization | Impact |
|--------------|--------|
| **Local SDK generation** | Eliminates 99% of network calls; sub-µs latency |
| **Batch API** | Amortizes RPC overhead; 1000× throughput for bulk |
| **In-memory config cache** | Zero external dependency in hot path |
| **Mutex-free sequence (future)** | Atomic CAS loop → 10M+ IDs/sec/core |
| **Connection pooling** | Reuse HTTP/2 connections to API Gateway |
| **EMF metrics** | Zero-cost structured logging to CloudWatch |

---

## 9. Security & Data Protection

### Authentication
- **Service-to-service**: mTLS via AWS App Mesh or SPIRE (future); currently IAM roles for service accounts (IRSA)
- **Client SDK**: Inherits caller's IAM role; signs requests with SigV4 (API Gateway) or gRPC metadata
- **Admin API**: Separate IAM policy `ids:admin` for node management, config updates

### Authorization
| Resource | Policy | Enforcement |
|----------|--------|-------------|
| `Generate` | `ids:generate` | API Gateway Lambda authorizer |
| `BatchGenerate` | `ids:generate` + `ids:batch` | API Gateway + SDK validation |
| `Decode/Validate` | `ids:read` | API Gateway |
| `NodeRegister` | `ids:admin` | Internal ALB + IAM |
| `ConfigRead` | `ids:read` | Parameter Store IAM |

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.2+ (ALB, API Gateway, DynamoDB, gRPC) |
| **At Rest (DynamoDB)** | AWS KMS managed key (SSE-KMS) |
| **At Rest (Parameter Store)** | AWS KMS (SecureString) |
| **At Rest (S3 Archive)** | SSE-S3 or SSE-KMS |

### PII / Sensitive Data
- **No PII in IDs**: IDs are opaque integers; no user data embedded
- **Allocation log**: Contains only metadata (namespace, timestamps); no payload
- **Namespace**: Optional business context; treat as internal, not secret

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **ID exhaustion attack** | Rate limit per client (100K/sec); namespace quotas |
| **Node registration spam** | Require valid IAM role; max 1024 nodes/DC |
| **Clock drift DoS** | Drift detection returns 503; client backs off |
| **Batch size abuse** | Max 10,000 IDs per request; validated at gateway |

### Audit Logging
| Event | Logged To | Retention |
|-------|-----------|-----------|
| Node registration/allocation | CloudTrail (DynamoDB) | 90 days |
| Config changes | CloudTrail (Parameter Store) | 7 years |
| Admin API calls | CloudTrail (API Gateway) | 90 days |
| Drift alerts | CloudWatch Logs + EventBridge | 1 year |

---

## 10. Observability & Operations

### Metrics (CloudWatch)

| Metric | Namespace | Dimensions | Alarm Threshold |
|--------|-----------|------------|-----------------|
| `GenerateLatencyP50/P99` | `AWS/IdGenerator` | Region, Namespace | P99 > 5ms |
| `GenerateThroughput` | `AWS/IdGenerator` | Region, Namespace | < 100/sec (unexpected drop) |
| `BatchGenerateCount` | `AWS/IdGenerator` | Region, Namespace | N/A |
| `ClockDriftEvents` | `AWS/IdGenerator` | Region, NodeID | > 0/min |
| `SequenceExhaustedEvents` | `AWS/IdGenerator` | Region, NodeID | > 10/min |
| `NodeRegistrationCount` | `AWS/IdGenerator` | Region | N/A |
| `ActiveNodes` | `AWS/IdGenerator` | Region, Datacenter | < Expected - 10% |
| `DynamoDBThrottles` | `AWS/DynamoDB` | TableName | > 0 |
| `APIGatewayLatency` | `AWS/ApiGateway` | Stage | P99 > 100ms |
| `APIGateway5XX` | `AWS/ApiGateway` | Stage | > 1% |

### Structured Logging (JSON, EMF format)
```json
{
  "timestamp": "2024-01-01T00:00:00.123Z",
  "level": "INFO",
  "service": "id-generator",
  "region": "us-east-1",
  "node_id": 42,
  "datacenter_id": 3,
  "trace_id": "1-5f1a2b3c-abcdef1234567890abcdef12",
  "span_id": "abcdef1234567890",
  "event": "id_generated",
  "namespace": "orders",
  "count": 100,
  "duration_us": 45
}
```

### Distributed Tracing (X-Ray)
- **Trace context**: Propagated via `X-Amzn-Trace-Id` header (REST) / gRPC metadata
- **Segments**: 
  - `API Gateway` → `ID Generator` → `DynamoDB` (config refresh)
  - `Client SDK` → `ID Generator` (remote fallback)
- **Sampling**: 10% of requests; 100% of errors

### Alerting (CloudWatch Alarms → EventBridge → SNS → PagerDuty/Slack)

| Alarm | Severity | Runbook |
|-------|----------|---------|
| `ClockDriftEvents > 0` | **Critical** | Check NTP sync; verify host clock source |
| `SequenceExhaustedEvents > 10/min` | **Warning** | Check for traffic spike; consider more nodes |
| `ActiveNodes < Expected * 0.9` | **Warning** | Check ECS service health; AZ issues |
| `GenerateLatencyP99 > 5ms` | **Warning** | Check CPU throttling; DynamoDB latency |
| `DynamoDBThrottles > 0` | **Critical** | Increase capacity; check hot partition |
| `APIGateway5XX > 1%` | **Critical** | Check backend health; deployment issue |

### Operational Recovery Runbooks

| Incident | Diagnosis | Resolution |
|----------|-----------|------------|
| **Clock drift detected** | `ClockDriftEvents` metric; X-Ray trace shows `CLOCK_DRIFT_BACKWARD` error | 1. Verify NTP daemon running<br>2. Check `chronyc tracking`<br>3. If VM: verify hypervisor time sync<br>4. Restart affected ECS tasks |
| **Sequence exhaustion** | `SequenceExhaustedEvents` spike; high QPS on single node | 1. Verify traffic distribution<br>2. Scale ECS service (more tasks)<br>3. Check client SDK usage (batching?) |
| **Node allocation failures** | Allocator Lambda errors; `ConditionalCheckFailedException` | 1. Check DynamoDB capacity<br>2. Verify node_id space not exhausted (1024/DC)<br>3. Clean up stale nodes (TTL expired) |
| **Region unavailable** | Route 53 health check failing; CloudWatch metrics drop to 0 | 1. Route 53 fails over automatically<br>2. Verify Global Table replication lag<br>3. Check AWS status page |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **ID Algorithm** | Snowflake-style (timestamp + node + sequence) | Meets all requirements: 64-bit, time-ordered, distributed, proven at scale (Twitter, Discord, Instagram) |
| **Local SDK Generation** | Primary path; remote fallback | Eliminates network latency (sub-µs vs ms); 1000× throughput; no SPOF |
| **Bit Allocation** | 41ts / 5dc / 10node / 12seq | 69 years epoch; 32 DCs; 1024 nodes/DC; 4096 IDs/ms/node |
| **Epoch** | Custom (2024-01-01) | Maximizes timestamp bits; 69-year lifetime; aligns with business |
| **Node Allocation** | DynamoDB conditional write | Linearizable, no ZooKeeper/etcd, managed, scales |
| **Clock Drift Handling** | Spin-wait ≤100ms, then reject | Prevents collisions; fails fast; alerts operators |
| **Multi-Region** | DynamoDB Global Tables + Route 53 | Active-active; automatic failover; single-digit ms replication |
| **No Redis/ElastiCache** | In-memory config only | Avoids distributed cache complexity; config changes are rare |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **UUID v4 (random)** | 128-bit (violates 64-bit req); not time-ordered; larger index size |
| **UUID v7 (timestamp + random)** | 128-bit; random suffix wastes bits; no node identification |
| **ULID** | 128-bit; lexicographically sortable but not 64-bit |
| **KSUID** | 160-bit; overkill; not 64-bit |
| **Database Auto-Increment** | Single writer bottleneck; doesn't scale; no time ordering across shards |
| **Ticket Server (Range Allocation)** | Centralized SPOF; coordination latency; complex failure recovery |
| **Centralized ID Service (no local SDK)** | Network latency on every ID; 1000× lower throughput; cascade failure risk |
| **Redis for Node Config** | Extra infrastructure; cache invalidation complexity; not needed for rare config changes |
| **etcd/ZooKeeper for Allocation** | Operational burden; DynamoDB conditional write is simpler and managed |
| **Larger Timestamp (48-bit)** | Reduces node/sequence bits; 41 bits = 69 years is sufficient |
| **Smaller Sequence (10-bit)** | Limits to 1024 IDs/ms; burst traffic can exceed |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Max 32 datacenters** | 5 bits | Sufficient for foreseeable future; can migrate to 6 bits (reduce node bits) |
| **Max 1024 nodes/DC** | 10 bits | Typical deployment: 10-50 nodes/DC; 1024 is generous |
| **Max 4096 IDs/ms/node** | 12 bits | Batch API + more nodes handles burst; 4M IDs/sec/node theoretical |
| **Clock dependency** | NTP drift causes rejections | Monitor drift; use `CLOCK_MONOTONIC`; hardware clocks (future) |
| **Epoch rollover (2093)** | IDs wrap after 69 years | Plan migration decades ahead; blue-green epoch switch |
| **No cryptographic randomness** | Not suitable for secrets/tokens | Use separate UUID v4 service for tokens |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **Lock-free sequence (atomic CAS)** | Medium | 10M+ IDs/sec/core; eliminates mutex |
| **Hardware timestamp (PTP/NIC)** | High | Sub-µs precision; eliminates NTP drift |
| **Client-side batching SDK** | Low | Automatic batching for high-throughput callers |
| **Namespace-based quotas** | Medium | Fair sharing; prevent noisy neighbor |
| **ID reservation (pre-allocate ranges)** | Medium | Offline/edge generation; sync on reconnect |
| **OpenTelemetry native export** | Low | Vendor-neutral observability |
| **Cross-region latency-based SDK routing** | Medium | SDK auto-discovers nearest endpoint |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Snowflake-style 64-bit IDs** — Proven algorithm meeting all constraints (unique, time-ordered, compact, distributed)
2. **Local SDK generation as primary path** — Eliminates network hop for 99% of calls; sub-microsecond latency; no central bottleneck
3. **DynamoDB Global Tables for multi-region** — Managed active-active replication; single-digit ms latency; automatic failover
4. **DynamoDB conditional writes for node allocation** — Linearizable uniqueness without ZooKeeper/etcd; serverless, managed
5. **Clock drift detection with spin-wait + reject** — Prevents collisions; fails fast; observable; operationally actionable

### Biggest Technical Challenges
1. **Clock synchronization** — The only way to generate collisions; requires NTP monitoring, drift alerts, and graceful degradation
2. **Node ID allocation at scale** — Must be linearizable but rare; solved with DynamoDB conditional write
3. **Multi-region consistency** — Global Tables provide eventual consistency for config; allocation log is audit-only so acceptable
4. **Zero-downtime epoch migration** — Requires blue-green deployment with dual-epoch decoding during transition

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Latency** | Local generation (eventual config) | Config changes take up to 1 hour to propagate |
| **Simplicity vs Flexibility** | Fixed bit allocation | Cannot change bit layout without epoch migration |
| **Availability vs Correctness** | Reject on backward drift >100ms | Brief unavailability during clock issues |
| **Managed vs Control** | DynamoDB Global Tables | Less control over replication lag vs self-managed Cassandra |

### Potential Follow-up Questions
1. **How would you handle a scenario where NTP is misconfigured and clock jumps backward 1 second?**
   - Generator rejects for 100ms, then continues. IDs generated during jump have lower timestamps but unique node+sequence. Downstream systems must handle out-of-order IDs (expected in distributed systems).

2. **What if you need 128-bit IDs for a new use case?**
   - Deploy parallel service with UUID v7 or extended Snowflake (64-bit timestamp + 48-bit node + 16-bit sequence). Keep 64-bit service unchanged.

3. **How do you test for ID collisions?**
   - Property-based testing: generate 10M IDs across simulated nodes with clock drift; verify uniqueness. Chaos testing: inject clock jumps, network partitions.

4. **Can this work in a serverless (Lambda) environment?**
   - Yes: each Lambda invocation gets a node_id from allocator (cached in `/tmp`); but cold starts add allocation latency. Better: provisioned concurrency + local SDK in container image.

5. **How would you implement exactly-once batch generation?**
   - Client provides `idempotency_key`; service stores key + generated ID range in DynamoDB with TTL; duplicate request returns same IDs.

---

*Document Version: 1.0*  
*Generated: 2024*  
*Template: Generic_format.md v1.0*