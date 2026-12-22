# System Design: Food Delivery Platform

## 1. Problem Understanding

### Problem Statement
Design a food delivery platform (like Zomato, DoorDash, Uber Eats) that connects customers, restaurants, and delivery drivers. The platform must handle restaurant discovery, menu browsing, order placement, real-time order tracking, driver dispatch and matching, payment processing, and ratings/reviews.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Geographic scope?** | Start with a single metro area (~50km radius), expand to multi-city later |
| **Order volume?** | Target 1M orders/day at peak maturity; launch at 10K orders/day |
| **Restaurant count?** | ~50K restaurants in a major metro |
| **Driver fleet?** | ~20K active drivers during peak hours |
| **Real-time tracking?** | Yes, customer and restaurant need live driver location updates |
| **Payment model?** | Platform collects payment, pays restaurants (minus commission) and drivers weekly |
| **Multi-tenancy?** | Single platform, but restaurants are independent tenants with their own menus/hours |
| **Surge pricing?** | Yes, dynamic pricing during high demand |
| **Scheduled orders?** | Yes, support future-dated orders (up to 7 days) |
| **Group ordering?** | Out of scope for MVP |

### Scope & Assumptions
**In Scope:**
- Restaurant onboarding and menu management
- Customer app: search, browse, order, track, rate
- Driver app: accept/reject orders, navigation, earnings
- Dispatch/matching engine with geospatial indexing
- Real-time order tracking via WebSocket
- Payment processing with idempotency
- Rating and review system
- Surge pricing and promotions

**Out of Scope:**
- Restaurant POS integration (assume manual/menu API)
- Driver background check/onboarding workflow
- Loyalty/subscription programs (e.g., DashPass)
- Multi-vendor marketplace (grocery, pharmacy)
- Restaurant kitchen display systems
- Driver incentive/gamification engine

### Actors / User Roles
| Role | Description |
|------|-------------|
| **Customer** | Browses restaurants, places orders, tracks delivery, rates experience |
| **Restaurant** | Manages menu, hours, accepts/rejects orders, prepares food |
| **Driver** | Receives dispatch offers, accepts/rejects, picks up, delivers, tracks earnings |
| **Platform Ops** | Monitors system health, manages surge, resolves disputes, handles support |
| **Payment Gateway** | External (Stripe/Razorpay) for payment processing |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Customer searches restaurants by location, cuisine, rating, delivery time | P0 |
| FR2 | Customer views restaurant menu, customizes items, adds to cart | P0 |
| FR3 | Customer places order with delivery address, payment, tip | P0 |
| FR4 | Restaurant receives order, accepts/rejects, updates prep status | P0 |
| FR5 | System matches order to nearby available driver | P0 |
| FR6 | Driver accepts/rejects dispatch; navigation to restaurant and customer | P0 |
| FR7 | Real-time order tracking for customer and restaurant (driver location) | P0 |
| FR8 | Payment processing with support for cards, wallets, COD | P0 |
| FR9 | Customer rates restaurant and driver after delivery | P1 |
| FR10 | Restaurant manages menu, hours, availability, promotions | P1 |
| FR11 | Driver manages availability, views earnings, trip history | P1 |
| FR12 | Surge pricing during high demand / low supply | P1 |
| FR13 | Scheduled orders (future delivery time) | P1 |
| FR14 | Promo codes, discounts, platform fees | P1 |
| FR15 | Order cancellation with refund logic | P1 |
| FR16 | Customer support chat / help center | P2 |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Availability** | Platform uptime | 99.99% (52 min/year downtime) |
| **Latency** | Restaurant search (p99) | < 500ms |
| **Latency** | Order placement (p99) | < 800ms |
| **Latency** | Driver location update ingestion | < 100ms |
| **Latency** | Real-time tracking push to client | < 200ms |
| **Consistency** | Order state transitions | Strong (linearizable) |
| **Consistency** | Restaurant search results | Eventual (5s staleness acceptable) |
| **Consistency** | Driver location | Eventual (best effort) |
| **Scalability** | Peak orders/day | 1M (100x launch) |
| **Scalability** | Concurrent active orders | 50K |
| **Scalability** | Concurrent driver connections | 20K |
| **Durability** | Order data loss | Zero (RPO = 0) |
| **Durability** | Payment data loss | Zero (PCI compliance) |
| **Security** | PII encryption | AES-256 at rest, TLS 1.3 in transit |
| **Security** | Payment tokenization | No raw card numbers stored |

### Out of Scope
- Restaurant POS hardware integration
- Driver recruitment/background check workflow
- Loyalty programs and subscriptions
- Multi-category marketplace (grocery, pharmacy)
- Kitchen display systems for restaurants
- Advanced ML recommendation engine (basic collaborative filtering only)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Launch (Month 1) | Maturity (Year 2) | Peak (Events) |
|--------|------------------|-------------------|---------------|
| **Restaurants** | 5,000 | 50,000 | 50,000 |
| **Active Drivers** | 2,000 | 20,000 | 25,000 |
| **Daily Active Customers** | 50,000 | 500,000 | 1,000,000 |
| **Orders/Day** | 10,000 | 1,000,000 | 2,000,000 |
| **Peak Hour Orders** | 2,000 (20%) | 200,000 (20%) | 400,000 (20%) |
| **Peak QPS (Orders)** | 0.5 | 55 | 110 |
| **Peak QPS (Search)** | 50 | 5,000 | 10,000 |
| **Driver Location Updates/sec** | 400 (2K drivers × 5s) | 4,000 | 5,000 |

**Calculations:**
- Peak hour = 20% of daily orders (lunch 12-2pm, dinner 6-9pm)
- Peak QPS = Peak hour orders / 3600s
- Search QPS ≈ 10× order QPS (browse before order)
- Driver location: 1 update per 5 seconds per active driver

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| Restaurant search | 95% read / 5% write | Menu updates infrequent |
| Order placement | 100% write | Creates order, payment, dispatch |
| Order tracking | 90% read / 10% write | Status updates, location pushes |
| Driver location | 100% write | High-frequency ingestion |
| Ratings/Reviews | 80% read / 20% write | Post-delivery |

### Storage Estimation
| Entity | Count (Maturity) | Record Size | Daily Growth | Total (1 Year) |
|--------|------------------|-------------|--------------|----------------|
| **Restaurants** | 50K | 2 KB | 100 MB | 36 GB |
| **Menus/Items** | 5M (100/rest) | 1 KB | 5 GB | 1.8 TB |
| **Customers** | 5M | 1 KB | 5 GB | 1.8 TB |
| **Drivers** | 50K | 1 KB | 50 MB | 18 GB |
| **Orders** | 1M/day | 2 KB | 2 GB | 730 GB |
| **Order Events** | 10M/day | 500 B | 5 GB | 1.8 TB |
| **Driver Locations** | 4K/sec | 200 B | 7 GB | 2.5 TB |
| **Payments** | 1M/day | 1 KB | 1 GB | 365 GB |
| **Ratings** | 500K/day | 500 B | 250 MB | 90 GB |
| **Search Index (ES)** | — | — | — | ~500 GB |

**Total Primary Storage (Year 1):** ~8 TB (with replication: ~24 TB)
**Total Analytics/Event Storage:** ~5 TB/year (Kafka + S3)

### Bandwidth Estimation
| Traffic Type | Peak Throughput | Notes |
|--------------|-----------------|-------|
| **API Ingress (Customer)** | 50 MB/s | Search, orders, tracking |
| **API Ingress (Driver)** | 10 MB/s | Location updates, status |
| **API Ingress (Restaurant)** | 5 MB/s | Order acceptance, menu updates |
| **WebSocket Egress (Tracking)** | 20 MB/s | 50K concurrent × 400 B/s |
| **Kafka Inter-service** | 100 MB/s | Order events, location streams |
| **CDN (Menu Images)** | 500 MB/s | Cached, mostly reads |

### Key Observations
1. **Search is read-heavy** → Elasticsearch with read replicas, heavy caching
2. **Driver location is write-heavy** → Redis geospatial index, in-memory, TTL-based eviction
3. **Order state needs strong consistency** → PostgreSQL with synchronous replication
4. **Event streaming for async workflows** → Kafka (MSK) for order events, analytics, notifications
5. **Geospatial queries dominate dispatch** → H3/S2 indexing in Redis + PostgreSQL PostGIS
6. **Surge pricing needs real-time supply/demand** → Redis counters + periodic recomputation

---

## 4. API Design

### API Endpoints

#### Customer APIs
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/restaurants/search` | Search restaurants by location, cuisine, rating, delivery time |
| `GET` | `/api/v1/restaurants/{restaurantId}` | Get restaurant details, menu, hours, reviews |
| `GET` | `/api/v1/restaurants/{restaurantId}/menu` | Get categorized menu with items, prices, customizations |
| `POST` | `/api/v1/orders` | Place new order (idempotent with `Idempotency-Key`) |
| `GET` | `/api/v1/orders/{orderId}` | Get order details, status, tracking info |
| `GET` | `/api/v1/orders/{orderId}/tracking` | WebSocket endpoint for real-time tracking |
| `POST` | `/api/v1/orders/{orderId}/cancel` | Cancel order (if allowed by state) |
| `POST` | `/api/v1/orders/{orderId}/rating` | Submit restaurant and driver rating |
| `GET` | `/api/v1/users/me/orders` | Paginated order history |
| `POST` | `/api/v1/payments/intent` | Create payment intent (returns client_token) |
| `POST` | `/api/v1/promos/validate` | Validate promo code |

#### Restaurant APIs
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/restaurant/orders` | List incoming orders (status filter, pagination) |
| `PUT` | `/api/v1/restaurant/orders/{orderId}/accept` | Accept order, provide prep time estimate |
| `PUT` | `/api/v1/restaurant/orders/{orderId}/reject` | Reject order with reason |
| `PUT` | `/api/v1/restaurant/orders/{orderId}/status` | Update prep status (preparing, ready, handed_off) |
| `GET` | `/api/v1/restaurant/menu` | Get current menu |
| `PUT` | `/api/v1/restaurant/menu` | Update menu (items, prices, availability) |
| `PUT` | `/api/v1/restaurant/hours` | Update operating hours |
| `GET` | `/api/v1/restaurant/earnings` | Paginated earnings report |

