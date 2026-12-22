# Repository context: `system-design-master-plan`

## Purpose and shape

This repository is a visual learning roadmap for people developing system-design and large-scale architecture skills. Its core deliverable is a set of tall flowcharts: one map introduces distributed-systems concepts and practice problems, while another lays out a structured approach to solving a design problem. It is educational reference material, not an implementation library: the tracked tree contains diagrams, their editable sources, a short README, and a code of conduct, but no application code or lesson-by-lesson written course.

The README presents the project as a guide to becoming more proficient at large-scale design. It embeds `img/banner.svg` followed by `img/roadmap-new.svg`; an older `roadmap.png` embed remains commented out. The assets include multiple differently named diagram versions, so the repository does not establish a formal release/version history for each chart.

## Directory and file inventory

There are 12 tracked files under the repository root, `img/`, and `src/`. The `.git/` directory is repository metadata, not project content.

### Repository root

- **`.gitignore`** — one rule, `.DS_Store`, for excluding macOS Finder metadata.
- **`README.md`** — a short project introduction explaining the learning-roadmap goal. It displays the SVG banner and the newer SVG roadmap; the older PNG roadmap is present as a commented-out Markdown image. It provides no installation, build, or contribution instructions.
- **`CODE_OF_CONDUCT.md`** — a Contributor Covenant v1.4–adapted conduct policy. It describes the pledge, expected and unacceptable behavior, maintainer responsibilities, scope, enforcement and attribution. It includes a reporting contact in the file; the policy itself is not a software license.

### `img/` — published visual assets

- **`banner.svg`** (975 × 323 SVG) — decorative vector banner used by the README. Its artwork is represented by paths and a rectangle rather than readable SVG text.
- **`roadmap-new.svg`** (975 × 7,163 SVG) — the newer tall roadmap linked from the README. It is composed primarily of vector shapes and paths and contains an embedded PNG data resource; its text is outlined/otherwise not available as ordinary SVG text nodes. The rendered sibling `roadmap-new.png` makes the chart’s content visible.
- **`roadmap-new.png`** (949 × 6,967 PNG) — raster rendering of the newer, dark-background chart. Bright category boxes, pale detail boxes and blue connectors organize a top-to-bottom path: foundational systems topics, design exercises, a problem-solving method, and continued learning. The chart includes basics and distributed-system properties; networks and protocols; storage, proxies, caching, availability, consistency/CAP, CDNs, load balancing, observability and rate limiting; then practice designs and design-interview steps.
- **`roadmap.svg`** (816 × 2,862 SVG) — a text-bearing vector chart with 156 foreign-object label groups, corresponding closely in subjects and label wording to `src/roadmap.xml`. Its text remains selectable/extractable, unlike the largely outlined text in `roadmap-new.svg`.
- **`roadmap.png`** (816 × 2,872 PNG) — a white-background raster chart presenting the systems-concepts and design-exercise path. It uses blue connectors, yellow topic boxes and lighter category/detail boxes. Its content covers distributed-system basics, networking, metrics and core architecture components before a list of example design problems and a problem-solving sequence. The README’s reference to this image is currently commented out.
- **`system-design-header.png`** (3,014 × 1,258 PNG) — a dark title graphic reading “SYSTEM DESIGN MASTER PLAN,” with the subtitle “ROADMAP TO BECOME A SYSTEM DESIGN AND ARCHITECTURE MASTER.” It is a standalone header asset and is not embedded by the current README.
- **`system-design.png`** (5,364 × 31,693 PNG) — a very large raster chart with the same broad system-design roadmap subject as `src/system-design.excalidraw`. The available image viewer could not render this file, so its appearance and individual labels were not independently checked. The paired editable Excalidraw source was readable and provides the chart’s text/content outline.

### `src/` — editable diagram sources

