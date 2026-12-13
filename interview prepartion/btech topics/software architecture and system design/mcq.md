# Software Architecture and System Design — MCQ Quiz (Numerical)

> Open in **Markdown preview** (`Ctrl+Shift+V` in VS Code) so answers stay hidden until clicked.
>
> Original questions, modeled on recurring system-design-interview and university-exam numerical patterns (back-of-the-envelope QPS/storage/bandwidth estimation, load-balancing/caching math, availability "nines," rate-limiting algorithms, pagination/index cost comparisons) — not claimed citations to specific papers. This subject overlaps in places with the Cloud Computing, Distributed Systems, and DBMS question banks (quorum math, 2PC, consistent hashing, SLA availability); the questions here are reframed around architecture-decision and capacity-planning scenarios rather than repeated verbatim. Modules with little genuine numerical content (architectural qualities, SOLID/DRY/KISS definitions, architectural-style trade-offs) are flagged with a coverage note rather than padded with filler.

---

## Module 1: Foundations of Software Architecture

**1.** The "4+1" architectural view model is named for 4 views plus 1. How many total views does it define?

A. 5
B. 4
C. 1
D. 6

<details><summary>Answer</summary>

**A — 5.** The 4+1 view model (Kruchten) decomposes an architecture into separate concerns so each stakeholder sees only what matters to them, instead of one overloaded diagram.

**Views counted:**

| View | What it captures |
|---|---|
| Logical | Key abstractions / object model |
| Process | Concurrency, processes, threads |
| Development | Module/package organization |
| Physical (deployment) | Mapping to hardware/nodes |
| +1 (Use-case/scenario) | Ties the other 4 together via key scenarios |

Total views = 4 core + 1 use-case view = **5**.

</details>

**2.** A project adopts roughly 1 new Architecture Decision Record (ADR) every 2 weeks. Over a 6-month (26-week) project, approximately how many ADRs accumulate?

A. 13
B. 6
C. 26
D. 12

<details><summary>Answer</summary>

**A — 13.** An Architecture Decision Record (ADR) captures a significant design choice and its rationale, so ADR volume over a project is just a rate × duration calculation.

Formula: `Total ADRs = Project duration / Cadence per ADR`

Step 1 → Project duration = 26 weeks
Step 2 → Cadence = 1 ADR per 2 weeks
Step 3 → `26 / 2 = 13`

Final answer: **13 ADRs**.

</details>

**3.** An architecture review checklist evaluates 5 "ilities" (scalability, availability, reliability, maintainability, security) for each of 8 microservices. How many total ility-assessments are performed?

A. 40
B. 13
C. 5
D. 8

<details><summary>Answer</summary>

**A — 40.** Architecture reviews often score each quality attribute ("ility") per service independently so trade-offs are tracked per-service rather than as one blended judgment.

Formula: `Total assessments = Ilities × Microservices`

Step 1 → 5 ilities (scalability, availability, reliability, maintainability, security)
Step 2 → 8 microservices
Step 3 → `5 × 8 = 40`

Final answer: **40 ility-assessments**.

*Coverage note: what the "ilities" mean, stakeholder concerns, and the purpose of ADRs are conceptual — this module's calculable content is assessment/documentation volume, as above.*

</details>

---

## Module 2: Design Principles and Patterns

**4.** A Singleton's `getInstance()` is called 1,000 times across an app's lifetime. How many actual object constructions occur?

A. 1
B. 1,000
C. 999
D. 0

<details><summary>Answer</summary>

**A — 1.** The Singleton pattern guarantees a class has exactly one instance and a single global access point — `getInstance()` is designed to construct once and thereafter return the cached instance.

Step 1 → First call to `getInstance()`: no instance exists yet → constructor runs (1 construction)
Step 2 → Calls 2 through 1,000: instance already exists → constructor skipped, cached reference returned

Final answer: **1 construction**, regardless of how many of the 1,000 calls occur.

</details>

**5.** An Observer-pattern Subject has 12 registered Observers. One state-change event fires. How many `update()` calls are made?

A. 12
B. 1
C. 13
D. 144

<details><summary>Answer</summary>

**A — 12.** The Observer pattern lets a Subject broadcast state changes to all dependents without knowing their concrete types — each registered Observer is notified independently on every event.

Formula: `update() calls = Registered observers × Events fired`

Step 1 → Observers = 12
Step 2 → Events fired = 1
Step 3 → `12 × 1 = 12`

Final answer: **12 `update()` calls**.

</details>

**6.** A Factory-pattern method has a `switch` with 6 product-type cases plus a `default` branch (7 total decision outcomes). Using the simple "branches + 1" cyclomatic-complexity rule, what is its cyclomatic complexity?

A. 7
B. 6
C. 8
D. 13

<details><summary>Answer</summary>

**A — 7.** Cyclomatic complexity estimates the number of linearly independent paths through code — and therefore the minimum number of test cases needed for full branch coverage — by counting decision branches plus one baseline path.

Formula: `Cyclomatic complexity = Decision branches + 1`

Step 1 → 6 `case` branches (one per product type)
Step 2 → `+1` baseline path
Step 3 → `6 + 1 = 7`

Final answer: **cyclomatic complexity = 7**.

</details>

**7.** Following the Open/Closed Principle, a base class is extended by 4 existing subclasses; each of 3 new features adds exactly 1 new subclass (no existing code modified). How many total classes exist after adding all 3 features?

A. 7
B. 4
C. 3
D. 12

<details><summary>Answer</summary>

**A — 7.** The Open/Closed Principle says modules should be open for extension but closed for modification — new behavior is added via new subclasses rather than by editing existing code, so the class count only ever grows additively.

Formula: `Total classes = Existing subclasses + New subclasses added`

Step 1 → Existing subclasses = 4
Step 2 → New subclasses (1 per feature × 3 features) = 3
Step 3 → `4 + 3 = 7`

Final answer: **7 total classes**.

</details>

**8.** A system with 20 domain entities splits into 4 bounded contexts (avg. 5 entities each). A 5th context is created by splitting one context's 5 entities into groups of 2 and 3. How many bounded contexts exist now, and what's the new average entities/context?

A. 5 contexts; average 4 entities/context
B. 4 contexts; average 5 entities/context
C. 6 contexts; average 3.33 entities/context
D. 5 contexts; average 5 entities/context

<details><summary>Answer</summary>

**A.** A Bounded Context (DDD) is a boundary within which a domain model stays consistent; splitting one context into finer-grained ones changes the context count but not the total entities, which are simply regrouped.

**Context count:**

| Step | Contexts |
|---|---|
| Start | 4 |
| Remove the context being split | 4 − 1 = 3 |
| Add the 2 new halves | 3 + 2 = 5 |

Entities: unchanged at 20 total (just redistributed as groups of 2 and 3).

Average entities/context = `Total entities / Total contexts = 20 / 5 = 4`.

Final answer: **5 contexts; average 4 entities/context**.

*Coverage note: SOLID/DRY/KISS/YAGNI as design philosophies, and which GoF pattern fits a given scenario, are judgment calls, not calculations — the module's calculable content is call-count/class-count tracing, as above.*

</details>

---

## Module 3: Architectural Styles

**9.** In a microservices request, a call fans out **sequentially** to 5 downstream services, each adding 20 ms network latency. What is the total added latency, versus a monolith's in-process call (≈0 ms)?

A. 100 ms
B. 20 ms
C. 5 ms
D. 0 ms

<details><summary>Answer</summary>

**A — 100 ms.** Sequential (synchronous, one-after-another) fan-out means each downstream hop adds its latency on top of the previous one — total latency is the sum of all hops, unlike an in-process monolith call which pays no network cost.

Formula: `Total latency = Hops × Latency per hop`

Step 1 → Hops = 5
Step 2 → Latency per hop = 20 ms
Step 3 → `5 × 20 ms = 100 ms`

Final answer: **100 ms** added latency (versus near-zero for an in-process monolith call).

</details>

**10.** If the same 5 downstream calls are made **in parallel** instead (no dependency between them), what is the total added latency?

A. 20 ms
B. 100 ms
C. 4 ms
D. 5 ms

<details><summary>Answer</summary>

**A — 20 ms.** When independent downstream calls have no dependency on each other, issuing them concurrently lets their latencies overlap — the critical path is bounded by the *slowest* single call, not the sum of all of them.

Formula: `Total latency = max(latency of each parallel call)`

Step 1 → All 5 calls take 20 ms each and start simultaneously
Step 2 → `max(20, 20, 20, 20, 20) = 20 ms`

Final answer: **20 ms** added latency.

</details>

**11.** Refactoring from a 10-service SOA into microservices splits each coarse-grained service into an average of 4 finer-grained services. How many total microservices result?

A. 40
B. 10
C. 4
D. 14

<details><summary>Answer</summary>

**A — 40.** Decomposing a coarse-grained SOA into microservices trades fewer, larger deployable units for many smaller, independently deployable ones — the total count multiplies by the average split factor.

Formula: `Total microservices = Original services × Avg. split factor`

Step 1 → Original coarse-grained services = 10
Step 2 → Average split per service = 4
Step 3 → `10 × 4 = 40`

Final answer: **40 microservices**.

</details>

**12.** In an event-driven architecture, 1 event is published to a topic with 6 subscribers. How many total handler invocations occur for this single event?

A. 6
B. 1
C. 7
D. 36

<details><summary>Answer</summary>

**A — 6.** In an event-driven architecture, the publisher doesn't know or care how many consumers exist (decoupling) — the broker/topic delivers one independent copy of each event to every subscriber.

Formula: `Handler invocations = Events published × Subscribers`

Step 1 → Events published = 1
Step 2 → Subscribers = 6
Step 3 → `1 × 6 = 6`

Final answer: **6 handler invocations**.

*Coverage note: choosing between monolithic, layered, SOA, serverless, and hexagonal architecture is a qualitative trade-off discussion — the module's calculable content is fan-out/latency arithmetic, as above.*

</details>

---

## Module 4: System Design Fundamentals

**13.** 3 servers (S1, S2, S3) receive 10 requests via round-robin starting at S1. How many requests does each server get?

A. S1=4, S2=3, S3=3
B. S1=3, S2=3, S3=4
C. Equal 3.33 each
D. S1=10, others 0

<details><summary>Answer</summary>

**A.** Round-robin load balancing distributes requests to backend servers in a fixed repeating order, which spreads load evenly when servers have equal capacity — but the remainder of `requests / servers` means the cycle doesn't always divide evenly.

