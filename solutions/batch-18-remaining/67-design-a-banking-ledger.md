# System Design: Design a Banking Ledger

## 1. Problem Understanding

### Problem Statement
Design a banking ledger system that records all financial transactions with double-entry bookkeeping, ensures immutability and auditability, supports multi-currency accounts, provides real-time balance queries, and enables periodic reconciliation and regulatory reporting.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What is the scale? | 10M accounts, 50K TPS peak, 100M transactions/day |
| What consistency is required? | Strong consistency for ledger entries; eventual for balance reads |
| Multi-currency support? | Yes, with FX rates at transaction time |
| Regulatory requirements? | SOX, PCI-DSS, GDPR, audit trail retention 7+ years |
| Real-time vs batch? | Real-time posting, batch reconciliation nightly |
| Cross-border? | Yes, multi-region active-active for global banks |

### Scope & Assumptions
**In Scope:**
- Double-entry ledger with immutable entries
- Account management (open, close, freeze, limits)
- Transaction processing (transfer, deposit, withdrawal, fee, interest)
- Balance queries (current, available, at point-in-time)
- Reconciliation (internal, external, inter-system)
- Audit trail and regulatory reporting
- Multi-currency with FX conversion
- Idempotency and exactly-once semantics

**Out of Scope:**
- Core banking product logic (loans, mortgages, cards)
- Fraud detection (separate system, consumes ledger events)
- Customer onboarding/KYC
- Front-end banking apps
- Payment network integration (SWIFT, ACH, RTP - separate adapters)

### Actors / User Roles
| Actor | Responsibilities |
|-------|------------------|
| **Core Banking Services** | Initiate transfers, fees, interest accruals |
| **Payment Adapters** | Ingest external payment network messages |
| **Reconciliation Engine** | Match ledger vs sub-ledgers, external statements |
| **Audit/Compliance** | Query immutable trail, generate reports |
| **Customer Service** | View balances, transaction history, dispute |
| **Regulatory Reporting** | Generate periodic statutory reports |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Create double-entry journal entries (debit + credit pairs) | P0 |
| FR2 | Post transactions atomically (all entries or none) | P0 |
| FR3 | Query account balance (current, available, point-in-time) | P0 |
| FR4 | Support multi-currency accounts with FX conversion | P0 |
| FR5 | Enforce account limits (daily, monthly, per-transaction) | P0 |
| FR6 | Idempotent transaction submission via idempotency keys | P0 |
| FR7 | Immutable audit trail with tamper-evidence | P0 |
| FR8 | Periodic reconciliation (internal, external, inter-system) | P0 |
| FR9 | Account lifecycle (open, close, freeze, reopen) | P1 |
| FR10 | Generate regulatory reports (SOX, Basel III, local) | P1 |
| FR11 | Snapshot/archival for historical queries | P1 |
| FR12 | Event streaming for downstream consumers (fraud, analytics) | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | **Availability** | 99.99% (52.6 min/year downtime) |
| NFR2 | **Latency (p99)** | Post: <50ms, Balance: <20ms, Reconcile: <5s |
| NFR3 | **Throughput** | 50K TPS peak, 10K TPS sustained |
| NFR4 | **Consistency** | Strong for ledger writes; Read-your-writes for balances |
| NFR5 | **Durability** | Zero data loss (RPO=0), multi-AZ synchronous replication |
| NFR6 | **Retention** | 7 years hot, 10+ years cold (regulatory) |
| NFR7 | **Security** | Encryption at rest (AES-256), in transit (TLS 1.3), KMS-managed keys |
| NFR8 | **Auditability** | Every mutation logged with actor, timestamp, correlation ID |
| NFR9 | **Disaster Recovery** | RTO < 4 hours, RPO = 0 (synchronous multi-region) |
| NFR10 | **Scalability** | Horizontal scaling to 200K TPS with partitioning |

### Out of Scope
- Credit risk scoring, loan origination, card processing
- Real-time fraud decisioning (consumes events async)
- Customer-facing mobile/web UI
- Payment scheme certification (handled by adapter layer)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Calculation |
|--------|-------|-------------|
| Total Accounts | 10M | Retail + SME + Corporate |
| Daily Active Accounts | 3M | 30% DAU |
| Peak TPS | 50,000 | Black Friday / month-end |
| Sustained TPS | 10,000 | Average business day |
| Transactions/Day | 100M | 10K TPS × 86,400s × 0.115 utilization |
| Entries/Day | 200M | 2 entries per transaction (double-entry) |

### Read / Write Ratio
| Operation | Ratio | QPS (Peak) |
|-----------|-------|------------|
| **Write** (post entry, transfer) | 15% | 7,500 |
| **Read** (balance, history, audit) | 85% | 42,500 |
| **Reconciliation** (batch) | Nightly | 200M entries scanned |

### Storage Estimation
| Entity | Record Size | Daily Volume | Daily Growth | 7-Year Hot |
|--------|-------------|--------------|--------------|------------|
| **Journal Entry** | 500 bytes | 200M | 100 GB | 255 TB |
| **Account** | 1 KB | 10M | 10 GB | 25 TB |
| **Transaction** | 2 KB | 100M | 200 GB | 510 TB |
| **Reconciliation Log** | 300 bytes | 50M | 15 GB | 38 TB |
| **Audit Event** | 1 KB | 500M | 500 GB | 1.25 PB |
| **Snapshots** | Compressed | Weekly | 50 GB/week | 18 TB |
| **Total (Hot)** | | | **~875 GB/day** | **~2.1 PB** |

**Cold Storage (S3 Glacier):** ~10 PB for 10-year retention

### Bandwidth Estimation
| Direction | Peak | Average |
|-----------|------|---------|
| **Ingress** (writes + replication) | 7,500 × 2 KB × 3 replicas = 45 MB/s | 9 MB/s |
| **Egress** (reads + CDC + replication) | 42,500 × 1 KB × 2 = 85 MB/s | 17 MB/s |
| **Cross-region** (sync replication) | 45 MB/s | 9 MB/s |

### Key Observations
1. **Write path is latency-critical** — 50ms p99 requires synchronous local quorum, async cross-region
2. **Read-heavy workload** — Balance queries dominate; caching (Redis) essential for hot accounts
3. **Immutable append-only** — Perfect for log-structured storage (Kafka, QLDB, Aurora)
4. **Reconciliation is batch** — Can use columnar format (Parquet on S3) + Athena/Redshift
5. **Multi-currency** — FX rates at transaction time; store both base and transaction currency
6. **Partitioning key** — `account_id` for account-local operations; `transaction_id` for global ordering

---

## 4. API Design

### API Endpoints

#### Transaction Posting
```
POST   /v1/ledger/entries              # Post journal entry (idempotent)
POST   /v1/ledger/transfers            # Transfer between accounts (idempotent)
POST   /v1/ledger/batch-entries        # Batch post (max 1000 entries)
```

#### Balance & Query
```
GET    /v1/accounts/{accountId}/balance           # Current balance
GET    /v1/accounts/{accountId}/balance/available # Available balance (pending-aware)
GET    /v1/accounts/{accountId}/balance?asOf={ts} # Point-in-time balance
GET    /v1/accounts/{accountId}/entries           # Paginated entry history
GET    /v1/accounts/{accountId}/entries?currency={ccy}&from={ts}&to={ts}
```

#### Account Management
```
POST   /v1/accounts                    # Open account
GET    /v1/accounts/{accountId}        # Get account details
PATCH  /v1/accounts/{accountId}        # Update limits, status
POST   /v1/accounts/{accountId}/freeze # Freeze account
POST   /v1/accounts/{accountId}/close  # Close account
```

