# System Design: Banking Ledger

## 1. Problem Understanding

### Problem Statement
Design a banking ledger system that records all financial transactions with double-entry bookkeeping, provides immutable audit trails, supports multi-currency accounts, enables real-time balance queries, and performs periodic reconciliation against external systems. The system must guarantee financial correctness (no lost or double-counted money), support regulatory audit requirements, and scale to millions of accounts with thousands of transactions per second.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What transaction volume? | 10,000 TPS peak, 1,000 TPS average; 50M accounts |
| Multi-currency support? | Yes, 50+ currencies with real-time FX rates |
| Regulatory requirements? | SOX, PCI-DSS, GDPR, Basel III; 7-year retention |
| Reconciliation frequency? | Daily batch + intra-day streaming for high-value accounts |
| External integrations? | Core banking, card networks (Visa/MC), SWIFT, ACH, payment gateways |
| Consistency model? | Strong consistency for ledger; eventual for reporting/analytics |
| Disaster recovery? | RPO < 1 sec, RTO < 5 min; multi-region active-active |

### Scope & Assumptions
**In Scope:**
- Double-entry ledger with immutable entries
- Account management (open, close, freeze, limits)
- Transaction processing (debit, credit, transfer, reversal)
- Real-time balance and position queries
- Multi-currency with FX conversion
- Reconciliation engine (auto-match + exception handling)
- Audit trail with tamper-evidence
- Snapshots for point-in-time recovery

**Out of Scope:**
- Core banking business logic (interest, fees, loans)
- Customer onboarding/KYC
- Front-end banking applications
- Fraud detection (separate system, consumes ledger events)
- Regulatory reporting generation (consumes ledger data)

### Actors / User Roles
| Actor | Responsibilities |
|-------|------------------|
| **Transaction Service** | Initiates entries (transfers, payments, fees) |
| **Reconciliation Engine** | Matches ledger vs external statements |
| **Audit/Compliance Team** | Queries immutable history, generates reports |
| **Risk Management** | Monitors positions, limits, large exposures |
| **External Systems** | Core banking, card networks, payment gateways |
| **Operations** | Manual adjustments, exception resolution |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | Create double-entry transactions (debit + credit entries) | P0 |
| FR-2 | Post journal entries with validation (balanced, valid accounts) | P0 |
| FR-3 | Transfer funds between accounts (internal & external) | P0 |
| FR-4 | Query real-time account balance & position | P0 |
| FR-5 | Query transaction history with filters (date, amount, type, currency) | P0 |
| FR-6 | Support multi-currency accounts with FX conversion | P0 |
| FR-7 | Generate periodic snapshots for point-in-time recovery | P0 |
| FR-8 | Reconcile ledger against external statements (daily + intra-day) | P0 |
| FR-9 | Handle exceptions: unmatched items, breaks, adjustments | P0 |
| FR-10 | Provide immutable audit trail with cryptographic verification | P0 |
| FR-11 | Support account lifecycle: open, close, freeze, limit changes | P1 |
| FR-12 | Idempotent transaction submission with deduplication | P1 |
| FR-13 | Export ledger data for regulatory reporting | P1 |
| FR-14 | Real-time streaming of ledger events to downstream consumers | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR-1 | **Availability** | 99.99% (52.6 min/year downtime) |
| NFR-2 | **Latency (p99)** | Balance query < 50ms; Transaction post < 200ms |
| NFR-3 | **Throughput** | 10,000 TPS peak; 1,000 TPS sustained |
| NFR-4 | **Consistency** | Strong consistency for ledger writes; Read-your-writes for balances |
| NFR-5 | **Durability** | Zero data loss; RPO < 1 sec (synchronous replication) |
| NFR-6 | **Retention** | 7 years hot; 10 years cold (regulatory) |
| NFR-7 | **Scalability** | Horizontal to 100K TPS; 500M accounts |
| NFR-8 | **Security** | Encryption at rest (AES-256), in transit (TLS 1.3), KMS-managed keys |
| NFR-9 | **Auditability** | Tamper-evident logs; cryptographic chaining; WORM storage |
| NFR-10 | **Disaster Recovery** | Multi-region active-active; RTO < 5 min; RPO < 1 sec |

### Out of Scope
- Interest calculation, fee engines, loan amortization
- Customer-facing UI/UX
- Fraud detection algorithms (consumes events)
- Regulatory report formatting (consumes exported data)
- FX rate publishing (consumes from market data service)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Total Accounts | 50 million | Given |
| Active Accounts (daily) | 10 million | 20% daily active |
| Peak TPS | 10,000 | Black Friday / month-end |
| Average TPS | 1,000 | Daily average |
| Daily Transactions | 86.4M | 1,000 TPS × 86,400 sec |
| Monthly Transactions | 2.6B | Daily × 30 |
| Reconciliation Items/Day | 5M | External statements + internal |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| Balance Queries | 100:1 | High read volume from apps, dashboards |
| Transaction History | 20:1 | Paginated, filtered reads |
| Transaction Posts | 1:1 | Write-heavy during peak |
| Reconciliation Reads | 10:1 | Batch scans |
| Audit Queries | 5:1 | Ad-hoc, full scans |

### Storage Estimation
| Entity | Record Size | Daily Volume | Daily Growth | 7-Year Total |
|--------|-------------|--------------|--------------|--------------|
| **Account** | 500 bytes | 50M | 25 GB | 64 TB |
| **Entry** (2 per txn) | 800 bytes | 172.8M | 138 GB | 353 TB |
| **Transaction** | 1 KB | 86.4M | 86 GB | 220 TB |
| **Ledger Period** | 2 KB | 50M (daily) | 100 MB | 256 GB |
| **Reconciliation** | 1 KB | 5M | 5 GB | 12.8 TB |
| **Audit Log** | 2 KB | 100M events | 200 GB | 512 TB |
| **Snapshots** | 50 GB/day | 1/day | 50 GB | 128 TB |
| **Total (Hot)** | | | **~600 GB/day** | **~1.3 PB** |
| **Total (Cold/Archive)** | | | | **~5 PB** (S3 Glacier) |

**Key Observations:**
- Entry table dominates storage (2 entries per transaction, double-entry)
- 7-year hot storage requires ~1.3 PB → needs tiered storage (Aurora + S3)
- Write throughput: 172.8M entries/day = 2,000 entries/sec average, 20,000/sec peak
- Read throughput: Balance queries dominate (100:1 ratio) → needs aggressive caching

### Bandwidth Estimation
| Direction | Volume | Calculation |
|-----------|--------|-------------|
| **Ingress (Writes)** | 150 MB/s peak | 20,000 entries/s × 800 bytes × 2 (replication) |
| **Egress (Reads)** | 1.5 GB/s peak | 200,000 balance queries/s × 500 bytes × 1.5 (cache miss) |
| **Replication (Cross-region)** | 300 MB/s | Synchronous + asynchronous streams |
| **Event Streaming (Kafka)** | 500 MB/s | 100M events/day × 2 KB × 3 consumers |

---

## 4. API Design

### API Endpoints

#### Transaction Posting
```
POST   /v1/ledger/entries              # Post journal entry (batch of entries)
POST   /v1/ledger/transfers            # Transfer between accounts
POST   /v1/ledger/reversals            # Reverse a posted transaction
GET    /v1/ledger/transactions/{id}    # Get transaction with entries
GET    /v1/ledger/entries              # Query entries (paginated, filtered)
```

#### Balance & Position
```
GET    /v1/ledger/accounts/{id}/balance           # Current balance (all currencies)
GET    /v1/ledger/accounts/{id}/position          # Position with pending/cleared
GET    /v1/ledger/accounts/{id}/balance/history   # Point-in-time balance
GET    /v1/ledger/balances                        # Bulk balance query
```

#### Account Management
```
POST   /v1/ledger/accounts             # Open account
GET    /v1/ledger/accounts/{id}        # Get account details
PATCH  /v1/ledger/accounts/{id}        # Update limits, status, metadata
POST   /v1/ledger/accounts/{id}/freeze # Freeze/unfreeze
POST   /v1/ledger/accounts/{id}/close  # Close account (zero balance required)
```

