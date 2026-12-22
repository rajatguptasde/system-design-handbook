# System Design: E-commerce Marketplace

## 1. Problem Understanding

### Problem Statement
Design a multi-seller e-commerce marketplace (like Amazon, eBay, or Etsy) where sellers list products, buyers search and purchase items, and the platform handles payments, order fulfillment, reviews, and recommendations. The system must support millions of products, thousands of sellers, and high transaction volumes with strong consistency for inventory and payments.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Who are the actors?** | Buyers (browse, search, cart, checkout, orders), Sellers (list products, manage inventory, fulfill orders, view analytics), Platform Admins (moderation, disputes, payouts) |
| **What is the scale?** | 100M products, 1M active sellers, 50M DAU, 10M orders/day, 50K search QPS peak |
| **Geographic scope?** | Global, multi-region (US, EU, APAC) with data residency requirements |
| **Fulfillment model?** | Seller-fulfilled (FBM) and platform-fulfilled (FBA) both supported |
| **Payment model?** | Platform collects payment, holds in escrow, pays sellers after delivery confirmation (minus fees) |
| **Real-time requirements?** | Search results < 200ms, checkout < 500ms, inventory updates < 1s propagation |
| **Consistency needs?** | Strong consistency for inventory reservation and payments; eventual consistency for search index, reviews, recommendations |

### Scope & Assumptions
**In Scope:**
- Product catalog management (CRUD, variants, categories, attributes)
- Search & discovery (full-text, filters, facets, autocomplete, ranking)
- Shopping cart (persistent, cross-device, guest + authenticated)
- Checkout & payment (multi-seller cart split, escrow, payouts)
- Order management (state machine, fulfillment tracking, returns)
- Inventory management (reservation, multi-warehouse, oversell prevention)
- Seller portal (onboarding, listings, analytics, payouts)
- Reviews & ratings (moderation, helpfulness, seller feedback)
- Recommendations (personalized, collaborative + content-based)
- Notifications (email, push, SMS for order updates)

**Out of Scope:**
- Ad platform / sponsored products (separate system)
- Warehouse management system (WMS) internals
- Last-mile delivery routing
- Tax calculation engine (integrate third-party)
- Fraud detection ML pipeline (integrate as service)
- Loyalty / rewards program

