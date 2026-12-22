# System Design: Circuit Breaker Library

## 1. Problem Understanding

### Problem Statement
Design a **Circuit Breaker Library** that prevents cascading failures in distributed systems by monitoring calls to downstream dependencies, failing fast when failure rates exceed thresholds, and providing configurable fallback behavior. The library must support both local (in-process) and distributed (cross-instance) modes, with thread-safe state management, metrics collection, and integration with observability stacks.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Library vs Service?** | Library (embedded in each service), not a standalone service. Avoids extra network hop and single point of failure. |
| **Sync vs Async APIs?** | Both. Synchronous `execute()` for request-response; asynchronous `executeAsync()` for non-blocking flows. |
| **Local only or distributed?** | Both modes. Local: in-memory state (zero latency). Distributed: Redis-backed state for fleet-wide coordination. |
| **Language targets?** | Primary: Java/Kotlin (JVM), Go, Python. Design is language-agnostic; provide idiomatic APIs per language. |
| **Configuration source?** | Code, config files, and dynamic config (Parameter Store / etcd / Consul) for runtime updates without redeploy. |
| **Fallback strategies?** | Pluggable: cached response, static default, empty result, exception, or async queue for later retry. |
| **Metrics export?** | Prometheus, CloudWatch, Datadog, OpenTelemetry. Push and pull models supported. |
| **Thread safety?** | Mandatory. Lock-free where possible (atomic counters, CAS), fine-grained locking otherwise. |

### Scope & Assumptions
| In Scope | Out of Scope |
|----------|--------------|
| Core circuit breaker state machine (Closed/Open/Half-Open) | Service mesh integration (Istio/Envoy) — separate concern |
| Sliding window metrics (time-based & count-based) | Automatic threshold tuning / ML-based anomaly detection |
| Configurable failure predicates (exceptions, HTTP codes, latency) | Distributed tracing implementation — integrates with OpenTelemetry |
| Fallback execution with timeout budget | Load balancer health checks — separate layer |
| Bulkhead isolation (thread pool / semaphore per dependency) | Retry logic — separate library (but composable) |
| Dynamic config reload without restart | Chaos engineering injection — test-time only |
| Multi-language API surface | GUI dashboard — observability tools own this |

### Actors / User Roles
| Actor | Interaction |
|-------|-------------|
| **Service Developer** | Adds `@CircuitBreaker` annotation or wraps calls programmatically; configures thresholds, fallbacks |
| **Platform Engineer** | Deploys library via shared dependency; configures distributed mode (Redis cluster); sets global defaults |
| **SRE / On-Call** | Views circuit state dashboards; receives alerts on state transitions; manually forces open/closed for incidents |
| **Downstream Service Owner** | Benefits from load shedding during their outage; sees reduced error traffic |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | **State Machine**: Implement Closed → Open → Half-Open → Closed transitions with configurable thresholds | P0 |
| FR-2 | **Failure Detection**: Count failures (exceptions, timeouts, HTTP 5xx, custom predicates) in a rolling window | P0 |
| FR-3 | **Fast Fail**: In Open state, reject calls in < 1 ms without invoking downstream | P0 |
| FR-4 | **Half-Open Probes**: Allow N probe requests after cooldown; success closes, failure reopens | P0 |
| FR-5 | **Fallback Execution**: Execute user-provided fallback (sync/async) with separate timeout budget | P0 |
| FR-6 | **Bulkhead Isolation**: Per-dependency thread pool or semaphore to prevent thread exhaustion | P0 |
| FR-7 | **Dynamic Configuration**: Update thresholds, timeouts, fallback via config store without restart | P1 |
| FR-8 | **Distributed Mode**: Share state across instances via Redis (atomic Lua scripts) | P1 |
| FR-9 | **Metrics Export**: Emit counters (calls, successes, failures, rejections, fallbacks, state changes) | P1 |
| FR-10 | **State Query API**: `getState()`, `getMetrics()`, `forceOpen()`, `forceClosed()`, `reset()` | P1 |
| FR-11 | **Event Callbacks**: `onStateChange`, `onFailure`, `onFallback`, `onSuccess` for custom logic | P2 |
| FR-12 | **Idempotency Key Support**: Optional key to deduplicate fallback executions | P2 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR-1 | **Latency Overhead** | < 0.5 ms p99 in Closed state (local mode); < 2 ms p99 (distributed mode, Redis RTT) |
| NFR-2 | **Throughput** | 100K+ calls/sec per instance (local); 50K+ calls/sec (distributed) |
| NFR-3 | **Availability** | Library itself never causes downtime; fail-open if Redis unreachable (configurable) |
| NFR-4 | **Consistency** | Distributed mode: eventual consistency (≤ 100 ms staleness); local mode: strong |
| NFR-5 | **Memory** | < 10 MB per 1000 circuit breakers (local); Redis: ~2 KB per breaker key |
| NFR-6 | **Thread Safety** | Zero data races; lock-free hot path; no global locks |
| NFR-7 | **Observability** | 100% of state transitions emitted as metrics + structured logs with correlation IDs |
| NFR-8 | **Config Reload** | < 500 ms propagation from config store to all instances |

### Out of Scope
- Automatic threshold tuning based on historical traffic
- Service mesh sidecar integration (Envoy filters)
- Multi-region circuit breaker coordination (each region independent)
- GUI-based configuration UI
- Chaos engineering fault injection (belongs in test harness)

---

## 3. Capacity Estimation

### Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Services using library** | 500 | Typical mid-size org: 200-1000 microservices |
| **Circuit breakers per service** | 10-50 | One per downstream dependency (DB, cache, external API, internal service) |
| **Total circuit breakers (fleet)** | 10,000 | 500 services × 20 avg |
| **Calls per second per breaker** | 1,000 avg, 10,000 peak | Varies by dependency; payment API lower, cache higher |
| **Fleet-wide call rate** | 10M QPS avg, 100M QPS peak | 10K breakers × 1K QPS |
| **Failure rate (steady state)** | 0.1% - 1% | Well-behaved dependencies |
| **Failure rate (incident)** | 10% - 100% | Triggers circuit open |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| **State read (check before call)** | 99.9% | Hot path: every call reads state |
| **State write (record success/failure)** | 0.1% | Batched/async in local mode; every call in distributed |
| **Config read** | Rare | On startup + periodic poll (30s) |
| **Config write** | Very rare | Admin-initiated |

### Storage Estimation
| Component | Local Mode | Distributed Mode (Redis) |
|-----------|------------|--------------------------|
| **Per-breaker state** | ~200 bytes (atomic longs, state enum) | ~2 KB (Redis hash: state, counters, timestamps, config version) |
| **Metrics window (sliding)** | 10 sec window × 10 buckets = 10 longs ≈ 80 bytes | Same, stored in Redis hash |
| **Total fleet (10K breakers)** | ~2.8 MB | ~20 MB + Redis overhead (~2x) = ~40 MB |
| **Config store** | Negligible (in-memory) | Parameter Store / etcd: ~1 KB per breaker config |

