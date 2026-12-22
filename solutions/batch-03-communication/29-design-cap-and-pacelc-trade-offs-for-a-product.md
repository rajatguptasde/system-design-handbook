# System Design: CAP and PACELC Trade-offs for a Product

## 1. Problem Understanding

### Problem Statement
Design a comprehensive framework for making CAP (Consistency, Availability, Partition Tolerance) and PACELC (Partition/Else, Latency/Consistency) trade-offs for a distributed product. This is not a single system design but a decision framework that guides architects in choosing the right consistency model for each piece of data in a distributed system, based on product requirements, failure scenarios, and latency budgets.

### Clarifying Questions
- **What type of product?** E-commerce, social media, financial services, gaming, IoT, etc.
- **What are the data domains?** User profiles, transactions, inventory, feeds, messages, analytics
- **What are the regulatory requirements?** PCI-DSS, GDPR, SOX, HIPAA
- **What is the geographic distribution?** Single region, multi-region, global
- **What are the latency SLAs?** p50, p99 for reads and writes
- **What is the tolerance for data loss?** Zero (financial), bounded (analytics), acceptable (caches)
- **What is the team's operational maturity?** Can they run complex consensus systems?

### Scope & Assumptions
- **In Scope:** Decision framework, per-data-domain consistency choices, CAP/PACELC analysis, implementation patterns, monitoring
- **Out of Scope:** Specific database selection (though referenced), application code implementation
- **Assumptions:** 
  - Network partitions are inevitable (Partition Tolerance is mandatory)
  - Data is replicated for availability/durability
  - Different data domains have different consistency requirements
  - Product requirements drive technical choices, not vice versa

### Actors / User Roles
- **System Architect:** Makes consistency model decisions per data domain
- **Product Manager:** Defines business requirements, tolerance for anomalies
- **Backend Engineer:** Implements chosen consistency models
- **SRE/Platform Engineer:** Operates databases, monitors replication lag
- **Compliance Officer:** Validates regulatory requirements

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Classify each data domain by consistency requirement | P0 |
| FR2 | Define CAP choice (CP vs AP) per domain for partition scenarios | P0 |
| FR3 | Define PACELC choice (Latency vs Consistency) per domain for normal operation | P0 |
| FR4 | Specify conflict resolution strategy for AP domains | P0 |
| FR5 | Define session guarantees (read-your-writes, monotonic reads) | P1 |
| FR6 | Provide implementation patterns for each consistency model | P1 |
| FR7 | Define monitoring and alerting for consistency violations | P1 |
| FR8 | Document migration path between consistency models | P2 |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Correctness** | Zero data loss for financial transactions | 100% |
| **Correctness** | Bounded staleness for eventual consistency | < 5 seconds (configurable) |
| **Latency** | p99 read latency for strong consistency | < 100ms (same region) |
| **Latency** | p99 read latency for eventual consistency | < 10ms |
| **Availability** | Write availability during partition (AP domains) | 99.99% |
| **Availability** | Read availability during partition (CP domains) | Majority partition only |
| **Operational** | Consistency violation detection time | < 1 minute |
| **Compliance** | Audit trail for all consistency decisions | 7 years |

### Out of Scope
- Specific database vendor selection
- Application-level retry logic
- Cross-domain transaction coordination (saga pattern)
- Client-side caching strategies

## 3. Capacity Estimation

### Data Domain Classification (Example: E-commerce Platform)

| Data Domain | Volume | Read/Write Ratio | Consistency Need | CAP Choice | PACELC Choice |
|-------------|--------|------------------|------------------|------------|---------------|
| **User Accounts** | 100M | 100:1 | Linearizable (unique email) | CP | PC/EC |
| **Inventory/Stock** | 10M SKUs | 1000:1 | Linearizable (oversell prevention) | CP | PC/EC |
| **Orders/Payments** | 1M/day | 10:1 | Linearizable (financial) | CP | PC/EC |
| **Shopping Cart** | 10M active | 10:1 | Read-your-writes + Causal | AP | PA/EC |
| **Product Catalog** | 1M items | 10000:1 | Eventual (seconds OK) | AP | PA/EL |
| **User Reviews** | 10M | 100:1 | Eventual (minutes OK) | AP | PA/EL |
| **Recommendations** | 100M | 1000:1 | Eventual (hours OK) | AP | PA/EL |
| **Analytics/Events** | 1B/day | 1:100 | Eventual (batch) | AP | PA/EL |
| **Session/Presence** | 10M | 1:1 | Read-your-writes | AP | PA/EC |
| **Leader Election** | 100 | 1:1 | Linearizable | CP | PC/EC |

### Traffic Estimation
| Metric | Value |
|--------|-------|
| **Total Reads/sec** | 500K (peak) |
| **Total Writes/sec** | 50K (peak) |
| **Strong Consistency Writes** | 5K/sec (10%) |
| **Eventual Consistency Writes** | 45K/sec (90%) |
| **Cross-Region Replication** | 10 GB/hour |

### Storage Estimation
| Domain | Size | Growth/Year |
|--------|------|-------------|
| **Transactional (CP)** | 5 TB | 2 TB |
| **Eventual (AP)** | 50 TB | 20 TB |
| **Analytics** | 500 TB | 200 TB |

