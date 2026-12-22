# System Design: Library Management System

## 1. Problem Understanding

**Problem Statement:**
Design a scalable Library Management System that allows members to browse a catalog of books, borrow and return books, reserve unavailable books, and pay fines for overdue loans. The system should support multiple branches, real-time availability, and efficient search across the collection.

**Clarifying Questions:**
1. How many total books are in the library system?
2. How many members can the system support?
3. How many branches exist, and do members belong to a specific branch?
4. What is the typical loan duration and fine policy?
5. Do we need to support reservations for out-of-stock books?
6. What search capabilities are needed (title, author, genre, ISBN)?
7. What are the peak concurrent users during exam periods?

**Scope & Assumptions:**
- **In scope:** Book catalog browsing, borrowing/returning, reservations, fine calculation, member management, multi-branch support, search functionality.
- **Out of scope:** Physical book tracking beyond availability status, inter-library loans, book purchase ordering, member account closure/removal, fine waivers or discounts.

**Actors / User Roles:**
- **Member:** Library member who can search catalog, borrow/return books, reserve books, view fines and loan history.
- **Librarian:** Staff who can add/remove books, update book information, manage member accounts, process reservations.
- **System:** Backend services that enforce business rules, manage state, and provide APIs.

## 2. Requirements

### Functional Requirements (FR)
- **FR1:** Search catalog by title, author, ISBN, genre, or combination.
- **FR2:** Members can borrow books (up to a maximum per member).
- **FR3:** Members can return books and have due dates calculated.
- **FR4:** Members can reserve books that are currently checked out.
- **FR5:** System calculates and tracks fines for overdue books.
- **FR6:** Librarians can add, update, and remove books from catalog.
- **FR7:** System supports multiple branches; books are tracked per branch.
- **FR8:** Members can view their loan history and outstanding fines.

### Non-Functional Requirements (NFR)
- **Availability:** 99.9% uptime; system must be available for member access during library hours.
- **Latency:** Search results in < 200ms; borrow/return operations in < 100ms.
- **Scalability:** Support 10M books, 2M members, 100K concurrent users.
- **Consistency:** Read-after-write consistency for availability status; eventual consistency acceptable for fine calculations.
- **Durability:** Book catalog and loan records must be durably stored; no data loss on failures.

### Out of Scope
- Fine waivers or discounts.
- Member account deletion.
- Physical book tracking beyond availability status.
- Inter-library loan systems.

## 3. Capacity Estimation

### User / Traffic Estimation
- **Total books:** 10 million volumes across all branches.
- **Total members:** 2 million registered members.
- **Active members:** ~20% (400K) actively borrowing.
- **Daily transactions:** ~50K borrow/return operations per day.
- **Peak QPS:** ~200 requests/second during library opening hours.
- **Read/Write Ratio:** 70% reads (search, catalog browsing), 30% writes (borrow, return, reserve).

### Storage Estimation
- **Book metadata:** ~500 bytes per book × 10M = ~5 GB.
- **Member data:** ~200 bytes per member × 2M = ~400 MB.
- **Loan records:** Active loans ~ 1M × 300 bytes = ~300 MB.
- **Reservation records:** ~100K active × 200 bytes = ~20 MB.
- **Fine records:** ~500K unpaid fines × 200 bytes = ~100 MB.
- **Total primary storage:** ~6 GB (comfortably fits in PostgreSQL).

### Bandwidth Estimation
- **Egress per search:** ~5 KB (book metadata summary).
- **Daily egress:** 50K searches × 5 KB = ~250 MB/day.
- **Daily ingress:** 50K transactions × 1 KB = ~50 MB/day.
- **Monthly bandwidth:** < 1 GB — negligible for any cloud provider.

### Key Observations
- Book metadata is small; primary bottleneck is transaction throughput, not storage.
- 70/30 read/write ratio means caching read-heavy data is effective.
- Multi-branch requirement adds complexity to availability tracking but doesn't dramatically increase scale.

## 4. API Design

### REST Endpoints