#### Reconciliation & Audit
```
POST   /v1/reconciliation/runs                    # Trigger reconciliation
GET    /v1/reconciliation/runs/{runId}            # Get reconciliation status
GET    /v1/reconciliation/runs/{runId}/breaks     # Get breaks/exceptions
GET    /v1/audit/entries?accountId={id}&from={ts}&to={ts}
GET    /v1/audit/entries?correlationId={id}       # Trace by correlation ID
```

#### Snapshots & Reporting
```
POST   /v1/snapshots                          # Create snapshot
GET    /v1/snapshots/{snapshotId}             # Get snapshot metadata
GET    /v1/reports/regulatory?type={type}&period={period}
```

### Request / Response Examples

#### Post Journal Entry (Idempotent)
```http
POST /v1/ledger/entries
Idempotency-Key: txn-abc-123
Content-Type: application/json

{
  "entries": [
    {
      "accountId": "acc-001",
      "amount": "1000.00",
      "currency": "USD",
      "direction": "DEBIT",
      "entryType": "TRANSFER_OUT",
      "description": "Wire transfer to acc-002"
    },
    {
      "accountId": "acc-002",
      "amount": "1000.00",
      "currency": "USD",
      "direction": "CREDIT",
      "entryType": "TRANSFER_IN",
      "description": "Wire transfer from acc-001"
    }
  ],
  "transactionId": "txn-abc-123",
  "correlationId": "corr-xyz-789",
  "metadata": {
    "channel": "WIRE",
    "initiator": "user-123",
    "reference": "INV-2024-001"
  }
}
```

**Response (201 Created):**
```json
{
  "transactionId": "txn-abc-123",
  "status": "POSTED",
  "postedAt": "2024-01-15T10:30:00.123Z",
  "entries": [
    {
      "entryId": "ent-001",
      "accountId": "acc-001",
      "balanceAfter": "5000.00"
    },
    {
      "entryId": "ent-002",
      "accountId": "acc-002",
      "balanceAfter": "15000.00"
    }
  ]
}
```

#### Get Balance
```http
GET /v1/accounts/acc-001/balance?currency=USD
```

**Response (200 OK):**
```json
{
  "accountId": "acc-001",
  "currency": "USD",
  "currentBalance": "5000.00",
  "availableBalance": "4500.00",
  "pendingDebits": "500.00",
  "pendingCredits": "0.00",
  "asOf": "2024-01-15T10:30:05.000Z"
}
```

### Authentication / Authorization
- **Authentication:** mTLS for service-to-service; OAuth 2.0 + JWT for user-facing APIs
- **Authorization:** RBAC with scopes: `ledger:write`, `ledger:read`, `ledger:admin`, `reconciliation:run`, `audit:read`
- **Audit Context:** All requests require `X-Request-ID` and `X-Actor-ID` headers for traceability

### Pagination / Filtering
- **Cursor-based pagination** for entry history: `?cursor={opaque}&limit=100`
- **Filtering:** `currency`, `entryType`, `dateRange`, `amountRange`, `status`
- **Sorting:** `postedAt` (default desc), `amount`, `entryType`

### Idempotency
- **Client-generated** `Idempotency-Key` (UUID v4) required for all mutating endpoints
- **Server stores** key + request hash + response for 30 days (configurable)
- **Duplicate detection:** Unique constraint on `(idempotency_key, account_id)` in idempotency table
- **In-progress handling:** Return `409 Conflict` with `Retry-After` if first attempt still processing

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| 400 | Invalid request (validation, negative amount) | No |
| 401 | Invalid/missing auth | No |
| 403 | Insufficient permissions | No |
| 404 | Account not found | No |
| 409 | Idempotency key conflict (different payload) | No |
| 409 | Account frozen/closed | No |
| 422 | Insufficient funds / limit exceeded | No |
| 429 | Rate limited | Yes (exponential backoff) |
| 500 | Internal error | Yes |
| 503 | Service unavailable (maintenance) | Yes |
| 504 | Timeout (downstream dependency) | Yes |

---

## 5. Data Model & Database Design

### Core Entities

```mermaid
erDiagram
    ACCOUNT ||--o{ JOURNAL_ENTRY : "has"
    ACCOUNT ||--o{ TRANSACTION : "participates"
    TRANSACTION ||--o{ JOURNAL_ENTRY : "contains"
    ACCOUNT ||--o{ ACCOUNT_LIMIT : "has"
    ACCOUNT ||--o{ FX_RATE : "uses"
    RECONCILIATION_RUN ||--o{ RECONCILIATION_BREAK : "produces"
    SNAPSHOT ||--o{ SNAPSHOT_ENTRY : "contains"
```

#### Account
| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `account_id` | UUID | PK | Unique identifier |
| `customer_id` | UUID | FK, Index | Customer reference |
| `account_type` | Enum | CHECKING, SAVINGS, LOAN, ESCROW, NOSTRO | |
| `currency` | CHAR(3) | ISO 4217 | Base currency |
| `status` | Enum | OPEN, FROZEN, CLOSED, PENDING_CLOSE | |
| `current_balance` | DECIMAL(19,4) | >=0 for asset accounts | Denormalized for fast reads |
| `available_balance` | DECIMAL(19,4) | | Current - pending |
| `version` | BIGINT | Optimistic locking | |
| `created_at` | TIMESTAMPTZ | | |
| `updated_at` | TIMESTAMPTZ | | |
| `closed_at` | TIMESTAMPTZ | Nullable | |

#### Journal Entry (Immutable, Append-Only)
| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `entry_id` | UUID | PK | Unique identifier |
| `transaction_id` | UUID | FK, Index | Groups entries |
| `account_id` | UUID | FK, Index | Account affected |
| `amount` | DECIMAL(19,4) | > 0 | Absolute amount |
| `currency` | CHAR(3) | ISO 4217 | Transaction currency |
| `base_currency_amount` | DECIMAL(19,4) | | Amount in account base currency |
| `fx_rate` | DECIMAL(19,8) | | Rate used (1 base = X txn ccy) |
| `direction` | Enum | DEBIT, CREDIT | Double-entry direction |
| `entry_type` | Enum | TRANSFER_IN/OUT, DEPOSIT, WITHDRAWAL, FEE, INTEREST, FX_GAIN/LOSS, ADJUSTMENT | |
| `balance_after` | DECIMAL(19,4) | | Running balance after entry |
| `description` | VARCHAR(500) | | Human-readable |
| `posted_at` | TIMESTAMPTZ | Index | When entry was committed |
| `value_date` | DATE | | Business date for interest |
| `created_by` | UUID | | Actor (service/user) |
| `correlation_id` | UUID | Index | End-to-end trace ID |

#### Transaction (Logical Grouping)
| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `transaction_id` | UUID | PK | Unique identifier |
| `idempotency_key` | VARCHAR(100) | Unique, Index | Client-provided |
| `request_hash` | CHAR(64) | SHA-256 of request | Detect payload mismatch |
| `status` | Enum | PENDING, POSTED, FAILED, REVERSED | |
| `transaction_type` | Enum | TRANSFER, PAYMENT, FEE, INTEREST, FX, ADJUSTMENT | |
| `channel` | Enum | WIRE, ACH, RTP, CARD, INTERNAL, API | |
| `total_entries` | INT | = 2 for transfer | Entry count |
| `net_amount` | DECIMAL(19,4) | | Sum of debits = sum of credits |
| `metadata` | JSONB | | Flexible attributes |
| `created_at` | TIMESTAMPTZ | | |
| `posted_at` | TIMESTAMPTZ | Nullable | |
| `reversed_at` | TIMESTAMPTZ | Nullable | |
| `reversal_reason` | VARCHAR(200) | Nullable | |

#### Account Limit
| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `account_id` | UUID | PK, FK | |
| `limit_type` | Enum | DAILY_DEBIT, DAILY_CREDIT, MONTHLY_DEBIT, PER_TXN, MAX_BALANCE | |
| `currency` | CHAR(3) | PK | |
| `limit_amount` | DECIMAL(19,4) | | |
| `current_usage` | DECIMAL(19,4) | | Rolling window counter |
| `window_start` | TIMESTAMPTZ | | Rolling window reset |

