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

**A — 5.** The 4 core views (logical, process, development, physical) plus the "+1" (use-case/scenario) view = 5 total.

</details>

**2.** A project adopts roughly 1 new Architecture Decision Record (ADR) every 2 weeks. Over a 6-month (26-week) project, approximately how many ADRs accumulate?

A. 13
B. 6
C. 26
D. 12

<details><summary>Answer</summary>

**A — 13.** `26 weeks / 2 weeks per ADR = 13`.

</details>

**3.** An architecture review checklist evaluates 5 "ilities" (scalability, availability, reliability, maintainability, security) for each of 8 microservices. How many total ility-assessments are performed?

A. 40
B. 13
C. 5
D. 8

<details><summary>Answer</summary>

**A — 40.** `5 × 8 = 40`.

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

**A — 1.** The constructor runs only on the first call; every subsequent call returns the already-constructed instance.

</details>

**5.** An Observer-pattern Subject has 12 registered Observers. One state-change event fires. How many `update()` calls are made?

A. 12
B. 1
C. 13
D. 144

<details><summary>Answer</summary>

**A — 12.** Every registered observer receives exactly one notification per event.

</details>

**6.** A Factory-pattern method has a `switch` with 6 product-type cases plus a `default` branch (7 total decision outcomes). Using the simple "branches + 1" cyclomatic-complexity rule, what is its cyclomatic complexity?

A. 7
B. 6
C. 8
D. 13

<details><summary>Answer</summary>

**A — 7.** 6 case branches (each an independent decision point) `+ 1 = 7`.

</details>

**7.** Following the Open/Closed Principle, a base class is extended by 4 existing subclasses; each of 3 new features adds exactly 1 new subclass (no existing code modified). How many total classes exist after adding all 3 features?

A. 7
B. 4
C. 3
D. 12

<details><summary>Answer</summary>

**A — 7.** `4 existing + 3 new = 7`.

</details>

**8.** A system with 20 domain entities splits into 4 bounded contexts (avg. 5 entities each). A 5th context is created by splitting one context's 5 entities into groups of 2 and 3. How many bounded contexts exist now, and what's the new average entities/context?

A. 5 contexts; average 4 entities/context
B. 4 contexts; average 5 entities/context
C. 6 contexts; average 3.33 entities/context
D. 5 contexts; average 5 entities/context

<details><summary>Answer</summary>

**A.** Contexts: `4 − 1 (split) + 2 (new halves) = 5`. Total entities unchanged at 20. Average `= 20/5 = 4`.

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

**A — 100 ms.** `5 × 20 ms = 100 ms` sequential overhead (versus near-zero for an in-process monolith call).

</details>

**10.** If the same 5 downstream calls are made **in parallel** instead (no dependency between them), what is the total added latency?

A. 20 ms
B. 100 ms
C. 4 ms
D. 5 ms

<details><summary>Answer</summary>

**A — 20 ms.** Parallel calls are bounded by the *slowest* single call, not the sum: `max(20,20,20,20,20) = 20 ms`.

</details>

**11.** Refactoring from a 10-service SOA into microservices splits each coarse-grained service into an average of 4 finer-grained services. How many total microservices result?

A. 40
B. 10
C. 4
D. 14

<details><summary>Answer</summary>

**A — 40.** `10 × 4 = 40`.

</details>

**12.** In an event-driven architecture, 1 event is published to a topic with 6 subscribers. How many total handler invocations occur for this single event?

A. 6
B. 1
C. 7
D. 36

<details><summary>Answer</summary>

**A — 6.** Each subscriber receives and handles its own copy of the event.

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

**A.** Request sequence cycles S1,S2,S3,S1,S2,S3,S1,S2,S3,S1 — S1 gets requests 1,4,7,10 (4 total); S2 gets 2,5,8 (3); S3 gets 3,6,9 (3).

</details>

**14.** Weighted round robin: 2 servers with weights 3:1 (S1:S2). Of 20 incoming requests, how many go to each?

A. S1=15, S2=5
B. S1=10, S2=10
C. S1=16, S2=4
D. S1=12, S2=8

<details><summary>Answer</summary>

**A.** `S1 = 20 × 3/4 = 15`; `S2 = 20 × 1/4 = 5`.

</details>

**15.** Cache hit latency = 5 ms, cache miss (DB fetch) = 50 ms, hit ratio = 80%. What is the effective average latency?

A. 14 ms
B. 27.5 ms
C. 5 ms
D. 50 ms

<details><summary>Answer</summary>

**A — 14 ms.** `0.8×5 + 0.2×50 = 4 + 10 = 14 ms`.

</details>

**16.** Cache-aside with TTL=60 sec; source data updates every 20 sec on average. How many updates could occur within one full TTL window (i.e., how stale could a cached value get right before refresh)?

A. ≈3 updates
B. ≈1 update
C. ≈60 updates
D. ≈0.33 updates

<details><summary>Answer</summary>

**A — ≈3.** `60 sec / 20 sec per update ≈ 3` updates could happen before the cache entry expires and refreshes.

</details>

**17.** 100 million user records are sharded (by user_id hash) across 50 shards. How many records per shard on average?

A. 2,000,000
B. 50,000,000
C. 2,000
D. 100,000,000

<details><summary>Answer</summary>