### Key Observations
1. **90% of writes can be eventual** - Only financial/inventory need strong consistency
2. **Read-heavy workloads** - Optimize read paths for eventual consistency
3. **Cross-region latency dominates** - 150ms RTT for strong consistency across continents
4. **Conflict rate is low** - Most AP domains have natural conflict resolution (LWW, merge)

## 4. API Design

### Consistency Configuration API

```protobuf
// Define consistency policy for a data domain
message ConsistencyPolicy {
  string domain = 1;                    // e.g., "inventory", "reviews"
  ConsistencyModel model = 2;           // LINEARIZABLE, CAUSAL, EVENTUAL, etc.
  CapChoice cap_choice = 3;             // CP or AP
  PacelcChoice pacelc_choice = 4;       // PC/EC, PA/EC, PA/EL
  ConflictResolution conflict = 5;      // LWW, VECTOR_CLOCKS, APP_MERGE
  SessionGuarantees guarantees = 6;     // READ_YOUR_WRITES, MONOTONIC_READS
  StalenessBudget staleness = 7;        // Max acceptable staleness
  QuorumConfig quorum = 8;              // R, W, N for quorum systems
}

// Consistency Models
enum ConsistencyModel {
  LINEARIZABLE = 0;     // Strongest: single-copy illusion
  SEQUENTIAL = 1;       // Same order for all clients
  CAUSAL = 2;           // Causal order preserved
  READ_YOUR_WRITES = 3; // Client sees own writes
  MONOTONIC_READS = 4;  // No time travel
  EVENTUAL = 5;         // Converges eventually
}

// CAP Choice during partition
enum CapChoice {
  CP = 0;  // Consistent: reject writes on minority
  AP = 1;  // Available: accept writes, resolve later
}

// PACELC Choice during normal operation
enum PacelcChoice {
  PC_EC = 0;  // Partition: Consistent, Else: Consistent (e.g., Spanner)
  PC_EL = 1;  // Partition: Consistent, Else: Latency (rare)
  PA_EC = 2;  // Partition: Available, Else: Consistent (e.g., DynamoDB strong reads)
  PA_EL = 3;  // Partition: Available, Else: Latency (e.g., Cassandra, DynamoDB default)
}

// Conflict Resolution
enum ConflictResolution {
  LAST_WRITER_WINS = 0;      // Timestamp-based
  VECTOR_CLOCKS = 1;         // Causal conflict detection
  APPLICATION_MERGE = 2;     // Custom merge function
  CRDT = 3;                  // Conflict-free replicated data type
}

// Session Guarantees
message SessionGuarantees {
  bool read_your_writes = 1;
  bool monotonic_reads = 2;
  bool monotonic_writes = 3;
  bool writes_follow_reads = 4;
}

// Staleness Budget
message StalenessBudget {
  int64 max_staleness_ms = 1;      // Hard limit
  int64 target_staleness_ms = 2;   // Typical
  string monitoring_query = 3;     // How to measure
}

// Quorum Configuration
message QuorumConfig {
  int32 read_quorum = 1;    // R
  int32 write_quorum = 2;   // W
  int32 replication_factor = 3; // N
  // Invariant: R + W > N for strong consistency
}
```

### REST API for Policy Management
| Method | Path | Description |
|--------|------|-------------|
| `PUT` | `/v1/consistency/policies/{domain}` | Create/update policy |
| `GET` | `/v1/consistency/policies/{domain}` | Get policy |
| `GET` | `/v1/consistency/policies` | List all policies |
| `DELETE` | `/v1/consistency/policies/{domain}` | Delete policy |
| `POST` | `/v1/consistency/policies/{domain}/validate` | Validate policy against DB capabilities |

### Client SDK Usage
```python
# Strong consistency read (linearizable)
balance = db.read(key="account:123", consistency=LINEARIZABLE)

# Eventual consistency read (fast, may be stale)
likes = db.read(key="post:456:likes", consistency=EVENTUAL)

# Read-your-writes for user profile
profile = db.read(key="user:789", consistency=READ_YOUR_WRITES, 
                  session_token=user.session_token)

# Write with specific consistency
db.write(key="inventory:sku1", value=99, consistency=LINEARIZABLE)
```

## 5. Data Model & Database Design

### Core Entities

#### Consistency Policy (Source of Truth)
| Field | Type | Description |
|-------|------|-------------|
| `Domain` | String (PK) | Data domain identifier |
| `Model` | Enum | Consistency model |
| `CapChoice` | Enum | CP or AP |
| `PacelcChoice` | Enum | PC/EC, PA/EC, PA/EL |
| `ConflictResolution` | Enum | LWW, Vector Clocks, App Merge, CRDT |
| `SessionGuarantees` | Object | Read-your-writes, monotonic reads, etc. |
| `StalenessBudget` | Object | Max/target staleness in ms |
| `QuorumConfig` | Object | R, W, N values |
| `DatabaseRef` | String | Target database/cluster |
| `Version` | Integer | Policy version for rollback |
| `CreatedAt` | Timestamp | |
| `UpdatedAt` | Timestamp | |
| `ApprovedBy` | String | Architect/approver |

