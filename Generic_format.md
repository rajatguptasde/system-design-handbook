# System Design: [Problem Name]

## 1. Problem Understanding
- **Problem Statement:** Summarize what needs to be designed and the problem it solves.
- **Clarifying Questions:** Resolve ambiguity around users, workflows, scale and constraints.
- **Scope & Assumptions:** Define what is included and explicitly exclude unnecessary features.
- **Actors / User Roles:** Identify the users or external systems interacting with the platform.

## 2. Requirements
- **Functional Requirements (FR):** List the core features and capabilities the system must support.
- **Non-Functional Requirements (NFR):** Define availability, latency, scalability, consistency, durability and reliability expectations.
- **Out of Scope:** List features that will not be addressed in this design.

## 3. Capacity Estimation
- **User / Traffic Estimation:** Estimate DAU, MAU, concurrent users, RPS and peak traffic.
- **Read / Write Ratio:** Estimate read and write distribution.
- **Storage Estimation:** Calculate daily data growth and total storage requirements.
- **Bandwidth Estimation:** Estimate ingress and egress bandwidth where relevant.
- **Key Observations:** Highlight estimates that influence architectural decisions.

## 4. API Design
- **API Endpoints:** Define the primary REST/gRPC endpoints and their responsibilities.
- **Request / Response:** Provide representative request and response payloads.
- **Authentication / Authorization (Optional):** Define identity verification and access permissions if required.
- **Pagination / Filtering (Optional):** Define pagination, sorting and filtering where applicable.
- **Idempotency (Optional):** Explain duplicate-request handling for operations with side effects.
- **Error Handling:** Define important error codes, validation failures and retryable errors.

## 5. Data Model & Database Design
- **Core Entities:** Identify the main business entities and their relationships.
- **Database Selection:** Justify SQL, NoSQL, search index, object storage or other storage choices.
- **Schema Design:** Define tables, documents, primary keys, partition keys and important fields.
- **Indexing Strategy:** Identify indexes based on expected query patterns.
- **Partitioning / Sharding (Optional):** Explain data distribution when a single database is insufficient.
- **Data Lifecycle (Optional):** Define retention, archival, expiration and deletion policies.

## 6. High-Level Architecture
- **Architecture Diagram:** Show clients, services, databases, caches, queues and external dependencies.
- **Component Responsibilities:** Explain the responsibility and ownership of each component.
- **Communication Patterns:** Explain synchronous and asynchronous interactions.
- **Request / Data Flow:** Walk through the important end-to-end workflows.
- **Technology Choices:** Justify major technology selections based on requirements.

## 7. Deep Dives & Critical Workflows
- **Core Workflow Deep Dive:** Explain the most important business workflow step by step.
- **Concurrency Handling (Optional):** Explain how simultaneous operations and conflicting updates are handled.
- **Consistency Model:** Define strong or eventual consistency guarantees for critical operations.
- **Caching Strategy (Optional):** Explain cache placement, TTL, invalidation and consistency implications.
- **Asynchronous Processing (Optional):** Cover queues, consumers, retries, dead-letter queues and ordering.
- **Failure Scenarios:** Identify critical failure points and explain recovery mechanisms.
- **Bottleneck Analysis:** Identify likely hotspots and possible solutions.

## 8. Scalability, Reliability & Performance
- **Horizontal Scaling:** Explain how application and data layers scale with traffic.
- **Load Balancing:** Explain traffic distribution and overload handling.
- **Fault Tolerance:** Cover redundancy, failover and graceful degradation.
- **Availability & Disaster Recovery (Optional):** Define RTO, RPO, backup and multi-region strategy where relevant.
- **Performance Optimization:** Address latency, throughput and resource utilization.

## 9. Security & Data Protection
- **Authentication (Optional):** Explain identity verification if the system requires it.
- **Authorization (Optional):** Define resource-level and role-based access control where applicable.
- **Data Encryption (Optional):** Cover encryption in transit and at rest where sensitive data exists.
- **PII / Sensitive Data (Optional):** Explain data minimization, masking, retention and access restrictions where applicable.
- **Abuse Prevention (Optional):** Consider rate limiting, spam, bots and malicious requests.
- **Audit Logging (Optional):** Track sensitive operations and administrative actions where required.

## 10. Observability & Operations
- **Metrics:** Define business and infrastructure metrics that indicate system health.
- **Logging:** Explain structured logging and correlation IDs.
- **Distributed Tracing (Optional):** Trace requests across services to identify latency and failures.
- **Alerting:** Define actionable alerts for critical failures and SLO violations.
- **Operational Recovery:** Explain how engineers diagnose and recover from common incidents.

## 11. Trade-offs & Design Decisions
- **Key Design Decisions:** Summarize important architectural choices and their rationale.
- **Alternatives Considered:** Explain viable alternatives and why they were not selected.
- **Bottlenecks & Limitations:** Acknowledge weaknesses and potential scaling challenges.
- **Future Improvements:** Explain how the design can evolve as requirements and scale change.

---

## Optional Specialized Deep Dives
*Include only the topics relevant to the problem. Skip everything else.*

- **Multi-tenancy:** Tenant isolation, quotas and data boundaries.
- **Geo-distribution:** Regional routing, replication and data residency.
- **Search & Discovery:** Indexing, ranking, autocomplete and search consistency.
- **Recommendation Engine:** Candidate generation, ranking and personalization.
- **Real-time Communication:** WebSockets, SSE, streaming and push delivery.
- **Media Processing:** Uploads, transcoding, compression and CDN delivery.
- **Geospatial Processing:** Location indexing, proximity queries and spatial partitioning.
- **Payment & Financial Integrity:** Ledgers, idempotency, reconciliation and transaction consistency.
- **Workflow / State Machine:** States, transitions, retries and invalid transitions.
- **Event Sourcing / CDC:** Event history, replay and change propagation.
- **ML / AI Components:** Inference, model lifecycle, evaluation and fallback.
- **Compliance & Governance:** Regulatory requirements, audit and data governance.
- **Cost Optimization:** Infrastructure costs and opportunities for optimization.
- **Deployment & Rollback:** Deployment strategy, backward compatibility and rollback.

## Interview Summary
- **Core Architectural Decisions:** Summarize the 3–5 most important decisions.
- **Biggest Technical Challenges:** Identify the hardest engineering problems.
- **Key Trade-offs:** State what was sacrificed and why.
- **Potential Follow-up Questions:** List areas an interviewer could explore further.