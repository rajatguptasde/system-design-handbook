# System Design: Design an Order Management System

## 1. Problem Understanding

**Problem Statement:**
Design a scalable Order Management System (OMS) that handles the full lifecycle of customer orders — from creation and payment processing to fulfillment, returns, and tracking. The system must support high order throughput, real-time inventory reservation, and reliable status updates across distributed services.

**Clarifying Questions:**
- What is the expected order volume (orders per second, daily volume)?
- Do we need to support multiple payment methods (credit card, debit card, net banking, wallets)?
- Should the system support partial fulfillment (backordering) and split shipments?
- What is the expected order return/refund rate?
- Do we need to support B2B (enterprise) orders with complex pricing?
- What geographic regions need to be supported?
- Are there any compliance requirements (tax calculation, audit logging)?

**Scope & Assumptions:**
- **In Scope:** Order creation, payment processing, inventory reservation, fulfillment, tracking, returns/refunds, basic webhook notifications
- **Out of Scope:** Complex B2B pricing, dynamic discount/promotion engine, multi-tenant isolation, advanced fraud detection, real-time chat support, custom packaging workflows
- **Assumptions:** 
  - Orders are placed via a web or mobile frontend
  - Payment authorization is handled externally (Stripe/PayPal)
  - Inventory is tracked at the SKU level
  - Fulfillment centers process orders in FIFO order
  - Returns are initiated within 30 days of delivery

**Actors / User Roles:**
- **Customer:** Places orders, views order status, initiates returns, receives notifications
- **Fulfillment Associate:** Picks, packs, and ships orders at the warehouse
- **Payment Processor:** Authorizes/charges payments and processes refunds
- **Customer Service:** Views order details, handles escalations and manual overrides
- **External Systems:** Payment gateways, shipping carriers, inventory systems, webhook consumers

---

## 2. Requirements

### Functional Requirements (FR)

| # | Requirement |
|---|---|
| FR-1 | Customer can place an order with multiple items |
| FR-2 | System reserves inventory upon order placement |
| FR-3 | Payment is authorized and captured |
| FR-4 | Order status is tracked through fulfillment stages |
| FR-5 | Fulfillment team can update order status (picking → packed → shipped → delivered) |
| FR-6 | Customer can view real-time order tracking |
| FR-7 | Customer can initiate a return within 30 days of delivery |
| FR-8 | System processes refunds for returned items |
| FR-9 | Webhook notifications sent for key order events |
| FR-10 | System supports order cancellation before fulfillment begins |

### Non-Functional Requirements (NFR)

| Category | Requirement |
|---|---|
| **Availability** | 99.9% availability; order-critical paths must be highly available |
| **Latency** | Order placement: < 200 ms; Status update: < 500 ms; Tracking: < 100 ms |
| **Scalability** | Handle 10,000 orders/sec peak; 2,000 orders/sec sustained; support 10M+ active orders |
| **Consistency** | Inventory reservation: strong consistency within a region; eventual consistency across regions |
| **Durability** | Orders and events must not be lost; at-least-once delivery with idempotent processing |
| **Reliability** | Order status must converge; no lost updates during failures |
| **Performance** | Inventory check: < 10 ms; order lookup: < 50 ms |

### Out of Scope
- Real-time price calculation with dynamic discounts
- Multi-address shipping with complex routing
- Integration with third-party ERPs or WMS beyond basic shipping
- Advanced promotional buy-X-get-Y logic
- LLD-level code implementation

---

## 3. Capacity Estimation

### User / Traffic Estimation

| Metric | Estimate | Calculation |
|---|---|---|
| **Daily Orders** | 500,000 | 10M monthly / 30 days |
| **Orders/Sec (peak)** | 10,000 | 500K / 50 sec peak window |
| **Orders/Sec (sustained)** | 2,000 | 500K / 250 sec average window |
| **Concurrent Active Orders** | 2,000,000 | 20% of 10M MAU ordering at any time |
| **DAU** | 2,000,000 | 20% of 10M MAU |
| **MAU** | 10,000,000 | Target market size |

### Read / Write Ratio

- **Write Ratio:** 70% (order creation, status updates, inventory adjustments)
- **Read Ratio:** 30% (order lookup, tracking views, returns)
- **Read-heavy operations:** Order tracking views, return status checks

### Storage Estimation

| Data Type | Size per Record | Daily Growth | Annual Growth |
|---|---|---|---|
| **Order Record** | 1 KB | 500K records/day | ~180M records/year |
| **Order Item** | 500 bytes | 1.5M items/day | ~550M items/year |
| **Fulfillment Event** | 500 bytes | 500K events/day | ~180M events/year |
| **Return Record** | 1 KB | 50K returns/day | ~18M returns/year |
| **Total Daily Storage** | ~2 MB | — | — |
| **Total Annual Storage** | — | — | ~500 GB/year |

