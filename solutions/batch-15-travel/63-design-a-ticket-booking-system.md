# Design a Ticket Booking System

## 1. Problem Understanding

**Problem Statement:**
Design a scalable ticket booking system that supports searching events, viewing seat maps, holding seats for a limited time, completing purchases, and managing waitlists. The system must prevent double-booking (the same seat sold to two buyers) and survive on-sale spikes where demand can be 20x+ supply. The design should support both identified-seat systems (like BookMyShow/Ticketmaster) and general event booking.

**Clarifying Questions:**
- What is the expected scale? (DAU, MAU, peak QPS, number of concurrent events)
- What types of events? (movies, sports, concerts, theater, flights, etc.)
- What is the seat model? (identified seats per row vs. counted inventory per section)
- What payment integration is required? (Stripe, local payment gateways, third-party)
- What is the desired availability SLA? (99.9% vs 99.99%)
- Are there requirements for real-time seat updates? (WebSocket/SSE)
- What is the geographic scope? (single-region vs. multi-region/global)
- What are the security and PII requirements?

**Scope & Assumptions:**
- System supports identified-seat booking (each seat has a unique identifier)
- Events have a defined venue, date, and total seat count
- Users can search events, view seat maps, and complete purchases
- Payment is handled via third-party gateway (Stripe) with callback confirmation
- Waitlist is supported for sold-out events
- System targets high availability for browsing, strong consistency for booking
- Single-region deployment initially; multi-region is an optional extension

**Actors / User Roles:**
- **End User:** Browses events, selects seats, completes purchase
- **Administrator:** Creates/manages events, configures seat maps, handles refunds
- **Payment Service:** Processes charges and callbacks
- **Notification Service:** Sends confirmations, updates, reminders

## 2. Requirements

### Functional Requirements (FR)
- **FR1:** Search events by name, category, date, location
- **FR2:** View seat map showing availability per seat for an event
- **FR3:** Hold selected seats for a configurable TTL (e.g., 5-10 minutes) while buyer checks out
- **FR4:** Purchase held seats and receive confirmation with ticket QR code
- **FR5:** Cancel a booking and release seats back to available pool
- **FR6:** Manage waitlist for sold-out events (notify when tickets become available)
- **FR7:** Transfer a booking to another user (with validation)
- **FR8:** Generate QR code for entry validation at event

### Non-Functional Requirements (NFR)
- **NFR1:** Zero double-sell (strong consistency for seat status)
- **NFR2:** Survive on-sale spikes (100x baseline traffic in first seconds)
- **NFR3:** Seat map display may lag by a few seconds (stale cache acceptable)
- **NFR4:** Purchase transaction must be the source of truth (not the map)
- **NFR5:** High availability for browsing events (99.9%)
- **NFR6:** Low latency for search and seat map (< 200ms)
- **NFR7:** Idempotent purchase operations (retry-safe)

### Out of Scope
- Real-time seat map updates via WebSocket (can be added later)
- Multi-region active-active deployment
- Complex pricing (dynamic pricing, surge pricing)
- Refund processing and financial reconciliation
- Mobile app-specific features (deep links, push notifications)
- API versioning and backward compatibility

## 3. Capacity Estimation

### User / Traffic Estimation
- **DAU:** 50 million daily active users
- **MAU:** 200 million monthly active users
- **Peak QPS during on-sale:** 100,000 requests/second (baseline 5,000 QPS)
- **Concurrent users during hot event:** 100,000
- **Events per day:** 10,000 active events
- **Bookings per hot event:** 50,000 seats sold

### Storage Estimation
- **Events per year:** ~3.65 million (10K/day)
- **Seats per event (average):** 1,000
- **Seats per event (hot event):** 50,000
- **Storage per event record:** ~1 KB
- **Annual event storage:** ~3.65 GB
- **Annual seat storage:** ~3.65 GB (average) to ~15 GB (hot events)
- **Booking records per year:** ~500 million (assuming 10 bookings/user/year)
- **Storage per booking:** ~500 bytes
- **Annual booking storage:** ~250 GB

### Bandwidth Estimation
- **Egress per booking confirmation email:** ~50 KB (ticket + QR)
- **Daily egress for confirmations:** ~25 GB
- **Monthly egress:** ~750 GB
- **Seat map images:** ~10 KB per view, cached heavily

