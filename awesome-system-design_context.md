# Repository context guide: `awesome-system-design`

**Repository inspected:** `/Users/rajatgupta/system_design_primer/awesome-system-design`  
**Inspection snapshot:** 5 December 2026  
**Scope:** all 632 Git-tracked files (including binary assets); the clone was left unchanged. This guide is a sibling of the clone, not a file in it.

## Purpose and shape

This is an educational system-design interview notebook, not an application or deployable service. Its current front page describes 36 designed interview problems, with diagrams drawn in Excalidraw and companion pages about requirements, data models, architecture, trade-offs, and related patterns. A separate set of classic case-study notes, fundamentals, patterns, and interview-practice material builds up the concepts used by those designs.

The intended path through the material is:

1. Use `playbook/` for the interview process and trade-off vocabulary.
2. Learn the underlying mechanisms in `fundamentals/` and recurring approaches in `patterns/`.
3. Practise a problem from `solutions/`, then compare its written design with its editable board under `excalidraw/`.
4. Consult `case-studies/` for longer-form/source-based treatments of classic problems; use `images/`, `CREDITS.md`, and `resources.md` for figures and further reading.

The solution pages are the most consistent, structured design documents. The case studies are a mixed historical/reference collection: their depth, formatting, and diagram density vary. They should not be mistaken for a second uniform set of the 36 newer solutions.

## Directory and file inventory, with contents

### Repository root and automation

- `README.MD` — landing page, navigation and generated six-category solution gallery. It explains who should start with which section, links to all content areas, credits the maintainer, and retains legacy heading anchors that redirect readers from the former single-page README.
- `CONTRIBUTING.md` — contribution expectations, source-note and image rules, generated-block warning, and the prescribed build/check commands.
- `CREDITS.md` — attribution index grouped by source type and pages using each source. It also distinguishes pasted illustrations, unknown/unconfirmed origins, and content that contributors may reuse; it is important when working with figures.
- `LICENSE` — full Creative Commons Attribution 4.0 International license text. The README and credits clarify that third-party figures, excerpts, and pasted illustrations are not automatically covered.
- `resources.md` — curated links to courses, articles, books, videos, repositories and technical blogs; entries are marked as checked/used or not yet checked.
- `.gitignore` — excludes IDE/macOS metadata, Playwright MCP state, Python bytecode and `__pycache__`.
- `.github/workflows/check.yml` — GitHub Actions workflow for pushes and pull requests. Sets up Python 3.12 and runs unit tests, generated-content check mode, and repository link/source/image checks.
- `assets/banner.png` — the README masthead image.

### `case-studies/` — 40 classic/reference designs plus index

`README.md` is the index. It says these are notes based largely on books, courses and videos, and points readers to the per-page source note and `CREDITS.md`. The article pages are heterogeneous: some are detailed text walkthroughs and others are mostly diagrams with short notes. All 40 are listed here by topic; the complete path inventory is repeated in the appendix.

- **Core distributed-system mechanisms:** `consistent-hashing.md` explains ring placement, virtual nodes, and rebalancing; `distributed-cache.md` covers cache organization, host selection and membership; `distributed-message-queue.md` walks through frontend/metadata/backend queue components; `key-value-store.md` covers partitioning, consistency and failures; `rate-limiter-1.md` emphasizes token-bucket implementation and broadcasting, while `rate-limiter-2.md` compares limiter algorithms; `top-k.md` moves from single-host to distributed counting and sketches; `unique-id-generator.md` compares multi-master IDs, UUIDs, ticket servers and Snowflake; `url-shortener.md` discusses API/redirect design, code length and storage; `url-shortener-questions.md` is a focused set of follow-up design questions.
- **Identity, data, operations and transactional systems:** `auth-system.md` lays out functional/non-functional requirements, actors, components and architecture for authentication/authorization; `fraud-detection.md` covers transaction screening and latency/accuracy requirements; `monitoring-system.md` designs metrics collection and storage; `calendar-data-model.md` focuses on calendar/event entities and requirements; `kindle-payments.md` designs payment requirements, API, model and architecture; `parking-garage.md` covers requirements, API, data types and design; `user-data-export.md` outlines an export/download design.
- **Social, messaging, collaboration and discovery:** `chat-system.md` compares polling, long polling and WebSockets before a chat design; `facebook-messenger.md` and `instagram.md` are compact diagram-led designs; `instagram-2.md` is another Instagram design variant; `instagram-likes-comments.md` focuses on interaction architecture, estimates and bottlenecks; `instagram-stories.md` focuses on expiring stories; `google-docs.md` discusses collaborative editing/OT; `google-drive.md` covers upload, download, sync conflicts and metadata/block services; `news-feed.md` deep-dives publishing, retrieval and fan-out; `reddit-feed.md` is a diagram-led feed design; `twitter-api.md` is an API-focused diagram; `search-autocomplete.md` covers scope, trie, data gathering and serving suggestions; `notification-system-1.md` and `notification-system-2.md` offer distinct notification architectures, the latter including push, SMS and email.
- **Storage, media, crawling and compute:** `dropbox.md` is a diagram-led file-sync design; `object-storage.md` separates upload and download flows; `online-judge.md` is a diagram-led coding-contest judge; `prime-video.md`, `tiktok.md`, `tiktok-reels.md` and `video-sharing.md` address video streaming/short-form products; `video-view-counter.md` designs view counting; `web-crawler.md` details frontier, downloader, DNS, parser and deduplication components.

### `solutions/` — 36 structured, board-linked designs plus index

`README.md` is the categorized gallery and pattern index. All solution pages share a predictable format: leading metadata (title, short title, category, matching board and key patterns), functional/non-functional scope, often estimates/entities/API/data model, an architecture section with a linked board, deep dives and trade-offs, and links to related fundamentals or notes. Some optional sections vary by problem. Their generated gallery cards, category grouping, patterns index and previous/next navigation are maintained by `tools/build.py`.