### Bandwidth Estimation

- **Egress (order confirmations, tracking updates):** ~50 MB/sec peak
- **Ingress (order placement requests):** ~10 MB/sec peak
- **Event payload (Kafka):** ~20 MB/sec

### Key Observations
- Inventory reservation is the critical bottleneck — must be fast and consistent
- Order status updates are frequent but small — Redis can handle real-time pub/sub
- Return volume is ~10% of orders — needs separate processing pipeline
- Peak order volume (e.g., holiday sales) can be 3-5x sustained — autoscale required

---

## 4. API Design

### REST API Endpoints

| Method | Endpoint | Description | Idempotency |
|---|---|---|---|
| `POST` | `/api/v1/orders` | Create a new order | Yes (Idempotency-Key header) |
| `GET` | `/api/v1/orders/{orderId}` | Retrieve order details | N/A |
| `PUT` | `/api/v1/orders/{orderId}` | Update order (cancel, partial ship) | Yes |
| `POST` | `/api/v1/orders/{orderId}/cancel` | Cancel an order | Yes |
| `POST` | `/api/v1/orders/{orderId}/fulfill` | Mark order as fulfilled | Yes |
| `POST` | `/api/v1/orders/{orderId}/return` | Initiate a return | Yes |
| `GET` | `/api/v1/orders/{orderId}/track` | Get real-time tracking status | N/A |
| `POST` | `/api/v1/orders/{orderId}/webhook` | Register webhook URL | N/A |

### Request/Response Models

**Create Order Request:**
```json
{
  "customerId": "cust_12345",
  "items": [
    {"sku": "SKU-123", "quantity": 2, "price": 49.99},
    {"sku": "SKU-456", "quantity": 1, "price": 99.99}
  ],
  "shippingAddress": {
    "street": "123 Main St",
    "city": "San Francisco",
    "state": "CA",
    "zip": "94105",
    "country": "US"
  },
  "paymentMethodId": "pm_12345",
  "couponCode": "SAVE10",
  "idempotencyKey": "unique-key-1"
}
```

**Create Order Response:**
```json
{
  "orderId": "ord_98765",
  "status": "PENDING_PAYMENT",
  "totalAmount": 199.97,
  "currency": "USD",
  "estimatedDelivery": "2026-12-15",
  "inventoryReservedAt": "2026-12-06T08:41:23Z"
}
```

**Order Track Response:**
```json
{
  "orderId": "ord_98765",
  "status": "SHIPPED",
  "currentStage": "IN_TRANSIT",
  "lastUpdate": "2026-12-06T08:41:23Z",
  "estimatedDelivery": "2026-12-15",
  "items": [
    {"sku": "SKU-123", "quantity": 2, "shipped": true, "delivered": false}
  ]
}
```

### Authentication / Authorization
- All endpoints require JWT authentication
- Customers can only access their own orders (`customerId` in JWT)
- Fulfillment team requires scoped API tokens with `orders:write` permission
- Webhooks must use HMAC signature verification

### Pagination / Filtering
- `GET /api/v1/orders?status=DELIVERED&createdAfter=2026-11-01&page=1&limit=50`
- `GET /api/v1/orders/{orderId}/track?stream=true` (SSE for real-time updates)

### Idempotency
- `Idempotency-Key` header on `POST /api/v1/orders` and `POST /api/v1/orders/{orderId}/cancel`
- Server stores mapping of idempotency key → order ID; duplicate requests return the same result
- Database unique constraint on (idempotency_key, customer_id) prevents replay attacks

### Error Handling

| Error Code | Scenario | Retryable |
|---|---|---|
| 400 | Validation error (invalid SKU, negative quantity) | No |
| 409 | Inventory conflict (SKU out of stock) | Yes (exponential backoff) |
| 422 | Payment declined | Yes (user to retry) |
| 408 | Timeout during order placement | Yes |
| 500 | Internal server error | Yes (idempotent) |
| 503 | Service unavailable | Yes |

---

## 5. Data Model & Database Design

### Core Entities & Relationships

```
Customer (1) → (M) Order → (1) Fulfillment
Order (1) → (M) OrderItem
Order (1) → (1) Payment
Order (1) → (1) Return (optional)
OrderItem → Product (via SKU)
```

### Database Selection

| Store | Purpose | Justification |
|---|---|---|
| **PostgreSQL** | Primary order, payment, fulfillment data | ACID transactions, complex queries, strong consistency for inventory |
| **Redis** | Real-time inventory, order status cache, pub/sub | Sub-ms reads, TTL-based locks, fast pub/sub for notifications |
| **Kafka** | Event streaming, order events, decoupling | At-least-once delivery, order of guarantees per orderId, replayability |
| **Elasticsearch** | Full-text search, order search, analytics | Fast text search on order notes, customer queries, aggregated dashboards |

