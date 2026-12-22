# System Design: Design a Web Search Engine

## 1. Problem Understanding

### Problem Statement
Design a web search engine that crawls the web, builds an inverted index, and returns ranked search results for user queries within a few hundred milliseconds. The system must handle billions of web pages, serve tens of thousands of queries per second, and maintain index freshness of days for most pages and minutes for fast-changing sites.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| What is the scale of the web corpus? | ~50 billion pages (Google-scale) |
| What is the query volume? | ~5 billion queries/day (~58K QPS average, ~116K QPS peak) |
| What latency is acceptable? | p99 < 300ms for search results |
| How fresh must the index be? | Days for most pages, minutes for news/social sites |
| Is personalized search required? | Out of scope for this design (generic web search) |
| Are spelling correction and autocomplete required? | Yes, as optional features |
| What languages are supported? | Initially English; Unicode support for internationalization |
| Is the crawler part of this design? | Crawler is a separate system; we consume its output |

### Scope & Assumptions
**In Scope:**
- Distributed inverted index construction and serving
- Query processing, ranking, and result merging
- Snippet generation for top results
- Results caching for popular queries
- Autocomplete/typeahead suggestions
- Spelling correction

**Out of Scope:**
- Web crawler implementation (separate system)
- Personalized search results
- Image/video search
- Ad serving / sponsored results
- Search analytics and logging
- Multi-language ranking models (English-first)

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| End User | Submits search queries via browser/app; expects fast, relevant results |
| Search Engineer | Manages index builds, ranking models, and serving infrastructure |
| SRE/Operations | Monitors latency, availability, capacity; handles incidents |
| Content Owner | Submits sitemaps, requests recrawl/removal via Search Console |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Crawl web pages and extract text content (handled by separate crawler system) | P0 |
| FR2 | Build and maintain a distributed inverted index mapping terms → document postings | P0 |
| FR3 | Given a text query, return top 10 ranked results with title, URL, and snippet | P0 |
| FR4 | Support query suggestions (autocomplete) as user types | P1 |
| FR5 | Support spelling correction ("did you mean") | P1 |
| FR6 | Support advanced query operators (site:, filetype:, quotes for phrases) | P2 |
| FR7 | Provide Search Console for site owners (sitemap submission, index status) | P2 |
| FR8 | SafeSearch filtering for adult/violent content | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR1 | Search latency (p99) | < 300ms end-to-end |
| NFR2 | Search latency (p50) | < 100ms |
| NFR3 | Availability | 99.99% (four nines) |
| NFR4 | Index freshness (general web) | ≤ 7 days |
| NFR5 | Index freshness (news/social) | ≤ 15 minutes |
| NFR6 | Query throughput | 116K QPS peak |
| NFR7 | Index size | ~125 TB compressed inverted index |
| NFR8 | Durability | No acknowledged write lost |
| NFR9 | Horizontal scalability | Add shards/replicas without downtime |

### Out of Scope
- Personalized ranking based on user history
- Real-time indexing (sub-second)
- Image/video/audio search
- Ad auction and sponsored results
- Cross-language search (English-only MVP)
- Voice search

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| Daily Active Users (DAU) | ~1 billion | Google-scale assumption |
| Queries per Day | 5 billion | Industry estimates |
| Average QPS | 58,000 | 5B / 86,400s |
| Peak QPS (2× avg) | 116,000 | Diurnal + event spikes |
| Autocomplete QPS | ~500K | ~5 keystrokes/query × peak QPS |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| Search queries (read) | 99.9% | Dominant workload |
| Index builds (write) | 0.1% | Batch, offline; ~daily full rebuild |
| Autocomplete reads | High | Served from memory/cache |

### Storage Estimation
| Component | Calculation | Size |
|-----------|-------------|------|
| Raw page text (50B pages × 10 KB) | 50B × 10 KB | 500 TB |
| Compressed inverted index (~25% of text) | 500 TB × 0.25 | **125 TB** |
| Document store (URL, title, metadata) | 50B × ~500 bytes | 25 TB |
| PageRank / authority scores | 50B × 8 bytes | 400 GB |
| Autocomplete trie (in memory) | ~10M top prefixes × 50 bytes | ~500 MB |
| Spelling correction model | N-gram counts | ~10 GB |
| **Total (serving tier)** | | **~150 TB** |
| Crawler raw storage (HTML, 500 KB/page) | 50B × 500 KB | 25 PB (cold storage) |

### Bandwidth Estimation
| Direction | Calculation | Rate |
|-----------|-------------|------|
| Search ingress (queries) | 116K QPS × 500 bytes | ~58 MB/s |
| Search egress (results) | 116K QPS × 10 KB | ~1.16 GB/s |
| Index build (shard replication) | 125 TB / day | ~1.4 GB/s sustained |
| Inter-shard (scatter-gather) | 500 shards × 116K QPS × 1 KB | ~58 GB/s internal |

### Key Observations
1. **Sharding is mandatory**: 125 TB index cannot fit on one machine; 500+ shards at 250 GB/shard
2. **Replicas driven by query load, not storage**: Each shard needs ~116 replicas to handle peak QPS (1K QPS/shard)
3. **Tail latency dominates**: With 500 shards, even 0.1% slow-shard probability means most queries hit a straggler
4. **Caching is critical**: Query popularity follows Zipfian distribution; top 1% queries = 50% of traffic
5. **Index builds are batch/offline**: Serving path reads immutable segments; no write contention during queries

---

## 4. API Design

### API Endpoints

#### Public Search API
```
GET /api/v1/search?q={query}&page={n}&num={results_per_page}&safe={on|off}&lr={lang}
```

**Request Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| q | string | Yes | Search query (UTF-8, max 2048 chars) |
| page | integer | No | Page number (default: 1, max: 100) |
| num | integer | No | Results per page (default: 10, max: 50) |
| safe | string | No | SafeSearch: on/off/moderate (default: moderate) |
| lr | string | No | Language restrict (e.g., lang_en) |
| gl | string | No | Geolocation for local results (ISO country code) |

