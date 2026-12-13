# Software Engineering and System Design — MCQ Quiz (Numerical)

> Open in **Markdown preview** (`Ctrl+Shift+V` in VS Code) so answers stay hidden until clicked.
>
> Original questions, modeled on recurring UGC NET/GATE/university-exam numerical patterns — not claimed citations to specific papers. This subject overlaps substantially with the **Software Architecture and System Design** question bank (Modules 6–9 here cover nearly the same ground: back-of-the-envelope estimation, distributed-systems building blocks, high-level design patterns, and classic system-design case studies) and with the **Software Testing and Reliability (SRE)** bank (Module 4 here). Those modules stay deliberately light, with a pointer to the fuller treatment elsewhere, so this file focuses its depth on what's genuinely distinct to *this* syllabus: SDLC/Agile mechanics, requirements engineering, design-principle metrics, and COCOMO-based project management — the classic exam-numerical core of traditional software engineering.

---

## Module 1: Software Engineering Fundamentals

**1.** A 400-hour waterfall project allocates: requirements 15%, design 20%, implementation 35%, testing 20%, deployment 10%. How many hours go to implementation?

A. 140 h
B. 80 h
C. 70 h
D. 40 h

<details><summary>Answer</summary>

**A — 140 h.** Phase-based effort allocation (as used in waterfall planning) splits a fixed total budget proportionally across SDLC phases, so each phase's hours are simply its percentage share of the total.

Formula: `Phase hours = Total hours × Phase %`

Step 1: Total hours = 400
Step 2: Implementation share = 35%
Result: 400 × 0.35 = **140 h**

</details>

**2.** The V-model pairs each development phase (requirements, high-level design, detailed design, coding) with a corresponding testing phase on the other arm of the "V" (acceptance, system, integration, unit testing). How many such verification-validation pairs does the standard V-model define?

A. 4 pairs
B. 8 pairs
C. 1 pair
D. 5 pairs

<details><summary>Answer</summary>

**A — 4.** The V-model extends waterfall by explicitly pairing each development (verification) phase with a matching testing (validation) phase on the opposite arm of the "V", so defects are caught against the artifact that defined that level of detail.

Formula: `Number of V–V pairs = Number of development phases (1:1 mapping)`

Step 1: Development phases = requirements, high-level design, detailed design, coding → 4
Step 2: Each maps 1:1 to its test counterpart (acceptance, system, integration, unit)
Result: **4 pairs**

</details>

**3.** A Scrum team completes 45, 38, and 52 story points across 3 sprints. What is the average velocity?

A. 45 story points/sprint
B. 42
C. 52
D. 38

<details><summary>Answer</summary>

**A — 45.** Scrum velocity is the throughput metric used for sprint and release forecasting: the average number of story points a team completes per sprint, used to plan future capacity.

Formula: `Average velocity = Σ(story points per sprint) / number of sprints`

| Sprint | Story points |
|---|---|
| 1 | 45 |
| 2 | 38 |
| 3 | 52 |
| **Sum** | **135** |

Result: 135 / 3 = **45 story points/sprint**

</details>

**4.** Using the average velocity of 45 story points/sprint, and a remaining backlog of 270 story points, how many more sprints are needed to complete it?

A. 6
B. 5
C. 7
D. 270

<details><summary>Answer</summary>

**A — 6.** Velocity-based forecasting projects how many future sprints are needed to burn down a known backlog, assuming velocity stays roughly constant.

Formula: `Sprints needed = Remaining backlog / Average velocity`

Step 1: Remaining backlog = 270
Step 2: Average velocity = 45
Result: 270 / 45 = **6 sprints**

</details>

**5.** A Kanban board limits WIP to 3 items in each of 3 workflow columns (In Progress, Review, Testing). What is the total maximum WIP across these limited columns?

A. 9
B. 3
C. 12
D. 4

<details><summary>Answer</summary>

**A — 9.** Kanban enforces flow by capping Work-In-Progress (WIP) per column, preventing overload at any single stage; the board's total ceiling is the sum of each column's limit.

Formula: `Total max WIP = Σ(WIP limit per column)`

