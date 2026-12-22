# System Design: Elevator Controller

## 1. Problem Understanding

### Problem Statement
Design an elevator controller for a building with N floors and M elevators, optimizing for wait time, energy efficiency, and passenger throughput. The system must serve hall calls (up/down buttons) and car calls (destination floors), handle traffic patterns (up-peak, down-peak, bidirectional), and provide predictable service levels (average wait < 30 seconds, max wait < 2 minutes). Must support emergency return, fire service, and maintenance modes.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Building size** | 10-100 floors, 1-8 elevators typical |
| **Traffic pattern** | Up-peak (morning), down-peak (evening), bidirectional (day), random (off-hours) |
| **Elevator capacity** | 5-20 passengers per car; 250-500 kg load |
| **Response time target** | Average wait ≤ 30s, max wait ≤ 120s |
| **Energy recovery** | Regenerative braking during descent with loaded car |

### Scope & Assumptions
- **In scope**: Call dispatching, floor assignment, traffic optimization, emergency procedures, basic monitoring
- **Out of scope**: Door control mechanics, payment integration, building management system integration, predictive maintenance ML

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Passenger** | Calls elevator from hall (up/down button); enters destination inside car |
| **Elevator** | Moves between floors; serves calls; reports status (position, direction, occupancy) |
| **Building Manager** | Configures elevator count, traffic patterns, energy settings; monitors KPIs |
| **Emergency Services** | Fire department; overrides elevator for emergency evacuation |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Serve hall calls (up/down buttons) and car calls (destination floors) | P0 |
| FR2 | Optimize for wait time and energy efficiency | P0 |
| FR3 | Handle traffic patterns: up-peak, down-peak, bidirectional, random | P1 |
| FR4 | Emergency return: all elevators return to ground floor on fire alarm | P1 |
| FR5 | Maintenance mode: remove individual elevator from service | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Latency**: Call dispatch decision ≤ 100ms | ≤ 100ms |
| NFR2 | **Availability**: 99.5% (one elevator available at all times) | 99.5% |
| NFR3 | **Scalability**: Linear with elevator count | N × single-elevator |
| NFR4 | **Reliability**: Mean time between failures > 50,000 hours | 50K hours |
| NFR5 | **Observability**: Real-time floor position, direction, occupancy | Full visibility |

### Out of Scope
- Door hardware and safety edge mechanisms
- Building automation system (BAS) integration
- Predictive maintenance analytics (ML-based)
- Payment or access control integration

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Building floors** | 20-50 | Typical mid-rise |
| **Elevators per building** | 1-8 | Given |
| **Peak hour trips** | 1,200 per building | 20% of occupied floors × 6 trips/floor/day |
| **Average wait time** | 30s | Target |
| **Max wait time** | 120s | Upper SLA |
| **Daily operations** | 8-hour business day | Standard |

### Read / Write Ratio
- **Read (call status, position lookup)**: 80% — traffic monitoring, display updates, external systems
- **Write (call registration, floor assignment, status update)**: 20% — new calls, dispatch decisions, elevator movement updates
- **Ratio**: 4:1 read-heavy for monitoring; write-heavy during call registration spikes

### Storage Estimation
| Entity | Count | Size/Entry | Total |
|--------|-------|------------|-------|
| **Elevator state (per building)** | 8 elevators | 256 bytes (pos + dir + occ + floor) | ~2 KB per building |
| **Hall call table** | 20 floors × 2 (up/down) | 32 bytes per call | ~640 bytes per building |
| **Car call table** | 20 floors | 32 bytes per call | ~640 bytes per building |
| **Trip history (daily)** | 50 trips | 128 bytes (from, to, time, wait) | ~6.4 KB per day |
| **Event log (hourly)** | 24 entries | 256 bytes (event, elevator, floor) | ~6 KB per day |
| **Total per building** | | | **~1.3 KB** (hot) |
| **Cluster (100 buildings)** | | | **~130 KB** |