**Response (200 OK):**
```json
{
  "query": "raft consensus algorithm",
  "corrected_query": null,
  "spelling_correction": null,
  "results": [
    {
      "rank": 1,
      "url": "https://raft.github.io/",
      "title": "Raft Consensus Algorithm",
      "snippet": "Raft is a consensus algorithm that is designed to be easy to understand...",
      "display_url": "raft.github.io",
      "cached_url": "https://webcache.googleusercontent.com/...",
      "rich_snippet": null
    }
  ],
  "pagination": {
    "current_page": 1,
    "total_results": 1250000,
    "next_page": 2
  },
  "search_time_ms": 42,
  "request_id": "abc123-def456"
}
```

#### Autocomplete API
```
GET /api/v1/autocomplete?q={prefix}&limit={n}&client={chrome|firefox|mobile}
```

**Response:**
```json
{
  "prefix": "raft con",
  "suggestions": [
    {"query": "raft consensus", "type": "QUERY"},
    {"query": "raft consensus algorithm", "type": "QUERY"},
    {"query": "raft consensus explained", "type": "QUERY"}
  ],
  "request_id": "xyz789"
}
```

#### Spelling Correction API
```
GET /api/v1/spellcheck?q={query}
```

**Response:**
```json
{
  "original_query": "raft consnesus",
  "corrected_query": "raft consensus",
  "confidence": 0.98
}
```

#### Internal Shard Search API (gRPC)
```protobuf
service ShardSearch {
  rpc Search(ShardSearchRequest) returns (ShardSearchResponse);
}

message ShardSearchRequest {
  string query_id = 1;
  repeated string terms = 2;
  int32 top_k = 3;
  int64 deadline_ms = 4;
  repeated string filter_tags = 5;  // SafeSearch, etc.
}

message ShardSearchResponse {
  string query_id = 1;
  repeated ScoredDoc docs = 2;
  bool timed_out = 3;
  int32 shard_id = 4;
}

message ScoredDoc {
  int64 doc_id = 1;
  float score = 2;
  // Optional: term positions for snippet generation
  map<string, repeated int32> term_positions = 3;
}
```

### Authentication / Authorization
- **Public Search**: No auth required (anonymous)
- **Search Console**: OAuth 2.0 / JWT with site ownership verification
- **Internal APIs**: mTLS between services; API keys for partner integrations

### Pagination / Filtering
- Cursor-based pagination for deep results (after page 10)
- Filter by: site, filetype, date range, language, SafeSearch
- Sort by: relevance (default), date (for news/recency)

### Idempotency
- Search is read-only; naturally idempotent
- Autocomplete/spellcheck: read-only
- Index management APIs (reindex, delete): require idempotency keys

### Error Handling
| HTTP Code | Scenario | Retryable |
|-----------|----------|-----------|
| 200 | Success | N/A |
| 400 | Invalid query (too long, malformed) | No |
| 429 | Rate limit exceeded | Yes (exponential backoff) |
| 500 | Internal error (shard timeouts, coordinator failure) | Yes |
| 503 | Service overloaded / maintenance | Yes |
| 504 | Gateway timeout (coordinator deadline exceeded) | Yes |

---

## 5. Data Model & Database Design

### Core Entities

#### Document (Web Page)
| Field | Type | Description |
|-------|------|-------------|
| doc_id | uint64 | Primary key (assigned at crawl time) |
| url | string | Canonical URL (deduplicated) |
| title | string | Page title (for display) |
| content_hash | bytes(32) | SHA-256 for deduplication |
| page_rank | float | Link authority score (0-1) |
| quality_score | float | Content quality classifier output |
| crawled_at | timestamp | Last crawl timestamp |
| indexed_at | timestamp | When added to serving index |
| language | string | ISO 639-1 code |
| safe_search_label | enum | SAFE, MODERATE, EXPLICIT |
| metadata | map<string,string> | Structured data (schema.org, OpenGraph) |

#### Inverted Index (Posting List)
| Field | Type | Description |
|-------|------|-------------|
| term | string | Normalized token (lowercase, stemmed) |
| postings | list<Posting> | Sorted by doc_id |
| doc_freq | uint32 | Number of documents containing term |
| total_term_freq | uint64 | Total occurrences across corpus |

#### Posting
| Field | Type | Description |
|-------|------|-------------|
| doc_id | uint64 | Document reference |
| term_freq | uint16 | Frequency in this document |
| positions | list<uint32> | Token positions (for phrase queries) |
| fields | bitmask | Title/body/anchor/header flags |

#### Term Statistics (for BM25/IDF)
| Field | Type | Description |
|-------|------|-------------|
| term | string | Primary key |
| doc_count | uint32 | Document frequency |
| collection_freq | uint64 | Total term frequency |

#### Autocomplete Trie Node (In-Memory)
| Field | Type | Description |
|-------|------|-------------|
| prefix | string | Path from root |
| top_queries | list<ScoredQuery> | Top-k suggestions (query + frequency) |
| children | map<char, NodeRef> | Child nodes |

#### ScoredQuery
| Field | Type | Description |
|-------|------|-------------|
| query | string | Full query string |
| frequency | uint64 | Historical count (weekly aggregate) |
| trend_score | float | Recent velocity (for trending) |

### Database Selection & Justification

| Data | Store | Justification |
|------|-------|---------------|
| **Inverted Index (serving)** | **Elasticsearch / OpenSearch (Lucene segments)** | Immutable segments, built-in BM25, distributed sharding, near-real-time refresh, proven at web scale |
| **Document Metadata** | **Bigtable / Cassandra (wide-column)** | Sorted by doc_id for range scans; sparse columns for metadata; petabyte scale; single-row atomicity |
| **PageRank / Authority** | **Bigtable / Cassandra** | Keyed by doc_id; batch updated weekly; read-heavy during ranking |
| **Crawler Raw HTML** | **S3 / GCS (object storage)** | Cold storage; 25 PB; infrequent access; cheap durable storage |
| **Autocomplete Trie** | **Redis Cluster / ElastiCache** | In-memory; sub-ms latency; weekly rebuild; pub/sub for cache invalidation |
| **Spelling Correction** | **Redis + Bigtable** | N-gram counts in Bigtable; hot n-grams cached in Redis |
| **Query Logs / Analytics** | **Kafka → ClickHouse / BigQuery** | Append-only; high throughput; OLAP for trends |
| **Coordination / Metadata** | **etcd / ZooKeeper** | Shard map, cluster state, leader election |

