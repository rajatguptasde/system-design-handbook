# System Design: Quorum Reads and Writes

## 1. Problem Understanding

### Problem Statement
Design a distributed key-value store that implements quorum-based reads and writes to achieve tunable consistency across replicated nodes. The system must allow clients to specify consistency levels per operation (ONE, QUORUM, ALL) while maintaining availability during node failures and network partitions. The design should cover the core quorum protocol (R + W > N), conflict resolution via version vectors, read repair, hinted handoff, anti-entropy with Merkle trees, and operational tooling for cluster management.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What is the target scale (nodes, data size, throughput)? | 10–1000 nodes, TB–PB data, 10K–1M ops/sec per node |
| Is this a standalone store or a library embedded in applications? | Standalone distributed database (Cassandra/DynamoDB-style) with client drivers |
| What consistency levels must be supported? | ONE, QUORUM (majority), ALL, plus LOCAL_QUORUM for multi-DC |
| How are conflicts resolved when concurrent writes occur? | Version vectors detect conflicts; application provides merge function or last-writer-wins (LWW) with client timestamps |
| Must the system support multi-datacenter replication? | Yes, with per-DC replication factor and LOCAL_QUORUM consistency |
| What is the expected read/write ratio? | Configurable; typical workloads are read-heavy (90/10) or balanced (50/50) |
| Are range queries or secondary indexes required? | No — point lookups by partition key only (wide-column model) |
| What failure scenarios must be handled? | Node crash, network partition, disk corruption, slow nodes (GC pauses), rack/DC failure |

### Scope & Assumptions
**In Scope:**
- Quorum protocol implementation (coordinator, replica selection, acknowledgment collection)
- Consistency levels: ONE, QUORUM, LOCAL_QUORUM, ALL
- Version vectors for conflict detection and causality tracking
- Read repair (synchronous and asynchronous)
- Hinted handoff for temporary node unavailability
- Anti-entropy repair using Merkle trees
- Gossip-based membership and failure detection
- Consistent hashing with virtual nodes for partitioning
- Multi-datacenter replication with NetworkTopologyStrategy
- Client driver with token-aware routing and speculative retry

**Out of Scope:**
- SQL-like query language, joins, transactions across keys
- Secondary indexes (global or local)
- ACID transactions (only lightweight transactions via Paxos for compare-and-set)
- Blob storage for large objects (>100 KB values)
- Cross-region synchronous replication (async only)
- Schema migrations (schema changes are online but not transactional)

### Actors / User Roles
| Actor | Responsibilities |
|-------|------------------|
| Application Client | Issues reads/writes with consistency level; handles retries, speculative execution |
| Coordinator Node | Receives request, determines replicas, sends to replicas, collects acks, returns response |
| Replica Node | Stores data, serves reads, participates in gossip, hinted handoff, repair |
| Seed Nodes | Bootstrap contact points for new nodes joining the cluster |
| Operator / DevOps | Manages cluster (add/remove nodes, repair, backup, schema changes) |
| Monitoring System | Collects metrics, alerts on SLO violations, latency, error rates |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | Write a key-value pair with configurable consistency level (ONE, QUORUM, ALL, LOCAL_QUORUM) | P0 |
| FR-2 | Read a key with configurable consistency level, returning the latest version per quorum overlap | P0 |
| FR-3 | Detect concurrent writes using version vectors and return siblings to client for merge | P0 |
| FR-4 | Perform read repair when stale replicas are detected during read | P1 |
| FR-5 | Store hints for unreachable replicas and deliver them when the node recovers (hinted handoff) | P1 |
| FR-6 | Run anti-entropy repair using Merkle trees to reconcile divergent replicas | P1 |
| FR-7 | Support multi-datacenter replication with per-DC replication factor | P1 |
| FR-8 | Allow dynamic addition/removal of nodes with minimal data movement | P1 |
| FR-9 | Provide lightweight transactions (compare-and-set) via Paxos for rare strong-consistency needs | P2 |
| FR-10 | Expose metrics for latency, throughput, errors, hint queue size, repair progress | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR-1 | Write latency (p99) at QUORUM (N=3, W=2) | < 10 ms (same DC), < 50 ms (cross-DC async) |
| NFR-2 | Read latency (p99) at QUORUM (N=3, R=2) | < 15 ms (same DC) |
| NFR-3 | Availability during single-node failure | 99.99% (QUORUM still succeeds with N=3, W=2, R=2) |
| NFR-4 | Availability during single-DC failure (multi-DC) | 99.99% with LOCAL_QUORUM |
| NFR-5 | Data durability (acknowledged writes) | 99.999999999% (11 nines) with W ≥ 2 |
| NFR-6 | Horizontal scalability | Linear throughput scaling to 1000+ nodes |
| NFR-7 | Partition tolerance | Continue serving reads/writes during network partition (AP mode) |
| NFR-8 | Repair throughput | 10–50 MB/s per node during anti-entropy |
| NFR-9 | Hinted handoff retention | 3 hours default (configurable up to 24h) |
| NFR-10 | Cluster convergence time (gossip) | < 10 seconds for 1000-node cluster |

### Out of Scope
- Multi-key transactions (only single-partition lightweight transactions)
- Secondary indexes and materialized views
- User-defined functions / aggregates
- Geo-replication with synchronous cross-region writes
- Backup/restore to external object storage (handled by separate tooling)
- Encryption at rest (delegated to OS/volume encryption)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Parameter | Value | Derivation |
|-----------|-------|------------|
| Cluster size | 100 nodes (typical production) | Scales to 1000 |
| Replication factor (N) | 3 per DC | Standard for quorum |
| Write QPS (peak) | 500,000 writes/sec cluster-wide | 5,000 writes/sec/node |
| Read QPS (peak) | 2,000,000 reads/sec cluster-wide | 20,000 reads/sec/node |
| Read/Write ratio | 80/20 | Typical for time-series, IoT, messaging |
| Consistency level distribution | 60% QUORUM, 30% ONE, 10% LOCAL_QUORUM | Observed in production |

### Storage Estimation
| Parameter | Value | Calculation |
|-----------|-------|-------------|
| Avg value size | 1 KB | Application-dependent |
| Keys per node | 100 million | 100 GB / 1 KB |
| Raw data per node | 100 GB | 100M × 1 KB |
| With replication (RF=3) | 300 GB | 100 GB × 3 |
| Compaction overhead (2x) | 600 GB | SSTables + compaction temp |
| Index + Bloom filter + metadata | ~50 GB | ~5% of data |
| **Total disk per node** | **~650 GB** | Recommend 1 TB NVMe |
| Cluster raw capacity (100 nodes) | 10 TB | 100 GB × 100 |
| Cluster effective capacity | 3.3 TB | 10 TB / 3 |

### Bandwidth Estimation
| Path | Peak Bandwidth | Notes |
|------|----------------|-------|
| Client → Coordinator (write) | 500 MB/s | 500K writes × 1 KB |
| Coordinator → Replicas (write) | 1.5 GB/s | 3× fanout at QUORUM |
| Replica → Coordinator (read) | 2 GB/s | 2M reads × 1 KB × 2 replicas |
| Gossip traffic | < 10 MB/s | Negligible |
| Repair streaming | 500 MB/s per node | During active repair |
| Cross-DC replication (async) | 100 MB/s | Depends on write rate |

