# Design a Parking Lot with Reservations

## 1. Problem Understanding

**Problem Statement:**
Design a parking lot system that manages vehicle entry, exit, spot allocation, reservations, and payment processing. The system should support both walk-in parking and pre-booked reservations, with real-time spot availability and efficient payment handling.

**Clarifying Questions:**
- How many levels/spots in the parking lot?
- What types of vehicles (motorcycle, car, bus, truck) and corresponding spot sizes?
- Is the parking lot indoor/outdoor? Multi-location?
- What is the expected duration of stay (hourly, daily, long-term)?
- How are reservations made and validated?
- What payment methods are supported?
- Are there access control requirements (tickets, access cards, mobile app)?
- What is the geographic scope (single site, multi-region)?

**Scope & Assumptions:**
- Single parking lot facility with multiple levels
- Vehicle types: Motorcycle, Car, Bus, Truck with corresponding spot size requirements
- Entry/exit via automated gates with ticket/barrier integration
- Reservations support advance booking with time-bound TTL
- Payment processed upon exit or pre-paid for reservations
- System tracks vehicle history, payments, and occupancy

**Actors / User Roles:**
- **Driver:** Parks vehicle, exits, makes reservations, makes payments
- **Parking Attendant:** Monitors operations, manages exceptions, handles disputes
- **System Administrator:** Configures lot settings, manages levels/spots, monitors health

## 2. Requirements

### Functional Requirements (FR)
- **FR1:** Vehicle entry and exit through automated gates
- **FR2:** Real-time spot availability lookup (find spot by size/location)
- **FR3:** Spot allocation and release (park/unpark)
- **FR4:** Reservation system with time-bound holds
- **FR5:** Payment processing upon exit/pre-payment for reservations
- **FR6:** Vehicle type-to-spot size mapping
- **FR7:** Ticket generation for entry/exit tracking
- **FR8:** History and search of past parking sessions

### Non-Functional Requirements (NFR)
- **Availability:** 99.9% uptime; system must remain operational during peak hours
- **Latency:** Spot lookup < 100ms; entry/exit processing < 500ms
- **Scalability:** Support 1,000+ concurrent vehicles; 10,000+ daily sessions
- **Consistency:** Read-your-writes for spot availability; eventual consistency acceptable for history
- **Durability:** Parking sessions and payments must not be lost
- **Reliability:** Graceful degradation if payment gateway unavailable

### Out of Scope
- Multi-region/replicated parking lots
- Integration with external smart city infrastructure
- Mobile app UI/UX design
- Loyalty/premium membership programs
- Enforcement (towing, violations)
- Real-time occupancy display on external boards

## 3. Capacity Estimation

### User / Traffic Estimation
- **Daily entries:** 500 vehicles/day (peak: 800 during holidays)
- **Concurrent vehicles:** 500 at any given time
- **Peak RPS:** 20 entries + 15 exits per minute (~0.5 QPS sustained, 5 QPS peak)
- **Peak concurrent:** ~500 vehicles occupying spots

### Read / Write Ratio
- **Reads:** Spot availability checks (60%), status lookups (30%), history searches (10%)
- **Writes:** Entry events (25%), exit events (25%), spot releases (20%), reservations (20%), payment records (20%), metadata updates (10%)

### Storage Estimation
- **Per parking session:** ~1 KB (vehicle info, spot, timestamps, payment)
- **Daily data:** 500 sessions × 1 KB = 500 KB/day
- **Monthly data:** ~15 MB/month
- **Annual data:** ~180 MB/year (10 years: ~1.8 GB)
- **With history retention (5 years):** ~900 MB

### Bandwidth Estimation
- **Ingress:** API traffic < 1 MB/day
- **Egress:** Response payloads < 5 MB/day
- **Negligible** — mostly JSON payloads < 1 KB

### Key Observations
- Storage and bandwidth are **not** bottlenecks
- Primary challenge: **real-time concurrency** for spot allocation
- Critical path: entry → spot assignment → ticket generation → barrier control
- Reservation TTL must be carefully chosen to balance hold time vs. spot waste

## 4. API Design

### REST Endpoints

