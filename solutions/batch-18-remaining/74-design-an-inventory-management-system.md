# Design an Inventory Management System

## 1. Problem Understanding

**Problem Statement:**
Design a scalable, highly available inventory management system that tracks stock levels across multiple warehouses, supports real-time reservations for orders, handles stock adjustments (receipts, returns, damages), enables inter-warehouse transfers, and provides audit trails for compliance. The system must prevent overselling while maintaining high throughput for reservation and release operations.

**Clarifying Questions:**
- What is the scale: number of SKUs, warehouses, daily orders?
- What consistency model is required for stock levels (strong vs eventual)?
- Are reservations short-lived (minutes) or long-lived (days)?
- Does the system need to support bundles/kits (multiple SKUs as one unit)?
- What are the regulatory requirements for audit trails?
- Is multi-region deployment needed for disaster recovery?
- What integration patterns: synchronous APIs, async events, or both?

**Scope & Assumptions:**
- **In Scope:** Multi-warehouse stock tracking, reservation/release for orders, stock adjustments (receipt, return, damage, cycle count), inter-warehouse transfers, low-stock alerts, audit logging, real-time availability queries
- **Out of Scope:** Demand forecasting, purchase order management, supplier management, warehouse layout optimization, WMS (pick/pack/ship operations), pricing/promotions
- **Assumptions:** 
  - 100K SKUs, 50 warehouses, 10K reservations/sec peak
  - Reservations TTL: 15 minutes (configurable per channel)
  - Strong consistency for stock decrement; eventual for availability reads
  - Audit trail retention: 7 years for compliance
  - 99.99% availability target, <50ms p99 for reserve/release

**Actors / User Roles:**
- **E-commerce Services:** Reserve stock for orders, release on cancellation
- **Warehouse Operations:** Receive goods, process returns, cycle counts, damages
- **Transfer Service:** Initiate and confirm inter-warehouse transfers
- **Alerting System:** Consume low-stock events for replenishment
- **Audit/Compliance:** Query historical stock movements
- **Admin:** Configure SKUs, warehouses, thresholds, reservation policies

## 2. Requirements

### Functional Requirements (FR)
- **FR1:** Reserve stock for an order (atomic decrement with TTL-based auto-release)
- **FR2:** Release reservation (explicit or automatic on TTL expiry)
- **FR3:** Adjust stock levels (receipt, return, damage, cycle count correction)
- **FR4:** Transfer stock between warehouses (two-phase: reserve at source, confirm at destination)
- **FR5:** Query real-time available stock per SKU per warehouse
- **FR6:** Query aggregated available stock across all warehouses for a SKU
- **FR7:** Low-stock alerting when available < reorder threshold
- **FR8:** Full audit trail of all stock movements with timestamps, actor, reason
- **FR9:** Idempotent operations via idempotency keys for all mutations
- **FR10:** Support for reservation policies (TTL, max per customer, channel-specific)

### Non-Functional Requirements (NFR)
- **NFR1:** Availability: 99.99% (≤52 min downtime/year)
- **NFR2:** Latency: p99 < 50ms for reserve/release; p99 < 100ms for adjustments
- **NFR3:** Throughput: 10K reservations/sec peak, 50K reads/sec
- **NFR4:** Consistency: Strong consistency for stock mutations; read-your-writes for reservations
- **NFR5:** Durability: Zero data loss for stock movements (RPO=0)
- **NFR6:** Scalability: Horizontal scaling to 1M SKUs, 500 warehouses, 100K reservations/sec
- **NFR7:** Audit retention: 7 years, tamper-evident, queryable by SKU/warehouse/time/actor

### Out of Scope
- Demand forecasting and auto-replenishment logic
- Purchase order and supplier management
- Warehouse slotting and pick-path optimization
- Pricing, promotions, and discount logic
- Multi-currency and tax calculations
- Direct integration with carrier shipping APIs

## 3. Capacity Estimation

### Traffic & Scale Estimates
| Metric | Value | Calculation |
|--------|-------|-------------|
| SKUs | 100,000 | Product catalog size |
| Warehouses | 50 | Distribution centers + retail stores |
| Peak Reservations/sec | 10,000 | Black Friday: 10K orders/sec × 1.2 items/order |
| Average Reservations/sec | 2,000 | Daily average |
| Peak Adjustments/sec | 1,000 | Receipts, returns, damages |
| Peak Transfers/sec | 100 | Inter-warehouse transfers |
| Read QPS (availability) | 50,000 | Product detail pages, checkout validation |
| Reservation TTL | 15 min | Configurable: 5-60 min |
| Audit Events/day | 50M | 10K res/sec × 2 (reserve+release) + adjustments + transfers |

### Read/Write Ratio
- **Reserve/Release (Write):** 20K QPS peak (reserve + auto-release)
- **Adjustments/Transfers (Write):** 1.1K QPS peak
- **Availability Reads:** 50K QPS peak
- **Audit Queries:** 100 QPS (analytical, lower priority)
- **Overall Read:Write ≈ 2.5:1** (read-heavy for availability checks)

### Storage Estimation
| Entity | Count | Row Size | Daily Growth | 7-Year Total |
|--------|-------|----------|--------------|--------------|
| SKUs | 100K | 500 bytes | Negligible | 50 MB |
| Warehouses | 50 | 1 KB | Negligible | 50 KB |
| Stock (SKU × Warehouse) | 5M | 200 bytes | 1 GB | 2.5 TB |
| Reservations (active) | 10M | 300 bytes | 3 GB (churn) | N/A (TTL) |
| Stock Movements (audit) | 50M/day | 400 bytes | 20 GB | 50 TB |
| Transfers | 10K/day | 500 bytes | 5 MB | 12 GB |
| Low-Stock Alerts | 100K/day | 200 bytes | 20 MB | 50 GB |

**Total Hot Storage (Active Stock + Reservations):** ~10 GB  
**Total Warm Storage (Recent Audit - 90 days):** ~1.8 TB  
**Total Cold Storage (Full 7-year Audit):** ~50 TB (S3/Glacier)

### Bandwidth Estimation
- **Ingress (Writes):** (20K + 1.1K) × 500 bytes ≈ 10.5 MB/sec peak
- **Egress (Reads):** 50K × 300 bytes ≈ 15 MB/sec peak
- **Audit Export:** Batch, negligible real-time impact

### Key Observations
1. **Stock table (SKU × Warehouse) is the hottest** — 5M rows, updated on every reservation/adjustment
2. **Reservation TTL creates churn** — 10M active reservations, auto-expire via TTL or background job
3. **Audit log is append-only, high volume** — Optimize for write throughput, partition by time
4. **Availability reads are 2.5× writes** — Cache aggressively with short TTL or invalidation
5. **Transfer is a distributed transaction** — Requires saga/orchestration across warehouses

## 4. API Design

### API Endpoints

#### Stock Reservations
```
POST   /v1/reservations              # Create reservation (idempotent)
GET    /v1/reservations/{id}         # Get reservation status
DELETE /v1/reservations/{id}         # Explicit release (idempotent)
POST   /v1/reservations/batch        # Batch reserve for multi-item orders
POST   /v1/reservations/{id}/extend  # Extend TTL (max 2x original)
```

#### Stock Adjustments
```
POST   /v1/stock/adjustments         # Adjust stock (receipt/return/damage/cycle-count)
GET    /v1/stock/adjustments         # Query adjustments (paginated, filtered)
```

#### Stock Transfers
```
POST   /v1/transfers                 # Initiate transfer (source reserves, dest prepares)
GET    /v1/transfers/{id}            # Get transfer status
POST   /v1/transfers/{id}/confirm    # Confirm receipt at destination
POST   /v1/transfers/{id}/cancel     # Cancel (releases source reservation)
```

#### Availability Queries
```
GET    /v1/stock/availability?sku={sku}&warehouse={wh}     # Single warehouse
GET    /v1/stock/availability?sku={sku}                    # Aggregated across warehouses
GET    /v1/stock/availability/batch                        # Batch query for PLP
```

#### Low-Stock Alerts
```
GET    /v1/alerts/low-stock          # Query active alerts
POST   /v1/alerts/low-stock/{id}/ack # Acknowledge alert
```

#### Audit Trail
```
GET    /v1/audit/movements           # Query stock movements (filtered, paginated)
GET    /v1/audit/movements/export    # Async export for compliance
```

### Request/Response Examples