#### Driver APIs
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/driver/location` | Update current location (batch supported) |
| `PUT` | `/api/v1/driver/availability` | Toggle online/offline status |
| `GET` | `/api/v1/driver/offers` | Get pending dispatch offers (long-poll/WebSocket) |
| `PUT` | `/api/v1/driver/offers/{offerId}/accept` | Accept dispatch offer |
| `PUT` | `/api/v1/driver/offers/{offerId}/reject` | Reject dispatch offer |
| `PUT` | `/api/v1/driver/orders/{orderId}/status` | Update: arrived_at_restaurant, picked_up, delivered |
| `GET` | `/api/v1/driver/earnings` | Earnings summary, trip history |
| `GET` | `/api/v1/driver/navigation/{orderId}` | Get turn-by-turn navigation |

#### Platform Ops APIs
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/admin/surge/zones` | View current surge multipliers by zone |
| `PUT` | `/api/v1/admin/surge/zones/{zoneId}` | Manually override surge multiplier |
| `GET` | `/api/v1/admin/orders/{orderId}` | Admin view of order with full event log |
| `POST` | `/api/v1/admin/refunds` | Issue manual refund |

### Request / Response Examples

#### Search Restaurants
```http
GET /api/v1/restaurants/search?lat=37.7749&lng=-122.4194&radius=5000&cuisine=italian&min_rating=4.0&page=1&size=20
Authorization: Bearer <jwt>
```

```json
{
  "restaurants": [
    {
      "id": "rest_abc123",
      "name": "Tony's Pizza",
      "cuisine": ["Italian", "Pizza"],
      "rating": 4.5,
      "review_count": 1234,
      "delivery_time_min": 25,
      "delivery_fee": 3.99,
      "min_order": 15.00,
      "image_url": "https://cdn.example.com/rest_abc123.jpg",
      "distance_km": 1.2,
      "is_open": true,
      "promo": "FREE_DELIVERY"
    }
  ],
  "pagination": { "page": 1, "size": 20, "total": 156 }
}
```

#### Place Order
```http
POST /api/v1/orders
Authorization: Bearer <jwt>
Idempotency-Key: order_req_7f8a9b2c
Content-Type: application/json
```

```json
{
  "restaurant_id": "rest_abc123",
  "delivery_address": {
    "street": "123 Main St",
    "city": "San Francisco",
    "state": "CA",
    "zip": "94102",
    "lat": 37.7749,
    "lng": -122.4194,
    "instructions": "Ring doorbell 2B"
  },
  "items": [
    { "menu_item_id": "item_xyz789", "quantity": 2, "customizations": ["extra_cheese", "no_onions"] },
    { "menu_item_id": "item_xyz790", "quantity": 1, "customizations": [] }
  ],
  "payment_method_id": "pm_card_visa_1234",
  "tip_cents": 500,
  "promo_code": "WELCOME10",
  "scheduled_for": null
}
```

```json
{
  "order_id": "ord_abc123def456",
  "status": "PLACED",
  "subtotal_cents": 3200,
  "tax_cents": 288,
  "delivery_fee_cents": 399,
  "tip_cents": 500,
  "discount_cents": -320,
  "total_cents": 4067,
  "estimated_delivery_min": 35,
  "restaurant": { "id": "rest_abc123", "name": "Tony's Pizza" },
  "tracking_url": "wss://api.example.com/api/v1/orders/ord_abc123def456/tracking"
}
```

#### Driver Location Update
```http
POST /api/v1/driver/location
Authorization: Bearer <driver_jwt>
Content-Type: application/json
```

```json
{
  "locations": [
    { "lat": 37.7749, "lng": -122.4194, "timestamp": "2024-01-15T19:30:00.123Z", "heading": 45, "speed_kmh": 25 },
    { "lat": 37.7750, "lng": -122.4193, "timestamp": "2024-01-15T19:30:05.123Z", "heading": 45, "speed_kmh": 26 }
  ]
}
```

```json
{ "accepted": 2, "surge_multiplier": 1.3 }
```

#### Real-time Tracking (WebSocket)
```javascript
// Client connects to wss://api.example.com/api/v1/orders/ord_abc123def456/tracking
// Server pushes updates:
{
  "type": "DRIVER_LOCATION",
  "driver": { "id": "drv_789", "name": "John", "phone": "+1xxx", "rating": 4.8 },
  "location": { "lat": 37.7755, "lng": -122.4188 },
  "eta_min": 8,
  "status": "EN_ROUTE_TO_CUSTOMER"
}
{
  "type": "STATUS_CHANGE",
  "status": "DELIVERED",
  "timestamp": "2024-01-15T19:45:00Z"
}
```

### Authentication / Authorization
- **Customers**: JWT in Authorization header (issued by Auth Service / Cognito)
- **Restaurants**: JWT with `restaurant_id` claim, scoped to their restaurant
- **Drivers**: JWT with `driver_id` claim, scoped to their fleet
- **Platform Ops**: JWT with admin roles, MFA required
- **API Gateway** validates JWT, extracts claims, enforces rate limits per identity

### Pagination / Filtering
- Cursor-based pagination for all list endpoints (`cursor`, `limit`)
- Search filters: `cuisine`, `rating_min`, `delivery_time_max`, `price_range`, `dietary`, `promo`
- Sort options: `relevance`, `rating`, `delivery_time`, `distance`, `price`

### Idempotency
- **Order placement**: `Idempotency-Key` header (UUID v4), stored in Redis with 24h TTL
- **Payment intent**: Idempotency key passed to Stripe/Razorpay
- **Driver status updates**: Natural idempotency via order state machine (duplicate `PICKED_UP` ignored)
- **Rating submission**: Unique constraint on `(order_id, rater_type, rater_id)`

### Error Handling
| HTTP Code | Error Code | Description | Retryable |
|-----------|------------|-------------|-----------|
| 400 | `VALIDATION_ERROR` | Invalid request body/params | No |
| 401 | `UNAUTHORIZED` | Invalid/expired token | No (re-auth) |
| 403 | `FORBIDDEN` | Insufficient permissions | No |
| 404 | `NOT_FOUND` | Resource not found | No |
| 409 | `CONFLICT` | Idempotency key exists, state conflict | No |
| 422 | `UNPROCESSABLE` | Business rule violation (e.g., restaurant closed) | No |
| 429 | `RATE_LIMITED` | Too many requests | Yes (Retry-After) |
| 500 | `INTERNAL_ERROR` | Unexpected server error | Yes |
| 503 | `SERVICE_UNAVAILABLE` | Downstream dependency down | Yes |

---

## 5. Data Model & Database Design

### Core Entities & Relationships
```
Customer 1──∞ Order ∞──1 Restaurant
Order 1──1 Payment
Order 1──1 Delivery (Driver assignment)
Order 1──∞ OrderItem
OrderItem ∞──1 MenuItem
MenuItem ∞──1 Restaurant
Driver 1──∞ Delivery
Driver 1──1 Vehicle
Rating ∞──1 Order (two ratings: restaurant + driver)
PromoCode 1──∞ Order
Zone 1──∞ Restaurant, 1──∞ Driver (for surge/dispatch)
```

### Database Selection & Justification

| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Orders, Payments, Customers, Restaurants, Drivers, Menu Items** | **Aurora PostgreSQL** (Primary) | ACID transactions for order state machine, payment integrity, foreign keys, complex queries, mature tooling |
| **Order Events, Audit Log** | **Aurora PostgreSQL** (Append-only table) + **Kafka (MSK)** | Event sourcing for replay, analytics, CDC to search/analytics |
| **Driver Locations (Real-time)** | **ElastiCache Redis** (Geospatial: GEOADD/GEORADIUS) | Sub-millisecond reads/writes, TTL auto-expiry, built-in geohash, pub/sub for location updates |
| **Restaurant Search Index** | **OpenSearch (Elasticsearch)** | Full-text + geospatial + faceted search, inverted index, horizontal scaling |
| **Menu Images, Restaurant Photos** | **S3** + **CloudFront CDN** | Immutable blobs, cost-effective, global distribution |
| **Session/Cart Cache** | **ElastiCache Redis** (Cluster mode) | Low-latency cart access, TTL-based expiry |
| **Surge Pricing State** | **ElastiCache Redis** (Sorted sets + counters) | Real-time counters, atomic increments, TTL |
| **Analytics / Data Lake** | **S3 (Parquet)** + **Athena/Redshift** | Columnar, partitioned by date, cost-effective analytics |

### Schema Design (Aurora PostgreSQL)

#### Customers
```sql
CREATE TABLE customers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) UNIQUE NOT NULL,
    phone           VARCHAR(20) UNIQUE,
    password_hash   VARCHAR(255) NOT NULL,
    first_name      VARCHAR(100),
    last_name       VARCHAR(100),
    avatar_url      VARCHAR(500),
    default_address_id UUID,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);
CREATE INDEX idx_customers_email ON customers(email);
CREATE INDEX idx_customers_phone ON customers(phone);
```

#### Restaurants
```sql
CREATE TABLE restaurants (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                VARCHAR(200) NOT NULL,
    description         TEXT,
    cuisine_types       VARCHAR(50)[] NOT NULL,  -- ['Italian', 'Pizza']
    address_street      VARCHAR(300),
    address_city        VARCHAR(100),
    address_state       VARCHAR(50),
    address_zip         VARCHAR(20),
    location            GEOGRAPHY(POINT, 4326) NOT NULL,  -- PostGIS
    phone               VARCHAR(20),
    email               VARCHAR(255),
    rating_avg          DECIMAL(3,2) DEFAULT 0.00,
    rating_count        INT DEFAULT 0,
    delivery_fee_cents  INT DEFAULT 399,
    min_order_cents     INT DEFAULT 1500,
    prep_time_avg_min   INT DEFAULT 20,
    commission_rate_bps INT DEFAULT 2500,  -- 25% = 2500 bps
    status              VARCHAR(20) DEFAULT 'ACTIVE',  -- ACTIVE, PAUSED, DEACTIVATED
    timezone            VARCHAR(50) DEFAULT 'UTC',
    created_at          TIMESTAMPTZ DEFAULT NOW(),
    updated_at          TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_restaurants_location ON restaurants USING GIST (location);
CREATE INDEX idx_restaurants_cuisine ON restaurants USING GIN (cuisine_types);
CREATE INDEX idx_restaurants_status ON restaurants(status) WHERE status = 'ACTIVE';
```