| Column | WIP limit |
|---|---|
| In Progress | 3 |
| Review | 3 |
| Testing | 3 |
| **Total** | **9** |

Result: **9**

</details>

**6.** An iterative-model project delivers 10% of total functionality per iteration until 100% is reached. How many iterations are needed?

A. 10
B. 100
C. 1
D. 9

<details><summary>Answer</summary>

**A — 10.** The iterative model delivers working functionality in successive increments rather than all at once; the number of iterations needed is simply the total scope divided by the fixed per-iteration delivery rate.

Formula: `Iterations = Total functionality % / % delivered per iteration`

Step 1: Total = 100%
Step 2: Per-iteration delivery = 10%
Result: 100 / 10 = **10 iterations**

</details>

---

## Module 2: Requirements Engineering

**7.** An SRS lists 85 total requirements: 60 functional, 25 non-functional. What percentage are non-functional?

A. ≈29.4%
B. 25%
C. 60%
D. 70.6%

<details><summary>Answer</summary>

**A — ≈29.4%.** Classifying SRS requirements into functional vs. non-functional is standard requirements-engineering practice; the non-functional share shows how much of the spec addresses quality attributes (performance, security, etc.) rather than behavior.

Formula: `Non-functional % = (Non-functional requirements / Total requirements) × 100`

Step 1: Non-functional = 25
Step 2: Total = 85
Result: 25 / 85 × 100 ≈ **29.4%**

</details>

**8.** A requirements traceability matrix maps 30 requirements against 45 test cases. How many potential matrix cells exist (before filtering to actually-linked pairs)?

A. 1,350
B. 75
C. 1,500
D. 30

<details><summary>Answer</summary>

**A — 1,350.** A Requirements Traceability Matrix (RTM) maps every requirement to every test case to verify coverage; before filtering down to actually-linked pairs, the matrix's raw size is the full cross-product of rows and columns.

Formula: `Potential cells = Requirements × Test cases`

Step 1: Requirements = 30
Step 2: Test cases = 45
Result: 30 × 45 = **1,350 cells**

</details>

**9.** A system has 8 actors, each interacting with an average of 5 distinct use cases. How many total actor–use-case associations exist?

A. 40
B. 8
C. 5
D. 13

<details><summary>Answer</summary>

**A — 40.** Use-case modeling counts actor–use-case associations to gauge system interaction scope; when each actor touches the same average number of use cases, the total is a simple product.

Formula: `Total associations = Actors × Avg. use cases per actor`

Step 1: Actors = 8
Step 2: Avg. use cases/actor = 5
Result: 8 × 5 = **40 associations**

</details>

**10.** 12 stakeholder interviews each surface an average of 7 distinct requirements, with an estimated 20% overlap (duplicates across interviews). How many unique requirements result after removing duplicates?

A. ≈67 unique
B. 84 (raw, before dedup)
C. ≈17 (duplicates alone)
D. 12

<details><summary>Answer</summary>

**A — ≈67 unique.** Requirements elicitation from multiple stakeholders typically yields overlapping/duplicate statements; deduplication estimates the unique requirement count by removing the estimated overlap fraction from the raw total.

Formula: `Unique ≈ Raw total − (Raw total × Overlap %)`

| Step | Calculation | Result |
|---|---|---|
| Raw total | 12 interviews × 7 reqs | 84 |
| Duplicates | 84 × 20% | ≈17 |
| Unique | 84 − 17 | **≈67** |

Result: **≈67 unique requirements**

</details>

**11.** An SRS has 40 functional requirements averaging 150 words each, plus a 20-page overview section at 500 words/page. What is the total word count?

A. 16,000 words
B. 6,000 words
C. 10,000 words
D. 8,000 words

<details><summary>Answer</summary>

**A — 16,000 words.** SRS size estimation (word/page counts) is a practical way to gauge documentation effort; the total is built by summing each section type's word count.

Formula: `Total words = (Functional reqs × words/req) + (Overview pages × words/page)`

| Component | Calculation | Result |
|---|---|---|
| Functional requirements | 40 × 150 | 6,000 |
| Overview section | 20 × 500 | 10,000 |
| **Total** | 6,000 + 10,000 | **16,000** |