### Schema Design (PostgreSQL)

**Table: `orders`**
| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | UUID | PK, DEFAULT gen_random_uuid() | Order identifier |
| `customer_id` | UUID | FK, NOT NULL | Customer who placed the order |
| `status` | VARCHAR(32) | NOT NULL, CHECK(valid status) | Current order stage |
| `total_amount` | DECIMAL(12,2) | NOT NULL | Order total |
| `currency` | VARCHAR(3) | NOT NULL, DEFAULT 'USD' | Currency code |
| `shipping_address_id` | UUID | FK | Shipping address |
| `payment_id` | UUID | FK | Payment transaction ID |
| `inventory_reservation_id` | UUID | FK | Inventory reservation ID |
| `created_at` | TIMESTAMP | NOT NULL, DEFAULT now() | Order creation time |
| `updated_at` | TIMESTAMP | NOT NULL, DEFAULT now() | Last status update |
| `cancelled_at` | TIMESTAMP | NULL | Cancellation time |
| `returned_at` | TIMESTAMP | NULL | Return completion time |

**Table: `order_items`**
| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | UUID | PK | Item identifier |
| `order_id` | UUID | FK, NOT NULL | Parent order |
| `sku` | VARCHAR(32) | NOT NULL | Stock keeping unit |
| `product_name` | VARCHAR(128) | NOT NULL | Product name at purchase |
| `quantity` | INTEGER | NOT NULL, > 0 | Number of units |
| `unit_price` | DECIMAL(12,2) | NOT NULL | Price per unit at purchase |
| `total_price` | DECIMAL(12,2) | NOT NULL | quantity × unit_price |
| `discount_amount` | DECIMAL(12,2) | NULL | Discount applied |
| `fulfillment_status` | VARCHAR(32) | NOT NULL, DEFAULT 'PENDING' | PICKED, PACKED, SHIPPED, DELIVERED |

**Table: `payments`**
| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | UUID | PK | Payment identifier |
| `order_id` | UUID | FK, NOT NULL, UNIQUE | Linked order |
| `amount` | DECIMAL(12,2) | NOT NULL | Charged amount |
| `currency` | VARCHAR(3) | NOT NULL | Currency |
| `status` | VARCHAR(32) | NOT NULL, CHECK(pending, authorized, captured, failed, refunded) | Payment state |
| `payment_method` | VARCHAR(32) | NOT NULL | Card type, wallet, etc. |
| `transaction_id` | VARCHAR(64) | NULL | External processor ID |
| `created_at` | TIMESTAMP | NOT NULL, DEFAULT now() | Payment initiation |
| `updated_at` | TIMESTAMP | NOT NULL, DEFAULT now() | Last status change |

**Table: `fulfillment`**
| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | UUID | PK | Fulfillment identifier |
| `order_id` | UUID | FK, NOT NULL, UNIQUE | Linked order |
| `warehouse_id` | VARCHAR(32) | NOT NULL | Fulfillment center |
| `status` | VARCHAR(32) | NOT NULL, CHECK(PENDING, PICKED, PACKED, SHIPPED, DELIVERED) | Current stage |
| `picked_at` | TIMESTAMP | NULL | When picking started |
| `packed_at` | TIMESTAMP | NULL | When packing completed |
| `shipped_at` | TIMESTAMP | NULL | When shipped |
| `delivered_at` | TIMESTAMP | NULL | When delivered |
| `carrier` | VARCHAR(32) | NULL | Shipping carrier name |
| `tracking_number` | VARCHAR(64) | NULL | Carrier tracking number |

**Table: `returns`**
| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | UUID | PK | Return identifier |
| `order_id` | UUID | FK, NOT NULL | Linked order |
| `reason` | VARCHAR(128) | NULL | Customer-provided reason |
| `status` | VARCHAR(32) | NOT NULL, REQUESTED, APPROVED, RECEIVED, REFUNDED, REJECTED | Return state |
| `refund_amount` | DECIMAL(12,2) | NULL | Refunded amount |
| `refunded_at` | TIMESTAMP | NULL | When refund processed |
| `created_at` | TIMESTAMP | NOT NULL, DEFAULT now() | Return initiation |
| `completed_at` | TIMESTAMP | NULL | When return fully processed |

### Indexing Strategy