#### Reconciliation Run
| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `run_id` | UUID | PK | |
| `run_type` | Enum | INTERNAL, EXTERNAL_STATEMENT, INTER_SYSTEM | |
| `scope` | JSONB | | Accounts, date range, systems |
| `status` | Enum | RUNNING, COMPLETED, FAILED, PARTIAL | |
| `total_compared` | BIGINT | | |
| `matches` | BIGINT | | |
| `breaks` | BIGINT | | |
| `started_at` | TIMESTAMPTZ | | |
| `completed_at` | TIMESTAMPTZ | Nullable | |

#### Reconciliation Break
| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `break_id` | UUID | PK | |
| `run_id` | UUID | FK, Index | |
| `account_id` | UUID | Index | |
| `break_type` | Enum | MISSING_ENTRY, AMOUNT_MISMATCH, DATE_MISMATCH, CURRENCY_MISMATCH | |
| `ledger_amount` | DECIMAL(19,4) | | |
| `external_amount` | DECIMAL(19,4) | | |
| `difference` | DECIMAL(19,4) | | |
| `status` | Enum | OPEN, INVESTIGATING, RESOLVED, FALSE_POSITIVE | |
| `resolution_notes` | TEXT | | |
| `created_at` | TIMESTAMPTZ | | |
| `resolved_at` | TIMESTAMPTZ | Nullable | |

### Database Selection

| Data Type | Technology | Justification |
|-----------|------------|---------------|
| **Ledger Entries (Hot)** | **Amazon Aurora PostgreSQL** (Multi-AZ, Global Database) | ACID transactions, strong consistency, SQL for complex queries, synchronous multi-AZ replication, read replicas for balance queries |
| **Ledger Entries (Immutable Log)** | **Amazon QLDB** | Cryptographically verifiable immutable journal, built-in audit trail, SQL-compatible, serverless |
| **Account Balances (Hot Cache)** | **Amazon ElastiCache Redis** (Cluster Mode) | Sub-millisecond reads, atomic counters for pending balances, TTL for cache expiry |
| **Reconciliation / Analytics** | **Amazon Redshift** / **Athena on S3 (Parquet)** | Columnar storage, massive parallel scans, SQL interface |
| **Event Streaming** | **Amazon EventBridge** + **Kinesis Data Streams** | EventBridge for routing, Kinesis for high-throughput ordered streaming to consumers |
| **Idempotency Keys** | **Amazon DynamoDB** | Single-digit ms latency, TTL support, conditional writes for atomic check-and-set |
| **FX Rates** | **Amazon ElastiCache Redis** + **Aurora** (source of truth) | Fast lookup, daily batch load from provider |
| **Snapshots / Cold Storage** | **Amazon S3** (Standard-IA → Glacier → Deep Archive) | Cost-effective tiered retention, Parquet format |
| **Secrets / Keys** | **AWS KMS** + **Secrets Manager** | Encryption keys, database credentials, API keys |

### Schema Design (Aurora PostgreSQL)

```sql
-- Accounts table (partitioned by account_id hash)
CREATE TABLE accounts (
    account_id        UUID PRIMARY KEY,
    customer_id       UUID NOT NULL,
    account_type      VARCHAR(20) NOT NULL CHECK (account_type IN ('CHECKING','SAVINGS','LOAN','ESCROW','NOSTRO')),
    currency          CHAR(3) NOT NULL,
    status            VARCHAR(20) NOT NULL DEFAULT 'OPEN' CHECK (status IN ('OPEN','FROZEN','CLOSED','PENDING_CLOSE')),
    current_balance   NUMERIC(19,4) NOT NULL DEFAULT 0 CHECK (current_balance >= 0),
    available_balance NUMERIC(19,4) NOT NULL DEFAULT 0,
    version           BIGINT NOT NULL DEFAULT 0,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    closed_at         TIMESTAMPTZ
) PARTITION BY HASH (account_id);

-- Create 64 partitions for 10M accounts
CREATE TABLE accounts_p0 PARTITION OF accounts FOR VALUES WITH (MODULUS 64, REMAINDER 0);
-- ... p1 through p63

-- Journal Entries (append-only, partitioned by posted_at month)
CREATE TABLE journal_entries (
    entry_id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    transaction_id        UUID NOT NULL,
    account_id            UUID NOT NULL,
    amount                NUMERIC(19,4) NOT NULL CHECK (amount > 0),
    currency              CHAR(3) NOT NULL,
    base_currency_amount  NUMERIC(19,4) NOT NULL,
    fx_rate               NUMERIC(19,8) NOT NULL DEFAULT 1.0,
    direction             VARCHAR(6) NOT NULL CHECK (direction IN ('DEBIT','CREDIT')),
    entry_type            VARCHAR(30) NOT NULL,
    balance_after         NUMERIC(19,4) NOT NULL,
    description           VARCHAR(500),
    posted_at             TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    value_date            DATE NOT NULL,
    created_by            UUID NOT NULL,
    correlation_id        UUID NOT NULL
) PARTITION BY RANGE (posted_at);

-- Monthly partitions
CREATE TABLE journal_entries_2024_01 PARTITION OF journal_entries
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
-- ... auto-create via pg_partman

-- Critical indexes
CREATE INDEX idx_journal_entries_account_posted ON journal_entries (account_id, posted_at DESC);
CREATE INDEX idx_journal_entries_transaction ON journal_entries (transaction_id);
CREATE INDEX idx_journal_entries_correlation ON journal_entries (correlation_id);
CREATE INDEX idx_journal_entries_value_date ON journal_entries (value_date);

-- Transactions table
CREATE TABLE transactions (
    transaction_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    idempotency_key   VARCHAR(100) NOT NULL UNIQUE,
    request_hash      CHAR(64) NOT NULL,
    status            VARCHAR(20) NOT NULL DEFAULT 'PENDING' CHECK (status IN ('PENDING','POSTED','FAILED','REVERSED')),
    transaction_type  VARCHAR(30) NOT NULL,
    channel           VARCHAR(20) NOT NULL,
    total_entries     INT NOT NULL DEFAULT 2,
    net_amount        NUMERIC(19,4) NOT NULL DEFAULT 0,
    metadata          JSONB,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    posted_at         TIMESTAMPTZ,
    reversed_at       TIMESTAMPTZ,
    reversal_reason   VARCHAR(200)
);

CREATE INDEX idx_transactions_idempotency ON transactions (idempotency_key);
CREATE INDEX idx_transactions_created ON transactions (created_at);

-- Idempotency keys (DynamoDB in practice, but SQL schema for reference)
CREATE TABLE idempotency_keys (
    idempotency_key   VARCHAR(100) PRIMARY KEY,
    account_id        UUID NOT NULL,
    request_hash      CHAR(64) NOT NULL,
    response_body     JSONB NOT NULL,
    status            VARCHAR(20) NOT NULL CHECK (status IN ('IN_PROGRESS','COMPLETED','FAILED')),
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at        TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_idempotency_account ON idempotency_keys (account_id);
CREATE INDEX idx_idempotency_expires ON idempotency_keys (expires_at);

-- Account limits
CREATE TABLE account_limits (
    account_id      UUID NOT NULL,
    limit_type      VARCHAR(30) NOT NULL,
    currency        CHAR(3) NOT NULL,
    limit_amount    NUMERIC(19,4) NOT NULL,
    current_usage   NUMERIC(19,4) NOT NULL DEFAULT 0,
    window_start    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (account_id, limit_type, currency)
);

-- FX Rates (loaded daily)
CREATE TABLE fx_rates (
    from_currency   CHAR(3) NOT NULL,
    to_currency     CHAR(3) NOT NULL,
    rate            NUMERIC(19,8) NOT NULL,
    rate_date       DATE NOT NULL,
    source          VARCHAR(50) NOT NULL, -- e.g., 'REUTERS', 'ECB'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (from_currency, to_currency, rate_date)
);

-- Reconciliation
CREATE TABLE reconciliation_runs (
    run_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    run_type        VARCHAR(30) NOT NULL,
    scope           JSONB NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'RUNNING',
    total_compared  BIGINT NOT NULL DEFAULT 0,
    matches         BIGINT NOT NULL DEFAULT 0,
    breaks          BIGINT NOT NULL DEFAULT 0,
    started_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    completed_at    TIMESTAMPTZ
);

CREATE TABLE reconciliation_breaks (
    break_id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    run_id              UUID NOT NULL REFERENCES reconciliation_runs(run_id),
    account_id          UUID NOT NULL,
    break_type          VARCHAR(30) NOT NULL,
    ledger_amount       NUMERIC(19,4),
    external_amount     NUMERIC(19,4),
    difference          NUMERIC(19,4),
    status              VARCHAR(20) NOT NULL DEFAULT 'OPEN',
    resolution_notes    TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    resolved_at         TIMESTAMPTZ
);

CREATE INDEX idx_recon_breaks_run ON reconciliation_breaks (run_id);
CREATE INDEX idx_recon_breaks_account ON reconciliation_breaks (account_id, status);
```

