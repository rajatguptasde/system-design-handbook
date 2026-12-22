# System Design: Local Event Bus

## 1. Problem Understanding

### Problem Statement
Design an in-process event bus that enables decoupled communication between components within a single application process. The event bus supports publish-subscribe semantics, allowing components to emit events and register handlers without direct dependencies on each other. It must support synchronous and asynchronous delivery, ordered processing per event type, dead-letter handling for failed events, and optional replay capability for debugging and recovery.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| Is this for a single process or distributed across processes? | **Single process (in-process)** — the "local" in local event bus means within one application instance. Cross-process communication is out of scope. |
| What languages/runtimes? | Language-agnostic design; reference implementation in Go/Java/C#. Core concepts apply universally. |
| Do events need persistence? | **Optional** — primary mode is in-memory. Optional Redis-backed persistence for replay and durability across restarts. |
| What ordering guarantees? | **Per-event-type ordering** — events of the same type are processed in publish order. Different types may interleave. |
| Sync vs async delivery? | **Both** — synchronous (blocking) for critical paths, asynchronous (non-blocking) for fire-and-forget. Configurable per subscription. |
| Max subscribers per event type? | Unbounded in theory; practical limit ~1000 handlers per event type. |
| Retry policy? | Configurable: exponential backoff, max attempts, then dead-letter. |
| Thread safety? | **Required** — concurrent publish/subscribe from multiple goroutines/threads. |

### Scope & Assumptions
**In Scope:**
- In-memory event dispatch with typed events
- Synchronous and asynchronous handler execution
- Per-event-type ordering guarantees
- Subscription management (subscribe, unsubscribe, list)
- Dead-letter queue for failed events after max retries
- Optional event persistence to Redis for replay/debugging
- Metrics and observability (latency, throughput, error rates)
- Testing utilities (in-memory bus for unit tests, fake time)

**Out of Scope:**
- Cross-process/network event distribution (use Kafka, NATS, EventBridge)
- Event schema registry/evolution (assume shared type definitions)
- Exactly-once delivery (at-least-once with idempotent handlers)
- Multi-tenancy isolation
- Priority queues or weighted dispatch
- Event sourcing / CQRS infrastructure (though bus can feed them)

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Publisher** | Application component that emits events (e.g., `OrderService` publishes `OrderCreated`) |
| **Subscriber/Handler** | Component that registers interest in specific event types and processes them |
| **Bus Operator** | Developer configuring the bus, setting retry policies, monitoring health |
| **Test Writer** | Uses test utilities to verify event flows in unit/integration tests |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | Publish typed events to the bus | P0 |
| FR-2 | Subscribe handlers to event types with sync/async mode | P0 |
| FR-3 | Unsubscribe handlers dynamically | P0 |
| FR-4 | Guarantee per-event-type ordering (FIFO) | P0 |
| FR-5 | Configurable retry with exponential backoff | P1 |
| FR-6 | Dead-letter queue for events exceeding max retries | P1 |
| FR-7 | Optional event persistence to Redis for replay | P2 |
| FR-8 | Replay events from a timestamp or cursor | P2 |
| FR-9 | List active subscriptions for debugging | P2 |
| FR-10 | Graceful shutdown: drain in-flight events | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR-1 | Publish latency (sync, no handlers) | < 100 µs p99 |
| NFR-2 | Publish latency (async, 10 handlers) | < 1 ms p99 |
| NFR-3 | Throughput | 100K events/sec single process |
| NFR-4 | Memory overhead per 1M events in flight | < 50 MB |
| NFR-5 | Handler crash isolation | One handler panic ≠ bus crash |
| NFR-6 | Graceful shutdown drain timeout | Configurable, default 30s |
| NFR-7 | Replay throughput (Redis-backed) | 10K events/sec |

### Out of Scope
- Distributed consensus, leader election
- Cross-process pub/sub
- Schema validation/registry
- Exactly-once semantics
- Event transformation/routing rules (handlers do filtering)

---

## 3. Capacity Estimation

### Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Peak events/sec | 50,000 | Typical microservice: 10K req/s × 5 events/req |
| Average events/sec | 5,000 | 10% of peak |
| Event types | 50–200 | Domain events per bounded context |
| Handlers per type | 1–20 | Fan-out for notifications, analytics, audit |
| Event payload size | 1–10 KB | JSON-serialized domain events |

### Read/Write Ratio
- **Write (Publish)**: 100% of events
- **Read (Handler execution)**: 1× to 20× per event (fan-out)
- **Replay (Read)**: Rare, < 0.1% of traffic

