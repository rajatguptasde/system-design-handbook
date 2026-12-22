# System Design: Ride Dispatch Matching Engine

## 1. Problem Understanding

### Problem Statement
Design a real-time ride dispatch matching engine that connects riders with nearby drivers, handles millions of concurrent location updates, matches supply to demand within seconds, and provides live trip tracking. The system must operate at Uber/Lyft scale with sub-second matching latency, high availability during peak hours, and graceful degradation during demand surges.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What is the geographic scope? | Global, multi-region (start with major metros, expand to 100+ cities) |
| What matching algorithm? | Nearest available driver with business rules (rating, vehicle type, acceptance rate) |
| How are driver locations updated? | Drivers push GPS coordinates every 3-5 seconds via persistent WebSocket |
| What happens when no driver accepts? | Expand search radius, surge pricing, re-queue request |
| Is pre-scheduling in scope? | Out of scope for MVP; focus on on-demand dispatch |
| What is the target match latency? | P99 < 2 seconds from request to driver notification |
| How are payments handled? | Out of scope; integrate with external payment gateway via async events |

### Scope & Assumptions
**In Scope:**
- Real-time driver location ingestion (3-5 sec intervals)
- Rider request intake and matching
- Driver-rider assignment with distributed locking
- Live trip tracking via WebSocket
- Surge pricing computation
- Multi-region deployment with geo-routing

**Out of Scope:**
- Payment processing (handled by separate service)
- Driver/rider onboarding and KYC
- Rating and review system
- Scheduled rides
- Multi-stop trips
- Driver earnings and payouts

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| Rider | Requests rides, tracks driver, cancels |
| Driver | Publishes location, accepts/rejects requests, updates trip status |
| Dispatch Engine | Core matching logic, supply-demand balancing |
| Operations Team | Monitors surge, driver supply, system health |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Driver publishes location every 3-5 seconds | P0 |
| FR2 | Rider requests ride with pickup/dropoff locations | P0 |
| FR3 | System matches rider to nearest available driver within 2s P99 | P0 |
| FR4 | Driver receives ride request, accepts or rejects within 15s | P0 |
| FR5 | Both parties see real-time location during trip | P0 |
| FR6 | Rider/Driver can cancel before pickup | P0 |
| FR7 | Surge pricing activates when demand > supply in a zone | P1 |
| FR8 | ETA computation for pickup and dropoff | P1 |
| FR9 | Multi-region failover and geo-routing | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | Match latency (request → driver notification) | P99 < 2s |
| NFR2 | Location update ingestion throughput | 500K writes/sec |
| NFR3 | Availability | 99.99% (multi-AZ, multi-region) |
| NFR4 | Driver location freshness | < 5 seconds staleness |
| NFR5 | Horizontal scalability | Linear to 10M active drivers |
| NFR6 | Consistency: matching | Strong (1:1 ride-driver) |
| NFR7 | Consistency: location index | Eventual (last-write-wins) |
| NFR8 | Durability: trip state | Zero data loss (RPO=0) |

### Out of Scope
- Payment processing, billing, invoicing
- Driver background checks, document verification
- Rider loyalty programs, promotions
- Fraud detection (separate service)
- Analytics dashboards (downstream consumer)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Monthly Active Riders (MAU) | 100M | Global scale (Uber ~130M MAU 2023) |
| Daily Active Riders (DAU) | 25M | 25% of MAU |
| Active Drivers | 5M | ~5% of MAU |
| Concurrent Drivers (peak) | 1M | 20% of active drivers online |
| Peak Ride Requests/sec | 50K | 25M DAU × 2 rides/day ÷ 86.4K sec × 3x peak factor |
| Location Updates/sec | 300K | 1M drivers × 1 update/3.5s |
| Trip Tracking Subscribers | 500K | Concurrent active trips |

### Read / Write Ratio
| Operation | QPS | Ratio |
|-----------|-----|-------|
| Driver location writes | 300K | 85% writes |
| Ride requests | 50K | 14% writes |
| Trip status updates | 10K | 3% writes |
| ETA/fare queries | 20K | 5% reads |
| Driver search (matching) | 50K | 14% reads |
| **Total** | **~430K** | **~85% write / 15% read** |

### Storage Estimation
| Entity | Record Size | Daily Volume | Daily Growth | 1-Year Total |
|--------|-------------|--------------|--------------|--------------|
| Driver Location (current only) | 200 bytes | 1M drivers | 200 MB (overwritten) | 200 MB |
| Ride Requests | 500 bytes | 4.3B | 2.1 TB | 766 TB |
| Trips (completed) | 2 KB | 4.3B | 8.6 TB | 3.1 PB |
| Driver Profiles | 1 KB | 5M | 5 GB | 5 GB |
| Surge Events | 200 bytes | 10M | 2 GB | 730 GB |
| **Total (hot + warm)** | | | **~11 TB/day** | **~4 PB** |

**Storage Tiering:**
- Hot (last 30 days): SSD/NVMe (~330 TB) — Aurora, ElastiCache, DynamoDB
- Warm (30 days - 1 year): S3 Standard (~3.7 PB) — Parquet/ORC for analytics
- Cold (1 year+): S3 Glacier (~10+ PB) — Compliance retention

### Bandwidth Estimation
| Direction | Calculation | Peak Bandwidth |
|-----------|-------------|----------------|
| Ingress (location + requests) | (300K × 200B) + (50K × 500B) | ~85 MB/s |
| Egress (notifications + tracking) | (50K × 1KB) + (500K × 200B) | ~150 MB/s |
| Inter-service (Kafka/MSK) | 10x ingress for fan-out | ~850 MB/s |

### Key Observations
1. **Write-heavy workload** (85% writes) driven by location pings — requires in-memory geo-index, not DB writes per ping
2. **Geo-locality** — matching only searches nearby drivers; partition by geographic cell (H3/S2)
3. **Hot cells** — downtown areas at rush hour concentrate 50%+ of traffic in <5% of cells
4. **Match latency budget** — 2s P99 leaves ~500ms for geo-lookup, ~500ms for driver notification, ~1s for driver response
5. **Surge computation** — needs real-time supply/demand ratio per cell; pre-aggregate in Redis

---

## 4. API Design

### API Endpoints

#### Rider APIs
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/rides/estimate` | Get fare estimate and ETA for pickup |
| `POST` | `/api/v1/rides` | Request a ride (idempotent) |
| `GET` | `/api/v1/rides/{rideId}` | Get ride status and details |
| `GET` | `/api/v1/rides/{rideId}/tracking` | WebSocket for live driver location |
| `POST` | `/api/v1/rides/{rideId}/cancel` | Cancel ride before pickup |
| `POST` | `/api/v1/rides/{rideId}/rate` | Rate driver after completion |

#### Driver APIs
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/drivers/location` | Publish location (batched, every 3-5s) |
| `GET` | `/api/v1/drivers/requests` | WebSocket for incoming ride requests |
| `POST` | `/api/v1/drivers/requests/{requestId}/accept` | Accept ride request |
| `POST` | `/api/v1/drivers/requests/{requestId}/reject` | Reject ride request |
| `POST` | `/api/v1/drivers/trips/{tripId}/status` | Update trip status (arrived, started, completed) |

#### Internal / Operational APIs
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/internal/surge/zones` | Get current surge multipliers |
| `POST` | `/api/v1/internal/matching/rebalance` | Trigger supply rebalance |

### Request / Response Examples

#### Request Ride
```json
POST /api/v1/rides
Idempotency-Key: ride-req-abc123
Authorization: Bearer <rider_jwt>

