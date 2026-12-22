# Multi-Agent System Design Solution Generator

## Purpose
Coordinate parallel agents to produce high-quality system design solutions for all 132 questions in `Questions.tsv`, following the `Generic_format.md` template with dual diagrams (generic + AWS-specific).

---

## Agent Roles

### 1. Designer Agent (Primary)
**Responsibility**: Create the initial system design solution
- Read `Generic_format.md` as the mandatory template
- Read relevant source material from cloned repos (grokking-system-design, awesome-system-design, system-design-primer, system-design-explainer)
- Produce a complete markdown solution following all 11 sections + optional deep dives
- Include **two Mermaid diagrams minimum**:
  - **Generic Architecture Diagram** (technology-agnostic)
  - **AWS-Specific Diagram** (using Lambda, SQS, S3, DynamoDB, API Gateway, CloudFront, ElastiCache, RDS, Aurora, EventBridge, Step Functions, etc.)
- Provide explicit rationale for every major design decision
- No hallucination — every claim must trace to source material or first-principles reasoning

### 2. Reviewer Agent (Secondary)
**Responsibility**: Quality gate before finalization
- Verify template compliance (all 11 sections present)
- Check diagram validity (Mermaid syntax, AWS service accuracy)
- Validate technical accuracy against source material
- Check for: missing capacity math, unjustified DB choices, hand-wavy scaling claims, missing failure modes
- Ensure rationale is explicit for: DB selection, consistency model, caching strategy, partitioning scheme, async boundaries
- Flag any hallucinated metrics, non-existent AWS services, or logical contradictions
- Return: **APPROVED** or **REVISIONS REQUIRED** with specific feedback

### 3. Coordinator (This Session)
**Responsibility**: 
- Batch questions into groups of 5-10
- Launch Designer + Reviewer pairs in parallel
- Track progress in `solutions/progress.json`
- Aggregate completed solutions
- Handle retries for rejected designs

---

## Workflow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Coordinator │────▶│  Designer   │────▶│  Reviewer   │
│  (batches)   │     │  (creates)  │     │  (validates)│
└─────────────┘     └─────────────┘     └─────────────┘
                           ▲                  │
                           │                  ▼
                    ┌─────────────┐     ┌─────────────┐
                    │  Sources    │     │  Decision   │
                    │  (repos)    │     │  APPROVE/   │
                    └─────────────┘     │  REVISE     │
                                        └─────────────┘
```

---

## Source Material Hierarchy (Priority Order)

1. **Generic_format.md** — Mandatory template (non-negotiable)
2. **system-design-explainer/docs/NOTES.md** — AWS component mappings, capacity patterns, cross-cutting concepts
3. **grokking-system-design/** — Patterns, cheat sheets, deep dives, company profiles, question walkthroughs
4. **awesome-system-design/** — Solutions (36 structured), fundamentals, patterns, playbook, case studies
5. **system-design-primer/** — Topic summaries, study guide, OOD solutions
6. **system-design/** (karanpratapsingh) — Course chapters, interview problems
7. **system-design-resources/** — Curated links, top-20 questions
8. **awesome-system-design-resources/** — Categorized resource links
9. **Questions.tsv** — The problem list (132 questions)

---

## Output Structure

```
/Users/rajatgupta/system_design_primer/solutions/
├── progress.json                    # Tracking: question, status, designer_id, reviewer_id, attempts
├── batch-01-foundations/            # First 10 questions
│   ├── 01-design-a-push-notification-platform.md
│   ├── 02-design-an-api-rate-limiter-library.md
│   └── ...
├── batch-02-infrastructure/         # Next 10
│   └── ...
└── ...
```

---

## Diagram Standards

### Generic Diagram (Mermaid)
```mermaid
graph TB
    Client[Client] --> LB[Load Balancer]
    LB --> API[API Gateway]
    API --> SVC[Service Layer]
    SVC --> Cache[(Cache)]
    SVC --> DB[(Database)]
    SVC --> Queue[Message Queue]
    Queue --> Worker[Async Workers]
