# System Design: Airline Reservation System

## 1. Problem Understanding

### Problem Statement
Design a global airline reservation system that handles flight search, seat selection, booking, payment, check-in, and PNR (Passenger Name Record) management. The system must support multiple airlines, GDS (Global Distribution System) integration, multi-region operations, and strict consistency for seat inventory to prevent double-booking.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Scale**: How many flights, seats, bookings per day? | ~100K flights/day, ~10M seats/day, ~5M bookings/day (peak 50K bookings/sec during sales) |
| **Consistency**: Can search show stale availability? | Yes — search is eventually consistent; booking path is strongly consistent (linearizable) |
| **Seat model**: Identified seats (like Ticketmaster) or counted inventory (like hotels)? | **Identified seats** — each seat (e.g., 12F) is a distinct item; seat maps must be accurate |
| **Overbooking**: Is overbooking allowed? | Yes, as business policy (typically 2-5% overbooking factor per fare class) |
| **GDS integration**: Real-time or batch? | Real-time for availability/booking; batch for schedule updates |
| **Multi-region**: Active-active or active-passive? | Active-active for search; active-passive for booking (single writer per seat partition) |
| **Loyalty/ancillaries**: In scope? | Ancillaries (bags, meals, seats) in scope; loyalty points as separate service |

### Scope & Assumptions
**In Scope:**
- Flight search (origin, destination, dates, passengers, cabin class)
- Seat map display with real-time availability
- Seat hold (2-5 min TTL) during checkout
- Booking with payment (saga orchestration)
- PNR generation and management
- Check-in (online, kiosk, mobile) and boarding pass generation
- Flight operations: schedule changes, cancellations, rebooking
- GDS distribution (Amadeus, Sabre, Travelport)
- Multi-region deployment (US-East, EU-West, AP-Southeast)

**Out of Scope:**
- Crew scheduling and aircraft maintenance
- Revenue management / dynamic pricing engine (treated as external service)
- Loyalty program (separate bounded context)
- Airport operations (baggage, gate assignment)
- Cargo operations

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Passenger** | Searches flights, books, manages booking, checks in, gets boarding pass |
| **Travel Agent (GDS)** | Searches/books via GDS APIs (B2B) |
| **Airline Ops Agent** | Manages flights, handles disruptions, rebooks passengers |
| **Check-in Agent** | Airport counter/kiosk check-in, baggage drop |
| **Gate Agent** | Boarding, seat upgrades, standby list |
| **System Admin** | Configures fares, schedules, inventory controls |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Search flights by origin, destination, date range, passengers, cabin class | P0 |
| FR2 | Display seat map with real-time availability per flight | P0 |
| FR3 | Hold selected seats for 2-5 minutes during checkout | P0 |
| FR4 | Book seats with payment, generate PNR (6-char alphanumeric) | P0 |
| FR5 | Modify booking (change flight, date, seats, passengers) | P1 |
| FR6 | Cancel booking with refund per fare rules | P1 |
| FR7 | Online/mobile/kiosk check-in (24h-1h before departure) | P0 |
| FR8 | Generate boarding pass (PDF, mobile wallet, QR code) | P0 |
| FR9 | Handle schedule changes, cancellations, involuntary rebooking | P1 |
| FR10 | GDS availability/booking sync (Edifact/NDC) | P1 |
| FR11 | Ancillary purchase (bags, meals, seat selection, lounge) | P1 |
| FR12 | Waitlist / standby for full flights | P2 |
| FR13 | Group booking (up to 9 passengers per PNR) | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Availability** | 99.99% for booking path; 99.95% for search |
| NFR2 | **Latency (p99)** | Search < 300ms; Seat map < 200ms; Booking < 800ms; Check-in < 500ms |
| NFR3 | **Consistency** | Linearizable for seat inventory; Eventual for search index (≤5s staleness) |
| NFR4 | **Throughput** | 50K bookings/sec peak; 500K searches/sec peak |
| NFR5 | **Durability** | Zero booking loss; RPO=0 for bookings, RPO=5min for search index |
| NFR6 | **Scalability** | Horizontal scaling for stateless services; sharding by flight/route |
| NFR7 | **Multi-region** | Active-active search; active-passive booking per partition; RTO < 5min |
| NFR8 | **Audit/Compliance** | PCI-DSS for payments; GDPR for PII; IATA PNR standards |

### Out of Scope
- Dynamic pricing / revenue management algorithms
- Crew pairing and rostering
- Aircraft maintenance tracking
- Baggage handling system integration
- Airport resource management (gates, slots)
- Loyalty program tier calculation

---

## 3. Capacity Estimation

### Traffic Estimation
| Metric | Value | Calculation |
|--------|-------|-------------|
| **Daily Active Users (DAU)** | 5M | Major airline + partners |
| **Peak Search QPS** | 500,000 | Holiday sales, 100x baseline |
| **Peak Booking QPS** | 50,000 | Flash sales, 20x baseline |
| **Peak Check-in QPS** | 20,000 | 24h before departure wave |
| **Concurrent Seat Holds** | 200,000 | 50K bookings/sec × 4 min hold |
| **GDS Requests/sec** | 100,000 | B2B traffic |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| Flight Search | 95% read / 5% write | Write = schedule updates |
| Seat Map | 99% read / 1% write | Write = hold/release/book |
| Booking | 10% read / 90% write | Heavy write path |
| Check-in | 50% read / 50% write | Read boarding pass, write check-in status |
| PNR Retrieval | 90% read / 10% write | Write = modifications |

### Storage Estimation
| Entity | Count | Row Size | Daily Growth | Total (2 years) |
|--------|-------|----------|--------------|-----------------|
| **Flights** | 100K/day | 500 B | 50 MB | 36 GB |
| **Seats** | 10M/day | 200 B | 2 GB | 1.5 TB |
| **Bookings** | 5M/day | 1 KB | 5 GB | 3.6 TB |
| **PNRs** | 5M/day | 2 KB | 10 GB | 7.3 TB |
| **Passengers** | 15M/day | 500 B | 7.5 GB | 5.5 TB |
| **Seat Holds (Redis)** | 200K concurrent | 300 B | — | 60 MB (TTL) |
| **Search Index (OpenSearch)** | 100K flights × 365 days | 1 KB | 36 GB | 26 TB |
| **Event Log (Kafka)** | 50K events/sec | 500 B | 2 TB/day | 1.5 PB (7-day retention) |

### Bandwidth Estimation
| Direction | Peak | Average |
|-----------|------|---------|
| **Ingress (search, booking requests)** | 500K req/s × 2 KB = 1 GB/s | 100 MB/s |
| **Egress (responses, seat maps, boarding passes)** | 500K resp/s × 10 KB = 5 GB/s | 500 MB/s |
| **Inter-service (Kafka, gRPC)** | 50K events/s × 1 KB = 50 MB/s | 10 MB/s |
| **GDS (Edifact/NDC)** | 100K msg/s × 5 KB = 500 MB/s | 100 MB/s |

### Key Observations
1. **Search is read-heavy** → Dedicated read replicas + OpenSearch index; eventual consistency acceptable
2. **Booking is write-heavy on hot partitions** → Single-writer per flight-date; conditional updates; saga for payment
3. **Seat holds are ephemeral** → Redis with TTL; no durability needed (recreatable)
4. **PNR is the aggregate root** → Sharded by PNR ID; contains booking, passengers, ancillaries
5. **Multi-region** → Search active-active; booking active-passive per flight partition (avoid cross-region 2PC)

---

## 4. API Design

### API Endpoints

#### Flight Search
```
GET /api/v1/flights/search
Query: origin, destination, departureDate, returnDate?, passengers, cabinClass, maxStops, airlines[]
Response: 200 OK
{
  "flights": [
    {
      "flightId": "AA123",
      "airline": "AA",
      "origin": "JFK", "destination": "LAX",
      "departure": "2025-07-15T08:00:00Z",
      "arrival": "2025-07-15T11:30:00Z",
      "durationMinutes": 330,
      "stops": 0,
      "aircraft": "B737-800",
      "cabinClasses": [
        {"class": "ECONOMY", "fareBasis": "Y", "price": 29900, "currency": "USD", "available": 45},
        {"class": "PREMIUM_ECONOMY", "fareBasis": "W", "price": 49900, "currency": "USD", "available": 12},
        {"class": "BUSINESS", "fareBasis": "J", "price": 129900, "currency": "USD", "available": 8}
      ]
    }
  ],
  "page": {"cursor": "abc123", "hasMore": true}
}
```

#### Seat Map
```
GET /api/v1/flights/{flightId}/seat-map?date=2025-07-15
Response: 200 OK
{
  "flightId": "AA123",
  "date": "2025-07-15",
  "cabinLayout": [
    {"row": 1, "seats": [{"seat": "1A", "class": "BUSINESS", "status": "AVAILABLE", "features": ["WINDOW", "LIE_FLAT"]}, ...]},
    {"row": 2, "seats": [{"seat": "2A", "class": "BUSINESS", "status": "HELD", "holdExpiresAt": "2025-07-10T10:05:00Z"}, ...]}
  ],
  "legend": {"AVAILABLE": "Green", "HELD": "Yellow", "OCCUPIED": "Red", "BLOCKED": "Gray"}
}
```

#### Seat Hold
```
POST /api/v1/bookings/holds
Idempotency-Key: <client-generated-uuid>
Request:
{
  "flightId": "AA123",
  "date": "2025-07-15",
  "seats": ["12A", "12B"],
  "passengers": [{"name": "John Doe", "type": "ADULT", "loyaltyId": "AA123456"}],
  "holdDurationMinutes": 5
}
Response: 201 Created
{
  "holdId": "HLD_ABC123",
  "expiresAt": "2025-07-10T10:05:00Z",
  "seats": ["12A", "12B"],
  "totalPrice": 59800,
  "currency": "USD"
}
```

