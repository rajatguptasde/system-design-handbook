# System Design: Ride-Hailing Dispatch

## 1. Problem Understanding

### Problem Statement
Design a real-time ride-hailing dispatch system that matches riders with drivers in high-traffic urban areas, minimizing wait time (target < 3 minutes), balancing supply-demand across geohash/S2/H3 cells, handling dynamic price surges, and supporting multi-region operations with < 1s latency for matching decisions. Must handle 1M+ concurrent trips, 100K+ trips/day per city, and scale globally.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Spatial indexing** | Use H3 hexagonal hierarchy (resolution 9 ~ 5km cells) for driver/rider location tracking |
| **Matching algorithm** | Greedy nearest-driver-first with supply-demand balancing; optional auction-based for high-demand areas |
| **Price surge trigger** | Dynamic based on demand/driver ratio per cell; thresholds per city (e.g., 3x when < 1 driver per 3 riders) |
| **Multi-region routing** | Per-region dispatch center; global ID service for cross-region trips |
| **Location update frequency** | Driver GPS every 2-5 seconds; rider location on app open/close + during trip |

### Scope & Assumptions
- **In scope**: Real-time matching, driver-rider assignment, surge pricing, trip state management, basic GPS tracking
- **Out of scope**: Payment processing (separate gateway), driver onboarding/verification, insurance/liability, multi-modal trips (bike/scooter integration)

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Rider** | Mobile app user requesting a ride; sees driver ETA, price, vehicle info |
| **Driver** | Partner operator with mobile app; receives trip requests; navigates to rider |
| **Dispatch Server** | Core matching algorithm; assigns drivers to riders; manages surge pricing |
| **Operations Center** | Human oversight; monitors dispatch KPIs; handles exceptional cases |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Match rider with nearest available driver within 3 min (95th percentile) | P0 |
| FR2 | Support dynamic surge pricing per geographic cell | P0 |
| FR3 | Handle 1M+ concurrent trips, 100K+ trips/day per city | P0 |
| FR4 | Update driver/rider locations every 2-5 seconds | P1 |
| FR5 | Multi-region dispatch with per-region autonomy, global fallback | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Latency**: Rider-driver matching ≤ 1s p99 | ≤ 1s p99 |
| NFR2 | **Availability**: 99.9% (dispatch server failure → rebalance) | 99.9% |
| NFR3 | **Scalability**: Linear with driver/rider count | N × single-region |
| NFR4 | **Location freshness**: ≤ 5s delay for driver GPS updates | ≤ 5s |
| NFR5 | **Partition tolerance**: Continue operating during network partition between regions | Graceful degradation |

### Out of Scope
- Payment processing and reconciliation
- Driver verification and onboarding
- Insurance and liability management
- Multi-modal (bike, scooter, transit) integration

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Daily active riders** | 1M per city | Given |
| **Daily active drivers** | 50K per city | ~20 riders per driver per day |
| **Peak hourly riders** | 200K | 20% of DAU in 4-hour peak window |
| **Peak hourly trips** | 50K | 25% of hourly riders request trips |
| **Concurrent trips** | 20K | ~40% of peak hourly trips in progress |
| **Location updates/sec** | 2K per city | 50K drivers × 1 update / 25 sec |
| **Matching requests/sec** | 5K | 1 trip every 2 sec during peak |

### Read / Write Ratio
- **Read (location lookup)**: 80% — frequent lookups for nearest driver
- **Write (trip assignment, status update)**: 20% — trip creation, status changes, surge price updates
- **Ratio**: 4:1 read-heavy for matching lookups

