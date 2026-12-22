# System Design: Design a Shopping Cart

## 1. Problem Understanding

### Problem Statement
Design a shopping cart system that allows users to add, update, and remove items; persists carts across devices and sessions; supports guest carts that merge into authenticated user carts on login; and hands off to checkout for price confirmation and inventory reservation.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Scale** | 300M users with carts, 50M daily active carts (from grokking-system-design) |
| **Cart lifetime** | Guest carts: 30 days TTL; Authenticated carts: 90 days TTL, refreshed on write |
| **Items per cart** | Average 20 items, max 100 items |
| **Price/stock in cart?** | No — cart stores SKU + quantity only; price and stock fetched at read time and re-verified at checkout |
| **Consistency model** | Eventual consistency for cart writes (availability over strong consistency); checkout uses strong consistency |
| **Merge strategy** | Union by SKU, keep max quantity; tombstones for removals |
| **Checkout integration** | Cart service hands off cart version to checkout; checkout re-prices and reserves inventory |

### Scope & Assumptions
**In Scope:**
- Cart CRUD operations (add, update, remove, get)
- Guest cart creation and merge on login
- Cart versioning for optimistic concurrency
- Price/stock enrichment at read time
- Checkout handoff

**Out of Scope:**
- Payment processing (handled by checkout/payment service)
- Inventory reservation (handled at checkout)
- Recommendation engine
- Promotions/coupon engine (coupon codes validated at checkout)
- Order management post-checkout

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Guest User** | Unauthenticated user with session-based cart (cookie/localStorage) |
| **Authenticated User** | Logged-in user with persistent cart tied to user_id |
| **Cart Service** | Owns cart state, handles merge, versioning |
| **Price Service** | Provides current price for SKU |
| **Inventory Service** | Provides stock availability for SKU |
| **Checkout Service** | Consumes cart, re-prices, reserves inventory, creates order |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Add item to cart (SKU, quantity) | P0 |
| FR2 | Update item quantity in cart | P0 |
| FR3 | Remove item from cart | P0 |
| FR4 | Get cart with current prices and stock flags | P0 |
| FR5 | Create guest cart (anonymous session) | P0 |
| FR6 | Merge guest cart into authenticated cart on login | P0 |
| FR7 | Return cart version for optimistic locking | P0 |
| FR8 | Hand off cart to checkout with version | P0 |
| FR9 | Cart persists across devices for authenticated users | P0 |
| FR10 | Idempotent write operations via client-generated opId | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Availability** | 99.99% for cart writes (add/update/remove always succeeds) |
| NFR2 | **Write Latency** | p99 < 50ms for cart mutations |
| NFR3 | **Read Latency** | p99 < 100ms for cart GET (including price/stock enrichment) |
| NFR4 | **Read/Write Ratio** | ~2:1 (reads slightly higher due to page loads) |
| NFR5 | **Cart TTL** | Guest: 30 days; Authenticated: 90 days (refreshed on write) |
| NFR6 | **Peak Traffic Handling** | 10x average during sale events |
| NFR7 | **Data Durability** | Cart survives single AZ failure; multi-AZ replication |
| NFR8 | **Consistency** | Eventual for cart; Strong for checkout handoff |

### Out of Scope
- Payment processing, order fulfillment, returns
- Coupon/promotion application (validated at checkout)
- Real-time collaborative cart editing
- Cart sharing between users
- Wishlist / save-for-later (separate feature)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Source |
|--------|-------|--------|
| Total users with carts | 300M | grokking-system-design |
| Daily active carts (DAU) | 50M | grokking-system-design |
| Writes per active cart/day | 10 | grokking-system-design |
| Reads per write | 2 | grokking-system-design |
| Peak multiplier | 10x | grokking-system-design (sale events) |
| Checkouts per day | 10M | grokking-system-design |

### Computed Rates
| Metric | Average | Peak (10x) |
|--------|---------|------------|
| **Write QPS** | 50M × 10 / 86,400 ≈ **5,800 QPS** | **58,000 QPS** |
| **Read QPS** | 50M × 20 / 86,400 ≈ **11,600 QPS** | **116,000 QPS** |
| **Checkout QPS** | 10M / 86,400 ≈ **116 QPS** | **1,160 QPS** |

### Storage Estimation
| Metric | Calculation | Result |
|--------|-------------|--------|
| Items per cart (avg) | 20 | — |
| Bytes per item (SKU + qty + metadata) | ~100 bytes | — |
| Cart document size | 20 × 100 = 2 KB | — |
| Total carts | 300M | — |
| **Total storage** | 300M × 2 KB = **600 GB** | grokking-system-design |
| **With overhead (indexes, versions, TTL)** | ~2× | **~1.2 TB** |

### Bandwidth Estimation
| Direction | Calculation | Result |
|-----------|-------------|--------|
| **Write ingress** | 58K QPS × 500 bytes (request) | ~29 MB/s peak |
| **Read egress** | 116K QPS × 3 KB (cart + prices) | ~348 MB/s peak |

### Key Observations
1. **600 GB fits in memory** — a modest Redis/ElastiCache cluster (e.g., 3× r6g.4xlarge = 384 GB each) can hold the hot set
2. **Load is naturally partitioned** — each cart is independent; 58K peak QPS spreads across 50M active carts → ~1 write/cart/second at peak
3. **Price/Inventory services are the bottleneck** — cart store handles key-value easily; downstream price/stock calls need caching
4. **Guest carts dominate count** — many guest carts never convert; TTL-based cleanup essential

---

## 4. API Design