### Bandwidth Estimation
| Path | Local Mode | Distributed Mode |
|------|------------|------------------|
| **In-process** | ~10M ops/sec × 200 bytes = 2 GB/s memory bandwidth | N/A |
| **Redis (distributed)** | N/A | 10M ops/sec × 2 KB = 20 GB/s (requires Redis Cluster, pipelining) |
| **Metrics export** | 10K breakers × 10 metrics × 10/sec = 1M samples/sec → Prometheus | Same |

### Key Observations
1. **Local mode is zero-network-overhead** — suitable for high-throughput, low-latency paths (cache, DB).
2. **Distributed mode adds Redis RTT** — use for critical dependencies where fleet-wide coordination matters (payment gateway, auth service).
3. **Sliding window counters dominate memory** — use fixed-size ring buffer (10 buckets for 10s window = 1s granularity).
4. **Fail-open on Redis failure** — prevents library from becoming a single point of failure.
5. **Bulkhead thread pools** — size = `min(200, 2 × expected_concurrent_calls)` per dependency.

---

## 4. API Design

### Core Library Interface

```java
// Java/Kotlin API (idiomatic for each language)

public interface CircuitBreaker {
    /** Execute a call with circuit breaker protection. */
    <T> T execute(Supplier<T> operation) throws CircuitOpenException, FallbackException;

    /** Execute with fallback supplier. */
    <T> T execute(Supplier<T> operation, Supplier<T> fallback);

    /** Async execution (CompletableFuture / ListenableFuture / Coroutine). */
    <T> CompletableFuture<T> executeAsync(Supplier<CompletableFuture<T>> operation);

    /** Async with fallback. */
    <T> CompletableFuture<T> executeAsync(Supplier<CompletableFuture<T>> operation,
                                           Supplier<CompletableFuture<T>> fallback);

    /** Current circuit state. */
    CircuitState getState();

    /** Snapshot of rolling metrics. */
    CircuitMetrics getMetrics();

    /** Force circuit open (e.g., for maintenance). */
    void forceOpen();

    /** Force circuit closed (recovery). */
    void forceClosed();

    /** Reset all metrics and state. */
    void reset();

    /** Register state change listener. */
    void addStateChangeListener(Consumer<StateTransition> listener);
}

// Configuration builder
public final class CircuitBreakerConfig {
    // Failure threshold
    public CircuitBreakerConfig failureRateThreshold(double percentage); // e.g., 0.5 = 50%
    public CircuitBreakerConfig minimumCalls(int count); // e.g., 20 calls before evaluating

    // Time windows
    public CircuitBreakerConfig slidingWindowSize(Duration duration); // e.g., 10s
    public CircuitBreakerConfig slidingWindowBuckets(int buckets); // e.g., 10 (1s each)

    // Timeouts
    public CircuitBreakerConfig callTimeout(Duration timeout); // downstream call timeout
    public CircuitBreakerConfig fallbackTimeout(Duration timeout); // fallback execution budget

    // Half-open
    public CircuitBreakerConfig cooldownPeriod(Duration duration); // e.g., 30s
    public CircuitBreakerConfig halfOpenProbeCount(int count); // e.g., 3-5 probes

    // Bulkhead
    public CircuitBreakerConfig bulkheadType(BulkheadType type); // THREAD_POOL / SEMAPHORE
    public CircuitBreakerConfig maxConcurrentCalls(int limit); // bulkhead capacity
    public CircuitBreakerConfig maxWaitTime(Duration duration); // queue wait for permit

    // Failure predicates
    public CircuitBreakerConfig recordFailure(Predicate<Throwable> predicate);
    public CircuitBreakerConfig recordFailureOnHttpStatus(IntPredicate statusPredicate);

    // Fallback
    public CircuitBreakerConfig fallback(FallbackStrategy strategy); // CACHE, DEFAULT, EMPTY, EXCEPTION, QUEUE

    // Distributed mode
    public CircuitBreakerConfig distributed(DistributedConfig config); // Redis, key prefix, fail-open

    // Observability
    public CircuitBreakerConfig metricsTags(Map<String, String> tags);
    public CircuitBreakerConfig eventPublisher(MetricsPublisher publisher);

    public CircuitBreaker build(String name);
}
```

### Configuration API (Dynamic)

```yaml
# circuit-breaker-config.yaml (loaded from Parameter Store / etcd / Consul)
circuitBreakers:
  payment-service:
    failureRateThreshold: 0.5
    minimumCalls: 20
    slidingWindowSize: 10s
    slidingWindowBuckets: 10
    callTimeout: 2s
    fallbackTimeout: 500ms
    cooldownPeriod: 30s
    halfOpenProbeCount: 3
    bulkheadType: THREAD_POOL
    maxConcurrentCalls: 100
    maxWaitTime: 100ms
    failurePredicates:
      - type: EXCEPTION
        classes: ["java.io.IOException", "java.util.concurrent.TimeoutException"]
      - type: HTTP_STATUS
        range: "500-599"
    fallback:
      strategy: CACHE
      ttl: 5m
    distributed:
      enabled: true
      redisKeyPrefix: "cb:payment-service"
      failOpen: true
    tags:
      team: "payments"
      criticality: "high"
```