**A — 2,000,000.** `100,000,000 / 50 = 2,000,000`.

</details>

**18.** Vertical scaling to a premium large instance (32 cores) costs $3,200/month. Horizontal scaling to 4 commodity servers (8 cores each = 32 cores total) costs $700/server. What is the monthly savings choosing horizontal?

A. $400
B. $800
C. $0
D. $3,200

<details><summary>Answer</summary>

**A — $400.** Horizontal total `= 4 × $700 = $2,800`. Savings `= $3,200 − $2,800 = $400`.

</details>

**19.** A system has N=5 replicas. For strong consistency via `R + W > N`, if W=3, what is the minimum integer value of R?

A. 3
B. 2
C. 1
D. 5

<details><summary>Answer</summary>

**A — 3.** `R > N − W = 5 − 3 = 2`, so the smallest integer `R` satisfying this is `3` (and `3+3=6 > 5` ✓).

</details>

**20.** A read-replica lags the primary by ~200 ms on average. 1,000 reads/sec hit the replica, and 5% of them occur within 200 ms of a write to the same data (risking a stale read). How many potentially-stale reads occur per second?

A. 50
B. 200
C. 1,000
D. 5

<details><summary>Answer</summary>

**A — 50.** `1,000 × 0.05 = 50`.

</details>