#### Booking (Confirm Hold + Payment)
```
POST /api/v1/bookings
Idempotency-Key: <client-generated-uuid>
Request:
{
  "holdId": "HLD_ABC123",
  "paymentToken": "tok_visa_1234",
  "contactEmail": "john@example.com",
  "contactPhone": "+15551234567",
  "specialRequests": ["VEGETARIAN_MEAL"]
}
Response: 201 Created
{
  "pnr": "X7Y9K2",
  "bookingReference": "BK_AA123_20250715_X7Y9K2",
  "status": "CONFIRMED",
  "flights": [{"flightId": "AA123", "date": "2025-07-15", "seats": ["12A", "12B"]}],
  "passengers": [{"name": "John Doe", "seat": "12A", "ticketNumber": "0012345678901"}],
  "totalPaid": 59800,
  "currency": "USD",
  "issuedAt": "2025-07-10T10:02:15Z"
}
```

#### PNR Retrieval
```
GET /api/v1/pnrs/{pnr}?lastName=Doe
Response: 200 OK
{
  "pnr": "X7Y9K2",
  "bookingReference": "BK_AA123_20250715_X7Y9K2",
  "status": "CONFIRMED",
  "createdAt": "2025-07-10T10:02:15Z",
  "flights": [...],
  "passengers": [...],
  "ancillaries": [{"type": "BAGGAGE", "quantity": 2, "price": 6000}],
  "payment": {"amount": 59800, "currency": "USD", "method": "VISA", "last4": "1234"}
}
```

#### Check-in
```
POST /api/v1/checkin
Request:
{
  "pnr": "X7Y9K2",
  "lastName": "Doe",
  "passengers": [{"passengerId": "PAX_1", "seat": "12A", "baggageCount": 1}],
  "channel": "MOBILE"
}
Response: 200 OK
{
  "boardingPasses": [
    {"passengerId": "PAX_1", "seat": "12A", "boardingGroup": 2, "sequence": 45, "qrCode": "data:image/png;base64,..."}
  ],
  "checkInTime": "2025-07-15T05:30:00Z"
}
```

#### Modify Booking
```
PATCH /api/v1/bookings/{bookingRef}
Idempotency-Key: <uuid>
Request:
{
  "action": "CHANGE_FLIGHT",
  "newFlightId": "AA456",
  "newDate": "2025-07-16",
  "passengers": ["PAX_1"]
}
Response: 200 OK
{
  "pnr": "X7Y9K2",
  "status": "CONFIRMED",
  "flights": [{"flightId": "AA456", "date": "2025-07-16", "seats": ["14C"]}],
  "fareDifference": 15000,
  "currency": "USD"
}
```

#### Cancel Booking
```
DELETE /api/v1/bookings/{bookingRef}
Idempotency-Key: <uuid>
Query: lastName=Doe
Response: 200 OK
{
  "pnr": "X7Y9K2",
  "status": "CANCELLED",
  "refundAmount": 49800,
  "currency": "USD",
  "refundTimelineDays": 7
}
```

### Authentication / Authorization
- **Passenger**: JWT with `sub`=passengerId, `scope`=booking:read booking:write checkin:write
- **Travel Agent (GDS)**: mTLS + API Key; rate limited per PCC (Pseudo City Code)
- **Airline Staff**: SSO (SAML/OIDC) with RBAC roles (OPS_AGENT, GATE_AGENT, ADMIN)
- **Service-to-Service**: mTLS + SPIFFE identities; JWT for async workflows

### Pagination / Filtering
- Search: cursor-based pagination (`cursor`, `limit` max 50)
- Seat map: no pagination (single flight)
- PNR history: cursor pagination with date range filter

### Idempotency
- **All mutating endpoints** require `Idempotency-Key` header (client-generated UUID v4)
- Server stores key → result mapping in Redis (TTL 24h) + PostgreSQL (permanent)
- Duplicate key with different request body → `409 Conflict`
- Duplicate key while first request in-flight → `409 Conflict` (retry after 1s)

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| `400` | Invalid request (validation) | No |
| `409` | Seat no longer available / hold expired / idempotency conflict | Yes (re-fetch seat map) |
| `422` | Fare rules violation (e.g., change not permitted) | No |
| `429` | Rate limited | Yes (exponential backoff) |
| `503` | Service unavailable (circuit open) | Yes |
| `504` | Gateway timeout (payment provider slow) | Yes (idempotent retry) |

---

## 5. Data Model & Database Design

### Core Entities & Relationships
```
Airline (1) ──────< (N) Flight
Flight (1) ──────< (N) FlightInstance (specific date)
FlightInstance (1) ──────< (N) Seat
FlightInstance (1) ──────< (N) FareClassInventory
Seat (1) ──────< (1) SeatHold (ephemeral)
Seat (1) ──────< (1) BookingSeat (when booked)
Booking (1) ──────< (N) BookingSeat
Booking (1) ──────< (N) Passenger
Booking (1) ──────< (1) PNR
Booking (1) ──────< (N) Ancillary
Booking (1) ──────< (1) Payment
```

### Database Selection & Justification

| Data | Store | Justification |
|------|-------|---------------|
| **Flight schedules, seats, bookings, PNRs, passengers, payments** | **Aurora PostgreSQL (Global Database)** | Strong consistency for seat inventory; ACID transactions for booking; relational model fits flight/seat/booking; Global DB for multi-region read replicas |
| **Seat holds (ephemeral, TTL)** | **ElastiCache Redis Cluster** | Sub-millisecond latency; atomic `SET NX EX` for hold acquisition; TTL auto-expiry; pub/sub for hold release events |
| **Flight search index (geo, date, filters)** | **Amazon OpenSearch Service** | Full-text + geo + range queries; eventual consistency (5s lag) acceptable; scales independently |
| **Event log (booking events, seat changes, check-in)** | **Amazon MSK (Kafka)** | Durable event backbone; replay for reconciliation; multiple consumers (search index, analytics, loyalty, GDS) |
| **Boarding passes, documents (PDF, QR codes)** | **S3 + CloudFront** | Immutable objects; CDN for global delivery; signed URLs for access control |
| **GDS message queue (Edifact/NDC)** | **SQS + Lambda** | Reliable async processing; DLQ for failed messages; scales with traffic |

### Schema Design (Aurora PostgreSQL)