### API Endpoints
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/cart` | Get current cart (authenticated or guest) |
| `POST` | `/api/v1/cart/items` | Add item to cart |
| `PATCH` | `/api/v1/cart/items/{sku}` | Update item quantity |
| `DELETE` | `/api/v1/cart/items/{sku}` | Remove item from cart |
| `POST` | `/api/v1/cart/merge` | Merge guest cart into authenticated cart |
| `POST` | `/api/v1/cart/checkout` | Initiate checkout with cart version |

### Request / Response Payloads

#### GET /api/v1/cart
**Response (200 OK):**
```json
{
  "cartId": "cart_abc123",
  "userId": "user_456",           // null for guest
  "version": "v3-a1b2c3d4",       // version vector for optimistic locking
  "items": [
    {
      "sku": "SKU-789",
      "quantity": 2,
      "addedAt": "2026-01-15T10:30:00Z",
      "currentPrice": 29.99,
      "currency": "USD",
      "inStock": true,
      "stockCount": 147
    }
  ],
  "subtotal": 59.98,
  "itemCount": 2,
  "updatedAt": "2026-01-15T10:30:00Z",
  "expiresAt": "2026-04-15T10:30:00Z"
}
```

#### POST /api/v1/cart/items
**Request:**
```json
{
  "sku": "SKU-789",
  "quantity": 2,
  "opId": "op_xyz789"             // client-generated idempotency key
}
```
**Response (200 OK):** Same as GET /cart

#### PATCH /api/v1/cart/items/{sku}
**Request:**
```json
{
  "quantity": 3,
  "opId": "op_xyz790"
}
```

#### DELETE /api/v1/cart/items/{sku}?opId=op_xyz791

#### POST /api/v1/cart/merge
**Request:**
```json
{
  "guestCartId": "cart_guest_abc",
  "opId": "op_merge_001"
}
```
**Response (200 OK):** Merged cart with combined items

#### POST /api/v1/cart/checkout
**Request:**
```json
{
  "cartVersion": "v3-a1b2c3d4",
  "opId": "op_checkout_001"
}
```
**Response (200 OK):**
```json
{
  "orderId": "ord_123456",
  "status": "PRICE_CHANGED",      // or CONFIRMED, OUT_OF_STOCK
  "items": [
    { "sku": "SKU-789", "quantity": 2, "confirmedPrice": 31.99, "priceChanged": true }
  ],
  "total": 63.98
}
```
**Response (409 Conflict):** Cart version stale — client must re-fetch

### Authentication / Authorization
- **Guest carts**: Identified by `cart_id` in cookie (`cart_session=cart_guest_abc`) or `Authorization: Bearer <guest_token>`
- **Authenticated carts**: JWT in `Authorization` header; cart tied to `user_id` claim
- **Cart ownership**: Users can only access their own cart (enforced at API Gateway / service layer)

### Idempotency
- Every mutating request requires `opId` (client-generated UUID)
- Server stores `opId` → result mapping with 24-hour TTL (per grokking-system-design idempotency pattern)
- Duplicate `opId` returns stored result without re-execution
- Atomic check-and-set via Redis `SETNX` or DynamoDB conditional write

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| 400 | Invalid SKU, quantity ≤ 0, malformed opId | No |
| 401 | Invalid/expired auth token | No (re-auth) |
| 404 | Cart not found (expired) | No (create new) |
| 409 | Version conflict (stale cartVersion) | Yes (re-fetch cart) |
| 429 | Rate limited | Yes (exponential backoff) |
| 503 | Downstream price/inventory unavailable | Yes (cached fallback) |

### Pagination / Filtering
- Not applicable for cart (single document per user)
- Checkout uses separate pagination for order history

---

## 5. Data Model & Database Design

### Core Entities

#### Cart (Primary Entity)
| Field | Type | Description |
|-------|------|-------------|
| `cart_id` | String (PK) | `cart_{user_id}` or `cart_guest_{uuid}` |
| `user_id` | String (nullable) | Null for guest carts |
| `version_vector` | Map<String, Integer> | Per-replica version counters for conflict detection |
| `items` | List<CartItem> | Embedded array (max 100) |
| `created_at` | Timestamp | Cart creation time |
| `updated_at` | Timestamp | Last modification (refreshes TTL) |
| `expires_at` | Timestamp | TTL: guest=30d, auth=90d |
| `merged_from` | String (nullable) | Guest cart_id if merged |

#### CartItem (Embedded)
| Field | Type | Description |
|-------|------|-------------|
| `sku` | String | Product SKU |
| `quantity` | Integer | 1–999 |
| `added_at` | Timestamp | When first added |
| `op_id` | String | Idempotency key for this mutation |
| `removed` | Boolean | Tombstone for merge (OR-Set semantics) |
| `remove_op_id` | String (nullable) | Idempotency key for removal |

#### Session (Guest Cart Mapping)
| Field | Type | Description |
|-------|------|-------------|
| `session_id` | String (PK) | Cookie value |
| `cart_id` | String | FK to Cart |
| `created_at` | Timestamp | — |
| `expires_at` | Timestamp | 30 days |

### Database Selection & Justification

| Data | Store | Rationale |
|------|-------|-----------|
| **Cart documents (hot)** | **Redis / ElastiCache** | Sub-ms latency, native TTL, atomic operations, pub/sub for invalidation; 600 GB fits in memory cluster |
| **Cart documents (durable)** | **DynamoDB** | Multi-AZ durability, on-demand scaling, TTL support, conditional writes for optimistic locking; backup for Redis |
| **User ↔ Cart mapping** | **PostgreSQL (RDS/Aurora)** | Relational integrity, ACID for user accounts, foreign keys, complex queries (admin, analytics) |
| **Price/Inventory cache** | **Redis (separate cluster)** | Short TTL (30s–60s), high read throughput, cache-aside pattern |
| **Idempotency keys** | **Redis** | 24-hour TTL, atomic SETNX, high throughput |
| **Audit log / events** | **Kafka / EventBridge** | Cart mutations → events for analytics, recommendations, abandoned cart emails |

### Schema Design

#### Redis (Primary Cart Store)
```
Key: cart:{cart_id}
Value: JSON {
  "user_id": "user_456",
  "version": {"replica-a": 3, "replica-b": 2, "replica-c": 1},
  "items": [
    {"sku": "SKU-789", "qty": 2, "added_at": "2026-01-15T10:30:00Z", "op_id": "op_xyz", "removed": false}
  ],
  "updated_at": "2026-01-15T10:30:00Z"
}
TTL: 2,592,000s (30d guest) / 7,776,000s (90d auth)
```

#### DynamoDB (Durable Cart Store)
| Attribute | Type | Key |
|-----------|------|-----|
| `cart_id` | String | PK |
| `user_id` | String | GSI (for user→cart lookup) |
| `version_vector` | Map | — |
| `items` | List<M> | — |
| `updated_at` | Number (epoch ms) | — |
| `expires_at` | Number (epoch ms) | TTL attribute |
| `merged_from` | String | — |

#### PostgreSQL (User & Mapping)
```sql
CREATE TABLE users (
  user_id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE carts (
  cart_id VARCHAR(64) PRIMARY KEY,
  user_id UUID REFERENCES users(user_id),
  status VARCHAR(20) DEFAULT 'ACTIVE',  -- ACTIVE, MERGED, EXPIRED
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  expires_at TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_carts_user_id ON carts(user_id);
CREATE INDEX idx_carts_expires_at ON carts(expires_at);
```

### Indexing Strategy
| Store | Index | Purpose |
|-------|-------|---------|
| DynamoDB | PK: `cart_id` | Primary access pattern |
| DynamoDB | GSI: `user_id` → `cart_id` | Find user's cart |
| PostgreSQL | `user_id` | User→cart lookup |
| PostgreSQL | `expires_at` | TTL cleanup job |
| Redis | Native key lookup | O(1) cart fetch |

### Partitioning / Sharding
- **Redis Cluster**: 16,384 hash slots; `cart_id` as key → automatic distribution
- **DynamoDB**: Partition key `cart_id` → automatic partitioning by hash
- **PostgreSQL**: Single primary (cart metadata small); read replicas for analytics

### Data Lifecycle
| Event | Action |
|-------|--------|
| Cart write (add/update/remove) | Update `updated_at`, refresh TTL in Redis & DynamoDB |
| Guest cart expires (30d no writes) | Async job marks `EXPIRED`, deletes from Redis/DynamoDB |
| Auth cart expires (90d no writes) | Same; but user may have order history |
| Guest → Auth merge | Write merged cart to auth `cart_id`; mark guest cart `MERGED`; delete guest cart after 24h |
| Checkout initiated | Cart version frozen; cart marked `CHECKED_OUT` (read-only) |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Layer"]
        Web[Web Browser]
        Mobile[Mobile App]
    end

    subgraph Edge["Edge / Gateway"]
        DNS[DNS / Route 53]
        CDN[CDN / CloudFront]
        LB[Load Balancer]
        GW[API Gateway]
    end

    subgraph Services["Service Layer"]
        CartSvc[Cart Service]
        PriceSvc[Price Service]
        InvSvc[Inventory Service]
        CheckoutSvc[Checkout Service]
        AuthSvc[Auth Service]
    end

    subgraph Data["Data Layer"]
        Redis[(Redis Cluster<br/>Primary Cart Store)]
        Dynamo[(DynamoDB<br/>Durable Cart Store)]
        PG[(PostgreSQL<br/>User & Mapping)]
        PriceCache[(Redis<br/>Price/Stock Cache)]
        IdemCache[(Redis<br/>Idempotency Keys)]
    end

    subgraph Async["Async / Events"]
        Kafka[Event Bus<br/>Kafka / EventBridge]
        Analytics[Analytics /<br/>Abandoned Cart]
        Email[Email Service]
    end

    Web --> DNS
    Mobile --> DNS
    DNS --> CDN
    CDN --> LB
    LB --> GW
    GW --> CartSvc
    GW --> AuthSvc
    GW --> CheckoutSvc

    CartSvc --> Redis
    CartSvc --> Dynamo
    CartSvc --> PG
    CartSvc --> PriceSvc
    CartSvc --> InvSvc
    CartSvc --> IdemCache
    CartSvc --> Kafka

    PriceSvc --> PriceCache
    InvSvc --> PriceCache

    CheckoutSvc --> CartSvc
    CheckoutSvc --> PG
    CheckoutSvc --> Kafka

    Kafka --> Analytics
    Kafka --> Email

    style Redis fill:#f9f,stroke:#333
    style Dynamo fill:#ff9,stroke:#333
    style PG fill:#9f9,stroke:#333
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Layer"]
        Web[Web Browser]
        Mobile[Mobile App]
    end

    subgraph Edge["AWS Edge Services"]
        Route53[Route 53<br/>DNS + Health Checks]
        CloudFront[CloudFront CDN<br/>Static Assets + WAF]
        ALB[Application Load Balancer<br/>TLS Termination]
        APIGW[API Gateway<br/>REST + WebSocket<br/>Auth + Rate Limit + Throttle]
    end

    subgraph Compute["Compute Layer"]
        LambdaCart[Lambda: Cart Service<br/>Node.js / Go<br/>Provisioned Concurrency]
        LambdaPrice[Lambda: Price Service]
        LambdaInv[Lambda: Inventory Service]
        LambdaCheckout[Lambda: Checkout Service]
        LambdaAuth[Lambda: Authorizer]
    end

    subgraph Data["Data Layer"]
        ElastiCache[ElastiCache Redis<br/>Cluster Mode Enabled<br/>Multi-AZ + Auto-Failover]
        DynamoDB[DynamoDB<br/>On-Demand + PITR<br/>Global Tables Optional]
        Aurora[Aurora PostgreSQL<br/>Serverless v2<br/>Multi-AZ]
        PriceCache[ElastiCache Redis<br/>Price/Stock Cache<br/>TTL 30-60s]
        IdemCache[ElastiCache Redis<br/>Idempotency Keys<br/>TTL 24h]
    end

    subgraph Async["Event-Driven Layer"]
        EventBridge[EventBridge<br/>Cart Events Bus]
        SQS[SQS Queues<br/>Dead Letter + Retry]
        StepFn[Step Functions<br/>Checkout Saga]
        LambdaAnalytics[Lambda: Analytics Processor]
        LambdaEmail[Lambda: Email Sender]
        SNS[SNS<br/>Notifications]
    end

    subgraph Observability["Observability"]
        CW[CloudWatch<br/>Metrics + Logs]
        XRay[X-Ray<br/>Distributed Tracing]
        SLO[CloudWatch SLOs<br/>Latency + Availability]
    end

    subgraph Security["Security"]
        Cognito[Cognito<br/>User Pools + Identity]
        Secrets[Secrets Manager<br/>DB Credentials + API Keys]
        KMS[KMS<br/>Encryption Keys]
        WAF[WAF<br/>Rate Rules + Bot Control]
    end

    Web --> Route53
    Mobile --> Route53
    Route53 --> CloudFront
    CloudFront --> ALB
    ALB --> APIGW

    APIGW --> LambdaAuth
    APIGW --> LambdaCart
    APIGW --> LambdaCheckout

    LambdaCart --> ElastiCache
    LambdaCart --> DynamoDB
    LambdaCart --> Aurora
    LambdaCart --> PriceCache
    LambdaCart --> IdemCache
    LambdaCart --> EventBridge

    LambdaPrice --> PriceCache
    LambdaInv --> PriceCache

    LambdaCheckout --> LambdaCart
    LambdaCheckout --> Aurora
    LambdaCheckout --> StepFn
    LambdaCheckout --> EventBridge

    EventBridge --> SQS
    SQS --> LambdaAnalytics
    SQS --> LambdaEmail
    EventBridge --> SNS

    LambdaCart --> CW
    LambdaCart --> XRay
    LambdaCheckout --> CW
    LambdaCheckout --> XRay

    Cognito -.-> APIGW
    Secrets -.-> LambdaCart
    Secrets -.-> LambdaCheckout
    KMS -.-> ElastiCache
    KMS -.-> DynamoDB
    KMS -.-> Aurora
    WAF -.-> APIGW

    style ElastiCache fill:#f9f,stroke:#333,stroke-width:2px
    style DynamoDB fill:#ff9,stroke:#333,stroke-width:2px
    style Aurora fill:#9f9,stroke:#333,stroke-width:2px
    style EventBridge fill:#9ff,stroke:#333,stroke-width:2px
    style StepFn fill:#f99,stroke:#333,stroke-width:2px
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | TLS termination, auth validation, rate limiting, request routing, request/response transformation | API Gateway (REST) |
| **Cart Service (Lambda)** | Cart CRUD, version vectors, merge logic, TTL refresh, idempotency, price/stock enrichment | Lambda (Go/Node.js), Provisioned Concurrency |
| **Price Service** | Current price lookup, caching, currency conversion | Lambda + ElastiCache |
| **Inventory Service** | Stock availability, reservation (at checkout) | Lambda + ElastiCache |
| **Checkout Service** | Cart validation, re-pricing, inventory reservation, order creation, payment initiation | Lambda + Step Functions (Saga) |
| **Auth Service** | JWT validation, guest token issuance, user lookup | Lambda Authorizer + Cognito |
| **ElastiCache Redis** | Primary cart store (sub-ms), price/stock cache, idempotency keys, pub/sub for invalidation | Cluster mode, Multi-AZ |
| **DynamoDB** | Durable cart backup, TTL-based expiry, conditional writes for version checks | On-demand, PITR |
| **Aurora PostgreSQL** | User accounts, cart metadata, order references, audit trail | Serverless v2, Multi-AZ |
| **EventBridge** | Cart mutation events, checkout events, decoupled async processing | Schema registry, rules |
| **Step Functions** | Checkout orchestration (price → inventory → payment → order) | Saga pattern |
| **CloudWatch + X-Ray** | Metrics, logs, traces, alerts, SLO dashboards | Native AWS |

### Communication Patterns
| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Client → API Gateway | Synchronous | HTTPS/REST |
| API Gateway → Lambda | Synchronous | Invoke (request-response) |
| Cart Service → Redis/DynamoDB | Synchronous | Redis protocol / DynamoDB SDK |
| Cart Service → Price/Inventory | Synchronous | Lambda Invoke / HTTP |
| Cart Service → EventBridge | Asynchronous (fire-and-forget) | PutEvents |
| Checkout → Step Functions | Asynchronous (orchestrated) | StartExecution |
| EventBridge → SQS → Lambda | Asynchronous (event-driven) | Poll / Invoke |

### Request / Data Flow: Add Item to Cart
```mermaid
sequenceDiagram
    participant Client
    participant APIGW as API Gateway
    participant Cart as Cart Service (Lambda)
    participant Redis as ElastiCache
    participant Dynamo as DynamoDB
    participant Price as Price Service
    participant Inv as Inventory Service
    participant EventBridge

    Client->>APIGW: POST /cart/items {sku, qty, opId}
    APIGW->>Cart: Invoke (auth validated)
    Cart->>Redis: GET cart:{cart_id}
    alt Cache Hit
        Redis-->>Cart: Cart document
    else Cache Miss
        Cart->>Dynamo: GetItem(cart_id)
        Dynamo-->>Cart: Cart document
        Cart->>Redis: SET cart:{cart_id} (TTL refresh)
    end
    Cart->>Redis: SETNX idempotency:{opId} (TTL 24h)
    alt Duplicate opId
        Redis-->>Cart: Exists → return stored result
    else New opId
        Cart->>Cart: Merge item (increment qty or add)
        Cart->>Cart: Increment version vector
        Cart->>Redis: SET cart:{cart_id} (new version, TTL refresh)
        Cart->>Dynamo: UpdateItem (conditional on version)
        Cart->>Price: GetPrice(sku)
        Cart->>Inv: GetStock(sku)
        Cart->>EventBridge: PutEvent(CartItemAdded)
        Cart-->>APIGW: Updated cart + price + stock
    end
    APIGW-->>Client: 200 OK + Cart
```

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Add/Update/Remove Item
1. **Client sends request** with `opId` (UUID v4)
2. **API Gateway** validates JWT / guest token, rate limits
3. **Cart Service** fetches cart from Redis (primary) or DynamoDB (fallback)
4. **Idempotency check**: `SETNX idempotency:{opId}` — if exists, return stored response
5. **Apply mutation**:
   - Add: append item or increment quantity
   - Update: set quantity (0 = remove with tombstone)
   - Remove: mark `removed=true`, store `remove_op_id`
6. **Version vector increment**: `version[replica_id]++`
7. **Write-back**: Redis SET (async replication), DynamoDB conditional UpdateItem
8. **Enrichment**: Parallel calls to Price + Inventory services (cached)
9. **Event emission**: `CartItemAdded` / `CartItemUpdated` / `CartItemRemoved` to EventBridge
10. **Response**: Updated cart with prices, stock, new version

### Concurrency Handling: Optimistic Locking with Version Vectors
- **Why not pessimistic locking?** Cart writes must always succeed (NFR1); locking would block during replica failure
- **Version vector** (per Dynamo paper / grokking-system-design): each replica maintains a counter
  ```
  { "replica-us-east-1": 5, "replica-us-west-2": 3, "replica-eu-west-1": 4 }
  ```
- **Conflict detection**: On write, compare client's `cartVersion` with server's vector
  - If client version **dominates** (all counters ≥ server): proceed
  - If **concurrent** (some >, some <): merge required
  - If **stale** (all ≤ server): reject 409, client re-fetches
- **Merge function** (OR-Set semantics):
  ```python
  def merge(cart_a, cart_b):
      # Union by SKU
      items = {}
      for item in cart_a.items + cart_b.items:
          key = item.sku
          if key not in items:
              items[key] = item
          else:
              # Keep max quantity for adds
              if not item.removed:
                  items[key].quantity = max(items[key].quantity, item.quantity)
              # Tombstone wins if remove_op_id not seen by other
              if item.removed and item.remove_op_id not in items[key].seen_removes:
                  items[key].removed = True
      return Cart(items=items.values(), version=merge_vectors(cart_a.version, cart_b.version))
  ```

### Consistency Model
| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| Cart read (GET) | **Eventual** (read from local Redis replica) | Sub-ms latency; stale price/stock acceptable (re-checked at checkout) |
| Cart write (add/update/remove) | **Eventual** (write to 2 of 3 replicas, async 3rd) | Availability > consistency; "add to cart" never fails |
| Cart merge (login) | **Eventual** (merge locally, write new version) | Guest + auth carts may be on different replicas |
| Checkout handoff | **Strong** (read from DynamoDB quorum, conditional write) | Price/stock must be accurate; order creation is irreversible |
| Price/Inventory read | **Eventual** (cached, 30-60s TTL) | Staleness budget: 60s acceptable for display |

### Caching Strategy
| Cache | Key | TTL | Invalidation | Strategy |
|-------|-----|-----|--------------|----------|
| **Cart (Redis)** | `cart:{cart_id}` | 30d/90d (refresh on write) | Write-through on mutation | Cache-aside (primary store) |
| **Price** | `price:{sku}` | 60s | TTL expiry + EventBridge `PriceChanged` | Cache-aside |
| **Stock** | `stock:{sku}` | 30s | TTL expiry + EventBridge `StockChanged` | Cache-aside |
| **Idempotency** | `idem:{opId}` | 24h | Auto-expiry | SETNX on write |

**Cache Stampede Mitigation** (per grokking-system-design caching.md):
- **Staggered TTL**: Add random jitter ±10s to price/stock TTLs
- **Request coalescing**: Redis `GETSET` pattern or Lua script for single-flight
- **Background refresh**: Lambda scheduled job pre-warms hot SKUs

### Asynchronous Processing
| Event | Producer | Consumer | Purpose |
|-------|----------|----------|---------|
| `CartItemAdded` | Cart Service | Analytics Lambda | Real-time funnel, abandoned cart detection |
| `CartItemRemoved` | Cart Service | Analytics Lambda | Drop-off analysis |
| `CartMerged` | Cart Service | Email Lambda | "Your cart is ready" notification |
| `CheckoutInitiated` | Checkout Service | Step Functions | Saga: reserve inventory → charge → create order |
| `OrderCreated` | Step Functions | Email/SNS | Confirmation email, inventory decrement |

**SQS Configuration**:
- Standard queue (ordering not critical for analytics)
- Visibility timeout: 60s
- Max receives: 3 → DLQ
- DLQ retention: 14 days

### Failure Scenarios & Recovery

| Failure | Detection | Mitigation | Recovery |
|---------|-----------|------------|----------|
| **Redis node failure** | ElastiCache health check + CloudWatch alarm | Multi-AZ replica promoted automatically; client retries | Auto-failover < 30s; cart reads from new primary |
| **DynamoDB throttling** | ThrottledRequests metric | On-demand capacity + exponential backoff in SDK | Auto-scales; retry with jitter |
| **Price/Inventory service down** | Lambda error rate + X-Ray trace | Return cached values (stale-ok); circuit breaker after 5 errors | Cache serves stale data; alert on cache miss rate spike |
| **Network partition (AZ)** | Health checks fail | Cart writes go to available replicas; version vectors track divergence | Merge on read; no write rejection |
| **Lambda cold start** | Init duration metric | Provisioned concurrency (100 baseline) + SnapStart (Java) | p99 < 100ms init |
| **EventBridge delivery failure** | Dead letter queue metrics | SQS DLQ + retry Lambda with exponential backoff | Manual replay from DLQ after fix |
| **Checkout saga failure** | Step Functions execution status | Compensating transactions: release inventory, refund payment | Step Functions retry + human-in-loop for payment failures |

### Bottleneck Analysis
| Bottleneck | Cause | Solution |
|------------|-------|----------|
| **Price/Inventory latency** | Downstream service calls on every cart read | Cache-aside with 30-60s TTL; batch SKU lookups |
| **Hot SKU during sale** | Millions of carts read same SKU price/stock | Staggered TTL + background pre-warm; read-through cache |
| **Cart merge on login** | Guest + auth cart both large | Merge in Lambda (stateless); write single merged cart |
| **DynamoDB conditional write contention** | Rare (1 write/cart/sec) but possible on hot cart | Exponential backoff + retry; version vector reduces false conflicts |
| **EventBridge → SQS lag** | Burst traffic | Batch events (PutEvents accepts 10); SQS batch size 10 |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
| Layer | Scaling Mechanism |
|-------|-------------------|
| **API Gateway** | Managed; handles 10K+ RPS per account; request/response transformation at edge |
| **Lambda (Cart/Price/Inv/Checkout)** | Automatic scaling (1K concurrent default, request limit increase); Provisioned Concurrency for baseline |
| **ElastiCache Redis** | Cluster mode: add shards (max 500); read replicas per shard (max 5); online resharding |
| **DynamoDB** | On-demand: automatic partitioning; no capacity planning |
| **Aurora PostgreSQL** | Serverless v2: auto-scales 0.5–128 ACUs; read replicas (max 15) |
| **EventBridge** | Managed; 400K events/sec default; quota increase available |

### Load Balancing
- **ALB**: Distributes across Lambda invocations (via API Gateway integration)
- **API Gateway**: Regional endpoint; custom domain with CloudFront for edge caching
- **ElastiCache**: Client-side routing via Redis Cluster client (smart routing to shard)

### Fault Tolerance
| Component | Redundancy | Failover |
|-----------|------------|----------|
| **ElastiCache** | Multi-AZ (primary + 1 replica per shard) | Automatic (DNS switch < 30s) |
| **DynamoDB** | 3 AZs synchronous replication | Automatic (no DNS change) |
| **Aurora** | Multi-AZ (writer + 2 readers) | Automatic promotion < 30s |
| **Lambda** | Multi-AZ by default | Automatic (stateless) |
| **EventBridge** | Multi-AZ | Automatic |

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 5 min | Multi-AZ active-active; automated failover |
| **RPO (Recovery Point Objective)** | < 1 sec | DynamoDB PITR (continuous backup); ElastiCache AOF + replica |
| **Backup** | Daily + PITR | DynamoDB PITR (35 days); Aurora automated snapshots; ElastiCache daily snapshots |
| **Multi-Region** | Optional (active-passive) | DynamoDB Global Tables; EventBridge cross-region; Route 53 failover |

### Performance Optimization
| Optimization | Impact |
|--------------|--------|
| **Provisioned Concurrency** | Eliminates cold starts for Cart/Checkout (p99 < 50ms) |
| **Lambda SnapStart (Java)** | Reduces init from ~2s to ~200ms |
| **ElastiCache read replicas** | Offloads GET traffic from primary |
| **DynamoDB conditional writes** | Avoids read-before-write for version check |
| **Batch price/stock lookup** | Single Lambda call for multiple SKUs (reduce fan-out) |
| **Connection pooling (RDS Proxy)** | Reuses DB connections across Lambda invocations |
| **Compression (gzip/br)** | Reduces cart response payload ~70% |

---

## 9. Security & Data Protection

### Authentication
- **Authenticated users**: Cognito User Pools → JWT (RS256) → API Gateway Lambda Authorizer validates signature, expiry, claims
- **Guest users**: Cryptographically random `cart_session` token (256-bit) in HttpOnly Secure cookie; mapped to cart in Redis
- **Token refresh**: Silent refresh via refresh token (Cognito) or cookie rotation

### Authorization
| Resource | Policy |
|----------|--------|
| `GET /cart` | Owner only (user_id match or guest token match) |
| `POST /cart/items` | Owner only |
| `POST /cart/merge` | Authenticated user + valid guest cart ownership |
| `POST /cart/checkout` | Owner only + cart version match |

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In transit** | TLS 1.2+ everywhere (ALB, API Gateway, ElastiCache in-transit, DynamoDB, Aurora) |
| **At rest (Redis)** | ElastiCache encryption at rest (KMS-managed keys) |
| **At rest (DynamoDB)** | AWS-owned key (default) or KMS CMK |
| **At rest (Aurora)** | KMS CMK per cluster |
| **Secrets** | Secrets Manager (DB passwords, API keys) with automatic rotation |

### PII / Sensitive Data
- **Cart contains**: SKU, quantity — no PII
- **User mapping**: `user_id` (UUID) only — email/name in separate `users` table
- **No payment data** in cart — handled by checkout/payment service
- **Data minimization**: Cart TTL ensures auto-expiry; GDPR delete → purge cart + mapping

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **Bot cart stuffing** | WAF rate rules (100 req/min/IP); CAPTCHA on suspicious patterns |
| **Inventory hoarding** | Max 100 items/cart; max 10 qty/SKU; checkout reserves stock (not cart) |
| **API abuse** | API Gateway usage plans (10K req/day free tier); API keys for partners |
| **Idempotency key exhaustion** | 24h TTL; max 10K keys/user/day (tracked in Redis) |

### Audit Logging
| Event | Logged Fields |
|-------|---------------|
| Cart mutation | `cart_id`, `user_id`, `op_id`, `action`, `sku`, `qty`, `version_before`, `version_after`, `timestamp`, `source_ip` |
| Cart merge | `auth_cart_id`, `guest_cart_id`, `merged_by`, `timestamp` |
| Checkout | `cart_id`, `cart_version`, `order_id`, `status`, `timestamp` |
| **Storage** | CloudWatch Logs (structured JSON) → S3 (Athena) → 1 year retention |

---

## 10. Observability & Operations

### Metrics (CloudWatch + Custom)
| Category | Metrics | Alert Threshold |
|----------|---------|-----------------|
| **Latency** | `CartGetLatency.p99`, `CartWriteLatency.p99`, `CheckoutLatency.p99` | p99 > 100ms (read), > 50ms (write) |
| **Availability** | `5xxRate`, `ThrottleRate`, `ErrorRate` | 5xx > 0.1%; Throttle > 1% |
| **Throughput** | `CartReadRPS`, `CartWriteRPS`, `CheckoutRPS` | Drop > 50% from baseline |
| **Cache** | `RedisHitRate`, `RedisMemoryUtilization`, `PriceCacheHitRate` | Hit rate < 95%; Memory > 80% |
| **Data** | `DynamoDBThrottles`, `AuroraCPUUtilization`, `LambdaConcurrentExecutions` | Throttles > 0; CPU > 70% |
| **Business** | `CartsCreated`, `CartsMerged`, `CheckoutsInitiated`, `AbandonedCartRate` | Abandoned > 80% (investigate) |

### Logging
- **Format**: Structured JSON (ECS format)
- **Correlation ID**: `x-request-id` propagated via headers (API Gateway → Lambda → downstream)
- **Log Levels**: ERROR (failures), WARN (retries, fallbacks), INFO (key lifecycle), DEBUG (verbose)
- **Sampling**: 100% for ERROR/WARN; 10% for INFO/DEBUG (adjustable via env var)

### Distributed Tracing (X-Ray)
- **Trace propagation**: `X-Amzn-Trace-Id` header through all services
- **Segments**: API Gateway → Lambda (Cart) → Redis/DynamoDB/Price/Inv → EventBridge
- **Annotations**: `cart_id`, `user_id`, `op_id`, `sku`, `version`
- **Sampling**: 5% default; 100% for errors and checkout traces

### Alerting (CloudWatch Alarms + SNS)
| Alarm | Condition | Action |
|-------|-----------|--------|
| `CartWriteLatencyHigh` | p99 > 50ms for 5 min | Page on-call (P1) |
| `RedisMemoryHigh` | > 80% for 10 min | Page on-call (P2) |
| `DynamoDBThrottles` | > 0 for 1 min | Auto-scale + Page (P2) |
| `CheckoutFailureRate` | > 1% for 5 min | Page on-call (P1) |
| `AbandonedCartSpike` | > 2σ from baseline | Notify product (P3) |

### Operational Recovery
| Incident | Runbook |
|----------|---------|
| **Redis primary down** | 1. Verify ElastiCache failover complete 2. Check Lambda error rate 3. If elevated, increase Provisioned Concurrency 4. Monitor hit rate recovery |
| **DynamoDB throttling** | 1. Check on-demand capacity 2. Verify no hot partition (cart_id distribution) 3. Request limit increase if sustained |
| **Price service degraded** | 1. Increase cache TTL to 300s 2. Enable stale-while-revalidate 3. Alert Price team |
| **Checkout saga stuck** | 1. Check Step Functions console 2. If payment failed → manual refund 3. If inventory failed → release hold 4. Re-drive from failed state |
| **Cart merge loop** | 1. Check `merged_from` chain 2. Delete duplicate guest carts 3. Fix merge idempotency |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale | Alternatives Considered |
|----------|--------|-----------|-------------------------|
| **Cart primary store** | Redis (ElastiCache) | Sub-ms latency, native TTL, atomic ops, pub/sub; 600 GB fits in memory | DynamoDB only (higher latency, no native TTL refresh), Cassandra (operational complexity) |
| **Durable backup** | DynamoDB | Multi-AZ, PITR, conditional writes, on-demand scaling, TTL attribute | PostgreSQL (connection pooling overhead, no native TTL), Cassandra (overkill) |
| **Consistency model** | Eventual for cart, Strong for checkout | "Add to cart" must never fail (availability); checkout re-verifies price/stock | Strong everywhere (writes fail during leader election — loses sales) |
| **Conflict resolution** | Version vectors + OR-Set merge | Handles concurrent adds/removes across replicas; tombstones prevent resurrection | Last-write-wins (loses adds), CRDT library (operational overhead) |
| **Guest cart merge** | Union by SKU, max quantity, tombstone wins | Simple, deterministic, preserves user intent | Server-side interactive merge (complex UX), discard guest (loses items) |
| **Price/stock in cart** | Not stored; fetched at read + checkout | Prices change; stock changes; cart is intent not commitment | Store price at add time (stale, misleading), store stock at add (hoarding) |
| **Idempotency** | Client-generated opId + Redis SETNX (24h TTL) | Simple, proven (Stripe pattern), works across retries | Server-generated (requires round-trip), DB unique constraint only (no replay) |
| **Async events** | EventBridge → SQS → Lambda | Managed, schema registry, replay, DLQ, filtering | Kafka (self-managed), SNS (no ordering/DLQ), Kinesis (overkill) |
| **Checkout orchestration** | Step Functions (Saga) | Visual workflow, built-in retry/catch, human-in-loop, state machine | Choreography (hard to debug), custom orchestrator (reinventing) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Single PostgreSQL table for carts** | Connection pooling overhead for 58K QPS; no native TTL; write latency higher |
| **Cassandra for carts** | Operational burden; overkill for key-value; Redis + DynamoDB simpler |
| **Strong consistency (Raft/Paxos) for cart** | Leader election pauses writes; "add to cart" fails during failover — unacceptable for revenue |
| **Last-write-wins merge** | Silent data loss: concurrent add on device A, remove on device B → item disappears |
| **Store price in cart** | Stale prices cause trust issues; checkout must re-price anyway |
| **Reserve inventory on add** | Locks stock in abandoned carts (70%+ abandonment); kills conversion |
| **WebSocket for real-time cart sync** | Overkill; cart updates are user-initiated, not collaborative; polling/refresh sufficient |
| **Single Redis instance** | No HA; single point of failure; Cluster mode required for 600 GB |

### Bottlenecks & Limitations
1. **Price/Inventory cache stampede** during flash sales — mitigated by staggered TTL + pre-warm
2. **Cart merge on login** can be slow for carts with 100+ items — optimize with batch merge Lambda
3. **DynamoDB conditional write failures** under extreme contention — exponential backoff + retry
4. **EventBridge → SQS lag** during sustained 10x peak — batch PutEvents, increase SQS consumers
5. **Guest cart explosion** (bots creating carts) — WAF + rate limiting + short TTL (30d)

### Future Improvements
| Improvement | Effort | Impact |
|-------------|--------|--------|
| **Multi-region active-active** | High | < 100ms latency globally; RPO=0 |
| **Cart sharing / collaborative** | Medium | New UX; requires CRDT + presence |
| **ML-based abandoned cart recovery** | Medium | Personalized timing/content; +5-10% recovery |
| **Edge cart (CloudFront Functions)** | Low | Sub-ms reads at edge for anonymous carts |
| **Cart analytics pipeline (Kinesis → Redshift)** | Medium | Real-time funnel, cohort analysis |

---

## Interview Summary

### Core Architectural Decisions (3–5 Most Important)
1. **Eventual consistency for cart writes** — "Add to cart" always succeeds (availability > consistency); checkout re-verifies price/stock with strong consistency
2. **Redis + DynamoDB dual-write** — Redis for sub-ms reads/writes with TTL; DynamoDB for durability, PITR, conditional writes
3. **Version vectors + OR-Set merge** — Handles concurrent edits across replicas/devices; tombstones prevent item resurrection
4. **Guest cart merge on login** — Union by SKU, max quantity, tombstone wins; idempotent via opId
5. **Price/stock not stored in cart** — Fetched at read time (cached 30-60s); checkout re-prices and reserves inventory

### Biggest Technical Challenges
1. **Merge correctness** — Ensuring concurrent add/remove across devices doesn't lose items or resurrect removed ones (solved by OR-Set with version vectors)
2. **Cache stampede on hot SKUs** — During flash sales, millions of carts read same price/stock (solved by staggered TTL + background pre-warm)
3. **Idempotency across retries** — Network timeouts hide success/failure; client opId + Redis SETNX + 24h TTL makes retries safe
4. **Checkout saga reliability** — Multi-step (price → inventory → payment → order) with compensations; Step Functions provides durability + visibility

### Key Trade-offs
| Sacrificed | Gained |
|------------|--------|
| **Strong consistency on cart** | 99.99% write availability; no "add to cart" failures during peaks |
| **Immediate price accuracy in cart** | Simpler cart model; checkout is source of truth |
| **Operational simplicity (single DB)** | Best-of-breed stores: Redis (speed), DynamoDB (durability), Aurora (relations) |
| **Synchronous checkout** | Reliable, auditable, compensatable order creation via Step Functions |

### Potential Follow-up Questions
1. **How would you handle a flash sale with 100x traffic?** — Pre-warm caches, increase Provisioned Concurrency, read replicas, batch price lookups, queue-based checkout
2. **What if the user adds item on phone, removes on laptop, then merges?** — Version vectors detect concurrency; OR-Set merge keeps add (max qty) and respects remove (tombstone)
3. **How do you prevent inventory hoarding?** — No reservation at cart; reservation only at checkout with short TTL (5-10 min); max qty/SKU limits
4. **How would you implement "save for later" / wishlist?** — Separate entity in PostgreSQL; not in cart; no TTL; sync across devices via user_id
5. **What if Redis and DynamoDB diverge?** — Read repair on GET: if Redis missing, fetch from DynamoDB and repopulate; version vector detects drift
6. **How do you handle cart migration during Redis resharding?** — ElastiCache online resharding; client uses cluster-aware client; no downtime
7. **What's the cost estimate?** — ElastiCache (3× r6g.4xlarge) ~$2.5K/mo; DynamoDB on-demand ~$500/mo; Aurora Serverless v2 ~$1K/mo; Lambda ~$200/mo; Total ~$4.2K/mo baseline

---

*Generated following Generic_format.md template with dual diagrams (Generic + AWS). All claims trace to grokking-system-design, system-design-explainer, awesome-system-design, and system-design-primer sources.*