Result: **16,000 words**

</details>

---

## Module 3: Software Design Principles

**12.** Module A calls Module B via 12 different function calls (high coupling); after refactoring to a single well-defined interface, it makes just 2 calls (init + request). What is the coupling reduction factor?

A. 6× fewer calls
B. 12× fewer
C. 2× fewer
D. 10× fewer

<details><summary>Answer</summary>

**A — 6×.** Coupling measures how dependent one module is on another's internals; reducing the number of distinct call points (e.g., consolidating to a single well-defined interface) is a classic way to lower coupling.

Formula: `Reduction factor = Calls before / Calls after`

Step 1: Calls before refactor = 12
Step 2: Calls after refactor = 2
Result: 12 / 2 = **6× fewer calls**

</details>

**13.** A UML class diagram has 8 classes, averaging 4 attributes and 3 methods per class, plus 6 relationship lines. How many total elements (attributes+methods+relationships, excluding the class boxes themselves)?

A. 62
B. 56
C. 38
D. 24

<details><summary>Answer</summary>

**A — 62.** UML class-diagram complexity can be tallied by counting its design elements (attributes, methods, relationships), a useful rough size/complexity metric for a design.

Formula: `Total elements = (Classes × Avg. attributes) + (Classes × Avg. methods) + Relationships`

| Element type | Calculation | Count |
|---|---|---|
| Attributes | 8 × 4 | 32 |
| Methods | 8 × 3 | 24 |
| Relationships | given | 6 |
| **Total** | 32 + 24 + 6 | **62** |

Result: **62 elements**

</details>

**14.** A sequence diagram shows 5 participants in a chain, each calling the next once, then each returning a response back up the chain. How many total message arrows (calls + returns)?

A. 8
B. 5
C. 4
D. 10

<details><summary>Answer</summary>

**A — 8.** Sequence diagrams model message exchange over time; in a simple linear chain of participants, each "call" has a matching "return," so the total arrow count is double the number of links between participants.

Formula: `Total arrows = 2 × (Participants − 1)`

Step 1: Participants = 5 → links between them = 4
Step 2: Each link = 1 call + 1 return → 4 × 2
Result: 4 × 2 = **8 arrows**

</details>

**15.** A function has 3 if-statements and 1 while loop (each adds 1 decision point, no nesting). Using cyclomatic complexity = decision points + 1, what is the result?

A. 5
B. 4
C. 3
D. 8

<details><summary>Answer</summary>

**A — 5.** Cyclomatic complexity measures the number of independent paths through a function's control flow — a higher value means more branching logic that needs separate test cases.

Formula: `Cyclomatic complexity = Decision points + 1`

| Construct | Decision points |
|---|---|
| if-statements (×3) | 3 |
| while loop (×1) | 1 |
| **Total decision points** | **4** |

Result: 4 + 1 = **5**

</details>

**16.** A class currently handles 4 distinct responsibilities (validation, DB access, email notification, logging) in one monolithic class. Following the Single Responsibility Principle typically splits this into how many separate classes?

A. 4
B. 1
C. 2
D. 8

<details><summary>Answer</summary>

**A — 4.** The Single Responsibility Principle (SRP) states a class should have only one reason to change; a class bundling multiple unrelated responsibilities is typically decomposed one responsibility per class.

Formula: `Resulting classes ≈ Number of distinct responsibilities`

Step 1: Responsibilities identified = validation, DB access, email notification, logging → 4
Result: **4 classes**

</details>

**17.** An Observer-pattern Subject has 9 registered Observers; a state-change event fires twice in a day. How many total `update()` calls occur across both events?

A. 18
B. 9
C. 2
D. 11

<details><summary>Answer</summary>

**A — 18.** The Observer pattern lets a Subject notify all registered Observers whenever its state changes; each firing of the event triggers one `update()` call per observer.

Formula: `Total update() calls = Observers × Events fired`

Step 1: Observers = 9
Step 2: Events fired = 2
Result: 9 × 2 = **18 calls**

</details>