```sql
-- Airlines
CREATE TABLE airlines (
    iata_code CHAR(2) PRIMARY KEY,
    icao_code CHAR(3) UNIQUE NOT NULL,
    name VARCHAR(100) NOT NULL,
    country_code CHAR(2) NOT NULL,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Airports
CREATE TABLE airports (
    iata_code CHAR(3) PRIMARY KEY,
    icao_code CHAR(4),
    name VARCHAR(200) NOT NULL,
    city VARCHAR(100) NOT NULL,
    country_code CHAR(2) NOT NULL,
    timezone VARCHAR(50) NOT NULL,
    latitude DECIMAL(9,6),
    longitude DECIMAL(9,6),
    is_active BOOLEAN DEFAULT true
);

-- Aircraft configurations
CREATE TABLE aircraft_types (
    code VARCHAR(10) PRIMARY KEY,  -- e.g., 'B737-800', 'A321neo'
    name VARCHAR(100) NOT NULL,
    total_seats INT NOT NULL,
    cabin_layout JSONB NOT NULL,  -- {rows: [{row: 1, seats: ['A','B','C','D','E','F'], class: 'BUSINESS'}]}
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Flight schedule (template)
CREATE TABLE flights (
    flight_id VARCHAR(20) PRIMARY KEY,  -- e.g., 'AA123'
    airline_iata CHAR(2) REFERENCES airlines(iata_code),
    flight_number VARCHAR(4) NOT NULL,
    origin_iata CHAR(3) REFERENCES airports(iata_code),
    destination_iata CHAR(3) REFERENCES airports(iata_code),
    aircraft_code VARCHAR(10) REFERENCES aircraft_types(code),
    scheduled_departure TIME NOT NULL,  -- local time at origin
    scheduled_arrival TIME NOT NULL,    -- local time at destination
    operating_days SMALLINT NOT NULL,   -- bitmask: 1=Mon, 2=Tue, 4=Wed...
    effective_from DATE NOT NULL,
    effective_to DATE,
    status VARCHAR(20) DEFAULT 'ACTIVE', -- ACTIVE, SUSPENDED, SEASONAL
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);

-- Flight instance (specific date) - PARTITIONED BY flight_date
CREATE TABLE flight_instances (
    instance_id BIGSERIAL,
    flight_id VARCHAR(20) NOT NULL REFERENCES flights(flight_id),
    flight_date DATE NOT NULL,
    actual_departure TIMESTAMPTZ,
    actual_arrival TIMESTAMPTZ,
    status VARCHAR(20) DEFAULT 'SCHEDULED', -- SCHEDULED, DELAYED, CANCELLED, DIVERTED, COMPLETED
    gate VARCHAR(10),
    terminal VARCHAR(10),
    notes TEXT,
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now(),
    PRIMARY KEY (instance_id, flight_date)
) PARTITION BY RANGE (flight_date);

-- Create monthly partitions for flight_instances
-- (automated via pg_partman or migration scripts)

-- Seats for a flight instance - PARTITIONED BY flight_date (same as flight_instances)
CREATE TABLE seats (
    seat_id BIGSERIAL,
    instance_id BIGINT NOT NULL,
    flight_date DATE NOT NULL,
    seat_number VARCHAR(4) NOT NULL,  -- e.g., '12A', '34K'
    cabin_class VARCHAR(20) NOT NULL, -- ECONOMY, PREMIUM_ECONOMY, BUSINESS, FIRST
    fare_basis CHAR(1) NOT NULL,      -- Y, B, M, H, Q, V, W, J, C, D, F, A, P
    status VARCHAR(20) NOT NULL DEFAULT 'AVAILABLE', -- AVAILABLE, HELD, OCCUPIED, BLOCKED
    hold_id VARCHAR(36),              -- UUID of active hold
    hold_expires_at TIMESTAMPTZ,
    booking_seat_id BIGINT,           -- FK to booking_seats when booked
    features JSONB DEFAULT '[]',      -- ["WINDOW", "AISLE", "EXTRA_LEGROOM", "BASSINET", "LIE_FLAT"]
    version INT NOT NULL DEFAULT 1,   -- Optimistic locking
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now(),
    PRIMARY KEY (seat_id, flight_date),
    UNIQUE (instance_id, seat_number, flight_date)
) PARTITION BY RANGE (flight_date);

-- Indexes for seats
CREATE INDEX idx_seats_instance_status ON seats (instance_id, status) WHERE status IN ('AVAILABLE', 'HELD');
CREATE INDEX idx_seats_hold_expires ON seats (hold_expires_at) WHERE hold_expires_at IS NOT NULL;

-- Fare class inventory (counted view for search) - denormalized from seats
CREATE TABLE fare_class_inventory (
    instance_id BIGINT NOT NULL,
    flight_date DATE NOT NULL,
    cabin_class VARCHAR(20) NOT NULL,
    fare_basis CHAR(1) NOT NULL,
    total_seats INT NOT NULL,
    available_seats INT NOT NULL,
    overbook_limit INT DEFAULT 0,     -- additional seats allowed (business policy)
    PRIMARY KEY (instance_id, flight_date, cabin_class, fare_basis)
) PARTITION BY RANGE (flight_date);

-- Bookings
CREATE TABLE bookings (
    booking_id BIGSERIAL PRIMARY KEY,
    booking_reference VARCHAR(30) UNIQUE NOT NULL, -- e.g., 'BK_AA123_20250715_X7Y9K2'
    pnr CHAR(6) UNIQUE NOT NULL,                   -- 6-char alphanumeric
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING', -- PENDING, CONFIRMED, CANCELLED, COMPLETED, NO_SHOW
    contact_email VARCHAR(255) NOT NULL,
    contact_phone VARCHAR(30),
    currency CHAR(3) NOT NULL DEFAULT 'USD',
    total_amount BIGINT NOT NULL,  -- in cents
    paid_amount BIGINT DEFAULT 0,
    idempotency_key VARCHAR(64) UNIQUE,
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now(),
    confirmed_at TIMESTAMPTZ,
    cancelled_at TIMESTAMPTZ
);

CREATE INDEX idx_bookings_pnr ON bookings (pnr);
CREATE INDEX idx_bookings_idempotency ON bookings (idempotency_key);
CREATE INDEX idx_bookings_contact ON bookings (contact_email, contact_phone);

-- Booking seats (junction)
CREATE TABLE booking_seats (
    booking_seat_id BIGSERIAL PRIMARY KEY,
    booking_id BIGINT NOT NULL REFERENCES bookings(booking_id),
    seat_id BIGINT NOT NULL,
    flight_date DATE NOT NULL,
    passenger_id BIGINT NOT NULL,
    fare_basis CHAR(1) NOT NULL,
    fare_amount BIGINT NOT NULL,  -- in cents
    tax_amount BIGINT NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'BOOKED', -- BOOKED, CHANGED, CANCELLED, REFUNDED
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now(),
    UNIQUE (seat_id, flight_date)  -- One booking per seat per date
);

-- Passengers
CREATE TABLE passengers (
    passenger_id BIGSERIAL PRIMARY KEY,
    booking_id BIGINT NOT NULL REFERENCES bookings(booking_id),
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    title VARCHAR(10),  -- MR, MRS, MS, DR, etc.
    date_of_birth DATE,
    gender CHAR(1),     -- M, F, X
    nationality CHAR(3), -- ISO 3166-1 alpha-3
    document_type VARCHAR(20), -- PASSPORT, NATIONAL_ID
    document_number VARCHAR(50),
    document_expiry DATE,
    loyalty_program VARCHAR(20),
    loyalty_number VARCHAR(30),
    passenger_type VARCHAR(20) DEFAULT 'ADULT', -- ADULT, CHILD, INFANT, STUDENT, SENIOR
    special_assistance JSONB DEFAULT '[]',      -- ["WHEELCHAIR", "BLIND", "DEAF"]
    meal_preference VARCHAR(30),
    seat_preference VARCHAR(20), -- WINDOW, AISLE, ANY
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);

-- Ancillaries
CREATE TABLE ancillaries (
    ancillary_id BIGSERIAL PRIMARY KEY,
    booking_id BIGINT NOT NULL REFERENCES bookings(booking_id),
    passenger_id BIGINT REFERENCES passengers(passenger_id), -- NULL = booking-level
    type VARCHAR(30) NOT NULL, -- BAGGAGE, MEAL, SEAT_SELECTION, LOUNGE, WIFI, INSURANCE
    code VARCHAR(20) NOT NULL, -- e.g., 'BAG_23KG', 'MEAL_VEG', 'SEAT_12A'
    quantity INT DEFAULT 1,
    unit_price BIGINT NOT NULL, -- in cents
    total_price BIGINT NOT NULL,
    currency CHAR(3) NOT NULL,
    status VARCHAR(20) DEFAULT 'PURCHASED', -- PURCHASED, CANCELLED, REFUNDED, FULFILLED
    fulfillment_data JSONB DEFAULT '{}',    -- e.g., {"bagTagNumbers": ["AA123456", "AA123457"]}
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);

-- Payments
CREATE TABLE payments (
    payment_id BIGSERIAL PRIMARY KEY,
    booking_id BIGINT NOT NULL REFERENCES bookings(booking_id),
    amount BIGINT NOT NULL, -- in cents
    currency CHAR(3) NOT NULL,
    method VARCHAR(20) NOT NULL, -- CREDIT_CARD, DEBIT_CARD, PAYPAL, APPLE_PAY, GOOGLE_PAY, BANK_TRANSFER, VOUCHER
    provider VARCHAR(30) NOT NULL, -- STRIPE, ADYEN, BRAINTREE, WORLDPAY
    provider_transaction_id VARCHAR(100),
    status VARCHAR(20) NOT NULL, -- INITIATED, AUTHORIZED, CAPTURED, SETTLED, FAILED, REFUNDED, PARTIALLY_REFUNDED
    idempotency_key VARCHAR(64) UNIQUE NOT NULL,
    risk_score INT, -- 0-100
    auth_code VARCHAR(20),
    captured_at TIMESTAMPTZ,
    settled_at TIMESTAMPTZ,
    refunded_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);

-- Seat holds (ephemeral, also in Redis)
CREATE TABLE seat_holds (
    hold_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    instance_id BIGINT NOT NULL,
    flight_date DATE NOT NULL,
    seat_numbers VARCHAR(4)[] NOT NULL,
    passenger_count INT NOT NULL,
    expires_at TIMESTAMPTZ NOT NULL,
    booking_id BIGINT REFERENCES bookings(booking_id), -- Set when converted to booking
    created_at TIMESTAMPTZ DEFAULT now()
) PARTITION BY RANGE (flight_date);

CREATE INDEX idx_seat_holds_expires ON seat_holds (expires_at) WHERE booking_id IS NULL;

-- Check-in
CREATE TABLE checkins (
    checkin_id BIGSERIAL PRIMARY KEY,
    booking_id BIGINT NOT NULL REFERENCES bookings(booking_id),
    passenger_id BIGINT NOT NULL REFERENCES passengers(passenger_id),
    seat_id BIGINT REFERENCES seats(seat_id),
    flight_date DATE NOT NULL,
    channel VARCHAR(20) NOT NULL, -- MOBILE, WEB, KIOSK, COUNTER, AGENT
    boarding_group INT,
    boarding_sequence INT,
    baggage_count INT DEFAULT 0,
    baggage_tags VARCHAR(20)[], -- e.g., ['AA123456', 'AA123457']
    boarding_pass_url VARCHAR(500), -- S3 signed URL
    qr_code_data TEXT, -- Encoded boarding pass data
    checked_in_at TIMESTAMPTZ DEFAULT now(),
    UNIQUE (booking_id, passenger_id, flight_date)
);

-- Waitlist
CREATE TABLE waitlist (
    waitlist_id BIGSERIAL PRIMARY KEY,
    instance_id BIGINT NOT NULL,
    flight_date DATE NOT NULL,
    cabin_class VARCHAR(20) NOT NULL,
    fare_basis CHAR(1) NOT NULL,
    passenger_id BIGINT NOT NULL REFERENCES passengers(passenger_id),
    priority INT DEFAULT 0, -- Higher = better priority (status, fare, time)
    status VARCHAR(20) DEFAULT 'WAITING', -- WAITING, CLEARED, EXPIRED, CANCELLED
    requested_at TIMESTAMPTZ DEFAULT now(),
    cleared_at TIMESTAMPTZ,
    UNIQUE (instance_id, flight_date, cabin_class, fare_basis, passenger_id)
);
```

### OpenSearch Index (Flight Search)
```json
PUT /flights-search
{
  "settings": {
    "number_of_shards": 24,
    "number_of_replicas": 1,
    "refresh_interval": "5s"
  },
  "mappings": {
    "properties": {
      "flight_id": { "type": "keyword" },
      "airline": { "type": "keyword" },
      "origin": { "type": "keyword" },
      "destination": { "type": "keyword" },
      "route": { "type": "keyword" },  -- "JFK-LAX"
      "departure_date": { "type": "date" },
      "departure_time": { "type": "time" },
      "arrival_time": { "type": "time" },
      "duration_minutes": { "type": "integer" },
      "stops": { "type": "integer" },
      "aircraft": { "type": "keyword" },
      "cabin_classes": {
        "type": "nested",
        "properties": {
          "class": { "type": "keyword" },
          "fare_basis": { "type": "keyword" },
          "price": { "type": "long" },  -- cents
          "currency": { "type": "keyword" },
          "available": { "type": "integer" }
        }
      },
      "min_price": { "type": "long" },
      "max_price": { "type": "long" },
      "status": { "type": "keyword" }
    }
  }
}
```

