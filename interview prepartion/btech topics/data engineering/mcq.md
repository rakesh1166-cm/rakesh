# Data Engineering — MCQ Quiz (Numerical)

> Open this file in **Markdown preview** (`Ctrl+Shift+V` in VS Code) so the answers stay hidden until you click **Answer**.
>
> Like the other subjects in this set, Data Engineering doesn't have a stable archive of citable past exam papers the way Data Structures or DBMS does. Every question below is an **original**, exam-style numerical problem built around the calculations that actually come up in data engineering interviews and system design — partition/parallelism math, SCD row-count tracking, Kafka/stream throughput, cloud warehouse billing, query-cost estimation, and pipeline scheduling/backfill arithmetic.

---

## Module 1: Foundations of Data Engineering

**1.** Batch ingestion rate. A nightly batch job ingests 2,400,000 rows over a 4-hour window. What is the average ingestion rate, in rows/second?

A. 150
B. 166.67
C. 200
D. 240

<details>
<summary>Answer</summary>

**B — 166.67 rows/s.** Window length: `4 × 3600 = 14,400` seconds. Rate: `2,400,000 / 14,400 ≈ 166.67` rows/s.

</details>

**2.** OLTP vs. OLAP throughput comparison. An OLTP system processes 500 transactions/second, each touching 3 rows on average (a total "row-touch rate" of `500 × 3 = 1,500` rows/s). A single OLAP query scans 50,000,000 rows in 8 seconds. What is the OLAP query's scan throughput, and roughly how many times higher is it than the OLTP system's row-touch rate?

A. 6,250,000 rows/s; ~4,167×
B. 6,250,000 rows/s; ~833×
C. 625,000 rows/s; ~417×
D. 50,000,000 rows/s; ~33,333×

<details>
<summary>Answer</summary>

**A.** OLAP throughput: `50,000,000 / 8 = 6,250,000` rows/s. Ratio: `6,250,000 / 1,500 ≈ 4,167×`. This huge gap is exactly why OLAP engines (columnar storage, parallel scans) are architected so differently from OLTP engines (row-oriented, optimized for small, frequent, indexed operations) — they're solving very different throughput problems.

</details>

**3.** ETL vs. ELT — time to first queryable data. An ETL pipeline transforms data before loading it (45 min transform + 15 min load = 60 min before any data is queryable). An ELT pipeline loads raw data first (15 min, after which raw data is immediately queryable for ad-hoc use) and transforms afterward inside the warehouse (30 more minutes for the transformed version). How much earlier is *raw* data available under ELT than *any* data is available under ETL?

A. 15 minutes
B. 30 minutes
C. 45 minutes
D. 60 minutes

<details>
<summary>Answer</summary>

**C — 45 minutes.** ETL: no data is queryable until the full 60-minute transform+load completes. ELT: raw data is queryable after just 15 minutes. Difference: `60 − 15 = 45` minutes.

</details>

**4.** Lifecycle latency budget. A pipeline's SLA requires end-to-end latency (generation → serving) under 30 minutes. Measured stage latencies: generation→ingestion 5 min, ingestion→transformation 8 min, transformation→serving 10 min. What is the total measured latency, and by what margin does it beat the SLA?

A. 23 min total; 7 min margin
B. 23 min total; 10 min margin
C. 30 min total; 0 min margin
D. 25 min total; 5 min margin

<details>
<summary>Answer</summary>

**A.** Total: `5 + 8 + 10 = 23` min. Margin: `30 − 23 = 7` min.

</details>

---

## Module 2: Databases and Storage Systems

**5.** Columnar compression ratio. A 100 GB CSV dataset is converted to Parquet, shrinking to 18 GB. What is the compression ratio and the percentage size reduction?

A. 5.56 : 1; 82% reduction
B. 5.56 : 1; 18% reduction
C. 1 : 5.56; 82% reduction
D. 5 : 1; 80% reduction

<details>
<summary>Answer</summary>

**A.** Ratio: `100 / 18 ≈ 5.56 : 1`. Reduction: `(100 − 18) / 100 = 0.82 = 82%`.

</details>

**6.** Column pruning savings. A table has 50 columns of roughly equal size, stored in columnar (Parquet) format. A query selects only 4 of those columns. Roughly what percentage of the table's total on-disk data does the columnar engine need to scan (versus a row-oriented format, which would need 100% regardless)?

A. 4%
B. 8%
C. 12%
D. 20%

<details>
<summary>Answer</summary>

**B — 8%.** `4 / 50 = 0.08 = 8%`. This "read only the columns you need" behavior is the single biggest reason analytical (OLAP) workloads prefer columnar formats over row-oriented ones.

</details>

**7.** Object storage GET request cost. Object storage charges $0.0004 per 1,000 GET requests. A data lake access pattern triggers 2,500,000 GETs in a month. What is the monthly GET cost?

A. $0.25
B. $1.00
C. $2.50
D. $4.00

<details>
<summary>Answer</summary>

**B — $1.00.** `(2,500,000 / 1,000) × $0.0004 = 2,500 × $0.0004 = $1.00`.

</details>

**8.** Row-oriented vs. columnar point lookup. A row-oriented store must read an entire row (2,000 bytes, across 50 columns) to answer a query needing just 1 column. A columnar store instead reads only that 1 column's 40-byte value for the row. How many times more data does the row-oriented store read for this lookup?

A. 12.5×
B. 25×
C. 50×
D. 100×

<details>
<summary>Answer</summary>

**C — 50×.** `2,000 / 40 = 50`.

</details>

**9.** Hash-based sharding distribution. A document database shards data across 8 shards using `hash(document_id) mod 8`. With 10,000,000 uniformly-distributed documents, approximately what percentage (and count) of documents does each shard hold?

A. 8%; 800,000 docs
B. 10%; 1,000,000 docs
C. 12.5%; 1,250,000 docs
D. 16.7%; 1,666,667 docs

<details>
<summary>Answer</summary>

**C — 12.5%; 1,250,000 docs.** Uniform hashing spreads data evenly: `100% / 8 = 12.5%` per shard; `10,000,000 / 8 = 1,250,000` docs per shard.

</details>