### Storage Estimation
| Entity | Count | Size/Entry | Total |
|--------|-------|------------|-------|
| **Driver locations (hot)** | 50K per city | 128 bytes (lat + lon + heading + timestamp) | ~6.4 MB per city |
| **Active trips** | 20K per city | 512 bytes (rider/driver IDs, status, ETAs) | ~10 MB per city |
| **Trip history (daily)** | 100K per city | 256 bytes (pickup/dropoff, time, fare) | ~25 MB per day |
| **Surge price history** | 1K entries/day per city | 128 bytes (cell, multiplier, timestamp) | ~128 KB per day |
| **Total per city (hot)** | | | **~16 MB** |
| **Cluster (10 cities)** | | | **~160 MB** |

**Key observation**: Working set fits in Redis (16 MB < 16 GB typical). Use Redis Geo for driver locations + Hash for trip state.

### Bandwidth Estimation
- **Inbound (driver GPS)**: 2K updates/sec × 128 bytes = **256 KB/s** (2 Mbps) per city
- **Outbound (matching response)**: 5K req/sec × 512 bytes = **2.5 MB/s** (20 Mbps) per city
- **Surge price egress**: 1K updates/day × 128 bytes = **negligible**

### Key Observations Influencing Architecture
1. **Latency budget ≤ 1s** → Matching algorithm must be in-memory; no distributed consensus per match
2. **Spatial locality** → Drivers and riders in same city → co-located in same region/Kubernetes cluster
3. **Location freshness ≤ 5s** → GPS updates every 2-5s; matching uses latest known position
4. **Hot key: "available drivers near rider"** → Geospatial index must support fast range queries

---

## 4. API Design

### API Endpoints

#### Rider: Request Trip
```
POST /ride/request
Content-Type: application/json

{
  "rider_id": "user:12345",
  "pickup_location": { "lat": 37.7749, "lng": -122.4194 },
  "dropoff_location": { "lat": 37.7849, "lng": -122.4294 },
  "ride_type": "standard",   # standard, premium, xl
  "preferences": { " wheelchair_accessible: false }
}
```

Response:
```json
{
  "trip_id": "trip:abc123",
  "driver_id": "driver:67890",
  "estimated_wait_minutes": 2,
  "surge_multiplier": 1.0,
  "estimated_fare": 25.00,
  "driver_info": { "name": "John", "vehicle": "Toyota Camry", "badge": "1234" }
}
```

#### Driver: Update Location
```
POST /driver/location
Content-Type: application/json

{
  "driver_id": "driver:67890",
  "lat": 37.7751,
  "lng": -122.4196,
  "heading": 87,  # degrees true north
  "status": "available"  # available, en_route, offline
}
```

Response: `{ "status": "ok", "last_update": "2024-01-15T10:00:00Z" }`

#### Dispatch: Get Surge Multiplier
```
GET /surge/{h3_resolution9_cell}
```
Response: `{ "cell": "89ic0b571ffffffff", "multiplier": 2.5, "last_updated": "2024-01-15T10:00:00Z", "rationale": "3.2 riders per available driver" }`

### Request / Response (Matching)
This is internal; triggered by rider request POST above.

### Authentication / Authorization
- **Rider**: JWT with rider ID scope `ride:request`
- **Driver**: mTLS + JWT with driver ID scope `ride:accept`
- **Dispatch**: Internal mTLS between services; no external auth

### Pagination / Filtering
- Not applicable for single matching request

### Idempotency
- Rider request is idempotent for same (pickup, dropoff, rider_id) — repeated calls return same trip_id or update existing trip
- Driver location updates are idempotent (last write wins; timestamp determines freshness)

### Error Handling
| Error Code | Meaning | Retryable |
|------------|---------|-----------|
| 200 | Trip requested/accepted | N/A |
| 400 | Invalid location (out of range) | No |
| 408 | No driver available within timeout | Yes (re-request) |
| 429 | Too many rapid requests | Yes (back off 1-2s) |
| 500 | Dispatch internal error | Yes (with exponential backoff) |
| 503 | Dispatch unavailable — fallback to last-known-driver | Yes (user waits, retries) |

---

## 5. Data Model & Database Design