### Partitioning / Sharding Strategy

| Table | Partition Key | Strategy |
|-------|---------------|----------|
| `flight_instances` | `flight_date` (monthly) | Time-based; 2-year rolling; old partitions archived to S3/Parquet |
| `seats` | `flight_date` (monthly) | Co-located with `flight_instances`; same partition boundaries |
| `fare_class_inventory` | `flight_date` (monthly) | Co-located |
| `seat_holds` | `flight_date` (monthly) | Co-located; TTL cleanup job |
| `bookings` | `pnr` (hash) | 64 logical shards by `hash(pnr) % 64`; each shard = Aurora writer endpoint |
| `booking_seats` | `booking_id` (hash) | Co-located with `bookings` via foreign key |
| `passengers` | `booking_id` (hash) | Co-located |
| `payments` | `booking_id` (hash) | Co-located |
| `checkins` | `flight_date` (monthly) | Time-based; 1-year retention |

**Sharding Rationale:**
- **Flight/Seat data**: Partitioned by date because queries are always for a specific date/range; enables partition pruning; old data archived
- **Booking/PNR data**: Sharded by PNR hash because bookings are accessed by PNR; distributes load evenly; no cross-shard transactions needed (one booking = one PNR)

### Data Lifecycle
| Data | Retention | Archival |
|------|-----------|----------|
| Flight schedules | 2 years future + 1 year history | S3/Parquet → Athena/Redshift Spectrum |
| Seats / Inventory | 2 years future + 1 year history | Same |
| Bookings / PNRs | 7 years (regulatory) | Cold storage (S3 Glacier) after 2 years |
| Payments | 7 years (PCI-DSS) | Encrypted archive |
| Seat holds | TTL 5 min (Redis) + 24h (PG) | Auto-expire |
| Search index | Rolling 2 years | Rebuild from flight schedule |
| Kafka events | 7 days (hot) → 1 year (cold, S3) | Tiered storage |
| Boarding passes | 1 year | S3 Glacier |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Clients"]
        Web[Web App]
        Mobile[Mobile App]
        Kiosk[Airport Kiosk]
        Agent[Agent Desktop]
        GDS[GDS / Travel Agents]
    end

    subgraph Edge["Edge Layer"]
        DNS[DNS / Route 53]
        CDN[CDN / CloudFront]
        WAF[WAF / Rate Limit]
        GW[API Gateway]
    end

    subgraph Search["Search Path (Read-Optimized)"]
        SearchSvc[Flight Search Service]
        OS[(OpenSearch Index)]
        Cache[(Redis Cache)]
    end

    subgraph Booking["Booking Path (Write-Optimized)"]
        BookingSvc[Booking Service]
        SeatSvc[Seat Inventory Service]
        HoldSvc[Seat Hold Service]
        PaymentSvc[Payment Service]
        PNRsvc[PNR Service]
        AuroraW[(Aurora Primary Writer)]
        AuroraR[(Aurora Read Replicas)]
        Redis[(ElastiCache Redis)]
    end

    subgraph Async["Async / Event Layer"]
        MSK[(MSK / Kafka)]
        Outbox[Outbox Processor]
        SearchIdx[Search Indexer]
        GDSSync[GDS Sync Service]
        Analytics[Analytics / ML]
        Notif[Notification Service]
    end

    subgraph Checkin["Check-in / Operations"]
        CheckinSvc[Check-in Service]
        BoardingSvc[Boarding Service]
        OpsSvc[Operations Service]
    end

    subgraph External["External Systems"]
        PSP[Payment Providers]
        GDSExt[Amadeus / Sabre / Travelport]
        EmailSvc[Email / SMS Provider]
        Wallet[Apple/Google Wallet]
    end

    Client --> DNS
    DNS --> CDN
    CDN --> WAF
    WAF --> GW

    GW --> SearchSvc
    SearchSvc --> OS
    SearchSvc --> Cache

    GW --> BookingSvc
    BookingSvc --> SeatSvc
    BookingSvc --> HoldSvc
    BookingSvc --> PaymentSvc
    BookingSvc --> PNRsvc
    SeatSvc --> AuroraW
    HoldSvc --> Redis
    PNRsvc --> AuroraW
    PaymentSvc --> AuroraW
    PaymentSvc --> PSP

    BookingSvc --> MSK
    SeatSvc --> MSK
    PaymentSvc --> MSK
    PNRsvc --> MSK
    CheckinSvc --> MSK

    MSK --> Outbox
    Outbox --> SearchIdx
    Outbox --> GDSSync
    Outbox --> Analytics
    Outbox --> Notif

    GW --> CheckinSvc
    CheckinSvc --> AuroraR
    CheckinSvc --> BoardingSvc
    OpsSvc --> AuroraW
    OpsSvc --> MSK

    Notif --> EmailSvc
    Notif --> Wallet
    GDSSync --> GDSExt
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph Client["Clients"]
        Web[Web / Mobile App]
        Kiosk[Airport Kiosk]
        Agent[Agent Desktop]
        GDS[GDS Partners]
    end

    subgraph Edge["Global Edge (AWS)"]
        Route53[Route 53<br/>Latency-based Routing]
        CloudFront[CloudFront CDN<br/>Edge Caching + WAF]
        APIGW[API Gateway<br/>REST + WebSocket<br/>Auth / Rate Limit / Throttle]
    end

    subgraph Search["Search Path (Active-Active Multi-Region)"]
        SearchLambda[Lambda: Flight Search<br/>Node.js 20 / Java 21]
        OpenSearch[OpenSearch Service<br/>Multi-AZ, 24 Shards<br/>UltraWarm for History]
        ElastiCacheSearch[ElastiCache Redis<br/>Cluster Mode Enabled<br/>Search Result Cache]
    end

    subgraph Booking["Booking Path (Active-Passive per Partition)"]
        BookingLambda[Lambda: Booking Orchestrator<br/>Step Functions State Machine]
        SeatLambda[Lambda: Seat Inventory<br/>Java 21 / Spring Boot]
        HoldLambda[Lambda: Seat Hold Manager<br/>Go 1.22]
        PaymentLambda[Lambda: Payment Processor<br/>Node.js 20]
        PNRLambda[Lambda: PNR Generator<br/>Go 1.22]
        
        AuroraGlobal[Aurora PostgreSQL<br/>Global Database<br/>Primary: us-east-1<br/>Secondaries: eu-west-1, ap-southeast-1]
        ElastiCacheBooking[ElastiCache Redis<br/>Cluster Mode Enabled<br/>Seat Holds + Idempotency Keys]
    end

    subgraph Async["Event Backbone (MSK)"]
        MSK[MSK (Kafka)<br/>3-AZ, IAM Auth<br/>Topics: booking.events, seat.events, payment.events, checkin.events]
        SchemaRegistry[Glue Schema Registry<br/>Avro/Protobuf]
    end

    subgraph Processing["Event Consumers"]
        SearchIndexer[Lambda: Search Indexer<br/>OpenSearch Bulk API]
        GDSSync[Lambda: GDS Sync<br/>Edifact/NDC Translator]
        Analytics[Kinesis Data Analytics<br/>Flink: Real-time Dashboards]
        Notifications[Lambda: Notifications<br/>SES / SNS / Pinpoint]
        Reconciliation[Lambda: Reconciliation<br/>Daily Batch Jobs]
    end

    subgraph Checkin["Check-in / Boarding"]
        CheckinLambda[Lambda: Check-in Service<br/>Java 21]
        BoardingLambda[Lambda: Boarding Service<br/>Go 1.22]
        S3Boarding[S3: Boarding Passes<br/>Intelligent Tiering + CloudFront]
    end

    subgraph Ops["Operations / Admin"]
        OpsLambda[Lambda: Ops Service<br/>Schedule Changes, Rebooking]
        StepFnOps[Step Functions: Disruption Workflow<br/>Rebook → Notify → Compensate]
    end

    subgraph External["External Integrations"]
        PSP[Payment Providers<br/>Stripe / Adyen / Braintree]
        GDSProviders[Amadeus / Sabre / Travelport<br/>MQ / HTTPS]
        EmailProvider[SES / SendGrid / Twilio]
        WalletPass[Apple Wallet / Google Wallet API]
    end

    subgraph Observability["Observability"]
        CW[CloudWatch Metrics / Logs]
        XRay[X-Ray Distributed Tracing]
        Grafana[Grafana Dashboards]
        Alerts[CloudWatch Alarms + SNS]
    end

    Client --> Route53
    Route53 --> CloudFront
    CloudFront --> APIGW

    APIGW --> SearchLambda
    SearchLambda --> OpenSearch
    SearchLambda --> ElastiCacheSearch

    APIGW --> BookingLambda
    BookingLambda --> SeatLambda
    BookingLambda --> HoldLambda
    BookingLambda --> PaymentLambda
    BookingLambda --> PNRLambda
    
    SeatLambda --> AuroraGlobal
    HoldLambda --> ElastiCacheBooking
    PNRLambda --> AuroraGlobal
    PaymentLambda --> AuroraGlobal
    PaymentLambda --> PSP

    BookingLambda --> MSK
    SeatLambda --> MSK
    PaymentLambda --> MSK
    PNRLambda --> MSK
    CheckinLambda --> MSK

    MSK --> SearchIndexer
    MSK --> GDSSync
    MSK --> Analytics
    MSK --> Notifications
    MSK --> Reconciliation

    APIGW --> CheckinLambda
    CheckinLambda --> AuroraGlobal
    CheckinLambda --> BoardingLambda
    BoardingLambda --> S3Boarding
    BoardingLambda --> WalletPass

    OpsLambda --> AuroraGlobal
    OpsLambda --> StepFnOps
    StepFnOps --> Notifications
    StepFnOps --> BookingLambda

    Notifications --> EmailProvider
    GDSSync --> GDSProviders

    SearchLambda -.-> CW
    BookingLambda -.-> CW
    SeatLambda -.-> CW
    MSK -.-> CW
    All -.-> XRay
    CW --> Grafana
    CW --> Alerts
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | TLS termination, auth (JWT/mTLS), rate limiting, request routing, throttling | API Gateway (REST + WebSocket) |
| **Flight Search Service** | Query OpenSearch + Redis cache; geo/date/price filters; cursor pagination | Lambda (Node.js) / OpenSearch |
| **Seat Inventory Service** | Authoritative seat state; conditional updates; hold → book transitions; version checking | Lambda (Java) / Aurora Primary |
| **Seat Hold Service** | Atomic hold acquisition (Redis `SET NX EX`); TTL management; hold extension; release on expiry | Lambda (Go) / ElastiCache Redis |
| **Booking Orchestrator** | Saga orchestration: hold → payment → confirm → PNR → events; compensation on failure | Step Functions + Lambda |
| **Payment Service** | Idempotent charge/capture/refund; provider abstraction; risk scoring; 3DS support | Lambda (Node.js) / Stripe/Adyen |
| **PNR Service** | PNR generation (6-char alphanumeric, collision-resistant); PNR lifecycle; retrieval | Lambda (Go) / Aurora |
| **Check-in Service** | Online/kiosk/counter check-in; seat assignment; baggage tags; boarding pass generation | Lambda (Java) / Aurora Read Replica |
| **Boarding Service** | Gate operations; boarding groups; sequence numbers; standby/upgrade processing | Lambda (Go) / Aurora |
| **Operations Service** | Schedule changes, cancellations, involuntary rebooking, disruption management | Lambda + Step Functions |
| **GDS Sync Service** | Bidirectional sync with Amadeus/Sabre/Travelport; Edifact/NDC translation | Lambda + SQS + MSK |
| **Search Indexer** | Consumes seat/booking events → updates OpenSearch (availability counts) | Lambda / OpenSearch Bulk API |
| **Notification Service** | Email/SMS/push for booking confirmation, check-in reminder, gate change, disruption | Lambda + SES/SNS/Pinpoint |

