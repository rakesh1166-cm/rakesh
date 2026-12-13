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

**B — 166.67 rows/s.** Throughput for a batch window is simply total volume divided by elapsed time — the same idea behind any ingestion-rate SLA.

Formula: `rate = total_rows / window_seconds`

Step 1: Convert window → `4 h × 3600 s/h = 14,400 s`
Step 2: Divide → `2,400,000 / 14,400 ≈ 166.67 rows/s`

**Final answer: 166.67 rows/s.**

</details>

**2.** OLTP vs. OLAP throughput comparison. An OLTP system processes 500 transactions/second, each touching 3 rows on average (a total "row-touch rate" of `500 × 3 = 1,500` rows/s). A single OLAP query scans 50,000,000 rows in 8 seconds. What is the OLAP query's scan throughput, and roughly how many times higher is it than the OLTP system's row-touch rate?

A. 6,250,000 rows/s; ~4,167×
B. 6,250,000 rows/s; ~833×
C. 625,000 rows/s; ~417×
D. 50,000,000 rows/s; ~33,333×

<details>
<summary>Answer</summary>

**A.** OLAP engines scan huge row volumes for analytical queries, while OLTP systems touch only a handful of rows per transaction; comparing the two throughputs shows why their storage/engine designs diverge so sharply (columnar + parallel scan vs. row-oriented + indexed point access).

Formula: `OLAP throughput = rows_scanned / seconds`; `ratio = OLAP throughput / OLTP row-touch rate`

| Step | Calculation | Result |
|---|---|---|
| OLTP row-touch rate | 500 tx/s × 3 rows/tx | 1,500 rows/s |
| OLAP scan throughput | 50,000,000 / 8 | 6,250,000 rows/s |
| Ratio | 6,250,000 / 1,500 | ≈4,167× |

**Final answer: 6,250,000 rows/s; ~4,167× higher than OLTP.**

</details>

**3.** ETL vs. ELT — time to first queryable data. An ETL pipeline transforms data before loading it (45 min transform + 15 min load = 60 min before any data is queryable). An ELT pipeline loads raw data first (15 min, after which raw data is immediately queryable for ad-hoc use) and transforms afterward inside the warehouse (30 more minutes for the transformed version). How much earlier is *raw* data available under ELT than *any* data is available under ETL?

A. 15 minutes
B. 30 minutes
C. 45 minutes
D. 60 minutes

<details>
<summary>Answer</summary>

**C — 45 minutes.** The ETL vs. ELT distinction is about *when* data becomes queryable: ETL blocks all access until the full transform-then-load sequence finishes, while ELT exposes raw data immediately and defers transformation into the warehouse.

Formula: `gap = ETL_time_to_any_data − ELT_time_to_raw_data`

Step 1: ETL time to any data = `45 + 15 = 60 min`
Step 2: ELT time to raw data = `15 min`
Step 3: Gap = `60 − 15 = 45 min`

**Final answer: 45 minutes earlier under ELT.**

</details>

**4.** Lifecycle latency budget. A pipeline's SLA requires end-to-end latency (generation → serving) under 30 minutes. Measured stage latencies: generation→ingestion 5 min, ingestion→transformation 8 min, transformation→serving 10 min. What is the total measured latency, and by what margin does it beat the SLA?

A. 23 min total; 7 min margin
B. 23 min total; 10 min margin
C. 30 min total; 0 min margin
D. 25 min total; 5 min margin

<details>
<summary>Answer</summary>

**A.** A pipeline's end-to-end latency is the sum of its stage latencies; comparing that sum to the SLA ceiling tells you the safety margin that's left.

Formula: `total = Σ stage_latencies`; `margin = SLA − total`

| Stage | Latency |
|---|---|
| Generation → Ingestion | 5 min |
| Ingestion → Transformation | 8 min |
| Transformation → Serving | 10 min |
| **Total** | **23 min** |

Margin: `30 − 23 = 7 min`.

**Final answer: 23 min total; 7 min margin.**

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

**A.** Compression ratio compares original size to compressed size, while percentage reduction expresses the same shrinkage as a fraction of the original — both are standard ways to quantify the storage savings columnar formats like Parquet give over row-oriented CSV.

Formula: `ratio = original / compressed`; `reduction % = (original − compressed) / original`

Step 1: Ratio = `100 / 18 ≈ 5.56 : 1`
Step 2: Reduction = `(100 − 18) / 100 = 0.82 = 82%`

**Final answer: 5.56:1 ratio; 82% reduction.**

</details>

**6.** Column pruning savings. A table has 50 columns of roughly equal size, stored in columnar (Parquet) format. A query selects only 4 of those columns. Roughly what percentage of the table's total on-disk data does the columnar engine need to scan (versus a row-oriented format, which would need 100% regardless)?

A. 4%
B. 8%
C. 12%
D. 20%

<details>
<summary>Answer</summary>

**B — 8%.** Columnar storage lets a query read only the columns it actually needs instead of every column in every row — this "read only what's selected" behavior is the single biggest reason analytical (OLAP) engines prefer columnar formats.

Formula: `scan % = columns_selected / total_columns`

Step 1 → Step 2: `4 / 50 = 0.08` → `8%`

**Final answer: 8% of the table's data scanned.**

</details>

**7.** Object storage GET request cost. Object storage charges $0.0004 per 1,000 GET requests. A data lake access pattern triggers 2,500,000 GETs in a month. What is the monthly GET cost?

A. $0.25
B. $1.00
C. $2.50
D. $4.00

<details>
<summary>Answer</summary>

**B — $1.00.** Object storage typically prices per-request operations (GET/PUT) separately from storage capacity, at a tiny per-unit rate — but at high request volumes this "request cost" still adds up for chatty access patterns.

Formula: `cost = (GETs / 1,000) × price_per_1,000`

| Step | Calculation | Result |
|---|---|---|
| GETs in thousands | 2,500,000 / 1,000 | 2,500 |
| Cost | 2,500 × $0.0004 | $1.00 |

**Final answer: $1.00/month.**

</details>

**8.** Row-oriented vs. columnar point lookup. A row-oriented store must read an entire row (2,000 bytes, across 50 columns) to answer a query needing just 1 column. A columnar store instead reads only that 1 column's 40-byte value for the row. How many times more data does the row-oriented store read for this lookup?

A. 12.5×
B. 25×
C. 50×
D. 100×

<details>
<summary>Answer</summary>

**C — 50×.** A row store must materialize an entire row to answer even a single-column query, whereas a columnar store reads only that column's bytes — the mechanical reason columnar formats win for narrow analytical reads.

Formula: `ratio = row_bytes_read / column_bytes_read`

Step 1 → Step 2: `2,000 / 40 = 50`

**Final answer: 50× more data read by the row store.**

</details>

**9.** Hash-based sharding distribution. A document database shards data across 8 shards using `hash(document_id) mod 8`. With 10,000,000 uniformly-distributed documents, approximately what percentage (and count) of documents does each shard hold?

A. 8%; 800,000 docs
B. 10%; 1,000,000 docs
C. 12.5%; 1,250,000 docs
D. 16.7%; 1,666,667 docs

<details>
<summary>Answer</summary>

**C — 12.5%; 1,250,000 docs.** Hash-based sharding spreads keys across shards using `hash(key) mod N`; with a uniform hash function and uniformly distributed keys, each shard ends up holding roughly an equal `1/N` share of the data.

Formula: `share = 1/N`; `docs_per_shard = total_docs / N`

| Step | Calculation | Result |
|---|---|---|
| Share per shard | 100% / 8 | 12.5% |
| Docs per shard | 10,000,000 / 8 | 1,250,000 |

**Final answer: 12.5%; 1,250,000 docs per shard.**

</details>

**10.** Blended lakehouse storage cost. A lakehouse stores 80% of its 10 TB (10,240 GB) in cheap object storage ($0.023/GB/month) and 20% in a faster cached tier ($0.10/GB/month). What is the total monthly storage cost?

A. $235.52
B. $393.22
C. $450.00
D. $1,024.00

<details>
<summary>Answer</summary>

**B — $393.22.** Lakehouse architectures commonly blend a cheap "cold" object-storage tier with a pricier cached/fast tier; total monthly cost is the weighted sum of each tier's data volume times its own price.

Formula: `cost = Σ (tier_fraction × total_GB × tier_price)`

| Tier | GB | Price/GB | Cost |
|---|---|---|---|
| Object storage (80%) | 8,192 | $0.023 | $188.42 |
| Cached tier (20%) | 2,048 | $0.10 | $204.80 |
| **Total** | 10,240 | — | **$393.22** |

