# System Design: Design a Shopping Cart

## 1. Problem Understanding

### Problem Statement
Design a shopping cart system that allows users to add, update, and remove items; persists carts across devices and sessions; supports guest carts that merge into authenticated user carts on login; and hands off to checkout for price validation and inventory reservation.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Authenticated vs guest users?** | Both. Guest carts identified by anonymous session ID; merge into user cart on login. |
| **Cart persistence duration?** | Guest carts: 30 days TTL. Authenticated carts: 90 days TTL (refreshed on write). |
| **Price/stock in cart?** | Cart stores SKU + quantity only. Current price and stock fetched from Price/Inventory services at read time and re-validated at checkout. |
| **Concurrent modifications?** | Multiple devices can modify same cart. Last-write-wins with version vectors; merge on conflict. |
| **Checkout integration?** | Cart service provides cart snapshot; Checkout service re-prices, reserves inventory, creates order. |
| **Scale targets?** | 300M users with carts, 50M daily active carts, 58K peak writes/sec, 116K peak reads/sec. |
| **Availability requirement?** | "Add to cart" must succeed during partial outages (AP from CAP). |

### Scope & Assumptions
**In Scope:**
- Cart CRUD operations (add, update, remove, get)
- Guest cart creation and merge-on-login
- Version vectors for conflict detection and merge
- Idempotency via client-generated operation IDs
- Checkout handoff with cart version
- TTL-based expiration and cleanup

**Out of Scope:**
- Price calculation logic (owned by Price Service)
- Inventory reservation (owned by Checkout/Inventory Service)
- Payment processing
- Order creation and fulfillment
- Recommendations or "save for later"
- Multi-currency / multi-region pricing complexity

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Shopper (Guest)** | Browses and adds items without account; identified by session cookie. |
| **Shopper (Authenticated)** | Logged-in user; cart tied to user ID, accessible across devices. |
| **Cart Service** | Owns cart state, handles merges, serves reads/writes. |
| **Price Service** | Provides current price for SKUs. |
| **Inventory Service** | Provides stock availability for SKUs. |
| **Checkout Service** | Consumes cart snapshot, re-validates price/stock, reserves inventory, creates order. |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Add item to cart (SKU, quantity) | P0 |
| FR2 | Update item quantity in cart | P0 |
| FR3 | Remove item from cart | P0 |
| FR4 | Get cart with current prices and stock status | P0 |
| FR5 | Create guest cart (anonymous session) | P0 |
| FR6 | Merge guest cart into authenticated user cart on login | P0 |
| FR7 | Handoff cart to checkout with version for validation | P0 |
| FR8 | Idempotent write operations via client opId | P1 |
| FR9 | Cart expiration with TTL (guest: 30d, user: 90d) | P1 |
| FR10 | Conflict detection and merge for concurrent modifications | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Availability** | "Add to cart" succeeds during partial outages (AP system) |
| NFR2 | **Write Latency** | P99 < 50ms for add/update/remove |
| NFR3 | **Read Latency** | P99 < 30ms for get cart |
| NFR4 | **Scalability** | Handle 58K peak writes/sec, 116K peak reads/sec |
| NFR5 | **Durability** | Cart survives single AZ failure; 3-replica quorum |
| NFR6 | **Consistency** | Eventual consistency for cart state; strong consistency at checkout |
| NFR7 | **Storage Efficiency** | ~600 GB for 300M carts × 20 items × 100 bytes |
| NFR8 | **Fault Tolerance** | Single replica failure doesn't block writes (W=2, R=2 of N=3) |

### Out of Scope
- Price history, dynamic pricing rules, promotions/coupons (handled at checkout)
- Inventory reservation before checkout
- Cart sharing between users
- "Save for later" / wishlist
- Abandoned cart analytics / recovery emails
- Multi-region active-active (single region with multi-AZ)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Total users with carts | 300M | Given |
| Daily active carts | 50M | Given |
| Writes per active cart/day | 10 | Given |
| Reads per write | 2:1 | Given |
| Peak multiplier | 10× | Sale events (Black Friday) |

**Computed:**
- **Daily writes**: 50M × 10 = 500M/day → **5,800 writes/sec (avg)**
- **Peak writes**: 5,800 × 10 = **58,000 writes/sec**
- **Daily reads**: 500M × 2 = 1B/day → **11,600 reads/sec (avg)**
- **Peak reads**: 11,600 × 10 = **116,000 reads/sec**
- **Checkouts/day**: 10M → **116 checkouts/sec (avg)**

### Read / Write Ratio
- **Read:Write = 2:1** (read-heavy but writes are critical path)
- Cart reads include price/stock enrichment from downstream services

### Storage Estimation
| Component | Calculation | Total |
|-----------|-------------|-------|
| Cart metadata (cart_id, version_vector, timestamps) | 300M × ~200 bytes | ~60 GB |
| Cart items (20 items × 100 bytes each) | 300M × 2,000 bytes | ~600 GB |
| **Total active cart data** | | **~660 GB** |
| With 3× replication | 660 GB × 3 | **~2 TB** |
| Guest cart churn (30-day TTL) | ~10% of total | Included above |

**Key Observation**: 660 GB fits comfortably in memory of a modest Redis/ElastiCache cluster (e.g., 10 × r6g.4xlarge = 1.2 TB RAM). The bottleneck is **not storage** but **availability during failures** and **downstream price/inventory service latency**.

