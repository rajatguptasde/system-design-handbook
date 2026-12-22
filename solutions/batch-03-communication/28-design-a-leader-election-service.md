# System Design: Leader Election Service

## 1. Problem Understanding

### Problem Statement
Design a leader election service that allows a group of distributed nodes to elect a single leader for coordination tasks. The service must handle leader failures gracefully, prevent split-brain scenarios, and provide fast failover. This is a fundamental building block for distributed systems (e.g., Kafka partition leaders, database primaries, cron job coordinators, distributed locks).

### Clarifying Questions
- **What is the scope of leadership?** Single leader for entire cluster, or one leader per partition/shard?
- **What is the expected cluster size?** 3-5 nodes (typical), or hundreds?
- **What are the latency requirements for failover?** Sub-second (Raft/etcd), seconds (ZooKeeper), or minutes (lease-based)?
- **Is this a standalone service or embedded?** Standalone coordination service (like etcd/ZooKeeper) or library embedded in application?
- **What consistency model?** Strong consistency (linearizable) or eventual?
- **Do we need fencing tokens?** Yes, to prevent zombie leader writes.
- **What is the deployment environment?** On-premises, single cloud, multi-cloud?
- **What is the read/write pattern?** Mostly reads (leader lookup), infrequent writes (elections)?

### Scope & Assumptions
- **In Scope:** Leader election algorithm, failure detection, failover, fencing tokens, client API, cluster membership changes, multi-datacenter support
- **Out of Scope:** Data storage (separate KV store), application-level coordination logic, service mesh integration
- **Assumptions:** 
  - Nodes can communicate over reliable network (with partitions possible)
  - Clocks have bounded drift (for lease-based approaches)
  - Majority quorum available for safety
  - Client applications can tolerate brief unavailability during failover

### Actors / User Roles
- **Candidate Nodes:** Participate in election, become leader or follower
- **Leader Node:** Performs coordination tasks, sends heartbeats
- **Follower Nodes:** Monitor leader health, participate in elections
- **Client Applications:** Discover current leader, subscribe to leadership changes
- **Cluster Operator:** Manage cluster membership, monitor health

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Elect exactly one leader from a group of candidates | P0 |
| FR2 | Detect leader failure within configurable timeout | P0 |
| FR3 | Trigger new election automatically on leader failure | P0 |
| FR4 | Prevent split-brain (two leaders simultaneously) | P0 |
| FR5 | Provide fencing tokens to prevent zombie leader writes | P0 |
| FR6 | Allow clients to discover current leader | P0 |
| FR7 | Notify clients of leadership changes (watch/callback) | P1 |
| FR8 | Support dynamic cluster membership (add/remove nodes) | P1 |
| FR9 | Support leadership transfer (graceful handoff) | P1 |
| FR10 | Provide leadership lease with TTL | P1 |
| FR11 | Support multi-datacenter / geo-distributed clusters | P2 |
| FR12 | Expose metrics for monitoring (election count, failover time) | P1 |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Availability** | Service uptime | 99.99% (with 3+ nodes) |
| **Latency** | Leader discovery (read) | < 10ms (local), < 50ms (cross-AZ) |
| **Latency** | Failover time (leader crash to new leader) | < 500ms (Raft), < 2s (ZooKeeper) |
| **Latency** | Election time (no leader) | < 1s (typical) |
| **Consistency** | Linearizable leader state | Strong (majority quorum) |
| **Scalability** | Cluster size | 3-7 nodes (single group), 1000s (partitioned) |
| **Scalability** | Client connections | 10,000+ concurrent watchers |
| **Durability** | Election log retention | 7 days (configurable) |
| **Recovery** | RTO (cluster) | < 30 seconds |
| **Recovery** | RPO (leadership state) | 0 (committed entries) |

### Out of Scope
- Application data storage (use separate KV store)
- Complex workflow orchestration (use Step Functions/Temporal)
- Cross-region synchronous replication (async only)
- Byzantine fault tolerance (assume crash-stop model)

## 3. Capacity Estimation

### Cluster Sizing
| Metric | Value | Derivation |
|--------|-------|------------|
| **Typical Cluster Size** | 3 or 5 nodes | Majority quorum: 3 survives 1 failure, 5 survives 2 |
| **Max Cluster Size** | 7 nodes | Larger = slower writes, no availability gain |
| **Partitioned Groups** | 100s-1000s | One leader per partition (Kafka-style) |

### Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Leader Heartbeats** | 10-100 Hz | Every 10-100ms per follower |
| **Client Watch Requests** | 1000-10000/sec | Long-polling, one per client |
| **Election Frequency** | < 1/hour (stable) | Network issues, deployments, GC pauses |
| **Leadership Changes/Day** | 10-100 | Planned + unplanned |
| **Write Throughput (Elections)** | < 100 writes/sec | Only during elections |

### Storage Estimation
| Component | Size | Retention |
|-----------|------|-----------|
| **Election Log (Raft)** | ~1 MB/day | 7 days = 7 MB |
| **Cluster State** | < 1 KB | In-memory + snapshot |
| **Client Sessions** | ~1 KB/session | TTL-based cleanup |
| **Snapshots** | ~10 MB | Daily, keep 7 |

