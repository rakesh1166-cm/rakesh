# Changes — 2026-12-04 → 2026-12-05

Covers uncommitted changes since the last commit (`553e9c0`, 2026-12-04 15:54) across the Quantum Computing, DBMS/SQL, and Operating Systems topic folders.

---

## Quantum Computing

### `quantum computing/quantum-computing questions.txt`
*(added this session)*

- **FAQ Q.17** — added: *Why is it easy to create an RSA-2048 public number but hard to work backwards and find its secret primes? How could a quantum computer make that easier?*
  Uses the cartons/notebooks (17×19=323) analogy for the forward/backward asymmetry, ties it to the RSA trapdoor function, and explains how Shor's algorithm + QFT turn factoring into period-finding.
- **FAQ Q.18** — added: *How is a quantum computer "more" than a classical computer for reading/analyzing encrypted traffic? Walk through a hospital-upload example end to end.*
  Distinguishes "cracking the key exchange" (quantum) from "decrypting with the recovered key" (ordinary classical work); covers the HTTPS handshake → recorded traffic → future key recovery → decryption flow, the RSA-signs-identity vs. ECC-establishes-secret distinction, and ties it to "harvest now, decrypt later" / ML-KEM.
- Both FAQs now include a **Reference** line linking to the source Instagram reel (`https://www.instagram.com/reels/Dgeb1llgy1n/`).

### `quantum computing/Quantum algorithms/questions.txt`
*(rewritten this session, in Module 5 order)*

Reorganized into Q1–Q9 matching the syllabus order, plus one bonus question kept at the end:

| # | Topic | Status |
|---|-------|--------|
| Q1 | Why quantum algorithms are needed / their advantage | **new** |
| Q2 | Quantum parallelism and interference | reworded (existing content) |
| Q3 | Deutsch / Deutsch-Jozsa algorithms | **new** |
| Q4 | Simon's algorithm (stepping stone to Shor's) | **new** |
| Q5 | Quantum Fourier Transform | kept (existing content) |
| Q6 | Quantum phase estimation | **new** |
| Q7 | Shor's factoring algorithm | kept (existing content) |
| Q8 | Grover's search + amplitude amplification (generalized) | expanded |
| Q9 | Quantum walks and query complexity | **new** |
| Q10 | Quantum annealing vs. gate-based computing | kept as bonus (not part of Module 5's list) |

All cross-references between questions were rewritten to point to this file's own numbering.

---

## DBMS, SQL and Transactions

### `dbms, sql and transactions/dbms, sql and transactions.txt`
*(added this session)*

- **Q23 added** — *What is indexing? Difference between clustered and non-clustered indexing?*
  - Definition of indexing (plus a simpler alternate definition avoiding "sorted lookup structure")
  - Types-of-indexes comparison table (clustered, non-clustered, unique, composite, covering, bitmap, full-text)
  - Plain-language explainer: *"why not just stick with normal indexing?"* (normal indexing = the idea; clustered/non-clustered = the only two ways to build it)
  - Library shelf vs. card-catalog real-life analogy for why both are needed
  - Comparison table: normal vs. clustered vs. non-clustered
  - Extra comparison table (index size, key columns, memory, maintenance, best-use case) merged in from user-supplied reference screenshots
  - Engine-specific nuance (InnoDB always clusters by PK; SQL Server lets you choose; PostgreSQL has no auto-maintained clustered index)
  - **5 real-life situations for non-clustered indexes** (HolidayLandmark booking reference, MotoShare rentals, hospital appointments, cart items, courier parcel counts)
  - **5 real-life situations for clustered indexes** (HolidayLandmark check-in, bank ledger range, school report card, warehouse stock, weather sensor range)
- **Q24 added** — *Practical step-by-step: create a normal index, then a clustered index, then a non-clustered index, and verify each with a query* (MySQL/MariaDB + InnoDB)
  - `CREATE INDEX` for a "normal" index, checked via `SHOW INDEX FROM ...` / `SHOW CREATE TABLE ...`
  - Confirming the clustered index (automatic via `PRIMARY KEY`) via `SHOW INDEX ... WHERE Key_name='PRIMARY'` and `INFORMATION_SCHEMA.INNODB_INDEXES`
  - Creating an explicit composite non-clustered index and verifying it
  - Using `EXPLAIN SELECT ...` to confirm which index a query actually used (`key` column, covering vs. lookup, full scan detection)
  - Quick cross-engine note for SQL Server (`sys.indexes`) and PostgreSQL (`pg_indexes`, `EXPLAIN ANALYZE`)

### `dbms, sql and transactions/revision.txt`
*(edited outside this session — likely by you, as a tracker/outline update)*

- Reformatted FAQ 18.2, 18.4, 18.5 entries (merged wrapped lines into single lines)
- Removed a blank line before Q19
- Reformatted Q20/Q21 onto single lines
- Added **Q22** entry: *"what is indexing? difference between clustered indexing and non clustered indexing?"*

---

## Operating Systems

### `operating systems/operating systems.txt`
*(edited outside this session — likely by you)*

- Added a VLC CPU-bound vs. I/O-bound example table (H.264 encoding vs. playing from a slow network share)
- Added race-condition / lost-update scenarios:
  - **HolidayLandmark** — two admins confirming/cancelling the same pending booking
  - **Chrome shopping cart** — two tabs adding different items, one item disappearing
- Added fixes for both: conditional updates guarded by current status, atomic single-statement updates, and row-level locking (`lockForUpdate()` inside `DB::transaction()` in Laravel)

### `operating systems/revision.txt`
*(edited outside this session — likely by you)*

- Added outline entries 20–24 for the new CPU/IO-bound, race-condition, critical-section, deadlock, and starvation scenarios
- Added new section headers: *"6. how race condition and lost update problem happen"*, *"7. solve race condition using critical section"*, *"8. deadlock and starvation"*
- Added **FAQ 12.2** entry: *"What are the considerations and precautions while handling processes and threads?"* (race condition, critical section, deadlock, starvation)

---

*Note: items marked "edited outside this session" were present in the working tree when this changelog was written but were not made via this conversation — included here for completeness since they fall within the same date range and topic folders.*