#### Restaurant Hours (Complex schedule support)
```sql
CREATE TABLE restaurant_hours (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    restaurant_id   UUID NOT NULL REFERENCES restaurants(id) ON DELETE CASCADE,
    day_of_week     SMALLINT NOT NULL,  -- 0=Sun, 6=Sat
    open_time       TIME NOT NULL,
    close_time      TIME NOT NULL,
    is_closed       BOOLEAN DEFAULT FALSE,
    UNIQUE (restaurant_id, day_of_week, open_time, close_time)
);
```

#### Menu Items
```sql
CREATE TABLE menu_items (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    restaurant_id       UUID NOT NULL REFERENCES restaurants(id) ON DELETE CASCADE,
    category_id         UUID REFERENCES menu_categories(id),
    name                VARCHAR(200) NOT NULL,
    description         TEXT,
    price_cents         INT NOT NULL,
    image_url           VARCHAR(500),
    is_vegetarian       BOOLEAN DEFAULT FALSE,
    is_vegan            BOOLEAN DEFAULT FALSE,
    is_gluten_free      BOOLEAN DEFAULT FALSE,
    allergens           VARCHAR(50)[],  -- ['nuts', 'dairy']
    prep_time_min       INT DEFAULT 10,
    sort_order          INT DEFAULT 0,
    is_available        BOOLEAN DEFAULT TRUE,
    available_from      TIME,
    available_until     TIME,
    created_at          TIMESTAMPTZ DEFAULT NOW(),
    updated_at          TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_menu_items_restaurant ON menu_items(restaurant_id, is_available);
CREATE INDEX idx_menu_items_category ON menu_items(category_id);
```

#### Menu Item Customizations (Options: size, toppings, spice level)
```sql
CREATE TABLE menu_item_options (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    menu_item_id        UUID NOT NULL REFERENCES menu_items(id) ON DELETE CASCADE,
    name                VARCHAR(100) NOT NULL,  -- "Size", "Toppings"
    type                VARCHAR(20) NOT NULL,   -- SINGLE_CHOICE, MULTI_CHOICE
    is_required         BOOLEAN DEFAULT FALSE,
    min_selections      INT DEFAULT 0,
    max_selections      INT DEFAULT 1,
    sort_order          INT DEFAULT 0
);

CREATE TABLE menu_item_option_values (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    option_id           UUID NOT NULL REFERENCES menu_item_options(id) ON DELETE CASCADE,
    name                VARCHAR(100) NOT NULL,  -- "Large", "Extra Cheese"
    price_delta_cents   INT DEFAULT 0,
    is_default          BOOLEAN DEFAULT FALSE,
    sort_order          INT DEFAULT 0
);
```

#### Drivers
```sql
CREATE TABLE drivers (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email               VARCHAR(255) UNIQUE NOT NULL,
    phone               VARCHAR(20) UNIQUE NOT NULL,
    password_hash       VARCHAR(255) NOT NULL,
    first_name          VARCHAR(100),
    last_name           VARCHAR(100),
    vehicle_type        VARCHAR(20),  -- BIKE, SCOOTER, CAR
    vehicle_plate       VARCHAR(20),
    license_number      VARCHAR(50),
    background_check_status VARCHAR(20) DEFAULT 'PENDING',
    status              VARCHAR(20) DEFAULT 'OFFLINE',  -- ONLINE, OFFLINE, ON_TRIP, PAUSED
    current_zone_id     UUID REFERENCES zones(id),
    rating_avg          DECIMAL(3,2) DEFAULT 5.00,
    rating_count        INT DEFAULT 0,
    total_earnings_cents BIGINT DEFAULT 0,
    created_at          TIMESTAMPTZ DEFAULT NOW(),
    updated_at          TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_drivers_status ON drivers(status) WHERE status IN ('ONLINE', 'ON_TRIP');
CREATE INDEX idx_drivers_zone ON drivers(current_zone_id);
```

#### Zones (for surge, dispatch, analytics)
```sql
CREATE TABLE zones (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(100) NOT NULL,
    boundary        GEOGRAPHY(POLYGON, 4326) NOT NULL,  -- PostGIS polygon
    city_id         UUID REFERENCES cities(id),
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_zones_boundary ON zones USING GIST (boundary);
```

#### Orders (Core Transactional Table)
```sql
CREATE TABLE orders (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id             UUID NOT NULL REFERENCES customers(id),
    restaurant_id           UUID NOT NULL REFERENCES restaurants(id),
    driver_id               UUID REFERENCES drivers(id),
    zone_id                 UUID REFERENCES zones(id),
    
    -- Address snapshot (denormalized for history)
    delivery_address_street VARCHAR(300) NOT NULL,
    delivery_address_city   VARCHAR(100) NOT NULL,
    delivery_address_state  VARCHAR(50) NOT NULL,
    delivery_address_zip    VARCHAR(20) NOT NULL,
    delivery_lat            DOUBLE PRECISION NOT NULL,
    delivery_lng            DOUBLE PRECISION NOT NULL,
    delivery_instructions   TEXT,
    
    -- Pricing
    subtotal_cents          INT NOT NULL,
    tax_cents               INT NOT NULL,
    delivery_fee_cents      INT NOT NULL,
    tip_cents               INT DEFAULT 0,
    discount_cents          INT DEFAULT 0,
    surge_multiplier        DECIMAL(4,2) DEFAULT 1.00,
    total_cents             INT NOT NULL,
    
    -- State Machine
    status                  VARCHAR(30) NOT NULL DEFAULT 'PLACED',
    -- PLACED, RESTAURANT_CONFIRMED, PREPARING, READY_FOR_PICKUP,
    -- DRIVER_ASSIGNED, DRIVER_EN_ROUTE_TO_RESTAURANT, DRIVER_ARRIVED_AT_RESTAURANT,
    -- PICKED_UP, EN_ROUTE_TO_CUSTOMER, ARRIVED_AT_CUSTOMER, DELIVERED,
    -- CANCELLED_BY_CUSTOMER, CANCELLED_BY_RESTAURANT, CANCELLED_BY_DRIVER,
    -- CANCELLED_BY_SYSTEM, REFUNDED
    
    -- Timestamps
    placed_at               TIMESTAMPTZ DEFAULT NOW(),
    confirmed_at            TIMESTAMPTZ,
    ready_at                TIMESTAMPTZ,
    picked_up_at            TIMESTAMPTZ,
    delivered_at            TIMESTAMPTZ,
    cancelled_at            TIMESTAMPTZ,
    scheduled_for           TIMESTAMPTZ,  -- NULL for ASAP
    
    -- Idempotency
    idempotency_key         VARCHAR(100) UNIQUE,
    
    -- Promo
    promo_code_id           UUID REFERENCES promo_codes(id),
    
    created_at              TIMESTAMPTZ DEFAULT NOW(),
    updated_at              TIMESTAMPTZ DEFAULT NOW()
);

-- Critical indexes for order queries
CREATE INDEX idx_orders_customer ON orders(customer_id, placed_at DESC);
CREATE INDEX idx_orders_restaurant ON orders(restaurant_id, status, placed_at DESC);
CREATE INDEX idx_orders_driver ON orders(driver_id, status, placed_at DESC);
CREATE INDEX idx_orders_status ON orders(status) WHERE status IN ('PLACED', 'PREPARING', 'READY_FOR_PICKUP', 'DRIVER_ASSIGNED', 'EN_ROUTE_TO_CUSTOMER');
CREATE INDEX idx_orders_zone_time ON orders(zone_id, placed_at DESC);
CREATE INDEX idx_orders_scheduled ON orders(scheduled_for) WHERE scheduled_for IS NOT NULL;
```

#### Order Items
```sql
CREATE TABLE order_items (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id            UUID NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    menu_item_id        UUID NOT NULL REFERENCES menu_items(id),
    name                VARCHAR(200) NOT NULL,  -- Snapshot
    price_cents         INT NOT NULL,           -- Snapshot
    quantity            INT NOT NULL DEFAULT 1,
    customizations      JSONB,                  -- { "Size": "Large", "Toppings": ["Extra Cheese"] }
    special_instructions TEXT,
    created_at          TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_order_items_order ON order_items(order_id);
```

#### Order Events (Event Sourcing / Audit Log)
```sql
CREATE TABLE order_events (
    id              BIGSERIAL PRIMARY KEY,
    order_id        UUID NOT NULL REFERENCES orders(id),
    event_type      VARCHAR(50) NOT NULL,  -- STATUS_CHANGED, DRIVER_ASSIGNED, LOCATION_UPDATE, etc.
    event_data      JSONB NOT NULL,
    actor_type      VARCHAR(20),  -- CUSTOMER, RESTAURANT, DRIVER, SYSTEM
    actor_id        UUID,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_order_events_order ON order_events(order_id, created_at);
-- Partitioned by month for retention
```

#### Payments
```sql
CREATE TABLE payments (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id                UUID NOT NULL UNIQUE REFERENCES orders(id),
    customer_id             UUID NOT NULL REFERENCES customers(id),
    payment_method_id       VARCHAR(100),  -- Stripe payment_method_id
    payment_intent_id       VARCHAR(100),  -- Stripe payment_intent_id
    amount_cents            INT NOT NULL,
    currency                VARCHAR(3) DEFAULT 'USD',
    status                  VARCHAR(20) NOT NULL,  -- PENDING, AUTHORIZED, CAPTURED, FAILED, REFUNDED, PARTIALLY_REFUNDED
    gateway                 VARCHAR(20) DEFAULT 'STRIPE',
    gateway_response        JSONB,
    idempotency_key         VARCHAR(100) UNIQUE NOT NULL,
    captured_at             TIMESTAMPTZ,
    refunded_at             TIMESTAMPTZ,
    created_at              TIMESTAMPTZ DEFAULT NOW(),
    updated_at              TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_payments_customer ON payments(customer_id, created_at DESC);
CREATE INDEX idx_payments_status ON payments(status) WHERE status IN ('PENDING', 'AUTHORIZED');
```

#### Ratings
```sql
CREATE TABLE ratings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id        UUID NOT NULL REFERENCES orders(id),
    rater_type      VARCHAR(20) NOT NULL,  -- CUSTOMER, RESTAURANT, DRIVER
    rater_id        UUID NOT NULL,
    target_type     VARCHAR(20) NOT NULL,  -- RESTAURANT, DRIVER
    target_id       UUID NOT NULL,
    rating          SMALLINT NOT NULL CHECK (rating BETWEEN 1 AND 5),
    comment         TEXT,
    is_public       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE (order_id, rater_type, rater_id, target_type)
);
CREATE INDEX idx_ratings_target ON ratings(target_type, target_id, created_at DESC);
```