### Bandwidth Estimation
- **Heartbeat Traffic:** 5 nodes × 10 Hz × 200 bytes = 10 KB/sec
- **Client Watches:** 5000 clients × 50 bytes = 250 KB/sec
- **Election Messages:** Negligible (< 1 KB/election)
- **Cross-AZ Replication:** ~1 MB/sec (log replication)

### Key Observations
1. **Read-heavy workload** - Leader discovery dominates, optimize for fast reads
2. **Small messages** - Heartbeats and votes are tiny, network not bottleneck
3. **Infrequent elections** - Stability is normal, optimize for steady state
4. **Quorum writes** - Write latency = RTT to majority, deploy in single AZ for speed
5. **Watch scalability** - Use long-polling or server-sent events, not polling

## 4. API Design

### Core API (gRPC/HTTP)

#### Leader Election
```protobuf
// Elect for leadership in a group
rpc Campaign(CampaignRequest) returns (CampaignResponse);
rpc Resign(ResignRequest) returns (ResignResponse);

// CampaignRequest
message CampaignRequest {
  string group = 1;           // Election group name
  string candidate_id = 2;    // Unique candidate identifier
  int32 priority = 3;         // Optional priority (higher wins)
  bytes metadata = 4;         // Application-specific data
  int64 lease_ttl_ms = 5;     // Leadership lease TTL
}

// CampaignResponse
message CampaignResponse {
  bool elected = 1;           // True if this candidate won
  string leader_id = 2;       // Current leader ID
  int64 term = 3;             // Election term/epoch
  bytes fence_token = 4;      // Fencing token for this leadership
  int64 lease_expires_at = 5; // Lease expiration timestamp
}
```

#### Leader Discovery
```protobuf
// Get current leader
rpc GetLeader(GetLeaderRequest) returns (GetLeaderResponse);

// Watch for leadership changes
rpc WatchLeader(WatchLeaderRequest) returns (stream WatchLeaderResponse);

message GetLeaderRequest {
  string group = 1;
}

message GetLeaderResponse {
  string leader_id = 1;
  int64 term = 2;
  bytes fence_token = 3;
  int64 lease_expires_at = 4;
  bool has_leader = 5;
}

message WatchLeaderRequest {
  string group = 1;
  int64 start_term = 2;  // Optional: watch from specific term
}

message WatchLeaderResponse {
  string leader_id = 1;
  int64 term = 2;
  bytes fence_token = 3;
  EventType event = 4;  // LEADER_ELECTED, LEADER_CHANGED, LEADER_LOST
}
```

#### Cluster Management
```protobuf
// Add/remove cluster members (admin)
rpc AddMember(AddMemberRequest) returns (AddMemberResponse);
rpc RemoveMember(RemoveMemberRequest) returns (RemoveMemberResponse);
rpc GetClusterStatus(GetClusterStatusRequest) returns (GetClusterStatusResponse);

// Transfer leadership gracefully
rpc TransferLeadership(TransferLeadershipRequest) returns (TransferLeadershipResponse);
```