### Communication Patterns

| Interaction | Pattern | Protocol | Reason |
|-------------|---------|----------|--------|
| Client → API Gateway | Synchronous | HTTPS/REST, WebSocket | Low latency, request-response |
| Search Service → OpenSearch | Synchronous | OpenSearch REST | Sub-100ms query latency |
| Booking → Seat Inventory | Synchronous | gRPC (internal) | Strong consistency, low latency |
| Booking → Payment | Synchronous (with async fallback) | HTTPS + Idempotency Key | Payment provider latency; saga compensation |
| Booking → PNR | Synchronous | gRPC | Single-writer per PNR shard |
| Services → MSK | Asynchronous | Kafka Producer API | Event backbone, decoupling, replay |
| MSK → Consumers | Asynchronous | Kafka Consumer Groups | Independent scaling, ordering per partition |
| GDS Sync → GDS Providers | Asynchronous | MQ / HTTPS / Edifact | Legacy protocol, reliability |
| Check-in → Boarding Pass | Asynchronous | S3 + CloudFront | Large objects, CDN delivery |

### Request / Data Flow: Booking a Flight

```mermaid
sequenceDiagram
    participant U as User
    participant GW as API Gateway
    participant BO as Booking Orchestrator (Step Functions)
    participant HS as Hold Service (Redis)
    participant SI as Seat Inventory (Aurora)
    participant PS as Payment Service
    participant PN as PNR Service
    participant MSK as Kafka
    participant SI2 as Search Indexer

    U->>GW: POST /bookings/holds {flightId, date, seats[]}
    GW->>BO: Start Hold Saga
    BO->>HS: Acquire holds (SET NX EX 300s)
    HS-->>BO: Hold IDs + Expiry
    BO-->>U: 201 {holdId, expiresAt, seats[]}

    U->>GW: POST /bookings {holdId, paymentToken, idempotencyKey}
    GW->>BO: Start Booking Saga
    
    par Payment & Seat Confirmation
        BO->>PS: Charge payment (idempotencyKey)
        PS->>PSP: Authorize + Capture
        PSP-->>PS: Success
        PS-->>BO: Payment confirmed
    and
        BO->>SI: Confirm seats (UPDATE ... WHERE status='HELD' AND hold_id=?)
        SI->>SI: Conditional update, version check
        SI-->>BO: Seats confirmed (OCCUPIED)
    end
    
    BO->>PN: Generate PNR
    PN->>Aurora: INSERT booking + passengers + seats (single TX)
    PN-->>BO: PNR (e.g., X7Y9K2)
    
    BO->>MSK: Publish BookingConfirmed event
    MSK->>SI2: Update OpenSearch availability
    MSK->>Notif: Send confirmation email
    MSK->>GDSSync: Sync to GDS
    
    BO-->>U: 201 {pnr, bookingRef, status: CONFIRMED, tickets[]}
```

---

## 7. Deep Dives & Critical Workflows

### 7.1 Core Workflow: Seat Hold → Booking (Saga Orchestration)

The booking flow uses a **choreographed saga with a central orchestrator (Step Functions)** to ensure exactly-once semantics across seat inventory, payment, and PNR generation.

#### Step Functions State Machine
```json
{
  "Comment": "Booking Saga Orchestrator",
  "StartAt": "AcquireSeatHolds",
  "States": {
    "AcquireSeatHolds": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789:function:SeatHoldAcquire",
      "Retry": [{"ErrorEquals": ["States.ALL"], "IntervalSeconds": 1, "MaxAttempts": 3, "BackoffRate": 2}],
      "Catch": [{"ErrorEquals": ["SeatUnavailable"], "Next": "HoldFailed"}],
      "Next": "ProcessPayment"
    },
    "ProcessPayment": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789:function:PaymentCharge",
      "Retry": [{"ErrorEquals": ["PaymentProviderTimeout"], "IntervalSeconds": 2, "MaxAttempts": 3}],
      "Catch": [
        {"ErrorEquals": ["PaymentDeclined"], "Next": "ReleaseHolds"},
        {"ErrorEquals": ["PaymentProviderError"], "Next": "PaymentRetryQueue"}
      ],
      "Next": "ConfirmSeats"
    },
    "ConfirmSeats": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789:function:SeatConfirm",
      "Retry": [{"ErrorEquals": ["OptimisticLockFailure"], "IntervalSeconds": 1, "MaxAttempts": 3}],
      "Catch": [{"ErrorEquals": ["SeatNoLongerHeld"], "Next": "RefundPayment"}],
      "Next": "GeneratePNR"
    },
    "GeneratePNR": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789:function:PNRGenerate",
      "Next": "PublishEvents"
    },
    "PublishEvents": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789:function:EventPublish",
      "End": true
    },
    "ReleaseHolds": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789:function:SeatHoldRelease",
      "Next": "HoldFailed"
    },
    "RefundPayment": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789:function:PaymentRefund",
      "Next": "ReleaseHolds"
    },
    "PaymentRetryQueue": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789:function:PaymentEnqueueRetry",
      "End": true
    },
    "HoldFailed": {
      "Type": "Fail",
      "Error": "BookingFailed",
      "Cause": "Unable to secure seats or payment"
    }
  }
}
```

#### Seat Hold Acquisition (Redis)
```go
// Lambda: SeatHoldAcquire
func AcquireHolds(ctx context.Context, req HoldRequest) (HoldResponse, error) {
    // 1. Validate seats exist and are AVAILABLE in Aurora (read replica)
    seats, err := seatRepo.GetSeatsForHold(ctx, req.FlightInstanceID, req.SeatNumbers)
    if err != nil { return nil, err }
    for _, s := range seats {
        if s.Status != "AVAILABLE" {
            return nil, SeatUnavailableError{Seat: s.Number}
        }
    }

    // 2. Atomic acquire in Redis using Lua script (all-or-nothing)
    holdID := uuid.New()
    luaScript := `
        local holdKey = KEYS[1]
        local seatsKey = KEYS[2]
        local ttl = tonumber(ARGV[1])
        local holdData = ARGV[2]
        
        -- Check all seats are free
        for i=3, #ARGV do
            if redis.call('EXISTS', ARGV[i]) == 1 then
                return {err="SEAT_TAKEN", seat=ARGV[i]}
            end
        end
        
        -- Acquire all
        redis.call('SET', holdKey, holdData, 'EX', ttl, 'NX')
        for i=3, #ARGV do
            redis.call('SET', ARGV[i], holdKey, 'EX', ttl, 'NX')
            redis.call('SADD', seatsKey, ARGV[i])
        end
        return {ok=holdKey}
    `
    
    keys := []string{fmt.Sprintf("hold:%s", holdID), fmt.Sprintf("hold:seats:%s", holdID)}
    args := []interface{}{300, holdDataJSON} // 5 min TTL
    for _, seat := range req.SeatNumbers {
        args = append(args, fmt.Sprintf("seat:%s:%s", req.FlightInstanceID, seat))
    }
    
    result, err := redis.Eval(ctx, luaScript, keys, args...).Result()
    if err != nil { return nil, err }
    
    // 3. Persist hold metadata to Aurora (async, best-effort)
    go persistHoldMetadata(ctx, holdID, req)
    
    return HoldResponse{HoldID: holdID, ExpiresAt: time.Now().Add(5*time.Minute)}, nil
}
```

