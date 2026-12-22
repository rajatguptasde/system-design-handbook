# Design a Connection Pool

## 1. Problem Understanding

**Problem Statement:**
Design a connection pool manager that manages a fixed number of database connections and provides a thread-safe API for acquiring and releasing connections. The pool must handle connection lifecycle, timeout management, leak detection, and metrics collection. It should support both fixed-size and dynamically-sized pools with proper validation and health checking.

**Clarifying Questions:**
- What database system is being pooled (PostgreSQL, MySQL, Oracle, etc.)?
- What is the expected QPS and concurrent connection count?
- What are the latency requirements for acquire/release operations?
- Should the pool support prepared statement caching?
- What is the expected connection lifetime / TTL?
- Should the pool integrate with an external proxy like RDS Proxy?

**Scope & Assumptions:**
- Pool manages connections to a single database instance or cluster
- Connections are created on-demand up to the maximum pool size
- Pool operates in-process (within the application process)
- Metrics are exported to an external monitoring system (Prometheus/CloudWatch)
- Health checks are performed asynchronously in background goroutines
- Prepared statement caching is an optional feature

**Actors / User Roles:**
- **Application Code:** Threads/coroutines that acquire and release connections
- **Database:** The backend data store being connected to
- **Monitoring System:** Prometheus, CloudWatch, or similar that collects metrics
- **RDS Proxy (optional):** External proxy that manages database connections

## 2. Requirements

### Functional Requirements (FR)
- **FR1:** Pool must support acquiring a database connection with a configurable timeout
- **FR2:** Pool must support releasing a connection back to the pool
- **FR3:** Pool must support configuring pool size (minimum and maximum)
- **FR4:** Pool must provide statistics: active connections, idle connections, wait time, total acquisitions
- **FR5:** Pool must support health check/ping of connections
- **FR6:** Pool must detect and remove leaked/abandoned connections
- **FR7:** Pool must support prepared statement caching (optional)
- **FR8:** Pool must provide metrics for capacity planning

### Non-Functional Requirements (NFR)
- **NFR1:** Acquire operation latency < 1ms (in-process)
- **NFR2:** Release operation latency < 1ms (in-process)
- **NFR3:** Pool must be thread-safe (concurrent access from multiple goroutines/threads)
- **NFR4:** Metrics collection must not block the critical path
- **NFR5:** Leak detection must run periodically without impacting performance
- **NFR6:** Pool configuration must be dynamically adjustable (optional)

### Out of Scope
- Connection pooling for multiple database types simultaneously
- Distributed connection pooling across multiple application instances
- Transaction management across pooled connections
- SSL/TLS certificate management
- Connection pooling for message queues or Redis (separate concern)

## 3. Capacity Estimation

### Traffic & Connection Estimates
- **Concurrent users:** 10,000 - 100,000
- **Peak QPS:** 5,000 - 50,000
- **Average connections per 1000 QPS:** ~10-20 (depending on query duration)
- **Max concurrent connections needed:** QPS × avg_query_duration

### Pool Sizing Formula
```
max_pool_size = (peak_QPS × avg_connection_hold_time) / 1000
min_pool_size = ceil(max_pool_size × 0.2)  -- 20% minimum for burstiness
```

**Example Calculation:**
- Peak QPS: 20,000
- Avg connection hold time: 50ms (including network round-trip)
- max_pool_size = (20000 × 0.05) / 1000 × 10 = 100 connections
  *(Note: The /1000 converts to seconds; actual formula: max_pool_size ≈ QPS × hold_time_in_seconds)*
  - Corrected: max_pool_size = 20000 × 0.05 = 1000 connections

Wait time distribution:
- **p99 wait time:** < 5ms (with proper sizing)
- **p99.9 wait time:** < 20ms (under load)
- **Timeout:** 5-10 seconds (fail fast after timeout)

### Storage Estimation
- **Pool state storage:** In-process memory only
- **Metrics storage:** 
  - Prometheus: ~1KB per pool instance, scraped every 15s
  - CloudWatch: Custom metrics, minimal storage impact