### Indexing Strategy
| Table | Index | Purpose |
|-------|-------|---------|
| `journal_entries` | `(account_id, posted_at DESC)` | Balance history, pagination |
| `journal_entries` | `(transaction_id)` | Transaction reconstruction |
| `journal_entries` | `(correlation_id)` | End-to-end tracing |
| `journal_entries` | `(value_date)` | Interest accrual, regulatory |
| `transactions` | `(idempotency_key)` | Idempotency check (unique) |
| `transactions` | `(created_at)` | Time-range queries |
| `accounts` | `(customer_id)` | Customer portfolio view |
| `account_limits` | `(account_id, limit_type, currency)` | Limit enforcement |
| `reconciliation_breaks` | `(run_id)` | Run drill-down |
| `reconciliation_breaks` | `(account_id, status)` | Account break dashboard |

### Partitioning / Sharding
| Strategy | Implementation |
|----------|----------------|
| **Accounts** | Hash partitioning on `account_id` (64 partitions) — uniform distribution, local transactions |
| **Journal Entries** | Range partitioning on `posted_at` (monthly) — time-series access pattern, partition pruning |
| **Transactions** | Hash on `transaction_id` (co-located with first entry's account) |
| **Cross-shard Transactions** | Saga orchestrator (Step Functions) with 2PC emulation via reservation entries |

**Shard Count:** 64 logical shards → maps to 8 Aurora writer instances (8 shards each) with read replicas

### Data Lifecycle
| Data | Hot (Aurora/QLDB) | Warm (S3 Standard-IA) | Cold (S3 Glacier) | Delete |
|------|-------------------|----------------------|-------------------|--------|
| Journal Entries | 2 years | 5 years | 3 years | Never (regulatory) |
| Account Balances | Current + 1 year | — | — | On account close + 7y |
| Transactions | 2 years | 5 years | 3 years | Never |
| Reconciliation Logs | 1 year | 3 years | 3 years | 7 years |
| Audit Events | 1 year | 3 years | 3 years | 10 years |
| Snapshots | 13 months | 5 years | 2 years | 7 years |
| Idempotency Keys | 30 days | — | — | Auto-expire (TTL) |
| FX Rates | 2 years | — | — | 7 years |

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph Clients["Clients & Upstream Systems"]
        CBS[Core Banking Services]
        PA[Payment Adapters]
        CS[Customer Service Portal]
        RE[Regulatory Reporting]
    end

    subgraph Edge["Edge Layer"]
        GW[API Gateway<br/>Auth, Rate Limit, Routing]
        LB[Load Balancer]
    end

    subgraph Services["Core Services"]
        LS[Ledger Service<br/>Post, Validate, Balance]
        AS[Account Service<br/>Lifecycle, Limits]
        RS[Reconciliation Service<br/>Match, Break Mgmt]
        SS[Snapshot Service<br/>Point-in-time Views]
        FS[FX Service<br/>Rates, Conversion]
    end

    subgraph Async["Async Processing"]
        KF[Kafka / Event Stream]
        CDC[Change Data Capture]
        DLQ[Dead Letter Queue]
    end

    subgraph Storage["Storage Layer"]
        PG[(Aurora PostgreSQL<br/>Hot Ledger + Accounts)]
        QLDB[(QLDB<br/>Immutable Audit Journal)]
        RC[(Redis Cluster<br/>Balances, Limits, FX)]
        DDB[(DynamoDB<br/>Idempotency Keys)]
        S3[(S3 / Redshift<br/>Analytics, Cold Storage)]
    end

    subgraph Downstream["Downstream Consumers"]
        FD[Fraud Detection]
        AN[Analytics / ML]
        WH[Data Warehouse]
        NT[Notification Service]
    end

    Clients --> GW
    GW --> LB
    LB --> LS
    LB --> AS
    LB --> RS
    LB --> SS
    LB --> FS

    LS --> PG
    LS --> QLDB
    LS --> RC
    LS --> DDB
    LS --> KF

    AS --> PG
    AS --> RC

    RS --> PG
    RS --> S3
    RS --> KF

    SS --> PG
    SS --> S3

    FS --> RC
    FS --> PG

    PG --> CDC
    CDC --> KF
    KF --> S3
    KF --> FD
    KF --> AN
    KF --> WH
    KF --> NT

    KF -.-> DLQ
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | TLS termination, auth (mTLS/JWT), rate limiting, request routing, request/response transformation | Kong / AWS API Gateway |
| **Load Balancer** | L7 routing, health checks, TLS passthrough | AWS ALB / NLB |
| **Ledger Service** | **Core write path**: validate double-entry, enforce limits, post atomically, update balances, emit events | Java/Go, Spring Boot/gRPC |
| **Account Service** | Account CRUD, status transitions, limit configuration, freeze/unfreeze | Java/Go |
| **Reconciliation Service** | Schedule runs, fetch external data, compare, create breaks, resolve | Python/Spark, Step Functions |
| **Snapshot Service** | Create point-in-time views, materialize balances, serve historical queries | Go, Redshift UNLOAD |
| **FX Service** | Load daily rates, convert amounts, cache rates, handle rate gaps | Go, Redis |
| **Kafka / Event Stream** | Durable event log for CDC, downstream consumers, replay | MSK / Kinesis |
| **CDC** | Capture Aurora changes → Kafka (Debezium) | Debezium on MSK Connect |
| **Aurora PostgreSQL** | Hot ledger, accounts, transactions, limits — ACID, strong consistency | Aurora Global DB |
| **QLDB** | Immutable, cryptographically verifiable audit journal | QLDB |
| **Redis Cluster** | Hot balances, pending amounts, limit counters, FX rates | ElastiCache Cluster Mode |
| **DynamoDB** | Idempotency keys with TTL, conditional writes | DynamoDB |
| **S3 / Redshift** | Columnar analytics, reconciliation data, cold storage, regulatory reports | S3 + Athena/Redshift |

### Communication Patterns

| Interaction | Pattern | Protocol | Reason |
|-------------|---------|----------|--------|
| Client → Gateway | Sync | HTTPS/gRPC | Low latency, request-response |
| Gateway → Services | Sync | gRPC | Internal, typed contracts, streaming |
| Ledger → DB | Sync | PostgreSQL Protocol | ACID transaction boundary |
| Ledger → QLDB | Sync | QLDB Driver | Immutable commit within same TX |
| Ledger → Redis | Sync | RESP3 | Sub-ms cache updates |
| Ledger → DynamoDB | Sync | HTTP/JSON | Idempotency check (fast) |
| Ledger → Kafka | Async | Kafka Protocol | Fire-and-forget event emission |
| CDC → Kafka | Async | Kafka Connect | Non-blocking change capture |
| Reconciliation → External | Async | SFTP/API/Queue | Batch, variable latency |
| Downstream Consumers | Async | Kafka / Kinesis | High throughput, replayable |

### Request / Data Flow: Post Transfer

```mermaid
sequenceDiagram
    participant Client
    participant GW as API Gateway
    participant LS as Ledger Service
    participant DDB as DynamoDB (Idempotency)
    participant PG as Aurora PostgreSQL
    participant QLDB as QLDB
    participant RC as Redis
    participant KF as Kafka

    Client->>GW: POST /transfers (Idempotency-Key: txn-123)
    GW->>LS: gRPC PostTransfer(req)
    
    LS->>DDB: Conditional PutItem (key=txn-123, attr=IN_PROGRESS)
    alt Key exists (duplicate)
        DDB-->>LS: ConditionalCheckFailed
        LS->>DDB: GetItem (key=txn-123)
        DDB-->>LS: Stored response
        LS-->>GW: Return stored response (200)
    else Key inserted
        LS->>PG: BEGIN TRANSACTION
        LS->>PG: SELECT accounts FOR UPDATE (acc-001, acc-002)
        LS->>PG: Validate limits, balances, status
        LS->>PG: INSERT journal_entries (2 rows)
        LS->>PG: UPDATE accounts (balance, version)
        LS->>PG: INSERT transactions (status=POSTED)
        LS->>PG: COMMIT
        
        LS->>QLDB: Execute INSERT (same entries) -- separate TX but same data
        LS->>RC: MSET balance:acc-001, balance:acc-002, pending:acc-001
        LS->>DDB: UpdateItem (key=txn-123, status=COMPLETED, response=...)
        LS->>KF: Produce LedgerPostedEvent (async, fire-and-forget)
        LS-->>GW: 201 Created with balances
    end
    GW-->>Client: Response
```

### Technology Choices Justification

| Decision | Rationale |
|----------|-----------|
| **Aurora Global DB** | Synchronous multi-AZ + asynchronous cross-region; PostgreSQL compatibility; read replicas for scale |
| **QLDB** | Purpose-built for immutable ledgers; cryptographic verification; no separate audit table needed |
| **Redis Cluster** | Sub-ms latency for balance reads; atomic INCR for pending; horizontal scaling |
| **DynamoDB** | Single-digit ms for idempotency; TTL auto-expiry; conditional writes = atomic check-and-set |
| **Kinesis/MSK** | Ordered, replayable event stream; exactly-once semantics available; integrates with Lambda/Step Functions |
| **Step Functions** | Saga orchestration for cross-shard transactions; visual debugging; built-in retries |
| **Debezium CDC** | Non-intrusive change capture; no application code changes; supports snapshots |
| **S3 + Parquet + Athena** | Cost-effective analytics; serverless queries; partition pruning by date |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Post Transfer (Double-Entry, Atomic)

```mermaid
flowchart TD
    A[Receive Request] --> B{Idempotency Check<br/>DynamoDB Conditional Put}
    B -->|Duplicate| C[Return Stored Response]
    B -->|New| D[Acquire Account Locks<br/>SELECT FOR UPDATE]
    D --> E[Validate:<br/>- Account status OPEN<br/>- Sufficient available balance<br/>- Limits not exceeded<br/>- Currency supported]
    E -->|Fail| F[Rollback, Return Error]
    E -->|Pass| G[Compute FX if Multi-Currency]
    G --> H[Build Journal Entries<br/>DEBIT source, CREDIT dest]
    H --> I[Execute in Single PG Transaction:<br/>1. INSERT journal_entries (2 rows)<br/>2. UPDATE accounts (balance, version)<br/>3. INSERT transactions (POSTED)]
    I --> J[Commit PG Transaction]
    J --> K[Write to QLDB<br/>(Separate TX, Same Data)]
    K --> L[Update Redis Cache<br/>Balances + Pending]
    L --> M[Update DynamoDB<br/>Idempotency = COMPLETED]
    M --> N[Emit LedgerPostedEvent to Kafka]
    N --> O[Return Success with Balances]
```

**Key Guarantees:**
- **Atomicity:** All 3 DB writes (entries, accounts, transactions) in one PG transaction
- **Double-Entry:** Application enforces sum(debits) = sum(credits) per transaction
- **Immutability:** QLDB write after PG commit; QLDB is append-only by design
- **Idempotency:** DynamoDB conditional write prevents double-post
- **Consistency:** `SELECT FOR UPDATE` serializes concurrent transfers on same account

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent transfers on same account** | `SELECT ... FOR UPDATE` on account rows (pessimistic locking); queue wait < 10ms typical |
| **Concurrent transfers on different accounts** | No contention; parallel execution |
| **Cross-shard transfer** | Saga orchestrator (Step Functions): Reserve → Confirm/Release |
| **Optimistic alternative** | `version` column on accounts; retry on conflict (lower contention) |
| **Hot account (e.g., settlement account)** | Dedicated shard; async credit posting with reconciliation |

**Lock Ordering:** Always lock accounts in deterministic order (lower `account_id` first) to prevent deadlocks.

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **Post Entry/Transfer** | **Strong (Linearizable)** | Money movement requires single source of truth |
| **Balance Read (Current)** | **Read-Your-Writes** | Redis cache invalidated on write; fallback to PG |
| **Balance Read (Point-in-Time)** | **Snapshot Isolation** | MVCC in PG; consistent as of `asOf` timestamp |
| **Reconciliation** | **Eventual (Batch)** | Nightly; compares committed state |
| **Audit Query** | **Strong** | QLDB provides cryptographic proof |
| **Downstream Events** | **At-Least-Once** | Consumers must be idempotent |

### Caching Strategy

| Cache | Key | TTL | Invalidation | Consistency |
|-------|-----|-----|--------------|-------------|
| **Current Balance** | `bal:{account_id}:{currency}` | 5 min | On write (DEL) | Read-your-writes via write-through |
| **Available Balance** | `avail:{account_id}:{currency}` | 30 sec | On write (DEL) | Pending-aware; shorter TTL |
| **Pending Amounts** | `pend:{account_id}:{currency}:{debit\|credit}` | 1 min | On write (INCR/DECR) | Atomic counters |
| **FX Rates** | `fx:{from}:{to}:{date}` | 24 hr | Daily reload | Stale read acceptable (rate dated) |
| **Account Metadata** | `acct:{account_id}` | 10 min | On update (DEL) | Low churn |

**Cache Warming:** Pre-populate hot accounts (top 1% by volume) on startup via batch job.

### Asynchronous Processing

```mermaid
flowchart LR
    subgraph Producer["Ledger Service"]
        LS[Post Transfer] --> KF[Kinesis: ledger-events]
    end
    
    subgraph Consumers["Downstream Consumers"]
        KF --> FD[Fraud Detection<br/>Real-time scoring]
        KF --> AN[Analytics<br/>Kinesis Data Analytics]
        KF --> WH[Data Warehouse<br/>Firehose → S3 → Redshift]
        KF --> NT[Notifications<br/>Email/SMS/Push]
        KF --> RS[Reconciliation<br/>Accumulate for nightly]
    end
    
    subgraph DLQ["Error Handling"]
        KF -.->|Failed after retries| DLQ[Dead Letter Queue]
        DLQ --> AL[Alert + Manual Replay]
    end
```

| Stream | Partitions | Retention | Consumers |
|--------|------------|-----------|-----------|
| `ledger.posted` | 64 (by account_id hash) | 7 days | Fraud, Analytics, Warehouse, Notifications |
| `ledger.reversed` | 16 | 7 days | Fraud, Warehouse |
| `account.lifecycle` | 8 | 30 days | CRM, Compliance |
| `reconciliation.breaks` | 8 | 90 days | Ops Dashboard, Alerting |

**Ordering Guarantee:** Per-account ordering via partition key = `account_id`. Cross-account ordering not guaranteed.

**Exactly-Once Effect:** Consumers use `transaction_id` as deduplication key (stored in DynamoDB/Redis with TTL).

### Failure Scenarios & Recovery

| Failure | Detection | Recovery | RTO/RPO |
|---------|-----------|----------|---------|
| **Aurora Writer AZ Failure** | Health check, replica promotion | Auto-failover to standby (30-60s) | RTO < 60s, RPO = 0 (sync) |
| **Aurora Region Failure** | Global DB status | Promote secondary region (manual, 5-15 min) | RTO < 15m, RPO < 1s (async lag) |
| **Redis Node Failure** | ElastiCache auto-failover | Replica promotion, client retry | RTO < 30s, RPO = 0 (cache rebuild from PG) |
| **Kinesis Partition Loss** | Consumer lag metric | Reshard, replay from checkpoint | RTO < 5m, RPO = 0 (retained 7d) |
| **Idempotency Key Collision** | 409 on conditional write | Client retry with new key | N/A (client-side) |
| **Double-Entry Violation (Bug)** | Reconciliation break, QLDB verification | Compensating entry, investigation | Manual |
| **FX Rate Missing** | Validation error on post | Fallback to previous day rate + alert | N/A (fail fast) |
| **Network Partition (Split-Brain)** | Quorum loss in Aurora | Minority partition rejects writes | RPO = 0 (no split-brain writes) |

### Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **Hot Account Contention** | Lock wait time > 50ms on settlement accounts | Dedicated shard; async credit with reconciliation; increase partitions |
| **Cross-Shard Transfer Latency** | Saga takes 200-500ms | Optimize Step Functions; parallelize reservations; local-first design |
| **Redis Memory Pressure** | Eviction rate > 0 | Increase nodes; reduce TTL; offload cold accounts to PG read replicas |
| **Kinesis Throttling** | PutRecord latency spike | Increase shards; batch puts (KPL); monitor `PutRecord.Bytes` |
| **Reconciliation Scan Time** | Nightly run > 4 hours | Partition by account; parallel Spark jobs; incremental CDC-based |
| **QLDB Write Latency** | p99 > 100ms | Batch QLDB writes; async with reconciliation verification |
| **Aurora Storage Growth** | Cost spike | Tier to S3 via Aurora Export; partition pruning; compress old partitions |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **API Gateway** | Add instances (CPU > 70%) | Request rate, latency |
| **Ledger Service** | Add pods (K8s HPA) | gRPC queue depth, CPU, custom metric (TPS) |
| **Aurora Writer** | Vertical (instance class) → Read replicas for reads | Write throughput, storage |
| **Aurora Read Replicas** | Add replicas (max 15) | Read replica lag, CPU |
| **Redis Cluster** | Add shards (rebalance slots) | Memory > 70%, CPU > 60% |
| **Kinesis** | Split/merge shards | IncomingBytes > 80% of limit |
| **DynamoDB** | On-demand / Provisioned with autoscaling | Consumed capacity > 70% |

**Shard Splitting Strategy:** Pre-split 64 partitions → 128 → 256 as accounts grow. Use consistent hashing for account-to-shard mapping.

### Load Balancing
- **ALB (L7):** Path-based routing (`/ledger/*` → Ledger Service, `/accounts/*` → Account Service)
- **NLB (L4):** gRPC/TLS passthrough for service-to-service
- **Client-Side:** gRPC resolver with round-robin + locality awareness
- **Circuit Breaker:** Resilience4j / Go-breaker on all outbound calls (timeout 5s, error rate > 50% → open)

### Fault Tolerance
| Component | Redundancy | Failover |
|-----------|------------|----------|
| **Aurora** | Multi-AZ (1 writer + 2 readers) + Global DB (1 secondary region) | Auto (AZ), Manual (Region) |
| **Redis** | Cluster mode (3+ shards, 1 replica each) | Auto (ElastiCache) |
| **Kinesis** | 3 AZ replication | Automatic |
| **DynamoDB** | 3 AZ replication | Automatic |
| **QLDB** | 3 AZ replication | Automatic |
| **Ledger Service** | 3+ AZ deployment (K8s) | K8s rescheduling |
| **API Gateway** | Multi-AZ | ALB health checks |

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Region)** | < 15 minutes | Aurora Global DB failover + DNS switch (Route 53 health checks) |
| **RPO (Region)** | < 1 second | Aurora async replication lag typically < 500ms |
| **RTO (AZ)** | < 60 seconds | Aurora auto-failover, Redis auto-failover |
| **RPO (AZ)** | 0 | Synchronous replication |
| **Backup** | Daily snapshots + continuous | Aurora automated backups (35 days), QLDB export to S3 |
| **Point-in-Time Recovery** | Any second | Aurora PITR, QLDB built-in |

