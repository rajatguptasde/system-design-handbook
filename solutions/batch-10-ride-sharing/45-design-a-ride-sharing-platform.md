# System Design: Design a Ride-Sharing Platform

## 1. Problem Understanding

**Problem Statement:**
Design a real-time ride-sharing platform that connects riders with drivers, handles ride matching, tracks trips in real-time, and supports fare estimation and payment. The system must handle high-frequency location updates from drivers, enable fast geographic matching, and provide reliable trip management.

**Clarifying Questions:**
- What is the expected scale (number of concurrent riders/drivers, trips per day)?
- What is the target matching latency (time from ride request to driver assignment)?
- What geographic coverage is needed (city-level, regional, global)?
- What ride types are supported (standard, premium, shared, scheduled)?
- What are the constraints around surge pricing and dynamic fare adjustment?
- How should the system handle offline drivers, cancelled rides, and no-available-driver scenarios?

**Scope & Assumptions:**
- **In scope:** Rider/driver mobile apps, real-time location tracking, ride request matching, fare estimation, trip lifecycle management, cancellation, basic payment processing, push notifications, geospatial indexing for nearby driver discovery.
- **Out of scope:** Advanced ride types (shared rides with waypoints), driver rating/review system, scheduling rides in advance, complex routing/navigation, multi-modal transportation integration, insurance/liability handling.

**Actors / User Roles:**
- **Rider:** Requests rides, views driver location, tracks trip progress, receives fare estimates, pays for trips
- **Driver:** Publishes location, accepts/denies ride requests, navigates to pickup/dropoff, updates trip status
- **System:** Matches riders with drivers, manages trip state, handles location updates, computes ETAs, processes payments

## 2. Requirements

### Functional Requirements (FR)
- **FR-1:** Rider can request a ride from current location or specified pickup point
- **FR-2:** Driver publishes GPS location periodically (every 5-10 seconds)
- **FR-3:** System matches rider with nearest available driver within max matching latency
- **FR-4:** System provides ETA to rider and driver upon match
- **FR-5:** Rider and driver can track trip progress in real-time
- **FR-6:** Driver can accept/deny ride request; system re-matches if denied
- **FR-7:** Trip status updates: requested → accepted → picked up → in-progress → dropped off → completed
- **FR-8:** Fare estimation based on distance, time, demand, and surge pricing
- **FR-9:** Push notifications for ride acceptance, driver arrival, trip status changes
- **FR-10:** Ride cancellation by either rider or driver with appropriate cleanup

### Non-Functional Requirements (NFR)
- **NFR-1:** Matching latency < 10 seconds from ride request to driver assignment
- **NFR-2:** Location update latency < 2 seconds from driver ping to index update
- **NFR-3:** 99.9% availability for matching service
- **NFR-4:** Strong consistency for active trip state; eventual consistency for driver location pings
- **NFR-5:** Support 6M drivers, 3M active concurrent, 2M ride requests/day peak
- **NFR-6:** Geo-partitioning to handle dense urban areas without hotspots
- **NFR-7:** Idempotent operations for ride requests and cancellations

### Out of Scope
- Driver/rider rating and review system
- Scheduled/advance ride booking
- Multiple vehicle type selection (all rides use standard car model)
- Complex multi-stop routing
- Financial reconciliation and dispute handling
- Insurance and liability management

## 3. Capacity Estimation

### User / Traffic Estimation
- **Total drivers:** 6 million registered
- **Active drivers (online):** 3 million at any given time
- **Total riders:** 20 million registered
- **Daily active riders:** 5 million
- **Ride requests per day:** 2 million (peak hour: 200K)
- **Peak QPS:** ~220 ride requests/sec (steady), spiking to ~2,500/sec during rush hour
- **Location pings per driver per minute:** 1 (5-second interval)
- **Total location pings/sec:** 3M drivers × 12/min ÷ 60 = 600 pings/sec (active drivers)

### Read / Write Ratio
- **Write-heavy:** Location updates dominate (600 pings/sec + rider location checks)
- **Read-heavy:** Trip tracking, matching queries, ETA lookups
- **Write-to-read ratio:** ~1:5 (each location ping leads to ~5 matching reads)

### Storage Estimation
- **Ride data per ride:** ~500 bytes (ID, rider/driver IDs, status, timestamps, locations)
- **Daily ride data:** 2M rides × 500 bytes = 1 GB/day
- **Monthly ride data:** ~30 GB
- **Driver location history (30-day retention):** 3M drivers × 1440 pings/day × 50 bytes = 2.16 GB
- **Total storage (30 days):** ~60 GB for active data

### Bandwidth Estimation
- **Location ping egress:** 3M drivers × 110 bytes/ping × 12/min × 60/min × 24 hours ≈ 285 GB/day
- **Ride request/response:** 2M rides/day × 1 KB = 2 GB/day
- **Push notifications:** ~500K notifications/day × 500 bytes = 250 MB/day

