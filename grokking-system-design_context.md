# Repository context guide: `grokking-system-design`

Inspected on 2026-12-05. This guide describes the cloned repository at
`/Users/rajatgupta/system_design_primer/grokking-system-design`; it does not
modify that clone.

## Purpose and shape

This is DesignGurus.io's free, Markdown-based companion to the original
*Grokking the System Design Interview* course. Its central teaching method is
to learn reusable distributed-systems patterns and apply them to unfamiliar
design prompts, rather than memorize a fixed set of answers. It is an interview
study library, not an application or software package.

The six main collections contain 30 patterns, 59 design walkthroughs plus a
practice-only question bank, 19 system deep dives, 35 cheat sheets, 122
company-specific interview profiles, and 8 study roadmaps. Most content pages
start with a one-sentence blockquote summary. That convention is important:
`llms.txt` says it indexes those summaries, and `CONTRIBUTING.md` calls them
part of the required page format. Pages cross-link one another to make a
learning progression: reference sheets explain decisions, pattern pages
explain mechanisms, question pages apply them, deep dives show real systems,
company profiles tailor practice, and roadmaps sequence the work.

## Tracked inventory and substantive contents

There are 300 tracked files; all tracked paths were present and readable.
Inventory below covers every tracked directory and file. Paths are relative to
the repository unless the full path is stated.

### Root-level reference and policy files

- `README.md` is the main guide and table of contents. It introduces the
  pattern-based approach, presents a seven-step 45-minute interview framework,
  points readers to high-priority pages, catalogs the collections, links to
  companion resources and courses, and explains the repository's purpose and
  license. It also documents an official downloadable PDF containing selected
  cheat sheets and study plans.
- `glossary.md` defines common vocabulary in concise terms and links terms to
  the relevant pattern or cheat sheet.
- `resources.md` curates DesignGurus courses, related free GitHub guides,
  articles, blogs, videos, newsletters, and companion materials. It labels
  some course comparisons/reviews as affiliated rather than independent.
- `llms.txt` is a 75 KB plain-text/Markdown-style content index for AI
  assistants. It has sections for starting points, cheat sheets, patterns,
  questions, deep dives, roadmaps, company guides, reference material, related
  repositories, and optional courses. Entries link to pages and repeat their
  one-line summaries; it is a navigation/index file, not a separate body of
  lessons.
- `CONTRIBUTING.md` sets originality and concise, vendor-neutral writing
  expectations; explains how to add patterns and question walkthroughs; states
  the summary-blockquote, relative-link, Mermaid/ASCII, and campaign-parameter
  conventions; and asks contributors to submit focused pull requests.
- `CODE_OF_CONDUCT.md` is Contributor Covenant v2.0-based community policy,
  with expected behavior, enforcement levels, scope, and private reporting
  contact.
- `SECURITY.md` says this is documentation rather than deployable software,
  identifies malicious links, workflow problems, and exposed sensitive data
  as reportable issues, and requests private vulnerability reporting instead
  of public issues.
- `LICENSE` is the complete Creative Commons Attribution 4.0 International
  legal text.
- `NOTICE.md` explains that CC BY 4.0 applies to the free repository content,
  gives recommended attribution, and excludes paid course materials and
  DesignGurus/Grokking names and logos.
- `.gitignore` excludes OS/editor clutter and prospective generated/build
  folders such as `node_modules`, `dist`, and `build`.
- `.gitattributes` normalizes text line endings to LF.

### `.github/`: collaboration and automation

- `ISSUE_TEMPLATE/content-error.md` prompts for the affected page, the
  inaccurate/broken/outdated material, and a suggested correction.
- `ISSUE_TEMPLATE/request-a-topic.md` gathers a proposed question, pattern, or
  deep dive, its relevance, where it belongs, and optional references.
- `ISSUE_TEMPLATE/config.yml` allows blank issues and directs questions and
  voting for future topics to GitHub Discussions.
- `pull_request_template.md` asks for a summary and checks the content
  templates, required title/summary, house style, relative links, campaign
  parameters, and relevant README index.
- `workflows/links.yml` runs Lychee on pushes to `main`, pull requests, manual
  triggers, and a weekly schedule. Internal Markdown links are checked offline
  on pushes and PRs; external links are checked only on weekly/manual runs and
  do not fail the workflow.