- **Infrastructure and platform (9):** `alert-notification-system.md` models alert routing/escalation; `delete-users-data.md` handles distributed deletion and retention; `distributed-cache.md` designs a high-throughput cache; `ip-access-control-gateway.md` applies cached IP policy checks; `job-scheduler-service.md` persists and dispatches jobs; `payment-system.md` covers merchant payments and reconciliation; `rate-limiter.md` handles configurable client limits; `url-shortener.md` is read-heavy with IDs, cache and replicas; `web-crawler.md` splits crawling/parsing with queues, retries and dead-letter handling.
- **Analytics and search (6):** `ad-click-aggregator.md` counts clicks through stream/batch processing and deduplication; `logging-system.md` accepts and indexes distributed logs; `metrics-monitoring.md` stores metrics, rolls them up and triggers alerts; `post-search.md` builds search over posts; `top-k.md` computes most-viewed videos through partitioning/pre-aggregation; `yelp.md` combines business search, reviews and geospatial lookup.
- **Social and content (6):** `instagram.md` covers photo/video posting and feed delivery; `news-aggregator.md` serves regional, cursor-paginated article feeds; `news-feed.md` compares feed fan-out strategies; `strava.md` records GPS activity with offline sync and ranking; `tinder.md` designs swipes/matches and discovery; `youtube.md` covers upload, transcoding and adaptive-bitrate playback.
- **Messaging and real-time (5):** `chatgpt.md` streams LLM output over resumable SSE; `live-comments.md` delivers comments for live video; `messenger-group.md` designs group chat with stateful WebSocket connections; `messenger.md` designs a large-scale messenger; `online-chess.md` uses authoritative realtime game servers and matchmaking.
- **Collaboration and files (4):** `dropbox.md` designs chunked file storage/sync; `google-docs.md` routes collaborative editing operations; `leetcode.md` designs an online coding judge with sandboxed execution; `miro.md` designs a realtime collaborative whiteboard.
- **Marketplaces and booking (6):** `local-delivery-service.md` finds deliverable items and uses travel-time lookup; `mcdonalds.md` tracks orders and publishes live status; `online-auction.md` orders bids through a partitioned event stream; `ticketmaster.md` uses reserve/confirm and a waiting queue; `tutoring-marketplace.md` matches learners and tutors with reservation/saga workflows; `uber.md` estimates fares and matches drivers geospatially.

### `fundamentals/` — technical building blocks

`README.md` is the topic index. These notes explain mechanisms referenced repeatedly in the patterns and solution documents:

- `backups.md` compares unstructured, full, incremental, differential, reverse-delta and continuous-protection backups.
- `bloom-filter.md` introduces the space-efficient probabilistic membership structure and its false-positive trade-off.
- `caching.md` describes caches as a performance and load-reduction layer.
- `cdn.md` explains CDN delivery and edge computing with diagrams.
- `consistent-hashing.md` covers key remapping and distributed placement.
- `ddos.md` surveys volumetric, protocol and application attack types and protection examples.
- `distributed-consistency.md` covers quorum, consensus, merge strategies and CAP.
- `latency-numbers.md` links and contextualizes latency scales.
- `locking.md` introduces race conditions and coordination through locks.
- `monitoring-and-load-testing.md` covers resource monitoring and stress/load testing.
- `networking.md` covers web servers, TCP/UDP/HTTP, blocking vs. non-blocking I/O, protocols, OSI and DNS.
- `operational-transformation.md` collects OT/conflict-resolution references and introductory notes.
- `proxies-and-load-balancing.md` discusses forward/reverse proxies, service discovery and load-balancing approaches.
- `queues-and-kafka.md` explains queues and Kafka with a sequence of diagrams.
- `reliability.md` covers autoscaling, cascading failures, regions and availability zones.
- `rest-api.md` is a short REST/API example with a figure.
- `security.md` distinguishes authentication and authorization and summarizes basic web security.
- `storage-physics.md` compares HDD, RAM and SSD characteristics.

#### `fundamentals/databases/`

`README.md` indexes database primers. `sql.md` covers relational data, ACID, explain plans, views, transactions/isolation/locks, replication, sharding, indexing and optimization. `nosql.md` introduces NoSQL, BASE and key-value storage. `sql-vs-nosql.md` contrasts data/workload models, including OLTP vs. OLAP. `cassandra.md` covers the data model, partitioner, coordinator, replication, read/write paths and LSM compaction. `elasticsearch.md` introduces the inverted index. Images used in these primers are under `images/`.

### `patterns/` — reusable design approaches

`README.md` indexes patterns; the section also generates a solution-to-patterns index on the main/solutions galleries. The articles are:

- `cloud-design-patterns.md` — a compact illustrated pointer to cloud-design practices.
- `contention.md` — conditional writes, pessimistic/optimistic concurrency, isolation and distributed locks.
- `high-load-architecture.md` — general system blueprint and high-load architecture principles.
- `long-running-tasks.md` — acknowledge work quickly, process asynchronously, and handle repeated failures.
- `microservices.md` — migration and service patterns such as strangler, gateway, BFF, discovery, circuit breaker, bulkhead, retry and sidecar.
- `multi-step-processes.md` — saga coordination via choreography or orchestration and compensating actions.
- `real-time-updates.md` — client/server polling, long polling, streaming/WebSockets and server-to-server push/pull.
- `scaling-reads.md` — indexes, denormalization, replicas, partitioning and caches for read throughput.
- `scaling-writes.md` — vertical/database choices, sharding, queues/load shedding, batching and hierarchical aggregation.

### `playbook/` — interview practice

`README.md` is the interview-playbook landing/index. `framework.md` gives a timed requirements-first interview structure; `tradeoffs.md` walks through common consistency/availability, consistency/latency, storage and scaling choices; `cheat-sheet.md` offers phrasing and reminders for architecture, trade-offs, scalability and communication; `bottlenecks.md` connects symptoms such as slow queries, network/disk pressure, hot partitions and cache-miss storms to remedies.

### `excalidraw/` — editable solution diagrams

`README.md` contains a generated board/export/solution table, links to open boards in a browser, and instructions for downloading/editing them. Each of the 36 `.excalidraw` files is the editable source for one of the 36 solution diagrams. Each has a corresponding PNG export in `excalidraw/images/` and a small JPG gallery thumbnail in `excalidraw/thumbnails/`. The matching solution page refers back to the board, and board/page names are linked by the generator. Sources include designs such as ad-click aggregation, alerting, ChatGPT, data deletion, cache, Dropbox, Google Docs, Instagram, access gateway, scheduler, LeetCode, live comments, delivery, logging, Messenger, metrics, Miro, feeds, auctions, chess, payments, rate limiting, Strava, Ticketmaster, Tinder, Top K, tutoring, Uber, URL shortener, crawler, Yelp and YouTube.