### Read/Write Ratio
- **Reads:** 100x writes (browsing seat maps, searching events)
- **Write hotspot:** On-sale events (burst traffic, ~50K writes in first 30 seconds)

### Key Observations
- Seat map browsing is read-heavy; booking is write-heavy during on-sale
- The system must separate *display* (eventual consistency) from *booking* (strong consistency)
- Hot events create temporary hot partitions; sharding strategy must handle this
- Waitlist and notification traffic is proportional to sold-out events

## 4. API Design

### REST Endpoints

| Method | Path | Description | Request/Response |
|--------|------|-------------|------------------|
| **GET** | `/api/v1/events` | Search events | `query: string`, `category: enum`, `date_from: date`, `date_to: date`, `location: string` → `events: [...]` |
| **GET** | `/api/v1/events/{event_id}` | View event details | → `event: {id, name, date, venue, total_seats, on_sale}` |
| **GET** | `/api/v1/events/{event_id}/seat-map` | View seat map with availability | → `seat_map: {sections: [...], seats: [{id, section, row, number, status}] }` |
| **POST** | `/api/v1/events/{event_id}/holds` | Hold selected seats | `seat_ids: [string]` → `{hold_id, expiry_time, price}` |
| **POST** | `/api/v1/bookings` | Confirm purchase and book held seats | `hold_id: string`, `payment_token: string`, `idempotency_key: string` → `{booking_id, ticket_ids, qr_code_url}` |
| **POST** | `/api/v1/bookings/{booking_id}/cancel` | Cancel a booking | → `{success: true, seats_released: true}` |
| **GET** | `/api/v1/bookings/{booking_id}` | View booking status | → `booking: {id, status, user_id, seat_ids, created_at, qr_code}` |
| **POST** | `/api/v1/bookings/{booking_id}/transfer` | Transfer booking to another user | `new_user_email: string` → `{success, new_booking_id}` |
| **GET** | `/api/v1/waitlist/{event_id}` | Check waitlist status | → `{position, estimated_notification_time}` |
| **POST** | `/api/v1/waitlist/{event_id}/join` | Join waitlist for sold-out event | → `{waitlist_id, position}` |

### Authentication / Authorization
- JWT or session token in `Authorization: Bearer <token>` header
- Users can only access their own bookings (enforced via user_id in token)
- Admin endpoints require elevated privileges

### Pagination / Filtering
- Events search supports `page`, `per_page` (default 20)
- Sort by `date`, `price`, `rating`
- Filter by `category`, `location`, `date_range`

### Idempotency
- `POST /bookings` requires `idempotency_key` (UUID) stored in database
- Same key retry will return existing booking without double-charging
- Key valid for 24 hours

### Error Handling
- **400:** Invalid seat IDs, seats already held/sold, invalid payment
- **404:** Event not found, booking not found
- **409:** Conflict (seat already held by another user)
- **429:** Rate limit exceeded
- **500:** Internal server error, payment gateway timeout
- Retryable errors: 502, 503, 504 (idempotency key allows safe retry)

## 5. Data Model & Database Design

### Core Entities

#### Event
- `id` (PK, UUID)
- `name` (string)
- `description` (text)
- `venue_id` (FK, Venue)
- `date` (datetime)
- `total_seats` (integer)
- `on_sale` (boolean)
- `category` (enum)
- `created_at`, `updated_at`

#### Section
- `id` (PK, UUID)
- `event_id` (FK, Event)
- `name` (e.g., "Orchestra", "Balcony")
- `row_count` (integer)
- `seats_per_row` (integer)
- `price_multiplier` (decimal)

#### Seat
- `id` (PK, UUID)
- `event_id` (FK, Event)
- `section_id` (FK, Section)
- `row_number` (integer)
- `seat_number` (integer)
- `status` (enum: `free`, `held`, `sold`)
- `price` (decimal)
- `created_at`, `updated_at`

#### Booking
- `id` (PK, UUID)
- `user_id` (FK, User/Auth)
- `event_id` (FK, Event)
- `hold_id` (FK, Hold, nullable after confirmation)
- `status` (enum: `pending`, `confirmed`, `cancelled`, `refunded`)
- `payment_id` (string, Stripe payment intent ID)
- `total_price` (decimal)
- `qr_code_hash` (string, SHA256)
- `created_at`, `updated_at`