#### Seat Confirmation (Aurora - Conditional Update)
```sql
-- Lambda: SeatConfirm
-- Runs in a single transaction per flight instance (shard)
BEGIN;

-- 1. Verify holds still valid and belong to this booking attempt
SELECT seat_id, version, hold_id, hold_expires_at
FROM seats
WHERE instance_id = $1 AND seat_number = ANY($2) AND flight_date = $3
FOR UPDATE;  -- Pessimistic lock for the confirmation phase

-- Application verifies: hold_id matches, hold_expires_at > now(), status = 'HELD'

-- 2. Conditional update to OCCUPIED
UPDATE seats
SET status = 'OCCUPIED',
    hold_id = NULL,
    hold_expires_at = NULL,
    booking_seat_id = $4,  -- New booking_seat row ID
    version = version + 1,
    updated_at = now()
WHERE instance_id = $1 
  AND seat_number = ANY($2)
  AND flight_date = $3
  AND hold_id = $5  -- Must match the hold we acquired
  AND status = 'HELD'
  AND hold_expires_at > now();

-- Check row count = number of seats requested
-- If less, ROLLBACK and throw SeatNoLongerHeld

-- 3. Insert booking_seats rows
INSERT INTO booking_seats (booking_id, seat_id, flight_date, passenger_id, fare_basis, fare_amount, tax_amount)
VALUES ...;

COMMIT;
```

### 7.2 Concurrency Handling

#### Seat-Level Concurrency
- **Problem**: Multiple users selecting same seat simultaneously
- **Solution**: 
  1. **Hold phase**: Redis `SET NX EX` (atomic, all-or-nothing via Lua) — prevents double-hold
  2. **Confirm phase**: Aurora `SELECT FOR UPDATE` + conditional `UPDATE` with version/hold_id check — prevents double-book
  3. **Optimistic locking** on `seats.version` for non-hold updates (e.g., seat blocking by ops)

#### Hot Partition Mitigation (Popular Flights)
- **Issue**: Flash sales → 50K bookings/sec on single flight (e.g., Super Bowl, holiday)
- **Strategies**:
  1. **Virtual Waiting Room**: API Gateway + Lambda@Edge → admit users at controlled rate (token bucket per flight)
  2. **Queue-Fair**: Randomized admission within arrival batches (prevents thundering herd)
  3. **Seat Inventory Pre-warming**: Pre-load hot flight seats into Redis cache
  4. **Partition by Flight Instance**: Each flight-date = single Aurora writer; no cross-flight transactions
  5. **Async Confirmation**: For extreme load, accept hold → async confirm via Kafka (eventual consistency for confirmation email)

#### PNR Generation (Collision-Resistant)
```go
func GeneratePNR() (string, error) {
    // 6-char alphanumeric: 36^6 = 2.1B combinations
    // With 5M bookings/day, collision probability ~0.1% per day (birthday paradox)
    // Strategy: Generate + check unique constraint; retry on collision (max 3)
    
    const charset = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
    for attempt := 0; attempt < 3; attempt++ {
        pnr := make([]byte, 6)
        for i := range pnr {
            pnr[i] = charset[rand.Intn(len(charset))]
        }
        pnrStr := string(pnr)
        
        // Try insert with unique constraint
        _, err := db.ExecContext(ctx, 
            `INSERT INTO bookings (pnr, ...) VALUES ($1, ...) ON CONFLICT (pnr) DO NOTHING`,
            pnrStr)
        if err == nil {
            return pnrStr, nil
        }
        // Check if it's a unique violation
        if pgErr, ok := err.(*pq.Error); ok && pgErr.Code == "23505" {
            continue // Retry
        }
        return "", err
    }
    return "", errors.New("PNR generation failed after retries")
}
```

### 7.3 Consistency Model

| Data | Consistency | Mechanism |
|------|-------------|-----------|
| **Seat Inventory (status, hold, booking)** | **Linearizable** | Single-writer per flight-instance partition; Aurora synchronous replication; conditional updates |
| **Booking / PNR / Payment** | **Linearizable** | Single-writer per PNR shard; ACID transactions |
| **Flight Search Index (availability counts)** | **Eventual (≤5s)** | MSK → Lambda → OpenSearch bulk update; staleness budget = 5s |
| **Seat Map Display** | **Eventual (≤2s)** | Redis cache (TTL 2s) + OpenSearch fallback; booking path re-verifies |
| **Check-in / Boarding Pass** | **Read-your-writes** | Check-in writes to Aurora primary; subsequent reads routed to same region primary |
| **GDS Availability** | **Eventual (≤30s)** | Batch sync via MSK → Lambda → GDS queue; GDS caches for minutes |

**Rationale**: 
- Seat inventory **must** be linearizable — double-booking is a regulatory and revenue disaster
- Search can be stale — user sees "8 seats left" but booking re-checks actual inventory
- PNR/Booking linearizable per shard — no cross-shard transactions needed

### 7.4 Caching Strategy

| Cache | Key | TTL | Invalidation | Consistency |
|-------|-----|-----|--------------|-------------|
| **Search Results** | `search:{hash(query)}` | 30s | Passive (TTL) | Eventual |
| **Seat Map** | `seatmap:{instance_id}:{date}` | 2s | Active (on hold/book) + TTL | Eventual (re-verified at booking) |
| **Flight Schedule** | `schedule:{flight_id}` | 1h | Active (on schedule change) | Eventual |
| **PNR Lookup** | `pnr:{pnr}:{lastName}` | 60s | Active (on modification) | Read-your-writes |
| **Idempotency Keys** | `idem:{key}` | 24h | N/A (write-once) | Strong (Redis + PG) |
| **Seat Holds** | `seat:{instance_id}:{seat}` | 5min | Active (on confirm/release) | Strong (Redis atomic) |

**Cache Invalidation Flow**:
```
Booking Confirmed Event (MSK)
    → Search Indexer: Update OpenSearch availability counts
    → Cache Invalidator: DEL seatmap:{instance_id}:{date}, DEL search:{...}
    → Notification Service: Send confirmation
```

### 7.5 Asynchronous Processing

#### Kafka Topics
| Topic | Partitions | Retention | Key | Consumers |
|-------|------------|-----------|-----|-----------|
| `booking.events` | 64 (by PNR hash) | 7 days | PNR | SearchIndexer, GDSSync, Notifications, Analytics, Loyalty |
| `seat.events` | 64 (by instance_id) | 7 days | InstanceID | SearchIndexer, Analytics, Ops |
| `payment.events` | 32 (by booking_id) | 7 days | BookingID | Reconciliation, Finance, Notifications |
| `checkin.events` | 32 (by flight_date) | 3 days | FlightDate | Boarding, Ops, Baggage |
| `schedule.events` | 16 (by airline) | 30 days | Airline | SearchIndexer, GDSSync, Ops |

#### Outbox Pattern (Reliable Event Publishing)
```sql
-- In same transaction as booking confirmation
INSERT INTO outbox (aggregate_type, aggregate_id, event_type, payload, created_at)
VALUES ('BOOKING', 'X7Y9K2', 'BookingConfirmed', '{"pnr":"X7Y9K2",...}', now());

-- Outbox Processor (Lambda, polls every 100ms)
SELECT * FROM outbox WHERE published_at IS NULL ORDER BY created_at LIMIT 100 FOR UPDATE SKIP LOCKED;
-- Publish to MSK
UPDATE outbox SET published_at = now() WHERE id IN (...);
```

#### Dead Letter Queue Handling
- **MSK → DLQ**: After 3 retries, send to DLQ topic
- **DLQ Processor**: Lambda → alert + manual replay / fix
- **Poison Pill Detection**: Schema validation (Glue Schema Registry) before produce

### 7.6 Failure Scenarios & Recovery

| Failure | Detection | Recovery | RTO | RPO |
|---------|-----------|----------|-----|-----|
| **Aurora Primary Failure** | Health check failover | Aurora Global DB failover (promote secondary) | < 30s | 0 (synchronous replication) |
| **Redis Node Failure** | ElastiCache auto-failover | Replica promoted; client retries | < 5s | 0 (seat holds in PG backup) |
| **Payment Provider Timeout** | Circuit breaker open | Saga: Release holds → refund if captured → queue retry | < 5min | 0 (idempotency key) |
| **MSK Broker Failure** | ISR shrink alert | ISR reassignment; producer acks=all | < 1min | 0 (acks=all) |
| **Search Index Corruption** | Query error rate spike | Rebuild from Aurora (flight_instances + seats) | < 15min | 5s (event log) |
| **GDS Sync Failure** | DLQ growth alert | Replay from MSK (7-day retention) | < 1hr | 0 |
| **Network Partition (Region)** | Route 53 health check | Failover routing; booking redirected to primary region | < 1min | 0 (active-passive booking) |

### 7.7 Bottleneck Analysis