**Create Reservation:**
```json
POST /v1/reservations
Idempotency-Key: order-12345-item-1
{
  "sku": "SKU-001",
  "warehouse_id": "WH-US-EAST-1",
  "quantity": 2,
  "channel": "web",
  "reference_id": "order-12345",
  "reference_type": "ORDER",
  "ttl_seconds": 900
}

Response 201:
{
  "reservation_id": "res-abc123",
  "sku": "SKU-001",
  "warehouse_id": "WH-US-EAST-1",
  "quantity": 2,
  "status": "ACTIVE",
  "expires_at": "2024-01-15T10:30:00Z",
  "created_at": "2024-01-15T10:15:00Z"
}
```

**Adjust Stock:**
```json
POST /v1/stock/adjustments
Idempotency-Key: receipt-po-789
{
  "sku": "SKU-001",
  "warehouse_id": "WH-US-EAST-1",
  "quantity": 100,
  "adjustment_type": "RECEIPT",
  "reference_id": "PO-789",
  "reference_type": "PURCHASE_ORDER",
  "notes": "Received 100 units from supplier ABC"
}

Response 201:
{
  "adjustment_id": "adj-xyz789",
  "sku": "SKU-001",
  "warehouse_id": "WH-US-EAST-1",
  "quantity": 100,
  "adjustment_type": "RECEIPT",
  "available_after": 1150,
  "created_at": "2024-01-15T10:15:00Z"
}
```

**Availability Query:**
```json
GET /v1/stock/availability?sku=SKU-001

Response 200:
{
  "sku": "SKU-001",
  "total_available": 5230,
  "warehouses": [
    {"warehouse_id": "WH-US-EAST-1", "available": 1150, "reserved": 50, "on_hand": 1200},
    {"warehouse_id": "WH-US-WEST-1", "available": 2080, "reserved": 120, "on_hand": 2200},
    {"warehouse_id": "WH-EU-CENTRAL-1", "available": 2000, "reserved": 0, "on_hand": 2000}
  ],
  "as_of": "2024-01-15T10:15:00Z"
}
```

### Authentication / Authorization
- **Auth:** JWT via API Gateway, validated by authorizer Lambda
- **Scopes:** `inventory:read`, `inventory:write`, `inventory:admin`, `inventory:audit`
- **Rate Limiting:** 10K req/min per client (token bucket at API Gateway)

### Pagination / Filtering
- **Cursor-based pagination** for all list endpoints (`next_token`, `limit` max 1000)
- **Filters:** `sku`, `warehouse_id`, `adjustment_type`, `status`, `date_from`, `date_to`
- **Sorting:** `created_at` (default desc), `quantity`, `available`

### Idempotency
- **All mutations require `Idempotency-Key` header** (client-generated UUID per logical operation)
- **Key stored with result for 24 hours** (covers retry windows)
- **Duplicate key with different payload → 409 Conflict**
- **In-progress duplicate → 409 Conflict with retry-after header**

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| 400 | Invalid payload, negative quantity | No |
| 404 | SKU/warehouse not found | No |
| 409 | Insufficient stock, duplicate idempotency key | Yes (stock) / No (key) |
| 422 | Invalid state transition (e.g., confirm cancelled transfer) | No |
| 429 | Rate limit exceeded | Yes (with backoff) |
| 500 | Internal error | Yes |
| 503 | Dependency unavailable (DB, cache) | Yes |

## 5. Data Model & Database Design

### Core Entities

```mermaid
erDiagram
    SKU ||--o{ STOCK : "has stock in"
    WAREHOUSE ||--o{ STOCK : "holds"
    SKU ||--o{ RESERVATION : "reserved via"
    WAREHOUSE ||--o{ RESERVATION : "at"
    SKU ||--o{ STOCK_MOVEMENT : "moved via"
    WAREHOUSE ||--o{ STOCK_MOVEMENT : "at"
    RESERVATION ||--o{ STOCK_MOVEMENT : "creates"
    ADJUSTMENT ||--o{ STOCK_MOVEMENT : "creates"
    TRANSFER ||--o{ STOCK_MOVEMENT : "creates"
    TRANSFER }|--|| WAREHOUSE : "source"
    TRANSFER }|--|| WAREHOUSE : "destination"
```

### Database Selection & Justification

| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Stock Levels (SKU × Warehouse)** | **Aurora PostgreSQL** | Strong consistency for decrement, ACID transactions, row-level locking, mature SQL ecosystem |
| **Active Reservations** | **Aurora PostgreSQL** (same DB) | Joins with stock for atomic reserve, foreign keys, TTL index for expiry |
| **Stock Movements (Audit)** | **Amazon MSK (Kafka) → S3 (Parquet) + OpenSearch** | Append-only, high write throughput, immutable, analytical queries, compliance export |
| **Availability Cache** | **ElastiCache Redis Cluster** | Sub-ms reads, TTL-based expiry, pub/sub for invalidation, sorted sets for rankings |
| **Low-Stock Alerts** | **DynamoDB** | Key-value access by SKU+warehouse, TTL for auto-expiry, scalable |
| **Transfer State Machine** | **Aurora PostgreSQL** | Multi-step saga state, needs transactions |
| **SKU/Warehouse Metadata** | **Aurora PostgreSQL** | Relational, low write volume, complex queries |

### Schema Design (Aurora PostgreSQL)