### Key Observations
1. **Quorum latency dominated by network RTT**: At QUORUM (W=2, R=2), write waits for 2nd fastest ack; read waits for 2nd fastest response. With 0.5 ms intra-DC RTT, p99 ~ 3–5 ms network + 1–2 ms disk.
2. **Disk I/O is the bottleneck for writes**: Commit log (sequential) + memtable flush (periodic) + compaction (background). NVMe essential.
3. **Read path touches multiple SSTables**: Bloom filters reduce disk seeks; row cache helps hot keys.
4. **Cross-DC async replication adds ~50–150 ms latency** but does not block local QUORUM writes.
5. **Repair is I/O intensive**: Must be throttled to not impact serving traffic (default 10–50 MB/s).

---

## 4. API Design

### API Endpoints
The system exposes a Thrift/gRPC/JSON-over-HTTP interface compatible with Cassandra Query Language (CQL) and DynamoDB-style APIs.

#### Write Operations
```
POST /keyspaces/{ks}/tables/{table}/rows
Content-Type: application/json
Consistency-Level: QUORUM

{
  "partition_key": "user:12345",
  "clustering_key": "event:67890",
  "columns": {
    "payload": "{...}",
    "timestamp": 1699999999000,
    "version": "client-generated-uuid"
  },
  "idempotency_key": "optional-client-token"
}
```

**Response (200 OK):**
```json
{
  "applied": true,
  "write_time_us": 2450,
  "consistency_level": "QUORUM",
  "replicas_acked": 2,
  "replicas_total": 3
}
```

#### Read Operations
```
GET /keyspaces/{ks}/tables/{table}/rows?partition_key=user:12345&clustering_key=event:67890
Consistency-Level: QUORUM
Accept-Version: vector-clock
```

**Response (200 OK) — Single version:**
```json
{
  "columns": {
    "payload": "{...}",
    "timestamp": 1699999999000
  },
  "version_vector": {"node-a": 5, "node-b": 3},
  "consistency_level": "QUORUM",
  "replicas_queried": 2,
  "read_repair_triggered": false
}
```

**Response (200 OK) — Siblings (conflict):**
```json
{
  "siblings": [
    {
      "columns": {"payload": "{v1}", "timestamp": 1699999999000},
      "version_vector": {"node-a": 5, "node-b": 3}
    },
    {
      "columns": {"payload": "{v2}", "timestamp": 1699999998000},
      "version_vector": {"node-a": 4, "node-b": 4}
    }
  ],
  "conflict": true,
  "message": "Concurrent writes detected; client must merge"
}
```

#### Lightweight Transaction (Compare-and-Set)
```
POST /keyspaces/{ks}/tables/{table}/rows/conditional
Consistency-Level: SERIAL

{
  "partition_key": "user:12345",
  "condition": "email = 'old@example.com'",
  "updates": {"email": "new@example.com"}
}
```

**Response:**
```json
{
  "applied": true,
  "paxos_rounds": 2,
  "latency_ms": 45
}
```

#### Repair & Admin Operations
```
POST /admin/repair/start
{
  "keyspace": "production",
  "tables": ["events", "users"],
  "parallelism": "SEQUENTIAL",
  "intensity": 0.3
}

GET /admin/repair/status?session_id=abc123

POST /admin/hints/deliver
{
  "target_node": "node-b",
  "max_hints": 10000
}
```

### Authentication / Authorization
- **Authentication**: Mutual TLS (mTLS) for inter-node; client certs or IAM tokens for applications
- **Authorization**: Role-based access control (RBAC) per keyspace/table: `SELECT`, `MODIFY`, `ALTER`, `AUTHORIZE`
- **Audit logging**: All DDL and authz changes logged to secure audit topic

### Idempotency
- Client-generated `idempotency_key` (UUID) deduplicates retries within 24-hour window
- Stored in a dedicated idempotency table with TTL
- Coordinator checks before forwarding to replicas

### Error Handling
| Error Code | HTTP Status | Retryable | Description |
|------------|-------------|-----------|-------------|
| `UNAVAILABLE` | 503 | Yes | Insufficient replicas alive for requested CL |
| `READ_TIMEOUT` | 504 | Yes | Replicas did not respond within read timeout |
| `WRITE_TIMEOUT` | 504 | Yes | Replicas did not ack within write timeout |
| `CONFLICT` | 409 | No | Siblings returned; client must merge |
| `LWT_FAILED` | 409 | Yes | Lightweight transaction condition not met |
| `OVERLOADED` | 503 | Yes | Node shedding load (hint queue full, compaction backlog) |
| `UNAUTHORIZED` | 401 | No | Invalid/missing credentials |
| `INVALID_QUERY` | 400 | No | Malformed request, missing partition key |

---

## 5. Data Model & Database Design

### Core Entities
| Entity | Description | Key Attributes |
|--------|-------------|----------------|
| **Keyspace** | Top-level namespace; defines replication strategy | `name`, `replication_strategy`, `replication_factor_per_dc`, `durable_writes` |
| **Table** | Container for rows; defined by partition key + clustering keys | `name`, `partition_key_columns`, `clustering_columns`, `columns`, `compaction_strategy`, `compression`, `default_ttl` |
| **Row** | Single record identified by partition key + clustering key | `partition_key`, `clustering_key`, `columns_map`, `version_vector`, `tombstone`, `ttl` |
| **Replica** | Copy of a partition on a specific node | `node_id`, `token_range`, `data_dir`, `generation`, `version` |
| **VersionVector** | Causality tracking for conflict detection | `map<node_id, counter>` |
| **MerkleTree** | Hash tree for anti-entropy range comparison | `root_hash`, `range_start`, `range_end`, `leaf_hashes[]` |
| **Hint** | Stored write for temporarily unreachable replica | `target_node`, `mutation`, `timestamp`, `ttl` |

### Database Selection
| Data Type | Store | Rationale |
|-----------|-------|-----------|
| Primary key-value data | **Apache Cassandra / Amazon Keyspaces** | Leaderless, tunable consistency, wide-column, LSM-tree write path, proven at massive scale (Netflix, Apple, Discord) |
| Cluster metadata (schema, token map) | **etcd / Consul (Raft)** | Strong consistency required for schema changes, token ownership; small data size |
| Gossip state (membership, health) | **In-memory + gossip protocol** | Ephemeral, eventually consistent, no persistence needed |
| Metrics / time-series | **Prometheus + Thanos / VictoriaMetrics** | High cardinality, long retention, standard observability stack |
| Distributed traces | **Jaeger / Tempo** | OpenTelemetry compatible, sampling for high throughput |