#### Consistency Violation Event
| Field | Type | Description |
|-------|------|-------------|
| `EventID` | String (PK) | UUID |
| `Domain` | String | Data domain |
| `ViolationType` | Enum | STALE_READ, LOST_WRITE, CONFLICT, PARTITION_BEHAVIOR |
| `Severity` | Enum | CRITICAL, WARNING, INFO |
| `Details` | Object | Expected vs actual, timestamps |
| `DetectedAt` | Timestamp | |
| `ResolvedAt` | Timestamp | |
| `Resolution` | String | How it was handled |

#### Replication Lag Metric
| Field | Type | Description |
|-------|------|-------------|
| `Domain` | String | Data domain |
| `Region` | String | Source region |
| `ReplicaRegion` | String | Target region |
| `LagMs` | Integer | Current replication lag |
| `LagP50` | Integer | 50th percentile |
| `LagP99` | Integer | 99th percentile |
| `Timestamp` | Timestamp | |

### Database Selection
| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Consistency Policies** | **etcd / Consul** | Strong consistency, watch for changes, small data |
| **Violation Events** | **TimescaleDB / ClickHouse** | Time-series, high write, analytical queries |
| **Replication Metrics** | **Prometheus / CloudWatch** | Metrics, alerting, dashboards |
| **Audit Log** | **CloudTrail / Elasticsearch** | Immutable, compliance, search |

### Schema Design (etcd)
```
/consistency/
  policies/
    {domain}              # ConsistencyPolicy JSON
  violations/
    {event_id}            # ViolationEvent JSON
  metrics/
    replication_lag/      # Prometheus scrapes
```

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    subgraph Product["Product Teams"]
        PM[Product Manager]
        Arch[System Architect]
        Eng[Backend Engineers]
    end

    subgraph Framework["CAP/PACELC Decision Framework"]
        PolicyAPI[Policy Management API]
        PolicyStore[(Policy Store<br/>etcd/Consul)]
        Validator[Policy Validator]
        Linter[Schema Linter]
    end

    subgraph Implementation["Implementation Layer"]
        SDK[Client SDKs<br/>Go, Java, Python, Node]
        Middleware[Consistency Middleware<br/>Router, Retry, Fallback]
        DBRouter[Database Router<br/>Per-Domain Routing]
    end

    subgraph Databases["Database Clusters"]
        CP_DB[(CP Databases<br/>Spanner, CockroachDB, etcd)]
        AP_DB[(AP Databases<br/>Cassandra, DynamoDB, Riak)]
        Hybrid_DB[(Hybrid<br/>DynamoDB, CosmosDB)]
    end

    subgraph Observability["Observability"]
        Metrics[Metrics Collector<br/>Prometheus/CloudWatch]
        Alerts[Alert Manager]
        Dashboards[Grafana Dashboards]
        Audit[Audit Log<br/>CloudTrail/Elasticsearch]
    end

    PM --> PolicyAPI
    Arch --> PolicyAPI
    Eng --> SDK
    
    PolicyAPI --> PolicyStore
    PolicyAPI --> Validator
    PolicyAPI --> Linter
    
    SDK --> Middleware
    Middleware --> DBRouter
    DBRouter --> CP_DB
    DBRouter --> AP_DB
    DBRouter --> Hybrid_DB
    
    PolicyStore -.->|Watch| SDK
    PolicyStore -.->|Watch| Middleware
    
    CP_DB --> Metrics
    AP_DB --> Metrics
    Hybrid_DB --> Metrics
    
    Metrics --> Alerts
    Metrics --> Dashboards
    
    PolicyAPI --> Audit
    Validator --> Audit