{
  "pickup": {"lat": 37.7749, "lng": -122.4194, "address": "1 Market St, SF"},
  "dropoff": {"lat": 37.7849, "lng": -122.4094, "address": "Ferry Building, SF"},
  "vehicle_type": "standard",
  "payment_method_id": "pm_123"
}
```

```json
Response: 202 Accepted
{
  "ride_id": "ride_xyz789",
  "status": "searching",
  "estimated_pickup_eta_seconds": 180,
  "fare_estimate_cents": 1500,
  "surge_multiplier": 1.2
}
```

#### Driver Location Update
```json
POST /api/v1/drivers/location
Authorization: Bearer <driver_jwt>
Content-Type: application/json

{
  "locations": [
    {"lat": 37.7749, "lng": -122.4194, "heading": 45, "speed_kmh": 30, "timestamp": "2024-01-15T10:30:00.123Z"},
    {"lat": 37.7751, "lng": -122.4192, "heading": 45, "speed_kmh": 28, "timestamp": "2024-01-15T10:30:03.123Z"},
    {"lat": 37.7753, "lng": -122.4190, "heading": 46, "speed_kmh": 32, "timestamp": "2024-01-15T10:30:06.123Z"}
  ]
}
```

```json
Response: 200 OK
{"accepted": 3, "next_update_after_seconds": 3}
```

#### Ride Request Notification (WebSocket → Driver)
```json
{
  "type": "RIDE_REQUEST",
  "request_id": "req_abc123",
  "ride_id": "ride_xyz789",
  "pickup": {"lat": 37.7749, "lng": -122.4194, "address": "1 Market St, SF"},
  "dropoff": {"lat": 37.7849, "lng": -122.4094, "address": "Ferry Building, SF"},
  "rider": {"id": "rider_123", "rating": 4.9, "name": "John"},
  "fare_estimate_cents": 1800,
  "surge_multiplier": 1.2,
  "expires_at": "2024-01-15T10:30:15Z"
}
```

### Authentication / Authorization
- **Rider/ Driver**: JWT tokens issued by Auth Service (Cognito/OIDC), validated at API Gateway
- **Service-to-Service**: mTLS + IAM roles for Lambda/ECS tasks
- **WebSocket**: Token in connection handshake (`wss://api.example.com/v1/drivers/requests?token=<jwt>`)

### Pagination / Filtering
- Ride history: `GET /api/v1/rides?limit=20&cursor=<opaque_token>&status=completed`
- Driver earnings: `GET /api/v1/drivers/earnings?start_date=2024-01-01&end_date=2024-01-31`

### Idempotency
- **Ride requests**: Client generates `Idempotency-Key` (UUID v4); server stores key + response for 24h
- **Driver accept/reject**: Request ID is idempotency key; duplicate accepts return current ride state
- **Location updates**: Naturally idempotent (last-write-wins by timestamp)

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| `400` | Invalid coordinates, missing fields | No |
| `401` | Expired/invalid token | No (re-auth) |
| `409` | Ride already matched/cancelled | No |
| `429` | Rate limited (per driver/rider) | Yes (exponential backoff) |
| `503` | No drivers available, surge active | Yes (with jitter) |
| `504` | Matching timeout | Yes |

---

## 5. Data Model & Database Design

### Core Entities

```mermaid
erDiagram
    RIDER ||--o{ RIDE : requests
    DRIVER ||--o{ RIDE : fulfills
    DRIVER ||--|| LOCATION : "current (1:1)"
    RIDE ||--|| TRIP : becomes
    RIDE ||--o{ RIDE_EVENT : generates
    ZONE ||--o{ SURGE_EVENT : has
    DRIVER }|--|| VEHICLE : owns
```

### Database Selection & Justification

| Data | Store | Rationale |
|------|-------|-----------|
| **Driver Location (real-time)** | **ElastiCache Redis (Geo)** | Sub-ms geo-radius queries, 300K writes/sec, TTL-based expiry, in-memory |
| **Ride/Trip State** | **Aurora PostgreSQL (Multi-AZ)** | ACID for matching (1:1), strong consistency, relational queries, JSONB for flexible payloads |
| **Driver/Rider Profiles** | **Aurora PostgreSQL** | Relational, low write volume, complex queries |
| **Ride Events / Audit Log** | **MSK (Kafka)** | Immutable event stream, replay for projections, 7-day retention |
| **Surge State** | **ElastiCache Redis (Hash + Sorted Set)** | Real-time counters, TTL, sorted by multiplier for ranking |
| **Historical Trips / Analytics** | **S3 (Parquet) + Athena/Redshift** | Columnar, cheap storage, partition by date/city |
| **Driver Availability Index** | **Redis (Sorted Set per H3 cell)** | O(log N) nearest neighbor, score = availability timestamp |

### Schema Design

#### Aurora PostgreSQL Tables

```sql
-- Riders
CREATE TABLE riders (
    rider_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           CITEXT UNIQUE NOT NULL,
    phone           VARCHAR(20) UNIQUE,
    name            VARCHAR(100) NOT NULL,
    rating          NUMERIC(2,1) DEFAULT 5.0,
    created_at      TIMESTAMPTZ DEFAULT now(),
    updated_at      TIMESTAMPTZ DEFAULT now()
);

-- Drivers
CREATE TABLE drivers (
    driver_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           CITEXT UNIQUE NOT NULL,
    phone           VARCHAR(20) UNIQUE,
    name            VARCHAR(100) NOT NULL,
    license_number  VARCHAR(50) UNIQUE NOT NULL,
    vehicle_type    VARCHAR(20) NOT NULL, -- standard, premium, xl, wheelchair
    vehicle_plate   VARCHAR(20),
    status          VARCHAR(20) NOT NULL DEFAULT 'offline', -- offline, available, in_ride, on_break
    rating          NUMERIC(2,1) DEFAULT 5.0,
    acceptance_rate NUMERIC(4,2) DEFAULT 100.0,
    current_h3_cell BIGINT, -- H3 resolution 8 (~0.7km)
    last_location   GEOGRAPHY(POINT, 4326),
    last_location_ts TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT now(),
    updated_at      TIMESTAMPTZ DEFAULT now()
);

-- Rides (matching + trip)
CREATE TABLE rides (
    ride_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    rider_id        UUID NOT NULL REFERENCES riders(rider_id),
    driver_id       UUID REFERENCES drivers(driver_id),
    pickup_lat      DOUBLE PRECISION NOT NULL,
    pickup_lng      DOUBLE PRECISION NOT NULL,
    pickup_address  TEXT,
    dropoff_lat     DOUBLE PRECISION,
    dropoff_lng     DOUBLE PRECISION,
    dropoff_address TEXT,
    vehicle_type    VARCHAR(20) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'requested', -- requested, searching, matched, driver_enroute, arrived, in_progress, completed, cancelled, no_drivers
    fare_cents      BIGINT,
    surge_multiplier NUMERIC(3,2) DEFAULT 1.0,
    payment_method_id VARCHAR(50),
    idempotency_key VARCHAR(64) UNIQUE,
    requested_at    TIMESTAMPTZ DEFAULT now(),
    matched_at      TIMESTAMPTZ,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    cancelled_at    TIMESTAMPTZ,
    cancellation_reason VARCHAR(100),
    created_at      TIMESTAMPTZ DEFAULT now(),
    updated_at      TIMESTAMPTZ DEFAULT now()
);

-- Indexes for matching queries
CREATE INDEX idx_rides_status_driver ON rides(status, driver_id) WHERE status IN ('searching', 'matched');
CREATE INDEX idx_rides_rider_status ON rides(rider_id, status);
CREATE INDEX idx_drivers_status_cell ON drivers(status, current_h3_cell) WHERE status = 'available';
```

#### Redis Data Structures