### REST API (Alternative)
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/election/{group}/campaign` | Campaign for leadership |
| `DELETE` | `/v1/election/{group}/resign` | Resign leadership |
| `GET` | `/v1/election/{group}/leader` | Get current leader |
| `GET` | `/v1/election/{group}/leader?watch=true` | Watch leader changes (SSE) |
| `POST` | `/v1/election/{group}/transfer` | Transfer leadership |
| `GET` | `/v1/cluster/status` | Cluster health status |
| `POST` | `/v1/cluster/members` | Add member |
| `DELETE` | `/v1/cluster/members/{id}` | Remove member |

### Authentication / Authorization
- **Node-to-Node:** mTLS with certificate rotation, or shared secret
- **Client-to-Service:** JWT/OIDC, API keys, or mTLS
- **Authorization:** RBAC - `leader-election.campaign`, `leader-election.read`, `leader-election.admin`

### Error Handling
| Error Code | HTTP Status | Description | Retryable |
|------------|-------------|-------------|-----------|
| `NOT_LEADER` | 409 | Request requires leadership | Yes (redirect to leader) |
| `ELECTION_IN_PROGRESS` | 409 | Election ongoing, try later | Yes (backoff) |
| `LEASE_EXPIRED` | 410 | Leadership lease expired | Yes (re-campaign) |
| `QUORUM_LOST` | 503 | Cannot achieve majority | No (cluster issue) |
| `INVALID_FENCE_TOKEN` | 400 | Fencing token rejected | No (logic error) |
| `MEMBER_NOT_FOUND` | 404 | Node not in cluster | No |

## 5. Data Model & Database Design

### Core Entities

#### Election Group
| Field | Type | Description |
|-------|------|-------------|
| `GroupID` | String (PK) | Unique group identifier |
| `Name` | String | Human-readable name |
| `Description` | String | Purpose of this election group |
| `Config` | Object | Election config (timeouts, priorities) |
| `CreatedAt` | Timestamp | |
| `UpdatedAt` | Timestamp | |

#### Cluster Member (Node)
| Field | Type | Description |
|-------|------|-------------|
| `MemberID` | String (PK) | Unique node identifier |
| `GroupID` | String (FK) | Election group |
| `Endpoint` | String | gRPC/HTTP endpoint |
| `Priority` | Integer | Election priority (default 100) |
| `Status` | Enum | `ACTIVE`, `INACTIVE`, `REMOVING` |
| `JoinedAt` | Timestamp | |
| `LastHeartbeat` | Timestamp | |
| `Metadata` | Map | Labels, zone, version |

#### Leadership State (Raft Log Entry)
| Field | Type | Description |
|-------|------|-------------|
| `Term` | Integer (PK) | Election term/epoch |
| `GroupID` | String | Election group |
| `LeaderID` | String | Elected leader |
| `VoteCount` | Integer | Votes received |
| `FenceToken` | Bytes | Monotonically increasing token |
| `LeaseExpiresAt` | Timestamp | Leadership lease expiration |
| `ElectedAt` | Timestamp | |
| `Config` | Object | Cluster config at election time |

#### Client Session
| Field | Type | Description |
|-------|------|-------------|
| `SessionID` | String (PK) | Unique session |
| `ClientID` | String | Application identifier |
| `GroupID` | String | Watched group |
| `WatchTerm` | Integer | Last known term |
| `CreatedAt` | Timestamp | |
| `ExpiresAt` | Timestamp | TTL for cleanup |
| `NotifyEndpoint` | String | Webhook/SSE endpoint |

### Database Selection
| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Raft Log / Election State** | **Embedded (etcd/Raft)** | Consensus requires log replication, not external DB |
| **Cluster Membership** | **Embedded (etcd/Raft)** | Part of consensus state machine |
| **Client Sessions** | **Redis / In-Memory** | Ephemeral, high churn, TTL-based |
| **Metrics/History** | **TimescaleDB / ClickHouse** | Time-series, analytical queries |
| **Audit Log** | **CloudWatch / Elasticsearch** | Compliance, debugging |

### Schema Design (etcd/Raft State Machine)

#### Key Structure in etcd
```
/election/{group}/
  config                    # Group configuration (JSON)
  leader                    # Current leader info (JSON)
  term                      # Current term (integer)
  fence_token               # Current fence token (bytes)
  members/
    {member_id}             # Member info (JSON)
  candidates/
    {member_id}             # Campaign metadata (JSON)
  votes/
    {term}/{member_id}      # Vote records (for debugging)
  sessions/
    {session_id}            # Client watch sessions
```

#### Leadership Value (JSON)
```json
{
  "leader_id": "node-3",
  "term": 42,
  "fence_token": "base64-encoded-token",
  "lease_expires_at": "2024-01-15T10:30:00Z",
  "elected_at": "2024-01-15T10:29:55Z",
  "config_hash": "sha256-of-cluster-config"
}
```

### Indexing Strategy
- **Primary:** etcd's B-tree on key prefix (`/election/{group}/`)
- **Leader Lookup:** Direct key read `/election/{group}/leader` (O(log n))
- **Member List:** Prefix scan `/election/{group}/members/`
- **Watch:** etcd's watch mechanism (efficient, no polling)

### Partitioning / Sharding
- **Single Group:** No partitioning, all state in one Raft group (3-5 nodes)
- **Multiple Groups:** Each group independent Raft cluster
- **Partitioned Leadership:** One group per partition (e.g., `/election/partition-{0..99}`)
- **Cross-Group Coordination:** Separate meta-group for cluster-wide decisions

### Data Lifecycle
- **Election Log:** Retain 7 days, compact via snapshots daily
- **Client Sessions:** TTL 5 minutes, auto-cleanup on disconnect
- **Member Records:** Retain until explicit removal
- **Snapshots:** Daily, keep 7, trigger at 10k log entries

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    subgraph Clients["Client Applications"]
        App1[App Instance 1]
        App2[App Instance 2]
        App3[App Instance N]
    end

    subgraph LeaderElection["Leader Election Service Cluster"]
        subgraph Node1["Node 1"]
            Raft1[Raft Node]
            State1[State Machine]
            API1[API Server]
        end
        
        subgraph Node2["Node 2"]
            Raft2[Raft Node]
            State2[State Machine]
            API2[API Server]
        end
        
        subgraph Node3["Node 3"]
            Raft3[Raft Node]
            State3[State Machine]
            API3[API Server]
        end
        
        subgraph NodeN["Node N (Optional)"]
            RaftN[Raft Node]
            StateN[State Machine]
            APIN[API Server]
        end
    end

    subgraph Storage["Persistent Storage"]
        WAL[(Write-Ahead Log)]
        Snapshots[(Snapshots)]
    end

    subgraph Observability["Observability"]
        Metrics[Metrics Collector]
        Logs[Log Aggregator]
        Traces[Trace Collector]
    end

    App1 -->|Campaign / Watch| API1
    App2 -->|Campaign / Watch| API2
    App3 -->|Campaign / Watch| API3
    
    API1 --> Raft1
    API2 --> Raft2
    API3 --> Raft3
    APIN --> RaftN
    
    Raft1 <-->|Replicate Log| Raft2
    Raft2 <-->|Replicate Log| Raft3
    Raft3 <-->|Replicate Log| RaftN
    
    Raft1 --> State1
    Raft2 --> State2
    Raft3 --> State3
    RaftN --> StateN
    
    State1 --> WAL
    State2 --> WAL
    State3 --> WAL
    StateN --> WAL
    
    State1 --> Snapshots
    State2 --> Snapshots
    State3 --> Snapshots
    StateN --> Snapshots
    
    Raft1 --> Metrics
    Raft2 --> Metrics
    Raft3 --> Metrics
    RaftN --> Metrics
```

