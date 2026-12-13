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

**A — 3 hours.** This is a simple sequential-scheduling calculation: when tasks run one after another (not in parallel), the total time needed is just the sum of each task's duration.

Formula: `Total time = number of tasks × time per task`

Step 1 → Step 2 → Result:
- Step 1: `12 databases × 15 min/backup = 180 min`
- Step 2: `180 min ÷ 60 = 3 hours`

**Final answer: 3 hours.**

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

**A — 300.** In a many-to-many (M:N) relationship, the relationship table must hold one row per actual association between the two entities, not one row per entity instance — so its row count scales with the average fan-out, not just the entity counts.

Formula: `Relationship rows = (instances of A) × (avg B instances related to each A)`

Step 1 → Result:
- Step 1: `100 (A instances) × 3 (avg B per A) = 300`

**Final answer: 300 rows.**

</details>

**3.** A strong entity "Department" has 20 instances; each has an average of 4 dependent weak entities. How many total weak-entity instances exist?

A. 80
B. 20
C. 4
D. 100

<details><summary>Answer</summary>

**A — 80.** A weak entity has no independent key of its own and exists only in a 1:N dependency on its owning strong entity, so its total instance count is the sum of dependents across every owner — here that sum reduces to a simple multiplication since the average is uniform.

Formula: `Total weak instances = (strong-entity instances) × (avg dependents per strong instance)`

Step 1 → Result:
- Step 1: `20 departments × 4 dependents/department = 80`

**Final answer: 80 weak-entity instances.**

</details>