| Table | Index | Purpose |
|---|---|---|
| `orders` | PRIMARY KEY (id) | Lookup by order ID |
| `orders` | INDEX (customer_id) | Customer order history |
| `orders` | INDEX (status) | Filter by order status |
| `orders` | INDEX (created_at) | Time-range queries |
| `orders` | INDEX (payment_id) | Payment lookup |
| `order_items` | PRIMARY KEY (id) | Lookup by item ID |
| `order_items` | INDEX (order_id) | Items per order |
| `payments` | PRIMARY KEY (id) | Lookup by payment ID |
| `payments` | INDEX (order_id) | Payment per order |
| `fulfillment` | PRIMARY KEY (id) | Lookup by fulfillment ID |
| `fulfillment` | INDEX (order_id) | Fulfillment per order |
| `returns` | PRIMARY KEY (id) | Lookup by return ID |
| `returns` | INDEX (order_id) | Return per order |
| `returns` | INDEX (status) | Filter returns by state |

### Partitioning / Sharding

- **Range sharding on `created_at`:** Partition orders table by month/year for time-based queries
- **Hash sharding on `customer_id`:** Distribute orders across shards for write scalability
- **FK constraints kept local:** Shard key chosen to keep common joins within one shard (customer orders, recent orders)

### Data Lifecycle

- **Retention:** Orders kept 7 years for compliance; order items 3 years; payments 7 years; fulfillment events 2 years; returns 3 years
- **Archival:** Old orders (>2 years) moved to S3 as Parquet files for cost savings
- **Expiration:** Return requests after 365 days auto-rejected; abandoned carts deleted after 30 days

---

## 6. High-Level Architecture

### Overview Diagram (Mermaid - Generic)

```mermaid
graph TB
    Client[Client / Web/Mobile] -->|HTTPS| API_GW[API Gateway / Load Balancer]
    API_GW -->|Auth| Auth[Auth Service (JWT)]
    API_GW --> Order_API[Order Service]
    
    %% Core Services
    Order_API -->|Write| PostgreSQL[(PostgreSQL - Orders, Payments, Fulfillment)]
    Order_API -->|Cache/Reserve| Redis[(Redis - Inventory, Status Cache)]
    Order_API -->|Publish| Kafka[(Kafka - Event Bus)]
    
    %% Downstream Services
    Kafka -->|Consume| Payment_Service[Payment Service]
    Kafka -->|Consume| Fulfillment_Service[Fulfillment Service]
    Kafka -->|Consume| Notification_Service[Notification Service]
    
    %% Inventory & Product
    Redis -->|Check/Reserve| Inventory[(Inventory Service - Redis + PostgreSQL)]
    Kafka -->|Consume| Product_Service[Product Service]
    
    %% External Integrations
    Payment_Service -->|Authorize| Stripe[Stripe / Payment Gateway]
    Fulfillment_Service -->|Ship via| Carrier[Shipping Carrier API]
    Notification_Service -->|SMS/Email| Twilio[Twilio / SES]
    Notification_Service -->|Push| FCM[Firebase Cloud Messaging]
    
    %% Search
    Order_API -->|Search| OpenSearch[(Elasticsearch - Order Search)]
    
    %% Monitoring
    PostgreSQL -->|Metrics| CloudWatch[(CloudWatch)]
    Redis -->|Metrics| CloudWatch
    Kafka -->|Metrics| CloudWatch
```

### AWS-Specific Diagram (Mermaid)