**18.** An abstraction interface defines 6 methods to be implemented by any concrete class. If 3 concrete classes implement it (no shared implementation via inheritance), how many total method implementations exist across all 3?

A. 18
B. 6
C. 3
D. 9

<details><summary>Answer</summary>

**A — 18.** Abstraction/interface-based design requires every implementing class to supply its own concrete implementation of each interface method (absent shared inheritance), so the implementation count scales with both interface size and the number of implementers.

Formula: `Total implementations = Interface methods × Implementing classes`

Step 1: Methods = 6
Step 2: Classes = 3
Result: 6 × 3 = **18 implementations**

</details>

---

## Module 4: Software Testing

**19.** A 200-hour testing budget splits 50% unit, 25% integration, 15% system, 10% acceptance. How many hours go to system testing?

A. 30 h
B. 50 h
C. 25 h
D. 20 h

<details><summary>Answer</summary>

**A — 30 h.** Test-effort budgeting allocates a fixed QA budget across testing levels (unit/integration/system/acceptance) by percentage, mirroring how phase-based planning works for development.

Formula: `Phase hours = Total budget × Phase %`

Step 1: Total budget = 200 h
Step 2: System testing share = 15%
Result: 200 × 0.15 = **30 h**

</details>

**20.** A feature requires 8 TDD red-green-refactor cycles, averaging 6 minutes each. How long does pure cycle time take?

A. 48 min
B. 8 min
C. 6 min
D. 14 min

<details><summary>Answer</summary>

**A — 48 min.** Test-Driven Development (TDD) proceeds in short red-green-refactor cycles (write a failing test, make it pass, then clean up); total cycle time is the per-cycle time multiplied by the number of cycles.

Formula: `Total time = Cycles × Time per cycle`

Step 1: Cycles = 8
Step 2: Time per cycle = 6 min
Result: 8 × 6 = **48 min**

*Coverage note: the fuller treatment of testing levels/types, equivalence partitioning/BVA, and TDD — with many more worked examples — is in the **Software Testing and Reliability (SRE)** question bank. This module stays light to avoid duplicating that ground.*

</details>

---

## Module 5: Software Project Management

**21.** Basic COCOMO (organic mode: `Effort = 2.4 × KLOC^1.05`) for a 50 KLOC project. What is the estimated effort?

A. ≈146 person-months
B. ≈120 person-months
C. ≈50 person-months
D. ≈60.8 person-months

<details><summary>Answer</summary>

**A — ≈146 person-months.** Basic COCOMO estimates development effort from project size (in KLOC) using empirically-derived constants that vary by project mode (organic/semi-detached/embedded); "organic" assumes a small, experienced team on a familiar, loosely-constrained project.

Formula: `Effort = a × KLOC^b` (organic: a = 2.4, b = 1.05)

| Step | Calculation | Result |
|---|---|---|
| Size | KLOC | 50 |
| Exponent term | 50^1.05 | ≈60.8 |
| Effort | 2.4 × 60.8 | **≈146 person-months** |

Result: **≈146 person-months**

</details>

**22.** Using COCOMO's organic-mode schedule formula (`Time = 2.5 × Effort^0.38`) and the effort from MCQ 21 (≈146 person-months), what is the estimated development time?

A. ≈16.6 months
B. ≈146 months
C. ≈2.5 months
D. ≈60 months

<details><summary>Answer</summary>

**A — ≈16.6 months.** COCOMO's schedule formula converts estimated effort into a calendar-time estimate, reflecting that development time grows sub-linearly with effort (adding people has diminishing returns, per Brooks's Law).

Formula: `Time = c × Effort^d` (organic: c = 2.5, d = 0.38)

| Step | Calculation | Result |
|---|---|---|
| Effort (from Q21) | — | 146 person-months |
| Exponent term | 146^0.38 | ≈6.65 |
| Time | 2.5 × 6.65 | **≈16.6 months** |

Result: **≈16.6 months**

</details>

**23.** Using the effort (≈146 person-months) and time (≈16.6 months) from MCQs 21–22, what is the average staff size (people required)?