### Storage Estimation (Redis-backed persistence, optional)
| Metric | Calculation | Result |
|--------|-------------|--------|
| Events/day | 5,000 × 86,400 | 432M |
| Avg event size | 5 KB | — |
| Daily storage | 432M × 5 KB | ~2.1 TB/day |
| Retention (7 days) | 2.1 TB × 7 | ~15 TB |
| **Practical** | Sample 1% + dead-letter | ~150 GB |

> **Key Observation**: Full persistence is expensive. Default: **in-memory only**. Redis persistence is opt-in for critical event types only (e.g., payments, audit). Sampling and TTL-based eviction keep Redis bounded.

### Bandwidth Estimation
- In-process: negligible (function calls, channel ops)
- Redis persistence (opt-in): 5,000 events/s × 5 KB = **25 MB/s ingress**

---

## 4. API Design

### Core Interface (Go-style pseudocode)

```go
// Event is the base interface all events implement
type Event interface {
    Type() string           // e.g., "order.created"
    ID() string             // Unique event ID (UUIDv7)
    Timestamp() time.Time   // Event creation time
    Payload() any           // Domain-specific payload
}

// Handler processes events
type Handler func(ctx context.Context, event Event) error

// SubscriptionConfig controls delivery behavior
type SubscriptionConfig struct {
    Async           bool          // true = non-blocking, false = synchronous
    BufferSize      int           // Channel buffer for async (default: 100)
    MaxRetries      int           // Default: 3
    RetryBaseDelay  time.Duration // Default: 100ms
    MaxRetryDelay   time.Duration // Default: 10s
    DeadLetter      bool          // Enable DLQ (default: true)
}

// Bus is the main interface
type Bus interface {
    // Publish emits an event to all subscribers
    // Blocks for sync handlers; returns immediately for async
    Publish(ctx context.Context, event Event) error

    // Subscribe registers a handler for an event type
    // Returns a subscription ID for later unsubscription
    Subscribe(eventType string, handler Handler, config SubscriptionConfig) (string, error)

    // Unsubscribe removes a handler by subscription ID
    Unsubscribe(subscriptionID string) error

    // ListSubscriptions returns active subscriptions for debugging
    ListSubscriptions() []SubscriptionInfo

    // Replay re-publishes events matching criteria (requires persistence)
    Replay(ctx context.Context, opts ReplayOptions) error

    // Shutdown gracefully drains in-flight events
    Shutdown(ctx context.Context) error
}

// ReplayOptions controls event replay
type ReplayOptions struct {
    EventTypes   []string    // Empty = all types
    Since        time.Time   // Replay events after this time
    Cursor       string      // Opaque cursor for pagination
    Limit        int         // Max events to replay
    DryRun       bool        // If true, only logs what would be replayed
}
```

### Request/Response Examples

**Publish (sync)**
```http
POST /internal/events/publish
Content-Type: application/json

{
  "type": "order.created",
  "id": "01H8X7Y2Z3K4M5N6P7Q8R9S0T1",
  "timestamp": "2024-01-15T10:30:00.123Z",
  "payload": {
    "order_id": "ord_123",
    "customer_id": "cust_456",
    "total_cents": 2999
  }
}
```
Response: `202 Accepted` (async) or `200 OK` with handler results (sync)

**Subscribe**
```http
POST /internal/events/subscribe
Content-Type: application/json

{
  "event_type": "order.created",
  "handler_endpoint": "http://localhost:8081/handlers/order-created",
  "config": {
    "async": true,
    "buffer_size": 200,
    "max_retries": 5,
    "retry_base_delay_ms": 200,
    "dead_letter": true
  }
}
```
Response: `201 Created` with `subscription_id: "sub_abc123"`

### Idempotency
- **Publish**: Client generates `Event.ID()` (UUIDv7). Bus deduplicates in-memory for 5 min (LRU cache, 100K entries). Not durable across restarts.
- **Handlers**: Must be idempotent (use event ID for deduplication). Bus provides `event.ID()` for this purpose.

### Error Handling
| Error Code | HTTP Status | Meaning | Retryable |
|------------|-------------|---------|-----------|
| `ERR_NO_HANDLERS` | 200 OK | No subscribers for event type | N/A |
| `ERR_HANDLER_TIMEOUT` | 504 | Sync handler exceeded deadline | Yes |
| `ERR_HANDLER_PANIC` | 500 | Handler crashed (recovered) | Yes (retry) |
| `ERR_BUFFER_FULL` | 429 | Async buffer full, backpressure | Yes |
| `ERR_PERSISTENCE_FAILED` | 503 | Redis write failed (persistence opt-in) | Yes |
| `ERR_REPLAY_NOT_SUPPORTED` | 400 | Persistence not enabled | No |

---

## 5. Data Model & Database Design