#### Promo Codes
```sql
CREATE TABLE promo_codes (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code                VARCHAR(50) UNIQUE NOT NULL,
    description         VARCHAR(200),
    discount_type       VARCHAR(20) NOT NULL,  -- PERCENT, FIXED_AMOUNT, FREE_DELIVERY
    discount_value      INT NOT NULL,  -- Percent (10 = 10%) or cents
    max_discount_cents  INT,
    min_order_cents     INT DEFAULT 0,
    usage_limit_total   INT,  -- NULL = unlimited
    usage_limit_per_user INT DEFAULT 1,
    usage_count         INT DEFAULT 0,
    valid_from          TIMESTAMPTZ NOT NULL,
    valid_until         TIMESTAMPTZ NOT NULL,
    applicable_restaurants UUID[],  -- NULL = all
    applicable_zones    UUID[],      -- NULL = all
    is_active           BOOLEAN DEFAULT TRUE,
    created_at          TIMESTAMPTZ DEFAULT NOW()
);
```

#### Surge Pricing (Redis-backed, but config in PG)
```sql
CREATE TABLE surge_config (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    zone_id             UUID NOT NULL REFERENCES zones(id),
    min_multiplier      DECIMAL(3,2) DEFAULT 1.00,
    max_multiplier      DECIMAL(3,2) DEFAULT 3.00,
    demand_threshold    INT,  -- Orders per minute per driver
    supply_threshold    INT,  -- Available drivers per zone
    calculation_interval_sec INT DEFAULT 300,  -- 5 min
    is_active           BOOLEAN DEFAULT TRUE,
    updated_at          TIMESTAMPTZ DEFAULT NOW()
);
```

### Indexing Strategy
| Table | Index | Purpose |
|-------|-------|---------|
| `restaurants` | GIST on `location` | Geospatial proximity search |
| `restaurants` | GIN on `cuisine_types` | Array containment queries |
| `orders` | `(customer_id, placed_at DESC)` | Customer order history |
| `orders` | `(restaurant_id, status, placed_at)` | Restaurant order dashboard |
| `orders` | `(driver_id, status, placed_at)` | Driver trip history |
| `orders` | `(status) WHERE active` | Dispatch queries for unassigned orders |
| `order_events` | `(order_id, created_at)` | Event replay, audit |
| `menu_items` | `(restaurant_id, is_available)` | Menu loading |
| `drivers` | `(status) WHERE online` | Available driver queries |
| `zones` | GIST on `boundary` | Point-in-polygon for zone lookup |

### Partitioning / Sharding Strategy
| Table | Strategy | Partition Key | Rationale |
|-------|----------|---------------|-----------|
| `orders` | **Range (monthly)** | `placed_at` | Time-series access pattern; old orders rarely accessed; enables partition pruning |
| `order_events` | **Range (monthly)** | `created_at` | High write volume; retention policy (2 years hot, 7 years cold) |
| `driver_locations` (Redis) | **H3 Grid (Resolution 8)** | `h3_cell_id` | Geospatial partitioning; ~0.7km² per cell; even distribution |
| `ratings` | **Hash** | `target_id` | Even distribution across rating targets |
| `payments` | **Range (monthly)** | `created_at` | Compliance retention; time-based queries |

**Aurora PostgreSQL** handles partitioning natively. For orders > 100M rows, migrate to **Citus** (distributed PostgreSQL) or **Aurora Limitless** for horizontal sharding by `customer_id` (collocates customer orders).

### Data Lifecycle
| Data | Hot Retention | Cold Retention | Archive/Delete |
|------|---------------|----------------|----------------|
| Orders | 2 years (Aurora) | 7 years (S3 Parquet) | GDPR: delete on request |
| Order Events | 6 months (Aurora) | 7 years (S3/Kafka) | Compacted Kafka topic |
| Driver Locations | 24 hours (Redis) | 30 days (S3) | Auto-expire via TTL |
| Search Index | Live (OpenSearch) | N/A | Rebuild from CDC |
| Payments | 7 years (Aurora) | Perpetual (compliance) | Never delete |
| Ratings | Live (Aurora) | N/A | Soft delete only |

---

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    subgraph Client["Clients"]
        CustApp[Customer App<br/>iOS/Android/Web]
        RestApp[Restaurant App<br/>Tablet/Web]
        DrvApp[Driver App<br/>iOS/Android]
        OpsDash[Ops Dashboard<br/>Web]
    end

    subgraph Edge["Edge Layer"]
        DNS[DNS / Route 53]
        CDN[CDN / CloudFront]
        WAF[WAF / Shield]
        LB[Load Balancer<br/>ALB/NLB]
        APIGW[API Gateway<br/>REST + WebSocket]
    end

    subgraph Auth["Authentication"]
        AuthSvc[Auth Service<br/>Cognito + Custom]
        TokenVal[Token Validation<br/>JWT/JWKS]
    end

    subgraph Core["Core Services (Microservices)"]
        RestSvc[Restaurant Service<br/>Search, Menu, Hours]
        OrderSvc[Order Service<br/>State Machine, Pricing]
        DispatchSvc[Dispatch Service<br/>Matching, Assignment]
        DriverSvc[Driver Service<br/>Location, Availability]
        PaymentSvc[Payment Service<br/>Stripe/Razorpay Adapter]
        RatingSvc[Rating Service]
        PromoSvc[Promo Service]
        NotificationSvc[Notification Service<br/>Push, SMS, Email]
    end

    subgraph Async["Async / Event Layer"]
        Kafka[Kafka / MSK<br/>Order Events, Location Stream]
        SchemaReg[Schema Registry<br/>Avro/Protobuf]
    end

    subgraph Data["Data Layer"]
        PG[(Aurora PostgreSQL<br/>Primary + Replicas)]
        Redis[(ElastiCache Redis<br/>Cluster Mode)]
        ES[(OpenSearch<br/>Search Cluster)]
        S3[(S3<br/>Images, Data Lake)]
    end

    subgraph Analytics["Analytics / ML"]
        Kinesis[Kinesis / Firehose]
        Redshift[Redshift / Athena]
        ML[SageMaker<br/>Surge, ETA, Ranking]
    end

    %% Connections
    CustApp --> DNS
    RestApp --> DNS
    DrvApp --> DNS
    OpsDash --> DNS
    
    DNS --> CDN
    CDN --> WAF
    WAF --> LB
    LB --> APIGW
    
    APIGW --> AuthSvc
    APIGW --> RestSvc
    APIGW --> OrderSvc
    APIGW --> DriverSvc
    APIGW --> PaymentSvc
    APIGW --> NotificationSvc
    
    AuthSvc --> TokenVal
    
    RestSvc --> PG
    RestSvc --> ES
    RestSvc --> Redis
    RestSvc --> Kafka
    
    OrderSvc --> PG
    OrderSvc --> Redis
    OrderSvc --> Kafka
    OrderSvc --> PaymentSvc
    OrderSvc --> DispatchSvc
    
    DispatchSvc --> Redis
    DispatchSvc --> PG
    DispatchSvc --> Kafka
    DispatchSvc --> DriverSvc
    DispatchSvc --> NotificationSvc
    
    DriverSvc --> Redis
    DriverSvc --> PG
    DriverSvc --> Kafka
    
    PaymentSvc --> PG
    PaymentSvc --> Kafka
    
    RatingSvc --> PG
    RatingSvc --> Kafka
    
    PromoSvc --> PG
    PromoSvc --> Redis
    
    NotificationSvc --> Kafka
    NotificationSvc --> S3
    
    Kafka --> Kinesis
    Kafka --> PG
    Kafka --> ES
    Kinesis --> S3
    S3 --> Redshift
    Redshift --> ML
    ML --> Redis
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | Request routing, auth validation, rate limiting, request/response transformation, WebSocket upgrade | AWS API Gateway (REST + WebSocket) |
| **Auth Service** | User registration, login, JWT issuance, token refresh, MFA, password reset | AWS Cognito + Custom Lambda triggers |
| **Restaurant Service** | Restaurant CRUD, menu management, hours, search indexing, availability | Node.js/Go, PostgreSQL, OpenSearch |
| **Order Service** | Order lifecycle (state machine), pricing calculation, promo validation, idempotency | Go, PostgreSQL, Redis, Kafka |
| **Dispatch Service** | Driver-order matching, geospatial search, surge pricing, assignment logic | Go, Redis (GEO), PostgreSQL, Kafka |
| **Driver Service** | Driver onboarding, location ingestion, availability, navigation, earnings | Go, Redis (GEO + Pub/Sub), PostgreSQL |
| **Payment Service** | Payment intent, capture, refund, reconciliation, webhook handling | Node.js, PostgreSQL, Stripe/Razorpay SDK |
| **Rating Service** | Rating submission, aggregation, display | Go, PostgreSQL |
| **Promo Service** | Promo code validation, usage tracking, discount calculation | Go, PostgreSQL, Redis |
| **Notification Service** | Push (FCM/APNs), SMS (Twilio/SNS), Email (SES), in-app | Go, Kafka, AWS SNS/Pinpoint |
| **Kafka (MSK)** | Event backbone: order events, location streams, analytics, CDC | AWS MSK, Schema Registry |
| **Aurora PostgreSQL** | Primary transactional store, ACID, read replicas | AWS Aurora PostgreSQL 15+ |
| **ElastiCache Redis** | Driver locations (GEO), sessions, carts, surge counters, rate limits | AWS ElastiCache Redis 7+ Cluster |
| **OpenSearch** | Restaurant search (text + geo + facets), menu item search | AWS OpenSearch Service |
| **S3 + CloudFront** | Menu images, restaurant photos, driver documents, data lake | AWS S3, CloudFront |
| **ML Pipeline** | Surge prediction, ETA estimation, restaurant ranking, fraud detection | SageMaker, Kinesis, Redshift |

### Communication Patterns

| Interaction | Pattern | Protocol | Reason |
|-------------|---------|----------|--------|
| Client → API Gateway | Synchronous | HTTPS/REST, WSS/WebSocket | User-facing, low latency required |
| API Gateway → Services | Synchronous | gRPC (internal) / REST | Service mesh, observability, contracts |
| Order → Dispatch | Asynchronous | Kafka (order.placed topic) | Decouple, retry, replay, audit |
| Dispatch → Driver | Push | WebSocket (driver app) / Kafka | Real-time offer delivery |
| Driver → Location Service | High-frequency write | HTTPS (batched) / gRPC streaming | 5s interval, batch for efficiency |
| Location → Dispatch | Pub/Sub | Redis Pub/Sub + Kafka | Sub-millisecond location fan-out |
| Services → Kafka | Async produce | Kafka Producer (async, idempotent) | High throughput, durability |
| Kafka → Consumers | Async consume | Consumer Groups | Parallel processing, exactly-once |
| CDC (PG → ES) | Async | Debezium → Kafka → ES | Search index sync, eventual consistency |
| Analytics | Async | Kinesis Firehose → S3 → Athena | Cost-effective, columnar |