### Schema Design (CQL)
```sql
-- Keyspace with NetworkTopologyStrategy for multi-DC
CREATE KEYSPACE production
WITH replication = {
  'class': 'NetworkTopologyStrategy',
  'us-east-1': 3,
  'us-west-2': 3,
  'eu-west-1': 3
}
AND durable_writes = true;

-- Example table: user events (time-series)
CREATE TABLE production.user_events (
  user_id uuid,
  event_time timeuuid,
  event_type text,
  payload blob,
  version_vector map<text, int>,  -- serialized vector clock
  PRIMARY KEY (user_id, event_time)
) WITH CLUSTERING ORDER BY (event_time DESC)
  AND compaction = {'class': 'TimeWindowCompactionStrategy', 'compaction_window_unit': 'DAYS', 'compaction_window_size': '1'}
  AND compression = {'class': 'LZ4Compressor'}
  AND default_time_to_live = 2592000  -- 30 days
  AND gc_grace_seconds = 864000;      -- 10 days for tombstones

-- Idempotency table
CREATE TABLE production.idempotency_keys (
  idempotency_key text PRIMARY KEY,
  request_hash text,
  response blob,
  created_at timestamp
) WITH default_time_to_live = 86400;  -- 24 hours

-- Hinted handoff table (internal)
CREATE TABLE system.hints (
  target_node uuid,
  hint_id timeuuid,
  mutation blob,
  created_at timestamp,
  PRIMARY KEY (target_node, hint_id)
) WITH compaction = {'class': 'SizeTieredCompactionStrategy'}
  AND default_time_to_live = 10800;  -- 3 hours
```

### Indexing Strategy
| Index Type | Use Case | Implementation |
|------------|----------|----------------|
| **Partition Key Index** | Primary lookup by `user_id` | Built-in; hash partitioner maps to token range |
| **Clustering Key Order** | Range scans within partition (e.g., last 100 events) | Built-in; SSTables sorted by clustering key |
| **Bloom Filter** | Avoid reading SSTables that don't contain key | Per-SSTable; ~1-2% false positive rate |
| **Partition Key Cache** | Hot partition metadata in memory | LRU cache; 10-20% of heap |
| **Row Cache** | Hot rows fully in memory | Optional; for read-heavy small rows |
| **Secondary Index** | **Not supported** — use denormalization or external search (Elasticsearch) | N/A |

### Partitioning / Sharding
- **Partitioner**: Murmur3Partitioner (default) — consistent hashing with 128-bit tokens
- **Virtual Nodes (vnodes)**: 16–256 per physical node (default 16 in Cassandra 4.0+)
- **Token Range Assignment**: Each vnode owns a contiguous token range; replication factor determines how many successors hold copies
- **Multi-DC**: NetworkTopologyStrategy places replicas in distinct racks/DCs per DC's RF
- **Adding a Node**: Bootstraps by streaming data from replicas of token ranges it now owns; ~1/N of data moves
- **Removing a Node**: Decommission streams its data to other replicas before shutdown

### Data Lifecycle
| Policy | Setting | Rationale |
|--------|---------|-----------|
| **TTL (Time-To-Live)** | Per-row or table default (e.g., 30 days for events) | Auto-expiry avoids manual deletes |
| **Tombstone GC Grace** | 10 days (864000 seconds) | Allows repair to propagate deletes before GC |
| **Compaction** | TimeWindowCompactionStrategy (TWCS) for time-series; SizeTiered (STCS) for general | TWCS aligns SSTables to time windows, avoids read amplification |
| **Repair Schedule** | Weekly full repair; incremental repair daily | Keeps replicas consistent; Merkle tree comparison |
| **Hint Retention** | 3 hours (configurable to 24h) | Covers short outages; longer outages need repair |

---

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    subgraph Client["Application Clients"]
        C1[Client Driver<br/>Token-Aware, Speculative Retry]
    end

    subgraph Cluster["Distributed Database Cluster"]
        subgraph DC1["Data Center 1 (us-east-1)"]
            R1[Rack 1]
            R2[Rack 2]
            R3[Rack 3]
            
            subgraph R1["Rack 1"]
                N1[Node 1<br/>vnodes: 16]
                N2[Node 2<br/>vnodes: 16]
            end
            
            subgraph R2["Rack 2"]
                N3[Node 3<br/>vnodes: 16]
                N4[Node 4<br/>vnodes: 16]
            end
            
            subgraph R3["Rack 3"]
                N5[Node 5<br/>vnodes: 16]
                N6[Node 6<br/>vnodes: 16]
            end
        end
        
        subgraph DC2["Data Center 2 (us-west-2)"]
            N7[Node 7<br/>vnodes: 16]
            N8[Node 8<br/>vnodes: 16]
            N9[Node 9<br/>vnodes: 16]
        end
    end

    subgraph Coordination["Cluster Coordination"]
        Gossip[Gossip Protocol<br/>Membership, Health, Schema]
        Seeds[Seed Nodes<br/>Bootstrap Contact Points]
    end

    subgraph External["External Systems"]
        Monitor[Monitoring<br/>Prometheus, Grafana]
        Trace[Distributed Tracing<br/>Jaeger/Tempo]
        Repair[Repair Manager<br/>Scheduled/Manual]
        Backup[Backup Service<br/>Snapshot + Incremental]
    end

    C1 -->|CQL/Thrift/gRPC| N1
    C1 -->|CQL/Thrift/gRPC| N3
    C1 -.->|Speculative Retry| N5
    
    N1 <-->|Gossip| N2
    N1 <-->|Gossip| N3
    N1 <-->|Gossip| N7
    
    N1 -->|Write Path<br/>CommitLog → MemTable → SSTable| Disk1[(Local NVMe)]
    N3 -->|Read Path<br/>Bloom Filter → Partition Index → SSTable| Disk3[(Local NVMe)]
    
    N1 -.->|Hinted Handoff| N2
    N1 -.->|Read Repair| N3
    N1 -.->|Anti-Entropy<br/>Merkle Tree| N7
    
    Gossip -.->|Membership| N1
    Gossip -.->|Membership| N7
    Seeds -.->|Bootstrap| N1
    
    Monitor -->|Metrics| N1
    Trace -->|Traces| N1
    Repair -->|Repair Jobs| N1
    Backup -->|Snapshots| N1