### Actors / User Roles
| Role | Capabilities |
|------|--------------|
| **Buyer** | Browse, search, add to cart, checkout, track orders, leave reviews, manage addresses/payment methods |
| **Seller** | Onboard, create/edit listings, manage inventory/pricing, fulfill orders, view sales analytics, manage returns, receive payouts |
| **Platform Admin** | Moderate listings/reviews, handle disputes, manage seller tiers, configure fees/categories, view platform metrics |
| **Support Agent** | View order details, initiate refunds, contact buyers/sellers, escalate issues |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Sellers can create, update, delete product listings with variants, images, attributes | P0 |
| FR2 | Buyers can search products by keyword, category, price, brand, attributes, location | P0 |
| FR3 | Buyers can view product details, reviews, seller ratings, shipping estimates | P0 |
| FR4 | Buyers can add/remove/update items in a persistent cart (guest + authenticated) | P0 |
| FR5 | Buyers can checkout with multiple sellers' items in one order (split shipments) | P0 |
| FR6 | Platform processes payment, holds funds in escrow, releases to sellers post-delivery | P0 |
| FR7 | Inventory is reserved atomically at checkout; overselling prevented | P0 |
| FR8 | Orders transition through states: Created → Paid → Confirmed → Shipped → Delivered → Completed | P0 |
| FR9 | Sellers can print shipping labels, mark shipped, upload tracking | P0 |
| FR10 | Buyers can initiate returns/refunds; sellers approve/reject; platform mediates | P0 |
| FR11 | Buyers can leave reviews (1-5 stars, text, photos) on delivered orders | P1 |
| FR12 | Personalized recommendations on homepage, product pages, cart, email | P1 |
| FR13 | Autocomplete search suggestions with trending/personalized results | P1 |
| FR14 | Seller dashboard: sales, conversion, inventory health, payout schedule | P1 |
| FR15 | Notifications for order status, price drops, back-in-stock, promotions | P1 |
| FR16 | Multi-currency, multi-language, regional compliance (GDPR, CCPA) | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | Search latency (p99) | < 200ms |
| NFR2 | Checkout latency (p99) | < 500ms |
| NFR3 | Add-to-cart latency (p99) | < 100ms |
| NFR4 | Inventory update propagation | < 1s |
| NFR5 | Availability (search, browse) | 99.99% |
| NFR6 | Availability (checkout, payments) | 99.999% |
| NFR7 | Data durability (orders, payments, inventory) | 99.999999999% (11 9's) |
| NFR8 | Horizontal scalability | Linear scale to 10x peak |
| NFR9 | Multi-region active-active | RTO < 5min, RPO = 0 for payments |
| NFR10 | PCI DSS Level 1 compliance | Required |
| NFR11 | GDPR/CCPA data subject rights | Automated tooling |
| NFR12 | Audit logging for all financial transactions | Immutable, tamper-evident |

### Out of Scope
- Sponsored product ranking / ad auction
- Warehouse robotics / WMS internals
- Last-mile delivery route optimization
- Tax engine (integrate Avalara/Vertex)
- Fraud ML model training (consume scores via API)
- Loyalty points / rewards program

---

## 3. Capacity Estimation

### Assumptions (Labeled, Not Measured)
| Parameter | Value | Source |
|-----------|-------|--------|
| Registered users | 200M | Industry benchmark |
| Daily Active Users (DAU) | 50M | 25% of registered |
| Active sellers | 1M | Marketplace typical |
| Total products (SKUs) | 100M | Amazon-scale |
| Average product variants | 3 per product | Size, color, etc. |
| Orders per day | 10M | Peak day 30M |
| Average items per order | 2.5 | Industry data |
| Search queries per day | 5B | 100 per DAU |
| Peak search QPS | 100K | 10x average |
| Peak checkout QPS | 5K | 10M orders/day ÷ 86.4K × 10 |
| Product images per SKU | 5 avg | 3-8 typical |
| Average image size | 500 KB | Compressed WebP |
| Review rate | 5% of orders | 500K reviews/day |
| Cart abandonment rate | 70% | Industry average |
| Read/Write ratio (catalog) | 100:1 | Browse-heavy |
| Read/Write ratio (orders) | 10:1 | Status checks |
| Data retention (orders, payments) | 7 years | Compliance |
| Data retention (search logs) | 90 days | Analytics |

### Traffic Estimation
| Metric | Average | Peak (10x) |
|--------|---------|------------|
| Search QPS | 10,000 | 100,000 |
| Product detail QPS | 50,000 | 500,000 |
| Add-to-cart QPS | 5,000 | 50,000 |
| Checkout QPS | 500 | 5,000 |
| Order status QPS | 2,000 | 20,000 |
| Inventory update QPS | 1,000 | 10,000 |
| Review write QPS | 6 | 60 |

### Storage Estimation
| Entity | Count | Record Size | Total | Growth/Day |
|--------|-------|-------------|-------|------------|
| Products (base) | 100M | 2 KB | 200 GB | 50 GB |
| Product variants | 300M | 1 KB | 300 GB | 150 GB |
| Product images | 500M | 500 KB (S3) | 250 TB | 125 TB |
| Sellers | 1M | 5 KB | 5 GB | 100 MB |
| Carts (active) | 50M | 5 KB | 250 GB | — |
| Orders | 3.65B/yr | 2 KB | 7.3 TB/yr | 20 GB |
| Order items | 9B/yr | 1 KB | 9 TB/yr | 25 GB |
| Payments | 10M/day | 1 KB | 3.6 TB/yr | 10 GB |
| Inventory records | 500M | 500 B | 250 GB | 10 GB |
| Reviews | 1.8B/yr | 1 KB | 1.8 TB/yr | 5 GB |
| Search index (OpenSearch) | 300M docs | 3 KB | 900 GB | 150 GB |
| Recommendation embeddings | 200M users × 128-dim | 512 B | 100 GB | — |
| **Total (excl. images)** | | | **~25 TB/yr** | **~250 GB/day** |
| **Total (images in S3)** | | | **~250 TB/yr** | **~125 TB/day** |

### Bandwidth Estimation
| Direction | Average | Peak |
|-----------|---------|------|
| Ingress (writes, uploads) | 5 Gbps | 50 Gbps |
| Egress (reads, images, API) | 50 Gbps | 500 Gbps |
| CDN egress (images) | 200 Gbps | 2 Tbps |

### Key Observations
1. **Search is the highest QPS workload** (100K peak) → requires dedicated search cluster (OpenSearch) with read replicas and aggressive caching
2. **Images dominate storage** (250 TB/yr) → S3 + CloudFront CDN mandatory; metadata in DB only
3. **Inventory updates (10K peak QPS)** need low-latency atomic operations → Redis + conditional writes
4. **Orders/payments require strong consistency** → Aurora PostgreSQL with synchronous replication
5. **Cart is high-read, low-contention per key** → Redis Cluster with TTL, merge-on-login (Dynamo-style)
6. **Recommendations are batch-computed, low-latency serve** → Precomputed candidates + real-time ranking
7. **Multi-region active-active** for payments/orders → Aurora Global Database + DynamoDB Global Tables

---

## 4. API Design

### Authentication & Authorization
- **Buyers**: JWT (access token 15min, refresh token 30d) issued by Cognito; scopes: `cart:read`, `cart:write`, `orders:read`, `orders:write`, `reviews:write`
- **Sellers**: JWT + API keys for server-to-server; scopes: `listings:read`, `listings:write`, `inventory:read`, `inventory:write`, `orders:read`, `fulfillment:write`, `analytics:read`, `payouts:read`
- **Idempotency**: All mutating endpoints require `Idempotency-Key` header (UUID v4); server stores key → response mapping for 24h
- **Rate limiting**: Token bucket per user (buyer: 100 req/s burst 200; seller: 500 req/s burst 1000); stricter on checkout (10 req/s)

### Core Endpoints

#### Product Catalog (Seller-facing)
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/seller/listings` | Create listing (draft) |
| `GET` | `/api/v1/seller/listings` | List seller's listings (paginated, filterable) |
| `GET` | `/api/v1/seller/listings/{listingId}` | Get listing details |
| `PATCH` | `/api/v1/seller/listings/{listingId}` | Update listing (price, attrs, images) |
| `DELETE` | `/api/v1/seller/listings/{listingId}` | Delete listing (soft delete) |
| `POST` | `/api/v1/seller/listings/{listingId}/publish` | Publish draft → live |
| `POST` | `/api/v1/seller/listings/{listingId}/unpublish` | Unpublish live → draft |
| `POST` | `/api/v1/seller/listings/{listingId}/variants` | Add variant (SKU, price, attrs, inventory) |
| `PATCH` | `/api/v1/seller/variants/{variantId}` | Update variant |
| `POST` | `/api/v1/seller/listings/{listingId}/images` | Upload images (pre-signed S3 URLs) |

#### Search & Discovery (Buyer-facing)
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/search` | Full-text search with filters, facets, sorting, pagination |
| `GET` | `/api/v1/search/autocomplete` | Prefix suggestions (trending + personalized) |
| `GET` | `/api/v1/categories` | Category tree with counts |
| `GET` | `/api/v1/categories/{categoryId}/facets` | Available filters for category |
| `GET` | `/api/v1/products/{productId}` | Product detail (aggregated from catalog + inventory + reviews) |
| `GET` | `/api/v1/products/{productId}/variants` | Variant options with real-time availability |
| `GET` | `/api/v1/products/{productId}/reviews` | Paginated reviews with filters (rating, verified, photos) |
| `GET` | `/api/v1/products/{productId}/seller` | Seller info, ratings, policies |

#### Cart (Buyer-facing)
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/cart` | Get cart (items, prices, availability, estimated shipping/tax) |
| `POST` | `/api/v1/cart/items` | Add item (body: `{variantId, quantity, opId}`) |
| `PATCH` | `/api/v1/cart/items/{variantId}` | Update quantity (body: `{quantity, opId}`) |
| `DELETE` | `/api/v1/cart/items/{variantId}?opId=` | Remove item |
| `POST` | `/api/v1/cart/merge` | Merge guest cart into user cart (body: `{guestCartId}`) |
| `POST` | `/api/v1/cart/validate` | Pre-checkout validation (prices, stock, promotions) |

#### Checkout & Orders (Buyer-facing)
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/checkout` | Initiate checkout (body: `{cartVersion, shippingAddressId, paymentMethodId, idempotencyKey}`) → returns `{checkoutId, status, paymentIntent}` |
| `POST` | `/api/v1/checkout/{checkoutId}/confirm` | Confirm payment (3DS challenge response) |
| `GET` | `/api/v1/orders` | List orders (paginated, filterable by status, date) |
| `GET` | `/api/v1/orders/{orderId}` | Order detail (items, status timeline, tracking, invoices) |
| `POST` | `/api/v1/orders/{orderId}/cancel` | Cancel (if not shipped) |
| `POST` | `/api/v1/orders/{orderId}/return` | Initiate return (body: `{items, reason, images[]}`) |
| `GET` | `/api/v1/orders/{orderId}/invoice` | Download invoice (PDF) |

#### Seller Order Management
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/seller/orders` | List orders for seller (filter: status, date, fulfillment) |
| `GET` | `/api/v1/seller/orders/{orderId}` | Order detail (buyer info, items, shipping address) |
| `POST` | `/api/v1/seller/orders/{orderId}/ship` | Mark shipped (body: `{carrier, trackingNumber, items[]}`) |
| `POST` | `/api/v1/seller/orders/{orderId}/shipping-label` | Generate shipping label (PDF) |
| `POST` | `/api/v1/seller/returns/{returnId}/approve` | Approve return |
| `POST` | `/api/v1/seller/returns/{returnId}/reject` | Reject return (body: `{reason}`) |

#### Payments & Payouts (Seller-facing)
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/seller/payouts` | Payout schedule & history |
| `GET` | `/api/v1/seller/payouts/{payoutId}` | Payout detail (orders, fees, net) |
| `POST` | `/api/v1/seller/bank-account` | Add/update bank account (KYC) |
| `GET` | `/api/v1/seller/balance` | Current available/pending balance |

#### Reviews
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/orders/{orderId}/reviews` | Create review (body: `{rating, title, text, images[], variantId}`) |
| `PATCH` | `/api/v1/reviews/{reviewId}` | Update review (within 14 days) |
| `DELETE` | `/api/v1/reviews/{reviewId}` | Delete review |
| `POST` | `/api/v1/reviews/{reviewId}/helpful` | Mark helpful |
| `POST` | `/api/v1/reviews/{reviewId}/report` | Report abuse |

#### Recommendations
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/recommendations/home` | Homepage personalized feed |
| `GET` | `/api/v1/recommendations/product/{productId}` | "Customers also bought" |
| `GET` | `/api/v1/recommendations/cart` | Cart cross-sell |
| `GET` | `/api/v1/recommendations/category/{categoryId}` | Category bestsellers/trending |

### Request/Response Examples

**Search Request:**
```http
GET /api/v1/search?q=wireless+headphones&category=electronics&minPrice=50&maxPrice=300&brand=sony,bose&sort=relevance&page=1&size=20
```

**Search Response:**
```json
{
  "products": [
    {
      "productId": "prod_abc123",
      "title": "Sony WH-1000XM5 Wireless Headphones",
      "brand": "Sony",
      "price": { "amount": 299.99, "currency": "USD", "onSale": true, "originalPrice": 349.99 },
      "primaryImage": "https://cdn.example.com/prod_abc123/main.webp",
      "rating": 4.7,
      "reviewCount": 12450,
      "seller": { "sellerId": "sel_xyz", "name": "ElectronicsHub", "rating": 4.9 },
      "availability": "IN_STOCK",
      "shipping": { "fastest": "1-day", "freeShipping": true },
      "badges": ["BEST_SELLER", "CLIMATE_PLEDGE"]
    }
  ],
  "facets": {
    "brand": [{"value": "Sony", "count": 45}, {"value": "Bose", "count": 32}],
    "priceRange": [{"min": 0, "max": 100, "count": 120}, {"min": 100, "max": 200, "count": 89}]
  },
  "pagination": { "page": 1, "size": 20, "total": 156, "totalPages": 8 },
  "requestId": "req_abc123"
}
```

**Checkout Request:**
```http
POST /api/v1/checkout
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
Content-Type: application/json

{
  "cartVersion": 42,
  "shippingAddressId": "addr_123",
  "paymentMethodId": "pm_456",
  "promotionCode": "SAVE20"
}
```

**Checkout Response:**
```json
{
  "checkoutId": "chk_789",
  "status": "REQUIRES_PAYMENT",
  "paymentIntent": {
    "clientSecret": "pi_abc_secret_xyz",
    "amount": 27999,
    "currency": "usd",
    "requiresAction": true
  },
  "orderSummary": {
    "subtotal": 29999,
    "discount": -2000,
    "shipping": 0,
    "tax": 2400,
    "total": 27999
  },
  "expiresAt": "2026-12-05T13:30:00Z"
}
```

### Error Handling
| Code | HTTP | Scenario | Retryable |
|------|------|----------|-----------|
| `INSUFFICIENT_INVENTORY` | 409 | Stock changed during checkout | Yes (re-fetch cart) |
| `PRICE_CHANGED` | 409 | Price differs from cart | Yes (re-fetch cart) |
| `IDEMPOTENCY_KEY_CONFLICT` | 409 | Key used with different payload | No |
| `PAYMENT_DECLINED` | 402 | Card declined | No (user action) |
| `SELLER_UNREACHABLE` | 503 | Seller service down | Yes (exponential backoff) |
| `RATE_LIMITED` | 429 | Quota exceeded | Yes (respect `Retry-After`) |

---

## 5. Data Model & Database Design

### Core Entities & Relationships
```
Seller 1──< Listing 1──< Variant >──1 Inventory
                    │
                    ├──< ProductImage
                    ├──< ProductAttribute (EAV)
                    └──< Category (many-to-many)

Buyer 1──< Cart 1──< CartItem >──1 Variant
Buyer 1──< Order 1──< OrderItem >──1 Variant
Order 1──< Payment
Order 1──< Shipment >──1 Carrier
Shipment 1──< TrackingEvent
Order 1──< Return 1──< ReturnItem
Buyer 1──< Review >──1 Variant (via OrderItem)
Seller 1──< Payout
Seller 1──< BankAccount
```

### Database Selection & Justification

| Data Domain | Store | Justification |
|-------------|-------|---------------|
| **Sellers, Listings, Variants, Categories, Attributes** | **Aurora PostgreSQL (Primary)** | Relational integrity, complex queries, ACID for catalog mutations, JSONB for flexible attributes |
| **Orders, OrderItems, Payments, Shipments, Returns, Payouts** | **Aurora PostgreSQL (Primary)** | Strong consistency, transactions across order+payment+inventory, audit trail, regulatory compliance |
| **Inventory (available/reserved counts per variant per warehouse)** | **Redis Cluster + Aurora (source of truth)** | Atomic decrement (Lua), sub-ms latency, high QPS; Aurora for durability & reconciliation |
| **Carts** | **Redis Cluster** | Key-value access pattern, TTL expiry, merge-on-read, high read/write QPS, eventual consistency acceptable |
| **Search Index (products, variants, facets)** | **Amazon OpenSearch Service** | Full-text, geo, faceted search, real-time indexing, horizontal scaling |
| **Product Images / Documents** | **S3 (Standard + Intelligent-Tiering)** | Cost-effective, durable, CDN-integrated, pre-signed uploads |
| **Reviews** | **Aurora PostgreSQL + OpenSearch** | Relational for integrity (link to order), OpenSearch for search/filter |
| **Recommendation Embeddings / Candidates** | **S3 (Parquet) + ElastiCache (serving)** | Batch computed, low-latency vector similarity via ANN index |
| **Event Log (order events, inventory changes, payments)** | **MSK (Kafka)** | Durable, ordered, replayable, feeds projections, analytics, CDC |
| **Notifications** | **SQS + SNS + Pinpoint** | Fan-out, retry, DLQ, multi-channel (email/push/SMS) |
| **Session / Rate Limit / Idempotency Keys** | **ElastiCache Redis** | Sub-ms, TTL, atomic ops |

### Schema Design (Aurora PostgreSQL)

```sql
-- Sellers
CREATE TABLE sellers (
    seller_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           CITEXT NOT NULL UNIQUE,
    business_name   VARCHAR(255) NOT NULL,
    status          VARCHAR(32) NOT NULL DEFAULT 'PENDING_KYC', -- PENDING_KYC, ACTIVE, SUSPENDED, CLOSED
    tier            VARCHAR(32) NOT NULL DEFAULT 'STANDARD',    -- STANDARD, PREMIUM, ENTERPRISE
    kyc_status      VARCHAR(32) NOT NULL DEFAULT 'PENDING',
    commission_rate NUMERIC(5,4) NOT NULL DEFAULT 0.1500,       -- 15%
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Categories (hierarchical)
CREATE TABLE categories (
    category_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    parent_id       UUID REFERENCES categories(category_id),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(255) NOT NULL UNIQUE,
    display_order   INT NOT NULL DEFAULT 0,
    attributes_schema JSONB,  -- defines allowed attributes for this category
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Listings (product base)
CREATE TABLE listings (
    listing_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    seller_id       UUID NOT NULL REFERENCES sellers(seller_id),
    category_id     UUID NOT NULL REFERENCES categories(category_id),
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    brand           VARCHAR(128),
    status          VARCHAR(32) NOT NULL DEFAULT 'DRAFT', -- DRAFT, ACTIVE, INACTIVE, BLOCKED
    seo_slug        VARCHAR(500),
    metadata        JSONB,  -- flexible attributes per category
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    published_at    TIMESTAMPTZ
);
CREATE INDEX idx_listings_seller ON listings(seller_id);
CREATE INDEX idx_listings_category ON listings(category_id);
CREATE INDEX idx_listings_status ON listings(status) WHERE status = 'ACTIVE';
CREATE INDEX idx_listings_brand ON listings(brand) WHERE brand IS NOT NULL;

-- Variants (SKUs)
CREATE TABLE variants (
    variant_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    listing_id      UUID NOT NULL REFERENCES listings(listing_id) ON DELETE CASCADE,
    sku             VARCHAR(128) NOT NULL UNIQUE,  -- seller-defined or auto
    price_cents     INT NOT NULL,                  -- in cents, USD base
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    compare_at_price_cents INT,                    -- for strikethrough
    attributes      JSONB NOT NULL,                -- {color: "Black", size: "L"}
    weight_grams    INT,
    dimensions_cm   JSONB,                         -- {l: 20, w: 15, h: 5}
    status          VARCHAR(32) NOT NULL DEFAULT 'ACTIVE',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_variants_listing ON variants(listing_id);
CREATE INDEX idx_variants_sku ON variants(sku);

-- Product Images
CREATE TABLE product_images (
    image_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    listing_id      UUID NOT NULL REFERENCES listings(listing_id) ON DELETE CASCADE,
    variant_id      UUID REFERENCES variants(variant_id) ON DELETE SET NULL, -- variant-specific
    s3_key          VARCHAR(512) NOT NULL,
    cdn_url         VARCHAR(512) NOT NULL,
    width           INT,
    height          INT,
    format          VARCHAR(16),  -- webp, jpeg, png
    size_bytes      INT,
    display_order   INT NOT NULL DEFAULT 0,
    alt_text        VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_product_images_listing ON product_images(listing_id, display_order);

-- Inventory (per variant per warehouse)
CREATE TABLE inventory (
    inventory_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    variant_id      UUID NOT NULL REFERENCES variants(variant_id) ON DELETE CASCADE,
    warehouse_id    UUID NOT NULL,  -- references warehouse service
    quantity_available INT NOT NULL DEFAULT 0,
    quantity_reserved  INT NOT NULL DEFAULT 0,
    quantity_incoming  INT NOT NULL DEFAULT 0,  -- purchase orders
    reorder_point   INT NOT NULL DEFAULT 10,
    reorder_quantity INT NOT NULL DEFAULT 100,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (variant_id, warehouse_id)
);
CREATE INDEX idx_inventory_variant ON inventory(variant_id);
CREATE INDEX idx_inventory_warehouse ON inventory(warehouse_id);

-- Carts (Redis - see Redis data model below)

-- Orders
CREATE TABLE orders (
    order_id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    buyer_id            UUID NOT NULL,  -- references user service
    status              VARCHAR(32) NOT NULL DEFAULT 'CREATED', -- CREATED, PAID, CONFIRMED, PARTIALLY_SHIPPED, SHIPPED, DELIVERED, COMPLETED, CANCELLED, REFUNDED
    subtotal_cents      INT NOT NULL,
    discount_cents      INT NOT NULL DEFAULT 0,
    shipping_cents      INT NOT NULL DEFAULT 0,
    tax_cents           INT NOT NULL DEFAULT 0,
    total_cents         INT NOT NULL,
    currency            CHAR(3) NOT NULL DEFAULT 'USD',
    shipping_address    JSONB NOT NULL,  -- denormalized snapshot
    billing_address     JSONB NOT NULL,
    idempotency_key     VARCHAR(64) UNIQUE,
    placed_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    confirmed_at        TIMESTAMPTZ,
    completed_at        TIMESTAMPTZ,
    cancelled_at        TIMESTAMPTZ,
    version             INT NOT NULL DEFAULT 1  -- optimistic locking
);
CREATE INDEX idx_orders_buyer ON orders(buyer_id, placed_at DESC);
CREATE INDEX idx_orders_status ON orders(status) WHERE status IN ('CREATED','PAID','CONFIRMED');
CREATE INDEX idx_orders_idempotency ON orders(idempotency_key) WHERE idempotency_key IS NOT NULL;

-- Order Items
CREATE TABLE order_items (
    order_item_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id          UUID NOT NULL REFERENCES orders(order_id) ON DELETE CASCADE,
    variant_id        UUID NOT NULL REFERENCES variants(variant_id),
    seller_id         UUID NOT NULL REFERENCES sellers(seller_id),
    quantity          INT NOT NULL,
    unit_price_cents  INT NOT NULL,  -- price at time of order
    total_price_cents INT NOT NULL,
    status            VARCHAR(32) NOT NULL DEFAULT 'PENDING', -- PENDING, CONFIRMED, SHIPPED, DELIVERED, RETURNED, CANCELLED
    fulfillment_type  VARCHAR(32) NOT NULL, -- FBM, FBA
    warehouse_id      UUID,  -- assigned at confirmation
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_order_items_order ON order_items(order_id);
CREATE INDEX idx_order_items_seller ON order_items(seller_id, created_at DESC);
CREATE INDEX idx_order_items_variant ON order_items(variant_id);

-- Payments (double-entry ledger in separate schema; simplified here)
CREATE TABLE payments (
    payment_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id          UUID NOT NULL REFERENCES orders(order_id),
    buyer_id          UUID NOT NULL,
    amount_cents      INT NOT NULL,
    currency          CHAR(3) NOT NULL DEFAULT 'USD',
    status            VARCHAR(32) NOT NULL, -- INITIATED, AUTHORIZED, CAPTURED, FAILED, REFUNDED, PARTIALLY_REFUNDED
    provider          VARCHAR(32) NOT NULL, -- STRIPE, ADYEN, PAYPAL
    provider_payment_id VARCHAR(128),
    provider_response JSONB,
    idempotency_key   VARCHAR(64) NOT NULL UNIQUE,
    authorized_at     TIMESTAMPTZ,
    captured_at       TIMESTAMPTZ,
    failed_at         TIMESTAMPTZ,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_payments_order ON payments(order_id);
CREATE INDEX idx_payments_buyer ON payments(buyer_id, created_at DESC);

-- Shipments
CREATE TABLE shipments (
    shipment_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id          UUID NOT NULL REFERENCES orders(order_id),
    seller_id         UUID NOT NULL REFERENCES sellers(seller_id),
    carrier           VARCHAR(64) NOT NULL,
    tracking_number   VARCHAR(128) NOT NULL,
    tracking_url      VARCHAR(512),
    status            VARCHAR(32) NOT NULL DEFAULT 'LABEL_CREATED', -- LABEL_CREATED, PICKED_UP, IN_TRANSIT, OUT_FOR_DELIVERY, DELIVERED, EXCEPTION, RETURNED
    shipped_at        TIMESTAMPTZ,
    delivered_at      TIMESTAMPTZ,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_shipments_order ON shipments(order_id);
CREATE INDEX idx_shipments_seller ON shipments(seller_id, created_at DESC);
CREATE INDEX idx_shipments_tracking ON shipments(tracking_number);

-- Returns
CREATE TABLE returns (
    return_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id          UUID NOT NULL REFERENCES orders(order_id),
    buyer_id          UUID NOT NULL,
    seller_id         UUID NOT NULL REFERENCES sellers(seller_id),
    status            VARCHAR(32) NOT NULL DEFAULT 'REQUESTED', -- REQUESTED, APPROVED, REJECTED, RECEIVED, REFUNDED, CLOSED
    reason            VARCHAR(64) NOT NULL,
    reason_detail     TEXT,
    resolution        VARCHAR(32), -- REFUND, REPLACEMENT, STORE_CREDIT
    refund_cents      INT,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    resolved_at       TIMESTAMPTZ
);
CREATE INDEX idx_returns_order ON returns(order_id);
CREATE INDEX idx_returns_seller ON returns(seller_id, status);

-- Return Items
CREATE TABLE return_items (
    return_item_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    return_id         UUID NOT NULL REFERENCES returns(return_id) ON DELETE CASCADE,
    order_item_id     UUID NOT NULL REFERENCES order_items(order_item_id),
    quantity          INT NOT NULL,
    condition         VARCHAR(32), -- NEW, USED, DAMAGED
    restockable       BOOLEAN NOT NULL DEFAULT false
);

-- Reviews
CREATE TABLE reviews (
    review_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id          UUID NOT NULL REFERENCES orders(order_id),
    order_item_id     UUID NOT NULL REFERENCES order_items(order_item_id),
    buyer_id          UUID NOT NULL,
    variant_id        UUID NOT NULL REFERENCES variants(variant_id),
    seller_id         UUID NOT NULL REFERENCES sellers(seller_id),
    rating            SMALLINT NOT NULL CHECK (rating BETWEEN 1 AND 5),
    title             VARCHAR(255),
    content           TEXT,
    images            JSONB,  -- array of {s3_key, cdn_url}
    verified_purchase BOOLEAN NOT NULL DEFAULT true,
    helpful_count     INT NOT NULL DEFAULT 0,
    status            VARCHAR(32) NOT NULL DEFAULT 'PUBLISHED', -- PUBLISHED, HIDDEN, REMOVED
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (order_item_id, buyer_id)  -- one review per item per order
);
CREATE INDEX idx_reviews_variant ON reviews(variant_id, status, created_at DESC);
CREATE INDEX idx_reviews_seller ON reviews(seller_id, status);
CREATE INDEX idx_reviews_buyer ON reviews(buyer_id);

-- Payouts
CREATE TABLE payouts (
    payout_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    seller_id         UUID NOT NULL REFERENCES sellers(seller_id),
    status            VARCHAR(32) NOT NULL DEFAULT 'PENDING', -- PENDING, PROCESSING, PAID, FAILED
    gross_cents       INT NOT NULL,
    fees_cents        INT NOT NULL,
    net_cents         INT NOT NULL,
    currency          CHAR(3) NOT NULL DEFAULT 'USD',
    period_start      DATE NOT NULL,
    period_end        DATE NOT NULL,
    initiated_at      TIMESTAMPTZ,
    paid_at           TIMESTAMPTZ,
    bank_account_id   UUID NOT NULL,
    failure_reason    TEXT,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_payouts_seller ON payouts(seller_id, period_end DESC);
```

### Redis Data Models

**Cart (Hash per cart):**
```
Key: cart:{cart_id}  (cart_id = user:{user_id} or guest:{guest_id})
TTL: 30 days (refreshed on write)
Fields:
  version: INT (incremented on each write)
  updated_at: ISO8601
  items:{variant_id}: JSON {quantity, added_at, op_id, price_cents, seller_id}
  metadata: JSON {promotion_code, shipping_address_id, payment_method_id}
```

**Inventory Cache (String per variant-warehouse):**
```
Key: inv:{variant_id}:{warehouse_id}
Value: JSON {available, reserved, incoming, version}
TTL: 5 min (refreshed on write-through)
```

**Idempotency Keys:**
```
Key: idemp:{idempotency_key}
Value: JSON {response_status, response_body, created_at}
TTL: 24 hours
```

**Rate Limit Counters:**
```
Key: ratelimit:{user_id}:{endpoint}:{window_start}
Value: INT (counter)
TTL: window size + 1s
```

### OpenSearch Index Mapping (Products)
```json
{
  "settings": {
    "number_of_shards": 24,
    "number_of_replicas": 1,
    "refresh_interval": "5s",
    "analysis": {
      "analyzer": {
        "product_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "asciifolding", "stop", "snowball", "synonym"]
        },
        "autocomplete_analyzer": {
          "type": "custom",
          "tokenizer": "edge_ngram_tokenizer",
          "filter": ["lowercase", "asciifolding"]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "product_id": { "type": "keyword" },
      "listing_id": { "type": "keyword" },
      "title": { "type": "text", "analyzer": "product_analyzer", "fields": { "keyword": { "type": "keyword" }, "autocomplete": { "type": "text", "analyzer": "autocomplete_analyzer" } } },
      "description": { "type": "text", "analyzer": "product_analyzer" },
      "brand": { "type": "keyword" },
      "category_path": { "type": "keyword" },  -- "electronics>audio>headphones"
      "category_ids": { "type": "keyword" },
      "price_cents": { "type": "integer" },
      "currency": { "type": "keyword" },
      "seller_id": { "type": "keyword" },
      "seller_rating": { "type": "float" },
      "rating": { "type": "float" },
      "review_count": { "type": "integer" },
      "attributes": { "type": "object", "enabled": true },  -- dynamic facets
      "availability": { "type": "keyword" },  -- IN_STOCK, LOW_STOCK, OUT_OF_STOCK, PRE_ORDER
      "inventory_total": { "type": "integer" },
      "badges": { "type": "keyword" },
      "shipping_options": { "type": "keyword" },  -- FREE_1_DAY, FREE_2_DAY, STANDARD
      "primary_image": { "type": "keyword" },
      "created_at": { "type": "date" },
      "updated_at": { "type": "date" },
      "popularity_score": { "type": "float" },  -- for ranking
      "conversion_rate": { "type": "float" },
      "location": { "type": "geo_point" }  -- for local delivery
    }
  }
}
```

### Partitioning / Sharding Strategy

| Table / Store | Partition Key | Strategy | Rationale |
|---------------|---------------|----------|-----------|
| `listings`, `variants` | `listing_id` (UUID) | Hash sharding (Citus or application-level) | Even distribution; seller queries use `seller_id` index |
| `orders`, `order_items` | `buyer_id` | Hash sharding | Buyer order history is primary access pattern; seller queries use GSI on `seller_id` |
| `inventory` | `variant_id` | Hash sharding | Inventory updates per variant; co-located with variant |
| `payments` | `order_id` | Hash sharding | 1:1 with order; buyer queries use `buyer_id` index |
| `reviews` | `variant_id` | Hash sharding | Product reviews fetched by variant; seller reviews use `seller_id` index |
| Redis (cart, inventory) | `cart_id` / `variant_id` | Redis Cluster hash slots (16384) | Native consistent hashing |
| OpenSearch | `product_id` (routing) | Shard by `product_id` with routing | Co-locates variants of same product; even distribution |
| MSK (Kafka) | `order_id` / `variant_id` | Partition by key | Ordering per order/variant; 100 partitions for throughput |

### Data Lifecycle
| Data | Retention | Archival | Deletion |
|------|-----------|----------|----------|
| Orders, payments, payouts | 7 years (compliance) | S3 Glacier (Parquet) after 2 years | Legal hold only |
| Carts | 30 days inactive | N/A | Auto-expire (TTL) |
| Inventory snapshots | 90 days | S3 | Auto-delete |
| Search logs / clickstream | 90 days | S3 / Redshift | Auto-delete |
| Reviews | Indefinite | N/A | User request (GDPR) |
| Product images | Indefinite | S3 Intelligent-Tiering | Seller deletion → 30-day grace → delete |
| Event log (Kafka) | 7 days hot, 90 days cold | S3 (Iceberg) | Compaction by key |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Clients"]
        Web[Web App]
        Mobile[Mobile App]
        SellerPortal[Seller Portal]
    end

    subgraph Edge["Edge Layer"]
        DNS[DNS / Route 53]
        CDN[CDN / CloudFront]
        WAF[WAF / Bot Protection]
        GW[API Gateway]
    end

    subgraph Services["Core Services (Stateless)"]
        Auth[Auth Service]
        Catalog[Catalog Service]
        Search[Search Service]
        Cart[Cart Service]
        Checkout[Checkout Service]
        Order[Order Service]
        Inventory[Inventory Service]
        Payment[Payment Service]
        Fulfillment[Fulfillment Service]
        Seller[Seller Service]
        Review[Review Service]
        Rec[Recommendation Service]
        Notif[Notification Service]
    end

    subgraph Async["Async Layer"]
        Kafka[Message Broker / Kafka]
        SQS[Queue / SQS]
        DLQ[Dead Letter Queue]
    end

    subgraph Data["Data Layer"]
        PG[(Primary DB / Aurora PostgreSQL)]
        PGReplica[(Read Replicas)]
        Redis[(Cache / Redis Cluster)]
        OS[(Search Index / OpenSearch)]
        S3[(Object Storage / S3)]
        MSK[(Event Log / Kafka)]
    end

    subgraph External["External Integrations"]
        Stripe[Payment Provider / Stripe]
        Tax[Tax Service / Avalara]
        Carrier[Carrier APIs / UPS, FedEx]
        Email[Email / SES]
        Push[Push / FCM, APNs]
        SMS[SMS / Twilio]
    end

    Client --> DNS
    DNS --> CDN
    CDN --> WAF
    WAF --> GW
    GW --> Auth
    GW --> Catalog
    GW --> Search
    GW --> Cart
    GW --> Checkout
    GW --> Order
    GW --> Seller
    GW --> Review
    GW --> Rec

    Catalog --> PG
    Catalog --> Kafka
    Search --> OS
    Search --> Kafka
    Cart --> Redis
    Checkout --> Cart
    Checkout --> Inventory
    Checkout --> Payment
    Checkout --> Order
    Checkout --> Kafka
    Order --> PG
    Order --> Kafka
    Inventory --> Redis
    Inventory --> PG
    Inventory --> Kafka
    Payment --> PG
    Payment --> Stripe
    Payment --> Kafka
    Fulfillment --> PG
    Fulfillment --> Carrier
    Fulfillment --> Kafka
    Seller --> PG
    Seller --> Kafka
    Review --> PG
    Review --> OS
    Review --> Kafka
    Rec --> S3
    Rec --> Redis
    Notif --> SQS
    Notif --> Email
    Notif --> Push
    Notif --> SMS

    Kafka --> Catalog
    Kafka --> Search
    Kafka --> Inventory
    Kafka --> Order
    Kafka --> Payment
    Kafka --> Fulfillment
    Kafka --> Seller
    Kafka --> Review
    Kafka --> Rec
    Kafka --> Notif
    Kafka --> MSK
    Kafka --> DLQ

    PG --> PGReplica
    PG --> Kafka[CDC / Debezium]
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph Client["Clients"]
        Web[Web App]
        Mobile[Mobile App]
        SellerPortal[Seller Portal]
    end

    subgraph Edge["AWS Edge"]
        Route53[Route 53<br/>Latency-based routing]
        CloudFront[CloudFront CDN<br/>Images, static assets]
        WAF[AWS WAF<br/>Rate rules, Bot Control]
        APIGW[API Gateway<br/>REST + WebSocket, Auth, Throttling]
    end

    subgraph Compute["Compute (Serverless + Containers)"]
        LambdaAuth[Lambda Authorizer<br/>JWT validation]
        LambdaCatalog[Lambda<br/>Catalog CRUD]
        LambdaSearch[Lambda<br/>Search proxy]
        LambdaCart[Lambda<br/>Cart ops]
        LambdaCheckout[Lambda<br/>Checkout orchestration]
        LambdaOrder[Lambda<br/>Order mgmt]
        LambdaInventory[Lambda<br/>Inventory ops]
        LambdaPayment[Lambda<br/>Payment integration]
        LambdaFulfillment[Lambda<br/>Fulfillment]
        LambdaSeller[Lambda<br/>Seller portal]
        LambdaReview[Lambda<br/>Reviews]
        LambdaRec[Lambda<br/>Recommendations]
        LambdaNotif[Lambda<br/>Notifications]
        ECSFargate[ECS Fargate<br/>Long-running workers<br/>Checkout saga, Reconciliation]
        StepFn[Step Functions<br/>Checkout saga, Payout workflow]
    end

    subgraph Data["Data Layer"]
        Aurora[Aurora PostgreSQL<br/>Primary: Writer + Read Replicas<br/>Global DB: Multi-region]
        AuroraRO[Aurora Read Replicas<br/>Search, Analytics, Seller dashboards]
        ElastiCache[ElastiCache Redis Cluster<br/>Cart, Inventory cache, Sessions, Rate limit]
        OpenSearch[OpenSearch Service<br/>Product search, Facets, Autocomplete]
        S3[S3<br/>Standard + Intelligent-Tiering<br/>Images, Documents, Data Lake]
        MSK[MSK (Kafka)<br/>Event backbone, Order events, CDC]
        DynamoDB[DynamoDB Global Tables<br/>Idempotency keys, Session state<br/>Multi-region active-active]
        Redshift[Redshift Serverless<br/>Analytics, BI, ML features]
    end

    subgraph Integration["External & AWS Services"]
        Stripe[Stripe / Adyen<br/>Payment processing]
        Cognito[Cognito<br/>User pools, Identity pools]
        SES[SES<br/>Transactional email]
        Pinpoint[Pinpoint<br/>Push, SMS, Email campaigns]
        SNS[SNS<br/>Fan-out notifications]
        SQS[SQS<br/>Async processing, DLQ]
        EventBridge[EventBridge<br/>Cross-service events, Scheduler]
        SecretsMgr[Secrets Manager<br/>API keys, DB passwords]
        KMS[KMS<br/>Encryption keys]
        XRay[X-Ray<br/>Distributed tracing]
        CloudWatch[CloudWatch<br/>Metrics, Logs, Alarms]
    end

    Client --> Route53
    Route53 --> CloudFront
    CloudFront --> WAF
    WAF --> APIGW
    APIGW --> LambdaAuth
    APIGW --> LambdaCatalog
    APIGW --> LambdaSearch
    APIGW --> LambdaCart
    APIGW --> LambdaCheckout
    APIGW --> LambdaOrder
    APIGW --> LambdaSeller
    APIGW --> LambdaReview
    APIGW --> LambdaRec

    LambdaAuth --> Cognito
    LambdaAuth --> DynamoDB

    LambdaCatalog --> Aurora
    LambdaCatalog --> MSK
    LambdaCatalog --> S3[Pre-signed URLs]

    LambdaSearch --> OpenSearch
    LambdaSearch --> ElastiCache[Cache popular queries]

    LambdaCart --> ElastiCache
    LambdaCart --> DynamoDB[Idempotency]

    LambdaCheckout --> LambdaCart
    LambdaCheckout --> LambdaInventory
    LambdaCheckout --> LambdaPayment
    LambdaCheckout --> LambdaOrder
    LambdaCheckout --> StepFn[Checkout Saga]
    LambdaCheckout --> MSK

    LambdaInventory --> ElastiCache[Atomic decrement]
    LambdaInventory --> Aurora[Source of truth]
    LambdaInventory --> MSK

    LambdaPayment --> Aurora[Ledger]
    LambdaPayment --> Stripe
    LambdaPayment --> MSK
    LambdaPayment --> DynamoDB[Idempotency]

    LambdaOrder --> Aurora
    LambdaOrder --> MSK
    LambdaOrder --> EventBridge

    LambdaFulfillment --> Aurora
    LambdaFulfillment --> Carrier[UPS/FedEx APIs]
    LambdaFulfillment --> MSK
    LambdaFulfillment --> SNS

    LambdaSeller --> Aurora
    LambdaSeller --> MSK
    LambdaSeller --> S3

    LambdaReview --> Aurora
    LambdaReview --> OpenSearch
    LambdaReview --> MSK

    LambdaRec --> S3[Parquet embeddings]
    LambdaRec --> ElastiCache[Serving layer]
    LambdaRec --> Redshift[Training features]

    LambdaNotif --> SQS
    LambdaNotif --> SNS
    LambdaNotif --> SES
    LambdaNotif --> Pinpoint

    StepFn --> LambdaCheckout
    StepFn --> LambdaPayment
    StepFn --> LambdaInventory
    StepFn --> LambdaOrder
    StepFn --> LambdaFulfillment

    MSK --> LambdaCatalog
    MSK --> LambdaSearch
    MSK --> LambdaInventory
    MSK --> LambdaOrder
    MSK --> LambdaPayment
    MSK --> LambdaFulfillment
    MSK --> LambdaSeller
    MSK --> LambdaReview
    MSK --> LambdaRec
    MSK --> LambdaNotif
    MSK --> S3[Iceberg sink]
    MSK --> Redshift[Streaming ingest]

    Aurora --> AuroraRO
    Aurora --> MSK[CDC / Debezium]
    Aurora --> SecretsMgr
    Aurora --> KMS

    ElastiCache --> KMS
    OpenSearch --> KMS
    S3 --> KMS
    DynamoDB --> KMS

    ECSFargate --> Aurora
    ECSFargate --> MSK
    ECSFargate --> S3
    ECSFargate --> SecretsMgr

    CloudWatch --> XRay
    CloudWatch --> SNS[Alerts]
```

### Component Responsibilities

| Component | Responsibility | Scaling |
|-----------|----------------|---------|
| **API Gateway** | TLS termination, auth validation, rate limiting, request routing, request/response transformation | Managed, auto-scales |
| **Auth Service (Lambda + Cognito)** | JWT issuance/validation, OAuth2/OIDC, MFA, seller KYC integration | Cognito scales automatically |
| **Catalog Service** | Listing CRUD, variant management, image upload (pre-signed S3), category/attribute management, publish/unpublish | Lambda (burst), ECS Fargate (bulk import) |
| **Search Service** | Query parsing, OpenSearch DSL generation, facet aggregation, autocomplete, ranking signals, personalization | Lambda + OpenSearch (dedicated cluster) |
| **Cart Service** | Add/update/remove items, merge guest→user, price/stock refresh, validation, TTL management | Lambda + ElastiCache Redis Cluster |
| **Checkout Service** | Orchestrates saga: validate cart → reserve inventory → authorize payment → create order → confirm | Step Functions (state machine) + Lambda |
| **Inventory Service** | Real-time availability, atomic reservation (Redis Lua), release on expiry/cancel, multi-warehouse allocation, low-stock alerts | Lambda + ElastiCache (hot) + Aurora (durable) |
| **Payment Service** | Payment intent creation, 3DS challenge, capture/refund, webhook handling, reconciliation, idempotency, ledger | Lambda + Aurora (ledger) + Stripe + DynamoDB (idempotency) |
| **Order Service** | Order lifecycle, status transitions, split shipments, cancellation, invoice generation, history | Lambda + Aurora + MSK (events) |
| **Fulfillment Service** | Shipping label generation, carrier integration, tracking sync, delivery confirmation, return label | Lambda + Carrier APIs + MSK + SNS |
| **Seller Service** | Onboarding/KYC, dashboard analytics, payout schedule, bank account management, performance metrics | Lambda + Aurora + Redshift (analytics) |
| **Review Service** | Create/update/delete reviews, moderation queue, helpfulness, seller response, aggregate ratings | Lambda + Aurora + OpenSearch |
| **Recommendation Service** | Offline: batch training (Spark on EMR), candidate generation; Online: ANN lookup + real-time ranking | EMR (training) + Lambda + ElastiCache (serving) |
| **Notification Service** | Template management, multi-channel delivery (email/push/SMS), preferences, retry/DLQ | Lambda + SQS + SNS + SES + Pinpoint |
| **Event Backbone (MSK)** | Order events, inventory changes, payment events, catalog changes, review events, user events | 100 partitions, 7-day retention, tiered storage |

### Communication Patterns

| Interaction | Pattern | Technology | Rationale |
|-------------|---------|------------|-----------|
| Client → API | Synchronous REST | HTTPS/JSON, WebSocket for order tracking | Standard, cacheable, firewall-friendly |
| Service → Service (read) | Synchronous gRPC | Internal ALB + gRPC | Low latency, contract-first, streaming |
| Service → Service (write) | Asynchronous Event | MSK (Kafka) | Decoupling, durability, replay, ordering per key |
| Checkout saga | Orchestration | Step Functions | Visual, retry, timeout, compensation built-in |
| Inventory reservation | Synchronous (fast) | Redis Lua script (atomic) | Sub-ms, prevents oversell |
| Payment capture | Synchronous + Async | Stripe API + MSK webhook | Provider requires sync; async for internal |
| Search index update | Async (CDC) | Debezium → MSK → OpenSearch consumer | Near-real-time, no dual-write |
| Analytics / ML | Async (batch) | MSK → S3 (Iceberg) → EMR/Redshift | Decoupled, scalable, cost-effective |

### Request / Data Flows

#### Flow 1: Buyer Searches Products
```
1. Client → CloudFront → API Gateway → Search Service (Lambda)
2. Search Service checks ElastiCache for popular query cache
3. Cache miss → OpenSearch query (with personalization signals from Redis)
4. Results enriched with real-time inventory (ElastiCache) and seller ratings (Aurora read replica)
5. Response cached (30s TTL for popular queries) → Client
```

#### Flow 2: Add to Cart
```
1. Client → API Gateway → Cart Service (Lambda)
2. Cart Service reads cart from ElastiCache (hash)
3. Validates variant exists, active, in stock (ElastiCache inventory)
4. Updates cart hash (HSET), increments version, refreshes TTL
5. Returns updated cart with current prices, availability
6. Async: Cart Service emits CartUpdated event to MSK
```

#### Flow 3: Checkout (Saga Orchestration via Step Functions)
```
1. Client → API Gateway → Checkout Service (Lambda) → Step Functions
2. Step: ValidateCart - read cart, verify prices, stock, promotions
3. Step: ReserveInventory - for each item, call Inventory Service (Redis atomic decrement)
   - On failure: compensate (release any reserved) → FAIL
4. Step: AuthorizePayment - call Payment Service (Stripe PaymentIntent)
   - On failure: compensate (release inventory) → FAIL
5. Step: CreateOrder - write order + order_items to Aurora (single transaction)
   - Emits OrderCreated to MSK
6. Step: ConfirmPayment - capture Stripe payment
   - On failure: compensate (void auth, release inventory, mark order cancelled) → FAIL
7. Step: ConfirmInventory - convert reservations to confirmed deductions (Aurora)
8. Step: Notify - publish OrderConfirmed to MSK → Notification Service
9. Success → return orderId, estimated delivery
```

#### Flow 4: Seller Ships Order
```
1. Seller Portal → API Gateway → Fulfillment Service (Lambda)
2. Validate order items belong to seller, status = CONFIRMED
3. Generate shipping label via Carrier API (async, poll for PDF)
4. Update shipment record in Aurora, emit ShipmentCreated to MSK
5. MSK → Notification Service → buyer gets "Shipped" email/push
6. Carrier webhook → Tracking Service → updates shipment tracking → MSK
7. Delivery webhook → ShipmentDelivered → Order Service updates status → MSK
8. MSK → Payment Service → initiate seller payout (after hold period)
```

#### Flow 5: Search Index Update (CDC)
```
1. Catalog Service updates listing in Aurora
2. Debezium CDC captures change → MSK topic `catalog.changes`
3. Search Index Consumer (Lambda/ECS) reads events
4. Transforms to OpenSearch document, bulk indexes
5. OpenSearch refresh (5s) → searchable
```

---

## 7. Deep Dives & Critical Workflows

### 7.1 Core Workflow: Checkout Saga (Step Functions)

**State Machine Definition:**
```json
{
  "Comment": "Checkout Saga - Orchestrates inventory reservation, payment, order creation",
  "StartAt": "ValidateCart",
  "States": {
    "ValidateCart": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:ValidateCart",
      "Next": "ReserveInventory",
      "Catch": [{ "ErrorEquals": ["ValidationError"], "Next": "Fail", "ResultPath": "$.error" }]
    },
    "ReserveInventory": {
      "Type": "Map",
      "ItemsPath": "$.cart.items",
      "MaxConcurrency": 10,
      "Iterator": {
        "StartAt": "ReserveItem",
        "States": {
          "ReserveItem": {
            "Type": "Task",
            "Resource": "arn:aws:lambda:...:ReserveInventory",
            "Retry": [{ "ErrorEquals": ["InsufficientInventory"], "IntervalSeconds": 1, "MaxAttempts": 3, "BackoffRate": 2 }],
            "Catch": [{ "ErrorEquals": ["InsufficientInventory"], "Next": "ReleaseReservations", "ResultPath": "$.error" }],
            "End": true
          }
        }
      },
      "Next": "AuthorizePayment",
      "Catch": [{ "ErrorEquals": ["States.ALL"], "Next": "ReleaseReservations" }]
    },
    "AuthorizePayment": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:AuthorizePayment",
      "Next": "CreateOrder",
      "Catch": [{ "ErrorEquals": ["PaymentFailed"], "Next": "ReleaseReservations", "ResultPath": "$.error" }]
    },
    "CreateOrder": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:CreateOrder",
      "Next": "CapturePayment",
      "Catch": [{ "ErrorEquals": ["States.ALL"], "Next": "VoidAuthorization" }]
    },
    "CapturePayment": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:CapturePayment",
      "Next": "ConfirmInventory",
      "Catch": [{ "ErrorEquals": ["CaptureFailed"], "Next": "CompensateOrder", "ResultPath": "$.error" }]
    },
    "ConfirmInventory": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:ConfirmInventory",
      "Next": "NotifySuccess",
      "Catch": [{ "ErrorEquals": ["States.ALL"], "Next": "RefundPayment" }]
    },
    "NotifySuccess": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:PublishOrderConfirmed",
      "End": true
    },
    "ReleaseReservations": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:ReleaseAllReservations",
      "Next": "Fail"
    },
    "VoidAuthorization": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:VoidStripeAuth",
      "Next": "ReleaseReservations"
    },
    "CompensateOrder": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:MarkOrderCancelled",
      "Next": "ReleaseReservations"
    },
    "RefundPayment": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:RefundPayment",
      "Next": "ReleaseReservations"
    },
    "Fail": {
      "Type": "Fail",
      "Cause": "Checkout failed",
      "Error": "$.error"
    }
  }
}
```

**Key Design Decisions:**
- **Orchestration over Choreography**: Step Functions provides visibility, retry, timeout, and compensation as first-class constructs. Choreography would scatter logic across 5+ services.
- **Inventory Reservation First**: Reserves stock before payment to avoid charging for unavailable items. Reservation TTL = 10 min (covers 3DS challenge).
- **Idempotency at Every Step**: Each Lambda uses `idempotency_key` (derived from checkoutId + step name) stored in DynamoDB.
- **Parallel Reservation**: Map state reserves all items concurrently; fails fast on any shortage.
- **Compensation Order**: Reverse of execution (LIFO) — refund payment → cancel order → release inventory.

### 7.2 Concurrency Handling

| Scenario | Mechanism | Details |
|----------|-----------|---------|
| **Concurrent checkout for same variant** | Redis atomic decrement (Lua) | `local avail = redis.call('GET', key); if avail >= qty then redis.call('DECRBY', key, qty); return 1 else return 0 end` |
| **Concurrent listing updates (seller)** | Optimistic locking (version column) | `UPDATE listings SET ..., version = version + 1 WHERE listing_id = ? AND version = ?` |
| **Concurrent order status updates** | Optimistic locking + status machine validation | `UPDATE orders SET status = ?, version = version + 1 WHERE order_id = ? AND version = ? AND status IN (valid_from)` |
| **Concurrent review writes** | Unique constraint (order_item_id, buyer_id) | DB rejects duplicate; application handles gracefully |
| **Cart merge (guest → user)** | Last-write-wins per variant with max quantity | Read both carts, merge by variant_id taking max(qty), write atomically via Lua |

### 7.3 Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **Inventory reservation** | Strong (linearizable) | Redis single-threaded + Lua = atomic; Aurora source of truth |
| **Payment authorization/capture** | Strong | Stripe provides linearizable API; ledger in Aurora with serializable isolation |
| **Order creation** | Strong | Single Aurora transaction (order + items + payment ref) |
| **Order status transitions** | Strong | Optimistic locking + valid transition enforcement in DB |
| **Search index** | Eventual (< 5s) | CDC pipeline; acceptable for browse |
| **Product catalog reads** | Eventual (read replica lag < 100ms) | Read replicas for scale; writes go to primary |
| **Cart operations** | Eventual (per-cart) | Redis async replication; merge-on-read resolves conflicts |
| **Reviews** | Strong (write) / Eventual (read) | Write to Aurora (unique constraint); read from OpenSearch |
| **Recommendations** | Eventual (daily refresh) | Batch computed; staleness acceptable |
| **Seller payouts** | Strong | Ledger in Aurora; reconciliation batch verifies |

### 7.4 Caching Strategy

| Cache Layer | What | TTL | Invalidation | Strategy |
|-------------|------|-----|--------------|----------|
| **CloudFront** | Product images, static assets | 1 year (immutable URLs) | S3 object versioning | Cache-on-write (pre-signed URLs) |
| **ElastiCache (Query Cache)** | Popular search results, category pages | 30-300s | MSK event → Lambda invalidation | Cache-aside; write-through for trending |
| **ElastiCache (Inventory)** | Available/reserved counts per variant-warehouse | 5 min | Write-through on every reservation/release | Read-through on miss; Lua for atomic ops |
| **ElastiCache (Cart)** | Full cart hash | 30 days (sliding) | N/A (owned by Cart Service) | Cache-aside (Redis IS the store) |
| **ElastiCache (Session/Idempotency)** | JWT validation, idempotency keys | 24h / 15min | Explicit delete on logout/use | TTL-based |
| **OpenSearch** | Product documents | N/A (primary store) | CDC pipeline | Near-real-time indexing |
| **Application Memory (Lambda)** | Category tree, attribute schemas | 5 min (Lambda lifecycle) | Deploy invalidates | In-process LRU |

**Cache Stampede Prevention:**
- **Staggered TTL**: Add random jitter (±10%) to all TTLs
- **Request Coalescing**: For cache misses, use Redis SETNX as lock; only one request fetches, others wait
- **Early Recomputation**: Background worker refreshes top 1000 queries every 60s

### 7.5 Asynchronous Processing

**MSK Topics & Consumers:**
| Topic | Partitions | Key | Consumers | Purpose |
|-------|------------|-----|-----------|---------|
| `catalog.changes` | 24 | `listing_id` | Search Indexer, Rec Trainer, Seller Analytics | CDC from Aurora via Debezium |
| `inventory.changes` | 100 | `variant_id` | Search Indexer (availability), Low Stock Alert, Rec | Real-time availability |
| `order.events` | 100 | `order_id` | Fulfillment, Payment (payout), Notification, Seller Dashboard, Analytics | Order lifecycle |
| `payment.events` | 50 | `payment_id` | Order (capture confirm), Ledger, Reconciliation, Notification | Payment lifecycle |
| `shipment.events` | 50 | `shipment_id` | Order (delivery confirm), Notification, Seller, Analytics | Tracking |
| `review.events` | 24 | `variant_id` | Search Indexer (rating), Seller Dashboard, Rec | Review aggregation |
| `user.events` | 50 | `user_id` | Rec Trainer, Personalization, Fraud | Behavioral signals |

**Consumer Patterns:**
- **Exactly-once semantics**: Consumer stores processed offset + event ID in DynamoDB; skips duplicates
- **Ordering**: Per-key ordering guaranteed by partition key; cross-key ordering not required
- **Retry**: Exponential backoff (1s, 2s, 4s, 8s, max 5 min) with jitter; max 5 retries
- **DLQ**: After max retries → SQS DLQ → manual inspection + replay tool
- **Scaling**: Lambda concurrency scales with partition lag; ECS Fargate for heavy consumers (Rec training)

### 7.6 Failure Scenarios & Recovery

| Failure | Detection | Recovery | RTO | RPO |
|---------|-----------|----------|-----|-----|
| **Aurora primary AZ outage** | Health checks, CloudWatch | Aurora Global DB failover (promote replica) | < 30s | 0 (synchronous) |
| **ElastiCache node failure** | Auto-failover (multi-AZ) | Replica promoted; clients retry | < 5s | 0 (async replication) |
| **OpenSearch node failure** | Cluster health | Replica shards promoted; rebalance | < 2min | 0 (replicas) |
| **MSK broker failure** | ISR shrink | ISR reassignment; producer acks=all | < 1min | 0 (acks=all) |
| **Stripe API outage** | Circuit breaker (5xx rate) | Queue payments locally; retry with backoff; manual fallback | N/A | 0 (durable queue) |
| **Checkout saga timeout** | Step Functions timeout (10 min) | Compensation executed automatically | < 10 min | 0 |
| **Inventory oversell (bug)** | Reconciliation job (hourly) | Cancel late orders, notify buyers, refund, alert | < 1h | 0 |
| **Search index corruption** | Query error rate spike | Rebuild from Aurora (CDC replay) | < 30min | 0 |
| **Data center loss (region)** | Route 53 health check | DNS failover to standby region; Aurora Global DB | < 5min | 0 (Aurora) / < 1s (DynamoDB) |

### 7.7 Bottleneck Analysis

| Bottleneck | Cause | Mitigation |
|------------|-------|------------|
| **Search QPS (100K peak)** | OpenSearch CPU on heavy queries | Query caching, read replicas, shard splitting, dedicated coordinator nodes |
| **Inventory hot keys (flash sale)** | Single variant high contention | Redis Lua atomic ops; admission control (queue); per-variant rate limit |
| **Checkout saga latency** | Sequential steps (payment 3DS) | Parallel reservation; async payment confirmation; 10-min saga timeout |
| **Aurora write throughput (orders)** | 5K QPS peak on writer | Batch inserts (multi-row), partition by buyer_id, read replicas for reads |
| **S3 image upload throughput** | Pre-signed URL bottleneck | Multipart upload direct to S3; CloudFront for download |
| **Recommendation serving latency** | ANN search on large index | ElastiCache for top-K candidates; quantized embeddings; GPU inference |
| **Notification fan-out** | Millions of push/email per event | Pinpoint/SNS batching; async SQS workers; priority queues |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **API Gateway** | Managed | Automatic |
| **Lambda (all services)** | Concurrency scaling | Request rate; reserved concurrency for critical paths |
| **ECS Fargate (workers)** | Service Auto Scaling | CPU > 70%, SQS queue depth > 100 |
| **Aurora Writer** | Vertical (instance class) | CPU > 70%, write latency > 50ms |
| **Aurora Read Replicas** | Add replicas (max 15) | Replica lag > 1s, read CPU > 70% |
| **Aurora Global DB** | Add secondary regions | Disaster recovery, read scaling |
| **ElastiCache Redis** | Add shards (online resharding) | Memory > 70%, CPU > 70% |
| **OpenSearch** | Add data nodes, increase shards | CPU > 60%, JVM heap > 70%, search latency p99 > 200ms |
| **MSK** | Add partitions (rebalance) | Producer lag > 1000, consumer lag > 10000 |
| **DynamoDB** | On-demand / Provisioned + Auto Scaling | Consumed capacity > 70% |

### Load Balancing
- **External**: CloudFront (L7) → ALB (L7) → Lambda/ECS; Route 53 latency-based routing for multi-region
- **Internal**: ALB for gRPC services; Client-side load balancing (AWS SDK) for DynamoDB, ElastiCache
- **Overload Handling**: API Gateway throttling (10K req/s burst), Lambda reserved concurrency, SQS queue buffering, circuit breakers (AWS X-Ray + Lambda extensions)

### Fault Tolerance
- **Multi-AZ**: All stateful services deployed across 3 AZs (Aurora, ElastiCache, OpenSearch, MSK, ECS)
- **Multi-Region Active-Active**: 
  - **Aurora Global Database**: Primary in us-east-1, secondaries in eu-west-1, ap-southeast-1; read-only in secondaries, promoted on failover
  - **DynamoDB Global Tables**: Idempotency keys, sessions active-active
  - **S3 Cross-Region Replication**: Images, data lake
  - **Route 53**: Health checks → failover routing
- **Graceful Degradation**:
  - Search unavailable → fallback to Aurora full-text (limited)
  - Recommendations unavailable → show bestsellers/trending
  - Reviews unavailable → hide review section, show rating only
  - Seller portal degraded → read-only mode

### Availability & Disaster Recovery
| Tier | RTO | RPO | Strategy |
|------|-----|-----|----------|
| **Payments/Orders (Tier 0)** | < 5 min | 0 | Aurora Global DB (sync), DynamoDB Global Tables, MSK multi-region replication |
| **Catalog/Inventory (Tier 1)** | < 15 min | < 1s | Aurora Global DB (async), ElastiCache multi-AZ, OpenSearch cross-cluster replication |
| **Search/Recommendations (Tier 2)** | < 1 hour | < 5 min | Rebuild from Aurora/MSK; S3 backup |
| **Analytics/BI (Tier 3)** | < 24 hours | < 1 hour | Redshift snapshot + S3 data lake replay |

**Backup Strategy:**
- Aurora: Continuous backup + snapshot (daily), point-in-time recovery (7 days)
- ElastiCache: Daily snapshot (not for Redis Cluster mode; use AOF + replica)
- OpenSearch: Automated snapshot (daily) to S3
- DynamoDB: PITR (35 days) + on-demand backup
- S3: Versioning + Cross-Region Replication + Lifecycle to Glacier

### Performance Optimization
- **Database**: Connection pooling (RDS Proxy), prepared statements, covering indexes, partition pruning, read replicas for analytics
- **Caching**: Multi-layer (CloudFront → ElastiCache → In-memory), cache warming for events, negative caching for 404s
- **Search**: Query DSL optimization, filter before query, shard routing by category, fielddata caching for facets
- **Images**: WebP/AVIF, responsive sizes (srcset), CloudFront edge optimization, S3 Transfer Acceleration for uploads
- **API**: Response compression (gzip/brotli), pagination (cursor-based), sparse fieldsets, ETags for conditional requests
- **Async**: Batch MSK consumers, compression (zstd), linger.ms for throughput

---

## 9. Security & Data Protection

### Authentication
- **Buyers**: Amazon Cognito User Pools (email/phone + password, social IdP, MFA TOTP/SMS, adaptive auth)
- **Sellers**: Cognito + custom KYC flow (Stripe Identity / Persona); API keys for server-to-server
- **Services**: IAM roles for Lambda/ECS; mutual TLS for service-to-service gRPC; JWT with `aud` claim validation

### Authorization
- **RBAC**: Buyer (own data), Seller (own listings/orders), Admin (all), Support (read + limited write)
- **ABAC**: Resource tags (seller_id, buyer_id) + IAM conditions for fine-grained access
- **API Gateway**: Lambda authorizer validates JWT, extracts claims, enforces scopes
- **Data Access**: Row-level security (RLS) in Aurora for multi-tenant queries (seller sees only own data)

### Data Encryption
| State | Mechanism | Key Management |
|-------|-----------|----------------|
| **In Transit** | TLS 1.3 everywhere (ALB, CloudFront, gRPC, MSK, Aurora, ElastiCache, OpenSearch) | ACM public certs; private CA for internal mTLS |
| **At Rest (Aurora)** | AES-256 | AWS KMS (customer-managed CMK, auto-rotation) |
| **At Rest (ElastiCache)** | AES-256 (in-transit + at-rest) | AWS KMS |
| **At Rest (OpenSearch)** | AES-256 | AWS KMS |
| **At Rest (S3)** | SSE-S3 (default) + SSE-KMS for sensitive | AWS KMS (CMK per bucket) |
| **At Rest (DynamoDB)** | AES-256 | AWS KMS (AWS-owned or CMK) |
| **At Rest (MSK)** | AES-256 | AWS KMS |
| **Secrets** | Secrets Manager (DB passwords, API keys, JWT secrets) | AWS KMS; automatic rotation for DB creds |

### PII / Sensitive Data
| Data | Classification | Handling |
|------|----------------|----------|
| **Buyer PII** (name, email, phone, address) | PII | Encrypted at rest; field-level encryption for SSN/tax ID; access logging; DSR API for GDPR/CCPA |
| **Payment Data** (card, bank) | PCI | Never stored; tokenized via Stripe; only token references in Aurora |
| **Seller KYC** (ID docs, tax) | PII + Regulatory | Encrypted S3 (KMS); access via pre-signed URL (5 min); audit trail; retention per regulation |
| **Order History** | PII (buyer) + Commercial (seller) | RLS; buyer sees own; seller sees own orders; admin sees all with audit |
| **Behavioral Data** (clicks, searches) | Pseudonymous | User ID hashed; 90-day retention; opt-out honored |

### Abuse Prevention
- **Rate Limiting**: API Gateway (10K/min per IP), Lambda (concurrency), ElastiCache token bucket per user
- **Bot Detection**: AWS WAF Bot Control + custom rules (velocity, fingerprinting)
- **Fraud**: Stripe Radar + custom ML (SageMaker) on checkout; 3DS challenge for high-risk
- **Listing Abuse**: Automated moderation (Rekognition for images, Comprehend for text) + human review queue
- **Review Fraud**: Verified purchase required; velocity limits; clustering detection (SageMaker)
- **Account Takeover**: Adaptive auth (device fingerprint, geo-velocity), forced MFA on suspicious login

### Audit Logging
- **CloudTrail**: All AWS API calls (management + data events for S3, DynamoDB, KMS)
- **Application Audit**: Structured logs (JSON) to CloudWatch → OpenSearch → SIEM
- **Immutable Ledger**: Payment ledger in Aurora (append-only, triggers prevent update/delete)
- **Data Access Logs**: Aurora `pgaudit`, DynamoDB CloudTrail data events, S3 access logs
- **Retention**: 7 years in S3 Glacier (WORM via Object Lock for compliance)

---

## 10. Observability & Operations

### Metrics (CloudWatch + Prometheus/Grafana)

**Business Metrics:**
| Metric | Dimension | Alert Threshold |
|--------|-----------|-----------------|
| `orders.placed` | region, seller_tier | Drop > 20% vs 1h ago |
| `orders.completed` | region | Drop > 10% |
| `checkout.conversion_rate` | device, channel | < 2% (baseline 3.5%) |
| `search.latency.p99` | query_type | > 500ms |
| `inventory.oversell_events` | variant_id | > 0 (critical) |
| `payment.auth_rate` | provider | < 90% |
| `seller.onboarding.completion` | step | < 50% at KYC |
| `payout.delay_hours` | region | > 48h |

**Infrastructure Metrics:**
| Component | Key Metrics |
|-----------|-------------|
| **Lambda** | Duration p99, Errors, Throttles, ConcurrentExecutions, ColdStarts |
| **Aurora** | CPU, FreeableMemory, ReadReplicaLag, DatabaseConnections, Deadlocks, CommitLatency |
| **ElastiCache** | CPU, Memory, Evictions, CacheHitRate, CurrConnections, ReplicationLag |
| **OpenSearch** | CPU, JVMMemoryPressure, SearchLatency, IndexingLatency, ClusterStatus |
| **MSK** | BytesIn/Out, MessagesIn, ConsumerLag, UnderReplicatedPartitions, OfflinePartitionsCount |
| **API Gateway** | Count, Latency, 4XX/5XX, ThrottleCount |
| **Step Functions** | ExecutionsStarted, ExecutionsSucceeded/Failed/TimedOut, ActivityTaskHeartbeatTimeout |

### Logging
- **Format**: JSON with fields: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `user_id`, `seller_id`, `order_id`, `message`, `context`
- **Correlation**: `trace_id` propagated via `X-Amzn-Trace-Id` (X-Ray) and `X-Request-Id` headers
- **Sampling**: 100% for errors/warn; 10% for info/debug (adaptive via X-Ray)
- **Destinations**: CloudWatch Logs → OpenSearch (hot 7 days) → S3 (cold 7 years, partitioned by date/service)
- **PII Redaction**: Automatic redaction of emails, phones, cards, tokens in log pipeline (Lambda@Edge + Firehose)

### Distributed Tracing (AWS X-Ray)
- **Instrumentation**: AWS SDK auto-instrumentation; Lambda layers for custom code; OpenTelemetry for ECS
- **Coverage**: 100% of request flows (API Gateway → Lambda → Aurora/Redis/MSK → External)
- **Annotations**: `user_id`, `seller_id`, `order_id`, `checkout_id`, `variant_id` for queryability
- **Sampling**: 5% default; 100% for errors, checkout, payment flows
- **Analysis**: Service map, latency distribution, root cause analysis, bottleneck identification

### Alerting (CloudWatch Alarms → SNS → PagerDuty/Slack)

| Alarm | Severity | Condition | Runbook |
|-------|----------|-----------|---------|
| `AuroraWriterCPUHigh` | Critical | CPU > 85% for 5min | Scale up instance; check long-running queries |
| `AuroraReplicaLagHigh` | Critical | Lag > 30s for 5min | Pause non-critical reads; add replica |
| `ElastiCacheMemoryHigh` | Critical | Memory > 85% | Add shard; evict cold keys; check TTL |
| `OpenSearchJVMPressureHigh` | Critical | Heap > 85% for 10min | Scale nodes; clear fielddata cache |
| `MSKConsumerLagHigh` | Warning | Lag > 100K for 15min | Scale consumers; check processing errors |
| `CheckoutSagaFailureRate` | Critical | Failure rate > 5% for 5min | Check Step Functions console; verify Stripe/Inventory |
| `PaymentAuthRateLow` | Critical | Auth rate < 90% for 10min | Check Stripe status; circuit breaker; fallback provider |
| `SearchLatencyP99High` | Warning | p99 > 500ms for 10min | Check OpenSearch; enable query cache; scale |
| `DLQMessageCount` | Warning | DLQ > 100 messages | Inspect DLQ; fix consumer; replay |

### Operational Recovery

| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **Checkout failures spike** | X-Ray trace → Step Functions execution history → Lambda logs | Check Stripe status; verify inventory Redis; check saga timeouts |
| **Search returning stale data** | OpenSearch _cat/indices → check refresh_interval; MSK consumer lag | Force refresh; restart indexer; rebuild from CDC |
| **Inventory mismatch (oversell)** | Reconciliation job output → Aurora vs Redis diff | Cancel affected orders; refund; release reservations; root cause |
| **Aurora primary failover** | RDS events → CloudWatch → application errors | Verify failover complete; check read replica promotion; drain connections |
| **MSK broker down** | MSK console → broker metrics → ISR status | Wait for auto-recovery; if stuck, restart broker; check disk |
| **Lambda throttling** | CloudWatch Throttles metric → concurrency limits | Request limit increase; optimize duration; reserved concurrency |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|-------------------------|
| **Aurora PostgreSQL for core transactional data** | ACID, relational integrity, mature tooling, Aurora Global DB for multi-region, PostgreSQL ecosystem | DynamoDB (no joins, no transactions across tables), CockroachDB (less managed), Spanner (cost, vendor lock-in) |
| **OpenSearch for search** | Full-text, faceting, geo, real-time indexing, horizontal scaling, managed | Elasticsearch self-managed (ops burden), Algolia (cost at scale), Typesense (less mature) |
| **Redis for inventory + cart** | Sub-ms atomic ops, Lua scripting, Cluster mode, multi-AZ | DynamoDB (higher latency, no Lua), Aurora (too slow for reservation), Memcached (no persistence, no Lua) |
| **MSK (Kafka) for event backbone** | Durability, ordering per key, replay, ecosystem, tiered storage | Kinesis (less retention, no exactly-once), EventBridge (lower throughput, no ordering), Pulsar (less managed) |
| **Step Functions for checkout saga** | Visual orchestration, built-in retry/timeout/compensation, observability | Choreography (hard to debug), custom orchestrator (reinvent wheel), Temporal (self-managed) |
| **S3 for images + data lake** | Cost, durability, CDN integration, analytics integration (Athena, Redshift Spectrum) | EFS (cost, no CDN), Azure Blob/GCS (multi-cloud complexity) |
| **Lambda for API services** | Zero-admin, per-request billing, auto-scale, integrated with API Gateway | ECS Fargate (better for long-running, consistent latency), EC2 (ops burden) |
| **DynamoDB Global Tables for idempotency/sessions** | Active-active multi-region, single-digit ms, TTL support | Aurora (higher latency, no active-active), Redis (no multi-region active-active) |
| **Cognito for auth** | Managed OIDC, MFA, adaptive auth, social login, token revocation | Auth0 (cost), custom (reinvent), Keycloak (self-managed) |

### Alternatives Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Single database for everything** | Search needs inverted index; inventory needs atomic counters; analytics needs columnar; one size fits none |
| **Choreography for checkout** | No central visibility; compensation logic scattered; hard to enforce ordering; debugging nightmare |
| **Synchronous inventory check at search time** | Adds 10-50ms per result; doesn't scale at 100K QPS; eventual consistency acceptable for browse |
| **No cache for cart** | 50K QPS on Aurora would require massive instance; cart is perfect key-value workload |
| **Self-managed Kafka on EC2** | Operational burden (broker tuning, rebalancing, monitoring); MSK provides tiered storage, IAM auth |
| **Monolithic deployment** | Different scaling profiles (search vs checkout); team autonomy; blast radius; technology diversity |

### Bottlenecks & Limitations

1. **Aurora Writer Vertical Scaling Limit**: At ~50K write QPS, single writer becomes bottleneck. *Mitigation*: Shard orders by buyer_id (application-level) or migrate to Aurora Limitless (when GA).
2. **OpenSearch Shard Count Fixed at Creation**: Resharding requires reindex. *Mitigation*: Over-provision shards (24 initially for 100M docs); use split API if needed.
3. **Redis Cluster Resharding Online but Complex**: Requires careful planning. *Mitigation*: Pre-split hash slots; monitor memory per shard.
4. **Step Functions Cost at Scale**: $0.025 per 1K state transitions; 10M orders/day = $250/day. *Mitigation*: Optimize state machine; consider Express Workflows for high-volume simple flows.
5. **Cold Start Latency (Lambda)**: VPC + Java/Go = 500ms-2s. *Mitigation*: Provisioned concurrency for checkout/payment; use Node.js/Python for latency-sensitive paths; SnapStart for Java.
6. **Cross-Region Latency**: us-east-1 → ap-southeast-1 = ~200ms. *Mitigation*: Route users to nearest region; async replication for non-critical data.

### Future Improvements

| Area | Improvement | Effort |
|------|-------------|--------|
| **Search** | Vector search (k-NN) for semantic product discovery; personalization via Learning to Rank | Medium |
| **Inventory** | Predictive allocation (ML for demand forecasting); automated reorder points | Medium |
| **Checkout** | One-click buy (pre-authenticated); split payments (BNPL); crypto payments | Low |
| **Seller Tools** | AI listing generation (images + description); dynamic pricing recommendations | High |
| **Recommendations** | Real-time session-based ranking; multi-objective optimization (revenue + diversity) | High |
| **Observability** | Continuous profiling (Pyroscope); automated root cause analysis (ML) | Medium |
| **Cost** | Graviton migration (Lambda, Aurora, OpenSearch); S3 Intelligent-Tiering; Compute Savings Plans | Low |
| **Compliance** | Data residency per country (Aurora Global DB + DynamoDB Global Tables); automated DSR | Medium |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Polyglot Persistence**: Aurora (transactions), OpenSearch (search), Redis (inventory/cart), S3 (blobs), MSK (events), DynamoDB (idempotency) — each store chosen for its access pattern, not convenience.
2. **Checkout as Orchestrated Saga (Step Functions)**: Inventory reservation → payment auth → order creation → payment capture → inventory confirmation, with automatic LIFO compensation. Guarantees no oversell, no double-charge, no orphan orders.
3. **CDC-Driven Search Index**: Debezium captures Aurora changes → MSK → OpenSearch consumer. Eliminates dual-write, provides <5s search freshness, enables replay for rebuilds.
4. **Multi-Layer Caching with Stampede Prevention**: CloudFront (images) → ElastiCache (query results, inventory, cart) → in-memory (Lambda). Staggered TTL + request coalescing + early recomputation.
5. **Active-Active Multi-Region for Tier 0**: Aurora Global DB (sync) + DynamoDB Global Tables + Route 53 failover. RTO < 5min, RPO = 0 for payments/orders.

### Biggest Technical Challenges
1. **Inventory Consistency at Scale**: Preventing oversell under 10K concurrent reservation QPS with sub-ms latency. Solved by Redis Lua atomic decrement + Aurora source of truth + hourly reconciliation.
2. **Checkout Saga Complexity**: 7-step distributed transaction with external payment provider (Stripe 3DS). Solved by Step Functions orchestration with idempotent steps, explicit compensation, and 10-min timeout.
3. **Search Freshness vs. Write Throughput**: 100M products, 10K inventory updates/sec, 100K search QPS. Solved by CDC pipeline (not dual-write), OpenSearch with 5s refresh, query caching for popular terms.
4. **Multi-Seller Order Splitting**: Single buyer cart → multiple seller shipments → separate tracking/payouts. Solved by order_items with seller_id, fulfillment_type; each seller sees only their items; payout per seller.
5. **Cost Optimization at Scale**: 250 TB images, 25 TB DB, 100K search QPS. Solved by S3 Intelligent-Tiering, Graviton, Aurora Serverless v2 for variable workloads, OpenSearch warm/cold tiers.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Search consistency** | Eventual (<5s) | Strong consistency (would require synchronous index update, killing write throughput) |
| **Cart consistency** | Eventual (merge-on-read) | Strong consistency (would require distributed lock per cart, killing availability during peaks) |
| **Recommendation freshness** | Daily batch | Real-time (would require streaming ML, 10x cost for marginal gain) |
| **Multi-region active-active** | Tier 0 only (payments/orders) | Full active-active (cost 3x; Tier 1/2 can tolerate RTO 15min-1hr) |
| **Service granularity** | 12 core services | Nano-services (would increase latency, operational complexity, distributed tracing overhead) |

### Potential Follow-up Questions
1. **How would you handle a flash sale (100K users for 10K items)?** → Admission control (virtual queue), pre-reserved inventory in Redis, rate limiting per user, cache-aside for product page, async order processing.
2. **How do you handle seller payouts with refunds/chargebacks?** → Double-entry ledger in Aurora; payout = net of (sales - refunds - chargebacks - fees) per period; reconciliation job matches Stripe payouts to ledger.
3. **How would you implement "buy now, pay later" (BNPL)?** → Integrate Affirm/Klarna as payment provider; order created in PENDING_BNPL state; capture webhook confirms → CONFIRMED; saga compensation handles rejection.
4. **How do you prevent review manipulation?** → Verified purchase required; rate limit (1 review/order/item); ML clustering (same IP, similar text, timing); seller response right; weighted rating (recency, helpfulness).
5. **How would you add a loyalty program?** → Separate service; events from order.events → loyalty service; points ledger (append-only); redemption at checkout via promotion service; tier benefits via seller service.
6. **What if Aurora writer hits CPU limit?** → Read replicas for read scaling; shard orders by buyer_id (application-level); migrate high-write tables to DynamoDB; evaluate Aurora Limitless Database.
7. **How do you handle GDPR "right to be forgotten"?** → DSR API: anonymize buyer PII (name→hash, email→token), retain commercial data (orders, reviews) with pseudonymized keys; delete KYC docs; audit log retained.
8. **How would you migrate from this architecture to a new one?** → Strangler Fig: new services alongside old; CDC for data sync; feature flags for traffic shift; run both in parallel; decommission old.

---

*Document Version: 1.0*  
*Generated: 2026-12-05*  
*Template: Generic_format.md v1.0*  
*Sources: Generic_format.md, system-design-explainer/docs/NOTES.md, grokking-system-design (Amazon cart, Airbnb, Payment, Flash Sale, Recommendation, Caching, Consistent Hashing, Outbox, Saga, Event Sourcing/CQRS), awesome-system-design (Online Auction, Local Delivery, McDonald's), system-design-primer*