```

### AWS Diagram (Mermaid) — Use actual AWS service icons/names
```mermaid
graph TB
    Client[Client] --> Route53[Route 53]
    Route53 --> CloudFront[CloudFront CDN]
    CloudFront --> ALB[Application Load Balancer]
    ALB --> APIGW[API Gateway]
    APIGW --> Lambda[Lambda Functions]
    Lambda --> ElastiCache[(ElastiCache Redis)]
    Lambda --> DynamoDB[(DynamoDB)]
    Lambda --> SQS[SQS Queue]
    SQS --> LambdaWorker[Lambda Workers]
    Lambda --> S3[(S3)]
    Lambda --> EventBridge[EventBridge]
    EventBridge --> StepFn[Step Functions]
```

**AWS Service Mapping Reference** (from system-design-explainer):
- Load Balancer → ALB / NLB
- API Gateway → API Gateway (REST/HTTP/WebSocket)
- Compute → Lambda / ECS Fargate / EC2 Auto Scaling
- Cache → ElastiCache (Redis/Memcached)
- SQL Database → RDS (PostgreSQL/MySQL) / Aurora
- NoSQL → DynamoDB / DocumentDB / Keyspaces
- Object Storage → S3
- Message Queue → SQS / SNS / EventBridge
- Stream Processing → Kinesis / MSK (Kafka)
- Search → OpenSearch
- CDN → CloudFront
- DNS → Route 53
- Auth → Cognito / IAM
- Monitoring → CloudWatch / X-Ray
- Secrets → Secrets Manager / Parameter Store
- Workflow → Step Functions

---

## Quality Checklist (Reviewer Must Verify)

- [ ] All 11 mandatory sections present and non-empty
- [ ] Capacity estimation includes: DAU/MAU, QPS, storage/day, bandwidth, read/write ratio
- [ ] API design shows: endpoints, request/response, auth, pagination, idempotency, errors
- [ ] Data model: entities, store choice justification, schema, indexes, partitioning strategy
- [ ] Two diagrams: generic + AWS (valid Mermaid, accurate services)
- [ ] Deep dive covers: core workflow, concurrency, consistency, caching, async, failures, bottlenecks
- [ ] Scalability: horizontal scaling, load balancing, fault tolerance, DR (RTO/RPO)
- [ ] Security: auth, authz, encryption, PII, abuse prevention, audit logging
- [ ] Observability: metrics, logging, tracing, alerting, runbooks
- [ ] Trade-offs: 3-5 key decisions with alternatives considered and rejected
- [ ] Rationale explicit for: every DB choice, consistency model, cache strategy, partition key, async boundary
- [ ] No hallucinated numbers — all estimates derived or cited
- [ ] AWS diagram uses real services, not generic boxes

---

## Batch Plan (132 Questions → ~14 Batches of 10)

| Batch | Theme | Questions (approx) |
|-------|-------|-------------------|
| 01 | Foundations & Building Blocks | Push Notification, Rate Limiter, Idempotency, Collaborative Editor, Distributed Lock, Ticketing, Backpressure, Polling, Backup/Restore, Leaderboard |
| 02 | Core Infrastructure | Malware Scanner, Circuit Breaker, Thread-Safe Cache, Thread Pool, Transactional Outbox, Distributed Tracing, File System API, Seat Reservation, Geospatial Search, Schema Registry |
| 03 | Communication & Email | Email Service, Payment State Machine, Calendar Scheduling, Web Crawler, Alerting/On-Call, Serverless Functions, LMS, Leader Election, CAP/PACELC, Distributed Counter |
| 04 | Registry & Migration | Package Registry, Data Migration, Parking Lot Reservations, Retry/Backoff, In-Memory Search, Service Discovery, Cache Invalidation, Config Store, Cron Scheduler, Tenant Partitioning |
| 05 | SLOs & Export | SLOs/Error Budgets, Bulk Export, Ride Dispatch, Search Indexing, Smart Home IoT, Exactly-Once, Multi-Region Active-Active, Global ID, Connection Pool, Recommendation Platform |
| 06 | Notification & Tasks | Plugin Notifications, Durable Task Scheduler, URL Preview, Token Bucket, Local Event Bus, Distributed Build, Workflow Orchestration, Fleet Tracking, Consistent Hashing, DR for Stateful |
| 07 | Quorum & Caching | Quorum Reads/Writes, Multi-Level Cache, Pub/Sub Broker, Video Streaming, E-commerce Marketplace, Feature Flags, Real-Time Analytics, News Feed, Message Queue, Config Management |
| 08 | Food & Search | Food Delivery, Web Search, Ride Sharing, CDC Pipeline, Payment Gateway, Centralized Logging, Shopping Cart, Multi-Tenant SaaS, YouTube, Live Streaming |
| 09 | Identity & Orders | IAM, Order Management, Event-Driven Platform, Netflix, Music Streaming, Instagram, Data Lake Ingestion, Metrics Monitoring, Airline Reservation, Google Photos |
| 10 | Tickets & Experiments | Ticket Booking, A/B Testing, Event Streaming, Fraud Detection, Banking Ledger, Search Autocomplete, Secrets Management, API Gateway, Digital Wallet, Subscription Billing |
| 11 | Storage & Inventory | Google Drive/Dropbox, Inventory Management, Notification Delivery, Parking Lot, Rate Limiter, Workflow Engine, Todo API, Distributed Task Executor, Chat/Messaging, Library Management |
| 12 | Upload & Shortener | File Upload, URL Shortener, In-Memory KV Store, Payment Processing, Concurrent LRU Cache, Global Rate Limiting, Ride-Hailing Dispatch, Elevator Controller, Distributed Job Scheduler, Distributed Cache |
| 13 | Global & Duplicates | Global Multi-Region Feed, Distributed Transaction/Saga, Distributed Cache, Rate Limiter, Notification Service |
| 14 | Remaining | Any remaining/unfinished |

---

## Launch Commands

```bash
# Designer agent prompt template
DESIGNER_PROMPT="
Read Generic_format.md as your mandatory template.
Read relevant sections from: grokking-system-design, awesome-system-design, system-design-primer, system-design-explainer/docs/NOTES.md
Create a complete system design for: [QUESTION]
Output to: solutions/batch-XX/[slug].md
Include: all 11 sections, capacity math, 2 Mermaid diagrams (generic + AWS), explicit rationale for every major decision.
No hallucination. Every claim traces to source or first principles.
"