### Architecture Diagram (AWS-Specific)

```mermaid
graph TB
    subgraph Clients["Client Applications"]
        EC2[EC2 / ECS Tasks]
        Lambda[AWS Lambda]
        K8s[EKS Pods]
        Ext[External Clients]
    end

    subgraph Network["Networking"]
        NLB[Network Load Balancer<br/>Cross-Zone Enabled]
        VPC[VPC<br/>Private Subnets]
        VPCE[VPC Endpoints<br/>PrivateLink]
    end

    subgraph LeaderElection["Leader Election Service (etcd/Raft)"]
        subgraph AZ1["Availability Zone A"]
            Node1[etcd Node 1<br/>EC2 / ECS Fargate]
            EBS1[(EBS gp3<br/>WAL + Snapshots)]
        end
        
        subgraph AZ2["Availability Zone B"]
            Node2[etcd Node 2<br/>EC2 / ECS Fargate]
            EBS2[(EBS gp3<br/>WAL + Snapshots)]
        end
        
        subgraph AZ3["Availability Zone C"]
            Node3[etcd Node 3<br/>EC2 / ECS Fargate]
            EBS3[(EBS gp3<br/>WAL + Snapshots)]
        end
    end

    subgraph ManagedOption["Managed Alternative"]
        MSK[Amazon MSK<br/>KRaft Mode]
        ZK[Amazon Managed<br/>ZooKeeper (Preview)]
    end

    subgraph Observability["Observability"]
        CW[CloudWatch<br/>Metrics + Logs]
        XRay[AWS X-Ray<br/>Distributed Tracing]
        AMP[Amazon Managed<br/>Prometheus/Grafana]
    end

    subgraph Security["Security"]
        ACM[ACM Certificates<br/>mTLS]
        KMS[KMS<br/>Encryption at Rest]
        IAM[IAM Roles<br/>Fine-Grained Access]
        SG[Security Groups<br/>Node-to-Node]
    end

    subgraph Config["Configuration"]
        SSM[Parameter Store<br/>Cluster Config]
        Secrets[Secrets Manager<br/>Certs, Tokens]
    end

    %% Connections
    EC2 --> NLB
    Lambda --> NLB
    K8s --> NLB
    Ext --> VPCE
    
    NLB --> Node1
    NLB --> Node2
    NLB --> Node3
    
    Node1 <-->|Raft Replication<br/>gRPC/mTLS| Node2
    Node2 <-->|Raft Replication<br/>gRPC/mTLS| Node3
    Node3 <-->|Raft Replication<br/>gRPC/mTLS| Node1
    
    Node1 --> EBS1
    Node2 --> EBS2
    Node3 --> EBS3
    
    Node1 --> CW
    Node2 --> CW
    Node3 --> CW
    
    Node1 --> XRay
    Node2 --> XRay
    Node3 --> XRay
    
    Node1 --> AMP
    Node2 --> AMP
    Node3 --> AMP
    
    Node1 -.->|mTLS| ACM
    Node2 -.->|mTLS| ACM
    Node3 -.->|mTLS| ACM
    
    EBS1 -.->|Encryption| KMS
    EBS2 -.->|Encryption| KMS
    EBS3 -.->|Encryption| KMS
    
    Node1 -.->|IAM| IAM
    Node2 -.->|IAM| IAM
    Node3 -.->|IAM| IAM
    
    Node1 -.->|SG| SG
    Node2 -.->|SG| SG
    Node3 -.->|SG| SG
    
    Node1 -.->|Config| SSM
    Node2 -.->|Config| SSM
    Node3 -.->|Config| SSM
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|---------------|------------|
| **Raft Node** | Consensus protocol (leader election, log replication) | etcd Raft library / bbolt |
| **State Machine** | Apply committed log entries, maintain leadership state | Go struct + serialization |
| **API Server** | gRPC/HTTP endpoints for campaign, watch, discover | gRPC-Gateway, Chi/Chi |
| **WAL** | Durable log storage, crash recovery | bbolt / custom WAL |
| **Snapshotter** | Periodic state snapshots for log compaction | etcd snapshotting |
| **Client Watch Manager** | Manage long-polling/SSE watchers, notify on changes | In-memory + etcd watch |
| **Cluster Membership** | Joint consensus for member changes | Raft membership changes |
| **Lease Manager** | Leadership lease renewal, expiration detection | Background goroutine |
| **Metrics Exporter** | Prometheus metrics for election, latency, health | Prometheus client |

### Communication Patterns

| Interaction | Pattern | Protocol | Latency Target |
|-------------|---------|----------|----------------|
| Client → API | Sync RPC | gRPC / HTTP | < 10ms |
| Client → Watch | Async Stream | gRPC Stream / SSE | Push-based |
| Node ↔ Node (Raft) | Sync RPC | gRPC (mTLS) | < 5ms (same AZ) |
| Leader → Followers (Heartbeat) | Async Push | gRPC Stream | 10-100ms interval |
| Log Replication | Sync RPC | gRPC | < 10ms (majority) |
| Snapshot Transfer | Async Stream | gRPC | Background |

### Request / Data Flow

#### Campaign Flow (Node becomes Candidate)
```
1. Node calls Campaign(group, candidate_id, priority)
2. API Server: Validate candidate is cluster member
3. State Machine: Check if election needed (no leader or lease expired)
4. If needed: Increment term, become Candidate
5. Candidate: Send RequestVote to all nodes (including self)
6. Followers: Grant vote if:
   - Term >= current term
   - Not voted for another candidate this term
   - Candidate's log >= follower's log (election restriction)