### Schema Design (Elasticsearch Index Mapping)
```json
{
  "settings": {
    "number_of_shards": 500,
    "number_of_replicas": 2,
    "refresh_interval": "30s",
    "index.codec": "best_compression",
    "analysis": {
      "analyzer": {
        "web_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "stop", "porter_stem", "asciifolding"]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "doc_id": { "type": "keyword" },
      "url": { "type": "keyword" },
      "title": { "type": "text", "analyzer": "web_analyzer", "fields": { "raw": { "type": "keyword" } } },
      "body": { "type": "text", "analyzer": "web_analyzer", "index_options": "positions" },
      "anchors": { "type": "text", "analyzer": "web_analyzer" },
      "page_rank": { "type": "float" },
      "quality_score": { "type": "float" },
      "crawled_at": { "type": "date" },
      "language": { "type": "keyword" },
      "safe_search": { "type": "keyword" }
    }
  }
}
```

### Indexing Strategy
| Index | Purpose | Fields |
|-------|---------|--------|
| **Primary (body)** | Full-text search | body, title, anchors |
| **Title-only** | Title boost, site: queries | title.raw |
| **URL** | site:, inurl: operators | url |
| **Anchor text** | Link-based relevance | anchors |
| **Per-field** | Field-restricted search | title, body, url, anchors |

### Partitioning / Sharding
**Strategy: Document-partitioned (term-partitioned is alternative)**

- **500 primary shards** (fixed at index creation)
- Each shard: complete inverted index for ~100M documents (~250 GB)
- **Shard key**: `hash(doc_id) % 500` → uniform distribution
- **Replicas**: 2 per shard (for HA) + additional read replicas (for QPS)
- **Total serving nodes**: 500 × (2 HA + ~115 read) ≈ 58,500 nodes

**Why document-partitioned over term-partitioned?**
| Factor | Document-Partitioned | Term-Partitioned |
|--------|---------------------|------------------|
| Query fanout | All 500 shards | Few shards (per term) |
| Multi-term query | Local intersection | Network shuffle of postings |
| Shard failure impact | Loses subset of docs | Loses complete terms |
| Rebalancing | Move doc ranges | Split/merge term ranges |
| **Verdict** | ✅ Chosen | ❌ |

### Data Lifecycle
| Data | Retention | Policy |
|------|-----------|--------|
| Serving index segments | Until next build | Immutable; old segments deleted after new build activates |
| Document metadata | Permanent | Updated on recrawl |
| PageRank scores | Weekly recompute | Overwritten each iteration |
| Query logs | 13 months | GDPR/privacy compliance; aggregated thereafter |
| Autocomplete trie | Weekly rebuild | Full replacement; old version kept for rollback |
| Crawler raw HTML | 90 days (hot) → 3 years (cold) | Tiered storage: S3 Standard → Glacier |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Layer"]
        Browser[Browser / App]
    end

    subgraph Edge["Edge / Ingress"]
        DNS[DNS / Geo-LB]
        CDN[CDN / Edge Cache]
        LB[Load Balancer]
        GW[API Gateway]
    end

    subgraph Serving["Search Serving Path"]
        Coord[Query Coordinator]
        Cache[(Results Cache<br/>Redis Cluster)]
        Shards[Index Shards × 500<br/>(Lucene Segments)]
        Replicas[Read Replicas × 100+<br/>per Shard]
        Snippet[Snippet Service]
        Ranker[ML Ranker Service]
    end

    subgraph Indexing["Index Building (Batch / Offline)"]
        CrawlerOut[Crawler Output<br/>(S3 / GCS)]
        Indexer[Indexer Pipeline<br/>(MapReduce / Spark)]
        NewSegments[New Index Segments]
    end

    subgraph Auxiliary["Auxiliary Services"]
        AutoComplete[Autocomplete Service<br/>(Trie in Redis)]
        SpellCheck[Spelling Correction<br/>(N-gram Model)]
        PageRank[PageRank Compute<br/>(Spark / Pregel)]
        SafeSearch[SafeSearch Classifier]
        SearchConsole[Search Console API]
    end

    subgraph Storage["Storage Layer"]
        DocStore[(Document Store<br/>Bigtable / Cassandra)]
        RawStore[(Raw HTML Archive<br/>S3 / GCS)]
        LogStore[(Query Logs<br/>Kafka → ClickHouse)]
    end

    Browser --> DNS
    DNS --> CDN
    CDN --> LB
    LB --> GW
    GW --> Coord
    
    Coord --> Cache
    Cache -.->|miss| Coord
    Coord --> Shards
    Coord --> Replicas
    Shards -.->|top-K| Coord
    Replicas -.->|top-K| Coord
    Coord --> Ranker
    Ranker --> Snippet
    Snippet --> DocStore
    Snippet --> Coord
    Coord --> GW
    GW --> LB
    LB --> CDN
    CDN --> Browser

    CrawlerOut --> Indexer
    Indexer --> NewSegments
    NewSegments --> Shards
    NewSegments --> Replicas
    
    PageRank --> DocStore
    PageRank --> Shards
    SafeSearch --> Indexer
    AutoComplete --> Cache
    SpellCheck --> Cache
    SearchConsole --> DocStore
    Coord --> LogStore