### REST Admin Endpoints (Optional Sidecar)

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/actuator/circuitbreakers` | List all breakers with current state |
| `GET` | `/actuator/circuitbreakers/{name}` | Detailed state + metrics |
| `POST` | `/actuator/circuitbreakers/{name}/force-open` | Force open (maintenance) |
| `POST` | `/actuator/circuitbreakers/{name}/force-closed` | Force closed (recovery) |
| `POST` | `/actuator/circuitbreakers/{name}/reset` | Reset metrics + state |
| `GET` | `/actuator/circuitbreakers/{name}/events` | Recent state transitions (last 100) |

### Error Handling

| Exception | HTTP Code | Retryable | Description |
|-----------|-----------|-----------|-------------|
| `CircuitOpenException` | 503 | Yes (after cooldown) | Circuit is open; fallback executed or thrown |
| `BulkheadRejectedException` | 503 | Yes | Bulkhead queue full / thread pool exhausted |
| `CallTimeoutException` | 504 | Yes | Downstream call exceeded `callTimeout` |
| `FallbackException` | 500 | No | Fallback itself failed |
| `ConfigurationException` | 500 | No | Invalid config (e.g., negative threshold) |

### Idempotency
- Fallback execution can be idempotent if caller provides `idempotencyKey`
- Library stores key + result in Redis (TTL = fallback TTL) for `QUEUE` strategy
- Not applicable for `CACHE`/`DEFAULT`/`EMPTY` strategies

---

## 5. Data Model & Database Design

### Core Entities

```mermaid
erDiagram
    CIRCUIT_BREAKER ||--|| CIRCUIT_STATE : "has"
    CIRCUIT_BREAKER ||--|| METRICS_WINDOW : "tracks"
    CIRCUIT_BREAKER ||--|| BULKHEAD : "isolates via"
    CIRCUIT_BREAKER ||--|| FALLBACK_CONFIG : "uses"
    CIRCUIT_BREAKER ||--|| DISTRIBUTED_CONFIG : "may use"

    CIRCUIT_STATE {
        string name PK
        enum state "CLOSED, OPEN, HALF_OPEN"
        long lastStateChangeMs
        int forcedState "NULL, FORCED_OPEN, FORCED_CLOSED"
        int configVersion
    }

    METRICS_WINDOW {
        string breakerName PK
        long[] successCounts "ring buffer per bucket"
        long[] failureCounts "ring buffer per bucket"
        long[] timeoutCounts
        long[] rejectedCounts
        long[] fallbackCounts
        int currentBucketIndex
        long windowStartMs
    }

    BULKHEAD {
        string breakerName PK
        enum type "THREAD_POOL, SEMAPHORE"
        int maxConcurrency
        int queueCapacity
        long rejectedCount
        long activeCount
    }

    FALLBACK_CONFIG {
        string breakerName PK
        enum strategy "CACHE, DEFAULT, EMPTY, EXCEPTION, QUEUE"
        string defaultValue "JSON serialized"
        string cacheKeyPrefix
        duration cacheTtl
        string queueTopic "for QUEUE strategy"
    }

    DISTRIBUTED_CONFIG {
        string breakerName PK
        boolean enabled
        string redisKeyPrefix
        boolean failOpen
        duration syncInterval "push local to Redis"
    }
```

### Database Selection

| Data | Store | Justification |
|------|-------|---------------|
| **Local circuit state & metrics** | In-memory (heap) | Sub-microsecond access; no network; thread-safe via atomics/CAS |
| **Distributed circuit state** | Redis (Hash + Lua scripts) | Atomic read-modify-write; sub-ms latency; TTL auto-expiry; Cluster for scale |
| **Configuration** | AWS Parameter Store / etcd / Consul | Versioned, watchable, audit trail; dynamic reload without restart |
| **Fallback cache (CACHE strategy)** | Redis / Caffeine (local) | TTL-based eviction; high read throughput |
| **Event log (state transitions)** | Kafka / CloudWatch Logs / Loki | Immutable audit trail; debugging; alerting |
| **Metrics export** | Prometheus / CloudWatch / Datadog | Standard observability stack; pull/push both supported |

### Schema Design (Redis - Distributed Mode)

```redis
# Key: cb:{prefix}:{breakerName}:state
# Type: Hash
HSET cb:payment-service:state \
  state "CLOSED" \
  lastStateChangeMs "1700000000000" \
  forcedState "NULL" \
  configVersion "42" \
  successCount "9950" \
  failureCount "50" \
  timeoutCount "5" \
  rejectedCount "0" \
  fallbackCount "0" \
  currentBucket "3" \
  bucket_0_success "1000" \
  bucket_0_failure "5" \
  ... \
  bucket_9_success "995" \
  bucket_9_failure "0"

# TTL: 24h (auto-cleanup unused breakers)
EXPIRE cb:payment-service:state 86400

# Key: cb:{prefix}:{breakerName}:config
# Type: String (JSON)
SET cb:payment-service:config '{"failureRateThreshold":0.5,"minimumCalls":20,...}'

# Key: cb:{prefix}:{breakerName}:fallback:{idempotencyKey}
# Type: String (for QUEUE strategy deduplication)
SET cb:payment-service:fallback:order-123 '{"result":"cached"}' EX 300
```

### Lua Script: Atomic State Update (Distributed Mode)

```lua
-- KEYS[1] = state hash key
-- ARGV[1] = current timestamp (ms)
-- ARGV[2] = window size (ms)
-- ARGV[3] = bucket count
-- ARGV[4] = failure threshold (0.0-1.0)
-- ARGV[5] = minimum calls
-- ARGV[6] = cooldown period (ms)
-- ARGV[7] = half-open probe count
-- ARGV[8] = event type: "SUCCESS", "FAILURE", "TIMEOUT", "REJECTED", "FALLBACK"
-- ARGV[9] = config version

local state = redis.call('HMGET', KEYS[1], 'state', 'lastStateChangeMs', 'forcedState', 'configVersion', 'currentBucket')
local currentState = state[1]
local lastChange = tonumber(state[2])
local forcedState = state[3]
local configVersion = tonumber(state[4])
local currentBucket = tonumber(state[5])

-- Config version check (reload if changed)
if configVersion ~= tonumber(ARGV[9]) then
    -- Reload config from config key (omitted for brevity)
end

-- Forced state takes precedence
if forcedState == 'FORCED_OPEN' then
    return {'OPEN', 'FORCED'}
end
if forcedState == 'FORCED_CLOSED' then
    return {'CLOSED', 'FORCED'}
end

-- Bucket rotation
local bucketDuration = tonumber(ARGV[2]) / tonumber(ARGV[3])
local newBucket = math.floor((tonumber(ARGV[1]) - tonumber(redis.call('HGET', KEYS[1], 'windowStartMs') or ARGV[1])) / bucketDuration) % tonumber(ARGV[3])

if newBucket ~= currentBucket then
    -- Reset new bucket counters
    redis.call('HSET', KEYS[1], 'bucket_' .. newBucket .. '_success', 0)
    redis.call('HSET', KEYS[1], 'bucket_' .. newBucket .. '_failure', 0)
    redis.call('HSET', KEYS[1], 'bucket_' .. newBucket .. '_timeout', 0)
    redis.call('HSET', KEYS[1], 'currentBucket', newBucket)
end

-- Increment appropriate counter
local eventType = ARGV[8]
local counterSuffix = '_success'
if eventType == 'FAILURE' then counterSuffix = '_failure'
elseif eventType == 'TIMEOUT' then counterSuffix = '_timeout'
elseif eventType == 'REJECTED' then counterSuffix = '_rejected'
elseif eventType == 'FALLBACK' then counterSuffix = '_fallback'
end
redis.call('HINCRBY', KEYS[1], 'bucket_' .. newBucket .. counterSuffix, 1)

-- Calculate rolling window totals
local totalSuccess = 0
local totalFailure = 0
local totalCalls = 0
for i = 0, tonumber(ARGV[3]) - 1 do
    totalSuccess = totalSuccess + tonumber(redis.call('HGET', KEYS[1], 'bucket_' .. i .. '_success') or 0)
    totalFailure = totalFailure + tonumber(redis.call('HGET', KEYS[1], 'bucket_' .. i .. '_failure') or 0)
    totalCalls = totalCalls + tonumber(redis.call('HGET', KEYS[1], 'bucket_' .. i .. '_success') or 0) + tonumber(redis.call('HGET', KEYS[1], 'bucket_' .. i .. '_failure') or 0)