**21.** A consistent-hashing ring has 10 nodes. Adding an 11th node remaps approximately what fraction of keys (the new node's fair share, `1/(n+1)`)?

A. ≈9.1%
B. ≈10%
C. ≈50%
D. ≈100%

<details><summary>Answer</summary>

**A — ≈9.1%.** `1/11 ≈ 0.0909 ≈ 9.1%` — this minimal-remapping property is exactly why consistent hashing is preferred over naive mod-N hashing when nodes are added/removed.

</details>

---

## Module 5: Distributed Systems Concepts for Architects

**22.** A cluster has 7 nodes using Raft/Paxos consensus. What is the minimum quorum (majority) required?

A. 4
B. 3
C. 7
D. 5

<details><summary>Answer</summary>

**A — 4.** `⌊7/2⌋ + 1 = 3 + 1 = 4`.

</details>

**23.** A 2PC distributed transaction has 1 coordinator and 6 participants (prepare+vote in Phase 1, commit+ack in Phase 2 = 4 messages/participant total). How many total messages are exchanged?

A. 24
B. 12
C. 6
D. 48

<details><summary>Answer</summary>

**A — 24.** `6 participants × 4 messages = 24`.

</details>

**24.** A Saga with 5 sequential steps fails at step 4, after steps 1–3 succeeded. How many compensating transactions must run to undo the completed work?

A. 3
B. 4
C. 5
D. 1

<details><summary>Answer</summary>

**A — 3.** Compensate steps 3, 2, and 1 (in reverse order) — step 4 itself never committed, so it needs no compensation.

</details>

**25.** A queue receives messages at 500/sec but the consumer processes only 300/sec. After 10 minutes of this imbalance, how large is the backlog?

A. 120,000
B. 200,000
C. 3,000
D. 18,000

<details><summary>Answer</summary>

**A — 120,000.** Surplus rate `= 500−300 = 200/sec`. Over `10×60=600` sec: `200 × 600 = 120,000`.

</details>

**26.** A token bucket has capacity=100, refill rate=10 tokens/sec, and starts full. A burst of 150 requests arrives instantly. How many are allowed immediately, and how many are rejected?

A. 100 allowed; 50 rejected
B. 150 allowed; 0 rejected
C. 50 allowed; 100 rejected
D. 10 allowed; 140 rejected

<details><summary>Answer</summary>

**A.** Only the 100 tokens currently in the bucket can be consumed instantly; the remaining `150−100=50` requests are rejected.

</details>

**27.** Using the same token bucket (refill=10 tokens/sec) once the burst has emptied it, what sustained request rate can the system support long-term?

A. 10/sec
B. 100/sec
C. 150/sec
D. 0/sec

<details><summary>Answer</summary>

**A — 10/sec.** Once burst capacity is exhausted, the refill rate becomes the long-term throughput ceiling.

</details>

**28.** A leaky bucket queue has capacity=50, leak (processing) rate=5/sec. Requests arrive at 20/sec for 10 seconds (200 total arrivals). How many are leaked (processed) versus dropped (overflow), and how many remain queued at the end?

A. 50 leaked; 100 dropped; 50 still queued
B. 200 leaked; 0 dropped; 0 queued
C. 100 leaked; 50 dropped; 50 queued
D. 50 leaked; 150 dropped; 0 queued

<details><summary>Answer</summary>

**A.** Net inflow (`20−5=15/sec`) fills the 50-capacity queue by `t=50/15≈3.33 sec`; it stays full (at 50) for the remaining `≈6.67 sec` since arrivals keep exceeding the leak rate. Leaked over the full 10 sec `= 5×10 = 50` (constant leak rate, queue never empties). Remaining queued at t=10 `= 50` (still full). Dropped `= 200 − 50 (leaked) − 50 (queued) = 100`.

</details>

**29.** A payment API's idempotency keys are valid for 24 hours. A client retries the same request 3 times within 5 minutes due to network flakiness. How many actual charges occur (assuming the first succeeds and is properly cached/deduped)?

A. 1
B. 3
C. 2
D. 0

<details><summary>Answer</summary>

**A — 1.** The 2 retries are recognized via the idempotency key and return the cached result of the first (successful) attempt — no double charge.

</details>

---

## Module 6: API Design and Communication

**30.** A REST endpoint returns a full 2 KB user object, but the client needs only 300 bytes of it. What percentage of the transferred payload is "wasted" (over-fetched)?

A. ≈85.4%
B. ≈15%
C. ≈50%
D. ≈100%

<details><summary>Answer</summary>

**A — ≈85.4%.** `(2,048 − 300) / 2,048 = 1,748/2,048 ≈ 0.854 ≈ 85.4%`.

</details>

**31.** A mobile screen needs data from 4 separate REST endpoints (100 ms RTT each), called **sequentially** (400 ms total). A single GraphQL query fetches everything in 1 round trip (100 ms). What time is saved?

A. 300 ms
B. 100 ms
C. 400 ms
D. 0 ms

<details><summary>Answer</summary>

**A — 300 ms.** `400 − 100 = 300 ms`.

</details>

**32.** API v1 is deprecated with a 6-month linear sunset, declining from 100% to 5% of traffic. At month 3 (the midpoint), what percentage of 1,000,000 daily calls still use v1?

A. 525,000
B. 500,000
C. 50,000
D. 950,000

<details><summary>Answer</summary>

**A — 525,000.** Linear decline at the midpoint: `v1 share = 100 − (100−5)×(3/6) = 100 − 47.5 = 52.5%`. `1,000,000 × 0.525 = 525,000`.

</details>

**33.** A 1,000-byte JSON message is typically ~30% smaller when encoded as protobuf (gRPC). What is the protobuf size, and what percentage of bandwidth is saved?

A. 700 bytes; 30% saved
B. 300 bytes; 70% saved
C. 1,300 bytes; no saving
D. 1,000 bytes; 0% saved

<details><summary>Answer</summary>

**A.** `1,000 × (1 − 0.30) = 700` bytes; saving `= 30%`.

</details>

**34.** A synchronous API call blocks the client for a 3-step chain (200 ms each = 600 ms total). Converting to async (fire-and-forget + webhook) reduces the client's blocking wait to just the initial ack (10 ms). What is the reduction in client-perceived latency?

A. 590 ms
B. 600 ms
C. 200 ms
D. 0 ms

<details><summary>Answer</summary>

**A — 590 ms.** `600 − 10 = 590 ms` (the 600 ms of actual work still happens, just in the background, off the client's critical path).

</details>

---

## Module 7: Data Storage and Management in System Design

**35.** A system splits 10 TB of data: 70% in a relational DB, 30% in a document DB. How much is stored in each?

A. 7 TB relational; 3 TB document
B. 5 TB; 5 TB
C. 3 TB; 7 TB
D. 10 TB; 0 TB

<details><summary>Answer</summary>

**A.** `10 × 0.7 = 7 TB`; `10 × 0.3 = 3 TB`.

</details>

**36.** A 1 TB table gets 3 secondary indexes, each averaging 15% of the base table's size. How much additional storage do the indexes add, and what's the new total?

A. 450 GB added; 1.45 TB total
B. 150 GB added; 1.15 TB total
C. 1 TB added; 2 TB total
D. 45 GB added; 1.045 TB total

<details><summary>Answer</summary>

**A.** `1 TB × 0.15 × 3 = 0.45 TB = 450 GB` added. Total `= 1 TB + 450 GB = 1.45 TB`.

</details>

**37.** An orders table is range-partitioned by month into 12 monthly partitions, holding 240 million rows total (1 year of data). How many rows does each partition hold on average?

A. 20,000,000
B. 240,000,000
C. 12
D. 2,000,000

<details><summary>Answer</summary>

**A — 20,000,000.** `240,000,000 / 12 = 20,000,000`.

</details>

**38.** A workload needs 500,000 writes/sec. A relational DB instance handles 5,000 writes/sec/shard (100 shards needed); a NoSQL node handles 50,000 writes/sec/node (10 nodes needed). What is the node-count ratio (relational shards vs. NoSQL nodes) for the same throughput target?

A. 10× fewer NoSQL nodes needed
B. Equal nodes needed
C. 10× more NoSQL nodes needed
D. 100× fewer NoSQL nodes needed

<details><summary>Answer</summary>

**A.** `100 shards / 10 nodes = 10×` fewer nodes needed with the higher-throughput-per-node NoSQL option.

</details>

**39.** A write chains through 5 replicas sequentially (primary→R1→R2→R3→R4→R5), each hop adding 150 ms replication lag. What is the worst-case total lag for the last replica (R5) to receive the write?

A. 750 ms
B. 150 ms
C. 600 ms
D. 900 ms

<details><summary>Answer</summary>

**A — 750 ms.** `5 hops × 150 ms = 750 ms` (primary→R1, R1→R2, R2→R3, R3→R4, R4→R5).

</details>

---

## Module 8: Scalability Case Studies

**40.** A URL shortener uses base62 encoding (a–z, A–Z, 0–9 = 62 characters) with a 7-character code. How many unique URLs can this represent?

A. ≈3.52 trillion
B. ≈56.8 billion
C. ≈916 million
D. ≈3.52 billion

<details><summary>Answer</summary>

**A — ≈3.52 trillion.** `62⁷ = 3,521,614,606,208 ≈ 3.52 × 10¹²`.

</details>

**41.** The service only needs to support 1 billion actual shortened URLs over its lifetime, each stored record averaging 500 bytes. What total storage is needed?

A. 500 GB
B. 500 MB
C. 500 TB
D. 5 TB

<details><summary>Answer</summary>

**A — 500 GB.** `1,000,000,000 × 500 bytes = 500,000,000,000 bytes = 500 GB`.

</details>

**42.** A rate limiter must handle 1 million active users, each allowed up to 100 requests/minute. What is the aggregate peak QPS the rate-limiting system itself must handle if all users hit their max simultaneously?

A. ≈1.67 million QPS
B. ≈100,000 QPS
C. ≈1,000,000 QPS
D. ≈16,667 QPS

<details><summary>Answer</summary>

**A — ≈1.67 million QPS.** `1,000,000 × 100 / 60 ≈ 1,666,667` QPS.

</details>

**43.** A user with 1 million followers posts an update. Using **fanout-on-write** (push model), how many individual feed-insert operations does this trigger?

A. 1,000,000
B. 1,000
C. 1
D. 10,000

<details><summary>Answer</summary>

**A — 1,000,000.** One feed-insert per follower.

</details>

**44.** For the same celebrity (1M followers), using **fanout-on-read** (pull model) instead, how many feed-insert operations occur at post time?

A. 0
B. 1
C. 1,000,000
D. 1,000

<details><summary>Answer</summary>

**A — 0.** Nothing is pre-computed at post time; each follower's feed is assembled on demand when they request their timeline — exactly why hybrid fanout (push for normal users, pull for celebrities) is the standard answer to the "celebrity problem."

</details>

**45.** A chat app has 10 million daily active users, each sending an average of 40 messages/day, averaging 100 bytes each (text only). What is the daily storage growth?

A. 40 GB/day
B. 4 GB/day
C. 400 GB/day
D. 4 TB/day

<details><summary>Answer</summary>

**A — 40 GB/day.** `10,000,000 × 40 × 100 bytes = 40,000,000,000 bytes = 40 GB`.

</details>

**46.** A distributed file-storage system (Dropbox-style) splits a 1 GB file into 4 MB chunks. How many chunks does this produce?

A. 256
B. 250
C. 1,024
D. 4

<details><summary>Answer</summary>

**A — 256.** `1,024 MB / 4 MB = 256` chunks.

</details>

**47.** A ride-sharing service divides a 20 km × 20 km city into a grid of 0.5 km × 0.5 km cells for driver matching. How many grid cells exist?

A. 1,600
B. 400
C. 40
D. 6,400

<details><summary>Answer</summary>

**A — 1,600.** `(20/0.5) × (20/0.5) = 40 × 40 = 1,600`.

</details>

**48.** A single hotel room receives 50 simultaneous booking attempts for the same date, guarded by optimistic locking (version check). How many of the 50 attempts can succeed in booking that one room?

A. 1
B. 50
C. 25
D. 0

<details><summary>Answer</summary>

**A — 1.** Only the first write to commit wins the version check; all other 49 fail and must retry or see "already booked" — this is exactly the double-booking prevention mechanism at work.

</details>

---

## Module 9: Reliability, Availability, and Fault Tolerance

**49.** A single server has 99% availability (1% downtime). Adding 1 independent redundant failover server (both must fail simultaneously for an outage) gives what combined availability?

A. 99.99%
B. 99.9%
C. 99%
D. 99.999%

<details><summary>Answer</summary>

**A — 99.99%.** Combined unavailability `= 0.01 × 0.01 = 0.0001 = 0.01%`. Availability `= 100% − 0.01% = 99.99%`.

</details>

**50.** With 3 independent servers, each at 99% availability, what is the combined availability (all three must fail simultaneously for an outage)?

A. 99.9999% ("six nines")
B. 99.99%
C. 99.999%
D. 99.9%

<details><summary>Answer</summary>

**A.** Combined unavailability `= 0.01³ = 0.000001 = 0.0001%`. Availability `= 99.9999%`.

</details>

**51.** Backups run every 4 hours (RPO = 4 hours max), and restore takes 30 minutes (RTO = 30 min). A failure occurs 3 hours 15 minutes after the last backup. How much data (in time) is lost, and how long until the system is back online?

A. 3.25 hours lost; 30 minutes to recover
B. 4 hours lost; 30 minutes
C. 3.25 hours lost; 4 hours
D. 0 lost; 30 minutes

<details><summary>Answer</summary>

**A.** Data loss `= time since last backup = 3.25 hours` (within the 4-hour RPO bound). Recovery `= 30 min` (the RTO).

</details>

**52.** A circuit breaker opens after ≥5 failures in a rolling window of 10 requests (50% threshold). A service shows 6 failures in its last 10 requests. Does the breaker open?

A. Yes — 6 failures ≥ the 5-failure threshold (60% ≥ 50%)
B. No — 6 < 10
C. Yes, but only after 20 requests
D. No — the threshold is an absolute 10 failures

<details><summary>Answer</summary>

**A.** `6 ≥ 5` and `6/10 = 60% ≥ 50%` — the breaker trips open.

</details>

**53.** A chaos experiment terminates 10% of instances in a 200-instance fleet. The system tolerates up to 15% instance loss without customer impact. How many instances are terminated, and is this within safe tolerance?

A. 20 terminated — within the 30-instance safe tolerance
B. 30 terminated — exactly at the limit
C. 40 terminated — exceeds tolerance
D. 10 terminated

<details><summary>Answer</summary>

**A.** `200 × 0.10 = 20` terminated. Safe tolerance `= 200 × 0.15 = 30`. Since `20 < 30`, the experiment stays within safe bounds.

</details>

**54.** Health checks run every 10 seconds; a service needs 3 consecutive failed checks before being marked unhealthy and restarted. What is the maximum (worst-case) detection latency, from the actual failure to restart initiation?

A. 30 sec
B. 10 sec
C. 3 sec
D. 20 sec

<details><summary>Answer</summary>

**A — 30 sec.** Worst case: the failure occurs right after a successful check, so it takes nearly 3 full 10-second intervals (`3×10=30 sec`) to accumulate 3 consecutive failures.

</details>

**55.** Asynchronous cross-region replication has an average lag of 2 seconds. During a regional failover (promoting the secondary), what is the expected data loss window?

A. ≈2 seconds
B. ≈2 minutes
C. 0 (no loss, synchronous)
D. ≈2 hours

<details><summary>Answer</summary>

**A — ≈2 seconds.** The expected RPO under this async setup equals the average replication lag at the moment of failure (worst case could be higher if lag spikes, but 2 sec is the baseline expectation).

</details>

---

## Module 10: Security Architecture

**56.** A JWT (header + payload + HS256 signature) totals 229 bytes and is sent on every API request. For 10 million requests/day, what is the total daily bandwidth overhead from JWTs alone?

A. ≈2.29 GB/day
B. ≈229 MB/day
C. ≈22.9 GB/day
D. ≈229 GB/day

<details><summary>Answer</summary>

**A — ≈2.29 GB/day.** `10,000,000 × 229 bytes = 2,290,000,000 bytes ≈ 2.29 GB`.

</details>

**57.** An OAuth2 access token expires after 1 hour; a user session lasts 8 active hours. Assuming refresh happens exactly at each expiry, how many token refreshes occur during the session?

A. 7
B. 8
C. 1
D. 0

<details><summary>Answer</summary>

**A — 7.** The initial token covers hour 1; 7 more refreshes are needed to cover hours 2 through 8 (`8 total tokens = 1 initial + 7 refreshes`).

</details>

**58.** Login throttling limits 5 attempts/account/15 minutes. An attacker targets 1,000 different accounts simultaneously. What is the maximum total login attempts possible across all accounts in that 15-minute window?

A. 5,000
B. 5
C. 1,000
D. 15,000

<details><summary>Answer</summary>

**A — 5,000.** `1,000 accounts × 5 attempts = 5,000` (per-account throttling doesn't limit the attacker's total volume across many accounts — a key threat-modeling insight).

</details>

**59.** A threat model flags 20% of an API's 25 endpoints as "high risk" (handling sensitive data, needing deeper auth review). How many endpoints need this review?

A. 5
B. 20
C. 25
D. 4

<details><summary>Answer</summary>

**A — 5.** `25 × 0.2 = 5`.

</details>

---

## Module 11: Observability and DevOps for Architecture

**60.** A system logs 50,000 lines/sec, averaging 200 bytes/line. What is the daily log volume?

A. ≈864 GB/day
B. ≈86.4 GB/day
C. ≈8.64 TB/day
D. ≈8.64 GB/day

<details><summary>Answer</summary>

**A — ≈864 GB/day.** `50,000 × 200 bytes × 86,400 sec = 864,000,000,000 bytes ≈ 864 GB`.

</details>

**61.** A CI/CD pipeline has 4 independent test suites, each taking 10 minutes, currently run sequentially (40 min total). Parallelizing across 4 runners reduces the critical path to the slowest single suite (10 min). What time is saved?

A. 30 min
B. 40 min
C. 10 min
D. 0 min

<details><summary>Answer</summary>

**A — 30 min.** `40 − 10 = 30 min`.

</details>

**62.** A monitoring system stores 1 data point every 10 seconds per host, for 500 hosts, each point = 16 bytes. What is the daily storage volume?

A. ≈69.1 MB/day
B. ≈6.91 MB/day
C. ≈691 MB/day
D. ≈6.91 GB/day

<details><summary>Answer</summary>

**A — ≈69.1 MB/day.** `500 hosts × (86,400/10) points/host × 16 bytes = 500 × 8,640 × 16 = 69,120,000 bytes ≈ 69.1 MB`.

</details>

**63.** Manual infrastructure provisioning takes 4 hours/environment; IaC (Terraform) automation reduces it to 15 minutes. For 20 ephemeral test environments/month, what is the monthly time saved?

A. 75 hours
B. 80 hours
C. 5 hours
D. 60 hours

<details><summary>Answer</summary>

**A — 75 hours.** Manual `= 20×4 = 80` hours. IaC `= 20×0.25 = 5` hours. Saved `= 80 − 5 = 75` hours.

</details>

---

## Module 12: Architecting for the Cloud

**64.** A US-only deployment serves Asian users at 200 ms RTT; a regional replica in Asia reduces this to 20 ms. What is the latency reduction factor?

A. 10×
B. 2×
C. 20×
D. 100×

<details><summary>Answer</summary>

**A — 10×.** `200/20 = 10`.

</details>

**65.** Following 12-factor "config in environment," an app has dev/staging/prod (3 environments), each needing its own copy of 15 config variables. How many total config-variable *instances* exist across all environments?

A. 45
B. 15
C. 3
D. 5

<details><summary>Answer</summary>

**A — 45.** `15 × 3 = 45` (same 15 variable *names*, but each environment holds its own separate values/instances).

</details>

**66.** On-demand compute costs $0.10/hour; a 1-year reserved instance (40% discount) costs $0.06/hour effectively. For a 24/7 workload over 1 year (8,760 hours), what is the annual savings choosing reserved?

A. ≈$350.40
B. ≈$876
C. ≈$525.60
D. ≈$0

<details><summary>Answer</summary>

**A — ≈$350.40.** On-demand `= 8,760 × 0.10 = $876`. Reserved `= 8,760 × 0.06 = $525.60`. Savings `= $876 − $525.60 = $350.40`.

</details>

**67.** 50 proprietary cloud-specific API calls are scattered across a codebase; refactoring to cloud-agnostic abstractions takes an estimated 2 developer-hours per call. What is the total estimated migration effort?

A. 100 hours (≈12.5 developer-days at 8 hr/day)
B. 50 hours
C. 200 hours
D. 25 hours

<details><summary>Answer</summary>

**A.** `50 × 2 = 100` hours `/ 8 hr/day ≈ 12.5` developer-days.

</details>

---

## Module 13: Capacity Estimation and Trade-off Analysis

**68.** A service has 100 million daily active users, each making 20 requests/day on average, spread evenly across 86,400 seconds/day. What is the average QPS?

A. ≈23,148
B. ≈2,000,000
C. ≈1,157
D. ≈231,480

<details><summary>Answer</summary>

**A — ≈23,148.** `100,000,000 × 20 / 86,400 ≈ 23,148` requests/sec.

</details>

**69.** Using a common system-design rule of thumb (peak = 3× the daily average), and the average QPS of ≈23,148 from MCQ 68, what peak QPS must the system be provisioned for?

A. ≈69,444
B. ≈23,148
C. ≈7,049
D. ≈231,480

<details><summary>Answer</summary>

**A — ≈69,444.** `23,148 × 3 ≈ 69,444`.

</details>

**70.** A photo-sharing service receives 50 million uploads/day, each averaging 2 MB. What is the daily storage growth, and the approximate annual growth (365 days)?

A. 100 TB/day; ≈36.5 PB/year
B. 100 GB/day; ≈36.5 TB/year
C. 50 TB/day; ≈18.25 PB/year
D. 200 TB/day; ≈73 PB/year

<details><summary>Answer</summary>

**A.** `50,000,000 × 2 MB = 100,000,000 MB = 100 TB/day`. Over 1 year: `100 × 365 = 36,500 TB ≈ 36.5 PB`.

</details>

**71.** A video-streaming service has 1 million concurrent viewers, each streaming at an average bitrate of 5 Mbps. What is the total bandwidth required?

A. 5 Tbps
B. 5 Gbps
C. 500 Gbps
D. 50 Tbps

<details><summary>Answer</summary>

**A — 5 Tbps.** `1,000,000 × 5 Mbps = 5,000,000 Mbps = 5,000 Gbps = 5 Tbps`.

</details>

**72.** A 1 TB dataset follows the 80/20 rule (80% of traffic hits 20% of the data). What is the minimum cache size needed to hold this "hot" portion and capture 80% of traffic?

A. 200 GB
B. 800 GB
C. 500 GB
D. 1 TB

<details><summary>Answer</summary>

**A — 200 GB.** `1 TB × 0.20 = 200 GB`.

</details>

**73.** A server handles 10,000 concurrent requests; each holds a DB connection for 50 ms out of a 200 ms average request duration (25% of the time). How many DB connections are needed concurrently, on average?

A. 2,500
B. 10,000
C. 50
D. 200

<details><summary>Answer</summary>

**A — 2,500.** `10,000 × (50/200) = 10,000 × 0.25 = 2,500`.

</details>

**74.** A system handles 10,000 QPS at 60% CPU utilization currently. For an expected 3× traffic growth (30,000 QPS) while staying at a safe 70% max utilization target, what capacity-scaling factor (versus current fleet size) is needed?

A. ≈2.57×
B. ≈3×
C. ≈1.75×
D. ≈5×

<details><summary>Answer</summary>

**A — ≈2.57×.** Current theoretical max capacity `= 10,000/0.6 ≈ 16,667` QPS. Needed theoretical max `= 30,000/0.7 ≈ 42,857` QPS. Scale factor `= 42,857/16,667 ≈ 2.57`.

</details>

**75.** Choosing "EL" (else-latency) over "EC" (else-consistency) in PACELC: eventual consistency gives 10 ms reads, versus 150 ms for strongly consistent cross-region quorum reads. What is the latency improvement factor?

A. 15×
B. 10×
C. 100×
D. 1.5×

<details><summary>Answer</summary>

**A — 15×.** `150/10 = 15`.

</details>

**76.** A system-design interview scores 5 NFRs (scalability, availability, consistency, latency, cost) each 1–5 for importance. A financial trading system scores (5,5,5,5,2), averaging `22/5=4.4`. A social media feed system scores (4,3,2,4,5). What is its average importance score?

A. 3.6
B. 4.4 (same)
C. 5 (max)
D. 18 (sum, not average)

<details><summary>Answer</summary>

**A — 3.6.** `(4+3+2+4+5)/5 = 18/5 = 3.6` — noticeably lower than the trading system's 4.4, reflecting that a social feed can tolerate more relaxed consistency/latency trade-offs than a financial system.

</details>

---

## Module 14: Concurrency Control and Data-Integrity Patterns (Practical)

**77.** 20 concurrent update attempts target the same row under optimistic (version-column) locking. Only 1 succeeds per contention round (the rest get HTTP 409 and retry). Assuming the same worst-case contention repeats in round 2, how many of the original 20 updates have succeeded after 2 rounds?

A. 2
B. 20
C. 1
D. 19

<details><summary>Answer</summary>

**A — 2.** Round 1: 1 succeeds, 19 fail (409). Round 2 (worst-case repeat contention among the 19 retriers): 1 more succeeds, 18 fail. Total succeeded `= 1+1 = 2`.

</details>

**78.** 10 requests use `SELECT ... FOR UPDATE` (pessimistic locking) on the same row, processed serially, each holding the lock for 20 ms. What is the total time for all 10 to complete?

A. 200 ms
B. 20 ms
C. 100 ms
D. 2,000 ms

<details><summary>Answer</summary>

**A — 200 ms.** `10 × 20 ms = 200 ms` (pure serialization — no two can hold the row lock simultaneously).

</details>

**79.** A Redis-based distributed lock has a 30-second TTL to guard against a crashed holder. The actual critical-section work normally takes 5 seconds. What safety margin (multiplier) does the TTL provide?

A. 6×
B. 30×
C. 5×
D. 1×

<details><summary>Answer</summary>

**A — 6×.** `30 / 5 = 6`.

</details>

**80.** A payment API generates 128-bit UUID idempotency keys, valid 24 hours, at a rate of 1,000 requests/sec. How many keys are generated in 24 hours, and is collision a practical concern given the 128-bit space?

A. ≈8.64 × 10⁷ keys; collision risk is negligible given 2¹²⁸ possible values
B. ≈8.64 × 10⁷ keys; high collision risk
C. 86,400 keys; negligible risk
D. 864,000 keys; high risk

<details><summary>Answer</summary>

**A.** `1,000 × 86,400 sec = 86,400,000 ≈ 8.64×10⁷` keys — utterly dwarfed by the `2¹²⁸ ≈ 3.4×10³⁸` possible UUID values, so collision probability is negligible (per the birthday bound).

</details>

**81.** A transactional-outbox relay polls the outbox table every 500 ms to publish pending events. What is the worst-case latency added between a DB commit and the event actually being published?

A. 500 ms
B. 250 ms
C. 1,000 ms
D. 0 ms

<details><summary>Answer</summary>

**A — 500 ms.** Worst case: the event is written just after a poll completes, so it must wait a full polling interval before the next poll picks it up.

</details>

**82.** An idempotent-consumer inbox table stores dedup keys for 2 million messages/day, retained for 7 days before cleanup. What is the steady-state size of the inbox table (in keys) once the retention window is fully "warmed up"?

A. 14,000,000
B. 2,000,000
C. 7,000,000
D. 98,000,000

<details><summary>Answer</summary>

**A — 14,000,000.** `2,000,000 × 7 = 14,000,000` keys held at steady state (oldest keys age out daily as new ones are added).

</details>

**83.** A signup form's double-click bug causes duplicate submissions for 2% of 500,000 daily signups. A UNIQUE constraint on email silently prevents these from creating duplicate accounts. How many duplicate-prevention "saves" happen per day?

A. 10,000
B. 2,000
C. 5,000
D. 50,000

<details><summary>Answer</summary>

**A — 10,000.** `500,000 × 0.02 = 10,000`.

</details>

---

## Module 15: Reliable Delivery and Resilience Patterns (Practical)

**84.** Exponential backoff: base delay=1 sec, factor=2, delay for attempt `n` (0-indexed) `= base × 2ⁿ`. What is the delay (before jitter) for the 4th retry (n=3)?

A. 8 sec
B. 4 sec
C. 16 sec
D. 2 sec

<details><summary>Answer</summary>

**A — 8 sec.** `1 × 2³ = 8 sec`.

</details>

**85.** Using the same backoff scheme, with a bounded max of 5 retries (n=0 through 4, delays 1,2,4,8,16), what is the total cumulative wait time across all 5 retries?

A. 31 sec
B. 32 sec
C. 16 sec
D. 63 sec

<details><summary>Answer</summary>

**A — 31 sec.** `1+2+4+8+16 = 31 sec`.

</details>

**86.** A job queue processes 10,000 jobs/hour with a 0.5% permanent-failure rate (jobs that exhaust all retries and land in the dead-letter queue). How many jobs land in the DLQ per 24-hour day?

A. 1,200
B. 500
C. 2,400
D. 120

<details><summary>Answer</summary>

**A — 1,200.** `10,000 × 24 × 0.005 = 240,000 × 0.005 = 1,200`.

</details>

**87.** A half-open circuit allows 3 probe requests through; it closes if at least 2 of 3 succeed. If the underlying service has genuinely recovered to a 95% per-request success rate, what is the probability the circuit closes (at least 2 of 3 succeed)?

A. ≈99.3%
B. ≈95%
C. ≈90.25%
D. ≈85.7%

<details><summary>Answer</summary>

**A — ≈99.3%.** `P(exactly 2) = C(3,2)×0.95²×0.05 = 3×0.9025×0.05 = 0.135375`. `P(exactly 3) = 0.95³ = 0.857375`. `P(≥2) = 0.135375+0.857375 = 0.99275 ≈ 99.3%`.

</details>

**88.** Per-IP rate limiting allows 10 requests/minute; an automated scanner sends 100 requests/minute from one IP. How many requests are allowed, and how many get HTTP 429?

A. 10 allowed; 90 rejected (429)
B. 100 allowed; 0 rejected
C. 50 allowed; 50 rejected
D. 0 allowed; 100 rejected

<details><summary>Answer</summary>

**A.** Only the first 10/minute are allowed; the remaining `100−10=90` receive `429 Too Many Requests`.

</details>

**89.** A background job is mistakenly dispatched 2 ms after a DB transaction *begins* committing, but the commit takes 5 ms to finalize. If the worker reads the DB immediately on dispatch, what is the race-condition window (in ms) during which it might read stale/missing data?

A. ≈3 ms
B. 0 ms (no issue)
C. 5 ms
D. 2 ms

<details><summary>Answer</summary>

**A — ≈3 ms.** The commit needs the full 5 ms to finalize, but the worker (dispatched at the 2 ms mark) could run and read immediately — leaving a `5−2=3 ms` window where the write isn't yet visible. This is exactly why the correct pattern dispatches the job *after* commit, not before/during.

</details>

---

## Module 16: Performance and Data-Access Patterns (Practical)

**90.** `OFFSET 1,000,000 LIMIT 20` forces the DB to scan and discard 1,000,000 rows before returning 20. At 0.001 ms/row scan cost, how long does the discard portion alone take?

A. 1 sec
B. 1 ms
C. 100 ms
D. 10 sec

<details><summary>Answer</summary>

**A — 1 sec.** `1,000,000 × 0.001 ms = 1,000 ms = 1 sec`.

</details>

**91.** For the same deep page, cursor-based (keyset) pagination (`WHERE id > last_seen_id LIMIT 20`, using an index) costs a roughly constant ~0.1 ms regardless of depth. What is the speedup factor over offset pagination at this depth (MCQ 90's 1,000 ms)?

A. 10,000×
B. 1,000×
C. 100×
D. 10×

<details><summary>Answer</summary>

**A — 10,000×.** `1,000 ms / 0.1 ms = 10,000`.

</details>

**92.** A table has 1 million rows. A composite index on `(status, created_at)` first narrows via `status` (4 distinct values, 1/4 selectivity → 250,000 rows), then via a 30-day `created_at` range out of 730 days of data (30/730 additional selectivity). How many rows must the index seek ultimately examine?

A. ≈10,274
B. ≈250,000
C. ≈30,000
D. ≈41,096

<details><summary>Answer</summary>

**A — ≈10,274.** `1,000,000 × (1/4) × (30/730) ≈ 1,000,000 × 0.25 × 0.0411 ≈ 10,274`.

</details>

**93.** A CDN achieves a 95% cache-hit ratio for static assets. Without a CDN, the origin serves 1,000,000 requests/day. With the CDN (only misses reach origin), how many requests/day does the origin now receive?

A. 50,000
B. 950,000
C. 5,000
D. 100,000

<details><summary>Answer</summary>

**A — 50,000.** `1,000,000 × (1 − 0.95) = 1,000,000 × 0.05 = 50,000`.

</details>

**94.** A presigned-upload size limit is set to 5 GB/file to bound abuse. If a malicious actor attempts 1,000 uploads at the maximum allowed size, what is the worst-case storage consumed before any cleanup?

A. 5 TB
B. 5 GB
C. 500 GB
D. 50 TB

<details><summary>Answer</summary>

**A — 5 TB.** `1,000 × 5 GB = 5,000 GB = 5 TB`.

</details>

**95.** A single server supports 50,000 concurrent WebSocket connections (file-descriptor/memory bound). For 500,000 expected concurrent real-time users, how many such servers are needed at minimum (ignoring redundancy)?

A. 10
B. 50
C. 5
D. 100

<details><summary>Answer</summary>

**A — 10.** `500,000 / 50,000 = 10`.

</details>

**96.** A single user request generates a distributed trace spanning 8 microservices, each creating 1 span. At 5,000 requests/sec, how many spans/sec must the tracing backend ingest?

A. 40,000
B. 5,000
C. 8
D. 625

<details><summary>Answer</summary>

**A — 40,000.** `5,000 × 8 = 40,000` spans/sec.

</details>
