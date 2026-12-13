# DBMS, SQL and Transactions — MCQ Quiz (Numerical)

> Open in **Markdown preview** (`Ctrl+Shift+V` in VS Code) so answers stay hidden until clicked.
>
> Original questions, modeled on recurring UGC NET/GATE/university-exam numerical patterns (functional-dependency closures, normalization/BCNF decomposition, join row-counts, B+-tree height, 2PL/timestamp-ordering traces) — not claimed citations to specific papers. Modules with little genuine numerical content (three-schema architecture, DDL syntax, ACID definitions, schema-design judgment calls) are flagged with a coverage note rather than padded with filler.

---

## Module 1: Database Fundamentals

**1.** A DBA manages 12 databases; each requires a daily backup taking 15 minutes. What is the total sequential backup window needed per day?

A. 3 hours
B. 2 hours
C. 4 hours
D. 1.5 hours

<details><summary>Answer</summary>

**A — 3 hours.** `12 × 15 min = 180 min = 3 hours`.

*Coverage note: the three-schema architecture, logical/physical data independence, and DBMS-vs-file-system comparisons are conceptual distinctions — not calculations — so this module stays light.*

</details>

---

## Module 2: Data Modeling

**2.** Entity A has 100 instances, Entity B has 50. A many-to-many relationship R connects them, with each A instance related to an average of 3 B instances. How many rows does the resulting relationship table have?

A. 300
B. 150
C. 5,000
D. 50

<details><summary>Answer</summary>

**A — 300.** `100 × 3 = 300` relationship-table rows.

</details>

**3.** A strong entity "Department" has 20 instances; each has an average of 4 dependent weak entities. How many total weak-entity instances exist?

A. 80
B. 20
C. 4
D. 100

<details><summary>Answer</summary>

**A — 80.** `20 × 4 = 80`.

</details>