- `social-preview.png` is a 1280×640 dark promotional banner reading
  “Grokking System Design,” with a subtitle about patterns, questions, cheat
  sheets, and company guides and an attribution to DesignGurus.io.

### `patterns/`: reusable mechanisms

The 30 short pattern guides generally cover what a mechanism is, when to use
it, how it works, trade-offs, variants, interview discussion, and further
reading. `README.md` is a categorized guide to the collection: it recommends
five starting patterns, routes readers by problem, connects patterns to
cheat-sheet decisions and end-to-end questions, and gives contribution
instructions. `_template.md` fixes the standard pattern-page structure.

The individual files and their focus:

- `api-gateway.md` — a unified entry point for routing, authentication, rate
  limiting, and other cross-cutting work.
- `backpressure.md` — bounded flow control when consumers cannot keep up.
- `batch-vs-stream-processing.md` — scheduled computation over bounded data
  versus continuous processing of events.
- `bloom-filters.md` — compact probabilistic membership checks with possible
  false positives.
- `caching.md` — cache placement, cache-aside and write strategies, sizing,
  eviction, invalidation, stampedes, and staleness budgets.
- `cap-theorem.md` — consistency/availability trade-offs during partitions.
- `cdn.md` — edge caching to reduce user latency and origin load.
- `checksums.md` — fingerprints for detecting data corruption.
- `circuit-breaker.md` — fail-fast handling of unhealthy downstream
  dependencies to limit cascading failures.
- `consistency-models.md` — guarantees about what reads may return under
  concurrent writes and replication.
- `consistent-hashing.md` — distributing keys while minimizing remapping as
  nodes change.
- `database-indexing.md` — index structures and their lookup/write costs.
- `distributed-locking.md` — coordinating mutual exclusion across machines.
- `distributed-transactions.md` — cross-service correctness, comparing
  two-phase commit with sagas.
- `event-sourcing-cqrs.md` — event logs as source of truth and separately
  shaped read models.
- `gossip-protocol.md` — decentralized membership and health dissemination.
- `heartbeats.md` — liveness signals and failure detection.
- `idempotency.md` — safe retry semantics that avoid duplicate effects.
- `leader-election.md` — choosing and replacing a node responsible for work.
- `load-balancing.md` — distributing traffic and removing failed backends.
- `logical-clocks.md` — Lamport and vector clocks for causal ordering without
  relying on synchronized wall clocks.
- `long-polling-websockets-sse.md` — comparing three server-to-client
  real-time delivery approaches.
- `message-queues.md` — buffering and decoupling producers from consumers.
- `outbox-pattern.md` — reliably publishing events alongside database
  transactions.
- `proxies.md` — intermediary routing, security, caching, and topology hiding.
- `quorum.md` — replica acknowledgement thresholds for reads and writes.
- `rate-limiting.md` — protecting services by capping request rates.
- `replication.md` — copies for availability and read scaling.
- `sharding-partitioning.md` — horizontal data division and shard-key
  consequences.
- `write-ahead-log.md` — append-before-apply durability and crash recovery.

### `questions/`: applied design walkthroughs

The 59 system-design walkthroughs use a consistent interview frame:
requirements, rough estimates, API, data model, high-level architecture, a
chosen deep dive, and bottlenecks/trade-offs. Many include Mermaid/ASCII
diagrams, specific assumptions and numbers, related patterns, and “Go deeper”
links. These are deliberately approach-level solutions, not full course
transcripts. `README.md` catalogs questions by difficulty, theme, and related
course material; `_template.md` provides the seven-part solution skeleton and
link conventions. `practice-bank.md` contains prompts without solutions for
self-testing.

Grouped by the principal system problem:

- **Core web and platform services:** `design-tinyurl.md` develops unique
  aliases, key generation, cache-heavy redirects, and 301/302 trade-offs;
  `design-rate-limiter.md` handles distributed request quotas;
  `design-unique-id-generator.md` covers globally unique, sortable IDs;
  `design-api-gateway.md` covers a shared routing/authentication layer;
  `design-distributed-cache.md` explores a sharded in-memory key-value
  service; `design-typeahead-autocomplete.md` addresses low-latency ranked
  prefix suggestions; `design-amazon-lambda.md` covers serverless execution;
  `design-code-deployment-system.md` handles safe binary rollout;
  `design-code-judging-system.md` covers queued, sandboxed code execution;
  `design-amazon-s3.md` covers durable, highly available object storage;
  `design-distributed-job-scheduler.md` considers reliable scheduled work;
  `design-distributed-message-queue.md` builds a durable ordered queue; and
  `design-reminder-alert-system.md` handles large-scale scheduled delivery.
