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
```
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
```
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
```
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

### Generic Architecture Diagram (Mermaid)

```mermaid
graph TB
    direction TB
    Client[Client / Mobile App] -->|HTTPS| APIGW[API Gateway]
    APIGW -->|Route| Auth[Auth Service]
    APIGW -->|Route| Catalog[Catalog Service]
    APIGW -->|Route| Member[Member Service]
    APIGW -->|Route| Loan[Loan Service]
    APIGW -->|Route| Res[Reservation Service]
    APIGW -->|Route| Fine[Fine Service]
    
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
    
    Monitoring[Monitoring / Observability] -->|Metrics| APIGW
    Monitoring -->|Metrics| Redis
    Monitoring -->|Metrics| PG
    Monitoring -->|Metrics| ES
```

### AWS-Specific Architecture Diagram (Mermaid)

```mermaid
graph TB
    direction TB
    Client[Client / Mobile App] -->|HTTPS| Route53[Route 53]
    Route53 -->|DNS| CloudFront[CloudFront CDN]
    CloudFront -->|Edge Cache| ALB[Application Load Balancer]
    ALB -->|Route| APIGW[AWS API Gateway]
    
    APIGW -->|Auth| Cognito[Amazon Cognito]
    APIGW -->|Route| LambdaCatalog[Lambda: Catalog Service]
    APIGW -->|Route| LambdaMember[Lambda: Member Service]
    APIGW -->|Route| LambdaLoan[Lambda: Loan Service]
    APIGW -->|Route| LambdaRes[Lambda: Reservation Service]
    APIGW -->|Route| LambdaFine[Lambda: Fine Service]
    
    LambdaCatalog -->|Search| OpenSearch[Amazon OpenSearch]
    LambdaCatalog -->|Book Data| RDS[(RDS PostgreSQL)]
    LambdaMember -->|Member Data| RDS
    LambdaLoan -->|Loan Data| RDS
    LambdaRes -->|Reservation Data| RDS
    LambdaFine -->|Fine Data| RDS
    
    RDS -->|Cache| ElastiCache[(ElastiCache Redis)]
    OpenSearch -->|Search Cache| ElastiCache
    
    LambdaLoan -->|Events| EventBridge[Amazon EventBridge]
    LambdaRes -->|Events| EventBridge
    LambdaFine -->|Events| EventBridge
    
    EventBridge -->|Loan Returned| StepFn[Step Functions]
    StepFn -->|Notify Reservation| LambdaNotify[Lambda: Notification]
    StepFn -->|Update Fine| LambdaFine
    
    LambdaNotify -->|Push| SNS[Amazon SNS]
    LambdaNotify -->|Email| SES[Amazon SES]
    
    CloudWatch[CloudWatch / X-Ray] -->|Monitoring| APIGW
    CloudWatch -->|Monitoring| ElastiCache
    CloudWatch -->|Monitoring| RDS
    CloudWatch -->|Monitoring| OpenSearch
    CloudWatch -->|Monitoring| LambdaCatalog
    CloudWatch -->|Monitoring| LambdaLoan
    CloudWatch -->|Monitoring| LambdaRes
    CloudWatch -->|Monitoring| LambdaFine
    
    S3[(S3)] -.->|Backups| RDS
    S3 -.->|Snapshots| OpenSearch
    
    SecretsManager[Secrets Manager] -->|DB Credentials| RDS
    SecretsManager -->|API Keys| LambdaCatalog
    SecretsManager -->|API Keys| LambdaLoan