These are JSON-based Excalidraw documents rather than executable code. A full board's visual meaning is best read in the linked PNG or Excalidraw editor; their inventories and pairings are captured in the appendix.

### `images/` — figures for written notes

`README.md` catalogues figures used by the playbook, fundamentals, patterns and case studies and points to source notes and `CREDITS.md`. The assets comprise three top-level figures (`common.png`, `instagram_detailed_design.png`, `instagram_high_level_design.png`) plus ten legacy/source-numbered folders, `system.design.1` through `system.design.10`. Those folders contain figures embedded in the notes: numbered series, multi-step design diagrams, architecture/flow figures, explanatory charts and some animated examples. Filenames in the earlier folders identify many topics directly (chat, autocomplete, hashing, message queues, Drive, feeds, rate limiting, Top K, URL shortening, video sharing, auth, fraud, monitoring, storage, calendar, payments and social/video designs); later numbered folders are largely generic numbered figures referenced by their source pages. The precise asset filenames and formats are listed in the appendix.

### `tools/` — standard-library Python maintenance scripts and tests

`README.md` documents the scripts, generated markers, solution authoring workflow and tests. The tools require Python 3.10+ and the standard library only, and are run from the repository root.

- `build.py` deterministically rewrites generated Markdown regions: breadcrumbs, previous/next navigation, solution galleries, pattern indexes, Excalidraw board listings and badges. Its `--check` mode reports stale generated content without writing.
- `check.py` checks local Markdown links and anchors (including case), figure source notes, affiliate `tag=` parameters, disallowed YAML front matter, file/image size limits, section-index coverage and stale generated blocks.
- `mdlib.py` supplies Markdown heading/anchor, link, metadata and generated-block parsing used by the scripts.
- `new_solution.py` scaffolds a solution page for an existing board and its category/title options.
- `tests/fixture.py` creates temporary miniature repositories and reusable metadata/block fixtures.
- `tests/test_build.py` checks idempotent generation, check-mode non-writing, navigation, breadcrumbs, generated galleries/pattern/board tables/badges and invalid markers/categories.
- `tests/test_check.py` exercises link/anchor case and missing targets, image limits, source notes, affiliate/front-matter rules, generated-block freshness and index coverage.
- `tests/test_mdlib.py` tests heading slugging, anchors, link parsing, metadata and block handling.
- `tests/test_new_solution.py` tests page creation, validation/guards, generated indexes and navigation.

## Setup, contribution and validation workflow

There is no application build, runtime service, package manifest or dependency installation in the tracked tree. For repository maintenance, use Python 3.10 or newer (the CI job currently tests Python 3.12); the scripts and unit tests need no third-party packages.

From the clone root, the documented pre-PR checks are:

```sh
python3 tools/build.py
python3 tools/check.py
python3 -m unittest discover -s tools/tests -v
```

`build.py --check` is the non-mutating generated-content check used by CI. The GitHub Actions workflow runs unit tests, `python tools/build.py --check`, and `python tools/check.py` on each push and pull request. To add a solution, follow `tools/README.md`: save an Excalidraw board, export its PNG and compliant thumbnail, invoke `new_solution.py` with a supported category, fill in the standard sections and pattern metadata, then build/check. Generated text between `BEGIN/END GENERATED` markers should not be hand-edited; edit its source data instead.

Contributors should attach an opening `> [!NOTE]` source attribution to pages based on outside material and add that source to `CREDITS.md`; avoid promotional/referral/tracking links. The contribution guide limits images to 4 MB, thumbnails to 100 KB, and asks for board exports no wider than roughly 4,000 px.

## Licensing and interpretive caveats

The repository's own content is offered under CC BY 4.0 except where a page says otherwise. Do not infer that every visual in a board, every excerpt, or each image can be redistributed under that license: the project expressly excludes third-party figures/excerpts/pasted illustrations, and `CREDITS.md` records attribution and origin uncertainty. Verify each page's source note and the credit entry before reuse. Some credits are marked “Not identified,” “Pasted illustrations in Excalidraw boards,” or “Origin to be confirmed,” so provenance is not uniformly resolved.

The case studies intentionally preserve source-specific formats and varying completeness. Design figures illustrate examples, not mandatory reference architectures. The summary describes the repository snapshot, not validation of the technical correctness or currentness of every linked external source.

## Coverage and opaque/bounded material

- The tracked-file inventory below covers all **632** paths returned by `git ls-files`; filesystem count also matched 632 non-Git files at inspection. This includes all tracked Markdown, scripts, workflow/configuration and asset files.
- All 125 tracked Markdown pages were surveyed by title, headings and opening content; long catalogs and policy documents were read in bounded sections. The nine Python files were surveyed through their function/test outlines and relevant documentation. The workflow/configuration and section indexes were read directly.
- Binary assets (411 PNG, 41 JPG, 4 WEBP and 3 GIF files) were inventoried by path, extension, size and their linked/catalog context, but were not all opened and visually interpreted one-by-one. The 36 Excalidraw JSON sources were inventoried by name/format, not exhaustively rendered as individual boards.
- Seven files exceed 1 MiB: `images/system.design.5/instagram.png` (3,064,912 bytes), `images/system.design.3/1696882344725.gif` (2,433,857), `excalidraw/messenger-group.excalidraw` (2,084,573), `excalidraw/images/tutoring_marketplace.png` (2,058,905), `excalidraw/images/messenger-group.png` (1,526,147), `excalidraw/rate-limiter.excalidraw` (1,220,581), and `images/system.design.10/29.png` (1,052,639). They are opaque binary or structured diagram assets, not unreadable source text. The inspected files over 1 MiB remain below the repository's stated 4 MB image limit; no tracked item was reported unreadable at the inventory level.

## Complete tracked path inventory

