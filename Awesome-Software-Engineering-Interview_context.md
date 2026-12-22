# Repository Context Guide: Awesome-Software-Engineering-Interview

## Purpose and shape

`Awesome-Software-Engineering-Interview` is a compact, link-driven study guide for software-engineering interviews. It collects external reading, videos, and practice problems across coding and data structures, computer-science fundamentals, low- and high-level design, and behavioral interviewing. Most repository content is an organized index rather than original tutorials, implementations, or runnable software.

The tracked repository has **seven files, all Markdown files at the root**, and no tracked subdirectories. The files total approximately **1,845 lines / 86 KB**. The subjects connect as a preparation path: `Coding.md` builds algorithm and data-structure practice; `CodingCompanyTopQuestions.md` offers employer-oriented problem sets; `CSFundamentals.md` catalogs systems and database/network knowledge; `LowLevelDesign.md` and `SystemDesign.md` cover object/component-level and distributed/system-level design respectively; and `Behavioral.md` addresses experience-based interview answers. `README.md` is the index and contribution/license note.

## Tracked-file inventory and contents

### Repository index and interview preparation

#### `README.md` — purpose, navigation, contribution, and license note

Introduces the goal of bringing interview-preparation resources together in one place and links to the six topic documents. It lists future/planned areas (company-specific low-level design, company-specific interview questions, behavioral preparation, mock-interview platforms, and résumé building), then invites pull requests to add or improve topics, fix errors, and add sections. It gives the maintainer’s GitHub, YouTube, and LinkedIn links.

The README’s license paragraph says the content is provided under **Creative Commons Attribution 4.0 International (CC BY 4.0)**, attributes copyright to Karan Garg (2017), and clarifies that the personal repository’s license is from the maintainer, not Microsoft. This is a statement in the README; there is no separate tracked `LICENSE` file.

#### `Behavioral.md` — behavioral question bank

Starts with links explaining the **STAR** answer format (Situation, Task, Action, Result), then groups sample prompts and external references by company:

- **Facebook/Meta:** project challenges and accomplishments, conflict, feedback, responsibility, and difficult colleagues.
- **Google:** helping colleagues, defining success, advocacy, user awareness, adapting to changing requirements, proposing production approaches, and overcoming difficult issues.
- **Amazon:** a large prompt collection touching on ownership, deadlines, mistakes, trust, trade-offs, decisions with limited data, helping others, innovation, risk, learning, setbacks, and pressure. It includes links to external question collections.
- **Microsoft:** explicitly recommends **STAR(R)**, with the final “R” for reflection; prompts include project architecture and a project that did not ship, plus an official Microsoft resource.

This is a question/reference list, not a set of model answers or a rubric. Some themes recur, which can help candidates prepare reusable stories, but the file does not map every prompt to a formal competency framework.

#### `CodingCompanyTopQuestions.md` — employer-grouped coding links

Organizes direct LeetCode problem links under **Google, Amazon, Microsoft, Facebook/Meta, and Goldman Sachs**. Each section is presented as a set of problems associated with that employer; the entries are links rather than solutions, annotations, or difficulty classifications. The first four employer sections contain 50 listed links each, while the Goldman Sachs section is substantially longer (about 100 entries), despite the file title “Company Top 50 Questions.” Many problems recur across employers, including LRU cache, merge intervals, number of islands, and median-of-two-sorted-arrays. This can be used after or alongside the topic-based progression in `Coding.md`, but the repository does not explain the provenance, recency, or ranking methodology of the company associations.

### Technical study references

#### `Coding.md` — structured DSA/coding self-paced guide

The title calls this a “Structured Self-Paced Guide.” Its recurring format is topic headings followed by theory/tutorial links and/or practice-problem links, with many problem lists divided into **Easy, Medium, and Hard**. It has no embedded code solutions or runnable exercises.

The sections proceed through:

1. **Asymptotic notation and complexity:** best/average/worst-case analysis and time/space complexity, with theory links and practice questions.
2. **Maths:** digit and palindrome operations, factorial/GCD/primes/factors, sieve, and exponentiation references; practice spans basic arithmetic/number properties through integer parsing, multiplication, and integer break.
3. **Arrays:** a broad easy-to-hard LeetCode set covering basic scans and transformations, intervals, sums, matrix traversal, combinations, duplicate detection, and harder array techniques.
4. **Two pointers:** a short collection around partitioning, sorting colors, substring replacement, visible points, and subarrays with distinct values.
5. **Binary search:** theory is implicit in the practice set, ranging from square root and standard search to rotated arrays, answer-space searches, order statistics, and difficult partition/search problems.
6. **Sorting:** links cover language/library sorting APIs, stability, and bubble, selection, insertion, merge, quick, heap, cycle, counting, radix, and bucket sorts.
7. **Hashing:** introductory material, open addressing, and collision handling.
8. **Linked lists:** singly, doubly, and circular-list theory plus easy/medium/hard exercises such as reversal, intersection, cycle handling, flattening, random-pointer cloning, and group reversal.
9. **Stacks and queues:** introductory material and problems from bracket validation and stack/queue conversions through monotonic-stack and sliding-window applications.
10. **Trees:** binary-tree traversal, shape and path properties, ancestors, level-order variants, iterators, and serialization, grouped by difficulty.
11. **Binary search trees:** insertion, deletion, floor/ceiling references and problems about range sums, validation, order statistics, and unique/recovered trees.
12. **Heaps:** binary-heap and priority-queue references, construction complexity and applications, followed by selection, scheduling, network-delay, streaming-median, merge, and skyline exercises.
13. **Greedy algorithms:** introductory tutorials/videos and scheduling, activity-selection, coin, knapsack, platform, and job-sequencing exercises.
14. **Bit manipulation:** tutorials and exercises involving powers of two, power sets, set-bit counts, division, and the most-significant bit.
15. **Backtracking:** general material plus knight tour, subset sum, maze, N-Queens, and Sudoku references; practice includes combinations, subsets, permutations, parentheses, and Sudoku.
16. **Dynamic programming:** introductory resources and pattern/problem collections; practice covers rod cutting, subarrays, subsequences, knapsack, paths, coin change, subset sum, word break, edit distance, matrix-chain multiplication, egg dropping, and palindrome partitioning.
17. **Graphs:** representation/traversal, shortest paths, spanning trees, connectivity and cut vertices, Eulerian paths, topological sorting, and union-find theory; exercises range from connectivity and courses to weighted paths and critical connections.
18. **Strings:** easy-to-hard practice around string construction, palindromes, substring windows, anagrams, pattern matching (Rabin–Karp, KMP, Z), and related problems.
19. **Trie:** insertion/search/deletion theory and prefix, DNS-cache, filesystem, unique-row, and character-stream exercises.
20. **Segment tree:** range sums/queries, lazy propagation, persistence, and update/query problem links.
21. **BIT (Fenwick tree):** one- and two-dimensional structures, range updates, and practice links.

The labels and topic boundaries provide a study sequence, but no schedule, completion tracking, solutions, or prerequisite guidance is supplied. The many external links mean the guide depends on third-party sites remaining available.

#### `CSFundamentals.md` — operating systems, DBMS, and networking index

This file is divided into three large subject areas and is primarily an external-resource bibliography:

- **OS:** history/functions/goals and types; UNIX; process management and states; CPU scheduling (FCFS, SJF, LRTF, round robin, priority, multilevel queue); threads and multithreading; synchronization (critical sections, IPC, semaphores, Peterson’s algorithm, producer-consumer, dining philosophers, readers-writers, locks, priority inversion); deadlocks (detection, prevention/avoidance, Banker’s algorithm, recovery); file access/allocation; memory partitioning, swapping, paging, segmentation, virtual memory, page tables/replacement, Belady’s anomaly, and thrashing; secondary storage, disks, scheduling and spooling; I/O/device management; protection/security; multiprocessor and parallel processing; and miscellaneous interview-question collections.
- **DBMS:** introduction and architectures; data models, schema, data independence, ER diagrams and their reduction; generalization/specialization/aggregation; keys and functional dependencies/canonical cover; normal forms, multivalued dependencies, integrity and denormalization; transactions, ACID, conflict/view serializability and concurrency control; deadlock, dirty reads, starvation, and recovery; distributed databases; SQL and relational algebra; and miscellaneous interview/SQL-question links.
- **Computer Network:** fundamentals, goals, internet/web, topology, analog/digital transmission, OSI and TCP/IP; framing, MAC, access protocols, switching, CSMA, sliding windows/ARQ, Manchester encoding, error detection/correction, and multiplexing; internetworking, IP addressing/IPv4/IPv6, fragmentation, ICMP, routing and protocols, NAT, ARP, packet flows, and AAA; TCP handshake/connection, transport responsibilities, UDP, P2P, congestion and error control; servers and application protocols (SMTP, DNS, HTTP/HTTPS, FTP, localhost, SNMP); and security concepts including CIA, RSA, firewalls, and basic network attacks.

Headings and links create a useful topical checklist and direct readers to tutorial-style sources (including GeeksforGeeks, Javatpoint, InterviewBit, and others). The document does not itself teach these concepts, establish a canonical order, or validate the accuracy and currentness of linked material. Several heading/link typos and irregularities are present in the source.

#### `LowLevelDesign.md` — object-oriented and low-level design

Begins with links for **OOP concepts** and the **SOLID principles**, followed by a design-pattern catalogue. Pattern links are grouped into **creational** (factory method, abstract factory, builder, object pool, prototype, singleton), **structural** (adapter, bridge, composite, decorator, facade, flyweight, private class data, proxy), and **behavioral** (chain of responsibility, command, iterator, interpreter, mediator, memento, null object, observer, state, strategy, template method, visitor), with introduction/classification links.