```sql
-- SKUs
CREATE TABLE skus (
    sku_id          VARCHAR(50) PRIMARY KEY,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    category_id     VARCHAR(50),
    unit_of_measure VARCHAR(20) DEFAULT 'EACH',
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ DEFAULT now(),
    updated_at      TIMESTAMPTZ DEFAULT now()
);

-- Warehouses
CREATE TABLE warehouses (
    warehouse_id    VARCHAR(50) PRIMARY KEY,
    name            VARCHAR(255) NOT NULL,
    type            VARCHAR(30) NOT NULL, -- DC, STORE, VIRTUAL
    address         JSONB,
    timezone        VARCHAR(50) DEFAULT 'UTC',
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ DEFAULT now(),
    updated_at      TIMESTAMPTZ DEFAULT now()
);

-- Stock Levels (Partitioned by warehouse_id for scale)
CREATE TABLE stock_levels (
    sku_id          VARCHAR(50) NOT NULL,
    warehouse_id    VARCHAR(50) NOT NULL,
    on_hand         BIGINT NOT NULL DEFAULT 0,      -- Physical quantity
    reserved        BIGINT NOT NULL DEFAULT 0,      -- Reserved for orders
    available       BIGINT GENERATED ALWAYS AS (on_hand - reserved) STORED,
    reorder_point   BIGINT DEFAULT 0,
    reorder_qty     BIGINT DEFAULT 0,
    last_movement_at TIMESTAMPTZ,
    version         BIGINT NOT NULL DEFAULT 0,      -- Optimistic locking
    created_at      TIMESTAMPTZ DEFAULT now(),
    updated_at      TIMESTAMPTZ DEFAULT now(),
    PRIMARY KEY (warehouse_id, sku_id)
) PARTITION BY LIST (warehouse_id);

-- Index for availability queries
CREATE INDEX idx_stock_available ON stock_levels (sku_id, available) WHERE available > 0;
CREATE INDEX idx_stock_reorder ON stock_levels (warehouse_id, sku_id) WHERE available <= reorder_point;

-- Reservations (Partitioned by warehouse_id)
CREATE TABLE reservations (
    reservation_id  VARCHAR(50) PRIMARY KEY,        -- UUID
    sku_id          VARCHAR(50) NOT NULL,
    warehouse_id    VARCHAR(50) NOT NULL,
    quantity        BIGINT NOT NULL,
    status          VARCHAR(20) NOT NULL,           -- ACTIVE, RELEASED, EXPIRED, CONFIRMED
    channel         VARCHAR(30),                    -- web, mobile, pos, b2b
    reference_id    VARCHAR(100),                   -- Order ID
    reference_type  VARCHAR(30),                    -- ORDER, CART, HOLD
    idempotency_key VARCHAR(100) NOT NULL UNIQUE,   -- For idempotency
    expires_at      TIMESTAMPTZ NOT NULL,
    confirmed_at    TIMESTAMPTZ,
    released_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT now(),
    updated_at      TIMESTAMPTZ DEFAULT now()
) PARTITION BY LIST (warehouse_id);

CREATE INDEX idx_reservations_sku_status ON reservations (sku_id, status) WHERE status = 'ACTIVE';
CREATE INDEX idx_reservations_expires ON reservations (expires_at) WHERE status = 'ACTIVE';
CREATE INDEX idx_reservations_reference ON reservations (reference_id, reference_type);

-- Stock Movements (Audit Log - Append Only, Partitioned by Month)
CREATE TABLE stock_movements (
    movement_id     BIGSERIAL,
    sku_id          VARCHAR(50) NOT NULL,
    warehouse_id    VARCHAR(50) NOT NULL,
    movement_type   VARCHAR(30) NOT NULL,           -- RESERVE, RELEASE, RECEIPT, RETURN, DAMAGE, CYCLE_COUNT, TRANSFER_OUT, TRANSFER_IN
    quantity        BIGINT NOT NULL,                -- Signed: + for in, - for out
    on_hand_before  BIGINT NOT NULL,
    on_hand_after   BIGINT NOT NULL,
    reserved_before BIGINT NOT NULL,
    reserved_after  BIGINT NOT NULL,
    reference_id    VARCHAR(100),
    reference_type  VARCHAR(30),
    actor_id        VARCHAR(100),                   -- User, service, or system
    actor_type      VARCHAR(30),                    -- USER, SERVICE, SYSTEM
    idempotency_key VARCHAR(100),
    metadata        JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (created_at, movement_id)
) PARTITION BY RANGE (created_at);

-- Monthly partitions created automatically via pg_partman
-- Index for audit queries
CREATE INDEX idx_movements_sku_time ON stock_movements (sku_id, created_at DESC);
CREATE INDEX idx_movements_warehouse_time ON stock_movements (warehouse_id, created_at DESC);
CREATE INDEX idx_movements_reference ON stock_movements (reference_id, reference_type);

-- Transfers (Saga State Machine)
CREATE TABLE transfers (
    transfer_id     VARCHAR(50) PRIMARY KEY,        -- UUID
    sku_id          VARCHAR(50) NOT NULL,
    source_warehouse_id VARCHAR(50) NOT NULL,
    dest_warehouse_id   VARCHAR(50) NOT NULL,
    quantity        BIGINT NOT NULL,
    status          VARCHAR(30) NOT NULL,           -- PENDING, SOURCE_RESERVED, IN_TRANSIT, DEST_RECEIVED, CONFIRMED, CANCELLED, FAILED
    source_reservation_id VARCHAR(50),
    dest_reservation_id   VARCHAR(50),
    expected_arrival_at TIMESTAMPTZ,
    confirmed_at    TIMESTAMPTZ,
    cancelled_at    TIMESTAMPTZ,
    failure_reason  TEXT,
    idempotency_key VARCHAR(100) NOT NULL UNIQUE,
    created_at      TIMESTAMPTZ DEFAULT now(),
    updated_at      TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_transfers_status ON transfers (status) WHERE status IN ('PENDING', 'SOURCE_RESERVED', 'IN_TRANSIT');
CREATE INDEX idx_transfers_sku ON transfers (sku_id, created_at DESC);

-- Low-Stock Alerts (DynamoDB - shown as SQL for reference)
-- PK: alert_id (UUID), GSI1: sku_id+warehouse_id, GSI2: status+created_at
-- TTL on acknowledged_at + 7 days
```

### Redis Cache Schema (ElastiCache Cluster Mode)

```
# Availability Cache (Hash per SKU)
Key: "avail:{sku_id}"                    # Hash: warehouse_id -> available_qty
TTL: 30 seconds (short for consistency)
Fields: { "WH-US-EAST-1": "1150", "WH-US-WEST-1": "2080", ... }

# Reservation Cache (for fast existence check)
Key: "res:{reservation_id}"              # String: JSON {sku, warehouse, qty, status, expires_at}
TTL: reservation TTL + 60s buffer

# Stock Version Cache (for optimistic lock validation)
Key: "stock:ver:{warehouse_id}:{sku_id}" # String: version number
TTL: 60 seconds

# Low-Stock Alert State
Key: "alert:{sku_id}:{warehouse_id}"     # String: "ACTIVE|ACKNOWLEDGED|RESOLVED"
TTL: 24 hours
```

### Partitioning / Sharding Strategy

**Aurora PostgreSQL:**
- **Stock Levels & Reservations:** Partitioned by `warehouse_id` (50 partitions)
  - Co-locates all SKUs for a warehouse → efficient warehouse-level operations
  - Enables partition pruning for warehouse-scoped queries
  - Each partition ~100K SKUs × 200 bytes = 20 MB (small, many partitions OK)
- **Stock Movements:** Partitioned by `created_at` (monthly via pg_partman)
  - Time-series pattern: recent months hot, older cold
  - Enables partition dropping for retention (7 years = 84 partitions)
  - Indexes local to partition for performance

**ElastiCache Redis:**
- **Cluster Mode Enabled:** 6 shards, hash slots distributed by `sku_id`
- **Availability Hash:** Key `avail:{sku_id}` → single slot per SKU
- **Reservation Keys:** Key `res:{reservation_id}` → distributed by reservation ID

**MSK (Kafka):**
- **Topic:** `inventory.movements` (84 partitions, one per month for ordering)
- **Key:** `sku_id` for per-SKU ordering, or `warehouse_id` for per-warehouse
- **Retention:** 7 years (tiered to S3 via Kafka Connect)

### Data Lifecycle
- **Active Reservations:** TTL-based expiry (15 min), cleaned by background job + DB constraint
- **Stock Movements:** Hot (Aurora) 90 days → Warm (S3 Parquet) 2 years → Cold (Glacier) 7 years
- **Transitions:** Automated via pg_partman (Aurora) + S3 Lifecycle + Kafka Connect
- **Low-Stock Alerts:** Auto-resolve when stock > reorder_point + hysteresis (10%)

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph Clients
        ECOM[E-commerce Services]
        WH[Warehouse Ops]
        TRANS[Transfer Service]
        ALERT[Alerting System]
        AUDIT[Audit/Compliance]
    end

    subgraph Edge
        DNS[DNS / Route 53]
        CDN[CDN / CloudFront]
        GW[API Gateway]
        AUTH[Auth / Rate Limit]
    end

    subgraph Sync API Layer
        RES_API[Reservation Service]
        ADJ_API[Adjustment Service]
        XFER_API[Transfer Service]
        AVAIL_API[Availability Service]
        ALERT_API[Alert Service]
        AUDIT_API[Audit Service]
    end

    subgraph Async Processing
        KAFKA[Message Broker / Kafka]
        RES_WORKER[Reservation Worker]
        XFER_WORKER[Transfer Worker]
        ALERT_WORKER[Alert Worker]
        AUDIT_WORKER[Audit Worker]
        EXPIRY_WORKER[Expiry Worker]
    end

    subgraph Data Layer
        PG[(Aurora PostgreSQL\nStock, Reservations, Transfers)]
        REDIS[(Redis Cluster\nAvailability Cache)]
        DDB[(DynamoDB\nAlerts)]
        S3[(S3 / Glacier\nAudit Archive)]
        OS[(OpenSearch\nAudit Search)]
    end

    subgraph Observability
        CW[CloudWatch Metrics]
        XRAY[X-Ray Tracing]
        LOGS[CloudWatch Logs]
        ALERTS[AlertManager]
    end

    Clients --> DNS
    DNS --> CDN
    CDN --> GW
    GW --> AUTH
    AUTH --> RES_API
    AUTH --> ADJ_API
    AUTH --> XFER_API
    AUTH --> AVAIL_API
    AUTH --> ALERT_API
    AUTH --> AUDIT_API

    RES_API --> PG
    RES_API --> REDIS
    RES_API --> KAFKA
    ADJ_API --> PG
    ADJ_API --> REDIS
    ADJ_API --> KAFKA
    XFER_API --> PG
    XFER_API --> KAFKA
    AVAIL_API --> REDIS
    AVAIL_API --> PG
    ALERT_API --> DDB
    ALERT_API --> KAFKA
    AUDIT_API --> OS
    AUDIT_API --> S3

    KAFKA --> RES_WORKER
    KAFKA --> XFER_WORKER
    KAFKA --> ALERT_WORKER
    KAFKA --> AUDIT_WORKER
    KAFKA --> EXPIRY_WORKER

    RES_WORKER --> PG
    RES_WORKER --> REDIS
    XFER_WORKER --> PG
    XFER_WORKER --> REDIS
    ALERT_WORKER --> DDB
    AUDIT_WORKER --> S3
    AUDIT_WORKER --> OS
    EXPIRY_WORKER --> PG
    EXPIRY_WORKER --> REDIS

    PG -.->|CDC| KAFKA
    RES_API -.->|Metrics| CW
    ADJ_API -.->|Metrics| CW
    XFER_API -.->|Metrics| CW
    AVAIL_API -.->|Metrics| CW
    KAFKA -.->|Metrics| CW
    PG -.->|Metrics| CW
    REDIS -.->|Metrics| CW