```

### Architecture Diagram (AWS-Specific)

```mermaid
graph TB
    subgraph Client["Application Clients"]
        C1[Client SDK<br/>Token-Aware, Speculative Retry]
    end

    subgraph AWS["AWS Cloud"]
        subgraph Network["Network Layer"]
            Route53[Route 53<br/>Latency-Based Routing]
            ALB[Application Load Balancer<br/>TLS Termination]
            VPC[VPC<br/>Multi-AZ Subnets]
        end
        
        subgraph Compute["Compute Layer"]
            subgraph DC1["us-east-1 (Primary)"]
                subgraph AZ1["AZ-a"]
                    EC2_1[EC2 i3en.2xlarge<br/>Cassandra Node 1]
                    EC2_2[EC2 i3en.2xlarge<br/>Cassandra Node 2]
                end
                subgraph AZ2["AZ-b"]
                    EC2_3[EC2 i3en.2xlarge<br/>Cassandra Node 3]
                    EC2_4[EC2 i3en.2xlarge<br/>Cassandra Node 4]
                end
                subgraph AZ3["AZ-c"]
                    EC2_5[EC2 i3en.2xlarge<br/>Cassandra Node 5]
                    EC2_6[EC2 i3en.2xlarge<br/>Cassandra Node 6]
                end
            end
            
            subgraph DC2["us-west-2 (Secondary)"]
                subgraph AZ4["AZ-a"]
                    EC2_7[EC2 i3en.2xlarge<br/>Cassandra Node 7]
                end
                subgraph AZ5["AZ-b"]
                    EC2_8[EC2 i3en.2xlarge<br/>Cassandra Node 8]
                end
                subgraph AZ6["AZ-c"]
                    EC2_9[EC2 i3en.2xlarge<br/>Cassandra Node 9]
                end
            end
        end
        
        subgraph Managed["Managed Services"]
            Keyspaces[Amazon Keyspaces<br/>Serverless Cassandra]
            DDB[DynamoDB<br/>Idempotency / Metadata]
            ElastiCache[ElastiCache Redis<br/>Row Cache / Hot Keys]
            S3[S3<br/>Snapshots, Backups, Repair Artifacts]
            EventBridge[EventBridge<br/>Schema Changes, Alerts]
            StepFn[Step Functions<br/>Repair Orchestration]
            Lambda[Lambda<br/>Repair Automation, Hint Delivery]
        end
        
        subgraph Coordination["Coordination & State"]
            etcd[etcd on EKS<br/>Schema, Token Map]
            CloudMap[AWS Cloud Map<br/>Service Discovery]
        end
        
        subgraph Observability["Observability"]
            CW[CloudWatch<br/>Metrics, Logs, Alarms]
            XRay[X-Ray<br/>Distributed Tracing]
            AMP[Amazon Managed Prometheus<br/>Custom Metrics]
            AMG[Amazon Managed Grafana<br/>Dashboards]
        end
    end

    C1 -->|SigV4 / IAM| Route53
    Route53 --> ALB
    ALB --> VPC
    VPC --> EC2_1
    VPC --> EC2_3
    VPC --> EC2_5
    
    EC2_1 <-->|Gossip (7000/7001)| EC2_2
    EC2_1 <-->|Gossip| EC2_3
    EC2_1 <-->|Gossip| EC2_7
    EC2_1 <-->|CQL (9042)| C1
    
    EC2_1 -->|CommitLog + SSTables| NVMe1[(Local NVMe<br/>Instance Store)]
    EC2_3 -->|CommitLog + SSTables| NVMe3[(Local NVMe)]
    
    EC2_1 -.->|Hinted Handoff| EC2_2
    EC2_1 -.->|Read Repair| EC2_3
    EC2_1 -.->|Anti-Entropy| EC2_7
    
    EC2_1 -->|Stream Snapshots| S3
    EC2_1 -->|Incremental Backup| S3
    EC2_1 -->|Repair Artifacts| S3
    
    Lambda -->|Scheduled Repair| StepFn
    StepFn -->|Orchestrate| EC2_1
    StepFn -->|Orchestrate| EC2_7
    EventBridge -->|Schema Change| Lambda
    EventBridge -->|Node Health| Lambda
    
    EC2_1 -->|Metrics| CW
    EC2_1 -->|Metrics| AMP
    EC2_1 -->|Traces| XRay
    CW -->|Alarms| AMG
    AMP -->|Dashboards| AMG
    
    etcd -->|Schema/Token Map| EC2_1
    CloudMap -->|Discovery| C1
    
    Keyspaces -.->|Alternative<br/>Serverless| C1
    DDB -.->|Idempotency Keys| C1
    ElastiCache -.->|Row Cache| EC2_1
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **Client Driver** | Token-aware routing, speculative retry, load balancing, retry policies | DataStax Java/Go/Python drivers, AWS SDK |
| **Coordinator Node** | Receives request, calculates replicas, sends to replicas, collects acks, resolves versions | Cassandra node (any node can coordinate) |
| **Replica Node** | Stores data (commit log, memtable, SSTables), serves reads, participates in gossip/repair | Cassandra node |
| **Gossip Protocol** | Membership, failure detection, schema propagation, token ring state | Internal (port 7000/7001) |
| **Partitioner** | Maps partition key → token → replica set (preference list) | Murmur3Partitioner + vnodes |
| **Consistency Level Engine** | Enforces R/W/QUORUM/ALL/LOCAL_QUORUM/LOCAL_ONE/SERIAL | Coordinator logic |
| **Version Vector** | Tracks causality per key; detects concurrent writes | Per-row metadata |
| **Read Repair** | Repairs stale replicas detected during read (sync + async) | Coordinator background task |
| **Hinted Handoff** | Stores writes for down replicas; replays on recovery | Hint store (local table + in-memory queue) |
| **Anti-Entropy Repair** | Merkle tree comparison; streams missing data | `nodetool repair`, incremental repair |
| **Compaction Manager** | Merges SSTables, drops tombstones, rebuilds indexes | STCS, TWCS, LCS strategies |
| **Schema Registry** | Stores schema, propagates via gossip, validates migrations | etcd (strong) + gossip (eventual) |
| **Repair Orchestrator** | Schedules, monitors, throttles repair jobs | Step Functions + Lambda |
| **Observability** | Metrics, logs, traces, alerts | CloudWatch, X-Ray, Prometheus, Grafana |

### Communication Patterns

| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| Client → Coordinator | Synchronous RPC | CQL over TCP (port 9042) | < 5 ms p99 |
| Coordinator → Replicas (write) | Parallel fan-out, wait for W acks | Internal messaging (Netty) | < 10 ms p99 |
| Coordinator → Replicas (read) | Parallel fan-out, wait for R responses | Internal messaging | < 15 ms p99 |
| Replica → Replica (gossip) | Periodic push-pull (1 sec interval) | TCP (port 7000/7001) | Eventual (~10s) |
| Replica → Replica (repair) | Streaming (bulk) + Merkle tree diff | TCP (port 7001) | Hours for full repair |
| Coordinator → Hint Store | Async write (fire-and-forget) | Local disk + in-memory queue | < 1 ms |
| Node → Schema Registry | Watch + notify | etcd gRPC watch | < 100 ms |
| Repair Orchestrator → Nodes | Async job submission | HTTP/gRPC | Minutes to hours |

### Request / Data Flow

#### Write Path (QUORUM, N=3, W=2)
```
1. Client sends INSERT with CL=QUORUM to any node (Coordinator)
2. Coordinator hashes partition key → token → preference list [Node A, Node B, Node C]
3. Coordinator sends WriteMutation to all 3 replicas in parallel
4. Each replica:
   a. Appends to Commit Log (durability, fsync configurable)
   b. Updates MemTable (in-memory, sorted)
   c. Increments local version vector counter
   d. Sends ack to Coordinator
5. Coordinator waits for W=2 acks (first 2 to respond)
6. Coordinator returns success to Client
7. If 3rd replica was slow/down:
   a. Coordinator stores hint for Node C (target_node, mutation, TTL=3h)
   b. Background hint delivery retries when Node C recovers
8. MemTable flushes to SSTable when threshold reached (background)
9. Compaction merges SSTables, drops tombstones (background)
```

#### Read Path (QUORUM, N=3, R=2)
```
1. Client sends SELECT with CL=QUORUM to Coordinator
2. Coordinator determines preference list [Node A, Node B, Node C]
3. Coordinator sends ReadCommand to all 3 replicas:
   - To 1 replica: full data request (data + version vector)
   - To R-1=1 replica: digest request (hash of data + version vector)
4. Replicas respond with data/digest + version vector
5. Coordinator compares version vectors:
   a. If all match → return data from data replica
   b. If digest mismatch → read repair triggered:
      i. Coordinator sends newest version to stale replicas (async)
      ii. Returns data to client immediately (does not wait for repair)
   c. If version vectors concurrent (neither dominates) → return siblings to client
6. Client receives data or siblings; merges if needed
```