### Core Entities

```mermaid
erDiagram
    EVENT ||--o{ SUBSCRIPTION : "delivered to"
    EVENT ||--o{ DELIVERY_ATTEMPT : "has"
    EVENT ||--o| DEAD_LETTER : "may become"
    SUBSCRIPTION ||--o{ DELIVERY_ATTEMPT : "tracks"
    
    EVENT {
        string id PK "UUIDv7"
        string type "event type key"
        timestamp created_at "publish time"
        json payload "domain data"
        string correlation_id "trace parent"
        string causation_id "event that caused this"
    }
    
    SUBSCRIPTION {
        string id PK "UUIDv7"
        string event_type FK
        string handler_id "target identifier"
        bool async "delivery mode"
        int buffer_size "channel capacity"
        int max_retries "retry policy"
        duration base_delay "backoff base"
        bool dead_letter_enabled
        timestamp created_at
    }
    
    DELIVERY_ATTEMPT {
        string id PK
        string event_id FK
        string subscription_id FK
        int attempt_number "1-based"
        timestamp started_at
        timestamp completed_at
        string status "success|retry|dead_letter"
        string error_message
    }
    
    DEAD_LETTER {
        string id PK
        string event_id FK
        string subscription_id FK
        int final_attempt
        string error_message
        timestamp failed_at
        json original_event "full event copy"
    }
```

### Database Selection

| Data | Store | Justification |
|------|-------|---------------|
| **In-flight events, subscriptions, handler state** | **In-memory (Go maps, channels, sync primitives)** | Sub-millisecond latency, no network hop, single-process |
| **Event log (persistence opt-in)** | **Redis Streams** | Append-only, consumer groups, TTL support, range queries, 10M+ ops/sec |
| **Dead-letter queue** | **Redis Streams (separate stream)** | Same benefits, isolated from main log |
| **Metrics/counters** | **In-memory + Prometheus push** | High cardinality, low latency, scraped by Prometheus |

> **Rationale**: In-process bus prioritizes latency and simplicity. Redis is only for *optional* durability/replay. If full durability is required, use a distributed log (Kafka, EventBridge) instead.

### Schema Design (Redis Streams)

**Main Event Stream**: `events:{event_type}` (one stream per event type for ordering)
```
XADD events:order.created * 
  id "01H8X7Y2Z3K4M5N6P7Q8R9S0T1"
  type "order.created"
  timestamp "1705315800123"
  payload "{\"order_id\":\"ord_123\",...}"
  correlation_id "trace-abc"
  causation_id "evt-xyz"
```
- **Max length**: 1M entries per stream (approx 5 GB)
- **TTL**: 7 days (configurable per event type)

**Dead Letter Stream**: `events:dlq`
```
XADD events:dlq *
  event_id "01H8X7Y2Z3K4M5N6P7Q8R9S0T1"
  event_type "order.created"
  subscription_id "sub_abc123"
  attempts "3"
  error "handler timeout after 30s"
  failed_at "1705315830000"
  original_payload "{\"order_id\":\"ord_123\",...}"
```

### Indexing Strategy
- **Redis Streams**: Native range queries by ID (time-ordered). No secondary indexes needed.
- **In-memory**: `map[eventType][]*subscription` for O(1) subscriber lookup.

### Partitioning / Sharding
- **In-process**: No sharding (single process).
- **Redis**: One stream per event type → natural partitioning. For high-volume types (>10K/s), shard by `correlation_id` hash: `events:order.created:{shard}` (16 shards).