### Key Observations
- Location pings (600 pings/sec) are manageable but require in-memory geo indexing
- Matching QPS (220 req/sec steady, 2,500 peak) fits comfortably in modern services
- Geo-partitioning is critical to avoid hotspots in dense urban areas
- 30-day location history at ~2.16 GB is modest; can be pruned aggressively

## 4. API Design

### Core API Endpoints

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| `POST` | `/ride/request` | Rider requests a ride from pickup location | JWT |
| `POST` | `/ride/{id}/cancel` | Cancel an active ride | JWT |
| `GET` | `/ride/{id}` | Get ride status and details | JWT |
| `GET` | `/ride/{id}/eta` | Get current ETA for ride | — |
| `POST` | `/driver/location` | Update driver GPS location | JWT + API Key |
| `GET` | `/driver/{id}/status` | Get driver online/offline status | — |
| `POST` | `/ride/{id}/accept` | Driver accepts ride request | JWT |
| `POST` | `/ride/{id}/reject` | Driver rejects ride request | JWT |
| `GET` | `/ride/{id}/location` | Get current trip location (real-time) | JWT |
| `POST` | `/ride/{id}/status` | Update trip status (picked up, dropped off) | JWT |

### Request/Response Models

**Request Ride:**
```json
POST /ride/request
{
  "riderId": "r123",
  "pickupLat": 37.7749,
  "pickupLng": -122.4194,
  "dropoffLat": 34.0522,
  "dropoffLng": -118.2437"
}
```

**Response:**
```json
{
  "rideId": "r456",
  "driverId": "d789",
  "etaMinutes": 4,
  "estimatedFare": 25.50,
  "driverETAMinutes": 3,
  "status": "matched"
}
```

**Update Driver Location:**
```json
POST /driver/location
{
  "driverId": "d789",
  "lat": 37.7849,
  "lng": -122.4094"
}
```

**Response:** `202 Accepted`

**Get Ride Status:**
```json
GET /ride/{id}
{
  "rideId": "r456",
  "status": "accepted",
  "driverName": "John D.",
  "driverETA": 3,
  "riderETA": 5,
  "currentLocation": {"lat": 37.78, "lng": -122.41},
  "tripPhase": "en_route"
}
```

### Authentication / Authorization
- **JWT** issued upon login, passed in `Authorization: Bearer <token>` header
- **Rider:** Can only access their own rides (`/ride/{id}` requires riderId match)
- **Driver:** Can only access their own location/status
- **API Gateway** validates JWT and enforces rate limiting (100 req/min per client)

### Pagination / Filtering
- Not applicable for core ride-sharing endpoints
- Fleet query endpoints (list nearby drivers) use geospatial filtering with max distance

### Idempotency
- `POST /ride/request` is idempotent with a client-generated `requestId`; duplicate requests with same `requestId` return the same ride assignment
- `POST /ride/{id}/cancel` is idempotent; second cancel on already-cancelled ride returns 200 with no side effects

### Error Handling
| Error | Code | Meaning | Retry |
|-------|------|---------|-------|
| `VALIDATION_ERROR` | 400 | Missing/invalid fields | No |
| `UNAUTHORIZED` | 401 | Invalid/missing JWT | No |
| `FORBIDDEN` | 403 | Rider trying to access another's ride | No |
| `NOT_FOUND` | 404 | Ride not found or expired | No |
| `CONFLICT` | 409 | Ride already accepted/cancelled | Yes (backoff) |
| `TOO_MANY_REQUESTS` | 429 | Rate limit exceeded | Yes |
| `INTERNAL_ERROR` | 500 | Server error | Yes (idempotent) |

## 5. Data Model & Database Design

### Core Entities & Relationships
- **Rider:** `id`, `name`, `email`, `phone`, `profile`, `credit/wallet balance`
- **Driver:** `id`, `name`, `email`, `phone`, `status` (online/offline/in_ride), `vehicle_info`, `current_location`
- **Ride:** `id`, `rider_id`, `driver_id`, `status`, `pickup`, `dropoff`, `eta`, `fare`, `created_at`, `completed_at`
- **Location:** `id`, `entity_type` (rider/driver), `entity_id`, `lat`, `lng`, `timestamp`, `geohash`

### Database Selection
| Store | Purpose | Justification |
|-------|---------|---------------|
| **PostgreSQL** | Primary data (rides, riders, drivers) | ACID transactions, complex queries, reporting, established ecosystem |
| **Redis (Geo)** | Driver location index, active ride state | Sub-millisecond geo queries, geohash indexing, pub/sub for location updates |
| **Kafka** | Event streaming (location updates, ride events, matching) | High-throughput streams, decoupling, replayability, fault tolerance |
| **Cassandra** (optional) | Historical location data, scalable writes | Write-optimized, no single point of failure, long-term retention |

### Schema Design