#### Reconciliation
```
POST   /v1/ledger/reconciliation/runs           # Trigger reconciliation
GET    /v1/ledger/reconciliation/runs/{id}      # Get run status/results
GET    /v1/ledger/reconciliation/breaks         # List unmatched items
POST   /v1/ledger/reconciliation/adjustments    # Post adjustment entry
GET    /v1/ledger/reconciliation/matches        # List auto-matched items
```

#### Audit & Snapshots
```
GET    /v1/ledger/audit/trail              # Query audit log
GET    /v1/ledger/audit/verify/{id}        # Verify entry integrity
POST   /v1/ledger/snapshots                # Create manual snapshot
GET    /v1/ledger/snapshots                # List snapshots
GET    /v1/ledger/snapshots/{id}/export    # Export snapshot data
```

#### Streaming (WebSocket / Server-Sent Events)
```
GET    /v1/ledger/stream/entries           # Real-time entry stream
GET    /v1/ledger/stream/balances          # Real-time balance updates
```

### Request / Response Examples

#### Post Journal Entry
```json
// Request
POST /v1/ledger/entries
Idempotency-Key: txn-abc-123
{
  "transaction": {
    "reference": "PAY-2024-001",
    "description": "Customer payment to merchant",
    "metadata": {"channel": "api", "source": "stripe"}
  },
  "entries": [
    {
      "account_id": "acc-customer-123",
      "direction": "DEBIT",
      "amount": {"value": "100.00", "currency": "USD"},
      "entry_type": "PAYMENT"
    },
    {
      "account_id": "acc-merchant-456",
      "direction": "CREDIT",
      "amount": {"value": "100.00", "currency": "USD"},
      "entry_type": "PAYMENT"
    }
  ]
}

// Response (201 Created)
{
  "transaction_id": "txn-xyz-789",
  "status": "POSTED",
  "posted_at": "2024-01-15T10:30:00.123Z",
  "entries": [
    {"entry_id": "ent-1", "account_id": "acc-customer-123", "balance_after": "900.00"},
    {"entry_id": "ent-2", "account_id": "acc-merchant-456", "balance_after": "5,100.00"}
  ]
}
```

#### Transfer Funds
```json
// Request
POST /v1/ledger/transfers
Idempotency-Key: xfer-abc-123
{
  "from_account": "acc-123",
  "to_account": "acc-456",
  "amount": {"value": "500.00", "currency": "USD"},
  "reference": "INTERNAL-XFER-001",
  "metadata": {"purpose": "salary"}
}

// Response (201 Created)
{
  "transaction_id": "txn-xfer-789",
  "status": "POSTED",
  "from_entry_id": "ent-debit-1",
  "to_entry_id": "ent-credit-1",
  "posted_at": "2024-01-15T10:30:00.123Z"
}
```

#### Get Balance
```json
// Request
GET /v1/ledger/accounts/acc-123/balance?currency=USD&include_pending=true

// Response (200 OK)
{
  "account_id": "acc-123",
  "balances": [
    {
      "currency": "USD",
      "available": "1,000.00",
      "current": "1,000.00",
      "pending_debits": "0.00",
      "pending_credits": "0.00",
      "held": "0.00",
      "as_of": "2024-01-15T10:30:00.123Z"
    }
  ]
}
```

#### Reconciliation Break
```json
// Response
GET /v1/ledger/reconciliation/breaks?run_id=run-123&status=UNMATCHED
{
  "breaks": [
    {
      "break_id": "brk-456",
      "ledger_entry_id": "ent-789",
      "external_reference": "EXT-STMT-001",
      "difference": {"value": "0.01", "currency": "USD"},
      "break_type": "AMOUNT_MISMATCH",
      "status": "UNRESOLVED",
      "created_at": "2024-01-15T06:00:00Z"
    }
  ],
  "pagination": {"next_cursor": "abc", "limit": 100}
}
```

### Authentication / Authorization
- **Authentication**: mTLS for service-to-service; OAuth 2.0 / OIDC for human operators
- **Authorization**: RBAC with fine-grained permissions
  - `ledger:write` - Post entries, transfers
  - `ledger:read` - Query balances, history
  - `ledger:reconcile` - Run reconciliation, view breaks
  - `ledger:audit` - Access audit trail, verify integrity
  - `ledger:admin` - Account lifecycle, snapshots
- **Audit**: All API calls logged with principal, action, resource, result

### Pagination / Filtering
- **Cursor-based pagination** for all list endpoints (`limit`, `cursor`)
- **Filters**: `account_id`, `date_range`, `currency`, `entry_type`, `amount_range`, `status`
- **Sorting**: `posted_at` (default desc), `amount`, `account_id`

### Idempotency
- **Required** for all mutating endpoints (`POST`, `PATCH`)
- **Header**: `Idempotency-Key` (client-generated UUID v4)
- **Storage**: Redis + Aurora (dual-write for durability)
- **TTL**: 24 hours (covers max retry window)
- **Behavior**: 
  - First request: processes, stores result
  - Duplicate within TTL: returns stored result (200/201)
  - Duplicate after TTL: treated as new request
  - Key collision (different payload): 409 Conflict

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| 400 | Validation error (unbalanced entry, invalid account) | No |
| 401 | Invalid/missing authentication | No |
| 403 | Insufficient permissions | No |
| 404 | Account/transaction not found | No |
| 409 | Idempotency key conflict; account frozen; insufficient funds | No |
| 422 | Business rule violation (currency mismatch, limit exceeded) | No |
| 429 | Rate limit exceeded | Yes (with backoff) |
| 500 | Internal error | Yes |
| 503 | Service unavailable (maintenance, overload) | Yes |
| 504 | Gateway timeout | Yes |

---

## 5. Data Model & Database Design

### Core Entities

```mermaid
erDiagram
    ACCOUNT ||--o{ ENTRY : has
    ACCOUNT ||--o{ BALANCE_SNAPSHOT : has
    TRANSACTION ||--o{ ENTRY : contains
    TRANSACTION ||--o{ RECONCILIATION_ITEM : referenced_by
    LEDGER_PERIOD ||--o{ TRANSACTION : contains
    RECONCILIATION_RUN ||--o{ RECONCILIATION_ITEM : produces
    RECONCILIATION_ITEM ||--o{ ADJUSTMENT : resolved_by
    AUDIT_LOG ||--o{ ENTRY : tracks
```

#### Account
| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `account_id` | UUID | PK | Unique identifier |
| `account_number` | VARCHAR(32) | UK, Not Null | Human-readable account number |
| `customer_id` | UUID | Not Null, FK | Owning customer |
| `currency` | CHAR(3) | Not Null | ISO 4217 currency code |
| `account_type` | ENUM | Not Null | CHECKING, SAVINGS, LOAN, SETTLEMENT, NOSTRO, VOSTRO |
| `status` | ENUM | Not Null | ACTIVE, FROZEN, CLOSED, PENDING_CLOSE |
| `balance_current` | DECIMAL(19,4) | Not Null, Default 0 | Posted balance |
| `balance_available` | DECIMAL(19,4) | Not Null, Default 0 | Available for withdrawal |
| `balance_pending_debit` | DECIMAL(19,4) | Not Null, Default 0 | Pending debits |
| `balance_pending_credit` | DECIMAL(19,4) | Not Null, Default 0 | Pending credits |
| `balance_held` | DECIMAL(19,4) | Not Null, Default 0 | Held/frozen amount |
| `version` | BIGINT | Not Null | Optimistic locking |
| `created_at` | TIMESTAMPTZ | Not Null | |
| `updated_at` | TIMESTAMPTZ | Not Null | |
| `closed_at` | TIMESTAMPTZ | Nullable | |