```redis
# Driver Location (Geo) - Key: driver:loc:{driver_id}
# GEOADD driver:locations {lng} {lat} {driver_id}
# Expire: 30 seconds (auto-cleanup stale drivers)
# Query: GEORADIUS driver:locations {lng} {lat} 3000 m WITHDIST WITHCOORD COUNT 10

# Driver Availability per H3 Cell - Key: drivers:available:{h3_cell_id}
# ZADD drivers:available:{h3_cell_id} {available_since_ts} {driver_id}
# Expire: 60 seconds
# Query: ZRANGE drivers:available:{h3_cell_id} 0 9 (nearest 10 by availability time)

# Ride Request Queue per Cell - Key: rides:queue:{h3_cell_id}
# LPUSH rides:queue:{h3_cell_id} {ride_json}
# Consumer: Matching workers pop from queue

# Surge State - Key: surge:{city_id}:{h3_cell_id}
# HSET surge:sf:8928308280fffff multiplier 1.5 updated_at 1705312200 demand 45 supply 12
# Expire: 300 seconds (5 min)

# Driver Lock (Distributed Lock) - Key: lock:driver:{driver_id}
# SET lock:driver:{driver_id} {request_id} NX EX 15
# Release: Lua script checking owner before DEL

# Idempotency Keys - Key: idemp:{key}
# SET idemp:{key} {response_json} EX 86400 NX
```

#### MSK (Kafka) Topics

| Topic | Partitions | Retention | Key | Consumers |
|-------|------------|-----------|-----|-----------|
| `ride-events` | 100 (by city) | 7 days | `ride_id` | Trip Service, Analytics, Payments, Notifications |
| `driver-location-raw` | 50 | 1 day | `driver_id` | Location Service (for replay/debug) |
| `surge-events` | 20 | 30 days | `city_id` | Surge Service, Driver App (push) |
| `matching-decisions` | 50 | 7 days | `ride_id` | Audit, ML Training |

### Partitioning / Sharding Strategy

| Layer | Strategy | Detail |
|-------|----------|--------|
| **Aurora** | Read replicas per region; write to primary | Sharding not needed at 5M drivers (fits in single writer); use read replicas for scaling reads |
| **Redis (Geo)** | **H3 Cell-based sharding** (Resolution 8) | Each cell ~0.7km edge; ~100K cells per major metro; consistent hashing maps cells to Redis shards |
| **Redis (Availability)** | Same H3 cells | Co-located with geo index |
| **MSK** | Partition by `city_id` (hash) | 100 partitions for top 50 cities; ensures ordering per city |
| **S3 Analytics** | Partition by `dt=YYYY-MM-DD/city_id=` | Hive-style partitioning for Athena/Redshift Spectrum |

### Data Lifecycle
| Data | Retention | Archival |
|------|-----------|----------|
| Driver location (Redis) | 30 sec TTL | N/A (ephemeral) |
| Ride events (Kafka) | 7 days | Compacted topic for latest state per ride |
| Completed trips (Aurora) | 2 years hot | Export to S3 Parquet monthly |
| Surge events (Redis) | 5 min TTL | Kafka → S3 for ML training |
| Idempotency keys (Redis) | 24 hours | Auto-expiry |

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph Client["Clients"]
        RiderApp[Rider App]
        DriverApp[Driver App]
    end

    subgraph Edge["Edge Layer"]
        DNS[DNS / Geo-Routing]
        CDN[CDN / WAF]
        LB[Load Balancer L4/L7]
        APIGW[API Gateway<br/>REST + WebSocket]
    end

    subgraph Sync["Synchronous Services"]
        RideSvc[Ride Service<br/>Request intake, fare, ETA]
        MatchSvc[Matching Service<br/>Core dispatch logic]
        DriverSvc[Driver Service<br/>Profile, vehicle, status]
        LocationSvc[Location Service<br/>Ingest + Geo-index update]
        SurgeSvc[Surge Service<br/>Supply/demand computation]
    end

    subgraph Async["Asynchronous Layer"]
        MQ[Message Queue<br/>Kafka / MSK]
        TripSvc[Trip Service<br/>State machine, tracking]
        NotifSvc[Notification Service<br/>Push, SMS, WebSocket fan-out]
        AnalyticsSvc[Analytics / ML<br/>Surge prediction, demand forecast]
    end

    subgraph Data["Data Layer"]
        GeoCache[(Geo Cache<br/>Redis: Driver Locations)]
        AvailCache[(Availability Index<br/>Redis: H3 Cell → Drivers)]
        SurgeCache[(Surge State<br/>Redis: Multipliers)]
        LockCache[(Distributed Locks<br/>Redis: Driver Locks)]
        PrimaryDB[(Primary DB<br/>Aurora PostgreSQL)]
        ReplicaDB[(Read Replicas<br/>Aurora)]
        EventLog[(Event Log<br/>MSK / Kafka)]
        ObjectStore[(Object Store<br/>S3: Archives, ML Data)]
    end

    RiderApp --> DNS
    DriverApp --> DNS
    DNS --> CDN
    CDN --> LB
    LB --> APIGW

    APIGW --> RideSvc
    APIGW --> DriverSvc
    APIGW --> LocationSvc
    APIGW -.->|WebSocket| NotifSvc

    RideSvc --> PrimaryDB
    RideSvc --> MQ
    RideSvc --> SurgeSvc
    RideSvc --> MatchSvc

    DriverSvc --> PrimaryDB
    DriverSvc --> GeoCache
    DriverSvc --> AvailCache

    LocationSvc --> GeoCache
    LocationSvc --> AvailCache
    LocationSvc --> MQ

    MatchSvc --> GeoCache
    MatchSvc --> AvailCache
    MatchSvc --> LockCache
    MatchSvc --> PrimaryDB
    MatchSvc --> MQ
    MatchSvc --> NotifSvc

    SurgeSvc --> SurgeCache
    SurgeSvc --> MQ

    MQ --> TripSvc
    MQ --> NotifSvc
    MQ --> AnalyticsSvc

    TripSvc --> PrimaryDB
    TripSvc --> NotifSvc

    NotifSvc --> APIGW
    NotifSvc --> DriverApp
    NotifSvc --> RiderApp

    PrimaryDB --> ReplicaDB
    PrimaryDB --> EventLog
    EventLog --> ObjectStore
    AnalyticsSvc --> ObjectStore
