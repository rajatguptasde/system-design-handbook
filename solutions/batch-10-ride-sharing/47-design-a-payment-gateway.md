# System Design: Design a Payment Gateway

## 1. Problem Understanding

### Problem Statement
Design a payment gateway that processes online payments reliably, integrates with multiple external payment providers (Stripe, Adyen, Braintree, PayPal, local acquirers), handles 3D Secure authentication, manages refunds and disputes, provides webhooks for merchant notifications, and ensures financial correctness through idempotency, exactly-once semantics, and reconciliation.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Who are the users?** | Merchants (businesses accepting payments), Customers (payers), Internal ops/reconciliation teams |
| **What payment methods?** | Credit/debit cards, digital wallets (Apple Pay, Google Pay), bank transfers, local methods (iDEAL, SEPA, UPI) |
| **What is the scale?** | 10,000 transactions/second peak, 100M transactions/day, multi-region |
| **What compliance?** | PCI DSS Level 1, PSD2/SCA (3DS), GDPR, SOX for financial reporting |
| **Multi-currency?** | Yes, 135+ currencies with FX settlement |
| **Provider failover?** | Yes, automatic routing with fallback providers |
| **Settlement model?** | T+1 for cards, T+0 for some local methods, batch settlement to merchant bank accounts |

### Scope & Assumptions
**In Scope:**
- Payment intent creation, authorization, capture, refund, void
- 3D Secure 2.0 challenge/flow handling
- Tokenization and vault for stored payment methods
- Multi-provider routing with smart retry/fallback
- Webhook delivery with retry and dead-letter handling
- Reconciliation against provider statements
- Dispute/chargeback management
- PCI-compliant card data handling (tokenization, no raw PAN storage)

**Out of Scope:**
- Merchant onboarding/KYC (separate service)
- Payouts to merchants (separate settlement service)
- Fraud scoring engine (integrates via webhook/risk API)
- Issuer-side processing (we are acquirer/gateway side)
- Cryptocurrency payments

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Merchant** | Integrates via API/SDK, creates payment intents, receives webhooks |
| **Customer** | Enters payment details on merchant checkout or hosted fields |
| **Payment Provider** | External acquirer/processor (Stripe, Adyen, etc.) |
| **Card Network** | Visa, Mastercard, Amex, Discover, local schemes |
| **3DS Server** | ACS (Access Control Server) for 3D Secure challenges |
| **Internal Ops** | Reconciliation, dispute handling, provider relationship management |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Create payment intent with amount, currency, payment method types | P0 |
| FR2 | Process card payment with 3DS challenge flow support | P0 |
| FR3 | Tokenize payment methods for reuse (customer vault) | P0 |
| FR4 | Capture authorized payments (full or partial) | P0 |
| FR5 | Refund captured payments (full or partial, multiple) | P0 |
| FR6 | Void uncaptured authorizations | P0 |
| FR7 | Route to optimal provider based on cost, success rate, currency, region | P0 |
| FR8 | Automatic fallback to secondary provider on failure | P0 |
| FR9 | Deliver webhooks for all state changes with retry + DLQ | P0 |
| FR10 | Reconcile daily against provider settlement reports | P0 |
| FR11 | Manage disputes/chargebacks with evidence submission | P1 |
| FR12 | Support recurring payments (MIT - Merchant Initiated Transactions) | P1 |
| FR13 | Provide merchant dashboard for transaction search/filtering | P1 |
| FR14 | Export settlement reports (CSV/JSON) for accounting | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Availability** | 99.99% (52.6 min/year downtime) |
| NFR2 | **Latency (p99)** | < 500ms for authorization (excluding 3DS challenge) |
| NFR3 | **Consistency** | Strong consistency for ledger/balances; eventual for analytics |
| NFR4 | **Durability** | Zero data loss; all state changes persisted before ack |
| NFR5 | **Throughput** | 10,000 TPS peak, 100M txns/day |
| NFR6 | **PCI DSS** | Level 1 compliance; no raw PAN in logs/db; tokenization mandatory |
| NFR7 | **Idempotency** | All mutating APIs idempotent via idempotency keys (24hr window) |
| NFR8 | **Reconciliation** | Daily automated; < 0.01% mismatch rate; manual resolution SLA 4hrs |
| NFR9 | **Multi-region** | Active-active in 3 regions (US-East, EU-West, AP-Southeast) |
| NFR10 | **Audit** | Immutable audit log for all financial events (7-year retention) |

### Out of Scope
- Merchant KYC/onboarding flow
- Payout/settlement to merchant bank accounts (separate service)
- Fraud decisioning engine (integrates as external service)
- Issuer-side 3DS ACS (we integrate as merchant/3DS Requestor)
- Cryptocurrency, BNPL (Buy Now Pay Later) as separate integrations

---

## 3. Capacity Estimation

### Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Peak TPS** | 10,000 | Black Friday / holiday peak; 100M txns/day ÷ 86,400s × 10 peak factor |
| **Average TPS** | 1,157 | 100M ÷ 86,400 |
| **Daily Transactions** | 100M | Given |
| **Monthly Transactions** | 3B | 100M × 30 |
| **Concurrent 3DS Challenges** | 5,000 | ~5% of txns trigger 3DS; 300s challenge window |
| **Webhooks Delivered/Day** | 500M | ~5 events per transaction (auth, capture, refund, etc.) |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| **Writes** | 70% | Payment creation, state transitions, webhook events, ledger entries |
| **Reads** | 30% | Merchant dashboard queries, reconciliation reads, dispute evidence fetch |

### Storage Estimation
| Entity | Record Size | Daily Volume | Daily Growth | 7-Year Total |
|--------|-------------|--------------|--------------|--------------|
| **PaymentIntent** | 500 bytes | 100M | 50 GB | 128 TB |
| **Transaction** | 800 bytes | 150M (auth+capture+refund) | 120 GB | 306 TB |
| **LedgerEntry** (double-entry) | 400 bytes | 400M (2 per txn leg) | 160 GB | 408 TB |
| **PaymentMethod (token)** | 300 bytes | 1M new/day | 0.3 GB | 0.77 TB |
| **WebhookEvent** | 1 KB | 500M | 500 GB | 1.28 PB |
| **ReconciliationRecord** | 600 bytes | 100M | 60 GB | 153 TB |
| **AuditLog** (immutable) | 1 KB | 500M | 500 GB | 1.28 PB |
| **ProviderResponse** (raw) | 2 KB | 150M | 300 GB | 768 TB |
| **TOTAL** | | | **~1.85 TB/day** | **~4.7 PB** |

> **Note:** Cold data (>90 days) tiered to S3 Glacier; hot data in Aurora/DynamoDB.

### Bandwidth Estimation
| Direction | Volume | Calculation |
|-----------|--------|-------------|
| **Ingress (API)** | 10K TPS × 2 KB = 20 MB/s | Request payloads |
| **Egress (Webhooks)** | 500M/day × 1 KB = 5.8 GB/day = 67 MB/s | Webhook deliveries |
| **Provider Communication** | 150M calls/day × 5 KB = 8.7 GB/day = 100 MB/s | Outbound to providers |
| **Replication (Multi-region)** | 1.85 TB/day × 2 = 3.7 TB/day = 43 MB/s | Cross-region sync |

### Key Observations
1. **Write-heavy workload** (70%) favors append-optimized stores (Aurora, DynamoDB, Kafka)
2. **Ledger is the system of record** — must be strongly consistent, ACID, double-entry
3. **Webhook volume 5× transaction volume** — async delivery with backpressure essential
4. **PCI scope reduction** — tokenization vault isolates PAN; gateway never stores raw card data
5. **Reconciliation is batch** — daily job comparing internal ledger vs provider statements
6. **Multi-region active-active** — requires conflict-free replicated data types (CRDTs) or last-writer-wins with careful partitioning

---

## 4. API Design