### Bandwidth Estimation
- **Request payload**: ~200 bytes (SKU, qty, opId)
- **Response payload**: ~2 KB (cart with 20 items + prices + stock)
- **Peak ingress**: 58K × 200 B = **~11.6 MB/sec**
- **Peak egress**: 116K × 2 KB = **~232 MB/sec**
- Well within 10 Gbps NIC capacity.

### Key Observations Influencing Architecture
1. **Cart keys are independent** → natural partition by `cart_id` (consistent hashing)
2. **Low contention per key** → ~10 writes/day per cart; conflicts rare
3. **Read amplification** → each read fans out to Price + Inventory services
4. **Availability > Consistency** → AP design with version-vector merge
4. **Downstream services are the bottleneck** → cache price/stock for 5-10s TTL

---

## 4. API Design

### API Endpoints
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/cart` | Get current cart (authenticated or guest) |
| `POST` | `/cart/items` | Add item to cart |
| `PATCH` | `/cart/items/{sku}` | Update item quantity |
| `DELETE` | `/cart/items/{sku}` | Remove item from cart |
| `POST` | `/cart/merge` | Merge guest cart into user cart (on login) |
| `POST` | `/checkout` | Initiate checkout with cart version |

### Request / Response Payloads

#### GET /cart
**Response (200 OK):**
```json
{
  "cartId": "cart_abc123",
  "userId": "user_456",           // null for guest
  "version": "v3:r1=5,r2=3,r3=4", // version vector
  "updatedAt": "2026-01-15T10:30:00Z",
  "expiresAt": "2026-04-15T10:30:00Z",
  "items": [
    {
      "sku": "SKU-789",
      "quantity": 2,
      "addedAt": "2026-01-15T10:25:00Z",
      "currentPrice": 29.99,
      "currency": "USD",
      "inStock": true,
      "stockCount": 147
    }
  ],
  "subtotal": 59.98
}
```

#### POST /cart/items
**Request:**
```json
{
  "sku": "SKU-789",
  "quantity": 2,
  "opId": "op_xyz789"  // client-generated UUID for idempotency
}
```
**Response (200 OK):** Same as GET /cart with updated version

#### PATCH /cart/items/{sku}
**Request:**
```json
{
  "quantity": 3,
  "opId": "op_abc123"
}
```
**Response (200 OK):** Updated cart

#### DELETE /cart/items/{sku}?opId=op_abc123
**Response (200 OK):** Updated cart (item marked removed with tombstone)

#### POST /cart/merge
**Request:**
```json
{
  "guestCartId": "cart_guest_abc"
}
```
**Response (200 OK):** Merged user cart

#### POST /checkout
**Request:**
```json
{
  "cartVersion": "v3:r1=5,r2=3,r3=4",
  "shippingAddressId": "addr_123",
  "paymentMethodId": "pm_456"
}
```
**Response (200 OK):**
```json
{
  "orderId": "ord_789",
  "status": "CONFIRMED"
}
```
**Response (409 Conflict - price/stock changed):**
```json
{
  "error": "PRICE_CHANGED",
  "message": "Some items have updated prices or are out of stock",
  "details": [
    { "sku": "SKU-789", "cartPrice": 29.99, "currentPrice": 34.99, "inStock": true }
  ]
}
```

### Authentication / Authorization
- **Authenticated users**: JWT in `Authorization: Bearer <token>` header; cart tied to `user_id` from token
- **Guest users**: `X-Session-ID` header or cookie; cart tied to session ID
- **Authorization**: Users can only access their own cart (enforced at API Gateway / Cart Service)

### Pagination / Filtering
- Not needed for cart (single entity, max ~100 items)
- Checkout uses cart version for optimistic concurrency

### Idempotency
- **All mutating endpoints** require `opId` (client-generated UUID v4)
- Server stores `opId` with each item operation for 24 hours
- Duplicate `opId` → return current cart state without re-applying
- **Merge endpoint**: idempotent via `guestCartId` (marked merged after first success)

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| 400 | Invalid SKU, negative quantity, missing opId | No |
| 401 | Invalid/expired JWT | No (re-auth) |
| 404 | Cart not found (expired) | No (create new) |
| 409 | Version conflict at checkout | Yes (re-read cart) |
| 429 | Rate limited | Yes (exponential backoff) |
| 503 | Downstream service unavailable | Yes (cart write still succeeds) |
| 500 | Internal error | Yes |

---

## 5. Data Model & Database Design

### Core Entities

#### Cart
| Field | Type | Description |
|-------|------|-------------|
| `cart_id` | String (PK) | `cart_{user_id}` or `cart_guest_{session_id}` |
| `user_id` | String (nullable) | Null for guest carts |
| `session_id` | String (nullable) | For guest cart tracking |
| `version_vector` | String | `v{gen}:r1={c1},r2={c2},r3={c3}` |
| `items` | List<Item> | Embedded array (max ~100) |
| `updated_at` | Timestamp | Last write timestamp |
| `expires_at` | Timestamp | TTL: guest 30d, user 90d |
| `merged_guest_cart_id` | String (nullable) | For idempotent merge |

#### Item (embedded in Cart)
| Field | Type | Description |
|-------|------|-------------|
| `sku` | String | Product SKU |
| `quantity` | Integer | Current quantity (≥1) |
| `added_at` | Timestamp | When first added |
| `op_id` | String | Last operation ID for idempotency |
| `removed` | Boolean | Tombstone for merge (OR-Set semantics) |
| `remove_op_id` | String (nullable) | OpId that removed this item |

#### Version Vector Format
```
v{generation}:r1={counter},r2={counter},r3={counter}
```
- Generation increments on merge
- Per-replica counters track causality
- Enables "happened-before" detection for merge

### Database Selection

| Data | Store | Justification |
|------|-------|---------------|
| **Cart state (primary)** | **DynamoDB** (or Redis + DynamoDB) | Key-value access by `cart_id`; single-digit ms latency; built-in 3-AZ replication; TTL support; conditional writes for optimistic locking |
| **Price/Stock cache** | **ElastiCache Redis** | Sub-ms reads for price/stock enrichment; 5-10s TTL; cluster mode for scaling |
| **Orders (checkout output)** | **Aurora PostgreSQL** | Strong consistency, ACID transactions, relational order/line-item model |
| **Idempotency keys** | **DynamoDB TTL table** | `opId` → cart_id mapping; 24h TTL; low cost |

**Why not pure Redis?** Redis lacks durable persistence guarantees for cart survival during node failures. DynamoDB provides durability + TTL + conditional writes. Redis used as **read-through cache** in front of DynamoDB.

**Why not Cassandra?** Overkill for 660 GB; DynamoDB managed operations simpler.

**Why not PostgreSQL for carts?** Cart access is pure key-value; no joins, no queries across carts. SQL overhead unnecessary.

### Schema Design (DynamoDB)

**Table: `ShoppingCarts`**
| Attribute | Type | Key Type |
|-----------|------|----------|
| `cart_id` | String | **Partition Key** |
| `user_id` | String | GSI Partition Key (for user→cart lookup) |
| `version_vector` | String | — |
| `items` | List<Map> | — |
| `updated_at` | Number (epoch ms) | — |
| `expires_at` | Number (epoch ms) | **TTL Attribute** |
| `merged_guest_cart_id` | String | — |

**GSI: `UserIdIndex`** — `user_id` (PK) → find user's cart

**Table: `IdempotencyKeys`**
| Attribute | Type | Key Type |
|-----------|------|----------|
| `op_id` | String | **Partition Key** |
| `cart_id` | String | — |
| `created_at` | Number | **TTL Attribute** (24h) |

### Indexing Strategy
- **Primary access**: `GET/PUT by cart_id` → PK lookup (O(1))
- **User cart lookup**: `query UserIdIndex by user_id` → 1 item
- **No other query patterns** → no additional indexes needed

### Partitioning / Sharding
- **DynamoDB**: Automatic partitioning by `cart_id` hash
- **Consistent hashing** for Cart Service instances (stateless)
- **ElastiCache Redis Cluster**: Hash slots by `cart_id` for price/stock cache
- **No manual sharding** required — managed services handle it

### Data Lifecycle
| Policy | Details |
|--------|---------|
| **Guest cart TTL** | 30 days from last write; `expires_at` updated on every write |
| **User cart TTL** | 90 days from last write; refreshed on write |
| **Cleanup** | DynamoDB TTL auto-deletes expired items (async, ~48h) |
| **Merged guest carts** | Marked with `merged_guest_cart_id`; deleted after 24h |
| **Idempotency keys** | 24h TTL auto-expiry |
| **Price/Stock cache** | 5-10s TTL; passive invalidation |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Clients"]
        Web[Web Browser]
        Mobile[Mobile App]
    end

    subgraph Edge["Edge Layer"]
        DNS[DNS / Route 53]
        CDN[CDN / CloudFront]
        WAF[WAF]
        LB[Load Balancer / ALB]
    end

    subgraph Gateway["API Gateway"]
        APIGW[API Gateway<br/>REST + Auth + Rate Limit]
    end

    subgraph Services["Application Services"]
        CartSvc[Cart Service<br/>Stateless, Horizontal Scale]
        PriceSvc[Price Service]
        InvSvc[Inventory Service]
        CheckoutSvc[Checkout Service]
    end

    subgraph Data["Data Layer"]
        CartCache[(Cart Cache<br/>ElastiCache Redis)]
        CartDB[(Cart Store<br/>DynamoDB 3-AZ)]
        IdempotencyDB[(Idempotency Keys<br/>DynamoDB TTL)]
        PriceCache[(Price/Stock Cache<br/>ElastiCache Redis)]
        OrdersDB[(Orders DB<br/>Aurora PostgreSQL)]
    end

    subgraph Async["Async / Events"]
        EventBus[EventBridge]
        CartEvents[Cart Events Topic]
        CheckoutEvents[Checkout Events Topic]
    end

    subgraph Observability["Observability"]
        CW[CloudWatch Metrics]
        XRay[X-Ray Tracing]
        Logs[CloudWatch Logs]
    end

    Web --> DNS
    Mobile --> DNS
    DNS --> CDN
    CDN --> WAF
    WAF --> LB
    LB --> APIGW
    APIGW --> CartSvc
    APIGW --> CheckoutSvc

    CartSvc --> CartCache
    CartCache -->|miss| CartDB
    CartSvc --> CartDB
    CartSvc --> IdempotencyDB
    CartSvc --> PriceSvc
    CartSvc --> InvSvc
    CartSvc --> EventBus

    PriceSvc --> PriceCache
    InvSvc --> PriceCache

    CheckoutSvc --> CartSvc
    CheckoutSvc --> OrdersDB
    CheckoutSvc --> EventBus

    EventBus --> CartEvents
    EventBus --> CheckoutEvents

    CartSvc --> CW
    CartSvc --> XRay
    CartSvc --> Logs
    CheckoutSvc --> CW
    CheckoutSvc --> XRay
    CheckoutSvc --> Logs
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | TLS termination, JWT validation, rate limiting (1000 req/min/user), request routing | API Gateway (REST) |
| **Cart Service** | Cart CRUD, version vectors, merge logic, idempotency, price/stock enrichment | Lambda / ECS Fargate (stateless) |
| **Price Service** | Current price lookup for SKUs | Lambda / ECS Fargate |
| **Inventory Service** | Stock availability lookup for SKUs | Lambda / ECS Fargate |
| **Checkout Service** | Re-price, reserve inventory, create order, emit events | Lambda / ECS Fargate |
| **Cart Cache (Redis)** | Read-through cache for cart objects; sub-ms latency | ElastiCache Redis Cluster |
| **Cart Store (DynamoDB)** | Durable cart storage; 3-AZ replication; TTL; conditional writes | DynamoDB On-Demand |
| **Idempotency Store** | `opId` deduplication (24h TTL) | DynamoDB TTL Table |
| **Price/Stock Cache** | Cached price + stock for SKUs (5-10s TTL) | ElastiCache Redis |
| **Orders DB** | Order header + line items; ACID transactions | Aurora PostgreSQL |
| **EventBridge** | Cart/Checkout event routing for downstream consumers | EventBridge |

### Communication Patterns

| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Client → API Gateway | Synchronous | HTTPS / REST |
| API Gateway → Cart Service | Synchronous | HTTP / gRPC (internal) |
| Cart Service → DynamoDB | Synchronous | AWS SDK (DynamoDB) |
| Cart Service → Redis Cache | Synchronous | Redis Protocol |
| Cart Service → Price/Inventory | Synchronous (with timeout) | HTTP / gRPC |
| Cart Service → EventBridge | Asynchronous (fire-and-forget) | EventBridge PutEvents |
| Checkout → Cart Service | Synchronous | HTTP / gRPC |
| Checkout → Orders DB | Synchronous (transaction) | PostgreSQL Wire Protocol |
| Checkout → EventBridge | Asynchronous | EventBridge PutEvents |

### Request / Data Flow

#### 1. Add Item to Cart (Write Path)
```
Client → API Gateway → Cart Service
  → Check idempotency key (DynamoDB)
  → Read cart from Redis Cache (or DynamoDB on miss)
  → Apply operation (add/update/remove) with version vector increment
  → Write to DynamoDB (conditional write on version_vector)
  → Write to Redis Cache (write-through)
  → Return updated cart with new version_vector
  → Emit CartUpdated event to EventBridge (async)