```

### Component Responsibilities
- **API Gateway (APIGW / API Gateway):** Entry point; request validation, rate limiting, auth delegation, routing to microservices.
- **Auth Service / Cognito:** JWT issuance/validation; OAuth2 integration for social login.
- **Catalog Service (LambdaCatalog):** Search via Elasticsearch/OpenSearch; book details; genre/faceting.
- **Member Service (LambdaMember):** Member profile management; fine balance tracking.
- **Loan Service (LambdaLoan):** Borrow/return logic; due date calculation; active loan tracking.
- **Reservation Service (LambdaRes):** Reservation queue management; notification when book available.
- **Fine Service (LambdaFine):** Overdue calculation; fine generation; payment tracking.
- **PostgreSQL / RDS:** Primary datastore for all relational data with strong consistency.
- **Redis / ElastiCache:** Cache layer for hot data (active loans, book availability, session tokens).
- **Elasticsearch / OpenSearch:** Full-text search and faceted browsing of the book catalog.
- **Kafka / EventBridge:** Event streaming for decoupled processing (loan returned → notify reservations → update availability → notify member).
- **Step Functions:** Orchestrate multi-step workflows (e.g., loan returned → check reservations → notify member → update availability).

### Communication Patterns
- **Synchronous:** API Gateway → microservices (HTTP/REST or gRPC) for real-time operations (borrow, return, search).
- **Asynchronous:** Microservices → EventBridge/Kafka → other microservices for event propagation (loan events, reservations, fines).
- **Cache-aside:** Services read through Redis; write-through pattern for data consistency.
- **Event-driven orchestration:** Step Functions for complex multi-service workflows.

### Request / Data Flow (Borrow a Book)
1. Client sends `POST /api/v1/loans` with memberId, bookId, branchId to API Gateway.
2. API Gateway validates JWT via Cognito, routes to Loan Service (LambdaLoan).
3. Loan Service reads from ElastiCache to check member's active loan count and book's available copies.
4. Loan Service queries RDS PostgreSQL with `SELECT ... FOR UPDATE` on the book row to decrement `available_copies` and create a loan record in a single transaction.
5. On success: decrement `available_copies`, create loan record with `due_date`, publish `LoanCreated` event to EventBridge, update ElastiCache, return confirmation.
6. EventBridge routes event to Step Functions for downstream processing (reservation check, fine schedule).

### Technology Choices
| Layer | Choice | Rationale |
|---|---|---|
| Compute | AWS Lambda (Fargate for long-running) | Serverless, auto-scales, pay-per-use; matches sporadic library traffic patterns |
| API Gateway | AWS API Gateway (HTTP API) | Low latency, built-in auth, throttling, request validation |
| Primary DB | RDS PostgreSQL (Multi-AZ) | ACID transactions, complex queries, read replicas for scaling reads |
| Search | Amazon OpenSearch | Managed Elasticsearch; full-text search, faceting, autocomplete |
| Cache | ElastiCache Redis (Cluster Mode) | Sub-ms latency, pub/sub for notifications, TTL support |
| Event Bus | EventBridge | Serverless, schema registry, dead-letter queues, Step Functions integration |
| Orchestration | Step Functions | Visual workflows, retries, error handling, state management |
| Notifications | SNS + SES | Push (SNS) and email (SES) for reservation alerts, due date reminders |
| Auth | Cognito | Managed user pools, JWT, social login, MFA support |
| DNS/CDN | Route 53 + CloudFront | Global latency-based routing, edge caching for catalog |
| Monitoring | CloudWatch + X-Ray | Metrics, logs, traces, alerting in one stack |
| Secrets | Secrets Manager | Rotated DB credentials, API keys, no hardcoded secrets |

## 7. Deep Dives & Critical Workflows

### Core Workflow: Borrow a Book

1. **Member requests borrow** via `/api/v1/loans` with `memberId`, `bookId`, `branchId`.
2. **API Gateway** forwards to **Loan Service**; auth token validated via Cognito.
3. **Loan Service** reads from **ElastiCache** to check member's active loan count and book's available copies.
4. **Loan Service** queries **RDS PostgreSQL** with `SELECT ... FOR UPDATE` on the book row to decrement `available_copies` and create a loan record in a single transaction.
5. **If successful:** 
   - Decrement `available_copies` in PostgreSQL.
   - Create loan record with `due_date = now() + loan_duration (e.g., 14 days)`.
   - Publish `LoanCreated` event to EventBridge.
   - Update ElastiCache (decrement active loan count for member).
   - Return loan confirmation with due date.
6. **If failed** (no copies, max loans reached): Return appropriate error.

### Core Workflow: Return a Book

1. **Member returns book** via `/api/v1/loans/{id}` with return date.
2. **Loan Service** marks loan as `returned`, sets `returned_at = now()`.
3. **RDS PostgreSQL** update: `UPDATE loans SET returned_at = now(), status = 'returned' WHERE id = ?`.
4. **Increment** `available_copies` on the book.
5. **Publish `LoanReturned` event** to EventBridge.
6. **EventBridge** triggers **Step Functions** workflow:
   - Check if any members are waiting for this book (Reservation Service).
   - If reservations exist: First in queue gets notified; book is held for them; new loan may be auto-created.
   - Update ElastiCache: decrement member's active loan count if applicable.
7. **Notification Service** sends push/email via SNS/SES to the reserved member.

### Core Workflow: Reserve an Unavailable Book

1. **Member reserves book** via `/api/v1/reservations` with `memberId`, `bookId`, `branchId`.
2. **Reservation Service** checks if book has available copies.
3. **If book available:** Member is offered to borrow directly (no reservation needed); reservation rejected.
4. **If book checked out:**
   - Create reservation record with `queue_position = current_queue_length + 1`.
   - Publish `ReservationCreated` event to EventBridge.
   - Return reservation confirmation with position in queue.
5. **EventBridge** consumers (Loan Service via Step Functions) listen for `LoanReturned` events.
6. **When book returned:** 
   - Reservation at position 1 is notified.
   - Book is held for that member for 24 hours (TTL in ElastiCache).
   - Reservation status changes to `active`; member can borrow.
   - Remaining reservations shift up; others remain waiting.

### Core Workflow: Fine Calculation

1. **Due date passes** without book return.
2. **Fine Service** runs periodically (or on-demand) to compute overdue fines.
3. **Query** loans where `returned_at IS NULL AND due_date < now()`.
4. **Calculate:** `fine = (now() - due_date) * fine_rate_per_day` (e.g., $0.25/day).
5. **Create Fine record** with computed amount; increment `member.fine_balance`.
6. **Publish `FineGenerated`** event to EventBridge if unpaid.
7. **Member views fines** via API; can pay via integrated payment gateway.
8. **On payment:** Fine marked `paid_at`; `member.fine_balance` reset to 0.

### Multi-Branch Considerations
- Each branch has its own `books` and `loans` data, but catalog search is global.
- Members belong to a primary branch but can borrow from any branch (with possible restrictions).
- `available_copies` is tracked per branch; reserves are branch-specific or global depending on policy.
- EventBridge events include `branchId` for per-branch processing; global events for system-wide notifications.

### Concurrency Handling
- **Optimistic locking** on book rows: `UPDATE books SET available_copies = available_copies - 1 WHERE version = X` prevents race conditions during concurrent borrows.
- **Pessimistic locking** via `SELECT ... FOR UPDATE` in transaction for high-contention scenarios (popular new releases).
- **Idempotency:** Borrow requests with the same idempotency key return the same loan; duplicate returns are no-ops.

### Consistency Model
- **Strong consistency** for: book availability, loan creation, member fine balance (via RDS PostgreSQL transactions).
- **Eventual consistency** for: reservation queue positions, fine notifications, search index (OpenSearch eventually indexes RDS changes via Debezium or periodic re-index).
- **Read-your-writes:** Members always see their own loan/fine state immediately after operation (read from RDS, not stale cache).

### Caching Strategy
- **Cache placement:** ElastiCache Redis in front of RDS for hot data.
- **Cached keys:** Member active loan count (TTL 5 min), Book available copies (TTL 1 min), Book details (TTL 10 min), Search results (TTL 5 min).
- **Invalidation:** Write-through on borrow/return; TTL expiry as fallback; EventBridge events trigger cache updates.
- **Consistency implications:** Availability cache may be stale for < 1 min; acceptable for read-heavy workload; borrow path always hits RDS for strong consistency.

### Asynchronous Processing
- **Queues/Topics:** EventBridge with event buses for `loan-events`, `reservation-events`, `fine-events`.
- **Consumers:** Step Functions workflows, Lambda functions.
- **Retries:** Exponential backoff (max 3 retries); dead-letter queue (SQS) for failed events after retries.
- **Ordering:** Per-book ordering via partition key (`bookId`); per-member ordering via `memberId`.

### Failure Scenarios
| Failure Point | Impact | Mitigation |
|---|---|---|
| RDS primary down | All writes blocked | Multi-AZ failover (< 60s); read replicas serve reads |
| ElastiCache node failure | Cache misses spike | Cluster mode with replica shards; auto-failover |
| OpenSearch cluster red | Search unavailable | Multi-AZ domain; warm standby; fallback to pg_trgm |
| EventBridge throttle | Event loss | DLQ (SQS); retry with backoff; alerting on DLQ depth |
| Lambda timeout | Request failure | Increase timeout; async pattern for long ops; Step Functions for orchestration |
| Network partition | Split-brain | RDS synchronous replication; quorum reads |

### Bottleneck Analysis
- **Popular new releases:** High concurrent borrow attempts; mitigated by ElastiCache connection pooling and RDS row-level locking.
- **Search latency under load:** OpenSearch cluster sizing critical; mitigated by proper sharding and warm/hot architecture.
- **EventBridge consumer lag:** During peak periods, consumer lag can grow; mitigated by scaling Lambda concurrency and increasing parallelism.
- **Fine accumulation:** Members with many overdue books; mitigated by automated reminders and payment plans.

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
- **Application:** Stateless Lambda functions; auto-scale based on invocation rate; provisioned concurrency for cold-start sensitive paths.
- **RDS PostgreSQL:** Read replicas for read-heavy operations (search, member view); primary handles writes. Up to 15 read replicas.
- **OpenSearch:** Scale out by adding nodes; shard by genre or author name range; UltraWarm for older indices.
- **ElastiCache:** Cluster mode for horizontal scaling; hash slots distributed across nodes; up to 500 nodes.
- **EventBridge:** Automatically scales with event volume; no capacity planning needed.

### Load Balancing
- **API Gateway** distributes requests across Lambda instances.
- **RDS** read replicas distributed across availability zones; Route 53 latency-based routing.
- **OpenSearch** shard allocation across cluster nodes; dedicated coordinator nodes.
- **ElastiCache** cluster distributes hash slots; client-side routing via smart clients.

### Fault Tolerance
- **Circuit breakers** around database calls (AWS Lambda Powertools or custom).
- **Graceful degradation:** Cache misses fall back to RDS; search degrades to pg_trgm if OpenSearch unhealthy.
- **Health checks:** Lambda health via CloudWatch; RDS Multi-AZ automatic failover.
- **Database failover:** RDS Multi-AZ with synchronous replication; typically < 60s failover.

### Availability & Disaster Recovery
- **RTO (Recovery Time Objective):** < 15 minutes for failover (RDS Multi-AZ + Route 53 failover).
- **RPO (Recovery Point Objective):** < 5 minutes of data loss tolerance (RDS automated backups + EventBridge log retention).
- **Backups:** RDS daily snapshot + point-in-time recovery (7 days); OpenSearch automated snapshots to S3.
- **Multi-region:** Book catalog replicated to secondary region via EventBridge global endpoints; Route 53 health checks for DNS failover.

### Performance Optimization
- **ElastiCache caching:** Book details, member profiles, active loan lists TTL = 5-10 minutes.
- **OpenSearch warm indices** for frequently searched genres; UltraWarm for cold data.
- **Connection pooling** via RDS Proxy for Lambda functions.
- **Prepared statements** to reduce parse overhead.
- **Query optimization:** Covering indexes, avoiding SELECT *, limiting result sets.

## 9. Security & Data Protection

### Authentication
- **JWT** access tokens with short TTL (15 min) + refresh token flow via Cognito.
- **OAuth2** for Google/GitHub login (optional for member registration).
- **Password hashing** via bcrypt/Argon2 for local accounts (Cognito managed).

### Authorization
- **RBAC** as defined in API design (member, librarian, admin roles).
- **Member-scoped access:** Members can only access their own `loans`, `fines`, `reservations`.
- **Librarian privileges:** Can manage books, view all member data, process overrides.
- **Branch isolation:** Members typically restricted to their home branch's resources.

### Data Encryption
- **In transit:** TLS 1.3 for all external and internal communication (API Gateway, ALB, RDS, ElastiCache, OpenSearch).
- **At rest:** RDS and OpenSearch encryption at rest (AWS KMS managed keys).
- **Sensitive fields:** Member passwords, email addresses never stored in plain text (Cognito handles).

### PII / Sensitive Data
- **Data minimization:** Collect only name, email, phone, address for membership.
- **Masking:** Phone numbers masked in API responses (e.g., +1-555-****-1234).
- **Retention:** Member accounts inactive for 5 years archived; personal data purged per legal requirement.

### Abuse Prevention
- **Rate limiting** per member and per IP (token bucket in ElastiCache via API Gateway usage plans).
- **CAPTCHA** for registration and high-frequency operations.
- **Audit logging** of all borrow/return/reserve actions for fraud detection.

### Audit Logging
- **Event sourcing** via EventBridge: every loan, return, reserve, fine generation event stored.
- **Database triggers** on RDS tables to log changes to `audit_log` table.
- **Immutable log:** Audit events append-only; retained for 1 year minimum in S3 (via Firehose).
- **Correlation IDs** in every request for end-to-end traceability (X-Ray trace ID).

## 10. Observability & Operations

### Metrics
| Metric | Type | Description |
|---|---|---|
| `http_requests_total` | Counter | Total HTTP requests by status code |
| `loan_borrow_duration_seconds` | Histogram | Borrow operation latency |
| `loan_return_duration_seconds` | Histogram | Return operation latency |
| `search_latency_seconds` | Histogram | Catalog search latency |
| `active_loans_total` | Gauge | Current number of active loans |
| `elasticache_cache_hit_ratio` | Gauge | Redis hit rate |
| `eventbridge_produce_latency_ms` | Histogram | EventBridge producer latency |
| `fine_balance_total` | Gauge | Total unpaid fines across members |

### Logging
- **Structured JSON logs** with correlation ID, service name, turnaround time.
- **Log correlation** across services via X-Request-ID header / X-Ray trace ID.
- **Key events logged:** borrow, return, reserve, fine generation, payment, reservation notification.

### Distributed Tracing
- **AWS X-Ray** instrumentation in all Lambda functions.
- **Trace IDs** propagated through EventBridge headers for event-to-service tracing.
- **Visualization** via X-Ray console; identify latency bottlenecks and failure paths.

### Alerting
- **Critical alerts:** RDS connection pool exhaustion, EventBridge rule throttling, search latency P99 > 500ms.
- **Warning alerts:** ElastiCache memory usage > 80%, error rate P99 > 1%, fine balance accumulation rate.
- **Runbooks:** Pre-defined incident response steps for each alert type (stored in Systems Manager Documents).

### Operational Recovery
- **Database recovery:** Restore from latest snapshot + replay WAL; verify data integrity.
- **Cache warm-up:** Pre-load ElastiCache with critical keys on startup; use EventBridge replay to reconstruct state.
- **Search index rebuild:** Re-index from RDS if OpenSearch cluster lost; use snapshot restore.
- **Incident triage:** Check correlation IDs, trace spans, metric thresholds in order.

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale |
|---|---|
| **PostgreSQL + OpenSearch hybrid** | PostgreSQL provides ACID guarantees for relational data (loans, members, fines). OpenSearch provides powerful full-text search that PostgreSQL's `LIKE`/pg_trgm cannot match at scale. |
| **ElastiCache for active loans** | Borrow/return operations are latency-critical; ElastiCache provides sub-millisecond access to member's active loan count and book availability. |
| **EventBridge event bus** | Decouples services (Loan → Reservation → Fine) and provides audit trail; enables reservation notification when book returned without tight coupling. |
| **Reservation queue with position tracking** | Fairness: first-come-first-served for popular books; members know wait time; enables auto-notification on return. |
| **Fine calculation via periodic job** | Simpler than real-time triggers; batch computation every minute avoids per-transaction overhead; acceptable eventual consistency. |
| **Multi-branch with per-branch availability** | Realistic for library systems; members have home branch but can access others; simplifies inventory management per location. |
| **Lambda + Step Functions** | Serverless matches sporadic traffic; Step Functions provides visual workflow orchestration for complex multi-step operations. |

### Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Single-database design (all in PostgreSQL)** | Simpler but limits scalability; full-text search performance degrades with 10M books; search offloaded to OpenSearch. |
| **NoSQL document store (DynamoDB)** | Loses ACID guarantees for loan transactions; complex to model reservations and fines; chosen PostgreSQL for transactional integrity. |
| **Real-time fine calculation (trigger-based)** | Database triggers on due_date change add overhead; periodic job is simpler and avoids edge cases with timezone handling. |
| **No reservations (borrow-while-available only)** | Frustrating user experience for popular books; reservations are core library feature; design includes queue management. |
| **Event sourcing only (no PostgreSQL)** | Loses strong consistency for critical operations (loan creation must be atomic); hybrid approach chosen. |
| **EC2/ECS instead of Lambda** | Higher operational overhead; traffic is sporadic (library hours); Lambda provides better cost efficiency. |

### Bottlenecks & Limitations
- **Popular new releases:** High concurrent borrow attempts; mitigated by ElastiCache connection pooling and RDS row-level locking.
- **Search latency under load:** OpenSearch cluster sizing critical; mitigated by proper sharding and warm/warm+hot architecture.
- **EventBridge consumer lag:** During peak periods, consumer lag can grow; mitigated by scaling Lambda concurrency and increasing parallelism.
- **Fine accumulation:** Members with many overdue books; mitigated by automated reminders and payment plans.

### Future Improvements
- **Fine payment integration:** Stripe/PayPal integration for online fine payments.
- **Mobile app features:** Scan ISBN to borrow, digital library cards, due date notifications.
- **Book club features:** Group reservations, discussion forums, reading progress tracking.
- **Inter-library loan:** Integration with other library systems via standardized APIs (ILS).
- **AI-powered recommendations:** "If you liked this book, you might also like..." based on borrowing history.

---

## Interview Summary

### Core Architectural Decisions
1. **PostgreSQL + OpenSearch hybrid:** Strong consistency for transactions + powerful search. This is the single most important decision enabling both reliable transaction processing and good discoverability.
2. **ElastiCache for active loans:** Critical for sub-100ms borrow/return latency; trade-off of eventual consistency for performance.
3. **EventBridge event bus:** Decouples reservation, fine, and loan workflows; provides audit trail and enables future extensions (analytics, recommendations).
4. **Reservation queue with position tracking:** Fairness mechanism that improves user experience for popular books; adds complexity but is essential for library use case.
5. **Fine calculation via periodic job:** Avoids real-time trigger overhead; acceptable eventual consistency for non-critical financial calculations.

### Biggest Technical Challenges
- **Concurrent borrow of popular books:** Race conditions between availability check and copy decrement; solved with `SELECT ... FOR UPDATE` and optimistic locking.
- **Reservation queue fairness:** Ensuring first-come-first-served while handling branch-specific and global reservations; solved with priority queue in PostgreSQL + EventBridge notification.
- **Fine calculation accuracy:** Handling edge cases (grace periods, different fine rates for member types); solved with configurable fine rates per membership type.
- **Multi-branch consistency:** Ensuring `available_copies` is accurate across branches for global search; solved with per-branch tracking and OpenSearch aggregation.

### Key Trade-offs
- **Search performance vs. transactional consistency:** OpenSearch provides better search but is eventually consistent; search index must be refreshed from RDS changes.
- **Real-time fine accuracy vs. system overhead:** Real-time calculation per return adds latency; periodic job is more efficient but introduces delay between due date and fine appearance.
- **Reservation fairness vs. system complexity:** Queue tracking adds database and EventBridge overhead; simplified design (no reservations) would reduce complexity but degrade user experience for popular books.
- **Multi-branch support vs. data duplication:** Per-branch book tracking increases storage and complexity; global catalog with branch-specific availability would require more complex queries.

### Potential Follow-up Questions
1. How would you handle book reservations across branches? (Answer: per-branch queues with global search showing availability across all branches.)
2. What happens if a member has unpaid fines exceeding their credit limit? (Answer: block further borrows until fines paid or limit adjusted by librarian.)
3. How do you handle lost or damaged books? (Answer: fine based on replacement cost + processing fee; recorded in loan record and fine table.)
4. How would you redesign for a digital-only library (e-books)? (Answer: add license tracking, concurrent user limits per e-book, DRM considerations.)
5. How would you implement overdue notifications to members? (Answer: EventBridge → Step Functions → SNS/SES; scheduled job sends reminders at 3 days, 1 day, and on due date.)