```

### Architecture Diagram (AWS-Specific)

```mermaid
graph TB
    subgraph Product["Product Teams"]
        PM[Product Manager<br/>Console/CLI]
        Arch[System Architect<br/>Console/CLI]
        Eng[Backend Engineers<br/>IDE/SDK]
    end

    subgraph Framework["CAP/PACELC Decision Framework (Control Plane)"]
        APIGW[API Gateway<br/>REST + Auth]
        Lambda[Lambda Functions<br/>Policy CRUD, Validation]
        DynamoDB[(DynamoDB<br/>Policy Store)]
        EventBridge[EventBridge<br/>Policy Change Events]
        StepFn[Step Functions<br/>Policy Rollout Pipeline]
    end

    subgraph Implementation["Implementation Layer (Data Plane)"]
        SDK[AWS SDK v2<br/>+ Custom Consistency Middleware]
        Sidecar[Envoy Sidecar<br/>Consistency Routing]
        ALB[Application Load Balancer<br/>Per-Domain Routing]
    end

    subgraph Databases["Database Clusters"]
        subgraph CP["CP Databases (Strong Consistency)"]
            Spanner[Cloud Spanner<br/>Multi-region, Linearizable]
            CockroachDB[CockroachDB<br/>EKS, Geo-partitioned]
            Etcd[etcd on EKS<br/>Metadata, Locks]
        end
        
        subgraph AP["AP Databases (High Availability)"]
            DynamoDB[DynamoDB<br/>On-demand, Global Tables]
            Cassandra[Cassandra<br/>EC2/ECS, Multi-DC]
            DocumentDB[DocumentDB<br/>MongoDB compatible]
        end
        
        subgraph Hybrid["Hybrid (Per-Operation Choice)"]
            DynamoDB2[DynamoDB<br/>Strong/Eventual Reads]
            CosmosDB[CosmosDB<br/>5 Consistency Levels]
        end
    end

    subgraph Observability["Observability"]
        CW[CloudWatch<br/>Metrics + Logs]
        XRay[AWS X-Ray<br/>Distributed Tracing]
        AMP[Amazon Managed<br/>Prometheus/Grafana]
        CT[CloudTrail<br/>Audit Log]
        S3[S3<br/>Long-term Metrics Archive]
    end

    subgraph Security["Security"]
        IAM[IAM Policies<br/>Per-Domain Access]
        KMS[KMS<br/>Encryption]
        SC[Secrets Manager<br/>DB Credentials]
    end

    %% Connections
    PM --> APIGW
    Arch --> APIGW
    Eng --> SDK
    
    APIGW --> Lambda
    Lambda --> DynamoDB
    Lambda --> EventBridge
    Lambda --> StepFn
    
    EventBridge -.->|Policy Changes| SDK
    EventBridge -.->|Policy Changes| Sidecar
    
    SDK --> Sidecar
    Sidecar --> ALB
    ALB --> Spanner
    ALB --> CockroachDB
    ALB --> Etcd
    ALB --> DynamoDB
    ALB --> Cassandra
    ALB --> DocumentDB
    ALB --> CosmosDB
    
    Spanner --> CW
    CockroachDB --> CW
    Etcd --> CW
    DynamoDB --> CW
    Cassandra --> CW
    DocumentDB --> CW
    CosmosDB --> CW
    
    CW --> XRay
    CW --> AMP
    CW --> S3
    
    Lambda --> CT
    APIGW --> CT
    
    SDK -.->|IAM| IAM
    Sidecar -.->|KMS| KMS
    ALB -.->|SC| SC
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|---------------|------------|
| **Policy API** | CRUD for consistency policies, validation | Lambda + API Gateway |
| **Policy Store** | Source of truth for all policies | DynamoDB / etcd |
| **Policy Validator** | Validates policy against DB capabilities | Lambda (schema + capability check) |
| **Client SDK** | Per-operation consistency, session tokens | Go/Java/Python/Node libraries |
| **Consistency Middleware** | Routes requests to correct DB, handles fallbacks | Envoy / Custom Go service |
| **Database Router** | Maps domain → database cluster | Config-driven |
| **CP Databases** | Linearizable/Sequential consistency | Spanner, CockroachDB, etcd |
| **AP Databases** | Eventual/Causal consistency | DynamoDB, Cassandra |
| **Hybrid Databases** | Per-operation consistency choice | DynamoDB, CosmosDB |
| **Metrics/Alerting** | Replication lag, violation detection | CloudWatch, Prometheus, X-Ray |

### Communication Patterns

| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Policy Changes | Event-driven | EventBridge → Lambda/SDK |
| SDK → Middleware | Sync RPC | gRPC / HTTP |
| Middleware → DB | Sync RPC | Native DB protocol |
| DB Replication | Async | DB-native (Paxos/Raft/Gossip) |
| Metrics Collection | Push/Pull | Prometheus Pushgateway / CloudWatch |

### Request / Data Flow

#### Policy Definition Flow
```
1. Architect defines policy via Console/CLI → Policy API
2. Policy Validator checks:
   - Schema validity
   - Database capability match (e.g., CP policy → Spanner)
   - Quorum math (R + W > N for strong)
   - Staleness budget achievability
3. On pass: Store in DynamoDB/etcd, emit PolicyChange event
4. EventBridge fans out to:
   - Client SDKs (watch for config updates)
   - Middleware (update routing rules)
   - Audit Log (CloudTrail)
5. Step Functions orchestrates gradual rollout (canary)
```

#### Read Request Flow (Strong Consistency)
```
1. Client: db.read(key, consistency=LINEARIZABLE)
2. SDK: Attach session token, route to Middleware
3. Middleware: Lookup domain policy → CP database
4. Middleware: Route to Spanner/CockroachDB leader
5. DB: Execute read with strong consistency (quorum/leader)
6. Response: Return value + version token
7. SDK: Update session token, return to client
```

#### Read Request Flow (Eventual Consistency)
```
1. Client: db.read(key, consistency=EVENTUAL)
2. SDK: Route to Middleware
3. Middleware: Lookup domain policy → AP database
4. Middleware: Route to nearest DynamoDB/Cassandra replica
5. DB: Execute read from local replica (fast)
4. Response: Return value (may be stale)
5. SDK: Return to client
```

#### Write Request Flow (CP Domain)
```
1. Client: db.write(key, value, consistency=LINEARIZABLE)
2. Middleware: Route to CP database (Spanner)
3. DB: 
   - Spanner: Paxos commit across regions
   - CockroachDB: Raft commit, leaseholder
4. On commit: Return success + commit timestamp
5. Middleware: Invalidate relevant caches
6. SDK: Return to client
```