**10.** Blended lakehouse storage cost. A lakehouse stores 80% of its 10 TB (10,240 GB) in cheap object storage ($0.023/GB/month) and 20% in a faster cached tier ($0.10/GB/month). What is the total monthly storage cost?

A. $235.52
B. $393.22
C. $450.00
D. $1,024.00

<details>
<summary>Answer</summary>

**B — $393.22.** Cheap tier: `0.80 × 10,240 = 8,192 GB × $0.023 = $188.42`. Cached tier: `0.20 × 10,240 = 2,048 GB × $0.10 = $204.80`. Total: `$188.42 + $204.80 ≈ $393.22`.

</details>

**11.** Predicate pushdown on row groups. A Parquet file has 10 row groups of 1,000,000 rows each (10,000,000 rows total). A query's predicate pushdown filter uses min/max statistics to skip 7 row groups entirely, requiring a full scan of only the remaining 3. How many rows does the engine actually read?

A. 3,000,000
B. 7,000,000
C. 9,000,000
D. 10,000,000

<details>
<summary>Answer</summary>

**A — 3,000,000.** `3 row groups × 1,000,000 rows = 3,000,000` — the other 7,000,000 rows are never touched, thanks to statistics-based pruning.

</details>

---

## Module 3: Data Modeling

**12.** Fact table row volume. A retail star schema records 1 fact row per line-item per order. The store processes 50,000 orders/day, averaging 3.5 line items per order. How many fact rows are generated per day, and per year (365 days)?

A. 175,000/day; 63,875,000/year
B. 175,000/day; 63,000,000/year
C. 50,000/day; 18,250,000/year
D. 192,500/day; 70,262,500/year

<details>
<summary>Answer</summary>

**A.** Per day: `50,000 × 3.5 = 175,000`. Per year: `175,000 × 365 = 63,875,000`.

</details>

**13.** Surrogate key exhaustion timeline. A dimension table uses a 4-byte **signed** integer surrogate key (max value `2³¹ − 1 ≈ 2.147` billion). The business adds 2,000 new rows per day and never deletes any. Roughly how many **years** until the key range would be exhausted?

A. 294 years
B. 2,942 years
C. 29,420 years
D. 2,147 years

<details>
<summary>Answer</summary>

**B — ≈2,942 years.** Days to exhaustion: `2,147,483,647 / 2,000 ≈ 1,073,742` days. Years: `1,073,742 / 365 ≈ 2,942` years. This is exactly why a 4-byte surrogate key is almost never a real practical constraint at normal business growth rates — the limit is effectively millennia away.

</details>

**14.** SCD Type 2 — row growth. A customer dimension (10,000 customers) is managed as SCD Type 2. Each customer's address changes twice, on average, over 5 years, each change inserting a new version row (old rows are expired, not deleted). How many total rows exist in the dimension after 5 years?

A. 10,000
B. 20,000
C. 30,000
D. 50,000

<details>
<summary>Answer</summary>

**C — 30,000.** Each customer ends up with `1 (original) + 2 (changes) = 3` rows. `10,000 × 3 = 30,000`.

</details>

**15.** SCD Type 2 — identifying the current row. A customer's SCD Type 2 history has 3 rows with `effective_end_date` values `2022-01-01`, `2023-06-15`, and `NULL` (NULL meaning "still active"). How many of these 3 rows have `is_current = TRUE`?

A. 0
B. 1
C. 2
D. 3

<details>
<summary>Answer</summary>

**B — 1.** Only the row with `effective_end_date = NULL` represents the current, still-active version; the other two are historical (expired) versions.

</details>

**16.** Snowflake schema join overhead. A star schema needs 4 joins (fact → each of 4 dimensions) for a typical report. The equivalent snowflake schema normalizes 2 of those 4 dimensions further, each requiring 1 extra join to reach its sub-dimension. How many total joins does the snowflake-schema query need?

A. 4
B. 5
C. 6
D. 8

<details>
<summary>Answer</summary>

**C — 6.** Original 4 joins, plus 1 extra join for each of the 2 further-normalized dimensions: `4 + 2 = 6`.

</details>

**17.** Denormalization storage cost. A normalized schema stores `customer_name` once per customer (10,000 customers × 20 bytes = 200,000 bytes total). A denormalized fact table instead repeats `customer_name` on every one of its 5,000,000 fact rows. Roughly how much *additional* storage (in MB, using `1 MB = 1,000,000 bytes`) does denormalizing this one column cost?

A. 20 MB
B. 50 MB
C. 100 MB
D. 200 MB

<details>
<summary>Answer</summary>

**C — ≈100 MB.** Denormalized storage: `5,000,000 × 20 bytes = 100,000,000 bytes = 100 MB`. The normalized version's `200,000 bytes ≈ 0.2 MB` is negligible by comparison, so the extra cost is essentially the full 100 MB — the classic denormalization trade-off: faster reads (no join needed), at the cost of repeated storage.

</details>

**18.** Data Vault row counts. A Data Vault model has: a **Hub** (1 row per unique business key — 8,000 customers), a **Link** (1 row per distinct customer-order relationship — 45,000 orders, each linked to exactly 1 customer), and a **Satellite** (1 row per historical attribute change — customers average 1.5 satellite rows each). How many total rows exist across Hub + Link + Satellite?

A. 53,000
B. 57,000
C. 65,000
D. 69,000

<details>
<summary>Answer</summary>

**C — 65,000.** Hub: `8,000`. Link: `45,000`. Satellite: `8,000 × 1.5 = 12,000`. Total: `8,000 + 45,000 + 12,000 = 65,000`.

</details>

**19.** Normalization vs. denormalized reporting — join reduction. A fully normalized (3NF) schema requires 5 joins to combine 6 related tables into a customer-order report. A denormalized reporting table pre-joins all 6 into one wide table, needing 0 joins at query time. How many fewer joins does the reporting table's query need?

A. 4
B. 5
C. 6
D. 1

<details>
<summary>Answer</summary>

**B — 5.** `5 (normalized) − 0 (denormalized) = 5` fewer joins.

</details>