**DR Runbook:** Monthly failover test to secondary region; automated via Step Functions + Lambda.

### Performance Optimization
| Technique | Impact |
|-----------|--------|
| **Connection Pooling** | PgBouncer (1000 client → 100 DB connections) |
| **Prepared Statements** | Parse once, execute many (90% of queries) |
| **Batch Inserts** | `COPY` / multi-row `INSERT` for reconciliation loads |
| **Async Commit** | `synchronous_commit = remote_apply` for cross-AZ durability |
| **Redis Pipelining** | Batch MGET/MSET for bulk balance reads |
| **Kinesis Producer Library (KPL)** | Aggregation, retries, compression |
| **Partition Pruning** | Monthly partitions + `posted_at` filter = 1/12 data scanned |
| **Covering Indexes** | `INCLUDE (balance_after)` on journal_entries for balance queries |
| **Read Replicas** | Offload 85% read traffic from writer |

---

## 9. Security & Data Protection

### Authentication
- **Service-to-Service:** mTLS (SPIFFE/SPIRE issued certs), validated at API Gateway
- **User-Facing:** OAuth 2.0 Authorization Code + PKCE, JWT access tokens (15 min), refresh tokens (rotation)
- **Internal Admin:** AWS IAM Identity Center + MFA

### Authorization (RBAC)
| Role | Scopes |
|------|--------|
| `ledger_writer` | `ledger:write`, `ledger:read` |
| `ledger_reader` | `ledger:read` |
| `account_admin` | `account:write`, `account:read`, `ledger:read` |
| `reconciliation_operator` | `reconciliation:run`, `reconciliation:read` |
| `auditor` | `audit:read`, `ledger:read` |
| `regulatory_reporter` | `reports:generate`, `audit:read` |