#### Hold
- `id` (PK, UUID)
- `event_id` (FK, Event)
- `user_id` (FK, User/Auth, nullable for guest holds)
- `seat_ids` (JSON array)
- `ttl_expiry` (datetime)
- `status` (enum: `active`, `expired`, `converted`)
- `created_at`

#### Waitlist
- `id` (PK, UUID)
- `event_id` (FK, Event)
- `user_id` (FK, User/Auth)
- `position` (integer)
- `notified_at` (datetime, nullable)
- `status` (enum: `active`, `notified`, `completed`, `cancelled`)
- `created_at`

### Store Choice

| Store | Purpose | Justification |
|-------|---------|---------------|
| **PostgreSQL** | Primary data (Events, Seats, Bookings, Holds, Waitlists) | ACID transactions for double-sell prevention, rich querying, SQL for seat map queries, mature ecosystem |
| **Redis** | Seat status cache, active holds, TTL management, virtual waiting room | Sub-millisecond read/write, TTL-based auto-expiry for holds, distributed lock via SET NX, session state |
| **Kafka** | Event streaming, seat status updates, booking notifications | High-throughput event pipeline, decoupling, outbox pattern for reliable delivery, replayability |
| **Elasticsearch** | Full-text search over events | Fast search/autocomplete, faceted filtering, relevance scoring, separate from primary store |

### Schema Design (PostgreSQL)

```sql
-- Events table
CREATE TABLE events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    venue_id UUID REFERENCES venues(id),
    date TIMESTAMP NOT NULL,
    total_seats INTEGER NOT NULL DEFAULT 0,
    on_sale BOOLEAN DEFAULT TRUE,
    category VARCHAR(50),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Sections table
CREATE TABLE sections (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id UUID REFERENCES events(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    row_count INTEGER NOT NULL,
    seats_per_row INTEGER NOT NULL,
    price_multiplier DECIMAL(10,2) DEFAULT 1.0,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Seats table (identified inventory)
CREATE TABLE seats (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id UUID REFERENCES events(id) ON DELETE CASCADE,
    section_id UUID REFERENCES sections(id),
    row_number INTEGER NOT NULL,
    seat_number INTEGER NOT NULL,
    status VARCHAR(20) DEFAULT 'free',
    price DECIMAL(10,2) NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    UNIQUE (event_id, section_id, row_number, seat_number)
);

-- Indexes for seat queries
CREATE INDEX idx_seats_event_section ON seats(event_id, section_id);
CREATE INDEX idx_seats_status ON seats(status) WHERE status = 'free';
CREATE INDEX idx_seats_held ON seats(event_id) WHERE status = 'held';

-- Bookings table
CREATE TABLE bookings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES auth_users(id),
    event_id UUID REFERENCES events(id),
    hold_id UUID REFERENCES holds(id),
    status VARCHAR(20) DEFAULT 'pending',
    payment_id VARCHAR(255),
    total_price DECIMAL(12,2) NOT NULL,
    qr_code_hash CHAR(64) NOT NULL, -- SHA256
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Holds table
CREATE TABLE holds (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id UUID REFERENCES events(id),
    user_id UUID REFERENCES auth_users(id),
    seat_ids UUID[] NOT NULL,
    ttl_expiry TIMESTAMP NOT NULL,
    status VARCHAR(20) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT NOW()
);

-- Waitlist table
CREATE TABLE waitlist (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id UUID REFERENCES events(id),
    user_id UUID REFERENCES auth_users(id),
    position INTEGER DEFAULT 1,
    notified_at TIMESTAMP,
    status VARCHAR(20) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT NOW()
);
```

### Indexing Strategy
- **Primary indexes:** PK on all tables, unique constraint on `seats(event_id, section_id, row_number, seat_number)`
- **Secondary indexes:** `idx_seats_status` for finding free seats, `idx_seats_event_section` for seat map queries
- **Partial index:** `seats` WHERE `status = 'free'` for efficient availability queries
- **Full-text search:** Elasticsearch for event name/description search