#### Write Request Flow (AP Domain)
```
1. Client: db.write(key, value, consistency=EVENTUAL)
2. Middleware: Route to AP database (DynamoDB/Cassandra)
3. DB: 
   - DynamoDB: Write to leader partition, async replicate
   - Cassandra: Write to coordinator, hinted handoff
4. Return success (local write acknowledged)
5. Async: Replicate to other regions
6. Conflict Resolution (if needed):
   - LWW: Timestamp wins
   - Vector Clocks: Detect, merge
   - CRDT: Auto-merge
```

#### Partition Handling Flow
```
1. Network partition detected (health checks, timeouts)
2. CP Domain (e.g., Inventory):
   - Minority partition: Reject writes, serve stale reads (if configured)
   - Majority partition: Continue normal operation
   - Clients: Retry with backoff, failover to majority
3. AP Domain (e.g., Reviews):
   - Both partitions: Accept reads and writes
   - On heal: Detect conflicts via vector clocks/version vectors
   - Resolve: LWW, application merge, or CRDT auto-merge
4. Metrics: Emit partition event, alert on duration
```

### Technology Choices

| Layer | Choice | Rationale |
|-------|--------|-----------|
| **Policy Store** | **etcd / DynamoDB** | Strong consistency for config, watch support |
| **CP Database** | **Spanner / CockroachDB** | Linearizable across regions, SQL |
| **AP Database** | **DynamoDB / Cassandra** | High availability, tunable consistency |
| **Hybrid Database** | **DynamoDB / CosmosDB** | Per-operation consistency levels |
| **Conflict Resolution** | **Vector Clocks / CRDTs** | Causal tracking, auto-merge |
| **Session Tokens** | **Version Vectors / Hybrid Logical Clocks** | Read-your-writes, monotonic reads |
| **Observability** | **CloudWatch + X-Ray + Prometheus** | Full stack, distributed tracing |

## 7. Deep Dives & Critical Workflows

### CAP Decision Framework

```
┌─────────────────────────────────────────────────────────────────┐
│                    CAP DECISION TREE                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  START: Data is replicated across nodes/regions                │
│         (Partition Tolerance is mandatory)                     │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ Q: During a network partition, can this data           │   │
│  │    tolerate stale reads or lost writes?                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                    │                     │                      │
│           NO ──────┘                     └────── YES           │
│            │                                    │               │
│            ▼                                    ▼               │
│  ┌─────────────────┐                 ┌─────────────────┐       │
│  │     CHOOSE CP   │                 │     CHOOSE AP   │       │
│  │  (Consistency)  │                 │  (Availability) │       │
│  ├─────────────────┤                 ├─────────────────┤       │
│  │ • Reject writes │                 │ • Accept writes │       │
│  │   on minority   │                 │   on both sides │       │
│  │ • Serve reads   │                 │ • Stale reads   │       │
│  │   from majority │                 │   allowed       │       │
│  │ • Linearizable  │                 │ • Resolve on    │       │
│  │   or Sequential │                 │   heal          │       │
│  └─────────────────┘                 └─────────────────┘       │
│            │                                    │               │
│            ▼                                    ▼               │
│  Examples:                              Examples:              │
│  • Account balances                     • Social feeds         │
│  • Inventory counts                     • Shopping carts       │
│  • Seat reservations                    • User presence        │
│  • Leader election                      • Analytics events     │
│  • Unique constraints                   • Product reviews      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### PACELC Decision Framework

```
┌─────────────────────────────────────────────────────────────────┐
│                    PACELC DECISION TREE                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  FOR NORMAL OPERATION (no partition):                          │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ Q: Is cross-region latency acceptable for this write?  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                    │                     │                      │
│           NO ──────┘                     └────── YES           │
│            │                                    │               │
│            ▼                                    ▼               │
│  ┌─────────────────┐                 ┌─────────────────┐       │
│  │   CHOOSE EC     │                 │   CHOOSE EL     │       │
│  │ (Consistency)   │                 │ (Latency)       │       │
│  ├─────────────────┤                 ├─────────────────┤       │
│  │ • Wait for      │                 │ • Write local   │       │
│  │   quorum/leader │                 │   replica       │       │
│  │ • Cross-region  │                 │ • Async         │       │
│  │   RTT (~150ms)  │                 │   replicate     │       │
│  │ • Linearizable  │                 │ • Eventual/     │       │
│  │   or Sequential │                 │   Causal        │       │
│  └─────────────────┘                 └─────────────────┘       │
│                                                                 │
│  COMBINED WITH CAP CHOICE:                                      │
│  ─────────────────────────                                      │
│  CP + EC = PC/EC  (Spanner, CockroachDB)                       │
│  CP + EL = PC/EL  (Rare - usually CP implies EC)               │
│  AP + EC = PA/EC  (DynamoDB strong reads, CosmosDB bounded)    │
│  AP + EL = PA/EL  (Cassandra, DynamoDB default, Riak)          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Per-Domain Decision Matrix (E-commerce Example)