#### Entry (Immutable, Append-Only)
| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `entry_id` | UUID | PK | Unique identifier |
| `transaction_id` | UUID | Not Null, FK | Parent transaction |
| `account_id` | UUID | Not Null, FK | Affected account |
| `entry_number` | BIGINT | Not Null | Sequence within transaction (1, 2, ...) |
| `direction` | ENUM | Not Null | DEBIT, CREDIT |
| `amount_value` | DECIMAL(19,4) | Not Null | Absolute amount |
| `amount_currency` | CHAR(3) | Not Null | ISO 4217 |
| `fx_rate` | DECIMAL(19,6) | Nullable | Rate to account currency (if different) |
| `account_currency_amount` | DECIMAL(19,4) | Not Null | Amount in account currency |
| `entry_type` | ENUM | Not Null | PAYMENT, TRANSFER, FEE, INTEREST, ADJUSTMENT, REVERSAL, OPENING, CLOSING |
| `status` | ENUM | Not Null | POSTED, PENDING, REVERSED |
| `balance_before` | DECIMAL(19,4) | Not Null | Account balance before this entry |
| `balance_after` | DECIMAL(19,4) | Not Null | Account balance after this entry |
| `description` | VARCHAR(500) | Nullable | |
| `metadata` | JSONB | Nullable | Extensible key-value |
| `posted_at` | TIMESTAMPTZ | Not Null | Commit timestamp |
| `created_at` | TIMESTAMPTZ | Not Null | |

#### Transaction (Immutable, Append-Only)
| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `transaction_id` | UUID | PK | Unique identifier |
| `reference` | VARCHAR(100) | UK, Not Null | Business reference (idempotency key) |
| `description` | VARCHAR(500) | Not Null | |
| `transaction_type` | ENUM | Not Null | TRANSFER, PAYMENT, FEE, INTEREST, ADJUSTMENT, REVERSAL |
| `status` | ENUM | Not Null | POSTED, PENDING, REVERSED, FAILED |
| `entry_count` | SMALLINT | Not Null | Number of entries (>=2 for double-entry) |
| `total_debit` | DECIMAL(19,4) | Not Null | Sum of debits in base currency |
| `total_credit` | DECIMAL(19,4) | Not Null | Sum of credits in base currency |
| `metadata` | JSONB | Nullable | |
| `posted_at` | TIMESTAMPTZ | Not Null | |
| `created_at` | TIMESTAMPTZ | Not Null | |
| `reversed_at` | TIMESTAMPTZ | Nullable | |
| `reversal_transaction_id` | UUID | Nullable, FK | Self-referential |

#### Ledger Period (Daily Partition Boundary)
| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `period_id` | UUID | PK | |
| `period_date` | DATE | UK, Not Null | Business date |
| `period_start` | TIMESTAMPTZ | Not Null | Inclusive |
| `period_end` | TIMESTAMPTZ | Not Null | Exclusive |
| `status` | ENUM | Not Null | OPEN, CLOSED, ARCHIVED |
| `entry_count` | BIGINT | Not Null | |
| `total_debits` | DECIMAL(19,4) | Not Null | |
| `total_credits` | DECIMAL(19,4) | Not Null | |
| `checksum` | CHAR(64) | Not Null | SHA-256 of all entries in period |
| `closed_at` | TIMESTAMPTZ | Nullable | |
| `archived_at` | TIMESTAMPTZ | Nullable | |

#### Reconciliation
| Entity | Key Fields |
|--------|------------|
| **ReconciliationRun** | `run_id`, `period_date`, `external_source`, `status`, `started_at`, `completed_at`, `matched_count`, `unmatched_count` |
| **ReconciliationItem** | `item_id`, `run_id`, `ledger_entry_id`, `external_reference`, `external_amount`, `ledger_amount`, `difference`, `break_type`, `status`, `resolved_at` |
| **Adjustment** | `adjustment_id`, `break_id`, `transaction_id`, `approved_by`, `approved_at` |

#### Audit Log (Tamper-Evident)
| Field | Type | Description |
|-------|------|-------------|
| `audit_id` | UUID | PK |
| `entity_type` | ENUM | ACCOUNT, ENTRY, TRANSACTION, RECONCILIATION |
| `entity_id` | UUID | |
| `action` | ENUM | CREATE, UPDATE, DELETE, VERIFY |
| `principal` | VARCHAR(256) | Service account or user |
| `before_hash` | CHAR(64) | Hash of previous state |
| `after_hash` | CHAR(64) | Hash of new state |
| `chain_hash` | CHAR(64) | Hash(prev_chain_hash + current_record) |
| `timestamp` | TIMESTAMPTZ | |
| `metadata` | JSONB | |

#### Balance Snapshot (Point-in-Time Recovery)
| Field | Type | Description |
|-------|------|-------------|
| `snapshot_id` | UUID | PK |
| `account_id` | UUID | FK |
| `period_date` | DATE | Business date |
| `balance_current` | DECIMAL(19,4) | |
| `balance_available` | DECIMAL(19,4) | |
| `entry_count` | BIGINT | Entries up to snapshot |
| `last_entry_id` | UUID | |
| `checksum` | CHAR(64) | SHA-256 of snapshot data |
| `created_at` | TIMESTAMPTZ | |

### Database Selection & Justification

| Data Need | Technology | Rationale |
|-----------|------------|-----------|
| **Core Ledger (ACID, strong consistency)** | **Aurora PostgreSQL** (Multi-AZ, Global Database) | ACID transactions for double-entry; serializable isolation; foreign keys; mature SQL tooling; point-in-time recovery; 6-way replication |
| **High-Throughput Balance Reads** | **ElastiCache Redis Cluster** | Sub-millisecond latency; 100:1 read ratio; TTL-based invalidation; sorted sets for history |
| **Event Streaming (Audit, Reconciliation, Downstream)** | **Amazon MSK (Kafka)** | Ordered, replayable event log; exactly-once semantics; 7-year retention; multiple consumer groups |
| **Immutable Audit / WORM Storage** | **Amazon QLDB** | Cryptographic chaining; built-in verification; serverless; tamper-evident by design |
| **Long-Term Archive / Regulatory Export** | **S3 (Standard-IA → Glacier → Deep Archive)** | Cost-effective tiering; 10-year+ retention; S3 Object Lock for WORM; batch export via S3 Select |
| **Secrets / Keys / Encryption** | **AWS KMS + Secrets Manager** | FIPS 140-2 Level 3; automatic rotation; envelope encryption; audit trail |
| **Idempotency Keys** | **DynamoDB** (TTL) | Single-digit ms latency; automatic expiry; high throughput; strongly consistent reads |

### Schema Design (Aurora PostgreSQL)

```sql
-- Accounts: partitioned by customer_id hash for colocation
CREATE TABLE accounts (
    account_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    account_number    VARCHAR(32) NOT NULL UNIQUE,
    customer_id       UUID NOT NULL,
    currency          CHAR(3) NOT NULL,
    account_type      VARCHAR(20) NOT NULL CHECK (account_type IN (...)),
    status            VARCHAR(20) NOT NULL DEFAULT 'ACTIVE' CHECK (status IN (...)),
    balance_current   NUMERIC(19,4) NOT NULL DEFAULT 0,
    balance_available NUMERIC(19,4) NOT NULL DEFAULT 0,
    balance_pending_debit  NUMERIC(19,4) NOT NULL DEFAULT 0,
    balance_pending_credit NUMERIC(19,4) NOT NULL DEFAULT 0,
    balance_held      NUMERIC(19,4) NOT NULL DEFAULT 0,
    version           BIGINT NOT NULL DEFAULT 0,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    closed_at         TIMESTAMPTZ
) PARTITION BY HASH (customer_id);

-- Entries: partitioned by posted_at (daily) for time-series access
CREATE TABLE entries (
    entry_id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    transaction_id        UUID NOT NULL,
    account_id            UUID NOT NULL,
    entry_number          SMALLINT NOT NULL,
    direction             VARCHAR(6) NOT NULL CHECK (direction IN ('DEBIT','CREDIT')),
    amount_value          NUMERIC(19,4) NOT NULL,
    amount_currency       CHAR(3) NOT NULL,
    fx_rate               NUMERIC(19,6),
    account_currency_amount NUMERIC(19,4) NOT NULL,
    entry_type            VARCHAR(20) NOT NULL CHECK (entry_type IN (...)),
    status                VARCHAR(10) NOT NULL DEFAULT 'POSTED' CHECK (status IN ('POSTED','PENDING','REVERSED')),
    balance_before        NUMERIC(19,4) NOT NULL,
    balance_after         NUMERIC(19,4) NOT NULL,
    description           VARCHAR(500),
    metadata              JSONB,
    posted_at             TIMESTAMPTZ NOT NULL,
    created_at            TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (posted_at);

-- Daily partitions created automatically via pg_partman
-- CREATE TABLE entries_2024_01_15 PARTITION OF entries FOR VALUES FROM ('2024-01-15') TO ('2024-01-16');

-- Transactions: partitioned by posted_at (monthly)
CREATE TABLE transactions (
    transaction_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reference             VARCHAR(100) NOT NULL UNIQUE,
    description           VARCHAR(500) NOT NULL,
    transaction_type      VARCHAR(20) NOT NULL CHECK (transaction_type IN (...)),
    status                VARCHAR(10) NOT NULL DEFAULT 'POSTED' CHECK (status IN ('POSTED','PENDING','REVERSED','FAILED')),
    entry_count           SMALLINT NOT NULL CHECK (entry_count >= 2),
    total_debit           NUMERIC(19,4) NOT NULL,
    total_credit          NUMERIC(19,4) NOT NULL,
    metadata              JSONB,
    posted_at             TIMESTAMPTZ NOT NULL,
    created_at            TIMESTAMPTZ NOT NULL DEFAULT now(),
    reversed_at           TIMESTAMPTZ,
    reversal_transaction_id UUID REFERENCES transactions(transaction_id)
) PARTITION BY RANGE (posted_at);

-- Indexes for query patterns
CREATE INDEX idx_entries_account_posted ON entries (account_id, posted_at DESC);
CREATE INDEX idx_entries_transaction ON entries (transaction_id);
CREATE INDEX idx_entries_currency_posted ON entries (amount_currency, posted_at DESC);
CREATE INDEX idx_transactions_reference ON transactions (reference);
CREATE INDEX idx_transactions_posted ON transactions (posted_at DESC);

-- Idempotency keys in DynamoDB (not PostgreSQL)
-- Table: idempotency_keys (key: PK, request_hash, status, response, expires_at TTL)
```