| Endpoint | Method | Description | Auth |
|---|---|---|---|
| `/api/v1/enter` | POST | Vehicle enters parking lot; assign spot, generate ticket | API Key |
| `/api/v1/exit` | POST | Vehicle exits; calculate fare, process payment | API Key |
| `/api/v1/reserve` | POST | Reserve a spot for a future time slot | API Key |
| `/api/v1/pay` | POST | Process payment for a ticket/timestamp | API Key |
| `/api/v1/status` | GET | Check spot availability and vehicle status | API Key |
| `/api/v1/find-spot` | GET | Find available spot by vehicle size/location preference | API Key |

### Request/Response Examples

**Enter:**
```json
// Request
{
  "license_plate": "ABC-123",
  "vehicle_type": "car",
  "entry_time": "2026-12-06T09:22:27Z"
}

// Response
{
  "ticket_id": "T-20261206-001",
  "spot_id": "L2-SPOT-15",
  "level": 2,
  "row": "B",
  "spot_number": 15,
  "hourly_rate": 5.00,
  "entry_time": "2026-12-06T09:22:27Z"
}
```

**Reserve:**
```json
// Request
{
  "license_plate": "ABC-123",
  "vehicle_type": "car",
  "reservation_start": "2026-12-06T10:00:00Z",
  "reservation_end": "2026-12-06T18:00:00Z"
}

// Response
{
  "reservation_id": "R-20261206-001",
  "spot_id": "L3-SPOT-42",
  "confirmed": true,
  "hourly_rate": 5.00,
  "cancellation_deadline": "2026-12-06T09:55:00Z"
}
```

**Find Spot:**
```json
// Request
{
  "vehicle_type": "car",
  "preferred_level": null
}

// Response
{
  "spot_id": "L1-SPOT-08",
  "level": 1,
  "row": "A",
  "spot_number": 8,
  "is_available": true
}
```

**Status:**
```json
// Request
{
  "ticket_id": "T-20261206-001"
}

// Response
{
  "ticket_id": "T-20261206-001",
  "status": "active",
  "entry_time": "2026-12-06T09:22:27Z",
  "exit_time": null,
  "spot_id": "L2-SPOT-15",
  "amount_due": 12.50,
  "payment_status": "pending"
}
```

### Authentication/Authorization
- API Key based authentication for external clients
- Role-based access: drivers can only access their own tickets/reservations
- Attendant/administrator endpoints for system management

### Idempotency
- `enter` and `reserve` must be idempotent — duplicate calls with same license plate should not double-book spots
- Use idempotency key in request header for `pay` endpoint

### Error Handling
- `400`: Invalid vehicle type, spot unavailable, reservation conflict
- `404`: Ticket/reservation not found
- `409`: Concurrent modification (spot already taken)
- `500`: Payment gateway timeout, system internal error
- Retryable errors: `408` (timeout), `503` (service unavailable)

## 5. Data Model & Database Design

### Core Entities & Relationships

```
Vehicle (license_plate PK, vehicle_type, entry_time, status)
Spot (spot_id PK, level_id FK, row, spot_number, size, is_occupied)
Ticket (ticket_id PK, vehicle_id FK, spot_id FK, entry_time, exit_time, amount, payment_status)
Reservation (reservation_id PK, vehicle_id FK, spot_id FK, start_time, end_time, status, cancelled_at)
Payment (payment_id PK, ticket_id FK, amount, payment_method, status, transaction_id, paid_at)
Level (level_id PK, floor_number, total_spots, motorcycle_spots, car_spots, large_spots)
```

### Database Selection

| Store | Purpose | Justification |
|---|---|---|
| **PostgreSQL** | Primary data store | ACID transactions for ticket/payment consistency; rich querying for reports; foreign key integrity |
| **Redis** | Real-time cache | Spot availability checks (cache-aside pattern); reservation TTL with EX; lock with NX + EX; hot key access patterns |
| **DynamoDB** | Reservation store | On-demand scaling for reservation lookups; TTL attribute for automatic expiry; fast PK-based access |
| **Kafka** | Event streaming | Entry/exit events; reservation confirmations; payment completion notifications; decoupling services |

### Schema Design (PostgreSQL)