**4.** An ER diagram has 5 entities, 3 many-to-many relationships, and 2 one-to-many relationships. When mapped to relational schema (M:N relationships each need their own table; 1:N relationships merge into the "many" side's table, adding no table), how many tables result in total?

A. 8
B. 10
C. 5
D. 7

<details><summary>Answer</summary>

**A — 8.** `5 entity tables + 3 M:N relationship tables = 8` (the 2 one-to-many relationships add no extra tables).

</details>

---

## Module 3: Relational Model and Normalization

**5.** R(A,B,C,D) has FDs: A→B, B→C, C→D. What is the closure `{A}⁺`, and how many candidate keys does R have?

A. {A,B,C,D} (all attributes); 1 candidate key
B. {A,B}; 2 candidate keys
C. {A,B,C}; 1 candidate key
D. {A}; 4 candidate keys

<details><summary>Answer</summary>

**A.** `A→B→C→D` chains to `{A}⁺ = {A,B,C,D}` = all attributes, so `{A}` is a (the only) candidate key.

</details>

**6.** R(A,B,C,D,E) has FDs: AB→C, C→D, D→E. What is `{A,B}⁺`?

A. {A,B,C,D,E} (all attributes)
B. {A,B,C}
C. {A,B,C,D}
D. {A,B}

<details><summary>Answer</summary>

**A.** `AB→C` adds C: `{A,B,C}`. `C→D` adds D: `{A,B,C,D}`. `D→E` adds E: `{A,B,C,D,E}` = all attributes, so AB is a candidate key.

</details>

**7.** R(StudID, CourseID, StudName, CourseName), key = (StudID, CourseID). FDs: StudID→StudName, CourseID→CourseName. How many 2NF-violating partial dependencies exist?

A. 2
B. 1
C. 0
D. 3

<details><summary>Answer</summary>

**A — 2.** Both `StudID→StudName` and `CourseID→CourseName` are partial dependencies (each determinant is only *part* of the composite key) — 2 violations.

</details>

**8.** R(EmpID, DeptID, DeptName), key = EmpID. FDs: EmpID→DeptID, DeptID→DeptName. How many transitive dependencies violate 3NF?

A. 1
B. 0
C. 2
D. 3

<details><summary>Answer</summary>

**A — 1.** `EmpID→DeptID→DeptName` makes `EmpID→DeptName` transitive (via the non-key attribute DeptID) — 1 violation.

</details>

**9.** R(A,B,C), key={A}, FDs: A→B, B→C. For the FD B→C, is B a superkey, and how many tables result from BCNF decomposition?

A. B is not a superkey (B⁺={B,C} ≠ all attributes); decomposition yields 2 tables
B. B is a superkey; decomposition yields 1 table
C. B is not a superkey; decomposition yields 3 tables
D. B is a superkey; decomposition yields 2 tables

<details><summary>Answer</summary>

**A.** `B⁺ = {B,C}`, missing A, so B is not a superkey — B→C violates BCNF. Decompose into R1(B,C) and R2(A,B): **2 tables**.

</details>

**10.** 1,000 employees across 20 departments (avg. 50/dept) each store a repeated "DeptName" string in an unnormalized table. After normalizing (extracting a separate Department table), how many stored DeptName instances exist, and what is the redundancy-reduction factor versus the original 1,000?

A. 20 stored instances; 50× reduction
B. 1,000 stored instances; no reduction
C. 50 stored instances; 20× reduction
D. 500 stored instances; 2× reduction

<details><summary>Answer</summary>

**A.** Normalizing stores DeptName once per department: `20` instances instead of `1,000`. Reduction factor `= 1,000/20 = 50×`.

</details>

**11.** Given only the FD B→C, is decomposing R(A,B,C) into R1(A,B) and R2(B,C) guaranteed to be a lossless-join decomposition?

A. Yes — since R1∩R2={B} and B→C (which covers R2), the lossless-join test is satisfied
B. No — A→B would be needed instead
C. No — lossless decomposition of 3 attributes is never possible
D. Yes, but only if C→B also holds

<details><summary>Answer</summary>

**A.** The lossless-join test requires `(R1∩R2)→R1` or `(R1∩R2)→R2`. Here `R1∩R2={B}`, and `B→C` means `B→R2`, satisfying the test.

</details>

**12.** R(A,B,C,D) has FDs: A→B, A→C, A→D, AB→C, AC→D. After finding a minimal cover (removing redundant FDs), how many FDs remain?

A. 3
B. 5
C. 2
D. 4

<details><summary>Answer</summary>

**A — 3.** `AB→C` is redundant (A alone implies C). `AC→D` is redundant (A alone implies D). Minimal cover = `{A→B, A→C, A→D}` — 3 FDs.

</details>

**13.** R(A,B,C) has sole candidate key {A}. How many distinct superkeys does R have (every superset of {A} drawn from {A,B,C})?

A. 4
B. 1
C. 3
D. 2

<details><summary>Answer</summary>

**A — 4.** Supersets of `{A}`: `{A}, {A,B}, {A,C}, {A,B,C}` = 4 superkeys.

</details>

**14.** A normalized 3-table JOIN costs 150 ms/query, run 10,000 times/day (1,500,000 ms = 25 min/day total). After denormalizing into 1 table (20 ms/query), daily cost becomes `10,000 × 20 ms = 200,000 ms ≈ 3.33 min`. How much daily query time is saved?

A. ≈21.7 minutes
B. ≈25 minutes
C. ≈3.3 minutes
D. 0 minutes

<details><summary>Answer</summary>

**A — ≈21.7 minutes.** `25 min − 3.33 min ≈ 21.67 min` saved per day — the classic normalization-vs-performance trade-off, quantified.

</details>

---

## Module 4: SQL — Data Definition and Manipulation

**15.** A table has 10,000 rows. A `DELETE ... WHERE` clause matches 15% of them. How many rows are deleted, and how many remain?

A. 1,500 deleted; 8,500 remain
B. 8,500 deleted; 1,500 remain
C. 10,000 deleted; 0 remain
D. 1,500 deleted; 10,000 remain

<details><summary>Answer</summary>

**A.** `10,000 × 0.15 = 1,500` deleted; `10,000 − 1,500 = 8,500` remain.

</details>

**16.** A `UNIQUE` constraint exists on column X. A batch `INSERT` of 5 new rows has 2 rows with X values that already exist in the table. How many inserts succeed, and how many fail?

A. 3 succeed; 2 fail
B. 5 succeed; 0 fail
C. 0 succeed; 5 fail
D. 2 succeed; 3 fail

<details><summary>Answer</summary>

**A.** The 2 duplicate-X rows violate the UNIQUE constraint and fail; the other 3 succeed.

</details>

**17.** A `CHECK (age >= 18 AND age <= 65)` constraint exists. A batch insert of 20 rows has: 5 rows with age<18, 3 rows with age>65, 12 valid rows. How many rows are rejected?

A. 8
B. 5
C. 3
D. 12

<details><summary>Answer</summary>

**A — 8.** `5 + 3 = 8` rows violate the CHECK constraint and are rejected; 12 succeed.

*Coverage note: DDL syntax (CREATE/ALTER/DROP) and the mechanics of DML statements are largely syntactic, not numerical — this module's calculable content is the row-level impact of constraints, as above.*

</details>

---

## Module 5: SQL — Querying

**18.** Table A (100 rows) INNER JOINs Table B (200 rows) on a foreign key where every A row matches exactly 2 B rows on average. How many rows does the join produce?

A. 200
B. 300
C. 100
D. 20,000

<details><summary>Answer</summary>

**A — 200.** `100 × 2 = 200` matched rows.

</details>

**19.** Table A has 100 rows: 80 have exactly 1 match in B, 20 have no match. How many rows does `LEFT JOIN` produce?

A. 100
B. 80
C. 180
D. 20

<details><summary>Answer</summary>

**A — 100.** 80 matched rows + 20 NULL-padded unmatched rows (each unmatched A row still yields exactly 1 result row) `= 100`.

</details>

**20.** Table A has 15 rows, Table B has 8 rows. How many rows does `CROSS JOIN` produce?

A. 120
B. 23
C. 15
D. 8

<details><summary>Answer</summary>

**A — 120.** `15 × 8 = 120` (Cartesian product).

</details>

**21.** A Sales table has 500 rows across 25 regions (avg. 20 rows/region). `GROUP BY region HAVING COUNT(*) > 22` — if exactly 4 regions exceed 22 rows, how many result rows does the query return?

A. 4
B. 25
C. 500
D. 21

<details><summary>Answer</summary>

**A — 4.** The `HAVING` filter keeps only the groups (regions) satisfying the condition — exactly 4 of them.

</details>

**22.** An Employee table has 50 rows with a self-referencing ManagerID: 45 employees have a non-null manager, 5 are top-level (null ManagerID). A self-join `Employee e JOIN Employee m ON e.ManagerID = m.EmployeeID` returns how many rows?

A. 45
B. 50
C. 5
D. 2,025

<details><summary>Answer</summary>

**A — 45.** An inner self-join excludes the 5 rows with NULL ManagerID (no match possible); only the 45 with a valid manager produce a joined row.

</details>

**23.** A department's 10 employees have salaries: 30k, 32k, 35k, 40k, 45k, 50k, 55k, 60k, 70k, 80k (sum=497k, avg=49.7k). How many employees have `salary > avg(salary)` (a correlated subquery pattern)?

A. 5
B. 6
C. 4
D. 10

<details><summary>Answer</summary>

**A — 5.** Salaries above 49.7k: 50k, 55k, 60k, 70k, 80k — 5 employees.

</details>

**24.** Query1 returns 50 rows, Query2 returns 40 rows, with 15 rows common to both. How many rows does `UNION` return, versus `UNION ALL`?

A. UNION=75; UNION ALL=90
B. UNION=90; UNION ALL=75
C. UNION=75; UNION ALL=75
D. UNION=65; UNION ALL=90

<details><summary>Answer</summary>

**A.** `UNION` deduplicates: `50+40−15 = 75`. `UNION ALL` keeps duplicates: `50+40 = 90`.

</details>

**25.** Using the same Query1 (50 rows)/Query2 (40 rows)/15-common data, how many rows does `INTERSECT` return, and how many does `Query1 EXCEPT Query2` return?

A. INTERSECT=15; EXCEPT=35
B. INTERSECT=35; EXCEPT=15
C. INTERSECT=15; EXCEPT=15
D. INTERSECT=25; EXCEPT=35

<details><summary>Answer</summary>

**A.** `INTERSECT` = the 15 common rows. `EXCEPT` (Query1 minus Query2) `= 50 − 15 = 35` rows unique to Query1.

</details>

**26.** 6 rows have scores `90, 85, 85, 80, 80, 80` (descending). What rank does the FIRST row with score=80 receive under `RANK()`, versus under `DENSE_RANK()`?

A. RANK=4; DENSE_RANK=3
B. RANK=3; DENSE_RANK=3
C. RANK=4; DENSE_RANK=4
D. RANK=3; DENSE_RANK=4

<details><summary>Answer</summary>

**A.** `RANK()`: 90→1, 85→2, 85→2, 80→**4** (skips 3, since 3 rows rank above it). `DENSE_RANK()`: 90→1, 85→2, 85→2, 80→**3** (no gaps).

</details>

**27.** A table has 100 rows evenly split across 10 departments (10 each). Using `ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC)`, what is the maximum value `ROW_NUMBER()` takes within any single partition?

A. 10
B. 100
C. 1
D. 5

<details><summary>Answer</summary>

**A — 10.** Each partition (department) has 10 rows, numbered 1 through 10 within that partition.

</details>

---

## Module 6: Indexing and Query Optimization

**28.** A B+-tree index has fanout (order) = 100, over a table of 1,000,000 records. Approximately what is the tree's height (`log₁₀₀(N)`)?

A. 3
B. 4
C. 2
D. 6

<details><summary>Answer</summary>

**A — 3.** `log₁₀₀(1,000,000) = log(10⁶)/log(10²) = 6/2 = 3`.

</details>

**29.** A table has 1,000,000 rows at 100 rows/block (10,000 blocks total). A full table scan reads all 10,000 blocks; an index scan (height 3, from MCQ 28) for a single matching row reads `3 index blocks + 1 data block = 4` blocks. What is the index scan's speedup factor over the full scan?

A. 2,500×
B. 3,333×
C. 10,000×
D. 4×

<details><summary>Answer</summary>

**A — 2,500×.** `10,000 / 4 = 2,500`.

</details>

**30.** A range query matches 500 of 1,000,000 rows. Clustered (sequential) storage at 100 rows/block needs `⌈500/100⌉ = 5` contiguous block reads. Non-clustered (scattered rows, 1 block read per row worst case) needs 500 block reads. What is the ratio of non-clustered to clustered block reads?

A. 100×
B. 500×
C. 5×
D. 10×

<details><summary>Answer</summary>

**A — 100×.** `500 / 5 = 100`.

</details>

**31.** With the B+-tree height from MCQ 28 (3 levels), and each index-block read costing 5 ms, what is the total index-traversal time for one lookup?

A. 15 ms
B. 5 ms
C. 20 ms
D. 3 ms

<details><summary>Answer</summary>

**A — 15 ms.** `3 levels × 5 ms/level = 15 ms` to traverse the B+-tree before reaching the data block.

</details>

---

## Module 7: Transactions and ACID Properties

**32.** A schedule's precedence graph has edges T1→T2, T2→T3, T3→T1 (a cycle). Is this schedule conflict-serializable?

A. No — the precedence graph has a cycle (T1→T2→T3→T1)
B. Yes, since there are only 3 transactions
C. Yes, if operations are reordered
D. Cannot be determined

<details><summary>Answer</summary>

**A.** A schedule is conflict-serializable **iff** its precedence graph is acyclic. A cycle here means no equivalent serial order exists.

</details>

**33.** For transactions T1, T2, T3 with NO conflicting operations between any pair (0 edges in the precedence graph), how many of the `3! = 6` possible serial orderings are valid equivalents of this schedule?

A. 6
B. 1
C. 3
D. 0

<details><summary>Answer</summary>

**A — 6.** With no ordering constraints at all, every one of the 6 possible serial orders is a valid equivalent.

</details>

**34.** A transaction performs 50 write operations; each log record (before/after images) is 64 bytes. What is the total log size for this transaction?

A. 3.2 KB
B. 6.4 KB
C. 1.6 KB
D. 50 KB

<details><summary>Answer</summary>

**A — 3.2 KB.** `50 × 64 bytes = 3,200 bytes = 3.2 KB`.

*Coverage note: the ACID property definitions themselves (atomicity, consistency, isolation, durability) are conceptual — the module's calculable content lies in schedule/log analysis, as above.*

</details>

---

## Module 8: Concurrency Control

**35.** A transaction's lock sequence is: `Lock(A), Lock(B), Lock(C), Unlock(A), Lock(D), Unlock(B), Unlock(C), Unlock(D)`. Does this follow two-phase locking (2PL)?

A. No — Lock(D) occurs after Unlock(A), violating the rule that no new lock may be acquired once shrinking begins
B. Yes, it follows 2PL
C. Yes, since all locks are eventually released
D. Cannot be determined

<details><summary>Answer</summary>

**A.** 2PL requires all lock acquisitions (growing phase) to finish before any release (shrinking phase) begins. Here, `Lock(D)` happens *after* `Unlock(A)` — a lock acquired during the shrinking phase, which violates 2PL.

</details>

**36.** A wait-for graph shows T1 waits for T2, T2 waits for T3, T3 waits for T1. How many transactions are in this deadlock cycle?

A. 3
B. 2
C. 1
D. 4

<details><summary>Answer</summary>

**A — 3.** T1, T2, and T3 form a complete cycle.

</details>

**37.** Transaction T has timestamp TS(T)=50. Data item X has W-timestamp(X)=60. T attempts to read X under basic timestamp ordering. What happens?

A. T is rejected/rolled back, since TS(T)=50 < W-timestamp(X)=60
B. T proceeds normally
C. X is rolled back instead
D. Both proceed concurrently

<details><summary>Answer</summary>

**A.** Basic timestamp ordering rejects a read when `TS(T) < W-timestamp(X)` — T would be reading a value that is "from its own future" relative to its timestamp, violating serializability order.

</details>

**38.** Under optimistic concurrency control, T's read phase spans timestamps [10,20]. Transaction T' committed with a write phase [15,18] that overlaps T's read phase and modified a data item T had read. Does T pass validation?

A. No — T fails validation and must abort/retry
B. Yes — no conflict exists
C. No — T' is aborted instead
D. Both commit successfully

<details><summary>Answer</summary>

**A.** T' wrote (during [15,18]) a data item T read, and that write happened *during* T's active read window [10,20] — exactly the conflict OCC's validation phase is designed to catch. T fails validation.

</details>

**39.** Under `READ COMMITTED` isolation, a transaction reads the same row twice; between the two reads, another transaction updates and commits that row. Which classic anomaly occurs, and how many times?

A. 1 occurrence — a non-repeatable read (dirty reads are prevented by READ COMMITTED; phantom read doesn't apply here)
B. 0 occurrences
C. 2 occurrences
D. 3 occurrences

<details><summary>Answer</summary>

**A.** READ COMMITTED never reads uncommitted data (no dirty read), but it does **not** guard against another transaction's committed change between two reads within the same transaction — that's exactly 1 non-repeatable read.

</details>

**40.** 5 transactions simultaneously request a Shared (S) lock on an item (no X lock currently held); a 6th simultaneously requests an Exclusive (X) lock on the same item. How many of these 6 requests are granted immediately?

A. 5 granted; 1 waits
B. 6 granted; 0 wait
C. 1 granted; 5 wait
D. 0 granted; 6 wait

<details><summary>Answer</summary>

**A.** S-locks are mutually compatible — all 5 are granted immediately. The X-lock request is incompatible with existing S-locks and must wait.

</details>

**41.** A system processes 10,000 transactions/sec, each acquiring 4 locks on average, at 0.5 μs per lock acquire+release. What percentage of 1 second is consumed by locking overhead?

A. 2%
B. 0.2%
C. 20%
D. 0.02%

<details><summary>Answer</summary>

**A — 2%.** `10,000 × 4 × 0.5 μs = 20,000 μs = 20 ms = 2%` of 1 second.

</details>

**42.** Under MVCC, a data item has been updated 20 times. 3 long-running readers are each still referencing a version from before the most recent 5 updates. What is the minimum number of versions the system must retain to serve all active readers plus the current version?

A. 5
B. 20
C. 3
D. 1

<details><summary>Answer</summary>

**A — 5.** The oldest active reader needs the version from 5 updates ago; only the last 5 versions (covering that reader through the current version) need to be kept — earlier versions (1 through 15) can be garbage-collected.

</details>

---

## Module 9: Recovery and Reliability

**43.** At a crash, the log shows: T1 (committed before checkpoint), T2 (started before checkpoint, committed after), T3 (started after checkpoint, not committed), T4 (started before checkpoint, not committed). Using standard checkpoint-based recovery, how many transactions need REDO, and how many need UNDO?

A. REDO=1 (T2); UNDO=2 (T3, T4)
B. REDO=2; UNDO=1
C. REDO=0; UNDO=3
D. REDO=3; UNDO=0

<details><summary>Answer</summary>

**A.** T1 is fully resolved before the checkpoint (no action needed). T2 committed after the checkpoint → REDO. T3 and T4 never committed → UNDO.

</details>

**44.** A checkpoint occurs every 1,000 transactions. A crash occurs while transaction #2,347 is executing. How many transactions (since the last checkpoint) must be examined during recovery?

A. 347
B. 2,347
C. 300
D. 2,000

<details><summary>Answer</summary>

**A — 347.** Last checkpoint was at transaction #2,000 (`⌊2347/1000⌋ × 1000`). Transactions #2,001 through #2,347 `= 347` transactions must be examined.

</details>

**45.** A system generates 500 log records/sec, averaging 80 bytes each. What is the total log volume over 24 hours?

A. ≈3.46 GB
B. ≈34.6 GB
C. ≈346 MB
D. ≈1 GB

<details><summary>Answer</summary>

**A — ≈3.46 GB.** `500 × 80 bytes/sec × 86,400 sec = 3,456,000,000 bytes ≈ 3.46 GB`.

*Coverage note: shadow paging and general backup/restore strategy choices are described conceptually in the syllabus — this module's calculable content is log/checkpoint volume and scope, as above.*

</details>

---

## Module 10: Beyond Relational Databases

**46.** A distributed transaction has 1 coordinator and 4 participants, using standard 2-Phase Commit (Phase 1: prepare+vote; Phase 2: commit/abort+ack — 2 messages per participant per phase). How many total messages are exchanged?

A. 16
B. 8
C. 4
D. 20

<details><summary>Answer</summary>

**A — 16.** `4 participants × (2 messages/phase × 2 phases) = 4 × 4 = 16`.

</details>

**47.** A document database shards 10,000,000 documents evenly across 20 shards. How many documents does each shard hold on average?

A. 500,000
B. 10,000
C. 20
D. 50,000

<details><summary>Answer</summary>

**A — 500,000.** `10,000,000 / 20 = 500,000`.

*Coverage note: the CAP theorem's qualitative trade-offs and the SQL-vs-NoSQL decision criteria are covered conceptually here (and numerically, via availability/quorum math, in the Distributed Systems and Data Engineering question banks) — this module stays light to avoid duplicating that ground.*

</details>

---

## Module 11: Database Design and Real-World Application

**48.** Designing a library schema: entities Book, Author, Member, and a Loan associative entity (carrying loan_date/return_date, so it's its own table) connecting Book and Member, plus a plain many-to-many Book–Author junction table (no extra attributes). How many tables result in total?

A. 5
B. 4
C. 3
D. 6

<details><summary>Answer</summary>

**A — 5.** `Book, Author, Member, Loan, Book_Author` = 5 tables.

</details>

**49.** A vulnerable query `SELECT * FROM users WHERE username='$input' AND password='$pass'` is attacked with `' OR '1'='1`, making the WHERE clause always true. If the `users` table has 10,000 rows, how many rows does the injected query return (versus the intended ≤1)?

A. 10,000 rows
B. 1 row
C. 0 rows
D. 100 rows

<details><summary>Answer</summary>

**A — 10,000.** The always-true condition matches every row in the table, bypassing authentication entirely — versus the intended behavior of matching at most 1 row (the correct user).

*Coverage note: the judgment calls involved in designing a schema for a given real-world scenario are inherently open-ended/conceptual — the module's calculable content is the resulting table/row-impact counts, as above.*

</details>