```

### AWS-Specific Architecture Diagram

```mermaid
graph TB
    subgraph ClientLayer[Clients]
        ECOM[E-commerce Services]
        WH[Warehouse Ops]
        TRANS[Transfer Service]
        ALERT[Alerting System]
        AUDIT[Audit/Compliance]
    end

    subgraph EdgeLayer[Edge & Ingress]
        RT53[Route 53]
        CF[CloudFront CDN]
        APIGW[API Gateway REST/HTTP]
        WAF[AWS WAF]
        AUTH[Lambda Authorizer + Cognito]
        RL[API Gateway Rate Limiting]
    end

    subgraph SyncServices[Synchronous Services - Lambda]
        RES_L[Reservation Lambda]
        ADJ_L[Adjustment Lambda]
        XFER_L[Transfer Lambda]
        AVAIL_L[Availability Lambda]
        ALERT_L[Alert Lambda]
        AUDIT_L[Audit Lambda]
    end

    subgraph AsyncProcessing[Asynchronous Processing]
        MSK[MSK Kafka Cluster]
        RES_W[Reservation Worker Lambda]
        XFER_W[Transfer Worker Lambda]
        ALERT_W[Alert Worker Lambda]
        AUDIT_W[Audit Worker Lambda]
        EXPIRY_W[Expiry Worker Lambda]
        DLQ[SQS Dead Letter Queues]
    end

    subgraph DataLayer[Data Layer]
        AURORA[(Aurora PostgreSQL\nMulti-AZ, Read Replicas)]
        REDIS[(ElastiCache Redis\nCluster Mode)]
        DDB[(DynamoDB\nOn-Demand)]
        S3_HOT[(S3 Standard\nRecent Audit)]
        S3_COLD[(S3 Glacier IR\nArchive Audit)]
        OS[(OpenSearch Service\nAudit Search)]
    end

    subgraph ObservabilityLayer[Observability]
        CW[CloudWatch Metrics & Dashboards]
        XRAY[AWS X-Ray]
        LOGS[CloudWatch Logs Insights]
        EVD[EventBridge Rules]
        SNS[SNS Alert Topics]
        PAGER[PagerDuty / OpsGenie]
    end

    subgraph SecurityLayer[Security & Compliance]
        KMS[KMS Encryption Keys]
        SM[Secrets Manager]
        CT[CloudTrail]
        CFG[AWS Config]
    end

    ClientLayer --> RT53
    RT53 --> CF
    CF --> APIGW
    APIGW --> WAF
    WAF --> AUTH
    AUTH --> RL
    RL --> RES_L
    RL --> ADJ_L
    RL --> XFER_L
    RL --> AVAIL_L
    RL --> ALERT_L
    RL --> AUDIT_L

    RES_L --> AURORA
    RES_L --> REDIS
    RES_L --> MSK
    ADJ_L --> AURORA
    ADJ_L --> REDIS
    ADJ_L --> MSK
    XFER_L --> AURORA
    XFER_L --> MSK
    AVAIL_L --> REDIS
    AVAIL_L --> AURORA
    ALERT_L --> DDB
    ALERT_L --> MSK
    AUDIT_L --> OS
    AUDIT_L --> S3_HOT

    MSK --> RES_W
    MSK --> XFER_W
    MSK --> ALERT_W
    MSK --> AUDIT_W
    MSK --> EXPIRY_W

    RES_W --> AURORA
    RES_W --> REDIS
    XFER_W --> AURORA
    XFER_W --> REDIS
    ALERT_W --> DDB
    AUDIT_W --> S3_HOT
    AUDIT_W --> OS
    EXPIRY_W --> AURORA
    EXPIRY_W --> REDIS

    RES_W -.->|Failed| DLQ
    XFER_W -.->|Failed| DLQ
    ALERT_W -.->|Failed| DLQ
    AUDIT_W -.->|Failed| DLQ

    AURORA -.->|CDC via DMS| MSK
    S3_HOT -->|Lifecycle| S3_COLD

    SyncServices -.->|Metrics| CW
    AsyncProcessing -.->|Metrics| CW
    DataLayer -.->|Metrics| CW
    APIGW -.->|Metrics| CW
    MSK -.->|Metrics| CW

    SyncServices -.->|Traces| XRAY
    AsyncProcessing -.->|Traces| XRAY

    SyncServices -.->|Logs| LOGS
    AsyncProcessing -.->|Logs| LOGS

    CW -->|Alarms| EVD
    EVD --> SNS
    SNS --> PAGER

    DataLayer -.->|Encryption| KMS
    SyncServices -.->|Secrets| SM
    APIGW -.->|Audit| CT
    DataLayer -.->|Compliance| CFG
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|---------------|------------|
| **API Gateway** | TLS termination, auth, rate limiting, routing, request validation | API Gateway HTTP API + Lambda Authorizer |
| **Reservation Lambda** | Reserve/release stock, validate availability, emit events | Lambda (Node.js/Python), 256MB, 30s timeout |
| **Adjustment Lambda** | Process receipts, returns, damages, cycle counts | Lambda, 256MB, 30s timeout |
| **Transfer Lambda** | Initiate transfers, manage saga state machine | Lambda, 512MB, 60s timeout |
| **Availability Lambda** | Serve cached availability, fallback to DB | Lambda, 128MB, 10s timeout |
| **Alert Lambda** | Evaluate thresholds, create/resolve alerts | Lambda, 128MB, 10s timeout |
| **Audit Lambda** | Query OpenSearch/S3 for compliance reports | Lambda, 512MB, 60s timeout |
| **MSK Kafka** | Event backbone for async processing, audit, CDC | MSK Provisioned, 3 AZs, 84 partitions |
| **Reservation Worker** | Auto-release expired reservations, handle retries | Lambda (Event Source Mapping), batch size 100 |
| **Transfer Worker** | Execute transfer steps (source reserve → dest receive → confirm) | Lambda, Step Functions for orchestration |
| **Alert Worker** | Evaluate low-stock, send notifications via SNS | Lambda, scheduled (EventBridge) |
| **Audit Worker** | Stream movements to S3 (Parquet) and OpenSearch | Lambda + Kafka Connect S3 Sink + OpenSearch Sink |
| **Expiry Worker** | Scan and expire reservations (backup to TTL index) | Lambda, scheduled every minute |
| **Aurora PostgreSQL** | Source of truth for stock, reservations, transfers | Aurora PostgreSQL 15, Multi-AZ, 2 read replicas |
| **ElastiCache Redis** | Availability cache, reservation lookups, version cache | Redis 7 Cluster Mode, 6 shards, Multi-AZ |
| **DynamoDB** | Low-stock alerts, idempotency keys (optional) | On-demand, TTL, GSI for queries |
| **S3 + Glacier** | Audit log archive, compliance exports | S3 Standard → IA → Glacier IR lifecycle |
| **OpenSearch** | Full-text audit search, compliance dashboards | OpenSearch 2.x, 3 data nodes, dedicated masters |

### Communication Patterns

| Interaction | Pattern | Protocol | Reason |
|-------------|---------|----------|--------|
| Client → API | Synchronous | HTTPS/REST | Low latency, immediate response needed |
| Reserve/Adjust → DB | Synchronous | PostgreSQL Protocol | Strong consistency, ACID |
| Reserve/Adjust → Cache | Synchronous | Redis Protocol | Sub-ms invalidation |
| Services → Kafka | Asynchronous | Kafka Producer API | Decouple, durability, replay |
| Kafka → Workers | Asynchronous | Kafka Consumer Groups | Parallel processing, ordering per partition |
| Transfer Saga | Orchestrated | Step Functions | Visual workflow, retry, timeout, compensation |
| CDC (Aurora → Kafka) | Asynchronous | DMS / pgoutput | Capture all changes for audit |
| Cache Invalidation | Pub/Sub | Redis Pub/Sub | Real-time cache updates across nodes |