### Core Entities
| Entity | Fields | Type | Store |
|--------|--------|------|-------|
| **Rider Request** | request_id, rider_id, pickup, dropoff, ride_type, surge_mult, status, created_at, updated_at | Document | Redis |
| **Driver Location** | driver_id, lat, lng, heading, timestamp, status | Geo Hash | Redis Geo |
| **Active Trip** | trip_id, rider_id, driver_id, pickup, dropoff, status, surge_mult, created_at, completed_at | Document | Redis Hash |
| **Surge Price** | cell_id (H3), multiplier, effective_from, effective_to, demand_ratio, driver_ratio | Document | Redis Hash |
| **Trip History** | trip_id, rider_id, driver_id, pickup, dropoff, fare, duration, rating | Append-only Log | Kafka → S3 |

### Database Selection
- **Primary store**: Redis (in-memory, sub-ms operations, Redis Geo for spatial index, Hash for trip state)
- **Stream processing**: Kafka (location updates, surge price changes, trip state changes — at-least-once)
- **Long-term analytics**: S3/ClickHouse (trip history, surge patterns, performance metrics)
- **Why Redis over alternatives**: Sub-ms Geo queries, native data structures (Hash, Geo), TTL support, pub/sub for events, cluster mode for scale

### Schema Design (Redis Hash, key=activeTrip:{trip_id})
```
Active Trip (Redis Hash):
  - rider_id: STRING
  - driver_id: STRING
  - pickup_lat: FLOAT, pickup_lng: FLOAT
  - dropoff_lat: FLOAT, dropoff_lng: FLOAT
  - status: STRING ("requested", "accepted", "in_progress", "completed", "cancelled")
  - surge_multiplier: FLOAT (e.g., 1.0, 1.5, 2.0, 3.0)
  - created_at: INTEGER (unix epoch)
  - estimated_arrival: INTEGER (unix epoch, driver ETA)
  - rating: INTEGER (1-5, set on trip completion)
  - fare: FLOAT (final calculated fare)
```

### Schema Design (Redis Geo, key=driverLocations)
```
Driver Locations (Redis Geo, using H3 resolution 9):
  - Each driver mapped to H3 cell via `H3_FROM_GEO(driver_lat, driver_lng)`
  - Geo radius search: `H3_RANGE(resolution=9)` returns ~100 nearby cells
  - Per-driver entry: `driver:<id>` → location (lat, lng, timestamp)
```

### Indexing Strategy
- **Primary key**: Redis key `activeTrip:{trip_id}` — native O(1) access
- **Spatial index**: Redis Geo `driverLocations` — H3 cell-based geohashing for nearest-driver search
- **Surge index**: Redis Hash `surgePrices:{cell_id}` → current multiplier, demand/driver ratio, effective timestamps
- **Partitioning**: Per-region Redis Cluster; each region owns its driver/rider shard

### Partitioning / Sharding
- **Per-region deployment**: Each city/metro area has its own Redis Cluster (3-6 shards)
- **Geo-fencing**: Driver/rider locations confined to region; cross-region trips rare → handled by global fallback
- **Shard key**: `HASH(trip_id) % N` for trip state; `H3_CELL_ID` for surge prices; `HASH(driver_id) % N` for driver locations

### Data Lifecycle
- **Rider request**: TTL 30 min (if no driver accepted, auto-cancel)
- **Driver location**: TTL 10 min (stale after last GPS update; auto-cleared)
- **Active trip**: TTL 4 hours (from trip completion; archived to Kafka then S3)
- **Surge price**: TTL 24 hours (auto-rolls; updated by admin service when ratio changes)
- **Trip history**: Kafka retained 30 days → S3 archival 7 years

---

## 6. High-Level Architecture