```

### AWS-Specific Architecture Diagram
```mermaid
graph TB
    subgraph Client["Client Layer"]
        Browser[Browser / Mobile App]
    end

    subgraph Edge["AWS Edge Network"]
        Route53[Route 53<br/>Latency-based Routing]
        CloudFront[CloudFront CDN<br/>Edge Caching + WAF]
        ALB[Application Load Balancer<br/>TLS Termination]
        APIGW[API Gateway<br/>REST + Throttling + Auth]
    end

    subgraph Serving["Search Serving (ECS Fargate / EKS)"]
        Coord[Query Coordinator<br/>ECS Fargate Service]
        Cache[(ElastiCache Redis<br/>Cluster Mode Enabled)]
        OpenSearch[(Amazon OpenSearch Service<br/>500 Shards, 2+ Replicas)]
        Ranker[ML Ranker<br/>SageMaker Endpoint / ECS]
        Snippet[Snippet Service<br/>ECS Fargate]
    end

    subgraph Indexing["Index Building (Batch)"]
        S3Raw[(S3<br/>Crawler Raw HTML)]
        EMR[EMR / Spark<br/>Indexer Pipeline]
        S3Segments[(S3<br/>New Index Segments)]
        OpenSearchIngest[OpenSearch<br/>Bulk Indexing API]
    end

    subgraph Auxiliary["Auxiliary Services"]
        AutoComplete[Autocomplete<br/>ElastiCache Redis + Lambda]
        SpellCheck[Spell Check<br/>Lambda + ElastiCache]
        PageRank[PageRank<br/>EMR Spark / Neptune]
        SafeSearch[SafeSearch<br/>SageMaker + Lambda]
        SearchConsole[Search Console<br/>AppSync + DynamoDB]
    end

    subgraph Storage["Storage Layer"]
        DynamoDB[(DynamoDB<br/>Document Metadata)]
        S3Archive[(S3 Glacier<br/>Raw HTML Archive)]
        Kinesis[Kinesis Data Streams<br/>Query Logs]
        Firehose[Kinesis Firehose → S3 / OpenSearch]
        Athena[Athena / QuickSight<br/>Analytics]
    end

    subgraph Ops["Observability & Ops"]
        CW[CloudWatch Metrics + Alarms]
        XRay[X-Ray Distributed Tracing]
        CloudTrail[CloudTrail Audit Logs]
        SNS[SNS Alerting]
    end

    Browser --> Route53
    Route53 --> CloudFront
    CloudFront --> ALB
    ALB --> APIGW
    APIGW --> Coord
    
    Coord --> Cache
    Cache -.->|miss| Coord
    Coord --> OpenSearch
    Coord --> Ranker
    Ranker --> Snippet
    Snippet --> DynamoDB
    Snippet --> Coord
    Coord --> APIGW
    APIGW --> ALB
    ALB --> CloudFront
    CloudFront --> Browser

    S3Raw --> EMR
    EMR --> S3Segments
    S3Segments --> OpenSearchIngest
    OpenSearchIngest --> OpenSearch
    
    PageRank --> DynamoDB
    PageRank --> OpenSearch
    SafeSearch --> EMR
    AutoComplete --> Cache
    SpellCheck --> Cache
    SearchConsole --> DynamoDB
    Coord --> Kinesis
    Kinesis --> Firehose
    Firehose --> S3Archive
    Firehose --> Athena

    Coord --> XRay
    OpenSearch --> CW
    Ranker --> CW
    Cache --> CW
    CW --> SNS
    SNS --> Ops
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|---------------|------------|
| **API Gateway** | TLS termination, rate limiting, auth, request routing | API Gateway / Kong / Envoy |
| **Query Coordinator** | Scatter-gather to shards, merge results, deadline enforcement, cache lookup | Custom (Go/Java) on ECS Fargate |
| **Results Cache** | Full result set caching for popular queries (TTL: 5 min) | ElastiCache Redis Cluster |
| **Index Shards (OpenSearch)** | Inverted index storage, BM25 scoring, posting list intersection | Amazon OpenSearch (Lucene) |
| **Read Replicas** | Horizontal read scaling for hot shards | OpenSearch replica shards |
| **ML Ranker** | Neural re-ranking of top 1000 → final top 10 | SageMaker / TensorFlow Serving |
| **Snippet Service** | Fetch document text, generate query-biased snippets | Custom service + Doc Store |
| **Document Store** | URL, title, metadata lookup by doc_id | DynamoDB / Bigtable |
| **Indexer Pipeline** | Batch build inverted index from crawler output | EMR Spark / MapReduce |
| **PageRank Compute** | Weekly link-graph authority computation | EMR Spark / Neptune (graph) |
| **Autocomplete** | Prefix trie with top-k suggestions per node | ElastiCache Redis (in-memory) |
| **Spell Check** | N-gram language model + edit distance | Lambda + Redis cache |
| **SafeSearch** | Content classifier for adult/violent labels | SageMaker + batch labeling |

### Communication Patterns

| Interaction | Pattern | Protocol | Latency Budget |
|-------------|---------|----------|----------------|
| Client → API Gateway | Sync | HTTPS/2 | - |
| Coordinator → Cache | Sync | Redis protocol | < 2ms |
| Coordinator → Shards | Sync (scatter) | gRPC / HTTP | < 50ms (p99) |
| Coordinator → Ranker | Sync | gRPC | < 30ms |
| Ranker → Snippet | Sync | gRPC | < 20ms |
| Snippet → Doc Store | Sync | gRPC / DynamoDB API | < 10ms |
| Indexer → OpenSearch | Async (bulk) | HTTP bulk API | Hours (batch) |
| PageRank → Stores | Async (batch) | Spark write | Hours (batch) |
| Query Logs | Async (fire-and-forget) | Kinesis | < 1ms |

### Request / Data Flow: Search Query

```mermaid
sequenceDiagram
    participant U as User
    participant CF as CloudFront
    participant ALB as ALB
    participant GW as API Gateway
    participant C as Coordinator
    participant RC as Redis Cache
    participant OS as OpenSearch Shards
    participant MR as ML Ranker
    participant SS as Snippet Service
    participant DS as Doc Store (DynamoDB)

    U->>CF: GET /search?q=raft+consensus
    CF->>ALB: Forward (cache miss)
    ALB->>GW: Route + Auth
    GW->>C: SearchRequest
    
    C->>RC: GET cache:normalized_query
    alt Cache Hit
        RC-->>C: Cached Results
        C-->>GW: Response
    else Cache Miss
        C->>OS: Scatter: SearchRequest(terms, topK=50, deadline=80ms)
        par Parallel to all 500 shards
            OS-->>C: Top 50 ScoredDocs (or timeout)
        end
        C->>C: Merge 500×50 → Top 1000 by BM25
        C->>MR: ReRankRequest(top1000, query_features)
        MR-->>C: ReRanked Top 100
        C->>SS: SnippetRequest(top10_doc_ids, query_terms)
        SS->>DS: BatchGetItem(doc_ids)
        DS-->>SS: Document text + metadata
        SS-->>C: Titles + Snippets
        C->>RC: SET cache:normalized_query (TTL=5min)
        C-->>GW: Final Results
    end
    GW-->>ALB: Response
    ALB-->>CF: Response
    CF-->>U: JSON Results
```

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Search Query Processing (Step-by-Step)