Every tracked file appears once in the directory-grouped appendix below. The descriptions in the sections above explain the purpose and substantive contents of each file group; filenames and formats give the exact inventory for individual image and board assets.

## Appendix: exhaustive tracked paths


### `.github/workflows/`

- `.github/workflows/check.yml`

### `(repository root)/`

- `.gitignore`
- `CONTRIBUTING.md`
- `CREDITS.md`
- `LICENSE`
- `README.MD`

### `assets/`

- `assets/banner.png`

### `case-studies/`

- `case-studies/README.md`
- `case-studies/auth-system.md`
- `case-studies/calendar-data-model.md`
- `case-studies/chat-system.md`
- `case-studies/consistent-hashing.md`
- `case-studies/distributed-cache.md`
- `case-studies/distributed-message-queue.md`
- `case-studies/dropbox.md`
- `case-studies/facebook-messenger.md`
- `case-studies/fraud-detection.md`
- `case-studies/google-docs.md`
- `case-studies/google-drive.md`
- `case-studies/instagram-2.md`
- `case-studies/instagram-likes-comments.md`
- `case-studies/instagram-stories.md`
- `case-studies/instagram.md`
- `case-studies/key-value-store.md`
- `case-studies/kindle-payments.md`
- `case-studies/monitoring-system.md`
- `case-studies/news-feed.md`
- `case-studies/notification-system-1.md`
- `case-studies/notification-system-2.md`
- `case-studies/object-storage.md`
- `case-studies/online-judge.md`
- `case-studies/parking-garage.md`
- `case-studies/prime-video.md`
- `case-studies/rate-limiter-1.md`
- `case-studies/rate-limiter-2.md`
- `case-studies/reddit-feed.md`
- `case-studies/search-autocomplete.md`
- `case-studies/tiktok-reels.md`
- `case-studies/tiktok.md`
- `case-studies/top-k.md`
- `case-studies/twitter-api.md`
- `case-studies/unique-id-generator.md`
- `case-studies/url-shortener-questions.md`
- `case-studies/url-shortener.md`
- `case-studies/user-data-export.md`
- `case-studies/video-sharing.md`
- `case-studies/video-view-counter.md`
- `case-studies/web-crawler.md`

### `excalidraw/`

- `excalidraw/README.md`
- `excalidraw/ad-click-aggregator.excalidraw`
- `excalidraw/alert_notification_system.excalidraw`
- `excalidraw/chatgpt.excalidraw`
- `excalidraw/delete_users_data.excalidraw`
- `excalidraw/distributed_cache.excalidraw`
- `excalidraw/dropbox.excalidraw`
- `excalidraw/google-docs.excalidraw`

### `excalidraw/images/`

- `excalidraw/images/ad-click-aggregator.png`
- `excalidraw/images/alert_notification_system.png`
- `excalidraw/images/chatgpt.png`
- `excalidraw/images/delete_users_data.png`
- `excalidraw/images/distributed_cache.png`
- `excalidraw/images/dropbox.png`
- `excalidraw/images/google-docs.png`
- `excalidraw/images/instagram.png`
- `excalidraw/images/ip-access-control-gateway.png`
- `excalidraw/images/job-scheduler-service.png`
- `excalidraw/images/leetcode.png`
- `excalidraw/images/live-comments.png`
- `excalidraw/images/local-delivery-service.png`
- `excalidraw/images/logging-system.png`
- `excalidraw/images/mcdonalds.png`
- `excalidraw/images/messenger-group.png`
- `excalidraw/images/messenger.png`
- `excalidraw/images/metrics-monitoring.png`
- `excalidraw/images/miro.png`
- `excalidraw/images/news-aggregator.png`
- `excalidraw/images/news-feed.png`
- `excalidraw/images/online-auction.png`
- `excalidraw/images/online-chess.png`
- `excalidraw/images/payment-system.png`
- `excalidraw/images/post-search.png`
- `excalidraw/images/rate-limiter.png`
- `excalidraw/images/strava.png`
- `excalidraw/images/ticketmaster.png`
- `excalidraw/images/tinder.png`
- `excalidraw/images/top-k.png`
- `excalidraw/images/tutoring_marketplace.png`
- `excalidraw/images/uber.png`
- `excalidraw/images/url-shortener.png`
- `excalidraw/images/web-crawler.png`
- `excalidraw/images/yelp.png`
- `excalidraw/images/youtube.png`

### `excalidraw/`

- `excalidraw/instagram.excalidraw`
- `excalidraw/ip-access-control-gateway.excalidraw`
- `excalidraw/job-scheduler-service.excalidraw`
- `excalidraw/leetcode.excalidraw`
- `excalidraw/live-comments.excalidraw`
- `excalidraw/local-delivery-service.excalidraw`
- `excalidraw/logging-system.excalidraw`
- `excalidraw/mcdonalds.excalidraw`
- `excalidraw/messenger-group.excalidraw`
- `excalidraw/messenger.excalidraw`
- `excalidraw/metrics-monitoring.excalidraw`
- `excalidraw/miro.excalidraw`
- `excalidraw/news-aggregator.excalidraw`
- `excalidraw/news-feed.excalidraw`
- `excalidraw/online-auction.excalidraw`
- `excalidraw/online-chess.excalidraw`
- `excalidraw/payment-system.excalidraw`
- `excalidraw/post-search.excalidraw`
- `excalidraw/rate-limiter.excalidraw`
- `excalidraw/strava.excalidraw`

### `excalidraw/thumbnails/`