- **Connection metadata:** ~1KB per connection (state, last used, PID)

### Key Observations
- Pool size should be based on actual concurrent usage, not theoretical max
- Too small pool → high wait times, timeouts, poor throughput
- Too large pool → wasted resources, connection thrashing
- Typical web application: 10-100 connections per database
- High-throughput service: 100-500+ connections

## 4. API Design

### API Endpoints (Interface)

```go
// Acquire a connection from the pool
func (p *Pool) Acquire(ctx context.Context) (*Connection, error)

// Release a connection back to the pool
func (c *Connection) Release() error

// Configure pool parameters
func (p *Pool) Configure(min, max int, maxLifetime time.Duration) error

// Get pool statistics
func (p *Pool) Stats() PoolStats

// Health check all connections
func (p *Pool) HealthCheck() error
```

### Detailed Method Signatures

| Method | Description | Parameters | Returns |
|---|---|---|---|
| `Acquire()` | Get a connection, blocking if pool is exhausted | context with timeout | `*Connection, error` |
| `Release()` | Return connection to pool for reuse | nil | `error` |
| `Configure()` | Set pool size limits and lifecycle params | min, max int; maxLifetime time.Duration | `error` |
| `Stats()` | Read-only pool metrics | nil | `PoolStats` |
| `Ping()` | Test connectivity of a connection | nil | `error` |
| `SetMaxIdle()` | Set maximum idle connections | n int | `error` |
| `SetConnTTL()` | Set connection time-to-live | duration time.Duration | `error` |

### Request/Response Models

**Acquire Request:**
```json
{
  "timeout": "5s",
  "wait": true
}
```

**Acquire Response:**
```json
{
  "connection_id": "conn-12345",
  "acquire_time_ms": 2,
  "connection": { ... }
}
```

**Stats Response:**
```json
{
  "total_acquired": 150230,
  "active_connections": 45,
  "idle_connections": 55,
  "wait_count": 1234,
  "wait_time_ms": 45,
  "leaked_connections": 0,
  "max_pool_size": 100,
  "current_pool_size": 100
}
```

### Error Handling
- `ErrPoolExhausted`: Pool at max capacity and timeout reached
- `ErrConnectionClosed`: Pool is closed, cannot acquire
- `ErrTimeout`: Acquire operation timed out
- `ErrInvalidConfig`: Invalid pool configuration parameters

### Idempotency
- Acquire + Release pattern is idempotent: acquiring the same number of connections twice results in the same state
- Release of a connection not owned by the caller is a no-op or returns error based on configuration

## 5. Data Model & Database Design

### Core Entities

#### Pool Structure
```go
type Pool struct {
    id          string
    minSize     int
    maxSize     int
    currentSize int
    connections chan *Connection
    config      PoolConfig
    metrics     *PoolMetrics
    mu          sync.Mutex
}
```

#### Connection Structure
```go
type Connection struct {
    id          string
    db          *sql.DB // or native driver connection
    lastUsed    time.Time
    state       ConnectionState // IDLE, IN_USE, BROKEN
    creationTime time.Time
    ttl         time.Duration
}
```

#### PoolConfig Structure
```go
type PoolConfig struct {
    MinIdle        int
    MaxIdle        int
    MaxOpen        int
    MaxLifetime    time.Duration
    ConnTTL        time.Duration
    HealthInterval time.Duration
    LeaseTimeout   time.Duration
}
```

#### PoolMetrics Structure
```go
type PoolMetrics struct {
    TotalAcquired     uint64
    ActiveConnections uint64
    IdleConnections   uint64
    WaitCount         uint64
    WaitTimeSum       float64
    LeakedConnections uint64
    TotalCreated      uint64
    TotalClosed       uint64
}
```

### Store Choice: In-Process + External Metrics

**Why In-Process:**
- Zero latency for acquire/release operations
- No network overhead for pool management
- Simple implementation with Go sync primitives
- Suitable for single-process applications