```sql
-- Levels table
CREATE TABLE levels (
    level_id SERIAL PRIMARY KEY,
    floor_number INTEGER NOT NULL,
    total_spots INTEGER NOT NULL,
    motorcycle_spots INTEGER DEFAULT 0,
    car_spots INTEGER DEFAULT 0,
    large_spots INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Spots table
CREATE TABLE spots (
    spot_id VARCHAR(50) PRIMARY KEY,
    level_id INTEGER REFERENCES levels(level_id),
    row CHAR(1) NOT NULL,
    spot_number INTEGER NOT NULL,
    size VARCHAR(20) NOT NULL, -- motorcycle, compact, large
    is_occupied BOOLEAN DEFAULT FALSE,
    vehicle_id VARCHAR(50),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Vehicles table
CREATE TABLE vehicles (
    license_plate VARCHAR(20) PRIMARY KEY,
    vehicle_type VARCHAR(20) NOT NULL,
    entry_time TIMESTAMP,
    status VARCHAR(20) DEFAULT 'parked', -- parked, exited
    created_at TIMESTAMP DEFAULT NOW()
);

-- Tickets table
CREATE TABLE tickets (
    ticket_id VARCHAR(50) PRIMARY KEY,
    license_plate VARCHAR(20) REFERENCES vehicles(license_plate),
    spot_id VARCHAR(50) REFERENCES spots(spot_id),
    entry_time TIMESTAMP NOT NULL,
    exit_time TIMESTAMP,
    amount_due NUMERIC(10, 2),
    payment_status VARCHAR(20) DEFAULT 'pending', -- pending, paid, refunded
    created_at TIMESTAMP DEFAULT NOW()
);

-- Reservations table
CREATE TABLE reservations (
    reservation_id VARCHAR(50) PRIMARY KEY,
    license_plate VARCHAR(20) REFERENCES vehicles(license_plate),
    spot_id VARCHAR(50) REFERENCES spots(spot_id),
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP NOT NULL,
    status VARCHAR(20) DEFAULT 'active', -- active, cancelled, completed, expired
    cancelled_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Payments table
CREATE TABLE payments (
    payment_id VARCHAR(50) PRIMARY KEY,
    ticket_id VARCHAR(50) REFERENCES tickets(ticket_id),
    amount NUMERIC(10, 2) NOT NULL,
    payment_method VARCHAR(20), -- credit_card, debit_card, mobile_wallet, cash
    status VARCHAR(20) DEFAULT 'pending', -- pending, succeeded, failed, refunded
    transaction_id VARCHAR(100),
    paid_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW()
);
```

### Indexing Strategy
- **Primary keys:** All tables have natural or surrogate PK
- **Foreign keys:** `license_plate` → vehicles, `spot_id` → spots, `ticket_id` → payments
- **Secondary indexes:**
  - `spots(level_id, is_occupied)` — fast availability lookup
  - `tickets(license_plate, status)` — find active tickets by vehicle
  - `reservations(start_time, end_time, status)` — overlap query support
  - `payments(ticket_id, status)` — payment lookup by ticket
  - `vehicles(license_plate)` — primary access path

### Partitioning / Sharding
- For single-lot deployment: **no sharding needed** — PostgreSQL can handle 500 concurrent vehicles, 10K daily sessions
- For multi-lot deployment: shard by `level_id` or `geographic_region`; use Citus or Vitess for horizontal scaling
- DynamoDB reservations: partition key = `reservation_id` hash; sort key = `start_time`

### Data Lifecycle
- **Tickets:** Keep for 7 years (tax/audit retention); archive after 1 year to cold storage
- **Reservations:** Auto-expire via TTL; keep completed reservations for 30 days
- **Payments:** Keep for 7 years for reconciliation; PCI DSS compliance for card data
- **Spots:** Permanent metadata; only `is_occupied` and `vehicle_id` change
- **Levels:** Static configuration; rarely changes

## 6. High-Level Architecture

### Architecture Diagram (Mermaid)

