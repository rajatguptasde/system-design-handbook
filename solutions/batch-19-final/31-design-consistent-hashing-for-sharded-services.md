# System Design: Consistent Hashing for Sharded Services

## 1. Problem Understanding

### Problem Statement
Design a consistent hashing library/service that enables sharded services (distributed caches, databases, message queues, load balancers) to distribute keys across nodes with minimal data movement when nodes are added or removed. The solution must support virtual nodes for load balancing, bounded-load variants to prevent hot spots, and provide a clean API for clients to locate the responsible node for any key.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| Is this a library embedded in clients or a standalone service? | **Both**: Provide an in-process library (Go/Java/Python) for zero-hop routing, plus an optional coordination service (etcd/Consul) for cluster membership and ring state. |
| What hash function? | **SHA-256** (truncated to 64-bit) for uniform distribution; **xxHash** for performance-critical paths. |
| How many virtual nodes per physical node? | **Default 150** (configurable 50–500); scales with node capacity (e.g., 2x memory → 2x virtual nodes). |
| Do we need bounded-load consistent hashing? | **Yes** — implement the "bounded loads" variant (Google's Maglev-style) to cap per-node load at `ceil(1.25 * avg_load)`. |
| Multi-tenant support? | **Yes** — tenant-aware ring with per-tenant virtual node allocation and isolation. |
| What triggers rebalancing? | Node join/leave, capacity change, manual rebalance API, or automatic when load skew > 20%. |
| Consistency model for ring state? | **Eventual consistency** for ring view (gossip/etcd watch); **strong consistency** for membership changes (etcd transactions). |

### Scope & Assumptions
| In Scope | Out of Scope |
|----------|--------------|
| Core consistent hashing algorithm (ring + virtual nodes) | Data migration/copying between nodes (handled by sharded service) |
| Bounded-load variant for hot-spot prevention | Cross-datacenter replication topology |
| Cluster membership via etcd/Consul + gossip | Client-side caching of ring (optional optimization) |
| Multi-tenant ring partitioning | TLS/mTLS for inter-node communication (infra concern) |
| Metrics, observability, admin APIs | Specific sharded service logic (cache, DB, queue) |
| Integration with Kubernetes (operator/CRD) | Custom hash functions beyond SHA-256/xxHash |

### Actors / User Roles
| Actor | Interaction |
|-------|-------------|
| **Service Developer** | Embeds library, calls `GetNode(key)`, handles node changes via callbacks |
| **Platform Operator** | Manages cluster via CLI/API: add/remove nodes, trigger rebalance, view ring |
| **Sharded Service (Cache/DB/Queue)** | Uses library to route requests; implements data migration on ownership change |
| **Autoscaler** | Calls `AddNode`/`RemoveNode` based on load metrics |
| **Monitoring/Alerting** | Consumes metrics: ring skew, virtual node distribution, rebalance progress |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | **Key-to-node mapping**: Given a key, return the responsible physical node (and replicas) in O(log V) where V = total virtual nodes | P0 |
| FR-2 | **Add node**: Register a new physical node with configurable virtual node count; update ring; return affected key ranges | P0 |
| FR-3 | **Remove node**: Gracefully drain a node; reassign its virtual nodes; return affected key ranges | P0 |
| FR-4 | **Virtual node management**: Support heterogeneous nodes (different capacities → different virtual node counts) | P0 |
| FR-5 | **Bounded-load variant**: Cap per-node load at configurable factor (default 1.25× average); redirect excess to next node | P1 |
| FR-6 | **Replica selection**: Return N distinct physical nodes for replication (walk ring clockwise, skip same physical node) | P0 |
| FR-7 | **Ring state query**: Export full ring state (virtual node → physical node mapping) for debugging/visualization | P1 |
| FR-8 | **Multi-tenant rings**: Isolate tenant key spaces; support per-tenant virtual node allocation | P1 |
| FR-9 | **Membership change notifications**: Callback/channel when ring topology changes (for data migration triggers) | P0 |
| FR-10 | **Admin API**: List nodes, get ring, trigger rebalance, get load distribution stats | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR-1 | **Lookup latency (in-process)** | p99 < 100 µs (binary search on sorted ring) |
| NFR-2 | **Lookup latency (remote service)** | p99 < 2 ms (etcd/Redis cache) |
| NFR-3 | **Ring update propagation** | < 500 ms for all clients (gossip + etcd watch) |
| NFR-4 | **Availability** | 99.99% (library: local; service: 3+ etcd nodes) |
| NFR-5 | **Scalability** | Support 10,000+ physical nodes, 1M+ virtual nodes |
| NFR-6 | **Memory footprint (library)** | < 50 MB for 1M virtual nodes (sorted array of uint64 + node IDs) |
| NFR-7 | **Rebalance throughput** | Move 100K keys/sec per node during rebalance |
| NFR-8 | **Consistency** | Ring view eventually consistent; membership changes linearizable via etcd |

### Out of Scope
- Actual data movement between shards (handled by the sharded service using the key ranges we provide)
- Cross-region ring federation (each region has independent ring; global router directs to region)
- Custom hash functions (SHA-256/xxHash only)
- Client-side ring caching with invalidation protocol (optional optimization)

---

## 3. Capacity Estimation

### Cluster Scale Parameters
| Parameter | Value | Rationale |
|-----------|-------|-----------|
| Max physical nodes | 10,000 | Large-scale deployments (e.g., Cassandra clusters) |
| Virtual nodes per node (default) | 150 | Balances distribution vs. memory; 10K × 150 = 1.5M virtual nodes |
| Virtual nodes per node (max) | 500 | For high-capacity nodes (e.g., 8x memory) |
| Total virtual nodes (max) | 5,000,000 | 10K nodes × 500 VN |
| Keys per shard (typical) | 10M–1B | Depends on sharded service (cache vs. DB) |
| Replication factor (N) | 3 | Standard for quorum reads/writes |

### Traffic & Operations
| Metric | Estimate | Calculation |
|--------|----------|-------------|
| Key lookups/sec (peak) | 10M QPS | 10K nodes × 1K QPS/node (cache workload) |
| Node add/remove events | 10/day | Autoscaling + maintenance |
| Rebalance operations | 1/week | Major rebalance; minor adjustments daily |
| Ring state queries | 100/sec | Admin UI, debugging |
| Membership change notifications | 100/sec | Broadcast to all clients on node change |

### Storage Estimation
| Component | Size | Calculation |
|-----------|------|-------------|
| In-process ring (library) | ~24 MB | 1.5M VN × (8 bytes hash + 4 bytes node ID + 4 bytes VN index) |
| etcd ring state | ~50 MB | Serialized ring + metadata |
| Node metadata (etcd) | ~1 MB | 10K nodes × 100 bytes |
| Metrics (Prometheus) | ~500 MB/day | 10K nodes × 50 metrics × 1KB × 86400s / scrape_interval |

### Bandwidth Estimation
| Flow | Bandwidth |
|------|-----------|
| Gossip membership (per node) | ~10 KB/s (1 msg/sec × 10 KB) |
| etcd watch notifications | ~1 MB/s per client (burst on rebalance) |
| Admin API | Negligible (< 10 KB/s) |

### Key Observations
1. **Lookup is read-heavy, write-rare**: Ring changes infrequently; optimize for fast O(log V) lookups.
2. **Memory scales with virtual nodes**: 1.5M VN fits comfortably in L3 cache; 5M VN needs ~80 MB.
3. **Rebalance is the heavy operation**: Moving 100M keys at 100K keys/sec = ~17 min per node; parallelize across nodes.
4. **Bounded-load adds overhead**: Requires tracking per-node load; ~5% CPU overhead on hot paths.

---

## 4. API Design

### Core Library API (Go Example)
```go
// ConsistentHash is the main interface
type ConsistentHash interface {
    // GetNode returns the primary node for a key
    GetNode(key string) (Node, error)
    
    // GetNodes returns N distinct physical nodes for replication
    GetNodes(key string, replicaCount int) ([]Node, error)
    
    // GetNodeWithLoad returns node considering bounded-load constraints
    GetNodeWithLoad(key string, loadEstimate int64) (Node, error)
    
    // AddNode registers a new physical node
    AddNode(node Node, virtualNodes int) (AffectedRanges, error)
    
    // RemoveNode gracefully removes a node
    RemoveNode(nodeID string) (AffectedRanges, error)
    
    // UpdateNodeCapacity changes virtual node count for a node
    UpdateNodeCapacity(nodeID string, virtualNodes int) (AffectedRanges, error)
    
    // GetRing returns full ring state for debugging
    GetRing() RingState
    
    // OnTopologyChange registers callback for ring changes
    OnTopologyChange(func(TopologyChangeEvent))
    
    // Close releases resources
    Close() error
}

// Node represents a physical node
type Node struct {
    ID          string            // Unique identifier (e.g., "node-1", IP:port)
    Address     string            // Host:port for the sharded service
    Capacity    int               // Relative capacity (1 = baseline, 2 = 2x)
    VirtualNodes int              // Computed: Capacity * BaseVirtualNodes
    Metadata    map[string]string // Zone, rack, tenant, etc.
    Status      NodeStatus        // Healthy, Draining, Removed
}

// AffectedRanges describes key ranges that changed ownership
type AffectedRanges struct {
    Added   []KeyRange  // Keys now owned by this node
    Removed []KeyRange  // Keys no longer owned by this node
}

// KeyRange represents a contiguous range on the hash ring
type KeyRange struct {
    StartHash uint64 // Inclusive
    EndHash   uint64 // Exclusive (wraps at 2^64)
    NodeID    string
}
```

### Admin/Control Plane API (REST/gRPC)
```protobuf
service ConsistentHashAdmin {
  // Node management
  rpc AddNode(AddNodeRequest) returns (AddNodeResponse);
  rpc RemoveNode(RemoveNodeRequest) returns (RemoveNodeResponse);
  rpc UpdateNodeCapacity(UpdateCapacityRequest) returns (UpdateCapacityResponse);
  rpc ListNodes(ListNodesRequest) returns (ListNodesResponse);
  rpc GetNode(GetNodeRequest) returns (Node);
  
  // Ring inspection
  rpc GetRing(GetRingRequest) returns (RingState);
  rpc GetLoadDistribution(GetLoadDistributionRequest) returns (LoadDistribution);
  rpc GetVirtualNodeMap(GetVirtualNodeMapRequest) returns (VirtualNodeMap);
  
  // Rebalancing
  rpc TriggerRebalance(TriggerRebalanceRequest) returns (RebalanceStatus);
  rpc GetRebalanceStatus(GetRebalanceStatusRequest) returns (RebalanceStatus);
  
  // Multi-tenant
  rpc CreateTenantRing(CreateTenantRingRequest) returns (TenantRing);
  rpc GetTenantRing(GetTenantRingRequest) returns (TenantRing);
  rpc UpdateTenantAllocation(UpdateTenantAllocationRequest) returns (TenantAllocation);
}

// Request/Response examples
message AddNodeRequest {
  string node_id = 1;
  string address = 2;
  int32 capacity = 3;           // Relative capacity (default 1)
  map<string, string> metadata = 4; // zone, rack, tenant_id
}

message AddNodeResponse {
  bool success = 1;
  AffectedRanges affected_ranges = 2;
  string error = 3;
}

message GetNodesRequest {
  string key = 1;
  int32 replica_count = 2;      // Default 3
  bool use_bounded_load = 3;    // Default false
}

message GetNodesResponse {
  repeated Node nodes = 1;
  bool bounded_load_applied = 2;
}
```

### Authentication / Authorization
- **Library**: No auth (in-process); trust the embedding process.
- **Admin API**: mTLS + JWT with RBAC:
  - `admin` role: full access (add/remove nodes, trigger rebalance)
  - `operator` role: read-only (view ring, load distribution)
  - `autoscaler` role: add/remove nodes only
  - `tenant` role: access only own tenant ring

### Idempotency
- `AddNode`/`RemoveNode` are idempotent by node ID (return current state if already exists/removed).
- `TriggerRebalance` uses `rebalance_id` for idempotency.

### Error Handling
| Error Code | HTTP | gRPC | Description |
|------------|------|------|-------------|
| `NODE_NOT_FOUND` | 404 | NOT_FOUND | Node ID doesn't exist |
| `NODE_ALREADY_EXISTS` | 409 | ALREADY_EXISTS | Duplicate node ID |
| `INSUFFICIENT_NODES` | 400 | FAILED_PRECONDITION | < replication factor nodes for quorum |
| `REBALANCE_IN_PROGRESS` | 409 | ABORTED | Cannot modify ring during rebalance |
| `TENANT_QUOTA_EXCEEDED` | 403 | RESOURCE_EXHAUSTED | Tenant virtual node limit reached |

---

## 5. Data Model & Database Design

### Core Entities
```mermaid
erDiagram
    PHYSICAL_NODE ||--o{ VIRTUAL_NODE : "has"
    PHYSICAL_NODE {
        string id PK
        string address
        int capacity
        int virtual_node_count
        map metadata
        enum status
        timestamp created_at
        timestamp updated_at
    }
    VIRTUAL_NODE {
        uint64 hash_position PK
        string physical_node_id FK
        int vnode_index
        string tenant_id
    }
    RING_STATE {
        string ring_id PK
        uint64 version
        timestamp updated_at
        string serialized_ring
    }
    TENANT_RING {
        string tenant_id PK
        string ring_id FK
        int virtual_node_quota
        int virtual_nodes_used
    }
    REBALANCE_OPERATION {
        string rebalance_id PK
        string ring_id FK
        enum status
        timestamp started_at
        timestamp completed_at
        json progress
    }
    NODE_LOAD_SNAPSHOT {
        string node_id PK
        int64 estimated_load
        timestamp recorded_at
    }
```

### Database Selection
| Data | Store | Justification |
|------|-------|---------------|
| **Ring state (in-process)** | **In-memory sorted array** | O(log V) lookup, zero latency, rebuilt from etcd on startup |
| **Cluster membership & ring version** | **etcd (Raft)** | Linearizable writes for membership changes; watch for notifications; 3-5 nodes |
| **Node metadata, tenant config** | **etcd** | Small, strongly consistent, watches for changes |
| **Load snapshots (for bounded-load)** | **Redis (sorted set)** | High-write throughput, TTL auto-expiry, sorted by load |
| **Rebalance history, audit log** | **PostgreSQL** | Relational, complex queries, ACID for audit trail |
| **Metrics** | **Prometheus + Thanos** | Standard observability stack |

### Schema Details

#### etcd Keys (Cluster State)
```
/consistent-hash/
├── ring/
│   ├── version                    → "42" (monotonic)
│   ├── nodes/
│   │   ├── node-1                 → {address, capacity, vnodes, metadata, status}
│   │   └── node-2                 → {...}
│   └── virtual-nodes/
│       ├── 0x1a2b3c4d...          → {physical_node_id, vnode_index, tenant_id}
│       └── ...
├── tenants/
│   ├── tenant-a                   → {quota: 50000, used: 12000}
│   └── tenant-b                   → {quota: 30000, used: 8000}
├── rebalance/
│   ├── active                     → {rebalance_id, progress, started_at}
│   └── history/
│       └── rebalance-42           → {status, completed_at, stats}
└── locks/
    └── rebalance                  → lease (prevents concurrent rebalances)
```

#### Redis Keys (Bounded Load)
```
ch:load:{ring_id}  → Sorted Set (score = estimated_load, member = node_id)
TTL: 30 seconds (refreshed on each GetNodeWithLoad call)
```

#### PostgreSQL Tables (Audit/History)
```sql
CREATE TABLE rebalance_operations (
    rebalance_id      UUID PRIMARY KEY,
    ring_id           VARCHAR(64) NOT NULL,
    trigger_reason    VARCHAR(32),  -- 'node_add', 'node_remove', 'manual', 'skew'
    status            VARCHAR(16),  -- 'running', 'completed', 'failed', 'cancelled'
    started_at        TIMESTAMPTZ NOT NULL,
    completed_at      TIMESTAMPTZ,
    nodes_affected    INT,
    keys_moved        BIGINT,
    duration_ms       BIGINT,
    error_message     TEXT
);

CREATE TABLE node_events (
    id              BIGSERIAL PRIMARY KEY,
    node_id         VARCHAR(64) NOT NULL,
    event_type      VARCHAR(16),  -- 'added', 'removed', 'capacity_changed', 'status_changed'
    old_value       JSONB,
    new_value       JSONB,
    triggered_by    VARCHAR(64),  -- user, autoscaler, operator
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_node_events_node_id ON node_events(node_id);
CREATE INDEX idx_node_events_created_at ON node_events(created_at);
```

### Partitioning / Sharding
- **etcd**: Single cluster (3-5 nodes); data is small (< 100 MB), no sharding needed.
- **Redis**: Single instance or Cluster mode for load snapshots; key = `ch:load:{ring_id}`.
- **PostgreSQL**: Single primary with read replicas; partition `node_events` by month.

### Data Lifecycle
| Data | Retention | Cleanup |
|------|-----------|---------|
| Ring state (etcd) | Forever | Manual (delete tenant ring) |
| Load snapshots (Redis) | 30 sec TTL | Auto-expiry |
| Rebalance history (PostgreSQL) | 1 year | Monthly partition drop |
| Node events (PostgreSQL) | 2 years | Monthly partition drop |
| Metrics (Prometheus/Thanos) | 15d (hot), 1yr (cold) | Thanos compaction |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Applications"]
        App1[Service A<br/>(Cache/DB/Queue)]
        App2[Service B<br/>(Cache/DB/Queue)]
        App3[Service C<br/>(Cache/DB/Queue)]
    end

    subgraph Library["In-Process Library (Zero-Hop)"]
        Lib1[ConsistentHash<br/>GetNode/GetNodes]
        RingCache[(Local Ring Cache<br/>Sorted Array)]
        Callbacks[Topology Change<br/>Callbacks]
    end

    subgraph ControlPlane["Control Plane"]
        AdminAPI[Admin API<br/>(gRPC/REST)]
        RingManager[Ring Manager<br/>Add/Remove/Rebalance]
        Membership[Membership Manager<br/>etcd + Gossip]
        BoundedLoad[Bounded Load<br/>Tracker (Redis)]
    end

    subgraph State["State Stores"]
        Etcd[(etcd Cluster<br/>Membership + Ring Version)]
        Redis[(Redis<br/>Load Snapshots)]
        Postgres[(PostgreSQL<br/>Audit + History)]
    end

    App1 --> Lib1
    App2 --> Lib1
    App3 --> Lib1
    Lib1 --> RingCache
    Lib1 --> Callbacks
    Lib1 -.->|Watch| Etcd
    AdminAPI --> RingManager
    RingManager --> Membership
    RingManager --> BoundedLoad
    Membership --> Etcd
    BoundedLoad --> Redis
    RingManager --> Postgres
    AdminAPI --> Postgres
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Applications (EKS Pods)"]
        App1[Service A Pod]
        App2[Service B Pod]
        App3[Service C Pod]
    end

    subgraph Library["In-Process Library (Sidecar or Embedded)"]
        Lib[ConsistentHash Library]
        LocalRing[(Local Ring<br/>Sorted Array)]
    end

    subgraph ControlPlane["Control Plane (EKS Deployment)"]
        AdminAPI[Admin API<br/>Lambda + API Gateway]
        RingManager[Ring Manager<br/>ECS Fargate Service]
        Membership[Membership Manager<br/>etcd on EKS (3 nodes)]
        BoundedLoad[Bounded Load Tracker<br/>ElastiCache Redis]
    end

    subgraph State["Managed State Stores"]
        Etcd[(etcd on EKS<br/>Managed Node Group)]
        ElastiCache[(ElastiCache Redis<br/>Cluster Mode)]
        RDS[(RDS PostgreSQL<br/>Multi-AZ)]
        S3[(S3<br/>Rebalance Logs/Backups)]
    end

    subgraph Observability["Observability"]
        CloudWatch[CloudWatch Metrics]
        XRay[X-Ray Tracing]
        EventBridge[EventBridge<br/>Topology Events]
    end

    subgraph Network["Networking"]
        ALB[ALB<br/>Admin API]
        NLB[NLB<br/>etcd Client Ports]
        VPC[VPC<br/>Private Subnets]
    end

    App1 --> Lib
    App2 --> Lib
    App3 --> Lib
    Lib --> LocalRing
    Lib -.->|etcd Watch| Etcd
    Lib -.->|Load Updates| ElastiCache
    
    AdminAPI --> ALB
    ALB --> RingManager
    RingManager --> Membership
    RingManager --> BoundedLoad
    RingManager --> RDS
    RingManager --> S3
    Membership --> Etcd
    BoundedLoad --> ElastiCache
    
    RingManager --> EventBridge
    EventBridge --> Lambda[Lambda: Notifications]
    Lambda --> SNS[SNS: Alerts]
    
    RingManager --> CloudWatch
    Lib --> XRay
    AdminAPI --> XRay
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **In-Process Library** | Fast O(log V) key-to-node lookup; local ring cache; topology change callbacks | Go/Rust/Java/Python; zero dependencies |
| **Admin API** | CRUD for nodes, tenants, rebalancing; RBAC; audit logging | Go + gRPC/REST; Lambda + API Gateway (AWS) |
| **Ring Manager** | Orchestrates node changes; computes affected ranges; triggers rebalance; persists ring version | Go; ECS Fargate (AWS) |
| **Membership Manager** | Maintains cluster membership in etcd; gossip for fast failure detection; leader election for rebalance | etcd (Raft) + memberlist (gossip) |
| **Bounded Load Tracker** | Tracks per-node estimated load; enforces load cap; integrates with GetNodeWithLoad | Redis sorted set (ElastiCache) |
| **etcd Cluster** | Source of truth for ring state, membership, tenant config; linearizable writes; watches | etcd on EKS managed nodes |
| **ElastiCache Redis** | High-throughput load snapshots for bounded-load; TTL-based expiry | ElastiCache Cluster Mode |
| **RDS PostgreSQL** | Audit trail, rebalance history, node events; ACID compliance | RDS Multi-AZ |
| **EventBridge** | Publishes topology change events for downstream consumers (autoscalers, monitoring) | EventBridge + Lambda |

### Communication Patterns
| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Library → etcd (ring watch) | **Long-polling / Watch** | gRPC (etcd client) |
| Library → Redis (load update) | **Fire-and-forget** | Redis pipelined SET/ZADD |
| Admin API → Ring Manager | **Synchronous RPC** | gRPC (unary) |
| Ring Manager → etcd | **Transactional writes** | etcd txn (compare-and-swap) |
| Ring Manager → EventBridge | **Async event** | HTTP (PutEvents) |
| Membership (gossip) | **Periodic push** | UDP/TCP (memberlist) |
| Rebalance progress | **Polling / WebSocket** | gRPC streaming / HTTP |

### Request / Data Flow: Key Lookup (Happy Path)
```mermaid
sequenceDiagram
    participant Client as Service Client
    participant Lib as ConsistentHash Library
    participant Ring as Local Ring Cache
    participant Redis as ElastiCache (Bounded Load)
    
    Client->>Lib: GetNode("user:123")
    Lib->>Ring: Binary search hash("user:123")
    Ring-->>Lib: VirtualNode → PhysicalNode (node-7)
    alt Bounded Load Enabled
        Lib->>Redis: ZINCRBY ch:load:ring1 1 node-7
        Redis-->>Lib: OK
        Lib->>Redis: ZRANGE ch:load:ring1 0 0 WITHSCORES
        Redis-->>Lib: node-7, load=1250
        alt Load > 1.25 * avg
            Lib->>Ring: Find next node clockwise
            Ring-->>Lib: node-8 (underloaded)
        end
    end
    Lib-->>Client: Node(node-7) or Node(node-8)
```

### Request / Data Flow: Add Node
```mermaid
sequenceDiagram
    participant Operator
    participant AdminAPI as Admin API
    participant RingMgr as Ring Manager
    participant Etcd as etcd
    participant EventBridge
    participant Lib as Client Libraries (all)
    
    Operator->>AdminAPI: POST /nodes {id: "node-11", capacity: 2}
    AdminAPI->>RingMgr: AddNode(node-11, capacity=2)
    RingMgr->>Etcd: Txn: compare version, put node, put 300 VNs, increment version
    Etcd-->>RingMgr: Success, new_version=43
    RingMgr->>RingMgr: Compute affected key ranges (anticlockwise from new VNs)
    RingMgr->>EventBridge: PutEvent: NodeAdded {node_id, affected_ranges, version}
    RingMgr-->>AdminAPI: AffectedRanges
    AdminAPI-->>Operator: 200 OK + AffectedRanges
    EventBridge->>Lib: Event received (via watch)
    Lib->>Lib: Rebuild local ring from etcd
    Lib->>Lib: Trigger OnTopologyChange callback
    Lib->>Client: Callback: "keys X-Y now owned by node-11, start migration"
```

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Consistent Hashing with Virtual Nodes

#### Algorithm: Ring Construction
```go
// Hash function: SHA-256 truncated to 64 bits
func hash(key string) uint64 {
    h := sha256.Sum256([]byte(key))
    return binary.BigEndian.Uint64(h[:8])
}

// Virtual node key: "node-7#42" (physical_node_id + "#" + vnode_index)
func virtualNodeKey(nodeID string, vnodeIndex int) string {
    return fmt.Sprintf("%s#%d", nodeID, vnodeIndex)
}

// Build ring: sort all virtual nodes by hash position
type Ring struct {
    positions []uint64        // Sorted hash positions
    nodeIDs   []string        // Parallel array: nodeIDs[i] owns positions[i]
    vnodeIdx  []int           // Virtual node index for debugging
    version   uint64          // Monotonic ring version
}

func BuildRing(nodes map[string]Node, baseVNodes int) *Ring {
    var entries []RingEntry
    for _, node := range nodes {
        vnodes := node.Capacity * baseVNodes
        for i := 0; i < vnodes; i++ {
            h := hash(virtualNodeKey(node.ID, i))
            entries = append(entries, RingEntry{Hash: h, NodeID: node.ID, VNodeIdx: i})
        }
    }
    sort.Slice(entries, func(i, j int) bool { return entries[i].Hash < entries[j].Hash })
    
    ring := &Ring{
        positions: make([]uint64, len(entries)),
        nodeIDs:   make([]string, len(entries)),
        vnodeIdx:  make([]int, len(entries)),
        version:   atomic.LoadUint64(&globalVersion),
    }
    for i, e := range entries {
        ring.positions[i] = e.Hash
        ring.nodeIDs[i] = e.NodeID
        ring.vnodeIdx[i] = e.VNodeIdx
    }
    return ring
}
```

#### Algorithm: Key Lookup (O(log V))
```go
func (r *Ring) GetNode(key string) string {
    h := hash(key)
    // Binary search for first position >= h
    idx := sort.Search(len(r.positions), func(i int) bool {
        return r.positions[i] >= h
    })
    // Wrap around if past end
    if idx == len(r.positions) {
        idx = 0
    }
    return r.nodeIDs[idx]
}

func (r *Ring) GetNodes(key string, replicaCount int) []string {
    h := hash(key)
    idx := sort.Search(len(r.positions), func(i int) bool {
        return r.positions[i] >= h
    })
    if idx == len(r.positions) {
        idx = 0
    }
    
    var replicas []string
    seen := make(map[string]bool)
    for i := 0; i < len(r.positions) && len(replicas) < replicaCount; i++ {
        pos := (idx + i) % len(r.positions)
        nodeID := r.nodeIDs[pos]
        if !seen[nodeID] {
            replicas = append(replicas, nodeID)
            seen[nodeID] = true
        }
    }
    return replicas
}
```

#### Algorithm: Affected Ranges on Node Add/Remove
```go
// When adding a node, keys between (prev_node, new_vnode] move to new node
// When removing a node, keys between (prev_node, removed_vnode] move to next node

func (r *Ring) ComputeAffectedRanges(addedVNodes []uint64, removedVNodes []uint64) []KeyRange {
    var ranges []KeyRange
    
    // For each added virtual node, find the previous node on ring
    for _, vnodeHash := range addedVNodes {
        prevIdx := r.findPrevNode(vnodeHash)
        prevNode := r.nodeIDs[prevIdx]
        newNode := r.nodeIDs[r.findVNodeIndex(vnodeHash)]
        
        ranges = append(ranges, KeyRange{
            StartHash: r.positions[prevIdx],
            EndHash:   vnodeHash,
            NodeID:    newNode,  // Keys in this range now belong to newNode
        })
    }
    
    // For each removed virtual node, keys move to next node
    for _, vnodeHash := range removedVNodes {
        nextIdx := r.findNextNode(vnodeHash)
        nextNode := r.nodeIDs[nextIdx]
        prevIdx := r.findPrevNode(vnodeHash)
        
        ranges = append(ranges, KeyRange{
            StartHash: r.positions[prevIdx],
            EndHash:   vnodeHash,
            NodeID:    nextNode,  // Keys in this range now belong to nextNode
        })
    }
    
    return mergeOverlappingRanges(ranges)
}
```

### Bounded-Load Consistent Hashing (Google Maglev-style)

#### Problem
Standard consistent hashing distributes *keys* uniformly, not *load*. A hot key (e.g., celebrity user) can overload its assigned node.

#### Solution: Bounded Loads
Each node has a **capacity** = `ceil(1.25 * average_load)`. When a key's assigned node is at capacity, redirect to next node clockwise until finding one under capacity.

```go
func (r *Ring) GetNodeWithLoad(key string, loadEstimate int64, loadTracker LoadTracker) string {
    primary := r.GetNode(key)
    
    // Check if primary can accept this load
    currentLoad := loadTracker.GetLoad(primary)
    capacity := loadTracker.GetCapacity(primary)
    
    if currentLoad + loadEstimate <= capacity {
        loadTracker.AddLoad(primary, loadEstimate)
        return primary
    }
    
    // Find next node with capacity (walk clockwise)
    h := hash(key)
    idx := sort.Search(len(r.positions), func(i int) bool { return r.positions[i] >= h })
    if idx == len(r.positions) { idx = 0 }
    
    for i := 1; i < len(r.positions); i++ {
        pos := (idx + i) % len(r.positions)
        nodeID := r.nodeIDs[pos]
        if nodeID == primary { continue } // Skip same physical node
        
        currentLoad := loadTracker.GetLoad(nodeID)
        capacity := loadTracker.GetCapacity(nodeID)
        if currentLoad + loadEstimate <= capacity {
            loadTracker.AddLoad(nodeID, loadEstimate)
            return nodeID
        }
    }
    
    // Fallback: all nodes at capacity (should not happen with proper capacity planning)
    loadTracker.AddLoad(primary, loadEstimate)
    return primary
}
```

#### Load Tracker Implementation (Redis)
```go
type RedisLoadTracker struct {
    client *redis.Client
    ringID string
    ttl    time.Duration
}

func (t *RedisLoadTracker) GetLoad(nodeID string) int64 {
    score, _ := t.client.ZScore(ctx, t.loadKey(), nodeID).Result()
    return int64(score)
}

func (t *RedisLoadTracker) AddLoad(nodeID string, delta int64) {
    // Use ZINCRBY for atomic increment
    t.client.ZIncrBy(ctx, t.loadKey(), float64(delta), nodeID)
    // Refresh TTL
    t.client.Expire(ctx, t.loadKey(), t.ttl)
}

func (t *RedisLoadTracker) GetCapacity(nodeID string) int64 {
    // Capacity = base_capacity * node_capacity_factor
    // Stored in etcd node metadata, cached locally
    return t.capacityCache.Get(nodeID)
}

func (t *RedisLoadTracker) loadKey() string {
    return fmt.Sprintf("ch:load:%s", t.ringID)
}
```

#### Capacity Calculation
```
average_load = total_estimated_load / num_healthy_nodes
node_capacity = ceil(1.25 * average_load * node_capacity_factor)
```
- `node_capacity_factor` = node.Capacity (1 for baseline, 2 for 2x, etc.)
- Recomputed periodically (every 30s) or on significant load change (>20%)

### Replication: Distinct Physical Nodes
```go
// Walk ring clockwise, collect distinct physical nodes
func (r *Ring) GetReplicas(key string, count int) []string {
    h := hash(key)
    idx := sort.Search(len(r.positions), func(i int) bool { return r.positions[i] >= h })
    if idx == len(r.positions) { idx = 0 }
    
    var replicas []string
    seen := make(map[string]bool)
    
    for i := 0; i < len(r.positions) && len(replicas) < count; i++ {
        pos := (idx + i) % len(r.positions)
        nodeID := r.nodeIDs[pos]
        if !seen[nodeID] {
            replicas = append(replicas, nodeID)
            seen[nodeID] = true
        }
    }
    return replicas
}
```
**Critical**: With virtual nodes, consecutive positions may belong to same physical node. The `seen` map ensures distinct physical nodes for true redundancy.

### Multi-Tenant Ring Isolation
```go
type TenantRing struct {
    TenantID       string
    RingID         string
    QuotaVNodes    int      // Max virtual nodes for this tenant
    UsedVNodes     int
    BaseVNodes     int      // Per-node base (e.g., 150)
    NodeAllocations map[string]int // node_id -> vnodes allocated
}

func (tr *TenantRing) AllocateNode(nodeID string, capacity int) (int, error) {
    requested := capacity * tr.BaseVNodes
    if tr.UsedVNodes + requested > tr.QuotaVNodes {
        return 0, ErrQuotaExceeded
    }
    tr.NodeAllocations[nodeID] = requested
    tr.UsedVNodes += requested
    return requested, nil
}

// Build tenant-specific ring (subset of global ring)
func (tr *TenantRing) BuildTenantRing(globalRing *Ring) *Ring {
    // Filter global ring to only VNs allocated to this tenant
    // Or maintain separate ring per tenant (simpler, more memory)
}
```

### Concurrency Handling
| Scenario | Mechanism |
|----------|-----------|
| Concurrent `AddNode`/`RemoveNode` | etcd transaction with version check (CAS); only one succeeds |
| Concurrent rebalance | etcd lease lock (`/consistent-hash/locks/rebalance`); single active rebalance |
| Library ring rebuild | Atomic pointer swap (`atomic.Value`); readers never see partial ring |
| Load tracker updates | Redis `ZINCRBY` (atomic); no locks needed |
| Gossip membership | Eventually consistent; conflict resolution via timestamps |

### Consistency Model
| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| Ring version increment | **Linearizable** (etcd Raft) | All clients must agree on ring version |
| Node membership change | **Linearizable** (etcd txn) | Prevents split-brain |
| Ring view (library) | **Eventual** (watch + rebuild) | Acceptable staleness < 500ms; lookup uses local copy |
| Load tracking | **Eventual** (Redis) | Bounded-load is best-effort; slight over/under acceptable |
| Rebalance progress | **Eventual** (PostgreSQL + EventBridge) | Audit trail; not in critical path |

### Failure Scenarios & Recovery

| Failure | Detection | Recovery |
|---------|-----------|----------|
| **etcd node down** | etcd health checks (3/5 quorum) | Auto-replace via EKS managed node group; etcd self-heals |
| **Library loses etcd watch** | Watch error channel | Re-establish watch; full ring sync from etcd |
| **Redis (load tracker) down** | Redis health check | Fallback to standard consistent hashing (no bounded-load); alert |
| **Node fails (sharded service)** | Service health checks (not our concern) | Sharded service handles; our ring unchanged until `RemoveNode` called |
| **Network partition** | Gossip failure detection | etcd remains source of truth; minority partition cannot modify ring |
| **Rebalance stuck** | Timeout monitor (30 min) | Cancel rebalance; alert operator; manual intervention |
| **Hot key overload** | Bounded-load redirect + metrics alert | Auto-scale target node; increase capacity factor |

### Bottleneck Analysis
| Bottleneck | Impact | Mitigation |
|------------|--------|------------|
| **etcd write throughput** | Limits node add/remove rate (~100 ops/sec) | Batch changes; use etcd transactions; not a hot path |
| **Ring rebuild on large clusters** | 1.5M VN sort = ~50ms | Incremental rebuild (diff); background goroutine |
| **Bounded-load Redis contention** | Hot key → many ZINCRBY on same key | Pipeline updates; local aggregation + periodic flush |
| **Gossip message storm** | Large cluster membership changes | Exponential backoff; gossip interval scales with cluster size |
| **Admin API serialization** | Single RingManager instance | Stateless; scale horizontally with leader election |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
| Layer | Scaling Strategy |
|-------|------------------|
| **In-process library** | No scaling needed (runs in each client process) |
| **Admin API** | Stateless; deploy N replicas behind ALB; leader election for RingManager |
| **RingManager** | Single active leader (etcd lease); standby replicas for HA |
| **etcd** | 3-5 nodes; vertical scaling (more CPU/RAM); not horizontally scalable beyond 5 |
| **Redis (load tracker)** | ElastiCache Cluster Mode: shard by ring_id; read replicas for load reads |
| **PostgreSQL** | Read replicas for audit queries; primary for writes |

### Load Balancing
- **Admin API**: ALB round-robin; sticky sessions not needed (stateless).
- **etcd**: Client-side load balancing (etcd client rotates endpoints).
- **Redis**: ElastiCache client-side routing (cluster mode).

### Fault Tolerance
| Component | Redundancy | Failover Time |
|-----------|------------|---------------|
| etcd | 3/5 nodes (Raft) | < 10 sec (leader election) |
| Admin API | 3+ replicas (ALB) | < 30 sec (health check) |
| RingManager | 1 active + 2 standby (lease) | < 15 sec (lease expiry) |
| Redis | Primary + 2 replicas (Multi-AZ) | < 30 sec (DNS failover) |
| PostgreSQL | Multi-AZ (sync replica) | < 60 sec (RDS failover) |

### Availability & Disaster Recovery
| Metric | Target | Strategy |
|--------|--------|----------|
| **Control Plane Availability** | 99.99% | Multi-AZ deployment; etcd quorum; stateless API |
| **Library Lookup Availability** | 100% (local) | No network dependency for lookups |
| **RTO (Control Plane)** | < 5 min | Cross-region etcd backup; Terraform recreate |
| **RPO (Ring State)** | 0 (etcd) / 1 hr (PostgreSQL) | etcd: synchronous replication; PG: continuous backup |
| **Backup** | Daily | etcd snapshot to S3; PG snapshot to S3; ring version in S3 |

### Performance Optimization
| Optimization | Impact |
|--------------|--------|
| **In-process ring cache** | Eliminates network hop for 99.9% of lookups |
| **Binary search on sorted array** | O(log V) = ~20 comparisons for 1M VN |
| **xxHash for hot paths** | 3-5x faster than SHA-256; use for library lookups |
| **Ring version check** | Avoid rebuild if version unchanged (etcd watch) |
| **Load tracker pipelining** | Batch ZINCRBY calls; reduce Redis round-trips |
| **Gossip interval tuning** | 1s for <100 nodes; 5s for 1000+ nodes |
| **Memory pooling** | Reuse ring buffers; reduce GC pressure |

---

## 9. Security & Data Protection

### Authentication
- **Library**: None (in-process trust boundary).
- **Admin API**: mTLS (SPIFFE/SPIRE) + JWT (OIDC).
- **etcd**: mTLS client certs; peer certs for cluster.
- **Redis**: TLS + AUTH (IAM auth for ElastiCache).
- **PostgreSQL**: IAM authentication (RDS).

### Authorization (RBAC)
| Role | Permissions |
|------|-------------|
| `admin` | Full CRUD on nodes, tenants, rebalances; view all |
| `operator` | Read-only: list nodes, view ring, load distribution |
| `autoscaler` | AddNode, RemoveNode, UpdateNodeCapacity |
| `tenant` | Read own tenant ring; view own load distribution |

### Data Encryption
| Data | In Transit | At Rest |
|------|------------|---------|
| etcd communication | mTLS (TLS 1.3) | etcd encryption (AES-256) |
| Redis communication | TLS 1.3 | ElastiCache encryption at rest |
| PostgreSQL | TLS 1.3 | RDS encryption (KMS) |
| Admin API | TLS 1.3 (ALB) | N/A (stateless) |
| S3 backups | TLS 1.3 | SSE-S3 / SSE-KMS |

### PII / Sensitive Data
- **No PII stored**: Ring contains only node IDs, IPs, metadata (zone, rack).
- **Tenant IDs** may be sensitive → encrypt in etcd/PostgreSQL if required.
- **Keys** (user data) never pass through our system; only hashed.

### Abuse Prevention
- **Admin API rate limiting**: 100 req/min per client (API Gateway usage plan).
- **Node registration quota**: Max nodes per tenant (configurable).
- **Rebalance rate limiting**: Max 1 concurrent rebalance per ring.
- **Input validation**: Strict schema validation on all API inputs.

### Audit Logging
| Event | Logged To |
|-------|-----------|
| Node add/remove/capacity change | PostgreSQL `node_events` + CloudTrail |
| Rebalance trigger/complete/fail | PostgreSQL `rebalance_operations` + EventBridge |
| Admin API calls | CloudWatch Logs (structured JSON) |
| Ring version changes | etcd (implicit in version) |
| Authorization failures | CloudWatch Logs + Security Hub |

---

## 10. Observability & Operations

### Metrics (Prometheus)
| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `ch_ring_version` | Gauge | `ring_id` | Current ring version |
| `ch_nodes_total` | Gauge | `ring_id, status` | Count of nodes by status |
| `ch_virtual_nodes_total` | Gauge | `ring_id` | Total virtual nodes |
| `ch_lookup_duration_seconds` | Histogram | `ring_id, method` | GetNode/GetNodes latency |
| `ch_rebalance_duration_seconds` | Histogram | `ring_id` | Rebalance completion time |
| `ch_keys_affected_total` | Counter | `ring_id, operation` | Keys moved by add/remove/rebalance |
| `ch_load_per_node` | Gauge | `ring_id, node_id` | Current estimated load |
| `ch_load_capacity_ratio` | Gauge | `ring_id, node_id` | load / capacity (alert if > 1.0) |
| `ch_ring_skew_ratio` | Gauge | `ring_id` | max_load / avg_load (alert if > 1.5) |
| `ch_etcd_watch_errors_total` | Counter | `ring_id` | Library watch failures |
| `ch_redis_errors_total` | Counter | `ring_id, operation` | Load tracker errors |

### Logging
- **Structured JSON** with fields: `timestamp`, `level`, `ring_id`, `node_id`, `operation`, `duration_ms`, `error`.
- **Correlation ID**: Pass `x-request-id` through Admin API → RingManager → etcd/Redis.
- **Library logs**: Minimal (only errors); debug level for ring rebuilds.

### Distributed Tracing (X-Ray / OpenTelemetry)
| Span | Service | Attributes |
|------|---------|------------|
| `GetNode` | Library | `key_hash`, `node_id`, `bounded_load_applied` |
| `AddNode` | Admin API → RingManager | `node_id`, `capacity`, `affected_ranges_count` |
| `Rebalance` | RingManager | `rebalance_id`, `nodes_affected`, `keys_moved` |
| `etcd Txn` | RingManager | `version_before`, `version_after`, `success` |
| `Redis ZINCRBY` | Library | `node_id`, `delta` |

### Alerting
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `CHRingSkewHigh` | `ch_ring_skew_ratio > 1.5` | Warning | Check node capacities; trigger rebalance |
| `CHNodeOverloaded` | `ch_load_capacity_ratio > 1.0` | Critical | Scale node; check bounded-load config |
| `CHEtcdWatchFailed` | `rate(ch_etcd_watch_errors_total[5m]) > 0.1` | Critical | Restart library pods; check etcd health |
| `CHRebalanceStuck` | `rebalance_duration > 30min` | Warning | Check RingManager logs; cancel if needed |
| `CHNodeDown` | `ch_nodes_total{status="unhealthy"} > 0` | Warning | Verify sharded service health; call RemoveNode if permanent |

### Operational Recovery
| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **Ring version mismatch** | Compare `ch_ring_version` across clients | Restart affected clients; force ring sync |
| **Bounded-load redirect loop** | Check `ch_load_capacity_ratio` all nodes > 1.0 | Increase capacity; add nodes; disable bounded-load temporarily |
| **etcd out of quorum** | `etcdctl endpoint status` | Restore from S3 snapshot; rebuild cluster |
| **Stuck rebalance** | Check RingManager logs; `rebalance_operations` table | Cancel rebalance; investigate root cause; retry |
| **Hot key not redirected** | Verify Redis load tracker updates; check TTL | Restart Redis client; verify bounded-load config |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **In-process library + etcd for membership** | Zero-hop lookups (critical for latency); etcd provides linearizable membership | Centralized lookup service (adds 1-2ms latency); Consul (similar to etcd) |
| **SHA-256 truncated to 64-bit** | Cryptographic uniformity; collision resistance; hardware acceleration | xxHash (faster, used for hot paths); MurmurHash (older, less uniform) |
| **Virtual nodes (default 150)** | Balances distribution quality vs. memory; handles heterogeneity | Fixed partitions (Redis Cluster 16384 slots); Rendezvous hashing (no ring, O(N) lookup) |
| **Bounded-load variant (Maglev-style)** | Prevents hot-key overload; production-proven at Google | Consistent hashing with salting (application-level); Power-of-two-choices (more complex) |
| **etcd for ring state** | Linearizable writes; watches for notifications; battle-tested | Consul (similar); ZooKeeper (heavier); Custom Raft (reinventing wheel) |
| **Redis for load tracking** | Sub-ms latency; atomic ZINCRBY; TTL auto-expiry | In-memory (not shared); etcd (too slow for high-frequency updates) |
| **Distinct physical nodes for replicas** | True fault tolerance (rack/zone awareness) | Simple ring walk (may place replicas on same machine) |
| **Multi-tenant via quota + separate rings** | Isolation; per-tenant capacity planning; no noisy neighbor | Shared ring with tenant tags (complex queries); Separate clusters (costly) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Jump Consistent Hash** | Requires nodes numbered 0..N-1; only supports removing highest-numbered node; no virtual nodes; poor for heterogeneous clusters |
| **Rendezvous Hashing (HRW)** | O(N) lookup (score all nodes); no ring state to share; good for small N (<100), not 10K |
| **Fixed Hash Slots (Redis Cluster)** | Resharding moves slots, not keys; less flexible for heterogeneous nodes; 16384 slots fixed |
| **Centralized Proxy (e.g., Twemproxy)** | Adds network hop; single point of failure; proxy becomes bottleneck |
| **Client-side only (no coordination service)** | No consistent membership view; split-brain risk; no admin API |
| **Consul instead of etcd** | etcd simpler for key-value + watches; Consul adds service mesh complexity not needed |

### Bottlenecks & Limitations
| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **etcd write throughput** | ~100 writes/sec limits node churn rate | Batch node changes; not a frequent operation |
| **Ring rebuild memory** | 5M VN = ~80 MB per process | Limit max VN; use incremental diff; Go 1.21+ has better GC |
| **Bounded-load accuracy** | Redis load is estimate; not real-time | Acceptable for cache/DB routing; not for strict quotas |
| **No cross-region ring** | Each region independent | Global router (Route 53 / CloudFront) directs to region |
| **Tenant isolation not cryptographic** | Tenant rings share etcd/Redis | Encrypt tenant data; separate clusters for high-security |

### Future Improvements
1. **Incremental ring diff**: Send only changed VN ranges to clients via gRPC streaming.
2. **Zone/rack awareness**: Extend replica selection to prefer different failure domains.
3. **Predictive rebalance**: ML-based load forecasting to preemptively move virtual nodes.
4. **WASM library**: Run consistent hashing in edge workers (Cloudflare Workers, Lambda@Edge).
5. **CRD for Kubernetes**: `ConsistentHashRing` CRD with operator for GitOps management.
6. **Adaptive virtual nodes**: Auto-adjust VN count based on observed load variance.

---

## Interview Summary

### Core Architectural Decisions (3-5 Most Important)
1. **In-process library + etcd coordination**: Zero-hop O(log V) lookups for data plane; linearizable membership for control plane. This separation is critical — the hot path (key routing) never leaves the client process.
2. **Virtual nodes with capacity-weighted allocation**: Solves both load balancing (uniform distribution) and heterogeneity (bigger nodes get more VNs). Default 150 VNs/node is a sweet spot from production systems (Cassandra, Dynamo).
3. **Bounded-load consistent hashing (Maglev-style)**: Addresses the fundamental flaw of consistent hashing — it balances *keys*, not *load*. The 1.25× capacity cap with clockwise redirect is simple, effective, and production-proven.
4. **Distinct physical nodes for replication**: Walking the ring and skipping same physical node ensures true fault tolerance. Without this, virtual nodes place replicas on the same machine.
5. **Multi-tenant via quota + ring isolation**: Prevents noisy neighbors; enables per-tenant capacity planning; clean separation of concerns.

### Biggest Technical Challenges
1. **Ring rebuild performance at scale**: 1.5M virtual nodes sorting on every membership change. Solved with incremental diffs, background rebuild, and version checking.
2. **Bounded-load accuracy vs. overhead**: Redis round-trips on every `GetNodeWithLoad`. Solved with pipelining, local aggregation, and 30s TTL.
3. **Consistent membership view**: etcd watches + gossip for fast failure detection. Split-brain prevention via etcd transactions.
4. **Rebalance coordination**: Single active rebalance via etcd lease; progress tracking in PostgreSQL; EventBridge for async notifications.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Lookup latency vs. consistency** | Local ring cache (eventual) | Ring view may be stale < 500ms |
| **Simplicity vs. hot-key handling** | Bounded-load variant | Extra Redis dependency; ~5% CPU overhead |
| **Flexibility vs. performance** | Virtual nodes (configurable) | More memory vs. fixed partitions |
| **Centralized vs. distributed** | etcd for membership | etcd write throughput limits churn rate |

### Potential Follow-up Questions
1. **How would you handle a "celebrity" key that gets 100x average traffic?**
   - Bounded-load redirects to next node; but if *all* nodes saturate, need key salting (split key into `key#0`..`key#9`) or dedicated hot-key cache.
   
2. **What if etcd is down? Can the system still route?**
   - Yes! Library uses local ring cache. Only *membership changes* require etcd. Reads/writes continue with last known ring.

3. **How do you migrate data when a node is added?**
   - We return `AffectedRanges` (key hash ranges). The sharded service (cache/DB) uses this to stream/migrate data. We don't move data ourselves.

4. **Why not use Jump Consistent Hash?**
   - Jump hash assumes nodes are numbered 0..N-1 and only the *last* node can be removed. Our system needs arbitrary add/remove, heterogeneous capacities, and virtual nodes.

5. **How do you ensure replicas land in different availability zones?**
   - Extend `GetReplicas` to walk ring and filter by zone metadata. Requires zone-aware virtual node placement (allocate VNs per zone).

6. **What's the maximum cluster size?**
   - etcd limits to ~5 nodes, but stores only metadata. Library scales to 10K+ physical nodes (1.5M VN). Redis/PostgreSQL scale independently.

7. **How does this compare to Redis Cluster's 16384 slots?**
   - Redis Cluster: fixed slots, move slots during reshard. Ours: virtual nodes, move VNs. Ours supports heterogeneous nodes better; Redis Cluster simpler for pure Redis.

8. **Can this work for geo-distributed active-active?**
   - Each region runs independent ring. Global router (Route 53 latency-based) directs to nearest region. Cross-region replication handled by sharded service, not consistent hashing.