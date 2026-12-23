# System Design Handbook

132 system design questions with approved solutions, following the Generic_format.md template.

## Repository Structure

```
docs/                    # GitHub Pages folder (public site)
├── index.md             # Index of all 132 questions
├── batch-20-completion/ # Q105–Q114
├── batch-21-completion/ # Q115–Q122
└── batch-22-completion/ # Q122

solutions/               # Full solution set (132/132 questions)
├── batch-01-foundations/    # Q1–Q10
├── batch-02-infrastructure/ # Q11–Q20
├── ...                      # Q21–Q104
└── batch-22-completion/     # Q122

Key Files
---------
- `Questions.tsv`   - Original 132-question problem list
- `progress.json`   - Tracking: 132 approved, 0 pending
- `Generic_format.md` - Mandatory template (11 sections + Interview Summary)
- `docs/index.md`   - Generated index linking all solutions

## Quality Checklist (All 132 Solutions)

Each solution includes:
- ✅ All 11 mandatory sections (Problem Understanding through Trade-offs)
- ✅ Two Mermaid diagrams: generic architecture + AWS-specific (real services)
- ✅ Capacity estimation (DAU/MAU, QPS, storage, bandwidth, read/write ratio)
- ✅ API design (endpoints, request/response, auth, pagination, idempotency, errors)
- ✅ Data model (entities, database justification, schema, indexes, partitioning)
- ✅ Deep dive (core workflow, concurrency, consistency, caching, async, failures, bottlenecks)
- ✅ Scalability (horizontal scaling, load balancing, fault tolerance, DR RTO/RPO)
- ✅ Security (auth, authz, encryption, PII, abuse prevention, audit logging)
- ✅ Observability (metrics, logging, tracing, alerting, runbooks)
- ✅ Trade-offs (3-5+ key decisions with alternatives considered and rejected)
- ✅ Explicit rationale for every major design decision
- ✅ No hallucinated metrics — all estimates derived or cited
- ✅ AWS diagram uses real services only (per mapping table)

## GitHub Pages

This repository is configured for GitHub Pages. The site is built from the `main` branch `/docs` folder.

**Live site** (when enabled): `https://rajatguptasde.github.io/system-design-handbook/`

To enable/disable:
1. Go to: `https://github.com/rajatguptasde/system-design-handbook/settings/pages`
2. Under "Source", select `main branch /docs folder` or `None`
3. Click `Save`

## Batches Overview

| Batch | Questions | Focus |
|-------|-----------|-------|
| 01–17 | Q1–Q104 | Foundations through SaaS |
| 18–19 | Q105–Q132 | Remaining / Completion |
| 20 | Q105–Q114 | New solutions (this session) |
| 21 | Q115–Q121 | New solutions (this session) |
| 22 | Q122 | New solution (this session) |
```