### Data Lifecycle
| Data | Retention | Cleanup |
|------|-----------|---------|
| In-memory events | Until all handlers ack | Immediate after last ack |
| Redis event streams | 7 days (configurable) | `XTRIM MAXLEN ~` + TTL |
| Dead letters | 30 days | Manual replay + delete |
| Delivery attempts | In-memory only | GC with event |

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph Client["Application Components"]
        Pub1[Publisher: OrderService]
        Pub2[Publisher: PaymentService]
        Pub3[Publisher: InventoryService]
    end

    subgraph Bus["Local Event Bus (In-Process)"]
        API[Bus API<br/>Publish/Subscribe]
        
        subgraph Dispatch["Dispatch Core"]
            Router[Event Router<br/>type → subscribers]
            SyncDisp[Sync Dispatcher<br/>direct call]
            AsyncDisp[Async Dispatcher<br/>worker pool + channels]
        end
        
        subgraph State["In-Memory State"]
            SubRegistry[Subscription Registry<br/>map[type][]Subscription]
            InFlight[In-Flight Tracker<br/>eventID → DeliveryContext]
            DedupCache[Deduplication Cache<br/>LRU 100K entries]
        end
        
        subgraph Retry["Retry & DLQ"]
            RetryMgr[Retry Manager<br/>exponential backoff]
            DLQ[Dead Letter Queue<br/>in-memory + optional Redis]
        end
    end

    subgraph Handlers["Event Handlers (Sync)"]
        H1[Handler: EmailNotifier]
        H2[Handler: AuditLogger]
    end

    subgraph AsyncHandlers["Async Handlers (Worker Pool)"]
        AH1[Worker: AnalyticsCollector]
        AH2[Handler: WebhookDispatcher]
        AH3[Handler: SearchIndexer]
    end

    subgraph Persistence["Optional Persistence (Redis)"]
        RedisStreams[(Redis Streams<br/>Event Log per Type)]
        RedisDLQ[(Redis Stream<br/>Dead Letters)]
    end

    subgraph Observability["Observability"]
        Metrics[Metrics: latency, throughput, errors]
        Tracing[Distributed Tracing<br/>correlation_id propagation]
        Health[Health Checks]
    end

    Pub1 --> API
    Pub2 --> API
    Pub3 --> API
    
    API --> Router
    Router --> SyncDisp
    Router --> AsyncDisp
    
    SyncDisp --> H1
    SyncDisp --> H2
    
    AsyncDisp --> AH1
    AsyncDisp --> AH2
    AsyncDisp --> AH3
    
    Router --> SubRegistry
    SyncDisp --> InFlight
    AsyncDisp --> InFlight
    API --> DedupCache
    
    SyncDisp --> RetryMgr
    AsyncDisp --> RetryMgr
    RetryMgr --> DLQ
    
    AsyncDisp -.->|opt-in persist| RedisStreams
    DLQ -.->|opt-in persist| RedisDLQ
    
    SyncDisp --> Metrics
    AsyncDisp --> Metrics
    RetryMgr --> Metrics
    API --> Tracing
    InFlight --> Health
```

### Component Responsibilities

| Component | Responsibility |
|-----------|----------------|
| **Bus API** | Public interface: `Publish`, `Subscribe`, `Unsubscribe`, `Replay`, `Shutdown` |
| **Event Router** | Maps event type → subscriber list; fan-out logic |
| **Sync Dispatcher** | Calls handlers directly on publisher's goroutine; blocks until all complete |
| **Async Dispatcher** | Enqueues to per-subscription channel; worker pool drains channels |
| **Subscription Registry** | Thread-safe map of event type → []Subscription; supports dynamic add/remove |
| **In-Flight Tracker** | Tracks pending deliveries for graceful shutdown and observability |
| **Deduplication Cache** | LRU cache of recent event IDs (5 min TTL) for at-least-once dedup |
| **Retry Manager** | Schedules retries with exponential backoff + jitter; moves to DLQ after max |
| **Dead Letter Queue** | Holds failed events for inspection/replay; optional Redis persistence |
| **Redis Persistence** | Opt-in: writes events to Redis Streams for replay/debugging |

### Communication Patterns

| Interaction | Pattern | Details |
|-------------|---------|---------|
| Publish → Sync handlers | **Synchronous, blocking** | Direct function calls on publisher's stack |
| Publish → Async handlers | **Asynchronous, non-blocking** | Channel send → worker pool → handler |
| Retry scheduling | **Async, timer-based** | `time.AfterFunc` with exponential backoff |
| Graceful shutdown | **Barrier + drain** | Stop accepting new, wait for in-flight (configurable timeout) |
| Replay | **Async, batch** | Read from Redis Streams → re-publish internally |

### Request/Data Flow: Publish Event (Sync + Async Handlers)

```mermaid
sequenceDiagram
    participant Pub as Publisher
    participant API as Bus API
    participant Router as Event Router
    participant SyncDisp as Sync Dispatcher
    participant AsyncDisp as Async Dispatcher
    participant Worker as Async Worker
    participant Handler as Handler
    participant Redis as Redis (opt-in)
    participant Metrics as Metrics

    Pub->>API: Publish(event)
    API->>DedupCache: Check event.ID()
    alt Duplicate
        DedupCache-->>API: Seen recently
        API-->>Pub: OK (idempotent)
    else New
        DedupCache->>DedupCache: Add event.ID()
        API->>Router: Route(event.Type)
        Router-->>API: []Subscription
        
        par Sync Handlers
            API->>SyncDisp: Dispatch(event, syncSubs)
            SyncDisp->>Handler: Call handler(event)
            Handler-->>SyncDisp: Result/Error
            SyncDisp->>RetryMgr: On error → schedule retry
            SyncDisp-->>API: All sync done
        and Async Handlers
            API->>AsyncDisp: Enqueue(event, asyncSubs)
            AsyncDisp->>Worker: Channel send
            Worker->>Handler: Call handler(event)
            Handler-->>Worker: Result/Error
            Worker->>RetryMgr: On error → schedule retry
        end
        
        opt Persistence Enabled
            API->>Redis: XADD events:{type} ...
        end
        
        API->>Metrics: Record latency, count
        API-->>Pub: OK
    end