### Indexing Strategy
| Table | Index | Query Pattern |
|-------|-------|---------------|
| `accounts` | PK (`account_id`), UK (`account_number`), (`customer_id`, `status`) | Lookup by ID/number; list customer accounts |
| `entries` | PK (`entry_id`), (`account_id`, `posted_at` DESC), (`transaction_id`), (`amount_currency`, `posted_at`) | Account history; transaction entries; currency reports |
| `transactions` | PK (`transaction_id`), UK (`reference`), (`posted_at` DESC) | Idempotency check; recent transactions |
| `reconciliation_items` | (`run_id`, `status`), (`ledger_entry_id`), (`external_reference`) | Run results; trace ledger→external; trace external→ledger |

### Partitioning / Sharding
| Strategy | Implementation |
|----------|----------------|
| **Accounts** | Hash partition by `customer_id` (64 partitions) → colocation of customer's accounts |
| **Entries** | Range partition by `posted_at` (daily) → partition pruning for date queries; pg_partman automation |
| **Transactions** | Range partition by `posted_at` (monthly) → aligns with reporting periods |
| **Aurora Global Database** | Primary in us-east-1; secondaries in us-west-2, eu-west-1 → read scaling + DR |
| **Redis Cluster** | Hash slots on `account_id` → 1000 slots across 6 shards (3 primary + 3 replica) |
| **Kafka Topics** | `ledger.entries` (partitioned by `account_id`); `ledger.transactions` (partitioned by `transaction_id`); `ledger.reconciliation` (partitioned by `run_id`) |

### Data Lifecycle
| Data | Hot (Aurora/Redis) | Warm (S3 Standard-IA) | Cold (S3 Glacier) | Retention |
|------|-------------------|----------------------|-------------------|-----------|
| Accounts | Active only | Closed accounts | - | 7 years after close |
| Entries | Last 2 years | 2-7 years | 7-10 years | 10 years |
| Transactions | Last 2 years | 2-7 years | 7-10 years | 10 years |
| Reconciliation | Last 1 year | 1-7 years | - | 7 years |
| Audit Log | Last 1 year (QLDB) | - | 1-10 years (S3 export) | 10 years |
| Snapshots | Last 90 days | 90 days - 7 years | - | 7 years |
| Idempotency Keys | 24 hours (DynamoDB TTL) | - | - | 24 hours |

---

## 6. High-Level Architecture

### Generic Architecture Diagram

```mermaid
graph TB
    subgraph Clients["Clients & External Systems"]
        TXN_SVC[Transaction Service]
        CORE_BANK[Core Banking]
        CARD_NET[Card Networks]
        PAY_GW[Payment Gateways]
        SWIFT[SWIFT/ACH]
        AUDIT_UI[Audit Portal]
        RECON_UI[Reconciliation UI]
    end

    subgraph Edge["Edge Layer"]
        API_GW[API Gateway<br/>Auth, Rate Limit, TLS]
        LB[Load Balancer]
    end

    subgraph Sync["Synchronous Write Path"]
        LEDGER_SVC[Ledger Service<br/>Validation, Double-Entry]
        IDEMP[Idempotency Service<br/>DynamoDB]
        AURORA[(Aurora PostgreSQL<br/>Primary Writer)]
        AURORA_RO[(Aurora Read Replicas)]
    end

    subgraph Async["Asynchronous Event Processing"]
        OUTBOX[(Outbox Table<br/>Aurora)]
        CDC[CDC / Debezium]
        KAFKA[Kafka / MSK<br/>Event Backbone]
    end

    subgraph Consumers["Event Consumers"]
        RECON_SVC[Reconciliation Service]
        BALANCE_PROJ[Balance Projection<br/>Redis Cache]
        AUDIT_SVC[Audit Service<br/>QLDB]
        SNAPSHOT_SVC[Snapshot Service]
        DOWNSTREAM[Downstream Systems<br/>Risk, Reporting, Fraud]
    end

    subgraph Storage["Storage Layer"]
        REDIS[(ElastiCache Redis<br/>Balance Cache)]
        QLDB[(Amazon QLDB<br/>Audit Ledger)]
        S3[(S3 + Glacier<br/>Archive & Export)]
        KMS[KMS<br/>Encryption Keys]
    end

    subgraph Ops["Observability & Operations"]
        CW[CloudWatch Metrics]
        XRAY[X-Ray Tracing]
        ALERTS[Alerting / PagerDuty]
    end

    Clients --> Edge
    Edge --> Sync
    Sync --> AURORA
    AURORA --> OUTBOX
    OUTBOX --> CDC
    CDC --> KAFKA
    KAFKA --> Consumers
    Consumers --> Storage
    Sync --> REDIS
    AURORA_RO --> REDIS
    Storage --> Ops
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | TLS termination, auth (mTLS/OAuth), rate limiting, request routing, schema validation | AWS API Gateway + Lambda Authorizers |
| **Load Balancer** | Distribute traffic across Ledger Service instances; health checks | AWS ALB (Layer 7) |
| **Ledger Service** | **Core write path**: validate double-entry, check account status/limits, compute balances, write to Aurora in single ACID transaction, publish to outbox | Java/Kotlin on EKS (Fargate); Spring Boot / gRPC |
| **Idempotency Service** | Check/store idempotency keys; return cached response for duplicates | DynamoDB (strongly consistent read + conditional write) |
| **Aurora PostgreSQL** | System of record for ledger; ACID transactions; partitioning; Global Database for multi-region | Aurora PostgreSQL 15+; db.r6g.4xlarge+; 3 AZs |
| **Outbox Table** | Reliable event publishing without dual-write problem | Aurora table + Debezium CDC |
| **Kafka (MSK)** | Event backbone: ordered, replayable, multi-consumer; 7-day retention | MSK 3-AZ; 100 partitions per topic |
| **Balance Projection** | Consume entry events → update Redis cache (current/available/pending) | Kafka Streams / Flink on EMR Serverless |
| **Reconciliation Service** | Scheduled + triggered runs; fetch external statements; match vs ledger; produce breaks/adjustments | Python on EKS; scheduled via EventBridge |
| **Audit Service** | Write every ledger mutation to QLDB; provide verification API | QLDB driver; cryptographic chaining |
| **Snapshot Service** | Daily snapshots of all account balances; export to S3; point-in-time recovery | Batch job on EKS; S3 multipart upload |
| **ElastiCache Redis** | Sub-ms balance reads; sorted sets for recent history; TTL invalidation on entry events | Cluster mode; 6 shards; Multi-AZ |
| **Amazon QLDB** | Immutable audit ledger; cryptographic verification; no admin overhead | Serverless; 3 AZs |
| **S3 + Glacier** | Long-term archive; regulatory exports; snapshot storage; Object Lock for WORM | Lifecycle policies; S3 Select for exports |
| **KMS** | Envelope encryption for all data at rest; key rotation; audit trail | Multi-region keys; automatic rotation |

### Communication Patterns

| Interaction | Pattern | Protocol | Guarantees |
|-------------|---------|----------|------------|
| Client → Ledger | Synchronous Request/Response | HTTPS (REST) / gRPC | Strong consistency; read-your-writes |
| Ledger → Aurora | Synchronous | PostgreSQL Wire Protocol | ACID; serializable isolation |
| Ledger → Idempotency | Synchronous | DynamoDB API | Strongly consistent read; conditional write |
| Aurora → Outbox → Kafka | Asynchronous (CDC) | Debezium → Kafka Connect | At-least-once; ordering per partition |
| Kafka → Consumers | Asynchronous Pub/Sub | Kafka Consumer Groups | At-least-once; exactly-once with transactions |
| Reconciliation → External | Asynchronous (Poll/SFTP/API) | SFTP / REST / Kafka | Eventual; idempotent processing |
| Snapshot → S3 | Asynchronous Batch | S3 Multipart Upload | Durable; checksum verified |

### Request / Data Flow: Post Transaction

```mermaid
sequenceDiagram
    participant Client
    participant APIGW as API Gateway
    participant Idemp as Idempotency (DynamoDB)
    participant Ledger as Ledger Service
    participant Aurora as Aurora PG
    participant Outbox as Outbox Table
    participant CDC as Debezium CDC
    participant Kafka as MSK
    participant Redis as ElastiCache
    participant QLDB as QLDB
    participant S3 as S3 Archive

    Client->>APIGW: POST /entries (Idempotency-Key)
    APIGW->>Idemp: Check key (strongly consistent read)
    alt Key exists
        Idemp-->>APIGW: Return cached response
        APIGW-->>Client: 200/201 Cached
    else Key not found
        Idemp->>Idemp: Insert key=IN_PROGRESS (conditional)
        APIGW->>Ledger: Forward request
        Ledger->>Ledger: Validate (balanced, accounts exist, limits, status)
        Ledger->>Aurora: BEGIN TRANSACTION (SERIALIZABLE)
        Ledger->>Aurora: SELECT accounts FOR UPDATE (lock rows)
        Ledger->>Aurora: INSERT entries (2+ rows)
        Ledger->>Aurora: UPDATE accounts (balance_current, version++)
        Ledger->>Aurora: INSERT transaction row
        Ledger->>Aurora: INSERT outbox rows (entry events)
        Ledger->>Aurora: COMMIT
        Ledger->>Idemp: Update key=COMPLETED + response
        Idemp-->>Ledger: OK
        Ledger-->>APIGW: Response (transaction_id, entry_ids, balances)
        APIGW-->>Client: 201 Created
        
        par Async Processing
            CDC->>Kafka: Publish entry events (ordered by account_id)
            Kafka->>Redis: Update balance cache (current/available/pending)
            Kafka->>QLDB: Write audit record (cryptographic chain)
            Kafka->>Recon: Queue for reconciliation
            Kafka->>S3: Batch export (daily)
        end
    end