- **Social, messaging, and collaboration:** `design-instagram.md` covers
  photo uploads and feeds; `design-twitter.md` timelines and fan-out;
  `design-whatsapp.md` one-to-one/group messaging and presence;
  `design-discord.md` communities, messaging, presence, and voice;
  `design-reddit.md` posts, nested comments, votes, and ranking;
  `design-people-you-may-know.md` graph-based suggestions;
  `design-linkedin-connections.md` a professional social graph;
  `design-collaborative-whiteboard.md` real-time shared canvas editing;
  `design-google-docs.md` concurrent document editing;
  `design-live-comment-streaming.md` high-volume live-comment fan-out;
  `design-notification-system.md` reliable multi-channel notification
  delivery; and `design-amazon-shopping-cart.md` persistent cross-device carts.
- **Commerce, booking, payments, and logistics:** `design-airbnb.md` listing
  search and non-overlapping reservations; `design-food-delivery.md`
  coordination among customers, restaurants, and couriers;
  `design-hotel-reservation.md` inventory across dates without double-booking;
  `design-ticketmaster.md` seat holds and sale spikes;
  `design-flash-sale-system.md` inventory correctness under bursts;
  `design-payment-system.md` idempotent money movement and transaction
  records; `design-stock-exchange.md` fair, low-latency order matching;
  `design-google-ads.md` ad selection, click accounting, and billing;
  `design-ad-click-aggregator.md` streaming event aggregation;
  `design-uber.md` location-aware rider/driver matching; and
  `design-proximity-service.md` nearby-business search.
- **Media, search, data, and observability:** `design-netflix.md` video
  ingest/encoding/streaming and recommendations; `design-youtube.md` video
  uploads, processing, storage, and global streaming;
  `design-youtube-likes-counter.md` write-heavy distributed counters;
  `design-dropbox.md` chunked file storage and device synchronization;
  `design-web-crawler.md` crawl frontier, fetching, and deduplication;
  `design-google-search.md` crawling, indexing, and ranked retrieval;
  `design-google-news.md` story clustering, ranking, and feeds;
  `design-gmail.md` mail storage, search, and organization;
  `design-google-calendar.md` recurrence, invitations, reminders, and
  availability; `design-metrics-monitoring.md` time-series ingest, querying,
  and alerts; `design-recommendation-system.md` candidate generation and
  ranking; `design-gaming-leaderboard.md` frequently updated global ranks;
  `design-google-maps.md` tiles, routing, and ETAs; and `design-zoom.md`
  worldwide low-latency multiparty video.
- **AI and ML infrastructure:** `design-rag-pipeline.md` separates document
  ingestion from retrieval and grounded generation; `design-semantic-search.md`
  covers embeddings and approximate nearest-neighbor retrieval;
  `design-chatgpt.md` models low-latency streamed LLM responses;
  `design-llm-inference-platform.md` covers GPU serving, batching, KV cache,
  and cost; `design-llm-gateway.md` covers provider routing, quotas, failover,
  and metering; `design-model-evaluation-pipeline.md` runs benchmarks and
  release gates; `design-ai-agent-orchestration.md` handles durable agent
  loops, tools, and budgets; `design-code-assistant.md` covers
  repository-grounded, keystroke-speed completions; and
  `design-gpu-cluster-scheduler.md` handles accelerator placement,
  gang scheduling, and preemption.

### `cheat-sheets/`: concise recall and decisions

The 35 pages are designed as interview quick references rather than long
tutorials. `README.md` recommends a starting sequence, indexes sheets by
decision, distinguishes interview advice from technology comparisons, and
explains how sheets relate to patterns and questions. It also links to an
offline PDF release containing a subset of sheets and plans.

- **Interview performance:** `interview-framework.md` allocates time across
  the seven interview steps; `system-design-in-one-page.md` condenses
  framework, patterns, and numbers; `non-functional-requirements.md` lists
  qualities and constraints; `communication-tips.md` covers narration;
  `common-mistakes.md` identifies avoidable failures;
  `senior-vs-staff-expectations.md` distinguishes level signals; and
  `mock-interview-walkthrough.md` contrasts no-hire and hire responses.