```

### AWS-Specific Architecture Diagram

```mermaid
graph TB
    subgraph Client["Clients"]
        RiderApp[Rider App<br/>iOS/Android]
        DriverApp[Driver App<br/>iOS/Android]
    end

    subgraph Edge["AWS Edge"]
        Route53[Route 53<br/>Latency-based Routing]
        CloudFront[CloudFront<br/>WAF + DDoS Shield]
        ALB[ALB<br/>HTTP/2, gRPC, WebSocket]
        APIGW[AWS API Gateway<br/>REST + WebSocket API]
    end

    subgraph Compute["Compute (ECS Fargate)"]
        RideSvc[Ride Service<br/>Fargate Service]
        MatchSvc[Matching Service<br/>Fargate Service<br/>Placement: Spread AZs]
        DriverSvc[Driver Service<br/>Fargate Service]
        LocationSvc[Location Service<br/>Fargate Service<br/>CPU-optimized]
        SurgeSvc[Surge Service<br/>Fargate Service]
        TripSvc[Trip Service<br/>Fargate Service]
        NotifSvc[Notification Service<br/>Fargate Service<br/>WebSocket Gateway]
    end

    subgraph Async["Async / Event Backbone"]
        MSK[Amazon MSK<br/>Kafka 3.6+<br/>3 AZs, 100 partitions]
        Kinesis[Kinesis Data Streams<br/>Location Firehose]
        EventBridge[EventBridge<br/>Internal Events]
        StepFn[Step Functions<br/>Saga: Matching → Trip]
        SQS[SQS FIFO<br/>Dead Letter Queues]
    end

    subgraph Data["Data Layer"]
        ElastiCacheGeo[ElastiCache Redis<br/>Cluster Mode Enabled<br/>Geo Index + Availability]
        ElastiCacheSurge[ElastiCache Redis<br/>Surge + Locks + Idempotency]
        AuroraPrimary[Aurora PostgreSQL<br/>Primary Writer<br/>db.r6g.4xlarge]
        AuroraReplicas[Aurora Read Replicas<br/>3 per Region<br/>db.r6g.2xlarge]
        S3Hot[S3 Standard<br/>Recent Trip Parquet]
        S3Cold[S3 Glacier IR<br/>Compliance Archive]
        DynamoDB[DynamoDB<br/>Driver Sessions<br/>WebSocket Connections]
    end

    subgraph Observability["Observability"]
        CW[CloudWatch<br/>Metrics + Logs]
        XRay[AWS X-Ray<br/>Distributed Tracing]
        Grafana[Grafana<br/>Dashboards]
        PagerDuty[PagerDuty<br/>Alerting]
    end

    subgraph Security["Security"]
        Cognito[Cognito<br/>User Pools + Identity Pools]
        SecretsMgr[Secrets Manager<br/>DB Creds, API Keys]
        KMS[KMS<br/>Encryption Keys]
        IAM[IAM Roles<br/>Service Permissions]
    end

    RiderApp --> Route53
    DriverApp --> Route53
    Route53 --> CloudFront
    CloudFront --> ALB
    ALB --> APIGW

    APIGW --> RideSvc
    APIGW --> DriverSvc
    APIGW --> LocationSvc
    APIGW -.->|WebSocket Upgrade| NotifSvc

    RideSvc --> AuroraPrimary
    RideSvc --> MSK
    RideSvc --> MatchSvc
    RideSvc --> SurgeSvc

    DriverSvc --> AuroraPrimary
    DriverSvc --> ElastiCacheGeo
    DriverSvc --> ElastiCacheSurge

    LocationSvc --> ElastiCacheGeo
    LocationSvc --> ElastiCacheSurge
    LocationSvc --> Kinesis
    LocationSvc --> MSK

    MatchSvc --> ElastiCacheGeo
    MatchSvc --> ElastiCacheSurge
    MatchSvc --> AuroraPrimary
    MatchSvc --> MSK
    MatchSvc --> NotifSvc
    MatchSvc --> StepFn

    SurgeSvc --> ElastiCacheSurge
    SurgeSvc --> MSK

    MSK --> TripSvc
    MSK --> NotifSvc
    MSK --> Kinesis
    Kinesis --> S3Hot

    TripSvc --> AuroraPrimary
    TripSvc --> NotifSvc
    TripSvc --> EventBridge

    NotifSvc --> DynamoDB
    NotifSvc --> APIGW
    NotifSvc --> RiderApp
    NotifSvc --> DriverApp

    AuroraPrimary --> AuroraReplicas
    AuroraPrimary -.->|Zero-ETL| S3Hot
    S3Hot --> S3Cold

    %% Observability connections
    RideSvc -.-> CW
    MatchSvc -.-> CW
    LocationSvc -.-> CW
    All -.-> XRay
    CW -.-> Grafana
    CW -.-> PagerDuty

    %% Security
    APIGW --> Cognito
    All --> SecretsMgr
    All --> KMS
    All --> IAM
```

### Component Responsibilities

| Component | Responsibility | Technology | Scaling |
|-----------|---------------|------------|---------|
| **API Gateway** | Auth, rate limiting, request routing, WebSocket upgrade | AWS API Gateway + ALB | Managed, auto-scales |
| **Ride Service** | Fare estimation, ETA (calls 3rd party maps), ride creation, idempotency | ECS Fargate (Java/Go) | CPU-based HPA, 10-200 tasks |
| **Matching Service** | Core dispatch: geo-search, driver ranking, lock acquisition, assignment | ECS Fargate (Go/Rust) | Custom metric: queue depth, 5-100 tasks |
| **Driver Service** | Driver profile, vehicle, status transitions, document verification | ECS Fargate | Low traffic, 3-20 tasks |
| **Location Service** | High-throughput location ingestion, geo-index update, validation | ECS Fargate (Rust/Go) | CPU/network HPA, 20-500 tasks |
| **Surge Service** | Real-time supply/demand per H3 cell, multiplier computation, publishing | ECS Fargate (Python/Go) | Event-driven, 5-50 tasks |
| **Trip Service** | Trip state machine, driver/rider tracking, completion, cancellation | ECS Fargate | 10-100 tasks |
| **Notification Service** | WebSocket connection management, push fan-out (FCM/APNs), SMS fallback | ECS Fargate (Go/Node.js) | Connection-based, 50-1000 tasks |
| **ElastiCache Redis (Geo)** | Driver location GEOADD, GEORADIUS, availability sorted sets | Redis 7.2 Cluster Mode | Shard by H3 cell, 6-48 shards |
| **ElastiCache Redis (Surge/Locks)** | Surge multipliers, distributed locks, idempotency keys | Redis 7.2 Cluster Mode | 3-12 shards |
| **Aurora PostgreSQL** | Ride/trip state, profiles, ACID matching, relational queries | Aurora PostgreSQL 15+ | Writer + 3-15 read replicas |
| **MSK (Kafka)** | Event backbone: ride events, location raw, surge, matching decisions | MSK 3.6, 3 AZ | 100 partitions, tiered storage |
| **Kinesis** | High-volume location firehose → S3 for analytics/ML | Kinesis Data Streams | 50-200 shards |
| **Step Functions** | Matching saga orchestration (lock → notify → timeout → release) | Step Functions Express | Per-ride execution |

### Communication Patterns

| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| Rider → Ride Request | Sync | HTTPS/REST | < 200ms |
| Driver → Location Update | Sync (batched) | HTTPS/REST | < 100ms |
| Matching → Driver Notification | Async (push) | WebSocket / FCM / APNs | < 500ms |
| Matching → Ride State Update | Sync | gRPC (internal) | < 100ms |
| Location → Geo Index | Sync (fire-and-forget) | Redis pipelined | < 10ms |
| Services → Event Log | Async | MSK Producer | < 50ms (ack=1) |
| Trip → Rider Tracking | Push | WebSocket (persistent) | Real-time |
| Surge → Driver App | Push | WebSocket / FCM | < 1s |

### Request / Data Flow: Ride Request to Match

```mermaid
sequenceDiagram
    participant Rider
    participant APIGW
    participant RideSvc
    participant SurgeSvc
    participant MSK
    participant MatchSvc
    participant GeoCache
    participant AvailCache
    participant LockCache
    participant NotifSvc
    participant DriverApp

    Rider->>APIGW: POST /rides (idempotency key)
    APIGW->>RideSvc: Forward request
    RideSvc->>SurgeSvc: Get surge multiplier for pickup cell
    SurgeSvc-->>RideSvc: multiplier (e.g., 1.5x)
    RideSvc->>RideSvc: Compute fare estimate, ETA (3rd party maps)
    RideSvc->>Aurora: INSERT ride (status=searching)
    RideSvc->>MSK: Publish RideRequested event
    RideSvc-->>APIGW: 202 Accepted + ride_id
    APIGW-->>Rider: Response

    MSK->>MatchSvc: Consume RideRequested (partitioned by city)
    MatchSvc->>SurgeSvc: Get current surge for cell
    MatchSvc->>GeoCache: GEORADIUS pickup 3km (candidate drivers)
    MatchSvc->>AvailCache: ZRANGE available drivers in cell + neighbors
    MatchSvc->>MatchSvc: Rank candidates (distance, rating, acceptance_rate, vehicle_match)
    
    loop For each candidate (max 5)
        MatchSvc->>LockCache: SET lock:driver:{id} NX EX 15
        alt Lock acquired
            MatchSvc->>NotifSvc: Push ride request to driver
            NotifSvc->>DriverApp: WebSocket RIDE_REQUEST
            DriverApp-->>NotifSvc: ACCEPT / REJECT / TIMEOUT
            alt ACCEPT
                MatchSvc->>Aurora: UPDATE ride SET driver_id, status=matched
                MatchSvc->>MSK: Publish RideMatched
                MatchSvc->>NotifSvc: Notify rider (driver assigned)
                MatchSvc->>LockCache: DEL lock (Lua verify owner)
                break Match complete
            else REJECT or TIMEOUT
                MatchSvc->>LockCache: DEL lock
                MatchSvc->>MatchSvc: Try next candidate
            end
        else Lock failed (contention)
            MatchSvc->>MatchSvc: Try next candidate
        end
    end
    
    alt No driver accepted
        MatchSvc->>Aurora: UPDATE ride SET status=no_drivers
        MatchSvc->>SurgeSvc: Increment demand counter for cell
        MatchSvc->>NotifSvc: Notify rider (no drivers, retry later)
    end