#### Read Repair Variants
| Type | Trigger | Behavior |
|------|---------|----------|
| **Synchronous (blocking)** | `read_repair_chance = 1.0` (deprecated) | Coordinator waits for repair acks before responding |
| **Asynchronous (default)** | `read_repair_chance = 0.1` (10% of reads) | Coordinator fires repair in background, returns immediately |
| **Full Repair** | `nodetool repair` | Merkle tree comparison across entire token range |

### Technology Choices

| Layer | Choice | Justification |
|-------|--------|---------------|
| **Data Store** | Apache Cassandra 4.x / Amazon Keyspaces | Leaderless, tunable consistency, LSM-tree, proven at scale (Netflix: 1000+ nodes, 1M+ writes/sec) |
| **Coordination** | etcd (Raft) for schema/token map | Strong consistency required for metadata; small data size |
| **Membership** | Gossip protocol (internal) | Decentralized, scales to 1000+ nodes, no SPOF |
| **Partitioning** | Murmur3Partitioner + 16 vnodes/node | Uniform distribution, minimal data movement on scaling |
| **Serialization** | Custom binary protocol (CQL) + protobuf for internal | Low overhead, schema-aware, versioned |
| **Compression** | LZ4 (default) / ZSTD (higher ratio) | Fast compression/decompression, good ratio for JSON/blobs |
| **Compaction** | TWCS for time-series, STCS for general | TWCS avoids read amplification for time-ordered data |
| **Client Driver** | Token-aware, speculative retry, DC-aware | Reduces coordinator hops, masks tail latency |
| **Observability** | OpenTelemetry → Prometheus/CloudWatch + X-Ray | Vendor-neutral, standard ecosystem |
| **Orchestration** | Kubernetes (EKS) / EC2 Auto Scaling | Self-healing, rolling updates, capacity management |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Quorum Write with Hinted Handoff

```mermaid
sequenceDiagram
    participant Client
    participant Coord as Coordinator (Node A)
    participant R1 as Replica 1 (Node A)
    participant R2 as Replica 2 (Node B)
    participant R3 as Replica 3 (Node C - DOWN)
    participant Hints as Hint Store (Node A)

    Client->>Coord: WRITE key=X, value=V, CL=QUORUM
    Coord->>Coord: Hash key → token → preference list [A, B, C]
    par Parallel Write
        Coord->>R1: WriteMutation(V, vv={A:1})
        Coord->>R2: WriteMutation(V, vv={A:1})
        Coord->>R3: WriteMutation(V, vv={A:1}) --X FAILS (timeout)
    end
    R1-->>Coord: Ack (vv={A:1})
    R2-->>Coord: Ack (vv={A:1})
    Note over Coord: W=2 acks received → WRITE SUCCESS
    Coord-->>Client: 200 OK (replicas_acked=2)
    
    Coord->>Hints: Store Hint(target=C, mutation=V, vv={A:1}, TTL=3h)
    Note over Hints: Hint persisted to local disk + memory queue
    
    %% Later: Node C recovers
    participant R3_Recovered as Node C (Recovered)
    Hints->>R3_Recovered: Deliver Hint (retry with backoff)
    R3_Recovered->>R3_Recovered: Apply mutation to CommitLog + MemTable
    R3_Recovered-->>Hints: Ack
    Hints->>Hints: Delete hint
```

**Key Points:**
- Write succeeds as long as W replicas ack; down replicas don't block
- Hinted handoff converts sloppy quorum (fallback nodes) back to strict quorum
- Hint TTL (3h default) bounds storage; longer outages require repair
- Version vector increments only on coordinator's node (A:1); replicas apply same VV

### Core Workflow: Quorum Read with Read Repair

```mermaid
sequenceDiagram
    participant Client
    participant Coord as Coordinator (Node A)
    participant R1 as Replica 1 (Node A) -- Data + VV
    participant R2 as Replica 2 (Node B) -- Digest + VV
    participant R3 as Replica 3 (Node C) -- Digest + VV (STALE)

    Client->>Coord: READ key=X, CL=QUORUM
    Coord->>Coord: Preference list [A, B, C]
    par Parallel Read
        Coord->>R1: ReadCommand(FULL_DATA)
        Coord->>R2: ReadCommand(DIGEST)
        Coord->>R3: ReadCommand(DIGEST)
    end
    R1-->>Coord: Data(V1), VV={A:5, B:3}
    R2-->>Coord: Digest(hash(V1)), VV={A:5, B:3}
    R3-->>Coord: Digest(hash(V0)), VV={A:4, B:3}  -- STALE
    
    Coord->>Coord: Compare VVs: R1=R2 > R3 (R3 behind on A)
    Coord-->>Client: 200 OK Data(V1)  -- Returns immediately
    
    %% Async Read Repair
    Coord->>R3: ReadRepair(V1, VV={A:5, B:3}) -- Background
    R3->>R3: Apply update to MemTable
    R3-->>Coord: Repair Ack
```

**Key Points:**
- Coordinator requests full data from 1 replica, digests from R-1 replicas
- Digest = hash(data) + version vector; cheap to compare
- Read repair is async by default (10% chance); doesn't block read response
- Stale replica catches up via normal write path

### Concurrency Handling: Version Vectors & Conflict Detection

```mermaid
flowchart TD
    A[Client 1 writes<br/>VV={A:5, B:3}] --> C[Coordinator<br/>stores VV]
    B[Client 2 writes<br/>concurrently<br/>VV={A:4, B:4}] --> C
    C --> D{Compare VVs}
    D -->|VV1 dominates VV2| E[Return newer<br/>single version]
    D -->|VV2 dominates VV1| E
    D -->|Concurrent<br/>(each ahead on one node)| F[Return SIBLINGS<br/>to client]
    F --> G[Client merges:<br/>- Union (shopping cart)<br/>- LWW (timestamp)<br/>- App-specific]
    G --> H[Write merged<br/>version with<br/>new VV={A:6, B:5}]
```

**Version Vector Rules:**
- Each node increments its own counter on write
- VV1 ≤ VV2 iff ∀ nodes: VV1[node] ≤ VV2[node]
- Concurrent iff ¬(VV1 ≤ VV2) ∧ ¬(VV2 ≤ VV1)
- Pruning: Drop oldest entries when VV size > threshold (e.g., 10); may create false conflicts (safe)

**Conflict Resolution Strategies:**
| Strategy | Use Case | Data Loss Risk |
|----------|----------|----------------|
| **Application Merge** | Shopping cart, collaborative editing | None (union) |
| **Last-Writer-Wins (LWW)** | Immutable events, metrics, logs | Low (clock skew) |
| **Client Timestamp + Node ID Tiebreak** | General purpose | Medium |
| **CRDTs** | Counters, sets, registers | None (mathematical) |

### Consistency Model

| Consistency Level | Read (R) | Write (W) | Overlap Guarantee | Latency | Availability |
|-------------------|----------|-----------|-------------------|---------|--------------|
| **ONE** | 1 | 1 | None (R+W=2 ≤ N=3) | Lowest | Highest |
| **QUORUM** | 2 | 2 | Yes (R+W=4 > N=3) | Medium | High (tolerates 1 failure) |
| **LOCAL_QUORUM** | 2 (local DC) | 2 (local DC) | Yes (per DC) | Medium | High (cross-DC async) |
| **ALL** | 3 | 3 | Yes (R+W=6 > N=3) | Highest | Lowest (any failure blocks) |
| **SERIAL (LWT)** | Paxos majority | Paxos majority | Linearizable | Highest (4 RTT) | Medium |