- **Estimation/reference:** `estimation.md` gives capacity-estimation
  assumptions and techniques; `latency-numbers.md` compares latency scales;
  `core-components.md` is a building-block reference; and `flashcards.md` is a
  429-line Q&A recall deck. Its sections cover performance, reliability,
  consistency, load balancing, caching, databases, replication, sharding,
  messaging, transactions, APIs, real-time delivery, rate limits, coordination,
  durability, landmark systems, design-problem shapes, numbers, and interview
  performance.
- **Storage and scaling choices:** `sql-vs-nosql.md`,
  `postgres-vs-dynamodb-vs-cassandra.md`, `dynamodb-vs-mongodb.md`,
  `redis-vs-memcached.md`, `b-tree-vs-lsm-tree.md`,
  `object-vs-block-vs-file-storage.md`, `sharding-strategies.md`,
  `horizontal-vs-vertical-scaling.md`, and
  `monolith-vs-microservices.md` compare data models, engines, storage,
  partitioning, scale-out, and deployment boundaries.
- **Caching, messaging, and traffic choices:** `caching-strategies.md`
  compares cache/database consistency strategies; `push-vs-pull-feeds.md`
  weighs fan-out timing; `rate-limiting-algorithms.md` compares quota
  algorithms; `kafka-vs-rabbitmq-vs-sqs.md` compares queue/broker/log choices;
  `kafka-vs-kinesis-vs-pubsub.md` compares stream services; and
  `websockets-vs-sse-vs-long-polling.md` chooses real-time transports.
- **Network/API/cloud choices:** `api-gateway-vs-load-balancer-vs-reverse-proxy.md`
  distinguishes front-door roles; `l4-vs-l7-load-balancing.md` compares
  balancing layers; `rest-vs-grpc-vs-graphql.md` chooses API style;
  `aws-vs-gcp-vs-azure.md` translates cloud service equivalents; and
  `sessions-vs-jwt-vs-oauth.md` clarifies identity/session mechanisms and
  revocation trade-offs.
- **Correctness and coordination:** `strong-vs-eventual-consistency.md`
  frames staleness choices; `optimistic-vs-pessimistic-locking.md` compares
  concurrency control; `two-phase-commit-vs-saga.md` compares cross-service
  transaction strategies; and `trade-offs.md` gives short decision rules for
  common X-versus-Y questions.

### `deep-dives/`: case studies of real systems

`README.md` groups 19 landmark systems, explains how they instantiate
patterns, suggests a reading order, and provides contribution guidance.
`_template.md` asks for the system's purpose, problem, key ideas, notable
techniques, trade-offs, and further reading. The pages are plain-language
summaries, not source papers or implementation code:

- `aurora-cloud-native-database.md` — cloud relational storage that replicates
  a redo log rather than database pages.
- `bigtable-wide-column-store.md` — Google's row-key-oriented wide-column
  storage model.
- `borg-kubernetes.md` — datacenter-wide scheduling and the evolution toward
  Kubernetes.
- `cassandra-wide-column-db.md` — leaderless peer database and its
  availability/consistency model.
- `chubby-distributed-locking.md` — Paxos-backed coordination service.
- `dynamo-key-value-store.md` — availability-oriented key-value design with
  eventual reconciliation and multiple versions.
- `dynamodb-managed-nosql.md` — managed NoSQL with predictable scale and
  reduced operational knobs.
- `elasticsearch-lucene.md` — inverted indexes and distributed full-text
  search.
- `flink-stream-processing.md` — stateful stream processing, recovery, and
  exactly-once state.
- `gfs-distributed-file-system.md` — large-file storage on failure-prone
  commodity machines.
- `hdfs-file-storage.md` — master metadata and replicated immutable file
  blocks.
- `hnsw-vector-search.md` — approximate nearest-neighbor graph search.
- `kafka-distributed-messaging.md` — durable partitioned logs and replay.
- `mapreduce-batch-processing.md` — fault-tolerant distributed batch jobs.
- `memcached-at-facebook.md` — large-scale look-aside caching and refill
  coordination.
- `raft-consensus.md` — leader election, log replication, and safety.
- `redis-internals.md` — single-threaded in-memory data structures and
  persistence.