### Partitioning / Sharding
- **Event-level partitioning:** Each event's data (seats, bookings, holds) can be partitioned by event_id
- **Time-based sharding:** For waitlist and booking history, partition by created_at range
- **Seat sharding:** For events with > 100K seats, use hash-based sharding on seat_id
- **Rationale:** Most events have < 10K seats; partitioning is optional and only for mega-events

### Data Lifecycle
- **Holds:** Auto-expire via TTL (5-10 minutes). Expired holds are cleaned by background job.
- **Bookings:** Retained for 7 years for audit/compliance, then archived to S3
- **Waitlist:** Notify and auto-cancel after 48 hours if not claimed
- **Seat status:** Stale `held` status resolved by TTL expiry; source of truth is DB, not cache

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    Client[Client / Web App] -->|HTTPS| API[API Gateway / Load Balancer]
    API --> Search[Search Service]
    API --> Seat[Seat Service]
    API --> Booking[Booking Service]
    Search --> ES[(Elasticsearch)]
    Search --> Cache[Redis Cache]
    Seat --> Redis[Redis: Hold TTL, Seat Status]
    Seat --> PG[(PostgreSQL: Events, Seats, Bookings)]
    Booking --> PG
    Booking --> Pay[Payment Service]
    Booking --> WS[Notification Service / WebSocket]
    Pay --> Kafka[Kafka: Event Stream]
    Kafka --> WS
    Kafka --> DL[Dead Letter Queue]
    Redis -->|TTL expiry| PG
    style Client fill:#f9f,stroke:#333,stroke-width:2px
    style API fill:#bbf,stroke:#333,stroke-width:2px
    style Search fill:#cfc,stroke:#333,stroke-width:2px
    style Seat fill:#ffd,stroke:#333,stroke-width:2px
    style Booking fill:#ffb,stroke:#333,stroke-width:2px
    style PG fill:#ddd,stroke:#333,stroke-width:2px
    style Redis fill:#afa,stroke:#333,stroke-width:2px
    style ES fill:#fbf,stroke:#333,stroke-width:2px
    style Kafka fill:#f6e,stroke:#333,stroke-width:2px
```

### AWS-Specific Architecture Diagram

```mermaid
graph TB
    Client[Client / Web App] -->|HTTPS| GW[Application Load Balancer]
    GW -->|JWT Auth| API[API Gateway (REST)]
    API -->|Route 53 DNS| CF[CloudFront CDN]
    CF -->|Cache| S3[(S3: Static assets, ticket PDFs)]
    API --> Lambda[Lambda Functions]
    Lambda -->|Seat holds, availability| ElastiCache[(ElastiCache Redis: Hold TTL)]
    Lambda -->|Booking flow| Aurora[(Amazon Aurora PostgreSQL: Events, Seats, Bookings)]
    Lambda -->|Event stream| MSK[Amazon MSK (Kafka): Booking events, waitlist]
    Lambda -->|Search queries| OpenSearch[(OpenSearch: Event search, autocomplete)]
    Lambda --> EventBridge[EventBridge: Booking events, waitlist topics]
    EventBridge -->|Booking confirmed| StepFn[Step Functions: Two-phase booking saga]
    Lambda -->|Payment orchestration| StepFn[Step Functions: Two-phase booking saga]
    StepFn -->|Compensating actions| Lambda
    Lambda -->|Notifications| SES[Amazon SES: Email confirmations]
    Lambda -->|SMS notifications| SNS[Amazon SNS: SMS push]
    Lambda -->|DLQ handling| DLQ[Dead Letter Queue]
    Aurora -->|Replication| CrossRegion[Cross-Region Read Replica]
    CloudWatch -->|Metrics, logs| CW[CloudWatch: Monitoring, alarms]
    CW -->|Auto-scaling| AS[Auto Scaling Group]
    style Client fill:#f9f,stroke:#333,stroke-width:2px
    style GW fill:#bbf,stroke:#333,stroke-width:2px
    style API fill:#cfc,stroke:#333,stroke-width:2px
    style CF fill:#ffd,stroke:#333,stroke-width:2px
    style S3 fill:#eee,stroke:#333,stroke-width:2px
    style Lambda fill:#ffb,stroke:#333,stroke-width:2px
    style ElastiCache fill:#afa,stroke:#333,stroke-width:2px
    style Aurora fill:#ddd,stroke:#333,stroke-width:2px
    style MSK fill:#f6e,stroke:#333,stroke-width:2px
    style OpenSearch fill:#fbf,stroke:#333,stroke-width:2px
    style StepFn fill:#ffa,stroke:#333,stroke-width:2px
    style SES fill:#e8f,stroke:#333,stroke-width:2px
    style SNS fill:#e8f,stroke:#333,stroke-width:2px
    style DLQ fill:#ffc,stroke:#333,stroke-width:2px
    style CloudWatch fill:#bbf,stroke:#333,stroke-width:2px
    style AS fill:#afa,stroke:#333,stroke-width:2px