A. ≈8.8 people
B. ≈16.6
C. ≈146
D. ≈2.5

<details><summary>Answer</summary>

**A — ≈8.8 people.** Average staff size is derived from the effort/time relationship rather than estimated separately: it's the total effort spread evenly across the schedule, giving a feel for expected team size.

Formula: `Average staff size = Effort / Time`

Step 1: Effort = 146 person-months
Step 2: Time = 16.6 months
Result: 146 / 16.6 ≈ **8.8 people**

</details>

**24.** For the same 50 KLOC project, semi-detached mode (`a=3.0, b=1.12`) gives `Effort = 3.0 × 50^1.12 ≈ 240` person-months. Compared to organic mode's ≈146 (MCQ 21), what is the difference, and which mode assumes a more complex project?

A. ≈94 more person-months for semi-detached; it assumes more project complexity/risk
B. ≈94 fewer person-months for semi-detached
C. Identical, no difference
D. ≈240 more for organic mode

<details><summary>Answer</summary>

**A — ≈94 more person-months for semi-detached; it assumes more project complexity/risk.** COCOMO's three modes (organic, semi-detached, embedded) use progressively larger constants to reflect rising project complexity, tighter constraints, or a less-experienced team; comparing the same KLOC across modes shows how much that assumed complexity inflates the estimate.

Formula: `Effort = a × KLOC^b`, compared across modes

| Mode | a | b | Effort for 50 KLOC |
|---|---|---|---|
| Organic | 2.4 | 1.05 | ≈146 person-months |
| Semi-detached | 3.0 | 1.12 | ≈240 person-months |
| **Difference** | | | **≈94 person-months** |

Result: Semi-detached needs ≈94 more person-months, reflecting its assumption of greater complexity/risk than organic mode.

</details>

**25.** A project risk has a 30% probability of occurring, with an estimated $50,000 loss if it does. What is the risk exposure (`probability × impact`)?

A. $15,000
B. $50,000
C. $30,000
D. $35,000

<details><summary>Answer</summary>

**A — $15,000.** Risk exposure (risk impact value) quantifies a risk's overall severity by combining how likely it is with how costly it would be, allowing risks to be ranked and prioritized objectively.

Formula: `Risk exposure = Probability × Impact`

Step 1: Probability = 30%
Step 2: Impact = $50,000
Result: 0.3 × $50,000 = **$15,000**

</details>

**26.** Risk A: 20% probability, $100,000 impact (exposure=$20,000). Risk B: 60% probability, $25,000 impact (exposure=$15,000). Which risk has the higher exposure, despite B's higher probability?

A. Risk A — higher exposure ($20,000 vs. $15,000) despite the lower probability
B. Risk B — higher probability means higher priority
C. Equal exposure
D. Cannot be compared

<details><summary>Answer</summary>

**A — Risk A — higher exposure ($20,000 vs. $15,000) despite the lower probability.** Risk prioritization should rank by exposure (probability × impact), not by probability alone — a less-likely but much more costly risk can outweigh a frequent but cheap one.

Formula: `Risk exposure = Probability × Impact`

| Risk | Probability | Impact | Exposure |
|---|---|---|---|
| A | 20% | $100,000 | $20,000 |
| B | 60% | $25,000 | $15,000 |

Result: Risk A has the higher exposure ($20,000 > $15,000), so it should be prioritized despite its lower probability.

</details>

**27.** 4 developers work independently on the same file over a week, each with an independent 15% chance of causing a merge conflict on push. What is the probability that at least one conflict occurs (`1 − P(none)`)?

A. ≈47.8%
B. ≈15%
C. ≈60%
D. ≈85%

<details><summary>Answer</summary>

**A — ≈47.8%.** When several independent actors each have some probability of triggering an event, it's often easier to compute the complement — the probability that *none* of them trigger it — and subtract from 1.

Formula: `P(at least one) = 1 − P(none)`, where `P(none) = (1 − p)ⁿ`

| Step | Calculation | Result |
|---|---|---|
| P(no conflict), single dev | 1 − 0.15 | 0.85 |
| P(no conflict), all 4 | 0.85⁴ | ≈0.522 |
| P(at least one conflict) | 1 − 0.522 | **≈0.478 (47.8%)** |