**Why External Metrics (Prometheus/CloudWatch):**
- Long-term trend analysis and alerting
- Multi-instance monitoring (across multiple app servers)
- Integration with dashboards and SLO tracking
- Leak detection historical data

**Data Flow:**
1. Pool maintains in-memory state (metrics, connection set)
2. Background goroutine exports metrics to Prometheus collector every 15s
3. Prometheus scrapes and stores time-series data
4. Alerts triggered based on thresholds (e.g., wait time > 100ms)
5. CloudWatch integration for AWS-hosted applications

### Indexing Strategy
- Connection ID → unique lookup by ID (hash map)
- State machine transitions: IDLE → IN_USE → IDLE
- Last-used timestamp for eviction ordering
- TTL-based expiration time for each connection

### Partitioning / Sharding
- Not applicable for single-pool design
- Multiple pools can be sharded by database or environment
- Connection pool per database instance or service

### Data Lifecycle
- **Creation:** On first acquire or via Configure()
- **Rotation:** Based on MaxLifetime or ConnTTL
- **Closure:** On pool shutdown or leak detection
- **Recycling:** Connections returned to idle pool for reuse

## 6. High-Level Architecture

### Architecture Diagram (Mermaid)

```mermaid
graph TB
    subgraph Application["Application Process"]
        dir(Acquire)
        rel(Release)
        stats[Stats]
        health[Health Check]
        pool[Connection Pool]
    end

    subgraph Database["Database"]
        db[(Database: PostgreSQL/MySQL)]
    end

    subgraph Monitoring["Monitoring"]
        prom[Prometheus]
    end

    Client[Client Application] -->|Acquire| pool
    Client -->|Release| pool
    Client -->|Stats| stats
    Client -->|Health Check| health
    pool -->|Use| db
    pool -->|Metrics| prom
    style Application fill:#f9f9f9,stroke:#333,stroke-width:1px
    style Database fill:#f0f8ff,stroke:#333,stroke-width:1px
    style Monitoring fill:#e8f4fd,stroke:#333,stroke-width:1px
```

### AWS-Specific Diagram (Mermaid)