```mermaid
graph TB
    direction TB
    Client[Client / Mobile App] -->|HTTPS| API_GW[API Gateway]
    API_GW -->|Route| App_Svc[Application Service]
    App_Svc -->|Cache| Redis[(Redis Cache)]
    App_Svc -->|DB| PostgreSQL[(PostgreSQL)]
    App_Svc -->|Reservation| DynamoDB[(DynamoDB)]
    App_Svc -->|Event| Kafka[(Kafka Cluster)]
    Kafka -->|Publish| Entry_Events[Entry Event Topic]
    Kafka -->|Publish| Exit_Events[Exit Event Topic]
    Kafka -->|Publish| Payment_Events[Payment Completed Topic]
    Redis -->|Read-through| PostgreSQL
    Kafka -->|Consume| Payment_Service[Payment Service]
    Kafka -->|Consume| Notification_Service[Notification Service]
    App_Svc -->|Alerts| CloudWatch[Amazon CloudWatch]
    style Client fill:#f9f9f9,stroke:#333,stroke-width:2px
    style API_GW fill:#e8f4fc,stroke:#333,stroke-width:2px
    style App_Svc fill:#d4e6f1,stroke:#333,stroke-width:2px
    style Redis fill:#e8f5e9,stroke:#333,stroke-width:2px
    style PostgreSQL fill:#e8f5e9,stroke:#333,stroke-width:2px
    style DynamoDB fill:#e8f5e9,stroke:#333,stroke-width:2px
    style Kafka fill:#e8f5e9,stroke:#333,stroke-width:2px
    style CloudWatch fill:#fffbea,stroke:#333,stroke-width:2px
```

```mermaid
graph TB
    direction TB
    Client[Client] --> Route53[Route 53]
    Route53 --> CloudFront[CloudFront CDN]
    CloudFront --> ALB[Application Load Balancer]
    ALB --> APIGW[API Gateway]
    APIGW --> Lambda[Lambda Functions]
    Lambda --> ElastiCache[(ElastiCache Redis)]
    Lambda --> DynamoDB[(DynamoDB)]
    Lambda --> SQS[SQS Queue]
    SQS --> LambdaWorker[Lambda Workers]
    Lambda --> S3[(S3)]
    Lambda --> EventBridge[EventBridge]
    EventBridge --> StepFn[Step Functions]
    style Client fill:#f9f9f9,stroke:#333,stroke-width:2px
    style Route53 fill:#e8f4fc,stroke:#333,stroke-width:2px
    style CloudFront fill:#e8f4fc,stroke:#333,stroke-width:2px
    style ALB fill:#e8f4fc,stroke:#333,stroke-width:2px
    style APIGW fill:#e8f4fc,stroke:#333,stroke-width:2px
    style Lambda fill:#d4e6f1,stroke:#333,stroke-width:2px
    style ElastiCache fill:#e8f5e9,stroke:#333,stroke-width:2px
    style DynamoDB fill:#e8f5e9,stroke:#333,stroke-width:2px
    style SQS fill:#e8f5e9,stroke:#333,stroke-width:2px
    style LambdaWorker fill:#d4e6f1,stroke:#333,stroke-width:2px
    style S3 fill:#e8f5e9,stroke:#333,stroke-width:2px
    style EventBridge fill:#e8f4fc,stroke:#333,stroke-width:2px
    style StepFn fill:#d4e6f1,stroke:#333,stroke-width:2px
```

### Component Responsibilities
- **API Gateway:** Entry point; request validation; rate limiting; auth; routing
- **Application Service:** Core business logic; spot allocation; reservation management; payment orchestration
- **Redis:** Real-time spot availability; reservation TTL holds; distributed locks
- **PostgreSQL:** Transactional data; ticket/payment records; historical queries
- **DynamoDB:** Reservation store with on-demand scaling; TTL-based auto-expiry
- **Kafka:** Event streaming; decoupling; replayability; downstream integrations
- **Payment Service:** External gateway integration (Stripe/Razorpay); idempotent payment processing
- **Notification Service:** SMS/email confirmations; reservation reminders

### Communication Patterns
- **Synchronous:** API Gateway → App Service → Redis/DB for enter/exit/find-spot/reserve
- **Asynchronous:** Kafka events for entry/exit/payment; decouples payment from parking logic
- **Cache-aside:** App Service reads/writes Redis; Redis miss → PostgreSQL read-through

### Technology Choices Rationale
- **PostgreSQL:** ACID guarantees for payment/ticket consistency; familiar ecosystem; easy reporting
- **Redis:** Sub-millisecond latency for spot checks; TTL feature for reservation expiry; Lua scripts for atomic operations
- **DynamoDB:** Serverless scaling for reservation store; TTL eliminates need for cleanup jobs; eventual consistency acceptable
- **Kafka:** Event sourcing pattern; enables audit trails; decouples payment processing; supports replay for debugging
- **API Gateway:** Centralized auth, rate limiting, request transformation; AWS API Gateway fits naturally