Result: **≈47.8%**

</details>

**28.** A module has 8,000 lines of code and 28 defects found in QA. What is the defect density (defects/KLOC)?

A. 3.5
B. 28
C. 0.0035
D. 8

<details><summary>Answer</summary>

**A — 3.5.** Defect density normalizes defect counts by code size, letting modules of different sizes be compared fairly on a per-thousand-lines-of-code basis.

Formula: `Defect density = Defects found / KLOC`

Step 1: Defects = 28
Step 2: KLOC = 8,000 / 1,000 = 8
Result: 28 / 8 = **3.5 defects/KLOC**

</details>

**29.** A QA team can manually review only 25% of all committed code. For 400 commits/month, how many receive manual review?

A. 100
B. 25
C. 400
D. 300

<details><summary>Answer</summary>

**A — 100.** Manual code review often can't scale to 100% of commits, so teams review a sampled percentage; the reviewed count is that percentage applied to total volume.

Formula: `Reviewed commits = Total commits × Review %`

Step 1: Total commits = 400
Step 2: Review rate = 25%
Result: 400 × 0.25 = **100 commits**

</details>

**30.** COCOMO estimated 146 person-months (MCQ 21), but the actual project consumed 180. What is the estimation error (as a percentage of the estimate), and was the project over- or under-estimated?

A. ≈23.3% underestimated — actual effort exceeded the estimate
B. ≈23.3% overestimated
C. Exact match, 0% error
D. ≈18.9% underestimated

<details><summary>Answer</summary>

**A — ≈23.3% underestimated — actual effort exceeded the estimate.** Estimation error compares actual project outcomes against the original estimate (e.g., from COCOMO); a positive error where actual > estimate means the project was underestimated.

Formula: `Error % = (Actual − Estimate) / Estimate × 100`

| Step | Calculation | Result |
|---|---|---|
| Estimate (COCOMO, Q21) | — | 146 person-months |
| Actual | — | 180 person-months |
| Error | (180−146)/146 × 100 | **≈23.3%** |

Result: **≈23.3% underestimated**, since actual effort (180) exceeded the estimate (146).

</details>

---

## Module 6: System Design Fundamentals

**31.** A service has 50 million daily active users, each making 10 requests/day. What is the average QPS?

A. ≈5,787
B. ≈500,000
C. ≈50,000
D. ≈578

<details><summary>Answer</summary>

**A — ≈5,787.** Queries-per-second (QPS) estimation is a core back-of-the-envelope system-design skill: total daily request volume is spread evenly across the seconds in a day to get an average load figure.

Formula: `Average QPS = (DAU × Requests/user/day) / Seconds/day`

Step 1: Total requests/day = 50,000,000 × 10 = 500,000,000
Step 2: Seconds/day = 86,400
Result: 500,000,000 / 86,400 ≈ **5,787 QPS**

</details>

**32.** Vertical scaling to 1 large server (16 cores) costs $1,600/month. Horizontal scaling to 4 commodity servers (4 cores each, 16 cores total) costs $450/server ($1,800/month total). Which is cheaper, and by how much?

A. Vertical is cheaper by $200/month
B. Horizontal is cheaper by $200/month
C. They are equal
D. Vertical is cheaper by $1,800/month

<details><summary>Answer</summary>

**A — Vertical is cheaper by $200/month.** Vertical scaling (one bigger machine) and horizontal scaling (many smaller machines) can deliver the same total compute capacity at different price points; which is cheaper depends entirely on the actual quoted prices, not on a general rule that one approach always wins.

Formula: `Total horizontal cost = Servers × Cost per server`

| Option | Calculation | Monthly cost |
|---|---|---|
| Vertical (1×16-core) | given | $1,600 |
| Horizontal (4×4-core) | 4 × $450 | $1,800 |
| **Difference** | $1,800 − $1,600 | **$200** |

Result: **Vertical is cheaper by $200/month** — illustrating that commodity hardware doesn't automatically beat a single larger instance.