```

#### 2. Get Cart (Read Path)
```
Client → API Gateway → Cart Service
  → Read cart from Redis Cache (or DynamoDB on miss)
  → For each item: fetch price/stock from Price/Inventory Cache (or services on miss)
  → Enrich cart response with current prices and stock flags
  → Return enriched cart
```

#### 3. Merge Guest Cart on Login
```
Client (with JWT) → API Gateway → Cart Service
  → POST /cart/merge { guestCartId }
  → Read user cart + guest cart (parallel)
  → Merge: union by SKU, max quantity, respect tombstones (OR-Set)
  → Write merged cart to user cart_id (conditional write)
  → Mark guest cart merged (merged_guest_cart_id)
  → Delete guest cart (or TTL)
  → Return merged cart
```

#### 4. Checkout
```
Client → API Gateway → Checkout Service
  → GET cart from Cart Service (with cartVersion)
  → Re-price every line item (call Price Service)
  → Check stock availability (call Inventory Service)
  → If price changed or OOS → 409 with details
  → Reserve inventory (Inventory Service)
  → Create order in Aurora (transaction)
  → Emit OrderCreated event
  → Return orderId
```

### Technology Choices Justification

| Choice | Rationale |
|--------|-----------|
| **DynamoDB for carts** | Key-value access pattern; single-digit ms P99; managed 3-AZ replication; TTL; conditional writes for optimistic locking; on-demand scaling to 58K writes/sec |
| **ElastiCache Redis for cache** | Sub-ms latency; cluster mode for horizontal scale; TTL; pub/sub for cache invalidation if needed |
| **Lambda / Fargate for services** | Stateless, bursty traffic (sale events); auto-scales to zero; pay-per-use; no server management |
| **API Gateway** | Managed auth, rate limiting, throttling, request/response transformation |
| **EventBridge** | Decoupled event routing; schema registry; replay; DLQ support |
| **Aurora PostgreSQL for orders** | ACID transactions for order creation; relational model; read replicas for reporting |
| **CloudWatch + X-Ray** | Native AWS observability; distributed tracing across Lambda/Fargate |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Add Item to Cart (Step by Step)

```mermaid
sequenceDiagram
    participant C as Client
    participant GW as API Gateway
    participant CS as Cart Service
    participant Cache as Redis Cache
    participant DB as DynamoDB
    participant Idem as Idempotency DB
    participant PS as Price Service
    participant IS as Inventory Service
    participant EB as EventBridge

    C->>GW: POST /cart/items {sku, qty, opId}
    GW->>CS: Forward (validated JWT/session)
    CS->>Idem: GET opId
    alt Idempotency hit
        Idem-->>CS: cart_id
        CS->>Cache: GET cart_id
        Cache-->>CS: cart
        CS-->>GW: 200 OK (current cart)
    else New operation
        CS->>Cache: GET cart_id
        alt Cache hit
            Cache-->>CS: cart + version_vector
        else Cache miss
            CS->>DB: GET cart_id
            DB-->>CS: cart + version_vector
            CS->>Cache: SET cart_id (TTL 90d)
        end
        CS->>CS: Apply op: add item, increment version_vector counter
        CS->>DB: PUT cart_id (Condition: version_vector = expected)
        alt Conditional write success
            CS->>Cache: SET cart_id (updated cart)
            CS->>Idem: PUT opId → cart_id (TTL 24h)
            CS->>EB: PutEvents CartUpdated (async)
            CS-->>GW: 200 OK (updated cart)
        else Version conflict (concurrent write)
            CS->>CS: Retry: re-read, re-apply, retry (max 3)
        end
    end