### Request / Data Flows

#### Flow 1: Customer Places Order (Happy Path)
```
1. Customer App → API Gateway: POST /orders (Idempotency-Key)
2. API Gateway → Auth: Validate JWT, extract customer_id
3. API Gateway → Order Service: Create order request
4. Order Service:
   a. Validate restaurant open, items available, address in range
   b. Calculate pricing (subtotal, tax, delivery fee, surge, promo)
   c. Create Payment Intent (Payment Service → Stripe)
   d. Persist Order (status=PLACED) + OrderItems + Payment (PENDING) in PG (transaction)
   e. Store idempotency key in Redis (24h TTL)
   f. Publish OrderPlaced event to Kafka
5. Order Service → API Gateway: Order response (order_id, status, tracking_url)
6. API Gateway → Customer App: 201 Created
7. Kafka → Dispatch Service: Consume OrderPlaced
8. Dispatch Service: Find nearby drivers (Redis GEORADIUS), apply surge, create offer
9. Dispatch Service → Driver App (WebSocket): Push dispatch offer
10. Driver App → Dispatch Service: Accept/Reject
11. On Accept: Dispatch Service updates Order (status=DRIVER_ASSIGNED), publishes event
12. Notification Service → Customer App: Push "Driver assigned"
```

#### Flow 2: Real-time Driver Location Tracking
```
1. Driver App (every 5s): POST /driver/location (batched)
2. API Gateway → Driver Service: Validate, extract driver_id
3. Driver Service:
   a. Update Redis GEOADD (driver_id, lat, lng) with TTL 30s
   b. Publish to Redis Pub/Sub channel "driver:location:{zone_id}"
   c. Async produce to Kafka "driver.locations" topic (partitioned by zone_id)
4. Dispatch Service (subscribed to Redis Pub/Sub):
   a. Receives location update in-memory
   b. Updates local driver position cache for active dispatches
   c. Recalculates ETA for assigned orders
5. Order Service (consumes Kafka):
   a. Updates order tracking state
   b. Pushes WebSocket update to Customer App
6. Analytics (Kinesis Firehose): Archives to S3 for ML training
```

#### Flow 3: Restaurant Search
```
1. Customer App → API Gateway: GET /restaurants/search?lat=...&lng=...&cuisine=...
2. API Gateway → Restaurant Service
3. Restaurant Service:
   a. Check Redis cache (key: search:{lat}:{lng}:{filters})
   b. If miss: Query OpenSearch (geo_distance + text + filters)
   c. Hydrate from PG (rating, hours, delivery fee, promo)
   d. Store in Redis (TTL 60s)
4. Return paginated results
```

### Technology Choices Justification

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Primary DB** | Aurora PostgreSQL | ACID for orders/payments, PostGIS for geo, read replicas, mature, serverless v2 for auto-scaling |
| **Cache/Geo** | ElastiCache Redis Cluster | Sub-ms GEO operations, pub/sub, sorted sets, cluster mode for horizontal scale |
| **Search** | OpenSearch | Full-text + geo + facets in one engine, horizontal scaling, managed service |
| **Event Bus** | MSK (Kafka) | Durability, replay, exactly-once, consumer groups, schema registry, ecosystem |
| **Compute** | ECS Fargate / Lambda | Serverless containers for services, Lambda for event handlers, no EC2 management |
| **API Gateway** | AWS API Gateway (REST + WebSocket) | Managed auth, throttling, WebSocket support, custom domain, WAF integration |
| **Auth** | Cognito + Custom | Managed user pools, MFA, social login, Lambda triggers for custom logic |
| **Notifications** | SNS + Pinpoint + FCM/APNs | Multi-channel, delivery receipts, segmentation |
| **Object Storage** | S3 + CloudFront | Durability, cost, global CDN, signed URLs for uploads |
| **Analytics** | Kinesis + S3 + Athena + Redshift | Serverless, columnar, SQL interface, ML integration |
| **ML** | SageMaker | Managed training/hosting, feature store, pipelines |
| **Observability** | CloudWatch + X-Ray + Prometheus/Grafana | Native AWS integration, distributed tracing, custom dashboards |

---

## 7. Deep Dives & Critical Workflows

### 7.1 Core Workflow: Order Lifecycle (State Machine)

```
PLACED
  │
  ▼ (Restaurant accepts)
RESTAURANT_CONFIRMED ──► CANCELLED_BY_RESTAURANT
  │
  ▼ (Restaurant starts prep)
PREPARING
  │
  ▼ (Restaurant marks ready)
READY_FOR_PICKUP
  │
  ▼ (Dispatch assigns driver)
DRIVER_ASSIGNED ──► CANCELLED_BY_DRIVER (driver unassigns)
  │
  ▼ (Driver en route to restaurant)
DRIVER_EN_ROUTE_TO_RESTAURANT
  │
  ▼ (Driver arrives)
DRIVER_ARRIVED_AT_RESTAURANT
  │
  ▼ (Restaurant hands off / Driver picks up)
PICKED_UP
  │
  ▼ (Driver en route to customer)
EN_ROUTE_TO_CUSTOMER
  │
  ▼ (Driver arrives at customer)
ARRIVED_AT_CUSTOMER
  │
  ▼ (Customer confirms / Driver marks delivered)
DELIVERED
  │
  ▼ (Async)
RATING_PENDING → RATED
```

**State Transition Rules:**
- Only valid transitions allowed (enforced in Order Service + DB CHECK constraint)
- Each transition emits `OrderStatusChanged` event to Kafka
- Terminal states: `DELIVERED`, `CANCELLED_*`, `REFUNDED`
- Cancellation allowed from: `PLACED`, `RESTAURANT_CONFIRMED`, `PREPARING`, `READY_FOR_PICKUP`, `DRIVER_ASSIGNED`
- Refund logic: Full refund if cancelled before `PREPARING`; partial after based on prep progress

**Concurrency Handling:**
- Optimistic locking via `version` column on `orders` table
- `UPDATE orders SET status=?, version=version+1 WHERE id=? AND version=?`
- Retry with exponential backoff on version conflict (max 3 retries)
- For high-contention states (driver assignment), use Redis distributed lock: `SET lock:order:{id} {driver_id} NX EX 10`

### 7.2 Dispatch & Matching Algorithm

**Goal:** Minimize delivery time, maximize driver utilization, fair distribution.

**Algorithm (per zone, runs every 30s + event-driven):**

```python
def match_orders_to_drivers(zone_id: UUID):
    # 1. Get unassigned orders (PLACED, RESTAURANT_CONFIRMED, READY_FOR_PICKUP)
    orders = get_unassigned_orders(zone_id)
    
    # 2. Get available drivers (ONLINE, not ON_TRIP, in zone)
    drivers = get_available_drivers(zone_id)
    
    # 3. Score each (order, driver) pair
    scores = []
    for order in orders:
        for driver in drivers:
            score = calculate_dispatch_score(order, driver)
            if score > THRESHOLD:
                scores.append((score, order.id, driver.id))
    
    # 4. Sort by score descending (best matches first)
    scores.sort(reverse=True, key=lambda x: x[0])
    
    # 5. Greedy assignment (each driver/order used once)
    assigned_drivers = set()
    assigned_orders = set()
    for score, order_id, driver_id in scores:
        if driver_id not in assigned_drivers and order_id not in assigned_orders:
            create_dispatch_offer(order_id, driver_id, score)
            assigned_drivers.add(driver_id)
            assigned_orders.add(order_id)

def calculate_dispatch_score(order, driver):
    # Distance components (Haversine via Redis GEODIST)
    d_pickup = distance(driver.loc, order.restaurant_loc)      # km
    d_delivery = distance(order.restaurant_loc, order.customer_loc)  # km
    d_total = d_pickup + d_delivery
    
    # Time components
    prep_time_remaining = max(0, order.ready_at - now())       # minutes
    travel_to_restaurant = d_pickup / avg_speed * 60           # minutes
    wait_time = max(0, prep_time_remaining - travel_to_restaurant)
    
    # Surge multiplier (higher = more attractive to driver)
    surge = get_surge_multiplier(order.zone_id)
    
    # Driver preferences
    vehicle_match = 1.0 if driver.vehicle_suitable(order) else 0.5
    driver_rating_factor = driver.rating / 5.0
    
    # Score = minimize (wait + delivery) * surge * preferences
    # Higher score = better match
    eta = wait_time + (d_delivery / avg_speed * 60)
    score = (surge * vehicle_match * driver_rating_factor) / (eta + 1)
    
    return score
```

**Key Design Decisions:**
- **Batch + Event-driven**: Periodic batch (30s) for global optimization + event-driven for new orders
- **Geospatial Index**: Redis `GEORADIUS` (geohash-based) for O(log N) nearby driver lookup
- **H3 Alternative**: For massive scale, pre-compute H3 cells (resolution 8) → driver → cell mapping
- **Fairness**: Round-robin tiebreaker for equal scores; driver rejection penalizes temporarily
- **Surge Integration**: Surge multiplier directly in score → drivers gravitate to high-demand zones

### 7.3 Geospatial Indexing: H3 vs S2 vs Geohash vs PostGIS

| Approach | Use Case | Pros | Cons |
|----------|----------|------|------|
| **Redis GEO (Geohash)** | Driver locations (real-time) | Built-in, sub-ms, TTL, pub/sub | Limited to radius queries, no polygon |
| **H3 (Uber)** | Zone partitioning, analytics | Hierarchical, equal area, efficient joins | Requires client library, not in Redis native |
| **S2 (Google)** | Complex polygons, coverage | Precise, hierarchical, polygon support | Complex, heavier |
| **PostGIS** | Restaurant search, zone boundaries | Full SQL, polygons, indexing, ACID | Slower than in-memory, connection overhead |

**Our Choice: Hybrid**
- **Driver Locations (Real-time)**: Redis GEO (geohash base) — `GEOADD`, `GEORADIUS`, `GEODIST`, TTL auto-expiry
- **Zone Boundaries & Restaurant Search**: PostGIS (GIST index) + OpenSearch (geo_distance)
- **Analytics & ML Features**: H3 (resolution 8) — pre-computed cell IDs on orders/drivers for fast aggregation