```

### Technology Choices

| Layer | Choice | Rationale |
|-------|--------|-----------|
| **Language** | Go (reference) | Channels, goroutines, stdlib sync primitives ideal for this pattern |
| **In-memory sync** | `sync.RWMutex`, `sync.Map`, channels | Zero dependencies, proven at scale |
| **Worker pool** | Bounded channel + fixed goroutines | Backpressure via channel capacity |
| **Retry timer** | `time.AfterFunc` / heap timer | Efficient for many pending retries |
| **Redis client** | `redis/go-redis/v9` | Streams support, connection pooling, cluster-aware |
| **Metrics** | `prometheus/client_golang` | Standard, low overhead |
| **Tracing** | `go.opentelemetry.io/otel` | W3C tracecontext propagation via `correlation_id` |
| **UUID** | `github.com/google/uuid` (v7) | Time-ordered, sortable, globally unique |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Event Publish with Mixed Sync/Async Handlers

```mermaid
flowchart TD
    A[Publish(event)] --> B{Event ID in<br/>Dedup Cache?}
    B -->|Yes| C[Return OK<br/>(idempotent)]
    B -->|No| D[Add to Dedup Cache]
    D --> E[Lookup Subscriptions<br/>for event.Type]
    E --> F{Any Subscribers?}
    F -->|No| G[Metrics: no_handlers++]
    G --> H[Return OK]
    F -->|Yes| I[Partition: Sync vs Async]
    
    I --> J[Sync Dispatch]
    J --> K[For each sync sub:<br/>Call handler directly]
    K --> L{Handler OK?}
    L -->|Yes| M[Next handler]
    L -->|Error| N[Schedule Retry<br/>with backoff]
    N --> M
    M --> O[All sync done]
    
    I --> P[Async Dispatch]
    P --> Q[For each async sub:<br/>Try send to channel]
    Q --> R{Channel full?}
    R -->|Yes| S[Metrics: buffer_full++<br/>Block or drop per config]
    R -->|No| T[Worker picks up<br/>Calls handler]
    T --> U{Handler OK?}
    U -->|Yes| V[Done]
    U -->|Error| W[Schedule Retry<br/>re-enqueue with delay]
    W --> V
    
    O --> X[Persist to Redis<br/>(if enabled)]
    V --> X
    X --> Y[Metrics: published++]
    Y --> H
```

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent Publish** | `sync.RWMutex` on subscription registry (read-heavy); lock-free dedup cache (`sync.Map`) |
| **Concurrent Subscribe/Unsubscribe** | `sync.RWMutex` write lock; subscribers see consistent snapshot |
| **Handler Panic** | `recover()` in dispatcher wrapper; logs error, triggers retry, continues other handlers |
| **Async Channel Contention** | Per-subscription buffered channel; workers pull independently (no shared queue) |
| **Retry Timer Storm** | Single timer heap (min-heap by next fire time); one goroutine processes due timers |

### Consistency Model

| Guarantee | Scope | Mechanism |
|-----------|-------|-----------|
| **Per-event-type ordering** | Single event type | Single async channel per subscription; workers process sequentially |
| **At-least-once delivery** | All handlers | Retry until success or max retries; handler must be idempotent |
| **No ordering across types** | Different event types | Independent channels, independent workers |
| **Publish visibility** | Sync handlers | Immediate (same goroutine) |
| **Publish visibility** | Async handlers | Eventual (typically < 1ms) |

> **Rationale**: Strong ordering within a type is critical for domain consistency (e.g., `OrderCreated` before `OrderShipped`). Cross-type ordering would require global sequencing (Kafka-style), adding latency and complexity not needed for in-process bus.

### Caching Strategy

| Cache | Purpose | Invalidation |
|-------|---------|--------------|
| **Dedup Cache** | Prevent duplicate processing of same event ID | LRU eviction (100K entries), TTL 5 min |
| **Subscription Registry** | Fast subscriber lookup | Updated on subscribe/unsubscribe (write lock) |
| **Handler Metadata** | Config, retry policy per subscription | Updated on subscribe; read-only during dispatch |

### Asynchronous Processing

**Worker Pool Design:**
```go
type AsyncDispatcher struct {
    workers     int                    // Default: GOMAXPROCS * 2
    subscriptions map[string]*AsyncSubscription
    wg          sync.WaitGroup
    shutdown    chan struct{}
}

