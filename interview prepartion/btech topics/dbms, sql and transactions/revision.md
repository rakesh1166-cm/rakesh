# DBMS, SQL and Transactions - Revision

## Index

- **Q18.** Explain 1NF, 2NF, and 3NF using an enrollment table that initially stores student, course, and instructor details together. State the functional dependencies you assume and show the decomposition.
  - FAQ 18.1 -- Explain 1NF, 2NF, and 3NF with simple real-life scenarios that are easy to understand.
  - FAQ 18.2 -- When do we actually need normalization, and when do we NOT normalize? How do I quickly check which normal form is broken?
  - FAQ 18.3 -- Give real-life examples of OLTP and OLAP. Why is OLAP needed in today's era?
  - FAQ 18.4 -- What is normalization in a simple way? Define insertion, update, and deletion anomalies with an example in a simple way. How does normalization handle these anomalies, and how do 1NF, 2NF, and 3NF each help remove them?
  - FAQ 18.5 -- What are super keys, primary keys, candidate keys, and foreign keys in a database? Use a real-life example to explain a composite key and what "depends on the whole key" means in 2NF.
- **Q19.** What is the difference between DELETE, TRUNCATE, and DROP?
- **Q20.** Explain ACID using a seat-booking transaction. Show how rollback and concurrency control help when two customers attempt to book the same seat.
- **Q21.** Explain dirty reads, non-repeatable reads, and phantom reads using transaction timelines. Discuss how isolation levels address them.
- **Q22.** What is indexing? What are the types of indexes? Why do we need clustered and non-clustered indexing if we already have "normal" indexing? Explain simply with a real-life example, and compare normal / clustered / non-clustered indexing.
- **Q23.** How do you CREATE a normal index, then a clustered index, then a non-clustered index - and how do you CHECK, with a query, whether each one was actually applied?

---

## Normalization - 1NF, 2NF, 3NF, Anomalies, Keys (Q18, Q23-Q25 notes, FAQ 18.1-18.5)

### Definition
- Splitting a large table into smaller tables and referencing them using a foreign key.
- Process of organising a table's columns into smaller, well-structured tables.

### Anomalies (why we normalize)
- **Insertion anomaly** -- forced to add unrelated/unknown data.
- **Update anomaly** -- inconsistent data between rows/tables.
- **Deletion anomaly** -- removing one thing wrongly wipes out another thing.
- How normalization handles these anomalies: split the table, connect the pieces by key.

### 1NF / 2NF / 3NF
- **1NF** -- single value in each cell (atomic cells, no repeating groups), e.g. one phone number per cell.
- **2NF** -- remove partial dependency on part of a composite key. A partial dependency is when a non-key column depends on only part of a composite key.
  - Example composite keys: `student_id` + `course_id`, or `order_id` + `item_id`.
- **3NF** -- remove transitive dependency, where one non-key column depends on another non-key column instead of directly on the primary key.
  - Example chain: `customer_id -> pincode -> city`.

### Advantages of normal form
- Greater data integrity.
- Further reduces redundancy.
- Prevents anomalies.
- Know the meaning of: data integrity, data redundancy, and "prevent anomalies".

### Enrollment table walk-through (Q18/Q24)
- Start: one table storing student + course + instructor together.
- State the functional dependencies you assume.
- Identify the anomalies in this design.
- Decompose through 1NF -> 2NF -> 3NF.

### FAQ 18.2 -- When do we need normalization, and when NOT?
- When normalization is needed: to remove redundancy/anomalies in OLTP-style write-heavy data.
- When we do NOT normalize (denormalization) -- frequently asked: for read-heavy reporting / analytics where joins are too slow.

### FAQ 18.5 -- Super key, candidate key, primary key, foreign key, composite key
- **Super key** -- ANY column, or any set of columns, that can uniquely identify a row.
- **Candidate key** -- any column, or smallest group of columns (there can be multiple candidate keys).
- **Super key vs candidate key:** a candidate key is a super key with NO extra, unnecessary columns (a minimal super key).
- **Composite key** -- a primary key made of TWO OR MORE columns together; can be either a PK or a candidate key.

---

## OLTP vs OLAP (FAQ 18.3)

- **OLTP (Online Transaction Processing)** -- small, fast, day-to-day transactions: insert, update, delete one record at a time.
  - Examples: ATM, IRCTC, Swiggy.