```

### Technology Choices Justification

| Decision | Chosen | Alternatives Considered | Why Not Alternatives |
|----------|--------|------------------------|---------------------|
| **Core DB** | Aurora PostgreSQL | CockroachDB, Spanner, DynamoDB | Need ACID + SQL + FK + serializable isolation; CockroachDB latency; Spanner cost; DynamoDB no transactions across items |
| **Cache** | ElastiCache Redis | Memcached, DynamoDB DAX | Redis: data structures (sorted sets), persistence, pub/sub, Lua scripting for atomic ops |
| **Event Backbone** | MSK (Kafka) | Kinesis, EventBridge, SNS/SQS | Kafka: ordering per partition, replay, exactly-once, 7-day retention, ecosystem |
| **Audit Ledger** | QLDB | Custom (PostgreSQL + hash chain), ImmutableDB | QLDB: built-in crypto verification, serverless, no schema migration for audit |
| **Archive** | S3 + Glacier | HDFS, Cassandra, Azure Blob | S3: cheapest tiered storage, Object Lock (WORM), S3 Select, Glacier Deep Archive |
| **Idempotency** | DynamoDB | Redis, PostgreSQL | DynamoDB: strongly consistent reads, conditional writes, TTL, serverless, 10M+ req/s |
| **Compute** | EKS Fargate | EC2 ASG, Lambda | Fargate: no node management, per-pod security, fast scale, gRPC support |
| **CDC** | Debezium | Aurora Native CDC, Custom Triggers | Debezium: mature, exactly-once, schema evolution, multiple sinks |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Post Double-Entry Transaction

```mermaid
flowchart TD
    A[Receive Request] --> B{Idempotency Check}
    B -->|Duplicate| C[Return Cached Response]
    B -->|New| D[Validate Request]
    D --> E{Balanced?<br/>Debits = Credits}
    E -->|No| F[Reject 400]
    E -->|Yes| G[Validate Accounts]
    G --> H{Accounts Active?<br/>Limits OK?}
    H -->|No| I[Reject 409/422]
    H -->|Yes| J[Acquire Locks<br/>SELECT FOR UPDATE]
    J --> K[Compute New Balances]
    K --> L[Write Entries + Transaction<br/>+ Update Accounts<br/>+ Outbox Events]
    L --> M{Commit Success?}
    M -->|No| N[Rollback / Retry]
    M -->|Yes| O[Update Idempotency Key]
    O --> P[Return Success]
    P --> Q[CDC Publishes Events]
```

**Key Guarantees:**
1. **Atomicity**: All writes (entries, account balances, transaction, outbox) in single DB transaction
2. **Consistency**: Serializable isolation prevents lost updates; `version` column for optimistic locking on reads
3. **Double-Entry Enforcement**: Application validates `SUM(debits) = SUM(credits)` in base currency before write
4. **Idempotency**: Key checked before work; stored with result after commit
5. **Auditability**: Outbox captures every mutation for QLDB and downstream

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent posts to same account** | `SELECT ... FOR UPDATE` on account row (pessimistic locking); serializable isolation |
| **Concurrent posts to different accounts** | No contention; row-level locks only on affected accounts |
| **High-contention hot account** | Partition hot accounts across shards; consider dedicated writer queue |
| **Optimistic reads (balance queries)** | `version` column; retry on mismatch (rare for reads) |
| **Idempotency key race** | DynamoDB `ConditionExpression: attribute_not_exists(key)` — only one wins |

**Lock Ordering (Deadlock Prevention):**
- Always lock accounts in consistent order: `ORDER BY account_id`
- For transfers: lock `from_account` then `to_account` (by ID order)
- Timeout: 5 seconds (configurable); retry with exponential backoff

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **Post Entry/Transaction** | **Strong (Linearizable)** | Financial correctness; ACID in Aurora |
| **Balance Query (Redis)** | **Read-Your-Writes** | Cache invalidated synchronously via Kafka consumer before ack |
| **Balance Query (Aurora Read Replica)** | **Eventual (< 100ms)** | Async replication lag; acceptable for reporting |
| **Transaction History** | **Eventual** | Read from read replica; pagination consistent via `posted_at` cursor |
| **Reconciliation** | **Eventual (Daily)** | Batch process; breaks resolved async |
| **Audit Verification** | **Strong (QLDB)** | Cryptographic proof; immutable |

**Read-Your-Writes Implementation:**
```java
// After successful commit, Ledger Service publishes to Kafka
// Balance Projection consumer updates Redis
// Ledger Service waits for consumer ack (or polls Redis) before returning
// Max wait: 50ms (p99); fallback: read from Aurora primary
```

### Caching Strategy

| Cache Layer | Data | TTL | Invalidation | Consistency |
|-------------|------|-----|--------------|-------------|
| **Redis (Balance)** | `account_id` → `{current, available, pending_debit, pending_credit, held, version, updated_at}` | 5 min (passive) | **Active**: Kafka consumer on `ledger.entries` updates cache immediately | Read-your-writes via sync invalidation |
| **Redis (Recent History)** | `account_id` → Sorted Set (score=posted_at, value=entry_summary) | 1 hour | Active: new entries added to sorted set | Eventual (ms) |
| **API Gateway Response Cache** | GET /balance, /transactions | 30 sec | Passive TTL | Eventual (stale-ok for reads) |
| **Local (Client SDK)** | Balance for user's own accounts | 10 sec | Server pushes via WebSocket | Read-your-writes |

**Cache Invalidation Flow:**
```
Entry Posted → Kafka (ledger.entries) → Balance Projection Consumer
    → Redis: HSET account:balance {new_balances, version++}
    → Redis: ZADD account:history {entry_summary}
    → Acknowledge Kafka offset