end

-- State machine logic
if currentState == 'CLOSED' then
    if totalCalls >= tonumber(ARGV[5]) and (totalFailure / totalCalls) >= tonumber(ARGV[4]) then
        redis.call('HSET', KEYS[1], 'state', 'OPEN', 'lastStateChangeMs', ARGV[1])
        return {'OPEN', 'THRESHOLD_EXCEEDED'}
    end
    return {'CLOSED', 'OK'}

elseif currentState == 'OPEN' then
    if (tonumber(ARGV[1]) - lastChange) >= tonumber(ARGV[6]) then
        redis.call('HSET', KEYS[1], 'state', 'HALF_OPEN', 'lastStateChangeMs', ARGV[1], 'probeCount', 0)
        return {'HALF_OPEN', 'COOLDOWN_EXPIRED'}
    end
    return {'OPEN', 'COOLDOWN_ACTIVE'}

elseif currentState == 'HALF_OPEN' then
    local probeCount = tonumber(redis.call('HGET', KEYS[1], 'probeCount') or 0)
    if eventType == 'SUCCESS' then
        probeCount = probeCount + 1
        redis.call('HINCRBY', KEYS[1], 'probeCount', 1)
        if probeCount >= tonumber(ARGV[7]) then
            redis.call('HSET', KEYS[1], 'state', 'CLOSED', 'lastStateChangeMs', ARGV[1])
            return {'CLOSED', 'PROBES_SUCCEEDED'}
        end
        return {'HALF_OPEN', 'PROBE_OK'}
    else
        redis.call('HSET', KEYS[1], 'state', 'OPEN', 'lastStateChangeMs', ARGV[1])
        return {'OPEN', 'PROBE_FAILED'}
    end
end

return {'UNKNOWN', 'ERROR'}
```

### Partitioning / Sharding
- **Local mode**: No partitioning needed (in-process)
- **Distributed mode**: Redis Cluster with hash tags `{breakerName}` to co-locate state + config + fallback keys
- **Key pattern**: `cb:{prefix}:{breakerName}:*` → all keys for a breaker in same slot
- **Max breakers per Redis node**: ~100K (2 KB each = 200 MB)

### Data Lifecycle
| Data | Retention | Cleanup |
|------|-----------|---------|
| Circuit state (Redis) | 24h TTL | Auto-expiry; refreshed on each access |
| Config (Parameter Store) | Indefinite | Manual deletion |
| Fallback cache | Per-config TTL (default 5m) | Redis TTL |
| Event log (Kafka) | 7 days | Compaction by breaker name |
| Metrics (Prometheus) | 15d (default) | Prometheus retention policy |

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph Client["Service Instance"]
        App[Application Code]
        CB[Circuit Breaker Library]
        CB --> State[Local State Machine]
        CB --> Metrics[Metrics Collector]
        CB --> Bulkhead[Bulkhead Isolation]
        CB --> Fallback[Fallback Executor]
        CB --> Config[Config Watcher]
    end

    subgraph Distributed["Distributed Mode (Optional)"]
        Redis[(Redis Cluster)]
        ConfigStore[(Config Store<br/>Parameter Store / etcd)]
    end

    subgraph Observability["Observability Stack"]
        Prometheus[Prometheus / CloudWatch]
        Logs[Structured Logs<br/>Loki / CloudWatch Logs]
        Traces[Distributed Traces<br/>X-Ray / Jaeger]
        Alerts[Alerting<br/>AlertManager / CloudWatch Alarms]
    end

    App -->|execute()| CB
    CB -->|success/failure| State
    CB -->|record| Metrics
    CB -->|acquire permit| Bulkhead
    CB -->|on open| Fallback
    Config -.->|watch/poll| CB
    CB -.->|sync state| Redis
    CB -.->|read config| ConfigStore
    Metrics -->|push/pull| Prometheus
    CB -->|structured logs| Logs
    CB -->|spans| Traces
    Prometheus -->|alert rules| Alerts
```

### AWS-Specific Architecture Diagram

```mermaid
graph TB
    subgraph Service["ECS Fargate / EKS / EC2 Auto Scaling Group"]
        App[Application Container]
        CB[Circuit Breaker Library<br/>(Java/Go/Python)]
        CB --> LocalState[In-Memory State<br/>AtomicLongArray]
        CB --> LocalMetrics[Metrics Buffer]
        CB --> Bulkhead[ThreadPoolExecutor / Semaphore]
        CB --> FallbackExec[Fallback Executor]
        CB --> ConfigWatcher[Parameter Store Watcher]
    end

    subgraph AWS_Infra["AWS Infrastructure"]
        Redis[(ElastiCache Redis Cluster<br/>Cluster Mode Enabled)]
        ParamStore[AWS Systems Manager<br/>Parameter Store]
        CloudWatch[CloudWatch Metrics<br/>& Logs]
        XRay[AWS X-Ray]
        EventBridge[EventBridge]
        SNS[SNS Topic<br/>Circuit Breaker Alerts]
        Lambda[Lambda Function<br/>Alert Enrichment]
    end

    subgraph Observability["Observability"]
        Grafana[Grafana / CloudWatch Dashboards]
        AlertManager[AlertManager / CloudWatch Alarms]
    end

    App -->|execute()| CB
    CB -->|read/write state| LocalState
    CB -->|record metrics| LocalMetrics
    CB -->|acquire permit| Bulkhead
    CB -->|execute fallback| FallbackExec
    
    ConfigWatcher -.->|GetParameters / Watch| ParamStore
    CB -.->|Sync state (Lua)| Redis
    CB -.->|Fallback cache| Redis
    
    LocalMetrics -->|EMF / OTLP| CloudWatch
    CB -->|Structured JSON logs| CloudWatch
    CB -->|X-Ray subsegments| XRay
    
    CloudWatch -->|Metric filters| AlertManager
    AlertManager -->|Alarm| EventBridge
    EventBridge -->|Invoke| Lambda
    Lambda -->|Enrich & Notify| SNS
    SNS -->|PagerDuty / Slack / Email| OnCall[On-Call Engineer]
    
    CloudWatch -->|Dashboards| Grafana
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **Circuit Breaker Core** | State machine, failure counting, threshold evaluation | In-process library (zero dependency) |
| **Local State Machine** | Closed/Open/Half-Open transitions; ring buffer metrics | `AtomicLongArray`, `VarHandle`, `StampedLock` |
| **Distributed Sync** | Push local state to Redis; read fleet-wide state | Redis Cluster, Lua scripts (atomic) |
| **Bulkhead** | Isolate thread/connection pool per dependency | `ThreadPoolExecutor` (bounded queue) or `Semaphore` |
| **Fallback Executor** | Run fallback with timeout; cache results | `CompletableFuture` + `orTimeout()` |
| **Config Watcher** | Poll Parameter Store / etcd; hot-reload config | Background scheduler (30s interval) |
| **Metrics Collector** | Aggregate counters; export to Prometheus/CloudWatch | Micrometer / OpenTelemetry / CloudWatch EMF |
| **Event Publisher** | Emit state transitions for alerting/audit | EventBridge / Kafka / CloudWatch Logs |

### Communication Patterns

| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| App → Circuit Breaker | Synchronous in-process | Direct method call |
| Circuit Breaker → Downstream | Synchronous (HTTP/gRPC/DB) | Client library (HttpClient, gRPC, JDBC) |
| Circuit Breaker → Redis (distributed) | Request-response | Redis RESP3 (pipelined) |
| Config Watcher → Parameter Store | Long-poll / periodic poll | HTTPS (AWS SDK) |
| Metrics → CloudWatch | Async push (EMF) | HTTPS (PutMetricData) |
| Traces → X-Ray | Async daemon | UDP (X-Ray daemon) |
| Alerts → EventBridge | Event-driven | EventBridge PutEvents |

### Request / Data Flow (Happy Path: Closed State)

```mermaid
sequenceDiagram
    participant App
    participant CB as Circuit Breaker
    participant BH as Bulkhead
    participant DS as Downstream Service
    participant Redis
    participant Metrics

    App->>CB: execute(operation)
    CB->>CB: check state (CLOSED)
    CB->>BH: acquire permit
    alt permit acquired
        BH-->>CB: permit
        CB->>DS: invoke downstream (with timeout)
        alt success
            DS-->>CB: result
            CB->>CB: record success (local + Redis)
            CB->>Metrics: increment success
            CB-->>App: result
        else failure/timeout
            DS-->>CB: error
            CB->>CB: record failure
            CB->>Metrics: increment failure
            CB->>CB: evaluate threshold
            alt threshold exceeded
                CB->>CB: transition to OPEN
                CB->>Redis: publish state change
                CB->>EventBridge: emit CircuitOpened event
            end
            CB-->>App: exception / fallback
        end
    else permit rejected
        BH-->>CB: RejectedExecutionException
        CB->>CB: record rejected
        CB->>Metrics: increment rejected
        CB-->>App: BulkheadRejectedException
    end