- **`roadmap.xml`** (179,223 bytes) — diagrams.net/draw.io XML (`mxfile`) with one diagram named `Page-1`, 362 `mxCell` entries and associated geometry. Its text labels and structure correspond closely to `img/roadmap.svg` and the older roadmap rendering. In addition to topic names, it captures many specific prompts and subtopics:
  - **Foundations and distributed systems:** what system design is, why and how to start; horizontal versus vertical scaling; high- versus low-level design; monoliths versus microservices; decoupling, extensibility and master/slave architecture; resource sharing, openness, concurrency, scalability, fault tolerance and transparency.
  - **Core architecture topics:** IP/TCP/UDP, HTTP/HTTPS, DNS, REST/RPC; latency, throughput and metrics; storage, data shapes and availability, SQL versus NoSQL, memory estimation, sharding, replication, MapReduce and ACID; availability and single points of failure; proxies (including NGINX and HAProxy); cache benefits and cache-aside/read-through/write-through/write-back/write-around strategies; CDN push/pull; consistency, consistent hashing and CAP; load-balancing policies and layers; logging/monitoring, polling/streaming and rate limiting.
  - **Practice prompts:** designs for a vending machine, URL shortener, traffic-control system, Pastebin, Twitter/Instagram, Drive/Dropbox, chat, video streaming, ATM, rate limiter, Twitter search, web crawler, news feed, WeChat, Tinder, spreadsheet, Yelp/nearby friends, ride sharing, Booking.com, Airbnb, deployment systems, GitHub, multiplayer card games, Redis-like key-value storage, Google Docs and Mint.com.
  - **Problem-solving sequence:** clarify requirements and scope; estimate capacity (read/write ratio, traffic, QPS, storage and bandwidth); define APIs/system interfaces; model entities and data; draw a high-level design; work through detailed design questions about partitioning, cache, hot users and load balancing; identify single points of failure and bottlenecks, replication and monitoring; continue learning.
- **`system-design.excalidraw`** (360,464 bytes) — Excalidraw v2 JSON source (491 elements: 124 lines, 157 rectangles, 158 text elements and 52 ellipses; none marked deleted). It is a separate, editable flowchart source from the diagrams.net XML. The chart connects a “better engineer” foundation through systems topics, a substantial exercise list, a “solve the problem” section and continued learning. Its labels overlap substantially with the other roadmap but include some distinct wording/details, such as gRPC in an API prompt and identifying block storage for photos and videos. Its source metadata identifies Excalidraw as the authoring application.

## How the material fits together

The concept roadmap is meant to build background before the learner tackles design exercises. Its component-level topics—networking, storage, caching, proxies, availability, consistency, CDNs, balancing and monitoring—supply the vocabulary and trade-offs that recur in the exercise list. The final problem-solving branch turns that knowledge into a repeatable workflow: clarify what to build and at what scale, estimate capacity, define interfaces and data, sketch the architecture, detail component choices, and review resilience and operational visibility.

The files appear to preserve more than one chart/editing track rather than a single canonical source: `roadmap.xml` and `roadmap.svg` share draw.io-style structure and closely matching labels; `system-design.excalidraw` and `system-design.png` share a filename stem and correspond in subject; and the README currently promotes the separate `roadmap-new` SVG/PNG pair. Topic ordering, wording and detail vary among these artifacts. No changelog or source-to-export procedure explains which variants supersede the others.

## Setup, contribution and testing

No setup or build is required to read the published diagrams. No package/dependency manifest, rendering script, test suite, CI configuration, or `CONTRIBUTING` guide is present in the tracked tree. The XML is editable in diagrams.net/draw.io, and the JSON identifies itself as an Excalidraw document; these are format-based observations, not documented contributor instructions. The repository does not describe how exported images are generated or validated.

## Licensing and caveats

- No `LICENSE` file or explicit license grant for the diagrams or other project content is present in the tracked inventory. The code of conduct’s Contributor Covenant attribution does not license the project assets.
- The code of conduct is adapted from Contributor Covenant v1.4 and links to its source and FAQ.
- The assets are not all equivalent exports: the README promotes `roadmap-new.svg`, the older `roadmap.png` link is commented out, and two editable source formats are present. Check the relevant diagram directly before treating any one version as authoritative.
- The charts are visual summaries and prompts rather than worked solutions or a complete narrative course. Some roadmap content uses compressed terminology and varied wording; readers may need supplementary material to resolve concepts or verify design advice.

## Inspection coverage and limitations

All 12 tracked files and all three project-content directories (`/`, `img/`, `src/`) were inventoried. Text documentation was read; the diagrams.net XML, SVG structure/labels and Excalidraw JSON/text elements were inspected; and the visible PNGs `roadmap.png`, `roadmap-new.png` and `system-design-header.png` were opened. `system-design.png` was too large for the available image viewer (5,364 × 31,693), so that raster’s visual appearance and fine-grained content remain unverified; its paired Excalidraw source was inspected to summarize its subject. The embedded PNG payload in `roadmap-new.svg` was not separately extracted, though the corresponding rendered `roadmap-new.png` was visually inspected.