1. **Query Reception & Normalization**
   - API Gateway validates, rate-limits, extracts query string
   - Coordinator normalizes: lowercase, Unicode NFC, strip punctuation, expand synonyms
   - Generate cache key: `hash(normalized_query + safe_search + lang + geo)`

2. **Cache Lookup**
   - Check ElastiCache Redis for full rendered results
   - Hit: return immediately (~2ms)
   - Miss: proceed to scatter-gather

3. **Scatter Phase (Parallel to All Shards)**
   - Coordinator sends `ShardSearchRequest` to one replica of each of 500 shards
   - Request includes: query terms, topK=50, deadline=80ms, SafeSearch filter
   - Shard executes:
     - Look up posting lists for each term
     - Intersect starting from rarest term (shortest posting list)
     - Score matches with BM25 (term freq, doc freq, doc length normalization)
     - Return top 50 (doc_id, score, term_positions)

4. **Gather & Merge**
   - Coordinator collects responses as they arrive
   - Shards missing deadline are dropped (partial results acceptable)
   - Merge 500 × 50 = 25,000 candidates → top 1,000 by BM25 score
   - Deduplicate by doc_id (keep highest score)

5. **ML Re-Ranking**
   - Send top 1,000 to ML Ranker with query features
   - Ranker applies: PageRank, quality_score, freshness, click-through rate, BERT-based semantic match
   - Returns top 100 with final scores

6. **Snippet Generation**
   - For top 10 doc_ids, fetch stored content from Document Store (DynamoDB)
   - Extract query-biased snippets using term positions (highlight matching terms)
   - Fallback to title + first 160 chars if positions unavailable

7. **Response Assembly & Caching**
   - Build final JSON with results, pagination, timing
   - Store in Redis cache (TTL 5 min for web, 30 sec for news)
   - Return to client

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent index builds** | Immutable segments; new build writes new segments; atomic alias swap activates new index |
| **Concurrent queries on same shard** | Lucene segments are read-only; multiple threads search concurrently with no locks |
| **Cache stampede** | Redis `SETNX` with short TTL for cache rebuild; only one worker rebuilds, others wait |
| **Shard replica selection** | Coordinator tracks replica health; prefers least-loaded healthy replica |
| **Index updates (near-real-time)** | Refresh interval 30s; new docs visible after refresh; no write blocking reads |

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **Search query** | Eventual (stale reads OK) | Index segments immutable between refreshes; slight staleness acceptable |
| **Index build activation** | Atomic per-shard | Alias swap is atomic; no partial index visible |
| **Document metadata (title, URL)** | Strong (per doc_id) | DynamoDB strongly consistent reads for snippet generation |
| **PageRank scores** | Eventual (weekly batch) | Scores recomputed weekly; serving uses last completed iteration |
| **Autocomplete trie** | Eventual (weekly rebuild) | Full replacement; old version served until new activates |
| **SafeSearch labels** | Eventual (daily batch) | Classifier runs daily; index rebuild picks up new labels |

### Caching Strategy

| Cache Layer | What | TTL | Invalidation | Size |
|-------------|------|-----|--------------|------|
| **CloudFront (Edge)** | Static assets, popular result pages | 1 hour | Cache-Control headers | TBs |
| **Results Cache (Redis)** | Full rendered search results | 5 min (web), 30s (news) | TTL expiry; explicit on index swap | ~500 GB |
| **Shard Request Cache (Lucene)** | Filter bitsets (SafeSearch, language) | Until segment merge | Auto on segment merge | Per-shard heap |
| **Autocomplete Trie (Redis)** | Prefix → top-k suggestions | 1 week (rebuild cycle) | Full rebuild weekly | ~500 MB |
| **Spell Check N-grams (Redis)** | Hot n-gram counts | 1 hour | TTL + background refresh | ~10 GB |
| **Document Store (DynamoDB)** | Doc metadata (title, URL) | N/A (source of truth) | On recrawl update | 25 TB |

**Cache-Aside Pattern for Results Cache:**
```python
def search(query):
    cache_key = make_key(query)
    results = redis.get(cache_key)
    if results:
        return deserialize(results)
    
    # Cache miss - only one coordinator rebuilds
    lock = redis.setnx(f"lock:{cache_key}", "1", ex=10)
    if lock:
        results = do_search(query)
        redis.setex(cache_key, 300, serialize(results))
        redis.delete(f"lock:{cache_key}")
    else:
        # Wait for rebuild
        time.sleep(0.05)
        results = redis.get(cache_key)
        if not results:
            results = do_search(query)  # Fallback
    return deserialize(results)
```

### Asynchronous Processing

| Pipeline | Queue/Stream | Consumer | Retry/DLQ |
|----------|--------------|----------|-----------|
| **Index Build** | S3 → EMR Spark | Indexer workers | Failed tasks retried; DLQ for poison pills |
| **PageRank** | S3 (link graph) → EMR | Spark Pregel | Checkpointed; restart from last iteration |
| **Query Logging** | Kinesis Data Streams | Firehose → S3 / OpenSearch | Kinesis retention 7 days; no DLQ needed |
| **SafeSearch Classification** | S3 (new docs) → SageMaker | Batch transform | Failed docs → manual review queue |
| **Autocomplete Rebuild** | Scheduled (EventBridge) | Lambda → Redis | Full rebuild; old trie kept until new ready |

**Index Build Pipeline (MapReduce/Spark):**
```
Crawler Output (S3: raw HTML + extracted text)
        │
        ▼
Map: Parse → Tokenize → Emit (term, doc_id, tf, positions)
        │
        ▼
Shuffle: Group by term (partition by hash(term) % 500)
        │
        ▼
Reduce: Sort postings by doc_id → Write Lucene segment per shard
        │
        ▼
Output: 500 segment directories (one per shard) in S3
        │
        ▼
Bulk Load: OpenSearch bulk API → New segments activated via alias swap
```

### Failure Scenarios & Recovery