```mermaid
graph TB
    subgraph Client["Client Application"]
        dir(Acquire)
        rel(Release)
        stats[Stats]
        health[Health Check]
    end

    subgraph AWSPool["Connection Pool (Go/Java)"]
        direction LR
        pool[Connection Pool]
        metrics[Metrics Exporter]
    end

    subgraph AWSDB["AWS Database"]
        direction LR
        rds[Amazon RDS]
        rds_proxy[RDS Proxy]
    end

    subgraph AWSMonitoring["Monitoring"]
        direction LR
        cw[CloudWatch]
        xr[X-Ray]
    end

    dir -->|Acquire| pool
    rel -->|Release| pool
    stats -->|Stats| pool
    health -->|Health Check| pool
    pool -->|Use| rds_proxy
    rds_proxy -->|Connect| rds
    pool -->|Metrics| cw
    pool -->|Traces| xr
    style Client fill:#f0fff4,stroke:#333,stroke-width:1px
    style AWSPool fill:#faf0ff,stroke:#333,stroke-width:1px
    style AWSDB fill:#fff0f0,stroke:#333,stroke-width:1px
    style AWSMonitoring fill:#f0f0ff,stroke:#333,stroke-width:1px
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| **Connection Pool** | Manage connection lifecycle, acquire/release, health checks, leak detection |
| **Database** | Store data, process queries, return results |
| **RDS Proxy** | Manage database connections, reduce open connections, handle failover |
| **Metrics Exporter** | Export pool metrics to monitoring system |
| **Client** | Acquire connections, execute queries, release connections |

### Communication Patterns

- **Synchronous:** Acquire → use → Release (client waits for connection availability)
- **Asynchronous:** Health check and leak detection run in background goroutines
- **One-way:** Metrics export to Prometheus/CloudWatch (non-blocking)

### Technology Choices

- **Language:** Go (native support for goroutines, channels, and sql.DB)
- **Database Drivers:** postgres driver, mysql driver, or generic database/sql interface
- **Metrics:** Prometheus client library for Go
- **Configuration:** Environment variables or config file (YAML/JSON)
- **Health Checking:** SQL `SELECT 1` ping, application-level query validation

## 7. Deep Dives & Critical Workflows

### Core Workflow: Acquire → Use → Release

1. **Acquire Request:**
   - Client calls `Pool.Acquire(ctx, timeout)`
   - Pool checks for available idle connection
   - If idle available: return idle connection, mark IN_USE
   - If no idle and currentSize < maxSize: create new connection
   - If at maxSize and wait=true: block on channel until connection available or timeout
   - If at maxSize and wait=false: return ErrPoolExhausted immediately

2. **Using Connection:**
   - Client executes queries via `db.Exec()`, `db.Query()`, etc.
   - Prepared statements can be cached per connection
   - Client sets session-level parameters (timezone, isolation level)

3. **Release:**
   - Client calls `conn.Release()`
   - Connection marked IDLE
   - Connection returned to idle channel
   - Background health check may validate connection state

4. **Health Check (Background):**
   - Periodic goroutine (every 30s-1m)
   - Ping each connection: `SELECT 1`
   - Mark broken connections for removal
   - Replace broken connections with new ones
   - Update metrics: healthy/connections, broken/connections

5. **Leak Detection (Background):**
   - Track connections not returned within expected TTL
   - If connection held > maxLifetime: force close and create new
   - Log warning: potential application bug
   - Metric: leaked_connections counter

### Concurrency Handling

- **Pool mutex:** Protects pool state during acquire/release
- **Idle channel:** Buffered channel holds idle connections
- **Wait channel:** Unblocked when connection available or timeout
- **Connection state:** Atomic state transitions (IDLE ↔ IN_USE)
- **Double-checked locking:** Check pool state, then check connection state

### Consistency Model

- **Connection state:** Eventually consistent (minor race windows acceptable)
- **Metrics:** Near-real-time (15s scrape interval)
- **Configuration:** Strong consistency (atomic Configure call)
- **Connection lifecycle:** Strong consistency within single pool instance

### Caching Strategy

- **Prepared statement cache:** Per-connection LRU cache (optional)
- **Connection cache:** Idle pool (built into design)
- **No external cache needed:** Pool state is in-process

### Asynchronous Processing

- Health check goroutine: Runs every 30s, non-blocking
- Leak detection goroutine: Runs every 1m, non-blocking
- Metrics export: Every 15s via Prometheus client
- All async operations do not block acquire/release path

### Failure Scenarios

| Failure | Detection | Recovery |
|---|---|---|
| **Connection leak** | Not returned within TTL | Force close, increment leaked counter |
| **Broken connection** | Health check ping fails | Remove from pool, create new connection |
| **Pool exhaustion** | Wait time exceeds timeout | Return error, client retries or degrades |
| **Database failover** | Connection ping fails | RDS Proxy handles reconnection, pool refreshes |
| **Configuration change** | Configure() call | Atomic update of pool parameters |
| **Memory pressure** | High connection count | Reduce max size, GC unused connections |

### Bottleneck Analysis

- **Acquire lock contention:** Mitigate with finer-grained locking or channel-based approach
- **Connection creation latency:** Pre-create minSize connections at startup
- **Metrics export latency:** Background goroutine, non-blocking
- **GC pressure:** Object pool or sync.Pool for connection metadata

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

- **Multiple pool instances:** Each application instance has its own pool
- **Connection pooling at proxy layer:** RDS Proxy or PgBouncer between app and DB
- **Database sharding:** Multiple pools for sharded databases
- **Read/write splitting:** Separate pools for read and write connections

### Load Balancing

- **Connection distribution:** Round-robin across available connections
- **Least-connections routing:** Route to connection with lowest latency
- **Failover:** RDS Proxy automatically routes to healthy instances

### Fault Tolerance

- **Connection timeout:** Fail fast after configurable timeout
- **Automatic reconnection:** RDS Proxy handles reconnect on failover
- **Graceful degradation:** Reduced throughput if pool exhausted
- **Pool shutdown:** Drain existing connections before exit

### Availability & Disaster Recovery

- **RTO (Recovery Time Objective):** < 30 seconds (pool reconfiguration)
- **RPO (Recovery Point Objective):** < 1 second (metrics loss)
- **Multi-region:** Separate pools per region, RDS in multi-AZ mode
- **Backup:** Pool configuration exported for disaster recovery

### Performance Optimization

- **Connection reuse:** Minimize create/destroy cycles
- **Prepared statement caching:** Reduce parse overhead per query
- **Connection pooling at proxy:** PgBouncer/RDS Proxy reduces direct DB connections
- **Network optimization:** Keep connections in same region/availability zone as DB

### Metrics for Scalability

| Metric | Target | Alert Threshold |
|---|---|---|
| `pool_wait_time_seconds` | < 0.01 (p99) | > 0.1 |
| `pool_active_connections` | < max_pool_size | >= max_pool_size × 0.9 |
| `pool_idle_connections` | > min_idle | 0 (all in use) |
| `pool_leaked_connections` | 0 | > 0 |
| `pool_total_created` | monotonic | sudden spike |
| `pool_acquire_count` | monotonic | N/A |

## 9. Security & Data Protection

### Authentication (Optional)
- Database credentials stored in secret manager (AWS Secrets Manager, HashiCorp Vault)
- Rotated periodically (every 24h or on leak detection)
- Not hardcoded in application code

### Authorization
- Connection pool is internal to application
- No external authorization required
- Access controlled by process boundaries

### Data Encryption
- **In transit:** TLS/SSL for all database connections
- **At rest:** Database encryption handled by RDS/Aurora
- **No PII in metrics:** Sanitize connection metadata before export

### PII / Sensitive Data
- Connection metadata (host, port, database name) may contain connection strings
- Mask or redact sensitive parts before metrics export
- Use environment-specific connection names (no production data in metrics)

### Abuse Prevention
- Pool exhaustion is a DoS vector: limit acquire rate per client
- Timeout prevents indefinite blocking
- Rate limiting at application gateway level
- Metrics alerting for abnormal patterns

### Audit Logging
- Log connection acquire/release with timestamps (anonymized)
- Log configuration changes
- Log leak detection events
- Do not log connection contents or query results

## 10. Observability & Operations

### Metrics (Prometheus Format)

```prometheus
# HELP pool_acquire_count Total number of connection acquisitions
# TYPE pool_acquire_count counter
pool_acquire_count 150230