```mermaid
graph TB
    Client[Client / Web/Mobile] -->|HTTPS| ALB[Application Load Balancer]
    ALB -->|JWT Auth| Cognito[Cognito - Auth]
    Cognito --> Order_API[Order Service (ECS/Fargate)]
    
    %% Data Stores
    Order_API -->|RDS| Aurora[(Amazon Aurora PostgreSQL)]
    Order_API -->|ElastiCache| Redis[(Amazon ElastiCache Redis)]
    Order_API -->|OpenSearch| OS[(Amazon OpenSearch Service)]
    
    %% Event Streaming
    Order_API -->|Publish| SQS[(Amazon SQS - Order Events)]
    SQS --> Lambda[Lambda Functions]
    
    %% Serverless Processing
    Lambda -->|Step Functions| SFN[Step Functions - Orchestration]
    SQS -->|Trigger| StepFn
    
    %% Inventory & Fulfillment
    Lambda -->|Reserve| DynamoDB[(Amazon DynamoDB - Real-time inventory)]
    Lambda -->|Publish| EventBridge[EventBridge - Event Router]
    
    %% External Integrations
    Lambda -->|Payment| Stripe[Stripe API]
    Lambda -->|Shipping| Carrier[Shipping Carrier API]
    Lambda -->|Notifications| SNS[SNS - Push Notifications]
    Lambda -->|Email| SES[Amazon SES]
    
    %% Search
    Order_API -->|Full Text| OpenSearch
    
    %% Monitoring & Observability
    CloudWatch[CloudWatch Logs & Metrics]
    XRay[X-Ray - Distributed Tracing]
    
    %% State Machine
    SFN -->|Compensate| Lambda
    
    style Client fill:#f9f9f9,stroke:#333,stroke-width:1px
    style ALB fill:#f9f9f9,stroke:#333,stroke-width:1px
    style Cognito fill:#e3f2fd,stroke:#333,stroke-width:1px
    style Order_API fill:#e8f5e9,stroke:#333,stroke-width:1px
    style Aurora fill:#fff3e0,stroke:#333,stroke-width:1px
    style Redis fill:#e8f5e9,stroke:#333,stroke-width:1px
    style OS fill:#e3f2fd,stroke:#333,stroke-width:1px
    style SQS fill:#fff3e0,stroke:#333,stroke-width:1px
    style Lambda fill:#f1f8e9,stroke:#333,stroke-width:1px
    style SFN fill:#fdf6e3,stroke:#333,stroke-width:1px
    style EventBridge fill:#f1f8e9,stroke:#333,stroke-width:1px
    style DynamoDB fill:#e8f5e9,stroke:#333,stroke-width:1px
    style Stripe fill:#fff8e1,stroke:#333,stroke-width:1px
    style SNS fill:#f3e5f5,stroke:#333,stroke-width:1px
    style SES fill:#f3e5f5,stroke:#333,stroke-width:1px
    style CloudWatch fill:#fffde7,stroke:#333,stroke-width:1px
    style XRay fill:#fffde7,stroke:#333,stroke-width:1px
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| **API Gateway / ALB** | TLS termination, request routing, rate limiting, auth offload |
| **Order Service** | Stateless API, orchestrate saga, validate inputs, publish events |
| **Aurora PostgreSQL** | Durable order/payment/fulfillment data, ACID transactions |
| **ElastiCache Redis** | Inventory reservation locks, real-time status caching, pub/sub |
| **OpenSearch** | Full-text search on orders, product catalog search |
| **SQS / Kafka** | Event buffering, decoupling, at-least-once delivery |
| **Step Functions** | Orchestrate multi-step fulfillment saga with retries |
| **DynamoDB** | Real-time inventory counters, per-SKU stock levels |
| **Stripe** | Payment authorization, capture, refunds, PCI compliance |
| **SNS / SES** | Email, SMS, push notifications to customers |
| **Shipping Carrier API** | Generate tracking numbers, shipments status updates |
| **CloudWatch / X-Ray** | Observability, metrics, distributed tracing |
| **Cognito** | User authentication, social login, session management |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Order Placement (Saga Orchestration)

```mermaid
sequenceDiagram
    participant C as Customer
    participant OS as Order Service
    participant PG as Aurora PostgreSQL
    participant Redis as Redis Inventory
    participant KS as Kafka
    participant PS as Payment Service
    participant FS as Fulfillment Service
    
    C->>OS: POST /api/v1/orders (with idempotency key)
    OS->>PG: Begin transaction: create order (PENDING_PAYMENT)
    OS->>Redis: Reserve inventory (lock SKU rows with TTL)
    OS->>KS: Publish OrderCreated event
    KS -->>OS: Acknowledge
    OS->>PS: Authorize payment via Stripe
    PS->>OS: Payment authorized (payment_id)
    OS->>PG: Update order status: AUTHORIZED
    OS->>FS: Publish InventoryReserved event
    FS->>Redis: Release reservation if failure
    
    note over FS,FS: Fulfillment pipeline:
    FS->>KS: Publish FulfillmentStarted
    FS->>PG: Update fulfillment status: PICKING
    FS->>Redis: Decrement reserved inventory
    FS->>KS: Publish Picked event
    FS->>PG: Update fulfillment status: PACKED
    FS->>KS: Publish Shipped event
    KS -->>Client: SSE real-time update
    FS->>PG: Update status: SHIPPED / OUT_FOR_DELIVERY
    FS->>PG: Set delivered_at on delivery confirmation