**PostgreSQL - Ride Table:**
```sql
CREATE TABLE rides (
    id UUID PRIMARY KEY,
    rider_id UUID NOT NULL,
    driver_id UUID,
    status VARCHAR(20) NOT NULL, -- requested, accepted, picked_up, in_progress, completed, cancelled
    pickup_lat DOUBLE PRECISION NOT NULL,
    pickup_lng DOUBLE PRECISION NOT NULL,
    dropoff_lat DOUBLE PRECISION,
    dropoff_lng DOUBLE PRECISION,
    eta_minutes INTEGER,
    fare_cents INTEGER,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    completed_at TIMESTAMP,
    CONSTRAINT valid_status CHECK (status IN ('requested','accepted','picked_up','in_progress','completed','cancelled')),
    CONSTRAINT fk_rider FOREIGN KEY (rider_id) REFERENCES riders(id),
    CONSTRAINT fk_driver FOREIGN KEY (driver_id) REFERENCES drivers(id)
);
```

**PostgreSQL - Driver Table:**
```sql
CREATE TABLE drivers (
    id UUID PRIMARY KEY,
    name VARCHAR(100),
    status VARCHAR(20) NOT NULL DEFAULT 'offline',
    current_lat DOUBLE PRECISION,
    current_lng DOUBLE PRECISION,
    last_ping_at TIMESTAMP,
    CONSTRAINT valid_status CHECK (status IN ('online','offline','in_ride'))
);
```

**Redis - Geo Location Index:**
- Key: `drivers:geo`
- Type: Redis GEO (supports GEOADD, GEODIST, GEORADIUS)
- Members: `driver:<driver_id>` with longitude and latitude
- Operations:
  - `GEOADD drivers:geo <lng> <lat> driver:<id>` — add/update driver location
  - `GEODIST drivers:geo driver:<id1> driver:<id2>` — distance between two drivers
  - `GEORADIUS drivers:geo <center_lat> <center_lng> <radius_km> WITHCOORD WITHDIST` — find drivers within radius

**Kafka Topics:**
- `driver-locations` — driver GPS pings (key: driver_id, value: {lat, lng, timestamp})
- `ride-requests` — new ride requests (key: region/geohash, value: {rider_id, pickup, dropoff, timestamp})
- `ride-matches` — ride assignments (key: ride_id, value: {driver_id, matched_at})
- `ride-status-changes` — trip status updates (key: ride_id, value: {status, timestamp})

### Indexing Strategy
- **PostgreSQL:** Primary key on `rides.id`, `drivers.id`; secondary index on `rides.status`, `rides.created_at`; GiST index on `rides.pickup_lat/lon` for spatial queries
- **Redis GEO:** Native geohash indexing; `GEORADIUS` uses encoded geohash prefix for fast radius queries
- **Kafka:** Partitioning by geohash prefix ensures spatially close requests go to same partition for local matching

### Partitioning / Sharding
- **PostgreSQL:** Shard by `rider_id % N` or use geographic sharding (e.g., US-East, US-West, EU, APAC) for multi-region deployment
- **Redis:** Geo data automatically distributed across shards; use consistent hashing for Redis cluster
- **Kafka:** Partition by `geohash_prefix(ride_request)` to co-locate matching logic; 12-24 partitions for parallelism

### Data Lifecycle
- **Ride retention:** 90 days after completion for dispute resolution, then archived
- **Location data:** 30-day retention for active trips; 24-hour ephemeral ping for matching, then purge
- **Ride receipts:** Stored permanently with payment gateway records

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    RiderApp[Rider Mobile App] -->|Ride Request| APIGW[API Gateway]
    DriverApp[Driver Mobile App] -->|Location Pings| APIGW
    APIGW -->|Auth + Rate Limit| RideSvc[Ride Service]
    APIGW -->|Auth + Rate Limit| LocSvc[Location Service]
    RideSvc -->|Query Geo Index| RedisGeo[(Redis Geo)]
    RideSvc -->|Read/Write| PostgreSQL[(PostgreSQL)]
    RideSvc -->|Publish| Kafka[Kafka Cluster]
    LocSvc -->|Publish| Kafka
    Kafka -->|Consume| MatchSvc[Matching Service]
    MatchSvc -->|Query Geo Index| RedisGeo
    MatchSvc -->|Update Ride| PostgreSQL
    MatchSvc -->|Publish| Kafka
    TripSvc[Trip Service] -->|Track Status| PostgreSQL
    TripSvc -->|Send Notifications| NotifySvc[Notification Service]
    NotifySvc -->|Push| APNs[Apple Push]
    NotifySvc -->|Push| FCM[Firebase Cloud Messaging]
    CloudWatch[CloudWatch / Prometheus] -->|Metrics| RideSvc
    CloudWatch -->|Metrics| MatchSvc
    XRay[X-Ray] -->|Tracing| RideSvc
    XRay -->|Tracing| MatchSvc
