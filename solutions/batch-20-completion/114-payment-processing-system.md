# System Design: Design a Payment Processing System

## 1. Problem Understanding

### Problem Statement
Design a payment processing system that handles the end-to-end lifecycle of financial transactions — from payment initiation through authorization, capture, settlement, refund, and reconciliation — while ensuring exactly-once semantics, ACID guarantees for money movement, regulatory compliance (PCI DSS, SOC 2), and horizontal scalability to handle peak loads of 10,000+ TPS.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What payment methods must be supported? | Credit/debit cards (Visa, Mastercard, Amex, Discover, UnionPay, JCB, local schemes), digital wallets (Apple Pay, Google Pay, Samsung Pay), ACH/bank transfers, SEPA Direct Debit, BNPL (Klarna, Affirm, Afterpay) |
| Who are the primary actors? | Merchants (initiate payments, manage refunds), Customers (provide payment details, complete 3DS), Payment Networks/Processors (external acquirers), Internal Operations (reconciliation, disputes, compliance), Risk/Fraud Service (synchronous scoring) |
| What is the transaction volume? | 10,000 TPS peak, ~500M transactions/month, ~16.7M daily |
| What are the latency requirements? | < 500ms p99 for charge authorization (including provider round-trip); < 200ms for tokenization; < 100ms for webhook acknowledgment |
| Is multi-currency required? | Yes, 135+ currencies with FX at authorization and settlement |
| What compliance standards apply? | PCI DSS Level 1, SOC 2 Type II, GDPR, PSD2/SCA (3DS2), local regulations (RBI, PBOC, etc.) |
| How are disputes/chargebacks handled? | Automated evidence submission via provider APIs, manual review queue for high-value, arbitration tracking, representment workflow |
| Is this a gateway or processor? | **Payment Processor** — we sit between merchant and acquirers/networks, managing routing, tokenization, ledger, and reconciliation. Not an issuer or acquirer. |

### Scope & Assumptions
**In Scope:**
- Payment intent creation, authorization, capture (full/partial), refund (full/partial/multiple), void
- Multi-processor routing with intelligent fallback (success rate, cost, latency, health)
- 3D Secure 2.0 authentication flow (frictionless + challenge, delegated authentication ready)
- Tokenization & secure vault for stored payment methods (network tokens + provider tokens)
- Webhook/event delivery with retry, exponential backoff, ordering guarantees, dead-letter queue
- Daily batch reconciliation against processor settlement reports + exception management
- Dispute/chargeback lifecycle: notification, evidence compilation, submission, arbitration, resolution
- PCI SAQ A compliance via client-side tokenization (hosted fields/iframe); no PAN touches our systems
- Immutable audit trail with 7-year retention for financial audit and compliance

**Out of Scope:**
- Merchant onboarding, KYC, underwriting (separate merchant platform)
- Payout/settlement to merchant bank accounts (separate settlement system)
- Fraud decision engine (integrate via synchronous webhook; we provide risk signals)
- Issuer-side processing (3DS ACS, card issuance)
- Cryptocurrency, cash-based, or alternative payment rails not listed above
- Recurring billing/subscription engine (separate service; we process individual payments)
- Tax calculation, invoicing, or accounting integration

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **Merchant** | Creates payment intents via API, receives webhooks, manages refunds/disputes via dashboard |
| **Customer** | Enters payment details via hosted fields/iframe, completes 3DS challenge, uses saved payment methods |
| **Payment Processor/Network** | External acquirers (Stripe, Adyen, Braintree, Worldpay, Checkout.com, local: Razorpay, PayU, iDEAL, Sofort, UPI, Pix) |
| **Card Networks** | Visa, Mastercard, Amex, Discover, UnionPay, JCB, Cartes Bancaires, Interac, local schemes |
| **Internal Ops** | Reconciliation team (daily matching), Dispute analysts (evidence, representment), Compliance auditors (PCI, SOC2) |
| **Risk/Fraud Service** | External service called synchronously during authorization (< 100ms SLA) |
| **Finance Team** | Settlement review, FX management, fee verification, regulatory reporting |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Create payment intent with amount, currency, metadata, capture_method (automatic/manual), payment_method_types | P0 |
| FR2 | Tokenize payment method (card, wallet, bank account) via client-side iframe/hosted fields; return token | P0 |
| FR3 | Authorize payment with 3DS2 support (frictionless flow, challenge flow, delegated authentication) | P0 |
| FR4 | Capture authorized payment (full or partial, multiple partial captures up to authorized amount) | P0 |
| FR5 | Refund captured payment (full or partial, multiple partial refunds up to net captured amount) | P0 |
| FR6 | Void uncaptured authorization (full release of hold) | P0 |
| FR7 | Multi-processor routing: primary selection by success rate × cost × latency; fallback on soft decline, timeout, circuit open | P0 |
| FR8 | Webhook/event delivery for all state changes with retry (exponential backoff), ordering per merchant, DLQ after max retries | P0 |
| FR9 | Idempotency keys on all mutating operations (create intent, confirm, capture, refund, void, tokenize) | P0 |
| FR10 | Daily batch reconciliation: fetch processor settlement files, match against ledger, generate exception report | P0 |
| FR11 | Dispute/chargeback lifecycle: receive notification, auto-compile evidence, submit via provider API, track to resolution | P1 |
| FR12 | Merchant dashboard: transaction search/filter/export, retry failed payments, download reconciliation reports | P1 |
| FR13 | Stored payment methods: save (with consent), list, update billing details, detach, network token lifecycle | P1 |
| FR14 | PCI SAQ A compliance: no raw PAN in logs, memory, or storage; tokenization at edge via hosted fields | P0 |
| FR15 | Immutable audit log: every state transition with actor, timestamp, request_id, diff (before/after) | P0 |
| FR16 | Network token support: provision, lifecycle management (expiry, refresh), higher auth rates | P1 |
| FR17 | FX handling: presentment currency → settlement currency; rate locked at authorization; ledger in both currencies | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target | Rationale |
|----|-------------|--------|-----------|
| NFR1 | **Availability** | 99.99% (52.6 min downtime/year) | Payment downtime = direct revenue loss for merchants |
| NFR2 | **Latency (p99)** | Charge: < 500ms; Tokenize: < 200ms; Webhook ack: < 100ms | Checkout abandonment increases exponentially > 3s |
| NFR3 | **Throughput** | 10,000 TPS peak; 1,000 TPS sustained | Black Friday / holiday peaks; 5× peak factor |
| NFR4 | **Consistency** | Strong (linearizable) for ledger/balances/PI state; Eventual for analytics/webhooks | Money cannot be eventually consistent; audit requires linearizable history |
| NFR5 | **Durability** | Zero data loss (RPO = 0); RTO < 15 min for primary region | Financial audit requirement; regulatory compliance |
| NFR6 | **Scalability** | Horizontal scaling to 50k TPS with 6-month headroom | Business growth + unpredictable peak spikes |
| NFR7 | **Security** | PCI DSS Level 1; AES-256 at rest; TLS 1.3 in transit; KMS-managed CMK per service/merchant | Regulatory requirement; customer trust |
| NFR8 | **Auditability** | Immutable audit trail retained 7 years; tamper-evident (hash chaining) | Compliance, dispute evidence, forensic analysis |
| NFR9 | **Multi-region** | Active-active in 2 regions (us-east-1, eu-west-1); < 100ms cross-region latency | GDPR data residency, disaster recovery, latency |
| NFR10 | **Observability** | 100% request tracing; p50/p95/p99 latency; error rates; business metrics (success rate, volume) | Operational excellence; SLO-based alerting |

### Out of Scope
- Merchant KYC/onboarding flow
- Payout/settlement to merchant bank accounts
- Fraud decision engine (integrate only)
- Cryptocurrency, cash-based payments
- Issuer-side processing (3DS ACS)
- Recurring billing engine (separate subscription service)
- Tax calculation, invoicing, accounting export

---

## 3. Capacity Estimation

### Traffic Estimation
| Metric | Value | Calculation |
|--------|-------|-------------|
| Monthly Active Merchants | 100,000 | Target scale |
| Monthly Transactions | 500M | 100K merchants × 5K txn/merchant/mo |
| Peak TPS | 10,000 | 500M / (30 × 86400) × 5 (peak factor) |
| Daily Transactions | ~16.7M | 500M / 30 |
| Peak Hour Transactions | ~2.5M | 16.7M × 0.15 (15% in peak hour) |
| Avg Transaction Value | $85 | Industry average e-commerce |
| Monthly Volume (USD) | ~$42.5B | 500M × $85 |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| **Writes** | 35% | Create intent, charge, capture, refund, void, tokenize, webhook ack, ledger entries |
| **Reads** | 65% | Status checks, dashboard queries, reconciliation reads, dispute lookups, analytics |
| **Read-heavy paths** | Dashboard, reconciliation reports, webhook retry polling, analytics | Cacheable with short TTL |

### Storage Estimation
| Entity | Record Size | Daily Volume | Daily Growth | 7-Year Retention |
|--------|-------------|--------------|--------------|------------------|
| PaymentIntent | 800 bytes | 16.7M | 13.4 GB | 34 TB |
| Transaction | 600 bytes | 50M (3× per intent) | 30 GB | 76 TB |
| PaymentMethod (token) | 400 bytes | 1M new/day | 0.4 GB | 1 TB |
| Ledger Entry (double-entry) | 300 bytes | 100M (2× per txn) | 30 GB | 76 TB |
| Audit Log | 500 bytes | 100M events | 50 GB | 127 TB |
| Webhook Delivery | 400 bytes | 50M attempts | 20 GB | 51 TB |
| Reconciliation Records | 300 bytes | 16.7M | 5 GB | 13 TB |
| **Total (raw)** | | | **~149 GB/day** | **~378 TB** |
| **With compression (3:1)** | | | **~50 GB/day** | **~126 TB** |
| **With indexes/replication (3×)** | | | **~150 GB/day** | **~378 TB** |

### Bandwidth Estimation
| Direction | Calculation | Estimate |
|-----------|-------------|----------|
| **Ingress (API)** | 10K TPS × 2 KB req × 8 bits | 160 Mbps sustained; 800 Mbps peak |
| **Egress (API)** | 10K TPS × 1.5 KB resp × 8 bits | 120 Mbps sustained; 600 Mbps peak |
| **Processor egress** | 10K TPS × 3 KB (3DS, redirects) | 240 Mbps peak |
| **Webhook egress** | 50M/day × 2 KB × 3 retries | 28 Mbps avg |
| **Replication (cross-region)** | 150 GB/day × 8 bits / 86400s | 140 Mbps |
| **Total** | | **~1.5 Gbps peak** |