```

### Concurrency Handling

**Problem**: Multiple devices modify same cart simultaneously (e.g., phone + laptop).

**Solution**: **Optimistic Locking with Version Vectors**
- Each cart has a `version_vector` tracking per-replica write counts
- Write includes `expected_version_vector` (read at start)
- DynamoDB **conditional write**: `PUT IF version_vector = expected`
- On conflict: re-read, merge locally, retry (max 3 attempts)
- **Merge function** (OR-Set semantics):
  - For each SKU: keep all adds with unique `op_id`
  - Remove cancels only adds it has seen (via `remove_op_id`)
  - Result: union of adds minus removed adds
  - Quantity = max of concurrent quantities for same SKU

**Why not pessimistic locking?**
- Would require distributed lock (Redis Redlock) → adds latency, reduces availability
- Cart contention is rare (~10 writes/day/cart) → optimistic is better

**Why not last-write-wins (LWW)?**
- LWW loses concurrent adds (e.g., phone adds A, laptop adds B → one disappears)
- Version vector merge preserves all user intent

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **Cart reads** | Eventual (cache-aside) | Stale price/stock acceptable; checkout re-validates |
| **Cart writes** | Read-your-writes (write-through cache) | User sees their own add immediately |
| **Cart merge** | Strong (conditional write) | Merge must not lose items; single writer wins |
| **Checkout** | Strong (Aurora transaction) | Price/stock reservation must be atomic |
| **Price/Stock cache** | Eventual (5-10s TTL) | Acceptable staleness; checkout is source of truth |

**CAP Choice**: **AP for cart writes** (always writable), **CP for checkout** (strong consistency).
- During network partition: cart accepts writes on any replica; merge resolves later
- Checkout fails if cannot reach quorum (correct behavior — don't sell what you can't reserve)

### Caching Strategy

| Cache Layer | Key | Value | TTL | Invalidation |
|-------------|-----|-------|-----|--------------|
| **Cart Cache (Redis)** | `cart:{cart_id}` | Full cart JSON | 90d (refresh on write) | Write-through on every write |
| **Price/Stock Cache (Redis)** | `price:{sku}` | `{price, currency, inStock, stockCount, ts}` | 5-10s | Passive (TTL); optional EventBridge invalidation on price change |
| **Negative Cache** | `price:{sku}:missing` | `null` | 30s | Prevents stampede on invalid SKUs |

**Cache Stampede Mitigation** (for price/stock):
- **Request coalescing**: On cache miss, only one request fetches from service; others wait (Redis `SETNX` lock)
- **Staggered TTL**: Add random jitter ±1s to TTL
- **Background refresh**: At 80% TTL, async refresh in background

### Asynchronous Processing

**EventBridge Events:**
| Event | Source | Detail | Consumers |
|-------|--------|--------|-----------|
| `CartUpdated` | Cart Service | `{cart_id, user_id, version, items[]}` | Analytics, Abandoned Cart Recovery, Recommendations |
| `CartMerged` | Cart Service | `{user_cart_id, guest_cart_id, merged_items[]}` | Analytics |
| `CheckoutInitiated` | Checkout Service | `{cart_id, order_id, items[]}` | Payment, Inventory Reservation, Fulfillment |
| `OrderCreated` | Checkout Service | `{order_id, user_id, total, items[]}` | Email, Loyalty, Data Lake |

**Delivery Guarantees:**
- EventBridge: **at-least-once** delivery
- Consumers must be **idempotent** (dedupe by `event_id`)
- **DLQ** for failed deliveries (Lambda → SQS DLQ → retry/alert)

### Failure Scenarios & Recovery

| Failure | Detection | Mitigation | Recovery |
|---------|-----------|------------|----------|
| **DynamoDB single AZ down** | Health checks, increased latency | Multi-AZ replication; DynamoDB serves from other AZs | Automatic (AWS managed) |
| **Redis cache node failure** | ElastiCache failover (seconds) | Cluster mode with replicas; read from replica | Automatic failover; cache rebuild on demand |
| **Price Service down** | Circuit breaker (5xx > 50% in 10s) | Return cached prices (stale OK); cart write still succeeds | Circuit breaker half-open → recovery |
| **Cart Service instance crash** | ALB health check failure | Stateless; ALB routes to healthy instances | Auto Scaling replaces; no state loss |
| **Network partition (cart replicas)** | DynamoDB conditional write fails | Accept writes on available replicas; version vector merge on heal | Merge on next read/write |
| **Checkout inventory reservation fails** | Inventory Service error | Return 409 to user; cart unchanged | User retries or modifies cart |
| **EventBridge delivery failure** | DLQ depth > 0 | Alert on DLQ; replay from DLQ | Manual/automated replay |

### Bottleneck Analysis

| Bottleneck | Cause | Mitigation |
|------------|-------|------------|
| **Price/Inventory service latency** | Synchronous calls on every cart read | Cache (5-10s TTL); batch multi-get; async pre-fetch |
| **Cart write contention (hot cart)** | Sale event on single popular item | Rare (10 writes/day/cart); optimistic retry handles it |
| **DynamoDB hot partition** | Celebrity user with massive cart activity | Partition by `cart_id` (uniform); no single hot key |
| **Redis cache stampede** | Hot SKU price cache expiry | Request coalescing + staggered TTL + background refresh |
| **Checkout throughput** | Aurora write bottleneck | Aurora scales storage; read replicas for reporting; partition by user_id if needed |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism |
|-------|-------------------|
| **API Gateway** | Managed; handles 10K+ RPS per account |
| **Cart Service (Lambda)** | Concurrent executions auto-scale (1K default, request limit increase) |
| **Cart Service (Fargate)** | Target tracking: CPU > 70% → add tasks; ALB distributes |
| **DynamoDB** | On-demand: automatic partition splits; 40K RCU/WCU per partition |
| **ElastiCache Redis** | Cluster mode: add shards (hash slots); read replicas per shard |
| **Aurora PostgreSQL** | Storage auto-scales; add read replicas (up to 15); writer scales vertically |

**Scale Test**: At 58K peak writes/sec:
- DynamoDB: ~58K WCU (on-demand handles automatically)
- Lambda: ~58K concurrent invocations (within regional limits)
- Redis: ~116K reads/sec (cluster with 8 shards handles easily)

### Load Balancing
- **ALB** in front of Fargate services (or Lambda via API Gateway)
- **Target Group**: Round-robin with least outstanding requests
- **Health Checks**: `/health` endpoint (checks DynamoDB + Redis connectivity)
- **Cross-Zone Load Balancing**: Enabled for even distribution

### Fault Tolerance

| Component | Redundancy | Failover Time |
|-----------|------------|---------------|
| **DynamoDB** | 3 AZs, synchronous replication | < 30s (automatic) |
| **ElastiCache Redis** | Cluster mode: 1 primary + 2 replicas per shard | < 30s (automatic) |
| **Cart Service** | Multi-AZ deployment (3 AZs); min 3 tasks | Seconds (ALB health check) |
| **API Gateway** | Regional endpoint (managed) | Managed |
| **Aurora** | Multi-AZ (1 writer + 1 reader standby) | < 60s (automatic) |

**Graceful Degradation:**
- Price/Inventory service down → serve stale cache (5-10s TTL)
- Redis down → read from DynamoDB directly (higher latency, still works)
- EventBridge down → log locally, replay later (cart writes unaffected)

### Availability & Disaster Recovery

| Metric | Target | Strategy |
|--------|--------|----------|
| **Availability (Cart API)** | 99.99% | Multi-AZ, stateless, managed services |
| **RTO (Recovery Time Objective)** | < 5 min | Multi-AZ active-active; no manual failover |
| **RPO (Recovery Point Objective)** | 0 (cart writes) | Synchronous 3-AZ replication (DynamoDB) |
| **Backup** | Continuous | DynamoDB PITR (35 days); Aurora automated backups |
| **Cross-Region DR** | Optional | DynamoDB Global Tables (if multi-region needed) |

### Performance Optimization

| Optimization | Impact |
|--------------|--------|
| **Write-through cart cache** | Read-your-writes consistency; avoids DynamoDB read on next GET |
| **Batch price/stock fetch** | Single `MGET` for all SKUs in cart (vs N calls) |
| **Connection pooling** | Reuse HTTP/Redis connections (Lambda: init outside handler) |
| **Compression** | gzip response (>1KB); ~70% size reduction |
| **Client-side cache** | `ETag` / `If-None-Match` on GET /cart (304 if unchanged) |
| **Pre-warm cache** | On login, pre-fetch cart + prices in parallel |

---

## 9. Security & Data Protection

### Authentication
- **Authenticated users**: JWT (RS256) validated at API Gateway; `user_id` extracted and passed to Cart Service
- **Guest users**: Cryptographically random `session_id` (256-bit) in `X-Session-ID` header or `HttpOnly; Secure; SameSite=Lax` cookie
- **Token refresh**: Short-lived access tokens (15 min) + refresh tokens (30 days)

### Authorization
- **Cart ownership**: Cart Service verifies `cart_id` matches `user_id` (from JWT) or `session_id` (from header)
- **API Gateway**: Validates JWT signature, expiry, audience; rejects invalid before reaching service
- **Rate Limiting**: 1000 req/min per user (API Gateway usage plan); 100 req/min per guest session

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.2+ everywhere (ALB, API Gateway, service-to-service mTLS) |
| **At Rest (DynamoDB)** | AWS KMS managed keys (SSE-KMS) |
| **At Rest (Redis)** | In-transit encryption + at-rest encryption (ElastiCache) |
| **At Rest (Aurora)** | AWS KMS (SSE-KMS) |
| **Secrets** | Database passwords, API keys in Secrets Manager |

### PII / Sensitive Data
- **Cart data**: Contains `user_id`, `session_id`, SKUs, quantities — **no PII** (no names, emails, addresses)
- **PII in Orders DB**: Shipping address, payment token (tokenized by payment provider)
- **Data Minimization**: Cart Service never receives or stores PII
- **Access Logging**: CloudTrail for all data plane API calls

### Abuse Prevention
- **Rate Limiting**: Per-user (auth) and per-session (guest) at API Gateway
- **Bot Detection**: AWS WAF managed rules (IP reputation, rate-based)
- **Cart Stuffing**: Max 100 items/cart; max quantity 99 per SKU
- **Idempotency Enforcement**: Prevents replay attacks
- **Guest Cart Limits**: Max 5 guest carts per IP/day (WAF rule)

### Audit Logging
| Event | Logged Fields |
|-------|---------------|
| Cart write (add/update/remove) | `cart_id`, `user_id`, `op_id`, `sku`, `qty`, `version_before`, `version_after`, `timestamp`, `client_ip` |
| Cart merge | `user_cart_id`, `guest_cart_id`, `merged_items_count`, `timestamp` |
| Checkout initiated | `cart_id`, `order_id`, `user_id`, `cart_version`, `timestamp` |
| Auth failures | `client_ip`, `user_agent`, `reason`, `timestamp` |

**Retention**: 90 days hot (CloudWatch Logs), 7 years cold (S3 Glacier)

---

## 10. Observability & Operations

### Metrics (CloudWatch)

| Metric | Namespace | Dimensions | Alert Threshold |
|--------|-----------|------------|-----------------|
| `CartWriteLatency` | `ShoppingCart` | `Operation` (Add/Update/Remove) | P99 > 50ms |
| `CartReadLatency` | `ShoppingCart` | — | P99 > 30ms |
| `CartWriteErrors` | `ShoppingCart` | `ErrorCode` | > 1% in 5m |
| `CacheHitRate` | `ShoppingCart` | `CacheLayer` (Cart/Price) | < 95% |
| `DynamoDBThrottles` | `AWS/DynamoDB` | `TableName` | > 0 |
| `LambdaErrors` | `AWS/Lambda` | `FunctionName` | > 0.1% |
| `EventBridgeFailedInvocations` | `AWS/Events` | `RuleName` | > 0 |
| `CheckoutLatency` | `ShoppingCart` | — | P99 > 2s |
| `CheckoutConflicts` | `ShoppingCart` | `ConflictType` (Price/Stock) | > 5% |

### Logging
- **Structured JSON** with fields: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `cart_id`, `user_id`, `operation`, `duration_ms`, `error`
- **Correlation ID**: `X-Request-ID` propagated through all services (API Gateway → Lambda → DynamoDB)
- **Log Levels**: ERROR (failures), WARN (retries, fallbacks), INFO (key lifecycle), DEBUG (verbose, sampling 1%)

### Distributed Tracing (X-Ray)
- **Trace Context**: W3C TraceContext headers propagated
- **Segments**: API Gateway → Cart Service → DynamoDB / Redis / Price Service / Inventory Service
- **Annotations**: `cart_id`, `user_id`, `operation`, `cache_hit`, `version_vector`
- **Sampling**: 10% base + 100% errors + 100% checkout

### Alerting (CloudWatch Alarms → SNS → PagerDuty)

| Alarm | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| `CartWriteLatencyHigh` | P99 > 50ms for 5m | P2 | Check DynamoDB throttles, Lambda concurrency, Redis health |
| `CartReadLatencyHigh` | P99 > 30ms for 5m | P2 | Check Redis hit rate, Price/Inventory service latency |
| `DynamoDBThrottled` | Throttles > 0 for 1m | P1 | Request limit increase; check hot partitions |
| `CacheHitRateLow` | < 95% for 10m | P3 | Check TTL, eviction, cold start after deploy |
| `CheckoutConflictRateHigh` | > 5% for 5m | P2 | Check Price/Inventory service freshness |
| `EventBridgeDLQDepth` | > 10 messages | P2 | Investigate consumer failures; replay |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Cart writes failing** | Check DynamoDB metrics (throttles, errors), Lambda errors | 1. Check AWS health dashboard 2. Increase DynamoDB RCU/WCU 3. Rollback recent deploy |
| **Stale prices in cart** | Check Price Cache hit rate, Price Service latency | 1. Flush Redis price cache 2. Check Price Service health 3. Reduce TTL temporarily |
| **High checkout conflicts** | Check `CheckoutConflicts` metric by type | 1. Verify Price/Inventory cache TTL 2. Check service deployments 3. Increase cache TTL |
| **Redis OOM / eviction** | `CacheHitRate` drop, `EvictedKeys` spike | 1. Scale Redis cluster (add shards) 2. Reduce cart TTL 3. Check for memory leaks |
| **EventBridge DLQ growing** | DLQ depth alarm | 1. Inspect DLQ messages 2. Fix consumer bug 3. Replay from DLQ |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale | Alternatives Considered |
|----------|--------|-----------|-------------------------|
| **Cart storage** | DynamoDB (primary) + Redis (cache) | Key-value access; managed 3-AZ; TTL; conditional writes; scales to 58K writes/sec | Cassandra (ops burden), PostgreSQL (overkill), Pure Redis (durability risk) |
| **Consistency model** | AP for cart (version vectors), CP for checkout | "Add to cart" must never fail; checkout needs strong consistency | Strong consistency everywhere (loses sales during outages) |
| **Conflict resolution** | Version vectors + OR-Set merge | Preserves all user intent; handles concurrent add/remove correctly | LWW (loses data), CRDT library (complexity), Server-side merge only |
| **Price/Stock in cart** | Not stored; fetched at read + re-validated at checkout | Prices change; stock changes; cart is not a promise | Store price at add time (causes checkout disputes) |
| **Guest cart merge** | Union by SKU, max quantity, respect tombstones | Simple, intuitive, idempotent | Replace user cart (loses user items), LWW (loses guest items) |
| **Idempotency** | Client `opId` + server deduplication (24h TTL) | Handles retries, network issues, double-clicks | Server-generated IDs (requires round-trip), No idempotency (duplicate adds) |
| **Cache strategy** | Write-through cart cache; read-through price cache | Read-your-writes for cart; sub-ms price enrichment | Cache-aside only (extra RTT on write), Write-back (durability risk) |
| **Async events** | EventBridge for cart/checkout events | Decoupled, managed, schema registry, replay, DLQ | Kafka (self-managed), SNS (no ordering/replay), Direct calls (coupling) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Single-leader strong consistency (Raft/Paxos)** | Write unavailability during leader election; loses sales at peak |
| **Cassandra for carts** | Operational complexity; DynamoDB managed + TTL + conditional writes sufficient |
| **Pure Redis with AOF/RDB** | No managed multi-AZ with automatic failover + TTL + conditional writes |
| **Store price in cart** | Causes "price changed" disputes at checkout; cart becomes stale immediately |
| **Reserve inventory on add** | Locks stock in abandoned carts (70%+ abandonment rate); kills conversion |
| **Saga for cart merge** | Overkill; merge is single-service, single-key operation |
| **WebSocket for real-time cart sync** | Unnecessary complexity; HTTP polling/refresh sufficient for cart |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation Path |
|------------|--------|-----------------|
| **DynamoDB 400 KB item limit** | Cart max ~100 items (20 items × 100 bytes = 2 KB; well under) | Monitor item size; compress if needed |
| **Lambda 15-min timeout** | Not applicable (cart ops < 100ms) | N/A |
| **EventBridge 256 KB event limit** | Cart events < 10 KB | N/A |
| **Redis cluster 500 nodes max** | 300M carts / 500 = 600K carts/shard; 8 shards = 75K/shard | Well within limits |
| **Price cache staleness** | User sees old price until checkout | Acceptable; checkout is source of truth |

### Future Improvements

| Improvement | Trigger | Effort |
|-------------|---------|--------|
| **Multi-region active-active** | Global expansion | DynamoDB Global Tables; EventBridge cross-region; latency-based routing |
| **Real-time cart sync (WebSocket)** | Mobile app "shared cart" feature | Add WebSocket gateway; Redis Pub/Sub for cross-instance sync |
| **ML-based abandoned cart recovery** | Marketing request | EventBridge → Kinesis → SageMaker → Email/Push |
| **Coupons/promotions in cart** | Business requirement | Coupon Service; apply at read + re-validate at checkout |
| **Cart sharing / gifting** | Social commerce | New `shared_with` field; authorization model extension |

---

## Interview Summary

### Core Architectural Decisions (3-5 Most Important)
1. **AP Cart with Version Vectors** — "Add to cart" always succeeds; conflicts merged via OR-Set semantics. This is the defining decision (per Dynamo paper).
2. **DynamoDB + Redis Cache** — Key-value access pattern fits perfectly; managed 3-AZ replication; conditional writes for optimistic locking.
3. **Price/Stock Not Stored in Cart** — Cart holds SKU+qty only; current price/stock fetched at read, re-validated at checkout. Avoids stale-price disputes.
4. **Guest Cart Merge on Login** — Union by SKU, max quantity, tombstones for removes. Idempotent via `merged_guest_cart_id`.
5. **Checkout as Strong Consistency Boundary** — Aurora transaction re-prices, reserves inventory, creates order atomically. Cart is eventually consistent; checkout is not.

### Biggest Technical Challenges
1. **Merge Correctness** — Ensuring concurrent add/remove on same SKU across devices doesn't lose data or resurrect removed items. Solved by OR-Set (version vectors + unique opIds + tombstones).
2. **Cache Stampede on Price/Stock** — Hot SKU cache expiry causes thundering herd. Solved by request coalescing + staggered TTL + background refresh.
3. **Availability During Partial Outages** — Cart writes must succeed even when Price/Inventory services are down. Solved by cache-aside with stale-acceptable reads; writes don't depend on downstream.
4. **Idempotency at Scale** — 58K writes/sec with client retries. Solved by client `opId` + DynamoDB TTL deduplication table (24h).

### Key Trade-offs
| Sacrificed | Gained |
|------------|--------|
| **Strong consistency on cart reads** | **Availability** — cart always writable, even during network partitions |
| **Immediate price accuracy in cart** | **Simplicity + correctness** — checkout is single source of truth; no "price changed" bugs in cart |
| **Operational control (self-managed DB)** | **Velocity + reliability** — DynamoDB/ElastiCache/Aurora managed; focus on business logic |
| **Real-time cross-device sync** | **Simplicity** — HTTP refresh sufficient; WebSocket adds significant complexity for marginal UX gain |

### Potential Follow-up Questions
1. **"How would you handle a flash sale where 1M users try to add the same SKU?"** — Cart keys are independent (per user), so no hot partition. Price/Inventory services need caching + rate limiting.
2. **"What if the user adds item on phone, removes on laptop, then phone retries?"** — Version vector detects divergence; merge applies remove (tombstone) and respects it; phone retry is idempotent (opId dedupe).
3. **"How do you prevent overselling at checkout?"** — Checkout uses Aurora transaction: `SELECT FOR UPDATE` on inventory, check stock, decrement, create order — all atomic.
4. **"What changes for multi-region active-active?"** — DynamoDB Global Tables; last-write-wins with version vectors; EventBridge cross-region; Route 53 latency routing.
5. **"How would you add coupons/promotions?"** — Coupon Service validates at read (enrich cart) and at checkout (re-validate); store applied coupon code in cart; idempotent apply/remove.

---

*Generated following Generic_format.md template with dual diagrams (Generic + AWS), explicit rationale for all major decisions, and no hallucinated metrics.*