# Reviewer agent prompt template  
REVIEWER_PROMPT="
Review the solution at: solutions/batch-XX/[slug].md
Verify against Generic_format.md and quality checklist in AGENTS.md.
Check: template compliance, diagram validity, technical accuracy, rationale completeness, no hallucination.
Return: APPROVED or REVISIONS REQUIRED with specific feedback.
"
```

---

## Progress Tracking (progress.json schema)

```json
{
  "batch": "batch-01-foundations",
  "questions": [
    {
      "id": 1,
      "question": "Design a Push Notification Platform",
      "slug": "01-design-a-push-notification-platform",
      "status": "pending|designing|reviewing|approved|rejected",
      "designer_agent_id": "",
      "reviewer_agent_id": "",
      "attempts": 0,
      "feedback": ""
    }
  ]
}
```

---

## Anti-Hallucination Rules

1. **Never invent metrics** — derive from first principles or cite source
2. **Never invent AWS services** — use only real services from the mapping table
3. **Never claim "infinite scale"** — always bound with partitioning strategy
4. **Never skip failure analysis** — every component must have failure mode + mitigation
5. **Never use "magic" consistency** — specify exact model (strong/eventual/read-your-writes)
6. **Every DB choice needs justification** — why this store, why not alternatives
7. **Every async boundary needs rationale** — why not sync, what happens on failure
8. **Capacity math must be shown** — not just final numbers

---

## Completion Criteria

A solution is **DONE** when:
- Reviewer returns APPROVED
- File exists at `solutions/batch-XX/[slug].md`
- Both diagrams render valid Mermaid
- All 11 sections + interview summary populated
- Progress.json updated to "approved"