## 7. Deep Dives & Critical Workflows

### Core Workflow: Vehicle Entry

1. **Driver approaches gate** → Mobile app or ticket dispenser calls `/api/v1/enter`
2. **API Gateway** validates API key, rate limits, extracts license plate
3. **Application Service** checks Redis for existing active ticket for this license plate → if exists, return existing ticket (re-entry guard)
4. **Find available spot:**
   - App Service queries Redis `SPOTS:AVAILABLE:{size}` sorted set
   - If Redis empty, fallback to PostgreSQL: `SELECT spot_id FROM spots WHERE is_occupied = FALSE AND size = '{size}' LIMIT 1 FOR UPDATE`
   - Atomic update: `UPDATE spots SET is_occupied = TRUE, vehicle_id = '{license}' WHERE spot_id = '{spot}'`
5. **Generate ticket:** Create ticket record in PostgreSQL (within same transaction as spot update)
6. **Publish Kafka entry event:** `{"license_plate": "...", "spot_id": "...", "timestamp": ...}`
7. **Barrier control:** Send open signal to gate hardware
8. **Response:** Return ticket_id, spot details, hourly rate to driver

### Core Workflow: Vehicle Exit

1. **Driver approaches exit** → Calls `/api/v1/exit` with ticket_id
2. **Validate ticket:** Look up ticket in PostgreSQL; check if already exited; retrieve spot_id, entry_time
3. **Calculate duration:** `minutes = (exit_time - entry_time) / 60`; `amount = ceil(minutes / 60) × hourly_rate`
4. **Process payment:** Call `/api/v1/pay` or integrate with payment gateway
5. **Release spot:** `UPDATE spots SET is_occupied = FALSE, vehicle_id = NULL WHERE spot_id = '{spot}'`
6. **Publish Kafka exit event:** `{"license_plate": "...", "spot_id": "...", "ticket_id": "...", "amount": ..., "timestamp": ...}`
7. **Update ticket:** `exit_time`, `amount_due`, `payment_status`
8. **Response:** Total amount, payment confirmation, exit validation

### Core Workflow: Reservation

1. **Driver calls `/api/v1/reserve`** with license plate, vehicle type, start/end times
2. **Check for conflicts:** 
   - Redis: `RESERVATIONS:{spot_id}` → check overlapping reservations
   - PostgreSQL: `SELECT * FROM reservations WHERE spot_id = '{spot}' AND status != 'cancelled' AND ((start_time <= '{end}' AND end_time >= '{start}'))`
3. **Acquire spot with TTL:** 
   - `SET spot_reservation '{license}' NX EX 3600` — reserve spot for 1 hour (TTL)
   - If OK, create reservation record in DynamoDB + PostgreSQL
4. **If conflict:** Try next available spot; if none, return `409 Spot unavailable`
5. **Confirmation:** Return reservation_id, spot details, cancellation deadline (start_time - 5min)

### Reservation TTL Rationale
- **30-minute minimum:** Enough time for driver to arrive after booking
- **2-hour maximum:** Prevents indefinite spot holds; expired reservations released automatically
- **Kafka cleanup:** Expired reservations published as `reservation_expired` events for spot release
- **DynamoDB TTL:** Automatic expiry attribute; no background job needed

### Concurrency Handling
- **Spot allocation:** PostgreSQL `SELECT ... FOR UPDATE` within transaction; or Redis `SET ... NX EX` atomic lock
- **Reservation overlap:** Optimistic locking with version column; or Redis Lua script for atomic check+set
- **Payment idempotency:** Idempotency key; DynamoDB conditional write; Stripe idempotency key
- **Ticket race:** Single ticket per license plate; `UPDATE ... WHERE license_plate = '{plate}' AND status = 'active'`

### Consistency Model
- **Spot availability:** Read-your-writes via Redis cache + PostgreSQL read-through; eventual consistency acceptable (100ms staleness OK)
- **Ticket/payment:** **Strong consistency** via PostgreSQL ACID transactions — payment must not be processed twice
- **Reservation:** **Eventual consistency** — TTL auto-expiry; race conditions resolved by first-come-first-served
- **Read replicas:** PostgreSQL read replicas for status queries; writer is single primary