| Bottleneck | Cause | Mitigation |
|------------|-------|------------|
| **Hot Flight Seat Contention** | 50K users for 180 seats | Virtual waiting room; randomized admission; pre-warm Redis; async confirmation |
| **PNR Generation Collisions** | 5M/day → birthday paradox | 6-char = 2.1B space; retry on collision; consider 7-char for future |
| **Search Index Write Amplification** | Every booking → OpenSearch update | Batch updates (100ms windows); only update changed cabin classes |
| **Aurora Cross-Region Replication Lag** | Global DB sync | Monitor `ReplicaLag` metric; alert > 1s; booking stays in primary region |
| **Payment Provider Latency** | 3DS, risk checks | Async payment confirmation; hold seats for 5min; saga compensation |
| **Check-in Storm (T-24h)** | Millions check in simultaneously | Pre-generate boarding passes; cache seat assignments; horizontal Lambda scaling |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism |
|-------|-------------------|
| **API Gateway** | Managed; auto-scales to 10K RPS per region; burst to 50K |
| **Lambda (Search, Booking, Check-in)** | Concurrency scaling (1K default → 100K+ with limit increase); provisioned concurrency for cold-start sensitive paths |
| **Aurora Primary (Booking)** | **Vertical** (writer instance class); **Read replicas** for search/check-in (up to 15); **Global DB** for multi-region reads |
| **Aurora Sharding (Booking/PNR)** | 64 logical shards by `hash(pnr)`; each shard = separate Aurora cluster or schema; router layer directs by PNR |
| **ElastiCache Redis** | Cluster mode: 90 shards; each shard 1 primary + 2 replicas; scale by adding shards |
| **OpenSearch** | 24 data nodes (3 AZs × 8); UltraWarm for history; add nodes for throughput |
| **MSK** | 3-AZ, 24 broker nodes; add partitions for throughput; tiered storage for retention |
| **Step Functions** | Managed; 1M+ executions/day; express workflows for high-throughput |

### Load Balancing
- **Global**: Route 53 latency-based routing + health checks → nearest healthy region
- **Regional**: API Gateway → ALB (for Lambda VPC) → Lambda
- **Service Mesh**: Not used (Lambda-native); gRPC between services via PrivateLink / VPC Lattice

### Fault Tolerance
- **Multi-AZ**: All stateful services (Aurora, Redis, MSK, OpenSearch) deployed across 3 AZs
- **Circuit Breakers**: AWS Lambda Powertools / Go Breaker on all external calls (PSP, GDS)
- **Retry Policies**: Exponential backoff (base 100ms, max 5s, jitter); max 3 retries for idempotent ops
- **Bulkheads**: Separate Lambda functions per domain; separate Redis clusters for holds vs idempotency
- **Graceful Degradation**: 
  - Search: Serve stale cache if OpenSearch down
  - Booking: Reject new holds if Redis down (fail closed)
  - Check-in: Allow offline mode (local cache) with sync later

### Availability & Disaster Recovery

| Scenario | Strategy | RTO | RPO |
|----------|----------|-----|-----|
| **AZ Failure** | Multi-AZ deployment; auto-failover | < 30s | 0 |
| **Region Failure (Booking)** | Active-passive: Route 53 failover to standby region; Aurora Global DB promote | < 2min | 0 (sync replication) |
| **Region Failure (Search)** | Active-active: Both regions serve; Route 53 weight shift | < 1min | 5s (event log replay) |
| **Data Corruption** | Point-in-time recovery (Aurora: 35-day retention); OpenSearch snapshot restore | < 1hr | < 5min |
| **Ransomware / Accidental Delete** | Cross-region backup (S3 Cross-Region Replication); Immutable backups | < 4hr | < 1hr |

### Performance Optimization
- **Connection Pooling**: RDS Proxy for Aurora (reduces connection overhead)
- **Prepared Statements**: All Aurora queries use prepared statements
- **Batch Operations**: OpenSearch bulk API (1000 docs/batch); MSK producer batching (100 records, 10ms)
- **Projection**: Search index only stores fields needed for display (no PII)
- **Compression**: gRPC + gzip; Kafka snappy compression; S3 boarding passes compressed
- **Edge Caching**: CloudFront caches seat maps (2s TTL), search results (30s TTL), static assets (1yr)

---

## 9. Security & Data Protection

### Authentication
- **Passengers**: OAuth 2.0 / OIDC via Cognito; JWT with `sub`, `email`, `scope`; refresh token rotation
- **Agents/Staff**: Corporate IdP (SAML/OIDC) → Cognito User Pool → JWT with `groups` claim
- **GDS Partners**: mTLS + API Key (per PCC); rate limited per partner
- **Service-to-Service**: SPIFFE/SPIRE workload identity → mTLS; short-lived JWT for async

### Authorization (RBAC + ABAC)
| Role | Permissions |
|------|-------------|
| `PASSENGER` | `booking:read:own`, `booking:write:own`, `checkin:write:own`, `pnr:read:own` |
| `TRAVEL_AGENT` | `flight:search`, `booking:write`, `pnr:read` (scoped to PCC) |
| `OPS_AGENT` | `flight:write`, `booking:read:all`, `booking:modify:all`, `seat:block`, `waitlist:manage` |
| `GATE_AGENT` | `checkin:read:flight`, `boarding:write`, `seat:upgrade`, `standby:manage` |
| `ADMIN` | All + `config:write`, `audit:read` |

**ABAC Policies** (Cedar/OPA):
- Passenger can only access PNR with matching last name + PNR
- Agent can only modify bookings for their airline (PCC)
- Seat upgrades require gate agent role + flight departure < 2h

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.3 everywhere (ALB, API Gateway, Aurora, Redis, MSK, inter-service) |
| **At Rest (Aurora)** | AWS KMS managed keys (AES-256); envelope encryption |
| **At Rest (Redis)** | In-transit encryption + at-rest encryption (KMS) |
| **At Rest (MSK)** | KMS encryption; TLS between brokers |
| **At Rest (S3)** | SSE-KMS; bucket keys for boarding passes |
| **At Rest (OpenSearch)** | KMS encryption; fine-grained access control |

### PII / Sensitive Data Handling
| Data | Classification | Protection |
|------|----------------|------------|
| **Passport/ID Numbers** | PII (High) | Field-level encryption (AWS KMS + envelope); never logged; access audit |
| **Payment Tokens** | PCI (High) | Tokenized by PSP; never stored raw; only token reference |
| **Contact Info** | PII (Medium) | Encrypted at rest; masked in logs (`j***@example.com`) |
| **Loyalty Number** | PII (Low) | Pseudonymized in analytics |
| **PNR** | PII (Medium) | Not secret (printed on boarding pass); but access controlled |

**Data Minimization**: 
- Search API returns no PII
- Analytics uses hashed passenger IDs
- Boarding pass QR contains only PNR + sequence (no name)

### Abuse Prevention
- **Rate Limiting**: API Gateway (10K req/min per IP; 100K per API key); Lambda@Edge for anonymous search
- **Bot Detection**: AWS WAF Bot Control + custom rules (headless browser detection, velocity checks)
- **Seat Hold Abuse**: Max 3 concurrent holds per user; hold release on payment page unload (beacon API)
- **Credential Stuffing**: Cognito advanced security (compromised credentials check, adaptive auth)
- **API Abuse**: Schema validation (request/response); size limits; timeout enforcement

### Audit Logging
- **CloudTrail**: All AWS API calls (management events + data events for S3/KMS)
- **Application Audit**: Structured logs (JSON) to CloudWatch → OpenSearch (audit index)
- **Key Events Logged**: Booking create/modify/cancel, payment, check-in, seat change, PNR access, admin actions
- **Retention**: 7 years (regulatory); immutable (S3 Object Lock compliance mode)

---

## 10. Observability & Operations

### Metrics (CloudWatch + Prometheus/Grafana)

#### Business Metrics
| Metric | Target | Alert Threshold |
|--------|--------|-----------------|
| `bookings.confirmed.rate` | > 1000/min | < 100/min for 5min |
| `bookings.failed.rate` | < 1% | > 5% for 2min |
| `search.latency.p99` | < 300ms | > 500ms |
| `seatmap.latency.p99` | < 200ms | > 400ms |
| `checkin.completion.rate` | > 95% | < 90% |
| `pnr.generation.collisions` | < 0.1% | > 1% |
| `payment.success.rate` | > 99% | < 98% |
| `gds.sync.lag` | < 30s | > 2min |

#### Infrastructure Metrics
| Component | Key Metrics |
|-----------|-------------|
| **Aurora** | `CPUUtilization`, `DatabaseConnections`, `ReplicaLag`, `Deadlocks`, `CommitLatency` |
| **Redis** | `CPUUtilization`, `CurrConnections`, `Evictions`, `ReplicationLag`, `KeyspaceHitRatio` |
| **MSK** | `BytesInPerSec`, `RecordsInPerSec`, `UnderReplicatedPartitions`, `OfflinePartitionsCount` |
| **Lambda** | `Duration`, `Errors`, `Throttles`, `ConcurrentExecutions`, `ColdStarts` |
| **OpenSearch** | `ClusterStatus`, `CPUUtilization`, `JVMMemoryPressure`, `SearchLatency`, `IndexingLatency` |

### Logging
- **Format**: JSON with fields: `timestamp`, `level`, `service`, `traceId`, `spanId`, `userId`, `pnr`, `operation`, `message`, `durationMs`, `error`
- **Correlation**: `traceId` propagated via `X-Amzn-Trace-Id` (X-Ray) and `traceparent` (W3C)
- **Sampling**: 100% for errors/warnings; 10% for info/debug (adaptive via X-Ray)
- **PII Scrubbing**: Log filter removes `passport`, `paymentToken`, `creditCard` fields

### Distributed Tracing (X-Ray)
- **Instrumentation**: AWS SDK auto-instrumentation; Lambda Powertools for custom segments
- **Trace Context**: Propagated via HTTP headers (`traceparent`, `tracestate`) and Kafka headers
- **Key Spans**: API Gateway → Lambda → Aurora/Redis/MSK → External (PSP, GDS)
- **Sampling Rule**: 1 request/second + 5% of additional; 100% for errors

### Alerting (CloudWatch Alarms → SNS → PagerDuty/Slack)