- `excalidraw/thumbnails/ad-click-aggregator.jpg`
- `excalidraw/thumbnails/alert-notification-system.jpg`
- `excalidraw/thumbnails/chatgpt.jpg`
- `excalidraw/thumbnails/delete-users-data.jpg`
- `excalidraw/thumbnails/distributed-cache.jpg`
- `excalidraw/thumbnails/dropbox.jpg`
- `excalidraw/thumbnails/google-docs.jpg`
- `excalidraw/thumbnails/instagram.jpg`
- `excalidraw/thumbnails/ip-access-control-gateway.jpg`
- `excalidraw/thumbnails/job-scheduler-service.jpg`
- `excalidraw/thumbnails/leetcode.jpg`
- `excalidraw/thumbnails/live-comments.jpg`
- `excalidraw/thumbnails/local-delivery-service.jpg`
- `excalidraw/thumbnails/logging-system.jpg`
- `excalidraw/thumbnails/mcdonalds.jpg`
- `excalidraw/thumbnails/messenger-group.jpg`
- `excalidraw/thumbnails/messenger.jpg`
- `excalidraw/thumbnails/metrics-monitoring.jpg`
- `excalidraw/thumbnails/miro.jpg`
- `excalidraw/thumbnails/news-aggregator.jpg`
- `excalidraw/thumbnails/news-feed.jpg`
- `excalidraw/thumbnails/online-auction.jpg`
- `excalidraw/thumbnails/online-chess.jpg`
- `excalidraw/thumbnails/payment-system.jpg`
- `excalidraw/thumbnails/post-search.jpg`
- `excalidraw/thumbnails/rate-limiter.jpg`
- `excalidraw/thumbnails/strava.jpg`
- `excalidraw/thumbnails/ticketmaster.jpg`
- `excalidraw/thumbnails/tinder.jpg`
- `excalidraw/thumbnails/top-k.jpg`
- `excalidraw/thumbnails/tutoring-marketplace.jpg`
- `excalidraw/thumbnails/uber.jpg`
- `excalidraw/thumbnails/url-shortener.jpg`
- `excalidraw/thumbnails/web-crawler.jpg`
- `excalidraw/thumbnails/yelp.jpg`
- `excalidraw/thumbnails/youtube.jpg`

### `excalidraw/`

- `excalidraw/ticketmaster.excalidraw`
- `excalidraw/tinder.excalidraw`
- `excalidraw/top-k.excalidraw`
- `excalidraw/tutoring_marketplace.excalidraw`
- `excalidraw/uber.excalidraw`
- `excalidraw/url-shortener.excalidraw`
- `excalidraw/web-crawler.excalidraw`
- `excalidraw/yelp.excalidraw`
- `excalidraw/youtube.excalidraw`

### `fundamentals/`

- `fundamentals/README.md`
- `fundamentals/backups.md`
- `fundamentals/bloom-filter.md`
- `fundamentals/caching.md`
- `fundamentals/cdn.md`
- `fundamentals/consistent-hashing.md`

### `fundamentals/databases/`

- `fundamentals/databases/README.md`
- `fundamentals/databases/cassandra.md`
- `fundamentals/databases/elasticsearch.md`
- `fundamentals/databases/nosql.md`
- `fundamentals/databases/sql-vs-nosql.md`
- `fundamentals/databases/sql.md`

### `fundamentals/`

- `fundamentals/ddos.md`
- `fundamentals/distributed-consistency.md`
- `fundamentals/latency-numbers.md`
- `fundamentals/locking.md`
- `fundamentals/monitoring-and-load-testing.md`
- `fundamentals/networking.md`
- `fundamentals/operational-transformation.md`
- `fundamentals/proxies-and-load-balancing.md`
- `fundamentals/queues-and-kafka.md`
- `fundamentals/reliability.md`
- `fundamentals/rest-api.md`
- `fundamentals/security.md`
- `fundamentals/storage-physics.md`

### `images/`

- `images/README.md`
- `images/common.png`
- `images/instagram_detailed_design.png`
- `images/instagram_high_level_design.png`

### `images/system.design.1/`