7. Candidate: Collect votes, if majority → become Leader
8. Leader: 
   - Initialize lease timer
   - Send AppendEntries (heartbeat) to all followers
   - Write Leadership entry to log (with fence token)
9. On commit: Update /leader key, notify watchers
10. Return CampaignResponse with fence_token
```

#### Leader Heartbeat / Failure Detection
```
1. Leader: Send AppendEntries (empty) every heartbeat_interval (50-100ms)
2. Followers: Reset election timer on valid AppendEntries
3. If no AppendEntries for election_timeout (150-300ms randomized):
   - Follower becomes Candidate
   - Increment term, start new election
4. New Leader elected (same as Campaign flow)
5. Old Leader: On receiving higher term, step down to Follower
```

#### Client Watch Flow
```
1. Client: WatchLeader(group, start_term=current)
2. API Server: Register watcher in WatchManager
3. WatchManager: 
   - If leader exists: Send current leader immediately
   - Store watcher with group + term
4. On Leadership Change (new term committed):
   - WatchManager: Find all watchers for group with term < new_term
   - Push WatchLeaderResponse to each watcher
   - Update watcher's term to new_term
5. Client: Receive update, update local cache, invoke callback
```

#### Graceful Leadership Transfer
```
1. Leader: Receive TransferLeadership(target_node)
2. Leader: Check target is up-to-date (log match)
3. Leader: Send TimeoutNow to target (request immediate election)
4. Target: Start election with higher priority
5. Target: Wins election (has all committed entries)
6. Old Leader: Steps down, becomes Follower
7. Clients: Notified of new leader via watch
```

### Technology Choices

| Layer | Choice | Rationale |
|-------|--------|-----------|
| **Consensus** | **Raft** | Understandable, strong safety, leader-based, widely implemented |
| **Alternative** | Paxos / Multi-Paxos | Rejected: Complex, harder to implement correctly |
| **Alternative** | ZAB (ZooKeeper) | Rejected: ZooKeeper-specific, less portable |
| **Log Storage** | **bbolt / BadgerDB** | Embedded, ACID, ordered iteration, Go-native |
| **Alternative** | RocksDB | Rejected: CGO dependency, more complex |
| **Transport** | **gRPC + mTLS** | HTTP/2, streaming, code generation, mutual auth |
| **Alternative** | Custom TCP | Rejected: Reinventing framing, serialization |
| **Service Discovery** | **etcd / Consul / Cloud Provider** | For client-to-node discovery |
| **Managed Option** | **etcd on EKS / MSK KRaft** | Operational simplicity |

## 7. Deep Dives & Critical Workflows

### Core Workflow: Leader Election (Raft)

```
┌─────────────────────────────────────────────────────────────────┐
│                    RAFT LEADER ELECTION                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  FOLLOWER                          CANDIDATE                    │
│  ────────                          ─────────                    │
│  1. Election timeout               1. Increment term            │
│     (randomized 150-300ms)            2. Vote for self          │
│     2. Become Candidate            3. Send RequestVote to all   │
│        ─────────────────────────────────────────►               │
│                                                                 │
│  FOLLOWER (receiving RequestVote)                              │
│  ────────────────────────────────                              │
│  3. If term > currentTerm:                                     │
│       Update term, become Follower                             │
│  4. If votedFor == null or candidateId:                        │
│       If candidateLog >= myLog (election restriction):         │
│           Grant vote                                           │
│           Reset election timer                                 │
│       ─────────────────────────────────────────►               │
│                                                                 │
│  CANDIDATE (collecting votes)                                  │
│  ─────────────────────────────                                  │
│  5. If majority votes received:                                │
│       Become LEADER                                            │
│       Send AppendEntries (heartbeat) to all                    │
│  6. If AppendEntries with higher term received:                │
│       Become Follower                                          │
│  7. If election timeout (no majority):                         │
│       Start new election (increment term)                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Core Workflow: Log Replication & Commit

```
Client          Leader                    Followers
  │                │                         │
  ├─ Write ───────►│                         │
  │                ├─ Append to local log    │
  │                ├─ Send AppendEntries ───►│
  │                │                    (parallel)
  │                │◄─ ACK ──────────────────┤
  │                │   (majority)            │
  │                ├─ Commit entry           │
  │                ├─ Apply to state machine │
  │                ├─ Reply Success ────────►│
  │                │                         │
  │                ├─ Next AppendEntries ───►│ (heartbeat)
  │                │    includes commitIndex │
  │                │◄─ ACK ──────────────────┤
  │                │    Followers commit     │
  │                │                         │
```

### Fencing Token Mechanism