### Request/Data Flows

#### Flow 1: Reserve Stock (Synchronous, Strong Consistency)
```
1. Client → API Gateway → Reservation Lambda
2. Lambda: Validate idempotency key (DynamoDB/Redis)
3. Lambda: BEGIN TRANSACTION (Aurora)
4. Lambda: SELECT * FROM stock_levels WHERE warehouse_id=? AND sku_id=? FOR UPDATE
5. Lambda: CHECK available >= requested_qty
6. Lambda: UPDATE stock_levels SET reserved = reserved + qty, version = version + 1
7. Lambda: INSERT INTO reservations (..., status='ACTIVE', expires_at=now()+TTL)
8. Lambda: INSERT INTO stock_movements (..., movement_type='RESERVE', qty=-requested_qty)
9. Lambda: COMMIT
10. Lambda: PUBLISH "StockReserved" event to Kafka (via outbox table + relay)
11. Lambda: INVALIDATE Redis cache for SKU (PUBLISH on invalidation channel)
12. Lambda → Client: 201 Created with reservation_id
```

#### Flow 2: Auto-Release Expired Reservation (Asynchronous)
```
1. EventBridge (cron 1/min) → Expiry Worker Lambda
2. Worker: SELECT reservation_id FROM reservations WHERE status='ACTIVE' AND expires_at < now() LIMIT 1000
3. For each reservation (parallel batches):
   a. BEGIN TRANSACTION
   b. UPDATE reservations SET status='EXPIRED', released_at=now() WHERE reservation_id=? AND status='ACTIVE'
   c. UPDATE stock_levels SET reserved = reserved - qty, version = version + 1 WHERE warehouse_id=? AND sku_id=?
   d. INSERT INTO stock_movements (..., movement_type='RELEASE', qty=+reserved_qty)
   e. COMMIT
   f. PUBLISH "StockReleased" event to Kafka
   g. INVALIDATE Redis cache for SKU
```

#### Flow 3: Inter-Warehouse Transfer (Saga via Step Functions)
```
1. Client → Transfer Lambda → CREATE transfer record (status=PENDING)
2. Step Functions: Start execution with transfer_id
3. Step 1 (Source Reserve):
   - Lambda: Reserve qty at source warehouse (same as Flow 1)
   - On success: UPDATE transfer SET status='SOURCE_RESERVED', source_reservation_id=?
   - On failure: UPDATE transfer SET status='FAILED', failure_reason=?
4. Step 2 (In Transit):
   - Wait for warehouse confirmation (human or system)
   - UPDATE transfer SET status='IN_TRANSIT', expected_arrival_at=?
5. Step 3 (Destination Receive):
   - Lambda: Adjust stock at dest (RECEIPT adjustment)
   - UPDATE transfer SET status='DEST_RECEIVED', dest_reservation_id=?
6. Step 4 (Confirm):
   - Lambda: Confirm source reservation (status=CONFIRMED)
   - UPDATE transfer SET status='CONFIRMED', confirmed_at=now()
7. Compensation (any step fails):
   - If Step 1 fails: Done (no reservation made)
   - If Step 3 fails: Release source reservation (compensate)
   - If Step 4 fails: Retry confirm (idempotent)
```

#### Flow 4: Availability Query (Read Path)
```
1. Client → API Gateway → Availability Lambda
2. Lambda: CHECK Redis HGETALL "avail:{sku_id}"
3. If HIT: Return cached data (with as_of timestamp)
4. If MISS:
   a. Lambda: SELECT warehouse_id, available FROM stock_levels WHERE sku_id=? AND available > 0
   b. Lambda: HSET "avail:{sku_id}" mapping, EXPIRE 30s
   c. Return data
```

### Technology Choices Justification

| Choice | Alternatives Considered | Why Selected |
|--------|------------------------|--------------|
| **Aurora PostgreSQL** | MySQL, DynamoDB, CockroachDB | ACID, row locks, `FOR UPDATE`, mature tooling, read replicas, partitioning |
| **ElastiCache Redis** | Memcached, DynamoDB DAX | Data structures (Hash, Sorted Set), Pub/Sub, Cluster Mode, TTL, Lua scripts |
| **MSK Kafka** | SQS/SNS, Kinesis, EventBridge | Ordering per partition, replay, retention, exactly-once semantics, ecosystem |
| **Lambda** | ECS Fargate, EC2 ASG | Scale-to-zero, per-request billing, native AWS integration, cold start acceptable |
| **Step Functions** | Custom orchestrator, Temporal | Visual, built-in retry/timeout, integrates with Lambda, pay-per-transition |
| **OpenSearch** | Athena, Redshift | Full-text search, real-time indexing, dashboards, compliance queries |
| **S3 + Glacier** | EFS, FSx | Cost-effective tiered storage, durability, compliance (WORM via Object Lock) |

## 7. Deep Dives & Critical Workflows

### Core Workflow: Reserve Stock (Detailed)

```mermaid
sequenceDiagram
    participant Client
    participant APIGW as API Gateway
    participant Auth as Lambda Authorizer
    participant ResLambda as Reservation Lambda
    participant Aurora as Aurora PostgreSQL
    participant Redis as ElastiCache Redis
    participant Kafka as MSK
    participant Outbox as Outbox Relay

    Client->>APIGW: POST /reservations (Idempotency-Key)
    APIGW->>Auth: Validate JWT, check scopes
    Auth-->>APIGW: Allow + claims
    APIGW->>ResLambda: Invoke (payload + headers)
    
    ResLambda->>Redis: GET idempotency:{key}
    alt Key exists with result
        Redis-->>ResLambda: Cached response
        ResLambda-->>APIGW: Return cached 201
    else Key not found or in-progress
        ResLambda->>Redis: SET idempotency:{key} "IN_PROGRESS" NX EX 30
        alt Lock acquired
            ResLambda->>Aurora: BEGIN
            ResLambda->>Aurora: SELECT ... FOR UPDATE (stock_levels)
            Aurora-->>ResLambda: Row locked, current state
            ResLambda->>ResLambda: Check available >= qty
            alt Sufficient stock
                ResLambda->>Aurora: UPDATE stock_levels (reserved+=qty, version++)
                ResLambda->>Aurora: INSERT reservations (ACTIVE, expires_at)
                ResLambda->>Aurora: INSERT stock_movements (RESERVE, -qty)
                ResLambda->>Aurora: INSERT outbox (event: StockReserved)
                ResLambda->>Aurora: COMMIT
                ResLambda->>Redis: SET idempotency:{key} result EX 86400
                ResLambda->>Redis: PUBLISH invalidate:avail:{sku_id} ""
                ResLambda-->>APIGW: 201 Created
            else Insufficient stock
                ResLambda->>Aurora: ROLLBACK
                ResLambda->>Redis: DEL idempotency:{key}
                ResLambda-->>APIGW: 409 Insufficient Stock
            end
        else Lock not acquired (duplicate in-flight)
            ResLambda-->>APIGW: 409 Conflict (retry-after)
        end
    end
    
    Note over Outbox,Kafka: Outbox Relay (CDC or polling) publishes to Kafka
    Outbox->>Kafka: StockReserved event
    Kafka->>AuditWorker: Consume for audit indexing
    Kafka->>AlertWorker: Consume for threshold check
```

**Key Design Decisions in Reserve Flow:**
1. **`SELECT ... FOR UPDATE`** — Pessimistic locking on the hot stock row. Since conflicts are frequent (popular SKUs), optimistic locking would cause excessive retries. Lock held only for the transaction duration (~5-10ms).
2. **Idempotency Key in Redis** — Fast path for duplicate detection before DB. `SET NX` with 30s TTL handles in-flight duplicates. Result cached for 24h.
3. **Outbox Pattern** — Event published in same transaction as stock change. Relay (CDC via DMS or polling) guarantees at-least-once delivery to Kafka.
4. **Cache Invalidation via Pub/Sub** — Redis `PUBLISH` on `invalidate:avail:{sku}` channel. All Availability Lambda instances subscribe and `DEL` the key locally. Eventual consistency <100ms.
5. **Version Column** — Optimistic lock for adjustment/transfer flows that don't use `FOR UPDATE` (e.g., transfer destination receive).

### Concurrency Handling