- `images/system.design.1/04fig04_alt.jpg`
- `images/system.design.1/Consistent_Hashing.png`
- `images/system.design.1/DB-Shard-Pic-1-e1513014455288.png`
- `images/system.design.1/DB_image_2_cropped.png`
- `images/system.design.1/Graphic-UDP-Vs-TCP-Diagram_1150x685-700x417.png`
- `images/system.design.1/PACELC-theorem-diagram-1.webp`
- `images/system.design.1/asidvsbase.webp`
- `images/system.design.1/autocomplete_system.png`
- `images/system.design.1/autocomplete_system_1.png`
- `images/system.design.1/autocomplete_system_2.png`
- `images/system.design.1/autocomplete_system_3.png`
- `images/system.design.1/autocomplete_system_4.png`
- `images/system.design.1/autocomplete_system_5.png`
- `images/system.design.1/autocomplete_system_6.png`
- `images/system.design.1/autocomplete_system_7.png`
- `images/system.design.1/autocomplete_system_8.png`
- `images/system.design.1/autocomplete_system_9.png`
- `images/system.design.1/bloom_filter.png`
- `images/system.design.1/cap_theorem.webp`
- `images/system.design.1/cdn_cover.png`
- `images/system.design.1/chat_system.png`
- `images/system.design.1/chat_system_1.png`
- `images/system.design.1/chat_system_10.png`
- `images/system.design.1/chat_system_11.png`
- `images/system.design.1/chat_system_12.png`
- `images/system.design.1/chat_system_13.png`
- `images/system.design.1/chat_system_14.png`
- `images/system.design.1/chat_system_15.png`
- `images/system.design.1/chat_system_16.png`
- `images/system.design.1/chat_system_17.png`
- `images/system.design.1/chat_system_2.png`
- `images/system.design.1/chat_system_3.png`
- `images/system.design.1/chat_system_4.png`
- `images/system.design.1/chat_system_5.png`
- `images/system.design.1/chat_system_6.png`
- `images/system.design.1/chat_system_7.png`
- `images/system.design.1/chat_system_8.png`
- `images/system.design.1/chat_system_9.png`
- `images/system.design.1/consistent_hashing_1.png`
- `images/system.design.1/consistent_hashing_2.png`
- `images/system.design.1/consistent_hashing_3.png`
- `images/system.design.1/consistent_hashing_4.png`
- `images/system.design.1/consistent_hashing_5.png`
- `images/system.design.1/consistent_hashing_6.png`
- `images/system.design.1/consistent_hashing_7.png`
- `images/system.design.1/distribute_message_queue.png`
- `images/system.design.1/distribute_message_queue_1.png`
- `images/system.design.1/distribute_message_queue_2.png`
- `images/system.design.1/distribute_message_queue_3.png`
- `images/system.design.1/distribute_message_queue_4.png`
- `images/system.design.1/distribute_message_queue_5.png`
- `images/system.design.1/distribute_message_queue_6.png`
- `images/system.design.1/distribute_message_queue_7.png`
- `images/system.design.1/distribute_message_queue_8.png`
- `images/system.design.1/distribute_message_queue_9.png`
- `images/system.design.1/dns.png`
- `images/system.design.1/forward_proxy_vs_reverse_proxy-f_mobile.png`
- `images/system.design.1/google_drive.png`
- `images/system.design.1/google_drive_1.png`
- `images/system.design.1/google_drive_2.png`
- `images/system.design.1/google_drive_3.png`
- `images/system.design.1/google_drive_4.png`
- `images/system.design.1/key_value_store_1.png`
- `images/system.design.1/key_value_store_2.png`
- `images/system.design.1/key_value_store_3.png`
- `images/system.design.1/key_value_store_4.png`
- `images/system.design.1/key_value_store_5.png`
- `images/system.design.1/key_value_store_6.png`
- `images/system.design.1/key_value_store_7.png`
- `images/system.design.1/news_feed_system.png`
- `images/system.design.1/news_feed_system_1.png`
- `images/system.design.1/news_feed_system_2.png`
- `images/system.design.1/notification_system.png`
- `images/system.design.1/notification_system_0001.png`
- `images/system.design.1/notification_system_0002.png`
- `images/system.design.1/notification_system_0003.png`
- `images/system.design.1/notification_system_0004.png`
- `images/system.design.1/notification_system_0005.png`
- `images/system.design.1/notification_system_0006.png`
- `images/system.design.1/notification_system_0007.png`
- `images/system.design.1/notification_system_0008.png`
- `images/system.design.1/notification_system_1.png`
- `images/system.design.1/notification_system_2.png`
- `images/system.design.1/notification_system_3.png`
- `images/system.design.1/notification_system_4.png`
- `images/system.design.1/notification_system_5.png`
- `images/system.design.1/notification_system_6.png`
- `images/system.design.1/numbers_1.png`
- `images/system.design.1/numbers_2.png`
- `images/system.design.1/numbers_3.png`
- `images/system.design.1/numbers_4.png`
- `images/system.design.1/original-seven-layers-of-osi-model-1627523878-JYjV8oybcC.png`
- `images/system.design.1/photo_2023-02-15_09-50-11.jpg`
- `images/system.design.1/rate_limiter_1.png`
- `images/system.design.1/rate_limiter_2.png`
- `images/system.design.1/rate_limiter_3.png`
- `images/system.design.1/rate_limiter_4.png`
- `images/system.design.1/rate_limiter_5.png`
- `images/system.design.1/rate_limiter_6.png`
- `images/system.design.1/rate_limiter_7.png`
- `images/system.design.1/rate_limiter_8.png`
- `images/system.design.1/rate_limiter_9.png`
- `images/system.design.1/replication.png`
- `images/system.design.1/replication_2.png`
- `images/system.design.1/replication_3.png`
- `images/system.design.1/replication_in_consistent_hashing.png`
- `images/system.design.1/replication_in_consistent_hashing_1.png`
- `images/system.design.1/sys_des_practices.png`
- `images/system.design.1/sys_design_blue_print_1.png`
- `images/system.design.1/sys_design_blue_print_2.png`
- `images/system.design.1/table-tcp-udp.png`
- `images/system.design.1/the-five-most-common-balancing-methods.jpg`
- `images/system.design.1/tiny_url.png`
- `images/system.design.1/tiny_url_1.png`
- `images/system.design.1/tiny_url_2.png`
- `images/system.design.1/tiny_url_3.png`
- `images/system.design.1/tiny_url_4.png`
- `images/system.design.1/tiny_url_5.png`
- `images/system.design.1/unique_id.png`
- `images/system.design.1/unique_id_1.png`
- `images/system.design.1/unique_id_2.png`
- `images/system.design.1/unique_id_3.png`
- `images/system.design.1/video_sharing_service.png`
- `images/system.design.1/video_sharing_service_1.png`
- `images/system.design.1/video_sharing_service_2.png`
- `images/system.design.1/video_sharing_service_3.png`
- `images/system.design.1/web_crawler_1.png`
- `images/system.design.1/web_crawler_2.png`
- `images/system.design.1/web_crawler_3.png`
- `images/system.design.1/web_crawler_4.png`
- `images/system.design.1/web_crawler_5.png`

### `images/system.design.10/`

- `images/system.design.10/1.png`
- `images/system.design.10/10.png`
- `images/system.design.10/11.png`
- `images/system.design.10/12.png`
- `images/system.design.10/13.png`
- `images/system.design.10/14.png`
- `images/system.design.10/15.png`
- `images/system.design.10/16.png`
- `images/system.design.10/17.png`
- `images/system.design.10/18.png`
- `images/system.design.10/19.png`
- `images/system.design.10/2.png`
- `images/system.design.10/21.png`
- `images/system.design.10/22.png`
- `images/system.design.10/23.png`
- `images/system.design.10/24.png`
- `images/system.design.10/25.png`
- `images/system.design.10/26.png`
- `images/system.design.10/27.png`
- `images/system.design.10/28.png`
- `images/system.design.10/29.png`
- `images/system.design.10/3.png`
- `images/system.design.10/30.png`
- `images/system.design.10/31.png`
- `images/system.design.10/32.png`
- `images/system.design.10/33.png`
- `images/system.design.10/34.png`
- `images/system.design.10/35.png`
- `images/system.design.10/38.png`
- `images/system.design.10/39.png`
- `images/system.design.10/4.png`
- `images/system.design.10/40.png`
- `images/system.design.10/41.png`
- `images/system.design.10/42.png`
- `images/system.design.10/43.png`
- `images/system.design.10/44.png`
- `images/system.design.10/5.png`
- `images/system.design.10/6.png`
- `images/system.design.10/7.png`
- `images/system.design.10/8.png`
- `images/system.design.10/9.png`

### `images/system.design.2/`