```
┌─────────────────────────────────────────────────────────────────┐
│                    FENCING TOKEN FLOW                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  LEADER ELECTION                                                │
│  ─────────────                                                  │
│  1. New leader elected at Term T                               │
│  2. Generate fence_token = encode(T, sequence)                 │
│  3. Store in leadership record                                 │
│  4. Return to leader in CampaignResponse                       │
│                                                                 │
│  LEADER OPERATIONS                                              │
│  ────────────────                                               │
│  5. Leader includes fence_token in all coordinated writes      │
│  6. Downstream storage (DB, KV) checks:                        │
│       if token <= last_seen_token: REJECT (stale)              │
│       else: ACCEPT, last_seen_token = token                    │
│                                                                 │
│  ZOMBIE LEADER PREVENTION                                       │
│  ─────────────────────────                                      │
│  7. Old leader (Term T-1) wakes from GC pause                  │
│  8. Tries to write with old fence_token (T-1)                  │
│  9. Storage rejects: token T-1 < current T                     │
│  10. Old leader realizes it's deposed (or gets error)          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Cluster Membership Changes (Joint Consensus)

```
┌─────────────────────────────────────────────────────────────────┐
│                 JOINT CONSENSUS MEMBERSHIP CHANGE               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Current: [A, B, C]  →  Target: [A, B, C, D]                   │
│                                                                 │
│  Phase 1: Joint Consensus [A, B, C] ∪ [A, B, C, D]             │
│  ─────────────────────────────────────────────                  │
│  1. Leader proposes joint config: Cold ∪ Cnew                  │
│  2. Requires majority from BOTH old and new                    │
│  3. Once committed: both configs active                        │
│                                                                 │
│  Phase 2: New Config [A, B, C, D]                              │
│  ─────────────────────────────────                              │
│  4. Leader proposes Cnew only                                  │
│  5. Requires majority from new config only                     │
│  6. Once committed: old config retired                         │
│                                                                 │
│  Safety: No two majorities can decide independently            │
│  ─────────────────────────────────────────────                  │
│  • Any majority from Cold shares node with Cnew majority       │
│  • Prevents split-brain during transition                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Concurrency Handling
- **Single Leader:** All writes go through leader, natural serialization
- **Read Scaling:** Followers serve reads (stale by default), `ReadIndex` for linearizable reads
- **Watch Concurrency:** Lock-free watcher notification using channels/queues
- **Campaign Concurrency:** Multiple candidates handled by term-based voting

### Consistency Model
- **Leader State:** Linearizable (strong) - all reads go through Raft log
- **Follower Reads:** Eventual consistency (default), Linearizable with `ReadIndex`
- **Watch Notifications:** At-least-once delivery, ordered per group
- **Fencing Tokens:** Monotonic per term, provides linearizable write safety

### Caching Strategy
| Cache | Location | Invalidation |
|-------|----------|--------------|
| **Leader Identity** | Client SDK (in-memory) | Watch notification |
| **Cluster Config** | Client SDK | Watch on `/config` |
| **Member List** | API Server (in-memory) | Raft log apply |
| **Fence Tokens** | Downstream Storage | Token comparison |

### Asynchronous Processing
- **Log Replication:** Async to followers, sync wait for majority
- **Snapshot Creation:** Background, non-blocking
- **Watcher Notification:** Async fan-out, non-blocking
- **Metrics Collection:** Async push to Prometheus/CloudWatch

### Failure Scenarios

| Failure | Detection | Mitigation |
|---------|-----------|------------|
| **Leader Crash** | Followers: election timeout | New election, failover < 500ms |
| **Network Partition** | Quorum lost | Minority partition steps down, read-only |
| **Follower Lag** | Leader: replication lag metric | Throttle writes, alert, snapshot catch-up |
| **Disk Failure** | WAL write error | Node restart, replay from snapshot + WAL |
| **Clock Drift** | Lease expiration mismatch | Use logical time (terms), not wall clock |
| **GC Pause (Long)** | Missed heartbeats | Randomized election timeout, pre-vote |
| **Split Brain** | Two leaders same term | Impossible with Raft (majority required) |
| **Zombie Leader** | Fencing token check | Downstream rejects stale tokens |

### Bottleneck Analysis

| Bottleneck | Cause | Solution |
|------------|-------|----------|
| **Write Throughput** | Single leader, majority ack | Partition into multiple groups |
| **Cross-AZ Latency** | RTT for majority | Deploy in single AZ, async cross-region |
| **Large Cluster** | O(n) heartbeats, votes | Limit to 5-7 nodes, use partitioning |
| **Log Growth** | Unbounded log | Snapshots, compaction |
| **Watcher Storm** | Mass reconnection after outage | Exponential backoff, jitter |

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
- **Single Group:** Limited to 5-7 nodes (Raft majority)
- **Partitioned Groups:** 100s of independent Raft groups (one per partition/shard)
- **Read Scaling:** Add learner nodes (non-voting) for read replicas
- **Client Scaling:** Stateless API servers, NLB for load balancing

### Load Balancing
- **Client → API:** NLB (Layer 4) or ALB (Layer 7) with least connections
- **Node ↔ Node:** Direct gRPC connections, no load balancer
- **Cross-Group:** Client routes to correct group via partition key