### Key Observations
1. **Write path is latency-critical**: Charge authorization must complete in < 500ms p99 including processor round-trip (~200-300ms). Our internal overhead budget: **< 150ms**.
2. **Ledger requires strong consistency**: Use synchronous replication (Aurora Global Database) for ledger tables.
3. **Audit log is append-only, high volume**: Partition by date, use columnar storage (S3 + Athena/Redshift Spectrum) for analytics.
4. **Webhook delivery is async, at-least-once**: Requires idempotency keys on merchant side; we guarantee delivery with exponential backoff + DLQ.
5. **Reconciliation is batch, daily**: Can tolerate hours of lag; runs against processor settlement files (SFTP/API).
6. **PCI scope minimization**: Card data never touches our compute; tokenization at edge via iframe/hosted fields.
7. **Multi-processor routing adds latency**: Must complete routing decision + primary attempt within budget; fallback must be fast.

---

## 4. API Design

### API Endpoints
| Method | Path | Description | Idempotency |
|--------|------|-------------|-------------|
| `POST` | `/v1/payment_intents` | Create payment intent | Required (Idempotency-Key) |
| `GET` | `/v1/payment_intents/{id}` | Retrieve payment intent | N/A |
| `POST` | `/v1/payment_intents/{id}/confirm` | Confirm/authorize payment (triggers 3DS) | Required |
| `POST` | `/v1/payment_intents/{id}/capture` | Capture authorized amount | Required |
| `POST` | `/v1/payment_intents/{id}/cancel` | Cancel/void uncaptured intent | Required |
| `POST` | `/v1/refunds` | Create refund | Required |
| `GET` | `/v1/refunds/{id}` | Retrieve refund | N/A |
| `POST` | `/v1/payment_methods` | Tokenize payment method (client-side) | Required |
| `GET` | `/v1/customers/{id}/payment_methods` | List stored payment methods | N/A |
| `POST` | `/v1/payment_methods/{id}/detach` | Detach payment method | Required |
| `POST` | `/v1/webhook_endpoints` | Register webhook endpoint | N/A |
| `GET` | `/v1/disputes/{id}` | Retrieve dispute | N/A |
| `POST` | `/v1/disputes/{id}/evidence` | Submit dispute evidence | Required |
| `GET` | `/v1/reconciliation/reports` | List reconciliation reports | N/A |
| `GET` | `/v1/processors/{id}/health` | Get processor health/status | N/A |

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
  "capture_method": "automatic",
  "customer": "cus_abc123",
  "payment_method": "pm_card_visa",
  "payment_method_types": ["card", "apple_pay"],
  "metadata": {"order_id": "ord_456"},
  "description": "Order #456 - Premium Plan",
  "shipping": {"name": "John Doe", "address": {...}},
  "return_url": "https://merchant.com/checkout/complete"
}
```

**Response (201 Created):**
```json
{
  "id": "pi_abc123xyz",
  "object": "payment_intent",
  "amount": 2999,
  "currency": "usd",
  "status": "requires_payment_method",
  "capture_method": "automatic",
  "client_secret": "pi_abc123xyz_secret_xyz789",
  "payment_method": "pm_card_visa",
  "next_action": null,
  "created": 1699900000,
  "metadata": {"order_id": "ord_456"}
}
```

#### Confirm Payment (triggers 3DS if required)
```http
POST /v1/payment_intents/pi_abc123xyz/confirm
Idempotency-Key: confirm_abc123
Authorization: Bearer sk_live_...

{
  "payment_method": "pm_card_visa",
  "return_url": "https://merchant.com/checkout/complete"
}
```

**Response (200 OK - 3DS Challenge Required):**
```json
{
  "id": "pi_abc123xyz",
  "status": "requires_action",
  "next_action": {
    "type": "redirect_to_url",
    "redirect_to_url": {
      "url": "https://3ds.provider.com/acs/challenge?token=xyz",
      "return_url": "https://merchant.com/checkout/complete"
    }
  }
}
```

#### Create Refund
```http
POST /v1/refunds
Idempotency-Key: refund_abc123
Authorization: Bearer sk_live_...

{
  "payment_intent": "pi_abc123xyz",
  "amount": 1000,
  "reason": "requested_by_customer",
  "metadata": {"refund_reason": "partial_return"}
}
```

**Response (201 Created):**
```json
{
  "id": "re_abc123xyz",
  "object": "refund",
  "amount": 1000,
  "currency": "usd",
  "status": "pending",
  "payment_intent": "pi_abc123xyz",
  "reason": "requested_by_customer",
  "created": 1699900100
}
```

#### Webhook Payload (Payment Succeeded)
```http
POST /merchant/webhook
Stripe-Signature: t=1699900000,v1=abc123...
Content-Type: application/json

{
  "id": "evt_abc123",
  "type": "payment_intent.succeeded",
  "created": 1699900000,
  "data": {
    "object": {
      "id": "pi_abc123xyz",
      "amount": 2999,
      "currency": "usd",
      "status": "succeeded",
      "charges": {"data": [{"id": "ch_abc123", "processor": "stripe"}]}
    }
  }
}
```

### Authentication / Authorization
- **Authentication**: API keys (secret key `sk_live_...` for server, publishable key `pk_live_...` for client)
- **Authorization**: Role-based (Admin, Developer, Read-only, Finance, Support); Merchant-scoped resources
- **Client-side**: Publishable key + PaymentIntent client_secret for confirm
- **Webhook verification**: HMAC-SHA256 signature with shared secret per endpoint; timestamp tolerance 5 min

### Pagination / Filtering
- List endpoints support `limit` (1-100, default 10), `starting_after`, `ending_before`
- Filtering: `created[gt]`, `created[lt]`, `status`, `customer`, `payment_method_type`, `processor`

### Idempotency
- **Header**: `Idempotency-Key: <uuid>` required on all mutating endpoints
- **Storage**: Redis (in-progress, 5 min TTL) + PostgreSQL (completed, 24-hour TTL)
- **Behavior**: 
  - First request: processes, stores result (success or error)
  - Duplicate within 24h: returns stored response (same status code, body)
  - In-progress duplicate: returns `409 Conflict` with `Retry-After: 1`
  - Key scope: per merchant account (prevents cross-merchant collision)
  - Request hash stored: prevents replay with different payload

### Error Handling
| HTTP Code | Error Code | Description | Retryable |
|-----------|------------|-------------|-----------|
| 400 | `invalid_request` | Malformed request, validation error | No |
| 401 | `authentication_failed` | Invalid API key | No |
| 402 | `payment_declined` | Issuer declined (insufficient funds, expired, etc.) | No |
| 409 | `idempotency_conflict` | Duplicate key with different request | No |
| 409 | `resource_conflict` | Concurrent modification (optimistic lock) | Yes (with backoff) |
| 422 | `processing_error` | Processor error, 3DS failure | Yes |
| 429 | `rate_limited` | Too many requests | Yes (exponential backoff) |
| 500 | `internal_error` | Unexpected server error | Yes |
| 503 | `processor_unavailable` | All processors down for this payment method | Yes |

---

## 5. Data Model & Database Design

### Core Entities & Relationships
```
Merchant (1) ──────< (N) PaymentIntent
PaymentIntent (1) ──────< (N) Transaction (authorization, capture, refund, void)
PaymentIntent (1) ──────< (N) Refund
PaymentIntent (1) ──────< (1) Dispute
Customer (1) ──────< (N) PaymentMethod (tokenized)
PaymentMethod (1) ──────< (N) PaymentIntent
Processor (1) ──────< (N) Transaction (which processor processed it)
Transaction (1) ──────< (N) LedgerEntry (double-entry)
Transaction (1) ──────< (N) WebhookDelivery
ReconciliationReport (1) ──────< (N) ReconciliationRecord
```

### Database Selection & Justification
| Data Type | Store | Justification |
|-----------|-------|---------------|
| **PaymentIntent, Transaction, Refund, Dispute, Merchant, Customer, LedgerEntry** | **Aurora PostgreSQL (Global Database)** | ACID transactions for money movement; strong consistency; foreign keys; complex queries for reconciliation; row-level locking for optimistic concurrency; multi-region active-active with < 1s replication lag |
| **PaymentMethod tokens (PCI vault)** | **AWS KMS + DynamoDB (encrypted)** | PCI DSS requires encryption at rest; KMS envelope encryption; DynamoDB for low-latency token lookup by merchant+customer; TTL for expired tokens |
| **Idempotency Keys** | **ElastiCache Redis (cluster mode)** | Sub-millisecond latency for idempotency check on critical path; 24h TTL; cluster mode for horizontal scaling |
| **Webhook Delivery Queue** | **Amazon SQS (FIFO) + DLQ** | At-least-once delivery; ordering per merchant; dead-letter after 5 retries; visibility timeout for processing |
| **Audit Log / Event Stream** | **Amazon MSK (Kafka)** | Immutable, ordered, replayable; 7-year retention; feeds reconciliation, analytics, SIEM; CDC from Aurora via DMS |
| **Reconciliation Reports / Analytics** | **S3 (Parquet) + Athena / Redshift Spectrum** | Columnar, partitioned by date; cost-effective for large scans; serverless query |
| **Processor Settlement Files** | **S3 (raw) + Lambda (parser) → Aurora** | Daily batch ingestion; schema evolution; audit trail of raw files |

### Schema Design (Aurora PostgreSQL)

```sql
-- Merchants
CREATE TABLE merchants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           CITEXT NOT NULL UNIQUE,
    name            VARCHAR(255) NOT NULL,
    status          VARCHAR(32) NOT NULL DEFAULT 'active', -- active, suspended, banned
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Customers (merchant-scoped)
CREATE TABLE customers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    merchant_id     UUID NOT NULL REFERENCES merchants(id),
    external_id     VARCHAR(255), -- merchant's customer ID
    email           CITEXT,
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (merchant_id, external_id)
);