| Domain | CAP | PACELC | Model | Conflict Resolution | Session Guarantees | Staleness Budget |
|--------|-----|--------|-------|---------------------|-------------------|------------------|
| **User Account** | CP | PC/EC | Linearizable | N/A (single writer) | Read-your-writes | 0 ms |
| **Inventory** | CP | PC/EC | Linearizable | N/A (conditional write) | Read-your-writes | 0 ms |
| **Orders** | CP | PC/EC | Linearizable | N/A (idempotent) | Read-your-writes | 0 ms |
| **Payments** | CP | PC/EC | Linearizable | N/A (idempotent key) | Read-your-writes | 0 ms |
| **Shopping Cart** | AP | PA/EC | Causal + RYW | Vector Clocks | Read-your-writes, Monotonic reads | 100 ms |
| **Product Catalog** | AP | PA/EL | Eventual | LWW | Monotonic reads | 5 seconds |
| **Reviews** | AP | PA/EL | Eventual | LWW | Monotonic reads | 30 seconds |
| **Recommendations** | AP | PA/EL | Eventual | LWW | None | 1 hour |
| **Analytics** | AP | PA/EL | Eventual | N/A (append-only) | None | 24 hours |
| **Session/Presence** | AP | PA/EC | Read-your-writes | LWW | Read-your-writes | 1 second |
| **Leader Election** | CP | PC/EC | Linearizable | N/A | N/A | 0 ms |

### Conflict Resolution Strategies

```
┌─────────────────────────────────────────────────────────────────┐
│                 CONFLICT RESOLUTION PATTERNS                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. LAST WRITER WINS (LWW)                                     │
│  ─────────────────────────                                     │
│  • Attach timestamp (Hybrid Logical Clock) to each write       │
│  • On conflict: higher timestamp wins                          │
│  • Pros: Simple, no coordination                               │
│  • Cons: Loses writes, clock skew issues                       │
│  • Use: Reviews, likes, non-critical metadata                  │
│                                                                 │
│  2. VECTOR CLOCKS                                              │
│  ─────────────────                                             │
│  • Each node maintains vector clock {node: counter}            │
│  • On write: increment own counter, merge received clocks      │
│  • Conflict: neither clock dominates (concurrent)              │
│  • Resolution: Application merge or user prompt                │
│  • Use: Shopping carts, collaborative editing                  │
│                                                                 │
│  3. APPLICATION-LEVEL MERGE                                    │
│  ─────────────────────────────                                 │
│  • Custom merge function per data type                         │
│  • Example: Cart merge = union of items, max quantity          │
│  • Pros: Business logic aware                                  │
│  • Cons: Development effort, testing complexity                │
│  • Use: Complex domain objects (carts, documents)              │
│                                                                 │
│  4. CRDTs (Conflict-free Replicated Data Types)               │
│  ─────────────────────────────────────                         │
│  • Mathematical structures that auto-merge                     │
│  • Types: G-Counter, PN-Counter, LWW-Register, OR-Set, LWW-Map │
│  • Pros: Always converges, no coordination                     │
│  • Cons: Limited data types, metadata overhead                 │
│  • Use: Counters, sets, registers, simple maps                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Session Guarantee Implementation

```
┌─────────────────────────────────────────────────────────────────┐
│                 SESSION GUARANTEE IMPLEMENTATION                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  READ-YOUR-WRITES                                              │
│  ──────────────────                                            │
│  1. Client writes → gets version token (commit timestamp)      │
│  2. Client stores token in session                             │
│  3. Subsequent reads include token                             │
│  4. Middleware routes to replica that has applied token        │
│  5. If no such replica: route to leader/primary                │
│                                                                 │
│  MONOTONIC READS                                               │
│  ──────────────────                                            │
│  1. Client reads → gets version token                          │
│  2. Client stores token in session                             │
│  3. Subsequent reads include token                             │
│  4. Middleware ensures replica version >= token                │
│  5. If not: wait or route to more current replica              │
│                                                                 │
│  MONOTONIC WRITES                                              │
│  ──────────────────                                            │
│  1. Client sends writes with session token                     │
│  2. Middleware routes all writes to same partition/leader      │
│  3. Ensures write order preserved                              │
│                                                                 │
│  WRITES-FOLLOW-READS                                           │
│  ─────────────────────                                         │
│  1. Client reads → gets version token                          │
│  2. Client writes → includes read token                        │
│  3. Middleware ensures write sees read's effects               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Concurrency Handling
- **CP Domains:** Single leader per partition, natural serialization
- **AP Domains:** Vector clocks detect concurrency, CRDTs auto-merge
- **Hybrid:** Per-operation routing to appropriate consistency path

### Consistency Model Enforcement

| Model | Enforcement Mechanism |
|-------|----------------------|
| **Linearizable** | Quorum reads (R+W>N), Leader reads, Lease reads |
| **Sequential** | Single leader, total order broadcast |
| **Causal** | Vector clocks, dependency tracking |
| **Read-your-writes** | Session tokens, sticky routing to leader |
| **Monotonic reads** | Session tokens, version checks |
| **Eventual** | Any replica, async replication |

### Failure Scenarios

| Failure | CP Domain Behavior | AP Domain Behavior |
|---------|-------------------|-------------------|
| **Network Partition** | Minority: reject writes, serve reads (if configured) | Both sides: accept reads/writes |
| **Replica Lag** | Reads wait for quorum or go to leader | Reads from local replica (stale) |
| **Leader Failure** | New election (Raft/Paxos), brief unavailability | No leader concept, continue |
| **Clock Skew** | Logical clocks (terms), not wall time | HLC for LWW, vector clocks |
| **Data Corruption** | Checksums, quorum repair | Anti-entropy, Merkle trees |