**PACELC Analysis:**
- **Partition (P)**: System chooses Availability (AP) — continues serving at ONE/QUORUM if majority reachable
- **Else (E)**: System chooses Latency (L) over Consistency (C) — async replication, read repair, hinted handoff
- **Classification**: **PA/EL** — Available during partition, Low latency normally

### Caching Strategy

| Cache Layer | Scope | TTL | Invalidation | Consistency Impact |
|-------------|-------|-----|--------------|-------------------|
| **Row Cache** (Cassandra) | Hot rows, fully deserialized | Configurable (default off) | On write to partition | Eventual (stale reads possible) |
| **Key Cache** (Cassandra) | Partition index entries | Always on (heap) | On SSTable flush | None (metadata only) |
| **ElastiCache Redis** | Application-level hot keys | 1–60 sec | Explicit delete / TTL | Eventual; read-through on miss |
| **Client-Side Cache** | Driver query cache | Short (100ms–1s) | Invalidation via notifications | Eventual |

**Cache-Aside Pattern for Hot Keys:**
```
1. Client checks Redis (ElastiCache) for key
2. Hit → return cached value (with version check)
3. Miss → read from Cassandra at QUORUM
4. Write to Redis with TTL
5. On write: invalidate Redis key + write to Cassandra
```

### Asynchronous Processing

| Async Path | Queue/Mechanism | Retry Policy | DLQ |
|------------|-----------------|--------------|-----|
| **Hinted Handoff** | In-memory queue + persistent hint table | Exponential backoff (1s, 2s, 4s... max 1h) | Hints expired after TTL (3h) → repair needed |
| **Read Repair** | Coordinator background executor | Fire-and-forget (best effort) | N/A (idempotent) |
| **Anti-Entropy Repair** | Repair manager (Step Functions) | Streaming with checkpointing | Failed ranges re-queued |
| **Cross-DC Replication** | Async mutation replication (Cassandra) | Continuous streaming | N/A (eventual) |
| **Compaction** | Background compaction manager | N/A (self-throttling) | N/A |

### Failure Scenarios & Recovery

| Failure | Detection | Impact | Recovery |
|---------|-----------|--------|----------|
| **Single Node Crash** | Gossip (phi accrual, ~10-15s) | Reads/writes at QUORUM continue (N=3, W=2, R=2) | Node restarts, streams hints, repairs if needed |
| **Network Partition (split-brain)** | Gossip + phi accrual | Each side sees other as down; QUORUM requires majority | Majority side continues; minority rejects QUORUM (UNAVAILABLE) |
| **Slow Node (GC pause)** | Speculative retry (driver) + dynamic snitch | Tail latency spikes | Driver retries to other replica; dynamic snitch avoids slow node |
| **Disk Failure** | I/O errors, checksum mismatch | Node marks data directories failed | Replace disk, bootstrap node (stream from replicas) |
| **Rack/DC Failure** | Gossip + snitch | LOCAL_QUORUM fails if DC loses majority | Traffic shifts to healthy DC; async replication catches up |
| **Schema Disagreement** | Gossip schema version mismatch | DDL blocked; reads/writes may fail | Operator runs `nodetool repair_schema` or restart |
| **Hint Queue Overflow** | Hint store size > threshold | New hints dropped; UNAVAILABLE for down replicas | Increase hint TTL, add disk, or run repair |

### Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **Commit Log fsync** | Write latency spikes, high iowait | `commitlog_sync: periodic` (batch), dedicated disk, NVMe |
| **MemTable Flush** | Write stall during flush | Larger memtable heap, off-heap memtables, STCS |
| **Compaction Backlog** | Read latency increases, disk usage grows | Increase compaction throughput, TWCS for time-series, LeveledCompaction for read-heavy |
| **Hot Partition** | One node CPU/disk saturated | Split partition key (salting), cache hot key, directory-based sharding |
| **Cross-DC Latency** | LOCAL_QUORUM slow, async replication lag | Place DCs < 2ms apart, increase async replication workers |
| **Repair Impact** | Serving latency spikes during repair | Throttle repair (intensity 0.1-0.3), run off-peak, incremental repair |
| **Tombstone Accumulation** | Read timeouts, scan many SSTables | Lower `gc_grace_seconds`, TWCS, avoid delete-heavy workloads |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
| Dimension | Scaling Mechanism | Limits |
|-----------|-------------------|--------|
| **Throughput (writes)** | Add nodes → more vnodes → more parallel write paths | Linear to ~1000 nodes; coordination overhead grows |
| **Throughput (reads)** | Add nodes + row cache + read replicas | Linear; read fan-out increases with RF |
| **Storage** | Add nodes → token ranges redistributed (1/N data moves) | Per-node limit ~2-4 TB (compaction time) |
| **Multi-DC** | Add DC with own RF; async replication | Cross-DC bandwidth, latency |
| **Client Connections** | Driver connection pooling (1-2 per core) | ~10K connections/node |

**Adding a Node (Bootstrap):**
```
1. New node contacts seed nodes via gossip
2. Learns token ring, claims vnode ranges
3. Streams data from replicas of claimed ranges
4. Builds local indexes, Bloom filters
5. Announces readiness via gossip
6. Traffic gradually shifts (dynamic snitch)
```
Time: ~1 hour per TB streamed (network bound)

### Load Balancing
| Level | Mechanism |
|-------|-----------|
| **Client-Side** | Token-aware driver routes directly to replica owning partition key |
| **DC-Aware** | Driver prefers local DC replicas; configurable `local_dc` |
| **Speculative Retry** | Driver sends parallel request to 2nd replica if 1st > p99 latency |
| **Dynamic Snitch** | Scores replicas by recent latency; routes away from slow nodes |
| **Server-Side** | None (leaderless); any node can coordinate |

### Fault Tolerance
| Failure Domain | Tolerance | Mechanism |
|----------------|-----------|-----------|
| **Node** | N - W writes, N - R reads | Quorum overlap |
| **Rack** | NetworkTopologyStrategy places replicas in distinct racks | Rack-aware snitch |
| **Availability Zone** | Multi-AZ deployment (3 AZs/DC) | AZ-aware snitch |
| **Data Center** | Multi-DC with async replication | LOCAL_QUORUM per DC |
| **Network Partition** | Majority partition serves QUORUM; minority returns UNAVAILABLE | Phi accrual failure detection |

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 15 min (single node), < 4 hr (DC) | Automated bootstrap, parallel streaming |
| **RPO (Recovery Point Objective)** | 0 (acknowledged writes) | W ≥ 2 durability; async cross-DC < 1s lag |
| **Backup** | Daily snapshots + incremental | `nodetool snapshot` → S3; point-in-time recovery |
| **Cross-Region DR** | Active-passive or active-active | Async replication to standby DC; failover via Route 53 |