| Failure | Detection | Mitigation | Recovery |
|---------|-----------|------------|----------|
| **Shard node crash** | Health check failure (5s) | Coordinator marks replica unhealthy; routes to other replicas | OpenSearch auto-promotes replica; new replica built from primary |
| **Shard slow (GC pause, disk)** | Request timeout (80ms) | Coordinator drops slow shard; returns partial results | Node recovers; rejoins cluster; segment sync |
| **Coordinator crash** | ALB health check | ALB routes to other coordinator instances | Stateless; new instance picks up immediately |
| **Redis cache node failure** | ElastiCache auto-failover | Cluster mode: automatic primary promotion | Replica promoted; data rebuilt from shards on next miss |
| **Index build failure** | EMR step failure alert | Alert on-call; retry from last checkpoint | Re-run failed partitions; full rebuild if corruption |
| **Network partition (AZ loss)** | Health checks + CloudWatch | Multi-AZ deployment; Route53 fails over | Traffic shifts to healthy AZ; OpenSearch cross-AZ replicas serve |
| **Query log pipeline backlog** | Kinesis ConsumerLag metric | Scale Firehose / add shards | Auto-scaling; catch up when load drops |
| **ML Ranker OOM / crash** | Health check + error rate | Circuit breaker: fallback to BM25-only ranking | Restart ranker; SageMaker auto-scales endpoints |

### Bottleneck Analysis

| Bottleneck | Symptom | Solution |
|------------|---------|----------|
| **Tail latency (straggler shards)** | p99 > 300ms due to slowest shard | Hedged requests: send duplicate to 2nd replica after 40ms; drop shards missing deadline |
| **Hot shard (popular terms)** | One shard CPU 100%, others idle | Term-partitioned index for top 10K terms; or add read replicas for hot shards |
| **Deep pagination** | Page 100 requests slow | Disallow deep pagination; use cursor-based; search_after in OpenSearch |
| **Index build time** | Full rebuild > 24 hours | Incremental builds: only reindex changed docs; parallel Spark jobs |
| **Memory pressure (Lucene)** | Frequent GC, OOM | Off-heap doc values; reduce segment count via force_merge; increase heap |
| **Autocomplete memory** | Redis OOM | Compress trie (DAWG); shard by prefix; evict low-frequency prefixes |
| **Snippet generation latency** | Doc store latency spikes | Async prefetch top 20; cache hot documents in Redis |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **API Gateway** | Auto-scaling group (CPU > 70%) | Request rate |
| **Query Coordinator** | ECS Fargate service auto-scaling | CPU / request latency |
| **OpenSearch Shards** | Fixed at 500 (index creation); add read replicas | Query QPS per shard > 800 |
| **Read Replicas** | OpenSearch replica count per shard | Shard CPU > 60% or p99 latency > 50ms |
| **ElastiCache Redis** | Cluster mode: add shards | Memory > 70% or CPU > 60% |
| **ML Ranker** | SageMaker endpoint auto-scaling | Invocations per instance > 1000/min |
| **Snippet Service** | ECS Fargate auto-scaling | Request queue depth |
| **Indexer (EMR)** | Add core nodes | Job duration > SLA |

### Load Balancing

| Level | Strategy |
|-------|----------|
| **Global (User → Edge)** | Route 53 latency-based routing + geo-proximity |
| **Edge (CloudFront → ALB)** | Round-robin across healthy ALB AZs |
| **ALB → Coordinators** | Least outstanding requests (ALB default) |
| **Coordinator → Shards** | Coordinator tracks per-replica latency; prefers fastest healthy replica |
| **Coordinator → Ranker** | gRPC client-side load balancing (round-robin with health) |

### Fault Tolerance

| Component | Redundancy | Failover Time | Data Loss |
|-----------|------------|---------------|-----------|
| **API Gateway** | Multi-AZ (3+) | < 30s (DNS TTL) | None (stateless) |
| **Coordinators** | 3+ AZs, min 10 instances | < 10s (ALB health check) | None (stateless) |
| **OpenSearch Primary** | 1 primary + 2 replicas per shard (cross-AZ) | < 1min (auto-promote) | None (synced replication) |
| **OpenSearch Replicas** | Multiple per shard | Immediate (client retries) | None |
| **ElastiCache** | Cluster mode: 3+ shards, replica per shard | < 30s (auto-failover) | Possible (async replication) |
| **DynamoDB** | 3 AZs, global tables optional | < 1s | None (synchronous) |
| **S3** | 3+ AZs, 99.999999999% durability | N/A | None |

### Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO (Recovery Time Objective)** | < 15 min | Multi-AZ active-active; automated failover |
| **RPO (Recovery Point Objective)** | < 1 min (serving) / 1 hour (index) | Synchronous replication for serving; S3 versioning for index segments |
| **Backup Strategy** | Daily snapshots | OpenSearch automated snapshots to S3; DynamoDB PITR |
| **Multi-Region** | Active-active (2 regions) | Route 53 failover; OpenSearch cross-cluster replication; DynamoDB global tables |
| **Chaos Engineering** | Monthly | Simulate AZ loss, node failure, network partition |

### Performance Optimization

| Optimization | Impact |
|--------------|--------|
| **Hedged requests** | Reduces p99 from 300ms → 150ms by masking stragglers |
| **Early termination** | Coordinator stops waiting for slow shards at deadline |
| **Posting list skip pointers** | Lucene built-in; speeds up intersection for common terms |
| **Block-max WAND** | Lucene 8+; skips low-scoring blocks during scoring |
| **Force merge to 1 segment** | Before read-only serving; reduces segment count, faster search |
| **Doc values for sorting** | Off-heap; fast sorting by PageRank, date |
| **Filter caching (Lucene)** | Caches SafeSearch/language bitsets; reused across queries |
| **Quantized vectors (if hybrid)** | HNSW with PQ for semantic search; 10x memory reduction |
| **Connection pooling** | gRPC/HTTP keep-alive; reduces handshake overhead |

---

## 9. Security & Data Protection

### Authentication
- **Public Search**: No authentication (anonymous access)
- **Search Console**: OAuth 2.0 with Google/Email identity; site ownership verification via DNS TXT / HTML meta tag
- **Internal Services**: mTLS (SPIFFE/SPIRE); JWT for service-to-service calls

### Authorization
| Resource | Model |
|----------|-------|
| **Search Results** | Public (no auth); SafeSearch filtering by user preference |
| **Search Console** | Role-based: Owner, Full User, Restricted User |
| **Index Management APIs** | Admin-only; requires MFA |
| **Query Logs Access** | Restricted to analytics team; PII redacted |