| Alarm | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `BookingFailureRateHigh` | `bookings.failed.rate > 5%` for 2min | P1 | Check PSP status; check Aurora locks; check MSK lag |
| `SeatHoldExhaustion` | `Redis keyspace holds > 90% capacity` | P1 | Scale Redis; check hold TTL cleanup job |
| `AuroraReplicaLagHigh` | `ReplicaLag > 5s` for 5min | P2 | Check writer load; consider read replica promotion |
| `MSKUnderReplicated` | `UnderReplicatedPartitions > 0` for 1min | P1 | Check broker health; ISR reassignment |
| `OpenSearchRedCluster` | `ClusterStatus = RED` | P1 | Check shard allocation; disk space; node health |
| `PaymentProviderDegraded` | `Payment latency p99 > 10s` or `error rate > 10%` | P1 | Circuit breaker; failover to backup PSP |
| `GDSQueueBacklog` | `SQS ApproximateAgeOfOldestMessage > 10min` | P2 | Scale GDSSync consumers; check GDS provider status |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Double Booking Reported** | Query `seats` for duplicate `booking_seat_id`; check MSK event log for race | 1. Identify conflicting bookings 2. Compensate: refund + release seat 3. Notify passengers 4. Root cause: missing conditional update or hold expiry race |
| **Search Shows Wrong Availability** | Compare OpenSearch counts vs Aurora `fare_class_inventory` | 1. Trigger full reindex for affected flights 2. Check SearchIndexer DLQ 3. Verify MSK → Lambda delivery |
| **PNR Not Found** | Check Aurora `bookings` by PNR; check cache | 1. Cache miss → query Aurora 2. If not in Aurora → check MSK for BookingConfirmed event 3. Replay event if missing |
| **Payment Captured But No Booking** | Reconciliation job: `payments.status=CAPTURED` AND no `booking` | 1. Idempotency key lookup 2. If booking exists → update payment 3. If not → initiate refund via saga compensation |
| **Region Failover** | Route 53 health check fails; Aurora Global DB role change | 1. Verify standby region healthy 2. Confirm Aurora promotion complete 3. Warm up Lambda provisioned concurrency 4. Monitor error rates |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **Identified Seats (not counted inventory)** | Each seat is distinct (12A ≠ 12B); seat map required; upgrade/standby needs specific seats | Counted inventory per cabin class (hotel model) — rejected: cannot show seat map, cannot handle upgrades |
| **Aurora PostgreSQL Global DB for Booking** | Strong consistency (linearizable) for seat inventory; ACID transactions; relational model fits; managed multi-region | CockroachDB (strong consistency, but higher latency); DynamoDB (no transactions across seats); Spanner (not on AWS) |
| **Redis for Seat Holds (not DB)** | Sub-ms latency; atomic `SET NX EX`; TTL auto-expiry; pub/sub for events; 200K concurrent holds = 60MB | DB `SELECT FOR UPDATE` (holds locks too long); etcd (lower throughput); in-memory (not distributed) |
| **Saga (Step Functions) for Booking** | Payment is external (async); compensation needed (refund + release seats); orchestration > choreography for visibility | 2PC (blocks locks, not viable across PSP); Choreography (hard to debug, no central view) |
| **OpenSearch for Search (not Aurora)** | Geo + date + price + filters; 500K QPS; eventual consistency acceptable; scales independently | Aurora read replicas (cannot handle 500K QPS + complex geo queries); Elasticsearch self-managed (ops burden) |
| **PNR = 6-char Alphanumeric** | Industry standard (IATA); 2.1B space; collision retry acceptable at 5M/day | UUID (36 chars, not human-readable); 7-char (36^7 = 78B, overkill) |
| **Active-Passive Booking per Region** | Avoids cross-region 2PC; single writer per seat partition; Aurora Global DB sync replication | Active-Active (requires conflict resolution for seats — impossible for linearizable) |
| **Outbox Pattern for Events** | Guarantees event published if DB commits; no dual-write problem | Direct MSK produce (risk of lost events if crash after commit); CDC (Debezium — adds complexity) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **DynamoDB for Seats** | No multi-row transactions across seats; conditional updates only on single item; seat map needs range queries |
| **Cassandra for Seats** | Eventual consistency by default; LWT (lightweight transactions) too slow for 50K bookings/sec; no range scans for seat maps |
| **Kafka for Seat Holds** | Wrong tool: holds need TTL, random access, sub-ms latency; Kafka is log, not cache |
| **Choreography (No Orchestrator)** | Booking saga has 4+ steps with compensation; choreography scatters logic; Step Functions gives visual debugging |
| **Single Region Deployment** | Regulatory (GDPR data residency); latency for global users; disaster recovery requires multi-region |
| **GraphQL for APIs** | Overkill for well-defined REST endpoints; adds complexity; REST + OpenAPI sufficient |
| **Event Sourcing for Bookings** | Booking state is simple (few states); event sourcing adds replay complexity without benefit |

### Bottlenecks & Limitations

| Bottleneck | Current Limit | Mitigation Path |
|------------|---------------|-----------------|
| **Single Flight Writer** | ~5K bookings/sec per flight-instance (Aurora writer) | Virtual waiting room; async confirmation; sharding not possible (single flight) |
| **PNR Collision Rate** | ~0.1% at 5M/day (6-char) | Monitor; migrate to 7-char if >1% (backward compatible: prefix with airline code) |
| **Search Index Freshness** | 5s lag (MSK → Lambda → OpenSearch) | Reduce Lambda batch window; provisioned concurrency; OpenSearch refresh_interval=1s |
| **GDS Sync Latency** | 30s-2min (batch Edifact) | NDC (New Distribution Capability) adoption for real-time XML/JSON |
| **Check-in Storm** | 1M check-ins in 1 hour (T-24h) | Pre-generate boarding passes nightly; cache seat assignments; Lambda burst scaling |

### Future Improvements

1. **NDC (New Distribution Capability)**: Replace Edifact with XML/JSON over HTTPS for real-time GDS sync
2. **Continuous Pricing**: Integrate revenue management engine for dynamic offers at booking time
3. **Biometric Boarding**: Face recognition at gate → eliminate boarding pass scan
4. **AI-Powered Disruption Management**: ML model predicts optimal rebooking options during irregular operations
5. **Blockchain for Interline Settlements**: Transparent, auditable settlement between airlines
6. **Edge Compute for Seat Maps**: CloudFront Functions / Lambda@Edge to serve cached seat maps at edge
7. **Serverless Aurora v2**: Auto-scaling writer capacity for flash sales
8. **Real-time Baggage Tracking**: IoT + Kinesis + passenger notifications

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Identified Seat Model + Linearizable Inventory**: Each seat is a distinct row in Aurora; conditional updates prevent double-booking; this is the correctness foundation
2. **Dual-Path Architecture**: Search (OpenSearch, eventual) separated from Booking (Aurora, strong) — CQRS pattern enabling 500K search QPS without compromising booking correctness
3. **Redis Seat Holds with Lua Atomicity**: 5-minute holds acquired atomically via Redis `SET NX EX`; TTL auto-expiry; no distributed lock service needed
4. **Saga Orchestration (Step Functions)**: Booking = Hold → Payment → Confirm → PNR → Events; compensation on failure (refund + release); central visibility
5. **Multi-Region Active-Passive for Booking**: Aurora Global DB with single writer per partition; avoids cross-region consensus; failover < 2min with RPO=0

### Biggest Technical Challenges
1. **Flash Sale Concurrency**: 50K users for 180 seats → virtual waiting room + randomized admission + pre-warmed Redis
2. **Payment + Seat Atomicity**: Solved by saga — hold seats first (5min), then payment, then confirm; compensation if payment fails
3. **GDS Integration Legacy**: Edifact batch vs real-time need → dual sync path (batch for schedules, near-real-time for availability)
4. **Multi-Region Consistency**: Active-passive booking avoids split-brain; search active-active with 5s staleness budget
5. **PNR Generation at Scale**: 6-char space (2.1B) with 5M/day → birthday paradox collision risk; retry loop with unique constraint

### Key Trade-offs
| Sacrificed | Gained |
|------------|--------|
| **Search Freshness (5s stale)** | 500K QPS search throughput; independent scaling |
| **Cross-Region Booking Active-Active** | Linearizable seat inventory; no conflict resolution complexity |
| **Immediate GDS Sync** | Operational simplicity; batch Edifact reliable; NDC for future |
| **Single Writer per Flight** | Simplicity; no distributed transactions; Aurora handles 5K writes/sec |

### Potential Follow-up Questions
1. **How would you handle a flight cancellation 2 hours before departure with 150 booked passengers?**
   - Operations Service triggers Disruption Workflow (Step Functions): rebook → notify → compensate → waitlist
   - Priority: status > fare class > check-in time; async via MSK; idempotent rebooking
2. **How do you support interline bookings (multiple airlines on one PNR)?**
   - PNR owns master booking; each airline segment = separate booking record; GDS sync coordinates; saga across airlines
3. **What if Redis loses all seat holds during failover?**
   - Holds persisted to Aurora `seat_holds` table (async, best-effort); on Redis recovery, rebuild from PG; in-flight holds may be lost → user re-selects seats (acceptable for efficiency lock)
4. **How do you prevent seat map cache stampede on hold expiry?**
   - Cache TTL 2s + jitter; hold release publishes event → cache invalidator does `DEL` with probabilistic early expiration
5. **How would you add dynamic pricing (offers change per user)?**
   - Pricing Service called during search (async, cached 10s); offer ID stored in hold; booking confirms price at hold time; saga validates offer still valid

---

*Document Version: 1.0*  
*Generated: 2025-07-10*  
*Template: Generic_format.md v1.0*  
*Sources: system-design-explainer/NOTES.md, grokking-system-design (hotel, ticketmaster, payment, airbnb, distributed-locking, distributed-transactions, consistency-models, idempotency), awesome-system-design (booking-com)*