```

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Supply-Demand Matching Algorithm

The matching engine is the heart of the system. It must balance **match quality** (nearest, highest-rated driver) with **match speed** (P99 < 2s) and **fairness** (driver earnings distribution).

#### Algorithm: Cascading Radius Search with Scoring

```python
# Pseudocode for matching worker
def find_driver(ride_request: RideRequest) -> Optional[Driver]:
    pickup_h3 = h3.latlng_to_cell(ride_request.pickup_lat, ride_request.pickup_lng, RESOLUTION=8)
    surge_multiplier = surge_cache.get(pickup_h3) or 1.0
    
    # Expand search radius progressively: 1km → 3km → 5km → 10km
    for radius_km in [1, 3, 5, 10]:
        candidate_cells = h3.k_ring(pickup_h3, radius_km_to_h3_steps(radius_km))
        
        # Parallel fetch from Redis: geo + availability
        candidates = []
        for cell in candidate_cells:
            # GEORADIUS returns (driver_id, distance_m)
            nearby = redis.georadius("driver:locations", 
                                     ride_request.pickup_lng, ride_request.pickup_lat,
                                     radius_km * 1000, unit='m', withdist=True, count=50)
            # Cross-reference with availability sorted set
            available = redis.zrange(f"drivers:available:{cell}", 0, 49)
            candidates.extend(intersect(nearby, available))
        
        if not candidates:
            continue
            
        # Score each candidate
        scored = []
        for driver_id, distance_m in candidates:
            driver = driver_cache.get(driver_id)  # Local cache or DB read
            score = compute_score(
                distance_km=distance_m / 1000,
                rating=driver.rating,
                acceptance_rate=driver.acceptance_rate,
                vehicle_match=driver.vehicle_type == ride_request.vehicle_type,
                surge_multiplier=surge_multiplier,
                time_since_available=now() - driver.available_since
            )
            scored.append((score, driver_id, distance_m))
        
        # Sort by score descending
        scored.sort(reverse=True, key=lambda x: x[0])
        
        # Try top 5 candidates with distributed lock
        for score, driver_id, distance_m in scored[:5]:
            if acquire_driver_lock(driver_id, ride_request.ride_id, ttl=15):
                if notify_driver(driver_id, ride_request):
                    return driver_id
                release_driver_lock(driver_id, ride_request.ride_id)
    
    return None  # No match found


def compute_score(distance_km, rating, acceptance_rate, vehicle_match, surge_multiplier, time_since_available):
    # Weighted scoring function (tuned via ML/AB testing)
    # Lower distance = higher score
    # Higher rating = higher score
    # Higher acceptance rate = higher score
    # Vehicle match = bonus
    # Longer wait time = slight priority (fairness)
    # Surge multiplier = boosts all scores in zone
    
    distance_score = 100 * math.exp(-distance_km / 2.0)  # Decays ~2km
    rating_score = (rating - 3.0) * 20  # 3.0→0, 5.0→40
    acceptance_score = (acceptance_rate / 100) * 30  # 0-30
    vehicle_bonus = 15 if vehicle_match else 0
    wait_bonus = min(time_since_available / 60, 10)  # Max 10 pts for 10+ min wait
    surge_boost = math.log(surge_multiplier) * 10  # Log scale
    
    return (distance_score + rating_score + acceptance_score + 
            vehicle_bonus + wait_bonus + surge_boost)
```

#### Search Radius Expansion Strategy

| Attempt | Radius | H3 Ring | Max Candidates | Timeout |
|---------|--------|---------|----------------|---------|
| 1 | 1 km | k=1 (7 cells) | 20 | 300ms |
| 2 | 3 km | k=2 (19 cells) | 50 | 500ms |
| 3 | 5 km | k=3 (37 cells) | 100 | 800ms |
| 4 | 10 km | k=4 (61 cells) | 200 | 1200ms |

**Rationale**: 90% of matches occur within 3km in dense urban areas. Progressive expansion avoids scanning entire city when nearby drivers exist.

### Concurrency Handling

#### Distributed Lock for Driver Assignment
```lua
-- Acquire lock (Redis Lua script - atomic)
-- KEYS[1] = lock:driver:{driver_id}
-- ARGV[1] = request_id, ARGV[2] = ttl_seconds
if redis.call('SET', KEYS[1], ARGV[1], 'NX', 'EX', ARGV[2]) then
    return 1
else
    return 0
end

-- Release lock (verify owner)
-- KEYS[1] = lock:driver:{driver_id}
-- ARGV[1] = request_id
if redis.call('GET', KEYS[1]) == ARGV[1] then
    return redis.call('DEL', KEYS[1])
else
    return 0  -- Lock owned by another request
end
```

**Why Redis Locks (not DB row locks)?**
- Lock duration is short (15s max) — Redis in-memory is ideal
- High contention on hot drivers — Redis single-threaded command execution serializes naturally
- Lock release on driver timeout/crash — TTL auto-expiry prevents deadlocks
- Fencing not needed for efficiency lock (worst case: double notification, driver rejects one)

#### Ride Request Deduplication
- Client sends `Idempotency-Key` header
- Ride Service: `SET idemp:{key} {response} NX EX 86400`
- If key exists → return stored response (409 if different payload hash)
- Prevents duplicate rides from network retries

#### Optimistic Concurrency for Trip State
```sql
-- Trip status transitions use version check
UPDATE trips 
SET status = 'in_progress', version = version + 1, updated_at = now()
WHERE trip_id = $1 AND version = $2 AND status = 'driver_arrived';
-- If 0 rows affected → concurrent modification, retry with fresh version
```

### Consistency Model

| Operation | Consistency | Mechanism |
|-----------|-------------|-----------|
| **Driver Assignment** | **Strong (Linearizable)** | Redis lock + Aurora transaction; 1:1 ride-driver invariant |
| **Ride State Transitions** | **Strong** | Aurora primary writer, optimistic locking |
| **Driver Location Index** | **Eventual (Last-Write-Wins)** | Redis GEOADD with timestamp; stale reads acceptable (3-5s) |
| **Surge Multiplier** | **Eventual** | Redis HSET; readers tolerate 1-2s staleness |
| **Trip Tracking (WebSocket)** | **Eventual** | Best-effort push; client reconciles on reconnect |
| **Analytics Events** | **Eventual** | MSK at-least-once; consumers deduplicate |

**Rationale**: Matching requires strong consistency to prevent double-booking. Location index is high-volume, low-value-per-write — eventual consistency with LWW is correct trade-off. Surge is advisory; slight staleness doesn't break correctness.

### Caching Strategy

| Cache | Key Pattern | TTL | Invalidation | Strategy |
|-------|-------------|-----|--------------|----------|
| **Driver Location** | `driver:locations` (Redis Geo) | 30s (auto-expire) | Natural expiry | Write-through (Location Service) |
| **Driver Availability** | `drivers:available:{h3_cell}` | 60s | On status change | Write-through (Driver Service) |
| **Surge Multiplier** | `surge:{city}:{h3_cell}` | 300s | On recompute | Write-through (Surge Service) |
| **Driver Profile** | `driver:profile:{id}` | 300s | On update | Cache-aside (Driver Service) |
| **Rider Profile** | `rider:profile:{id}` | 600s | On update | Cache-aside (Ride Service) |
| **Fare Estimates** | `fare:{pickup_h3}:{dropoff_h3}:{vehicle}` | 60s | On surge change | Cache-aside (Ride Service) |
| **Idempotency Keys** | `idemp:{key}` | 86400s (24h) | Natural expiry | Write-once (Ride Service) |

**Cache Stampede Protection**:
- Surge computation uses **staggered TTLs** (300s ± random 0-30s)
- Fare estimates use **request coalescing** (Redis SETNX + Lua for single computation)
- Driver profile uses **background refresh** (async job updates cache before TTL)

### Asynchronous Processing

#### MSK Topic Design
```yaml
Topics:
  ride-events:
    partitions: 100  # by city_id hash
    retention: 7 days
    cleanup.policy: delete
    key: ride_id
    schema: Avro (Schema Registry)
    
  driver-location-raw:
    partitions: 50
    retention: 1 day
    cleanup.policy: delete
    key: driver_id
    
  surge-events:
    partitions: 20
    retention: 30 days
    cleanup.policy: compact  # Keep latest per cell
    key: city_id:cell_id
    
  matching-decisions:
    partitions: 50
    retention: 7 days
    cleanup.policy: delete
    key: ride_id