### Data Encryption
| State | Method |
|-------|--------|
| **In Transit** | TLS 1.3 everywhere (ALB, API Gateway, gRPC, Redis, OpenSearch, DynamoDB) |
| **At Rest (OpenSearch)** | AES-256 (AWS KMS managed keys) |
| **At Rest (DynamoDB)** | AES-256 (AWS managed) |
| **At Rest (S3)** | SSE-S3 / SSE-KMS |
| **At Rest (ElastiCache)** | In-transit TLS; at-rest encryption (Redis 6+) |

### PII / Sensitive Data
- **Query Logs**: IP hashed (SHA-256 + salt); user IDs pseudonymized; full query text retained for analytics
- **Search Console Data**: Site ownership tokens encrypted; access logged
- **Personalization Data**: Out of scope (not stored)
- **Data Minimization**: Only store what's needed for ranking (click signals aggregated, not per-user)

### Abuse Prevention
| Threat | Mitigation |
|--------|------------|
| **Bot Scraping** | Rate limiting (API Gateway: 100 req/min/IP); CAPTCHA challenge on anomaly |
| **Query Flooding** | Per-client quotas; exponential backoff on 429 |
| **Malicious Queries** | Input validation (length, charset); WAF rules (SQLi, XSS) |
| **Index Poisoning** | Crawler validates content; SafeSearch classifier; manual removal API |
| **DDoS** | CloudFront + Shield Advanced; ALB rate-based rules |

### Audit Logging
- **CloudTrail**: All API Gateway, IAM, KMS, S3 management actions
- **Application Logs**: Structured JSON with correlation IDs; search queries (hashed IP), admin actions
- **Access Logs**: ALB, CloudFront, OpenSearch slow logs
- **Retention**: 1 year hot (CloudWatch), 7 years cold (S3 Glacier)

---

## 10. Observability & Operations

### Metrics

| Category | Key Metrics | Alert Threshold |
|----------|-------------|-----------------|
| **Latency** | p50, p95, p99 search latency; coordinator, shard, ranker, snippet breakdown | p99 > 300ms for 5min |
| **Availability** | Success rate (2xx / total); error rate by code (5xx, 429) | Success rate < 99.9% |
| **Throughput** | QPS (total, per shard); autocomplete QPS | QPS > 120K (capacity planning) |
| **Cache** | Hit rate (results, autocomplete, spellcheck); eviction rate | Results cache hit rate < 40% |
| **OpenSearch** | Shard health (green/yellow/red); segment count; merge rate; heap usage; CPU | Any red shard; heap > 80% |
| **Index Freshness** | Max doc age in serving index; build lag | Max age > 7 days (web) / 15 min (news) |
| **Ranker** | Inference latency; error rate; model version | p99 > 50ms; error rate > 1% |
| **Infrastructure** | CPU, memory, disk, network per service | Standard thresholds |

### Logging
- **Format**: Structured JSON (ECS format)
- **Fields**: `timestamp`, `service`, `trace_id`, `span_id`, `level`, `message`, `attrs`
- **Correlation**: `trace_id` propagated via gRPC metadata / HTTP headers (W3C TraceContext)
- **Sampling**: 100% errors; 10% success (tail-based sampling for latency)
- **PII Redaction**: Query text hashed in logs; full text only in secure analytics pipeline

### Distributed Tracing
- **Tool**: AWS X-Ray / OpenTelemetry → Jaeger
- **Coverage**: Client → API Gateway → Coordinator → Shards → Ranker → Snippet → Doc Store
- **Key Spans**: 
  - `search.query` (root)
  - `coordinator.scatter_gather`
  - `shard.search` (per shard, sampled)
  - `ranker.inference`
  - `snippet.generate`
  - `docstore.lookup`

### Alerting