### Bottleneck Analysis

| Bottleneck | Domain | Solution |
|------------|--------|----------|
| **Cross-region RTT** | CP (PC/EC) | Geo-partitioning, local leaders |
| **Quorum latency** | CP | 3 replicas in 1 region, async cross-region |
| **Conflict resolution** | AP | CRDTs for simple types, async merge for complex |
| **Session token propagation** | All | Client-side caching, middleware routing |
| **Policy distribution** | All | etcd watch, EventBridge fan-out |

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
- **Policy Store:** etcd cluster (3-5 nodes) or DynamoDB (infinite)
- **CP Databases:** Spanner (auto-sharding), CockroachDB (range partitioning)
- **AP Databases:** DynamoDB (partition splitting), Cassandra (token ring)
- **Middleware:** Stateless, horizontal behind ALB/NLB

### Load Balancing
- **CP Reads:** Route to leaseholder/leader (Spanner) or quorum
- **AP Reads:** Route to nearest replica (DynamoDB global tables)
- **Writes:** Route to partition leader (CP) or any replica (AP)

### Fault Tolerance
- **Policy Store:** 3-5 node etcd, survive (N-1)/2 failures
- **CP Databases:** Majority quorum, survive minority failure
- **AP Databases:** Hinted handoff, read repair, anti-entropy
- **Middleware:** Multi-AZ, health checks, graceful degradation

### Availability & Disaster Recovery
| Metric | CP Domain | AP Domain |
|--------|-----------|-----------|
| **Write Availability** | Majority partition only | All partitions |
| **Read Availability** | Majority (strong) / All (stale) | All partitions |
| **RPO** | 0 (synchronous) | Seconds-minutes (async) |
| **RTO** | < 30s (leader election) | < 10s (failover) |
| **Backup** | Continuous (Spanner) / Point-in-time | Continuous / On-demand |

### Performance Optimization
- **Read-your-writes:** Route writer to leader for 500ms after write
- **Monotonic reads:** Pin session to replica, track version
- **Batching:** Batch writes for AP domains
- **Caching:** Cache eventual-consistency reads with TTL
- **Connection pooling:** Reuse DB connections

## 9. Security & Data Protection

### Authentication
- **Policy API:** IAM, OIDC, mTLS
- **Database:** IAM authentication (DynamoDB, Spanner), Certificates (CockroachDB, Cassandra)

### Authorization
- **Policy Management:** `consistency:admin`, `consistency:read`
- **Data Access:** Per-domain IAM policies
- **Consistency Override:** Require `consistency:override` for manual consistency changes

### Data Encryption
| Data | At Rest | In Transit |
|------|---------|------------|
| **Policies** | KMS (DynamoDB/etcd) | TLS 1.3 |
| **CP Data** | KMS (Spanner/CockroachDB) | TLS 1.3 |
| **AP Data** | KMS (DynamoDB/Cassandra) | TLS 1.3 |
| **Session Tokens** | In-memory only | TLS 1.3 |

### Audit Logging
- All policy changes → CloudTrail
- Consistency violations → Security Lake
- Access patterns → CloudWatch Logs

## 10. Observability & Operations

### Metrics
| Metric | Type | Alert Threshold |
|--------|------|-----------------|
| `consistency_violations_total` | Counter | > 0 (CRITICAL) |
| `replication_lag_ms` | Gauge/Histogram | p99 > staleness_budget |
| `policy_compliance_rate` | Gauge | < 99.9% |
| `cross_region_rtt_ms` | Histogram | p99 > 200ms |
| `quorum_write_latency_ms` | Histogram | p99 > 100ms |
| `conflict_rate` | Counter | > 1% of writes |
| `session_token_errors` | Counter | > 0.1% |

### Logging
- **Structured:** JSON with domain, operation, consistency_model, latency
- **Correlation:** Trace ID across SDK → Middleware → DB
- **Sampling:** 100% for violations, 10% for normal

### Distributed Tracing
- **Spans:** Policy lookup, routing, DB call, replication
- **Attributes:** domain, consistency_model, cap_choice, pacelc_choice
- **Sampling:** 100% for CP, 10% for AP

### Alerting
| Alert | Condition | Severity |
|-------|-----------|----------|
| `ConsistencyViolation` | Any violation detected | Critical |
| `ReplicationLagExceeded` | Lag > staleness budget for 5m | Warning |
| `PolicyNonCompliant` | Operation used wrong consistency | Warning |
| `PartitionDetected` | Network partition > 30s | Critical |
| `ConflictRateHigh` | Conflicts > 5% of writes | Warning |