### Performance Optimization
| Optimization | Impact |
|--------------|--------|
| **Off-heap MemTables** | Reduces GC pressure, supports larger memtables |
| **Zero-Copy Reads** | Memory-mapped SSTables, avoid heap allocation |
| **Partition Key Cache** | 10-20% heap → avoids partition index lookup |
| **Row Cache** | For small, hot rows (e.g., user profiles) |
| **Compression (LZ4/ZSTD)** | 2-4x storage reduction, faster disk I/O |
| **TWCS for Time-Series** | Eliminates read amplification, aligns SSTables to time windows |
| **Speculative Retry** | Masks tail latency (p99 → p99.9) |
| **Prepared Statements** | Avoids query parsing, enables token-aware routing |

---

## 9. Security & Data Protection

### Authentication
- **Inter-Node**: Mutual TLS (mTLS) with certificate rotation (cert-manager)
- **Client-to-Node**: IAM authentication (AWS Keyspaces) or username/password + LDAP/OIDC
- **Driver**: Token-aware, SSL/TLS enabled by default

### Authorization
- **RBAC Roles**: `SUPERUSER`, `ADMIN`, `READ_ONLY`, `WRITE_ONLY`, custom
- **Permissions**: Per keyspace/table: `SELECT`, `MODIFY`, `ALTER`, `AUTHORIZE`, `DESCRIBE`
- **Row-Level Security**: Not native; implement via application-layer filters

### Data Encryption
| State | Method |
|-------|--------|
| **In Transit** | TLS 1.3 (inter-node, client-node, inter-DC) |
| **At Rest** | AES-256 via OS disk encryption (LUKS) or AWS EBS encryption |
| **In Memory** | Not encrypted (performance); rely on memory isolation |

### PII / Sensitive Data
- **Data Minimization**: Store only required fields; hash/tokenize PII (email, SSN)
- **Field-Level Encryption**: Application-level envelope encryption for sensitive columns
- **TTL Enforcement**: Auto-expiry for temporary data (sessions, tokens)
- **Audit Logging**: All DDL, authz changes, and sensitive table access logged to immutable store

### Abuse Prevention
- **Rate Limiting**: Per-client quota via driver-side throttling + server-side `RateLimiter` (token bucket)
- **Query Timeout**: Hard limits on read/write latency (default 10s/5s)
- **Connection Limits**: Max connections per client IP / user
- **Expensive Query Detection**: `system_traces` + slow query log