### Failure Scenarios & Recovery
| Failure | Impact | Mitigation |
|---|---|---|
| Redis crash | Spot checks slowfall to PostgreSQL (10-50ms vs 1ms) | Circuit breaker; fallback to DB; Redis restart recovers state from PostgreSQL |
| PostgreSQL primary failover | Writes pause during failover (30-60s) | Read replicas serve status queries; connection retry with exponential backoff |
| Kafka partition loss | Events lost or delayed | Idempotent producers; consumer offset commit; replay from earliest offset |
| Payment gateway timeout | Ticket held, spot released after timeout | Timeout circuit breaker; auto-release spot after 5-min timeout; manual reconciliation |
| DynamoDB eventual consistency | Read stale reservation | Read-after-write consistency for PK; short TTL minimizes window |
| Double-entry (payment retry) | Overcharge | Idempotency key; Stripe's idempotent API; database unique constraint on transaction_id |

### Bottleneck Analysis
- **Hotspot:** Redis during peak entry/exit (100+ QPS) — mitigated by connection pooling, cluster mode
- **DB write:** PostgreSQL ticket+spot update — mitigated by batching, connection pooling, prepared statements
- **Kafka throughput:** Entry/exit events — 10K events/day is trivial for Kafka; even small clusters handle this
- **Payment gateway:** External latency — timeout + async handling; never block spot release on payment

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
- **Application Service:** Stateless; scale behind API Gateway; add instances behind LB
- **Redis:** Cluster mode; shard by spot_id hash slots; add nodes for more capacity
- **PostgreSQL:** Read replicas for read-heavy queries; connection pooler (PgBouncer); vertical scale until needed
- **DynamoDB:** On-demand capacity; auto-scales; no manual sharding needed

### Load Balancing
- **API Gateway:** Distributes requests across application instances
- **Kafka:** Partition entry/exit events across brokers; round-robin per producer
- **Redis:** Cluster mode distributes keys across shards

### Fault Tolerance
- **Redis:** Cluster mode with replication (master/replica); failover automatic
- **PostgreSQL:** Replica mode; promote replica to primary on failure; Patroni or cloud-managed HA
- **DynamoDB:** Multi-AZ by default; automatic failover
- **Kafka:** Replicated partitions (factor 3); ISR (in-sync replicas) ensures no data loss

### Availability & Disaster Recovery
- **RTO (Recovery Time Objective):** < 5 minutes (Redis failover + app restart)
- **RPO (Recovery Point Objective):** < 1 minute (Kafka event loss tolerance with idempotent producers)
- **Backup:** PostgreSQL daily snapshots; S3 backup; DynamoDB point-in-time recovery
- **Multi-region:** For now, single-region deployment; cross-region replication possible via DynamoDB Streams + Kinesis

### Performance Optimization
- **Redis caching:** Spot availability in-memory; TTL-managed expiry
- **Connection pooling:** PgBouncer for PostgreSQL; Redis connection pool
- **Prepared statements:** Reduce parse overhead on frequent queries
- **Batch operations:** Group spot releases, reservation checks
- **Metric-driven autoscaling:** Scale app instances based on QPS; scale Redis based on memory usage

## 9. Security & Data Protection

### Authentication
- **API Key:** Shared secret between client and gateway; rotated quarterly
- **HTTPS:** All traffic encrypted in transit (TLS 1.3)
- **OAuth 2.0:** Optional for enterprise customers; client credentials flow

### Authorization
- **Driver:** Can only access their own tickets (by license plate)
- **Attendant:** Elevated role; can override, release held spots, issue refunds
- **Admin:** Configures levels, spots, pricing; can view all data

### Data Encryption
- **In transit:** TLS 1.3 for all API traffic
- **At rest:** PostgreSQL TDE (Transparent Data Encryption); DynamoDB encryption at rest; Redis AES-256
- **PCI DSS:** Card data never stored directly; use tokenization (Stripe/Razorpay tokens)

### PII / Sensitive Data
- **License plate:** PII in some jurisdictions; mask in logs; retain per retention policy
- **Payment data:** Never store full card numbers; use payment gateway tokens
- **Phone/email:** If collected for reservations, mask in UI; purge after 1 year

### Abuse Prevention
- **Rate limiting:** API Gateway — 100 QPS per API key; 10 enter requests per minute per license plate (prevent spam entry)
- **CAPTCHA:** For reservation endpoint (prevent bot bookings)
- **Flood detection:** Track requests per IP/license plate; temporary blocks
- **Ticket fraud:** Unique ticket IDs; non-transferable (linked to license plate)