Formula: cycle through servers in order, wrapping back to S1 after S3.

| Request # | Server assigned |
|---|---|
| 1 | S1 |
| 2 | S2 |
| 3 | S3 |
| 4 | S1 |
| 5 | S2 |
| 6 | S3 |
| 7 | S1 |
| 8 | S2 |
| 9 | S3 |
| 10 | S1 |

Tally: S1 → requests 1,4,7,10 = **4**; S2 → 2,5,8 = **3**; S3 → 3,6,9 = **3**.

Final answer: **S1=4, S2=3, S3=3**.

</details>

**14.** Weighted round robin: 2 servers with weights 3:1 (S1:S2). Of 20 incoming requests, how many go to each?

A. S1=15, S2=5
B. S1=10, S2=10
C. S1=16, S2=4
D. S1=12, S2=8

<details><summary>Answer</summary>

**A.** Weighted round robin extends plain round robin by giving each server a share of traffic proportional to its declared weight (e.g., its capacity), instead of an equal 1-for-1 turn.

Formula: `Requests to server = Total requests × (server weight / total weight)`

| Server | Weight | Share | Requests |
|---|---|---|---|
| S1 | 3 | 3/4 | `20 × 3/4 = 15` |
| S2 | 1 | 1/4 | `20 × 1/4 = 5` |

Final answer: **S1=15, S2=5**.

</details>

**15.** Cache hit latency = 5 ms, cache miss (DB fetch) = 50 ms, hit ratio = 80%. What is the effective average latency?

A. 14 ms
B. 27.5 ms
C. 5 ms
D. 50 ms

<details><summary>Answer</summary>

**A — 14 ms.** Effective (expected) latency for a cache-backed system is the probability-weighted average of the hit and miss costs — a higher hit ratio pulls the average closer to the fast hit latency.

Formula: `Effective latency = (hit ratio × hit latency) + (miss ratio × miss latency)`

| Component | Probability | Latency | Contribution |
|---|---|---|---|
| Cache hit | 0.80 | 5 ms | `0.8 × 5 = 4 ms` |
| Cache miss | 0.20 | 50 ms | `0.2 × 50 = 10 ms` |
| **Total** | | | `4 + 10 = 14 ms` |

Final answer: **14 ms** effective average latency.

</details>

**16.** Cache-aside with TTL=60 sec; source data updates every 20 sec on average. How many updates could occur within one full TTL window (i.e., how stale could a cached value get right before refresh)?

A. ≈3 updates
B. ≈1 update
C. ≈60 updates
D. ≈0.33 updates

<details><summary>Answer</summary>

**A — ≈3.** In cache-aside with a TTL, a cached value isn't invalidated when the source changes — it simply lives until the TTL expires, so staleness is bounded by how many source updates can happen within one TTL window.

Formula: `Updates within TTL ≈ TTL window / Avg. update interval`

Step 1 → TTL window = 60 sec
Step 2 → Average update interval = 20 sec
Step 3 → `60 / 20 = 3`

Final answer: **≈3 updates** could occur before the stale cached value is refreshed.

</details>

**17.** 100 million user records are sharded (by user_id hash) across 50 shards. How many records per shard on average?

A. 2,000,000
B. 50,000,000
C. 2,000
D. 100,000,000

<details><summary>Answer</summary>

**A — 2,000,000.** Sharding distributes a dataset across multiple independent databases/nodes (typically by a hash of the key) so each shard holds a fraction of the total — the average shard size is simply the total divided by the shard count.

Formula: `Records per shard = Total records / Number of shards`

Step 1 → Total records = 100,000,000
Step 2 → Shards = 50
Step 3 → `100,000,000 / 50 = 2,000,000`

Final answer: **2,000,000 records/shard** on average.

</details>

**18.** Vertical scaling to a premium large instance (32 cores) costs $3,200/month. Horizontal scaling to 4 commodity servers (8 cores each = 32 cores total) costs $700/server. What is the monthly savings choosing horizontal?

A. $400
B. $800
C. $0
D. $3,200

<details><summary>Answer</summary>

**A — $400.** Vertical scaling (one bigger machine) and horizontal scaling (many smaller machines) can deliver the same raw capacity at different total cost — comparing the two totals reveals which is more cost-efficient.

Formula: `Savings = Vertical cost − Horizontal total cost`

| Option | Calculation | Monthly cost |
|---|---|---|
| Vertical (1 × 32-core) | given | $3,200 |
| Horizontal (4 × 8-core) | `4 × $700` | $2,800 |
| **Savings** | `$3,200 − $2,800` | **$400** |

Final answer: **$400/month saved** choosing horizontal scaling.

</details>

**19.** A system has N=5 replicas. For strong consistency via `R + W > N`, if W=3, what is the minimum integer value of R?

A. 3
B. 2
C. 1
D. 5

<details><summary>Answer</summary>

**A — 3.** The quorum condition `R + W > N` guarantees that any read set and any write set overlap on at least one replica, ensuring a read always sees the latest write — this is the core mechanism behind tunable/strong consistency in quorum-based replicated systems.

Formula: `R > N − W`

Step 1 → `N − W = 5 − 3 = 2`
Step 2 → `R` must be strictly greater than 2, so the smallest integer is `R = 3`
Step 3 → Check: `R + W = 3 + 3 = 6 > 5` ✓

Final answer: **R = 3** (minimum).

</details>

**20.** A read-replica lags the primary by ~200 ms on average. 1,000 reads/sec hit the replica, and 5% of them occur within 200 ms of a write to the same data (risking a stale read). How many potentially-stale reads occur per second?

A. 50
B. 200
C. 1,000
D. 5

<details><summary>Answer</summary>

**A — 50.** Replication lag creates a window after a write during which a read-replica may still return the pre-write value — the stale-read rate is the fraction of reads that happen to fall inside that lag window.

Formula: `Stale reads/sec = Total reads/sec × Fraction within lag window`

Step 1 → Reads/sec = 1,000
Step 2 → Fraction at risk = 5% = 0.05
Step 3 → `1,000 × 0.05 = 50`

Final answer: **50 potentially-stale reads/sec**.

</details>