*Coverage note: the fuller back-of-the-envelope estimation methodology (QPS, storage, bandwidth, cache sizing) with many more worked examples is in the **Software Architecture and System Design** question bank's Module 13 — this module stays light to avoid duplicating that ground.*

</details>

---

## Module 7: Building Blocks of Distributed Systems

**33.** Cache hit latency=3 ms, cache miss=40 ms, hit ratio=90%. What is the effective average latency?

A. 6.7 ms
B. 3 ms
C. 40 ms
D. 21.5 ms

<details><summary>Answer</summary>

**A — 6.7 ms.** Effective (average) latency in a cached system is a probability-weighted blend of the fast hit path and the slow miss path, weighted by how often each occurs (the hit ratio).

Formula: `Effective latency = (Hit ratio × Hit latency) + (Miss ratio × Miss latency)`

| Path | Probability | Latency | Weighted contribution |
|---|---|---|---|
| Cache hit | 0.90 | 3 ms | 2.7 ms |
| Cache miss | 0.10 | 40 ms | 4.0 ms |
| **Total** | | | **6.7 ms** |

Result: **6.7 ms**

</details>

**34.** A CDN achieves a 98% cache-hit ratio. Without it, origin serves 2 million requests/day. With it, how many requests/day reach origin?

A. 40,000
B. 1,960,000
C. 20,000
D. 2,000,000

<details><summary>Answer</summary>

**A — 40,000.** A CDN absorbs most traffic at the edge; only requests that miss the CDN cache (the complement of the hit ratio) actually travel to the origin server.

Formula: `Origin requests = Total requests × (1 − Hit ratio)`

Step 1: Total requests/day = 2,000,000
Step 2: Miss ratio = 1 − 0.98 = 0.02
Result: 2,000,000 × 0.02 = **40,000 requests/day**

*Coverage note: load balancing, message queues, and replication/sharding math with fuller worked examples are in the **Software Architecture and System Design** and **Distributed Systems** question banks.*

</details>

---

## Module 8: High-Level System Design Patterns