### API Endpoints
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/payment_intents` | Create payment intent |
| `GET` | `/v1/payment_intents/{id}` | Retrieve payment intent |
| `POST` | `/v1/payment_intents/{id}/confirm` | Confirm/authorize payment (triggers 3DS if needed) |
| `POST` | `/v1/payment_intents/{id}/capture` | Capture authorized amount |
| `POST` | `/v1/payment_intents/{id}/cancel` | Cancel/void authorization |
| `POST` | `/v1/refunds` | Create refund |
| `GET` | `/v1/refunds/{id}` | Retrieve refund |
| `POST` | `/v1/payment_methods` | Tokenize payment method |
| `GET` | `/v1/payment_methods/{id}` | Retrieve payment method |
| `DELETE` | `/v1/payment_methods/{id}` | Detach payment method |
| `POST` | `/v1/webhook_endpoints` | Register webhook URL |
| `GET` | `/v1/disputes/{id}` | Retrieve dispute |
| `POST` | `/v1/disputes/{id}/evidence` | Submit dispute evidence |
| `GET` | `/v1/reconciliation/reports` | Download reconciliation report |

### Request / Response Examples

#### Create Payment Intent
```http
POST /v1/payment_intents
Idempotency-Key: pi_abc123xyz
Authorization: Bearer sk_live_...
Content-Type: application/json

{
  "amount": 2999,
  "currency": "usd",
  "payment_method_types": ["card", "apple_pay"],
  "customer": "cus_123",
  "metadata": {"order_id": "ord_456"},
  "capture_method": "automatic",
  "confirmation_method": "automatic",
  "setup_future_usage": "off_session"
}
```

```json
{
  "id": "pi_123",
  "object": "payment_intent",
  "amount": 2999,
  "currency": "usd",
  "status": "requires_payment_method",
  "client_secret": "pi_123_secret_abc",
  "payment_method_types": ["card"],
  "created": 1699999999,
  "metadata": {"order_id": "ord_456"}
}
```

#### Confirm Payment (with 3DS)
```http
POST /v1/payment_intents/pi_123/confirm
Idempotency-Key: confirm_abc123
Authorization: Bearer sk_live_...
Content-Type: application/json

{
  "payment_method": "pm_card_visa",
  "return_url": "https://merchant.com/return",
  "mandate": "off_session"
}
```

```json
{
  "id": "pi_123",
  "status": "requires_action",
  "next_action": {
    "type": "use_stripe_sdk",
    "use_stripe_sdk": { "type": "three_d_secure_redirect", "url": "https://hooks.stripe.com/3ds/..." }
  }
}
```

#### Refund
```http
POST /v1/refunds
Idempotency-Key: refund_abc123
Authorization: Bearer sk_live_...
Content-Type: application/json

{
  "payment_intent": "pi_123",
  "amount": 1000,
  "reason": "requested_by_customer",
  "metadata": {"refund_reason": "return"}
}
```

```json
{
  "id": "re_123",
  "object": "refund",
  "amount": 1000,
  "currency": "usd",
  "status": "pending",
  "payment_intent": "pi_123",
  "created": 1699999999
}
```

#### Webhook Payload
```http
POST https://merchant.com/webhooks
Stripe-Signature: t=1699999999,v1=abc123...
Content-Type: application/json

