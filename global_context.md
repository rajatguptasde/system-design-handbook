# Global Context - System Design Solutions Generator

## Project Overview
Generate high-quality system design solutions for all 132 questions in Questions.tsv, following the Generic_format.md template with dual diagrams (generic + AWS-specific).

## Source Material Hierarchy
1. **Generic_format.md** - Mandatory template (non-negotiable)
2. **system-design-explainer/docs/NOTES.md** - AWS component mappings, capacity patterns, cross-cutting concepts
3. **grokking-system-design/** - Patterns, cheat sheets, deep dives, company profiles, question walkthroughs
4. **awesome-system-design/** - Solutions (36 structured), fundamentals, patterns, playbook, case studies
5. **system-design-primer/** - Topic summaries, study guide, OOD solutions
6. **system-design/** (karanpratapsingh) - Course chapters, interview problems
7. **system-design-resources/** - Curated links, top-20 questions
8. **awesome-system-design-resources/** - Categorized resource links
9. **Questions.tsv** - The problem list (132 questions)

## Output Structure
```
/Users/rajatgupta/system_design_primer/solutions/
├── progress.json                    # Tracking: question, status, designer_id, reviewer_id, attempts
├── batch-01-foundations/            # First 10 questions
├── batch-02-infrastructure/         # Next 10
├── ...
└── batch-19-final/                  # Final batch
```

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

## Anti-Hallucination Rules
1. Never invent metrics — derive from first principles or cite source
2. Never invent AWS services — use only real services from the mapping table
3. Never claim "infinite scale" — always bound with partitioning strategy
4. Never skip failure analysis — every component must have failure mode + mitigation
5. Never use "magic" consistency — specify exact model (strong/eventual/read-your-writes)
6. Every DB choice needs justification — why this store, why not alternatives
7. Every async boundary needs rationale — why not sync, what happens on failure
8. Capacity math must be shown — not just final numbers

## Current Session Status
- Working sequentially, one question at a time
- Auto-compact enabled at 70% context usage
- Progress tracked in progress.md and progress.json
- Last completed: Question 29 - Design CAP and PACELC Trade-offs for a Product
- 93/132 questions have solution files (70%)
- 39 questions missing solutions: 69, 71, 72, 75, 79, 81, 84-132
- Next to work on: Question 69 - Design a Message Queue
- Session paused per user request