- `images/system.design.2/design_rate_limiter.png`
- `images/system.design.2/design_rate_limiter_2.png`
- `images/system.design.2/design_rate_limiter_3.png`
- `images/system.design.2/design_rate_limiter_4.png`
- `images/system.design.2/design_rate_limiter_5.png`
- `images/system.design.2/design_rate_limiter_6.png`
- `images/system.design.2/design_rate_limiter_7.png`
- `images/system.design.2/design_rate_limiter_8.png`
- `images/system.design.2/distributed_cache_system.png`
- `images/system.design.2/distributed_cache_system_1.png`
- `images/system.design.2/distributed_cache_system_2.png`
- `images/system.design.2/distributed_cache_system_3.png`
- `images/system.design.2/distributed_cache_system_4.png`
- `images/system.design.2/distributed_cache_system_5.png`
- `images/system.design.2/distributed_cache_system_6.png`
- `images/system.design.2/distributed_cache_system_7.png`
- `images/system.design.2/sbs_1.png`
- `images/system.design.2/sbs_10.png`
- `images/system.design.2/sbs_11.png`
- `images/system.design.2/sbs_12.png`
- `images/system.design.2/sbs_13.png`
- `images/system.design.2/sbs_14.png`
- `images/system.design.2/sbs_15.png`
- `images/system.design.2/sbs_16.png`
- `images/system.design.2/sbs_17.png`
- `images/system.design.2/sbs_18.png`
- `images/system.design.2/sbs_19.png`
- `images/system.design.2/sbs_2.png`
- `images/system.design.2/sbs_3.png`
- `images/system.design.2/sbs_4.png`
- `images/system.design.2/sbs_5.png`
- `images/system.design.2/sbs_6.png`
- `images/system.design.2/sbs_7.png`
- `images/system.design.2/sbs_8.png`
- `images/system.design.2/sbs_9.png`
- `images/system.design.2/top_k_problem.png`
- `images/system.design.2/top_k_problem_1.png`
- `images/system.design.2/top_k_problem_2.png`
- `images/system.design.2/top_k_problem_3.png`
- `images/system.design.2/top_k_problem_4.png`
- `images/system.design.2/top_k_problem_5.png`
- `images/system.design.2/top_k_problem_6.png`
- `images/system.design.2/top_k_problem_7.png`
- `images/system.design.2/top_k_problem_8.png`

### `images/system.design.3/`

- `images/system.design.3/1.png`
- `images/system.design.3/1696882344725.gif`
- `images/system.design.3/2.png`
- `images/system.design.3/3.png`
- `images/system.design.3/At-least-once-guarantee.png`
- `images/system.design.3/At-most-once-guarantee.png`
- `images/system.design.3/Authentication_and_authorization_system.png`
- `images/system.design.3/Authentication_and_authorization_system_2.png`
- `images/system.design.3/Design_Parking_Garage.png`
- `images/system.design.3/Design_Parking_Garage_2.png`
- `images/system.design.3/Design_Parking_Garage_3.png`
- `images/system.design.3/Design_Parking_Garage_4.png`
- `images/system.design.3/Design_Parking_Garage_5.png`
- `images/system.design.3/Design_Reddit_home_page_feed.png`
- `images/system.design.3/Design_Reddit_home_page_feed_2.png`
- `images/system.design.3/Design_Reddit_home_page_feed_3.png`
- `images/system.design.3/Design_a_Dropbox.png`
- `images/system.design.3/Exactly-once-guarantee.png`
- `images/system.design.3/Fraud_detection_system.png`
- `images/system.design.3/Fraud_detection_system_2.png`
- `images/system.design.3/Monitoring_system.png`
- `images/system.design.3/Monitoring_system_2.png`
- `images/system.design.3/Object_Storage_Download.png`
- `images/system.design.3/Object_Storage_Upload.png`
- `images/system.design.3/Online_Judge_for_coding_contests.png`
- `images/system.design.3/Write_path_in_key_value_store.png`
- `images/system.design.3/Write_path_in_key_value_store_2.png`
- `images/system.design.3/Write_path_in_key_value_store_3.png`
- `images/system.design.3/autoscaling.png`
- `images/system.design.3/cascading_failures_in_distributed_system.png`
- `images/system.design.3/dns.png`
- `images/system.design.3/message-delivery-guarantees.png`
- `images/system.design.3/tictok.png`

### `images/system.design.4/`

- `images/system.design.4/Calendar_data_entities_mapping.drawio.png`
- `images/system.design.4/Design_Amazon_Kindle_Payments.png`
- `images/system.design.4/Design_Amazon_Kindle_Payments_2.png`
- `images/system.design.4/Design_Amazon_Kindle_Payments_3.png`
- `images/system.design.4/Design_Amazon_Kindle_Payments_4.png`
- `images/system.design.4/Design_Amazon_Prime_Video.png`
- `images/system.design.4/Design_Amazon_Prime_Video_2.png`
- `images/system.design.4/Design_Facebook_Messenger.png`
- `images/system.design.4/Design_Facebook_Messenger_2.png`
- `images/system.design.4/Design_Instagram.png`
- `images/system.design.4/Design_Instagram_2.png`
- `images/system.design.4/Design_Instagram_3.png`
- `images/system.design.4/Design_Instagram_4.png`
- `images/system.design.4/Design_TicTok.png`
- `images/system.design.4/Design_TicTok_2.png`
- `images/system.design.4/Downloading_User_Data.png`
- `images/system.design.4/Twitter_API.png`
- `images/system.design.4/leader_leader_replication.png`
- `images/system.design.4/region_availability_zone_1.png`
- `images/system.design.4/region_availability_zone_2.png`
- `images/system.design.4/security_1.png`
- `images/system.design.4/security_2.png`
- `images/system.design.4/security_3.png`
- `images/system.design.4/sharding.png`
- `images/system.design.4/simple-map-for-db.png`

### `images/system.design.5/`

- `images/system.design.5/cache.png`
- `images/system.design.5/instagram.png`

### `images/system.design.6/`