```
If consumer lags > 100ms: Alert; fallback reads from Aurora primary.

### Asynchronous Processing

| Pipeline | Source | Consumer | Ordering | Retry / DLQ |
|----------|--------|----------|----------|-------------|
| **Balance Projection** | `ledger.entries` (partitioned by `account_id`) | Kafka Streams → Redis | Per-account | Exponential backoff (max 5); DLQ after 5 failures |
| **Audit to QLDB** | `ledger.entries`, `ledger.transactions`, `ledger.accounts` | QLDB Writer (Flink) | Global (single partition) | Exactly-once; checkpointing |
| **Reconciliation Feed** | `ledger.entries` (filtered) | Reconciliation Service | Per-run | Idempotent; reprocess from offset |
| **Snapshot Export** | `ledger.entries` (daily batch) | Spark on EMR → S3 | N/A | Restartable from checkpoint |
| **Downstream (Risk/Fraud)** | `ledger.transactions` | Various | Per-account | At-least-once; consumer dedupes |

**Dead Letter Queue Strategy:**
- Separate DLQ topic per consumer group
- Max 3 retries with exponential backoff (1s, 5s, 30s)
- DLQ messages: alert + manual replay tool
- Poison pill detection: same message fails 3x → quarantine

### Failure Scenarios & Recovery

| Failure | Detection | Recovery | RTO | RPO |
|---------|-----------|----------|-----|-----|
| **Aurora Primary AZ Failure** | Health checks, CloudWatch | Aurora Global DB failover (automatic, < 30s) | < 30s | < 1s (sync replication) |
| **Aurora Region Failure** | Global DB status | Promote secondary region; DNS failover (Route 53) | < 5 min | < 1s |
| **Redis Node Failure** | ElastiCache auto-failover | Replica promoted; client rebalances | < 10s | 0 (cache rebuilt from Aurora) |
| **Kafka Broker Failure** | MSK monitoring | ISR reassignment; producer retries | < 1 min | 0 (acks=all) |
| **Ledger Service Pod Crash** | K8s liveness probe | Pod rescheduled; in-flight requests retried by client | < 30s | 0 (idempotency) |
| **CDC Lag / Outage** | Kafka lag metrics | Debezium restart from last offset; backfill if needed | < 10 min | 0 (Aurora WAL retained 7 days) |
| **QLDB Unavailable** | QLDB health | Buffer in Kafka; replay when restored | < 1 hour | 0 (Kafka retains 7 days) |
| **Network Partition** | Multi-region health | Serve from primary region; queue writes in secondary | < 5 min | < 1s (sync) |

### Bottleneck Analysis

| Bottleneck | Symptom | Mitigation |
|------------|---------|------------|
| **Hot Account Contention** | Lock wait times > 100ms; throughput drops | Shard hot accounts; dedicated writer queue; increase `max_connections` |
| **Aurora Write Throughput** | CPU > 80%; commit latency > 50ms | Upgrade instance; read replicas for reads; batch inserts |
| **Redis Memory Pressure** | Evictions; latency spikes | Increase shards; TTL tuning; compress values (protobuf) |
| **Kafka Consumer Lag** | Lag > 100k messages | Scale consumer partitions; optimize processing; increase parallelism |
| **Reconciliation Runtime** | Daily run > 4 hours | Parallelize by account shard; incremental matching; better indexes |
| **Snapshot Export Time** | Export > 6 hours | Parallel Spark jobs; columnar format (Parquet); predicate pushdown |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **API Gateway** | Managed (auto) | Request rate |
| **Ledger Service** | EKS Fargate HPA | CPU > 70%, RPS > 1000/pod, custom metric (queue depth) |
| **Aurora Writer** | Vertical (instance class) | Write latency, CPU, connections |
| **Aurora Read Replicas** | Add replicas (max 15) | Read replica lag, CPU, connections |
| **Aurora Global DB** | Add secondary regions | DR, read scaling, latency |
| **Redis Cluster** | Add shards (rebalance slots) | Memory > 70%, CPU > 70% |
| **Kafka (MSK)** | Add partitions + brokers | Consumer lag, broker CPU/disk |
| **Consumers (K8s)** | HPA / KEDA | Kafka lag, custom metrics |

**Scaling Limits:**
- Aurora: 128 TB storage; 15 read replicas; 64k max connections
- Redis: 500 nodes (1000 shards); 3.55 TB memory
- Kafka: 100 partitions/topic (start); scale to 1000+
- EKS Fargate: 1000 pods/service (quotas adjustable)

### Load Balancing
- **ALB**: Round-robin with least outstanding requests; sticky sessions not needed (stateless)
- **gRPC**: Client-side load balancing with service discovery (AWS Cloud Map)
- **Aurora**: Reader endpoint for read replicas; Writer endpoint for primary
- **Redis**: Client-side slot mapping (Redis Cluster client)

### Fault Tolerance
| Component | Redundancy | Failover |
|-----------|------------|----------|
| **Ledger Service** | 3+ pods across 3 AZs | K8s reschedules; ALB health checks |
| **Aurora Primary** | Multi-AZ (synchronous standby) | Automatic (< 30s) |
| **Aurora Global** | 2+ secondary regions | Manual promotion (RTO < 5 min) |
| **Redis** | Multi-AZ (primary + replica per shard) | Automatic (< 10s) |
| **Kafka (MSK)** | 3-AZ brokers; ISR replication | Automatic leader election |
| **QLDB** | 3-AZ managed | Automatic |
| **S3** | 3+ AZs (by design) | N/A (durability 99.999999999%) |

### Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **Availability** | 99.99% | Multi-AZ everything; no single points of failure |
| **RPO (Primary Region)** | < 1 second | Aurora sync replication; Kafka acks=all |
| **RPO (Cross-Region)** | < 1 second | Aurora Global DB (async, typically < 100ms) |
| **RTO (AZ Failure)** | < 30 seconds | Aurora auto-failover; Redis auto-failover |
| **RTO (Region Failure)** | < 5 minutes | Route 53 failover; Aurora Global promote; manual runbook |
| **Backup** | Daily snapshots + continuous | Aurora: point-in-time recovery (7 days); S3: versioning + Object Lock |
| **Chaos Engineering** | Monthly | AZ failure, region failure, dependency latency/failure injection |

### Performance Optimization

| Optimization | Impact |
|--------------|--------|
| **Connection Pooling** (HikariCP, 50/core) | Reduce connection overhead; 10x throughput |
| **Prepared Statements** | Plan reuse; prevent SQL injection |
| **Batch Inserts** (outbox, entries) | 5-10x write throughput |
| **Async Commit** (Aurora `synchronous_commit = off` for non-critical) | 2x write latency reduction (not for ledger core) |
| **Redis Pipeline/Multi** | Batch cache updates; reduce RTT |
| **Kafka Producer Batching** (`linger.ms=5`, `batch.size=64KB`) | Higher throughput; lower latency variance |
| **Partition Pruning** (daily entry partitions) | Query only relevant partitions; 100x faster scans |
| **Covering Indexes** | Index-only scans for balance/history queries |
| **Read Replicas for Reporting** | Offload analytical queries from primary |
| **Compression** (Snappy for Kafka, ZSTD for S3) | 3-5x network/storage reduction |

---

## 9. Security & Data Protection

### Authentication
- **Service-to-Service**: mTLS (SPIFFE/SPIRE) + JWT (short-lived, 5 min)
- **Human Operators**: OIDC (Okta/Azure AD) → API Gateway → JWT
- **External Systems**: mTLS + API Keys (rotated quarterly)

### Authorization (RBAC)
| Role | Permissions |
|------|-------------|
| `ledger_writer` | `POST /entries`, `POST /transfers`, `POST /reversals` |
| `ledger_reader` | `GET /balance`, `GET /transactions`, `GET /entries` |
| `recon_operator` | `POST /reconciliation/runs`, `GET /reconciliation/*`, `POST /adjustments` |
| `audit_officer` | `GET /audit/*`, `GET /snapshots/*` |
| `ledger_admin` | All + `POST /accounts`, `PATCH /accounts`, `POST /snapshots` |

**Policy Enforcement**: OPA (Open Policy Agent) sidecar on each service; decisions cached 10s.

### Data Encryption
| State | Mechanism | Key Management |
|-------|-----------|----------------|
| **In Transit** | TLS 1.3 (all connections) | ACM for public; SPIRE for internal |
| **At Rest (Aurora)** | AES-256 (Aurora encryption) | AWS KMS (multi-region key) |
| **At Rest (Redis)** | AES-256 (ElastiCache encryption) | AWS KMS |
| **At Rest (Kafka)** | AES-256 (MSK encryption) | AWS KMS |
| **At Rest (QLDB)** | AES-256 (managed) | AWS KMS |
| **At Rest (S3)** | SSE-KMS (AES-256) | AWS KMS (multi-region) |
| **Application-Level** | Envelope encryption for PII fields | AWS KMS + client-side encryption |

**Key Rotation**: Automatic annual rotation (KMS); manual emergency rotation capability.

### PII / Sensitive Data
| Data | Classification | Handling |
|------|----------------|----------|
| Account Number | PII (Financial) | Encrypted at rest; masked in logs (`****1234`); tokenized for non-financial use |
| Customer ID | PII | Pseudonymized in analytics; access logged |
| Transaction Reference | Business | Not PII; but logged for audit |
| Metadata (JSONB) | Variable | Schema validation; PII fields encrypted before insert |

**Data Minimization**: Only store what's required for ledger function; no customer names, addresses, SSN.

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **Rate Limiting** | API Gateway: 10,000 req/min/account; 100,000 req/min/IP |
| **Idempotency Key Reuse** | DynamoDB conditional write; 409 on collision |
| **Large Transaction DoS** | Max entry count per transaction: 100; max amount limits per account type |
| **Replay Attacks** | mTLS + short-lived JWT; nonce in requests |
| **SQL Injection** | Prepared statements only; ORM (jOOQ/Hibernate) |
| **Audit Log Tampering** | QLDB cryptographic chaining; S3 Object Lock |

### Audit Logging
- **All Mutations**: Written to QLDB (immutable) + CloudTrail (API calls)
- **Admin Actions**: Separate audit trail with approver, justification, before/after
- **Access Logs**: All read queries logged (sampled 10% for volume)
- **Retention**: 10 years (QLDB + S3 Glacier Deep Archive)
- **Integrity Verification**: Daily QLDB verification job; alert on hash mismatch

---

## 10. Observability & Operations

### Metrics (CloudWatch + Prometheus/Grafana)

| Category | Key Metrics | Alert Threshold |
|----------|-------------|-----------------|
| **Availability** | `api_gateway_5xx_rate`, `ledger_service_health` | 5xx > 0.1% for 5m |
| **Latency** | `p50/p95/p99` for: post_entry, get_balance, get_history | p99 > 200ms (post), > 50ms (balance) |
| **Throughput** | `entries_posted_per_sec`, `balance_queries_per_sec` | Drop > 50% from baseline |
| **Aurora** | `CPUUtilization`, `DatabaseConnections`, `CommitLatency`, `ReplicaLag` | CPU > 80%, Lag > 1s |
| **Redis** | `CPUUtilization`, `DatabaseMemoryUsagePercentage`, `Evictions`, `CacheHitRatio` | Memory > 80%, HitRatio < 95% |
| **Kafka** | `ConsumerLag`, `UnderReplicatedPartitions`, `OfflinePartitionsCount` | Lag > 100k, UnderReplicated > 0 |
| **Business** | `daily_transaction_volume`, `reconciliation_break_count`, `unresolved_breaks_age` | Breaks > 1000, Age > 24h |
| **Idempotency** | `idempotency_key_conflicts`, `idempotency_cache_hit_rate` | Conflicts > 10/min |

### Logging
- **Format**: JSON (structured); correlation ID (`x-request-id`) propagated everywhere
- **Levels**: ERROR (failures), WARN (retries, fallbacks), INFO (key lifecycle events), DEBUG (verbose)
- **Fields**: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `account_id`, `transaction_id`, `message`, `context`
- **Storage**: CloudWatch Logs (hot 30 days) → S3 (cold 10 years)
- **Sampling**: 100% for errors/warn; 10% for info/debug (adaptive)

### Distributed Tracing (AWS X-Ray)
- **Instrumentation**: AWS X-Ray SDK (Java/Python); auto-instrumentation for AWS SDK calls
- **Trace Propagation**: W3C TraceContext headers (`traceparent`, `tracestate`)
- **Key Spans**: API Gateway → Ledger Service → Aurora → DynamoDB → Kafka → Consumers
- **Sampling**: 10% baseline; 100% for errors; adaptive for high-value transactions
- **Analysis**: Service map; latency distribution; error root cause

### Alerting (PagerDuty + CloudWatch Alarms)

| Alert | Severity | Runbook |
|-------|----------|---------|
| `LedgerServiceDown` | P1 (Page) | Check EKS pods; ALB health; Aurora connectivity |
| `AuroraPrimaryFailover` | P1 (Page) | Verify failover complete; check replica lag; notify on-call |
| `RedisMemoryHigh` | P2 (Ticket) | Scale cluster; check for memory leaks; evict stale keys |
| `KafkaConsumerLagHigh` | P2 (Ticket) | Scale consumers; check processing errors; pause non-critical |
| `ReconciliationBreaksSpike` | P2 (Ticket) | Investigate source; check external feed; manual match if needed |
| `IdempotencyConflictSpike` | P3 (Log) | Check client retry logic; possible duplicate submission bug |
| `QLDBVerificationFailed` | P1 (Page) | Immediate investigation; potential data corruption |
| `SnapshotExportFailed` | P2 (Ticket) | Retry; check S3 permissions; disk space |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Balance Cache Stale** | Redis version < Aurora version | 1. Check Kafka consumer lag 2. Restart consumer 3. Force full refresh from Aurora |
| **Duplicate Transaction** | Idempotency key collision / client bug | 1. Identify via audit trail 2. Reverse via `POST /reversals` 3. Notify counterparties |
| **Reconciliation Break Backlog** | External feed format change / volume spike | 1. Pause auto-match 2. Triage breaks 3. Deploy parser fix 4. Reprocess |
| **Aurora Replica Lag** | Long-running query / vacuum / index build | 1. Kill blocking query 2. Pause analytics 3. Monitor lag recovery |
| **Kafka Data Loss** | Broker disk failure / config error | 1. Verify ISR 2. Restore from MirrorMaker replica 3. Replay from Aurora WAL (Debezium) |
| **Region Failover** | Primary region outage | 1. Route 53 failover 2. Promote Aurora Global secondary 3. Redirect Kafka producers 4. Verify end-to-end |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| # | Decision | Rationale | Alternatives Considered |
|---|----------|-----------|------------------------|
| 1 | **Aurora PostgreSQL for Core Ledger** | ACID + serializable isolation + FK + mature tooling + Global DB for DR | CockroachDB (higher latency), Spanner (cost), DynamoDB (no multi-item transactions) |
| 2 | **Double-Entry Enforced at Application Layer** | Database cannot enforce "sum(debits)=sum(credits)" across rows; app validation + single transaction | DB triggers (brittle), stored procedures (hard to test), separate validation service (latency) |
| 3 | **Immutable Entries (Append-Only)** | Audit requirement; no updates/deletes; simplifies reconciliation | Soft deletes (audit gaps), update-in-place (tampering risk) |
| 4 | **Outbox Pattern + CDC for Events** | Solves dual-write problem; exactly-once semantics; no distributed transaction | Direct Kafka write (dual-write risk), polling DB (lag, complexity) |
| 5 | **QLDB for Audit Ledger** | Built-in cryptographic verification; serverless; tamper-evident by design | Custom hash chain in PostgreSQL (operational burden), ImmutableDB (less mature) |
| 6 | **Redis for Balance Cache** | Sub-ms latency; data structures (sorted sets); active invalidation | Memcached (no structures), DynamoDB DAX (no sorted sets, higher latency) |
| 7 | **Daily Partitioning for Entries** | Partition pruning for time-range queries; aligns with reconciliation periods | Monthly (too large), hourly (too many partitions), no partitioning (full scans) |
| 8 | **Multi-Currency at Entry Level** | Each entry stores amount in original currency + FX rate + account currency amount | Single currency (USD only) - not viable for global bank; separate FX table (join overhead) |
| 9 | **Idempotency Keys in DynamoDB** | Strongly consistent reads; conditional writes; TTL; serverless; 10M+ req/s | Redis (no durability), PostgreSQL (latency, connection overhead) |
| 10 | **Saga for Cross-System Transfers** | External systems (SWIFT, ACH) cannot join ACID transaction; compensation via reversal | 2PC (blocks, not supported by external), async only (no guarantee) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Event Sourcing as Primary Store** | Replay cost too high for 2B+ events; ledger needs random access by account; QLDB better for audit |
| **Cassandra for Entries** | No ACID transactions; double-entry validation impossible; eventual consistency unacceptable for money |
| **Single-Region Deployment** | RPO/RTO requirements demand multi-region; regulatory data residency |
| **Synchronous Reconciliation** | External systems too slow/unreliable; would block ledger; async with breaks is standard |
| **No Cache (Direct Aurora Reads)** | 100:1 read ratio would overwhelm Aurora; 50ms p99 impossible at scale |
| **Custom Audit Hash Chain** | QLDB provides same guarantees with zero operational overhead; crypto is hard to get right |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation Path |
|------------|--------|-----------------|
| **Aurora Writer Single-Threaded** | Write throughput capped at ~50K TPS (current hardware) | Shard by account_type/customer_id; multiple writer clusters per shard |
| **Hot Account Contention** | Single account serializes all its transactions | Dedicated queue per hot account; application-level sequencing |
| **Reconciliation O(N²) Matching** | Daily run time grows with volume | Incremental matching; ML-based auto-match; partition by external source |
| **QLDB Write Throughput** | ~10K writes/sec per ledger | Batch audit writes; multiple QLDB ledgers per domain |
| **Cross-Region Latency** | ~70ms us-east-1 ↔ eu-west-1 | Active-active for reads; async for writes; local caches |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **Sharded Writer Clusters** | High | Linear write scaling beyond 50K TPS |
| **Real-Time FX Rates in Ledger** | Medium | Eliminate FX rate lag; accurate multi-currency positions |
| **ML-Powered Reconciliation** | High | 95%+ auto-match rate; reduce manual breaks |
| **Ledger as a Service (Multi-Tenant)** | High | New revenue; shared infrastructure |
| **Blockchain Anchor for Audit** | Medium | External verifiability; regulatory acceptance |
| **Streaming Snapshots (CDC-based)** | Medium | Sub-hour RPO for point-in-time recovery |
| **Confidential Computing (Nitro Enclaves)** | High | Encryption-in-use; insider threat mitigation |

---

## Interview Summary

### Core Architectural Decisions (Top 5)

1. **Aurora PostgreSQL as System of Record** — Only database offering ACID transactions, serializable isolation, foreign keys, and multi-region synchronous replication required for financial correctness. Double-entry validation happens in the application within a single database transaction.

2. **Immutable Append-Only Entries with Outbox + CDC** — Entries never updated/deleted; every mutation captured in outbox table, streamed via Debezium to Kafka. Solves dual-write problem; provides ordered, replayable event log for all downstream consumers (cache, audit, reconciliation, analytics).

3. **QLDB for Tamper-Evident Audit Trail** — Cryptographic chaining built-in; serverless; verifiable integrity without custom crypto. Separates audit concerns from operational ledger.

4. **Redis Cache with Active Invalidation** — Sub-millisecond balance reads (100:1 read ratio) via Kafka consumer updating cache synchronously before acknowledging. Read-your-writes guaranteed by waiting for cache update.

5. **Multi-Region Active-Active with Aurora Global Database** — RPO < 1s, RTO < 5min. Primary in us-east-1; synchronous standby in same region; asynchronous replicas in us-west-2, eu-west-1 for DR and read scaling.

### Biggest Technical Challenges

1. **Hot Account Contention** — A single high-volume account (e.g., settlement account) serializes all its transactions. Solution: dedicated writer queue per hot account; application-level sequencing; consider sharding hot accounts across clusters.

2. **Exactly-Once Semantics Across Boundaries** — Idempotency keys (DynamoDB) for client retries; outbox + CDC for DB→Kafka; consumer-side deduplication (inbox pattern) for Kafka→downstream. Every hop has its own deduplication mechanism.

3. **Reconciliation at Scale** — Matching 5M+ items daily against external feeds with fuzzy matching (date ±1 day, amount ± rounding). Solution: partition by external source; incremental matching; ML-based auto-match for recurring patterns.

4. **Multi-Currency with Real-Time FX** — Each entry stores original amount, FX rate, and account-currency amount. FX rate sourced at posting time; snapshot captures rate for point-in-time accuracy.

5. **Zero Data Loss with Operational Simplicity** — Aurora sync replication + Kafka acks=all + QLDB + S3 Object Lock provides defense in depth. No single component failure loses data.

### Key Trade-offs

| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Availability** | Strong consistency for writes (Aurora primary) | Write availability during primary failover (~30s) |
| **Latency vs Durability** | Sync replication + acks=all | ~2-3ms additional write latency |
| **Operational Simplicity vs Control** | Managed services (Aurora, MSK, QLDB, ElastiCache) | Less tuning control; vendor lock-in |
| **Storage Cost vs Query Performance** | Daily partitions + Redis cache + S3 tiering | Complex lifecycle management; pg_partman automation required |
| **Audit Completeness vs Write Throughput** | Every mutation to QLDB + Kafka | QLDB write throughput limit (~10K/s); batching required |

### Potential Follow-up Questions

1. **How would you handle a "flash crash" scenario with 100x normal volume?**
   - Auto-scaling (EKS Fargate, Aurora read replicas, Redis shards); circuit breakers on external calls; priority queue for high-value transactions; shed load on balance queries (serve stale cache).

2. **How do you implement "transfer between two accounts in different shards/clusters"?**
   - Saga orchestration: reserve funds in both accounts (local transactions), then commit/rollback via compensating reversals. Idempotency keys at each step. Outbox events coordinate.

3. **What if QLDB becomes a bottleneck?**
   - Batch audit writes (accumulate 100ms); multiple QLDB ledgers (per domain: entries, accounts, reconciliation); fallback to Kafka + custom verification for non-critical audit.

4. **How do you handle schema evolution for entries/transactions?**
   - Additive only (new columns nullable); JSONB for extensible metadata; never rename/delete columns; Debezium handles schema changes; consumers use schema registry (Avro/Protobuf).

5. **How would you add support for crypto assets (BTC, ETH)?**
   - New `asset_type` enum (FIAT, CRYPTO); precision up to 18 decimals (DECIMAL(38,18)); separate valuation service for mark-to-market; same double-entry principles apply.

6. **Explain the reconciliation break resolution workflow.**
   - Auto-match (exact: ref+amount+date; fuzzy: amount±0.01, date±1day) → Breaks queued → Operator investigates (view ledger entry + external statement) → Resolution: match (link), adjust (post correction entry), or write-off (approved) → All actions audited.

7. **How do you ensure the ledger balances (debits = credits) at all times?**
   - Application validates before write; database constraint `CHECK (total_debit = total_credit)` on transactions table; daily reconciliation job verifies `SUM(debits) = SUM(credits)` per period; QLDB audit trail provides cryptographic proof.

8. **What happens during a region failover for in-flight transactions?**
   - Client retries with idempotency key; Aurora Global DB promotes secondary (RPO < 1s); new primary accepts requests; in-flight transactions either committed (replicated) or rolled back (client retries). No manual intervention.

---

*Document Version: 1.0*  
*Generated: 2024*  
*Template: Generic_format.md v1.0*