{
  "id": "evt_123",
  "type": "payment_intent.succeeded",
  "created": 1699999999,
  "data": {
    "object": { "id": "pi_123", "status": "succeeded", "amount": 2999, ... }
  }
}
```

### Authentication / Authorization
- **API Keys**: Secret keys (sk_live_...) for server-to-server; publishable keys (pk_live_...) for client-side
- **JWT**: For dashboard/admin APIs with role-based access (admin, developer, finance, support)
- **Webhook Signing**: HMAC-SHA256 with rotating secrets; timestamp tolerance 5 min

### Idempotency
- **Header**: `Idempotency-Key` (client-generated UUID v4, max 256 chars)
- **Scope**: Per merchant account + key
- **Window**: 24 hours (configurable up to 7 days)
- **Behavior**: 
  - First request: processes, stores result (success or error)
  - Duplicate within window: returns stored response (200 OK or original error)
  - Duplicate with different body hash: `400 Bad Request` (key reuse violation)
  - In-progress duplicate: `409 Conflict` (retry after backoff)

### Error Handling
| Code | HTTP | Description | Retryable |
|------|------|-------------|-----------|
| `authentication_error` | 401 | Invalid API key | No |
| `idempotency_key_reused` | 400 | Key used with different params | No |
| `rate_limit_exceeded` | 429 | Too many requests | Yes (exponential backoff) |
| `card_declined` | 402 | Issuer declined | No (but can retry with different card) |
| `processing_error` | 500 | Internal error | Yes |
| `provider_unavailable` | 503 | Downstream provider down | Yes (with fallback) |
| `webhook_delivery_failed` | N/A | Webhook failed after retries | N/A (DLQ) |

### Pagination / Filtering
- **List endpoints**: `limit` (1-100, default 10), `starting_after` (cursor), `ending_before`
- **Filters**: `created[gt]`, `created[lt]`, `status`, `customer`, `payment_method_type`

---

## 5. Data Model & Database Design

### Core Entities
```mermaid
erDiagram
    MERCHANT ||--o{ PAYMENT_INTENT : creates
    CUSTOMER ||--o{ PAYMENT_INTENT : pays_with
    PAYMENT_INTENT ||--o{ TRANSACTION : has
    PAYMENT_INTENT ||--o{ REFUND : generates
    PAYMENT_INTENT ||--o{ DISPUTE : may_have
    CUSTOMER ||--o{ PAYMENT_METHOD : owns
    PAYMENT_METHOD ||--o{ PAYMENT_INTENT : used_in
    PROVIDER ||--o{ TRANSACTION : processes
    TRANSACTION ||--o{ LEDGER_ENTRY : generates
    PAYMENT_INTENT ||--o{ WEBHOOK_EVENT : triggers
    RECONCILIATION_RECORD ||--o{ TRANSACTION : matches
```

### Database Selection & Justification
| Data Type | Store | Justification |
|-----------|-------|---------------|
| **PaymentIntent, Transaction, Refund, Dispute, LedgerEntry** | **Aurora PostgreSQL (Global DB)** | ACID for financial correctness; strong consistency; foreign keys; complex queries for reconciliation; multi-region active-active with <1s replication lag |
| **PaymentMethod (tokenized)** | **DynamoDB** | High-read, low-latency key-value; TTL for expired tokens; single-digit ms latency for vault lookup |
| **WebhookEvent, ProviderResponse (raw)** | **Apache Kafka (MSK) + S3** | Immutable event log; high throughput; replay for reconciliation; 7-year retention in S3 Glacier |
| **Idempotency Keys** | **DynamoDB** | Atomic `PutItem` with condition expression; TTL auto-expiry; 10K TPS easily handled |
| **Reconciliation Records** | **Aurora PostgreSQL** | Joins with ledger; complex matching logic; ACID for resolution updates |
| **Audit Log** | **Kafka → S3 (Parquet) + OpenSearch** | Immutable; analytical queries; compliance search |
| **Secrets (API keys, provider credentials)** | **AWS Secrets Manager / KMS** | Rotation, encryption, audit; never in DB |
| **Configuration / Routing Rules** | **DynamoDB + AppConfig** | Low-latency reads; feature flags for provider routing |

### Schema Design (Aurora PostgreSQL)

```sql
-- Merchants (sharded by merchant_id via Citus or application-level)
CREATE TABLE merchants (
    merchant_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name              VARCHAR(255) NOT NULL,
    email             VARCHAR(255) UNIQUE NOT NULL,
    status            VARCHAR(20) NOT NULL DEFAULT 'active', -- active, suspended, banned
    risk_level        VARCHAR(20) DEFAULT 'standard',
    default_currency  CHAR(3) NOT NULL DEFAULT 'USD',
    webhook_secret    BYTEA NOT NULL, -- encrypted
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Customers (merchant-scoped)
CREATE TABLE customers (
    customer_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    merchant_id       UUID NOT NULL REFERENCES merchants(merchant_id),
    external_id       VARCHAR(255), -- merchant's customer ID
    email             VARCHAR(255),
    metadata          JSONB DEFAULT '{}',
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (merchant_id, external_id)
);

-- Payment Methods (tokenized, no PAN)
CREATE TABLE payment_methods (
    payment_method_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    merchant_id       UUID NOT NULL REFERENCES merchants(merchant_id),
    customer_id       UUID REFERENCES customers(customer_id),
    type              VARCHAR(20) NOT NULL, -- card, apple_pay, google_pay, sepa_debit, etc.
    card_brand        VARCHAR(20), -- visa, mastercard, amex
    card_last4        CHAR(4),
    card_exp_month    SMALLINT,
    card_exp_year     SMALLINT,
    card_fingerprint  VARCHAR(64), -- for deduplication
    token             VARCHAR(255) NOT NULL, -- provider token (e.g., Stripe pm_...)
    provider          VARCHAR(50) NOT NULL,
    status            VARCHAR(20) NOT NULL DEFAULT 'active',
    metadata          JSONB DEFAULT '{}',
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at        TIMESTAMPTZ, -- for card expiry
    UNIQUE (merchant_id, token)
);

-- Payment Intents (core entity)
CREATE TABLE payment_intents (
    payment_intent_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    merchant_id       UUID NOT NULL REFERENCES merchants(merchant_id),
    customer_id       UUID REFERENCES customers(customer_id),
    payment_method_id UUID REFERENCES payment_methods(payment_method_id),
    amount            BIGINT NOT NULL, -- in minor units (cents)
    currency          CHAR(3) NOT NULL,
    status            VARCHAR(30) NOT NULL DEFAULT 'requires_payment_method',
    -- requires_payment_method, requires_confirmation, requires_action,
    -- processing, requires_capture, succeeded, canceled, failed
    capture_method    VARCHAR(20) NOT NULL DEFAULT 'automatic', -- automatic, manual
    confirmation_method VARCHAR(20) NOT NULL DEFAULT 'automatic', -- automatic, manual
    setup_future_usage VARCHAR(20), -- off_session, on_session
    description       VARCHAR(500),
    metadata          JSONB DEFAULT '{}',
    idempotency_key   VARCHAR(255),
    idempotency_key_hash CHAR(64), -- SHA256 of key+body
    client_secret     VARCHAR(255) NOT NULL,
    next_action_type  VARCHAR(50), -- use_stripe_sdk, redirect_to_url
    next_action_data  JSONB,
    cancellation_reason VARCHAR(30), -- abandoned, requested_by_customer, duplicate
    last_payment_error JSONB,
    -- Provider routing
    primary_provider  VARCHAR(50) NOT NULL,
    fallback_provider VARCHAR(50),
    provider_payment_intent_id VARCHAR(255),
    -- 3DS
    three_ds_required BOOLEAN DEFAULT FALSE,
    three_ds_version  VARCHAR(10), -- 2.1.0, 2.2.0
    three_ds_challenge_id VARCHAR(255),
    -- Timestamps
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    confirmed_at      TIMESTAMPTZ,
    captured_at       TIMESTAMPTZ,
    canceled_at       TIMESTAMPTZ,
    succeeded_at      TIMESTAMPTZ
);

CREATE INDEX idx_pi_merchant_status ON payment_intents(merchant_id, status);
CREATE INDEX idx_pi_customer ON payment_intents(customer_id);
CREATE INDEX idx_pi_idempotency ON payment_intents(merchant_id, idempotency_key_hash);
CREATE INDEX idx_pi_provider_ref ON payment_intents(provider_payment_intent_id);

-- Transactions (each state change: auth, capture, refund, void)
CREATE TABLE transactions (
    transaction_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    payment_intent_id UUID NOT NULL REFERENCES payment_intents(payment_intent_id),
    merchant_id       UUID NOT NULL REFERENCES merchants(merchant_id),
    type              VARCHAR(20) NOT NULL, -- authorization, capture, refund, void
    amount            BIGINT NOT NULL, -- signed: positive for money in, negative for out
    currency          CHAR(3) NOT NULL,
    status            VARCHAR(20) NOT NULL, -- pending, succeeded, failed, reversed
    provider          VARCHAR(50) NOT NULL,
    provider_transaction_id VARCHAR(255),
    provider_response JSONB, -- raw response for debugging/reconciliation
    idempotency_key   VARCHAR(255),
    idempotency_key_hash CHAR(64),
    error_code        VARCHAR(50),
    error_message     TEXT,
    -- 3DS
    three_ds_authenticated BOOLEAN,
    three_ds_eci      VARCHAR(2), -- Electronic Commerce Indicator
    three_ds_cavv     VARCHAR(255), -- Cardholder Authentication Verification Value
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    processed_at      TIMESTAMPTZ
);

CREATE INDEX idx_txn_pi ON transactions(payment_intent_id);
CREATE INDEX idx_txn_merchant_status ON transactions(merchant_id, status);
CREATE INDEX idx_txn_provider_ref ON transactions(provider_transaction_id);
CREATE INDEX idx_txn_idempotency ON transactions(merchant_id, idempotency_key_hash);

-- Refunds
CREATE TABLE refunds (
    refund_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    payment_intent_id UUID NOT NULL REFERENCES payment_intents(payment_intent_id),
    transaction_id    UUID REFERENCES transactions(transaction_id), -- the capture txn being refunded
    merchant_id       UUID NOT NULL REFERENCES merchants(merchant_id),
    amount            BIGINT NOT NULL,
    currency          CHAR(3) NOT NULL,
    status            VARCHAR(20) NOT NULL DEFAULT 'pending', -- pending, succeeded, failed, canceled
    reason            VARCHAR(30), -- requested_by_customer, duplicate, fraudulent
    provider          VARCHAR(50) NOT NULL,
    provider_refund_id VARCHAR(255),
    provider_response JSONB,
    idempotency_key   VARCHAR(255),
    idempotency_key_hash CHAR(64),
    metadata          JSONB DEFAULT '{}',
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    succeeded_at      TIMESTAMPTZ
);

CREATE INDEX idx_refund_pi ON refunds(payment_intent_id);
CREATE INDEX idx_refund_merchant ON refunds(merchant_id, status);

-- Disputes / Chargebacks
CREATE TABLE disputes (
    dispute_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    payment_intent_id UUID NOT NULL REFERENCES payment_intents(payment_intent_id),
    transaction_id    UUID NOT NULL REFERENCES transactions(transaction_id),
    merchant_id       UUID NOT NULL REFERENCES merchants(merchant_id),
    amount            BIGINT NOT NULL,
    currency          CHAR(3) NOT NULL,
    status            VARCHAR(30) NOT NULL, -- needs_response, under_review, won, lost, warning_closed
    reason            VARCHAR(50), -- fraudulent, product_not_received, credit_not_processed, etc.
    evidence_due_by   TIMESTAMPTZ,
    evidence_submitted_at TIMESTAMPTZ,
    provider          VARCHAR(50) NOT NULL,
    provider_dispute_id VARCHAR(255),
    provider_response JSONB,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    resolved_at       TIMESTAMPTZ
);

CREATE INDEX idx_dispute_merchant ON disputes(merchant_id, status);
CREATE INDEX idx_dispute_due ON disputes(evidence_due_by) WHERE status = 'needs_response';

-- Double-Entry Ledger (immutable, append-only)
CREATE TABLE ledger_entries (
    entry_id          BIGSERIAL PRIMARY KEY,
    transaction_id    UUID NOT NULL REFERENCES transactions(transaction_id),
    merchant_id       UUID NOT NULL REFERENCES merchants(merchant_id),
    account_type      VARCHAR(30) NOT NULL, -- revenue, liability, asset, fee, interchange
    direction         VARCHAR(10) NOT NULL, -- debit, credit
    amount            BIGINT NOT NULL, -- always positive; direction indicates sign
    currency          CHAR(3) NOT NULL,
    description       VARCHAR(500),
    reference_id      UUID, -- payment_intent_id, refund_id, dispute_id
    reference_type    VARCHAR(30), -- payment_intent, refund, dispute, fee
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- Ensure double-entry balance: sum(debits) = sum(credits) per transaction_id
    CONSTRAINT chk_direction CHECK (direction IN ('debit', 'credit'))
);

CREATE INDEX idx_ledger_txn ON ledger_entries(transaction_id);
CREATE INDEX idx_ledger_merchant ON ledger_entries(merchant_id, created_at);
CREATE INDEX idx_ledger_account ON ledger_entries(account_type, created_at);

-- Idempotency Keys (DynamoDB in practice; shown here for reference)
-- PK: merchant_id#idempotency_key_hash
-- Attributes: key_hash, request_hash, status (in_progress|completed|failed), response_json, created_at, expires_at (TTL)

-- Webhook Events (Kafka topic: payment.webhook.events)
-- Partitioned by merchant_id for ordering per merchant
-- Schema: event_id, merchant_id, type, payload, created_at, delivery_attempts, last_attempt_at, status

-- Reconciliation Records
CREATE TABLE reconciliation_records (
    record_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    merchant_id       UUID NOT NULL REFERENCES merchants(merchant_id),
    provider          VARCHAR(50) NOT NULL,
    settlement_date   DATE NOT NULL,
    provider_report_id VARCHAR(255),
    internal_amount   BIGINT NOT NULL,
    provider_amount   BIGINT NOT NULL,
    difference        BIGINT NOT NULL, -- provider - internal
    status            VARCHAR(20) NOT NULL DEFAULT 'pending', -- pending, matched, mismatched, resolved
    mismatch_reason   VARCHAR(100),
    resolved_at       TIMESTAMPTZ,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (provider, settlement_date, provider_report_id)
);

CREATE INDEX idx_recon_merchant_date ON reconciliation_records(merchant_id, settlement_date);
CREATE INDEX idx_recon_status ON reconciliation_records(status);
```

### Partitioning / Sharding Strategy
| Table | Partition Key | Strategy |
|-------|---------------|----------|
| `payment_intents` | `merchant_id` | Application-level sharding (Citus or manual); 100 shards |
| `transactions` | `merchant_id` | Same shard as payment_intent (colocated) |
| `ledger_entries` | `merchant_id` | Same shard; append-only, no updates |
| `customers` | `merchant_id` | Same shard |
| `payment_methods` | `merchant_id` | Same shard |
| `refunds` | `merchant_id` | Same shard |
| `disputes` | `merchant_id` | Same shard |
| `reconciliation_records` | `merchant_id` | Same shard |

> **Rationale**: Merchant is the natural tenant boundary. All queries are merchant-scoped. Colocation avoids distributed transactions. 100 shards supports 10K TPS (100 TPS/shard) with room to grow.

### Data Lifecycle
| Data | Hot Tier | Warm Tier | Cold Tier | Retention |
|------|----------|-----------|-----------|-----------|
| PaymentIntent, Transaction | Aurora (SSD) | - | S3 Parquet (Glacier) | 7 years (SOX) |
| LedgerEntry | Aurora (SSD) | - | S3 Parquet (Glacier) | 7 years (immutable) |
| WebhookEvent | Kafka (7 days) | S3 (90 days) | S3 Glacier (7 years) | 7 years |
| ProviderResponse | Kafka (7 days) | S3 (90 days) | S3 Glacier (7 years) | 7 years |
| IdempotencyKey | DynamoDB (TTL 24h) | - | - | 24 hours |
| AuditLog | Kafka → OpenSearch (90 days) | S3 (1 year) | S3 Glacier (7 years) | 7 years |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Layer"]
        Merchant["Merchant Server"]
        Customer["Customer Browser/App"]
        Dashboard["Merchant Dashboard"]
    end

    subgraph Edge["Edge / Ingress"]
        DNS["DNS / Geo-Routing"]
        CDN["CDN / WAF"]
        LB["Load Balancer"]
        APIGW["API Gateway\n(Auth, Rate Limit, Idempotency)"]
    end

    subgraph Core["Core Services"]
        PIS["Payment Intent Service"]
        TS["Transaction Service"]
        RS["Routing Service"]
        VS["Vault / Tokenization Service"]
        TDS["3DS Service"]
        WS["Webhook Service"]
        DS["Dispute Service"]
        RecS["Reconciliation Service"]
    end

    subgraph Async["Async / Event Layer"]
        Kafka["Event Bus (Kafka)"]
        DLQ["Dead Letter Queue"]
        Workers["Async Workers\n(Capture, Refund, Webhook Delivery)"]
    end

    subgraph Data["Data Layer"]
        Aurora["Aurora PostgreSQL\n(Primary: PaymentIntent, Transaction, Ledger)"]
        DynamoDB["DynamoDB\n(Idempotency Keys, PaymentMethod Tokens, Config)"]
        S3["S3\n(Audit Logs, Provider Responses, Reconciliation Reports)"]
        OpenSearch["OpenSearch\n(Audit Search, Log Analytics)"]
        Redis["Redis/ElastiCache\n(Rate Limiting, Session, 3DS Challenge State)"]
    end

    subgraph External["External Providers"]
        Prov1["Provider A (Stripe)"]
        Prov2["Provider B (Adyen)"]
        Prov3["Provider C (Braintree)"]
        ProvN["Provider N (Local Acquirers)"]
        ACS["3DS ACS (Issuer)"]
        CardNet["Card Networks"]
    end

    subgraph Security["Security / Compliance"]
        KMS["KMS / HSM"]
        Secrets["Secrets Manager"]
        PCI["PCI DSS Scope\n(Tokenization Vault)"]
    end

    %% Flows
    Customer --> DNS
    Merchant --> DNS
    Dashboard --> DNS
    DNS --> CDN
    CDN --> LB
    LB --> APIGW
    
    APIGW --> PIS
    APIGW --> TS
    APIGW --> VS
    APIGW --> TDS
    APIGW --> WS
    APIGW --> DS
    
    PIS --> Aurora
    PIS --> DynamoDB
    PIS --> Redis
    PIS --> Kafka
    PIS --> RS
    
    RS --> Prov1
    RS --> Prov2
    RS --> Prov3
    RS --> ProvN
    
    TS --> Aurora
    TS --> Kafka
    TS --> RS
    
    VS --> KMS
    VS --> DynamoDB
    VS --> PCI
    
    TDS --> ACS
    TDS --> Redis
    
    WS --> Kafka
    WS --> DynamoDB
    Workers --> Kafka
    Workers --> Prov1
    Workers --> Prov2
    Workers --> WS
    
    RecS --> Aurora
    RecS --> S3
    RecS --> Prov1
    RecS --> Prov2
    
    Kafka --> S3
    Kafka --> OpenSearch
    Kafka --> DLQ
    
    Aurora -.->|CDC| Kafka
    Prov1 -.->|Settlement Files| S3
    Prov2 -.->|Settlement Files| S3
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | TLS termination, auth (API key/JWT validation), rate limiting (token bucket per merchant), idempotency key extraction, request routing, request/response transformation | Kong / AWS API Gateway + Lambda Authorizer |
| **Payment Intent Service** | Create/retrieve/update payment intents; state machine orchestration; coordinate with Routing, Vault, 3DS; emit events to Kafka | Go / Java (Spring Boot); stateless; horizontal scaling |
| **Transaction Service** | Execute provider calls (auth, capture, refund, void); handle provider-specific protocols; manage retries/fallback; write ledger entries | Go; idempotent provider calls; circuit breaker per provider |
| **Routing Service** | Select optimal provider based on: currency, country, card brand, amount, historical success rate, cost, merchant preference; fallback chain | Rules engine (Drools/JSONLogic) + ML scoring; config in DynamoDB/AppConfig |
| **Vault / Tokenization Service** | Tokenize PAN via provider; store/retrieve tokens; manage card metadata (last4, brand, expiry); PCI scope isolation; key rotation | Java/Go; AWS KMS for envelope encryption; HSM for key generation |
| **3DS Service** | Initiate 3DS challenge; handle ACS redirect/challenge flow; manage challenge state (Redis TTL); process challenge result; liability shift determination | Go; Redis for ephemeral challenge state; integrates with provider 3DS SDK |
| **Webhook Service** | Register endpoints; sign payloads (HMAC-SHA256); deliver with exponential backoff (1m, 5m, 15m, 1h, 6h, 24h); DLQ after 72h; idempotent delivery | Go; Kafka consumer groups; DynamoDB for delivery tracking |
| **Dispute Service** | Receive dispute notifications (webhook/poll); track evidence deadlines; submit evidence to provider; update status | Go; scheduled jobs for deadline alerts |
| **Reconciliation Service** | Daily batch: fetch provider settlement reports (SFTP/API/S3); match against internal ledger; flag mismatches; generate resolution tickets | Python/Spark; runs 04:00 UTC; SLA 4hr for manual review |
| **Async Workers** | Process capture (delayed), refund (async), webhook delivery, provider notifications; exactly-once via idempotency keys | Go; Kafka consumers; Step Functions for complex workflows |

### Communication Patterns
| Interaction | Pattern | Protocol |
|-------------|---------|----------|
| Client → API Gateway | Synchronous | HTTPS/REST |
| API Gateway → Core Services | Synchronous | gRPC (internal) / HTTP |
| Core Services → Providers | Synchronous (with async fallback) | HTTPS/REST (provider SDKs) |
| Core Services → Kafka | Asynchronous (fire-and-forget) | Kafka Producer API |
| Kafka → Workers | Asynchronous (consumer groups) | Kafka Consumer API |
| Workers → Providers | Asynchronous (retry with backoff) | HTTPS/REST |
| Reconciliation → Providers | Batch (scheduled) | SFTP / API / S3 |
| CDC (Aurora → Kafka) | Asynchronous (change data capture) | Debezium / Aurora Zero-ETL |

### Request / Data Flow: Payment Authorization (Happy Path)
```mermaid
sequenceDiagram
    participant Customer
    participant Merchant
    participant APIGW as API Gateway
    participant PIS as Payment Intent Service
    participant RS as Routing Service
    participant TS as Transaction Service
    participant Provider as Payment Provider
    participant Kafka
    participant Aurora
    participant WS as Webhook Service

    Customer->>Merchant: Enters card details
    Merchant->>APIGW: POST /payment_intents (idempotency key)
    APIGW->>PIS: Create payment intent
    PIS->>Aurora: INSERT payment_intent (status=requires_payment_method)
    PIS->>Kafka: EVENT payment_intent.created
    PIS-->>APIGW: Return client_secret
    APIGW-->>Merchant: 200 OK {client_secret}
    
    Merchant->>Customer: Return client_secret to SDK
    Customer->>APIGW: POST /payment_intents/{id}/confirm (payment_method)
    APIGW->>PIS: Confirm payment intent
    PIS->>Aurora: UPDATE status=processing
    PIS->>RS: Select provider (currency, country, card brand)
    RS-->>PIS: Provider = Stripe (primary), Adyen (fallback)
    PIS->>TS: Execute authorization
    TS->>Provider: POST /v1/charges (idempotency key)
    Provider-->>TS: 200 {status: succeeded, charge_id: ch_123}
    TS->>Aurora: INSERT transaction (auth, succeeded); INSERT ledger entries
    TS->>Kafka: EVENT transaction.succeeded
    PIS->>Aurora: UPDATE payment_intent status=succeeded
    PIS->>Kafka: EVENT payment_intent.succeeded
    WS->>Kafka: Consume event; queue webhook delivery
    WS->>Merchant: POST /webhook (signed, retry logic)
    Kafka->>Aurora: CDC for audit/replication
```

### Technology Choices Justification
| Choice | Rationale |
|--------|-----------|
| **Aurora PostgreSQL Global DB** | ACID for ledger; multi-region active-active with <1s replication; PostgreSQL compatibility; supports Citus for sharding |
| **DynamoDB** | Single-digit ms latency for idempotency keys (critical path); TTL auto-expiry; 10K+ TPS; serverless scaling |
| **Kafka (MSK)** | Durable event log; replay for reconciliation; exactly-once semantics; 7-day retention; partitions for ordering |
| **Redis/ElastiCache** | Sub-ms latency for rate limiting, 3DS challenge state, session; cluster mode for scaling |
| **S3 + Glacier** | Cost-effective immutable storage for audit, provider responses, reconciliation reports; lifecycle policies |
| **OpenSearch** | Full-text search on audit logs; compliance queries; log analytics |
| **KMS / CloudHSM** | FIPS 140-2 Level 3 for key management; envelope encryption; automatic rotation |
| **Step Functions** | Orchestrate multi-step workflows (capture → refund → webhook) with built-in retry, timeout, error handling |
| **EventBridge** | Decouple services; route events to Lambda/Step Functions; schema registry |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Payment Authorization with 3DS Challenge
```mermaid
sequenceDiagram
    participant Customer
    participant Merchant
    participant APIGW
    participant PIS
    participant RS
    participant TS
    participant Provider
    participant ACS as 3DS ACS
    participant Redis
    participant Aurora
    participant Kafka

    Note over Customer,Merchant: 1. Payment Intent Creation
    Merchant->>APIGW: POST /payment_intents {amount, currency, payment_method_types}
    APIGW->>PIS: Create
    PIS->>Aurora: INSERT (status=requires_payment_method)
    PIS->>Kafka: EVENT created
    PIS-->>Merchant: {client_secret, payment_intent_id}

    Note over Customer,Merchant: 2. Client-side: Collect card, call confirm
    Merchant->>Customer: Return client_secret
    Customer->>APIGW: POST /payment_intents/{id}/confirm {payment_method, return_url}
    APIGW->>PIS: Confirm
    PIS->>Aurora: UPDATE status=processing
    PIS->>RS: Route (currency=EUR, country=DE, brand=Visa) → Provider=Adyen
    PIS->>TS: Authorize

    Note over TS,Provider: 3. Provider returns 3DS challenge required
    TS->>Provider: POST /authorize (3DS requested)
    Provider-->>TS: {status: requires_action, three_ds: {acs_url, creq, challenge_id}}
    TS->>Redis: SET challenge:{challenge_id} {payment_intent_id, return_url} EX 300
    TS->>Aurora: INSERT transaction (status=pending, three_ds_challenge_id)
    TS-->>PIS: {next_action: redirect_to_url, acs_url, creq}
    PIS-->>Merchant: {next_action: {type: redirect_to_url, url: acs_url}}

    Note over Customer,ACS: 4. Customer completes 3DS challenge
    Merchant->>Customer: Redirect to ACS URL (in iframe or full page)
    Customer->>ACS: Enters OTP / biometric
    ACS->>Provider: Challenge result (CRes)
    Provider->>TS: POST /webhook (3DS result) OR Merchant redirects to return_url
    
    alt Provider webhook (preferred)
        Provider->>APIGW: POST /webhook/provider {challenge_id, result: success}
        APIGW->>TS: Handle 3DS result
    else Return URL redirect
        Customer->>Merchant: Redirect to return_url?payment_intent_id=...
        Merchant->>APIGW: POST /payment_intents/{id}/confirm_3ds {challenge_id}
        APIGW->>TS: Handle 3DS result
    end

    Note over TS,Provider: 5. Complete authorization
    TS->>Redis: GET challenge:{challenge_id} → payment_intent_id
    TS->>Provider: POST /authorize/confirm {challenge_id, cres}
    Provider-->>TS: {status: succeeded, charge_id, eci, cavv}
    TS->>Aurora: UPDATE transaction (status=succeeded, eci, cavv); INSERT ledger
    TS->>Kafka: EVENT transaction.succeeded
    PIS->>Aurora: UPDATE payment_intent status=succeeded
    PIS->>Kafka: EVENT payment_intent.succeeded
    Redis->>Redis: DEL challenge:{challenge_id}
```

### Concurrency Handling
| Scenario | Mechanism |
|----------|-----------|
| **Duplicate confirm requests** | Idempotency key on `/confirm`; `SELECT FOR UPDATE` on payment_intent row; in-progress returns `409 Conflict` |
| **Concurrent capture + refund** | Row-level lock on payment_intent; capture checks `status = requires_capture`; refund checks `status = succeeded` and `amount_captured > amount_refunded` |
| **Concurrent webhook + API update** | Optimistic locking with `version` column on payment_intent; webhook processing uses `WHERE version = X` |
| **Provider timeout during auth** | Transaction stays `pending`; reconciliation job matches provider settlement; async worker polls provider status |
| **3DS challenge race** | Redis `SETNX` for challenge state; TTL 5 min; only first request processes challenge result |

### Consistency Model
| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **PaymentIntent state transitions** | Strong (Aurora) | Financial correctness; no double-charge |
| **Ledger entries** | Strong (Aurora, single transaction) | Double-entry balance invariant |
| **Idempotency key check** | Strong (DynamoDB conditional write) | Prevent duplicate processing |
| **Provider call + local write** | Eventual (Saga) | Provider is external; compensate via refund/void |
| **Webhook delivery** | At-least-once + idempotent | Merchant must handle duplicates |
| **Reconciliation** | Eventual (daily batch) | Provider reports delayed T+1 |
| **Analytics / Dashboard** | Eventual (CDC → Kafka → OpenSearch) | Read replicas acceptable |

### Caching Strategy
| Cache | Key | TTL | Invalidation | Consistency Impact |
|-------|-----|-----|--------------|-------------------|
| **Provider Routing Rules** | `routing:{merchant_id}:{currency}:{country}` | 5 min | AppConfig deployment event | Stale routing → suboptimal provider (safe) |
| **Merchant Config** | `merchant:{merchant_id}` | 10 min | On update (webhook from admin API) | Stale config → wrong webhook URL (retried) |
| **3DS Challenge State** | `challenge:{challenge_id}` | 5 min (TTL) | Auto-expiry; DEL on completion | Lost challenge → customer re-auth (safe) |
| **Rate Limit Counters** | `ratelimit:{merchant_id}:{window}` | 1 min (sliding) | Auto-expiry | Over-count → false positive 429 (safe, retryable) |
| **PaymentMethod Token Lookup** | `pm_token:{token}` | 1 hour | On detach/update | Stale token → 404 (client retries) |

### Asynchronous Processing
| Queue / Topic | Consumer | Retry Policy | DLQ Condition |
|---------------|----------|--------------|---------------|
| `payment.intent.created` | Webhook Service, Analytics | N/A (fire-and-forget) | N/A |
| `transaction.succeeded` | Webhook Service, Ledger Writer, Reconciliation | 3× exponential (1m, 5m, 15m) | After 3 failures → DLQ |
| `capture.requested` | Capture Worker | 5× (1m, 5m, 15m, 1h, 6h) | After 5 failures → DLQ + alert |
| `refund.requested` | Refund Worker | 5× (same) | After 5 failures → DLQ + alert |
| `webhook.delivery` | Webhook Delivery Worker | 8× over 72h (1m, 5m, 15m, 1h, 6h, 12h, 24h, 48h) | After 72h → DLQ + alert |
| `provider.webhook` | Provider Webhook Handler | 3× immediate | After 3 → DLQ + alert |
| `reconciliation.daily` | Reconciliation Worker | N/A (scheduled) | Manual intervention |

**Ordering Guarantee**: Kafka partitions by `merchant_id` → per-merchant ordering preserved.

### Failure Scenarios & Recovery

| Failure Point | Detection | Recovery Mechanism |
|---------------|-----------|-------------------|
| **Provider timeout on auth** | Client receives 504; transaction stuck `pending` | Async worker polls provider `/charges/{id}` every 5m; reconciliation matches settlement |
| **Provider returns 5xx** | Circuit breaker opens (5 errors in 10s) | Fallback to secondary provider; circuit half-open after 30s |
| **Provider returns decline (card_declined)** | Immediate response | Return decline to merchant; no retry (idempotent key prevents double-charge) |
| **Network partition (region)** | Health checks fail; Aurora Global DB promotes replica | Traffic routed via Route 53 to healthy region; Aurora promotes in <30s |
| **Aurora primary failure** | RDS failover (typically <30s) | Application retries with exponential backoff; read replicas serve reads |
| **Kafka broker loss** | ISR shrink; controller election | MSK multi-AZ; producers ack=all; consumers rebalance |
| **Webhook delivery fails permanently** | DLQ alert after 72h | Ops team inspects DLQ; manual replay via admin API |
| **Reconciliation mismatch > threshold** | Daily job finds difference > $100 or > 0.1% | Auto-create Jira ticket; ops investigates provider report vs ledger |
| **3DS ACS unavailable** | Challenge initiation fails | Return `provider_unavailable`; merchant can retry or use fallback provider |
| **Idempotency key collision (different body)** | Hash mismatch on duplicate request | Return `400 idempotency_key_reused`; client must generate new key |

### Bottleneck Analysis
| Bottleneck | Cause | Mitigation |
|------------|-------|------------|
| **Aurora write throughput (ledger)** | Every transaction = 2+ ledger entries + payment_intent update | Batch ledger writes (group commit); partition by merchant; consider separate ledger DB |
| **Provider API latency** | External HTTP call (100-500ms) blocks worker | Async processing; connection pooling; keep-alive; regional provider endpoints |
| **Idempotency key lookup (DynamoDB)** | Critical path on every mutating request | DAX cache for hot keys; provisioned capacity with burst |
| **Webhook delivery backlog** | Merchant endpoint slow/down; 500M/day | Priority lanes (critical: succeeded/failed); KEDA autoscaling on queue lag |
| **3DS challenge state (Redis)** | 5K concurrent challenges; TTL management | Cluster mode; Lua script for atomic check-and-set |
| **Reconciliation runtime** | 100M txns/day matching | Incremental reconciliation (hourly); Spark on EMR; partition by provider/date |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
| Layer | Scaling Mechanism |
|-------|-------------------|
| **API Gateway** | AWS API Gateway (managed, auto-scales) or Kong on EKS (HPA on CPU/RPS) |
| **Payment Intent Service** | Stateless pods on EKS; HPA on custom metric (queue depth + latency); 100+ replicas |
| **Transaction Service** | Stateless; HPA on Kafka consumer lag; max 200 replicas |
| **Routing Service** | In-memory rules; scale with API layer; config via AppConfig (push) |
| **Vault Service** | Stateless; HPA on RPS; DynamoDB scales automatically |
| **3DS Service** | Stateless; Redis Cluster for challenge state (sharded by challenge_id) |
| **Webhook Service** | Kafka consumer groups; KEDA scaler on consumer lag; priority topics |
| **Async Workers** | Step Functions (managed) or EKS + KEDA; scale on queue depth |
| **Aurora** | Read replicas (15 max); Global DB (5 secondary regions); Citus sharding for writes |
| **DynamoDB** | On-demand or provisioned with auto-scaling; global tables for multi-region |
| **Kafka (MSK)** | Add partitions (max 200 per topic); add brokers; tiered storage |
| **Redis (ElastiCache)** | Cluster mode (90 shards); read replicas |

### Load Balancing
| Level | Mechanism |
|-------|-----------|
| **Global (Region)** | Route 53 latency-based routing + health checks; failover in <60s |
| **Regional (AZ)** | ALB / NLB across 3 AZs; cross-zone load balancing enabled |
| **Service (Pod)** | Kubernetes Service (kube-proxy IPVS) or gRPC LB (Envoy sidecar) |
| **Database** | Aurora reader endpoint (round-robin across replicas); writer endpoint (single primary) |
| **Cache** | Client-side consistent hashing (Redis Cluster) |

### Fault Tolerance
| Component | Redundancy | Failover Time | Data Loss Risk |
|-----------|------------|---------------|----------------|
| **API Gateway** | Multi-AZ (managed) | < 10s | None (stateless) |
| **Core Services** | 3+ replicas across AZs | < 30s (pod reschedule) | None (stateless) |
| **Aurora Primary** | 1 primary + 2 replicas (same region) | < 30s (RDS failover) | Zero (synchronous replication) |
| **Aurora Global** | Primary region + 2 secondary regions | < 60s (promote) | < 1s (async replication lag) |
| **DynamoDB** | 3 AZs (standard) / Global Tables | < 1s | Zero (synchronous within region) |
| **Kafka (MSK)** | 3 AZs; ISR replication factor 3 | < 30s (controller election) | Zero (acks=all) |
| **Redis** | Cluster mode + replicas per shard | < 10s (failover) | Possible (async replication) — mitigated by TTL |
| **S3** | 3 AZs + Cross-Region Replication | Immediate | Zero (11 9's durability) |

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 5 min (region) | Active-active multi-region; Route 53 failover; Aurora Global DB promotion |
| **RPO (Recovery Point Objective)** | < 1 sec (region) | Aurora synchronous replication within region; async cross-region (<1s lag) |
| **RTO (Global)** | < 15 min | Pre-warmed secondary regions; automated failover runbooks |
| **RPO (Global)** | < 5 sec | Aurora Global DB async replication; Kafka MirrorMaker for event replay |
| **Backup** | Daily snapshots + PITR | Aurora: continuous backup (PITR 7 days); S3: versioning + CRR |
| **Chaos Engineering** | Monthly | Simulate AZ loss, region loss, provider outage, network partition |

### Performance Optimization
| Optimization | Impact |
|--------------|--------|
| **Connection Pooling** | PgBouncer for Aurora (1000+ connections → 100 pooled); reduces latency 20% |
| **Prepared Statements** | All SQL parameterized; plan cache hit > 95% |
| **Batch Ledger Writes** | Group 100 transactions per commit; reduces fsync overhead 10× |
| **Provider Connection Pool** | Keep-alive + HTTP/2; regional endpoints; reduces handshake latency |
| **Async Capture** | Deferred capture (T+0 to T+7) offloads peak; worker processes in batches |
| **Webhook Batching** | Batch 100 webhooks per HTTP request to merchant (if supported) |
| **CDN for Static Assets** | SDK, docs, dashboard assets via CloudFront; reduces origin load |
| **Read Replicas for Dashboard** | Offload analytical queries from primary; 5-10 replicas |

---

## 9. Security & Data Protection

### Authentication
| Layer | Mechanism |
|-------|-----------|
| **Merchant API** | API Key (sk_live_...) validated at API Gateway; HMAC for webhook signing |
| **Customer SDK** | Publishable key (pk_live_...); client-side tokenization; no secret exposure |
| **Dashboard / Admin** | OAuth 2.0 / OIDC via Cognito; MFA enforced; short-lived JWT (15 min) |
| **Service-to-Service** | mTLS (SPIFFE/SPIRE) or IAM roles for service accounts (IRSA) |

### Authorization
| Resource | Model |
|----------|-------|
| **Payment Intents** | Merchant-scoped; API key tied to merchant_id; cannot access other merchants |
| **Refunds/Disputes** | Role-based: `finance` can refund; `support` can view; `admin` full access |
| **Webhook Endpoints** | Merchant owns; can register/test/delete own endpoints |
| **Reconciliation** | `finance` + `ops` roles; audit trail on all access |
| **Vault/Tokenization** | Service-only access; no direct merchant API |

### Data Encryption
| State | Mechanism |
|-------|-----------|
| **In Transit** | TLS 1.3 everywhere (ALB, API Gateway, inter-service mTLS, provider connections) |
| **At Rest (Aurora)** | AWS KMS managed keys (AES-256); envelope encryption; automatic rotation annually |
| **At Rest (DynamoDB)** | AWS owned key (default) or customer-managed KMS key |
| **At Rest (Kafka/S3)** | SSE-KMS (customer-managed); S3 bucket keys |
| **At Rest (Redis)** | In-transit TLS; at-rest encryption (ElastiCache) |
| **Secrets (API keys, provider creds)** | AWS Secrets Manager + KMS; automatic rotation (30 days for provider creds) |
| **Card Data (PAN)** | **Never stored**; tokenized at provider; only token (pm_...) in DynamoDB; PCI SAQ A |

### PII / Sensitive Data Handling
| Data | Classification | Handling |
|------|----------------|----------|
| **Card PAN** | PCI Level 1 | Never touches our systems; provider iframe/Elements; token only |
| **Card CVV** | PCI | Never stored; never logged; provider handles |
| **Customer Email/Name** | PII | Encrypted at rest; access logged; GDPR deletion API |
| **IP Address** | PII | Hashed for fraud; not stored raw > 30 days |
| **Merchant Bank Details** | Financial | Encrypted; Secrets Manager; access via IAM policy |
| **Audit Logs** | Compliance | Immutable; no PII in structured fields; search via OpenSearch with field-level security |

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **API Abuse (credential stuffing)** | Rate limiting per API key (token bucket: 1000 req/min burst, 100 sustained); WAF rules |
| **Card Testing (enum attacks)** | Velocity checks per card fingerprint; 3DS enforcement on suspicious; honeypot endpoints |
| **Refund Fraud** | Refund limits per payment_intent (max 100% captured); dual approval for >$10K |
| **Webhook Replay** | Timestamp in signature; 5-min tolerance; idempotent processing by merchant |
| **DDoS** | CloudFront + WAF + Shield Advanced; rate-based rules; geo-blocking |
| **Insider Threat** | Least privilege; all admin actions audited; break-glass access with approval |

### Audit Logging
| Event | Logged Fields | Retention |
|-------|---------------|-----------|
| **Payment Created/Updated** | merchant_id, payment_intent_id, user_id, old_status, new_status, amount, ip | 7 years |
| **Provider Call** | provider, request_id, response_code, latency_ms, sanitized_request/response | 7 years |
| **Refund/Dispute** | actor, role, amount, reason, evidence_hash | 7 years |
| **Config Change** | actor, resource, old_value, new_value | 7 years |
| **Access (Admin)** | actor, resource, action, result | 7 years |
| **Key Rotation** | key_id, old_version, new_version, actor | 7 years |

> All audit logs → Kafka → S3 (Parquet, partitioned by date) → OpenSearch (searchable 90 days) → Glacier (7 years)

---

## 10. Observability & Operations

### Metrics
| Category | Key Metrics | Alert Threshold |
|----------|-------------|-----------------|
| **Business** | `payment_volume`, `payment_success_rate`, `auth_rate_by_provider`, `refund_rate`, `dispute_rate`, `revenue` | Success rate < 99.5% (5m); Auth rate drop > 5% vs baseline |
| **Latency** | `api_latency_p50/p95/p99`, `provider_latency_p99`, `webhook_delivery_latency` | p99 > 500ms (auth); p99 > 2s (webhook) |
| **Availability** | `api_error_rate_5xx`, `provider_error_rate`, `kafka_consumer_lag` | 5xx > 0.1%; consumer lag > 10K |
| **Infrastructure** | `aurora_cpu`, `aurora_connections`, `dynamodb_throttles`, `kafka_under_replicated` | CPU > 80%; throttles > 0; under-replicated > 0 |
| **Queue Health** | `capture_queue_depth`, `refund_queue_depth`, `webhook_queue_depth`, `dlq_size` | Depth > 10K; DLQ > 0 |
| **Reconciliation** | `reconciliation_mismatch_count`, `reconciliation_mismatch_amount`, `reconciliation_duration` | Mismatch > $1000 or > 0.1%; duration > 2hr |

### Logging
- **Format**: JSON structured logs (ECS format)
- **Correlation ID**: `x-request-id` propagated through all services; `payment_intent_id` for payment flows
- **Levels**: `DEBUG` (dev), `INFO` (prod request/response), `WARN` (retryable errors), `ERROR` (failures)
- **Sampling**: 100% for errors; 10% for success (adjustable)
- **Fields**: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `merchant_id`, `payment_intent_id`, `message`, `context`

### Distributed Tracing
- **Implementation**: OpenTelemetry SDK → OTLP → AWS X-Ray / Jaeger
- **Coverage**: 100% of API requests; 100% of provider calls; 100% of async workflows
- **Key Spans**: `API Gateway → PaymentIntentService → RoutingService → TransactionService → Provider`
- **Attributes**: `merchant_id`, `payment_intent_id`, `provider`, `amount`, `currency`, `status`
- **Sampling**: Tail-based (keep errors + slow traces); 10% head sampling for success

### Alerting
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| **PaymentSuccessRateDrop** | Success rate < 99.5% over 5m | P1 (page) | Check provider status; failover routing; check circuit breakers |
| **ProviderOutage** | Provider error rate > 50% over 2m | P1 (page) | Enable fallback; notify provider; check provider status page |
| **AuroraFailover** | Primary instance unavailable | P1 (page) | Verify promotion; check replica lag; monitor connections |
| **KafkaConsumerLag** | Lag > 10K for 5m | P2 (ticket) | Scale consumers; check processing errors; check DLQ |
| **WebhookDLQGrowth** | DLQ size > 0 for 15m | P2 (ticket) | Inspect DLQ; fix merchant endpoint; replay |
| **ReconciliationMismatch** | Mismatch amount > $1000 or count > 100 | P2 (ticket) | Run reconciliation drill-down; contact provider |
| **IdempotencyKeyThrottle** | DynamoDB throttles > 10/min | P3 (ticket) | Increase capacity; check for hot keys |
| **CertificateExpiry** | TLS cert < 30 days | P3 (ticket) | ACM auto-renewal; verify |

### Operational Recovery
| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Provider returns 5xx** | Check provider status page; review error codes; check circuit breaker metrics | 1. Confirm fallback active 2. Increase circuit breaker timeout 3. Contact provider support 4. Monitor recovery |
| **Aurora high CPU** | Identify top queries (pg_stat_statements); check for missing indexes; check connection count | 1. Kill runaway queries 2. Add read replica 3. Optimize query 4. Scale instance class |
| **Webhook delivery stuck** | Check DLQ; check merchant endpoint health; check queue depth | 1. Pause non-critical webhooks 2. Fix merchant endpoint 3. Replay DLQ 4. Resume |
| **Reconciliation mismatch** | Compare internal ledger vs provider report; identify missing/duplicate transactions | 1. Run detailed diff report 2. Identify root cause (timeout, partial capture, fee diff) 3. Adjust ledger via compensating entry 4. Update matching logic |
| **3DS challenge failures** | Check ACS availability; check challenge timeout config; check Redis connectivity | 1. Verify Redis cluster health 2. Increase challenge TTL 3. Fallback to provider without 3DS (if liability acceptable) |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|------------------------|
| **Aurora PostgreSQL for Ledger** | ACID, double-entry integrity, complex reconciliation queries, multi-region Global DB | CockroachDB (stronger consistency but higher latency), DynamoDB (no transactions across entities), Spanner (cost, vendor lock-in) |
| **Saga for Provider Calls** | Provider is external; cannot 2PC; compensation via refund/void is natural | 2PC (not feasible across providers), Choreography (hard to debug, no central visibility) |
| **Idempotency Keys on Every Mutation** | Network failures require safe retries; exactly-once effect via at-least-once + dedup | Natural idempotency (not possible for charge), Optimistic locking only (doesn't handle client retry) |
| **Tokenization at Provider** | PCI SAQ A (lowest scope); no PAN in our systems | Self-hosted vault (PCI Level 1, high cost, operational burden) |
| **Kafka for Event Backbone** | Durability, replay, exactly-once, ordering per merchant, ecosystem | Kinesis (less tooling, no exactly-once), Pulsar (operational complexity), SQS (no replay, no ordering) |
| **Active-Active Multi-Region** | RPO < 1s, RTO < 5 min; regulatory data residency | Active-passive (higher RPO/RTO), Single-region (not compliant) |
| **Daily Batch Reconciliation** | Provider reports are T+1; real-time not possible | Real-time webhook reconciliation (incomplete; provider doesn't send all events) |
| **Step Functions for Async Workflows** | Built-in retry, timeout, error handling, visual debugging | Custom state machine (reinventing wheel), Temporal (additional infrastructure) |

### Alternatives Considered & Rejected
| Alternative | Why Rejected |
|-------------|--------------|
| **Single Provider (Stripe only)** | Vendor lock-in; no fallback; higher cost; regulatory risk |
| **No Idempotency Keys** | Unsafe retries → double charges; violates NFR7 |
| **Eventual Consistency for Ledger** | Financial audit requires strong consistency; double-entry invariant |
| **Synchronous Webhook Delivery** | Blocks payment flow; merchant downtime = payment failure |
| **Self-Hosted Kafka on EKS** | Operational burden; MSK managed is cost-effective at scale |
| **DynamoDB for All Data** | No foreign keys; complex joins for reconciliation; no ACID transactions across tables |
| **Choreography for Sagas** | Debugging distributed flow across 5+ services is nightmare; no central compensation logic |

### Bottlenecks & Limitations
| Limitation | Impact | Mitigation Path |
|------------|--------|-----------------|
| **Aurora Write Throughput** | ~100K writes/sec per writer; ledger is write-heavy | Shard by merchant (Citus); batch commits; separate ledger cluster |
| **Provider Latency Variance** | 100ms–5s; affects p99 | Async capture; circuit breaker; regional provider endpoints |
| **3DS Challenge UX** | Customer drop-off during challenge | Native SDK (in-app); frictionless flow (3DS 2.2); risk-based auth |
| **Reconciliation Manual Effort** | 0.01% mismatch = 10K txns/day manual review | ML-assisted matching; provider API improvements; automated fee modeling |
| **PCI Scope Creep** | Any new feature touching card data expands scope | Strict architecture review; tokenization mandate; provider iframe only |

### Future Improvements
| Improvement | Effort | Value |
|-------------|--------|-------|
| **Real-Time Reconciliation via Provider Webhooks** | Medium | Reduce mismatch detection from T+1 to minutes |
| **ML-Based Smart Routing** | High | Optimize success rate + cost; dynamic per transaction |
| **Network Tokenization (Visa/Mastercard)** | Medium | Higher auth rates; automatic card updates; reduced PCI |
| **Embedded Finance (Issuing, Banking)** | Very High | New revenue streams; platform play |
| **Global Instant Payments (FedNow, RTP, SEPA Instant)** | High | T+0 settlement; 24/7/365; competitive differentiation |
| **Unified Commerce (Online + In-Store)** | High | Single merchant view; omnichannel reconciliation |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Double-Entry Ledger in Aurora PostgreSQL** — Financial correctness demands ACID; ledger is the system of record; multi-region Global DB for <1s RPO.
2. **Saga Pattern for Provider Integration** — External providers cannot participate in 2PC; each step (auth, capture, refund) has a compensating action (void, refund); orchestrated for visibility.
3. **Idempotency Keys on Every Mutating Operation** — Client-generated keys + DynamoDB conditional writes + 24hr TTL = exactly-once effect from at-least-once delivery.
4. **Provider Tokenization for PCI SAQ A** — PAN never touches our infrastructure; provider Elements/iframe handles collection; we store only tokens.
5. **Kafka as Immutable Event Backbone** — Audit log, reconciliation source, webhook trigger, CDC pipeline; 7-day retention + S3 Glacier for 7-year compliance.

### Biggest Technical Challenges
1. **Exactly-Once Across Provider Boundary** — Solved by idempotency keys passed to provider + reconciliation as safety net.
2. **3DS Challenge State Management** — Ephemeral, time-bound, must survive region failover → Redis Cluster with TTL + cross-region replication.
3. **Reconciliation at Scale** — 100M txns/day matching against provider reports with fees, FX, timing differences → incremental Spark jobs + ML-assisted matching.
4. **Multi-Region Active-Active for Financial Data** — Aurora Global DB async replication <1s; application handles conflict resolution via merchant partitioning.
5. **Webhook Delivery Reliability at 500M/day** — Priority lanes, exponential backoff, DLQ, KEDA autoscaling, merchant health scoring.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Latency** | Strong consistency for ledger (sync replication) | ~5ms added latency per write |
| **Vendor Lock-in vs Best-of-Breed** | Multi-provider abstraction + tokenization | Integration complexity; routing logic |
| **Sync vs Async Capture** | Async (delayed capture) for peak shaving | Merchant sees `requires_capture` state longer |
| **Build vs Buy (Vault)** | Provider tokenization (buy) | Less control; provider-dependent token format |
| **Orchestration vs Choreography** | Orchestration (Step Functions) for sagas | Centralized coordinator = single point of failure (mitigated by managed service) |

### Potential Follow-up Questions
1. **How do you handle partial captures?** — Capture amount ≤ authorized amount; multiple captures allowed up to auth amount; each capture creates transaction + ledger entries; auth expires in 7 days (Visa) / 30 days (Amex).
2. **What if provider doesn't support idempotency keys?** — Generate our own key; store mapping (our_key → provider_request_id); on retry, check provider status via GET before retrying.
3. **How do you handle FX settlement?** — Store amounts in minor units of transaction currency; ledger entries in settlement currency (merchant payout currency) using daily FX rate from provider; reconciliation matches in settlement currency.
4. **How do you prevent double-refund?** — Refund checks `amount_refunded < amount_captured` in same transaction as ledger write; idempotency key on refund request.
5. **What happens during region failover mid-payment?** — PaymentIntent state in Aurora Global DB replicates <1s; in-flight provider call may complete in old region; reconciliation catches it; client retries with same idempotency key → new region processes or returns stored result.
6. **How do you test failure scenarios?** — Chaos engineering: kill pods, inject latency, fail providers, partition network; contract tests with provider sandboxes; synthetic transactions 24/7.
7. **How do you handle merchant onboarding risk?** — Separate KYC service; risk scoring; dynamic limits (velocity, amount); reserve/hold for high-risk; monitoring dashboard.
8. **How do you handle provider fee changes?** — Fee schedule in DynamoDB/AppConfig; applied at capture time; reconciliation validates fee amount; versioned fee schedules for audit.

---

*Document Version: 1.0*  
*Generated following Generic_format.md template*  
*Sources: grokking-system-design, awesome-system-design, system-design-explainer/NOTES.md, system-design-primer*