- `images/system.design.6/1.png`
- `images/system.design.6/10.png`
- `images/system.design.6/11.png`
- `images/system.design.6/12.png`
- `images/system.design.6/13.png`
- `images/system.design.6/14.gif`
- `images/system.design.6/15.jpg`
- `images/system.design.6/16.jpg`
- `images/system.design.6/17.png`
- `images/system.design.6/18.png`
- `images/system.design.6/19.png`
- `images/system.design.6/2.png`
- `images/system.design.6/20.png`
- `images/system.design.6/21.png`
- `images/system.design.6/22.png`
- `images/system.design.6/23.png`
- `images/system.design.6/24.png`
- `images/system.design.6/25.png`
- `images/system.design.6/26.png`
- `images/system.design.6/27.png`
- `images/system.design.6/28.png`
- `images/system.design.6/29.png`
- `images/system.design.6/3.png`
- `images/system.design.6/30.png`
- `images/system.design.6/31.png`
- `images/system.design.6/32.png`
- `images/system.design.6/33.png`
- `images/system.design.6/34.png`
- `images/system.design.6/35.png`
- `images/system.design.6/36.png`
- `images/system.design.6/37.png`
- `images/system.design.6/38.png`
- `images/system.design.6/4.png`
- `images/system.design.6/5.png`
- `images/system.design.6/6.png`
- `images/system.design.6/7.png`
- `images/system.design.6/8.png`
- `images/system.design.6/9.png`
- `images/system.design.6/event-notification.png`
- `images/system.design.6/mysql-architecture.png`
- `images/system.design.6/n-tier.webp`

### `images/system.design.7/`

- `images/system.design.7/1.png`
- `images/system.design.7/10.png`
- `images/system.design.7/11.png`
- `images/system.design.7/12.png`
- `images/system.design.7/13.png`
- `images/system.design.7/14.png`
- `images/system.design.7/17.png`
- `images/system.design.7/18.png`
- `images/system.design.7/19.png`
- `images/system.design.7/2.png`
- `images/system.design.7/20.png`
- `images/system.design.7/21.png`
- `images/system.design.7/22.png`
- `images/system.design.7/23.png`
- `images/system.design.7/24.png`
- `images/system.design.7/25.png`
- `images/system.design.7/26.png`
- `images/system.design.7/27.png`
- `images/system.design.7/28.png`
- `images/system.design.7/29.png`
- `images/system.design.7/3.gif`
- `images/system.design.7/4.png`
- `images/system.design.7/5.png`
- `images/system.design.7/6.png`
- `images/system.design.7/7.png`
- `images/system.design.7/8.png`
- `images/system.design.7/9.png`

### `images/system.design.8/`

- `images/system.design.8/1.png`
- `images/system.design.8/10.png`
- `images/system.design.8/11.png`
- `images/system.design.8/12.png`
- `images/system.design.8/13.png`
- `images/system.design.8/14.png`
- `images/system.design.8/15.png`
- `images/system.design.8/16.png`
- `images/system.design.8/17.png`
- `images/system.design.8/18.png`
- `images/system.design.8/19.png`
- `images/system.design.8/2.png`
- `images/system.design.8/20.png`
- `images/system.design.8/21.png`
- `images/system.design.8/22.png`
- `images/system.design.8/23.png`
- `images/system.design.8/24.png`
- `images/system.design.8/25.png`
- `images/system.design.8/26.png`
- `images/system.design.8/27.png`
- `images/system.design.8/28.png`
- `images/system.design.8/29.png`
- `images/system.design.8/3.png`
- `images/system.design.8/30.png`
- `images/system.design.8/4.png`
- `images/system.design.8/5.png`
- `images/system.design.8/6.png`
- `images/system.design.8/7.png`
- `images/system.design.8/8.png`
- `images/system.design.8/9.png`

### `images/system.design.9/`

- `images/system.design.9/1.png`
- `images/system.design.9/2.png`
- `images/system.design.9/3.png`
- `images/system.design.9/4.png`
- `images/system.design.9/5.png`
- `images/system.design.9/6.png`
- `images/system.design.9/7.png`
- `images/system.design.9/8.png`
- `images/system.design.9/9.png`

### `patterns/`

- `patterns/README.md`
- `patterns/cloud-design-patterns.md`
- `patterns/contention.md`
- `patterns/high-load-architecture.md`
- `patterns/long-running-tasks.md`
- `patterns/microservices.md`
- `patterns/multi-step-processes.md`
- `patterns/real-time-updates.md`
- `patterns/scaling-reads.md`
- `patterns/scaling-writes.md`

### `playbook/`

- `playbook/README.md`
- `playbook/bottlenecks.md`
- `playbook/cheat-sheet.md`
- `playbook/framework.md`
- `playbook/tradeoffs.md`

### `(repository root)/`

- `resources.md`

### `solutions/`

- `solutions/README.md`
- `solutions/ad-click-aggregator.md`
- `solutions/alert-notification-system.md`
- `solutions/chatgpt.md`
- `solutions/delete-users-data.md`
- `solutions/distributed-cache.md`
- `solutions/dropbox.md`
- `solutions/google-docs.md`
- `solutions/instagram.md`
- `solutions/ip-access-control-gateway.md`
- `solutions/job-scheduler-service.md`
- `solutions/leetcode.md`
- `solutions/live-comments.md`
- `solutions/local-delivery-service.md`
- `solutions/logging-system.md`
- `solutions/mcdonalds.md`
- `solutions/messenger-group.md`
- `solutions/messenger.md`
- `solutions/metrics-monitoring.md`
- `solutions/miro.md`
- `solutions/news-aggregator.md`
- `solutions/news-feed.md`
- `solutions/online-auction.md`
- `solutions/online-chess.md`
- `solutions/payment-system.md`
- `solutions/post-search.md`
- `solutions/rate-limiter.md`
- `solutions/strava.md`
- `solutions/ticketmaster.md`
- `solutions/tinder.md`
- `solutions/top-k.md`
- `solutions/tutoring-marketplace.md`
- `solutions/uber.md`
- `solutions/url-shortener.md`
- `solutions/web-crawler.md`
- `solutions/yelp.md`
- `solutions/youtube.md`

### `tools/`

- `tools/README.md`
- `tools/build.py`
- `tools/check.py`
- `tools/mdlib.py`
- `tools/new_solution.py`

### `tools/tests/`

- `tools/tests/fixture.py`
- `tools/tests/test_build.py`
- `tools/tests/test_check.py`
- `tools/tests/test_mdlib.py`
- `tools/tests/test_new_solution.py`