### Audit Logging
- **Log events:** Entry, exit, reservation, cancellation, payment, spot release
- **Correlation ID:** Trace across Redis/PostgreSQL/Kafka
- **Retention:** 1 year minimum; 7 years for financial/audit
- **Immutable:** Write-only logs; append-only storage; CloudWatch Logs or ELK stack

## 10. Observability & Operations

### Metrics (Prometheus-style)
| Metric | Type | Description |
|---|---|---|
| `parking_entries_total` | Counter | Total entries (cumulative) |
| `parking_exits_total` | Counter | Total exits (cumulative) |
| `parking_spots_available` | Gauge | Available spots by size |
| `parking_reservation_holds` | Gauge | Active reservation TTL count |
| `parking_payment_success_total` | Counter | Successful payments |
| `parking_payment_failure_total` | Counter | Failed payments |
| `parking_entry_latency_ms` | Histogram | Entry API latency |
| `parking_spot_lookup_latency_ms` | Histogram | Redis/DB spot check latency |
| `redis_cache_hit_rate` | Ratio | Redis hit vs miss |
| `kafka_event_rate` | Counter | Events produced/consumed per minute |

### Logging
- **Structured JSON logs:** All services emit JSON with correlation_id, service_name, level, message
- **Correlation ID:** Passed through X-Correlation-ID header; traced across Kafka partitions
- **Key contexts:** Ticket ID, spot ID, reservation ID included in log entries
- **Log retention:** 30 days hot storage; 1 year archived in S3

### Distributed Tracing
- **X-Ray / OpenTelemetry:** Trace requests across API Gateway → App Service → Redis → PostgreSQL
- **Span hierarchy:** 
  - `api_gateway.request`
  - `app_service.enter`
  - `redis.cache_check`
  - `postgresql.ticket_update`
  - `kafka.produce.entry_event`
- **Error spans:** Capture exception type, message, stack trace; annotate with error codes

### Alerting
- **Critical:** Redis cluster down, PostgreSQL primary failover, Kafka ISR below threshold
- **Warning:** Spot lookup latency > 200ms, payment failure rate > 5%, reservation TTL expirations > 10/min
- **Info:** Daily entry/exit counts, reservation conversion rate, cache hit rate

### Operational Recovery
- **Runbook:** Step-by-step for common incidents (Redis failover, DB primary swap, Kafka lag detection)
- **Chaos testing:** Periodically kill Redis replica, simulate payment gateway timeout, verify auto-recovery
- **Backup restore:** Test PostgreSQL snapshot restore in staging quarterly
- **Disaster recovery drill:** Failover to secondary region annually

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|---|---|---|
| **PostgreSQL + Redis split** | ACID transactions for payments + sub-ms cache for spots | Single Redis-only with Lua scripts; pure NoSQL (DynamoDB only) | 
| **Reservation TTL via Redis EX** | Automatic expiry without background jobs; simple implementation | Database-level timestamp checks; separate cleanup service | 
| **Kafka for event streaming** | Decouples payment from parking logic; enables audit trail | In-process callbacks; SQS simple queue; RabbitMQ | 
| **DynamoDB for reservations** | Serverless scaling; TTL auto-expiry; no ops overhead | PostgreSQL-only with scheduled cleanup; Redis-only (no persistence) | 
| **Strong consistency for payments** | Prevent double-charging; financial integrity | Eventual consistency with compensating transactions; idempotent only | 

### Alternatives Considered

1. **Pure Redis implementation:** All data in Redis with persistence (RDB/AOF). 
   - *Rejected:* No ACID transactions; harder to implement complex spot allocation logic; operational overhead of managing persistence.

2. **Single-database design (all in PostgreSQL):** 
   - *Rejected:* Spot availability checks would be slower (no sub-ms cache); higher DB load during peak; Redis cache adds latency but worth it for UX.

3. **No reservations system:** Walk-in only, first-come-first-served. 
   - *Rejected:* Core requirement; businesses need pre-booking for guaranteed spots; differentiates service.

4. **Eventual consistency for spot availability:** 
   - *Rejected:* Driver expects spot to be available immediately after allocation; strong consistency needed for the critical path, eventual for stale reads.