**21.** A consistent-hashing ring has 10 nodes. Adding an 11th node remaps approximately what fraction of keys (the new node's fair share, `1/(n+1)`)?

A. ≈9.1%
B. ≈10%
C. ≈50%
D. ≈100%

<details><summary>Answer</summary>

**A — ≈9.1%.** Consistent hashing maps both nodes and keys onto a hash ring so that adding or removing a node only reassigns the keys that fall in its arc, rather than reshuffling (almost) everything the way naive `hash(key) % N` would.

Formula: `New node's fair share ≈ 1 / (n + 1)`

Step 1 → Existing nodes `n` = 10
Step 2 → After adding the 11th node, total = 11
Step 3 → `1 / 11 ≈ 0.0909 ≈ 9.1%`

Final answer: **≈9.1%** of keys remapped — this minimal-remapping property is exactly why consistent hashing is preferred over naive mod-N hashing when nodes are added/removed.

</details>

---

## Module 5: Distributed Systems Concepts for Architects

**22.** A cluster has 7 nodes using Raft/Paxos consensus. What is the minimum quorum (majority) required?

A. 4
B. 3
C. 7
D. 5

<details><summary>Answer</summary>

**A — 4.** Consensus protocols like Raft/Paxos require a majority (quorum) of nodes to agree before a decision is committed, which guarantees any two quorums overlap and prevents split-brain.

Formula: `Quorum = ⌊n/2⌋ + 1`

Step 1 → `n = 7`, so `⌊7/2⌋ = 3`
Step 2 → `3 + 1 = 4`

Final answer: **minimum quorum = 4 nodes**.

</details>

**23.** A 2PC distributed transaction has 1 coordinator and 6 participants (prepare+vote in Phase 1, commit+ack in Phase 2 = 4 messages/participant total). How many total messages are exchanged?

A. 24
B. 12
C. 6
D. 48

<details><summary>Answer</summary>

**A — 24.** Two-Phase Commit (2PC) coordinates an atomic commit across multiple participants by running a prepare/vote round followed by a commit/ack round — the message overhead scales linearly with the number of participants.

Formula: `Total messages = Participants × Messages per participant`

| Phase | Messages per participant |
|---|---|
| Phase 1: prepare + vote | 2 |
| Phase 2: commit + ack | 2 |
| **Total per participant** | **4** |

Step → `6 participants × 4 messages = 24`

Final answer: **24 total messages**.

</details>

**24.** A Saga with 5 sequential steps fails at step 4, after steps 1–3 succeeded. How many compensating transactions must run to undo the completed work?

A. 3
B. 4
C. 5
D. 1

<details><summary>Answer</summary>

**A — 3.** The Saga pattern replaces a single distributed transaction with a sequence of local transactions, each paired with a compensating action that undoes it if a later step fails — this avoids holding distributed locks across services.

| Step | Status | Compensation needed? |
|---|---|---|
| 1 | Succeeded | Yes — undo |
| 2 | Succeeded | Yes — undo |
| 3 | Succeeded | Yes — undo |
| 4 | Failed | No — never committed |
| 5 | Never ran | No |

Compensations run in reverse order: 3 → 2 → 1.

Final answer: **3 compensating transactions**.

</details>

**25.** A queue receives messages at 500/sec but the consumer processes only 300/sec. After 10 minutes of this imbalance, how large is the backlog?

A. 120,000
B. 200,000
C. 3,000
D. 18,000

<details><summary>Answer</summary>

**A — 120,000.** When a queue's arrival rate exceeds its consumer's processing rate, the backlog grows at the rate of the imbalance (surplus) — this is the basic queuing-theory signal that consumers need to scale out or arrivals need to be throttled.

Formula: `Backlog = (Arrival rate − Processing rate) × Time`

| Quantity | Value |
|---|---|
| Arrival rate | 500/sec |
| Processing rate | 300/sec |
| Surplus rate | `500 − 300 = 200/sec` |
| Duration | `10 min × 60 = 600 sec` |
| **Backlog** | `200 × 600 = 120,000` |

Final answer: **120,000 messages backlogged**.

</details>

**26.** A token bucket has capacity=100, refill rate=10 tokens/sec, and starts full. A burst of 150 requests arrives instantly. How many are allowed immediately, and how many are rejected?

A. 100 allowed; 50 rejected
B. 150 allowed; 0 rejected
C. 50 allowed; 100 rejected
D. 10 allowed; 140 rejected

<details><summary>Answer</summary>

**A.** The token-bucket rate-limiting algorithm allows bursts up to the bucket's capacity (stored tokens) but caps any burst beyond that, since each request must consume one available token.

Formula: `Allowed = min(Burst size, Bucket capacity)`; `Rejected = Burst size − Allowed`

Step 1 → Bucket starts full: 100 tokens available
Step 2 → Burst = 150 requests arrive instantly
Step 3 → `Allowed = min(150, 100) = 100`; `Rejected = 150 − 100 = 50`

Final answer: **100 allowed; 50 rejected**.

</details>

**27.** Using the same token bucket (refill=10 tokens/sec) once the burst has emptied it, what sustained request rate can the system support long-term?

A. 10/sec
B. 100/sec
C. 150/sec
D. 0/sec

<details><summary>Answer</summary>

**A — 10/sec.** Once the bucket's stored burst capacity is used up, requests can only be admitted as fast as new tokens are added — so the refill rate becomes the sustainable (steady-state) throughput ceiling.

Step 1 → Burst capacity (100 tokens) is fully drained
Step 2 → New tokens arrive only at the refill rate = 10/sec
Step 3 → Sustained throughput = refill rate = 10/sec

Final answer: **10 requests/sec** sustained long-term.

</details>

**28.** A leaky bucket queue has capacity=50, leak (processing) rate=5/sec. Requests arrive at 20/sec for 10 seconds (200 total arrivals). How many are leaked (processed) versus dropped (overflow), and how many remain queued at the end?

A. 50 leaked; 100 dropped; 50 still queued
B. 200 leaked; 0 dropped; 0 queued
C. 100 leaked; 50 dropped; 50 queued
D. 50 leaked; 150 dropped; 0 queued

<details><summary>Answer</summary>

**A.** The leaky-bucket algorithm smooths bursty arrivals into a constant output rate: requests queue up to a fixed capacity and drain ("leak") at a steady rate, while anything beyond capacity overflows and is dropped.

Formula: `Leaked = Leak rate × Duration` (while queue is non-empty); `Dropped = Arrivals − Leaked − Still queued`

| Quantity | Value | Calculation |
|---|---|---|
| Total arrivals | 200 | `20/sec × 10 sec` |
| Net inflow rate | 15/sec | `20 − 5` |
| Time to fill 50-capacity queue | ≈3.33 sec | `50 / 15` |
| Time queue stays full | ≈6.67 sec | remaining of the 10 sec |
| Leaked (processed) | 50 | `5/sec × 10 sec` (constant leak, queue never empties) |
| Still queued at t=10s | 50 | queue is full at end |
| **Dropped (overflow)** | **100** | `200 − 50 − 50` |

Final answer: **50 leaked; 100 dropped; 50 still queued**.

</details>

**29.** A payment API's idempotency keys are valid for 24 hours. A client retries the same request 3 times within 5 minutes due to network flakiness. How many actual charges occur (assuming the first succeeds and is properly cached/deduped)?

A. 1
B. 3
C. 2
D. 0

<details><summary>Answer</summary>

**A — 1.** Idempotency keys let a client safely retry a request without risk of duplicate side effects — the server recognizes a repeated key and returns the cached result instead of reprocessing the operation.

Step 1 → Attempt 1: new idempotency key → request processed, charge occurs, result cached
Step 2 → Attempt 2 (retry within 5 min, same key): recognized as duplicate → cached result returned, no reprocessing
Step 3 → Attempt 3 (same key): same as attempt 2

Final answer: **1 actual charge**, regardless of 3 retried requests.

</details>

---

## Module 6: API Design and Communication

**30.** A REST endpoint returns a full 2 KB user object, but the client needs only 300 bytes of it. What percentage of the transferred payload is "wasted" (over-fetched)?

A. ≈85.4%
B. ≈15%
C. ≈50%
D. ≈100%

<details><summary>Answer</summary>

**A — ≈85.4%.** Over-fetching happens when a fixed REST response shape returns more fields than a given client actually needs — wasted percentage is the unused portion of the payload, which is exactly the problem GraphQL's client-specified queries are designed to solve.

Formula: `Wasted % = (Transferred − Needed) / Transferred`

Step 1 → Transferred = 2 KB = 2,048 bytes
Step 2 → Needed = 300 bytes
Step 3 → `(2,048 − 300) / 2,048 = 1,748 / 2,048 ≈ 0.854`

Final answer: **≈85.4%** of the payload is wasted.

</details>

**31.** A mobile screen needs data from 4 separate REST endpoints (100 ms RTT each), called **sequentially** (400 ms total). A single GraphQL query fetches everything in 1 round trip (100 ms). What time is saved?

A. 300 ms
B. 100 ms
C. 400 ms
D. 0 ms

<details><summary>Answer</summary>

**A — 300 ms.** Each network round trip carries fixed latency (RTT) overhead; when a client must call several REST endpoints sequentially, those RTTs stack up, whereas a single aggregated query (GraphQL, or a BFF) pays that RTT cost only once.

| Approach | Calculation | Total time |
|---|---|---|
| 4 sequential REST calls | `4 × 100 ms` | 400 ms |
| 1 GraphQL query | 1 round trip | 100 ms |
| **Time saved** | `400 − 100` | **300 ms** |

Final answer: **300 ms saved**.

</details>

**32.** API v1 is deprecated with a 6-month linear sunset, declining from 100% to 5% of traffic. At month 3 (the midpoint), what percentage of 1,000,000 daily calls still use v1?

A. 525,000
B. 500,000
C. 50,000
D. 950,000

<details><summary>Answer</summary>

**A — 525,000.** A linear sunset ramps traffic down (or up) at a constant rate over the migration window, so the share of traffic remaining at any point in time is a straight-line interpolation between the start and end percentages.

Formula: `v1 share at time t = Start% − (Start% − End%) × (t / Total duration)`

Step 1 → Start = 100%, End = 5%, decline range = `100 − 5 = 95` points
Step 2 → At midpoint `t/Total = 3/6 = 0.5`: `95 × 0.5 = 47.5` points declined
Step 3 → `v1 share = 100 − 47.5 = 52.5%`
Step 4 → `1,000,000 × 0.525 = 525,000`

Final answer: **525,000 calls/day** still on v1 at the midpoint.

</details>

**33.** A 1,000-byte JSON message is typically ~30% smaller when encoded as protobuf (gRPC). What is the protobuf size, and what percentage of bandwidth is saved?

A. 700 bytes; 30% saved
B. 300 bytes; 70% saved
C. 1,300 bytes; no saving
D. 1,000 bytes; 0% saved

<details><summary>Answer</summary>

**A.** Binary serialization formats like protobuf (used by gRPC) pack data more compactly than text-based JSON (no field-name repetition, no quoting/whitespace), directly cutting bandwidth and parsing cost.

Formula: `New size = Original size × (1 − reduction %)`

Step 1 → Original JSON size = 1,000 bytes
Step 2 → Reduction = 30%
Step 3 → `1,000 × (1 − 0.30) = 700 bytes`

Final answer: **700 bytes; 30% bandwidth saved**.

</details>

**34.** A synchronous API call blocks the client for a 3-step chain (200 ms each = 600 ms total). Converting to async (fire-and-forget + webhook) reduces the client's blocking wait to just the initial ack (10 ms). What is the reduction in client-perceived latency?

A. 590 ms
B. 600 ms
C. 200 ms
D. 0 ms

<details><summary>Answer</summary>

**A — 590 ms.** Converting a synchronous blocking call chain into an async fire-and-forget pattern (with a webhook callback) moves the actual work off the client's critical path — the client only waits for a quick acknowledgment, not full completion.

| Mode | Client-perceived wait |
|---|---|
| Synchronous (3-step chain, 200 ms each) | `3 × 200 = 600 ms` |
| Async (ack only) | 10 ms |
| **Reduction** | `600 − 10 = 590 ms` |

Final answer: **590 ms reduction** in client-perceived latency (the 600 ms of real work still happens, just off the critical path).

</details>

---

## Module 7: Data Storage and Management in System Design

**35.** A system splits 10 TB of data: 70% in a relational DB, 30% in a document DB. How much is stored in each?

A. 7 TB relational; 3 TB document
B. 5 TB; 5 TB
C. 3 TB; 7 TB
D. 10 TB; 0 TB

<details><summary>Answer</summary>

**A.** Polyglot persistence splits data across storage engines best suited to each access pattern (e.g., relational for structured/transactional data, document for flexible/nested data) — the split is just the total scaled by each engine's share.

Formula: `Store size = Total data × Share`

| Store | Share | Size |
|---|---|---|
| Relational DB | 70% | `10 × 0.7 = 7 TB` |
| Document DB | 30% | `10 × 0.3 = 3 TB` |

Final answer: **7 TB relational; 3 TB document**.

</details>

**36.** A 1 TB table gets 3 secondary indexes, each averaging 15% of the base table's size. How much additional storage do the indexes add, and what's the new total?

A. 450 GB added; 1.45 TB total
B. 150 GB added; 1.15 TB total
C. 1 TB added; 2 TB total
D. 45 GB added; 1.045 TB total

<details><summary>Answer</summary>

**A.** Secondary indexes speed up queries but aren't free — each index is a separate data structure that duplicates (and reorganizes) a portion of the base table's data, so storage cost grows with every index added.

Formula: `Index overhead = Base size × Index ratio × Number of indexes`

| Component | Value |
|---|---|
| Base table | 1 TB |
| Overhead per index | `1 TB × 15% = 150 GB` |
| Number of indexes | 3 |
| Total index overhead | `150 GB × 3 = 450 GB` |
| **New total** | `1 TB + 450 GB = 1.45 TB` |

Final answer: **450 GB added; 1.45 TB total**.

</details>

**37.** An orders table is range-partitioned by month into 12 monthly partitions, holding 240 million rows total (1 year of data). How many rows does each partition hold on average?

A. 20,000,000
B. 240,000,000
C. 12
D. 2,000,000

<details><summary>Answer</summary>

**A — 20,000,000.** Range partitioning (e.g., by month) splits a large table into smaller physical segments by a key range, which keeps each partition's scan/maintenance cost manageable — average partition size is just total rows divided by partition count.

Formula: `Rows per partition = Total rows / Number of partitions`

Step 1 → Total rows = 240,000,000
Step 2 → Partitions = 12 (one per month)
Step 3 → `240,000,000 / 12 = 20,000,000`

Final answer: **20,000,000 rows/partition** on average.

</details>

**38.** A workload needs 500,000 writes/sec. A relational DB instance handles 5,000 writes/sec/shard (100 shards needed); a NoSQL node handles 50,000 writes/sec/node (10 nodes needed). What is the node-count ratio (relational shards vs. NoSQL nodes) for the same throughput target?

A. 10× fewer NoSQL nodes needed
B. Equal nodes needed
C. 10× more NoSQL nodes needed
D. 100× fewer NoSQL nodes needed

<details><summary>Answer</summary>

**A.** Required node/shard count for a target throughput is the workload divided by each node's per-node capacity — a storage engine with higher per-node write throughput needs proportionally fewer nodes to hit the same target.

Formula: `Nodes needed = Target throughput / Per-node throughput`

| Option | Calculation | Nodes/shards needed |
|---|---|---|
| Relational (sharded) | `500,000 / 5,000` | 100 shards |
| NoSQL | `500,000 / 50,000` | 10 nodes |
| **Ratio** | `100 / 10` | **10× fewer NoSQL nodes** |

Final answer: **10× fewer NoSQL nodes needed** for the same throughput target.

</details>

**39.** A write chains through 5 replicas sequentially (primary→R1→R2→R3→R4→R5), each hop adding 150 ms replication lag. What is the worst-case total lag for the last replica (R5) to receive the write?

A. 750 ms
B. 150 ms
C. 600 ms
D. 900 ms

<details><summary>Answer</summary>

**A — 750 ms.** In chained (sequential) replication, each replica only receives the write after the previous one in the chain has it, so lag accumulates hop-by-hop down the chain — the last replica sees the worst-case total delay.

Formula: `Worst-case lag at Rn = Hops to Rn × Lag per hop`

| Hop | Lag added | Cumulative |
|---|---|---|
| primary → R1 | 150 ms | 150 ms |
| R1 → R2 | 150 ms | 300 ms |
| R2 → R3 | 150 ms | 450 ms |
| R3 → R4 | 150 ms | 600 ms |
| R4 → R5 | 150 ms | 750 ms |

Final answer: **750 ms** worst-case lag for R5.

</details>

---

## Module 8: Scalability Case Studies

**40.** A URL shortener uses base62 encoding (a–z, A–Z, 0–9 = 62 characters) with a 7-character code. How many unique URLs can this represent?

A. ≈3.52 trillion
B. ≈56.8 billion
C. ≈916 million
D. ≈3.52 billion

<details><summary>Answer</summary>

**A — ≈3.52 trillion.** Base62 encoding represents numbers using 62 symbols (a–z, A–Z, 0–9), so the number of distinct codes of a fixed length is the alphabet size raised to the power of the code length — this is the standard capacity check for a URL-shortener's keyspace.

Formula: `Keyspace = Alphabet size ^ Code length`

| Step | Value |
|---|---|
| Alphabet size | 62 |
| Code length | 7 |
| `62⁷` | 3,521,614,606,208 |

Final answer: **≈3.52 trillion** unique URLs representable.

</details>

**41.** The service only needs to support 1 billion actual shortened URLs over its lifetime, each stored record averaging 500 bytes. What total storage is needed?

A. 500 GB
B. 500 MB
C. 500 TB
D. 5 TB

<details><summary>Answer</summary>

**A — 500 GB.** Storage capacity planning multiplies the expected record count over the system's lifetime by the average size of each stored record.

Formula: `Total storage = Record count × Avg. record size`

Step 1 → Records = 1,000,000,000 (1 billion)
Step 2 → Avg. size = 500 bytes
Step 3 → `1,000,000,000 × 500 = 500,000,000,000 bytes = 500 GB`

Final answer: **500 GB** total storage needed.

</details>

**42.** A rate limiter must handle 1 million active users, each allowed up to 100 requests/minute. What is the aggregate peak QPS the rate-limiting system itself must handle if all users hit their max simultaneously?

A. ≈1.67 million QPS
B. ≈100,000 QPS
C. ≈1,000,000 QPS
D. ≈16,667 QPS

<details><summary>Answer</summary>

**A — ≈1.67 million QPS.** The rate limiter itself must be provisioned for the aggregate worst-case check rate across all users, not just the per-user limit — this converts a per-minute per-user allowance into a system-wide peak queries-per-second figure.

Formula: `Peak QPS = (Users × Requests per user per minute) / 60`

Step 1 → Users = 1,000,000
Step 2 → Requests/user/min = 100
Step 3 → Total requests/min = `1,000,000 × 100 = 100,000,000`
Step 4 → `100,000,000 / 60 ≈ 1,666,667`

Final answer: **≈1.67 million QPS**.

</details>

**43.** A user with 1 million followers posts an update. Using **fanout-on-write** (push model), how many individual feed-insert operations does this trigger?

A. 1,000,000
B. 1,000
C. 1
D. 10,000

<details><summary>Answer</summary>

**A — 1,000,000.** Fanout-on-write (push) pre-computes each follower's feed at post time by writing the new post into every follower's feed store immediately — fast reads later, but write cost scales with follower count.

Formula: `Feed inserts = Followers × 1 insert per follower`

Step 1 → Followers = 1,000,000
Step 2 → `1,000,000 × 1 = 1,000,000`

Final answer: **1,000,000 feed-insert operations** triggered at post time.

</details>

**44.** For the same celebrity (1M followers), using **fanout-on-read** (pull model) instead, how many feed-insert operations occur at post time?

A. 0
B. 1
C. 1,000,000
D. 1,000

<details><summary>Answer</summary>

**A — 0.** Fanout-on-read (pull) defers all work to read time: nothing is pre-computed or written when a post is made — each follower's feed is assembled on demand when they request their timeline.

Step 1 → Post is created and stored once
Step 2 → No per-follower feed-insert happens at post time
Step 3 → Feed assembly for each follower is deferred until that follower actually reads their timeline

Final answer: **0 feed-insert operations** at post time — exactly why hybrid fanout (push for normal users, pull for celebrities) is the standard answer to the "celebrity problem."

</details>

**45.** A chat app has 10 million daily active users, each sending an average of 40 messages/day, averaging 100 bytes each (text only). What is the daily storage growth?

A. 40 GB/day
B. 4 GB/day
C. 400 GB/day
D. 4 TB/day

<details><summary>Answer</summary>

**A — 40 GB/day.** Daily storage growth for a messaging workload is the product of active users, messages per user, and average message size — a classic back-of-the-envelope capacity-estimation chain.

Formula: `Daily growth = DAU × Messages/user/day × Avg. message size`

| Quantity | Value | Running total |
|---|---|---|
| Daily active users | 10,000,000 | — |
| × Messages/user/day | 40 | `10,000,000 × 40 = 400,000,000` messages/day |
| × Avg. size/message | 100 bytes | `400,000,000 × 100 = 40,000,000,000 bytes` |
| In GB | | `≈ 40 GB/day` |

Final answer: **40 GB/day** storage growth.

</details>

**46.** A distributed file-storage system (Dropbox-style) splits a 1 GB file into 4 MB chunks. How many chunks does this produce?

A. 256
B. 250
C. 1,024
D. 4

<details><summary>Answer</summary>

**A — 256.** Chunking splits a large file into fixed-size blocks for independent upload/sync/dedup (as in Dropbox-style systems) — the chunk count is simply the file size divided by the chunk size.

Formula: `Chunks = File size / Chunk size`

Step 1 → File size = 1 GB = 1,024 MB
Step 2 → Chunk size = 4 MB
Step 3 → `1,024 / 4 = 256`

Final answer: **256 chunks**.

</details>

**47.** A ride-sharing service divides a 20 km × 20 km city into a grid of 0.5 km × 0.5 km cells for driver matching. How many grid cells exist?

A. 1,600
B. 400
C. 40
D. 6,400

<details><summary>Answer</summary>

**A — 1,600.** Geospatial indexing (grid-based sharding) divides a service area into fixed-size cells so that driver-matching queries only need to search a small local neighborhood of cells instead of the whole city.

Formula: `Cells = (Width / Cell size) × (Height / Cell size)`

Step 1 → Cells per side = `20 km / 0.5 km = 40`
Step 2 → Total cells = `40 × 40 = 1,600`

Final answer: **1,600 grid cells**.

</details>

**48.** A single hotel room receives 50 simultaneous booking attempts for the same date, guarded by optimistic locking (version check). How many of the 50 attempts can succeed in booking that one room?

A. 1
B. 50
C. 25
D. 0

<details><summary>Answer</summary>

**A — 1.** Optimistic locking lets concurrent transactions proceed without blocking, but each must verify a version/timestamp column hasn't changed before committing — only the first writer to commit successfully bumps the version; everyone else's check fails.

Step 1 → All 50 attempts read the same initial row version
Step 2 → The first attempt to commit updates the version and succeeds
Step 3 → The remaining 49 attempts' version check now fails (stale version) → they must retry or fail with "already booked"

Final answer: **1 attempt succeeds** in booking the room.

</details>

---

## Module 9: Reliability, Availability, and Fault Tolerance

**49.** A single server has 99% availability (1% downtime). Adding 1 independent redundant failover server (both must fail simultaneously for an outage) gives what combined availability?

A. 99.99%
B. 99.9%
C. 99%
D. 99.999%

<details><summary>Answer</summary>

**A — 99.99%.** When redundant components are independent and in parallel (any one being up keeps the system up), the system is only unavailable when *all* of them fail simultaneously — so combined unavailability is the product of each component's individual unavailability, a much smaller number.

Formula: `Combined unavailability = Unavailability₁ × Unavailability₂`

| Component | Availability | Unavailability | Cumulative unavailability |
|---|---|---|---|
| Server 1 | 99% | 1% = 0.01 | 0.01 |
| + Server 2 (failover) | 99% | 1% = 0.01 | `0.01 × 0.01 = 0.0001` |

Combined availability `= 1 − 0.0001 = 0.9999 = 99.99%`.

Final answer: **99.99% availability**.

</details>

**50.** With 3 independent servers, each at 99% availability, what is the combined availability (all three must fail simultaneously for an outage)?

A. 99.9999% ("six nines")
B. 99.99%
C. 99.999%
D. 99.9%

<details><summary>Answer</summary>

**A.** With 3 independent redundant servers in parallel, the system goes down only if *all three* fail at once — each additional independent replica multiplies the unavailability by another factor of its own unavailability, pushing availability toward more "nines."

Formula: `Combined unavailability = Unavailability₁ × Unavailability₂ × Unavailability₃`

| Component | Unavailability | Cumulative unavailability |
|---|---|---|
| Server 1 | 0.01 | 0.01 |
| + Server 2 | 0.01 | `0.01 × 0.01 = 0.0001` |
| + Server 3 | 0.01 | `0.0001 × 0.01 = 0.000001` |

Combined availability `= 1 − 0.000001 = 0.999999 = 99.9999%` ("six nines").

Final answer: **99.9999%**.

</details>

**51.** Backups run every 4 hours (RPO = 4 hours max), and restore takes 30 minutes (RTO = 30 min). A failure occurs 3 hours 15 minutes after the last backup. How much data (in time) is lost, and how long until the system is back online?

A. 3.25 hours lost; 30 minutes to recover
B. 4 hours lost; 30 minutes
C. 3.25 hours lost; 4 hours
D. 0 lost; 30 minutes

<details><summary>Answer</summary>

**A.** RPO (Recovery Point Objective) bounds how much data you can afford to lose, measured as time since the last backup; RTO (Recovery Time Objective) bounds how long recovery itself is allowed to take — they measure two different things and aren't interchangeable.

Step 1 → Backup interval (RPO bound) = every 4 hours
Step 2 → Failure occurs 3 hours 15 minutes after the last backup → data loss = elapsed time since backup = 3.25 hours (within the 4-hour RPO bound)
Step 3 → Restore time (RTO) = 30 minutes, independent of when the failure happened

Final answer: **3.25 hours of data lost; 30 minutes to recover**.

</details>

**52.** A circuit breaker opens after ≥5 failures in a rolling window of 10 requests (50% threshold). A service shows 6 failures in its last 10 requests. Does the breaker open?

A. Yes — 6 failures ≥ the 5-failure threshold (60% ≥ 50%)
B. No — 6 < 10
C. Yes, but only after 20 requests
D. No — the threshold is an absolute 10 failures

<details><summary>Answer</summary>

**A.** A circuit breaker protects a system from cascading failures by "tripping open" (stopping calls to a failing dependency) once the failure rate in a rolling window crosses a configured threshold.

Step 1 → Threshold = 50% of the last 10 requests (≥5 failures)
Step 2 → Observed = 6 failures out of the last 10 requests
Step 3 → `6 ≥ 5` and `6/10 = 60% ≥ 50%` → threshold exceeded

Final answer: **Yes — the breaker opens** (60% ≥ the 50% threshold).

</details>

**53.** A chaos experiment terminates 10% of instances in a 200-instance fleet. The system tolerates up to 15% instance loss without customer impact. How many instances are terminated, and is this within safe tolerance?

A. 20 terminated — within the 30-instance safe tolerance
B. 30 terminated — exactly at the limit
C. 40 terminated — exceeds tolerance
D. 10 terminated

<details><summary>Answer</summary>

**A.** Chaos engineering deliberately injects failure (e.g., killing instances) to validate that a system tolerates real-world faults within its designed redundancy margin — the experiment is "safe" only if the induced loss stays under that margin.

Formula: `Terminated = Fleet size × Kill %`; `Safe tolerance = Fleet size × Tolerance %`

| Quantity | Calculation | Value |
|---|---|---|
| Instances terminated | `200 × 0.10` | 20 |
| Safe tolerance ceiling | `200 × 0.15` | 30 |
| Within tolerance? | `20 < 30` | Yes |

Final answer: **20 terminated — within the 30-instance safe tolerance**.

</details>

**54.** Health checks run every 10 seconds; a service needs 3 consecutive failed checks before being marked unhealthy and restarted. What is the maximum (worst-case) detection latency, from the actual failure to restart initiation?

A. 30 sec
B. 10 sec
C. 3 sec
D. 20 sec

<details><summary>Answer</summary>

**A — 30 sec.** Requiring several consecutive failed health checks (instead of acting on a single failure) avoids false positives from transient blips, but it trades off detection speed — the worst case is bounded by how many check intervals must elapse to confirm the failure.

Formula: `Worst-case detection latency = Consecutive failures required × Check interval`

Step 1 → Worst case: the real failure happens immediately after a check just passed
Step 2 → 3 consecutive failed checks are needed, each spaced 10 sec apart
Step 3 → `3 × 10 = 30 sec`

Final answer: **30 sec** worst-case detection latency.

</details>

**55.** Asynchronous cross-region replication has an average lag of 2 seconds. During a regional failover (promoting the secondary), what is the expected data loss window?

A. ≈2 seconds
B. ≈2 minutes
C. 0 (no loss, synchronous)
D. ≈2 hours

<details><summary>Answer</summary>

**A — ≈2 seconds.** Asynchronous replication acknowledges a write before it's confirmed on the secondary, trading some durability for lower write latency — if the primary region fails before the secondary catches up, any writes still "in flight" within the replication lag window are lost.

Step 1 → Replication mode = asynchronous (secondary isn't guaranteed up to date)
Step 2 → Average replication lag = 2 seconds
Step 3 → Expected data-loss window (RPO) ≈ the lag at the moment of failover = 2 seconds

Final answer: **≈2 seconds** expected data loss (worst case could be higher if lag spikes).

</details>

---

## Module 10: Security Architecture

**56.** A JWT (header + payload + HS256 signature) totals 229 bytes and is sent on every API request. For 10 million requests/day, what is the total daily bandwidth overhead from JWTs alone?

A. ≈2.29 GB/day
B. ≈229 MB/day
C. ≈22.9 GB/day
D. ≈229 GB/day

<details><summary>Answer</summary>

**A — ≈2.29 GB/day.** JWTs are self-contained tokens sent on every authenticated request (typically in a header), so their size becomes a recurring per-request bandwidth tax that scales linearly with request volume.

Formula: `Daily bandwidth = Requests/day × Token size`

Step 1 → Requests/day = 10,000,000
Step 2 → Token size = 229 bytes
Step 3 → `10,000,000 × 229 = 2,290,000,000 bytes ≈ 2.29 GB`

Final answer: **≈2.29 GB/day** bandwidth overhead from JWTs alone.

</details>

**57.** An OAuth2 access token expires after 1 hour; a user session lasts 8 active hours. Assuming refresh happens exactly at each expiry, how many token refreshes occur during the session?

A. 7
B. 8
C. 1
D. 0

<details><summary>Answer</summary>

**A — 7.** Short-lived OAuth2 access tokens limit the damage window if a token is leaked, at the cost of needing periodic refresh to keep a long session alive without re-authenticating.

Formula: `Refreshes = ⌈Session length / Token lifetime⌉ − 1`

Step 1 → Initial token covers hour 1
Step 2 → Session length = 8 hours; token lifetime = 1 hour → 8 total token periods needed
Step 3 → Refreshes needed to cover hours 2–8 = `8 − 1 = 7`

Final answer: **7 refreshes** during the 8-hour session.

</details>

**58.** Login throttling limits 5 attempts/account/15 minutes. An attacker targets 1,000 different accounts simultaneously. What is the maximum total login attempts possible across all accounts in that 15-minute window?

A. 5,000
B. 5
C. 1,000
D. 15,000

<details><summary>Answer</summary>

**A — 5,000.** Per-account login throttling bounds brute-force attempts against any single account, but it does nothing to cap an attacker who spreads attempts across many different accounts in parallel — a key threat-modeling gap that usually requires complementary IP- or device-level rate limiting.

Formula: `Max total attempts = Accounts targeted × Attempts/account/window`

Step 1 → Accounts targeted = 1,000
Step 2 → Attempts allowed/account/15 min = 5
Step 3 → `1,000 × 5 = 5,000`

Final answer: **5,000 total login attempts** possible across all targeted accounts in the window.

</details>

**59.** A threat model flags 20% of an API's 25 endpoints as "high risk" (handling sensitive data, needing deeper auth review). How many endpoints need this review?

A. 5
B. 20
C. 25
D. 4

<details><summary>Answer</summary>

**A — 5.** Threat modeling triages endpoints by risk so scarce security-review effort is spent first on the ones handling sensitive data or privileged operations, rather than reviewing everything equally.

Formula: `High-risk endpoints = Total endpoints × High-risk %`

Step 1 → Total endpoints = 25
Step 2 → High-risk share = 20%
Step 3 → `25 × 0.2 = 5`

Final answer: **5 endpoints** need deeper auth review.

</details>

---

## Module 11: Observability and DevOps for Architecture

**60.** A system logs 50,000 lines/sec, averaging 200 bytes/line. What is the daily log volume?

A. ≈864 GB/day
B. ≈86.4 GB/day
C. ≈8.64 TB/day
D. ≈8.64 GB/day

<details><summary>Answer</summary>

**A — ≈864 GB/day.** Logging volume is a capacity-estimation chain: lines/sec × bytes/line gives a byte rate, which then multiplies by seconds/day to get the daily total — exactly the kind of estimate that drives log-retention and storage-tiering decisions.

Formula: `Daily volume = Lines/sec × Bytes/line × Seconds/day`

| Quantity | Value | Running total |
|---|---|---|
| Lines/sec | 50,000 | — |
| × Bytes/line | 200 | `50,000 × 200 = 10,000,000 bytes/sec` |
| × Seconds/day | 86,400 | `10,000,000 × 86,400 = 864,000,000,000 bytes` |
| In GB | | `≈ 864 GB/day` |

Final answer: **≈864 GB/day**.

</details>

**61.** A CI/CD pipeline has 4 independent test suites, each taking 10 minutes, currently run sequentially (40 min total). Parallelizing across 4 runners reduces the critical path to the slowest single suite (10 min). What time is saved?

A. 30 min
B. 40 min
C. 10 min
D. 0 min

<details><summary>Answer</summary>

**A — 30 min.** Running independent test suites in parallel across multiple runners collapses the pipeline's critical path from the *sum* of all suite durations down to the duration of just the *slowest* suite.

| Mode | Calculation | Total time |
|---|---|---|
| Sequential (4 suites) | `4 × 10 min` | 40 min |
| Parallel (4 runners) | `max(10,10,10,10)` | 10 min |
| **Time saved** | `40 − 10` | **30 min** |

Final answer: **30 min saved**.

</details>

**62.** A monitoring system stores 1 data point every 10 seconds per host, for 500 hosts, each point = 16 bytes. What is the daily storage volume?

A. ≈69.1 MB/day
B. ≈6.91 MB/day
C. ≈691 MB/day
D. ≈6.91 GB/day

<details><summary>Answer</summary>

**A — ≈69.1 MB/day.** Time-series monitoring storage scales with host count, sampling frequency, and per-point size — this is the same multiplicative capacity-estimation pattern used for log or event volume, just applied to metrics.

Formula: `Daily volume = Hosts × Points/host/day × Bytes/point`

| Quantity | Value | Running total |
|---|---|---|
| Hosts | 500 | — |
| Points/host/day | `86,400 / 10 = 8,640` | `500 × 8,640 = 4,320,000` points/day |
| × Bytes/point | 16 | `4,320,000 × 16 = 69,120,000 bytes` |
| In MB | | `≈ 69.1 MB/day` |

Final answer: **≈69.1 MB/day**.

</details>

**63.** Manual infrastructure provisioning takes 4 hours/environment; IaC (Terraform) automation reduces it to 15 minutes. For 20 ephemeral test environments/month, what is the monthly time saved?

A. 75 hours
B. 80 hours
C. 5 hours
D. 60 hours

<details><summary>Answer</summary>

**A — 75 hours.** Infrastructure as Code (IaC) replaces repetitive manual provisioning with declarative, automated environment setup — the time savings scale with how often environments are created, which matters most for ephemeral/throwaway test environments.

Formula: `Time saved = (Manual time − IaC time) × Environments/month`

| Approach | Time/environment | Monthly total (× 20) |
|---|---|---|
| Manual | 4 hours | `20 × 4 = 80 hours` |
| IaC (Terraform) | 15 min = 0.25 hour | `20 × 0.25 = 5 hours` |
| **Saved** | | `80 − 5 = 75 hours` |

Final answer: **75 hours/month saved**.

</details>

---

## Module 12: Architecting for the Cloud

**64.** A US-only deployment serves Asian users at 200 ms RTT; a regional replica in Asia reduces this to 20 ms. What is the latency reduction factor?

A. 10×
B. 2×
C. 20×
D. 100×

<details><summary>Answer</summary>

**A — 10×.** Placing a regional replica geographically closer to users shortens the physical network path, directly cutting round-trip latency — a core reason multi-region deployment matters for latency-sensitive global applications.

Formula: `Reduction factor = Original latency / New latency`

Step 1 → Without regional replica = 200 ms RTT
Step 2 → With regional replica = 20 ms RTT
Step 3 → `200 / 20 = 10`

Final answer: **10× latency reduction**.

</details>

**65.** Following 12-factor "config in environment," an app has dev/staging/prod (3 environments), each needing its own copy of 15 config variables. How many total config-variable *instances* exist across all environments?

A. 45
B. 15
C. 3
D. 5

<details><summary>Answer</summary>

**A — 45.** The 12-factor "config in environment" principle keeps the same set of config *keys* across environments, but each environment (dev/staging/prod) holds its own independent *values* — so the total count of config-variable instances multiplies by the number of environments.

Formula: `Total instances = Variables × Environments`

Step 1 → Config variables (names) = 15
Step 2 → Environments = 3 (dev, staging, prod)
Step 3 → `15 × 3 = 45`

Final answer: **45 total config-variable instances** (same 15 variable names, separate values per environment).

</details>

**66.** On-demand compute costs $0.10/hour; a 1-year reserved instance (40% discount) costs $0.06/hour effectively. For a 24/7 workload over 1 year (8,760 hours), what is the annual savings choosing reserved?

A. ≈$350.40
B. ≈$876
C. ≈$525.60
D. ≈$0

<details><summary>Answer</summary>

**A — ≈$350.40.** Reserved-instance pricing trades an upfront/term commitment for a discounted effective hourly rate — the savings case for reserved capacity only pays off for workloads that run continuously (24/7), like this one.

Formula: `Annual savings = Hours/year × (On-demand rate − Reserved rate)`

| Pricing model | Calculation | Annual cost |
|---|---|---|
| On-demand | `8,760 × $0.10` | $876.00 |
| Reserved | `8,760 × $0.06` | $525.60 |
| **Savings** | `$876.00 − $525.60` | **$350.40** |

Final answer: **≈$350.40 saved annually** with reserved instances.

</details>

**67.** 50 proprietary cloud-specific API calls are scattered across a codebase; refactoring to cloud-agnostic abstractions takes an estimated 2 developer-hours per call. What is the total estimated migration effort?

A. 100 hours (≈12.5 developer-days at 8 hr/day)
B. 50 hours
C. 200 hours
D. 25 hours

<details><summary>Answer</summary>

**A.** Removing cloud-vendor lock-in (replacing proprietary API calls with portable abstractions) has a real migration cost that scales with how many call sites must be touched — useful for weighing "avoid lock-in" against actual engineering effort.

Formula: `Total effort = Call sites × Hours per call site`

Step 1 → Call sites = 50
Step 2 → Effort per call = 2 developer-hours
Step 3 → `50 × 2 = 100 hours`
Step 4 → In developer-days (8 hr/day): `100 / 8 ≈ 12.5 days`

Final answer: **100 hours (≈12.5 developer-days)**.

</details>

---

## Module 13: Capacity Estimation and Trade-off Analysis

**68.** A service has 100 million daily active users, each making 20 requests/day on average, spread evenly across 86,400 seconds/day. What is the average QPS?

A. ≈23,148
B. ≈2,000,000
C. ≈1,157
D. ≈231,480

<details><summary>Answer</summary>

**A — ≈23,148.** Average QPS estimation spreads a day's total request volume evenly across the day's seconds — the standard first step in capacity planning before layering on a peak-traffic multiplier.

Formula: `Avg. QPS = (DAU × Requests/user/day) / Seconds/day`

| Quantity | Value | Running total |
|---|---|---|
| Daily active users | 100,000,000 | — |
| × Requests/user/day | 20 | `100,000,000 × 20 = 2,000,000,000` requests/day |
| ÷ Seconds/day | 86,400 | `2,000,000,000 / 86,400 ≈ 23,148` |

Final answer: **≈23,148 QPS** average.

</details>

**69.** Using a common system-design rule of thumb (peak = 3× the daily average), and the average QPS of ≈23,148 from MCQ 68, what peak QPS must the system be provisioned for?

A. ≈69,444
B. ≈23,148
C. ≈7,049
D. ≈231,480

<details><summary>Answer</summary>

**A — ≈69,444.** Real traffic isn't flat across the day — it concentrates during peak hours — so systems are provisioned for a peak multiplier over the daily average rather than the average itself, to avoid falling over during rush periods.

Formula: `Peak QPS = Avg. QPS × Peak factor`

Step 1 → Average QPS (from MCQ 68) ≈ 23,148
Step 2 → Peak factor (rule of thumb) = 3×
Step 3 → `23,148 × 3 ≈ 69,444`

Final answer: **≈69,444 peak QPS** to provision for.

</details>

**70.** A photo-sharing service receives 50 million uploads/day, each averaging 2 MB. What is the daily storage growth, and the approximate annual growth (365 days)?

A. 100 TB/day; ≈36.5 PB/year
B. 100 GB/day; ≈36.5 TB/year
C. 50 TB/day; ≈18.25 PB/year
D. 200 TB/day; ≈73 PB/year

<details><summary>Answer</summary>

**A.** Media-heavy services (photos, video) grow storage fast because per-item size is large — daily growth multiplies uploads by average size, and annual growth simply extends that daily rate across the year.

Formula: `Daily growth = Uploads/day × Avg. size`; `Annual growth = Daily growth × 365`

| Quantity | Value | Running total |
|---|---|---|
| Uploads/day | 50,000,000 | — |
| × Avg. size/upload | 2 MB | `50,000,000 × 2 = 100,000,000 MB = 100 TB/day` |
| × Days/year | 365 | `100 × 365 = 36,500 TB ≈ 36.5 PB/year` |

Final answer: **100 TB/day; ≈36.5 PB/year**.

</details>

**71.** A video-streaming service has 1 million concurrent viewers, each streaming at an average bitrate of 5 Mbps. What is the total bandwidth required?

A. 5 Tbps
B. 5 Gbps
C. 500 Gbps
D. 50 Tbps

<details><summary>Answer</summary>

**A — 5 Tbps.** Streaming bandwidth capacity planning multiplies the number of simultaneous viewers by the bitrate each stream consumes — the result is the aggregate network throughput the CDN/origin infrastructure must sustain.

Formula: `Total bandwidth = Concurrent viewers × Bitrate per stream`

| Quantity | Value | Running total |
|---|---|---|
| Concurrent viewers | 1,000,000 | — |
| × Bitrate/viewer | 5 Mbps | `1,000,000 × 5 = 5,000,000 Mbps` |
| Converted | | `= 5,000 Gbps = 5 Tbps` |

Final answer: **5 Tbps** total bandwidth required.

</details>

**72.** A 1 TB dataset follows the 80/20 rule (80% of traffic hits 20% of the data). What is the minimum cache size needed to hold this "hot" portion and capture 80% of traffic?

A. 200 GB
B. 800 GB
C. 500 GB
D. 1 TB

<details><summary>Answer</summary>

**A — 200 GB.** The 80/20 rule (Pareto principle) observes that most traffic concentrates on a small "hot" subset of data — sizing a cache to hold just that hot fraction captures most of the traffic's benefit without caching the entire dataset.

Formula: `Cache size needed = Total dataset × Hot-data fraction`

Step 1 → Total dataset = 1 TB
Step 2 → Hot-data fraction = 20% (holds 80% of traffic)
Step 3 → `1 TB × 0.20 = 200 GB`

Final answer: **200 GB** minimum cache size.

</details>

**73.** A server handles 10,000 concurrent requests; each holds a DB connection for 50 ms out of a 200 ms average request duration (25% of the time). How many DB connections are needed concurrently, on average?

A. 2,500
B. 10,000
C. 50
D. 200

<details><summary>Answer</summary>

**A — 2,500.** Connection-pool sizing (Little's Law intuition) depends on how long each concurrent request actually holds a resource, not the full request duration — a request only needs a DB connection for the fraction of its lifetime it's actively querying.

Formula: `Concurrent connections needed = Concurrent requests × (Connection-hold time / Request duration)`

Step 1 → Concurrent requests = 10,000
Step 2 → Connection-hold fraction = `50 ms / 200 ms = 0.25` (25%)
Step 3 → `10,000 × 0.25 = 2,500`

Final answer: **2,500 DB connections** needed concurrently, on average.

</details>

**74.** A system handles 10,000 QPS at 60% CPU utilization currently. For an expected 3× traffic growth (30,000 QPS) while staying at a safe 70% max utilization target, what capacity-scaling factor (versus current fleet size) is needed?

A. ≈2.57×
B. ≈3×
C. ≈1.75×
D. ≈5×

<details><summary>Answer</summary>

**A — ≈2.57×.** Capacity planning for traffic growth must account for both the increase in load *and* a safety margin (lower max utilization target) — the required fleet scale-up is the ratio of the two theoretical-max capacities implied by each utilization target.

Formula: `Theoretical max capacity = Current QPS / Current utilization`; `Scale factor = Needed max capacity / Current max capacity`

| Step | Calculation | Result |
|---|---|---|
| Current theoretical max | `10,000 / 0.60` | ≈16,667 QPS |
| Needed theoretical max (at 3× traffic, 70% target) | `30,000 / 0.70` | ≈42,857 QPS |
| **Scale factor** | `42,857 / 16,667` | **≈2.57×** |

Final answer: **≈2.57×** capacity scale-up needed (notably less than the 3× raw traffic growth, since the utilization target also loosened from 60% to 70%).

</details>

**75.** Choosing "EL" (else-latency) over "EC" (else-consistency) in PACELC: eventual consistency gives 10 ms reads, versus 150 ms for strongly consistent cross-region quorum reads. What is the latency improvement factor?

A. 15×
B. 10×
C. 100×
D. 1.5×

<details><summary>Answer</summary>

**A — 15×.** PACELC extends CAP by also addressing the latency/consistency trade-off *when there's no partition* — choosing "EL" (favor low latency via eventual consistency) over "EC" (favor strong consistency via cross-region quorum) trades correctness guarantees for a large speed gain.

Formula: `Latency improvement factor = Strongly-consistent latency / Eventually-consistent latency`

Step 1 → Strongly consistent (EC) cross-region quorum read = 150 ms
Step 2 → Eventually consistent (EL) read = 10 ms
Step 3 → `150 / 10 = 15`

Final answer: **15× faster** choosing EL over EC.

</details>

**76.** A system-design interview scores 5 NFRs (scalability, availability, consistency, latency, cost) each 1–5 for importance. A financial trading system scores (5,5,5,5,2), averaging `22/5=4.4`. A social media feed system scores (4,3,2,4,5). What is its average importance score?

A. 3.6
B. 4.4 (same)
C. 5 (max)
D. 18 (sum, not average)

<details><summary>Answer</summary>

**A — 3.6.** Scoring non-functional requirements (NFRs) per system highlights that different domains prioritize different quality attributes — a financial system values strong consistency highly, while a social feed can trade some consistency for lower latency/cost.

Formula: `Average importance = Sum of scores / Number of NFRs`

| NFR | Score |
|---|---|
| Scalability | 4 |
| Availability | 3 |
| Consistency | 2 |
| Latency | 4 |
| Cost | 5 |
| **Sum** | `4+3+2+4+5 = 18` |

Average `= 18 / 5 = 3.6`.

Final answer: **3.6** — noticeably lower than the trading system's 4.4, reflecting that a social feed can tolerate more relaxed consistency/latency trade-offs than a financial system.

</details>

---

## Module 14: Concurrency Control and Data-Integrity Patterns (Practical)

**77.** 20 concurrent update attempts target the same row under optimistic (version-column) locking. Only 1 succeeds per contention round (the rest get HTTP 409 and retry). Assuming the same worst-case contention repeats in round 2, how many of the original 20 updates have succeeded after 2 rounds?

A. 2
B. 20
C. 1
D. 19

<details><summary>Answer</summary>

**A — 2.** Optimistic locking (version-column check) lets many writers attempt an update concurrently, but only the first to commit against the current version succeeds — everyone else's version check fails and they must retry in a later round.

| Round | Attempts contending | Succeed | Fail (HTTP 409, retry) |
|---|---|---|---|
| 1 | 20 | 1 | 19 |
| 2 | 19 (retriers) | 1 | 18 |

Total succeeded after 2 rounds `= 1 + 1 = 2`.

Final answer: **2 of the original 20 updates** have succeeded after 2 rounds.

</details>

**78.** 10 requests use `SELECT ... FOR UPDATE` (pessimistic locking) on the same row, processed serially, each holding the lock for 20 ms. What is the total time for all 10 to complete?

A. 200 ms
B. 20 ms
C. 100 ms
D. 2,000 ms

<details><summary>Answer</summary>

**A — 200 ms.** Pessimistic locking (`SELECT ... FOR UPDATE`) blocks competing transactions until the lock holder releases it — since only one request can hold the row lock at a time, requests queue up and their hold times simply add together serially.

Formula: `Total time = Requests × Hold time per request`

Step 1 → Requests = 10
Step 2 → Lock hold time = 20 ms each
Step 3 → `10 × 20 = 200 ms`

Final answer: **200 ms** total (pure serialization — no two requests hold the row lock simultaneously).

</details>

**79.** A Redis-based distributed lock has a 30-second TTL to guard against a crashed holder. The actual critical-section work normally takes 5 seconds. What safety margin (multiplier) does the TTL provide?

A. 6×
B. 30×
C. 5×
D. 1×

<details><summary>Answer</summary>

**A — 6×.** A distributed lock's TTL must exceed the expected critical-section duration by a healthy safety margin — too short risks the lock auto-expiring (and being stolen) before the real work finishes; too long delays recovery if the holder actually crashes.

Formula: `Safety margin = TTL / Expected work duration`

Step 1 → TTL = 30 seconds
Step 2 → Expected critical-section work = 5 seconds
Step 3 → `30 / 5 = 6`

Final answer: **6× safety margin**.

</details>

**80.** A payment API generates 128-bit UUID idempotency keys, valid 24 hours, at a rate of 1,000 requests/sec. How many keys are generated in 24 hours, and is collision a practical concern given the 128-bit space?

A. ≈8.64 × 10⁷ keys; collision risk is negligible given 2¹²⁸ possible values
B. ≈8.64 × 10⁷ keys; high collision risk
C. 86,400 keys; negligible risk
D. 864,000 keys; high risk

<details><summary>Answer</summary>

**A.** Idempotency keys only prevent accidental duplicate processing if they're effectively unique — a 128-bit UUID keyspace is so astronomically large that even a high generation rate sustained for a long time poses no meaningful collision risk (per the birthday-bound intuition).

Formula: `Keys generated = Rate × Duration`

Step 1 → Rate = 1,000 keys/sec
Step 2 → Duration = 24 hours = 86,400 sec
Step 3 → `1,000 × 86,400 = 86,400,000 ≈ 8.64 × 10⁷` keys
Step 4 → Compare to keyspace: `2¹²⁸ ≈ 3.4 × 10³⁸` — generated keys are a vanishingly small fraction of the space

Final answer: **≈8.64 × 10⁷ keys generated; collision risk is negligible** given the 2¹²⁸ possible values.

</details>

**81.** A transactional-outbox relay polls the outbox table every 500 ms to publish pending events. What is the worst-case latency added between a DB commit and the event actually being published?

A. 500 ms
B. 250 ms
C. 1,000 ms
D. 0 ms

<details><summary>Answer</summary>

**A — 500 ms.** The transactional outbox pattern reliably publishes events by writing them in the same DB transaction as the business change, then having a separate relay poll the outbox table and publish — this trades some latency (bounded by the poll interval) for guaranteed at-least-once delivery.

Step 1 → Relay polls every 500 ms
Step 2 → Worst case: a new outbox row is written immediately *after* a poll just completed
Step 3 → It must wait nearly the full next polling interval before being picked up

Final answer: **500 ms** worst-case added latency.

</details>

**82.** An idempotent-consumer inbox table stores dedup keys for 2 million messages/day, retained for 7 days before cleanup. What is the steady-state size of the inbox table (in keys) once the retention window is fully "warmed up"?

A. 14,000,000
B. 2,000,000
C. 7,000,000
D. 98,000,000

<details><summary>Answer</summary>

**A — 14,000,000.** An idempotent-consumer inbox retains dedup keys only as long as a retry could plausibly still arrive — the steady-state size is the daily key volume times the retention window, once the window has fully "filled up" (oldest keys age out as new ones arrive).

Formula: `Steady-state size = Keys/day × Retention window (days)`

Step 1 → Keys/day = 2,000,000
Step 2 → Retention window = 7 days
Step 3 → `2,000,000 × 7 = 14,000,000`

Final answer: **14,000,000 keys** held at steady state.

</details>

**83.** A signup form's double-click bug causes duplicate submissions for 2% of 500,000 daily signups. A UNIQUE constraint on email silently prevents these from creating duplicate accounts. How many duplicate-prevention "saves" happen per day?

A. 10,000
B. 2,000
C. 5,000
D. 50,000

<details><summary>Answer</summary>

**A — 10,000.** A UNIQUE constraint acts as a last line of defense against application-level bugs (like a double-click causing a duplicate submit) by rejecting the second insert at the database level before it creates a duplicate record.

Formula: `Duplicates prevented = Total signups × Duplicate-submission rate`

Step 1 → Daily signups = 500,000
Step 2 → Duplicate-submission rate = 2%
Step 3 → `500,000 × 0.02 = 10,000`

Final answer: **10,000 duplicate-prevention "saves"** per day.

</details>

---

## Module 15: Reliable Delivery and Resilience Patterns (Practical)

**84.** Exponential backoff: base delay=1 sec, factor=2, delay for attempt `n` (0-indexed) `= base × 2ⁿ`. What is the delay (before jitter) for the 4th retry (n=3)?

A. 8 sec
B. 4 sec
C. 16 sec
D. 2 sec

<details><summary>Answer</summary>

**A — 8 sec.** Exponential backoff spaces out retries with rapidly growing delays so repeated failures don't hammer a struggling downstream service — each successive attempt waits roughly double the previous one.

Formula: `Delay(n) = Base delay × Factor^n`

Step 1 → Base delay = 1 sec, factor = 2, attempt n=3 (4th retry, 0-indexed)
Step 2 → `2³ = 8`
Step 3 → `1 × 8 = 8 sec`

Final answer: **8 sec** delay for the 4th retry.

</details>

**85.** Using the same backoff scheme, with a bounded max of 5 retries (n=0 through 4, delays 1,2,4,8,16), what is the total cumulative wait time across all 5 retries?

A. 31 sec
B. 32 sec
C. 16 sec
D. 63 sec

<details><summary>Answer</summary>

**A — 31 sec.** When a client retries with exponential backoff up to a bounded max, the total worst-case wait before giving up is the sum of every attempt's delay in the sequence — a useful figure for setting client-side timeouts.

Formula: `Delay(n) = Base × 2ⁿ`, summed over n=0..4

| Attempt (n) | Delay |
|---|---|
| 0 | 1 sec |
| 1 | 2 sec |
| 2 | 4 sec |
| 3 | 8 sec |
| 4 | 16 sec |
| **Cumulative total** | `1+2+4+8+16 = 31 sec` |

Final answer: **31 sec** total cumulative wait across all 5 retries.

</details>

**86.** A job queue processes 10,000 jobs/hour with a 0.5% permanent-failure rate (jobs that exhaust all retries and land in the dead-letter queue). How many jobs land in the DLQ per 24-hour day?

A. 1,200
B. 500
C. 2,400
D. 120

<details><summary>Answer</summary>

**A — 1,200.** A dead-letter queue (DLQ) catches jobs that exhaust all retries without succeeding — its daily inflow is the total daily job volume times the permanent-failure rate, a key signal for alerting/triage thresholds.

Formula: `DLQ jobs/day = Jobs/hour × Hours/day × Permanent-failure rate`

| Quantity | Value | Running total |
|---|---|---|
| Jobs/hour | 10,000 | — |
| × Hours/day | 24 | `10,000 × 24 = 240,000` jobs/day |
| × Failure rate | 0.5% | `240,000 × 0.005 = 1,200` |

Final answer: **1,200 jobs/day** land in the DLQ.

</details>

**87.** A half-open circuit allows 3 probe requests through; it closes if at least 2 of 3 succeed. If the underlying service has genuinely recovered to a 95% per-request success rate, what is the probability the circuit closes (at least 2 of 3 succeed)?

A. ≈99.3%
B. ≈95%
C. ≈90.25%
D. ≈85.7%

<details><summary>Answer</summary>

**A — ≈99.3%.** In a half-open circuit's probe phase, the breaker closes if enough probes succeed — this is a binomial-probability question: given a per-request success probability, what's the chance that at least the required number of successes occurs out of the probes sent?

Formula: `P(≥k successes out of n) = Σ C(n,i) × p^i × (1−p)^(n−i)` for `i = k..n`

| Outcome | Formula | Probability |
|---|---|---|
| Exactly 2 of 3 succeed | `C(3,2) × 0.95² × 0.05` | `3 × 0.9025 × 0.05 = 0.135375` |
| Exactly 3 of 3 succeed | `0.95³` | `0.857375` |
| **P(≥2 of 3)** | sum of the above | `0.135375 + 0.857375 = 0.99275` |

Final answer: **≈99.3%** probability the circuit closes.

</details>

**88.** Per-IP rate limiting allows 10 requests/minute; an automated scanner sends 100 requests/minute from one IP. How many requests are allowed, and how many get HTTP 429?

A. 10 allowed; 90 rejected (429)
B. 100 allowed; 0 rejected
C. 50 allowed; 50 rejected
D. 0 allowed; 100 rejected

<details><summary>Answer</summary>

**A.** Per-IP rate limiting caps how many requests a single source IP can make in a window — anything beyond that cap within the window is rejected with HTTP 429, regardless of how much traffic the client actually sends.

Formula: `Allowed = min(sent, limit)`; `Rejected (429) = sent − Allowed`

Step 1 → Limit = 10 requests/minute
Step 2 → Scanner sends = 100 requests/minute
Step 3 → `Allowed = min(100, 10) = 10`; `Rejected = 100 − 10 = 90`

Final answer: **10 allowed; 90 rejected (HTTP 429)**.

</details>

**89.** A background job is mistakenly dispatched 2 ms after a DB transaction *begins* committing, but the commit takes 5 ms to finalize. If the worker reads the DB immediately on dispatch, what is the race-condition window (in ms) during which it might read stale/missing data?

A. ≈3 ms
B. 0 ms (no issue)
C. 5 ms
D. 2 ms

<details><summary>Answer</summary>

**A — ≈3 ms.** Dispatching a background job before a transaction has actually finished committing creates a classic read-your-own-write race: the worker can run and query the DB before the write is visible, reading stale or missing data — the fix is to dispatch only after commit confirmation (e.g., via the transactional outbox pattern).

Formula: `Race window = Commit finalize time − Dispatch offset`

Step 1 → Commit takes 5 ms to fully finalize
Step 2 → Job is dispatched 2 ms after commit *begins* (not after it finishes)
Step 3 → `5 − 2 = 3 ms` window where the worker could read before the write is visible

Final answer: **≈3 ms race-condition window**.

</details>

---

## Module 16: Performance and Data-Access Patterns (Practical)

**90.** `OFFSET 1,000,000 LIMIT 20` forces the DB to scan and discard 1,000,000 rows before returning 20. At 0.001 ms/row scan cost, how long does the discard portion alone take?

A. 1 sec
B. 1 ms
C. 100 ms
D. 10 sec

<details><summary>Answer</summary>

**A — 1 sec.** `OFFSET`-based pagination requires the database to scan and discard every row before the offset point on each query, so the discard cost grows linearly with page depth — this is why deep pagination with `OFFSET` degrades badly at scale.

Formula: `Discard time = Rows discarded × Scan cost per row`

Step 1 → Rows discarded = 1,000,000
Step 2 → Scan cost/row = 0.001 ms
Step 3 → `1,000,000 × 0.001 = 1,000 ms = 1 sec`

Final answer: **1 sec** for the discard portion alone.

</details>

**91.** For the same deep page, cursor-based (keyset) pagination (`WHERE id > last_seen_id LIMIT 20`, using an index) costs a roughly constant ~0.1 ms regardless of depth. What is the speedup factor over offset pagination at this depth (MCQ 90's 1,000 ms)?

A. 10,000×
B. 1,000×
C. 100×
D. 10×

<details><summary>Answer</summary>

**A — 10,000×.** Cursor-based (keyset) pagination uses an indexed `WHERE id > last_seen_id` seek instead of scanning from the start, so its cost stays roughly constant regardless of how deep the page is — a dramatic improvement over `OFFSET`, whose cost grows with depth.

Formula: `Speedup factor = Offset-pagination time / Keyset-pagination time`

Step 1 → Offset pagination at this depth (MCQ 90) = 1,000 ms
Step 2 → Keyset (cursor) pagination ≈ 0.1 ms (constant, index-driven)
Step 3 → `1,000 / 0.1 = 10,000`

Final answer: **10,000× speedup** using cursor-based pagination.

</details>

**92.** A table has 1 million rows. A composite index on `(status, created_at)` first narrows via `status` (4 distinct values, 1/4 selectivity → 250,000 rows), then via a 30-day `created_at` range out of 730 days of data (30/730 additional selectivity). How many rows must the index seek ultimately examine?

A. ≈10,274
B. ≈250,000
C. ≈30,000
D. ≈41,096

<details><summary>Answer</summary>

**A — ≈10,274.** A composite index on `(status, created_at)` narrows the row set in stages — first by the leading column's selectivity, then by the range on the second column — multiplying each stage's selectivity together gives the final number of rows the index seek must examine.

Formula: `Rows examined = Total rows × Selectivity(status) × Selectivity(created_at range)`

| Stage | Selectivity | Running row count |
|---|---|---|
| Base table | — | 1,000,000 |
| Narrow by `status` (1 of 4 values) | 1/4 | `1,000,000 × 0.25 = 250,000` |
| Narrow by `created_at` (30 of 730 days) | 30/730 ≈ 0.0411 | `250,000 × 0.0411 ≈ 10,274` |

Final answer: **≈10,274 rows** examined by the index seek.

</details>

**93.** A CDN achieves a 95% cache-hit ratio for static assets. Without a CDN, the origin serves 1,000,000 requests/day. With the CDN (only misses reach origin), how many requests/day does the origin now receive?

A. 50,000
B. 950,000
C. 5,000
D. 100,000

<details><summary>Answer</summary>

**A — 50,000.** A CDN absorbs most traffic for static assets by serving cached copies close to users — only cache *misses* (the complement of the hit ratio) actually need to travel back to the origin server, which is exactly why CDN hit ratio directly determines origin load reduction.

Formula: `Origin requests = Total requests × (1 − Hit ratio)`

Step 1 → Total requests/day = 1,000,000
Step 2 → Miss ratio = `1 − 0.95 = 0.05`
Step 3 → `1,000,000 × 0.05 = 50,000`

Final answer: **50,000 requests/day** reach the origin.

</details>

**94.** A presigned-upload size limit is set to 5 GB/file to bound abuse. If a malicious actor attempts 1,000 uploads at the maximum allowed size, what is the worst-case storage consumed before any cleanup?

A. 5 TB
B. 5 GB
C. 500 GB
D. 50 TB

<details><summary>Answer</summary>

**A — 5 TB.** A presigned-upload size cap bounds the damage a single abusive upload can do, but it doesn't stop *volume* abuse — a determined actor can still consume large aggregate storage by repeating many max-size uploads before cleanup/quota systems catch up.

Formula: `Worst-case storage = Number of uploads × Max size per upload`

Step 1 → Uploads attempted = 1,000
Step 2 → Max size/file = 5 GB
Step 3 → `1,000 × 5 = 5,000 GB = 5 TB`

Final answer: **5 TB** worst-case storage consumed before cleanup.

</details>

**95.** A single server supports 50,000 concurrent WebSocket connections (file-descriptor/memory bound). For 500,000 expected concurrent real-time users, how many such servers are needed at minimum (ignoring redundancy)?

A. 10
B. 50
C. 5
D. 100

<details><summary>Answer</summary>

**A — 10.** WebSocket connections are long-lived and consume per-connection memory and file descriptors, so each server has a hard ceiling on concurrent connections — the minimum fleet size for a target concurrency is just that target divided by per-server capacity.

Formula: `Servers needed = Target concurrent connections / Capacity per server`

Step 1 → Target concurrent users = 500,000
Step 2 → Capacity/server = 50,000 connections
Step 3 → `500,000 / 50,000 = 10`

Final answer: **10 servers** needed at minimum (ignoring redundancy).

</details>

**96.** A single user request generates a distributed trace spanning 8 microservices, each creating 1 span. At 5,000 requests/sec, how many spans/sec must the tracing backend ingest?

A. 40,000
B. 5,000
C. 8
D. 625

<details><summary>Answer</summary>

**A — 40,000.** Distributed tracing records one span per service hop a request passes through, so the tracing backend's ingestion load scales with both request volume and the depth of the service call graph — a key sizing input for the observability pipeline.

Formula: `Spans/sec = Requests/sec × Spans per request`

Step 1 → Requests/sec = 5,000
Step 2 → Spans per request (1 per microservice) = 8
Step 3 → `5,000 × 8 = 40,000`

Final answer: **40,000 spans/sec** the tracing backend must ingest.

</details>