```

| Component | Responsibility |
|-----------|---------------|
| **API Gateway** | Routing, rate limiting, JWT auth, request validation, TLS termination |
| **Search Service** | Forward search queries to Elasticsearch, handle faceted filtering, return event summaries |
| **Seat Service** | Manage seat map rendering, handle hold requests, check seat availability, TTL management |
| **Booking Service** | Orchestrate two-phase booking (hold → confirm), coordinate with payment, manage idempotency |
| **PostgreSQL** | Primary data store with ACID transactions, the source of truth for seat status and bookings |
| **Redis** | Cache seat status, active holds with TTL, distributed lock for hot-path operations, virtual waiting room |
| **Elasticsearch** | Full-text search over events, fast browsing, autocomplete |
| **Kafka** | Event streaming for booking confirmations, seat status changes, waitlist notifications, decoupling |
| **Payment Service** | Integrate with Stripe/third-party, handle idempotent charges, callback URL processing |
| **Notification Service** | Send email/SMS confirmations, WebSocket real-time updates, waitlist notifications |
| **Load Balancer** | Distribute traffic across API gateway instances, session affinity if needed |

### Communication Patterns

- **Synchronous (HTTP/gRPC):** Search queries, seat map requests, hold requests, booking confirmation
- **Asynchronous (Kafka):** Booking confirmations, payment callbacks, waitlist notifications, seat status updates
- **Cache-aside:** Seat map reads go through Redis cache; writes update DB then invalidate cache
- **Outbox pattern:** Booking service writes events to Kafka via outbox table to avoid lost events

## 7. Deep Dives & Critical Workflows

### Core Workflow 1: Search and View Seat Map

1. User browses events via `GET /api/v1/events` with search filters
2. Search Service queries Elasticsearch, returns matching events
3. User selects an event → `GET /api/v1/events/{event_id}/seat-map`
4. Seat Service checks Redis cache for seat status
5. If cache miss, PostgreSQL query: `SELECT * FROM seats WHERE event_id = :id AND status = 'free'`
6. Available seats rendered in seat map; stale cache acceptable (few seconds lag)
7. User sees live-ish availability; final truth is DB

### Core Workflow 2: Hold Seats (Two-Phase Reservation)

1. User selects seats → `POST /api/v1/events/{event_id}/holds`
2. Seat Service begins transaction:
   - **Step A:** `UPDATE seats SET status = 'held', hold_id = :h WHERE event_id = :e AND seat_id IN (:ids) AND status = 'free';`
   - **Step B:** If updated count < requested count → rollback, return "seats no longer available"
   - **Step C:** Create Hold record in PostgreSQL with `ttl_expiry = now() + TTL (5m)`
   - **Step D:** Store hold ID in Redis with TTL = 5 minutes
3. Response returns `hold_id` and `expiry_time` to user
4. User has TTL minutes to complete purchase; after expiry, seats automatically become `free`
5. Background job cleans expired holds and releases seats

**Rationale for transactional approach:**
- Single-database transaction (PostgreSQL) provides atomicity without distributed lock complexity
- `UPDATE ... WHERE status = 'free'` ensures only free seats are held
- Row-level locking within transaction prevents race conditions
- TTL ensures abandoned holds are released automatically

### Core Workflow 3: Purchase Confirmation (Saga Pattern)

1. User submits payment via `POST /api/v1/bookings` with `hold_id`, `payment_token`, `idempotency_key`
2. Booking Service starts saga:
   - **Step 1 (Reserve):** Already completed in hold step (seats marked `held`)
   - **Step 2 (Charge):** Call Payment Service to charge card
     - If charge fails → saga aborts, go to Step 3
   - **Step 3 (Confirm):** `UPDATE bookings SET status = 'confirmed', seats.status = 'sold' WHERE hold_id = :h`
     - If seat already changed → conflict, return error
   - **Step 4 (Publish):** Publish `BookingConfirmed` event to Kafka
   - **Step 5 (Notify):** Send confirmation email with QR code
3. If Payment Service times out:
   - Booking Service retries charge (idempotency key prevents double-charge)
   - If retries exhausted → compensate: release hold, inform user

**Saga compensation:**
- If payment succeeds but DB update fails → retry DB update, do not release hold
- If payment fails → release hold (seats become free), inform user, no charge
- All steps are idempotent; status fields prevent double-processing

### Core Workflow 4: Waitlist Management

1. Event is sold out → User clicks "Join Waitlist"
2. `POST /api/v1/waitlist/{event_id}/join`
3. Booking Service:
   - Check if event has sold-out status (total_seats = count(seats.status='sold'))
   - Insert Waitlist record with position = count(active waitlist) + 1
   - Return position to user
4. When a booking is cancelled:
   - Seat released back to `free`
   - Check waitlist: if positions > 0, move next waitlist user to hold
   - Notify user via WebSocket/email: "Seats available! You have 10 minutes to book."
5. Waitlist user has 10-minute hold window before next person is moved up

### Core Workflow 5: Booking Transfer

1. Booking owner initiates transfer via `POST /api/v1/bookings/{booking_id}/transfer`
2. Booking Service validates:
   - Booking is `confirmed` status
   - Transfer not already used
   - Event hasn't started
3. Service creates new booking for target user:
   - Release original seats? No, transfer keeps same seats
   - Generate new QR code for new user
   - Update booking record with new `user_id`
4. Publish `BookingTransferred` event to Kafka
5. Notify both original and new user

**Rationale:** Transfer is simpler than refund+rebook; preserves seat assignment and event attendance.

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Strategy |
|-------|-----------------|
| **API Gateway** | Stateless; scale horizontally behind LB; session stored in Redis |
| **Application Services** | Stateless; scale behind API gateway; multiple instances |
| **Redis** | Cluster mode; hash slot partitioning; read replicas for cache reads |
| **PostgreSQL** | Read replicas for browsing; primary for writes; partitioning by event_id |
| **Elasticsearch** | Scale-out with shards; index lifecycle management |
| **Kafka** | Partition by event_id; increase consumer groups for parallel processing |

### Load Balancing

- **Layer 4 LB:** Distribute TCP/HTTP traffic across API gateway instances
- **Consistent hashing:** For session affinity (user-specific bookings), use consistent hash on user_id
- **DNS round-robin:** For multi-region deployments

### Fault Tolerance

- **Redis failover:** Cluster mode with automatic failover; read replicas promote to master
- **PostgreSQL primary failover:** Patroni or repmgr for automatic failover
- **Kafka replication:** 3x replication factor, ISR (in-sync replicas)
- **Circuit breaker:** Downstream service failures (payment, email) handled with timeouts and fallbacks
- **Graceful degradation:** If seat map cache unavailable, fall back to DB query (slower but correct)

### Availability & Disaster Recovery

- **RTO (Recovery Time Objective):** < 30 minutes for primary DB failover
- **RPO (Recovery Point Objective):** < 5 minutes of data loss (Kafka replay + PostgreSQL WAL)
- **Multi-zone deployment:** All services deployed across multiple AZs
- **Backup:** PostgreSQL snapshots daily, WAL archiving to S3
- **DR region:** Read replica in secondary region; failover promotes it to primary

### Performance Optimization

- **Cache warming:** Pre-load seat map cache before on-sale events
- **Connection pooling:** PgBouncer between app and PostgreSQL
- **Prepared statements:** Reuse SQL plans for high-frequency queries
- **Batch operations:** For waitlist processing, batch DB updates
- **Async processing:** Non-critical operations (emails, notifications) via Kafka consumers

## 9. Security & Data Protection

### Authentication
- **JWT-based auth:** Short-lived access tokens (15 min), refresh via refresh token
- **OAuth2:** Optional Google/Apple login for guest booking
- **Session management:** Revocable tokens, device tracking

### Authorization
- **Resource-level access:** Users can only access their own bookings (`user_id` match)
- **Admin endpoints:** Require admin role in JWT or API key
- **Seat ownership:** Only booking owner can transfer/cancel

### Data Encryption
- **In transit:** TLS 1.3 everywhere (HTTPS, internal service mTLS)
- **At rest:** PostgreSQL encryption at rest (AWS RDS), Redis encryption enabled
- **PII minimization:** Store only essential PII (name, email); mask in logs
- **QR codes:** Opaque hash (SHA256), no personal data in QR payload

### Abuse Prevention
- **Rate limiting:** Per-user and per-IP limits on hold/booking endpoints
  - Max 5 holds per user per event
  - Max 10 booking attempts per minute per IP
- **Bot detection:** CAPTCHA on hold endpoint, device fingerprinting
- **Purchase caps:** Max 10 tickets per user per event (prevents scalping)
- **Account verification:** Verified accounts can have higher caps; new accounts limited

### Audit Logging
- **Log all booking operations:** hold, release, purchase, cancel, transfer
- **Include:** user_id, event_id, seat_ids, hold_id, timestamp, outcome
- **Store in immutable log:** Kafka topic or PostgreSQL audit table
- **Retain for 1 year** for fraud investigation

## 10. Observability & Operations

### Metrics

| Category | Metrics |
|----------|---------|
| **Business** | `events_created_total`, `bookings_total`, `bookings_failed_total`, `waitlist_joined_total`, `transfers_total` |
| **Traffic** | `api_requests_total`, `api_request_latency_seconds`, `api_requests_by_status` |
| **Seat service** | `seat_map_cache_hits`, `seat_map_cache_misses`, `hold_requests_total`, `hold_expired_total` |
| **Booking** | `booking_attempts_total`, `booking_successful_total`, `booking_retries_total`, `double_sell_attempts` |
| **Kafka** | `messages_produced_total`, `messages_consumed_total`, `consumer_lag`, `under_replicated_partitions` |

### Logging

- **Structured JSON logs** with correlation ID (request_id) propagated across all services
- **Include:** service_name, request_id, user_id (if available), endpoint, status_code, latency_ms, error_message
- **Centralized:** Send to ELK/EFK stack (Elasticsearch/Loki/Opensearch)
- **Retain:** 30 days hot, 90 days warm, archived to S3

### Distributed Tracing

- **OpenTelemetry** instrumentation across all services
- **Trace context:** propagated via `X-Request-ID` header
- **Visualize:** Traces in Jaeger or AWS X-Ray
- **Key flows:** search → seat map → hold → payment → booking → confirmation

### Alerting

- **Critical:** Double-sell detection, primary DB failover, Kafka ISR breach, payment gateway failures
- **Warning:** High hold expiry rate, cache miss rate > 20%, response latency P99 > 500ms
- **Info:** Waitlist growth, transfer rate, seat map cache hit ratio

### Runbooks

- **On-sale spike:** Scale Redis cluster, increase Kafka partitions, warm seat map cache, add API gateway instances
- **Double-sell detected:** Immediate investigation, freeze affected event, manual review, compensate affected users
- **Hold expiry storm:** Check TTL configuration, verify background job running, increase TTL if needed
- **Payment gateway down:** Circuit breaker activates, queue bookings, notify users of delay, manual reconciliation

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|------------------------|
| **PostgreSQL + Redis split** | PostgreSQL provides ACID guarantees for seat status; Redis provides TTL and sub-ms reads | Single-database with pessimistic locking; NoSQL only (loses transactional guarantees) |
| **Two-phase hold → confirm** | Prevents double-sell while allowing user checkout time | Single-phase booking (no hold); risk of cart abandonment selling seats |
| **TTL-based hold expiry** | Automatic release of abandoned holds; no orphaned locks | Manual release via admin UI; operational overhead, race conditions possible |
| **Saga for payment flow** | Idempotent retries, clear compensation path | 2PC across services; blocks participants, poor microservice fit |
| **Elasticsearch for search** | Full-text faceted search, fast autocomplete | PostgreSQL `LIKE` / `tsvector`; works but slower, less flexible |
| **Stale seat map acceptable** | Offloads DB load during high browse traffic; user experience trade-off | Strong consistency on map; requires DB read every view, doesn't scale |
| **Idempotency key for bookings** | Safe retry after network timeout, no double-charging | No idempotency; user must contact support on retry failure |

### Alternatives Considered

1. **Entirely in Redis (no PostgreSQL):**
   - Pros: Sub-ms everything, simple architecture
   - Cons: No ACID, data loss risk on crash, no complex queries, TTL management fragile for booking state

2. **Distributed locks (Redis or etcd) for seat holding:**
   - Pros: Works across multiple DB instances
   - Cons: Lock expiry vs. holder working race, split-brain potential, added complexity for single-region design

3. **Event sourcing for all state:**
   - Pros: Full audit trail, replayable state, natural saga integration
   - Cons: Overkill for this use case, higher complexity, separate read model needed

4. **No hold period (instant booking):**
   - Pros: Simpler API, no TTL management
   - Cons: Double-sell risk without extreme coordination, poor UX (seats vanish during checkout)

### Bottlenecks & Limitations

- **On-sale hot event:** 50K seats in 30 seconds creates temporary hot partition on PostgreSQL
  - Mitigation: Virtual waiting room, rate limit admittance, shard seats by hash, pre-allocate hold slots
- **Seat map cache staleness:** May show sold seats as available
  - Mitigation: Accept staleness, refresh map on hold attempt, source of truth is DB hold transaction
- **Payment gateway latency:** Can block booking flow
  - Mitigation: Async charge, early hold, user sees "payment pending" status, timeout compensation

### Future Improvements

- **Multi-region active-active:** Replicate data via Change Data Capture (CDC), global DNS routing
- **Dynamic pricing:** Price varies by demand, time-to-event, seat location
- **Mobile ticket wallets:** Apple Passbook / Google Pay integration
- **NFT tickets:** Unique digital ownership, secondary market support
- **AI-powered fraud detection:** Real-time risk scoring on booking attempts

## Interview Summary

### Core Architectural Decisions
1. **PostgreSQL + Redis split:** ACID transactions in PostgreSQL for seat consistency; Redis for TTL and high-performance caching. This cleanly separates strong consistency needs from read-heavy browsing.
2. **Two-phase hold → confirm:** Prevents double-selling while giving users a realistic checkout window. The transactional `UPDATE ... WHERE status = 'free'` pattern is simpler and more reliable than distributed locks.
3. **Saga pattern for payment:** Breaks the booking flow into local transactions with compensating actions. Enables idempotent retries and clear compensation on payment failure.
4. **Stale cache for seat maps:** Accepts a few seconds of staleness to offload DB load during high browse traffic. The booking transaction is always the source of truth.
5. **Elasticsearch for search:** Offloads full-text search from PostgreSQL, provides better relevance and faceting for event discovery.

### Biggest Technical Challenges
- **On-sale concurrency:** Handling 100x traffic spikes without double-selling requires careful rate limiting, virtual waiting rooms, and database partitioning.
- **Hold TTL balancing:** TTL too short → users lose selected seats; TTL too long → seats held too long, reducing availability. The 5-10 minute window balances UX and inventory management.
- **Idempotency:** Ensuring safe retries after network failures without double-charging or double-booking requires careful key management and database constraints.

### Key Trade-offs
- **Consistency vs. availability for seat maps:** Seat maps show eventually consistent data; booking requires strong consistency. This separation avoids the trade-off for the critical path.
- **Complexity vs. correctness:** Two-phase booking adds API complexity but prevents the highest-risk failure mode (double-sell).
- **Simplicity vs. scalability:** A single PostgreSQL database works for moderate scale; sharding and caching are added as needed rather than over-engineering upfront.

### Potential Follow-up Questions
- How would you handle a "flash sale" with 100x demand in the first second?
- What changes if you need to support geo-partitioning for data residency?
- How does the design change for a counted-inventory model (e.g., general admission) instead of identified seats?
- What are the costs of running Kafka vs. a simpler pub/sub system for this workload?
- How would you modify the design for refunds and partial returns?