```

### Saga for Fulfillment

The order fulfillment uses a **saga orchestrated by Step Functions** with the following steps and compensations:

1. **Reserve Inventory** — Lock SKU rows in Redis with TTL (5 minutes). If reservation expires, automatically release.
2. **Authorize Payment** — Charge customer via Stripe; if fails, compensate by releasing inventory.
3. **Create Shipment** — Generate shipping label via carrier API; if fails, refund payment and release inventory.
4. **Mark Shipped** — Update fulfillment status to SHIPPED; publish tracking events.
5. **Deliver Confirmation** — Receive delivery confirmation from carrier; update status to DELIVERED.

**Compensation Order (on failure):**
- Payment failed → Release inventory, return PENDING_PAYMENT status
- Inventory reservation expired → Release lock, mark order as NEEDS_REVIEW
- Shipment creation failed → Refund payment, release inventory, mark as CANCELLED
- Delivery failed → Initiate return process

### Inventory Reservation Rationale

- **Why Redis for inventory?** Sub-millisecond lock acquisition, TTL-based automatic release, pub/sub for cross-service notifications
- **Why TTL (5 min)?** Prevents dead locks if order service crashes mid-saga; automatic cleanup
- **Why also PostgreSQL?** Durable storage, ACID guarantees for order+inventory consistency, query flexibility
- **Consistency model:** Strong consistency within a region (Redis + PostgreSQL in same availability zone); eventual consistency across regions (DynamoDB replica)

### Idempotency Rationale

- **Idempotency key** on order creation ensures duplicate requests are safe
- **Database unique constraint** on (idempotency_key, customer_id) prevents duplicate orders
- **All saga steps are idempotent:** Re-running a step produces the same result (e.g., inventory decrement is conditional)
- **Outbox pattern:** Order service writes events in same transaction as order data; Debezium CDC ensures no events lost

### Failure Scenarios & Recovery

| Failure Point | Detection | Recovery |
|---|---|---|
| Payment timeout | Stripe webhook timeout | Check payment status, retry or cancel order |
| Inventory deadlock | Redis lock TTL expiry | Auto-release lock, mark order for manual review |
| Fulfillment service crash | Heartbeat monitor | Step Functions retries from last completed step |
| Kafka partition loss | Rebalancing | Event replay from earliest offset |
| Aurora failover | Multi-AZ automatic failover | Read from replica, writes resume on primary |
| Network partition | Circuit breaker | Timeout and compensate saga steps |

### Caching Strategy

- **Order status cache:** Redis stores latest order status with 30-second TTL for real-time tracking views
- **Inventory cache:** Per-SKU stock level cached in Redis; updated after each fulfillment event
- **Cache-aside pattern:** Order service checks Redis first; miss falls through to PostgreSQL
- **Cache invalidation:** Status update events from Kafka invalidate the Redis cache entry

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Strategy |
|---|---|
| **Order Service** | Stateless ECS tasks behind ALB; autoscale based on CPU and SQS queue depth |
| **Aurora PostgreSQL** | Read replicas for scaling reads; writer for writes; connection pooling with PgBouncer |
| **Redis** | Cluster mode enabled; hash slot distribution; read replicas for cache hits |
| **SQS** | Fully managed; scales automatically with message throughput |
| **Lambda/Step Functions** | Auto-scaled by SQS event source mapping; concurrent execution limits configured |
| **OpenSearch** | Auto-tuned shards; scale based on query volume and data size |

### Load Balancing

- **ALB** distributes HTTP traffic across Order Service instances based on least outstanding requests
- **Redis cluster** uses consistent hashing for key distribution; failover to replicas
- **SQS** inherently parallelizes consumption across multiple consumers

### Fault Tolerance

- **Aurora:** Multi-AZ deployment with automatic failover (< 120 seconds)
- **Redis:** Cluster mode with replica nodes; promote replica on primary failure
- **SQS:** Durable messages retained up to 14 days; no data loss even with AZ outage
- **Step Functions:** State machine logic is durable; can resume from last completed step
- **Circuit breakers:** Wrap external calls (Stripe, carrier APIs) with fallback strategies

### Availability & Disaster Recovery

- **RTO (Recovery Time Objective):** < 15 minutes for order-critical paths
- **RPO (Recovery Point Objective):** < 5 minutes (SQS message retention + Aurora backup window)
- **Multi-Region:** Aurora global database for cross-region reads; order data replicated to secondary region
- **Backup:** Daily Aurora snapshots to S3; point-in-time recovery available
- **Failover:** Promote read replica to primary in secondary region; redirect traffic via Route 53

### Performance Optimization

- **Prepared statements** in Order Service to reduce parse overhead
- **Connection pooling** (PgBouncer) for Aurora connections
- **Redis pipelining** for batch inventory checks
- **Kafka batching** for event production (batch.size=32KB, linger.ms=5ms)
- **Read replica routing:** Reads go to nearest replica; writes go to primary

---

## 9. Security & Data Protection

### Authentication

- **Cognito** handles user sign-up/sign-in with JWT tokens
- **Social login** (Google, Apple, Facebook) via Cognito integration
- **API tokens** for fulfillment team with scoped permissions
- **JWT validation** at API Gateway; token introspection for fine-grained auth

### Authorization

| Resource | Action | Role |
|---|---|---|
| `/api/v1/orders/{id}` | READ | Customer (own orders), Fulfillment (all orders in region) |
| `/api/v1/orders/{id}/cancel` | WRITE | Customer (own orders, before fulfillment), CS (any order) |
| `/api/v1/orders/{id}/return` | WRITE | Customer (within 30 days), CS (any order) |
| `/api/v1/orders` | CREATE | Customer (authenticated) |
| `/api/v1/orders` | ADMIN VIEW | CS, Operations |

### Data Encryption

- **In transit:** TLS 1.3 everywhere (ALB, internal service communication via service mesh)
- **At rest:** Aurora encryption-enabled; Redis AES-256; EBS volumes encrypted; S3 SSE-S3
- **Key management:** KMS for encryption key rotation and access control

### PII / Sensitive Data

- **Masking:** Credit card numbers masked in UI (show only last 4 digits)
- **Retention:** PII deleted after 3 years unless legally required longer
- **Access restrictions:** Only CS team can view full PII; rest of system uses hashed identifiers
- **Audit logging:** All PII access logged with user, timestamp, and purpose

### Abuse Prevention

- **Rate limiting:** 100 requests/min per customer ID; 1000 requests/min per API key
- **Idempotency:** Prevents duplicate order placement from retries
- **CAPTCHA:** On order placement from new customers
- **Fraud scoring:** Integrate with external fraud service for high-value orders
- **IP blocking:** Automatic blocking after suspicious pattern detection

### Audit Logging

- **All state changes** logged: order creation, payment status change, inventory reservation, fulfillment stage change, return initiation
- **Log structure:** `{timestamp, user_id, order_id, event_type, outcome, ip_address}`
- **Retention:** 1 year in active storage, archived to S3 for 7 years
- **Compliance:** Supports GDPR right-to-erasure and CCPA deletion requests

---

## 10. Observability & Operations

### Metrics

| Category | Metric | Description |
|---|---|---|
| **Traffic** | `orders_total` | Total orders placed (counter) |
| **Traffic** | `orders_per_second` | Rate of order placement (gauge) |
| **Business** | `order_value_avg` | Average order value (gauge) |
| **Business** | `return_rate` | Returns / orders ratio (gauge) |
| **Inventory** | `inventory_reservation_active` | Active reservations (gauge) |
| **Inventory** | `inventory_oversold_count` | Oversold incidents (counter) |
| **Performance** | `order_placement_latency_ms` | Histogram of order creation latency |
| **Performance** | `status_update_latency_ms` | Latency of status updates |
| **Reliability** | `order_failure_total` | Failed orders (counter) |
| **Reliability** | `saga_compensation_total` | Number of saga compensations (counter) |
| **System** | `redis_memory_usage` | Memory utilization (gauge) |
| **System** | `aurora_cpu_utilization` | Database CPU (gauge) |

### Logging

- **Structured JSON logs** from all services with correlation IDs
- **Correlation ID** passed through all saga steps for end-to-end tracing
- **Log levels:** DEBUG (development), INFO (production), ERROR (alerting)
- **Key log events:** OrderCreated, PaymentAuthorized, InventoryReserved, FulfillmentStarted, FulfillmentCompleted, ReturnInitiated, ReturnCompleted

### Distributed Tracing

- **X-Ray** enabled across all services; trace IDs propagated via HTTP headers
- **Trace map:** Order Service → Aurora → Redis → Stripe → Step Functions → Lambda
- **Identify bottlenecks:** Latency per step in the saga; detect stuck compensations
- **Service map:** Automatic discovery of service dependencies

### Alerting

| Alert | Condition | Severity |
|---|---|---|
| `HighOrderFailureRate` | failure rate > 5% over 5 min | Critical |
| `InventoryOversold` | any oversold incident | High |
| `SagaStuck` | no progress for 10 min in fulfillment saga | High |
| `RedisMemoryCritical` | > 80% memory usage | Medium |
| `AuroraReplicaLag` | replica lag > 5 seconds | Medium |
| `PaymentGatewayDown` | Stripe API errors > 10/min | Critical |

### Operational Recovery

- **Runbooks** for common incidents:
  - Order placement timeout: check idempotency key, retry or cancel
  - Inventory desync: reconcile Redis counts with PostgreSQL
  - Fulfillment saga stuck: manually resume from last step in Step Functions
  - Payment failed: notify customer, offer alternative payment method
- **Chaos testing:** Regularly terminate services to verify fault tolerance
- **Disaster recovery drill:** Failover to secondary region monthly

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale |
|---|---|
| **Saga orchestration (Step Functions) vs 2PC** | Chose saga for microservice boundaries; 2PC blocks participants and is impractical across services. Saga accepts eventual consistency for better availability. |
| **Redis for inventory reservation** | Provides sub-ms lock times with TTL auto-release; prevents deadlocks from crashed services. PostgreSQL provides durable backup. |
| **Step Functions for saga coordination** | Visual workflow, built-in retries, native Lambda integration, durable state machine. Choreography via Kafka would lack central visibility. |
| **Aurora PostgreSQL for order data** | Strong ACID guarantees for financial data; familiar ecosystem; read replicas for scaling reads. Trade-off: higher cost than pure NoSQL. |
| **DynamoDB for real-time inventory** | Scales to thousands of writes/sec per table; on-demand capacity; TTL for automatic expiry. Trade-off: eventual consistency requires read-after-write pattern. |
| **SQS + Lambda for event processing** | Decouples services, provides automatic retries/backoff, no infrastructure to manage. Trade-off: cold start latency for Lambda. |
| **SSE for real-time tracking** | Lower overhead than WebSocket; simpler implementation; works well for infrequent updates. Trade-off: less suitable for real-time bidirectional communication. |

### Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Two-phase commit (2PC)** | Blocks participants; coordinator failure freezes entire transaction; not viable across microservice boundaries with independent databases. |
| **Choreography-only saga (Kafka events)** | No central coordination; debugging complex; hard to ensure compensation executes; difficult to track saga state. |
| **Pure DynamoDB for all data** | No ACID transactions spanning multiple items (until recent features); complex query patterns for order history; higher cost for complex joins. |
| **WebSocket for tracking** | Higher overhead; bidirectional not needed; SSE is simpler for client-initiated status polling pattern. |
| **MongoDB for orders** | Lack of mature tooling for financial data; fewer ACID guarantees compared to PostgreSQL; smaller ecosystem for analytics. |

### Bottlenecks & Limitations

- **Inventory reservation:** Redis TTL-based approach can lead to temporary overselling if TTL expires and order is still valid; mitigated by reconciliation job.
- **Saga compensation latency:** If a step fails late in the chain, compensating earlier steps takes time; customer sees half-processed state briefly.
- **Cross-region consistency:** Global orders may see inventory differences between regions; each region manages its own inventory.
- **Peak load (e.g., flash sales):** Sustained 10K+ orders/sec may require burst capacity; autoscale warmup time can cause temporary throttling.
- **Payment gateway dependency:** Stripe availability directly impacts order placement; circuit breaker prevents cascading failures.

### Future Improvements

- **Event sourcing:** Store every state change as an event; enable replay for audit and debugging.
- **GraphQL API:** Flexible order queries for customer service dashboards.
- **AI-powered demand forecasting:** Predict inventory needs based on seasonality and trends.
- **Advanced shipping optimization:** Carrier selection based on cost, speed, and item dimensions.
- **Return prediction:** ML model to flag likely returns early in the fulfillment process.

---

## Interview Summary

### Core Architectural Decisions

1. **Saga orchestration with Step Functions** — Chose orchestration over choreography and 2PC for better visibility, centralized control, and reliable compensation. The trade-off is a stateful orchestrator, but Step Functions manages durability natively.

2. **Dual-store inventory pattern** — Redis for sub-ms reservation locks with TTL auto-release, PostgreSQL for durable ACID consistency. This hybrid approach balances performance and correctness.

3. **Aurora PostgreSQL as the source of truth** — Provides strong consistency for financial data, order history, and payment state. Read replicas scale read-heavy tracking workloads.

4. **SSE over WebSocket for real-time updates** — Simpler implementation, lower overhead, sufficient for order tracking frequency. WebSocket reserved for future real-time chat features.

5. **Idempotency keys as first-class citizen** — Prevents duplicate orders from retry logic; database constraint ensures safety. Critical for distributed systems with retries and network partitions.

### Biggest Technical Challenges

- **Saga consistency:** Ensuring all steps complete or compensate without leaving the system in an inconsistent half-state. Requires idempotent steps and careful step ordering.
- **Inventory overselling:** Race conditions between Redis locks and PostgreSQL updates; requires careful TTL configuration and reconciliation.
- **Cross-region coordination:** Managing inventory and orders across multiple regions with eventual consistency requirements.
- **Payment failure handling:** Balancing user experience with financial correctness when payments fail mid-saga.

### Key Trade-offs

- **Strong consistency vs availability:** Saga chooses eventual consistency for better availability across services; inventory reservation uses strong consistency within a region.
- **Complexity vs control:** Step Functions adds a stateful component but provides visual workflow and built-in retries that choreography lacks.
- **Cost vs performance:** Aurora PostgreSQL is more expensive than NoSQL alternatives but provides the ACID guarantees needed for order/final data.
- **Real-time capability vs simplicity:** SSE is simpler than WebSocket but supports fewer patterns; chosen for tracking given the update frequency.

### Potential Follow-up Questions

1. How would you handle a scenario where the customer's payment method is declined after inventory is reserved?
2. What mechanism would you use to reconcile inventory counts if Redis and PostgreSQL get out of sync?
3. How does the system handle flash sales with 5x normal order volume for 30 minutes?
4. What would you change if you needed to support same-day delivery with time-slot selection?
5. How would you modify the design to support B2B bulk orders with complex pricing rules?