- **OLAP (Online Analytical Processing)** -- LARGE amounts of historical data to answer business questions: summaries, trends, comparisons using big data.
  - Examples: Flipkart, bank, YouTube, college, retail.
- Why OLAP is needed today: decisions need trend/summary analysis over historical data, which OLTP schemas aren't built to serve efficiently.

---

## DELETE vs TRUNCATE vs DROP (Q19)

- **DELETE** -- can be rolled back (command to rollback exists).
- **TRUNCATE** -- no rollback, and no WHERE clause.
- **DROP** -- cannot be rolled back; removes the entire table - its structure, data, indexes, constraints, and triggers.
- **Q:** Does DELETE remove indexes, constraints, and triggers? **A:** No - DELETE only removes table data (rows).

---

## ACID and Concurrency Control (Q20)

### Transaction
- A single logical unit of work made up of one or more database operations (read, write, insert, update, delete).

### ACID
- **Atomicity** -- all steps happen, or none happen (commit or rollback the transaction, e.g. an ATM withdrawal).
- **Consistency** -- obeying all rules and constraints (a seat can't belong to two customers, no negative balance).
- **Isolation** -- transactions don't see each other's half-finished work (two people booking the same seat).
- **Durability** -- survives crashes and power failures after commit (a server restart does not lose the ticket after a booking is confirmed).

### Rollback
- Undoing all changes made by a transaction that has not committed (e.g. payment gateway timeout - the money should come back).

### Concurrency control
- **Definition:** make simultaneous transactions behave correctly.
- **Techniques:**
  - **Locks** -- "Wait until I finish." -> `->lockForUpdate()->first()`
  - **Timestamp ordering** -- "Follow the assigned order." Anjali's transaction gets timestamp 100, Ravi's gets 101; assign transactions an order and reject operations that would violate it.
    - `->where('last_write_ts', '<', $attemptTs)->decrement('available_seats', 1, ['last_write_ts' => $attemptTs])`
  - **Versioning** -- "Has the row changed since I read it?" (version 5, 6, ...). Update the row only if its version still matches.
    - `->where('version', $oldVersion)->decrement('available_seats', 1, ['version' => $oldVersion + 1])`
    - Versioning is also called **optimistic locking**.

---

## Isolation Levels - Dirty, Non-repeatable, and Phantom Reads (Q21)

- **Dirty read** -- reading a change that hasn't been committed yet.
- **Non-repeatable read** -- the same row gives a different value on a later read within the same transaction.
- **Phantom read** -- the same filter/query returns a different SET of rows on a later read.
- **Remember:** dirty, non-repeatable, and phantom reads describe what a transaction SEES. A lost update describes what a transaction OVERWRITES.

---

## Indexing (Q22, Q23)

### Definition and real-life analogy
- Example: textbook index, library book arrangement.
- Types of indexing: normal, clustered, non-clustered.

### Why you need different indexing schemes
- **Clustered indexing** -- books physically arranged in order on the library shelf.
- **Non-clustered indexing** -- a computer catalog sorted by author name (pointer to the real location, not the physical order itself).

### Clustered vs Non-clustered -- comparison dimensions to recall
- Data storage structure, key column, index size, memory operations, maintenance cost, best-for use case.

### When to use which (real-life analogy)
- **Clustered indexing** -- a particular booking ID, some ordered range query (`WHERE ... BETWEEN`), `WHERE`/`AND`/`OR`, greater-than/less-than comparisons: student exam / report card, temperature, hike, checking stock.
- **Non-clustered indexing** -- when sequence doesn't matter, some clue/hint lookup: doctor appointment time, latest bike rental.

### Creating and verifying indexes (Q23 - practical syntax)
- How to check whether indexing already exists.
- Syntax to CREATE a normal index.
- Syntax to check, after creating, whether the index was actually applied.
- Syntax to CREATE a clustered index using `ALTER`.
- Syntax to check a clustered index using `EXPLAIN` and `SHOW`.
- Syntax to CREATE a non-clustered index.

### Practical follow-up questions
- **Q1.** When creating a clustered index in InnoDB, can you use a column other than `id` as the primary key? What conditions must that column's values satisfy?
- **Q2.** When creating a normal index on the `bookings` table, should I choose `id`, `city`, or another column? How do I decide?
- **Q3.** When creating a non-clustered index, what criteria should I use to choose the column or columns?