### Fault Tolerance
- **Node Failure:** Survive (N-1)/2 failures (3 nodes → 1, 5 nodes → 2)
- **Network Partition:** Majority partition continues, minority read-only
- **Disk Failure:** Restore from snapshot + WAL, or rebuild from peers
- **AZ Failure:** Multi-AZ deployment, survive 1 AZ loss (3 AZs, 5 nodes)

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **Cluster Availability** | 99.99% | 5 nodes across 3 AZs |
| **Failover Time** | < 500ms | Randomized election timeout |
| **RTO** | < 30s | Auto-restart, snapshot restore |
| **RPO** | 0 | Synchronous replication to majority |
| **Backup** | Daily | Automated snapshots to S3 |
| **Cross-Region** | Async | Read replicas, manual failover |

### Performance Optimization
- **Batch Appends:** Batch multiple client writes per AppendEntries
- **Pipeline Replication:** Send next entries before previous ack
- **ReadIndex:** Linearizable reads without log commit
- **Lease Read:** Leader serves reads from memory with lease
- **Connection Pooling:** Reuse gRPC connections
- **Compression:** Snappy for log entries, snapshots

## 9. Security & Data Protection

### Authentication
- **Node-to-Node:** mTLS with SPIFFE/SPIRE or cert-manager
- **Client-to-Node:** mTLS, JWT, or API Keys
- **Certificate Rotation:** Automated (24h certs, 1h rotation)

### Authorization
- **RBAC Roles:**
  - `leader-election.admin`: Cluster management
  - `leader-election.campaign`: Campaign for leadership
  - `leader-election.read`: Read leader, watch
- **Per-Group Policies:** Restrict groups to namespaces/teams

### Data Encryption
| Data | At Rest | In Transit |
|------|---------|------------|
| **Raft Log (WAL)** | EBS Encryption (KMS) | mTLS (TLS 1.3) |
| **Snapshots** | S3 SSE-KMS | TLS 1.3 |
| **Client Traffic** | N/A | mTLS / TLS 1.3 |
| **Secrets (Certs)** | Secrets Manager | TLS 1.3 |

### Audit Logging
- **All Mutations:** Campaign, Resign, Membership changes → CloudTrail
- **Leadership Changes:** Term, LeaderID, FenceToken → Audit log
- **Access Logs:** API requests with identity → CloudWatch Logs

## 10. Observability & Operations

### Metrics
| Metric | Type | Description | Alert Threshold |
|--------|------|-------------|-----------------|
| `raft_leader_changes_total` | Counter | Leadership changes | > 10/hour |
| `raft_election_duration_seconds` | Histogram | Election latency | p99 > 1s |
| `raft_commit_duration_seconds` | Histogram | Log commit latency | p99 > 100ms |
| `raft_replication_lag` | Gauge | Follower lag (entries) | > 1000 |
| `raft_leader_heartbeat_interval` | Gauge | Heartbeat interval | > 2x configured |
| `raft_node_status` | Gauge | 1=Leader, 0=Follower | Not 1 for > 30s |
| `client_watchers_active` | Gauge | Active watchers | > 10000 |
| `client_watch_notifications_total` | Counter | Watch notifications | - |

### Logging
- **Structured JSON:** timestamp, level, node_id, term, event
- **Key Events:** Election start/win/lose, leadership change, membership change
- **Correlation:** Request ID propagated through Raft messages
- **Destinations:** CloudWatch Logs, Loki, Elasticsearch

### Distributed Tracing
- **Trace Context:** W3C TraceContext headers on gRPC
- **Spans:** Campaign, RequestVote, AppendEntries, Apply
- **Attributes:** term, group, candidate_id, vote_granted
- **Sampling:** 10% default, 100% for errors

### Alerting
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `NoLeader` | No leader for > 10s | Critical | Check quorum, network |
| `HighElectionRate` | > 5 elections/min | Warning | Check GC, network, disk |
| `ReplicationLag` | Lag > 10000 entries | Warning | Check follower health |
| `QuorumLost` | < Majority nodes up | Critical | Restart nodes, check AZ |
| `DiskSpaceLow` | > 80% WAL disk | Warning | Compact, increase disk |

### Operational Recovery
| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **No Leader** | Check node status, network, quorum | Restart minority, verify connectivity |
| **Frequent Elections** | Check GC pauses, disk latency, network | Tune timeouts, fix underlying issue |
| **Follower Stuck** | Check replication lag, snapshots | Force snapshot, restart follower |
| **Corrupted WAL** | Checksum errors on restart | Restore from snapshot + peer |
| **Split Brain (Impossible)** | Two leaders same term | Verify Raft implementation |

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale | Alternatives Rejected |
|----------|--------|-----------|----------------------|
| **Consensus Algorithm** | **Raft** | Understandable, leader-based, strong safety, wide adoption | Paxos (complex), ZAB (ZooKeeper-specific) |
| **Log Storage** | **bbolt (embedded)** | ACID, ordered, Go-native, no separate process | RocksDB (CGO), SQLite (not optimized for WAL) |
| **Transport** | **gRPC + mTLS** | HTTP/2, streaming, codegen, mutual auth | Custom TCP (reinvent), REST (no streaming) |
| **Failure Detection** | **Randomized Election Timeout** | Prevents split vote, tunable | Fixed timeout (split vote), Lease (clock dependency) |
| **Fencing** | **Monotonic Fence Tokens** | Prevents zombie leader, storage-enforced | Lease-only (clock drift), No fencing (unsafe) |
| **Membership Changes** | **Joint Consensus** | Safe, no split-brain during transition | Single-step (unsafe), External coordinator |
| **Read Scaling** | **Follower Reads + ReadIndex** | Linearizable option, scales reads | Leader-only (bottleneck), Stale-only (inconsistent) |