```

### Technology Choices

| Layer | Choice | Rationale |
|-------|--------|-----------|
| **Core Library** | Zero external deps (Java: `java.util.concurrent` only) | Minimal attack surface; no dependency conflicts |
| **Distributed State** | Redis (ElastiCache Cluster Mode) | Sub-ms latency; atomic Lua; horizontal scale; TTL |
| **Config Store** | AWS Parameter Store (or etcd/Consul) | Versioned, encrypted, IAM-controlled, watchable |
| **Metrics** | Micrometer + CloudWatch / Prometheus | Vendor-neutral; multiple exporters |
| **Tracing** | OpenTelemetry + X-Ray | Standard instrumentation; AWS integration |
| **Logging** | Structured JSON (Logback/Log4j2/zap) | Parseable; correlation IDs; CloudWatch Logs Insights |
| **Alerting** | CloudWatch Alarms → EventBridge → SNS | Native AWS; no extra infra |
| **Bulkhead** | `ThreadPoolExecutor` (bounded) or `Semaphore` | JDK built-in; tunable; predictable |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Call Execution with Circuit Breaker

```mermaid
flowchart TD
    Start([Call execute()]) --> CheckState{Current State?}
    
    CheckState -->|CLOSED| AcquirePermit[Acquire Bulkhead Permit]
    CheckState -->|OPEN| CheckCooldown{Cooldown Expired?}
    CheckState -->|HALF_OPEN| AllowProbe{Probe Count < Max?}
    
    AcquirePermit -->|Success| InvokeDownstream[Invoke Downstream<br/>with Timeout]
    AcquirePermit -->|Rejected| RecordRejected[Record Rejected<br/>Throw BulkheadRejectedException]
    
    InvokeDownstream -->|Success| RecordSuccess[Record Success<br/>Return Result]
    InvokeDownstream -->|Failure/Timeout| RecordFailure[Record Failure<br/>Evaluate Threshold]
    
    RecordFailure -->|Threshold Exceeded| TransitionOpen[Transition to OPEN<br/>Emit Event]
    RecordFailure -->|Below Threshold| ReturnError[Return Error / Execute Fallback]
    
    CheckCooldown -->|Yes| TransitionHalfOpen[Transition to HALF_OPEN<br/>Reset Probe Counter]
    CheckCooldown -->|No| ExecuteFallback[Execute Fallback<br/>Return Fallback Result]
    
    AllowProbe -->|Yes| InvokeProbe[Invoke Probe Request]
    AllowProbe -->|No| ExecuteFallback
    
    InvokeProbe -->|Success| IncrementProbe[Increment Probe Count]
    InvokeProbe -->|Failure| TransitionOpen
    
    IncrementProbe -->|Probe Count == Max| TransitionClosed[Transition to CLOSED<br/>Emit Event]
    IncrementProbe -->|Probe Count < Max| ReturnProbeResult[Return Probe Result]
    
    TransitionOpen --> ExecuteFallback
    TransitionHalfOpen --> InvokeProbe
    TransitionClosed --> ReturnResult[Return Result]
    
    RecordSuccess --> ReturnResult
    ReturnError --> ExecuteFallback
    ExecuteFallback -->|Success| ReturnFallback[Return Fallback Result]
    ExecuteFallback -->|Failure| ThrowFallbackException[Throw FallbackException]