```

### Architecture Diagram (AWS-Specific)

```mermaid
graph TB
    Client[Client Mobile Apps] -->|HTTPS + WebSocket| ALB[Application Load Balancer]
    ALB -->|Route + Auth| APIGW[API Gateway (REST/WebSocket)]
    APIGW -->|Lambda Functions| ECS[ECS Fargate Service]
    APIGW -->|Lambda Functions| Auth[Cognito User Pool]
    ECS -->|Read/Write| Aurora[(Aurora PostgreSQL)]
    ECS -->|Geo Queries| ElastiCache[(ElastiCache Redis - Geo)]
    ECS -->|Publish Events| MSK[MSK (Kafka-compatible)]
    ECS -->|Publish Events| Kinesis[Kinesis Data Streams]
    MSK -->|Consume| MatchSvc[Matching Service (ECS Fargate)]
    Kinesis -->|Consume| RealTimeProc[Real-time Processing]
    ElastiCache -->|GEORADIUS| MatchSvc
    RealTimeProc -->|Update Ride| Aurora
    RealTimeProc -->|Notifications| SNS[SNS Topic]
    SNS -->|Push| APNs/FCM
    CloudWatch[CloudWatch] -->|Metrics + Logs| ECS
    XRay[Tracing] -->|Segments| ECS
    S3[(S3)] -->|Static assets + Ride receipts| ECS
    Route53[Route 53] -->|DNS + Health checks| ALB