### Audit Logging
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "event_type": "DATA_ACCESS",
  "user": "app-service-prod",
  "keyspace": "production",
  "table": "user_pii",
  "operation": "SELECT",
  "consistency_level": "QUORUM",
  "source_ip": "10.0.1.45",
  "request_id": "req-abc123"
}
```

---

## 10. Observability & Operations

### Metrics (Key SLOs)
| Metric | Target | Alert Threshold |
|--------|--------|-----------------|
| **Write Latency p99 (QUORUM)** | < 10 ms | > 50 ms for 5 min |
| **Read Latency p99 (QUORUM)** | < 15 ms | > 100 ms for 5 min |
| **Error Rate** | < 0.1% | > 1% for 2 min |
| **Availability (QUORUM)** | 99.99% | < 99.9% for 10 min |
| **Hint Queue Size** | < 10,000 | > 100,000 |
| **Repair Progress** | Complete weekly | Stalled > 24 hr |
| **Compaction Backlog** | < 50 pending | > 200 pending |
| **Disk Usage** | < 70% | > 85% |
| **GC Pause (p99)** | < 200 ms | > 1 s |
| **Cross-DC Replication Lag** | < 1 s | > 10 s |

### Logging
- **Structured JSON**: All logs as JSON with `timestamp`, `level`, `logger`, `message`, `context`
- **Correlation IDs**: `request_id` propagated across coordinator → replicas → client
- **Log Levels**: ERROR (failures), WARN (retries, hints), INFO (bootstrap, repair), DEBUG (verbose)
- **Sampling**: High-volume paths (read/write) sampled at 1%; errors always logged

### Distributed Tracing
- **Instrumentation**: OpenTelemetry Java/Go agent on all nodes
- **Trace Context**: W3C TraceContext headers propagated via CQL custom payload
- **Spans**: 
  - `cassandra.write` (coordinator → replicas)
  - `cassandra.read` (coordinator → replicas + digest compare)
  - `cassandra.repair` (Merkle tree diff + streaming)
  - `cassandra.hint_delivery`
- **Sampling**: 10% of requests; 100% of errors
- **Backend**: AWS X-Ray / Jaeger / Tempo

### Alerting
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| **NodeDown** | Gossip reports node DOWN > 2 min | P1 | Check EC2 health, restart Cassandra, verify disk |
| **QuorumUnavailable** | `UNAVAILABLE` errors > 5% | P1 | Check node count, network partition, add capacity |
| **HintQueueBacklog** | Hints > 100K for 10 min | P2 | Check target node health, increase hint TTL, manual repair |
| **RepairStalled** | No progress > 2 hr | P2 | Check streaming errors, throttle, restart repair |
| **DiskSpaceCritical** | Disk > 85% | P1 | Add disk, trigger compaction, archive old data |
| **HighLatency** | p99 > SLO for 5 min | P2 | Check GC, compaction, hot partitions, add nodes |
| **SchemaDisagreement** | Gossip schema version mismatch | P2 | Run `nodetool repair_schema`, restart affected nodes |

### Operational Recovery
| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Node Won't Start** | Check `system.log`, `debug.log`, disk health | 1. Verify commit log integrity 2. `nodetool scrub` 3. Replace disk if corrupt 4. Bootstrap |
| **Data Inconsistency** | `nodetool repair --preview` shows mismatches | 1. Run full repair on affected range 2. Verify with `nodetool verify` |
| **Split Brain** | Two DCs both think they're primary | 1. Quarantine minority DC 2. Repair from majority 3. Re-enable replication |
| **Hot Partition** | `nodetool tablestats` shows 1 partition >> avg | 1. Identify key 2. Salt partition key 3. Redistribute |
| **Tombstone Explosion** | Read timeouts, high SSTable count | 1. Lower `gc_grace_seconds` 2. Run compaction 3. Switch to TWCS |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale | Alternatives Considered |
|----------|--------|-----------|-------------------------|
| **Replication Model** | Leaderless (Dynamo-style) | No single leader bottleneck; any node coordinates; multi-DC natural | Single-leader (Raft/Paxos) — simpler consistency but write bottleneck, failover latency |
| **Consistency** | Tunable per operation (ONE/QUORUM/ALL) | Application chooses per use case; wallet=QUORUM, feed=ONE | Fixed strong consistency (Spanner) — higher latency, lower availability |
| **Conflict Detection** | Version Vectors | Detects true concurrency; enables application merge | Last-Writer-Wins (LWW) — simpler but silent data loss; Vector clocks — more metadata |
| **Conflict Resolution** | Application merge (siblings returned) | Preserves all updates; correct for collaborative data | LWW with client timestamps — clock skew loses writes; CRDTs — limited data types |
| **Partitioning** | Consistent Hashing + Virtual Nodes | Minimal data movement on scale; uniform load | Hash mod N — massive reshuffle on scale; Range — hot spots |
| **Write Path** | LSM-Tree (CommitLog + MemTable + SSTable) | Optimized for write throughput; sequential I/O | B-Tree — random I/O on write; slower ingestion |
| **Read Repair** | Async (default 10%) | Low latency impact; eventual consistency | Sync read repair — blocks read; no repair — divergence grows |
| **Hinted Handoff** | 3-hour TTL, persistent | Covers short outages without repair | No hints — data loss on temporary failure; Infinite hints — unbounded storage |
| **Anti-Entropy** | Merkle Trees | Efficient range comparison (O(log N) data transfer) | Full data sync — O(N) bandwidth; no repair — silent corruption |
| **Multi-DC** | NetworkTopologyStrategy + LOCAL_QUORUM | Low-latency local quorum; async cross-DC | Synchronous cross-DC — 100+ ms latency; Single DC — no DR |
| **Coordination** | etcd (Raft) for schema/tokens only | Strong consistency for metadata; small data | Gossip for everything — schema conflicts; ZooKeeper — heavier |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Raft/Paxos for all writes** | Write throughput limited to single leader; cross-region latency unacceptable |
| **MongoDB Replica Sets** | Single primary per shard; failover 10-30s; no tunable consistency per op |
| **DynamoDB (managed)** | Vendor lock-in; limited operational control; no custom conflict resolution |
| **CockroachDB** | Strong consistency (serializable) by default; higher write latency; range-based partitioning |
| **Redis Cluster** | In-memory only; no durability without AOF/RDB; not for TB-scale |
| **Custom Sharding + MySQL** | Operational complexity; no native multi-DC; manual failover |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **No cross-partition transactions** | Cannot atomically update multiple keys | Saga pattern, application-level compensation |
| **No secondary indexes** | Query by non-partition key requires full scan | Denormalize, materialized views, external search (Elasticsearch) |
| **Tombstone overhead** | Delete-heavy workloads cause read amplification | TWCS, avoid deletes, use TTL |
| **Repair operational burden** | Weekly full repair required; impacts performance | Incremental repair, automation, off-peak scheduling |
| **Schema changes not transactional** | Rolling schema updates can cause temporary mismatch | Careful migration process, backward-compatible changes |
| **Clock skew affects LWW** | Concurrent writes may lose updates | Use version vectors + application merge; NTP + clock bound monitoring |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **Lightweight Transactions (LWT) Optimization** | Medium | Reduce Paxos rounds from 4 to 2 for common cases |
| **Change Data Capture (CDC)** | High | Stream mutations to Kafka/Flink for real-time analytics |
| **Tiered Storage** | High | Move cold SSTables to S3; keep hot on NVMe |
| **Serverless Mode (Keyspaces-style)** | High | Pay-per-request, auto-scaling, no node management |
| **Geo-Partitioning** | Medium | Pin partitions to regions for data residency |
| **Vector Search Integration** | High | Native ANN indexes for embeddings |
| **Improved Repair Parallelism** | Medium | Parallel range repair with coordination |

---

## Interview Summary

### Core Architectural Decisions (3-5 Most Important)
1. **Leaderless Replication with Quorum (R+W>N)**: Any node coordinates; tunable consistency per operation; no single leader bottleneck. N=3, W=2, R=2 is the sweet spot for latency/availability/durability.
2. **Version Vectors for Conflict Detection**: Unlike LWW, version vectors detect true concurrency and return siblings to the application for semantic merge (critical for shopping carts, collaborative editing).
3. **Hinted Handoff + Read Repair + Anti-Entropy**: Three-layer repair strategy — hints for short outages (hours), read repair for frequent keys (continuous), Merkle-tree anti-entropy for rare keys (scheduled).
4. **LSM-Tree Write Path with Consistent Hashing + Vnodes**: Sequential writes via commit log + memtable; vnodes ensure uniform load and minimal data movement on scaling.
5. **Multi-DC with LOCAL_QUORUM**: Low-latency quorum within DC; async replication across DCs; survives DC failure without data loss (RPO ~ 0 for acknowledged writes).

### Biggest Technical Challenges
1. **Conflict Resolution Semantics**: Version vectors detect conflicts but don't resolve them. Application must provide merge logic. Wrong merge = data corruption. CRDTs help for counters/sets but not general objects.
2. **Repair at Scale**: Full repair on 100-node, 10 TB cluster takes hours and consumes I/O. Incremental repair + throttling + automation (Step Functions) essential.
3. **Tail Latency Under GC/Compaction**: JVM GC pauses and compaction I/O cause p99 spikes. Mitigations: off-heap memtables, ZGC/Shenandoah, speculative retry, dynamic snitch.
4. **Schema Evolution Safety**: Rolling schema changes can create temporary disagreements. Requires careful backward-compatible migrations and `repair_schema`.
5. **Cross-DC Consistency vs Latency**: LOCAL_QUORUM gives low latency but async replication means cross-DC reads may be stale. Application must tolerate or use QUORUM (high latency).

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Availability** | AP (available during partition) | Linearizability; minority partition rejects QUORUM |
| **Consistency vs Latency** | Tunable per operation | Complexity — app must choose correctly |
| **Write Throughput vs Read Amplification** | LSM-tree (fast writes) | Reads may scan multiple SSTables; Bloom filters + compaction mitigate |
| **Operational Simplicity vs Control** | Self-managed Cassandra | Full control over compaction, repair, JVM; but requires expertise |
| **Conflict Detection vs Metadata Overhead** | Version vectors (per-key) | VV grows with writers; pruning creates false conflicts |

### Potential Follow-up Questions
1. **How would you implement a distributed counter with quorum reads/writes?**
   - Use CRDT (PN-Counter) or single-partition LWT with `counter` type; avoid read-modify-write at QUORUM.

2. **What happens during a network partition between two DCs?**
   - Each DC continues serving LOCAL_QUORUM. Writes in minority DC succeed locally but don't replicate. On heal, async replication + repair reconciles. Last-writer-wins by timestamp may lose updates — use version vectors.

3. **How do you handle a "celebrity" hot partition (e.g., viral tweet)?**
   - Salt partition key (user_id + bucket), cache in Redis, increase RF for that partition, or move to dedicated nodes.

4. **Why not use Raft for all writes?**
   - Raft limits write throughput to single leader. Leaderless allows parallel writes to any replica. Cross-region Raft adds 100+ ms per write.

5. **How does the system guarantee durability with W=2?**
   - Write goes to commit log (fsync) on 2 replicas before ack. Probability of simultaneous disk failure on 2 nodes is negligible (11 nines with RF=3).

6. **What's the difference between read repair and anti-entropy repair?**
   - Read repair: opportunistic, triggered by reads, fixes frequently accessed keys. Anti-entropy: scheduled, Merkle-tree based, fixes all keys including cold ones.

7. **How would you migrate from Cassandra to DynamoDB?**
   - Dual-write with CDC, verify consistency, switch reads, decommission. Schema translation: partition key → partition key, clustering key → sort key, TWCS → TTL.

8. **How do you monitor and alert on quorum health?**
   - Track `UNAVAILABLE` errors, hint queue size, repair progress, replication lag, node count vs RF. Alert on QUORUM unavailability > 1%.

---

*Document Version: 1.0*  
*Generated: 2024-12-05*  
*Template: Generic_format.md v1.0*  
*Sources: grokking-system-design (quorum, replication, consistency-models, dynamo, cassandra, raft, logical-clocks, gossip, consistent-hashing), system-design-explainer (NOTES.md), awesome-system-design (distributed-consistency, cassandra, cloud-design-patterns), system-design-primer (CAP, PACELC, latency numbers)*