| Endpoint | Method | Description | Auth |
|---|---|---|---|
| `/api/v1/books/search` | GET | Search catalog with filters | Optional |
| `/api/v1/books/{id}` | GET | Get book details by ID | Optional |
| `/api/v1/members/{id}/loans` | GET | List member's loans | Required |
| `/api/v1/members/{id}/fines` | GET | View outstanding fines | Required |
| `/api/v1/loans` | POST | Borrow a book | Required |
| `/api/v1/loans/{id}` | POST | Return a book | Required |
| `/api/v1/reservations` | POST | Reserve a book | Required |
| `/api/v1/books/{id}/reservations` | GET | List reservations for a book | Optional |

### Request/Response Examples

**Search Books:**
```json
GET /api/v1/books/search?title=harry&author=rowling&genre=fantasy&limit=20&offset=0
```
Response:
```json
{
  "total": 150,
  "books": [
    {
      "id": "bk123",
      "title": "Harry Potter and the Sorcerer's Stone",
      "author": "J.K. Rowling",
      "genre": "fantasy",
      "isbn": "9780545574994",
      "availableCopies": 3,
      "totalCopies": 5,
      "branchId": "BR01"
    }
  ]
}
```

**Borrow Book:**
```json
POST /api/v1/loans
{
  "memberId": "mem456",
  "bookId": "bk123",
  "branchId": "BR01"
}
```
Response:
```json
{
  "loanId": "ln789",
  "dueDate": "2026-01-15T23:59:59Z",
  "fineRatePerDay": 0.25
}
```

**Reserve Book:**
```json
POST /api/v1/reservations
{
  "memberId": "mem456",
  "bookId": "bk123",
  "branchId": "BR01"
}
```
Response:
```json
{
  "reservationId": "res123",
  "positionInQueue": 5,
  "notifiedWhenAvailable": true
}
```

### Authentication / Authorization
- **JWT-based auth** for member and librarian endpoints.
- **Members** can only access their own loans and fines.
- **Librarians** have elevated privileges for book and member management.
- **RBAC:** Roles = {member, librarian, admin}.

### Pagination / Filtering
- Search supports `title`, `author`, `genre`, `isbn` query parameters.
- Pagination via `limit` (default 20) and `offset`.
- Sort by `relevance`, `newest`, `title`, `author`.

### Idempotency
- Borrow and return operations should be idempotent: calling borrow twice for the same book/loan should not create duplicate loans.
- Use **idempotency keys** in request headers for write operations.

### Error Handling
| Error Code | Situation |
|---|---|
| 400 | Invalid search parameters, member has max active loans |
| 404 | Book not found, member not found, book not available for reservation |
| 409 | Book already borrowed by member, reservation conflict |
| 422 | Book expired/damaged, cannot be borrowed |
| 500 | System error, database unavailable |

## 5. Data Model & Database Design

### Core Entities & Relationships

```
Member (1) --- (N) Loan
Book   (1) --- (N) Loan
Book   (1) --- (N) Reservation
Branch (1) --- (N) Book
Member (1) --- (N) Fine
```

### Database Selection
- **PostgreSQL:** Primary store for all relational data (members, books, loans, reservations, fines). Chosen for ACID guarantees, complex query support (full-text search via pg_trgm), and widespread industry adoption.
- **Redis:** Cache for frequently accessed data: book availability, member active loans, session tokens. TTL-based expiry for loan due dates.
- **Elasticsearch:** Full-text search and faceted search across the book catalog. Provides sub-200ms search with ranking, autocomplete, and fuzzy matching.
- **Kafka:** Event streaming for loan events (borrowed, returned, expired), reservation notifications, and fine calculations. Enables decoupled processing and audit trail.

### Schema Design (PostgreSQL)