```

### Component Responsibilities
- **API Gateway (ALB + APIGW):** TLS termination, request validation, JWT auth, rate limiting (100 req/min), WebSocket support for real-time updates
- **ECS Fargate Service:** Stateless compute for ride service, matching service, location service; auto-scales based on CPU/memory/Kafka lag
- **Aurora PostgreSQL:** Primary data store for rides, drivers, riders; multi-AZ with read replicas for scaling reads
- **ElastiCache Redis (Geo):** In-memory driver location index with GEOADD/GEORADIUS; pub/sub for location update propagation
- **MSK (Kafka):** Event backbone for location updates, ride requests, matching results, trip status changes; 3-replica clusters across AZs
- **Kinesis:** Real-time data ingestion for high-frequency location pings; pre-shard based on expected ping rate
- **Elasticsearch** (optional): Search for rider destinations, driver ratings, fare history
- **SNS:** Fan-out push notifications to APNs/FCM for rider and driver mobile apps
- **CloudWatch + X-Ray:** Monitoring, alerting, distributed tracing across services

### Communication Patterns
- **Synchronous (HTTP/HTTPS):** Ride requests, ride status queries, driver location updates, trip status updates
- **Asynchronous (Kafka/Kinesis):** Location pings → matching service, ride requests → matching, match results → trip service, status changes → notifications
- **WebSocket (optional):** Real-time trip tracking; maintained connection between rider app and trip service for location pushes
- **Pub/Sub (Redis):** Location update propagation to all matching service instances

### Request/Data Flow: Request Ride Workflow
1. Rider opens app and taps "Request Ride"
2. Rider app sends `POST /ride/request` to API Gateway with pickup/dropoff coordinates
3. API Gateway validates JWT, rate-limits, and routes to Ride Service
4. Ride Service publishes ride request to Kafka topic `ride-requests` (key: geohash prefix)
5. Matching Service consumes from `ride-requests`, queries Redis GEO for drivers within 3km
6. Matching Service selects best driver (considering rating, vehicle type, acceptance rate)
7. Matching Service sends notification to driver via SNS/FCM/APNs
8. Driver app receives notification and taps "Accept"
9. Driver app sends `POST /ride/{id}/accept`; Ride Service atomically updates ride with driver_id and sets status to `accepted`
10. Ride Service publishes `ride-matched` event to Kafka
11. Trip Service consumes match event, establishes WebSocket connection for real-time tracking
12. Rider and driver both receive "Driver accepted" / "Rider picked up" notifications
13. Throughout trip: location pings via WebSocket or periodic Kafka updates; ETA recalculated every minute

## 7. Deep Dives & Critical Workflows

### Core Workflow Deep Dive: Request Ride → Match → Track

**Step 1: Ride Request**
- Rider app sends request to API Gateway with GPS coordinates
- API Gateway validates and forwards to Ride Service
- Ride Service creates ride record in PostgreSQL with status `requested`
- Ride Service publishes to Kafka `ride-requests` topic

**Step 2: Matching**
- Matching Service consumes from `ride-requests` (partitioned by geohash prefix)
- Queries Redis GEO: `GEORADIUS drivers:geo <pickup_lat> <pickup_lng> 5 km WITHCOORD WITHDIST`
- Filters drivers by: `status == online`, acceptance rate > 80%, no active ride
- Sorts by: shortest distance, highest rating, recent activity
- Selects top driver, reserves via Redis SET: `SET driver:<id> ride:<ride_id> EX 5m`
- Publishes `ride-matches` event with `ride_id` and `driver_id`

**Step 3: Driver Acceptance**
- Driver app receives push notification via SNS/FCM/APNs
- Driver taps "Accept"; app sends `POST /ride/{id}/accept`
- Ride Service verifies ride is still `requested` and driver is reserved
- Ride Service updates ride status to `accepted`, records `accepted_at` timestamp
- Ride Service releases Redis reservation (`DEL driver:<id> reservation`)
- Ride Service publishes `ride-accepted` event

**Step 4: Trip Tracking**
- Trip Service consumes `ride-accepted`, establishes real-time tracking
- Driver's app shares GPS via WebSocket or periodic Kafka location pings
- Rider app receives location updates through long-polling or WebSocket
- ETA recalculated every minute using distance to dropoff + traffic data
- Trip status auto-advances: `picked_up` → `in_progress` → `completed`

**Step 5: Trip Completion**
- Driver marks "Dropped off" via app
- Trip Service updates status to `completed`, calculates final fare
- Ride Service stores fare in PostgreSQL, charges payment method
- Ride Service publishes `ride-completed` event
- Notification Service sends receipt to rider, rating request to both parties

### Concurrency Handling
- **Atomic ride booking:** Redis `SET driver_id True EX 5m` ensures only one ride request per driver at a time; if driver doesn't accept within 5m, reservation expires and re-matching occurs
- **Idempotent ride requests:** Client-generated `requestId` ensures duplicate requests are deduped; Ride Service checks for existing `requestId` before creating new match
- **PostgreSQL transactions:** Ride status updates use `SELECT ... FOR UPDATE` with row-level locking to prevent concurrent status changes
- **Kafka at-least-once delivery:** Guarantees event processing; idempotent consumers handle re-delivery safely

### Consistency Model
- **Driver locations:** Eventual consistency; latest ping wins, old pings superseded; acceptable because matching uses "best available" not "exact"
- **Active ride state:** Strong consistency via PostgreSQL transactions; ride status is single source of truth
- **Matching results:** At-least-once from Kafka; idempotent consumer ensures no double-booking
- **Trip tracking:** Strong consistency for current status; location updates are best-effort

### Caching Strategy
- **Redis GEO:** Cache driver locations with 5-second TTL; GEOADD on each ping refreshes TTL; stale drivers auto-removed
- **Ride metadata:** Frequently accessed ride data cached in Redis (TTL = ride duration + 5m) for fast status lookups
- **Fare estimates:** Pre-computed and cached per geohash × time-of-day; invalidated when surge pricing triggers
- **Matching results:** Cache top-3 driver candidates per geohash cell for 10 seconds to reduce re-computation on rapid re-matches

### Asynchronous Processing
- **Location pings:** Drivers → Location Service → Kafka `driver-locations` → Matching Service consumes and updates Redis GEO
- **Ride requests:** Rider → API → Kafka `ride-requests` → Matching Service → driver notification
- **Trip status changes:** Driver app → API → Kafka `ride-status-changes` → Trip Service → rider/driver notifications
- **Dead-letter queue:** Kafka DLQ for failed matching or notification deliveries; retry with exponential backoff

### Failure Scenarios
| Failure | Impact | Mitigation |
|---------|--------|-----------|
| Driver ping lag | Stale location, suboptimal match | 5-second TTL on Redis GEO; re-match if no driver found within 10s |
| No drivers available | Ride request times out | Queue request, retry matching every 30s; notify rider of delay |
| Matching service crash | Unmatched requests | Kafka retains events; matching service restarts and processes pending |
| Redis GEO outage | Fallback to full scan | Use PostgreSQL spatial query (slower); degrade matching latency |
| Kafka partition leader loss | Delayed event processing | ISR (in-sync replicas) handles failover; 30s max disruption |
| Driver accepts then disconnects | Orphaned ride | 5m Redis reservation auto-expires; re-match with next best driver |
| Surge pricing spike | Sudden fare increase | Cache invalidation + re-computation; notify rider before confirmation |

### Bottleneck Analysis
- **Hot geo cells:** Downtown areas may have many drivers in one geohash cell → use adaptive cell sizing (smaller geohash prefix in dense areas) or split matching service instances by region
- **Kafka consumer lag:** High ping rate → increase partition count (12-24); scale matching service instances based on consumer lag metrics
- **Redis GEO memory:** Millions of driver entries → use Redis Cluster with hash slots; 16GB memory typical for 500K concurrent drivers
- **Aurora write throughput:** Ride inserts + status updates → use write replicas for read-heavy operations; batch writes where possible

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
- **Application layer (ECS Fargate):** Auto-scaling based on CPU, memory, and Kafka consumer lag; add instances to handle 2x traffic increase
- **Redis GEO:** Scale out via Redis Cluster; add shards to accommodate more driver entries; GEO operations remain O(1)
- **Kafka:** Add partitions to increase parallelism; add brokers to increase throughput; consumer groups scale linearly
- **Aurora PostgreSQL:** Add read replicas (up to 15) to offload read traffic; writer scale-up via larger instance if needed

### Load Balancing
- **API Gateway (ALB):** Distributes HTTP/HTTPS traffic across ECS Fargate instances; health checks replace unhealthy targets
- **Kafka:** Round-robin partition assignment; sticky sessions via consumer group offset management
- **Redis Cluster:** Hash slot routing; client libraries handle redirect on topology changes

### Fault Tolerance
- **Multi-AZ deployment:** All services deployed across 3 AZs; Aurora has automatic failover; Redis Cluster replicates across AZs
- **Circuit breakers:** Hystrix/Resilience4j patterns around external calls (mapping service, payment gateway)
- **Graceful degradation:** If matching service unavailable, ride requests queued; ETA estimates from cached data
- **Health endpoints:** `/healthz` for each service; ALB deregisters unhealthy instances

### Availability & Disaster Recovery
- **RTO (Recovery Time Objective):** < 30 minutes for full system recovery
- **RPO (Recovery Point Objective):** < 5 minutes of data loss (Kafka retention + Aurora write-ahead log)
- **Multi-region:** Deploy to 2 regions (us-east-1, us-west-2); Route 53 health-based routing; cross-region Kafka mirroring
- **Backup:** Aurora snapshots daily; Redis RDB snapshots every hour; S3 backup of ride receipts
- **Failover:** Read replicas promoted to writer on primary outage; new Redis Cluster spun up in failover region

### Performance Optimization
- **Latency targets:** Matching < 10s, location update < 2s, ETA < 1s stale
- **Connection pooling:** PgBouncer between ECS and Aurora; Redis connection pooling
- **Batch operations:** Group location pings per batch interval (5s) for Redis GEO updates
- **Prepared statements:** Reuse PostgreSQL plans; reduce parse overhead
- **Edge caching:** Static assets via CloudFront; fare estimates cached at edge for common routes

## 9. Security & Data Protection

### Authentication
- **JWT** issued by Cognito User Pool upon mobile login; token includes `sub` (user ID), `role` (rider/driver), `exp` (12h validity)
- **API Gateway** validates JWT signature and claims on every request; rejects if expired or wrong role
- **Refresh flow:** Mobile apps refresh tokens via silent API call using refresh_token grant; revoked on logout

### Authorization
- **Rider can:** Access only their own rides (`/ride/{id}` requires rider_id match in JWT or ride record)
- **Driver can:** Access only their own location/status; accept/reject rides assigned to them
- **Role-based access:** API Gateway enforces `rider` vs `driver` role separation; admin endpoints require separate admin token

### Data Encryption
- **In transit:** TLS 1.3 everywhere (API Gateway, internal service communication via Service Mesh or mutual TLS)
- **At rest:** 
  - Aurora PostgreSQL: AES-256 encryption at rest (RDS feature)
  - Redis: Transparent encryption at rest (Redis Enterprise feature)
  - Kafka: Disk encryption via AWS KMS; enable SSL for inter-broker communication
  - S3: SSE-KMS for ride receipt storage

### PII / Sensitive Data
- **Minimize PII:** Store only rider/driver IDs; never expose full phone/email in API responses
- **Masking:** Partial masking of phone numbers in rider/driver profiles (`(415) 555-01**`)
- **Retention:** Location data purged after 30 days; ride history kept 90 days per policy
- **Access restrictions:** All data access logged; query audit logs retained 1 year

### Abuse Prevention
- **Rate limiting:** API Gateway: 100 req/min per JWT, 1000 req/min per IP; burst allowed for legitimate traffic
- **Trip cancellation limits:** Max 3 cancellations/hour per rider; flag accounts for suspicious patterns
- **Driver verification:** Background checks, document verification before onboarding; geofence enforcement for location pings
- **Fake ride detection:** Rate of requests, impossible pickup/dropoff patterns, anomalous ETA calculations

### Audit Logging
- **Log structure:** JSON structured logs with correlation ID, service name, endpoint, user ID, outcome
- **Events logged:** Ride requests, matches, cancellations, status changes, location pings, fare calculations, payment attempts
- **Retention:** 1 year in CloudWatch Logs; archived to S3 for compliance
- **Access:** Read-only for ops team; PII redaction enabled for privacy

## 10. Observability & Operations

### Metrics
| Category | Metric | Description |
|----------|--------|-------------|
| **Business** | `ride_requests_total` | Total ride requests per minute |
| | `matches_successful_total` | Successful rider-driver matches |
| | `matching_latency_seconds` | Time from request to match |
| | `active_rides` | Currently in-progress trips |
| | `surge_percentage` | Current surge multiplier |
| **Infrastructure** | `cpu_utilization_percent` | ECS service CPU |
| | `memory_utilization_percent` | ECS service memory |
| | `kafka_consumer_lag` | Lag in matching service consumers |
| | `redis_geo_entries` | Active drivers in geo index |
| | `aurora_write_lag` | Replica lag behind writer |
| **Quality** | `ride_cancellation_rate` | Cancellations / total rides |
| | `average_eta_error` | |estimated - actual| minutes |
| | `push_delivery_success_rate` | Notifications delivered / sent |

### Logging
- **Structured JSON logs** from all services; include `correlation_id` (ride_id) for end-to-end tracing
- **Key log fields:** service name, endpoint/method, request status, response time, error type, user_id (redacted), ride_id
- **Log correlation:** Ride-level correlation across all services; same `ride_id` propagates through Kafka, PostgreSQL, Redis
- **Centralized logging:** CloudWatch Logs; log groups per service; retention policies per group

### Distributed Tracing
- **X-Ray** enabled across all ECS services; trace IDs propagated via HTTP headers and Kafka metadata
- **Trace coverage:** Ride request → matching → trip → notification end-to-end
- **Service map:** Automatic X-Ray service map shows request flow; identify latency hotspots
- **Subsegments:** Instrument Redis GEO ops, PostgreSQL queries, SNS publishes for detailed profiling

### Alerting
| Alert | Condition | Severity |
|-------|-----------|----------|
| `MatchingLatencyHigh` | `matching_latency_seconds` P95 > 15s | Critical |
| `NoDriversAvailable` | Ride requests waiting > 2min without match | Warning |
| `RedisGeoDown` | Redis GEO cluster health check failure | Critical |
| `KafkaLagHigh` | Consumer lag > 5000 events | Warning |
| `AuroraReplicaLag` | Write lag > 5s | Warning |
| `PushDeliveryFail` | SNS delivery success rate < 95% | Warning |
| `TripStuck` | No location update > 5min for active ride | Critical |

### Operational Recovery
- **Runbooks:** Documented procedures for common incidents (matching service crash, Redis failover, Kafka partition loss)
- **Incident response:** On-call rotation; PagerDuty alerts for critical alerts; 30-minute initial response SLA
- **Chaos testing:** Regular Netflix Simian Army-style tests; kill Redis GEO node, Kafka broker, ensure failover
- **Disaster recovery drill:** Quarterly multi-region failover test; verify RTO/RPO targets met

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|------------------------|
| **Redis GEO over PostgreSQL spatial** | Sub-millisecond driver lookup vs 50-100ms DB query; handles 600 pings/sec write rate | PostGIS in PostgreSQL; simpler but higher latency; H3 quadtree index |
| **Kafka for event backbone** | High-throughput, durable, replayable stream; decouples components | SNS/RabbitMQ; simpler but lower throughput, no replay, less fault-tolerant |
| **Geo-partitioned Kafka topics** | Co-locates matching logic with spatial data; reduces cross-region latency | Single global topic; easier setup but hot partitions in dense areas |
| **Strong consistency for ride state, eventual for locations** | Ride status must be authoritative; location pings are ephemeral and frequent | Full strong consistency everywhere; higher cost, lower write throughput |
| **Redis SET reservation for atomic booking** | Simple, reliable driver reservation with TTL auto-cleanup | Distributed lock with Zookeeper/etcd; more overhead, higher latency |
| **ECS Fargate over Kubernetes** | Serverless, no cluster management; auto-scales per-request; lower ops overhead | Kubernetes; more control but higher ops complexity, node management |
| **Aurora PostgreSQL over DynamoDB** | ACID transactions, complex queries, familiar SQL ecosystem; better for ride state | DynamoDB with DAX; lower latency but eventual consistency, more expensive at scale |

### Alternatives Considered

1. **H3 indexing vs Geohash vs S2 Cells**
   - **Chosen:** Geohash (Redis GEO native support, simple, sufficient precision)
   - **Rejected:** H3 (complex, overkill for 5km matching); S2 (Google-centric, less community support)

2. **Matching algorithm: nearest-driver vs optimization-based**
   - **Chosen:** Nearest available driver (fast, predictable latency)
   - **Rejected:** Optimization (minimize wait time + detour + ratings); better quality but 2-3x latency

3. **Push notification via SNS vs direct APNs/FCM integration**
   - **Chosen:** SNS fan-out (simpler, unified API for both iOS and Android)
   - **Rejected:** Direct APNs/FCM; more code, separate iOS/Android infrastructure

4. **WebSocket vs long-polling for real-time tracking**
   - **Chosen:** WebSocket (lower latency, full-duplex; modern mobile apps support it)
   - **Rejected:** Long-polling; simpler fallback but higher latency and connection overhead

### Bottlenecks & Limitations
- **Peak rush hour:** 2,500 ride requests/sec + 600 location pings/sec → may overwhelm matching service; mitigated by auto-scaling and geo-partitioning
- **Dense urban hotspots:** 100+ drivers within 1km radius → adaptive geohash cell size; multiple matching service instances per region
- **Driver churn:** Drivers going offline mid-match → Redis reservation auto-expires (5m); re-match with next driver
- **Surge pricing computation:** Real-time demand/supply calculation → cached per geohash × 15-min interval; slight staleness acceptable
- **Cross-region rides:** Rider/driver in different regions → limited to same-region matching; inter-region matching rare, can be deferred

### Future Improvements
- **H3 integration:** Replace geohash with H3 for better multi-scale spatial indexing; improved dense-area handling
- **Predictive matching:** ML model to predict driver availability and rider demand patterns; pre-compute candidate drivers
- **Shared rides:** Support multi-passenger rides with waypoint optimization; more complex matching algorithm
- **Dynamic geohash sizing:** Adapt geohash precision based on driver density in real-time; automatic cell splitting/merging
- **Edge matching:** Deploy matching service closer to clients via edge computing; reduce matching latency to < 3s

## Interview Summary

### Core Architectural Decisions (3-5 most important)

1. **Redis GEO for real-time driver locations** — Enables sub-millisecond proximity queries for matching, handles high-frequency location pings (600 pings/sec) without database bottleneck. Geohash encoding leverages native Redis GEO commands (GEOADD, GEORADIUS) for efficient spatial indexing.

2. **Kafka event backbone for decoupling** — Provides durable, replayable stream for location updates, ride requests, and trip events. Loosely couples services (location, matching, trip, notification) and enables fault tolerance with at-least-once delivery and consumer group scaling.

3. **Geo-partitioned Kafka topics + Redis Cluster** — Prevents hotspots in dense urban areas by co-locating matching logic with spatial data. Scales horizontally; 12-24 Kafka partitions and Redis Cluster shards accommodate growth to millions of concurrent drivers.

4. **Strong consistency for ride state, eventual for locations** — Ride status (accepted, in-progress, completed) uses PostgreSQL transactions for authoritative state; driver locations use eventual consistency with 5-second TTL, accepting minor staleness for matching purposes.

5. **Redis SET-based atomic ride booking** — Simple, reliable driver reservation with TTL auto-cleanup. `SET driver_id True EX 5m` ensures one request per driver at a time; expired reservations enable automatic re-matching without manual cleanup.

### Biggest Technical Challenges

1. **High-frequency location management** — 600+ driver location pings/second requiring real-time index updates without overwhelming the system. Solution: Redis GEO with 5-second TTL, Kafka stream for decoupling, batch processing.

2. **Geo-hotspot handling** — Downtown areas concentrate many drivers in single geohash cells, causing uneven matching load. Solution: Adaptive geohash cell sizing, geographic sharding of matching service instances, multiple Redis Cluster shards.

3. **Matching latency under load** — Must deliver < 10s matching even during rush hour (2,500 req/sec). Solution: Auto-scaling ECS Fargate, partitioned Kafka consumers, pre-warmed driver candidate caches in Redis.

4. **Idempotent atomic booking** — Ensuring no driver receives multiple ride requests simultaneously, and ride requests are deduped. Solution: Redis SET with TTL for reservations, client-generated requestId for dedup, PostgreSQL row-level locking for state updates.

5. **Multi-region deployment** — Supporting riders and drivers across geographic regions with data locality and low latency. Solution: Route 53 health-based DNS routing, regional Aurora clusters, cross-region Kafka mirroring, inter-region ride queuing for overflow.

### Key Trade-offs

1. **Matching speed vs. optimality** — Nearest-driver matching is fast (sub-second) but may result in longer wait times or detours; optimization-based matching improves quality but increases latency 2-3x. Chose speed for real-time experience.

2. **Consistency vs. availability** — Strong consistency for ride state ensures correctness but limits availability during partitions; eventual consistency for locations accepts staleness for higher availability. Chose pragmatic balance per CAP theorem.

3. **Feature richness vs. complexity** — Full feature set (shared rides, advance booking, multiple vehicle types) increases matching complexity and latency. Launched with core features first; iterate with advanced features.

4. **Operational overhead vs. managed services** — Self-managed Redis/Kafka gives full control but requires ops expertise; managed (ElastiCache/MKS) reduces overhead but increases cost and potential vendor lock-in. Chose managed AWS services for this design.

5. **Real-time tracking cost vs. alternative** — WebSocket connections for live tracking consume connection resources; long-polling is simpler but higher latency. Chose WebSocket for superior rider experience with fallback options.

### Potential Follow-up Questions

1. **How would you handle surge pricing computation?** — Real-time demand/supply ratio per geohash × time-of-day; cached with 15-min TTL; recompute on threshold crossing; notify rider before confirmation.

2. **What if a driver accepts a ride but then becomes unavailable en route?** — 5-minute Redis reservation auto-expires; passenger sees "driver unavailable" and re-matching occurs; trip cancellation with refund per policy.

3. **How do you ensure location data privacy?** — Anonymized geohash storage; no raw GPS persisted beyond 30 days; optional opt-out for location sharing; all access logged and audited.

4. **How would you scale to 10M concurrent drivers?** — Redis Cluster sharding; increase Kafka partitions; horizontal matching service scaling; geographic region partitioning; consider specialized spatial databases (Cassandra, Elasticsearch).

5. **What's your approach to handling ride cancellations and refunds?** — Rider can cancel anytime before driver acceptance; after acceptance, partial refund per cancellation reason; fare calculation stored in PostgreSQL; refund processed via payment gateway with idempotency key.

6. **How would you implement scheduled/advance ride booking?** — Separate "scheduled ride" state in PostgreSQL; matching service considers scheduled rides with time-windowed geohash queries; notification sent 15 min before pickup; driver availability checked at request time.

7. **How would you add electric vehicle / charging support?** — Driver profile includes EV flag and battery level; matching considers charging stations as waypoints; routing service integrates with charging network API; battery-level alerts to rider if detour needed.

8. **How would you support tipping and additional payments?** — Optional tip amount in ride request API; stored in ride record; paid via same payment method post-tip; driver receives 100% of tip; audit log for tax purposes.