```

#### Consumer Groups & Processing Guarantees
| Consumer | Group | Guarantee | Deduplication |
|----------|-------|-----------|---------------|
| Trip Service | `trip-service-prod` | At-least-once | Ride ID in DB (PK) |
| Analytics/ML | `analytics-prod` | At-least-once | Event ID + partition+offset |
| Notifications | `notifications-prod` | At-least-once | Idempotency key per notification |
| Surge Recompute | `surge-recompute` | At-least-once | Cell + timestamp window |

#### Dead Letter Queue (DLQ) Strategy
- **SQS FIFO DLQ** per consumer group
- Max retries: 3 with exponential backoff (1s, 5s, 30s)
- DLQ messages → CloudWatch Alarm → PagerDuty
- Manual replay after fix: `aws sqs receive-message --queue-url <dlq> | process | send to main`

#### Backpressure Handling
- **Location Ingestion**: Kinesis buffers → if consumer lag > 100K, scale Location Service tasks
- **Matching Queue**: If `rides:queue:{cell}` length > 1000 → trigger surge recompute + alert
- **MSK Consumer Lag**: CloudWatch metric `ConsumerLag` > 10K for 5min → auto-scale consumers

### Failure Scenarios & Recovery

| Failure | Detection | Impact | Recovery |
|---------|-----------|--------|----------|
| **Driver location stops** | Heartbeat missing (30s) | Driver disappears from geo-index | TTL expiry (30s) auto-removes; driver re-appears on next ping |
| **Matching worker crashes** | Health check / consumer lag | In-flight matches may timeout | Lock TTL (15s) auto-releases; ride re-queued by Ride Service |
| **Redis Geo shard down** | ElastiCache failover (AZ loss) | ~1/6 of city cells unavailable | Multi-AZ replication; failover < 30s; clients retry |
| **Aurora primary failover** | RDS failover (60-120s) | Write unavailability | Read replicas serve reads; writes queue in MSK; retry with backoff |
| **MSK broker loss** | ISR shrink alert | Partition offline briefly | ISR reassignment; producer acks=all ensures durability |
| **WebSocket gateway overload** | Connection count > 80% capacity | New connections rejected | ALB targets healthy gates; auto-scale Notif Service; drain old |
| **Surge service down** | Health check | Static multipliers (last known) | Fallback to cached multipliers; recompute on recovery |
| **Network partition (region)** | Route53 health check | Region isolated | Route53 fails over to healthy region; Aurora Global DB promotes |

### Bottleneck Analysis

| Bottleneck | Cause | Mitigation |
|------------|-------|------------|
| **Location write throughput** | 300K GEOADD/sec | Redis Cluster (shard by H3 cell); pipeline batches; Rust/Go for CPU efficiency |
| **Hot cell contention** | Downtown: 50% drivers in 5% cells | H3 resolution 8 (0.7km) splits load; virtual nodes in Redis Cluster; surge spreads demand |
| **Matching latency tail** | Lock contention + driver timeout | Limit candidates to 5; parallel lock attempts; async notification |
| **WebSocket connection count** | 500K concurrent | Connection sharding (consistent hashing); binary protocol (protobuf); idle timeout |
| **Aurora write throughput** | Ride state updates | Batch trip status updates; async event sourcing for audit; read replicas for queries |
| **Surge recompute frequency** | Every 30s per cell | Incremental update (delta demand/supply); only recompute changed cells |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Component | Scaling Trigger | Mechanism | Limits |
|-----------|-----------------|-----------|--------|
| **Location Service** | CPU > 70%, Network > 5 Gbps | ECS Service Auto Scaling (target tracking) | 500 tasks (ENI limits) |
| **Matching Service** | Queue depth > 100/cell, P99 latency > 1.5s | Custom metric (CloudWatch) → ECS scaling | 100 tasks (lock coordination) |
| **Ride Service** | RPS > 1000/task, CPU > 70% | Standard CPU scaling | 200 tasks |
| **Notification Service** | Connections > 40K/task | Connection count metric → ECS scaling | 1000 tasks (ALB target group limits) |
| **Redis (Geo)** | Memory > 70%, CPU > 60% | ElastiCache Cluster: add shards (online) | 90 shards (Redis Cluster limit) |
| **Aurora** | CPU > 70%, Storage > 80% | Add read replicas (auto); storage auto-scales | 15 read replicas; 128 TB storage |
| **MSK** | Consumer lag > 10K, CPU > 70% | Add partitions (requires topic recreation) | 1000 partitions/cluster |

### Load Balancing

| Layer | Strategy | Health Check |
|-------|----------|--------------|
| **Edge (ALB)** | Round robin + least outstanding requests | HTTP `/health` (200 OK, < 100ms) |
| **API Gateway** | Managed (per-stage throttling) | Integration latency < 500ms |
| **Internal (Service Mesh)** | gRPC round robin + zone affinity | gRPC health checking protocol |
| **WebSocket (Notif Service)** | Consistent hashing (rider_id/driver_id) | Custom: ping/pong every 30s |

**Zone Affinity**: Prefer same-AZ routing for Redis/Aurora to reduce cross-AZ latency (~0.5ms vs ~2ms).

### Fault Tolerance

| Component | Redundancy | Failover Time | Data Loss |
|-----------|------------|---------------|-----------|
| **API Gateway** | Multi-AZ managed | < 1s | None |
| **ECS Services** | 3+ tasks across 3 AZs | < 30s (task replacement) | None (stateless) |
| **ElastiCache Redis** | Cluster mode: 3 AZs, replica per shard | < 30s (automatic failover) | None (sync replication) |
| **Aurora Primary** | Multi-AZ (1 writer + 1 standby) | 60-120s | Zero (synchronous replication) |
| **Aurora Replicas** | 3+ across AZs | < 30s (promotion) | Near-zero (async, < 100ms lag) |
| **MSK** | 3 AZs, ISR min=2 | < 30s (controller failover) | Zero (acks=all) |
| **Kinesis** | 3 AZs, sync replication | < 1min | Zero |

### Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 5 min (single AZ), < 30 min (region) | Multi-AZ active-active; Route53 failover |
| **RPO (Recovery Point Objective)** | 0 (Aurora, MSK), < 1 min (Redis) | Sync replication; Redis AOF every 1s |
| **Multi-Region** | Active-active for top 10 cities | Aurora Global Database; MSK MirrorMaker; Route53 latency routing |
| **Backup** | Daily snapshots + PITR | Aurora: 35-day PITR; S3: cross-region replication |
| **Chaos Engineering** | Monthly | AWS Fault Injection Simulator: AZ loss, latency injection |

### Performance Optimization

| Optimization | Impact |
|--------------|--------|
| **Location batching** | Drivers send 3-5 locations per HTTP request → 60% fewer requests |
| **Redis pipelining** | Location Service pipelines 100 GEOADD → 10x throughput |
| **Connection pooling** | HikariCP (JVM) / pgxpool (Go) → 50% latency reduction |
| **gRPC + protobuf** | Internal service calls → 3x smaller payloads, 2x faster serialization |
| **Read replicas** | Rider history, driver earnings → offload primary |
| **Prepared statements** | Aurora: `PREPARE` for frequent queries → 30% CPU reduction |
| **Redis Lua scripts** | Atomic lock + geo operations → single round-trip |
| **WebSocket binary frames** | Protobuf over WS → 40% bandwidth reduction vs JSON |

---

## 9. Security & Data Protection

### Authentication
- **Riders/Drivers**: Amazon Cognito User Pools (OAuth 2.0 / OIDC)
  - Passwordless login (SMS/Email OTP) + social login
  - JWT access tokens (15 min) + refresh tokens (30 days)
  - MFA optional for drivers (TOTP)
- **Service-to-Service**: AWS IAM Roles for Service Accounts (IRSA) + mTLS via App Mesh
- **API Gateway**: Lambda Authorizer validates JWT, injects `rider_id`/`driver_id` headers

### Authorization
| Resource | Policy |
|----------|--------|
| `POST /rides` | Rider: own requests only |
| `GET /rides/{id}` | Rider: own rides; Driver: assigned rides |
| `POST /drivers/location` | Driver: own location only |
| `WebSocket /drivers/requests` | Driver: own connection only |
| `Admin APIs` | IAM role `OperationsAdmin` |

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.3 everywhere (ALB, API Gateway, MSK, Redis, Aurora, inter-service) |
| **At Rest (Aurora)** | AWS KMS managed keys (AES-256), automatic rotation |
| **At Rest (Redis)** | ElastiCache encryption at rest (KMS) |
| **At Rest (MSK)** | MSK encryption at rest (KMS) |
| **At Rest (S3)** | SSE-S3 (default) + SSE-KMS for PII buckets |
| **Secrets** | AWS Secrets Manager (DB passwords, API keys, JWT secrets) |

### PII / Sensitive Data
| Data | Classification | Handling |
|------|----------------|----------|
| Rider/ Driver PII (name, phone, email) | PII | Encrypted at rest; access logged; minimization in logs |
| Location history | PII (sensitive) | 30-day retention in hot; anonymized for analytics (H3 cell only) |
| Payment tokens | PCI | Never stored; tokenized via Stripe/Adyen |
| Device tokens (FCM/APNs) | PII | Encrypted in DynamoDB; rotated on app reinstall |

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **API abuse (ride spam)** | Rate limit: 10 req/min per rider (API Gateway + Redis token bucket) |
| **Location spoofing** | Server-side validation: speed < 120 km/h, snap to road (map matching) |
| **Driver collusion** | ML anomaly detection on acceptance patterns; surge manipulation detection |
| **Account takeover** | Device fingerprinting; risk-based auth; session revocation on password change |
| **DDoS** | AWS Shield Advanced + WAF rate rules; CloudFront absorption |

### Audit Logging
- **CloudTrail**: All AWS API calls (management events + data events for S3/MSK)
- **Application Audit**: Structured logs (JSON) to CloudWatch → OpenSearch
  - Ride state changes, matching decisions, surge changes, admin actions
  - Correlation ID (`x-request-id`) propagated across all services
- **Retention**: 2 years hot (OpenSearch), 7 years cold (S3 Glacier)

---

## 10. Observability & Operations

### Metrics (CloudWatch + Prometheus/Grafana)

#### Business Metrics
| Metric | Type | Alert Threshold |
|--------|------|-----------------|
| `rides.requested.total` | Counter | — |
| `rides.matched.total` | Counter | — |
| `rides.cancelled.total` | Counter | > 20% of requested |
| `rides.no_drivers.total` | Counter | > 5% of requested |
| `match.latency.p99` | Histogram | > 2s |
| `driver.utilization` | Gauge | < 30% (supply excess) |
| `surge.active_zones` | Gauge | > 50% of zones |
| `driver.earnings.per_hour` | Histogram | — |

#### Infrastructure Metrics
| Metric | Source | Alert Threshold |
|--------|--------|-----------------|
| `ecs.cpu.utilization` | CloudWatch | > 80% for 5min |
| `ecs.memory.utilization` | CloudWatch | > 85% for 5min |
| `redis.cpu.utilization` | CloudWatch | > 70% |
| `redis.memory.used_pct` | CloudWatch | > 80% |
| `aurora.cpu.utilization` | CloudWatch | > 75% |
| `aurora.freeable_memory` | CloudWatch | < 1 GB |
| `msk.consumer_lag` | CloudWatch | > 10K for 5min |
| `msk.under_replicated_partitions` | CloudWatch | > 0 |
| `websocket.active_connections` | Custom | > 80% capacity |
| `alb.target_response_time.p99` | CloudWatch | > 1s |

### Logging
- **Format**: JSON with fields: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `rider_id`/`driver_id`, `message`, `context`
- **Sampling**: 100% for ERROR/WARN; 10% for INFO (tail-based sampling for traces)
- **Destinations**: CloudWatch Logs → OpenSearch (hot 30 days) → S3 (cold 2 years)
- **PII Scrubbing**: Log filter removes `phone`, `email`, `exact_coordinates` (replaced with H3 cell)

### Distributed Tracing (AWS X-Ray)
- **Propagation**: W3C TraceContext headers (`traceparent`, `tracestate`)
- **Instrumentation**: AWS X-Ray SDK (Java/Go/Node.js) + OpenTelemetry Collector sidecar
- **Sampling**: 5% baseline + 100% for errors + 100% for `match.latency > 1s`
- **Key Spans**: 
  - `RideService.createRide` → `MatchingService.findDriver` → `NotificationService.pushToDriver`
  - `LocationService.updateLocation` → `Redis.GEOADD`
  - `SurgeService.recompute`

### Alerting (CloudWatch → PagerDuty)

| Alert | Severity | Condition | Runbook |
|-------|----------|-----------|---------|
| `MatchLatencyP99High` | Critical | `match.latency.p99 > 2s` for 3min | Check Matching Service CPU, Redis latency, queue depth |
| `NoDriversAvailable` | Critical | `rides.no_drivers.rate > 10/min` in any city | Check driver supply, surge activation, driver app health |
| `RedisMemoryHigh` | Warning | `redis.memory.used_pct > 85%` | Scale Redis shards; check for key leaks |
| `AuroraPrimaryFailover` | Critical | RDS event `failover` | Verify writer promotion; check replica lag |
| `MSKConsumerLagHigh` | Warning | `consumer_lag > 10K` for 10min | Scale consumer tasks; check processing errors |
| `WebSocketConnectionsHigh` | Warning | `active_connections > 80% max` | Scale Notification Service; check for connection leaks |
| `SurgeComputationStale` | Warning | `surge.last_update > 5min` | Restart Surge Service; check MSK consumer |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Matching latency spike** | 1. Check Matching Service CPU/memory<br>2. Check Redis Geo latency (`INFO commandstats`)<br>3. Check queue depth per cell | 1. Scale Matching Service<br>2. Add Redis shards if hot cells<br>3. Increase search radius timeout |
| **Driver location stale** | 1. Check Location Service health<br>2. Check Kinesis consumer lag<br>3. Check Redis TTL expiry rate | 1. Restart Location Service tasks<br>2. Scale Kinesis consumers<br>3. Verify driver app connectivity |
| **Aurora write latency** | 1. Check active sessions (`pg_stat_activity`)<br>2. Check long-running queries<br>3. Check storage IOPS | 1. Kill blocking queries<br>2. Scale instance class<br>3. Enable read replicas for reporting |
| **WebSocket disconnect storm** | 1. Check Notif Service CPU/memory<br>2. Check ALB target health<br>3. Check FCM/APNs error rates | 1. Drain unhealthy tasks<br>2. Scale Notif Service<br>3. Implement exponential backoff in client |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale | Alternatives Considered |
|----------|--------|-----------|-------------------------|
| **Geo-indexing** | **H3 (Uber's hexagonal hierarchy) + Redis GEO** | Hierarchical, equal-area cells; efficient k-ring for radius expansion; native Redis GEORADIUS for distance sort | Geohash (rectangular, edge distortion), S2 (Google, complex), QuadTree (manual implementation) |
| **Matching Algorithm** | **Cascading radius + weighted scoring + distributed lock** | Balances quality (nearest/best driver) with speed (progressive expansion); lock ensures 1:1 assignment | Pure nearest (ignores rating/acceptance), Auction-based (high latency), Batch matching (unfair to early requesters) |
| **Location Ingestion** | **Batched HTTP → Redis (not DB)** | 300K writes/sec impossible for Aurora; Redis in-memory geo-index purpose-built | Kafka → Flink → DB (too complex), Direct DB writes (bottleneck) |
| **Driver Assignment Lock** | **Redis SET NX + TTL (15s)** | Sub-ms latency; auto-expiry on crash; simple | ZooKeeper/etcd (higher latency, overkill), DB row lock (slow, connection overhead) |
| **Surge Computation** | **Real-time per H3 cell (Redis counters)** | Sub-second reaction to supply/demand shifts; drives driver repositioning | Batch hourly (too slow), ML prediction only (no real-time signal) |
| **Trip State Machine** | **Aurora (strong consistency) + MSK (event log)** | ACID for payments/legal; event log for analytics/replay | Pure event sourcing (read-after-write lag), Pure DB (no audit trail) |
| **WebSocket Gateway** | **Dedicated Notification Service (ECS Fargate)** | Connection management separated from business logic; horizontal scaling by connection count | API Gateway WebSocket (connection limits, less control), ALB + Lambda (cold starts) |
| **Multi-Region** | **Active-active (top cities) + Aurora Global DB** | < 30s RPO/RTO for regional outage; latency-based routing | Active-passive (higher RTO), Single region (no DR) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **PostgreSQL + PostGIS for geo-index** | Cannot handle 300K location writes/sec; GEORADIUS on 1M rows = 100ms+ |
| **Cassandra for driver locations** | No native geo queries; requires secondary index + full scan |
| **Kafka for location ingestion (not Kinesis)** | Kafka retention not needed for ephemeral locations; Kinesis better for firehose→S3 |
| **gRPC for driver location push** | Mobile networks unreliable for long-lived gRPC; HTTP/2 + batching more resilient |
| **Single global Redis cluster** | Cross-region latency kills geo-query performance; partition by region |
| **Optimistic locking only (no Redis lock)** | Race condition: two matchers pick same driver → double notification → driver confusion |
| **Fixed search radius (3km)** | Rural areas need larger radius; downtown 1km sufficient; adaptive is optimal |

### Bottlenecks & Limitations

| Bottleneck | Current Limit | Mitigation Path |
|------------|---------------|-----------------|
| **Redis Geo single-threaded** | ~100K GEORADIUS/sec per shard | Shard by H3 cell; read replicas for geo queries (Redis 7.2+) |
| **Matching worker coordination** | Lock contention on hot drivers | Reduce lock TTL; candidate pre-filtering; driver-side "busy" flag |
| **Aurora write throughput** | ~50K writes/sec (single writer) | Batch trip updates; async event sourcing; shard by city (future) |
| **WebSocket connection scaling** | ALB target group limit (1000 targets) | Multiple target groups; NLB + custom routing |
| **Surge oscillation** | Rapid multiplier changes confuse drivers | Hysteresis (min 5min between changes); smoothing (EMA) |

### Future Improvements

1. **ML-based Matching**: Replace heuristic scoring with learned model (contextual bandits) optimizing for completion rate, driver earnings, rider wait time
2. **Predictive Positioning**: Use historical demand + events to pre-position drivers (like Uber's "heatmap")
3. **Multi-modal Matching**: Integrate bikes, scooters, transit for first/last mile
4. **Edge Computing**: Run matching at AWS Wavelength / Local Zones for < 10ms latency in dense metros
5. **Driver App Offline Mode**: Local queue for location pings when network unavailable; sync on reconnect
6. **Carbon-aware Routing**: Optimize for emissions (EV drivers, shared rides)

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **H3 + Redis Geo for real-time driver index** — Handles 300K location writes/sec with sub-ms geo-radius queries; hierarchical cells enable progressive search radius expansion
2. **Cascading radius matching with weighted scoring** — Balances match quality (distance, rating, acceptance rate) with P99 < 2s latency; expands from 1km → 10km only when needed
3. **Redis distributed locks (SET NX + TTL) for 1:1 assignment** — Sub-ms lock acquisition; auto-expiry prevents deadlocks; Lua scripts ensure atomic check-and-release
4. **Dual write path: Aurora (strong consistency) + MSK (event log)** — ACID for ride state transitions; immutable event stream for analytics, replay, and downstream consumers
5. **Active-active multi-region with Aurora Global DB** — < 30s failover; latency-based Route53 routing; per-city surge computation isolates blast radius

### Biggest Technical Challenges
1. **Hot cell contention** — Downtown rush hour concentrates 50%+ demand in <5% of H3 cells; solved by H3 resolution 8 (0.7km), Redis Cluster sharding by cell, and surge pricing to redistribute demand
2. **Matching latency tail** — Lock contention + driver response timeout (15s) can push P99; mitigated by limiting to 5 candidates, parallel lock attempts, and async notification
3. **WebSocket scale** — 500K+ persistent connections require connection sharding, binary protocols, and careful drain on deploy
4. **Surge oscillation** — Rapid multiplier changes confuse drivers; solved with hysteresis (5min minimum) and exponential moving average smoothing

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Latency (Location)** | Eventual (LWW) | Strong consistency | Driver location up to 5s stale (acceptable) |
| **Consistency vs Availability (Matching)** | Strong (locks) | Availability during lock contention | Brief unavailability if Redis lock shard down (< 30s failover) |
| **Algorithm Quality vs Speed** | Cascading radius (progressive) | Single global search | Slightly more complex code; much better typical latency |
| **Cost vs Performance** | Redis Cluster (in-memory) | Cheaper disk-based DB | 10x cost for geo-index; justified by 300K writes/sec requirement |

### Potential Follow-up Questions
1. **How would you handle a major event (concert ending) with sudden demand spike?**
   - Pre-compute surge for venue cell; driver repositioning notifications; temporary matching radius expansion; batch matching for queue drain
2. **How to prevent driver "cherry-picking" (rejecting short rides)?**
   - Acceptance rate in scoring; rejection penalties; minimum acceptance rate threshold; surge on short rides
3. **How would you implement "shared rides" (UberPool)?**
   - Multi-rider matching: route optimization (VRP), compatible pickup/dropoff, dynamic pricing split; separate matching pool
4. **What if Redis Geo shard fails during peak?**
   - Multi-AZ replicas auto-failover (< 30s); client retry with exponential backoff; matching workers detect and re-queue affected rides
5. **How to migrate from H3 resolution 8 to 9 (finer cells)?**
   - Dual-write period: write to both resolutions; backfill historical; switch readers; decommission old — zero-downtime migration
6. **How would you add "scheduled rides" (future pickup)?**
   - Separate scheduler service (EventBridge + Step Functions); moves to matching queue 10min before pickup; same matching logic
7. **How to handle driver fraud (GPS spoofing)?**
   - Map-matching (snap to road), speed/acceleration validation, IMU sensor fusion (mobile SDK), ML anomaly detection on trajectories
8. **What's the cost breakdown at scale?**
   - Compute (ECS Fargate): ~40%, Data (Aurora + Redis + MSK): ~35%, Network (ALB + CloudFront + Inter-AZ): ~15%, Observability: ~10%