```mermaid
graph TB
    Rider[Rider App] -->|POST /ride/request| LB[Load Balancer]
    LB -->|HTTPS| Dispatch[Dispatch Service Instances]
    Dispatch -->|Geo Query| Redis[Redis Cluster (Geo + Hash)]
    Redis -->|Pub/Sub| Kafka[Kafka Topic: ride-events]
    Kafka -->|Consumer| Surge[Surge Pricing Service]
    Kafka -->|Consumer| Trip[Trip State Service]
    Dispatch -->|Metrics| Prom[Prometheus]
    Prom -->|Alerts| Alert[Alertmanager]
    
    style Dispatch fill:#ff69b4,stroke:#333,stroke-width:2px
    style Redis fill:#90ee90,stroke:#333,stroke-width:2px
```

### Architecture Diagram (AWS-Specific)

```mermaid
graph TB
    subgraph Client["Clients"]
        Mobile[Mobile App]
        Web[Web Application]
        Desktop[Desktop Application]
    end

    subgraph Edge["AWS Edge"]
        Route53[Route 53
Latency-based Routing]
        CloudFront[CloudFront CDN
Edge Caching]
        WAF[WAF
DDoS Protection]
    end

    subgraph Gateway["API Gateway Layer (EKS)"]
        ALB[Application Load Balancer
Cross-zone LB]
        GW1[Gateway Node 1
Rate Limiter Middleware]
        GW2[Gateway Node 2
Rate Limiter Middleware]
        GWN[Gateway Node N
Rate Limiter Middleware]
        HPA[Horizontal Pod Autoscaler
CPU + RPS Metric]
    end

    subgraph RateLimit["Rate Storage (Redis Cluster)"]
        Redis[Redis Cluster
Token Buckets]
    end

    subgraph Config["Rule Management (etcd)"]
        Etcd[etcd/Consul
Rate Limit Rules]
    end

    subgraph Monitoring["Monitoring (AWS)"]
        CW[CloudWatch
Metrics]
        XRay[X-Ray
Tracing]
        Alert[PagerDuty
Alerting]
    end

    Mobile --> Route53
    Web --> Route53
    Desktop --> Route53
    Route53 --> CloudFront
    CloudFront --> WAF
    CloudFront --> ALB
    ALB --> GW1
    ALB --> GW2
    ALB --> GWN
    GW1 --> HPA
    GW2 --> HPA
    GWN --> HPA

    GW1 --> Redis
    GW2 --> Redis
    GWN --> Redis

    Redis -->|Config| Etcd

    GW1 -->|Metrics| CW
    GW2 -->|Metrics| CW
    GWN -->|Metrics| CW

    CW -->|Alarms| Alert

### Component Responsibilities
- **Dispatch Service**: Core matching algorithm; nearest-driver search; surge price lookup; trip assignment
- **Redis Cluster**: Stores driver locations (Geo), active trips (Hash), surge prices (Hash), trip state
- **Kafka**: Event stream for location updates, surge changes, trip state transitions
- **Surge Pricing Service**: Monitors demand/driver ratios; updates surge multipliers in Redis
- **Load Balancer**: Routes rider/driver requests across dispatch instances

### Communication Patterns
- **Synchronous**: Rider → LB → Dispatch → Redis → Response (matching: ≤ 1s)
- **Asynchronous**: Driver GPS → Kafka → Dispatch → Redis (location update); Surge change → Redis (multiplier update); Trip completion → Kafka → Analytics

### Technology Choices
- **Redis Geo**: Native spatial index for radius searches (nearest-driver)
- **H3 indexing**: Uber's hexagonal hierarchical spatial index — resolution 9 = ~5km cells, good balance for city-scale
- **Lua scripting**: Atomic trip assignment (claim driver, update rider, create trip — all in one script)
- **Kafka**: 3-replica topic `ride-events`; partition by city for ordering within city

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Rider Request → Driver Matching
1. Rider app sends POST /ride-request with pickup/dropoff locations
2. Dispatch service receives request → H3-encode pickup cell → `H3_RADIUS(pickup_cell, 1)` → ~100 nearby cells
3. Redis Geo `H3_RANGE` → get all drivers in/near those cells with status="available"
4. For each nearby driver: compute haversine distance from driver location to pickup location
5. Sort drivers by distance (ascending) → top 20 candidates
6. Apply supply-demand balancing: if demand_driver_ratio > threshold in cell → apply surge multiplier
7. Lua script atomically: (a) claim nearest driver (set status=en_route), (b) create active trip, (c) return driver info
8. Response returned to rider: driver ETA, vehicle info, surge multiplier, estimated fare
9. Rider sees driver approaching; trip status updates in real-time

### Concurrency Handling
- **Atomic Lua script** for trip assignment: guarantees exactly-one assignment per request
  ```
  -- Lua: claim driver, create trip, return info — all in one Redis EVAL
  -- If driver already assigned to another trip → skip (try next candidate)
  -- If rider already has active trip → return existing trip_id
  ```
- **Driver location freshness**: GPS every 2-5s → matching uses latest known position; max staleness 5s
- **Rider request deduplication**: Same (rider_id, pickup, dropoff) → return existing active trip_id; no duplicate trips
- **Hot key: popular pickup locations** (airports, stadiums) → shard by H3 cell; each cell's drivers localized

### Consistency Model
- **Trip assignment**: Strong — atomic Lua script guarantees exactly-one driver per request
- **Location updates**: Eventual — GPS every 2-5s; matching uses latest known; max staleness 5s
- **Surge pricing**: Eventual — admin updates ratio → system recomputes multiplier → propagates to Redis within ~1s
- **Read-your-writes**: Within same dispatch instance; across instances → eventual (load-balanced)

### Caching Strategy
- **Driver location cache**: Redis Geo (in-memory; auto-TTL 10min)
- **Surge price cache**: Redis Hash with TTL 24h; recomputed when demand/driver ratio changes by > 20%
- **Trip state cache**: Redis Hash with TTL 4h; auto-archive to Kafka on expiry

### Asynchronous Processing
- **Location updates**: Driver GPS → Kafka `ride-events` (partition by city) → Dispatch consumes → updates Redis Geo → no blocking
- **Surge pricing**: Admin service computes ratio → publishes to Kafka → Surge service consumes → updates Redis Hash → new multiplier visible to dispatch within 1s
- **Trip completion**: Dispatch sets trip status=completed → Kafka → Trip State Service → archive to S3 → Redis key TTL expiry → cleanup

### Failure Scenarios
| Failure | Detection | Recovery |
|---------|-----------|----------|
| **No driver available** | Search returns empty after top-K → timeout (30s) | Rider sees "no drivers available"; retry request → different driver pool |
| **Dispatch instance crash** | LB health check failure | LB routes to remaining instances; in-flight trips continue on other instances |
| **Redis Geo downtime** | Geo radius query timeout (2s) | Fallback to last-known-driver positions; rider sees "driver nearby" with extended ETA |
| **Kafka lag** | Consumer lag > 10s | Dispatch uses Redis-only (stale locations but functional); alert on lag |
| **Network partition (inter-region)** | Per-region autonomy → cross-region trips rejected or deferred | Global fallback: dispatch in rider's region handles; if no drivers, rider waits |

### Bottleneck Analysis
1. **Redis Geo radius search**: ~100 drivers per cell → linear scan O(K) where K ≈ 100; acceptable within 1s
2. **Distance calculation**: Haversine for each candidate driver → ~20 candidates × 0.1ms = 2ms; optimize with pre-computed Cartesian coords
3. **Lua script execution**: Atomic trip assignment → ~1-2ms; single-threaded Redis → no contention within shard
4. **Kafka produce latency**: ~2ms per location update → buffered, not on critical path for matching

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
| Metric | Single Region | 10-City Cluster | Scaling Factor |
|--------|--------------|-----------------|----------------|
| **Concurrent trips** | 20K | 200K | 10× |
| **Matching QPS** | 5K | 50K | 10× |
| **Driver locations** | 50K | 500K | 10× |
| **Memory per region** | 50 MB | 500 MB | 10× |

**Scaling procedure**: Add new Redis shard → rebalance Geo indices → add dispatch instance → LB redistributes rider requests; each new region adds independent dispatch cluster

### Load Balancing
- **Rider requests**: Client-side SDK consistent hashing + LB round-robin across dispatch instances
- **Driver location updates**: Partition by driver_id → Kafka partition ensures ordering within city
- **Matching redistribution**: On cluster resize, incremental key migration (1/N of trips shift); no full rebalance

### Fault Tolerance
- **Redis Cluster replication**: Each shard has 1 replica (RF=2); failover via Redis Sentinel
- **Dispatch instance failure**: LB removes failed instance → remaining instances handle increased load (within latency budget)
- **Kafka partition loss**: Replication factor 3 → elect new leader; brief unavailability (≤ 30s)
- **Cross-region degradation**: Per-region autonomy → inter-region trips fall back to manual scheduling or extended wait

### Availability & DR
- **RTO (Recovery Time Objective)**: < 60s (heartbeat + LB rebalance + Redis failover)
- **RPO (Recovery Point Objective)**: 
  - Trip state: 0 (Redis + Kafka replication)
  - Driver locations: ~5s (GPS update interval)
  - Surge prices: ~1s (eventual from admin service)
- **Multi-region**: Each region independent; inter-region trips rare → global fallback with extended ETA; no single point of failure

### Performance Optimization
- **Lua scripting**: Atomic trip assignment in single Redis EVAL → 1 round-trip instead of 3-4
- **H3 precomputation**: `H3_RANGE(resolution=9)` cached per dispatch instance (~100 cells × 100 drivers = 10K entries)
- **Distance approximation**: Use squared Euclidean distance for initial sort → only top-K apply exact haversine
- **Connection pooling**: HTTP keep-alive to Redis; TCP multiplexing for Kafka producers

---

## 9. Security & Data Protection

### Authentication (Optional)
- **Rider**: JWT with scope `ride:request` — identifies rider, links to trip
- **Driver**: mTLS + JWT with scope `ride:accept` — identifies driver, links to trip
- **Internal**: mTLS between dispatch, Redis, Kafka; mutual authentication

### Authorization (Optional)
- **Rider**: Can view own trip status; cannot view other riders' trips or driver details beyond assigned trip
- **Driver**: Can view assigned trip details; cannot view other drivers' locations or trip details
- **Admin**: Can view aggregate metrics; cannot view individual trip details without audit log

### Data Encryption (Optional)
- **In-transit**: TLS 1.3 between all parties (rider app, driver app, dispatch, Redis, Kafka)
- **At-rest**: Redis `INACTIVE-TTL` + encrypted volumes on Kubernetes nodes; Kafka disk encryption
- **Location data**: Anonymized after trip completion (hash driver/rider IDs after 24h)

### PII / Sensitive Data
- **Location data**: Precise lat/lng during active trip; hashed after trip completion (SHA256)
- **Mobile numbers**: Encrypted at rest; only visible to rider/driver within active trip
- **Payment info**: Never stored in dispatch system (handled by separate payment gateway)

### Abuse Prevention
- **Trip spam**: Max 3 active trips per rider ID; excess rejected with 429
- **Driver ghosting**: Max 5 status changes per minute per driver; excess throttled
- **Fake locations**: GPS sanity check (speed < 120 km/h, altitude within city bounds); reject implausible updates
- **Denial of service**: Rate limit rider requests (10 req/min per rider_id); excess queued or rejected

### Audit Logging
- **Logged events**: Trip request, driver accept, trip status changes, surge price updates, cancellations
- **Storage**: Dispatch → Kafka → S3 (immutable, 7-year retention with Glacier deep archive)
- **Access**: Read-only via Athena; alerts on unusual patterns (e.g., mass cancellations, strange surge patterns)

---

## 10. Observability & Operations

### Metrics (Prometheus)
| Metric | Type | Description |
|--------|------|-------------|
| `ride_requests_total` | Counter | Total ride requests submitted |
| `ride_matches_total` | Counter | Successful rider-driver matches |
| `ride_wait_time_seconds` | Histogram | Rider wait time from request to driver accept p99 |
| `ride_active_trips` | Gauge | Currently active trips (per city, per region) |
| `ride_surge_multiplier` | Gauge | Current surge multiplier per H3 cell |
| `ride_driver_locations` | Gauge | Active driver locations count |
| `dispatch_latency_seconds` | Histogram | Dispatch matching latency p99 |
| `kafka_consumer_lag` | Gauge | Consumer lag per partition |

### Logging (Structured JSON)
```json
{"time":"2024-01-15T10:00:00Z","level":"INFO","event":"ride_match","trip_id":"trip:abc123","rider_id":"user:123","driver_id":"driver:678","wait_seconds":2,"surge":1.0,"distance_km":3.2}
```

### Distributed Tracing (OpenTelemetry)
- **Trace context**: W3C TraceContext from rider app → LB → Dispatch → Redis → response
- **Spans**: Ride request span (10-100ms), Matching span (20-200ms), Lua script span (1-3ms), Geo query span (1-5ms)
- **Sampling**: 100% for failed matches (investigation); 20% for successful matches

### Alerting
| Alert | Condition | Severity |
|-------|-----------|----------|
| `ride_wait_time_spike` | p99 wait > 5min for 10 min (unusual) | warning |
| `ride_no_drivers` | matching failures > 10 in 1 min | critical |
| `dispatch_latency_high` | p99 latency > 2s for 5 min | warning |
| `kafka_lag_high` | consumer lag > 10s per partition | warning |
| `surge_price_anomaly` | multiplier changes > 2x within 5 min | warning |

### Operational Recovery
1. **Dispatch instance down**: LB redistributes → remaining instances handle load; in-flight trips continue
2. **Redis Geo downtime**: Fallback to last-known-driver positions (from Redis Hash as backup); riders see extended ETA
3. **Kafka partition loss**: Re-elect leader (3-replica RF); brief unavailability; dispatch uses Redis cache (stale but functional)
4. **Surge price stuck**: Admin manually triggers recompute via API; new multiplier propagates within 1s

---

## 11. Trade-offs & Design Decisions

| Decision | Chosen | Rejected | Rationale |
|----------|--------|----------|-----------|
| **Spatial index** | H3 hexagonal grid | S2 spherical coordinates, QuadTree | H3: resolution 9 = ~5km cells, good for urban; S2: complex hex projection; QuadTree: adaptive resolution, slower range queries |
| **Matching algorithm** | Greedy nearest-driver + Lua atomic | Auction-based, Dijkstra shortest path | Greedy: O(K) where K ≈ 100 drivers near rider; fast, simple. Auction: O(N log N) per rider, higher latency; Dijkstra: shortest path not needed (GPS coords direct) |
| **Consistency** | Strong for trip assignment (Lua), eventual for locations/surge | Strong everywhere | Strong Lua script guarantees exactly-one assignment; strong for locations/surge adds latency without benefit (stale ~5s is acceptable) |
| **Spatial index type** | Redis Geo (in-memory) | PostGIS, Elasticsearch | Redis Geo: sub-ms queries, native TTL, cluster mode. PostGIS: heavier, not in-memory. ES: full-text focus, overkill for geohash |
| **Event stream** | Kafka (3-replica RF) | Pulsar, Kinesis | Kafka: de facto standard, strong ecosystem, 3-replica RF out-of-the-box. Pulsar: multi-tenancy, Kinesis: AWS-locked |

**Bottlenecks & Limitations**:
- **Driver density**: Low driver population areas → longer match times; mitigated with extended ETA or scheduled rides
- **Geohash resolution**: Resolution 9 → ~5km cell size; very large cities may need resolution 8 (~10km) + sub-cell refinement
- **Lua script contention**: Hot pickup locations (airports, stadiums) → many concurrent requests for same few drivers → Lua serialization within shard
- **Cross-city trips**: Rare → handled by manual scheduling or extended wait; not optimized in v1

**Future Improvements**:
- **Auction-based matching** for high-demand surges → better driver-rider allocation
- **Predictive positioning** using ML (predict driver next location based on patterns)
- **Adaptive H3 resolution** → finer cells in dense areas, coarser in sparse areas
- **Edge dispatch** → push matching logic to gateway/edge for < 10ms latency
- **Multi-modal integration** → include bike/scooter options within same dispatch framework

---

## Interview Summary

### Core Architectural Decisions
1. **H3 hexagonal grid + Redis Geo** — sub-ms spatial radius queries for nearest-driver search; resolution 9 balances cell size and query performance
2. **Atomic Lua script for trip assignment** — guarantees exactly-one driver per request; eliminates race conditions without distributed consensus
3. **Per-region dispatch with Kafka event stream** — linear scalability; each region independent; inter-region trips handled via fallback
4. **Greedy nearest-driver matching** — O(K) where K ≈ 100 drivers near rider; fast enough for ≤ 1s latency budget
5. **Surge pricing via demand/driver ratio** — simple, transparent; admin-adjustable thresholds per city

### Biggest Technical Challenges
1. **Hot key contention at popular pickup locations** (airports, stadiums, event venues) → many riders requesting same time → Lua script serialization; mitigated with cell-sharding + pre-computed distance buckets
2. **Driver location staleness** (GPS every 2-5s) → matching uses slightly outdated positions → design choice: 5s freshness acceptable for ETA estimates; could improve with predictive positioning
3. **Lua script hot-spot under extreme concurrency** → many concurrent requests for same few drivers → consider probabilistic assignment or driver pool partitioning

### Key Trade-offs
- **Matching speed vs. driver-rider distance**: Greedy fastest (1s) but may assign longer-distance driver; auction-based better allocation but higher latency (> 2s) — chose speed for rider experience
- **Spatial index complexity vs. performance**: H3 + Redis Geo simplest, fastest setup; PostGIS/Elasticsearch more powerful but operational overhead — chose simplicity for launch
- **Strong consistency (trip assignment) vs. eventual (locations/surge)**: Strong for assignment is non-negotiable (can't assign same driver to two riders); eventual for locations/surge acceptable given 5s-1s freshness windows

### Potential Follow-up Questions
1. "How would you handle a city with 2x the normal driver count during a festival? Would surge pricing automatically adjust?"
2. "What happens if a driver's GPS drops offline mid-trip? How is the trip recovered?"
3. "Can this design support scheduled rides (request ride for tomorrow at 8 AM)?"
4. "How do you prevent a rider from spamming request trips to 'game' the wait time?"
5. "What would you change if you were designing for a moped/scooter platform vs. car-based ride-hailing?"

### Design Rationale
The design prioritizes rider experience (fast matching ≤ 1s) while maintaining driver availability and system scalability. H3 + Redis Geo provides the right balance of spatial query performance and operational simplicity. The atomic Lua script is the key differentiator: it guarantees exactly-one driver assignment without distributed consensus, keeping latency low and correctness high. Per-region deployment with Kafka events enables linear scalability to hundreds of cities without cross-region complexity. Surge pricing via demand/driver ratio is intentionally simple: transparent to riders and drivers, easily adjustable by admins, and avoids the complexity of dynamic ML-based pricing for v1.