**Reservation vs Adjustment Conflict:**
- **Reserve** uses `SELECT FOR UPDATE` → exclusive lock
- **Adjustment** (receipt/return/damage) uses `UPDATE ... SET on_hand = on_hand + qty, version = version + 1 WHERE version = expected_version` (optimistic)
- **Conflict Resolution:** If adjustment's optimistic lock fails (version mismatch), retry with fresh version (max 3 retries). Adjustments are lower frequency than reservations, so retries are rare.

**Transfer Saga Concurrency:**
- Source reservation holds stock via `reserved` column (same as order reservation)
- Destination receive uses optimistic lock on `stock_levels.version`
- Transfer record in `transfers` table acts as coordination point (single writer per transfer via `transfer_id`)

**High-Contention SKU (Flash Sale):**
- **Problem:** 10K req/sec for single SKU, `FOR UPDATE` serializes → latency spike
- **Solution:** 
  1. **Redis-based token bucket** per SKU: Pre-allocate "reservation slots" in Redis, decrement atomically via Lua. Only successful slots proceed to DB.
  2. **Queue-based leveling:** Push reserve requests to Kafka, workers process at DB's sustainable rate (~2K/sec), clients poll for result.
  3. **Read replica for availability:** Availability reads go to Aurora read replica, not primary.

### Consistency Model

| Operation | Consistency | Mechanism |
|-----------|-------------|-----------|
| **Reserve/Release** | **Strong (Linearizable)** | `SELECT FOR UPDATE` on primary, synchronous commit |
| **Adjustment** | **Strong** | Optimistic lock + retry, synchronous commit |
| **Transfer Steps** | **Strong per step** | Each step is a strong-consistency transaction |
| **Transfer Overall** | **Eventual (Saga)** | Intermediate states visible (PENDING, IN_TRANSIT) |
| **Availability Read** | **Eventual (Bounded Staleness)** | Redis cache TTL 30s, read-your-writes via invalidation |
| **Audit Query** | **Eventual** | Kafka → OpenSearch/S3 lag < 5s typically |

**Read-Your-Writes Guarantee for Reservations:**
- After successful reserve, client gets `reservation_id` immediately
- Subsequent availability query for same SKU: Lambda checks Redis first; if miss, queries DB (which has the committed reservation)
- Cache invalidation published synchronously after commit → other nodes invalidate within ~10ms

### Caching Strategy

| Cache | Key Pattern | TTL | Invalidation | Consistency Impact |
|-------|-------------|-----|--------------|-------------------|
| **Availability** | `avail:{sku_id}` (Hash) | 30s | Pub/Sub on stock change | Bounded staleness ≤30s; read-your-writes via sync invalidation |
| **Reservation Lookup** | `res:{reservation_id}` | TTL+60s | Auto-expiry | Strong (written on create, deleted on release) |
| **Stock Version** | `stock:ver:{wh}:{sku}` | 60s | Pub/Sub on version change | Optimistic lock validation cache |
| **Idempotency Result** | `idem:{key}` | 24h | None (immutable) | Exact result replay |
| **Low-Stock Alert** | `alert:{sku}:{wh}` | 24h | Explicit on resolve | Eventual (alert evaluation async) |

**Cache Stampede Protection:**
- **Availability Cache:** On miss, only one Lambda rebuilds (Redis `SET NX` lock with 5s TTL). Others wait and retry.
- **Version Cache:** Not rebuilt on miss; fallback to DB read.

### Asynchronous Processing

**Kafka Topic Design:**
```
Topic: inventory.movements (84 partitions, monthly)
Key: sku_id (ensures per-SKU ordering)
Retention: 7 years (tiered to S3)
Schema: Avro (Schema Registry)

Topic: inventory.transfers (12 partitions)
Key: transfer_id
Retention: 90 days

Topic: inventory.alerts (6 partitions)
Key: sku_id
Retention: 30 days
```

**Consumer Groups:**
- `audit-worker`: Consumes `inventory.movements` → OpenSearch + S3
- `alert-worker`: Consumes `inventory.movements` + `inventory.alerts` → DynamoDB alerts
- `expiry-worker`: Consumes `inventory.movements` (RESERVE events) → schedules TTL check (backup)
- `transfer-worker`: Consumes `inventory.transfers` → Step Functions invocation

**Delivery Guarantees:**
- **At-least-once** (Kafka default)
- **Idempotent Consumers:** Each movement has unique `movement_id` (BIGSERIAL). Consumers track processed IDs in DynamoDB (TTL 7 days) or use Kafka offset commit + transactional outbox.
- **Ordering:** Per-SKU ordering guaranteed by `sku_id` partition key.

**Dead Letter Queues:**
- Each consumer group has DLQ (SQS) for messages failing >3 retries
- DLQ messages → CloudWatch Alarm → PagerDuty → Manual replay after fix

### Failure Scenarios & Recovery

| Failure | Detection | Recovery | RTO | RPO |
|---------|-----------|----------|-----|-----|
| **Aurora Primary AZ Failure** | Health checks, CloudWatch | Auto-failover to standby (Multi-AZ) | <60s | 0 (synchronous replication) |
| **Aurora Read Replica Lag** | ReplicaLag metric > 30s | Route reads to primary, add replica | <5min | N/A (read-only) |
| **Redis Node Failure** | ElastiCache auto-failover | Replica promoted, clients retry | <30s | Cache miss (rebuild from DB) |
| **Redis Cluster Split-Brain** | Cluster health checks | Manual intervention, rebuild from DB | <30min | Cache miss |
| **Kafka Broker Failure** | ISR shrink, UnderReplicatedPartitions | ISR reassignment, replica promotion | <5min | 0 (acks=all, min.insync.replicas=2) |
| **Lambda Throttling** | Throttles metric, Queue depth | Increase concurrency limit, reserve concurrency | <1min | Queue backlog (retry) |
| **Reservation Auto-Release Missed** | Expiry worker lag metric | Manual scan + release, alert | <15min | Reservations held longer |
| **Transfer Saga Stuck** | Step Functions execution history | Manual intervention via admin API | <1hr | Transfer delayed |
| **Audit Data Loss (Kafka→S3)** | S3 sink lag, OpenSearch lag | Replay from Kafka (retention 7yr) | <1hr | 0 (Kafka retention) |

### Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **Hot SKU Row Lock Contention** | p99 reserve latency >100ms, high `lock_wait` | Redis token bucket pre-filter; queue-based leveling; shard hot SKU logically |
| **Aurora Write Throughput** | CPU >70%, commit latency high | Batch adjustments; async commit for non-critical; read replicas for availability |
| **Redis Memory Pressure** | Eviction rate >0, OOM | Increase shards; reduce TTL; compress values (protobuf) |
| **Kafka Consumer Lag** | `consumer-lag` >10K, alert lag | Scale consumer Lambda concurrency; add partitions; optimize processing |
| **Availability Cache Miss Storm** | Cold start, cache flush | Staggered TTL (random 25-35s); pre-warm on deploy; request coalescing |
| **Audit Export Timeout** | Large date range queries | Async export to S3 + presigned URL; Athena for ad-hoc |

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Component | Scaling Mechanism | Trigger |
|-----------|-------------------|---------|
| **API Gateway** | Managed, automatic | Request volume |
| **Lambda (Sync)** | Concurrent executions (default 1000, adjustable) | Concurrency metric, reserved concurrency for critical paths |
| **Lambda (Async Workers)** | Event Source Mapping batch size + parallelization factor | Kafka consumer lag, batch processing time |
| **Aurora Primary** | Vertical (instance class) → limited horizontal | CPU, connections, write throughput |
| **Aurora Read Replicas** | Add replicas (up to 15) | Read replica lag, CPU, connections |
| **Aurora Partitioning** | Add partitions (warehouse_id) | Data size per partition >10GB |
| **ElastiCache Redis** | Add shards (online resharding) | Memory >70%, CPU >60%, key distribution skew |
| **MSK Kafka** | Add partitions (requires topic recreation) | Consumer lag, producer throughput |
| **MSK Brokers** | Add brokers, rebalance partitions | Disk >70%, CPU >60%, network |
| **OpenSearch** | Add data nodes, increase instance size | JVM heap >75%, query latency, disk |
| **DynamoDB** | On-demand (automatic) | Request rate |

### Load Balancing
- **API Gateway:** Built-in load balancing across Lambda invocations
- **Aurora:** Reader endpoint load balances across read replicas
- **ElastiCache:** Client-side (Redis client) or proxy (Redis Cluster) routes to correct shard
- **MSK:** Producer partitions by key; consumers rebalance on group membership change