5. **SQS instead of Kafka:** 
   - *Rejected:* No native ordering per key; no replay capability; at-least-once vs exactly-once semantics; Kafka chosen for event sourcing needs.

### Bottlenecks & Limitations
- **Single PostgreSQL primary:** Write scaling limit ~5K QPS; shard via Citus if needed
- **Redis memory:** Spot metadata limited by RAM; eviction policy (allkeys-lru) if memory full
- **Kafka topic retention:** 24h default; longer retention requires configuration increase
- **Payment gateway dependency:** External latency; circuit breaker essential

### Future Improvements
- **Multi-region deployment:** Cross-region replication for global coverage
- **Dynamic pricing:** Surge pricing during events/high demand
- **Mobile app integration:** Real-time spot availability map; pre-book via app
- **Electric vehicle charging:** Integrate charger booking + billing
- **ANPR (Automatic Number Plate Recognition):** Camera-based entry/exit without tickets
- **Subscription plans:** Monthly passes, frequent parker discounts
- **Integration with navigation apps:** Google Maps/Waze integration for "parking available" alerts

## Optional Specialized Deep Dives

### Payment & Financial Integrity
- Double-entry ledger pattern: each payment creates a credit/debit record
- Reconciliation batch job nightly: match PostgreSQL tickets payments vs payment gateway records
- PCI compliance: never store card data; use Stripe/Razorpay tokens; scope PCI DSS AEP assessment

### Geospatial Processing (Optional Extension)
- If parking lot has multiple levels/sections: geohash or S2 cell for location-based search
- Proximity queries: "find nearest available spot to entrance"
- Integration with maps: display floor/spot on GPS map

### Multi-tenancy (Optional Extension)
- Different pricing per tenant (commercial vs residential lot)
- Quota-based spot allocation per tenant
- Separate databases/schemas per tenant or row-level isolation

### Event Sourcing / CDC
- All state changes (spot occupation, reservation, payment) as events in Kafka
- Enable replay for auditing, debugging, or "time-travel" queries
- Build read models for real-time occupancy dashboards

## NO HALLUCINATION RULES

1. Never invent metrics — derive from first principles or cite source
2. Never invent AWS services — use only real services from the mapping table
3. Never claim "infinite scale" — always bound with partitioning strategy
4. Never skip failure analysis — every component must have failure mode + mitigation
5. Never use "magic" consistency — specify exact model (strong/eventual/read-your-writes)
6. Every DB choice needs justification — why this store, why not alternatives
7. Every async boundary needs rationale — why not sync, what happens on failure
8. Capacity math must be shown — not just final numbers

---

## Interview Summary

### Core Architectural Decisions
1. **PostgreSQL + Redis + DynamoDB + Kafka** layered architecture: balances ACID guarantees, real-time performance, serverless scaling, and event-driven decoupling
2. **Reservation TTL via Redis EX:** Automatic expiry eliminates cleanup jobs; 30min-2hr window balances convenience vs. spot utilization
3. **Strong consistency for payments, eventual for reservations:** Payment integrity is non-negotiable; reservation flexibility is acceptable
4. **Idempotent enter/reserve with idempotency keys:** Prevents double-booking from retries or network glitches

### Biggest Technical Challenges
- **Concurrent spot allocation:** Race conditions when multiple drivers request the same spot; solved with `SELECT ... FOR UPDATE` + Redis atomic locks
- **Payment idempotency:** Ensuring exactly-once charging; solved with database unique constraint on transaction_id + payment gateway idempotency keys
- **Reservation vs walk-in conflict:** Balancing pre-booked spots vs real-time availability; solved with TTL-based holds + real-time Redis cache

### Key Trade-offs
- **Redis cache staleness (100ms) vs latency:** Acceptable trade-off for sub-millisecond spot checks
- **DynamoDB cost vs operational overhead:** Serverless pricing vs managing PostgreSQL backups and scaling
- **Kafka complexity vs benefit:** Added infrastructure complexity but enables audit trail, replay, and decoupling

### Potential Follow-up Questions
- "How do you handle a driver who stays beyond the paid time?"
- "What happens if the payment gateway is down but the driver has already exited?"
- "How would you modify this design for a 5000-car airport parking facility?"
- "Can this system support EV charging station booking integration?"
- "What's your approach to detecting and preventing ticket fraud?"