**Key observation**: State fits in a single Redis key; no dedicated database needed for core controller logic.

### Bandwidth Estimation
- **Elevator status broadcast**: 8 elevators × 1 Hz × 64 bytes = **512 B/s** per building
- **Call registration**: 10 calls/min × 32 bytes = **533 B/min** (negligible)
- **Monitoring dashboard pull**: 1 min × 256 bytes = **256 B/min** (negligible)

### Key Observations Influencing Architecture
1. **State is tiny** — entire building elevator state fits in a single Redis key; no sharding needed
2. **Latency critical** — dispatch decision must be < 100ms; algorithm must be in-memory, no distributed consensus
3. **Real-time requirements** — GPS-like update frequency not needed; button presses and floor arrivals suffice
4. **Single building per controller** — no cross-building coordination needed (elevators stay within building)

---

## 4. API Design

### API Endpoints

#### Register Hall Call
```
POST /hall-call
Content-Type: application/json

{
  "building_id": "building:123",
  "floor": 5,
  "direction": "up"  # "up" or "down" or null
}
```

Response:
```json
{ "status": "registered", "call_id": "call:abc123" }
```

#### Register Car Call
```
POST /car-call
Content-Type: application/json

{
  "building_id": "building:123",
  "trip_id": "trip:def456",  # optional, generated if not provided
  "destination_floor": 12
}
```

Response:
```json
{ "status": "registered", "trip_id": "trip:def456" }
```

#### Get Elevator State
```
GET /elevator-state/{building_id}
```
Response:
```json
{
  "building_id": "building:123",
  "elevators": [
    { "id": "elv:001", "floor": 3, "direction": "up", "status": "idle", "occupancy": 4, "call_count": 0 },
    { "id": "elv:002", "floor": 10, "direction": "down", "status": "moving", "occupancy": 0, "call_count": 3 }
  ],
  "hall_calls": { "5": "up", "12": "down" },
  "car_calls": { "3": "pressed", "7": "pressed", "15": "pressed" }
}
```

#### Emergency Override (Fire)
```
POST /emergency/return-to-ground
```
Response: `{ "status": "initiated", "message": "All elevators returning to ground floor" }`

### Request / Response (Dispatch Algorithm — internal)
Not a public API; invoked by controller logic. Input: current hall calls + elevator states → Output: which elevator serves which call.

### Authentication / Authorization
- **Internal**: mTLS between controller and elevator firmware; TLS between manager/tenant and controller
- **Emergency**: Physical override pin + separate circuit (not API-based)

### Pagination / Filtering
- Not applicable for single-building state retrieval

### Idempotency
- Hall call registration is idempotent — pressing button multiple times registers one call
- Car call registration is idempotent — same destination pressed multiple times = one call

### Error Handling
| Error Code | Meaning | Retryable |
|------------|---------|-----------|
| 200 | OK | N/A |
| 400 | Invalid floor (1-N), invalid direction | No |
| 404 | Building not found | No |
| 500 | Controller internal error | Yes (with exponential backoff) |
| 503 | Controller overloaded — queued calls persisted | Yes (back off 1-2s) |

---

## 5. Data Model & Database Design

### Core Entities
| Entity | Fields | Type | Store |
|--------|--------|------|-------|
| **Building State** | building_id, elevators[], hall_calls[], car_calls[], timestamp | Document | Redis Hash |
| **Elevator** | id, current_floor, direction, status, occupancy, target_floor[], call_count | Hash | Redis Hash per building |
| **Hall Call** | floor, direction, pressed_at, served_by, served_at | Sorted Set | Redis Sorted Set per building |
| **Car Call** | floor, served_by, served_at, waiting_time | Sorted Set | Redis Sorted Set per building |
| **Event Log** | timestamp, elevator_id, event_type, details | Append-only List | Redis List (per building) |