**Redis GEO Implementation:**
```redis
# Driver comes online
GEOADD drivers:zone:zone_123 -122.4194 37.7749 "drv_789"
EXPIRE drivers:zone:zone_123 30  # Auto-expire if no update

# Dispatch finds nearby drivers (5km radius)
GEORADIUS drivers:zone:zone_123 -122.4194 37.7749 5 km WITHDIST WITHCOORD COUNT 20 ASC

# Distance for scoring
GEODIST drivers:zone:zone_123 "drv_789" -122.4194 37.7749 km
```

**H3 Pre-computation (Batch/Stream):**
```sql
-- On order insert, compute H3 cell for restaurant and customer
UPDATE orders SET 
    restaurant_h3_8 = h3_latlng_to_cell(restaurant_lat, restaurant_lng, 8),
    customer_h3_8 = h3_latlng_to_cell(customer_lat, customer_lng, 8)
WHERE id = ?;

-- Driver location stream → H3 cell
-- Enables: SELECT count(*) FROM drivers WHERE h3_8 = ? AND status = 'ONLINE'
```

### 7.4 Real-time Order Tracking (WebSocket)

**Architecture:**
```
Driver App → API Gateway (WebSocket) → Driver Service → Redis Pub/Sub → Dispatch Service
                                                              ↓
Customer App ← API Gateway (WebSocket) ← Order Service ← Kafka ← Dispatch Service
```

**Implementation Details:**
- **Connection Management**: API Gateway manages WebSocket connections (`$connect`, `$disconnect`, `$default` routes)
- **Connection Registry**: Redis Hash `ws:connections:{order_id}` → `{connection_id: customer_id}`
- **Message Flow**: 
  1. Driver location update → Dispatch Service recalculates ETA
  2. Dispatch publishes `TrackingUpdate` to Kafka `order.tracking` (partitioned by `order_id`)
  3. Order Service consumes, pushes to API Gateway via `@connections` API
  4. API Gateway fans out to all connections for that `order_id`
- **Scaling**: API Gateway WebSocket scales automatically; use `connectionId` for targeting
- **Reconnection**: Client reconnects with `order_id`; Order Service sends current state snapshot
- **Message Format**: 
  ```json
  { "type": "LOCATION", "driver": {...}, "location": {...}, "eta_min": 8, "status": "EN_ROUTE_TO_CUSTOMER" }
  { "type": "STATUS", "status": "PICKED_UP", "timestamp": "..." }
  ```

**Failure Handling:**
- Driver location gap > 30s → mark driver as `STALE`, exclude from dispatch
- WebSocket disconnect → client reconnects, receives last known state
- Kafka consumer lag > 1000 → alert, scale consumer group

### 7.5 Surge Pricing

**Requirements:**
- Dynamic multiplier per zone (1.0x to 3.0x)
- Update every 5 minutes based on supply/demand
- Transparent to customer (shown in delivery fee)
- Driver sees multiplier on offer

**Algorithm (per zone, every 5 min):**
```python
def calculate_surge_multiplier(zone_id):
    config = get_surge_config(zone_id)
    
    # Demand: orders per minute in last 10 min
    demand = count_orders_last_n_minutes(zone_id, 10) / 10.0
    
    # Supply: available drivers in zone
    supply = count_available_drivers(zone_id)
    
    if supply == 0:
        return config.max_multiplier
    
    ratio = demand / supply  # orders per driver per minute
    
    # Piecewise linear: 1.0 at ratio=0.5, max at ratio=3.0
    if ratio <= 0.5:
        return 1.0
    elif ratio >= 3.0:
        return config.max_multiplier
    else:
        # Linear interpolation
        return 1.0 + (config.max_multiplier - 1.0) * (ratio - 0.5) / 2.5

# Store in Redis for fast access
redis.hset("surge:multipliers", zone_id, multiplier)
redis.expire("surge:multipliers", 300)  # 5 min TTL
```

**Integration Points:**
- Order Service: Reads multiplier at order placement → applies to delivery fee
- Dispatch Service: Includes multiplier in driver offer score
- Driver App: Displays multiplier on offer screen
- Customer App: Shows "High demand" badge, adjusted fee

**Edge Cases:**
- Surge changes after order placed → honor original price (price lock)
- Manual override by ops for events/emergencies
- Gradual decay to prevent oscillation (hysteresis)

### 7.6 Payment Processing (Idempotency & Reconciliation)

**Flow:**
```
1. Order Service → Payment Service: CreatePaymentIntent(order_id, amount, idempotency_key)
2. Payment Service → Stripe: POST /payment_intents (idempotency_key)
3. Stripe → Payment Service: PaymentIntent (client_secret, status=REQUIRES_PAYMENT_METHOD)
4. Payment Service → PG: INSERT payment (status=PENDING, payment_intent_id)
5. Payment Service → Order Service: client_secret
6. Customer App → Stripe.js: Confirm payment with client_secret
7. Stripe → Payment Service (Webhook): payment_intent.succeeded
8. Payment Service → PG: UPDATE payment (status=CAPTURED, captured_at)
9. Payment Service → Kafka: PaymentCaptured event
10. Order Service (consumer): Transition order to RESTAURANT_CONFIRMED
```

**Idempotency:**
- Every payment operation uses `idempotency_key` (UUID v4 from Order Service)
- Stripe/Razorpay natively support idempotency keys
- Payment Service stores key → prevents duplicate charges on retry

**Reconciliation (Daily Batch):**
```sql
-- Find payments where gateway status != local status
SELECT p.* FROM payments p
JOIN stripe_payouts sp ON p.payment_intent_id = sp.payment_intent_id
WHERE p.status != sp.status AND p.updated_at < NOW() - INTERVAL '1 hour';
```
- Automated retry for `PENDING` > 1 hour
- Alert on discrepancies > $100
- Monthly financial audit report

### 7.7 Caching Strategy

| Cache | Key Pattern | TTL | Invalidation | Strategy |
|-------|-------------|-----|--------------|----------|
| Restaurant Search | `search:{geohash}:{filters}` | 60s | On menu/hours update | Cache-aside |
| Restaurant Detail | `restaurant:{id}` | 300s | On update (pub/sub) | Cache-aside |
| Menu | `menu:{restaurant_id}` | 300s | On item update | Cache-aside |
| Customer Cart | `cart:{customer_id}` | 24h | On order placement | Write-through |
| Driver Profile | `driver:{id}` | 600s | On update | Cache-aside |
| Surge Multipliers | `surge:multipliers` | 300s | Auto (recomputed) | Write-through |
| Promo Validation | `promo:{code}` | 60s | On usage/usage_limit | Cache-aside |
| Zone Config | `zone:{id}` | 3600s | Rare changes | Cache-aside |

**Hot Key Mitigation:**
- Popular restaurant menus → add random jitter to TTL (300-360s)
- Use Redis Cluster mode for horizontal scaling
- Circuit breaker on cache failures (fail open to DB)

### 7.8 Asynchronous Processing (Kafka)

**Topics & Partitions:**
| Topic | Partitions | Key | Retention | Consumers |
|-------|------------|-----|-----------|-----------|
| `order.events` | 100 | `order_id` | 7 days | Dispatch, Notification, Analytics, Payment |
| `driver.locations` | 50 | `zone_id` | 24 hours | Dispatch, Analytics, ML |
| `restaurant.updates` | 20 | `restaurant_id` | 7 days | Search Indexer, Notification |
| `payment.events` | 20 | `payment_id` | 30 days | Order, Accounting, Fraud |
| `rating.events` | 10 | `target_id` | 30 days | Aggregation, Notification |
| `promo.usage` | 10 | `promo_code_id` | 90 days | Promo Service, Analytics |

**Consumer Groups:**
- `dispatch-service`: `order.events` (order.placed, order.ready)
- `notification-service`: `order.events`, `payment.events`, `rating.events`
- `search-indexer`: `restaurant.updates` → OpenSearch
- `analytics-consumer`: All topics → Kinesis Firehose → S3
- `ml-feature-store`: `driver.locations`, `order.events` → SageMaker Feature Store

**Delivery Guarantees:**
- **Order events**: Exactly-once (transactional outbox in Order Service + idempotent consumers)
- **Driver locations**: At-least-once (duplicates harmless, deduplicated by timestamp)
- **Payments**: Exactly-once (idempotency keys + Stripe guarantees)

**Dead Letter Queues:**
- Each consumer group has DLQ topic (`{topic}.dlq`)
- Max 3 retries with exponential backoff (1s, 5s, 30s)
- DLQ messages → alert → manual replay after fix

### 7.9 Failure Scenarios & Recovery

| Failure | Detection | Mitigation | Recovery |
|---------|-----------|------------|----------|
| **Restaurant DB primary down** | Health check, replica lag | Failover to replica (RPO < 1s, RTO < 30s) | Aurora auto-failover, promote replica |
| **Redis cluster node failure** | ElastiCache events | Multi-AZ, replica promotion | Auto-failover, client retry with backoff |
| **Kafka broker down** | MSK monitoring | ISR (in-sync replicas), min.insync.replicas=2 | Auto-rebalance, producer acks=all |
| **Driver location gap** | No update > 30s | Mark driver STALE, reassign active orders | Driver app reconnect, location resume |
| **WebSocket connection drop** | `$disconnect` event | Client reconnect with exponential backoff | Order Service sends state snapshot |
| **Payment gateway timeout** | Circuit breaker open | Fail open for new orders (queue), retry captured | Idempotency key ensures no double charge |
| **Surge calculation error** | Metric anomaly | Fallback to 1.0x, alert ops | Manual override, fix deployed |
| **Search index stale** | CDC lag > 60s | Fallback to PG query (slower) | Debezium restart, reindex |
| **Zone overload (too many orders)** | Queue depth > threshold | Auto-scale dispatch consumers, shed low-priority | Surge kicks in, reduces demand |

### 7.10 Bottleneck Analysis