- `spanner-global-sql.md` — global consistency using bounded physical-clock
  uncertainty.
- `zookeeper-coordination.md` — ordered replicated coordination state.

### `companies/`: interview-specific profiles

`README.md` is a sector-organized index, gives a four-step way to use the
profiles, summarizes distinctive interview lenses, and warns that company
loops change and candidates should report updates. Every company page follows
the same compact structure: how the round tends to run, candidate-reported
signature questions, interviewer probes, patterns/questions to prepare, and
links to a full company guide and engineering-level expectations. Profiles
are prep heuristics, not guarantees about any individual interview.

The index groups the profiles into AI labs/infrastructure, big tech, consumer
and commerce, fintech/quantitative finance, developer tools/enterprise, and
defense/frontier technology. Across these, topics range from GPU scheduling,
inference cost, and retrieval permissions to stream fan-out, multi-tenancy,
money movement, ultra-low-latency trading, edge/offline operation, and
vehicle/robot safety. Examples called out in the index include Cursor's
per-keystroke latency and cancellation, Stripe's API-contract and idempotency
emphasis, Bloomberg's persistent trade-off probing, ServiceNow's
customer-customization/upgrade constraints, and Waymo's safety-critical
on-vehicle and fleet simulation design. The index's descriptions are the
most efficient way to distinguish the individual profile focus; the profile
body then supplies prompts, probes, and linked practice.

Complete company-page inventory (filenames are kebab-case, with `.md`):

- **A–G:** `adobe`, `affirm`, `airbnb`, `airtable`, `amd`, `anduril`,
  `anthropic`, `apple`, `atlassian`, `block-square`, `bloomberg`,
  `booking-com`, `boston-dynamics`, `brex`, `bytedance-tiktok`, `canva`,
  `capital-one`, `cerebras`, `chime`, `cisco`, `citadel`, `cloudflare`,
  `cohere`, `confluent`, `cursor`, `d-e-shaw`, `databricks`, `deel`,
  `discord`, `docker`, `doordash`, `dropbox`, `duolingo`, `ebay`, `elastic`,
  `elevenlabs`, `epic-games`, `expedia`, `figma`, `github`, `gitlab`, `glean`,
  `goldman-sachs`, `google-deepmind`, `grafana-labs`, `groq`, `gusto`.
- **H–P:** `harvey`, `hashicorp`, `hudson-river-trading`, `hugging-face`,
  `ibm`, `instacart`, `intel`, `intuit`, `jane-street`, `jpmorgan-chase`,
  `jump-trading`, `klarna`, `linear`, `linkedin`, `lyft`, `microsoft`, `miro`,
  `mistral-ai`, `netflix`, `neuralink`, `notion`, `nubank`, `nvidia`, `okta`,
  `openai`, `oracle`, `palantir`, `palo-alto-networks`, `paypal`,
  `perplexity`, `plaid`.
- **Q–Z:** `qualcomm`, `ramp`, `reddit`, `redis`, `revolut`, `rippling`,
  `rivian`, `robinhood`, `roblox`, `runway`, `salesforce`, `samsara`, `sap`,
  `scale-ai`, `sentinelone`, `servicenow`, `shopify`, `sierra`, `slack`,
  `snap`, `snowflake`, `snyk`, `spacex`, `spotify`, `stripe`, `supabase`,
  `temporal`, `tesla`, `toast`, `together-ai`, `twilio`, `twitch`,
  `two-sigma`, `uber`, `unity`, `vercel`, `walmart-global-tech`, `waymo`,
  `wise`, `wiz`, `workday`, `xai`, `zoom`, `zoox`.

### `roadmaps/`: study plans by time and role

`README.md` provides a decision tree based on interview experience, role, and
time remaining, and compares how many patterns/questions/deep dives each
plan covers. Its common advice is to learn the framework, practice aloud
under time limits, and do at least one mock. The eight plan pages are:

- `1-day-plan.md` — roughly six hours of triage: framework, numbers, four
  patterns, two spoken practice designs, and final review.
- `1-week-plan.md` — two to three hours daily, prioritizing essentials and
  practice.
- `2-week-plan.md` — one to two hours daily, foundations followed by applied
  questions.
- `6-week-plan.md` — about an hour daily, broad depth across all 30 patterns
  and 19 deep dives.
- `3-month-plan.md` — a 12-week route at 30–45 minutes daily, including timed
  designs and mock interviews.