The design-question section links to case studies such as parking lot, elevator, library management, online shopping, Stack Overflow, movie ticket booking, ATM, airline, blackjack/deck of cards, hotel, restaurant, chess, brokerage, car rental, LinkedIn, Cricinfo, and Facebook. A later “Top Questions” subsection lists Microsoft prompts, including multiplayer Sudoku, LRU/LFU, in-memory cache, Snake and Ladder, exception classes/tests, money splitting, notification service, message queue, and terminal/command-prompt design. The file ends with a link to a collection of 55+ low-level-design/machine-coding solutions.

The resources are references to external videos, articles, and repositories; there are no in-repository class diagrams, example implementations, or worked solutions. A few external URLs may be malformed or stale (for example, the movie-ticket case-study URL contains an apparent typo in its repository path).

#### `SystemDesign.md` — high-level and distributed-system design

The first section, **Theory/Basics**, links to a system-design cheatsheet and primer and then groups foundational topics: client/server, proxies, data and data flow, database categories, application/service anatomy, APIs and REST, caching/invalidation/eviction, queues and pub/sub, performance metrics, failures, scaling, replication, CAP, sharding strategies, consistent hashing, and capacity estimation.

**Advanced Techniques** links cover Bloom filters, cache stampedes, request coalescing, multi-tier caching, consistent hashing, and count-min sketches. **Actual Questions** groups designs by stated difficulty: easy examples (chess, tic-tac-toe, elevator); medium examples (Uber, Instagram, Messenger, URL shortener, Dropbox/Drive, news feed, surge pricing, Airbnb, distributed queue, rate limiter, distributed cache); and hard examples (YouTube/Netflix and web crawler).

The remaining sections provide deeper supporting material:

- **Database internals:** selected articles/resources on Cassandra data modeling, writes/reads and LSM trees; Redis persistence, transactions, partitioning and clustering; Elasticsearch architecture and use cases; PostgreSQL MVCC/partitioning; and MongoDB trade-offs.
- **Good reads (databases):** data-store selection and comparisons among Redis/Aerospike, Elasticsearch/MongoDB, and MongoDB/CouchDB.
- **Interesting blogs:** company engineering-blog indexes and case studies/articles touching Kafka, rate limiting, streaming compression, WhatsApp, Netflix, microservices, feeds, Twitter, Instagram/Cassandra, Jepsen, distributed transactions/locking, and garbage collection.
- **Real World System Videos:** talks on Google infrastructure, Facebook load balancing, Netflix microservices, DynamoDB, and Twitter timelines.
- **Milestone Research Papers:** linked papers on GFS, Dynamo, MapReduce, TAO, Kafka, Bigtable, and Spark.

This guide complements `LowLevelDesign.md`: it emphasizes system boundaries, scale, distributed behavior, storage, and real-world architectures rather than object models and design patterns. It is still an annotated link collection rather than an in-repository system-design tutorial; most “examples” are external case studies, talks, and papers.

## Assets, formats, and workflow

- **Tracked formats/assets:** all seven tracked files are plain-text Markdown. Their substantive content consists of headings, short explanatory labels, bullets, and external hyperlinks. There are no tracked diagrams, images, PDFs, source-code examples, datasets, or binaries.
- **Setup and tests:** no application, dependency manifest, build script, automated tests, lint configuration, or local execution workflow is present in the tracked inventory. Reading and following the linked resources is the implied use.
- **Contribution workflow:** `README.md` invites pull requests for new questions/topics, improvements, error fixes, section improvements, and new sections. It does not specify a branch, review, formatting, or test procedure.
- **External dependencies:** LeetCode, GeeksforGeeks, YouTube, blogs, GitHub repositories, papers, and other sites are linked rather than copied. Availability, paywalls, login requirements, changed content, and link rot are outside this repository’s control. This guide describes the checked-in links, not the current contents of linked destinations.

## Licensing and caveats

The README declares **CC BY 4.0**, with a 2017 copyright notice for Karan Garg and a note that the grant is personal rather than employer-issued. No separate license file or per-resource provenance/rights table is tracked. Because the repository aggregates links to third-party material, the README’s statement should not be read as establishing the license of the linked websites, videos, papers, or repositories.

The material is a broad, informal collection rather than a maintained syllabus: it contains repeated problem links, inconsistent difficulty/coverage, occasional spelling and formatting mistakes, and some external URLs that may be broken. The company-question file’s “Top 50” title does not match the substantially longer Goldman Sachs section, and company associations are not sourced or dated. The README also points at a mixture of `Software-Engineering-Interview-Primer` and `Awesome-Software-Engineering-Interview` repository paths, so some internal-looking links may lead to a related repository rather than this clone.

## Inspection coverage

The inspection enumerated the Git-tracked tree and read all seven tracked Markdown files in full; the 25.6 KB `Coding.md` was read in bounded line ranges (1–310 and 311–610). All tracked files were readable text. There are **no unreadable or oversized opaque tracked files**, and there are no tracked non-Markdown assets or subdirectories to summarize. This inventory and coverage statement concern tracked repository content; they do not assert that external links were visited or that untracked/local files are part of the repository’s maintained content.