**Policy Enforcement:** OPA (Open Policy Agent) at API Gateway + service-level checks.

### Data Encryption
| State | Mechanism | Key Management |
|-------|-----------|----------------|
| **In Transit** | TLS 1.3 (all connections) | ACM for public, SPIRE for internal |
| **At Rest (Aurora)** | AES-256 (AWS managed) | AWS KMS (CMK per environment) |
| **At Rest (QLDB)** | AES-256 (AWS managed) | AWS KMS |
| **At Rest (Redis)** | AES-256 (in-transit + at-rest) | AWS KMS |
| **At Rest (DynamoDB)** | AES-256 (AWS managed) | AWS KMS |
| **At Rest (S3)** | SSE-KMS (AES-256) | AWS KMS (bucket key) |
| **Application-Level** | Field-level encryption for PII | AWS Encryption SDK + KMS |

### PII / Sensitive Data
| Data | Classification | Handling |
|------|----------------|----------|
| `customer_id` | PII (indirect) | Pseudonymized in analytics; tokenized in logs |
| `account_id` | Internal | Not PII; used as partition key |
| `correlation_id` | Trace | No PII |
| `metadata` (JSONB) | May contain PII | Schema validation; reject unknown fields; encrypt sensitive keys |
| `description` | May contain PII | Length-limited; sanitized for logs |