```

### Concurrency Handling

| Challenge | Solution |
|-----------|----------|
| **Concurrent state reads/writes** | Lock-free: `AtomicReference<State>` for state; `LongAdder` / `AtomicLongArray` for counters |
| **Ring buffer bucket rotation** | Single writer per bucket (CAS on `currentBucketIndex`); readers tolerate stale bucket for < 1 bucket duration |
| **Distributed state races** | Lua script executes atomically in Redis; no read-modify-write from client |
| **Bulkhead permit contention** | `ThreadPoolExecutor` with bounded queue: `execute()` blocks up to `maxWaitTime`; `Semaphore` with `tryAcquire(timeout)` |
| **Fallback execution** | Separate timeout budget; runs in caller's thread (sync) or dedicated executor (async) |
| **Config reload during operation** | Versioned config; readers see atomic snapshot; writers publish new version via `AtomicReference` |

### Consistency Model

| Mode | Consistency | Staleness Bound |
|------|-------------|-----------------|
| **Local** | Strong (linearizable) | 0 — in-process memory |
| **Distributed (Redis)** | Eventual | ≤ 100 ms (sync interval) |
| **Config** | Eventual | ≤ 30 s (poll interval) or push via watch |

**Rationale**: Circuit breaker state is *best-effort* coordination. Brief inconsistency (some instances open, others closed) is acceptable and actually desirable — it prevents thundering herd on recovery. The cost of strong consistency (distributed consensus) far exceeds the benefit.

### Caching Strategy

| Cache | Purpose | Invalidation |
|-------|---------|--------------|
| **Fallback Cache (CACHE strategy)** | Return stale response while circuit open | TTL-based (configurable, default 5 min); explicit eviction on `forceClosed()` |
| **Config Cache** | Avoid Parameter Store calls on hot path | TTL 30s + watch for invalidation |
| **Local Metrics Buffer** | Batch metrics export | Flush every 10s or 1000 samples |

**No caching of circuit state** — state reads must be current to avoid calling a failing dependency.

### Asynchronous Processing

| Async Path | Mechanism | Ordering |
|------------|-----------|----------|
| **Metrics Export** | Background thread batches + flushes | Not required (counters are commutative) |
| **Redis Sync (distributed)** | Fire-and-forget Lua script (pipelined) | Not required (last-write-wins per bucket) |
| **Event Publishing** | Non-blocking EventBridge `PutEvents` | Per-breaker ordering via partition key |
| **Fallback QUEUE Strategy** | Publish to Kafka/SQS with idempotency key | Per-key ordering (partition by key) |

### Failure Scenarios & Recovery

| Scenario | Detection | Mitigation | Recovery |
|----------|-----------|------------|----------|
| **Downstream latency spike** | Call timeout > `callTimeout` | Circuit opens after threshold; bulkhead isolates threads | Half-open probes test recovery; auto-close on success |
| **Downstream returns 5xx** | Failure predicate matches | Same as above | Same |
| **Redis unavailable (distributed mode)** | Redis client timeout / connection error | **Fail-open**: allow calls, log warning, use local state only | Auto-reconnect; sync state on reconnect |
| **Config store unavailable** | Parameter Store throttling / error | Use cached config; log warning | Retry with exponential backoff |
| **Bulkhead exhaustion** | `RejectedExecutionException` | Record as rejection; fail fast | Traffic drops; downstream recovers; permits free up |
| **Fallback execution fails** | Fallback throws / times out | Record fallback failure; throw `FallbackException` | Circuit stays open; alert on-call |
| **Flapping (rapid open/close)** | State change frequency > threshold | Alert on-call; increase `cooldownPeriod` or `minimumCalls` | Manual tuning; config reload |
| **Clock drift** | NTP offset > 100ms | Use monotonic clock (`System.nanoTime()`) for intervals; wall clock only for timestamps | N/A |

### Bottleneck Analysis

| Bottleneck | Symptom | Solution |
|------------|---------|----------|
| **Redis latency (distributed mode)** | p99 > 5ms on state sync | Pipeline Lua scripts; use local mode for high-QPS deps; read replicas |
| **Bulkhead thread pool saturation** | High `rejected` count; increased latency | Increase `maxConcurrentCalls`; add queue; scale downstream |
| **Metrics cardinality explosion** | Prometheus OOM / high scrape latency | Limit tags (max 10); aggregate low-volume breakers; drop `breakerName` label in high-cardinality mode |
| **Config reload contention** | Stalled threads on `AtomicReference` update | Copy-on-write config object; readers never block |
| **Fallback cache stampede** | Circuit opens → many threads miss cache → hit downstream | Probabilistic early refresh; `stale-while-revalidate`; request coalescing |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Dimension | Strategy |
|-----------|----------|
| **Service Instances** | Library is stateless (local mode) or shares Redis (distributed). Add instances freely. |
| **Circuit Breakers per Instance** | O(1) memory per breaker (~200 bytes). 10K breakers = 2 MB. No practical limit. |
| **Redis Cluster** | Hash tags `{breakerName}` ensure co-location. Add shards as breaker count grows. |
| **Metrics Export** | Each instance exports independently. Prometheus scrapes all; CloudWatch aggregates. |
| **Config Store** | Parameter Store scales to 100K+ parameters. Use hierarchical paths `/app/{service}/{breaker}`. |

### Load Balancing
- **Not applicable** — library is in-process. No load balancer in front of circuit breaker.
- Downstream calls use their own load balancing (ALB, service mesh, client-side LB).

### Fault Tolerance

| Failure Domain | Protection |
|----------------|------------|
| **Single instance crash** | No impact — state is local or in Redis |
| **Redis node failure** | ElastiCache auto-failover (multi-AZ); client retries with exponential backoff |
| **Redis cluster failure** | Fail-open mode: library operates in local-only mode until Redis recovers |
| **Config store failure** | Cached config used; no deployment needed |
| **Downstream dependency failure** | Circuit opens → fast fail → fallback → protects caller threads |
| **Network partition** | Local mode unaffected; distributed mode fails open |

### Availability & Disaster Recovery

| Metric | Target | Mechanism |
|--------|--------|-----------|
| **Library uptime** | 99.99% (in-process) | No external dependencies in local mode |
| **Distributed mode availability** | 99.9% | ElastiCache multi-AZ (99.9% SLA); fail-open degrades gracefully |
| **RTO (Recovery Time Objective)** | < 30s | Redis failover ~30s; library reconnects automatically |
| **RPO (Recovery Point Objective)** | < 1s | Metrics buffered locally; state synced every 100ms |
| **Multi-region** | Active-active per region | Each region has own Redis cluster; no cross-region sync (avoids split-brain) |

### Performance Optimization

| Optimization | Impact |
|--------------|--------|
| **Lock-free hot path** | `AtomicLongArray` for ring buffer; `VarHandle` for state; zero allocation on success path |
| **Ring buffer (not timestamps)** | O(1) memory; O(1) threshold eval; no GC pressure from timestamp objects |
| **Lua script atomicity** | Single RTT for read+write+eval; no race conditions |
| **Pipelined Redis ops** | Batch state sync + config check in one pipeline |
| **Metrics batching** | Accumulate 1000 samples or 10s before export |
| **Fail-fast on open** | < 100 ns to check state + throw; no downstream call |
| **Bulkhead permit caching** | `ThreadLocal` permit cache for high-contention scenarios (optional) |

---

## 9. Security & Data Protection

### Authentication & Authorization
- **Library itself**: No auth — runs in-process with application's permissions
- **Redis (distributed)**: TLS in-transit; AUTH via IAM (ElastiCache) or password
- **Parameter Store**: IAM policies restrict `GetParameters` to service role
- **Admin endpoints**: Protected by Spring Security / OAuth2 / IAM (if exposed)

### Data Encryption
| Data | In Transit | At Rest |
|------|------------|---------|
| Circuit state (Redis) | TLS 1.2+ (ElastiCache in-transit encryption) | AES-256 (ElastiCache at-rest encryption) |
| Config (Parameter Store) | TLS 1.2+ | AES-256 (KMS-managed) |
| Fallback cache | TLS 1.2+ | AES-256 (Redis) |
| Metrics/Logs | TLS 1.2+ | CloudWatch/KMS encryption |

### PII / Sensitive Data
- **Circuit breaker state**: No PII — only counters, timestamps, state enum
- **Fallback cache**: May contain downstream response data. **Mitigation**: 
  - Opt-in only (explicit `CACHE` strategy)
  - TTL ≤ 5 min
  - Encrypt sensitive fields before caching (application responsibility)
  - Redact in logs (structured logging filters)

### Abuse Prevention
- **Config validation**: Reject thresholds outside [0,1], negative timeouts, zero bulkhead size
- **Rate limit admin API**: 10 req/sec per IP (if exposed)
- **Resource limits**: Max 10K breakers per process; max 1M Redis keys per prefix

### Audit Logging
| Event | Logged Fields |
|-------|---------------|
| State transition | `breakerName`, `fromState`, `toState`, `trigger`, `timestamp`, `configVersion`, `instanceId` |
| Config change | `breakerName`, `oldConfig`, `newConfig`, `changedBy`, `timestamp` |
| Force open/closed | `breakerName`, `action`, `requestedBy`, `timestamp` |
| Fallback execution | `breakerName`, `strategy`, `success`, `latencyMs`, `timestamp` |

---

## 10. Observability & Operations

### Metrics (Prometheus / CloudWatch)

| Metric Name | Type | Labels | Description |
|-------------|------|--------|-------------|
| `circuit_breaker_calls_total` | Counter | `breaker`, `state`, `result` (success/failure/timeout/rejected/fallback) | Total calls by outcome |
| `circuit_breaker_state` | Gauge | `breaker`, `state` (0=closed,1=open,2=half-open) | Current state |
| `circuit_breaker_failure_rate` | Gauge | `breaker` | Rolling failure rate (0-1) |
| `circuit_breaker_latency_seconds` | Histogram | `breaker`, `phase` (acquire/execute/fallback/total) | Latency distribution |
| `circuit_breaker_bulkhead_active` | Gauge | `breaker` | Active permits |
| `circuit_breaker_bulkhead_rejected_total` | Counter | `breaker` | Rejected due to bulkhead |
| `circuit_breaker_config_version` | Gauge | `breaker` | Current config version |
| `circuit_breaker_redis_sync_duration_seconds` | Histogram | `breaker`, `result` (success/timeout/error) | Redis sync latency |

### Logging

```json
{
  "timestamp": "2024-01-15T10:30:45.123Z",
  "level": "WARN",
  "logger": "CircuitBreaker",
  "message": "Circuit opened",
  "breakerName": "payment-service",
  "fromState": "CLOSED",
  "toState": "OPEN",
  "trigger": "THRESHOLD_EXCEEDED",
  "failureRate": 0.52,
  "totalCalls": 1000,
  "failureCount": 520,
  "configVersion": 42,
  "instanceId": "i-0a1b2c3d4e5f6g7h8",
  "traceId": "1-5abc1234-abcdef1234567890abcdef12",
  "spanId": "abcdef1234567890"
}
```

### Distributed Tracing (OpenTelemetry / X-Ray)

- **Span**: `circuit-breaker.execute` (parent: incoming request span)
- **Attributes**: `breaker.name`, `breaker.state`, `breaker.result`, `bulkhead.waitTimeMs`
- **Events**: `state.transition` (with `from`, `to`, `trigger`)
- **Propagation**: W3C TraceContext headers passed to downstream

### Alerting Rules

| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `CircuitBreakerOpen` | `circuit_breaker_state{state="1"} == 1` for 1m | Critical | Check downstream health; verify fallback; consider force-closed if false positive |
| `CircuitBreakerFlapping` | `rate(circuit_breaker_state_changes_total[5m]) > 0.1` | Warning | Increase cooldown/minimumCalls; check for intermittent downstream issues |
| `CircuitBreakerHighRejectionRate` | `rate(circuit_breaker_calls_total{result="rejected"}[5m]) > 0.05 * rate(circuit_breaker_calls_total[5m])` | Warning | Bulkhead too small; scale downstream or increase pool |
| `CircuitBreakerRedisSyncFailing` | `rate(circuit_breaker_redis_sync_duration_seconds{result="error"}[5m]) > 0.1` | Warning | Check ElastiCache health; verify network; fail-open active |
| `CircuitBreakerFallbackFailing` | `rate(circuit_breaker_calls_total{result="fallback_failure"}[5m]) > 0` | Critical | Fallback logic broken; fix immediately |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Circuit stuck open** | Downstream recovered but probes failing | 1. Check downstream health directly<br>2. `forceClosed()` via admin API<br>3. Verify half-open probes succeed |
| **False positive opens** | Threshold too sensitive | 1. Increase `minimumCalls` or `failureRateThreshold`<br>2. Increase `cooldownPeriod`<br>3. Reload config |
| **Redis sync lag** | High `redis_sync_duration` | 1. Check ElastiCache CPU/memory<br>2. Reduce sync frequency<br>3. Enable read replicas |
| **Bulkhead exhaustion** | High `rejected` count | 1. Increase `maxConcurrentCalls`<br>2. Scale downstream service<br>3. Add queue capacity |
| **Config not propagating** | Instances on old version | 1. Verify Parameter Store update<br>2. Check IAM permissions<br>3. Restart instances if watcher stuck |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **Library (not service)** | Zero network hop; no SPOF; per-instance isolation; simpler deployment | Sidecar proxy (Envoy filter) — adds latency, complexity, separate failure domain |
| **Three-state machine (Closed/Open/Half-Open)** | Industry standard (Hystrix, Resilience4j, GoBreaker); proven pattern | Two-state (Open/Closed) — no safe recovery probe; leads to flapping |
| **Sliding window (not fixed window)** | Smooths burst edges; accurate failure rate; avoids boundary doubling | Fixed window — simpler but allows 2x burst at boundaries |
| **Ring buffer (not timestamp log)** | O(1) memory, O(1) eval, no GC pressure; 10 buckets = 1s granularity | Sliding window log (exact) — O(N) memory per client; too costly at scale |
| **Lua scripts for Redis atomicity** | Single RTT; no race conditions; Redis guarantees atomic execution | Redis transactions (WATCH/MULTI) — optimistic locking fails under contention |
| **Fail-open on Redis failure** | Library never causes outage; graceful degradation to local mode | Fail-closed — safer for security (login) but causes full outage if Redis down |
| **Bulkhead per dependency** | Isolates thread exhaustion; one bad dep doesn't kill others | Global thread pool — simpler but violates isolation principle |
| **Pluggable fallback strategies** | Different deps need different degradation (cache vs default vs queue) | Single fallback type — too rigid; forces wrong UX for some deps |
| **Dynamic config via Parameter Store** | No redeploy for threshold tuning; audit trail; encryption | Config file + reload — no audit, no encryption, manual rollout |
| **Metrics via Micrometer/OpenTelemetry** | Vendor-neutral; multiple backends; standard instrumentation | Custom metrics — locks into one observability stack |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Netflix Hystrix (deprecated)** | No longer maintained; uses RxJava; thread pool model doesn't fit modern reactive |
| **Envoy Circuit Breaker (L4/L7)** | Operates at proxy level; no application context (business logic fallbacks); separate config |
| **gRPC Retry + Hedging** | Only covers retries; no stateful failure accumulation; no fallback execution |
| **Custom per-service implementation** | Duplicated effort; inconsistent behavior; hard to enforce standards |
| **Centralized Circuit Breaker Service** | Adds network hop; SPOF; latency; complexity; violates "fail fast" principle |
| **Fixed Window Counter** | Boundary doubling allows 2x traffic spikes; inaccurate for low-traffic deps |
| **Sliding Window Log (timestamps)** | Memory scales with traffic; 100 QPS × 10s = 1000 timestamps/breaker; 10K breakers = 10M objects |
| **Consul/etcd for Distributed State** | Higher latency than Redis; not optimized for high-frequency counter updates |
| **In-Memory Only (No Distributed Mode)** | Fleet-wide coordination needed for critical deps (payments, auth); local-only causes split-brain |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Distributed mode adds Redis RTT** | ~1-2 ms overhead per call | Use local mode for high-QPS, low-criticality deps (cache, search) |
| **Eventual consistency in distributed mode** | Brief split-brain (some open, some closed) | Acceptable; prevents thundering herd; tune cooldown |
| **No automatic threshold tuning** | Requires manual tuning per dependency | Provide recommended defaults; alert on flapping; future: ML-based |
| **Fallback cache stampede** | Circuit opens → cache miss storm on recovery | `stale-while-revalidate`; probabilistic early refresh; request coalescing |
| **Config propagation delay (30s)** | Slow reaction to config changes | Critical changes: use `forceOpen()`/`forceClosed()` admin API |
| **No multi-region coordination** | Each region independent | By design — avoids cross-region latency and split-brain |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **Adaptive Thresholds** | Medium | ML-based anomaly detection on historical failure rates; auto-tune per dependency |
| **Multi-Region Active-Active** | High | Cross-region state sync for global services; conflict resolution via CRDTs |
| **WASM Plugin Support** | Medium | Custom failure predicates, fallback logic in WASM (polyglot, sandboxed) |
| **eBPF-Based Kernel Bypass** | High | Ultra-low latency (< 100 ns) for extreme throughput paths |
| **Declarative Policy (OPA/Rego)** | Medium | Centralized policy for thresholds, fallbacks, bulkhead sizes |
| **Chaos Engineering Integration** | Low | Built-in fault injection for testing (latency, errors, circuit force-open) |

---

## Interview Summary

### Core Architectural Decisions (3-5 Most Important)

1. **Library-First, In-Process Design** — Zero network overhead, no SPOF, per-instance isolation. Distributed mode is *optional* optimization for critical dependencies, not the default.

2. **Three-State Machine with Sliding Window** — Closed/Open/Half-Open with ring-buffer metrics (10 buckets over 10s). Provides smooth failure rate calculation, avoids boundary doubling, O(1) memory/eval.

3. **Atomic Distributed State via Redis Lua Scripts** — Single RTT for read+write+threshold-eval; no race conditions; fail-open on Redis failure ensures library never causes outage.

4. **Bulkhead Isolation Per Dependency** — Thread pool or semaphore per downstream prevents one bad dependency from exhausting caller's threads (Little's Law: threads = rate × latency).

5. **Pluggable Fallback Strategies with Timeout Budget** — Cache, default, empty, exception, or async queue. Fallback runs with separate timeout so it can't block caller indefinitely.

### Biggest Technical Challenges

1. **Distributed Consistency vs. Performance** — Solved by accepting eventual consistency (≤100ms staleness) and fail-open semantics. Strong consistency would require consensus (Raft) adding 10-50ms latency — unacceptable for circuit breaker hot path.

2. **Flapping Prevention** — Solved by `minimumCalls` (default 20), `cooldownPeriod` (default 30s), and `halfOpenProbeCount` (default 3). Alerting on state-change rate catches misconfiguration.

3. **Fallback Cache Stampede** — When circuit opens, cached entries expire simultaneously. Solved by `stale-while-revalidate`, probabilistic early refresh (10% of requests refresh at 90% TTL), and request coalescing (single flight per key).

4. **Config Hot-Reload Without Restart** — Solved by Parameter Store polling (30s) + versioned atomic config swap. Admin API provides immediate `forceOpen`/`forceClosed` for emergencies.

### Key Trade-offs

| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs. Latency** | Eventual (distributed) / Strong (local) | Cross-instance state sync is ~100ms stale |
| **Accuracy vs. Memory** | Ring buffer (10 buckets) | 1s granularity; not exact per-request |
| **Safety vs. Availability** | Fail-open on Redis failure | Brief period where fleet state diverges |
| **Generality vs. Simplicity** | Pluggable fallbacks, bulkheads, predicates | More config surface; mitigated by sensible defaults |

### Potential Follow-up Questions

1. **"How would you handle a dependency that's slow but not failing?"** — Latency-based failure predicate (e.g., > p99 latency counts as failure); or separate latency circuit breaker.

2. **"What if the fallback itself calls another dependency?"** — Nested circuit breakers; each has own bulkhead; fallback timeout budget prevents cascade.

3. **"How do you test circuit breaker behavior?"** — Unit tests with fake time (controllable clock); integration tests with Toxiproxy/Chaos Mesh; canary deploy with shadow traffic.

4. **"What about circuit breakers for async/message-based calls?"** — Different pattern: consumer-side backpressure, dead-letter queues, retry with exponential backoff. Circuit breaker applies to *synchronous* request-response.

5. **"How does this integrate with service mesh (Istio/Envoy)?"** — Mesh handles L4/L7 circuit breaking (connection pool, pending requests). Library handles *application-level* semantics (business logic fallbacks, idempotency keys, custom predicates). They're complementary.

6. **"What's the memory cost at 100K breakers?"** — Local: ~20 MB. Redis: ~200 MB. Both manageable. Use hierarchical naming to group related breakers.

7. **"How do you handle clock drift in distributed mode?"** — Use monotonic clock (`System.nanoTime()`) for all intervals (cooldown, window rotation). Wall clock only for timestamps in logs/metrics.

---

*Document Version: 1.0*  
*Generated: 2024-12-05*  
*Template: Generic_format.md v1.0*  
*Sources: grokking-system-design/patterns/circuit-breaker.md, system-design-explainer/docs/NOTES.md, awesome-system-design/patterns/microservices.md, awesome-system-design/playbook/bottlenecks.md*