type AsyncSubscription struct {
    eventType   string
    handler     Handler
    config      SubscriptionConfig
    channel     chan *DeliveryTask    // Buffered: config.BufferSize
    workers     int                   // Per-subscription workers (default: 1 for ordering)
}
```

- **Per-subscription channel** → preserves ordering for that subscription
- **Per-subscription worker(s)** → `workers=1` guarantees FIFO; `>1` for throughput (unordered)
- **Backpressure**: Channel full → `Publish` blocks (sync) or returns `ERR_BUFFER_FULL` (async config)

**Retry Flow:**
```mermaid
sequenceDiagram
    participant Worker
    participant RetryMgr
    participant TimerHeap
    participant Handler
    
    Worker->>Handler: Process(event)
    Handler-->>Worker: Error
    Worker->>RetryMgr: ScheduleRetry(event, sub, attempt+1)
    RetryMgr->>RetryMgr: delay = base * 2^attempt + jitter
    RetryMgr->>TimerHeap: Push(Task{executeAt: now+delay, ...})
    Note over TimerHeap: Single goroutine pops due tasks
    TimerHeap->>Worker: Re-enqueue to sub channel
    Worker->>Handler: Retry(event)
```

### Failure Scenarios

| Failure | Detection | Recovery |
|---------|-----------|----------|
| **Handler panic** | `recover()` in dispatcher | Log, increment attempt, schedule retry |
| **Handler timeout** | Context deadline exceeded | Cancel context, schedule retry |
| **Async channel full** | Send blocks/times out | Metrics alert; scale workers or increase buffer |
| **Redis persistence down** | Write error | Log, continue in-memory only; alert operator |
| **Process crash** | N/A | In-memory events lost; Redis-persisted events replayable on restart |
| **Graceful shutdown timeout** | In-flight > timeout | Force-complete: log pending, move async to DLQ, return |

### Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **Sync handler latency** | Publish p99 > 10ms | Move slow handlers to async; add timeout |
| **Async channel saturation** | `ERR_BUFFER_FULL` errors | Increase buffer, add workers, apply backpressure to publishers |
| **Retry storm** | CPU spike, timer heap growth | Max retry cap, exponential backoff + jitter, circuit breaker per handler |
| **Dedup cache contention** | High CPU on `sync.Map` | Sharded cache (16 shards), or `ristretto` fast cache |
| **Redis persistence lag** | `XADD` latency > 5ms | Batch writes (pipeline), async persistence, disable for high-volume types |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
- **In-process**: Single process only. Scale by running multiple app instances (each has own bus).
- **Cross-instance**: Not supported. Use Kafka/EventBridge for inter-instance events.
- **Handler scaling**: Increase async workers per subscription; add more app instances.

### Load Balancing
- N/A for in-process. Each instance receives its own events.
- For webhook handlers (external calls): Use client-side load balancing (round-robin, least-connections).

### Fault Tolerance
| Mechanism | Detail |
|-----------|--------|
| **Handler isolation** | Each handler runs in own `recover()` wrapper; one panic ≠ bus crash |
| **Retry with backoff** | Exponential (100ms, 200ms, 400ms...), max 10s, jitter ±10% |
| **Dead letter queue** | After max retries, event moved to DLQ with full context |
| **Graceful shutdown** | `Shutdown(ctx)` stops new publishes, waits for in-flight (default 30s) |
| **Circuit breaker** | Per-handler: 5 errors in 10s → open for 30s, reject fast |

### Availability & Disaster Recovery
| Metric | Target |
|--------|--------|
| **RTO (Recovery Time Objective)** | < 30s (process restart + replay if Redis enabled) |
| **RPO (Recovery Point Objective)** | 0 for in-memory (events lost on crash); < 1s for Redis-persisted |
| **Multi-AZ** | Run app instances in multiple AZs; each has independent bus |
| **Backup** | Redis Streams replicated (Redis Cluster / Sentinel) |

> **Note**: Local event bus is not a durable message store. For durability, use the outbox pattern (write events to DB + publish) or a distributed log.

### Performance Optimization
- **Zero-allocation hot path**: Reuse `DeliveryTask` objects via `sync.Pool`
- **Lock-free reads**: `sync.Map` for dedup cache; `atomic.Pointer` for subscription registry snapshot
- **Batch Redis writes**: Pipeline `XADD` for persistence (100 events/batch)
- **Avoid reflection**: Code-gen or interface-based handlers, not `reflect.Call`
- **Profile-guided**: `pprof` CPU/memory; optimize hot paths (router, dispatcher)

---

## 9. Security & Data Protection

### Authentication / Authorization
- **Internal only**: Bus runs in-process; no network exposure.
- **Handler registration**: Restricted to application startup (no dynamic external registration).

### Data Encryption
- **In-memory**: No encryption (same process trust boundary).
- **Redis persistence**: TLS for Redis connection; payload encryption optional (application-level).

### PII / Sensitive Data
- **Event payloads**: May contain PII (order details, user IDs).
- **Mitigation**: 
  - Handlers receive full payload; bus doesn't inspect.
  - DLQ stores full event → encrypt at rest in Redis (AES-256) or exclude PII fields via handler.
  - TTL on Redis streams limits exposure window.

### Abuse Prevention
- **Max subscriptions per type**: 1000 (configurable)
- **Max buffer size**: 10,000 per subscription
- **Rate limiting**: Not at bus level (in-process); apply at API gateway / publisher level.

### Audit Logging
- **Bus-level**: Structured logs for subscribe/unsubscribe, DLQ entries, shutdown.
- **Handler-level**: Handlers responsible for their own audit logs.

---

## 10. Observability & Operations

### Metrics (Prometheus)

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `eventbus_publish_total` | Counter | `event_type`, `result` (ok, duplicate, no_handlers, error) | Publish count |
| `eventbus_publish_latency_seconds` | Histogram | `event_type`, `mode` (sync, async) | End-to-end publish latency |
| `eventbus_handler_duration_seconds` | Histogram | `event_type`, `handler`, `result` (success, retry, dead_letter) | Handler execution time |
| `eventbus_in_flight` | Gauge | `event_type` | Events currently being processed |
| `eventbus_async_buffer_usage` | Gauge | `event_type`, `subscription_id` | Channel fill ratio (0-1) |
| `eventbus_retry_scheduled_total` | Counter | `event_type`, `attempt` | Retry scheduling |
| `eventbus_dead_letter_total` | Counter | `event_type`, `subscription_id` | Events moved to DLQ |
| `eventbus_redis_persist_latency_seconds` | Histogram | `event_type` | Redis XADD latency |
| `eventbus_replay_total` | Counter | `event_type`, `result` | Replay operations |

### Logging
- **Structured JSON**: `{"level":"info","msg":"published","event_type":"order.created","event_id":"...","handlers":3,"latency_ms":2}`
- **Correlation ID**: Propagate `event.correlation_id` through all handlers (OpenTelemetry traceparent)
- **Key log events**: Publish, handler start/end, retry, dead-letter, subscribe/unsubscribe, shutdown

### Distributed Tracing
- **Trace context**: `correlation_id` = W3C `traceparent`; `causation_id` = parent event ID
- **Span per handler**: `eventbus.handler.{event_type}.{handler_name}`
- **Bus span**: `eventbus.publish.{event_type}` (parent of handler spans)

### Alerting
| Alert | Condition | Severity |
|-------|-----------|----------|
| `EventBusHighLatency` | `p99(publish_latency) > 100ms` for 5m | Warning |
| `EventBusBufferFull` | `async_buffer_usage > 0.9` for 2m | Warning |
| `EventBusDeadLetterSpike` | `rate(dead_letter_total[5m]) > 10/s` | Critical |
| `EventBusHandlerErrors` | `rate(handler_errors[5m]) > 0.1 * rate(handler_total[5m])` | Warning |
| `EventBusRedisPersistFail` | `rate(redis_persist_errors[1m]) > 0` | Critical |

### Operational Recovery
| Incident | Runbook |
|----------|---------|
| **DLQ growth** | 1. Inspect DLQ: `XRANGE events:dlq - + COUNT 100`<br>2. Identify root cause (handler bug, downstream outage)<br>3. Fix handler, replay: `bus.Replay(ReplayOptions{EventTypes: [...], Since: ...})`<br>4. Clear DLQ: `XDEL events:dlq <ids>` |
| **Async buffer full** | 1. Check handler latency (metrics)<br>2. Scale workers or increase buffer<br>3. Apply backpressure to publishers (circuit breaker) |
| **Redis persistence lag** | 1. Check Redis CPU/memory<br>2. Reduce persistence scope (critical types only)<br>3. Increase batch size |
| **Process crash** | 1. Restart app (k8s liveness probe)<br>2. If Redis enabled: auto-replay on startup (configurable)<br>3. Verify in-flight metrics return to baseline |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternative Considered |
|----------|-----------|------------------------|
| **In-memory first, Redis opt-in** | Latency < 100µs; no network hop for 99% of events. Durability via outbox pattern at publisher. | Full Redis/Kafka backend → adds 1-5ms latency, operational complexity |
| **Per-subscription channel + single worker** | Guarantees FIFO ordering per subscription without coordination. | Shared queue + multiple workers → requires partitioning key, loses ordering |
| **Sync + async modes per subscription** | Critical paths (audit, validation) need sync; fire-and-forget (analytics) async. | All async → simpler but adds latency to critical paths |
| **At-least-once + idempotent handlers** | Practical, achievable. Exactly-once requires distributed consensus. | Exactly-once (transactional outbox) → only needed for payments, not all events |
| **Event type = stream partition** | Natural ordering domain; simple mental model. | Single stream + partition key → more flexible but complex routing |
| **No schema registry** | Shared Go types / protobuf in monorepo; versioning via event type suffix (`v2`). | Schema registry (Confluent) → overkill for in-process |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Embedded NATS JetStream** | Adds 2MB binary, separate process, overkill for in-process |
| **Go `eventbus` lib (github.com/asaskevich/EventBus)** | No retry, no DLQ, no persistence, no ordering guarantees |
| **Channel per event type (not per subscription)** | Can't configure different retry/buffer per handler |
| **Global mutex for all dispatch** | Contention bottleneck at high throughput |
| **Reflection-based handler invocation** | 10-50x slower; no compile-time safety |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Single process** | No cross-instance events | Use outbox pattern + Kafka for inter-service |
| **In-memory loss on crash** | Events published but not handled are lost | Redis persistence for critical types; outbox pattern |
| **No priority queue** | All events equal priority | Separate event types for priority (e.g., `payment.critical`) |
| **Handler backpressure limited** | Channel full → block or error | Monitor buffer usage; auto-scale workers |
| **Replay requires Redis** | Can't replay in-memory-only events | Enable persistence for audit-critical types |

### Future Improvements

1. **Priority lanes**: Separate worker pools for high/low priority event types
2. **Handler middleware**: Logging, metrics, tracing, timeout as composable wrappers
3. **Event transformation**: Built-in map/filter before handler (reduce boilerplate)
4. **Clustered mode**: Gossip-based subscription sync across instances (experimental)
5. **WebAssembly handlers**: Sandbox untrusted handler code
6. **SQL-backed persistence**: For environments without Redis (PostgreSQL `LISTEN/NOTIFY`)

---

## Interview Summary

### Core Architectural Decisions
1. **In-memory dispatch with optional Redis persistence** — Optimizes for the common case (sub-ms latency) while allowing durability where needed.
2. **Per-subscription channels with single worker** — Guarantees FIFO ordering per handler without complex partitioning logic.
3. **Sync + async delivery modes** — Critical paths stay synchronous; background work is non-blocking.
4. **At-least-once with idempotent handlers** — Practical guarantee; exactly-once pushed to application layer.
5. **Retry with exponential backoff + DLQ** — Handles transient failures gracefully; failed events visible for debugging.

### Biggest Technical Challenges
1. **Ordering vs. throughput tension** — Single worker per subscription guarantees order but limits throughput. Solved by allowing multiple workers *per subscription* (unordered) or splitting into multiple event types.
2. **Graceful shutdown with in-flight async work** — Must track every in-flight delivery, wait for completion or timeout, then force-complete. Implemented via `InFlightTracker` with context cancellation.
3. **Retry storm prevention** — Exponential backoff + jitter + max retries + per-handler circuit breaker prevents cascade.
4. **Memory management under load** — Object pooling (`sync.Pool`) for delivery tasks, LRU dedup cache, bounded channels prevent OOM.

### Key Trade-offs
| Sacrificed | Gained |
|------------|--------|
| Cross-process durability | Sub-millisecond latency, zero infrastructure |
| Exactly-once semantics | Simplicity, performance, at-least-once is sufficient with idempotency |
| Global event ordering | Per-type ordering (domain-aligned), horizontal scalability |
| Schema enforcement | Flexibility, compile-time safety via shared types |

### Potential Follow-up Questions
1. **How would you add exactly-once for payment events?** → Transactional outbox pattern: write event to DB + publish in same transaction; relay process publishes to bus.
2. **How to handle 1M events/sec?** → Shard by event type across processes; use Kafka for inter-process; local bus per shard.
3. **What if a handler is slow and blocks others?** → Sync: timeout + retry. Async: channel buffer absorbs burst; worker pool scales; circuit breaker opens.
4. **How to test event flows?** → In-memory test bus with fake time; deterministic replay; `Publish` returns futures for sync verification.
5. **How to migrate event schema?** → New event type (`order.created.v2`); dual-publish during transition; handlers subscribe to both.
6. **What if Redis is down during persistence?** → Fail-open: log error, continue in-memory; alert; replay from publisher outbox on recovery.