**35.** A consistent-hashing ring has 20 nodes. Removing 1 node remaps approximately what fraction of keys (the removed node's share, `1/n`)?

A. 5%
B. 20%
C. 50%
D. 1%

<details><summary>Answer</summary>

**A — 5%.** Consistent hashing distributes keys evenly around a ring across n nodes; removing one node only remaps that node's share of keys (approximately 1/n) to its neighbor, instead of reshuffling the entire keyspace.

Formula: `Remapped fraction ≈ 1 / n`

Step 1: Nodes = 20
Result: 1 / 20 = **5%**

</details>

**36.** A token bucket has capacity=50, refill rate=5 tokens/sec. A burst of 80 requests arrives instantly. How many are allowed, and how many rejected?

A. 50 allowed; 30 rejected
B. 80 allowed; 0 rejected
C. 30 allowed; 50 rejected
D. 5 allowed; 75 rejected

<details><summary>Answer</summary>

**A — 50 allowed; 30 rejected.** The token-bucket algorithm rate-limits bursts: requests can only be served while tokens are available in the bucket; once it's drained, further requests in that instant are rejected until it refills.

Formula: `Allowed = min(Burst size, Bucket capacity)`; `Rejected = Burst size − Allowed`

| Quantity | Calculation | Result |
|---|---|---|
| Bucket capacity | given | 50 |
| Burst size | given | 80 |
| Allowed instantly | min(80, 50) | 50 |
| Rejected | 80 − 50 | 30 |

Result: **50 allowed; 30 rejected**

*Coverage note: API design choices (REST vs. GraphQL) and the CAP theorem's qualitative trade-offs are conceptual, and deeper rate-limiting/consistent-hashing math is in the **Software Architecture and System Design** question bank.*

</details>

---

## Module 9: Designing Specific Systems

**37.** Using base62 encoding with a 6-character short code, how many unique URLs can be represented?

A. ≈56.8 billion
B. ≈3.52 trillion
C. ≈916 million
D. ≈238,328

<details><summary>Answer</summary>

**A — ≈56.8 billion.** Base62 encoding (digits 0–9, lowercase a–z, uppercase A–Z = 62 symbols) is the standard scheme for generating compact short codes (e.g., URL shorteners); the keyspace size is the base raised to the code length.

Formula: `Keyspace = Base^Length`

Step 1: Base = 62
Step 2: Length = 6
Result: 62⁶ = **56,800,235,584 ≈ 56.8 billion**

</details>

**38.** A user with 500,000 followers posts an update. Using fanout-on-write, how many feed-insert operations does this trigger?

A. 500,000
B. 1,500
C. 50,000
D. 1

<details><summary>Answer</summary>

**A — 500,000.** Fanout-on-write (push model) for news feeds pre-computes delivery by inserting the new post into every follower's feed at write time, trading higher write cost for fast reads; the number of inserts equals the follower count.

Formula: `Feed inserts = Followers × Posts`

Step 1: Followers = 500,000
Step 2: Posts = 1
Result: 500,000 × 1 = **500,000 feed-insert operations**

*Coverage note: the full set of classic system-design case studies (URL shortener, rate limiter, news feed, chat app, distributed file storage, ride-sharing) — with many more worked examples — is in the **Software Architecture and System Design** question bank's Module 8. This module stays very light to avoid duplicating that ground almost entirely.*

</details>

---

## Module 10: Reliability, Monitoring, and DevOps Basics

**39.** A system logs 20,000 lines/sec, averaging 150 bytes/line. What is the daily log volume?

A. ≈259.2 GB/day
B. ≈25.92 GB/day
C. ≈2.592 TB/day
D. ≈2.592 GB/day

<details><summary>Answer</summary>

**A — ≈259.2 GB.** Log-volume estimation is a standard capacity-planning exercise: multiply the ingestion rate (lines/sec × bytes/line) by the number of seconds in the measurement window (here, a day).

Formula: `Daily volume = Lines/sec × Bytes/line × Seconds/day`

| Step | Calculation | Result |
|---|---|---|
| Bytes/sec | 20,000 × 150 | 3,000,000 |
| Bytes/day | 3,000,000 × 86,400 | 259,200,000,000 |
| **GB/day** | ÷ 1e9 | **≈259.2 GB** |

Result: **≈259.2 GB/day**

</details>

**40.** A CI pipeline has 3 independent test suites, each 8 minutes, run sequentially (24 min total). Parallelizing across 3 runners reduces this to the slowest single suite (8 min). What time is saved?

A. 16 min
B. 24 min
C. 8 min
D. 0 min

<details><summary>Answer</summary>

**A — 16 min.** Parallelizing independent CI test suites across separate runners collapses total pipeline time from the sum of all suites down to the duration of the single slowest suite; the time saved is the difference between sequential and parallel runtimes.

Formula: `Time saved = Sequential time − Parallel time`

Step 1: Sequential (3 × 8 min) = 24 min
Step 2: Parallel (slowest suite) = 8 min
Result: 24 − 8 = **16 min saved**

</details>

**41.** A canary deployment starts at 10% traffic, doubling every 20 minutes (10%→20%→40%→80%→100%, capped). How many 20-minute intervals does it take to reach 100%?

A. 4 intervals (≈1h20m)
B. ≈1 hour
C. ≈40 min
D. ≈2 hours

<details><summary>Answer</summary>

**A — 4 intervals (≈1h20m).** Canary deployments gradually ramp traffic to a new version to limit blast radius if something goes wrong; with a doubling ramp schedule, the number of steps needed is however many doublings it takes to reach (and cap at) 100%.

Formula: `Traffic after n intervals = min(Initial % × 2ⁿ, 100%)`

| Interval | Traffic |
|---|---|
| 1 | 10% → 20% |
| 2 | 20% → 40% |
| 3 | 40% → 80% |
| 4 | 80% → 100% (capped) |

Result: 4 intervals × 20 min = **80 min ≈ 1h20m**

*Coverage note: the fuller treatment of reliability/availability math, canary rollouts, and deeper monitoring calculations is in the **Software Architecture and System Design** bank's Modules 9 and 12, and in the **Software Testing and Reliability (SRE)** bank.*

</details>