### Fault Tolerance
- **Multi-AZ Deployment:** All stateful services (Aurora, Redis, MSK, OpenSearch) deployed across 3 AZs
- **Retry with Exponential Backoff:** Lambda retries (max 2), Kafka consumer retries (max 3), SDK retries (standard)
- **Circuit Breaker:** Lambda → Redis/Aurora calls wrapped in circuit breaker (go-breaker / resilience4j)
- **Graceful Degradation:** 
  - Cache unavailable → Fallback to DB (with rate limit)
  - Kafka unavailable → Sync write to outbox table, relay catches up
  - OpenSearch unavailable → Audit writes to S3 only, index later

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 1 hour | Multi-AZ, automated failover, IaC (CDK/Terraform) for region rebuild |
| **RPO (Recovery Point Objective)** | 0 (sync) / < 5 min (async) | Aurora sync replication; Kafka acks=all; S3 cross-region replication |
| **Backup** | Daily snapshots + continuous | Aurora: automated snapshots + point-in-time recovery (7 days); Redis: snapshots; DynamoDB: PITR |
| **Cross-Region DR** | Active-passive (warm standby) | Aurora Global Database (secondary region); MSK mirror maker; S3 CRR; Lambda@Edge for DNS failover |
| **Chaos Engineering** | Monthly | AWS Fault Injection Simulator: AZ failure, latency injection, throttle |

### Performance Optimization
- **Connection Pooling:** RDS Proxy for Aurora (reduces connection overhead, handles failover)
- **Prepared Statements:** All SQL uses parameterized queries (prevents plan cache pollution)
- **Batch Processing:** Adjustment/transfer workers batch DB writes (100-500 rows/transaction)
- **Async Commit:** For non-critical adjustments (e.g., cycle count), use `COMMIT` async via `pg_sleep(0)` + application-level acknowledgment
- **Compression:** Kafka messages (Snappy), S3 Parquet (ZSTD), Redis values (protobuf + gzip for large)
- **Indexing:** Partial indexes (`WHERE available > 0`), covering indexes for common queries
- **Query Optimization:** `EXPLAIN ANALYZE` on all critical paths; avoid N+1 in availability batch API

## 9. Security & Data Protection

### Authentication
- **API Gateway + Lambda Authorizer:** Validates JWT (RS256) issued by Cognito or external IdP
- **Token Claims:** `sub` (client_id), `scope` (inventory:read/write/admin/audit), `exp`, `iat`
- **Mutual TLS:** Optional for B2B partners (API Gateway custom domain + ACM)

### Authorization
| Scope | Permissions |
|-------|-------------|
| `inventory:read` | Availability queries, reservation status, audit read |
| `inventory:write` | Reserve, release, adjust, transfer initiate |
| `inventory:admin` | SKU/warehouse CRUD, threshold config, manual release |
| `inventory:audit` | Audit export, compliance reports, full history |

- **Resource-Level:** Warehouse-scoped policies via IAM conditions (future enhancement)

### Data Encryption
| State | Mechanism | Key Management |
|-------|-----------|----------------|
| **In Transit** | TLS 1.2+ (API Gateway, Aurora, Redis, MSK, OpenSearch) | ACM / AWS managed |
| **At Rest (Aurora)** | AES-256 | KMS CMK (customer managed), annual rotation |
| **At Rest (Redis)** | AES-256 | KMS CMK, in-transit encryption enabled |
| **At Rest (MSK)** | AES-256 | KMS CMK, encryption at rest enabled |
| **At Rest (S3)** | SSE-KMS (hot), SSE-S3 (cold) | KMS CMK, bucket keys |
| **At Rest (OpenSearch)** | AES-256 | KMS CMK, encryption at rest |
| **At Rest (DynamoDB)** | AES-256 | AWS owned key (default) or KMS CMK |

### PII / Sensitive Data
- **No PII in Inventory System:** Only SKU, warehouse, quantities, references (order IDs)
- **Actor IDs:** Pseudonymized (service names, user IDs hashed)
- **Reference IDs:** Order IDs, PO IDs — treated as operational data, not PII
- **Data Minimization:** Audit logs exclude payment info, customer details

### Abuse Prevention
- **Rate Limiting:** API Gateway usage plans (10K req/min per client, burst 20K)
- **WAF Rules:** SQL injection, XSS, known bad IPs, geo-blocking
- **Idempotency Enforcement:** Prevents duplicate charge/reserve via replay
- **Quota Enforcement:** Per-SKU reservation limits (configurable, e.g., max 10 per customer)
- **Anomaly Detection:** CloudWatch Metric Math on reservation rate per SKU/client

### Audit Logging
- **CloudTrail:** All API Gateway, Lambda, Aurora, S3, KMS, IAM actions
- **Application Audit:** `stock_movements` table (immutable, append-only)
- **Tamper Evidence:** 
  - Aurora: `pg_audit` extension logs all DML
  - S3: Object Lock (WORM) for compliance archive
  - Kafka: Immutable log, retention 7 years
- **Access Logging:** ALB/CloudFront access logs → S3 → Athena for analysis

## 10. Observability & Operations

### Metrics (CloudWatch + Prometheus/Grafana)

| Category | Key Metrics | Alert Threshold |
|----------|-------------|-----------------|
| **Availability** | `ReservationSuccessRate`, `AdjustmentSuccessRate`, `AvailabilityCacheHitRate` | <99.9%, <99.9%, <95% |
| **Latency** | `ReservationP99`, `AvailabilityP99`, `TransferStepDuration` | >50ms, >100ms, >30s |
| **Throughput** | `ReservationsPerSec`, `AdjustmentsPerSec`, `AvailabilityReadsPerSec` | >15K (capacity), >2K, >75K |
| **Queue Health** | `KafkaConsumerLag`, `SQSDLQSize`, `StepFunctionsExecutionTime` | >10K, >0, >5min |
| **Data Layer** | `AuroraCPU`, `AuroraConnections`, `RedisMemory`, `RedisCPU`, `MSKDiskUsage` | >70%, >80%, >75%, >60%, >70% |
| **Business** | `LowStockAlertCount`, `TransferStuckCount`, `OversellAttempts` | >100, >10, >0 |

### Logging
- **Structured JSON Logs:** All Lambdas log JSON with fields: `timestamp`, `level`, `trace_id`, `span_id`, `service`, `operation`, `sku_id`, `warehouse_id`, `duration_ms`, `error`
- **Correlation IDs:** `X-Amzn-Trace-Id` propagated via X-Ray; passed in Kafka headers
- **Log Levels:** ERROR (failures), WARN (retries, fallbacks), INFO (key transitions), DEBUG (payload - sampled)
- **Retention:** CloudWatch Logs: 30 days hot, 1 year archive (S3)

### Distributed Tracing (AWS X-Ray)
- **Instrumentation:** AWS SDK auto-instrumentation + manual subsegments for business logic
- **Trace Context:** Propagated via HTTP headers (sync) and Kafka headers (async)
- **Key Spans:** 
  - `ReservationHandler` → `DB:Reserve` → `Cache:Invalidate` → `Kafka:Publish`
  - `TransferSaga` → `Step:SourceReserve` → `Step:DestReceive` → `Step:Confirm`
- **Sampling:** 10% default, 100% for errors, 100% for `inventory:admin` scope

### Alerting
| Alert | Condition | Severity | Notification |
|-------|-----------|----------|--------------|
| **ReservationHighLatency** | p99 > 100ms for 5min | Critical | PagerDuty |
| **ReservationFailureRate** | 5xx > 1% for 2min | Critical | PagerDuty |
| **CacheHitRateLow** | <90% for 10min | Warning | Slack |
| **KafkaConsumerLag** | >50K for 5min | Critical | PagerDuty |
| **AuroraStorageLow** | <20% free | Warning | Slack |
| **LowStockAlertSpike** | >50 new alerts in 5min | Warning | Slack + Email |
| **TransferStuck** | >5 transfers in PENDING >30min | Warning | PagerDuty |
| **DLQMessages** | >0 messages | Critical | PagerDuty |