| Alert | Severity | Runbook |
|-------|----------|---------|
| **Search p99 > 300ms** | Critical | Check shard health; hedged requests enabled?; ranker latency? |
| **Shard status RED** | Critical | OpenSearch dashboard; check disk, heap, network; restart node |
| **Results cache hit rate < 40%** | Warning | Check Redis memory/CPU; cache key distribution; TTL appropriate? |
| **Index build failed** | Critical | EMR step logs; retry failed partitions; check S3 permissions |
| **Ranker error rate > 1%** | Critical | SageMaker endpoint logs; rollback model version; fallback to BM25 |
| **Coordinator error rate > 0.5%** | Warning | Check downstream dependencies; circuit breakers? |
| **Autocomplete rebuild failed** | Warning | Lambda logs; Redis memory; manual rebuild trigger |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Sudden latency spike** | X-Ray trace → identify slow span (shard? ranker? snippet?) | If shard: check GC, disk, CPU; if ranker: scale endpoint; if snippet: check DynamoDB |
| **Partial results returned** | Coordinator logs show shard timeouts | Verify hedged requests working; add read replicas to slow shards |
| **Index corruption (bad segment)** | OpenSearch logs: `CorruptIndexException` | Restore from last snapshot; reindex affected shard |
| **Cache stampede (thundering herd)** | Redis CPU spike; many `SETNX` failures | Increase lock TTL; add jitter; pre-warm cache for known hot queries |
| **Ranker model regression** | A/B metrics show CTR drop | Rollback to previous model version via SageMaker; canary deploy |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale | Alternatives Considered |
|----------|--------|-----------|------------------------|
| **Index Partitioning** | Document-partitioned (500 shards) | Independent shards; partial results OK; simpler rebalancing | Term-partitioned (better for rare terms, but complex multi-term queries) |
| **Serving Engine** | OpenSearch (Lucene) | Mature, proven at scale; BM25 + ML rerank; ecosystem | Custom inverted index (huge engineering cost); Solr (less cloud-native) |
| **Ranking Architecture** | Two-phase: BM25 on shards → ML rerank top 1K | Latency budget: BM25 fast & parallel; ML only on small candidate set | Single-phase ML (too slow); Pure BM25 (lower quality) |
| **Cache Strategy** | Full result caching (not fragment) | Query skew: top 1% queries = 50% traffic; simple invalidation | Fragment caching (complex); No cache (insufficient capacity) |
| **Index Build** | Batch (daily/weekly) with immutable segments | Decouples write from read; no write contention during queries | Near-real-time (complex, write amplification); Streaming (not needed for web) |
| **Shard Count** | Fixed at 500 (index creation) | Predictable operations; avoids re-sharding | Dynamic sharding (OpenSearch doesn't support split easily) |
| **Replica Strategy** | 2 HA replicas + dynamic read replicas | HA for durability; read replicas for QPS scaling | Fixed high replica count (wasteful at low load) |
| **Snippet Generation** | On-demand for top 10 only | Expensive (doc fetch + processing); only needed for display | Pre-computed snippets (stale, storage heavy) |
| **Autocomplete** | Weekly trie rebuild in Redis | Sub-ms latency; query popularity changes slowly | Real-time trie updates (complex, memory pressure) |
| **Spelling Correction** | N-gram + edit distance (not ML) | Fast, explainable, low resource | Transformer-based (slow, overkill for typo correction) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Term-partitioned index** | Multi-term queries require network shuffle of posting lists; complex; tail latency worse |
| **Single-phase neural ranking** | BERT inference on 25K candidates × 500 shards = impossible latency |
| **Cassandra for inverted index** | No native BM25; no posting list intersection; secondary indexes insufficient |
| **Real-time indexing (per-doc)** | Write amplification; segment merging contention; not needed for web freshness (days OK) |
| **Elasticsearch on self-managed EC2** | Operational burden; OpenSearch managed handles upgrades, snapshots, scaling |
| **DynamoDB for posting lists** | Item size limit (400 KB); posting lists for common terms exceed; no sorted range scan on term |
| **Bloom filter for cache misses** | Results cache key space too large; false positives waste capacity |
| **Graph-based PageRank in Neptune** | Overkill; Spark Pregel on link graph (S3) is simpler and cheaper for weekly batch |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Fixed shard count (500)** | Cannot increase without full reindex | Plan for 3-5 years growth; 250 GB/shard leaves headroom |
| **Approximate scoring (per-shard IDF)** | Relevance varies slightly across shards | Global IDF correction in ranker; acceptable for web search |
| **Deep pagination disabled** | Users can't go past page 100 | Cursor-based `search_after` for infinite scroll use cases |
| **Weekly autocomplete rebuild** | Misses trending queries within week | Separate "trending" layer with hourly updates (future) |
| **No personalization** | Same results for all users | Out of scope; would require user profile service + per-user ranking |
| **English-only ranking** | Poor quality for non-English queries | Unicode tokenization; language-specific analyzers (future) |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **Hybrid vector + keyword search** | High | Semantic matching for paraphrase queries; HNSW in OpenSearch 2.9+ |
| **Real-time indexing for news** | Medium | Minutes-level freshness for news vertical; separate index + merge |
| **Personalized ranking** | High | User embeddings + learning-to-rank; requires auth + profile service |
| **Multi-language support** | Medium | Per-language analyzers; language detection at query time |
| **Query understanding (BERT)** | High | Intent classification; entity extraction; structured results |
| **Federated search (verticals)** | Medium | Separate indices for images, news, shopping; unified coordinator |
| **Cost optimization (tiered storage)** | Medium | Cold shards to UltraWarm (S3-backed); hot shards on NVMe |
| **Serverless coordinator (Lambda)** | Low | Scale-to-zero for low-traffic periods; cold start mitigation |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Document-partitioned inverted index** across 500 fixed shards — enables independent shard failure, simple scaling via read replicas, and acceptable partial results
2. **Two-phase ranking**: BM25 scatter-gather on all shards → ML rerank on merged top 1,000 — meets 300ms p99 budget while achieving high relevance
3. **Immutable Lucene segments with batch index builds** — decouples write path (crawler/indexer) from read path (serving); no write contention during queries
4. **Full result caching in Redis** with 5-min TTL — exploits Zipfian query distribution; top 1% queries serve 50% of traffic from cache
5. **Hedged requests + deadline-based shard dropping** — masks tail latency from straggler shards; trades minimal recall for predictable p99

### Biggest Technical Challenges
1. **Tail latency at scale**: 500 shards × 116K QPS means even 0.1% slow-shard probability affects most queries → solved by hedged requests and deadline dropping
2. **Index freshness vs. build cost**: 125 TB index rebuild daily is expensive → incremental builds + separate "fast-fresh" index for news
3. **Ranking quality vs. latency**: Neural models too slow for 25K candidates → two-phase with cheap BM25 filter
4. **Hot shard problem**: Popular terms concentrate load → read replicas + term-partitioned overlay for top terms (future)
5. **Operational complexity**: 58K+ serving nodes → managed OpenSearch + heavy automation + chaos engineering

### Key Trade-offs
| Traded | For | Why |
|--------|-----|-----|
| **Strong consistency** | Availability + latency | Eventual consistency acceptable for search; users tolerate stale results |
| **Exact scoring (global IDF)** | Shard independence + speed | Per-shard IDF approximation; corrected in ranker |
| **Deep pagination** | Performance + simplicity | `search_after` cursor for infinite scroll; page 100+ rarely used |
| **Real-time indexing** | Batch simplicity + read performance | Web freshness requirement is days, not seconds |
| **Personalization** | Scale + privacy | Anonymous search first; personalization as opt-in layer later |

### Potential Follow-up Questions
1. **How would you handle real-time indexing for breaking news?**
   - Separate "fast index" (small, frequently rebuilt) merged at query time with main index
2. **How does the system handle a query like "site:example.com raft"?**
   - Coordinator rewrites to filter by `url` field; executes on all shards; merges
3. **What if a single term ("the") has a massive posting list?**
   - Stop word removal at index time; skip pointers in Lucene; block-max WAND skips low-score blocks
4. **How do you update PageRank without downtime?**
   - Computed offline in Spark; written to Doc Store; ranker reads new scores on next query (eventual)
5. **How would you add semantic/vector search?**
   - HNSW index in OpenSearch alongside inverted index; hybrid retrieval (BM25 + k-NN) with reciprocal rank fusion
6. **What's the cost model for 58K OpenSearch nodes?**
   - ~$2-3M/month for r6g.2xlarge equivalents; optimized with UltraWarm for cold shards, Savings Plans
7. **How do you handle multilingual queries?**
   - Language detection → route to language-specific analyzer; Unicode tokenization; per-language indices (future)
8. **What happens during an index build cutover?**
   - New segments built in parallel; atomic alias swap per shard; zero-downtime; old segments deleted after verification