**Final answer: ≈$393.22/month.**

</details>

**11.** Predicate pushdown on row groups. A Parquet file has 10 row groups of 1,000,000 rows each (10,000,000 rows total). A query's predicate pushdown filter uses min/max statistics to skip 7 row groups entirely, requiring a full scan of only the remaining 3. How many rows does the engine actually read?

A. 3,000,000
B. 7,000,000
C. 9,000,000
D. 10,000,000

<details>
<summary>Answer</summary>

**A — 3,000,000.** Predicate pushdown uses per-row-group min/max statistics to skip entire row groups that can't possibly match the filter, avoiding I/O on data that's provably irrelevant — a key Parquet performance optimization.

Formula: `rows_read = row_groups_read × rows_per_group`

Step 1 → Step 2: `10 − 7 = 3 groups read` → `3 × 1,000,000 = 3,000,000 rows`

**Final answer: 3,000,000 rows read (7,000,000 never touched).**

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

**A.** Fact tables in a star schema grain at the line-item level, so daily/annual row volume is driven by orders × average items per order — a key sizing input for capacity planning and storage forecasting.

Formula: `rows = orders × items_per_order`

| Period | Calculation | Rows |
|---|---|---|
| Per day | 50,000 × 3.5 | 175,000 |
| Per year | 175,000 × 365 | 63,875,000 |

**Final answer: 175,000/day; 63,875,000/year.**

</details>

**13.** Surrogate key exhaustion timeline. A dimension table uses a 4-byte **signed** integer surrogate key (max value `2³¹ − 1 ≈ 2.147` billion). The business adds 2,000 new rows per day and never deletes any. Roughly how many **years** until the key range would be exhausted?

A. 294 years
B. 2,942 years
C. 29,420 years
D. 2,147 years

<details>
<summary>Answer</summary>

**B — ≈2,942 years.** Surrogate keys are typically sequential integers; estimating when a key range exhausts means dividing the remaining key space by the daily insertion rate — relevant when choosing between a 4-byte and an 8-byte key type.

Formula: `years_to_exhaustion = (max_key / rows_per_day) / 365`

| Step | Calculation | Result |
|---|---|---|
| Days to exhaustion | 2,147,483,647 / 2,000 | ≈1,073,742 days |
| Years to exhaustion | 1,073,742 / 365 | ≈2,942 years |

**Final answer: ≈2,942 years** — illustrating why a 4-byte surrogate key is almost never a real practical constraint at normal business growth rates.

</details>

**14.** SCD Type 2 — row growth. A customer dimension (10,000 customers) is managed as SCD Type 2. Each customer's address changes twice, on average, over 5 years, each change inserting a new version row (old rows are expired, not deleted). How many total rows exist in the dimension after 5 years?

A. 10,000
B. 20,000
C. 30,000
D. 50,000

<details>
<summary>Answer</summary>

**C — 30,000.** Under SCD Type 2, every attribute change inserts a new version row rather than overwriting history, so total row count grows with both entity count and change frequency per entity.

Formula: `total_rows = entities × (1 + avg_changes)`

Step 1 → Step 2: `1 (original) + 2 (changes) = 3 rows per customer` → `10,000 × 3 = 30,000`

**Final answer: 30,000 rows.**

</details>

**15.** SCD Type 2 — identifying the current row. A customer's SCD Type 2 history has 3 rows with `effective_end_date` values `2022-01-01`, `2023-06-15`, and `NULL` (NULL meaning "still active"). How many of these 3 rows have `is_current = TRUE`?

A. 0
B. 1
C. 2
D. 3

<details>
<summary>Answer</summary>

**B — 1.** SCD Type 2 marks exactly one row per entity as current, typically via `is_current = TRUE` or an open-ended `effective_end_date = NULL`; every other row represents an expired historical version.

Formula: `is_current = TRUE ⟺ effective_end_date IS NULL`

Step 1 → Step 2: 3 candidate rows checked → only the row with `NULL` end date qualifies

**Final answer: 1 row is current.**

</details>

**16.** Snowflake schema join overhead. A star schema needs 4 joins (fact → each of 4 dimensions) for a typical report. The equivalent snowflake schema normalizes 2 of those 4 dimensions further, each requiring 1 extra join to reach its sub-dimension. How many total joins does the snowflake-schema query need?

A. 4
B. 5
C. 6
D. 8

<details>
<summary>Answer</summary>

**C — 6.** A snowflake schema further normalizes dimension tables into sub-dimensions, trading some storage savings for extra joins at query time versus a star schema's flatter, single-hop dimensions.

Formula: `total_joins = base_joins + extra_joins_from_normalized_dims`

Step 1 → Step 2: `4 base joins` → `+ 2 (one per further-normalized dimension) = 6`

**Final answer: 6 total joins.**

</details>

**17.** Denormalization storage cost. A normalized schema stores `customer_name` once per customer (10,000 customers × 20 bytes = 200,000 bytes total). A denormalized fact table instead repeats `customer_name` on every one of its 5,000,000 fact rows. Roughly how much *additional* storage (in MB, using `1 MB = 1,000,000 bytes`) does denormalizing this one column cost?

A. 20 MB
B. 50 MB
C. 100 MB
D. 200 MB

<details>
<summary>Answer</summary>

**C — ≈100 MB.** Denormalization repeats a column's value on every fact row to avoid a join at query time, trading storage for read speed; the storage cost scales with the *fact* table's row count, not the dimension's much smaller row count.

Formula: `extra_storage ≈ fact_rows × column_bytes`

Step 1 → Step 2: `5,000,000 × 20 bytes = 100,000,000 bytes` → `= 100 MB`