**20.** SCD Type 2 — active duration calculation. A dimension row has `effective_start_date = 2023-03-01` and `effective_end_date = 2023-11-15` (half-open convention: start inclusive, end exclusive). For how many days was this version active?

A. 258
B. 259
C. 260
D. 261

<details>
<summary>Answer</summary>

**B — 259 days.** Day-of-year (non-leap year): March 1 = day 60; November 15 = day 319 (`31+28+31+30+31+30+31+31+30+31 = 304` through end of October, `+15 = 319`). Active days `= 319 − 60 = 259` (the version was active on days 60 through 318 inclusive, which is `318 − 60 + 1 = 259` days).

</details>

---

## Module 4: Data Ingestion and Integration

**21.** CDC lag vs. freshness SLA. A CDC pipeline replicates database changes to a warehouse with a typical lag of 90 seconds. A row updates at `10:00:00`. If the freshness SLA requires changes visible within 2 minutes, by what time is the change reflected, and does it meet the SLA?

A. 10:01:30 — within SLA
B. 10:01:30 — violates SLA
C. 10:02:00 — within SLA
D. 10:01:00 — violates SLA

<details>
<summary>Answer</summary>

**A.** Visible at `10:00:00 + 90s = 10:01:30`. SLA allows up to `10:02:00` (2 minutes), and `10:01:30` is before that — within SLA, with 30 seconds to spare.

</details>

**22.** Kafka partition throughput. A topic has 6 partitions, each sustaining 5 MB/s write throughput. What is the topic's total maximum write throughput?

A. 5 MB/s
B. 6 MB/s
C. 30 MB/s
D. 36 MB/s

<details>
<summary>Answer</summary>

**C — 30 MB/s.** `6 × 5 = 30` MB/s — partitions are the unit of parallelism in Kafka, so throughput scales roughly linearly with partition count (up to broker/network limits).

</details>

**23.** Kafka consumer-group partition assignment. A topic has 12 partitions; a consumer group has 5 instances. Partitions are assigned as evenly as possible (each partition to exactly one consumer). What are the maximum and minimum number of partitions any single consumer gets?

A. Max 3, min 2
B. Max 2, min 2
C. Max 3, min 3
D. Max 4, min 2

<details>
<summary>Answer</summary>

**A.** `12 = 5 × 2 + 2`, so 2 consumers get 3 partitions each and 3 consumers get 2 partitions each. Max = 3, min = 2.

</details>

**24.** Over-provisioned consumer group. The same 12-partition topic now has a consumer group of 15 instances. How many consumer instances sit completely idle?

A. 0
B. 2
C. 3
D. 5

<details>
<summary>Answer</summary>

**C — 3.** A partition can be read by only one consumer in the group at a time, so at most 12 of the 15 instances can be doing any work: `15 − 12 = 3` idle.

</details>

**25.** Batch vs. streaming worst-case latency. A batch job runs every 15 minutes, taking 3 minutes to complete. A streaming pipeline processes each event with ~2 seconds end-to-end latency. For an event arriving right after a batch cycle just started (so it must wait for the *next* cycle), what is the worst-case data-availability latency under batch, versus streaming?

A. 18 min (batch) vs. 2 sec (streaming)
B. 15 min (batch) vs. 2 sec (streaming)
C. 3 min (batch) vs. 2 sec (streaming)
D. 18 min (batch) vs. 15 sec (streaming)

<details>
<summary>Answer</summary>

**A.** Worst case: the event must wait the full `15 min` until the next cycle starts, plus `3 min` for that cycle to finish processing it: `15 + 3 = 18` min. Streaming stays at its fixed ~2 sec latency regardless of arrival timing.

</details>

**26.** Paginated API ingestion delay. A connector pulls records in pages of 500, with a required 200 ms delay between consecutive page requests (rate limiting). To ingest 125,000 records, how many page requests are needed, and what is the minimum total time spent on inter-page delays (ignoring request/processing time)?

A. 250 pages; 49.8 s
B. 250 pages; 50.0 s
C. 249 pages; 49.8 s
D. 251 pages; 50.2 s

<details>
<summary>Answer</summary>

**A.** Pages: `125,000 / 500 = 250`. Delays occur *between* consecutive requests, so there are `250 − 1 = 249` delays: `249 × 0.2 s = 49.8 s`.

</details>

**27.** Incremental connector sync cost. A managed connector charges $1 per 100,000 "monthly active rows" (MAR) synced. A table has 3,000,000 rows total, but only 80,000 change or are added in a given month (incremental sync). What is that table's monthly cost?

A. $0.80
B. $3.00
C. $8.00
D. $30.00

<details>
<summary>Answer</summary>

**A — $0.80.** `(80,000 / 100,000) × $1 = 0.8 × $1 = $0.80`. With incremental/CDC-style sync, cost tracks the **changed** rows, not the table's total size — the 3,000,000 figure is a distractor.

</details>

**28.** Webhook retry timing. A webhook retries failed deliveries up to 5 times at a fixed 30-second interval (attempts at `t = 0, 30, 60, 90, 120` seconds). The receiving endpoint is down for exactly the first 120 seconds (down interval `[0, 120)`, recovering exactly at `t = 120`). How many attempts fail before the endpoint recovers?

A. 3
B. 4
C. 5
D. 2

<details>
<summary>Answer</summary>

**B — 4.** Attempts at `t = 0, 30, 60, 90` all occur while the endpoint is still down (`< 120`) and fail. The attempt at `t = 120` occurs exactly when the endpoint recovers, so it succeeds.

</details>

---

## Module 5: Data Transformation and Distributed Processing

**29.** Spark task "waves." A Spark job has 200 partitions. The cluster has 4 executors × 5 cores each (20 total cores, 1 partition/task per core at a time). How many sequential "waves" of parallel execution are needed to process all 200 partitions?

A. 4
B. 5
C. 10
D. 20

<details>
<summary>Answer</summary>

**C — 10.** `200 partitions / 20 cores = 10` waves.

</details>

**30.** Spark partition sizing. A 160 GB dataset (using `1 GB = 1,000 MB` for this calculation) is read with a target partition size of 128 MB. Approximately how many partitions will Spark create?