### Database Selection
- **Primary store**: Redis (tiny state, sub-ms operations, pub/sub for real-time updates, TTL for auto-clear)
- **Alternative**: In-memory only — no disk persistence needed (battery-backed RAM or UPS for controller)
- **Why Redis over alternatives**: Sub-millisecond read/write, pub/sub for real-time updates, TTL-based auto-clear, simple keys — overkill for SQL, too heavy for flat files

### Schema Design (Redis Hash, key=building:{building_id})
```
Building Elevator Controller State:
  - elevators: HASH of elevator IDs → {floor, direction, status, occupancy, target_floors: [..], call_count}
  - hall_calls: SORTED SET key=floor → score=pressed_at, value=direction
  - car_calls: SORTED SET key=floor → score=pressed_at, value=served_status
  - timestamp: INTEGER (last update, unix epoch)
  - version: INTEGER (optimistic concurrency for concurrent call registrations)
```

### Indexing Strategy
- **Primary key**: Redis key `building:{building_id}` — native O(1) access for entire building state
- **Hall call index**: Redis Sorted Set `hall_calls` — sorted by `pressed_at`; `ZRANGE` to get oldest unserved call
- **Car call index**: Redis Sorted Set `car_calls` — sorted by `pressed_at`; supports prioritization (first-pressed-first-served)
- **Elevator index**: Per-elevator hash within building state — `HGETALL elevator:{id}`

### Partitioning / Sharding
- **Per-building** — no sharding needed; single building state ≤ 10 KB; Redis can handle millions of buildings
- **Multi-tenant**: Each building_id isolated; no cross-building data leakage; Redis DB number or key prefix segregates

### Data Lifecycle
- **Hall call**: TTL 30 min (if not served within 30 min, auto-remove; or serve as "stale call" with reduced priority)
- **Car call**: TTL served — auto-removed when elevator reaches destination floor; or TTL 10 min if destination passed
- **Elevator state**: TTL 5 min (no update → assume elevator out of service; controller initiates failover)
- **Event log**: TTL 24 hours (rotated to Kafka for long-term storage; or retained in Redis for 24h then archived)

---

## 6. High-Level Architecture