- `new-grad-plan.md` — four weeks for entry-level candidates, emphasizing
  fundamentals and simpler questions.
- `engineering-manager-plan.md` — three weeks tailored to managers and tech
  leads, including the management-loop context.
- `senior-staff-refresher.md` — a diagnostic-first refresher that targets
  identified gaps rather than rereading everything.

### Other formats and inventory totals

At the repository root, `.github/` aside, there are 11 tracked files:
`.gitattributes`, `.gitignore`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`,
`LICENSE`, `NOTICE.md`, `README.md`, `SECURITY.md`, `glossary.md`,
`llms.txt`, and `resources.md`.

`cheat-sheets/`, `patterns/`, `questions/`, `deep-dives/`, `companies/`, and
`roadmaps/` include, respectively, 35, 30, 59 design pages plus one practice
bank, 19, 122, and 8 content pages. Their remaining tracked Markdown files are
the six collection READMEs and the three templates in `patterns/`,
`questions/`, and `deep-dives/`. `.github/` contributes six files. All files
are text except the social-preview PNG; there is no source-code tree.

## How the collections fit together

1. **Orient:** `README.md`, the glossary, and the interview-framework sheet
   explain vocabulary and the overall seven-step interview flow.
2. **Learn mechanisms:** the pattern pages teach reusable system components
   such as caching, replication, queues, and idempotency.
3. **Choose deliberately:** cheat sheets compare common alternatives and
   explain the conditions that make one choice sensible.
4. **Apply:** question walkthroughs show the framework and mechanisms applied
   to recognizable products and infrastructure.
5. **See precedent:** deep dives connect those same patterns to influential
   real systems.
6. **Tailor and schedule:** company profiles focus preparation on reported
   interview styles; roadmaps choose a bounded learning sequence.

The content is primarily Markdown with tables, ASCII diagrams, and Mermaid
flowcharts/sequence diagrams. The inspected tree has more than 200 Mermaid
fences, plus other fenced examples. Representative material includes the
interview's two-phase time budget in the root README, the cache-aside flow and
stampede diagram in `patterns/caching.md`, and the URL shortener's estimates,
key-space sizing, redirect sequence, and failure follow-ups in
`questions/design-tinyurl.md`.

## Setup, contribution, and validation workflow

There is no application build, package manifest, runtime setup, code test
suite, or local generation script in the tracked tree. Reading and editing
Markdown is the primary workflow. The only configured CI is link validation
in `.github/workflows/links.yml`: deterministic offline relative-link checking
on pushes/PRs, plus non-blocking external-link checks on a schedule or manual
dispatch. A release artifact for offline reading is linked from the cheat
sheet index, but its PDF is not tracked in this clone.

For new content, follow the relevant `_template.md`, add the new page to its
collection README (and to the root index where called for), preserve the
one-line summary and relative links, and follow the style/attribution rules in
`CONTRIBUTING.md`. GitHub issue templates route factual errors and topic
requests; Discussions handles questions and topic voting.

## Licensing, caveats, and coverage notes

- The repository's free written content is under **CC BY 4.0**. Reuse requires
  attribution, a repository link, and indication of changes; `NOTICE.md`
  provides suggested wording.
- The license does **not** grant rights to paid DesignGurus.io course content,
  videos, interactive lessons, or the DesignGurus/Grokking names and logos.
  Attribution must not imply endorsement.
- Company pages summarize reported interview patterns; their own index notes
  that interview loops change. Treat them as preparation guidance, not
  promises. External resource/review links are often affiliated, a caveat
  explicitly stated in `README.md` and `resources.md`.
- The root README says `llms.txt` indexes 262 pages, while its listed
  collection totals (30 patterns + 59 question walkthroughs + 122 company
  profiles + 19 deep dives + 35 cheat sheets + 8 roadmaps) sum to 273. The
  exact page-count definition is not reconciled in the documentation.
- Coverage check: `git ls-files` reported 300 tracked paths and a clean
  working tree before this guide was created; all 300 paths existed. The large
  Markdown indexes and flashcard deck were read in bounded ranges and
  summarized by their sections and entries; the PNG was visually inspected.
  No unreadable files or opaque oversized content were found. The full legal
  text in `LICENSE` is standard CC BY 4.0 language; its scope and practical
  constraints are summarized above and in `NOTICE.md`.