| Bottleneck | Cause | Solution |
|------------|-------|----------|
| **Dispatch matching latency** | O(N×M) scoring for large zones | Partition zones smaller; pre-filter by H3 cell; async scoring |
| **Driver location write throughput** | 5K updates/sec single Redis | Redis Cluster (shard by zone_id); batch updates |
| **Order placement contention** | Hot restaurant (viral) | Key salting (restaurant_id + random suffix); queue orders |
| **Search query latency** | Complex geo + text + facets | OpenSearch warmers; result caching; query optimization |
| **WebSocket connection count** | 50K concurrent | API Gateway auto-scale; connection draining on deploy |
| **Kafka consumer lag** | Slow downstream (analytics) | Scale consumer group; prioritize order.events partition |
| **Payment gateway latency** | External dependency | Async payment confirmation; circuit breaker; fallback queue |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Component | Scaling Strategy | Trigger |
|-----------|------------------|---------|
| **API Gateway** | Managed (auto) | CPU > 70%, latency p99 > 500ms |
| **Restaurant Service** | ECS Fargate (HPA) | CPU > 60%, RPS > 1000/task |
| **Order Service** | ECS Fargate (HPA) | CPU > 60%, queue depth > 100 |
| **Dispatch Service** | ECS Fargate (HPA) | Kafka lag > 100, zone count |
| **Driver Service** | ECS Fargate (HPA) | WebSocket connections > 5K/task |
| **Payment Service** | ECS Fargate (HPA) | CPU > 50%, external latency |
| **Aurora PostgreSQL** | Read replicas (up to 15) | Replica lag > 1s, read CPU > 70% |
| **Aurora Storage** | Auto (up to 128 TB) | Storage > 80% |
| **ElastiCache Redis** | Cluster mode (add shards) | Memory > 70%, CPU > 60% |
| **OpenSearch** | Add data nodes | CPU > 60%, JVM heap > 70% |
| **Kafka (MSK)** | Add brokers, reassign partitions | Disk > 70%, CPU > 60% |

**Sharding Strategy for Orders (Beyond 100M):**
- Migrate to **Aurora Limitless** or **Citus**
- Shard by `customer_id` (collocates customer orders)
- Reference tables (restaurants, zones) replicated to all shards
- Distributed transactions via 2PC for cross-shard (rare)

### Load Balancing
- **External**: ALB (Layer 7) → API Gateway → Target Groups (ECS Services)
- **Internal**: Service Discovery (AWS Cloud Map) + gRPC client-side load balancing
- **WebSocket**: API Gateway manages connections; sticky via `connectionId`
- **Algorithm**: Round-robin (ALB), Least Requests (gRPC)
- **Health Checks**: `/health` endpoint (checks DB, Redis, Kafka connectivity)