**Data Minimization:** Only store what's needed for ledger operations. No full card numbers, SSN, etc.

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **Rate Limiting** | Token bucket per client (API Gateway: 10K req/min burst, 1K sustained) |
| **Idempotency Key Exhaustion** | Per-account key limit (10K active); TTL 30 days |
| **Large Payload** | Max 1000 entries/batch; 1MB request limit |
| **Replay Attacks** | Idempotency key + request hash binding |
| **Enumeration** | UUIDv7 (time-ordered but unguessable); no sequential IDs |
| **Injection** | Parameterized queries; input validation; JSON schema validation |

### Audit Logging
| Event | Logged Fields | Retention |
|-------|---------------|-----------|
| **Ledger Post** | `transaction_id`, `account_ids`, `amounts`, `actor`, `timestamp`, `correlation_id`, `source_ip` | 10 years (QLDB + S3) |
| **Account Change** | `account_id`, `field`, `old_value`, `new_value`, `actor`, `timestamp` | 10 years |
| **Reconciliation** | `run_id`, `breaks_found`, `actor`, `timestamp` | 7 years |
| **AuthZ Decision** | `principal`, `resource`, `action`, `decision`, `timestamp` | 1 year |
| **Admin Action** | `actor`, `action`, `target`, `timestamp`, `reason` | 10 years |

**Log Format:** Structured JSON → CloudWatch Logs → OpenSearch (hot) → S3 (cold)

---

## 10. Observability & Operations

### Metrics

#### Business Metrics
| Metric | Type | Alert Threshold |
|--------|------|-----------------|
| `ledger.transactions.posted.total` | Counter | — |
| `ledger.transactions.failed.total` | Counter | > 0.1% of posted |
| `ledger.transactions.latency.p99` | Histogram | > 50ms |
| `ledger.balance.read.latency.p99` | Histogram | > 20ms |
| `ledger.accounts.active` | Gauge | — |
| `ledger.breaks.open` | Gauge | > 100 |
| `ledger.reconciliation.duration` | Histogram | > 4 hours |

#### Infrastructure Metrics
| Metric | Source | Alert Threshold |
|--------|--------|-----------------|
| `aurora.cpu.utilization` | CloudWatch | > 80% for 5m |
| `aurora.free_storage` | CloudWatch | < 20% |
| `aurora.replica_lag` | CloudWatch | > 1s |
| `redis.memory.used_pct` | CloudWatch | > 75% |
| `redis.cpu.utilization` | CloudWatch | > 70% |
| `kinesis.put_records.throttled` | CloudWatch | > 0 |
| `kinesis.consumer_lag` | CloudWatch | > 10000 records |
| `dynamodb.throttled_requests` | CloudWatch | > 0 |
| `ql.db.write_latency.p99` | CloudWatch | > 100ms |

### Logging
- **Format:** JSON with fields: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `account_id`, `transaction_id`, `message`, `context`
- **Correlation:** `trace_id` propagated via gRPC metadata / HTTP headers (`X-B3-TraceId`)
- **Sampling:** 100% for errors/warn; 10% for info/debug (tail-based sampling for traces)
- **Destinations:** CloudWatch Logs (hot, 30 days) → S3 (cold, 7 years, Parquet)

### Distributed Tracing
- **Instrumentation:** OpenTelemetry (Java/Go auto-instrumentation + manual spans)
- **Backend:** AWS X-Ray (integrated with ALB, API Gateway, Lambda, ECS/EKS)
- **Key Spans:** `POST /transfers` → `LedgerService.PostTransfer` → `Aurora.Transaction` → `QLDB.Commit` → `Redis.MSET` → `Kinesis.PutRecord`
- **Sampling Rate:** 100% for errors, 5% for success, 100% for `reconciliation` traces

### Alerting
| Alert | Severity | Condition | Runbook |
|-------|----------|-----------|---------|
| `LedgerPostLatencyHigh` | P1 | p99 > 50ms for 5m | Check Aurora CPU, locks, Redis |
| `LedgerPostErrorRate` | P1 | Error rate > 0.5% for 2m | Check DLQ, downstream deps |
| `AuroraReplicaLag` | P2 | Lag > 5s for 5m | Check reader load, promote if needed |
| `RedisMemoryPressure` | P2 | Used > 80% | Scale cluster, evict cold keys |
| `KinesisConsumerLag` | P2 | Lag > 50k for 10m | Scale consumers, check processing time |
| `ReconciliationBreaksSpike` | P2 | Breaks > 500 in run | Investigate source system |
| `QLDBWriteLatency` | P2 | p99 > 200ms | Check QLDB capacity, batch writes |
| `IdempotencyKeyCollisionRate` | P3 | > 10/min | Check client integration |

### Operational Recovery
| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **Balance Mismatch** | Query QLDB vs Aurora vs Redis | Rebuild Redis from Aurora; verify QLDB hash chain |
| **Stuck Transfer (PENDING)** | Check `transactions` table, idempotency key | Complete or compensate via admin API |
| **Reconciliation Break** | Drill into `reconciliation_breaks` | Match external statement; create adjustment entry |
| **Cross-Region Replication Lag** | Aurora Global DB metrics | Pause non-critical writes; monitor lag drain |
| **Hot Account Lock Contention** | `pg_locks` + `pg_stat_activity` | Move to dedicated shard; async credit |
| **Idempotency Key False Positive** | Compare `request_hash` in DynamoDB | Manual override; issue new key to client |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| # | Decision | Rationale | Alternatives Considered |
|---|----------|-----------|-------------------------|
| 1 | **Double-Entry Enforced in Application** | Database cannot enforce cross-row constraints; application owns the invariant | DB triggers (fragile), Materialized views (stale), Separate ledger service (chosen) |
| 2 | **Aurora + QLDB Dual Write** | Aurora for operational queries, QLDB for immutable audit; both ACID | QLDB only (no complex SQL), Aurora only (no crypto proof), Event sourcing (complex) |
| 3 | **Synchronous Multi-AZ, Async Cross-Region** | RPO=0 for AZ failure; RPO<1s for region; cost/performance balance | Sync cross-region (high latency), Async only (RPO>0) |
| 4 | **Partition by Account (Hash)** | Local transactions, uniform distribution, no cross-shard for 95% of transfers | Range by date (bad for account queries), Customer-based (skew) |
| 5 | **Redis for Balance Cache** | Sub-ms reads, atomic pending counters, horizontal scaling | PG read replicas only (higher latency), In-memory in service (not shared) |
| 6 | **DynamoDB for Idempotency** | Conditional writes = atomic check-and-set; TTL auto-cleanup | PG unique index (contention), Redis SETNX (no durability) |
| 7 | **Saga for Cross-Shard Transfers** | No distributed lock manager; Step Functions provides durability, visibility | 2PC (blocking, not available), Choreography (hard to debug) |
| 8 | **Kinesis for Event Streaming** | Ordered per partition, replay, exactly-once, integrates with AWS | Kafka (MSK) - similar, chosen for KPL + Firehose integration |
| 9 | **Monthly Range Partitions** | Time-series access pattern; partition pruning; easy archival | Hash partitions (no pruning), Daily (too many) |
| 10 | **FX Rate at Transaction Time** | Immutable rate stored with entry; no retroactive changes | Real-time lookup (latency, availability), Daily snapshot only (stale) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Single Database (Aurora only)** | No cryptographic immutability proof; audit requires separate tamper-evident store |
| **Event Sourcing (Kafka as Source of Truth)** | Rebuild cost too high; read-after-write lag unacceptable for balances; over-engineering |
| **Cassandra/DynamoDB for Ledger** | No ACID transactions; double-entry requires multi-row atomicity; LWT too slow |
| **Blockchain/DLT** | Throughput too low; latency too high; operational complexity; regulatory uncertainty |
| **Synchronous Cross-Region** | Write latency > 100ms (inter-region RTT); violates NFR2 |
| **Choreography for Cross-Shard** | No central visibility; debugging distributed; compensation ordering complex |
| **No Cache (PG Read Replicas Only)** | p99 balance read > 50ms under load; fails NFR2 |
| **Optimistic Locking Only** | High contention on hot accounts causes retry storms; pessimistic more predictable |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation Path |
|------------|--------|-----------------|
| **Cross-Shard Transfer Latency** | 200-500ms vs 20ms local | Increase shard count; co-locate related accounts; async credit with compensation |
| **QLDB Write Throughput** | ~1000 TPS per ledger | Multiple QLDB ledgers (per shard); batch commits |
| **Reconciliation Full Scan** | O(n) nightly | Incremental CDC-based reconciliation; materialized views |
| **Hot Account Contention** | Serializes all transfers on one account | Dedicated shard; queue-based async posting |
| **FX Rate Gaps** | Rejects transactions on missing rates | Pre-load 30 days; fallback to last known + alert |
| **Schema Evolution** | Adding fields requires migration | JSONB for flexible metadata; versioned schemas for core |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **Incremental Reconciliation** | Medium | Near-real-time break detection; reduce nightly window |
| **Multi-Ledger QLDB (Per Shard)** | High | Scale QLDB writes horizontally; remove bottleneck |
| **Real-Time Balance Materialized Views** | Medium | Sub-ms reads without cache invalidation complexity |
| **Automated Break Resolution** | High | ML-based matching for common break patterns |
| **Cross-Region Active-Active** | Very High | True multi-master; requires conflict-free replicated data types (CRDTs) for balances |
| **Ledger as a Platform (Multi-Tenant)** | High | Shared infrastructure; tenant isolation via row-level security |
| **Regulatory Reporting Automation** | Medium | Pre-built report templates; scheduled generation |