### Operational Recovery
| Incident | Runbook |
|----------|---------|
| **Aurora Primary Failover** | 1. Verify failover complete (CloudWatch) 2. Check replica lag 3. Validate reservation success rate 4. If stuck: manual promote |
| **Redis Cache Miss Storm** | 1. Check Redis memory/CPU 2. Increase TTL temporarily 3. Pre-warm top 1000 SKUs 4. Rate-limit availability reads |
| **Kafka Consumer Lag** | 1. Check Lambda errors/throttles 2. Increase concurrency 3. Add partitions (if persistent) 4. Replay from offset if data loss |
| **Oversell Detected** | 1. Freeze SKU (admin API) 2. Audit recent reservations 3. Compensate: cancel orders, notify customers 4. Root cause: lock contention? cache stale? |
| **Transfer Stuck in IN_TRANSIT** | 1. Check warehouse system 2. Manual confirm/cancel via admin API 3. If lost: create reverse transfer |
| **Audit Export Failure** | 1. Check S3/OpenSearch health 2. Replay from Kafka offset 3. Manual Athena query as fallback |

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|------------------------|
| **Aurora PostgreSQL for Stock** | Strong consistency via `FOR UPDATE`, mature SQL, partitioning, read replicas | DynamoDB (conditional writes), CockroachDB (geo-distributed), MySQL |
| **Reservation = Decrement `reserved` Column** | Atomic with stock check, simple query, no separate reservation table join for availability | Separate reservation table with `SUM()` on read, Redis-only reservations |
| **Optimistic Lock for Adjustments** | Lower contention than `FOR UPDATE`; adjustments less frequent than reservations | Pessimistic lock (serializes with reservations), last-writer-wins (unsafe) |
| **Saga (Step Functions) for Transfers** | Visual workflow, built-in retry/timeout, compensation support, audit trail | Choreography (Kafka events), custom orchestrator, 2PC (not viable cross-warehouse) |
| **Redis Cache with 30s TTL + Pub/Sub Invalidation** | Bounded staleness, read-your-writes, simple, handles cache stampede | Write-through (slower writes), longer TTL (stale reads), no cache (DB overload) |
| **Outbox Pattern for Events** | Guarantees event publication with DB commit, no dual-write | Direct Kafka publish (risk of loss), CDC only (lag, no app-level events) |
| **Monthly Partitions for Audit** | Time-series access pattern, easy retention, partition pruning | Daily partitions (too many), no partitions (slow queries, hard retention) |
| **Lambda for Sync APIs** | Scale-to-zero, per-request cost, native integration, fast deploy | ECS Fargate (always warm, higher baseline cost), EC2 (ops burden) |
| **MSK over SQS/SNS** | Ordering per SKU, replay, retention, exactly-once, high throughput | SQS FIFO (lower throughput, no replay), Kinesis (shard management) |

### Alternatives Considered & Rejected

1. **DynamoDB for Stock Levels**
   - *Pros:* Infinite scale, single-digit ms, no schema migration
   - *Cons:* Conditional writes on `available` require read-modify-write (2 rounds), no `FOR UPDATE` equivalent, expensive at high write volume, no ad-hoc SQL for audit
   - *Verdict:* Rejected for core stock; used for alerts/idempotency where key-value fits

2. **Redis-Only Reservations (No DB Decrement)**
   - *Pros:* Extremely fast, natural TTL expiry
   - *Cons:* No durability (Redis crash = lost reservations), no strong consistency with adjustments, hard to audit, no SQL for reporting
   - *Verdict:* Rejected; Redis used as cache + token bucket for flash sales only

3. **Event Sourcing for Stock**
   - *Pros:* Complete history, replay, CQRS read models
   - *Cons:* Complexity, snapshot management, eventual consistency for current state, overkill for this domain
   - *Verdict:* Rejected; audit log + current state table is simpler and sufficient

4. **Two-Phase Commit for Transfers**
   - *Pros:* Atomic across warehouses
   - *Cons:* Blocking, coordinator failure = stuck locks, not supported across Aurora instances, low availability
   - *Verdict:* Rejected; Saga with compensation is standard for cross-service transactions

5. **Longer Cache TTL (5 min) for Availability**
   - *Pros:* Higher hit rate, less DB load
   - *Cons:* Oversell risk during high velocity; 30s bounds staleness to acceptable level
   - *Verdict:* 30s TTL + invalidation is the sweet spot

### Bottlenecks & Limitations

1. **Single Primary Writer (Aurora):** All stock mutations go to primary. Mitigation: Read replicas for availability; batch adjustments; future: shard by warehouse_id across clusters.
2. **Hot SKU Contention:** Popular SKU serializes on row lock. Mitigation: Redis token bucket; queue-based leveling; logical sharding (virtual warehouses).
3. **Cache Invalidation Latency:** Pub/Sub is fire-and-forget; rare missed invalidation → stale read up to 30s. Mitigation: Version cache check on reserve; client-side retry on conflict.
4. **Transfer Saga Duration:** Hours to days (physical movement). Mitigation: Async design, idempotent steps, human-in-the-loop for receive/confirm.
5. **Audit Query Performance:** 50TB over 7 years. Mitigation: Tiered storage (S3/Glacier), Athena for ad-hoc, OpenSearch for recent + full-text.

### Future Improvements

1. **Multi-Region Active-Active:** Aurora Global Database + bidirectional replication for <100ms failover; conflict resolution via last-writer-wins on `version` + application logic.
2. **Predictive Pre-positioning:** ML-based demand forecast → pre-transfer stock to regional warehouses.
3. **Real-Time Sync with WMS:** Bidirectional integration with warehouse management systems for pick/pack confirmation.
4. **GraphQL Federation:** Unified API gateway for inventory + catalog + pricing.
5. **Advanced Reservation Policies:** Priority lanes (VIP customers), bundle reservations, partial fulfillment.
6. **Cost Optimization:** Graviton-based Lambda/EC2, S3 Intelligent-Tiering, Aurora Serverless v2 for variable workloads.

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Aurora PostgreSQL as Source of Truth** — Strong consistency via `SELECT FOR UPDATE` on stock rows; reservations are just `reserved` column increments in the same transaction. No separate reservation table needed for the hot path.
2. **Saga (Step Functions) for Cross-Warehouse Transfers** — Each step is a local ACID transaction; compensation handles failures; state machine visible in `transfers` table.
3. **Redis Cache with 30s TTL + Pub/Sub Invalidation** — Bounded staleness for availability reads; read-your-writes via synchronous invalidation; cache stampede protection via `SET NX` rebuild lock.
4. **Outbox Pattern + MSK for Eventual Consistency** — Every stock change emits event in same DB transaction; relay publishes to Kafka; consumers (audit, alerts, expiry) process asynchronously with at-least-once + idempotency.
5. **Partitioning by Warehouse (Stock) + Time (Audit)** — Co-locates warehouse data for efficient operations; enables retention via partition dropping; scales to 500+ warehouses.

### Biggest Technical Challenges
1. **Hot SKU Contention** — 10K req/sec on single row. Solved by Redis token bucket pre-filter + queue-based leveling fallback.
2. **Distributed Transfer Consistency** — Physical goods movement takes hours; saga with compensation bridges the gap between digital reservation and physical receipt.
3. **Audit Scale (50TB/7yr)** — Tiered storage (Aurora → S3 → Glacier) + OpenSearch for search + Athena for analytics.
4. **Cache Consistency vs Performance** — 30s TTL + invalidation balances staleness bound with hit rate; version cache enables optimistic lock validation without DB round-trip.

### Key Trade-offs
| Sacrificed | Gained |
|------------|--------|
| **Cross-warehouse atomicity** (2PC) | **Availability & partition tolerance** (Saga) |
| **Strong consistency on availability reads** | **Sub-ms latency, 50K QPS** (Eventual cache) |
| **Single-region simplicity** | **Multi-AZ HA, cross-region DR ready** |
| **Operational complexity (Kafka, Step Functions, Redis Cluster)** | **Scalability, replayability, observability** |

### Potential Follow-up Questions
1. "How would you handle a flash sale with 100K req/sec for one SKU?" → Redis token bucket + queue leveling + logical sharding.
2. "What if the warehouse management system confirms receipt but the transfer saga times out?" → Idempotent confirm step; manual intervention via admin API; reconciliation job.
3. "How do you prevent oversell when cache invalidation is delayed?" → Version cache check on reserve; `FOR UPDATE` on DB is the ultimate guard; client retry on 409.
4. "Can you support reservation priorities (VIP vs regular)?" → Priority queue in Kafka; separate reservation pools in DB; weighted token bucket.
5. "How would you migrate from Aurora to a sharded architecture?" → Dual-write phase; warehouse-by-warehouse cutover; CDC for sync; read replicas during transition.