### Fault Tolerance
| Layer | Mechanism |
|-------|-----------|
| **Compute** | Multi-AZ ECS Fargate (min 2 tasks per AZ); Lambda multi-AZ |
| **Database** | Aurora Multi-AZ (synchronous replication); read replicas in 3 AZs |
| **Cache** | ElastiCache Multi-AZ with auto-failover; cluster mode |
| **Search** | OpenSearch Multi-AZ (3 dedicated master nodes) |
| **Messaging** | MSK Multi-AZ (3 AZs); min.insync.replicas=2; acks=all |
| **Storage** | S3 (11 9's durability); Cross-Region Replication for critical data |
| **Network** | VPC with 3 AZs; NAT Gateways per AZ; Transit Gateway for peering |

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 15 min | Multi-AZ auto-failover, pre-warmed capacity |
| **RPO (Recovery Point Objective)** | < 1s (orders) | Aurora synchronous replication; Kafka acks=all |
| **RPO (Analytics)** | < 1 hour | Kinesis Firehose buffer (60s/64MB) |
| **Backup** | Daily snapshots | Aurora automated backups (35 days); S3 versioning |
| **Cross-Region DR** | Pilot Light | Aurora Global Database (secondary region); MSK replicator; S3 CRR |
| **Failover Testing** | Monthly | Game days; chaos engineering (Gremlin/AWS FIS) |

### Performance Optimization
| Area | Optimization |
|------|--------------|
| **API Latency** | gRPC internal; connection pooling; prepared statements; query optimization |
| **Database** | Partitioned tables (orders by month); covering indexes; `pg_stat_statements` monitoring |
| **Cache** | Pipeline Redis commands; Lua scripts for atomic ops; connection pooling |
| **Search** | OpenSearch index templates; shard sizing (20-40GB); search shards = 3× data nodes |
| **WebSocket** | Binary protocol (protobuf); delta updates; compression (permessage-deflate) |
| **Kafka** | Producer batching (linger.ms=5, batch.size=64KB); compression (zstd); fetch.max.bytes |
| **Images** | WebP format; responsive sizes; CloudFront edge caching; signed URLs for upload |
| **ML Inference** | SageMaker Serverless Inference; batch transform for nightly; feature store caching |

---

## 9. Security & Data Protection

### Authentication
- **Customers**: Email/phone + password (bcrypt), OAuth (Google, Apple), MFA (TOTP, SMS)
- **Restaurants**: Email + password, SSO (SAML/OIDC) for chains
- **Drivers**: Phone + OTP, background check verified before ONLINE
- **Platform Ops**: SSO (Okta/Azure AD), MFA required, session timeout 1h
- **Tokens**: JWT (RS256), 15min access, 30d refresh; JWKS rotation weekly
- **API Gateway**: Validates JWT, extracts claims, enforces scopes

### Authorization (RBAC + ABAC)
| Role | Permissions |
|------|-------------|
| `customer` | Read own orders, write cart, place orders, rate |
| `restaurant` | Read/write own menu, hours; read own orders; update order status |
| `driver` | Read assigned orders; write location, availability; read own earnings |
| `support` | Read all orders (PII masked); issue refunds; view driver/customer |
| `ops` | Full read/write; surge override; system config |
| `admin` | All permissions; user management; audit log access |

**ABAC Rules:**
- Restaurant can only access orders where `restaurant_id = claim.restaurant_id`
- Driver can only access orders where `driver_id = claim.driver_id` OR `status = READY_FOR_PICKUP` (for offers)
- Customer can only access orders where `customer_id = claim.sub`

### Data Encryption
| State | Method |
|-------|--------|
| **In Transit** | TLS 1.3 everywhere (ALB, API Gateway, gRPC, Redis, Kafka, DB) |
| **At Rest (DB)** | Aurora encryption (AWS KMS managed keys) |
| **At Rest (Redis)** | ElastiCache encryption (in-transit + at-rest) |
| **At Rest (S3)** | SSE-S3 (default) + SSE-KMS for PII buckets |
| **At Rest (Kafka)** | MSK encryption (TLS + storage encryption) |
| **PII Fields** | Application-level encryption (envelope) for SSN, bank account, DL |

### PII / Sensitive Data Handling
- **Minimization**: Only collect required data (no SSN for customers)
- **Masking**: Logs show `email: u***@example.com`, `phone: +1-***-***-1234`
- **Tokenization**: Payment cards → Stripe tokens (never touch raw PAN)
- **Bank Accounts**: Encrypted with dedicated KMS key; accessed only by Payment Service
- **Driver Documents**: S3 with SSE-KMS; presigned URLs for upload; access logged
- **Retention**: GDPR/CCPA delete API; 30-day grace period; backup purge within 90 days
- **Access Logging**: CloudTrail + custom audit log for all PII access

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **API Abuse** | Rate limiting (token bucket): 100 req/min customer, 500 req/min driver/restaurant |
| **Order Fraud** | ML fraud scoring (SageMaker) on order placement; velocity checks; device fingerprinting |
| **Promo Abuse** | Per-user limits; device/IP tracking; ML anomaly detection |
| **Driver Fraud** | GPS spoofing detection (speed, jump distance); route deviation alerts |
| **Account Takeover** | MFA; suspicious login alerts; device trust scores |
| **DDoS** | AWS Shield Standard (free); WAF rate rules; API Gateway throttling |
| **SQL Injection** | Parameterized queries; ORM; WAF SQLi rules |
| **XSS** | CSP headers; input sanitization; React auto-escape |

### Audit Logging
- **All Mutations**: Order status changes, payment captures, refunds, promo usage, driver assignments
- **Admin Actions**: Surge overrides, manual refunds, user bans, config changes
- **Access**: PII reads (support, ops), export requests
- **Storage**: Immutable append-only (Kafka `audit.log` topic → S3 → Athena)
- **Retention**: 7 years (compliance)
- **Query**: Athena for investigations; real-time alerts for sensitive actions

---

## 10. Observability & Operations

### Metrics (Business + Infrastructure)

#### Business Metrics (Key Dashboards)
| Metric | Target | Alert Threshold |
|--------|--------|-----------------|
| **Orders Placed/min** | Track trend | Drop > 50% vs 1h ago |
| **Order Success Rate** | > 99% | < 98% for 5 min |
| **Avg Delivery Time** | < 35 min | > 50 min p90 |
| **Driver Utilization** | 60-80% | < 40% or > 95% |
| **Restaurant Acceptance Rate** | > 95% | < 90% |
| **Customer NPS** | > 50 | Drop > 10 pts |
| **Payment Success Rate** | > 99.5% | < 99% |
| **Surge Coverage** | % zones surged | > 80% zones surged |

#### Infrastructure Metrics
| Component | Key Metrics |
|-----------|-------------|
| **API Gateway** | Latency (p50, p95, p99), 4xx/5xx rate, RPS, throttled requests |
| **ECS Services** | CPU, Memory, Task count, Deployment health, Request latency |
| **Aurora** | CPU, Connections, Replica lag, Deadlocks, Buffer cache hit ratio |
| **Redis** | Memory, CPU, Hit rate, Evictions, Connections, Latency |
| **OpenSearch** | Cluster health, JVM heap, Search latency, Indexing latency, Queue size |
| **Kafka** | Consumer lag, Under-replicated partitions, Controller changes, Disk usage |
| **WebSocket** | Active connections, Message throughput, Error rate, Connection duration |

### Logging
- **Format**: JSON (structured), correlation ID (`x-request-id`) propagated across services
- **Levels**: ERROR (actionable), WARN (degraded), INFO (key lifecycle), DEBUG (troubleshooting)
- **Fields**: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `user_id`, `order_id`, `message`, `context`
- **Aggregation**: CloudWatch Logs → OpenSearch (log analytics) → S3 (archive)
- **Retention**: 30 days hot (OpenSearch), 1 year warm (S3), 7 years cold (Glacier)

### Distributed Tracing
- **Instrumentation**: OpenTelemetry (Go, Node.js, Java auto-instrumentation)
- **Propagation**: W3C TraceContext headers (`traceparent`, `tracestate`)
- **Backend**: AWS X-Ray (native) + Jaeger (self-hosted for custom spans)
- **Sampling**: 10% baseline, 100% for errors, 100% for `order.*` critical paths
- **Key Spans**: HTTP request, gRPC call, DB query, Redis op, Kafka produce/consume, external API

### Alerting
| Alert | Condition | Severity | Notification |
|-------|-----------|----------|--------------|
| **Order Placement Down** | Success rate < 95% for 2 min | P1 (Page) | PagerDuty, Slack, SMS |
| **Dispatch Stalled** | Kafka lag > 1000 for 5 min | P1 | PagerDuty |
| **Driver Location Gap** | No updates > 60s for > 10% drivers | P2 | Slack, Email |
| **Database CPU High** | > 85% for 10 min | P2 | Slack |
| **Redis Memory High** | > 85% | P2 | Slack |
| **Search Degraded** | p99 latency > 2s | P2 | Slack |
| **Payment Gateway Errors** | 5xx > 5% for 5 min | P1 | PagerDuty |
| **WebSocket Connections Drop** | > 30% drop in 5 min | P2 | Slack |
| **Surge Calculation Failed** | No update > 10 min | P2 | Slack |
| **DLQ Growth** | Messages > 100 | P2 | Slack |

### Operational Recovery (Runbooks)

| Incident | Runbook Steps |
|----------|---------------|
| **Order Service High Latency** | 1. Check Aurora CPU/connections 2. Check Redis hit rate 3. Check Kafka consumer lag 4. Scale ECS tasks 5. Enable circuit breaker for non-critical calls |
| **Dispatch Not Assigning** | 1. Check Dispatch Service health 2. Check Redis GEO data freshness 3. Check Kafka `order.events` lag 4. Verify driver availability 5. Manual surge override if needed |
| **WebSocket Storm** | 1. Check API Gateway metrics 2. Check Order Service CPU 3. Enable connection rate limit 4. Deploy fix if code issue 5. Drain connections gracefully |
| **Payment Failures** | 1. Check Stripe status page 2. Check Payment Service logs 3. Verify webhook delivery 4. Enable fallback queue 5. Manual reconciliation for stuck payments |
| **Search Returning Stale Data** | 1. Check Debezium connector status 2. Check Kafka `restaurant.updates` lag 3. Check OpenSearch indexing errors 4. Trigger manual reindex if needed |
| **Aurora Failover** | 1. Verify replica promoted 2. Check application reconnection 3. Monitor replica lag 4. Verify read replicas healthy 5. Post-incident review |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| # | Decision | Rationale | Alternatives Considered |
|---|----------|-----------|------------------------|
| 1 | **Aurora PostgreSQL as primary DB** | ACID for orders/payments, PostGIS for geo, read replicas, mature ecosystem, serverless v2 | DynamoDB (no transactions, no geo), CockroachDB (operational complexity), MySQL (weaker PostGIS) |
| 2 | **Redis GEO for driver locations** | Sub-ms GEORADIUS, built-in TTL, pub/sub, cluster mode | PostGIS (slower, connection overhead), H3 in Redis (custom implementation), Cassandra (no native geo) |
| 3 | **OpenSearch for restaurant search** | Unified full-text + geo + facets, horizontal scaling, managed | PostgreSQL + pg_trgm (limited scale), Algolia (cost), Meilisearch (less mature geo) |
| 4 | **Kafka (MSK) for event backbone** | Durability, replay, exactly-once, schema registry, ecosystem | Kinesis (no replay, no exactly-once), SQS/SNS (no ordering, no replay), EventBridge (limited throughput) |
| 5 | **WebSocket for real-time tracking** | Bidirectional, low latency, native browser support, API Gateway managed | SSE (unidirectional), Long polling (high latency), MQTT (client complexity) |
| 6 | **Optimistic locking for order state** | Low contention in practice, no distributed lock overhead | Pessimistic locking (DB row locks - contention), Redis distributed lock (extra hop) |
| 7 | **Hybrid geospatial (Redis GEO + PostGIS + H3)** | Each tool for its strength: real-time, query, analytics | Single system (compromise on performance or features) |
| 8 | **Saga (orchestration) for order flow** | Centralized visibility, compensation handling, retry logic | Choreography (hard to debug, cyclic dependencies), 2PC (not available across services) |
| 9 | **Idempotency keys for all mutations** | Exactly-once semantics without distributed transactions | Deduplication tables (more storage), natural idempotency (not universal) |
| 10 | **Surge pricing in dispatch score** | Drivers naturally gravitate to high-demand zones | Separate surge notification (delayed), fixed zone bonuses (inflexible) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Monolith (Rails/Django)** | Cannot scale dispatch/location independently; team autonomy needed |
| **DynamoDB for Orders** | No native transactions across order+payment+items; no geo queries; cost at scale |
| **Cassandra for Driver Locations** | No native geospatial; TTL + geo requires custom; operational burden |
| **gRPC for Client APIs** | Browser support requires proxy; REST + WebSocket simpler for mobile/web |
| **Choreography for Order Flow** | Debugging distributed flow is hard; compensation logic scattered |
| **Single Region** | No DR; latency for multi-city expansion |
| **Self-managed Kafka** | Operational overhead; MSK provides multi-AZ, monitoring, patching |
| **Custom Auth Service** | Cognito provides MFA, social login, token management, Lambda triggers |
| **Polling for Tracking** | Battery drain, high latency, server load; WebSocket is standard |

### Bottlenecks & Limitations

| Bottleneck | Current Limit | Mitigation Path |
|------------|---------------|-----------------|
| **Dispatch Matching O(N×M)** | ~500 drivers × 200 orders/zone | H3 cell pre-filtering; ML-based candidate generation; zone splitting |
| **Redis GEO Memory** | ~1M drivers per cluster | Cluster mode (shard by zone); compression; TTL tuning |
| **OpenSearch Write Throughput** | ~10K docs/sec/node | Bulk indexing; dedicated coordinating nodes; warmer shards |
| **WebSocket Connection Count** | 50K per API Gateway | Multiple API Gateways (regional); connection pooling |
| **Aurora Write Throughput** | ~50K writes/sec (primary) | Read replicas for reads; Aurora Limitless for sharding; batch writes |
| **Kafka Partition Count** | 100 partitions (order.events) | Increase partitions (requires topic recreation); key design |
| **Surge Oscillation** | Rapid multiplier changes | Hysteresis; minimum update interval; smoothing |

### Future Improvements

| Area | Improvement | Effort |
|------|-------------|--------|
| **ML-Powered Dispatch** | Reinforcement learning for matching; contextual bandits | High (6-12 months) |
| **Multi-Modal Delivery** | Bike/walk/drone/robot; vehicle routing optimization | High |
| **Real-time Kitchen Visibility** | IoT integration; prep time prediction | Medium |
| **Dynamic Zone Rebalancing** | H3-based zone splitting/merging based on demand | Medium |
| **Customer Promise API** | Accurate delivery time quotes at search (not just order) | Medium |
| **Driver Efficiency Tools** | Multi-order batching; route optimization; earnings optimizer | High |
| **Restaurant Auto-Pilot** | Auto-accept based on capacity; dynamic prep times | Medium |
| **Cross-Platform Loyalty** | Unified points across food/grocery/pharmacy | High |
| **Voice/Chat Ordering** | LLM-powered conversational ordering | Medium |
| **Sustainability Tracking** | Carbon footprint per delivery; eco-friendly options | Low |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Aurora PostgreSQL + PostGIS** for transactional order/payment data with geospatial queries
2. **ElastiCache Redis GEO** for sub-millisecond driver location ingestion and dispatch queries
3. **OpenSearch** for unified restaurant search (text + geo + facets) with CDC sync
4. **Kafka (MSK)** as the event backbone enabling async workflows, replay, and analytics
5. **Hybrid Geospatial Strategy** (Redis GEO real-time, PostGIS persistent, H3 analytics) — each tool for its strength

### Biggest Technical Challenges
1. **Dispatch Matching at Scale**: O(N×M) scoring with real-time constraints → solved by H3 cell pre-filtering, zone partitioning, and greedy assignment
2. **Real-time Tracking Consistency**: WebSocket fan-out to 50K connections with sub-200ms latency → solved by API Gateway managed WebSockets + Kafka partitioning by order_id
3. **Surge Pricing Stability**: Preventing oscillation while responding to supply/demand → solved by hysteresis, minimum intervals, and smoothing
4. **Exactly-Once Payments**: Idempotency keys + Stripe guarantees + transactional outbox pattern
5. **Multi-Tenant Restaurant Isolation**: Row-level security, per-restaurant caches, scoped API permissions

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Latency (Search)** | Eventual (5s) | Strong consistency for restaurant search results |
| **Consistency vs Availability (Orders)** | Strong (CP) | Availability during DB failover (~30s) |
| **Latency vs Throughput (Dispatch)** | Low latency matching | Global optimal matching (greedy local) |
| **Simplicity vs Scale (Monolith → Micro)** | Microservices | Operational complexity, distributed tracing |
| **Cost vs Performance (Redis Cluster)** | Cluster mode | Higher cost vs single node |

### Potential Follow-up Questions
1. **How would you handle a viral restaurant (10K orders/min)?**
   - Key salting (restaurant_id + random suffix), virtual queue with position, async order acceptance, rate limiting per customer
2. **How to ensure driver location privacy?**
   - Only share with assigned customer/restaurant; aggregate for analytics; purge raw locations after 24h; differential privacy for heatmaps
3. **How would you implement group ordering?**
   - Order group entity, shared cart (CRDT or operational transform), split payments, single dispatch
4. **How to expand to multi-country with data residency?**
   - Aurora Global Database with regional clusters; data partitioning by country; separate Kafka clusters; local payment gateways
5. **How to handle driver multi-apping (working for multiple platforms)?**
   - Shorter offer timeout (10s), priority for exclusive drivers, predictive availability modeling
6. **What if Kafka is down?**
   - Order Service writes to transactional outbox table (PG); relay process publishes when Kafka recovers; local dispatch cache for critical path
7. **How to optimize for "dark kitchens" (delivery-only brands)?**
   - Virtual restaurant entities sharing kitchen; consolidated dispatch; kitchen capacity modeling
8. **How would you build the ML feature store?**
   - SageMaker Feature Store; features: driver density, historical demand, weather, events, restaurant prep time; online + offline store

---

*Document Version: 1.0*  
*Generated following Generic_format.md template*  
*Sources: system-design-explainer/NOTES.md, grokking-system-design patterns, awesome-system-design solutions/patterns, system-design-primer*