# HELP pool_wait_time_seconds Current wait time for acquiring a connection
# TYPE pool_wait_time_seconds gauge
pool_wait_time_seconds 0.004

# HELP pool_active_connections Number of currently active connections
# TYPE pool_active_connections gauge
pool_active_connections 45

# HELP pool_idle_connections Number of idle connections in the pool
# TYPE pool_idle_connections gauge
pool_idle_connections 55

# HELP pool_leaked_connections Total number of leaked connections detected
# TYPE pool_leaked_connections counter
pool_leaked_connections 0

# HELP pool_total_created Total number of connections created
# TYPE pool_total_created counter
pool_total_created 1200

# HELP pool_total_closed Total number of connections closed
# TYPE pool_total_closed counter
pool_total_closed 1150
```

### Logging

- **Structured logging:** JSON format with correlation IDs
- **Key log events:**
  - `pool_acquire_start` - begin acquiring connection
  - `pool_acquire_success` - connection acquired
  - `pool_acquire_timeout` - failed to acquire within timeout
  - `pool_release_success` - connection released
  - `pool_health_check` - health check result
  - `pool_leak_detected` - leaked connection found

### Distributed Tracing (Optional)

- OpenTelemetry integration for end-to-end request tracing
- Trace spans: `db.acquire`, `db.query`, `db.release`
- Identify latency bottlenecks in connection acquisition
- Correlate with database query performance

### Alerting

| Alert | Condition | Severity |
|---|---|---|
| `PoolWaitTimeHigh` | p99 wait time > 100ms | warning |
| `PoolExhausted` | active >= max_pool_size × 0.95 | warning |
| `PoolLeakDetected` | leaked_connections > 0 | critical |
| `PoolHealthCheckFail` | health check failure rate > 5% | warning |
| `PoolConfigChange` | configuration changed unexpectedly | info |

### Operational Recovery

- **Diagnose high wait time:** Check pool size vs actual usage, increase max connections
- **Diagnose connection leaks:** Find code that doesn't call Release() in finally block
- **Diagnose broken connections:** Check database logs, increase health check frequency
- **Recover:** Restart application with updated pool configuration
- **Runbook:** Steps for connection pool troubleshooting

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale |
|---|---|
| **Fixed pool size vs dynamic** | Fixed size is simpler, predictable; dynamic adds complexity but adapts to load |
| **In-process metrics vs external** | In-process: zero latency; External: multi-instance monitoring, long-term trends |
| **Block acquire vs non-blocking** | Blocking: simple, fair; Non-blocking: fail-fast, client handles retry |
| **Prepared statement caching** | Yes: reduces parse overhead; No: simpler, less memory |
| **RDS Proxy integration** | Yes: reduces open connections, handles failover; No: direct connection management |

### Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **PgBouncer as sidecar** | Additional infrastructure, network hop; only needed for very high connection counts |
| **Connection pooling in database driver** | Less control, harder to customize metrics, leak detection |
| **External connection pool (e.g., HikariCP)** | Language-specific Go implementation preferred for performance and idioms |
| **No pooling (create close per request)** | Terrible performance: connection overhead, no reuse, high DB load |

### Bottlenecks & Limitations

- **Single pool instance:** One pool per database limit; multiple instances needed for sharding
- **Maximum connections:** Limited by database max_connections setting
- **Timeout latency:** Blocking acquire adds latency under extreme load
- **Memory usage:** Each connection consumes memory (cursor state, transaction state)

### Future Improvements

- **Dynamic sizing:** Auto-adjust pool size based on workload patterns
- **Connection multiplexing:** Share single DB connection across multiple app connections
- **Query prioritization:** Critical queries get connection first
- **Integration with service mesh:** Automatic connection pooling and metrics
- **AI-powered sizing:** Machine learning model to predict optimal pool size

## Optional Specialized Deep Dives

- **Connection Pooling at Scale:** Managing 10,000+ connections per instance
- **RDS Proxy Deep Dive:** How RDS Proxy reduces connection count and improves failover
- **Prepared Statement Caching:** Detailed implementation and memory considerations
- **Connection Leak Detection Algorithms:** Advanced detection beyond TTL-based approach
- **Connection Pool in Serverless:** Adapting pool pattern for Lambda/containerized environments

---

## Interview Summary

### Core Architectural Decisions

1. **In-process pool with external metrics:** Balances performance with observability needs
2. **Fixed pool size with health checking:** Simple, predictable, with leak detection as safety net
3. **RDS Proxy integration:** Critical for AWS deployments to reduce effective connection count
4. **Prepared statement caching:** Significant performance improvement for repetitive queries

### Biggest Technical Challenges

- **Leak detection:** Distinguishing between legitimate long-running connections and actual leaks
- **Timeout tuning:** Balancing fail-fast behavior vs. handling temporary DB slowdowns
- **Concurrency correctness:** Ensuring no race conditions in acquire/release path under high load
- **Metrics overhead:** Ensuring metric collection doesn't impact the critical path

### Key Trade-offs

- **Pool size vs. throughput:** Larger pool = higher throughput but more DB connections
- **Simplicity vs. features:** Full-featured pool vs. minimal implementation
- **Block vs. fail-fast:** Client experience vs. resource utilization
- **Observability overhead:** Metrics collection cost vs. diagnostic value

### Potential Follow-up Questions

1. How does the pool handle database failover with/without RDS Proxy?
2. What metrics would you monitor to detect connection leaks in production?
3. How would you size the pool for a workload with highly variable query durations?
4. What's the impact of prepared statement caching on memory usage?
5. How do you test the pool's behavior under contention and leak scenarios?

---