```mermaid
graph TB
    PassBtn[Hall Buttons] -->|Call| Controller[Elevator Controller]
    CarBtn[Car Panel] -->|Call| Controller
    Controller -->|State| Redis[Redis (Building State)]
    Controller -->|Metrics| Prom[Prometheus]
    Controller -->|Logs| Kafka[Event Log]
    Mgr[Tenant/Manager] -->|API| Controller
    Emergency[Fire Alarm] -->|Override| Controller
    
    style Controller fill:#ff69b4,stroke:#333,stroke-width:2px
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
- **Elevator Controller**: Core dispatch algorithm; call registration; floor assignment; emergency handling; state persistence
- **Redis**: Stores building-wide elevator state; pub/sub for real-time state changes to monitoring dashboards
- **Prometheus**: Scrapes controller metrics (wait times, call counts, elevator status); dashboards in Grafana
- **Kafka**: Event stream for audit trail; long-term analytics; integration with building management system
- **Tenant Dashboard**: Real-time floor displays, wait time estimates, elevator status

### Communication Patterns
- **Synchronous**: Button press → Controller → Dispatch decision → Elevator movement (≤ 100ms for decision)
- **Asynchronous**: Controller → Redis pub/sub → Monitoring dashboards; Controller → Kafka → Audit trail; Emergency signal → all elevators (hardwired + API)

### Technology Choices
- **Controller**: Go or Rust (low-latency, concurrent; ~0.1ms dispatch decision)
- **Redis data structures**: Sorted Sets for call prioritization; Hashes for elevator state; Pub/Sub for real-time updates
- **Algorithm**: Scan-all-elevators approach (optimal for ≤ 8 elevators); no need for complex scheduling algorithms at small scale
- **Real-time updates**: Redis Pub/Sub — dashboard subscribes to `building:{id}:state` channel for live updates

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Dispatch Algorithm (Simplified)
1. Controller reads current state from Redis: all elevator positions, directions, hall calls, car calls
2. Classify current traffic pattern:
   - **Up-peak**: Most calls from lower floors going up
   - **Down-peak**: Most calls from upper floors going down
   - **Bidirectional**: Calls spread across floors both directions
   - **Random**: Calls distributed evenly
3. For each elevator: compute "figure of merit" score:
   - **Wait time contribution**: distance to nearest call floor × traffic weight
   - **Energy efficiency**: minimize unnecessary trips; reward stops on direction path
   - **Load balance**: distribute calls evenly across elevators
   - **Emergency status**: penalize elevators not in emergency return mode
4. Sort elevators by score (best first)
5. Assign each unserved hall call to the best elevator; assign car calls to elevators en route
6. Update Redis: mark call as served_by elevator, update elevator target_floors, increment call_count
7. Publish state change via Redis Pub/Sub → monitoring dashboards update in real-time

### Traffic Pattern Handling
- **Up-peak (morning)**: Elevators start at ground floor, serve upward calls; some reposition to upper floors after drop-off
- **Down-peak (evening)**: Elevators serve downward calls from upper floors; some make return trips to lower floors
- **Bidirectional (day)**: Mixed calls; algorithm balances across all floors; elevators switch direction based on call distribution
- **Random (off-hours)**: Calls evenly spread; algorithm minimizes wait time via round-robin or shortest-wait-first

### Concurrency Handling
- **Atomic call registration**: `HINCR building_state version` + `ZADD hall_calls` within single Redis transaction (MULTI/EXEC)
- **Simultaneous hall/car calls**: Both processed independently; no conflict since different key spaces
- **Real-time state**: Redis single-threaded → no race conditions within one building; across buildings → isolated per building_id

### Consistency Model
- **Call registration**: Strong — Redis transaction ensures call registered once, even with concurrent button presses
- **Dispatch decision**: Strong — reads state after transaction commits; sees latest served calls
- **State synchronization**: Per-building only; no cross-building consistency needed

### Caching Strategy
- **Building state**: Redis (always current; no separate cache needed — source of truth)
- **Dispatch results**: Not cached (computed on each request; ≤ 100ms)
- **Monitoring dashboard**: Subscribes to Redis Pub/Sub for real-time updates (no polling needed)

### Asynchronous Processing
- **State changes → monitoring**: Redis Pub/Sub → Grafana dashboards (real-time, no polling)
- **Event log → analytics**: Controller → Kafka → long-term storage (S3/ClickHouse) — not on critical path
- **Emergency override**: Hardwired circuit + API signal; fire alarm → all elevators immediate return (≤ 5s, independent of controller logic)

### Failure Scenarios
| Failure | Detection | Recovery |
|---------|-----------|----------|
| **Controller crash** | Watchdog timer (5s) → new controller elected (if multi-controller setup) | Redistribute calls via Redis; remaining elevators continue service |
| **Redis downtime** | Heartbeat missed (3× sync interval = 3s) | Manual fallback: building staff use emergency phone; elevators default to manual operation |
| **Simultaneous calls** | Button press race condition | Redis transaction ensures single registration; button LED indicates call registered |
| **Elevator stuck between floors** | Position sensor timeout (10s) | Emergency phone in car; fire service override; maintenance crew dispatch |
| **Hall button stuck** | Continuous call signal ( > 30 min) | Auto-remove call after TTL; driver/passenger awareness sign |

### Bottleneck Analysis
1. **Dispatch algorithm**: O(E × F) where E = elevators (1-8), F = floors (20-50) → trivial (≤ 400 ops); always < 1ms
2. **Redis read latency**: ~0.1ms → well within 100ms budget; network overhead dominates
3. **Pub/Sub broadcast**: ~1ms per subscriber → negligible for dashboard updates
4. **Elevator firmware response**: ~100-500ms (physical movement) — not in controller path; controller decision is instantaneous

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
| Metric | Single Building | 100-Building Cluster | Scaling Factor |
|--------|-----------------|---------------------|----------------|
| **Elevators** | 1-8 | 800 | 100× |
| **Daily calls** | 1,200 | 120K | 100× |
| **State per building** | ≤ 10 KB | ≤ 10 KB (isolated) | N × per-building |
| **Coordinated control** | None needed | Optional inter-building | Per-building isolated |

**Scaling procedure**: Add new building → initialize Redis keys → controller auto-detects; no cross-building coordination required; optional global analytics via Kafka aggregation

### Load Balancing
- **Per-building**: No load balancer needed — single controller per building
- **Multi-controller (large buildings)**: 2-4 controllers shard by floor range (e.g., controller A: floors 1-25, B: 26-50); boundary elevators coordinate via Redis
- **Tenant dashboards**: Redis Pub/Sub — any dashboard can subscribe to any building's state channel

### Fault Tolerance
- **Single controller failure**: Watchdog restart; if not recoverable within 30s, manual override via building emergency panel
- **Redis downtime**: Battery-backed RAM on controller or UPS; elevators default to manual dispatch (staff-operated)
- **Elevator failure**: Remaining elevators redistribute calls; increased wait time but no service loss (unless all elevators fail — rare)
- **Button/stuck call**: TTL auto-removal (30 min); visual indicator on button panel

### Availability & DR
- **RTO (Recovery Time Objective)**: < 30s (watchdog + manual fallback)
- **RPO (Recovery Point Objective)**: 0 (Redis state + event log; or last-known-good from UPS-backed RAM)
- **Multi-building**: Each building independent; no single point of failure across portfolio; optional global dashboard aggregates all buildings

### Performance Optimization
- **Dispatch algorithm**: Pre-compute figure-of-merit scores incrementally; only recompute on call registration/serving (not on timer)
- **Redis Lua script**: Single EVAL for call registration + dispatch → 1 round-trip instead of 3-4
- **State snapshot**: Periodic Redis SAVE (every 60s) + AOF for crash recovery; < 1KB state → fast restart (< 1s)
- **Button debounce**: Hardware + software debounce (200ms min between registrations) → reduces unnecessary registrations

---

## 9. Security & Data Protection

### Authentication (Optional)
- **Tenant/Manager**: API key or JWT with scope `elevator:read` / `elevator:write`
- **Emergency services**: Physical override + separate circuit (not API-authenticated; hardwired)
- **Internal**: mTLS between controller and elevator firmware; TLS between manager and controller

### Authorization (Optional)
- **Tenant**: Can view own building's elevator state; cannot view other tenants' buildings
- **Manager**: Can configure traffic patterns, energy settings; cannot override emergency modes
- **Emergency services**: Physical access only; API override requires separate circuit + pin

### Data Encryption (Optional)
- **In-transit**: TLS 1.2+ between all parties
- **At-rest**: Redis `ACTIVE EXPIRE` + encrypted volumes on controller node
- **Location data**: Not stored long-term; only real-time position during active operations

### PII / Sensitive Data
- **No PII stored** in dispatch system — only floor numbers, elevator IDs, call timestamps
- **Building ID**: Opaque identifier; no personal data linked
- **Audit logs**: Retain 30 days hot (Redis), 90 days warm (Kafka), 7 years cold (S3/Glacier); access via audit query

### Abuse Prevention
- **Call spamming**: Max 1 hall call per floor per 30 min TTL; excess ignored or logged
- **Button flooding**: Hardware debounce (200ms) + software TTL; excessive presses logged for building management
- **Unauthorized access**: API rate limit (10 req/min per API key); excess rejected with 429
- **Emergency misuse**: Audit logged; repeated false alarms flagged to building management

### Audit Logging
- **Logged events**: Call registration, dispatch decision, elevator movement, emergency override, system configuration changes
- **Storage**: Controller → Kafka → S3 (immutable, 7-year retention with Glacier deep archive)
- **Access**: Read-only via Athena; alerts on unusual patterns (e.g., mass call cancellations, emergency override frequency)

---

## 10. Observability & Operations

### Metrics (Prometheus)
| Metric | Type | Description |
|--------|------|-------------|
| `elevator_calls_total` | Counter | Total hall + car calls registered |
| `elevator_wait_time_seconds` | Histogram | Passenger wait time from call to door open p99 |
| `elevator_active_elevators` | Gauge | Number of elevators currently in service |
| `elevator_traffic_pattern` | Gauge | Current pattern: up_peak, down_peak, bidirectional, random |
| `elevator_dispatch_latency_ms` | Histogram | Dispatch decision latency p99 (target ≤ 100ms) |
| `elevator_hall_calls_unserved` | Gauge | Number of unserved hall calls (alert on spike) |
| `elevator_button_presses_total` | Counter | Total button presses (including duplicates) |

### Logging (Structured JSON)
```json
{"time":"2024-01-15T10:00:00Z","level":"INFO","event":"elevator_dispatch","building_id":"bld:123","elevator_id":"elv:001","call_floor":5,"direction":"up","assigned_elevator":"elv:002","wait_seconds":12}
```

### Distributed Tracing (OpenTelemetry)
- **Trace context**: W3C TraceContext from button press → controller → Redis → elevator firmware
- **Spans**: Button press span (0.5-2ms), Dispatch decision span (1-5ms), Elevator movement span (varies 10s-60s), Emergency override span (1-3ms)
- **Sampling**: 100% for emergency events; 20% for normal dispatches

### Alerting
| Alert | Condition | Severity |
|-------|-----------|----------|
| `elevator_wait_spike` | p99 wait > 60s for 10 min (SLA breach) | critical |
| `elevator_no_available` | all elevators busy > 5 min | warning |
| `elevator_dispatch_latency` | p99 latency > 200ms for 5 min | warning |
| `elevator_unserved_calls` | unserved calls > 5 for 10 min | warning |
| `elevator_emergency_overrides` | > 3 in 1 hr (abuse pattern) | info |

### Operational Recovery
1. **Controller crash**: Watchdog restart on same hardware; if unrecoverable, manual dispatch via building emergency panel; elevators operate per hardwired priorities
2. **Redis downtime**: Controller has last-state in RAM (UPS-backed, ~30min battery); if expired, building staff use emergency phones; elevators default to round-robin manual service
3. **Elevator stuck**: Emergency phone in car connects to building management; fire service override accessible via physical key switch; maintenance crew dispatched
4. **Button stuck**: Physical inspection required; software TTL auto-removes after 30 min; button LED turns off to indicate clear

---

## 11. Trade-offs & Design Decisions

| Decision | Chosen | Rejected | Rationale |
|----------|--------|----------|-----------|
| **Algorithm scope** | Per-building single controller | Multi-building coordinated, centralized optimization | Per-building: simpler, no inter-elevator coordination overhead; sufficient for ≤ 8 elevators per building. Multi-building: complex, only needed for sky lobbies/campuses. |
| **Data structure** | Redis Sorted Sets + Hashes | PostGIS + SQL, Flat files + custom index | Redis: sub-ms ops, pub/sub for real-time, TTL auto-clear, simple. SQL: overkill for ≤ 10 KB state. Flat files: no real-time pub/sub, manual persistence. |
| **Traffic pattern detection** | Heuristic-based (call distribution analysis) | ML-based predictive dispatch | Heuristic: simple, transparent, O(E×F) trivial to reason about, no training data needed. ML: better long-term optimization but requires data, training, explainability — overkill for elevator scale. |
| **Call TTL** | 30 min auto-remove | No TTL, manual clearance | TTL: automatic cleanup, prevents stale calls from blocking elevators; manual: staff-administered, error-prone. |
| **Emergency mode** | Hardwired circuit + API signal | Software-only override via API | Hardwired: failsafe (power loss → emergency mode works); Software: depends on controller uptime, single point of failure. |

**Bottlenecks & Limitations**:
- **Elevator count ceiling**: Designed for 1-8 elevators per building; beyond that, coordination complexity increases super-linearly — consider multiple controllers or centralized optimization for > 8
- **Traffic pattern edge cases**: Very large buildings (> 50 floors) with unusual patterns (e.g., hospital, hotel) → may need custom heuristics or ML enhancement
- **Single point of controller**: One controller per building → controller failure → manual fallback; acceptable given low failure rate (< 0.1%/year) and short RTO (< 30s)

**Future Improvements**:
- **ML-based traffic prediction** → forecast up-peak/down-peak based on historical patterns; pre-position elevators before peak starts
- **Predictive maintenance** → sensor data (vibration, power consumption) → predict component failure before outage
- **Destination dispatch (collective control)** → passengers select destination floor at lobby → algorithm optimizes elevator routing collectively (reduces stops, improves energy)
- **Sky lobby / zone control** → for buildings > 30 floors: group elevators serve sub-ranges; reduce wait times via zone-based dispatch

---

## Interview Summary

### Core Architectural Decisions
1. **Per-building single controller** — no inter-building coordination needed for typical buildings (1-8 elevators); simplest architecture, no cross-building consistency overhead
2. **Redis Sorted Sets + Hashes** — O(1) call registration, priority ordering (first-pressed-first-served), trivial state (~10 KB per building)
3. **Figure-of-merit dispatch algorithm** — simple heuristic (distance + traffic weight + load balance) evaluates all elevators; optimal for small N; no need for complex scheduling at this scale
4. **30-min call TTL** — auto-removes stale calls; prevents elevators serving old requests; balance between automation and manual control
5. **Hardwired emergency circuit** — failsafe design; independent of controller uptime; critical for life-safety systems

### Biggest Technical Challenges
1. **Simultaneous hall/car call registration** — concurrent button presses; mitigated with Redis transactions ensuring idempotent registration
2. **Traffic pattern detection accuracy** — must correctly classify up-peak/down-peak/bidirectional/random without over-engineering; heuristic chosen for transparency and simplicity
3. **Emergency override coordination** — hardwired circuit design + API signal; must work even during power loss or controller crash

### Key Trade-offs
- **Algorithm complexity vs. scale**: Figure-of-merit O(E×F) works perfectly for E ≤ 8, F ≤ 50; beyond that, consider zone-based dispatch or centralized optimization — but for typical buildings, simple is better
- **Automation (TTL) vs. manual control**: 30-min TTL auto-clears stale calls vs. staff manually clearing; TTL chosen for operational simplicity and prevention of call starvation
- **Hardwired emergency vs. software-only**: Hardwired circuit adds hardware cost and complexity but provides failsafe guarantees; software-only simpler but relies on controller availability — chose failsafe for life-safety

### Potential Follow-up Questions
1. "How would you handle a building with 12+ elevators? Would you switch to zone-based dispatch or centralized optimization?"
2. "What if passengers enter destination floors at the lobby (collective/destination dispatch)? How does the algorithm change?"
3. "How do you handle the 'phantom call' problem — button mechanically stuck, continuously registering calls?"
4. "Can this design support handicapped-accessible elevators with priority dispatch?"
5. "How would you integrate this with a building management system (BAS) for energy optimization across the portfolio?"

### Design Rationale
The design prioritizes simplicity, predictability, and reliability over sophisticated optimization. Elevator control for 1-8 elevators in a single building is inherently simple: the state is tiny, the algorithm is straightforward, and the requirements are well-understood. Redis provides the right balance of performance and operational friendliness. The figure-of-merit dispatch algorithm is intentionally simple — it evaluates all elevators against clear criteria and picks the best, which works perfectly for the small scale of typical buildings. Hardwired emergency prioritizes life safety above all else. The design is built to be "good enough" for 99% of buildings, with explicit boundaries (1-8 elevators, 20-50 floors) beyond which more complex patterns would require customization.