A. 1,000
B. 1,250
C. 1,280
D. 2,000

<details>
<summary>Answer</summary>

**B — 1,250.** `160 GB = 160,000 MB`. `160,000 / 128 = 1,250` partitions.

</details>

**31.** MapReduce shuffle volume. 100 mappers each emit 50 MB of intermediate (shuffle) data, transferred across the network to 20 reducers. What is the total shuffle data volume (using `1 GB = 1,000 MB`)?

A. 2 GB
B. 5 GB
C. 10 GB
D. 20 GB

<details>
<summary>Answer</summary>

**B — 5 GB.** `100 × 50 MB = 5,000 MB = 5 GB`. (The reducer count, 20, doesn't change the *total* volume shuffled — it only affects how that volume is partitioned across the network.)

</details>

**32.** dbt DAG critical path. Model C depends on both model A (4 min) and model B (6 min), which run in parallel; C itself takes 3 min and starts only once both finish. With unlimited parallel execution slots, what is the minimum total time to build C?

A. 7 min
B. 9 min
C. 10 min
D. 13 min

<details>
<summary>Answer</summary>

**B — 9 min.** `max(4, 6) + 3 = 6 + 3 = 9` min. (Summing `4 + 6 + 3 = 13`, option D, would be the *sequential* time — wrong here since A and B run in parallel.)

</details>

**33.** Deduplication rate. A raw dataset has 2,000,000 rows, of which 85,000 are exact duplicates. What percentage are duplicates, and how many rows remain after deduplication?

A. 4.25%; 1,915,000 remaining
B. 4.25%; 1,920,000 remaining
C. 8.5%; 1,915,000 remaining
D. 4.25%; 1,850,000 remaining

<details>
<summary>Answer</summary>

**A.** Percentage: `85,000 / 2,000,000 = 4.25%`. Remaining: `2,000,000 − 85,000 = 1,915,000`.

</details>

**34.** Trailing moving average (window function). Daily sales for days 1–5: `[100, 150, 200, 250, 300]`. What is the 3-day trailing moving average ending on day 5 (average of days 3, 4, 5)?

A. 200
B. 225
C. 250
D. 275

<details>
<summary>Answer</summary>

**C — 250.** `(200 + 250 + 300) / 3 = 750 / 3 = 250`.

</details>

**35.** `RANK()` vs. `DENSE_RANK()` with ties. Scores in descending order: `[95, 95, 90, 85]`. What do `DENSE_RANK()` and `RANK()` respectively assign to the score of 90?

A. DENSE_RANK = 2; RANK = 3
B. DENSE_RANK = 2; RANK = 2
C. DENSE_RANK = 3; RANK = 3
D. DENSE_RANK = 1; RANK = 2

<details>
<summary>Answer</summary>

**A.** `DENSE_RANK()` never leaves gaps: `95→1, 95→1, 90→2, 85→3`. `RANK()` leaves a gap equal to the number of tied rows above: `95→1, 95→1, 90→3 (skips rank 2), 85→4`. So 90 gets `DENSE_RANK = 2` but `RANK = 3` — this gap is exactly the distinguishing behavior tested between the two functions.

</details>

**36.** Spark executor sizing per node. A cluster has 10 nodes, each with 64 GB RAM and 16 cores. Each executor is configured for 4 cores and 16 GB RAM. How many executors fit per node, and how many total across the cluster?

A. 4 per node; 40 total
B. 4 per node; 30 total
C. 2 per node; 20 total
D. 5 per node; 50 total

<details>
<summary>Answer</summary>

**A.** Core-limited: `16 cores / 4 cores per executor = 4`. Memory-limited: `64 GB / 16 GB per executor = 4`. Both limits agree at 4 executors/node. Total: `10 × 4 = 40`.

</details>

**37.** Shuffle partition tuning. Spark SQL's default shuffle-partition count is 200, but a particular job's post-shuffle (e.g., post-`groupBy`) dataset is only 4 GB (using `1 GB = 1,000 MB`). With a 128 MB target partition size, what would be a better-tuned shuffle partition count instead of the 200 default?

A. 4
B. 32
C. 128
D. 200

<details>
<summary>Answer</summary>

**B — ≈32.** `4,000 MB / 128 MB ≈ 31.25`, rounded up to `32`. Leaving the default 200 here would create far too many small partitions for a 4 GB shuffle, hurting performance through task-scheduling overhead — a classic Spark performance-tuning fix.

</details>

---

## Module 6: Workflow Orchestration

**38.** DAG critical path. Tasks: A (5 min) and B (3 min) run in parallel, both feeding into C (8 min), which feeds into D (4 min). With unlimited parallel workers, what is the minimum total pipeline duration?

A. 12 min
B. 15 min
C. 17 min
D. 20 min

<details>
<summary>Answer</summary>

**C — 17 min.** `max(5, 3) + 8 + 4 = 5 + 8 + 4 = 17` min.

</details>

**39.** Backfill duration. A pipeline was broken for 12 days, needing 1 backfill run per missing day. The scheduler runs 4 backfill jobs in parallel at a time, each taking 20 minutes, immediately reusing a slot once it frees up. How long does the full backfill take?

A. 20 min
B. 40 min
C. 60 min
D. 80 min

<details>
<summary>Answer</summary>

**C — 60 min.** `12 runs / 4 parallel slots = 3` sequential batches. `3 × 20 min = 60 min`.

</details>

**40.** Retry wall-clock time. A task retries with a fixed 2-minute delay between attempts, up to 4 attempts, each attempt itself taking 1 minute to run (success or fail). The first 3 attempts fail; the 4th succeeds. What is the total wall-clock time from the first attempt starting to the 4th finishing?

A. 8 min
B. 10 min
C. 12 min
D. 14 min

<details>
<summary>Answer</summary>

**B — 10 min.** `4 attempts × 1 min run time = 4 min`, plus `3 delays × 2 min (between the 4 attempts) = 6 min`. Total: `4 + 6 = 10` min.

</details>

**41.** SLA hit rate. A daily DAG has an SLA to finish by 6:00 AM. Over the last 30 days, it missed the SLA on 4 days. What percentage of days did it meet the SLA?

A. 80%
B. 83.3%
C. 86.7%
D. 90%

<details>
<summary>Answer</summary>

**C — 86.7%.** Met: `30 − 4 = 26` days. `26 / 30 ≈ 86.7%`.

</details>

**42.** Fan-out scheduling with limited parallelism. An upstream task (5 min) fans out to trigger 10 independent downstream tasks (3 min each), but the scheduler allows only 5 to run in parallel at once. What is the total pipeline time from start to when all downstream tasks finish?

A. 8 min
B. 11 min
C. 14 min
D. 20 min

<details>
<summary>Answer</summary>

**B — 11 min.** Downstream: `10 tasks / 5 parallel slots = 2` batches `× 3 min = 6 min`. Total: `5 (upstream) + 6 (downstream) = 11` min.

</details>

**43.** DAG falling behind schedule. A DAG is scheduled every 30 minutes, but each run takes 45 minutes (longer than the schedule interval) and runs cannot overlap (`max_active_runs=1`), so each run starts immediately after the previous finishes. Over a 6-hour (360-minute) window, how many runs actually execute, and how does that compare to the nominal 12 runs (every 30 min over 6 hours)?

A. 8 runs; 4 fewer than nominal
B. 12 runs; 0 fewer
C. 6 runs; 6 fewer
D. 8 runs; 8 fewer

<details>
<summary>Answer</summary>

**A.** Since runs can't overlap and each takes 45 min, actual runs happen back-to-back at 45-minute spacing: `360 / 45 = 8` runs — 4 fewer than the 12 nominally scheduled. This is the classic symptom of a DAG whose run time exceeds its schedule interval: it permanently falls behind.

</details>

---

## Module 7: Streaming and Real-Time Data Engineering

**44.** Tumbling window count. A stream uses 5-minute tumbling windows. Over a 2-hour period, how many complete windows occur?

A. 12
B. 20
C. 24
D. 30

<details>
<summary>Answer</summary>

**C — 24.** `120 min / 5 min = 24`.

</details>

**45.** Sliding window count. A 10-minute sliding window advances (slides) every 2 minutes. Over a 30-minute period starting at `t=0`, counting every window whose start falls in `[0, 30)` (including the one starting at `t=0`), how many window evaluations occur?

A. 10
B. 15
C. 20
D. 30

<details>
<summary>Answer</summary>

**B — 15.** Window starts occur at `t = 0, 2, 4, ..., 28`: `(28 − 0)/2 + 1 = 15` windows.

</details>

**46.** Watermark — event within lateness allowance. A watermark is defined as `event_time − 3 minutes` (events arriving later than that are considered late). An event with `event_time = 10:00:00` arrives (processing time) at `10:02:30`. Is it late, and what margin remains within the 3-minute allowance?

A. Not late; 30 s margin remaining
B. Late; 30 s over
C. Not late; 90 s margin remaining
D. Late; 0 margin

<details>
<summary>Answer</summary>

**A.** Actual delay: `10:02:30 − 10:00:00 = 2 min 30 s = 150 s`. Allowed: `3 min = 180 s`. Since `150 < 180`, it's not late, with `180 − 150 = 30 s` of margin remaining.

</details>

**47.** Watermark — event dropped as late. Using the same 3-minute watermark rule, another event with `event_time = 10:00:00` arrives at processing time `10:04:00`. Is it late, and by how much does it exceed the allowance?

A. Not late
B. Late by 1 minute
C. Late by 3 minutes
D. Late by 4 minutes

<details>
<summary>Answer</summary>

**B — late by 1 minute.** Delay: `10:04:00 − 10:00:00 = 4` min. Allowed: `3` min. Excess: `4 − 3 = 1` min — this event would be dropped from on-time window computation.

</details>

**48.** At-least-once duplicate delivery. An at-least-once pipeline reprocesses messages after a consumer crash. In a batch of 10,000 messages, a crash causes 300 to be delivered twice. Downstream deduplication removes exact duplicates perfectly. What is the final unique message count, and the total message deliveries the system actually made (including duplicates)?

A. 10,000 unique; 10,300 deliveries
B. 9,700 unique; 10,300 deliveries
C. 10,000 unique; 10,000 deliveries
D. 10,300 unique; 10,300 deliveries

<details>
<summary>Answer</summary>

**A.** No message is lost — 300 are just delivered an extra time. Unique (post-dedup): `10,000`. Total deliveries made: `10,000 + 300 = 10,300`. This is exactly the "at-least-once + idempotent downstream processing = effectively exactly-once" pattern.

</details>

**49.** Kafka consumer lag drain time. A partition's latest offset is `1,500,000`; the consumer group's committed offset is `1,487,500`. The consumer processes at 2,500 messages/second. Assuming no new messages arrive, how long to fully catch up (zero lag)?

A. 3 s
B. 5 s
C. 8 s
D. 12.5 s

<details>
<summary>Answer</summary>

**B — 5 s.** Lag: `1,500,000 − 1,487,500 = 12,500` messages. Time: `12,500 / 2,500 = 5` s.

</details>

**50.** Partition count for target throughput. An application needs to sustain 150,000 events/second. Each partition/task handles up to 12,500 events/second. What is the minimum number of partitions needed?

A. 10
B. 12
C. 15
D. 18

<details>
<summary>Answer</summary>

**B — 12.** `150,000 / 12,500 = 12`.

</details>

**51.** Processing-time skew. A burst of delayed events, with `event_time` spanning `10:00:00`–`10:05:00`, all arrive together at processing time `10:12:00`. What is the processing-time skew (delay) for the earliest event in the burst, in minutes?

A. 5
B. 7
C. 10
D. 12

<details>
<summary>Answer</summary>

**D — 12 minutes.** `10:12:00 − 10:00:00 = 12` min — this is the delay a watermark-based system would need to tolerate to still include this event in its correct window.

</details>

**52.** Watermark-triggered window close. A 5-minute tumbling window covers `event_time [10:00, 10:05)`. The watermark is defined as `(max event_time seen so far) − 2 minutes`, and the window closes once the watermark reaches or passes `10:05`. What is the minimum `event_time` of an incoming event that would cause the watermark to just reach `10:05` (triggering the window to close)?

A. 10:03:00
B. 10:05:00
C. 10:07:00
D. 10:09:00

<details>
<summary>Answer</summary>

**C — 10:07:00.** Need `max_event_time − 2 min ≥ 10:05` → `max_event_time ≥ 10:07`. So the first event with `event_time = 10:07:00` is what pushes the watermark exactly to `10:05`, closing the window.

</details>

---

## Module 8: Data Quality, Governance, and Observability

**53.** Column completeness. A dataset has 500,000 rows; the `email` column is null in 12,500 of them. What is the completeness percentage for `email`?

A. 95%
B. 96%
C. 97.5%
D. 98.5%

<details>
<summary>Answer</summary>

**C — 97.5%.** `(500,000 − 12,500) / 500,000 = 487,500 / 500,000 = 97.5%`.

</details>

**54.** dbt test pass rate. A CI pipeline runs 240 dbt tests; 228 pass. What is the pass rate, and how many tests failed?

A. 95% pass; 12 failed
B. 95% pass; 10 failed
C. 90% pass; 24 failed
D. 97% pass; 12 failed

<details>
<summary>Answer</summary>

**A.** Pass rate: `228 / 240 = 95%`. Failed: `240 − 228 = 12`.

</details>

**55.** Data freshness SLA breach. A table's freshness SLA requires data no more than 2 hours old. The last successful load finished at `08:00`. A dashboard query runs at `10:45`. Is the data within SLA, and by how much margin or violation?

A. Violates SLA, 45 min over
B. Within SLA, 15 min margin
C. Violates SLA, 15 min over
D. Within SLA, 45 min margin

<details>
<summary>Answer</summary>

**A.** Data age at query time: `10:45 − 08:00 = 2h 45m = 165` min. SLA allows `120` min. Violation: `165 − 120 = 45` min over.

</details>

**56.** GDPR deletion deadline. A privacy policy requires deleting user data 90 days after a deletion request. A request arrives on day 15 of a non-leap year (Jan 15). By what calendar date must the data be deleted (day `15 + 90 = 105`)?

A. April 10
B. April 15
C. April 20
D. May 1

<details>
<summary>Answer</summary>

**B — April 15.** Day-of-year 105 in a non-leap year: `Jan(31) + Feb(28) + Mar(31) = 90` days through end of March, `+ 15 = 105` → **April 15**.

</details>

**57.** Lineage impact fan-out. A source table feeds 3 downstream tables directly; each of those 3 feeds 2 further downstream tables. If the source has a data quality issue, how many total downstream tables (at any depth) are potentially impacted?

A. 5
B. 6
C. 9
D. 12

<details>
<summary>Answer</summary>

**C — 9.** Direct: `3`. Second-level: `3 × 2 = 6`. Total: `3 + 6 = 9`.

</details>

**58.** Data-quality alert false-positive rate. A monitoring system flags 50 anomalies in a month; 38 are confirmed real issues, 12 are false alarms. What is the false-positive rate?

A. 12%
B. 24%
C. 38%
D. 76%

<details>
<summary>Answer</summary>

**B — 24%.** `12 / 50 = 24%`.

</details>

---

## Module 9: Cloud Data Platforms

**59.** BigQuery on-demand cost. Pricing is $6.25 per TB scanned (`1 TB = 1,024 GB`). A query scans 850 GB. What is the cost?

A. $4.15
B. $5.19
C. $5.31
D. $6.25

<details>
<summary>Answer</summary>

**B — $5.19.** `850 / 1,024 ≈ 0.830 TB`. `0.830 × $6.25 ≈ $5.19`.

</details>

**60.** Partition pruning cost savings. A date-partitioned table has 2 TB spread evenly across 365 daily partitions (`≈ 5.48 GB/day`). A query filters to a single day. At $6.25/TB, compare the pruned (single-day) query's cost to a full-table scan's cost.

A. ~$0.034 (pruned) vs. $12.50 (full scan)
B. ~$0.34 (pruned) vs. $12.50 (full scan)
C. ~$0.034 (pruned) vs. $6.25 (full scan)
D. ~$3.42 (pruned) vs. $12.50 (full scan)

<details>
<summary>Answer</summary>

**A.** Per-day data: `2 TB / 365 ≈ 0.00548 TB`. Pruned cost: `0.00548 × $6.25 ≈ $0.034`. Full-table cost: `2 × $6.25 = $12.50`. Partition pruning here cuts cost by roughly **365×** — exactly the point of partitioning a table by the column you filter on most.

</details>

**61.** Snowflake warehouse credit cost. A Medium warehouse (4 credits/hour) runs for 45 minutes at $2.00/credit. What does this run cost?

A. $4.50
B. $6.00
C. $8.00
D. $9.00

<details>
<summary>Answer</summary>

**B — $6.00.** `45 min = 0.75 hr`. Credits used: `4 × 0.75 = 3`. Cost: `3 × $2.00 = $6.00`.

</details>

**62.** Redshift node-hours cost. A 3-node cluster costs $0.85/hour per node, running 16 hours for a batch window (then paused). What is the total compute cost?

A. $30.60
B. $40.80
C. $45.90
D. $48.00

<details>
<summary>Answer</summary>

**B — $40.80.** `3 × $0.85 × 16 = $40.80`.

</details>

**63.** Auto-suspend savings. A warehouse costs `4 credits/hour × $2/credit = $8/hour` while running. With auto-suspend (5-minute idle timeout), monthly billed time is 42 hours. Without auto-suspend, idle gaps push billed time to 160 hours. What is the monthly savings from auto-suspend?

A. $640
B. $944
C. $1,120
D. $1,280

<details>
<summary>Answer</summary>

**B — $944.** With auto-suspend: `42 × $8 = $336`. Without: `160 × $8 = $1,280`. Savings: `$1,280 − $336 = $944`.

</details>

**64.** Storage-format query cost comparison. A query engine charges $5/TB scanned. The same dataset is 3 TB as uncompressed CSV, or 0.6 TB as compressed Parquet (5× smaller). What is the cost difference for a full-scan query, CSV vs. Parquet?

A. $3
B. $9
C. $12
D. $15

<details>
<summary>Answer</summary>

**C — $12.** CSV: `3 × $5 = $15`. Parquet: `0.6 × $5 = $3`. Difference: `$15 − $3 = $12`.

</details>

**65.** Storage-tier migration savings. 10 TB (10,240 GB) of cold data costs $0.023/GB/month in standard storage, or $0.004/GB/month in an archive tier. What are the monthly costs in each tier, and the monthly savings from moving to archive?

A. $235.52 vs. $40.96; saves $194.56
B. $235.52 vs. $40.96; saves $204.56
C. $230 vs. $41; saves $189
D. $235.52 vs. $46; saves $189.52

<details>
<summary>Answer</summary>

**A.** Standard: `10,240 × $0.023 = $235.52`. Archive: `10,240 × $0.004 = $40.96`. Savings: `$235.52 − $40.96 = $194.56`.

</details>

---

## Module 10: Data Engineering for Machine Learning and Analytics

**66.** Inference latency budget. A real-time inference pipeline has a 100 ms total latency budget. Feature retrieval takes 35 ms, model inference takes 40 ms. How much budget remains for everything else (serialization, networking, etc.)?

A. 15 ms
B. 20 ms
C. 25 ms
D. 30 ms

<details>
<summary>Answer</summary>

**C — 25 ms.** `100 − 35 − 40 = 25` ms.

</details>

**67.** Batch scoring duration. A batch scoring job must score 50,000,000 records at 20,000 records/second. How long does the job take, in minutes?

A. 25
B. 33.3
C. 41.7
D. 50

<details>
<summary>Answer</summary>

**C — 41.7 min.** `50,000,000 / 20,000 = 2,500` seconds `= 2,500 / 60 ≈ 41.7` min.

</details>

**68.** Training data read time. A 500 GB training dataset (using `1 GB = 1,000 MB`) is read at a sustained 250 MB/s. How long does one full read take, in minutes (ignoring processing time)?

A. 20
B. 25
C. 33.3
D. 40

<details>
<summary>Answer</summary>

**C — 33.3 min.** `500,000 MB / 250 MB/s = 2,000` s `= 2,000 / 60 ≈ 33.3` min.

</details>

**69.** Delta-based data versioning. Dataset v1 is 200 GB. Version v2 changes only 15 GB of it (the rest is stored as a reference, not duplicated). Compare the additional storage v2 consumes under delta/content-addressable storage versus full duplication.

A. +15 GB (delta) vs. +200 GB (full duplication)
B. +15 GB vs. +215 GB
C. +185 GB vs. +200 GB
D. +15 GB vs. +185 GB

<details>
<summary>Answer</summary>

**A.** Delta storage (DVC/lakeFS-style) only needs to store what actually changed: `+15 GB`. A naive full copy would need a complete second copy of everything: `+200 GB`. This is the entire value proposition of content-addressable/delta data versioning.

</details>

**70.** Real-time vs. batch inference cost. Real-time inference costs $0.0004/prediction (always-on infra). Batch inference costs a flat $50/run for up to 5,000,000 records. For a workload needing exactly 5,000,000 predictions, which is cheaper, and by how much?

A. Batch cheaper by $1,950
B. Real-time cheaper by $1,950
C. Equal cost
D. Batch cheaper by $2,000

<details>
<summary>Answer</summary>

**A.** Real-time: `5,000,000 × $0.0004 = $2,000`. Batch: flat `$50`. Difference: `$2,000 − $50 = $1,950`, in batch's favor — real-time serving only makes sense when latency genuinely requires it, not for bulk/offline scoring like this.

</details>

---

## Module 11: Performance, Scalability, and Reliability

**71.** Hash partition sizing. A table is hash-partitioned into 16 partitions by `customer_id`, with 10,000,000 customers uniformly hashed. Approximately how many customers land in each partition?

A. 500,000
B. 625,000
C. 650,000
D. 1,000,000

<details>
<summary>Answer</summary>

**B — 625,000.** `10,000,000 / 16 = 625,000`.

</details>

**72.** Partition skew impact. In a hash-partitioned table, 9 partitions hold 1,000,000 rows each evenly, but 1 skewed partition holds 4,000,000 rows (a hot key). Each partition processes at 500,000 rows/minute. How long does the skewed job take overall (bounded by its slowest partition), versus a perfectly balanced 1,000,000-row partition?

A. 8 min (skewed) vs. 2 min (balanced)
B. 8 min vs. 8 min
C. 6 min vs. 2 min
D. 4 min vs. 1 min

<details>
<summary>Answer</summary>

**A.** The job finishes only when its *slowest* partition finishes. Skewed: `4,000,000 / 500,000 = 8` min. Balanced: `1,000,000 / 500,000 = 2` min. The skew alone adds `8 − 2 = 6` minutes to the job — a classic illustration of why hot keys dominate distributed job runtime regardless of how fast the other partitions finish.

</details>

**73.** Idempotent reprocessing. A job writes via an idempotent upsert (keyed by primary key), not a plain insert. It crashes after processing 30,000 of 50,000 rows and restarts from the beginning, reprocessing all 50,000. How many duplicate rows end up in the destination table?

A. 0
B. 20,000
C. 30,000
D. 50,000

<details>
<summary>Answer</summary>

**A — 0.** A true idempotent upsert overwrites by key regardless of how many times a row is (re)processed — reprocessing produces no duplicates, which is exactly why idempotency is the standard fix for "at-least-once" retry semantics (see MCQ 48).

</details>

**74.** Backpressure queue buildup. A consumer processes 8,000 messages/second, but messages arrive at 11,000/second for a sustained 10-minute burst. How many messages accumulate in the backpressure queue by the end of the burst?

A. 600,000
B. 1,200,000
C. 1,800,000
D. 3,000,000

<details>
<summary>Answer</summary>

**C — 1,800,000.** Excess rate: `11,000 − 8,000 = 3,000`/s. Over `10 min = 600 s`: `3,000 × 600 = 1,800,000`.

</details>

**75.** Backpressure drain time. After the burst ends, the arrival rate drops to a sustainable 5,000 msg/s (below the consumer's 8,000 msg/s capacity), leaving `8,000 − 5,000 = 3,000` msg/s of spare capacity to drain the backlog. How long to drain the 1,800,000-message backlog from MCQ 74?

A. 5 min
B. 10 min
C. 15 min
D. 20 min

<details>
<summary>Answer</summary>

**B — 10 min.** `1,800,000 / 3,000 = 600` s `= 10` min.

</details>

**76.** Replication storage cost. A distributed file system replicates data 3× for fault tolerance. Storing 40 TB of logical (unique) data, how much total physical storage is consumed?

A. 40 TB
B. 80 TB
C. 120 TB
D. 160 TB

<details>
<summary>Answer</summary>

**C — 120 TB.** `40 × 3 = 120` TB.

</details>

**77.** Provisioned vs. on-demand throughput pricing. A system needs 20,000 writes/second capacity. **Provisioned**: $0.05 per 1,000 writes/s, per hour, billed for all 24 hours regardless of actual usage. **On-demand**: $0.0000008 per individual write, charged only for writes actually made. The system actually writes at 20,000 writes/s for only 4 hours/day (idle the rest). Compare the daily cost of each option.

A. Provisioned cheaper, saving ≈$206.40/day
B. On-demand cheaper, saving ≈$206.40/day
C. Equal cost
D. Provisioned cheaper, saving ≈$24/day

<details>
<summary>Answer</summary>

**A.** Provisioned (24h, regardless of use): `20 × $0.05 × 24 = $24.00`. On-demand (only the 4 actual hours): `20,000 writes/s × 3,600 s × 4 hr = 288,000,000` writes `× $0.0000008 = $230.40`. Provisioned is cheaper here by `$230.40 − $24.00 = $206.40`/day. This is the opposite of the "on-demand always wins for bursty workloads" intuition from the serverless-vs-VM comparison elsewhere — the actual answer always depends on the specific per-unit prices a provider sets for each billing mode, which is exactly why this comparison has to be computed, not assumed.

</details>

---

## Module 12: Tools, Programming, and DevOps for Data Engineering

**78.** Window-function top-N filter. A CTE ranks each salesperson's deals with `ROW_NUMBER() OVER (PARTITION BY salesperson ORDER BY deal_value DESC)`, then filters to `rn = 1` (each salesperson's top deal). With 45 distinct salespeople (each having at least 1 deal), how many rows does the final result contain?

A. 1
B. 45
C. 90
D. Depends on the total number of deals

<details>
<summary>Answer</summary>

**B — 45.** `ROW_NUMBER() = 1` selects exactly one row per partition (per salesperson), regardless of how many total deals exist: `45` rows.

</details>

**79.** Index scan vs. full scan cost model. A table has 10,000,000 rows. A query filters on an indexed column matching 0.01% of rows. Index scan cost `≈ matching_rows × 1 I/O`; full scan cost `≈ total_rows / 1,000 rows-per-I/O`. Compare the two estimated costs.

A. 1,000 (index) vs. 10,000 (full scan); index ~10× cheaper
B. 1,000 vs. 10,000; index ~100× cheaper
C. 10,000 vs. 1,000; full scan cheaper
D. 1,000 vs. 1,000; equal

<details>
<summary>Answer</summary>

**A.** Matching rows: `0.01% × 10,000,000 = 1,000`. Index scan: `1,000` I/Os. Full scan: `10,000,000 / 1,000 = 10,000` I/Os. Index scan wins here by `10,000 / 1,000 = 10×`.

</details>

**80.** Selectivity break-even point. Using the same cost model (index scan = `matching_rows`; full scan = `total_rows / 1,000`, a constant `10,000` I/Os here), at what selectivity percentage does a full table scan become *cheaper* than an index scan?

A. 0.01%
B. 0.1%
C. 1%
D. 10%

<details>
<summary>Answer</summary>

**B — 0.1%.** Full scan cost is fixed at `10,000,000 / 1,000 = 10,000` I/Os regardless of selectivity. Index scan cost equals `matching_rows`, which exceeds `10,000` once selectivity exceeds `10,000 / 10,000,000 = 0.1%`. Past that threshold, scanning the whole table beats probing the index row-by-row — a simplified version of the real logic a query optimizer uses to choose between an index scan and a sequential scan.

</details>

**81.** CTE enrichment join row count. A CTE filters a 2,000,000-row table down to 50,000 matching rows, then joins against a 500-row lookup table where each of the 50,000 rows matches exactly 1 lookup row (a simple 1-to-1 enrichment join). How many rows does the final result contain?

A. 500
B. 50,000
C. 2,000,000
D. 2,050,000

<details>
<summary>Answer</summary>

**B — 50,000.** A 1-to-1 enrichment join (each row matches exactly one lookup row) doesn't change the row count — it just adds columns.

</details>

**82.** GROUP BY output cardinality. A raw events table has 10,000,000 rows. Grouping by `user_id` (3,200,000 distinct users) and counting events per user — how many output rows does this produce?

A. 10,000,000
B. 3,200,000
C. 6,800,000
D. 1

<details>
<summary>Answer</summary>

**B — 3,200,000.** `GROUP BY` always produces exactly one output row per distinct group value, regardless of how many input rows fed into each group.

</details>

**83.** Terraform resource count. A module provisions 1 VPC, 3 subnets, and 2 EC2 instances per subnet. How many total resources (VPC + subnets + instances) does a single `terraform apply` of this module create?

A. 6
B. 8
C. 10
D. 12

<details>
<summary>Answer</summary>

**C — 10.** `1 (VPC) + 3 (subnets) + (3 × 2) (instances) = 1 + 3 + 6 = 10`.

</details>

**84.** CI test coverage for a PySpark repo. A pipeline repo has 60 transformation functions; a CI test suite covers 42 of them with unit tests. What is the test coverage percentage, and how many functions remain untested?

A. 70% coverage; 18 untested
B. 70% coverage; 20 untested
C. 65% coverage; 21 untested
D. 75% coverage; 15 untested

<details>
<summary>Answer</summary>

**A.** Coverage: `42 / 60 = 70%`. Untested: `60 − 42 = 18`.

</details>