**4.** An ER diagram has 5 entities, 3 many-to-many relationships, and 2 one-to-many relationships. When mapped to relational schema (M:N relationships each need their own table; 1:N relationships merge into the "many" side's table, adding no table), how many tables result in total?

A. 8
B. 10
C. 5
D. 7

<details><summary>Answer</summary>

**A — 8.** When mapping an ER diagram to relational tables: every entity becomes its own table; every M:N relationship needs its own separate table (because neither side's table can hold a multi-valued foreign key); but a 1:N relationship is absorbed as a foreign key into the "many" side's existing table, adding no new table.

Formula: `Total tables = (entity tables) + (M:N relationship tables) + (1:N relationship tables, always 0)`

| Component | Count | Contributes tables? |
|---|---|---|
| Entities | 5 | 5 (one each) |
| M:N relationships | 3 | 3 (own table each) |
| 1:N relationships | 2 | 0 (merged into "many" side) |
| **Total** | | **8** |

**Final answer: 8 tables.**

</details>

---

## Module 3: Relational Model and Normalization

**5.** R(A,B,C,D) has FDs: A→B, B→C, C→D. What is the closure `{A}⁺`, and how many candidate keys does R have?

A. {A,B,C,D} (all attributes); 1 candidate key
B. {A,B}; 2 candidate keys
C. {A,B,C}; 1 candidate key
D. {A}; 4 candidate keys

<details><summary>Answer</summary>

**A.** The attribute closure `{X}⁺` is the full set of attributes functionally determined by X, computed by repeatedly applying FDs until no new attribute can be added. If a closure reaches *all* attributes of R, that starting set is a (super)key.

Formula: `{X}⁺ = X, then repeatedly add Y whenever some Z⊆{X}⁺ has Z→Y`

| Step | FD applied | Closure so far |
|---|---|---|
| 0 | start | {A} |
| 1 | A→B | {A,B} |
| 2 | B→C | {A,B,C} |
| 3 | C→D | {A,B,C,D} |

Closure = {A,B,C,D} = all attributes of R, so {A} is a candidate key — and since no proper subset of {A} exists, it is the only candidate key.

**Final answer: {A}⁺ = {A,B,C,D}; 1 candidate key.**

</details>

**6.** R(A,B,C,D,E) has FDs: AB→C, C→D, D→E. What is `{A,B}⁺`?

A. {A,B,C,D,E} (all attributes)
B. {A,B,C}
C. {A,B,C,D}
D. {A,B}

<details><summary>Answer</summary>

**A.** As before, the closure of a set X is built by iteratively applying FDs whose left side is already covered, until it stabilizes; reaching every attribute of R confirms X is a key.

Formula: `{X}⁺ = X, then repeatedly add Y whenever some Z⊆{X}⁺ has Z→Y`

| Step | FD applied | Closure so far |
|---|---|---|
| 0 | start | {A,B} |
| 1 | AB→C | {A,B,C} |
| 2 | C→D | {A,B,C,D} |
| 3 | D→E | {A,B,C,D,E} |

Closure = {A,B,C,D,E} = all attributes, so {A,B} is a candidate key.

**Final answer: {A,B}⁺ = {A,B,C,D,E} (all attributes).**

</details>

**7.** R(StudID, CourseID, StudName, CourseName), key = (StudID, CourseID). FDs: StudID→StudName, CourseID→CourseName. How many 2NF-violating partial dependencies exist?

A. 2
B. 1
C. 0
D. 3

<details><summary>Answer</summary>

**A — 2.** 2NF requires that every non-key attribute depend on the *whole* composite key, not just part of it. A dependency whose determinant is a proper subset of the key is a "partial dependency" and violates 2NF.

Formula: `Partial dependency ⇔ determinant ⊂ composite key (proper subset) AND determinant → non-key attribute`

| FD | Determinant | Part of key {StudID, CourseID}? | Violation? |
|---|---|---|---|
| StudID→StudName | StudID | Yes, proper subset | Partial dependency |
| CourseID→CourseName | CourseID | Yes, proper subset | Partial dependency |

**Final answer: 2 partial dependencies (2NF violations).**

</details>

**8.** R(EmpID, DeptID, DeptName), key = EmpID. FDs: EmpID→DeptID, DeptID→DeptName. How many transitive dependencies violate 3NF?

A. 1
B. 0
C. 2
D. 3

<details><summary>Answer</summary>

**A — 1.** 3NF forbids transitive dependencies: a non-key attribute determined only indirectly, through another non-key attribute, rather than directly by the key.

Formula: `Transitive dependency ⇔ Key→X→Y, where X is non-key and X does not→Key`

| Step | Dependency chain | Non-key intermediate | Violation? |
|---|---|---|---|
| 1 | EmpID→DeptID | — (DeptID is non-key but directly keyed) | not itself a violation |
| 2 | DeptID→DeptName | DeptID | makes EmpID→DeptName transitive |

**Final answer: 1 transitive dependency (EmpID→DeptID→DeptName), violating 3NF.**

</details>

**9.** R(A,B,C), key={A}, FDs: A→B, B→C. For the FD B→C, is B a superkey, and how many tables result from BCNF decomposition?

A. B is not a superkey (B⁺={B,C} ≠ all attributes); decomposition yields 2 tables
B. B is a superkey; decomposition yields 1 table
C. B is not a superkey; decomposition yields 3 tables
D. B is a superkey; decomposition yields 2 tables

<details><summary>Answer</summary>

**A.** BCNF requires every FD's left side to be a superkey. To check, compute the closure of the determinant (B) and see whether it covers all of R's attributes.

Formula: `X→Y violates BCNF ⇔ {X}⁺ ≠ all attributes of R (X is not a superkey)`

| Step | FD applied | Closure of {B} |
|---|---|---|
| 0 | start | {B} |
| 1 | B→C | {B,C} |

`{B}⁺ = {B,C}`, missing A, so B is **not** a superkey — B→C violates BCNF. Decomposing on this FD splits R(A,B,C) into R1(B,C) (the FD's closure) and R2(A,B) (the key plus the determinant).

**Final answer: B is not a superkey; BCNF decomposition yields 2 tables — R1(B,C) and R2(A,B).**

</details>

**10.** 1,000 employees across 20 departments (avg. 50/dept) each store a repeated "DeptName" string in an unnormalized table. After normalizing (extracting a separate Department table), how many stored DeptName instances exist, and what is the redundancy-reduction factor versus the original 1,000?

A. 20 stored instances; 50× reduction
B. 1,000 stored instances; no reduction
C. 50 stored instances; 20× reduction
D. 500 stored instances; 2× reduction

<details><summary>Answer</summary>

**A.** Normalization's core benefit is eliminating redundant storage of repeated data: instead of every row carrying its own copy of a value that's really a property of a related entity, that value is stored exactly once in a separate table and referenced by a key.

Formula: `Reduction factor = (instances before normalization) / (instances after normalization)`

| State | Stored DeptName instances |
|---|---|
| Before (unnormalized) | 1,000 (one per employee) |
| After (separate Department table) | 20 (one per department) |

Reduction factor `= 1,000 / 20 = 50×`.

**Final answer: 20 stored instances; 50× reduction.**

</details>

**11.** Given only the FD B→C, is decomposing R(A,B,C) into R1(A,B) and R2(B,C) guaranteed to be a lossless-join decomposition?

A. Yes — since R1∩R2={B} and B→C (which covers R2), the lossless-join test is satisfied
B. No — A→B would be needed instead
C. No — lossless decomposition of 3 attributes is never possible
D. Yes, but only if C→B also holds

<details><summary>Answer</summary>

**A.** A decomposition of R into R1 and R2 is lossless-join only if the common attributes functionally determine one of the two pieces entirely — otherwise rejoining R1 and R2 can produce spurious rows not in the original relation.

Formula: `Decomposition is lossless ⇔ (R1∩R2) → R1 OR (R1∩R2) → R2`

| Quantity | Value |
|---|---|
| R1 ∩ R2 | {B} |
| Given FD | B→C |
| Does {B} determine R2={B,C}? | Yes — B→C covers all of R2 |

Since `(R1∩R2)→R2` holds, the test is satisfied.

**Final answer: Yes — lossless-join, because R1∩R2={B} and B→C covers R2.**

</details>

**12.** R(A,B,C,D) has FDs: A→B, A→C, A→D, AB→C, AC→D. After finding a minimal cover (removing redundant FDs), how many FDs remain?

A. 3
B. 5
C. 2
D. 4

<details><summary>Answer</summary>

**A — 3.** A minimal cover removes FDs that are logically implied by the others (redundant), so no FD can be dropped without changing the closure. An FD is redundant if its determinant already implies its right side through other FDs in the set.

Formula: `FD is redundant ⇔ removing it leaves the closure of the FD set unchanged`

| FD | Redundant? | Reason |
|---|---|---|
| A→B | No | needed to derive B |
| A→C | No | needed to derive C |
| A→D | No | needed to derive D |
| AB→C | Yes | A alone already implies C (A→C) |
| AC→D | Yes | A alone already implies D (A→D) |

Minimal cover = `{A→B, A→C, A→D}`.

**Final answer: 3 FDs remain.**

</details>

**13.** R(A,B,C) has sole candidate key {A}. How many distinct superkeys does R have (every superset of {A} drawn from {A,B,C})?

A. 4
B. 1
C. 3
D. 2

<details><summary>Answer</summary>

**A — 4.** A superkey is any set of attributes that includes a candidate key as a subset — because adding extra attributes to a key never destroys its uniqueness property. So the count of superkeys equals the number of supersets of the candidate key, drawn from all attributes.

Formula: `Number of superkeys = 2^(n − k)`, where n = total attributes, k = size of the candidate key (here n=3, k=1, so 2²=4)

| Superset of {A} | Is it a superkey? |
|---|---|
| {A} | Yes |
| {A,B} | Yes |
| {A,C} | Yes |
| {A,B,C} | Yes |

**Final answer: 4 superkeys.**

</details>

**14.** A normalized 3-table JOIN costs 150 ms/query, run 10,000 times/day (1,500,000 ms = 25 min/day total). After denormalizing into 1 table (20 ms/query), daily cost becomes `10,000 × 20 ms = 200,000 ms ≈ 3.33 min`. How much daily query time is saved?

A. ≈21.7 minutes
B. ≈25 minutes
C. ≈3.3 minutes
D. 0 minutes

<details><summary>Answer</summary>

**A — ≈21.7 minutes.** This question quantifies the classic normalization-vs-performance trade-off: normalized schemas avoid redundancy but need multi-table JOINs, which cost more per query than a single denormalized table — the savings from denormalizing scale with query volume.

Formula: `Daily time saved = (queries/day × normalized ms/query) − (queries/day × denormalized ms/query)`

| Design | ms/query | Queries/day | Daily time |
|---|---|---|---|
| Normalized (3-table JOIN) | 150 ms | 10,000 | 1,500,000 ms ≈ 25.00 min |
| Denormalized (1 table) | 20 ms | 10,000 | 200,000 ms ≈ 3.33 min |

Time saved `= 25.00 − 3.33 ≈ 21.67 min`.

**Final answer: ≈21.7 minutes saved per day.**

</details>

---

## Module 4: SQL — Data Definition and Manipulation

**15.** A table has 10,000 rows. A `DELETE ... WHERE` clause matches 15% of them. How many rows are deleted, and how many remain?

A. 1,500 deleted; 8,500 remain
B. 8,500 deleted; 1,500 remain
C. 10,000 deleted; 0 remain
D. 1,500 deleted; 10,000 remain

<details><summary>Answer</summary>

**A.** A `DELETE ... WHERE` removes exactly the rows matching the predicate; the fraction matched determines how many rows are removed versus retained.

Formula: `Rows deleted = total rows × match fraction`; `Rows remaining = total rows − rows deleted`

Step 1 → Step 2 → Result:
- Step 1: `10,000 × 0.15 = 1,500` deleted
- Step 2: `10,000 − 1,500 = 8,500` remain

**Final answer: 1,500 deleted; 8,500 remain.**

</details>

**16.** A `UNIQUE` constraint exists on column X. A batch `INSERT` of 5 new rows has 2 rows with X values that already exist in the table. How many inserts succeed, and how many fail?

A. 3 succeed; 2 fail
B. 5 succeed; 0 fail
C. 0 succeed; 5 fail
D. 2 succeed; 3 fail

<details><summary>Answer</summary>

**A.** A `UNIQUE` constraint rejects any row whose value for the constrained column already exists elsewhere in the table; rows satisfying uniqueness insert normally, while duplicates fail independently of each other.

Formula: `Rows failed = rows with duplicate X`; `Rows succeeded = batch size − rows failed`

Step 1 → Step 2 → Result:
- Step 1: `2` rows duplicate an existing X value → fail
- Step 2: `5 − 2 = 3` rows succeed

**Final answer: 3 succeed; 2 fail.**

</details>

**17.** A `CHECK (age >= 18 AND age <= 65)` constraint exists. A batch insert of 20 rows has: 5 rows with age<18, 3 rows with age>65, 12 valid rows. How many rows are rejected?

A. 8
B. 5
C. 3
D. 12

<details><summary>Answer</summary>

**A — 8.** A `CHECK` constraint rejects any row that fails its boolean condition; here the condition has two ways to fail (too low or too high), so the rejected count is the sum of both violation groups.

Formula: `Rows rejected = (rows below range) + (rows above range)`

| Violation type | Row count |
|---|---|
| age < 18 | 5 |
| age > 65 | 3 |
| **Total rejected** | **8** |
| Valid (12 − 0, i.e. remaining) | 12 |

**Final answer: 8 rows rejected; 12 rows succeed.**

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

**A — 200.** An `INNER JOIN` produces one output row for every matching pair between the two tables; when each left-side row matches multiple right-side rows on average, the output row count scales by that average fan-out, not by either table's size alone.

Formula: `Joined rows = (rows in A) × (avg matches per A row in B)`

Step 1 → Result:
- Step 1: `100 × 2 = 200`

**Final answer: 200 rows.**

</details>

**19.** Table A has 100 rows: 80 have exactly 1 match in B, 20 have no match. How many rows does `LEFT JOIN` produce?

A. 100
B. 80
C. 180
D. 20

<details><summary>Answer</summary>

**A — 100.** A `LEFT JOIN` preserves every row of the left table regardless of whether it matches: matched rows join normally, while unmatched rows still appear exactly once, padded with NULLs for the right table's columns.

Formula: `Left join rows = (matched A rows × matches each) + (unmatched A rows × 1)`

| Row group | Count | Rows produced |
|---|---|---|
| Matched (1 match each) | 80 | 80 |
| Unmatched (NULL-padded) | 20 | 20 |
| **Total** | 100 | **100** |

**Final answer: 100 rows.**

</details>

**20.** Table A has 15 rows, Table B has 8 rows. How many rows does `CROSS JOIN` produce?

A. 120
B. 23
C. 15
D. 8

<details><summary>Answer</summary>

**A — 120.** A `CROSS JOIN` pairs every row of one table with every row of the other, with no join condition — its output size is the full Cartesian product of the two row counts.

Formula: `Cross join rows = (rows in A) × (rows in B)`

Step 1 → Result:
- Step 1: `15 × 8 = 120`

**Final answer: 120 rows.**

</details>

**21.** A Sales table has 500 rows across 25 regions (avg. 20 rows/region). `GROUP BY region HAVING COUNT(*) > 22` — if exactly 4 regions exceed 22 rows, how many result rows does the query return?

A. 4
B. 25
C. 500
D. 21

<details><summary>Answer</summary>

**A — 4.** `GROUP BY` collapses rows into one group per distinct value (here, per region), and `HAVING` then filters those *groups* by an aggregate condition — unlike `WHERE`, which filters rows before grouping. The output row count equals the number of groups passing the `HAVING` test, regardless of the original row or group totals.

Formula: `Result rows = count of groups satisfying the HAVING condition`

| Quantity | Value |
|---|---|
| Total rows | 500 |
| Total groups (regions) | 25 |
| Groups with COUNT(*) > 22 | 4 |

**Final answer: 4 result rows.**

</details>

**22.** An Employee table has 50 rows with a self-referencing ManagerID: 45 employees have a non-null manager, 5 are top-level (null ManagerID). A self-join `Employee e JOIN Employee m ON e.ManagerID = m.EmployeeID` returns how many rows?

A. 45
B. 50
C. 5
D. 2,025

<details><summary>Answer</summary>

**A — 45.** A self-join treats the same table as two logical copies joined on a condition; being an *inner* join, it keeps only rows where the join condition finds a match — rows with a NULL foreign key can never match anything, so they drop out.

Formula: `Inner self-join rows = rows with a non-NULL, matchable ManagerID`

| Employee group | Count | Produces a joined row? |
|---|---|---|
| Non-null ManagerID (matches a manager) | 45 | Yes |
| NULL ManagerID (top-level, no match) | 5 | No |

**Final answer: 45 rows.**

</details>

**23.** A department's 10 employees have salaries: 30k, 32k, 35k, 40k, 45k, 50k, 55k, 60k, 70k, 80k (sum=497k, avg=49.7k). How many employees have `salary > avg(salary)` (a correlated subquery pattern)?

A. 5
B. 6
C. 4
D. 10

<details><summary>Answer</summary>

**A — 5.** A correlated subquery like `salary > (SELECT AVG(salary) ...)` first computes a single aggregate value (the average), then filters individual rows against that fixed value — so the count depends on how many values fall above the computed mean.

Formula: `avg(salary) = Σ(salaries) / n`, then count rows where `salary > avg`

| Salary | Above avg (49.7k)? |
|---|---|
| 30k | No |
| 32k | No |
| 35k | No |
| 40k | No |
| 45k | No |
| 50k | Yes |
| 55k | Yes |
| 60k | Yes |
| 70k | Yes |
| 80k | Yes |

Sum = 497k, avg = 497k/10 = 49.7k; 5 salaries exceed it.

**Final answer: 5 employees.**

</details>

**24.** Query1 returns 50 rows, Query2 returns 40 rows, with 15 rows common to both. How many rows does `UNION` return, versus `UNION ALL`?

A. UNION=75; UNION ALL=90
B. UNION=90; UNION ALL=75
C. UNION=75; UNION ALL=75
D. UNION=65; UNION ALL=90

<details><summary>Answer</summary>

**A.** `UNION` combines two result sets and removes duplicate rows (set semantics), while `UNION ALL` simply concatenates them, keeping every duplicate. The overlap between the two queries only reduces the `UNION` count.

Formula: `UNION = |Q1| + |Q2| − |Q1∩Q2|`; `UNION ALL = |Q1| + |Q2|`

| Operation | Computation | Result |
|---|---|---|
| UNION | 50 + 40 − 15 | 75 |
| UNION ALL | 50 + 40 | 90 |

**Final answer: UNION = 75; UNION ALL = 90.**

</details>

**25.** Using the same Query1 (50 rows)/Query2 (40 rows)/15-common data, how many rows does `INTERSECT` return, and how many does `Query1 EXCEPT Query2` return?

A. INTERSECT=15; EXCEPT=35
B. INTERSECT=35; EXCEPT=15
C. INTERSECT=15; EXCEPT=15
D. INTERSECT=25; EXCEPT=35

<details><summary>Answer</summary>

**A.** `INTERSECT` returns only rows present in *both* result sets (the overlap itself), while `EXCEPT` returns rows from the first set that do **not** appear in the second — i.e., the first set minus the overlap.

Formula: `INTERSECT = |Q1∩Q2|`; `Q1 EXCEPT Q2 = |Q1| − |Q1∩Q2|`

| Operation | Computation | Result |
|---|---|---|
| INTERSECT | common rows | 15 |
| Q1 EXCEPT Q2 | 50 − 15 | 35 |

**Final answer: INTERSECT = 15; EXCEPT = 35.**

</details>

**26.** 6 rows have scores `90, 85, 85, 80, 80, 80` (descending). What rank does the FIRST row with score=80 receive under `RANK()`, versus under `DENSE_RANK()`?

A. RANK=4; DENSE_RANK=3
B. RANK=3; DENSE_RANK=3
C. RANK=4; DENSE_RANK=4
D. RANK=3; DENSE_RANK=4

<details><summary>Answer</summary>

**A.** Both window functions assign the same rank to ties, but they differ in how they number the *next distinct* value: `RANK()` leaves a gap equal to the number of tied rows above (counting by row position), while `DENSE_RANK()` increments by exactly 1 with no gaps (counting by distinct value).

Formula: `RANK = 1 + (count of rows strictly above in sort order)`; `DENSE_RANK = 1 + (count of distinct values strictly above)`

| Score | RANK() | DENSE_RANK() |
|---|---|---|
| 90 | 1 | 1 |
| 85 | 2 | 2 |
| 85 | 2 | 2 |
| 80 (first) | 4 | 3 |
| 80 | 4 | 3 |
| 80 | 4 | 3 |

**Final answer: RANK = 4; DENSE_RANK = 3 (for the first row with score 80).**

</details>

**27.** A table has 100 rows evenly split across 10 departments (10 each). Using `ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC)`, what is the maximum value `ROW_NUMBER()` takes within any single partition?

A. 10
B. 100
C. 1
D. 5

<details><summary>Answer</summary>

**A — 10.** `PARTITION BY` splits the result set into independent groups, and `ROW_NUMBER()` restarts its count at 1 for each new partition — so the maximum value it reaches equals the size of the largest (here, every) partition, not the total row count.

Formula: `Max ROW_NUMBER() per partition = number of rows in that partition`

Step 1 → Result:
- Step 1: `100 rows ÷ 10 departments = 10 rows per partition`, numbered 1 through 10

**Final answer: 10.**

</details>

---

## Module 6: Indexing and Query Optimization

**28.** A B+-tree index has fanout (order) = 100, over a table of 1,000,000 records. Approximately what is the tree's height (`log₁₀₀(N)`)?

A. 3
B. 4
C. 2
D. 6

<details><summary>Answer</summary>

**A — 3.** A B+-tree's height determines how many node reads (disk I/Os) a lookup needs; it grows logarithmically with the number of records because each level can branch into `fanout` children, so height is the log of N base the fanout.

Formula: `height ≈ log_fanout(N)`

Step 1 → Step 2 → Result:
- Step 1: `log₁₀₀(1,000,000) = log(10⁶) / log(10²)`
- Step 2: `= 6 / 2`
- Result: `= 3`

**Final answer: height ≈ 3.**

</details>

**29.** A table has 1,000,000 rows at 100 rows/block (10,000 blocks total). A full table scan reads all 10,000 blocks; an index scan (height 3, from MCQ 28) for a single matching row reads `3 index blocks + 1 data block = 4` blocks. What is the index scan's speedup factor over the full scan?

A. 2,500×
B. 3,333×
C. 10,000×
D. 4×

<details><summary>Answer</summary>

**A — 2,500×.** An index avoids scanning every block by instead traversing a short tree path straight to the matching record, so its speedup over a full table scan is simply the ratio of blocks each approach must read.

Formula: `Speedup = (blocks read by full scan) / (blocks read by index scan)`

| Access method | Blocks read |
|---|---|
| Full table scan | 10,000 |
| Index scan (3 index blocks + 1 data block) | 4 |

Speedup `= 10,000 / 4 = 2,500`.

**Final answer: 2,500× speedup.**

</details>

**30.** A range query matches 500 of 1,000,000 rows. Clustered (sequential) storage at 100 rows/block needs `⌈500/100⌉ = 5` contiguous block reads. Non-clustered (scattered rows, 1 block read per row worst case) needs 500 block reads. What is the ratio of non-clustered to clustered block reads?

A. 100×
B. 500×
C. 5×
D. 10×

<details><summary>Answer</summary>

**A — 100×.** With clustered storage, matching rows sit physically adjacent on disk, so a range scan reads only a few contiguous blocks; with non-clustered storage, matching rows are scattered, so (worst case) each one costs its own block read — the gap between the two grows with how many rows match.

Formula: `Ratio = (non-clustered block reads) / (clustered block reads)`, where `clustered reads = ⌈matching rows / rows per block⌉`

| Storage type | Block reads |
|---|---|
| Clustered (sequential) | ⌈500/100⌉ = 5 |
| Non-clustered (scattered) | 500 |

Ratio `= 500 / 5 = 100`.

**Final answer: 100× more block reads for non-clustered storage.**

</details>

**31.** With the B+-tree height from MCQ 28 (3 levels), and each index-block read costing 5 ms, what is the total index-traversal time for one lookup?

A. 15 ms
B. 5 ms
C. 20 ms
D. 3 ms

<details><summary>Answer</summary>

**A — 15 ms.** Traversing a B+-tree index means reading one block per level from root to leaf; total traversal time is just the per-block cost multiplied by how many levels (the height) must be visited.

Formula: `Traversal time = tree height × cost per block read`

Step 1 → Result:
- Step 1: `3 levels × 5 ms/level = 15 ms`

**Final answer: 15 ms.**

</details>

---

## Module 7: Transactions and ACID Properties

**32.** A schedule's precedence graph has edges T1→T2, T2→T3, T3→T1 (a cycle). Is this schedule conflict-serializable?

A. No — the precedence graph has a cycle (T1→T2→T3→T1)
B. Yes, since there are only 3 transactions
C. Yes, if operations are reordered
D. Cannot be determined

<details><summary>Answer</summary>

**A.** The precedence graph captures conflicting-operation ordering constraints between transactions: an edge Ti→Tj means Ti must come before Tj in any equivalent serial schedule. A schedule is conflict-serializable **if and only if** this graph is acyclic — a cycle means the constraints contradict each other, so no serial order can satisfy them all.

Formula: `Conflict-serializable ⇔ precedence graph is acyclic`

| Edge | Constraint implied |
|---|---|
| T1→T2 | T1 must precede T2 |
| T2→T3 | T2 must precede T3 |
| T3→T1 | T3 must precede T1 |

These three constraints form a cycle (T1 before T2 before T3 before T1), which is impossible to satisfy in any linear order.

**Final answer: No — the precedence graph has a cycle, so the schedule is not conflict-serializable.**

</details>

**33.** For transactions T1, T2, T3 with NO conflicting operations between any pair (0 edges in the precedence graph), how many of the `3! = 6` possible serial orderings are valid equivalents of this schedule?

A. 6
B. 1
C. 3
D. 0

<details><summary>Answer</summary>

**A — 6.** Conflict-equivalence requires that the relative order of every pair of conflicting operations match between the two schedules. With zero conflicting operations between any pair of transactions, there are no ordering constraints to violate, so any permutation of the transactions is trivially equivalent.

Formula: `Number of valid serial equivalents = n!` when the precedence graph has 0 edges (n = number of transactions)

Step 1 → Result:
- Step 1: `3! = 3 × 2 × 1 = 6`, and with no edges restricting order, all 6 qualify

**Final answer: 6 (all possible serial orderings are valid).**

</details>

**34.** A transaction performs 50 write operations; each log record (before/after images) is 64 bytes. What is the total log size for this transaction?

A. 3.2 KB
B. 6.4 KB
C. 1.6 KB
D. 50 KB

<details><summary>Answer</summary>

**A — 3.2 KB.** Write-ahead logging records one log entry per update operation (capturing before/after images for recovery); total log volume for a transaction scales directly with how many writes it performs and how large each record is.

Formula: `Log size = (number of write operations) × (bytes per log record)`

Step 1 → Step 2 → Result:
- Step 1: `50 writes × 64 bytes/record = 3,200 bytes`
- Step 2: `3,200 bytes ÷ 1,024 ≈ 3.2 KB`

**Final answer: ≈3.2 KB.**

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

**A.** Two-Phase Locking splits a transaction's lifetime into a growing phase (locks only acquired, never released) followed by a shrinking phase (locks only released, never acquired) — once the first unlock happens, no new lock may be taken.

Formula: `2PL holds ⇔ no Lock(x) occurs after the first Unlock(y) in the operation sequence`

| Operation | Phase | Violation? |
|---|---|---|
| Lock(A) | Growing | — |
| Lock(B) | Growing | — |
| Lock(C) | Growing | — |
| Unlock(A) | Shrinking begins | — |
| Lock(D) | Attempted during shrinking | **Violates 2PL** |
| Unlock(B) | Shrinking | — |
| Unlock(C) | Shrinking | — |
| Unlock(D) | Shrinking | — |

**Final answer: No — Lock(D) occurs after Unlock(A), violating 2PL.**

</details>

**36.** A wait-for graph shows T1 waits for T2, T2 waits for T3, T3 waits for T1. How many transactions are in this deadlock cycle?

A. 3
B. 2
C. 1
D. 4

<details><summary>Answer</summary>

**A — 3.** A wait-for graph has an edge Ti→Tj whenever Ti is blocked waiting for a lock held by Tj; a deadlock exists exactly when this graph contains a cycle, and every transaction on that cycle is part of the deadlock (each is blocked waiting for the next, with no way to proceed).

Formula: `Transactions in the deadlock = count of distinct transactions on the cycle`

| Edge | Meaning |
|---|---|
| T1→T2 | T1 waits for T2 |
| T2→T3 | T2 waits for T3 |
| T3→T1 | T3 waits for T1 |

The cycle T1→T2→T3→T1 involves 3 distinct transactions, all mutually blocked.

**Final answer: 3 transactions.**

</details>

**37.** Transaction T has timestamp TS(T)=50. Data item X has W-timestamp(X)=60. T attempts to read X under basic timestamp ordering. What happens?

A. T is rejected/rolled back, since TS(T)=50 < W-timestamp(X)=60
B. T proceeds normally
C. X is rolled back instead
D. Both proceed concurrently

<details><summary>Answer</summary>

**A.** Basic timestamp ordering enforces the serializability order implied by transaction timestamps: a transaction may only read a data item's current version if its own timestamp is at least as new as the version that last wrote it. Otherwise, letting it read would make the schedule inconsistent with timestamp order.

Formula: `Read(X) by T is rejected ⇔ TS(T) < W-timestamp(X)`

| Quantity | Value |
|---|---|
| TS(T) | 50 |
| W-timestamp(X) | 60 |
| Is TS(T) < W-timestamp(X)? | Yes (50 < 60) |

Since T's timestamp is older than the last writer's, T would be reading a value "from the future" relative to its own position — this is rejected.

**Final answer: T is rejected/rolled back (TS(T)=50 < W-timestamp(X)=60).**

</details>

**38.** Under optimistic concurrency control, T's read phase spans timestamps [10,20]. Transaction T' committed with a write phase [15,18] that overlaps T's read phase and modified a data item T had read. Does T pass validation?

A. No — T fails validation and must abort/retry
B. Yes — no conflict exists
C. No — T' is aborted instead
D. Both commit successfully

<details><summary>Answer</summary>

**A.** Optimistic Concurrency Control lets transactions run unsynchronized during a read phase, then checks at validation time whether any concurrently-committed transaction wrote to data this transaction read during that window — if so, the read phase operated on data that changed underneath it, so it must fail validation.

Formula: `T fails validation ⇔ some committed T' write phase overlaps T's read phase AND T' wrote an item T read`

| Transaction | Phase | Interval | Overlaps T's read phase [10,20]? |
|---|---|---|---|
| T | Read phase | [10,20] | — |
| T' | Write phase (committed) | [15,18] | Yes, [15,18] ⊂ [10,20], and it modified an item T read |

**Final answer: No — T fails validation and must abort/retry.**

</details>

**39.** Under `READ COMMITTED` isolation, a transaction reads the same row twice; between the two reads, another transaction updates and commits that row. Which classic anomaly occurs, and how many times?

A. 1 occurrence — a non-repeatable read (dirty reads are prevented by READ COMMITTED; phantom read doesn't apply here)
B. 0 occurrences
C. 2 occurrences
D. 3 occurrences

<details><summary>Answer</summary>

**A.** READ COMMITTED guarantees a transaction never sees uncommitted data from another transaction (preventing dirty reads), but it provides no guarantee that re-reading the same row later in the same transaction returns the same value — if another transaction commits a change in between, that's a non-repeatable read.

Formula: `Non-repeatable read occurs ⇔ same row read twice in one transaction AND a committed update happens in between`

| Event | Outcome |
|---|---|
| Read 1 (original value) | Succeeds, no dirty read |
| Concurrent transaction updates + commits | Allowed under READ COMMITTED |
| Read 2 (changed value) | Differs from Read 1 → 1 non-repeatable read |

**Final answer: 1 occurrence of a non-repeatable read.**

</details>

**40.** 5 transactions simultaneously request a Shared (S) lock on an item (no X lock currently held); a 6th simultaneously requests an Exclusive (X) lock on the same item. How many of these 6 requests are granted immediately?

A. 5 granted; 1 waits
B. 6 granted; 0 wait
C. 1 granted; 5 wait
D. 0 granted; 6 wait

<details><summary>Answer</summary>

**A.** Lock compatibility determines which lock requests can be granted simultaneously: Shared (S) locks are compatible with other S locks (multiple readers can coexist), but an Exclusive (X) lock is incompatible with any other lock, since a writer must have sole access.

Formula: `Grant immediately ⇔ requested lock mode is compatible with all currently held locks`

| Request | Mode | Compatible with existing locks? | Outcome |
|---|---|---|---|
| 5 requests | Shared (S) | Yes — S is compatible with S | Granted immediately |
| 1 request | Exclusive (X) | No — X conflicts with the S locks | Waits |

**Final answer: 5 granted immediately; 1 (the X request) waits.**

</details>

**41.** A system processes 10,000 transactions/sec, each acquiring 4 locks on average, at 0.5 μs per lock acquire+release. What percentage of 1 second is consumed by locking overhead?

A. 2%
B. 0.2%
C. 20%
D. 0.02%

<details><summary>Answer</summary>

**A — 2%.** Total locking overhead accumulates per lock operation across all transactions in the measured interval; dividing that total by the available time (1 second) gives the overhead as a percentage of system capacity consumed purely by lock management.

Formula: `Overhead % = (transactions/sec × locks/transaction × time per lock) / 1 second × 100`

Step 1 → Step 2 → Step 3 → Result:
- Step 1: `10,000 transactions × 4 locks/transaction = 40,000 lock operations/sec`
- Step 2: `40,000 × 0.5 μs = 20,000 μs = 20 ms`
- Step 3: `20 ms / 1,000 ms = 0.02 = 2%`

**Final answer: 2% of 1 second consumed by locking overhead.**

</details>

**42.** Under MVCC, a data item has been updated 20 times. 3 long-running readers are each still referencing a version from before the most recent 5 updates. What is the minimum number of versions the system must retain to serve all active readers plus the current version?

A. 5
B. 20
C. 3
D. 1

<details><summary>Answer</summary>

**A — 5.** MVCC keeps multiple versions of a data item so readers can see a consistent snapshot without blocking writers; a version can only be garbage-collected once no active transaction still needs it — so the system must retain every version from the oldest active reader's snapshot up through the current version.

Formula: `Versions to retain = (updates since the oldest active reader's snapshot) + 1 (for the current version)`

| Version range | Status |
|---|---|
| Updates 1–15 (15 oldest) | No active reader references them — can be garbage-collected |
| Updates 16–20 (last 5, including current) | Needed — oldest reader's snapshot is 5 updates behind |

**Final answer: 5 versions must be retained.**

</details>

---

## Module 9: Recovery and Reliability

**43.** At a crash, the log shows: T1 (committed before checkpoint), T2 (started before checkpoint, committed after), T3 (started after checkpoint, not committed), T4 (started before checkpoint, not committed). Using standard checkpoint-based recovery, how many transactions need REDO, and how many need UNDO?

A. REDO=1 (T2); UNDO=2 (T3, T4)
B. REDO=2; UNDO=1
C. REDO=0; UNDO=3
D. REDO=3; UNDO=0

<details><summary>Answer</summary>

**A.** Checkpoint-based recovery classifies transactions by their commit status relative to the crash: anything fully committed before the checkpoint needs no action (already durable); anything that committed *after* the checkpoint needs its effects reapplied (REDO); anything still uncommitted at crash time must have its partial effects undone (UNDO).

Formula: `REDO: committed after checkpoint` · `UNDO: active (uncommitted) at crash time` · `No action: committed before checkpoint`

| Transaction | Status | Action |
|---|---|---|
| T1 | Committed before checkpoint | None needed |
| T2 | Started before checkpoint, committed after | REDO |
| T3 | Started after checkpoint, not committed | UNDO |
| T4 | Started before checkpoint, not committed | UNDO |

**Final answer: REDO = 1 (T2); UNDO = 2 (T3, T4).**

</details>

**44.** A checkpoint occurs every 1,000 transactions. A crash occurs while transaction #2,347 is executing. How many transactions (since the last checkpoint) must be examined during recovery?

A. 347
B. 2,347
C. 300
D. 2,000

<details><summary>Answer</summary>

**A — 347.** A checkpoint lets recovery skip everything before it (already made durable), so only transactions that started after the most recent checkpoint need to be examined during crash recovery.

Formula: `Transactions to examine = crash transaction number − last checkpoint number`

Step 1 → Step 2 → Result:
- Step 1: last checkpoint `= ⌊2347/1000⌋ × 1000 = 2,000`
- Step 2: transactions #2,001 through #2,347 `= 2,347 − 2,000 = 347`

**Final answer: 347 transactions.**

</details>

**45.** A system generates 500 log records/sec, averaging 80 bytes each. What is the total log volume over 24 hours?

A. ≈3.46 GB
B. ≈34.6 GB
C. ≈346 MB
D. ≈1 GB

<details><summary>Answer</summary>

**A — ≈3.46 GB.** Write-ahead logs grow continuously as transactions execute; total log volume over a period is simply the per-second logging rate multiplied by the number of seconds elapsed, converted to larger storage units.

Formula: `Log volume = records/sec × bytes/record × seconds elapsed`

Step 1 → Step 2 → Step 3 → Result:
- Step 1: `500 records/sec × 80 bytes/record = 40,000 bytes/sec`
- Step 2: `24 hours = 86,400 sec`
- Step 3: `40,000 × 86,400 = 3,456,000,000 bytes`
- Result: `3,456,000,000 / 1,073,741,824 ≈ 3.22 GiB`, or `/ 10⁹ ≈ 3.46 GB` (decimal gigabytes)

**Final answer: ≈3.46 GB over 24 hours.**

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

**A — 16.** Two-Phase Commit coordinates a distributed transaction's atomicity across participants in two rounds: Phase 1 (coordinator asks each participant to prepare; each votes) and Phase 2 (coordinator tells each participant to commit/abort; each acknowledges) — each phase involves 2 messages per participant.

Formula: `Total messages = participants × messages per phase × number of phases`

| Phase | Message exchange | Messages per participant |
|---|---|---|
| Phase 1 (prepare) | coordinator→participant request + participant→coordinator vote | 2 |
| Phase 2 (commit/abort) | coordinator→participant decision + participant→coordinator ack | 2 |
| **Per participant total** | | **4** |

Total `= 4 participants × 4 messages = 16`.

**Final answer: 16 total messages.**

</details>

**47.** A document database shards 10,000,000 documents evenly across 20 shards. How many documents does each shard hold on average?

A. 500,000
B. 10,000
C. 20
D. 50,000

<details><summary>Answer</summary>

**A — 500,000.** Sharding distributes a dataset across multiple independent servers to scale storage and throughput; with even distribution, each shard's share is simply the total divided by the number of shards.

Formula: `Documents per shard = total documents / number of shards`

Step 1 → Result:
- Step 1: `10,000,000 / 20 = 500,000`

**Final answer: 500,000 documents per shard.**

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

**A — 5.** Schema design maps each entity to a table, and each relationship to either a merged foreign key (1:N) or a dedicated junction/associative table (M:N) — an associative entity that carries its own attributes (like loan_date) always needs its own table regardless of cardinality.

Formula: `Total tables = entity tables + relationship tables that require their own table`

| Table | Type | Why it's separate |
|---|---|---|
| Book | Entity | — |
| Author | Entity | — |
| Member | Entity | — |
| Loan | Associative entity | Carries loan_date/return_date attributes |
| Book_Author | M:N junction | Plain many-to-many link, no attributes |

**Final answer: 5 tables.**

</details>

**49.** A vulnerable query `SELECT * FROM users WHERE username='$input' AND password='$pass'` is attacked with `' OR '1'='1`, making the WHERE clause always true. If the `users` table has 10,000 rows, how many rows does the injected query return (versus the intended ≤1)?

A. 10,000 rows
B. 1 row
C. 0 rows
D. 100 rows

<details><summary>Answer</summary>

**A — 10,000.** SQL injection works by altering the query's logical structure through unsanitized input; appending `' OR '1'='1` turns the WHERE clause into a tautology (always true for every row), so the filter that was supposed to restrict matches to one specific user instead matches the entire table.

Formula: `Rows returned = rows satisfying the (corrupted) WHERE condition`

| Query version | WHERE condition | Rows matched |
|---|---|---|
| Intended | `username='user' AND password='pass'` | ≤1 (the correct account) |
| Injected | `username='' OR '1'='1' AND password=...` → effectively always true | 10,000 (all rows) |

**Final answer: 10,000 rows returned, versus the intended ≤1 — authentication is bypassed entirely.**

*Coverage note: the judgment calls involved in designing a schema for a given real-world scenario are inherently open-ended/conceptual — the module's calculable content is the resulting table/row-impact counts, as above.*

</details>