**Final answer: ≈100 MB additional storage** (the normalized version's 0.2 MB is negligible by comparison) — the classic denormalization trade-off of faster reads for repeated storage.

</details>

**18.** Data Vault row counts. A Data Vault model has: a **Hub** (1 row per unique business key — 8,000 customers), a **Link** (1 row per distinct customer-order relationship — 45,000 orders, each linked to exactly 1 customer), and a **Satellite** (1 row per historical attribute change — customers average 1.5 satellite rows each). How many total rows exist across Hub + Link + Satellite?

A. 53,000
B. 57,000
C. 65,000
D. 69,000

<details>
<summary>Answer</summary>

**C — 65,000.** Data Vault separates business keys (Hubs), relationships (Links), and historized attributes (Satellites) into distinct tables, each with its own independent row-count driver.

Formula: `total = hub_rows + link_rows + satellite_rows`

| Component | Driver | Rows |
|---|---|---|
| Hub | 1 per customer | 8,000 |
| Link | 1 per order | 45,000 |
| Satellite | 1.5 per customer | 12,000 |
| **Total** | — | **65,000** |

**Final answer: 65,000 total rows.**

</details>

**19.** Normalization vs. denormalized reporting — join reduction. A fully normalized (3NF) schema requires 5 joins to combine 6 related tables into a customer-order report. A denormalized reporting table pre-joins all 6 into one wide table, needing 0 joins at query time. How many fewer joins does the reporting table's query need?

A. 4
B. 5
C. 6
D. 1

<details>
<summary>Answer</summary>

**B — 5.** Denormalized reporting tables pre-join related entities once at build time, eliminating the joins a normalized schema would otherwise repeat at every query.

Formula: `joins_saved = normalized_joins − denormalized_joins`

Step 1 → Step 2: `5 − 0 = 5`

**Final answer: 5 fewer joins.**

</details>

**20.** SCD Type 2 — active duration calculation. A dimension row has `effective_start_date = 2023-03-01` and `effective_end_date = 2023-11-15` (half-open convention: start inclusive, end exclusive). For how many days was this version active?

A. 258
B. 259
C. 260
D. 261

<details>
<summary>Answer</summary>

**B — 259 days.** SCD Type 2 validity windows commonly use the half-open convention (start inclusive, end exclusive), so the active day count is simply the difference between the two dates' day-of-year numbers.

Formula: `active_days = day_of_year(end) − day_of_year(start)`

| Date | Day-of-year (non-leap) |
|---|---|
| March 1 (start) | 60 |
| November 15 (end) | 319 |

Active days: `319 − 60 = 259`.

**Final answer: 259 days.**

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

**A.** CDC pipelines replicate changes with some inherent propagation lag; comparing the resulting visibility time to the freshness SLA determines whether the pipeline is compliant.

Formula: `visible_time = update_time + lag`; `compliant ⟺ visible_time ≤ update_time + SLA`

Step 1 → Step 2: `10:00:00 + 90s = 10:01:30` → SLA cutoff is `10:02:00`, and `10:01:30` is before it

**Final answer: 10:01:30 — within SLA, with 30 seconds to spare.**

</details>

**22.** Kafka partition throughput. A topic has 6 partitions, each sustaining 5 MB/s write throughput. What is the topic's total maximum write throughput?

A. 5 MB/s
B. 6 MB/s
C. 30 MB/s
D. 36 MB/s

<details>
<summary>Answer</summary>

**C — 30 MB/s.** Kafka partitions are the fundamental unit of parallelism — a topic's total throughput scales roughly linearly with partition count (up to broker and network limits).

Formula: `total_throughput = partitions × per_partition_throughput`

Step 1 → Step 2: `6 × 5 = 30 MB/s`

**Final answer: 30 MB/s.**

</details>

**23.** Kafka consumer-group partition assignment. A topic has 12 partitions; a consumer group has 5 instances. Partitions are assigned as evenly as possible (each partition to exactly one consumer). What are the maximum and minimum number of partitions any single consumer gets?

A. Max 3, min 2
B. Max 2, min 2
C. Max 3, min 3
D. Max 4, min 2

<details>
<summary>Answer</summary>

**A.** Kafka assigns each partition to exactly one consumer in a group; when partitions don't divide evenly among consumers, the remainder is spread one extra partition per consumer until it's used up.

Formula: `partitions = consumers × base + remainder`

| Step | Calculation | Result |
|---|---|---|
| Base partitions each | ⌊12 / 5⌋ | 2 |
| Remainder | 12 − (5 × 2) | 2 |
| Consumers with an extra partition | — | 2 (get 3 each) |
| Remaining consumers | — | 3 (get 2 each) |

**Final answer: Max 3, min 2 partitions per consumer.**

</details>

**24.** Over-provisioned consumer group. The same 12-partition topic now has a consumer group of 15 instances. How many consumer instances sit completely idle?

A. 0
B. 2
C. 3
D. 5

<details>
<summary>Answer</summary>

**C — 3.** A Kafka partition can be read by only one consumer in the group at a time, so once consumer count exceeds partition count, the excess instances have nothing to consume.

Formula: `idle_consumers = consumers − partitions` (when consumers > partitions)

Step 1 → Step 2: `15 − 12 = 3`

**Final answer: 3 idle consumers.**

</details>

**25.** Batch vs. streaming worst-case latency. A batch job runs every 15 minutes, taking 3 minutes to complete. A streaming pipeline processes each event with ~2 seconds end-to-end latency. For an event arriving right after a batch cycle just started (so it must wait for the *next* cycle), what is the worst-case data-availability latency under batch, versus streaming?

A. 18 min (batch) vs. 2 sec (streaming)
B. 15 min (batch) vs. 2 sec (streaming)
C. 3 min (batch) vs. 2 sec (streaming)
D. 18 min (batch) vs. 15 sec (streaming)

<details>
<summary>Answer</summary>

**A.** Worst-case batch latency occurs for an event that just misses a cycle and must wait the full next cycle before it even begins processing, plus that cycle's own run time; streaming avoids this "wait for the next cycle" penalty entirely by processing continuously.

Formula: `worst_case_batch = schedule_interval + run_duration`

| Approach | Calculation | Latency |
|---|---|---|
| Batch (worst case) | 15 min wait + 3 min run | 18 min |
| Streaming | fixed per-event latency | 2 sec |

**Final answer: 18 min (batch) vs. 2 sec (streaming).**

</details>

**26.** Paginated API ingestion delay. A connector pulls records in pages of 500, with a required 200 ms delay between consecutive page requests (rate limiting). To ingest 125,000 records, how many page requests are needed, and what is the minimum total time spent on inter-page delays (ignoring request/processing time)?

A. 250 pages; 49.8 s
B. 250 pages; 50.0 s
C. 249 pages; 49.8 s
D. 251 pages; 50.2 s

<details>
<summary>Answer</summary>

**A.** Rate-limited pagination inserts a fixed delay *between* consecutive requests, not after every single request including the last one — so an N-page pull only ever has `N − 1` delays.

Formula: `pages = records / page_size`; `delay_time = (pages − 1) × delay_per_gap`

| Step | Calculation | Result |
|---|---|---|
| Pages needed | 125,000 / 500 | 250 |
| Gaps between pages | 250 − 1 | 249 |
| Total delay | 249 × 0.2 s | 49.8 s |

**Final answer: 250 pages; 49.8 s of inter-page delay.**

</details>

**27.** Incremental connector sync cost. A managed connector charges $1 per 100,000 "monthly active rows" (MAR) synced. A table has 3,000,000 rows total, but only 80,000 change or are added in a given month (incremental sync). What is that table's monthly cost?

A. $0.80
B. $3.00
C. $8.00
D. $30.00

<details>
<summary>Answer</summary>

**A — $0.80.** With incremental/CDC-style sync, billing tracks only the rows that actually **changed** in the period, not the table's total size — a key cost advantage over resyncing the whole table every time.

Formula: `cost = (MAR / 100,000) × $1`

Step 1 → Step 2: `80,000 / 100,000 = 0.8` → `0.8 × $1 = $0.80`

**Final answer: $0.80/month** (the 3,000,000-row total is a distractor).

</details>

**28.** Webhook retry timing. A webhook retries failed deliveries up to 5 times at a fixed 30-second interval (attempts at `t = 0, 30, 60, 90, 120` seconds). The receiving endpoint is down for exactly the first 120 seconds (down interval `[0, 120)`, recovering exactly at `t = 120`). How many attempts fail before the endpoint recovers?

A. 3
B. 4
C. 5
D. 2

<details>
<summary>Answer</summary>

**B — 4.** Fixed-interval retry logic fires attempts at regular ticks regardless of downstream state; whether a given attempt succeeds depends only on whether the endpoint happened to be back up at that exact instant.

Formula: `attempt fails ⟺ attempt_time < recovery_time`

| Attempt time (s) | Endpoint state | Result |
|---|---|---|
| 0 | down | fail |
| 30 | down | fail |
| 60 | down | fail |
| 90 | down | fail |
| 120 | recovers exactly now | succeed |

**Final answer: 4 failed attempts.**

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

**C — 10.** Spark schedules one task per core per "wave"; when the number of partitions exceeds the cluster's available cores, remaining partitions must wait for an earlier wave to free up slots.

Formula: `waves = ⌈partitions / total_cores⌉`

Step 1 → Step 2: `4 executors × 5 cores = 20 cores` → `200 / 20 = 10 waves`

**Final answer: 10 waves.**

</details>

**30.** Spark partition sizing. A 160 GB dataset (using `1 GB = 1,000 MB` for this calculation) is read with a target partition size of 128 MB. Approximately how many partitions will Spark create?

A. 1,000
B. 1,250
C. 1,280
D. 2,000

<details>
<summary>Answer</summary>

**B — 1,250.** Spark sizes partitions to a target size (commonly ~128 MB) to balance parallelism against per-task scheduling overhead; total partition count follows directly from dataset size divided by that target size.

Formula: `partitions ≈ dataset_size / target_partition_size`

Step 1 → Step 2: `160 GB = 160,000 MB` → `160,000 / 128 = 1,250`

**Final answer: ≈1,250 partitions.**

</details>

**31.** MapReduce shuffle volume. 100 mappers each emit 50 MB of intermediate (shuffle) data, transferred across the network to 20 reducers. What is the total shuffle data volume (using `1 GB = 1,000 MB`)?

A. 2 GB
B. 5 GB
C. 10 GB
D. 20 GB

<details>
<summary>Answer</summary>

**B — 5 GB.** In MapReduce/Spark-style shuffles, total shuffle volume is driven by how much each mapper emits, summed across all mappers; the reducer count only affects how that fixed volume gets split across the network, not the total itself.

Formula: `total_shuffle = mappers × bytes_emitted_per_mapper`

Step 1 → Step 2: `100 × 50 MB = 5,000 MB` → `= 5 GB`

**Final answer: 5 GB total shuffle volume.**

</details>

**32.** dbt DAG critical path. Model C depends on both model A (4 min) and model B (6 min), which run in parallel; C itself takes 3 min and starts only once both finish. With unlimited parallel execution slots, what is the minimum total time to build C?

A. 7 min
B. 9 min
C. 10 min
D. 13 min

<details>
<summary>Answer</summary>

**B — 9 min.** On a DAG, a node's earliest completion time is the *maximum* of its parallel predecessors' completion times, plus its own runtime — not the sum of all upstream times, which would wrongly assume sequential execution.

Formula: `finish_time(C) = max(finish_time(A), finish_time(B)) + duration(C)`

Step 1 → Step 2: `max(4, 6) = 6` → `6 + 3 = 9 min`

**Final answer: 9 min** (summing `4 + 6 + 3 = 13`, option D, would be the purely sequential time — wrong here since A and B run in parallel).

</details>

**33.** Deduplication rate. A raw dataset has 2,000,000 rows, of which 85,000 are exact duplicates. What percentage are duplicates, and how many rows remain after deduplication?

A. 4.25%; 1,915,000 remaining
B. 4.25%; 1,920,000 remaining
C. 8.5%; 1,915,000 remaining
D. 4.25%; 1,850,000 remaining

<details>
<summary>Answer</summary>

**A.** Deduplication removes exact-duplicate rows from a dataset; the duplicate rate and the post-dedup row count are just two views of the same cleanup operation.

Formula: `dup % = duplicates / total`; `remaining = total − duplicates`

| Step | Calculation | Result |
|---|---|---|
| Duplicate % | 85,000 / 2,000,000 | 4.25% |
| Remaining rows | 2,000,000 − 85,000 | 1,915,000 |

**Final answer: 4.25% duplicates; 1,915,000 rows remain.**

</details>

**34.** Trailing moving average (window function). Daily sales for days 1–5: `[100, 150, 200, 250, 300]`. What is the 3-day trailing moving average ending on day 5 (average of days 3, 4, 5)?

A. 200
B. 225
C. 250
D. 275

<details>
<summary>Answer</summary>

**C — 250.** A trailing moving average smooths a time series by averaging the N most recent periods ending at the current point — useful for dampening day-to-day noise when tracking a metric's trend.

Formula: `MA_n = (value[t] + value[t-1] + ... + value[t-n+1]) / n`

Step 1 → Step 2: `200 + 250 + 300 = 750` → `750 / 3 = 250`

**Final answer: 250.**

</details>

**35.** `RANK()` vs. `DENSE_RANK()` with ties. Scores in descending order: `[95, 95, 90, 85]`. What do `DENSE_RANK()` and `RANK()` respectively assign to the score of 90?

A. DENSE_RANK = 2; RANK = 3
B. DENSE_RANK = 2; RANK = 2
C. DENSE_RANK = 3; RANK = 3
D. DENSE_RANK = 1; RANK = 2

<details>
<summary>Answer</summary>

**A.** `DENSE_RANK()` assigns consecutive integers with no gaps for tied values, while `RANK()` leaves a gap equal to the number of tied rows ranked above the current one — this gap is exactly the distinguishing behavior tested between the two window functions.

Formula: `RANK() gap = count(tied rows ranked above)`

| Score | DENSE_RANK | RANK |
|---|---|---|
| 95 | 1 | 1 |
| 95 | 1 | 1 |
| 90 | 2 | 3 (skips rank 2) |
| 85 | 3 | 4 |

**Final answer: DENSE_RANK = 2; RANK = 3.**

</details>

**36.** Spark executor sizing per node. A cluster has 10 nodes, each with 64 GB RAM and 16 cores. Each executor is configured for 4 cores and 16 GB RAM. How many executors fit per node, and how many total across the cluster?

A. 4 per node; 40 total
B. 4 per node; 30 total
C. 2 per node; 20 total
D. 5 per node; 50 total

<details>
<summary>Answer</summary>

**A.** Spark executor sizing per node is bounded by whichever resource (cores or memory) runs out first; the number of executors that fit is the minimum of the two independent limits.

Formula: `executors_per_node = min(cores_per_node / cores_per_executor, mem_per_node / mem_per_executor)`

| Resource | Calculation | Limit |
|---|---|---|
| Cores | 16 / 4 | 4 |
| Memory | 64 GB / 16 GB | 4 |
| **Executors/node** | min(4, 4) | **4** |

Total across cluster: `10 nodes × 4 = 40`.

**Final answer: 4 per node; 40 total.**

</details>

**37.** Shuffle partition tuning. Spark SQL's default shuffle-partition count is 200, but a particular job's post-shuffle (e.g., post-`groupBy`) dataset is only 4 GB (using `1 GB = 1,000 MB`). With a 128 MB target partition size, what would be a better-tuned shuffle partition count instead of the 200 default?

A. 4
B. 32
C. 128
D. 200

<details>
<summary>Answer</summary>

**B — ≈32.** Spark SQL's default of 200 shuffle partitions is a fixed heuristic that can create far too many tiny partitions for a small shuffle; tuning it to the actual post-shuffle data volume divided by a target partition size reduces task-scheduling overhead.

Formula: `tuned_partitions ≈ ⌈shuffle_data_size / target_partition_size⌉`

Step 1 → Step 2: `4 GB = 4,000 MB` → `4,000 / 128 ≈ 31.25 → 32`

**Final answer: ≈32** — leaving the default 200 here would over-partition this 4 GB shuffle, a classic Spark performance-tuning fix.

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

**C — 17 min.** On a DAG with a diamond/chain shape, total duration follows the critical path: the slowest of the parallel branches, plus every strictly serial stage that comes after it.

Formula: `total = max(duration(A), duration(B)) + duration(C) + duration(D)`

Step 1 → Step 2: `max(5, 3) = 5` → `5 + 8 + 4 = 17 min`

**Final answer: 17 min.**

</details>

**39.** Backfill duration. A pipeline was broken for 12 days, needing 1 backfill run per missing day. The scheduler runs 4 backfill jobs in parallel at a time, each taking 20 minutes, immediately reusing a slot once it frees up. How long does the full backfill take?

A. 20 min
B. 40 min
C. 60 min
D. 80 min

<details>
<summary>Answer</summary>

**C — 60 min.** When a scheduler runs a fixed number of jobs in parallel "slots" and immediately refills freed slots, total time is however many sequential batches are needed to exhaust all the work, multiplied by each batch's duration.

Formula: `total_time = ⌈jobs / parallel_slots⌉ × job_duration`

Step 1 → Step 2: `12 / 4 = 3 batches` → `3 × 20 = 60 min`

**Final answer: 60 min.**

</details>

**40.** Retry wall-clock time. A task retries with a fixed 2-minute delay between attempts, up to 4 attempts, each attempt itself taking 1 minute to run (success or fail). The first 3 attempts fail; the 4th succeeds. What is the total wall-clock time from the first attempt starting to the 4th finishing?

A. 8 min
B. 10 min
C. 12 min
D. 14 min

<details>
<summary>Answer</summary>

**B — 10 min.** Retry wall-clock time must account for both the time each attempt actually spends running *and* the idle delay between attempts — and only `n − 1` delays occur across `n` attempts, not `n`.

Formula: `total = (attempts × run_time) + ((attempts − 1) × delay)`

| Component | Calculation | Time |
|---|---|---|
| Run time (4 attempts) | 4 × 1 min | 4 min |
| Delays (3 gaps) | 3 × 2 min | 6 min |
| **Total** | — | **10 min** |

**Final answer: 10 min.**

</details>

**41.** SLA hit rate. A daily DAG has an SLA to finish by 6:00 AM. Over the last 30 days, it missed the SLA on 4 days. What percentage of days did it meet the SLA?

A. 80%
B. 83.3%
C. 86.7%
D. 90%

<details>
<summary>Answer</summary>

**C — 86.7%.** SLA hit rate is the fraction of observed runs that met the deadline over a monitoring window — a core orchestration reliability metric.

Formula: `hit rate = days_met / total_days`

Step 1 → Step 2: `30 − 4 = 26 met` → `26 / 30 ≈ 86.7%`

**Final answer: 86.7%.**

</details>

**42.** Fan-out scheduling with limited parallelism. An upstream task (5 min) fans out to trigger 10 independent downstream tasks (3 min each), but the scheduler allows only 5 to run in parallel at once. What is the total pipeline time from start to when all downstream tasks finish?

A. 8 min
B. 11 min
C. 14 min
D. 20 min

<details>
<summary>Answer</summary>

**B — 11 min.** Fan-out scheduling with a parallelism cap splits downstream work into sequential batches once the task count exceeds available slots; total time adds the upstream task's duration to that downstream batching time.

Formula: `total = upstream_duration + ⌈downstream_tasks / slots⌉ × task_duration`

| Stage | Calculation | Time |
|---|---|---|
| Upstream | fixed | 5 min |
| Downstream batches | 10/5 = 2 batches × 3 min | 6 min |
| **Total** | 5 + 6 | **11 min** |

**Final answer: 11 min.**

</details>

**43.** DAG falling behind schedule. A DAG is scheduled every 30 minutes, but each run takes 45 minutes (longer than the schedule interval) and runs cannot overlap (`max_active_runs=1`), so each run starts immediately after the previous finishes. Over a 6-hour (360-minute) window, how many runs actually execute, and how does that compare to the nominal 12 runs (every 30 min over 6 hours)?

A. 8 runs; 4 fewer than nominal
B. 12 runs; 0 fewer
C. 6 runs; 6 fewer
D. 8 runs; 8 fewer

<details>
<summary>Answer</summary>

**A.** When a DAG's run duration exceeds its schedule interval and overlapping runs are disallowed, runs queue up back-to-back at the *run duration's* spacing instead of the nominal schedule interval — the DAG permanently falls behind.

Formula: `actual_runs = ⌊window / run_duration⌋`

| Metric | Calculation | Result |
|---|---|---|
| Actual runs | 360 / 45 | 8 |
| Nominal runs | 360 / 30 | 12 |
| Shortfall | 12 − 8 | 4 fewer |

**Final answer: 8 runs; 4 fewer than nominal** — a classic symptom of a DAG whose run time exceeds its schedule interval.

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

**C — 24.** Tumbling windows are fixed-size, non-overlapping intervals that tile a timeline end-to-end, so the window count is simply the total duration divided by the window length.

Formula: `windows = total_duration / window_size`

Step 1 → Step 2: `120 min / 5 min = 24`

**Final answer: 24 windows.**

</details>

**45.** Sliding window count. A 10-minute sliding window advances (slides) every 2 minutes. Over a 30-minute period starting at `t=0`, counting every window whose start falls in `[0, 30)` (including the one starting at `t=0`), how many window evaluations occur?

A. 10
B. 15
C. 20
D. 30

<details>
<summary>Answer</summary>

**B — 15.** Sliding windows overlap and re-evaluate at a fixed slide interval that's shorter than the window length itself, so the number of evaluations depends on the slide step, not the window's own size.

Formula: `evaluations = (period / slide) + 1`

Step 1 → Step 2: window starts occur at `t = 0, 2, 4, ..., 28` → `(28 − 0)/2 + 1 = 15`

**Final answer: 15 window evaluations.**

</details>

**46.** Watermark — event within lateness allowance. A watermark is defined as `event_time − 3 minutes` (events arriving later than that are considered late). An event with `event_time = 10:00:00` arrives (processing time) at `10:02:30`. Is it late, and what margin remains within the 3-minute allowance?

A. Not late; 30 s margin remaining
B. Late; 30 s over
C. Not late; 90 s margin remaining
D. Late; 0 margin

<details>
<summary>Answer</summary>

**A.** A watermark defines how much event-time lateness a stream processor will tolerate before treating an event as "late"; comparing the actual arrival delay to that allowance determines on-time vs. late status.

Formula: `delay = processing_time − event_time`; `late ⟺ delay > allowance`

| Step | Calculation | Result |
|---|---|---|
| Actual delay | 10:02:30 − 10:00:00 | 150 s |
| Allowed (watermark) | 3 min | 180 s |
| Margin | 180 − 150 | 30 s remaining |

**Final answer: Not late; 30 s margin remaining.**

</details>

**47.** Watermark — event dropped as late. Using the same 3-minute watermark rule, another event with `event_time = 10:00:00` arrives at processing time `10:04:00`. Is it late, and by how much does it exceed the allowance?

A. Not late
B. Late by 1 minute
C. Late by 3 minutes
D. Late by 4 minutes

<details>
<summary>Answer</summary>

**B — late by 1 minute.** Applying the same watermark rule to a longer arrival delay now exceeds the allowance, meaning the event would be dropped from on-time window computation.

Formula: `excess = delay − allowance`

| Step | Calculation | Result |
|---|---|---|
| Actual delay | 10:04:00 − 10:00:00 | 4 min |
| Allowed | 3 min | — |
| Excess | 4 − 3 | 1 min late |

**Final answer: Late by 1 minute.**

</details>

**48.** At-least-once duplicate delivery. An at-least-once pipeline reprocesses messages after a consumer crash. In a batch of 10,000 messages, a crash causes 300 to be delivered twice. Downstream deduplication removes exact duplicates perfectly. What is the final unique message count, and the total message deliveries the system actually made (including duplicates)?

A. 10,000 unique; 10,300 deliveries
B. 9,700 unique; 10,300 deliveries
C. 10,000 unique; 10,000 deliveries
D. 10,300 unique; 10,300 deliveries

<details>
<summary>Answer</summary>

**A.** At-least-once delivery guarantees no message is lost but permits re-delivery after failures; pairing it with perfect downstream deduplication recovers exactly-once *results* even though the delivery mechanism itself wasn't exactly-once.

Formula: `unique = total_messages`; `deliveries_made = total_messages + redelivered`

| Metric | Calculation | Result |
|---|---|---|
| Unique after dedup | unaffected by redelivery | 10,000 |
| Total deliveries made | 10,000 + 300 | 10,300 |

**Final answer: 10,000 unique; 10,300 deliveries** — the "at-least-once + idempotent downstream processing = effectively exactly-once" pattern.

</details>

**49.** Kafka consumer lag drain time. A partition's latest offset is `1,500,000`; the consumer group's committed offset is `1,487,500`. The consumer processes at 2,500 messages/second. Assuming no new messages arrive, how long to fully catch up (zero lag)?

A. 3 s
B. 5 s
C. 8 s
D. 12.5 s

<details>
<summary>Answer</summary>

**B — 5 s.** Consumer lag is the gap between a partition's latest offset and the group's committed (processed) offset; drain time is just that backlog divided by sustained processing throughput.

Formula: `drain_time = lag / throughput`

| Step | Calculation | Result |
|---|---|---|
| Lag | 1,500,000 − 1,487,500 | 12,500 messages |
| Drain time | 12,500 / 2,500 | 5 s |

**Final answer: 5 s to catch up.**

</details>

**50.** Partition count for target throughput. An application needs to sustain 150,000 events/second. Each partition/task handles up to 12,500 events/second. What is the minimum number of partitions needed?

A. 10
B. 12
C. 15
D. 18

<details>
<summary>Answer</summary>

**B — 12.** Required partition count for a target throughput is the workload's total rate divided by what a single partition/task can sustain — the same sizing logic used when designing Kafka topics for a given load.

Formula: `partitions = target_throughput / per_partition_throughput`

Step 1 → Step 2: `150,000 / 12,500 = 12`

**Final answer: 12 partitions.**

</details>

**51.** Processing-time skew. A burst of delayed events, with `event_time` spanning `10:00:00`–`10:05:00`, all arrive together at processing time `10:12:00`. What is the processing-time skew (delay) for the earliest event in the burst, in minutes?

A. 5
B. 7
C. 10
D. 12

<details>
<summary>Answer</summary>

**D — 12 minutes.** Processing-time skew is the gap between when an event actually occurred (event time) and when the system got around to processing it — watermarks must be set loose enough to tolerate this skew without dropping otherwise-valid data.

Formula: `skew = processing_time − event_time`

Step 1 → Step 2: `10:12:00 − 10:00:00 = 12 min`

**Final answer: 12 minutes of skew for the earliest event.**

</details>

**52.** Watermark-triggered window close. A 5-minute tumbling window covers `event_time [10:00, 10:05)`. The watermark is defined as `(max event_time seen so far) − 2 minutes`, and the window closes once the watermark reaches or passes `10:05`. What is the minimum `event_time` of an incoming event that would cause the watermark to just reach `10:05` (triggering the window to close)?

A. 10:03:00
B. 10:05:00
C. 10:07:00
D. 10:09:00

<details>
<summary>Answer</summary>

**C — 10:07:00.** A watermark lags behind the maximum event time seen so far by a fixed slack; a window closes once that watermark catches up to the window's end boundary.

Formula: `watermark = max_event_time_seen − slack`; window closes when `watermark ≥ window_end`

| Step | Calculation | Result |
|---|---|---|
| Required watermark | ≥ 10:05 | — |
| Required max event time | 10:05 + 2 min | 10:07 |

**Final answer: 10:07:00** — the first event with this event_time pushes the watermark exactly to 10:05, closing the window.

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

**C — 97.5%.** Completeness is a core data-quality dimension measuring the fraction of non-null values in a column — low completeness often signals an upstream ingestion or source-system gap worth investigating.

Formula: `completeness % = (total_rows − null_rows) / total_rows`

Step 1 → Step 2: `500,000 − 12,500 = 487,500 non-null` → `487,500 / 500,000 = 97.5%`

**Final answer: 97.5% completeness.**

</details>

**54.** dbt test pass rate. A CI pipeline runs 240 dbt tests; 228 pass. What is the pass rate, and how many tests failed?

A. 95% pass; 12 failed
B. 95% pass; 10 failed
C. 90% pass; 24 failed
D. 97% pass; 12 failed

<details>
<summary>Answer</summary>

**A.** Test pass rate is a standard CI data-quality signal; tracking both the pass percentage and the raw failure count helps triage how much remediation work remains.

Formula: `pass % = passed / total`; `failed = total − passed`

| Metric | Calculation | Result |
|---|---|---|
| Pass rate | 228 / 240 | 95% |
| Failed tests | 240 − 228 | 12 |

**Final answer: 95% pass; 12 failed.**

</details>

**55.** Data freshness SLA breach. A table's freshness SLA requires data no more than 2 hours old. The last successful load finished at `08:00`. A dashboard query runs at `10:45`. Is the data within SLA, and by how much margin or violation?

A. Violates SLA, 45 min over
B. Within SLA, 15 min margin
C. Violates SLA, 15 min over
D. Within SLA, 45 min margin

<details>
<summary>Answer</summary>

**A.** Freshness SLAs bound how stale data is allowed to be at query time; a violation is measured as how far the actual data age exceeds that allowed maximum.

Formula: `data_age = query_time − last_load_time`; `violation = data_age − SLA_max` (if positive)

| Step | Calculation | Result |
|---|---|---|
| Data age | 10:45 − 08:00 | 165 min |
| SLA allowance | — | 120 min |
| Violation | 165 − 120 | 45 min over |

**Final answer: Violates SLA by 45 minutes.**

</details>

**56.** GDPR deletion deadline. A privacy policy requires deleting user data 90 days after a deletion request. A request arrives on day 15 of a non-leap year (Jan 15). By what calendar date must the data be deleted (day `15 + 90 = 105`)?

A. April 10
B. April 15
C. April 20
D. May 1

<details>
<summary>Answer</summary>

**B — April 15.** Regulatory deletion deadlines (e.g., GDPR) are computed as a fixed number of calendar days after a triggering event, which requires day-of-year arithmetic across month boundaries to convert back to a calendar date.

Formula: `deadline_day_of_year = request_day_of_year + 90`

| Step | Calculation | Result |
|---|---|---|
| Request day-of-year | Jan 15 | 15 |
| Deadline day-of-year | 15 + 90 | 105 |
| Days through end of March | Jan(31) + Feb(28) + Mar(31) | 90 |
| Deadline date | day 105 = Mar 31 + 15 more days | **April 15** |

**Final answer: April 15.**

</details>

**57.** Lineage impact fan-out. A source table feeds 3 downstream tables directly; each of those 3 feeds 2 further downstream tables. If the source has a data quality issue, how many total downstream tables (at any depth) are potentially impacted?

A. 5
B. 6
C. 9
D. 12

<details>
<summary>Answer</summary>

**C — 9.** Lineage fan-out shows how many downstream assets could be affected by an upstream data-quality issue; counting it correctly means summing impacted tables at every depth, not just the direct children.

Formula: `total_impacted = direct_children + (direct_children × children_per_child)`

| Level | Calculation | Tables |
|---|---|---|
| Direct (level 1) | — | 3 |
| Second level | 3 × 2 | 6 |
| **Total** | 3 + 6 | **9** |

**Final answer: 9 downstream tables potentially impacted.**

</details>

**58.** Data-quality alert false-positive rate. A monitoring system flags 50 anomalies in a month; 38 are confirmed real issues, 12 are false alarms. What is the false-positive rate?

A. 12%
B. 24%
C. 38%
D. 76%

<details>
<summary>Answer</summary>

**B — 24%.** False-positive rate measures how much of a monitoring system's alert volume is noise rather than real issues — a key metric for tuning anomaly-detection sensitivity and avoiding alert fatigue.

Formula: `false positive rate = false_alarms / total_alerts`

Step 1 → Step 2: `12 / 50 = 0.24` → `24%`

**Final answer: 24% false-positive rate.**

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

**B — $5.19.** On-demand query pricing in engines like BigQuery charges per TB of data scanned; cost is directly proportional to how much data a query must read, which is why minimizing scanned bytes (partitioning, pruning) directly reduces cost.

Formula: `cost = (GB_scanned / 1,024) × price_per_TB`

| Step | Calculation | Result |
|---|---|---|
| TB scanned | 850 / 1,024 | ≈0.830 TB |
| Cost | 0.830 × $6.25 | ≈$5.19 |

**Final answer: ≈$5.19.**

</details>

**60.** Partition pruning cost savings. A date-partitioned table has 2 TB spread evenly across 365 daily partitions (`≈ 5.48 GB/day`). A query filters to a single day. At $6.25/TB, compare the pruned (single-day) query's cost to a full-table scan's cost.

A. ~$0.034 (pruned) vs. $12.50 (full scan)
B. ~$0.34 (pruned) vs. $12.50 (full scan)
C. ~$0.034 (pruned) vs. $6.25 (full scan)
D. ~$3.42 (pruned) vs. $12.50 (full scan)

<details>
<summary>Answer</summary>

**A.** Date partitioning lets a query prune down to just the partition(s) it actually needs instead of scanning the whole table; comparing the pruned query's cost to a full scan's cost quantifies exactly why partitioning matters for cost control.

Formula: `pruned_cost = (total_size / partitions) × price_per_TB`; `full_scan_cost = total_size × price_per_TB`

| Query type | Calculation | Cost |
|---|---|---|
| Pruned (1 day) | (2/365) TB × $6.25 | ≈$0.034 |
| Full scan | 2 TB × $6.25 | $12.50 |

**Final answer: ≈$0.034 (pruned) vs. $12.50 (full scan)** — pruning cuts cost here by roughly 365×, exactly the point of partitioning a table by the column you filter on most.

</details>

**61.** Snowflake warehouse credit cost. A Medium warehouse (4 credits/hour) runs for 45 minutes at $2.00/credit. What does this run cost?

A. $4.50
B. $6.00
C. $8.00
D. $9.00

<details>
<summary>Answer</summary>

**B — $6.00.** Cloud warehouses like Snowflake bill compute in credits per hour based on warehouse size; total cost is the credit-consumption rate times runtime times the price per credit.

Formula: `cost = credits_per_hour × hours_run × price_per_credit`

| Step | Calculation | Result |
|---|---|---|
| Runtime in hours | 45 min | 0.75 hr |
| Credits used | 4 × 0.75 | 3 |
| Cost | 3 × $2.00 | $6.00 |

**Final answer: $6.00.**

</details>

**62.** Redshift node-hours cost. A 3-node cluster costs $0.85/hour per node, running 16 hours for a batch window (then paused). What is the total compute cost?

A. $30.60
B. $40.80
C. $45.90
D. $48.00

<details>
<summary>Answer</summary>

**B — $40.80.** Cluster compute cost scales with node count × hourly rate per node × hours running — pausing the cluster outside the batch window avoids paying for idle nodes.

Formula: `cost = nodes × price_per_node_hour × hours`

Step 1 → Step 2: `3 × $0.85 = $2.55/hr` → `$2.55 × 16 = $40.80`

**Final answer: $40.80.**

</details>

**63.** Auto-suspend savings. A warehouse costs `4 credits/hour × $2/credit = $8/hour` while running. With auto-suspend (5-minute idle timeout), monthly billed time is 42 hours. Without auto-suspend, idle gaps push billed time to 160 hours. What is the monthly savings from auto-suspend?

A. $640
B. $944
C. $1,120
D. $1,280

<details>
<summary>Answer</summary>

**B — $944.** Auto-suspend stops billing a warehouse once it's been idle past a timeout, instead of leaving it running (and billing) through gaps between queries; comparing billed hours with vs. without it quantifies the savings.

Formula: `savings = (hours_without − hours_with) × hourly_rate`

| Scenario | Billed hours | Cost |
|---|---|---|
| With auto-suspend | 42 | $336 |
| Without auto-suspend | 160 | $1,280 |
| **Savings** | 160 − 42 = 118 hr | **$944** |

**Final answer: $944/month saved.**

</details>

**64.** Storage-format query cost comparison. A query engine charges $5/TB scanned. The same dataset is 3 TB as uncompressed CSV, or 0.6 TB as compressed Parquet (5× smaller). What is the cost difference for a full-scan query, CSV vs. Parquet?

A. $3
B. $9
C. $12
D. $15

<details>
<summary>Answer</summary>

**C — $12.** Query engines that charge per TB scanned make file format a direct cost lever: a 5× smaller compressed format (Parquet) scans 5× less data than uncompressed CSV for the same full-table query.

Formula: `cost_difference = (CSV_size − Parquet_size) × price_per_TB`

| Format | Size | Cost |
|---|---|---|
| CSV | 3 TB | $15 |
| Parquet | 0.6 TB | $3 |
| **Difference** | — | **$12** |

**Final answer: $12 more for CSV.**

</details>

**65.** Storage-tier migration savings. 10 TB (10,240 GB) of cold data costs $0.023/GB/month in standard storage, or $0.004/GB/month in an archive tier. What are the monthly costs in each tier, and the monthly savings from moving to archive?

A. $235.52 vs. $40.96; saves $194.56
B. $235.52 vs. $40.96; saves $204.56
C. $230 vs. $41; saves $189
D. $235.52 vs. $46; saves $189.52

<details>
<summary>Answer</summary>

**A.** Cold data that's rarely accessed can move from standard storage to a much cheaper archive tier; the savings scale with both data volume and the per-GB price gap between the two tiers.

Formula: `cost = GB × price_per_GB`; `savings = standard_cost − archive_cost`

| Tier | Calculation | Cost |
|---|---|---|
| Standard | 10,240 × $0.023 | $235.52 |
| Archive | 10,240 × $0.004 | $40.96 |
| **Savings** | 235.52 − 40.96 | **$194.56** |

**Final answer: $235.52 vs. $40.96; saves $194.56/month.**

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

**C — 25 ms.** Real-time inference systems allocate a fixed total latency budget across pipeline stages; subtracting the known stage costs (feature retrieval, model inference) reveals the headroom left for everything else.

Formula: `remaining_budget = total_budget − Σ known_stage_latencies`

Step 1 → Step 2: `35 + 40 = 75 ms used` → `100 − 75 = 25 ms`

**Final answer: 25 ms remaining.**

</details>

**67.** Batch scoring duration. A batch scoring job must score 50,000,000 records at 20,000 records/second. How long does the job take, in minutes?

A. 25
B. 33.3
C. 41.7
D. 50

<details>
<summary>Answer</summary>

**C — 41.7 min.** Batch scoring throughput (records/second) directly determines wall-clock duration for a fixed record count — a key capacity-planning calculation for offline ML scoring jobs.

Formula: `duration = records / throughput`

Step 1 → Step 2: `50,000,000 / 20,000 = 2,500 s` → `2,500 / 60 ≈ 41.7 min`

**Final answer: 41.7 minutes.**

</details>

**68.** Training data read time. A 500 GB training dataset (using `1 GB = 1,000 MB`) is read at a sustained 250 MB/s. How long does one full read take, in minutes (ignoring processing time)?

A. 20
B. 25
C. 33.3
D. 40

<details>
<summary>Answer</summary>

**C — 33.3 min.** Training data read time is bounded by sustained I/O throughput; for large datasets this read time can itself be a meaningful fraction of total training wall-clock time.

Formula: `read_time = dataset_size / throughput`

Step 1 → Step 2: `500 GB = 500,000 MB` → `500,000 / 250 = 2,000 s ≈ 33.3 min`

**Final answer: ≈33.3 minutes.**

</details>

**69.** Delta-based data versioning. Dataset v1 is 200 GB. Version v2 changes only 15 GB of it (the rest is stored as a reference, not duplicated). Compare the additional storage v2 consumes under delta/content-addressable storage versus full duplication.

A. +15 GB (delta) vs. +200 GB (full duplication)
B. +15 GB vs. +215 GB
C. +185 GB vs. +200 GB
D. +15 GB vs. +185 GB

<details>
<summary>Answer</summary>

**A.** Content-addressable/delta-based data versioning (e.g., DVC, lakeFS) stores only what actually changed between versions and references the rest, unlike naive full duplication, which copies the entire dataset regardless of how little changed.

Formula: `delta_storage = changed_data`; `full_duplication_storage = entire_dataset`

| Approach | Additional storage |
|---|---|
| Delta/content-addressable | +15 GB |
| Full duplication | +200 GB |

**Final answer: +15 GB (delta) vs. +200 GB (full duplication)** — this is the entire value proposition of content-addressable/delta data versioning.

</details>

**70.** Real-time vs. batch inference cost. Real-time inference costs $0.0004/prediction (always-on infra). Batch inference costs a flat $50/run for up to 5,000,000 records. For a workload needing exactly 5,000,000 predictions, which is cheaper, and by how much?

A. Batch cheaper by $1,950
B. Real-time cheaper by $1,950
C. Equal cost
D. Batch cheaper by $2,000

<details>
<summary>Answer</summary>

**A.** Real-time inference infrastructure stays always-on and charges per prediction, while batch inference amortizes a flat per-run cost across many records — which one is cheaper flips depending on volume and whether low latency is genuinely required.

Formula: `realtime_cost = predictions × price_per_prediction`; `batch_cost = flat_rate`

| Mode | Calculation | Cost |
|---|---|---|
| Real-time | 5,000,000 × $0.0004 | $2,000 |
| Batch | flat | $50 |
| **Difference** | 2,000 − 50 | **$1,950 (batch cheaper)** |

**Final answer: Batch cheaper by $1,950** — real-time serving only makes sense when latency genuinely requires it, not for bulk/offline scoring like this.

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

**B — 625,000.** Hash partitioning on a uniformly-distributed key spreads rows evenly across partitions, so the expected size per partition is just total rows divided by partition count.

Formula: `rows_per_partition = total_rows / partitions`

Step 1 → Step 2: `10,000,000 / 16 = 625,000`

**Final answer: ≈625,000 customers per partition.**

</details>

**72.** Partition skew impact. In a hash-partitioned table, 9 partitions hold 1,000,000 rows each evenly, but 1 skewed partition holds 4,000,000 rows (a hot key). Each partition processes at 500,000 rows/minute. How long does the skewed job take overall (bounded by its slowest partition), versus a perfectly balanced 1,000,000-row partition?

A. 8 min (skewed) vs. 2 min (balanced)
B. 8 min vs. 8 min
C. 6 min vs. 2 min
D. 4 min vs. 1 min

<details>
<summary>Answer</summary>

**A.** A distributed job finishes only when its *slowest* partition finishes, so a single skewed/hot-key partition can dominate total runtime regardless of how quickly every other partition completes.

Formula: `job_time = max_partition_rows / per_partition_throughput`

| Partition type | Rows | Time |
|---|---|---|
| Skewed (hot key) | 4,000,000 | 8 min |
| Balanced | 1,000,000 | 2 min |

**Final answer: 8 min (skewed) vs. 2 min (balanced)** — the skew alone adds 6 extra minutes, a classic illustration of why hot keys dominate distributed job runtime.

</details>

**73.** Idempotent reprocessing. A job writes via an idempotent upsert (keyed by primary key), not a plain insert. It crashes after processing 30,000 of 50,000 rows and restarts from the beginning, reprocessing all 50,000. How many duplicate rows end up in the destination table?

A. 0
B. 20,000
C. 30,000
D. 50,000

<details>
<summary>Answer</summary>

**A — 0.** A true idempotent upsert writes by primary key, so reprocessing the same rows any number of times simply overwrites them rather than duplicating them — the standard fix for "at-least-once" retry semantics (see Q48).

Formula: `duplicates_after_upsert_retry = 0` (by definition of key-based overwrite)

Step 1 → Step 2: crash at 30,000/50,000 rows → full restart reprocesses all 50,000 by key → no duplicates result

**Final answer: 0 duplicate rows.**

</details>

**74.** Backpressure queue buildup. A consumer processes 8,000 messages/second, but messages arrive at 11,000/second for a sustained 10-minute burst. How many messages accumulate in the backpressure queue by the end of the burst?

A. 600,000
B. 1,200,000
C. 1,800,000
D. 3,000,000

<details>
<summary>Answer</summary>

**C — 1,800,000.** Backpressure builds up whenever arrival rate exceeds processing capacity; the backlog grows at the *excess* rate, accumulating for as long as that imbalance lasts.

Formula: `backlog = (arrival_rate − processing_rate) × duration`

| Step | Calculation | Result |
|---|---|---|
| Excess rate | 11,000 − 8,000 | 3,000 msg/s |
| Burst duration | 10 min | 600 s |
| Backlog accumulated | 3,000 × 600 | 1,800,000 |

**Final answer: 1,800,000 messages accumulated.**

</details>

**75.** Backpressure drain time. After the burst ends, the arrival rate drops to a sustainable 5,000 msg/s (below the consumer's 8,000 msg/s capacity), leaving `8,000 − 5,000 = 3,000` msg/s of spare capacity to drain the backlog. How long to drain the 1,800,000-message backlog from MCQ 74?

A. 5 min
B. 10 min
C. 15 min
D. 20 min

<details>
<summary>Answer</summary>

**B — 10 min.** Once arrivals drop below capacity, the consumer's spare throughput can be applied to draining the existing backlog; drain time is the backlog size divided by that spare capacity.

Formula: `drain_time = backlog / (processing_rate − new_arrival_rate)`

Step 1 → Step 2: `1,800,000 / 3,000 = 600 s` → `= 10 min`

**Final answer: 10 minutes to drain.**

</details>

**76.** Replication storage cost. A distributed file system replicates data 3× for fault tolerance. Storing 40 TB of logical (unique) data, how much total physical storage is consumed?

A. 40 TB
B. 80 TB
C. 120 TB
D. 160 TB

<details>
<summary>Answer</summary>

**C — 120 TB.** Distributed file systems (e.g., HDFS) replicate each block multiple times for fault tolerance, so physical storage consumed is a fixed multiple of logical data size.

Formula: `physical_storage = logical_data × replication_factor`

Step 1 → Step 2: `40 × 3 = 120 TB`

**Final answer: 120 TB physical storage.**

</details>

**77.** Provisioned vs. on-demand throughput pricing. A system needs 20,000 writes/second capacity. **Provisioned**: $0.05 per 1,000 writes/s, per hour, billed for all 24 hours regardless of actual usage. **On-demand**: $0.0000008 per individual write, charged only for writes actually made. The system actually writes at 20,000 writes/s for only 4 hours/day (idle the rest). Compare the daily cost of each option.

A. Provisioned cheaper, saving ≈$206.40/day
B. On-demand cheaper, saving ≈$206.40/day
C. Equal cost
D. Provisioned cheaper, saving ≈$24/day

<details>
<summary>Answer</summary>

**A.** Provisioned throughput bills a flat capacity rate for every hour regardless of actual usage, while on-demand bills per actual unit consumed; which option is cheaper depends entirely on utilization and each provider's specific per-unit prices for each billing mode — it has to be computed, not assumed.

Formula: `provisioned_cost = (capacity/1,000) × price_per_1,000_per_hr × 24`; `on_demand_cost = writes_actually_made × price_per_write`

| Mode | Calculation | Cost |
|---|---|---|
| Provisioned (24 h, flat) | 20 × $0.05 × 24 | $24.00 |
| On-demand (4 actual hours) | 20,000/s × 3,600 s × 4 h = 288,000,000 writes × $0.0000008 | $230.40 |
| **Savings (provisioned)** | 230.40 − 24.00 | **$206.40/day** |

**Final answer: Provisioned cheaper, saving ≈$206.40/day** — the opposite of the "on-demand always wins for bursty workloads" intuition from the serverless-vs-VM comparison elsewhere, which is exactly why this comparison has to be computed from the provider's actual per-unit prices rather than assumed.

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

**B — 45.** `ROW_NUMBER() OVER (PARTITION BY ...)` resets its counter to 1 at the start of every partition; filtering to `rn = 1` always returns exactly one row per distinct partition value, no matter how many rows exist within each partition.

Formula: `result_rows = distinct_partition_values` (when filtering to `rn = 1`)

Step 1 → Step 2: 45 distinct salespeople, each contributing exactly 1 top-deal row → 45 rows

**Final answer: 45 rows.**

</details>

**79.** Index scan vs. full scan cost model. A table has 10,000,000 rows. A query filters on an indexed column matching 0.01% of rows. Index scan cost `≈ matching_rows × 1 I/O`; full scan cost `≈ total_rows / 1,000 rows-per-I/O`. Compare the two estimated costs.

A. 1,000 (index) vs. 10,000 (full scan); index ~10× cheaper
B. 1,000 vs. 10,000; index ~100× cheaper
C. 10,000 vs. 1,000; full scan cheaper
D. 1,000 vs. 1,000; equal

<details>
<summary>Answer</summary>

**A.** This simplified cost model compares I/O proportional to matching rows (index scan) against I/O proportional to total rows divided by a fixed rows-per-I/O rate (full scan) — this trade-off is the basis for how query optimizers choose between access paths.

Formula: `index_cost = matching_rows`; `full_scan_cost = total_rows / rows_per_IO`

| Access path | Calculation | Cost (I/Os) |
|---|---|---|
| Index scan | 0.01% × 10,000,000 | 1,000 |
| Full scan | 10,000,000 / 1,000 | 10,000 |

**Final answer: 1,000 (index) vs. 10,000 (full scan); index ~10× cheaper.**

</details>

**80.** Selectivity break-even point. Using the same cost model (index scan = `matching_rows`; full scan = `total_rows / 1,000`, a constant `10,000` I/Os here), at what selectivity percentage does a full table scan become *cheaper* than an index scan?

A. 0.01%
B. 0.1%
C. 1%
D. 10%

<details>
<summary>Answer</summary>

**B — 0.1%.** Full-scan cost under this model is fixed regardless of selectivity, while index-scan cost grows linearly with matching rows — so there's a break-even selectivity above which scanning the whole table beats probing the index row-by-row.

Formula: `breakeven_selectivity = full_scan_cost / total_rows`

Step 1 → Step 2: full scan is fixed at `10,000,000 / 1,000 = 10,000` I/Os → breakeven at `10,000 / 10,000,000 = 0.1%`

**Final answer: 0.1%** — past this selectivity, a full scan beats an index scan, a simplified version of the real logic a query optimizer uses to choose between an index scan and a sequential scan.

</details>

**81.** CTE enrichment join row count. A CTE filters a 2,000,000-row table down to 50,000 matching rows, then joins against a 500-row lookup table where each of the 50,000 rows matches exactly 1 lookup row (a simple 1-to-1 enrichment join). How many rows does the final result contain?

A. 500
B. 50,000
C. 2,000,000
D. 2,050,000

<details>
<summary>Answer</summary>

**B — 50,000.** A true 1-to-1 enrichment join, where each driving row matches exactly one lookup row, only adds columns from the lookup table — it never changes the row count of the result.

Formula: `result_rows = driving_rows` (for a strict 1-to-1 join)

Step 1 → Step 2: 50,000 filtered rows, each matching exactly 1 of 500 lookup rows → 50,000 output rows

**Final answer: 50,000 rows.**

</details>

**82.** GROUP BY output cardinality. A raw events table has 10,000,000 rows. Grouping by `user_id` (3,200,000 distinct users) and counting events per user — how many output rows does this produce?

A. 10,000,000
B. 3,200,000
C. 6,800,000
D. 1

<details>
<summary>Answer</summary>

**B — 3,200,000.** `GROUP BY` collapses all input rows sharing a group key into exactly one output row per distinct key value — output cardinality depends on the number of distinct groups, never the input row count.

Formula: `output_rows = distinct_group_values`

Step 1 → Step 2: 10,000,000 input rows grouped by `user_id` → 3,200,000 distinct users → 3,200,000 output rows

**Final answer: 3,200,000 rows.**

</details>

**83.** Terraform resource count. A module provisions 1 VPC, 3 subnets, and 2 EC2 instances per subnet. How many total resources (VPC + subnets + instances) does a single `terraform apply` of this module create?

A. 6
B. 8
C. 10
D. 12

<details>
<summary>Answer</summary>

**C — 10.** Infrastructure-as-code modules provision resources in a fixed topology; total resource count is the sum of each resource type's count, including resources nested per subnet.

Formula: `total = VPCs + subnets + (subnets × instances_per_subnet)`

| Resource | Calculation | Count |
|---|---|---|
| VPC | fixed | 1 |
| Subnets | fixed | 3 |
| EC2 instances | 3 × 2 | 6 |
| **Total** | 1 + 3 + 6 | **10** |

**Final answer: 10 total resources.**

</details>

**84.** CI test coverage for a PySpark repo. A pipeline repo has 60 transformation functions; a CI test suite covers 42 of them with unit tests. What is the test coverage percentage, and how many functions remain untested?

A. 70% coverage; 18 untested
B. 70% coverage; 20 untested
C. 65% coverage; 21 untested
D. 75% coverage; 15 untested

<details>
<summary>Answer</summary>

**A.** Test coverage measures what fraction of a codebase's units (here, transformation functions) have dedicated unit tests — tracking both the percentage and the raw untested count helps prioritize remediation work.

Formula: `coverage % = tested_functions / total_functions`; `untested = total − tested`

| Metric | Calculation | Result |
|---|---|---|
| Coverage | 42 / 60 | 70% |
| Untested functions | 60 − 42 | 18 |

**Final answer: 70% coverage; 18 untested.**

</details>