### Alternatives Considered

| Alternative | Why Rejected |
|-------------|--------------|
| **ZooKeeper** | Operational complexity, Java, ZAB protocol, 1MB value limit |
| **Consul** | Heavier, Serf gossip adds complexity, Raft only for KV |
| **etcd (Direct Use)** | Valid option! This design IS essentially etcd. Use etcd directly if it fits. |
| **Database-Based (SELECT FOR UPDATE)** | No fencing, split-brain risk, not designed for coordination |
| **Lock Service (Chubby-style)** | Coarse locks, not for fine-grained leadership |
| **Custom Raft Implementation** | High risk, use proven library (etcd-raft, hashicorp/raft) |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Single Leader Write Throughput** | ~10K writes/sec max | Partition into multiple groups |
| **Cluster Size Limit** | 7 nodes max (practical) | Partition, not scale single group |
| **Cross-Region Latency** | RTT for majority | Single-region clusters, async replication |
| **No Byzantine Tolerance** | Malicious nodes break safety | Assume trusted network, mTLS |
| **Log Compaction Pause** | Large snapshots block | Incremental snapshots, background |

### Future Improvements

| Improvement | Description | Effort |
|-------------|-------------|--------|
| **Pre-Vote** | Prevents disrupted leader on network partition | Low |
| **Learner Nodes** | Non-voting read replicas for scale | Medium |
| **Multi-Region Raft** | Async replication with witness | High |
| **WASM State Machine** | Pluggable application logic | High |
| **Automatic Partitioning** | Split/merge groups by load | High |

---

## Optional Specialized Deep Dives

### Multi-tenancy
- **Group Isolation:** Each tenant gets own election group(s)
- **Resource Quotas:** Max groups, max watchers per tenant
- **Network Isolation:** Separate VPC / security groups per tenant
- **Data Isolation:** Separate etcd clusters or namespaced keys

### Geo-distribution
- **Active-Passive:** Primary region (Raft), standby region (async replica)
- **Active-Active (Advanced):** Multi-region Raft with witness nodes
- **Client Routing:** Route to nearest region, failover on leader loss
- **Data Residency:** Keep leadership logs in-region

### Event Sourcing / CDC
- **Leadership Log as Event Stream:** Every leadership change = event
- **Downstream Consumers:** Replicate leadership changes to Kafka
- **Replay Capability:** Rebuild state from leadership log
- **Audit Trail:** Complete history of all leadership transitions

### Cost Optimization
- **Right-Sizing:** 3 nodes for dev, 5 for prod
- **Spot Instances:** For follower nodes (with graceful drain)
- **Managed Service:** etcd on EKS / MSK KRaft reduces ops cost
- **Storage:** gp3 EBS, S3 for snapshots, lifecycle policies

### Deployment & Rollback
- **Blue/Green:** Deploy new version to subset, verify, switch
- **Rolling Restart:** One node at a time, wait for catch-up
- **Config Changes:** Dynamic via Raft (timeouts, priorities)
- **Rollback:** Previous binary + snapshot restore

---

## Interview Summary

### Core Architectural Decisions
1. **Raft Consensus** - Understandable, leader-based, strong safety guarantees
2. **Fencing Tokens** - Monotonic per term, enforced by downstream storage
3. **Randomized Election Timeout** - Prevents split votes, tunable failover time
4. **Joint Consensus Membership** - Safe cluster changes without split-brain
5. **Embedded Log Storage (bbolt)** - ACID, ordered, no external dependency

### Biggest Technical Challenges
1. **Split-Brain Prevention** - Solved by majority quorum + fencing tokens
2. **Fast Failover vs False Failovers** - Solved by randomized timeouts (150-300ms)
3. **Zombie Leader** - Solved by fence tokens checked at storage layer
4. **Cluster Membership Changes** - Solved by joint consensus (two-phase)
5. **Watch Scalability** - Solved by long-polling/SSE, not polling

### Key Trade-offs
| Sacrificed | Gained |
|------------|--------|
| **Write Throughput (Single Leader)** | Strong consistency, simple reasoning |
| **Cluster Size (Max 7)** | Fast elections, low latency |
| **Cross-Region Sync** | Low latency, high availability in region |
| **Clock Independence** | Logical time (terms) instead of wall clocks |

### Potential Follow-up Questions
1. **How does Raft handle network partitions?**
2. **Explain the election restriction - why must candidate log be up-to-date?**
3. **How do you implement linearizable reads from followers?**
5. **What happens during a joint consensus membership change if leader fails?**
6. **How does pre-vote prevent unnecessary elections?**
7. **Design the client SDK for leader discovery with caching.**
8. **How would you add support for leadership priorities/weights?**