---

## Optional Specialized Deep Dives

### Payment & Financial Integrity
- **Double-Entry Enforcement:** Application-level validation: `SUM(CASE WHEN direction='DEBIT' THEN amount ELSE 0 END) = SUM(CASE WHEN direction='CREDIT' THEN amount ELSE 0 END)` per `transaction_id`
- **Immutability:** QLDB provides cryptographic hash chain; each block references previous; verification via `SELECT * FROM _ql_committed_<table> WHERE ...`
- **Reconciliation:** Three-way match (Ledger ↔ Sub-ledger ↔ External Statement); breaks tracked to resolution
- **Idempotency:** Client key + server hash + DynamoDB conditional write = exactly-once effect
- **Regulatory:** SOX (audit trail), PCI-DSS (encryption, access control), Basel III (liquidity reporting), GDPR (right to erasure → key deletion)

### Event Sourcing / CDC
- **CDC Pipeline:** Aurora → Debezium → Kafka → S3 (Parquet) → Athena/Redshift
- **Event Schema:** Avro with Schema Registry; backward/forward compatibility enforced
- **Replay:** Consumers reset offset; idempotent processing via `transaction_id` dedupe
- **Snapshots:** Weekly `pg_dump` + QLDB export → S3; point-in-time recovery via Aurora PITR

### Multi-Tenancy (Future)
- **Tenant Isolation:** Row-level security (RLS) policies on `tenant_id`; separate encryption keys per tenant
- **Quotas:** Per-tenant TPS limits at API Gateway; per-tenant storage quotas
- **Data Residency:** Tenant → Region mapping; Aurora Global DB per region

### Cost Optimization
| Component | Monthly Estimate (10M accounts, 50K TPS peak) | Optimization |
|-----------|-----------------------------------------------|--------------|
| Aurora Global DB (2 regions, 8 writers, 16 readers) | $45,000 | Right-size instances; stop dev at night |
| QLDB (2 ledgers) | $8,000 | Batch writes; archive old blocks |
| ElastiCache Redis (6 nodes r6g.xlarge) | $6,500 | Reserve instances; tier cold keys |
| DynamoDB (On-demand) | $3,000 | Provisioned for baseline |
| Kinesis (64 shards) | $4,500 | Match shard count to throughput |
| S3 + Athena + Redshift | $12,000 | Lifecycle policies; compression |
| **Total** | **~$79,000/month** | **~$60,000 with optimizations** |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Double-Entry in Application + Dual Write (Aurora + QLDB)** — Operational DB for queries, immutable ledger for audit; both ACID
2. **Account-Hash Partitioning + Saga for Cross-Shard** — 95% transfers local; Step Functions orchestrates distributed ones
3. **Redis Cache with Write-Through Invalidation** — Sub-ms balance reads; atomic pending counters for available balance
4. **DynamoDB Idempotency Keys with Conditional Writes** — Exactly-once effect without distributed transactions
5. **CDC (Debezium) → Kinesis → S3/Redshift** — Single source of truth for analytics, reconciliation, downstream consumers

### Biggest Technical Challenges
1. **Cross-Shard Transfer Atomicity** — Solved with Saga (Reserve → Confirm/Release) orchestrated by Step Functions
2. **Hot Account Contention** — Solved with dedicated shard + async credit posting + reconciliation
3. **Immutable Audit + Operational Performance** — Solved with dual-write to QLDB (append-only) + Aurora (indexed)
4. **Multi-Currency with Point-in-Time FX** — Solved by storing rate at transaction time; daily batch load from provider
5. **Reconciliation at Scale** — Solved with incremental CDC-based matching + columnar analytics (Parquet/Athena)

### Key Trade-offs
| Traded | For | Why |
|--------|-----|-----|
| **Cross-Region Sync (RPO=0)** | **Cross-Region Async (RPO<1s)** | Write latency < 50ms vs > 100ms |
| **Single Database Simplicity** | **Dual Write (Aurora + QLDB)** | Cryptographic audit proof required by regulators |
| **Strong Consistency Everywhere** | **Eventual for Downstream** | Fraud/Analytics can tolerate seconds; ledger cannot |
| **Optimistic Locking (Simpler)** | **Pessimistic (SELECT FOR UPDATE)** | Predictable latency under contention; no retry storms |
| **Choreography (Decoupled)** | **Orchestration (Step Functions)** | Visibility, debugging, compensation ordering for financial txns |

### Potential Follow-up Questions
1. **How do you handle a network partition between Aurora writer and QLDB?**
   - QLDB write is separate transaction after PG commit; if QLDB fails, reconciliation job detects missing entries and backfills; alert on QLDB lag
2. **What if a cross-shard saga gets stuck in RESERVED state?**
   - Step Functions timeout (configurable, e.g., 5 min) triggers compensation automatically; manual override via admin API
3. **How do you ensure the FX rate used is auditable?**
   - Rate stored on each journal entry (`fx_rate`, `base_currency_amount`); daily rate snapshot in `fx_rates` table with source attribution
4. **Can you explain the reconciliation break resolution flow?**
   - Break created → Assigned to ops → Investigation (compare ledger vs external) → Adjustment entry posted (new transaction) → Break marked RESOLVED
5. **How would you scale to 500K TPS?**
   - Increase shards to 256; multi-ledger QLDB; dedicated hot-account shards; async credit with CRDT-based balance convergence; active-active multi-region
6. **What happens if Redis loses data (rare but possible)?**
   - Rebuild from Aurora (SELECT current_balance); TTL ensures stale data expires; cache-aside pattern handles miss gracefully
7. **How do you handle leap seconds / clock skew in posted_at?**
   - Use `TIMESTAMPTZ` (UTC); NTP on all nodes; `posted_at` from DB `NOW()` not client; QLDB uses its own clock
8. **How do you test the double-entry invariant?**
   - Property-based testing: generate random transfers, verify sum(debits)=sum(credits) per transaction; chaos testing: kill writer mid-commit, verify consistency