### Operational Recovery
| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **Stale Read (CP)** | Check replication lag, quorum health | Failover to leader, investigate lag |
| **Lost Write (AP)** | Check conflict resolution, vector clocks | Replay from source, fix merge logic |
| **Partition** | Check network, AZ health | Wait for heal, verify conflict resolution |
| **Policy Drift** | Compare SDK config vs Policy Store | Restart SDK, force config refresh |

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale | Alternatives Rejected |
|----------|--------|-----------|----------------------|
| **Per-Domain Policies** | Separate policy per data domain | Different data has different requirements | Single policy for all (too rigid) |
| **CAP + PACELC** | Both frameworks together | CAP for failures, PACELC for normal ops | CAP only (misses daily latency cost) |
| **Hybrid Databases** | Use DynamoDB/CosmosDB for flexible domains | Per-operation consistency choice | Separate CP/AP clusters (operational burden) |
| **Session Tokens** | Version vectors / HLC | Read-your-writes without leader affinity | Sticky sessions (breaks on failover) |
| **Conflict Resolution** | Strategy per domain | Business logic determines best approach | One strategy for all (LWW loses data) |
| **Policy as Code** | Version-controlled, reviewed | Audit trail, rollback, CI/CD | Manual config (no history) |

### Alternatives Considered

| Alternative | Why Rejected |
|-------------|--------------|
| **Single Database for All** | No database excels at all consistency models |
| **Application-Level Only** | Inconsistent, hard to enforce, no central visibility |
| **Global Strong Consistency** | Prohibitive latency (150ms+ cross-region) |
| **Global Eventual Consistency** | Unacceptable for financial/inventory |
| **Custom Consensus** | High risk, use proven systems (Raft/Paxos) |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Policy Propagation Delay** | SDKs may have stale config | etcd watch + local cache, TTL |
| **Cross-Region Latency** | PC/EC domains pay 150ms+ | Geo-partitioning, local leaders |
| **Conflict Resolution Complexity** | AP domains need merge logic | CRDTs for simple, async for complex |
| **Session Token Management** | Client complexity | SDK handles automatically |
| **Operational Complexity** | Multiple DB types | Standardize on 2-3 databases |

### Future Improvements

| Improvement | Description | Effort |
|-------------|-------------|--------|
| **Automated Policy Recommendation** | ML-based from access patterns | High |
| **Consistency Testing Framework** | Chaos engineering for consistency | Medium |
| **Cross-Domain Transactions** | Saga orchestrator with consistency awareness | High |
| **Adaptive Consistency** | Dynamically adjust based on load/partition | High |
| **Formal Verification** | TLA+ models for critical domains | Medium |

---

## Optional Specialized Deep Dives

### Multi-tenancy
- **Policy Isolation:** Per-tenant policy namespace
- **Database Isolation:** Separate clusters or row-level security
- **Quota Management:** Per-tenant consistency budget

### Geo-distribution
- **Region-Local Leaders:** CP domains have leader per region
- **Async Cross-Region:** AP domains replicate async
- **Failover Policies:** Automatic vs manual per domain

### Event Sourcing / CDC
- **Policy Changes as Events:** Audit trail, replay capability
- **Consistency Violations as Events:** Downstream alerting
- **Replication Lag as Stream:** Real-time monitoring

### Cost Optimization
- **Right-Sizing:** CP databases for critical 10%, AP for 90%
- **Storage Tiering:** Hot (SSD) vs Cold (S3) for eventual data
- **Read Replicas:** Scale AP reads cheaply

### Deployment & Rollout
- **Canary Policies:** Gradual rollout with metrics validation
- **Rollback:** Previous policy version instant restore
- **Schema Evolution:** Backward-compatible policy schema

---

## Interview Summary

### Core Architectural Decisions
1. **Per-Domain Consistency Policies** - Not one-size-fits-all, each data domain chooses
2. **CAP + PACELC Together** - CAP for partition behavior, PACELC for daily latency cost
3. **Hybrid Database Strategy** - CP (Spanner/CockroachDB), AP (DynamoDB/Cassandra), Hybrid (DynamoDB/CosmosDB)
4. **Session Tokens for Guarantees** - Read-your-writes, monotonic reads without leader stickiness
5. **Conflict Resolution Per Domain** - LWW, Vector Clocks, App Merge, CRDTs as appropriate

### Biggest Technical Challenges
1. **Choosing Right Model Per Domain** - Solved by decision framework tied to business impact
2. **Cross-Region Latency vs Consistency** - Solved by geo-partitioning, local leaders for CP
3. **Conflict Resolution in AP** - Solved by CRDTs for simple, vector clocks + app merge for complex
4. **Session Guarantees at Scale** - Solved by version tokens + middleware routing
5. **Policy Distribution & Enforcement** - Solved by etcd watch + SDK/middleware integration

### Key Trade-offs
| Sacrificed | Gained |
|------------|--------|
| **Operational Simplicity** | Correct consistency per domain |
| **Cross-Region Write Latency (CP)** | Linearizable guarantees where needed |
| **Immediate Consistency (AP)** | High availability, low latency |
| **Single Database** | Right tool for each job |

### Potential Follow-up Questions
1. **How do you handle a domain that needs both CP and AP behavior?**
2. **Design the version token format for session guarantees.**
3. **How does the middleware route requests without adding latency?**
4. **What happens when a CP domain's majority partition loses quorum?**
5. **How do you test consistency guarantees in CI/CD?**
6. **Design the conflict resolution for a shopping cart with vector clocks.**
7. **How do you migrate a domain from AP to CP (or vice versa)?**
8. **What metrics prove the system meets its consistency SLAs?**