**Table: books**
```sql
CREATE TABLE books (
    id UUID PRIMARY KEY,
    title TEXT NOT NULL,
    author TEXT NOT NULL,
    isbn TEXT UNIQUE,
    genre TEXT,
    total_copies INTEGER NOT NULL DEFAULT 0,
    available_copies INTEGER NOT NULL DEFAULT 0,
    branch_id UUID NOT NULL REFERENCES branches(id),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

**Table: members**
```sql
CREATE TABLE members (
    id UUID PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    phone TEXT,
    address TEXT,
    membership_type TEXT NOT NULL DEFAULT 'standard',
    fine_balance DECIMAL(10,2) DEFAULT 0.00,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

**Table: loans**
```sql
CREATE TABLE loans (
    id UUID PRIMARY KEY,
    member_id UUID NOT NULL REFERENCES members(id),
    book_id UUID NOT NULL REFERENCES books(id),
    branch_id UUID NOT NULL REFERENCES branches(id),
    due_date TIMESTAMP NOT NULL,
    returned_at TIMESTAMP,
    status TEXT NOT NULL DEFAULT 'active',
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

**Table: reservations**
```sql
CREATE TABLE reservations (
    id UUID PRIMARY KEY,
    member_id UUID NOT NULL REFERENCES members(id),
    book_id UUID NOT NULL REFERENCES books(id),
    branch_id UUID NOT NULL REFERENCES branches(id),
    queue_position INTEGER NOT NULL,
    status TEXT NOT NULL DEFAULT 'active',
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

**Table: fines**
```sql
CREATE TABLE fines (
    id UUID PRIMARY KEY,
    member_id UUID NOT NULL REFERENCES members(id),
    loan_id UUID REFERENCES loans(id),
    amount DECIMAL(10,2) NOT NULL,
    paid_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

### Indexing Strategy
- **Books:** GIN index on `(title, author)` for full-text search; index on `genre`, `isbn`.
- **Loans:** Index on `member_id` for member loan history; index on `book_id` for availability queries; partial index on `returned_at IS NULL` for active loans.
- **Reservations:** Index on `book_id` for queue management; index on `member_id` for member reservations.
- **Fines:** Index on `member_id` and `paid_at` for unpaid fine queries.

### Partitioning / Sharding
- **Range partitioning** on `loans` by `created_at` (monthly partitions) for time-based queries.
- **Hash partitioning** on `members.id` if member count exceeds single-database capacity.
- **Books** can be co-located with `branches`; each branch manages its own book set logically, but search is global via Elasticsearch.

### Data Lifecycle
- **Books:** Never deleted; `is_active` flag or soft-delete. Retain historical data indefinitely.
- **Loans:** Archive after 7 years of inactivity; keep returned loan records for audit.
- **Reservations:** Auto-cancel after 7 days if not claimed; retain history for member analytics.
- **Fines:** Mark as written off after 2 years of non-payment; retain for historical reporting.

## 6. High-Level Architecture

### Architecture Diagram (Mermaid)

```mermaid
graph TB
    direction TB
    Client[Client / Mobile App] -->|HTTPS| API[API Gateway]
    API -->|Route| Auth[Auth Service]
    API -->|Route| Catalog[Catalog Service]
    API -->|Route| Member[Member Service]
    API -->|Route| Loan[Loan Service]
    API -->|Route| Res[Reservation Service]
    API -->|Route| Fine[Fine Service]
    
    Catalog -->|ES Query| ES[(Elasticsearch)]
    Catalog -->|Book Data| PG[(PostgreSQL)]
    Member -->|Member Data| PG
    Loan -->|Loan Data| PG
    Res -->|Reservation Data| PG
    Fine -->|Fine Data| PG
    
    PG -->|Cache| Redis[(Redis Cache)]
    ES -->|Search| Redis
    
    Kafka[Kafka Event Bus] -->|Loan Events| Loan
    Kafka -->|Reservation Events| Res
    Kafka -->|Fine Calculation| Fine
    
    CloudWatch[CloudWatch / Prometheus] -->|Monitoring| API
    CloudWatch -->|Monitoring| Redis
    CloudWatch -->|Monitoring| PG
    CloudWatch -->|Monitoring| ES
```

### Component Responsibilities
- **API Gateway:** Entry point; request validation, rate limiting, auth delegation, routing to microservices.
- **Auth Service:** JWT issuance/validation; OAuth2 integration for social login.
- **Catalog Service:** Search via Elasticsearch; book details; genre/faceting.
- **Member Service:** Member profile management; fine balance tracking.
- **Loan Service:** Borrow/return logic; due date calculation; active loan tracking.
- **Reservation Service:** Reservation queue management; notification when book available.
- **Fine Service:** Overdue calculation; fine generation; payment tracking.
- **PostgreSQL:** Primary datastore for all relational data with strong consistency.
- **Redis:** Cache layer for hot data (active loans, book availability, session tokens).
- **Elasticsearch:** Full-text search and faceted browsing of the book catalog.
- **Kafka:** Event streaming for decoupled processing (loan returned → notify reservations → update availability → notify member).

### Communication Patterns
- **Synchronous:** API Gateway → microservices (HTTP/REST or gRPC) for real-time operations (borrow, return, search).
- **Asynchronous:** Microservices → Kafka → other microservices for event propagation (loan events, reservations, fines).
- **Cache-aside:** Services read through Redis; write-through pattern for data consistency.

## 7. Deep Dives & Critical Workflows

### Core Workflow: Borrow a Book

1. **Member requests borrow** via `/api/v1/loans` with `memberId`, `bookId`, `branchId`.
2. **API Gateway** forwards to **Loan Service**; auth token validated.
3. **Loan Service** reads from **Redis** to check member's active loan count and book's available copies.
4. **Loan Service** queries **PostgreSQL** with `SELECT ... FOR UPDATE` on the book row to decrement `available_copies` and create a loan record in a single transaction.
5. **If successful:** 
   - Decrement `available_copies` in PostgreSQL.
   - Create loan record with `due_date = now() + loan_duration (e.g., 14 days)`.
   - Publish `LoanCreated` event to Kafka.
   - Update Redis cache (decrement active loan count for member).
   - Return loan confirmation with due date.
6. **If failed** (no copies, max loans reached): Return appropriate error.

### Core Workflow: Return a Book

1. **Member returns book** via `/api/v1/loans/{id}` with return date.
2. **Loan Service** marks loan as `returned`, sets `returned_at = now()`.
3. **PostgreSQL** update: `UPDATE loans SET returned_at = now(), status = 'returned' WHERE id = ?`.
4. **Increment** `available_copies` on the book.
5. **Publish `LoanReturned` event** to Kafka.
6. **Kafka** triggers **Reservation Service** to check if any members are waiting for this book.
7. **If reservations exist:** First in queue gets notified; book is held for them; new loan may be auto-created.
8. **Redis cache** updated: decrement member's active loan count if applicable.

### Core Workflow: Reserve an Unavailable Book

1. **Member reserves book** via `/api/v1/reservations` with `memberId`, `bookId`, `branchId`.
2. **Reservation Service** checks if book has available copies.
3. **If book available:** Member is offered to borrow directly (no reservation needed); reservation rejected.
4. **If book checked out:**
   - Create reservation record with `queue_position = current_queue_length + 1`.
   - Publish `ReservationCreated` event to Kafka.
   - Return reservation confirmation with position in queue.
5. **Kafka** consumers (Loan Service) listen for `LoanReturned` events.
6. **When book returned:** 
   - Reservation at position 1 is notified.
   - Book is held for that member for 24 hours (TTL in Redis).
   - Reservation status changes to `active`; member can borrow.
   - Remaining reservations shift up; others remain waiting.

### Core Workflow: Fine Calculation

1. **Due date passes** without book return.
2. **Fine Service** runs periodically (or on-demand) to compute overdue fines.
3. **Query** loans where `returned_at IS NULL AND due_date < now()`.
4. **Calculate:** `fine = (now() - due_date) * fine_rate_per_day` (e.g., $0.25/day).
5. **Create Fine record** with computed amount; increment `member.fine_balance`.
6. **Publish `FineGenerated`** event to Kafka if unpaid.
7. **Member views fines** via API; can pay via integrated payment gateway.
8. **On payment:** Fine marked `paid_at`; `member.fine_balance` reset to 0.

### Multi-Branch Considerations
- Each branch has its own `books` and `loans` data, but catalog search is global.
- Members belong to a primary branch but can borrow from any branch (with possible restrictions).
- `available_copies` is tracked per branch; reserves are branch-specific or global depending on policy.
- Kafka events include `branchId` for per-branch processing; global events for system-wide notifications.

### Concurrency Handling
- **Optimistic locking** on book rows: `UPDATE books SET available_copies = available_copies - 1 WHERE version = X` prevents race conditions during concurrent borrows.
- **Pessimistic locking** via `SELECT ... FOR UPDATE` in transaction for high-contention scenarios (popular new releases).
- **Idempotency:** Borrow requests with the same idempotency key return the same loan; duplicate returns are no-ops.

### Consistency Model
- **Strong consistency** for: book availability, loan creation, member fine balance (via PostgreSQL transactions).
- **Eventual consistency** for: reservation queue positions, fine notifications, search index (Elasticsearch eventually indexes PostgreSQL changes via Debezium or periodic re-index).
- **Read-your-writes:** Members always see their own loan/fine state immediately after operation (read from PostgreSQL, not stale cache).

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
- **Application:** Stateless microservices behind API Gateway; scale horizontally based on CPU/memory.
- **PostgreSQL:** Read replicas for read-heavy operations (search, member view); primary handles writes.
- **Elasticsearch:** Scale out by adding nodes; shard by genre or author name range.
- **Redis:** Cluster mode for horizontal scaling; hash slots distributed across nodes.
- **Kafka:** Add brokers to increase throughput and partition count.

### Load Balancing
- **API Gateway** distributes requests across service instances.
- **PostgreSQL** read replicas distributed across availability zones.
- **Elasticsearch** shard allocation across cluster nodes.
- **Redis** cluster distributes hash slots; client-side or proxy-based routing.

### Fault Tolerance
- **Circuit breakers** around database calls (Hystrix/Resilience4j).
- **Graceful degradation:** Cache misses fall back to database; search degrades gracefully.
- **Health checks:** Kubernetes liveness/readiness probes restart unhealthy pods.
- **Database failover:** PostgreSQL streaming replication with automatic failover (Patroni or similar).

### Availability & Disaster Recovery
- **RTO (Recovery Time Objective):** < 15 minutes for failover.
- **RPO (Recovery Point Objective):** < 5 minutes of data loss tolerance (Kafka log retention).
- **Backups:** PostgreSQL daily base backup + WAL archiving; Elasticsearch snapshot to S3.
- **Multi-region:** Book catalog replicated to secondary region via Kafka mirroring; DNS failover for API Gateway.

### Performance Optimization
- **Redis caching:** Book details, member profiles, active loan lists TTL = 5-10 minutes.
- **Elasticsearch warm indices** for frequently searched genres.
- **Connection pooling** in all database clients.
- **Prepared statements** to reduce parse overhead.
- **Query optimization:** Covering indexes, avoiding SELECT *, limiting result sets.

## 9. Security & Data Protection

### Authentication
- **JWT** access tokens with short TTL (15 min) + refresh token flow.
- **OAuth2** for Google/GitHub login (optional for member registration).
- **Password hashing** via bcrypt/Argon2 for local accounts.

### Authorization
- **RBAC** as defined in API design.
- **Member-scoped access:** Members can only access their own `loans`, `fines`, `reservations`.
- **Librarian privileges:** Can manage books, view all member data, process overrides.
- **Branch isolation:** Members typically restricted to their home branch's resources.

### Data Encryption
- **In transit:** TLS 1.3 for all external and internal communication.
- **At rest:** PostgreSQL and Elasticsearch encryption at rest (cloud provider KMS).
- **Sensitive fields:** Member passwords, email addresses never stored in plain text.

### PII / Sensitive Data
- **Data minimization:** Collect only name, email, phone, address for membership.
- **Masking:** Phone numbers masked in API responses (e.g., +1-555-****-1234).
- **Retention:** Member accounts inactive for 5 years archived; personal data purged per legal requirement.

### Abuse Prevention
- **Rate limiting** per member and per IP (token bucket in Redis).
- **CAPTCHA** for registration and high-frequency operations.
- **Audit logging** of all borrow/return/reserve actions for fraud detection.

### Audit Logging
- **Event sourcing** via Kafka: every loan, return, reserve, fine generation event stored.
- **Database triggers** on PostgreSQL tables to log changes to `audit_log` table.
- **Immutable log:** Audit events append-only; retained for 1 year minimum.
- **Correlation IDs** in every request for end-to-end traceability.

## 10. Observability & Operations

### Metrics
| Metric | Type | Description |
|---|---|---|
| `http_requests_total` | Counter | Total HTTP requests by status code |
| `loan_borrow_duration_seconds` | Histogram | Borrow operation latency |
| `loan_return_duration_seconds` | Histogram | Return operation latency |
| `search_latency_seconds` | Histogram | Catalog search latency |
| `active_loans_total` | Gauge | Current number of active loans |
| `redis_cache_hit_ratio` | Gauge | Redis hit rate |
| `kafka_produce_latency_ms` | Histogram | Kafka producer latency |
| `fine_balance_total` | Gauge | Total unpaid fines across members |

### Logging
- **Structured JSON logs** with correlation ID, service name, turnaround time.
- **Log correlation** across services via X-Request-ID header.
- **Key events logged:** borrow, return, reserve, fine generation, payment, reservation notification.

### Distributed Tracing
- **OpenTelemetry** instrumentation in all microservices.
- **Trace IDs** propagated through Kafka headers for event-to-service tracing.
- **Visualization** via Jaeger or Grafana Tempo; identify latency bottlenecks and failure paths.

### Alerting
- **Critical alerts:** Database connection pool exhaustion, Kafka consumer lag > 1000 events, search latency P99 > 500ms.
- **Warning alerts:** Redis memory usage > 80%, error rate P99 > 1%, fine balance accumulation rate.
- **Runbooks:** Pre-defined incident response steps for each alert type.

### Operational Recovery
- **Database recovery:** Restore from latest backup + replay WAL; verify data integrity.
- **Cache warm-up:** Pre-load Redis with critical keys on startup; use Kafka replay to reconstruct state.
- **Search index rebuild:** Re-index from PostgreSQL if Elasticsearch cluster lost; use snapshot restore.
- **Incident triage:** Check correlation IDs, trace spans, metric thresholds in order.

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale |
|---|---|
| **PostgreSQL + Elasticsearch** | PostgreSQL provides ACID guarantees for relational data (loans, members, fines). Elasticsearch provides powerful full-text search that PostgreSQL's `LIKE`/pg_trgm cannot match at scale. |
| **Redis cache for active loans** | Borrow/return operations are latency-critical; Redis provides sub-millisecond access to member's active loan count and book availability. |
| **Kafka event bus** | Decouples services (Loan → Reservation → Fine) and provides audit trail; enables reservation notification when book returned without tight coupling. |
| **Reservation queue with position tracking** | Fairness: first-come-first-served for popular books; members know wait time; enables auto-notification on return. |
| **Fine calculation via periodic job** | Simpler than real-time triggers; batch computation every minute avoids per-transaction overhead; acceptable eventual consistency. |
| **Multi-branch with per-branch availability** | Realistic for library systems; members have home branch but can access others; simplifies inventory management per location. |

### Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Single-database design (all in PostgreSQL)** | Simpler but limits scalability; full-text search performance degrades with 10M books; search offloaded to Elasticsearch. |
| **NoSQL document store (MongoDB/DynamoDB)** | Loses ACID guarantees for loan transactions; complex to model reservations and fines; chosen PostgreSQL for transactional integrity. |
| **Real-time fine calculation (trigger-based)** | Database triggers on due_date change add overhead; periodic job is simpler and avoids edge cases with timezone handling. |
| **No reservations (borrow-while-available only)** | Frustrating user experience for popular books; reservations are core library feature; design includes queue management. |
| **Event sourcing only (no PostgreSQL)** | Loses strong consistency for critical operations (loan creation must be atomic); hybrid approach chosen. |

### Bottlenecks & Limitations
- **Popular new releases:** High concurrent borrow attempts; mitigated by Redis connection pooling and PostgreSQL row-level locking.
- **Search latency under load:** Elasticsearch cluster sizing critical; mitigated by proper sharding and warm/warm+hot architecture.
- **Kafka consumer lag:** During peak periods, consumer lag can grow; mitigated by scaling consumer groups and increasing partition count.
- **Fine accumulation:** Members with many overdue books; mitigated by automated reminders and payment plans.

### Future Improvements
- **Fine payment integration:** Stripe/PayPal integration for online fine payments.
- **Mobile app features:** Scan ISBN to borrow, digital library cards, due date notifications.
- **Book club features:** Group reservations, discussion forums, reading progress tracking.
- **Inter-library loan:** Integration with other library systems via standardized APIs (ILS).
- **AI-powered recommendations:** "If you liked this book, you might also like..." based on borrowing history.

## Interview Summary

### Core Architectural Decisions
1. **PostgreSQL + Elasticsearch hybrid:** Strong consistency for transactions + powerful search. This is the single most important decision enabling both reliable transaction processing and good discoverability.
2. **Redis cache for active loans:** Critical for sub-100ms borrow/return latency; trade-off of eventual consistency for performance.
3. **Kafka event bus:** Decouples reservation, fine, and loan workflows; provides audit trail and enables future extensions (analytics, recommendations).
4. **Reservation queue with position tracking:** Fairness mechanism that improves user experience for popular books; adds complexity but is essential for library use case.
5. **Fine calculation via periodic job:** Avoids real-time trigger overhead; acceptable eventual consistency for non-critical financial calculations.

### Biggest Technical Challenges
- **Concurrent borrow of popular books:** Race conditions between availability check and copy decrement; solved with `SELECT ... FOR UPDATE` and optimistic locking.
- **Reservation queue fairness:** Ensuring first-come-first-served while handling branch-specific and global reservations; solved with priority queue in PostgreSQL + Kafka notification.
- **Fine calculation accuracy:** Handling edge cases (grace periods, grace periods, different fine rates for member types); solved with configurable fine rates per membership type.
- **Multi-branch consistency:** Ensuring `available_copies` is accurate across branches for global search; solved with per-branch tracking and Elasticsearch aggregation.

### Key Trade-offs
- **Search performance vs. transactional consistency:** Elasticsearch provides better search but is eventually consistent; search index must be refreshed from PostgreSQL changes.
- **Real-time fine accuracy vs. system overhead:** Real-time calculation per return adds latency; periodic job is more efficient but introduces delay between due date and fine appearance.
- **Reservation fairness vs. system complexity:** Queue tracking adds database and Kafka overhead; simplified design (no reservations) would reduce complexity but degrade user experience for popular books.
- **Multi-branch support vs. data duplication:** Per-branch book tracking increases storage and complexity; global catalog with branch-specific availability would require more complex queries.

### Potential Follow-up Questions
1. How would you handle book reservations across branches? (Answer: per-branch queues with global search showing availability across all branches.)
2. What happens if a member has unpaid fines exceeding their credit limit? (Answer: block further borrows until fines paid or limit adjusted by librarian.)
3. How do you handle lost or damaged books? (Answer: fine based on replacement cost + processing fee; recorded in loan record and fine table.)
4. How would you redesign for a digital-only library (e-books)? (Answer: add license tracking, concurrent user limits per e-book, DRM considerations.)
5. How would you implement overdue notifications to members? (Answer: Kafka → email/SMS service; scheduled job sends reminders at 3 days, 1 day, and on due date.)