-- Payment Methods (tokenized, no PAN)
CREATE TABLE payment_methods (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    merchant_id     UUID NOT NULL REFERENCES merchants(id),
    customer_id     UUID REFERENCES customers(id),
    type            VARCHAR(32) NOT NULL, -- card, apple_pay, google_pay, ach, sepa_debit
    processor       VARCHAR(32) NOT NULL, -- stripe, adyen, braintree, etc.
    processor_token VARCHAR(512) NOT NULL, -- token from processor (encrypted at rest via KMS)
    network_token   VARCHAR(512), -- EMVCo network token (encrypted)
    card_brand      VARCHAR(32),
    card_last4      VARCHAR(4),
    card_exp_month  SMALLINT,
    card_exp_year   SMALLINT,
    billing_details JSONB NOT NULL DEFAULT '{}',
    metadata        JSONB NOT NULL DEFAULT '{}',
    status          VARCHAR(32) NOT NULL DEFAULT 'active', -- active, expired, detached
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_pm_merchant_customer ON payment_methods(merchant_id, customer_id);
CREATE INDEX idx_pm_processor_token ON payment_methods(processor, processor_token);

-- Payment Intents
CREATE TABLE payment_intents (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    merchant_id             UUID NOT NULL REFERENCES merchants(id),
    customer_id             UUID REFERENCES customers(id),
    amount                  BIGINT NOT NULL, -- minor units (cents)
    currency                CHAR(3) NOT NULL,
    capture_method          VARCHAR(16) NOT NULL DEFAULT 'automatic', -- automatic, manual
    status                  VARCHAR(32) NOT NULL DEFAULT 'requires_payment_method',
    -- requires_payment_method, requires_confirmation, requires_action, 
    -- processing, requires_capture, succeeded, canceled
    client_secret           VARCHAR(255) NOT NULL UNIQUE,
    payment_method_id       UUID REFERENCES payment_methods(id),
    payment_method_types    VARCHAR(32)[] NOT NULL DEFAULT '{"card"}',
    description             TEXT,
    metadata                JSONB NOT NULL DEFAULT '{}',
    shipping                JSONB,
    return_url              TEXT,
    cancellation_reason     VARCHAR(32), -- abandoned, requested_by_customer, duplicate, fraudulent
    idempotency_key         VARCHAR(255), -- for create intent
    version                 BIGINT NOT NULL DEFAULT 1, -- optimistic locking
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    confirmed_at            TIMESTAMPTZ,
    succeeded_at            TIMESTAMPTZ,
    canceled_at             TIMESTAMPTZ
);
CREATE INDEX idx_pi_merchant_status ON payment_intents(merchant_id, status);
CREATE INDEX idx_pi_customer ON payment_intents(customer_id);
CREATE INDEX idx_pi_idempotency ON payment_intents(idempotency_key) WHERE idempotency_key IS NOT NULL;

-- Transactions (every money movement)
CREATE TABLE transactions (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    payment_intent_id       UUID NOT NULL REFERENCES payment_intents(id),
    merchant_id             UUID NOT NULL REFERENCES merchants(id),
    type                    VARCHAR(32) NOT NULL, -- authorization, capture, refund, void
    amount                  BIGINT NOT NULL, -- minor units, positive
    currency                CHAR(3) NOT NULL,
    status                  VARCHAR(32) NOT NULL DEFAULT 'pending', -- pending, succeeded, failed, reversed
    processor               VARCHAR(32) NOT NULL,
    processor_transaction_id VARCHAR(255), -- processor's ID
    processor_response      JSONB, -- raw processor response
    error_code              VARCHAR(64),
    error_message           TEXT,
    idempotency_key         VARCHAR(255) NOT NULL,
    three_ds_result         JSONB, -- 3DS authentication result
    fx_rate                 NUMERIC(12,6), -- presentment → settlement
    settlement_currency     CHAR(3),
    settlement_amount       BIGINT,
    metadata                JSONB NOT NULL DEFAULT '{}',
    version                 BIGINT NOT NULL DEFAULT 1,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    processed_at            TIMESTAMPTZ
);
CREATE INDEX idx_txn_pi ON transactions(payment_intent_id);
CREATE INDEX idx_txn_merchant_status ON transactions(merchant_id, status);
CREATE INDEX idx_txn_processor ON transactions(processor, processor_transaction_id);
CREATE UNIQUE INDEX idx_txn_idempotency ON transactions(idempotency_key);

-- Refunds
CREATE TABLE refunds (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    payment_intent_id       UUID NOT NULL REFERENCES payment_intents(id),
    transaction_id          UUID REFERENCES transactions(id), -- the capture being refunded
    merchant_id             UUID NOT NULL REFERENCES merchants(id),
    amount                  BIGINT NOT NULL,
    currency                CHAR(3) NOT NULL,
    status                  VARCHAR(32) NOT NULL DEFAULT 'pending', -- pending, succeeded, failed, canceled
    reason                  VARCHAR(32) NOT NULL, -- requested_by_customer, duplicate, fraudulent
    processor               VARCHAR(32) NOT NULL,
    processor_refund_id     VARCHAR(255),
    idempotency_key         VARCHAR(255) NOT NULL,
    metadata                JSONB NOT NULL DEFAULT '{}',
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    processed_at            TIMESTAMPTZ
);
CREATE UNIQUE INDEX idx_refund_idempotency ON refunds(idempotency_key);

-- Disputes / Chargebacks
CREATE TABLE disputes (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    payment_intent_id       UUID NOT NULL REFERENCES payment_intents(id),
    transaction_id          UUID NOT NULL REFERENCES transactions(id),
    merchant_id             UUID NOT NULL REFERENCES merchants(id),
    amount                  BIGINT NOT NULL,
    currency                CHAR(3) NOT NULL,
    status                  VARCHAR(32) NOT NULL, -- needs_response, under_review, won, lost, warning_closed
    reason                  VARCHAR(64) NOT NULL, -- fraudulent, product_not_received, etc.
    processor               VARCHAR(32) NOT NULL,
    processor_dispute_id    VARCHAR(255) NOT NULL,
    evidence_due_by         TIMESTAMPTZ,
    evidence_submitted_at   TIMESTAMPTZ,
    metadata                JSONB NOT NULL DEFAULT '{}',
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_dispute_merchant_status ON disputes(merchant_id, status);

-- Double-Entry Ledger (immutable, append-only)
CREATE TABLE ledger_entries (
    id                      BIGSERIAL PRIMARY KEY,
    transaction_id          UUID NOT NULL REFERENCES transactions(id),
    entry_type              VARCHAR(32) NOT NULL, -- debit, credit
    account                 VARCHAR(64) NOT NULL, -- merchant_receivable, processor_payable, fee_expense, revenue, etc.
    amount                  BIGINT NOT NULL, -- minor units, always positive
    currency                CHAR(3) NOT NULL,
    description             TEXT,
    metadata                JSONB NOT NULL DEFAULT '{}',
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_ledger_txn ON ledger_entries(transaction_id);
CREATE INDEX idx_ledger_account_date ON ledger_entries(account, created_at);

-- Idempotency Keys (completed results, 24h TTL via pg_cron)
CREATE TABLE idempotency_keys (
    key                     VARCHAR(255) PRIMARY KEY,
    merchant_id             UUID NOT NULL REFERENCES merchants(id),
    request_hash            VARCHAR(64) NOT NULL, -- SHA256 of request body
    response_status         SMALLINT NOT NULL,
    response_body           JSONB NOT NULL,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at              TIMESTAMPTZ NOT NULL
);
CREATE INDEX idx_idempotency_expires ON idempotency_keys(expires_at);

-- Webhook Endpoints
CREATE TABLE webhook_endpoints (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    merchant_id             UUID NOT NULL REFERENCES merchants(id),
    url                     TEXT NOT NULL,
    secret                  VARCHAR(255) NOT NULL, -- HMAC secret
    events                  VARCHAR(64)[] NOT NULL, -- subscribed event types
    status                  VARCHAR(32) NOT NULL DEFAULT 'active',
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Webhook Deliveries (for retry tracking)
CREATE TABLE webhook_deliveries (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    endpoint_id             UUID NOT NULL REFERENCES webhook_endpoints(id),
    event_id                VARCHAR(255) NOT NULL, -- e.g., evt_abc123
    event_type              VARCHAR(64) NOT NULL,
    payload                 JSONB NOT NULL,
    attempt                 SMALLINT NOT NULL DEFAULT 1,
    status                  VARCHAR(32) NOT NULL DEFAULT 'pending', -- pending, succeeded, failed, dead_letter
    response_status         SMALLINT,
    response_body           TEXT,
    next_retry_at           TIMESTAMPTZ,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_whd_next_retry ON webhook_deliveries(next_retry_at) WHERE status = 'pending';

-- Reconciliation Reports
CREATE TABLE reconciliation_reports (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    processor               VARCHAR(32) NOT NULL,
    report_date             DATE NOT NULL,
    status                  VARCHAR(32) NOT NULL DEFAULT 'pending', -- pending, completed, failed
    file_path               TEXT, -- S3 path to raw settlement file
    total_records           BIGINT,
    matched_records         BIGINT,
    mismatched_records      BIGINT,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at            TIMESTAMPTZ,
    UNIQUE (processor, report_date)
);

-- Reconciliation Records (per-transaction match result)
CREATE TABLE reconciliation_records (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    report_id               UUID NOT NULL REFERENCES reconciliation_reports(id),
    transaction_id          UUID REFERENCES transactions(id),
    processor_transaction_id VARCHAR(255),
    amount                  BIGINT,
    currency                CHAR(3),
    status                  VARCHAR(32) NOT NULL, -- matched, amount_mismatch, missing_in_processor, missing_in_gateway, fee_mismatch
    details                 JSONB,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_rec_report ON reconciliation_records(report_id);
```

### Partitioning / Sharding Strategy
| Table | Strategy | Rationale |
|-------|----------|-----------|
| `payment_intents`, `transactions`, `refunds`, `ledger_entries` | **Hash sharding by `merchant_id`** (16 logical shards → mapped to Aurora writer instances) | Merchant isolation; even distribution; co-locates related data for joins; avoids cross-shard transactions |
| `customers`, `payment_methods` | **Hash sharding by `merchant_id`** | Same shard as payment intents for FK locality |
| `disputes`, `webhook_deliveries` | **Hash sharding by `merchant_id`** | Merchant-scoped access patterns |
| `idempotency_keys` | **Hash sharding by `merchant_id`** | Lookup by key + merchant context |
| `reconciliation_records` | **Hash sharding by `processor` + `report_date`** | Batch processing by processor/date |

**Aurora Global Database**: Primary cluster in us-east-1, secondary in eu-west-1. Read replicas in each region. Write forwarding to primary for strong consistency. Failover RTO < 30s, RPO = 0.

### Data Lifecycle
| Data | Retention | Archival/Deletion |
|------|-----------|-------------------|
| PaymentIntent, Transaction, Refund, LedgerEntry | 7 years (PCI/financial regulation) | Move to S3 Glacier Deep Archive after 2 years; keep indexes in Aurora |
| PaymentMethod tokens | Until detached + 13 months (recurring use) | Delete on detach; purge expired cards monthly |
| Idempotency keys | 24 hours | TTL-based deletion via `pg_cron` every hour |
| Webhook deliveries | 30 days | Delete after 30 days; DLQ kept 90 days |
| Audit log (MSK) | 7 years | Tiered storage: hot (30 days) → warm (1 year) → cold (S3 Glacier) |
| Reconciliation reports | 7 years | S3 standard → Glacier after 1 year |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Layer"]
        MerchantClient["Merchant Server\n(Backend)"]
        CustomerBrowser["Customer Browser\n(Hosted Fields/Iframe)"]
        MobileApp["Mobile App\n(SDK)"]
    end

    subgraph Edge["Edge / Ingress"]
        CDN["CDN / WAF\n(CloudFront + WAF)"]
        DNS["DNS\n(Route 53)"]
        ALB["Load Balancer\n(ALB)"]
    end

    subgraph API["API Gateway Layer"]
        APIGW["API Gateway\n(REST + WebSocket)"]
        AuthZ["Auth & Rate Limit\n(JWT + Token Bucket)"]
    end

    subgraph Core["Core Services (Stateless)"]
        PIService["Payment Intent\nService"]
        TxnService["Transaction\nService"]
        TokenService["Tokenization\nService"]
        WebhookService["Webhook\nDelivery Service"]
        ReconService["Reconciliation\nService"]
        DisputeService["Dispute\nService"]
    end

    subgraph Async["Async Processing"]
        Kafka["Event Stream\n(Kafka/MSK)"]
        SQS["Webhook Queue\n(SQS FIFO)"]
        DLQ["Dead Letter\nQueue"]
        StepFn["Workflow Orchestrator\n(Step Functions)"]
    end

    subgraph Data["Data Layer"]
        Aurora["Aurora PostgreSQL\n(Global, ACID)"]
        Redis["ElastiCache Redis\n(Idempotency, Cache)"]
        DynamoDB["DynamoDB + KMS\n(Payment Method Vault)"]
        S3["S3\n(Audit, Reports, Settlement Files)"]
        MSK["MSK Kafka\n(Event Log)"]
    end

    subgraph External["External Processors"]
        Processor1["Processor A\n(Stripe)"]
        Processor2["Processor B\n(Adyen)"]
        Processor3["Processor C\n(Braintree)"]
        ProcessorN["Processor N\n(Local Schemes)"]
        ThreeDS["3DS ACS\n(Card Networks)"]
    end

    subgraph Ops["Observability & Ops"]
        CW["CloudWatch\nMetrics/Logs"]
        XRay["X-Ray\nDistributed Tracing"]
        AlertMgr["AlertManager\n(PagerDuty/Slack)"]
    end

    %% Flows
    CustomerBrowser -->|1. Tokenize Card| CDN
    MerchantClient -->|2. Create Intent| CDN
    MobileApp -->|3. Confirm Payment| CDN
    
    CDN --> DNS --> ALB --> APIGW --> AuthZ
    
    AuthZ --> PIService
    AuthZ --> TokenService
    AuthZ --> TxnService
    
    PIService -->|Create Intent| Aurora
    PIService -->|Emit Event| Kafka
    
    TokenService -->|Store Token| DynamoDB
    TokenService -->|Return Token| CustomerBrowser
    
    TxnService -->|Route to Processor| Processor1
    TxnService -->|Route to Processor| Processor2
    TxnService -->|Route to Processor| Processor3
    TxnService -->|3DS Challenge| ThreeDS
    TxnService -->|Write Ledger| Aurora
    TxnService -->|Emit Event| Kafka
    
    Kafka --> StepFn
    StepFn --> WebhookService
    StepFn --> ReconService
    StepFn --> DisputeService
    
    WebhookService --> SQS
    SQS -->|Deliver| MerchantClient
    SQS -.->|Failed x5| DLQ
    
    ReconService -->|Daily Batch| S3
    ReconService -->|Read Settlement| Processor1
    ReconService -->|Write Results| Aurora
    
    DisputeService -->|Evidence| Processor1
    
    %% Observability
    Core -.->|Metrics/Traces| CW
    Core -.->|Traces| XRay
    CW --> AlertMgr
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Layer"]
        MerchantClient["Merchant Server"]
        CustomerBrowser["Customer Browser\n(Hosted Fields)"]
        MobileApp["Mobile App (SDK)"]
    end

    subgraph Edge["AWS Edge"]
        Route53["Route 53\n(Latency-based Routing)"]
        CloudFront["CloudFront CDN\n+ WAF (Managed Rules)"]
        ALB["Application Load Balancer\n(WAF Integration)"]
    end

    subgraph APIGWLayer["API Gateway Layer"]
        APIGW["API Gateway REST API\n+ Custom Domain\n+ Mutual TLS for Webhooks"]
        Authorizer["Lambda Authorizer\n(JWT Validation + Rate Limit)"]
        UsagePlan["Usage Plans\n+ API Keys"]
    end

    subgraph Compute["Compute (Serverless First)"]
        PI_Lambda["Payment Intent Lambda\n(Node.js 20 / Java 21)\nProvisioned Concurrency"]
        Txn_Lambda["Transaction Lambda\n(Java 21 - Low Latency)\nProvisioned Concurrency"]
        Token_Lambda["Tokenization Lambda\n(Node.js 20)\nVPC + KMS"]
        Webhook_Lambda["Webhook Delivery Lambda\n(Node.js 20)\nSQS Trigger"]
        Recon_Lambda["Reconciliation Lambda\n(Python 3.11)\nEventBridge Schedule"]
        Dispute_Lambda["Dispute Lambda\n(Node.js 20)\nEventBridge + SQS"]
    end

    subgraph Orchestration["Workflow Orchestration"]
        StepFn["Step Functions\n(Express for Sync, Standard for Async)"]
        EventBridge["EventBridge\n(Event Bus + Rules)"]
    end

    subgraph Data["Data Layer"]
        AuroraGlobal["Aurora PostgreSQL Global DB\nPrimary: us-east-1\nSecondary: eu-west-1\nWriter Endpoint + Reader Endpoint"]
        AuroraReaderUS["Aurora Reader\nus-east-1 (3 replicas)"]
        AuroraReaderEU["Aurora Reader\neu-west-1 (3 replicas)"]
        
        Redis["ElastiCache Redis\nCluster Mode Enabled\n(3 shards, 2 replicas each)\nMulti-AZ"]
        
        DynamoDB["DynamoDB\n(PaymentMethod Vault)\nKMS Encryption\nOn-Demand + TTL"]
        
        MSK["MSK Kafka\n(3 broker nodes, 3 AZs)\nTiered Storage → S3\n7-year Retention"]
        
        S3["S3\nStandard + Intelligent Tiering\nAudit Logs, Settlement Files\nParquet for Analytics"]
        
        SQS["SQS FIFO\n(Webhook Delivery)\nContent-Based Deduplication\nDLQ: SQS Standard"]
    end

    subgraph Security["Security & Compliance"]
        KMS["AWS KMS\n(CMK per Service)\nAutomatic Key Rotation"]
        SecretsMgr["Secrets Manager\n(Processor API Keys)\nRotation Lambda"]
        PCIDSS["PCI DSS Scope\nTokenization at Edge\nNo PAN in VPC"]
        WAF["WAF\nRate Rules + IP Reputation\nBot Control"]
    end

    subgraph External["External Payment Processors"]
        Stripe["Stripe\n(Primary US/EU)"]
        Adyen["Adyen\n(Primary EU/APAC)"]
        Braintree["Braintree\n(US/Global)"]
        LocalProcessors["Local Processors\n(iDEAL, Sofort, Boleto, UPI, Pix)"]
        ThreeDSACS["3DS ACS\n(Card Network Operated)"]
    end

    subgraph Observability["Observability"]
        CW["CloudWatch\nMetrics + Logs Insights"]
        XRay["X-Ray\nDistributed Tracing\nSampling 10% + Errors 100%"]
        Dashboards["CloudWatch Dashboards\nBusiness + System Metrics"]
        Alarms["CloudWatch Alarms\n→ SNS → PagerDuty/Slack"]
        SLO["Service Level Objectives\nLatency p99 < 500ms\nAvailability 99.99%"]
    end

    %% Connections
    CustomerBrowser -->|HTTPS| CloudFront
    MerchantClient -->|HTTPS| CloudFront
    MobileApp -->|HTTPS| CloudFront
    
    CloudFront -->|WAF Filter| ALB
    ALB --> APIGW
    
    APIGW --> Authorizer
    Authorizer -->|Valid| UsagePlan
    UsagePlan --> PI_Lambda
    UsagePlan --> Txn_Lambda
    UsagePlan --> Token_Lambda
    
    PI_Lambda -->|Write| AuroraGlobal
    PI_Lambda -->|Emit Event| EventBridge
    
    Token_Lambda -->|KMS Encrypt| KMS
    Token_Lambda -->|Store Token| DynamoDB
    
    Txn_Lambda -->|Route Decision| StepFn
    StepFn -->|Call Processor| Stripe
    StepFn -->|Call Processor| Adyen
    StepFn -->|Call Processor| Braintree
    StepFn -->|3DS Challenge| ThreeDSACS
    StepFn -->|Write Ledger| AuroraGlobal
    StepFn -->|Emit Event| EventBridge
    
    EventBridge -->|payment.intent.created| MSK
    EventBridge -->|transaction.completed| MSK
    EventBridge -->|refund.created| MSK
    EventBridge -->|dispute.received| MSK
    
    MSK -->|Consumer Group| Recon_Lambda
    MSK -->|Consumer Group| Webhook_Lambda
    MSK -->|Consumer Group| Dispute_Lambda
    
    EventBridge -->|Schedule: Daily 02:00 UTC| Recon_Lambda
    Recon_Lambda -->|Fetch Settlement| Stripe
    Recon_Lambda -->|Fetch Settlement| Adyen
    Recon_Lambda -->|Parse & Match| AuroraGlobal
    Recon_Lambda -->|Write Report| S3
    
    Webhook_Lambda -->|Enqueue| SQS
    SQS -->|Deliver| MerchantClient
    SQS -.->|Max Retries| DLQ["SQS DLQ"]
    
    %% Observability
    Compute -.->|Metrics/Logs| CW
    Compute -.->|Traces| XRay
    Data -.->|Metrics| CW
    CW --> Dashboards
    CW --> Alarms
    Alarms -->|SNS| PagerDuty["PagerDuty"]
    Alarms -->|SNS| Slack["Slack"]
    
    %% Security
    KMS -.->|Encrypt/Decrypt| Token_Lambda
    KMS -.->|Encrypt/Decrypt| Txn_Lambda
    SecretsMgr -.->|Processor Keys| StepFn
    PCIDSS -.->|Scope Boundary| Token_Lambda
```

### Component Responsibilities

| Component | Responsibility | Technology | Scaling |
|-----------|---------------|------------|---------|
| **API Gateway** | TLS termination, request routing, auth validation, rate limiting, request/response transformation | API Gateway + Lambda Authorizer | Managed, auto-scales |
| **Payment Intent Service** | CRUD for payment intents, state machine enforcement, client_secret generation | Lambda (Provisioned Concurrency) | Horizontal via concurrency |
| **Transaction Service** | Processor routing, 3DS flow, capture/refund/void, ledger writing, idempotency | Lambda + Step Functions | Horizontal via concurrency |
| **Tokenization Service** | Client-side token exchange, KMS encryption, DynamoDB storage, PCI scope reduction | Lambda (VPC) + KMS + DynamoDB | Horizontal via concurrency |
| **Webhook Delivery Service** | Reliable delivery with retry, exponential backoff, signature generation, DLQ | Lambda (SQS trigger) | Horizontal via SQS concurrency |
| **Reconciliation Service** | Daily batch fetch processor settlements, match against ledger, generate exceptions | Lambda (EventBridge schedule) + Python | Batch, parallel by processor |
| **Dispute Service** | Webhook ingestion for disputes, evidence submission, status tracking | Lambda + SQS | Event-driven |
| **Workflow Orchestrator** | Multi-step sagas: authorize→capture, refund, dispute, processor fallback | Step Functions (Express/Standard) | Managed, per-execution |
| **Event Bus** | Decoupled event propagation: payment events → webhooks, reconciliation, analytics | EventBridge + MSK | Managed, partitioned |
| **Aurora Global DB** | Strongly consistent storage for money movement, ledger, merchant data | Aurora PostgreSQL 15+ | Read replicas + Global DB |
| **ElastiCache Redis** | Idempotency keys (in-progress + completed), rate limit counters, session cache | Redis Cluster Mode | Shards + replicas |
| **DynamoDB + KMS** | PCI-compliant token vault, envelope encryption, TTL for expired tokens | DynamoDB On-Demand | Managed, auto-scales |
| **MSK Kafka** | Immutable audit log, 7-year retention, replay for reconciliation/analytics | MSK Provisioned + Tiered Storage | Broker scaling + partitions |

### Communication Patterns

| Interaction | Pattern | Protocol | Guarantees |
|-------------|---------|----------|------------|
| Client → API | Synchronous request/response | HTTPS/REST + JSON | At-most-once (client retries with idempotency key) |
| API → Core Services | Synchronous invocation | Lambda Invoke (SDK) | At-least-once (idempotent handlers) |
| Transaction → Processor | Synchronous HTTP | HTTPS/REST (processor SDK) | At-least-once (processor idempotency key) |
| Core → Event Bus | Async fire-and-forget | EventBridge PutEvents | At-least-once (dedup via event ID) |
| Event Bus → Consumers | Async pull | MSK Consumer Groups / SQS | At-least-once (consumer dedup) |
| Webhook → Merchant | Async push with retry | HTTPS/POST + HMAC | At-least-once (merchant dedup via event ID) |
| Reconciliation → Processor | Async batch (daily) | SFTP / HTTPS API | Eventual (batch window) |

### Request / Data Flows

#### Flow 1: Create Payment Intent (Merchant Initiated)
```
1. Merchant POST /v1/payment_intents (Idempotency-Key: pi_abc)
2. API Gateway → Lambda Authorizer (validate JWT, rate limit)
3. PaymentIntent Lambda:
   a. Check Redis for idempotency key → if exists, return cached response
   b. Validate request, generate client_secret (PI + random suffix)
   c. INSERT payment_intent (status=requires_payment_method) in Aurora
   d. Store idempotency key + response in Redis (24h TTL)
   e. PutEvent to EventBridge: payment_intent.created
4. Return 201 with PaymentIntent + client_secret
5. EventBridge → MSK (audit log)
```

#### Flow 2: Customer Enters Card (Tokenization)
```
1. Customer loads checkout page → Merchant embeds hosted fields iframe (our domain)
2. Customer enters PAN → iframe POSTs to Tokenization Lambda (publishable key auth)
3. Tokenization Lambda:
   a. Forward PAN to Processor tokenization endpoint (PCI SAQ A - PAN never touches our logs)
   b. Receive processor_token
   c. Encrypt processor_token with KMS (CMK per merchant)
   d. Store in DynamoDB: payment_method {merchant_id, customer_id, processor_token_encrypted}
   e. Return token (pm_abc) to iframe → parent page
4. Merchant includes pm_abc in confirm request
```

#### Flow 3: Confirm Payment (Authorization + 3DS)
```
1. Merchant POST /v1/payment_intents/pi_abc/confirm (Idempotency-Key: confirm_xyz)
2. Transaction Lambda:
   a. Check Redis idempotency → return cached if exists
   b. Load PaymentIntent (SELECT FOR UPDATE) → validate status=requires_confirmation
   c. Load PaymentMethod → decrypt processor_token via KMS
   d. Risk check: call Fraud Service (sync, < 100ms)
   e. Route to Processor: select primary (health, cost, success rate)
   f. Call Processor authorize (amount, currency, payment_method, 3DS params)
   g. If 3DS required:
      i. Update PI status=requires_action, store 3DS challenge URL
      ii. Return 200 with next_action.redirect_to_url
      iii. Customer redirects to ACS → completes challenge → returns to return_url
      iv. Merchant calls confirm again → Lambda resumes, checks 3DS result
   h. On authorization success:
      i. INSERT transaction (type=authorization, status=succeeded)
      ii. WRITE ledger entries (double-entry: DR merchant_receivable, CR processor_payable)
      iii. If capture_method=automatic: trigger capture via Step Functions
      iv. Update PI status=succeeded (or requires_capture)
      v. PutEvent: payment_intent.succeeded / requires_capture
   i. On failure: INSERT transaction (status=failed), update PI, PutEvent
   j. Store idempotency result in Redis + Aurora
3. Return response
```

#### Flow 4: Capture (Manual Capture)
```
1. Merchant POST /v1/payment_intents/pi_abc/capture (Idempotency-Key: cap_xyz)
2. Step Functions Express Workflow:
   a. Validate PI status=requires_capture
   b. Call Processor capture (amount ≤ authorized)
   c. On success: INSERT transaction (type=capture), WRITE ledger, update PI status=succeeded
   d. On failure: INSERT transaction (status=failed), compensate if partial
   e. PutEvent: payment_intent.captured
3. Return response
```

#### Flow 5: Refund
```
1. Merchant POST /v1/refunds (Idempotency-Key: refund_xyz)
2. Step Functions Standard Workflow (long-running, may need manual review):
   a. Validate: refund amount ≤ captured - already_refunded
   b. Call Processor refund
   c. On success: INSERT refund + transaction (type=refund), WRITE ledger (DR processor_payable, CR merchant_receivable)
   d. On failure: record, alert if needs manual intervention
   e. PutEvent: refund.succeeded / refund.failed
3. Return response
```

#### Flow 6: Webhook Delivery
```
1. EventBridge receives payment_intent.succeeded
2. Rule matches → targets SQS FIFO queue (MessageGroupId = merchant_id)
3. Webhook Lambda (SQS trigger, batch size 10):
   a. For each event: find merchant's webhook endpoints subscribed to this type
   b. Generate HMAC-SHA256 signature with endpoint secret
   c. POST to endpoint URL with payload + signature header
   d. On 2xx: mark delivery succeeded
   e. On 4xx/5xx/timeout: schedule retry with exponential backoff (1m, 5m, 15m, 1h, 6h)
   f. After 5 failures: move to DLQ, alert ops
4. Merchant verifies signature, processes idempotently (event ID dedup)
```

#### Flow 7: Daily Reconciliation
```
1. EventBridge Schedule (02:00 UTC daily) → Reconciliation Lambda
2. For each configured processor:
   a. Fetch settlement report (SFTP/API) → store raw in S3
   b. Parse CSV/JSON → normalize to internal schema
   c. For each processor transaction:
      i. Lookup by processor_transaction_id in Aurora
      ii. Compare amount, currency, fees, net
      iii. INSERT reconciliation_record (matched/mismatch)
   d. Identify: missing in gateway, missing in processor, amount mismatch, fee mismatch
   e. Generate exception report → S3 (Parquet)
   f. PutEvent: reconciliation.completed (with summary)
3. Ops reviews exceptions → manual resolution → update ledger if needed
```

### Technology Choices Justification

| Choice | Alternatives Considered | Why Selected |
|--------|------------------------|--------------|
| **Aurora PostgreSQL Global DB** | CockroachDB, Spanner, DynamoDB, RDS Multi-AZ | PostgreSQL compatibility; ACID for ledger; Global DB for active-active reads + < 1s replication; lower cost than Spanner; stronger consistency than DynamoDB |
| **Lambda + Step Functions** | ECS Fargate, EKS, EC2 Auto Scaling | Serverless = no idle cost; Step Functions = built-in saga orchestration, retries, visual debugging; provisioned concurrency for latency; pay-per-use for variable load |
| **EventBridge + MSK** | SNS + SQS only, Kafka self-managed, Pulsar | EventBridge for routing/filtering; MSK for durable ordered log (7-yr retention); tiered storage to S3; managed operations |
| **ElastiCache Redis Cluster** | DynamoDB DAX, self-managed Redis, Valkey | Sub-ms latency for idempotency; cluster mode for horizontal scaling; multi-AZ; managed |
| **DynamoDB + KMS** | Aurora encrypted columns, Vault, TokenEx | Envelope encryption with KMS CMK per merchant; on-demand scaling; TTL for auto-expiry; PCI DSS validated |
| **SQS FIFO + DLQ** | SNS + Lambda, EventBridge retry, Kafka | FIFO ordering per merchant; content-based dedup; managed DLQ; visibility timeout for processing |
| **KMS CMK per Service** | Single CMK, CloudHSM, external HSM | Key isolation per service; automatic rotation; audit trail; FIPS 140-2 Level 3; cost-effective |
| **CloudFront + WAF** | ALB only, Cloudflare, Akamai | Edge termination; managed rules (OWASP, bot); integration with Shield Advanced; PCI DSS scope reduction |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Payment Authorization with Processor Fallback

```mermaid
sequenceDiagram
    participant Client
    participant APIGW
    participant TxnLambda
    participant StepFn
    participant ProcessorA
    participant ProcessorB
    participant Aurora
    participant Redis
    participant EventBridge

    Client->>APIGW: POST /confirm (Idempotency-Key)
    APIGW->>TxnLambda: Invoke
    TxnLambda->>Redis: GET idempotency_key
    alt Key exists
        Redis-->>TxnLambda: Cached response
        TxnLambda-->>Client: Return cached
    else Key not found
        TxnLambda->>Aurora: SELECT FOR UPDATE payment_intent
        Aurora-->>TxnLambda: PI + version
        TxnLambda->>TxnLambda: Risk scoring (sync call)
        TxnLambda->>StepFn: Start workflow (processor_routing)
        StepFn->>ProcessorA: Authorize (primary)
        alt Success
            ProcessorA-->>StepFn: Auth code
        else Soft decline / timeout / unavailable
            StepFn->>ProcessorB: Authorize (fallback)
            alt Success
                ProcessorB-->>StepFn: Auth code
            else Hard decline / all failed
                StepFn-->>TxnLambda: Failure
                TxnLambda->>Aurora: INSERT failed transaction
                TxnLambda->>EventBridge: payment_failed
                TxnLambda->>Redis: SET idempotency_key (failure)
                TxnLambda-->>Client: 402 payment_declined
            end
        end
        StepFn->>Aurora: INSERT succeeded transaction + ledger
        StepFn->>EventBridge: payment_succeeded
        StepFn->>Redis: SET idempotency_key (success)
        StepFn-->>TxnLambda: Success
        TxnLambda-->>Client: 200 succeeded
    end
```

**Key Design Decisions:**
1. **Processor Selection Algorithm**: Primary = highest success rate × lowest cost × health score. Health score from circuit breaker (success rate last 5 min). Fallback on: soft decline (retryable), timeout, 5xx, circuit open.
2. **Idempotency at Processor Level**: Pass our `idempotency_key` as processor's `idempotency_key` (Stripe) or `merchant_reference` (Adyen). Ensures exactly-once across retries.
3. **3DS Handling**: Step Functions waits for callback (return_url) via API Gateway → Lambda → Step Functions `WaitForTaskToken`. Timeout: 10 min (configurable).
4. **Ledger Writing**: Double-entry in same Aurora transaction as transaction record. Accounts: `merchant_receivable` (DR), `processor_payable` (CR), `fee_expense` (DR), `revenue` (CR). Immutable — no UPDATE, only INSERT.

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent confirm on same PI** | `SELECT FOR UPDATE` on payment_intent row; second request waits or gets `409 Conflict` (optimistic lock via `version` column) |
| **Concurrent capture + refund** | Row-level lock on payment_intent; capture checks `status=requires_capture`, refund checks `captured_amount > refunded_amount` |
| **Concurrent webhook retries** | SQS FIFO `MessageGroupId = merchant_id` ensures ordering; Lambda processes sequentially per merchant |
| **Idempotency key race** | Redis `SETNX` (atomic set-if-not-exists) for in-progress; Aurora unique constraint for completed |
| **Processor callback + confirm race** | Step Functions `WaitForTaskToken` — only one path continues; other gets `TaskTimedOut` |

### Consistency Model

| Data | Model | Enforcement |
|------|-------|-------------|
| **PaymentIntent state** | **Strong (Linearizable)** | Aurora primary writer; `SELECT FOR UPDATE`; synchronous replication to secondary region |
| **Transaction/Ledger** | **Strong (Linearizable)** | Same transaction as PI state change; Aurora Global DB write forwarding |
| **PaymentMethod tokens** | **Strong** | DynamoDB strongly consistent reads; KMS decrypt on read |
| **Idempotency keys (completed)** | **Strong** | Aurora unique index; Redis cache-aside with write-through |
| **Webhook delivery status** | **Eventual** | SQS → Lambda → Aurora; < 1s lag acceptable |
| **Reconciliation results** | **Eventual** | Daily batch; T+1 availability |
| **Analytics / Dashboard** | **Eventual** | MSK → S3 → Athena; minutes to hours lag |

### Caching Strategy

| Cache | Key | TTL | Invalidation | Consistency Impact |
|-------|-----|-----|--------------|-------------------|
| **Idempotency (in-progress)** | `idem:{key}` | 5 min | Auto-expiry; deleted on completion | None — Redis is source of truth for in-progress |
| **Idempotency (completed)** | `idem:{key}` | 24 hr | Write-through to Aurora + Redis | None — Aurora is source of truth |
| **Merchant config** | `merchant:{id}:config` | 1 hr | Event-driven (merchant.updated) | Stale config → wrong routing (mitigated by short TTL) |
| **Processor health** | `processor:{id}:health` | 30 sec | Circuit breaker updates | Stale health → suboptimal routing (self-corrects) |
| **FX rates** | `fx:{base}:{quote}` | 1 hr | External service webhook | Stale rate → minor settlement diff (reconciliation catches) |
| **PaymentMethod metadata** | `pm:{id}` | 24 hr | On update/detach | Low — metadata only, not token |

**Cache-Aside Pattern**: Read Redis → if miss, read Aurora/DynamoDB → write Redis. Write-through for idempotency completions.

### Asynchronous Processing

| Queue/Stream | Producer | Consumer | Ordering | Retry Policy | DLQ |
|--------------|----------|----------|----------|--------------|-----|
| **EventBridge → MSK** | All services | Reconciliation, Analytics, Audit | Partition by `merchant_id` | N/A (log retention) | N/A |
| **SQS FIFO (Webhooks)** | EventBridge rule | Webhook Lambda | Per `merchant_id` (MessageGroupId) | 5 retries: 1m, 5m, 15m, 1h, 6h | SQS Standard (90-day retention) |
| **SQS Standard (Disputes)** | Processor webhook | Dispute Lambda | Best-effort | 3 retries: 5m, 30m, 2h | SQS Standard |
| **Step Functions (Capture/Refund)** | Transaction Lambda | Step Functions | Per execution | Built-in: exponential backoff, max 3 | Failed execution → alert + manual |

**Exactly-Once Effect**: At-least-once delivery + idempotent consumers (dedup via event ID + idempotency key).

### Failure Scenarios & Recovery

| Failure | Detection | Recovery | RTO | RPO |
|---------|-----------|----------|-----|-----|
| **Processor A down** | Circuit breaker (5xx rate > 50% in 1 min) | Route to Processor B; alert ops | < 30 sec | 0 |
| **Processor A soft decline** | Response code `do_not_honor` / `insufficient_funds` | Retry with Processor B (different acquirer) | < 500 ms | 0 |
| **Lambda timeout (30s)** | CloudWatch Alarm | Step Functions catches `States.Timeout`; retry with longer timeout | < 1 min | 0 |
| **Aurora primary failover** | Global DB health check | Automatic failover to secondary (promoted to primary) | < 30 sec | 0 (synchronous replication) |
| **Redis node failure** | ElastiCache auto-failover | Replica promoted; client retries | < 5 sec | 0 (in-progress keys lost → client retries) |
| **SQS message processing crash** | Lambda error → visibility timeout expires | Message returns to queue; retry | < 5 min (visibility timeout) | 0 |
| **Webhook endpoint down 24h** | DLQ accumulation | Alert merchant; pause delivery; manual replay | Manual | 0 (events retained in MSK) |
| **Reconciliation mismatch** | Daily report exceptions | Ops investigates; manual ledger adjustment if needed | T+1 day | 0 (source of truth in Aurora) |
| **KMS key inaccessible** | Lambda `AccessDeniedException` | Alert security; fallback to secondary key (key rotation) | < 5 min | 0 |
| **Region outage (us-east-1)** | Route 53 health check fail | Failover to eu-west-1 (Route 53 latency-based + health) | < 60 sec | 0 (Aurora Global DB) |

### Bottleneck Analysis

| Bottleneck | Cause | Mitigation |
|------------|-------|------------|
| **Processor latency (200-300ms)** | External network, 3DS challenge | Async confirm for 3DS; processor health routing; provisioned concurrency to avoid cold starts |
| **Aurora write throughput** | Single writer per cluster; ledger writes on every txn | Shard by `merchant_id` (16 logical shards); batch ledger writes where possible; provisioned IOPS |
| **Idempotency Redis contention** | Hot keys (popular merchants) | Redis Cluster mode (hash slots); separate in-progress vs completed namespaces; local cache in Lambda |
| **Step Functions state transitions** | 25,000 state transitions/sec/account limit | Express workflows for sync (capture); Standard for async (refund); request limit increase |
| **Webhook delivery backlog** | Merchant endpoint down, high volume | Priority queue (separate FIFO for critical events); horizontal Lambda scaling; DLQ alerting |
| **Reconciliation parse time** | Large settlement files (10M+ rows) | Parallel Lambda per processor; streaming parse; partition by date |
| **3DS challenge completion** | Customer abandons, ACS timeout | 10-min configurable timeout; merchant can retry with new PI; abandoned PI auto-canceled |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **API Gateway** | Managed | Automatic |
| **Lambda (PI, Txn, Token)** | Provisioned Concurrency + On-demand | Target tracking: `ConcurrentExecutions > 80% of provisioned` |
| **Step Functions** | Managed (Express: 100k/s; Standard: 2k/s) | Request limit increase via support |
| **Aurora** | Read replicas (up to 15); Global DB secondary | CPU > 70%, connections > 80% |
| **Aurora Storage** | Auto-scales to 128 TB | Automatic |
| **ElastiCache Redis** | Add shards (online resharding); add replicas | Memory > 70%, CPU > 60% |
| **DynamoDB** | On-demand / Provisioned with autoscaling | Consumed capacity > 70% |
| **MSK** | Add brokers; increase partitions (reassign) | Disk > 70%, CPU > 60% |
| **SQS** | Managed | Automatic |

**Sharding Strategy for Aurora**: 16 logical shards by `hash(merchant_id) % 16`. Each shard = separate schema or table prefix. Mapped to 4 writer instances (4 shards each). Allows linear write scaling.

### Load Balancing
- **Edge**: CloudFront (geo-routing) → ALB (round-robin, least outstanding requests)
- **API Gateway**: Managed, distributes across Lambda invocations
- **Lambda**: AWS manages invocation distribution; provisioned concurrency ensures warm starts
- **Aurora**: Reader endpoint (round-robin across replicas); Writer endpoint (single primary)
- **Redis**: Client-side sharding (Redis Cluster protocol); ElastiCache config endpoint

### Fault Tolerance

| Component | Redundancy | Failover |
|-----------|------------|----------|
| **API Gateway** | Multi-AZ (3+ AZs) | Automatic |
| **Lambda** | Multi-AZ (runs in 3 AZs) | Automatic retry in healthy AZ |
| **Step Functions** | Regional service, multi-AZ | Automatic |
| **Aurora Global DB** | Primary (3 AZs) + Secondary (3 AZs) | Automatic (RTO < 30s, RPO = 0) |
| **ElastiCache** | Cluster mode: 3 shards × 2 replicas (6 nodes, 3 AZs) | Automatic replica promotion |
| **DynamoDB** | 3 AZs, synchronous replication | Automatic |
| **MSK** | 3 brokers, 3 AZs, replication factor 3 | Automatic ISR reassignment |
| **SQS** | 3 AZs, redundant storage | Automatic |
| **S3** | 3 AZs, 99.999999999% durability | Automatic |

### Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **Availability (API)** | 99.99% | Multi-AZ, health checks, circuit breakers, graceful degradation |
| **RTO (Region failover)** | < 60 sec | Route 53 health checks + latency routing; Aurora Global DB failover; Lambda in both regions |
| **RPO (Region failover)** | 0 | Aurora Global DB synchronous replication; DynamoDB global tables; MSK mirror maker |
| **Backup (Aurora)** | Daily snapshot + point-in-time recovery (35 days) | Automated; cross-region copy to eu-west-1 |
| **Backup (DynamoDB)** | PITR (35 days) + on-demand | Enabled; cross-region replication |
| **Backup (MSK)** | Tiered storage to S3 (7 years) | Automatic; cross-region replication |
| **Chaos Engineering** | Monthly GameDays | Simulate: processor outage, AZ loss, region loss, dependency latency |

### Performance Optimization

| Optimization | Implementation | Impact |
|--------------|----------------|--------|
| **Provisioned Concurrency** | 500 concurrent for Txn Lambda (peak 10K TPS / 20 TPS per instance) | Eliminates cold starts (< 50ms p99 init) |
| **Connection Pooling** | RDS Proxy for Aurora (Lambda → RDS Proxy → Aurora) | Reduces connection overhead; handles failover |
| **Prepared Statements** | All Aurora queries use prepared statements | 30% latency reduction |
| **Batch Ledger Writes** | Accumulate ledger entries in Lambda (max 100) → single INSERT | Reduces Aurora round-trips |
| **Async 3DS** | Step Functions `WaitForTaskToken` frees Lambda during challenge | Handles 10x more concurrent 3DS flows |
| **Redis Pipeline** | Batch idempotency checks (MGET) | Reduces RTT for high-throughput merchants |
| **Processor Connection Pool** | HTTP/2 + keep-alive in Lambda (reuse container) | 50ms saved per processor call |
| **Compression** | gzip for API responses > 1KB; Parquet for S3 analytics | 70% bandwidth reduction |

---

## 9. Security & Data Protection

### Authentication
- **Merchant API**: API Key (secret key `sk_live_...`) validated by Lambda Authorizer; scoped to merchant
- **Client-side (Tokenization)**: Publishable key (`pk_live_...`) + domain allowlist; no secret exposure
- **Webhook Verification**: HMAC-SHA256 signature (`Stripe-Signature` header); timestamp tolerance 5 min
- **Internal Service-to-Service**: AWS IAM roles + SigV4; no shared secrets

### Authorization
- **RBAC Roles**: `admin`, `developer`, `read_only`, `finance` (refunds only), `support` (view only)
- **Resource Scoping**: All resources scoped to `merchant_id`; cross-merchant access denied
- **API Key Permissions**: Per-key scopes (`payments:write`, `refunds:write`, `webhooks:read`, etc.)

### Data Encryption
| Data | At Rest | In Transit | Key Management |
|------|---------|------------|----------------|
| **Aurora** | AES-256 (AWS managed) | TLS 1.3 | AWS KMS (Aurora encryption) |
| **DynamoDB (Tokens)** | AES-256 + KMS envelope | TLS 1.3 | **Customer Managed Key (CMK) per merchant** |
| **Redis** | AES-256 (in-transit only; data volatile) | TLS 1.3 | AWS managed |
| **MSK** | AES-256 (EBS) | TLS 1.3 (mTLS) | AWS KMS |
| **S3** | AES-256 (SSE-S3) + SSE-KMS for sensitive | TLS 1.3 | CMK for audit/settlement buckets |
| **SQS** | SSE-SQS (AES-256) | TLS 1.3 | AWS managed |
| **Secrets Manager** | AES-256 + KMS | TLS 1.3 | CMK per secret |

**KMS Key Policy**: Each service has dedicated CMK. Key rotation: annual automatic. Cross-account access denied.

### PII / Sensitive Data Handling
- **PAN (Primary Account Number)**: **Never touches our infrastructure**. Tokenized at edge via hosted fields iframe (served from PCI-validated domain). Processor returns token only.
- **Card Details (last4, brand, expiry)**: Stored in Aurora (non-sensitive per PCI); encrypted at rest.
- **Customer PII (email, name, address)**: Stored in Aurora; encrypted at rest; access logged.
- **Data Minimization**: Only store what's needed for processing, reconciliation, disputes.
- **Retention**: 7 years for financial records; 13 months for tokens (recurring); purge on detach.
- **Access Control**: Column-level grants; `pgcrypto` for additional field encryption if needed.

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **API Abuse / Brute Force** | Rate limiting: 100 req/s per merchant (token bucket in Redis); WAF rate rules; exponential backoff on 429 |
| **Card Testing (Enumeration)** | Velocity checks: max 10 failed auths/card/hr; max 50 failed auths/IP/hr; CAPTCHA on repeated failures |
| **Refund Fraud** | Refund limit: ≤ captured amount; multi-party approval for > $10K; velocity monitoring |
| **Webhook Replay** | Timestamp in signature; 5-min tolerance; merchant must verify |
| **Idempotency Key Reuse** | Request hash stored; mismatch → 400 error |
| **DDoS** | CloudFront + Shield Standard (free); Shield Advanced for critical merchants; WAF managed rules |

### Audit Logging
- **Immutable Event Log**: Every state change → MSK (Kafka) with 7-year retention
- **Log Fields**: `event_id`, `event_type`, `merchant_id`, `resource_id`, `actor` (user/key/system), `timestamp`, `request_id`, `diff` (before/after), `ip_address`, `user_agent`
- **Tamper Evidence**: MSK log is append-only; hash chaining (each event includes hash of previous); periodic hash verification job
- **Access Logging**: CloudTrail for all AWS API calls; VPC Flow Logs for network; Lambda invocation logs
- **Compliance Reports**: SOC 2 Type II evidence generated from audit log; PCI DSS ROC scope documented

---

## 10. Observability & Operations

### Metrics

| Category | Key Metrics | Target / Alert |
|----------|-------------|----------------|
| **Business** | `payment_volume`, `payment_success_rate`, `refund_rate`, `dispute_rate`, `processor_success_rate` | Success rate > 99.5%; dispute rate < 0.5% |
| **Latency** | `api_latency_p50`, `api_latency_p95`, `api_latency_p99`, `processor_latency_p99` | p99 < 500ms (charge); p99 < 200ms (tokenize) |
| **Availability** | `api_availability`, `processor_availability`, `webhook_delivery_rate` | 99.99%; webhook delivery > 99.9% in 24h |
| **Errors** | `error_rate_by_code`, `processor_error_rate`, `lambda_error_rate`, `dlq_size` | 5xx < 0.1%; DLQ = 0 |
| **Infrastructure** | `lambda_concurrency`, `lambda_duration`, `aurora_cpu`, `aurora_connections`, `redis_memory`, `sqs_queue_depth` | Concurrency < 80% limit; CPU < 70% |
| **Queue Health** | `sqs_visible_messages`, `sqs_age_of_oldest`, `step_functions_executions_failed` | Oldest message < 5 min; failed executions < 1% |

### Logging
- **Structured JSON**: All services log JSON with fields: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `merchant_id`, `request_id`, `message`, `context`
- **Correlation IDs**: `trace_id` (X-Ray) propagated via headers; `request_id` (API Gateway) for request-scoped correlation
- **Log Levels**: `ERROR` (failures requiring action), `WARN` (degraded, retries), `INFO` (key lifecycle events), `DEBUG` (verbose, sampled)
- **PII Redaction**: Automatic redaction of PAN, tokens, secrets in logs (Lambda extension)
- **Retention**: CloudWatch Logs: 30 days hot, 1 year archive (S3); MSK: 7 years

### Distributed Tracing
- **X-Ray**: Enabled on all Lambda, API Gateway, Step Functions, DynamoDB, Aurora (RDS Proxy)
- **Sampling**: 10% of requests + 100% of errors + 100% of `payment_intent.succeeded/failed`
- **Annotations**: `merchant_id`, `processor`, `payment_method_type`, `status`, `amount_bucket`
- **Service Map**: Auto-generated; identifies bottlenecks, error propagation

### Alerting

| Alert | Condition | Severity | Notification | Runbook |
|-------|-----------|----------|--------------|---------|
| **Payment Success Rate Drop** | `success_rate < 99%` over 5 min | P1 (Critical) | PagerDuty + Slack | Check processor health; failover; circuit breakers |
| **API p99 Latency > 500ms** | `p99 > 500ms` over 5 min | P1 | PagerDuty + Slack | Check Lambda concurrency; processor latency; Aurora CPU |
| **Processor Circuit Open** | `circuit_breaker_state = open` | P1 | PagerDuty + Slack | Verify processor status; check fallback routing |
| **DLQ Growth** | `dlq_messages > 100` | P2 (High) | Slack | Inspect DLQ; replay or fix consumer |
| **Aurora CPU > 80%** | `cpu > 80%` over 10 min | P2 | Slack | Check query performance; add read replica; scale writer |
| **Redis Memory > 85%** | `memory > 85%` | P2 | Slack | Check idempotency TTL; evict expired; add shard |
| **Reconciliation Mismatch > 1%** | `mismatch_rate > 1%` | P2 | Slack + Email (Finance) | Review exception report; manual investigation |
| **Webhook Delivery Rate < 99%** | `delivery_rate_24h < 99%` | P2 | Slack | Check merchant endpoints; retry DLQ |
| **Lambda Error Rate > 1%** | `errors/invocations > 1%` | P2 | Slack | Check logs; deploy fix; rollback if needed |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Processor Outage** | CloudWatch metric `processor_success_rate = 0`; circuit breaker open | 1. Confirm via processor status page<br>2. Verify fallback routing active<br>3. Alert merchant communication<br>4. Monitor recovery; close circuit when healthy |
| **Aurora Writer Failover** | RDS Event `failover_complete`; brief 5xx spike | 1. Verify new writer healthy (RDS Proxy)<br>2. Check replication lag = 0<br>3. Confirm application recovered automatically |
| **Stuck Payment (processing > 5 min)** | `payment_intent.status = processing` + `updated_at < now() - 5min` | 1. Query transaction table for processor response<br>2. If processor succeeded: complete locally<br>3. If processor failed: mark failed, notify merchant<br>4. If unknown: call processor reconciliation API |
| **Webhook Storm (merchant endpoint down)** | SQS queue depth growing; DLQ filling | 1. Pause delivery for affected merchant (EventBridge rule disable)<br>2. Alert merchant via email<br>3. After fix: replay from DLQ |
| **Reconciliation Exception Spike** | Daily report `mismatched_records > threshold` | 1. Download exception report from S3<br>2. Classify: timing diff, fee diff, missing txn<br>3. Auto-resolve timing/fee; escalate missing txn to ops |
| **KMS Throttling** | `ThrottlingException` on encrypt/decrypt | 1. Request quota increase<br>2. Implement client-side retry with jitter<br>3. Consider dedicated KMS (if sustained) |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Considered | Why Rejected |
|----------|-----------|------------------------|--------------|
| **Aurora PostgreSQL Global DB for ledger** | Strong consistency required for money; PostgreSQL ecosystem; Global DB gives active-active reads + < 1s replication; lower cost than Spanner | CockroachDB, Spanner, DynamoDB, RDS Multi-AZ | CockroachDB: operational complexity; Spanner: cost, vendor lock-in; DynamoDB: no transactions across items, eventual consistency; RDS: no cross-region read scaling |
| **Lambda + Step Functions over containers** | Pay-per-use for variable load; Step Functions = native saga orchestration (retries, timeouts, visual); provisioned concurrency solves cold starts | ECS Fargate, EKS, EC2 Auto Scaling | Containers: idle cost, more ops burden; EKS: overkill for stateless services; no native saga support |
| **Processor routing with fallback in Step Functions** | Centralized, visible, testable flow; handles 3DS async wait natively; retries built-in | Client-side routing, API Gateway integration, custom state machine | Client-side: no visibility, hard to change; API Gateway: no async wait; custom: reinventing Step Functions |
| **Idempotency keys in Redis + Aurora** | Redis: sub-ms latency for in-progress check; Aurora: durable completed results with unique constraint | DynamoDB only, Redis only, in-memory only | DynamoDB: higher latency, cost; Redis only: data loss on failover; in-memory: not distributed |
| **MSK Kafka for audit log** | Immutable, ordered, replayable; 7-year retention with tiered storage; feeds multiple consumers | S3 direct write, CloudWatch Logs, DynamoDB streams | S3: no ordering, no replay; CloudWatch: retention cost, no replay; DynamoDB: 24h TTL, not for audit |
| **SQS FIFO for webhooks** | Per-merchant ordering; content-based dedup; managed DLQ; visibility timeout | SNS + Lambda, EventBridge retry, Kafka | SNS: no ordering, no DLQ; EventBridge: limited retry; Kafka: overkill, consumer complexity |
| **Tokenization at edge (hosted fields)** | PCI SAQ A compliance — PAN never enters our VPC; reduces scope/cost | Server-side tokenization, iframe from processor | Server-side: PAN in logs/memory = SAQ D (expensive audit); processor iframe: less control, branding |
| **Double-entry ledger in same transaction** | Atomicity: money movement + record inseparable; audit trail; balance reconstruction | Separate ledger service, event sourcing, single-entry | Separate service: dual-write problem; event sourcing: complexity; single-entry: no audit trail |
| **Daily batch reconciliation** | Processor settlements are daily; batch is cost-effective; T+1 acceptable for finance | Real-time reconciliation, hourly batch | Real-time: processor doesn't support; hourly: diminishing returns, more complexity |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation Path |
|------------|--------|-----------------|
| **Aurora single writer per cluster** | Write throughput capped at ~50K TPS per cluster | Shard by `merchant_id` (16 logical shards → 4 writers); migrate to Aurora Limitless when GA |
| **Step Functions Express 100K state transitions/sec** | May limit capture/refund throughput at extreme scale | Batch captures; request limit increase; migrate to custom orchestrator if needed |
| **Processor latency variance (200-2000ms)** | p99 latency dependent on slowest processor | Async confirm for slow paths; SLA contracts; processor diversity |
| **3DS challenge abandonment** | ~15% of 3DS flows abandoned; revenue loss | Frictionless flow optimization; merchant retry UX; delegated authentication (future) |
| **PCI DSS scope creep** | Any new feature touching card data expands scope | Strict architecture review; tokenization boundary enforcement; annual audit |
| **Cross-region latency (70ms us-east-1 ↔ eu-west-1)** | Synchronous replication adds commit latency | Aurora Global DB uses dedicated network; accept for strong consistency; read from local replica |

### Future Improvements

| Improvement | Description | Effort |
|-------------|-------------|--------|
| **Aurora Limitless Database** | Automatic sharding, no manual shard management | Medium (when GA) |
| **Delegated Authentication (3DS 2.3)** | Merchant authenticates customer; liability shift without challenge | High (network participation) |
| **Network Tokens (EMVCo)** | Processor-agnostic tokens; automatic card updates; higher auth rates | Medium |
| **Real-time Reconciliation** | Stream processor events via webhook → continuous matching | High (processor support needed) |
| **ML-based Processor Routing** | Reinforcement learning for optimal processor selection per transaction | High |
| **Multi-currency Settlement** | Settle in merchant's currency; FX risk management | Medium |
| **Embedded Finance** | Offer merchant financing, instant payouts, virtual cards | High (new product) |
| **Open Banking / Pay by Bank** | Direct bank transfers via PSD2 APIs; lower cost | Medium |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Aurora PostgreSQL Global Database** for ledger — strong consistency for money, multi-region active-active reads, ACID transactions for double-entry ledger.
2. **Lambda + Step Functions** for compute — serverless cost model, native saga orchestration for multi-step flows (authorize→capture, refund, fallback), provisioned concurrency for latency.
3. **Processor Abstraction with Fallback Routing** — Step Functions orchestrates primary + fallback processors; circuit breakers; idempotency keys passed to processors for exactly-once.
4. **PCI SAQ A via Edge Tokenization** — Hosted fields iframe keeps PAN out of our infrastructure; KMS-encrypted tokens in DynamoDB; reduces audit scope/cost dramatically.
5. **Immutable Audit Log (MSK Kafka) + Daily Reconciliation** — 7-year retention, replayable, feeds analytics/compliance; batch reconciliation against processor settlements catches drift.

### Biggest Technical Challenges
1. **Exactly-once semantics across unreliable networks** — Solved by: client idempotency keys → Redis in-progress check → Aurora completed store → processor idempotency keys → Step Functions retries → consumer dedup.
2. **3DS async flow without blocking resources** — Step Functions `WaitForTaskToken` pattern frees Lambda during challenge (up to 10 min); scales to thousands of concurrent challenges.
3. **Multi-processor routing with sub-500ms p99** — Health-based routing, circuit breakers, connection pooling, provisioned concurrency, async fallback.
4. **Reconciliation at scale** — Daily batch parsing 10M+ rows; parallel Lambda per processor; exception-based review; S3 Parquet + Athena for analysis.
5. **Zero-downtime region failover** — Aurora Global DB (RPO=0, RTO<30s); Route 53 health checks; Lambda deployed in both regions; DynamoDB global tables.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Latency** | Strong consistency for ledger (synchronous replication) | ~5-10ms added write latency; accepted for correctness |
| **Serverless vs Control** | Lambda + Step Functions | Less control over runtime, cold starts (mitigated by provisioned concurrency), Step Functions limits |
| **Build vs Buy (Processors)** | Integrate multiple processors | Vendor lock-in to processor APIs; mitigated by abstraction layer |
| **Batch vs Real-time Reconciliation** | Daily batch | T+1 visibility into mismatches; accepted as industry standard |
| **PCI Scope vs Flexibility** | SAQ A (tokenization at edge) | Cannot implement custom card form; must use hosted fields/iframe |

### Potential Follow-up Questions
1. **How would you handle a processor that doesn't support idempotency keys?**
   - Record-first pattern: insert idempotency key as "in_progress" before call; on retry, check processor status via query API instead of retrying charge.
2. **How do you handle partial captures (e.g., split shipment)?**
   - PaymentIntent `capture_method=manual`; multiple capture calls each with `amount ≤ remaining_authorized`; each capture creates separate transaction + ledger entries.
3. **What if reconciliation finds a transaction in processor but not in gateway?**
   - "Missing in gateway" exception → ops investigates: likely webhook lost, or processor processed async. Resolution: create transaction + ledger entries manually with audit trail.
4. **How do you scale Aurora writes beyond single writer?**
   - Shard by `merchant_id` (16 logical shards); each shard = separate schema; route via application layer. Future: Aurora Limitless.
5. **How do you handle currency conversion for multi-currency merchants?**
   - Store amounts in minor units of presentment currency; FX rate at authorization time (processor); settlement in merchant's payout currency; ledger entries in both currencies with FX rate snapshot.
6. **What's your strategy for handling a massive flash sale (100K TPS for 1 hour)?**
   - Pre-warm provisioned concurrency; increase Aurora capacity (storage auto-scales, add read replicas); Redis cluster scale-out; SQS auto-scales; processor notification for expected volume.
7. **How do you ensure webhook delivery ordering per merchant?**
   - SQS FIFO with `MessageGroupId = merchant_id`; Lambda processes sequentially per group; EventBridge rule per event type targets same queue.
8. **How would you add support for a new payment method (e.g., crypto)?**
   - New processor integration in Step Functions routing; new `payment_method_type`; tokenization flow (if needed); reconciliation parser; feature flag for gradual rollout.

---

*Document Version: 1.0*  
*Generated: 2026-12-22*  
*Template: Generic_format.md v1.0*  
*Sources: Generic_format.md, system-design-explainer/NOTES.md, grokking-system-design (payment-system, distributed-transactions, idempotency, outbox-pattern, consistency-models, dynamo-key-value-store, spanner-global-sql, latency-numbers, sharding-strategies, strong-vs-eventual-consistency), awesome-system-design (payment-system, multi-step-processes, auth-system, queues-and-kafka, security, fundamentals/sql), system-design-primer (database, async, distributed transactions topics)*