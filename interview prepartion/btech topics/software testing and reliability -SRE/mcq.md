# Software Testing and Reliability (SRE) — MCQ Quiz (Numerical)

> Open in **Markdown preview** (`Ctrl+Shift+V` in VS Code) so answers stay hidden until clicked.
>
> Original questions, modeled on recurring software-testing/SRE interview and exam numerical patterns (equivalence partitioning/boundary value analysis test-case counts, code/mutation coverage percentages, SLI/SLO/SLA error-budget math, MTTR/MTBF, canary-rollout blast-radius reduction) — not claimed citations to specific papers. This file's syllabus and topic ordering were built from this folder's existing `software testing questions.md` reference notes, since `syllabus.txt` was empty. Modules with little genuine numerical content (what SRE is, blameless postmortem culture, verification vs. validation) are flagged with a coverage note rather than padded with filler.

---

## Module 1: Testing Fundamentals

**1.** A 200-hour test project splits effort 60% verification / 40% validation. How many hours go to each?

A. 120 h verification; 80 h validation
B. 100 h; 100 h
C. 80 h; 120 h
D. 150 h; 50 h

<details><summary>Answer</summary>

**A — 120 h verification; 80 h validation.** Effort-allocation splits a fixed testing budget across activities by their planned percentage share — verification ("are we building the product right?") and validation ("are we building the right product?") are budgeted separately so each gets guaranteed time.

Formula: `hours = total × percentage`

| Activity | Share | Hours |
|---|---|---|
| Verification | 60% | 200 × 0.60 = 120 h |
| Validation | 40% | 200 × 0.40 = 80 h |

Final answer: **120 h verification, 80 h validation.**

</details>

**2.** A 500-hour testing effort splits as: unit 40%, integration 25%, system 20%, acceptance 15%. How many hours go to integration testing?

A. 125 h
B. 100 h
C. 200 h
D. 75 h

<details><summary>Answer</summary>

**A — 125 h.** This is the same percentage-of-total effort-allocation idea as above, applied across four testing levels instead of two — each level gets a fixed share of the overall testing budget.

Formula: `hours = total × percentage`

| Level | Share | Hours |
|---|---|---|
| Unit | 40% | 500 × 0.40 = 200 h |
| Integration | 25% | 500 × 0.25 = 125 h |
| System | 20% | 500 × 0.20 = 100 h |
| Acceptance | 15% | 500 × 0.15 = 75 h |

Final answer: integration testing gets **125 h**.

*Coverage note: the exact distinction between verification and validation, and what each testing level checks, is conceptual — this module's calculable content is effort-allocation arithmetic, as above.*

</details>

---

## Module 2: Testing Pyramid and Test Strategy

**3.** A suite has 2,000 unit tests (30 sec total), 150 integration tests (5 min total), and 20 E2E tests (40 min total). What is the total sequential CI run time?

A. 45.5 min
B. 40 min
C. 50 min
D. 30 sec

<details><summary>Answer</summary>

**A — 45.5 min.** Total sequential CI time is simply the sum of each test tier's run time, since stages execute one after another rather than in parallel.

Formula: `total time = unit time + integration time + E2E time`

| Stage | Time |
|---|---|
| Unit (2,000 tests) | 30 sec |
| Integration (150 tests) | 5 min = 300 sec |
| E2E (20 tests) | 40 min = 2,400 sec |
| **Total** | **2,730 sec = 45.5 min** |

Final answer: **45.5 minutes**.

</details>

**4.** A "healthy" testing pyramid ratio is roughly 70% unit / 20% integration / 10% E2E. For a suite of 1,000 total tests, how many tests fall at each level?

A. 700 unit; 200 integration; 100 E2E
B. 500; 300; 200
C. 800; 100; 100
D. 600; 300; 100

<details><summary>Answer</summary>

**A — 700 unit; 200 integration; 100 E2E.** The testing pyramid prescribes most tests be fast, isolated unit tests, with progressively fewer, slower, broader-scoped integration and end-to-end tests — applying the target ratios to a suite size tells you how many tests belong at each level.

Formula: `tests at level = total × ratio`

| Level | Ratio | Tests |
|---|---|---|
| Unit | 70% | 1,000 × 0.70 = 700 |
| Integration | 20% | 1,000 × 0.20 = 200 |
| E2E | 10% | 1,000 × 0.10 = 100 |

Final answer: **700 unit, 200 integration, 100 E2E**.

</details>

**5.** 20 E2E tests run before every release; each has a 5% chance of a *false* (flaky, not a real bug) failure per run. What is the expected number of flaky false failures in one full run of all 20?

A. 1
B. 5
C. 0.05
D. 20

<details><summary>Answer</summary>

**A — 1.** This is an expected-value calculation: with independent trials each having a fixed probability of a flaky (false) failure, the expected count is just the number of trials times the per-trial probability.

Formula: `expected flaky failures = n × p`

Step 1 (n = 20 tests) → Step 2 (p = 0.05 per test) → Result: `20 × 0.05 = 1`.

Final answer: **≈1 flaky false failure expected per run**.

</details>

**6.** Unit tests (30 sec) run on every commit (50 commits/day); the 40-minute E2E suite runs once/day. What is the total daily time spent on unit-test runs versus the single daily E2E run?

A. 25 min (unit, across 50 runs) vs. 40 min (E2E, one run)
B. 40 min (unit) vs. 25 min (E2E)
C. Equal at 30 min each
D. 1,500 min (unit) vs. 40 min (E2E)

<details><summary>Answer</summary>

**A — 25 min (unit) vs. 40 min (E2E).** This contrasts cumulative daily cost with per-run feedback speed: unit tests are cheap individually but run many times a day, while the E2E suite is expensive but runs only once — the pyramid's "fast feedback per commit" benefit is about latency per run, not total daily compute time.

Formula: `daily unit time = commits/day × time per unit run`

| Suite | Calculation | Daily time |
|---|---|---|
| Unit (50 runs/day) | 50 × 30 sec = 1,500 sec | 25 min |
| E2E (1 run/day) | 1 × 40 min | 40 min |

Final answer: **25 min total for unit tests vs. 40 min for the single E2E run** — unit tests still give far faster per-commit feedback despite more cumulative daily time.

</details>

**7.** Maintenance cost per test: unit=1 unit, integration=3 units, E2E=10 units. For a suite of 700 unit / 200 integration / 100 E2E tests, what is the total relative maintenance cost, and what % of it comes from the E2E tests (only 10% of the test *count*)?

A. Total=2,300; E2E contributes ≈43.5% despite being only 10% of the test count
B. Total=1,000; E2E contributes 100%
C. Total=700; E2E contributes 0%
D. Total=2,300; E2E contributes 10%

<details><summary>Answer</summary>

**A — Total = 2,300; E2E ≈ 43.5%.** Maintenance cost weights each test by how expensive it is to keep passing (brittleness, flakiness, setup complexity), not just by count — this is why a small tier like E2E can dominate total maintenance burden despite being a small fraction of tests.

Formula: `total cost = Σ (test count × cost weight)`; `tier share = tier cost / total cost`

| Tier | Count | Cost/test | Tier cost |
|---|---|---|---|
| Unit | 700 | 1 | 700 |
| Integration | 200 | 3 | 600 |
| E2E | 100 | 10 | 1,000 |
| **Total** | **1,000** | — | **2,300** |

E2E share = 1,000 / 2,300 ≈ 43.5%.

Final answer: **total relative maintenance cost = 2,300; E2E contributes ≈43.5%** despite being only 10% of the test count — a concrete illustration of why the smallest tier of the pyramid is disproportionately expensive to maintain.

</details>

---

## Module 3: Testing Techniques (Black-Box, White-Box, Grey-Box, EP, BVA)

**8.** An age field accepts integer values 18–60 inclusive, using Equivalence Partitioning. How many equivalence classes exist (below-range, in-range, above-range), and how many representative test cases are needed at minimum?

A. 3 partitions; 3 test cases
B. 2 partitions; 2 test cases
C. 43 partitions; 43 test cases
D. 1 partition; 1 test case

<details><summary>Answer</summary>

**A — 3 partitions; 3 test cases.** Equivalence Partitioning (EP) divides an input domain into classes where every value in a class is expected to be handled identically by the system — testing one representative value per class is assumed to be as good as testing every value in it, which is what makes EP a coverage-reduction technique.

Formula: `minimum test cases = 1 representative × number of partitions`

| Partition | Range | Representative value |
|---|---|---|
| Below range (invalid) | < 18 | e.g. 10 |
| In range (valid) | 18–60 | e.g. 30 |
| Above range (invalid) | > 60 | e.g. 70 |

Final answer: **3 partitions, 3 minimum test cases**.

</details>

**9.** For the same 18–60 field, exhaustively testing every valid value requires how many test cases?

A. 43
B. 42
C. 60
D. 18

<details><summary>Answer</summary>

**A — 43.** Exhaustive testing means covering every single value in the valid range individually, with no reduction — useful as a baseline against which EP's savings are measured.

Formula: `count of inclusive integer range = high − low + 1`

Step 1 (high = 60) → Step 2 (low = 18) → Result: `60 − 18 + 1 = 43`.

Final answer: **43 exhaustive valid-range test cases**.

</details>

**10.** EP reduces the exhaustive 43-value valid range down to just 1 representative valid test case. What is the resulting reduction factor for the valid-range portion alone?

A. 43×
B. 3×
C. 14.3×
D. 2×

<details><summary>Answer</summary>

**A — 43×.** This quantifies EP's value proposition directly: the reduction factor is how many fewer test cases EP needs compared with exhaustive testing of the same range, for equivalent (assumed) defect-detection power.

Formula: `reduction factor = exhaustive test count / EP test count`

Step 1 (exhaustive = 43, from MCQ 9) → Step 2 (EP = 1 representative) → Result: `43 / 1 = 43`.

Final answer: **43× reduction** for the valid-range portion.

</details>

**11.** Boundary Value Analysis (BVA) for the same field tests the boundaries and the values just outside them: 17, 18, 19 (lower cluster) and 59, 60, 61 (upper cluster). How many BVA test cases does this require?

A. 6
B. 2
C. 4
D. 43

<details><summary>Answer</summary>

**A — 6.** Boundary Value Analysis (BVA) targets the edges of a range rather than its middle, because off-by-one defects (`<`, `<=` confusion) cluster at boundaries — it tests the boundary value itself plus one value on each side of it.

Formula: `BVA test cases = (boundary ± 1 values) × number of boundaries`

| Boundary | Test values |
|---|---|
| Lower (18) | 17, 18, 19 |
| Upper (60) | 59, 60, 61 |

3 values × 2 boundaries = 6.

Final answer: **6 BVA test cases**.

</details>

**12.** A password-length field is valid for 6–20 characters inclusive. Using the same BVA approach (boundary ± 1 at both ends), how many test cases are needed?

A. 6
B. 3
C. 15
D. 2

<details><summary>Answer</summary>

**A — 6.** Same BVA logic as MCQ 11 applied to a different valid range: test each boundary value plus its immediate neighbors on both sides, since that's where off-by-one defects live.

Formula: `BVA test cases = (boundary ± 1 values) × number of boundaries`

| Boundary | Test values |
|---|---|
| Lower (6) | 5, 6, 7 |
| Upper (20) | 19, 20, 21 |

3 values × 2 boundaries = 6.

Final answer: **6 BVA test cases**.

</details>

**13.** A form has 4 independent fields, each needing 3 EP representative values. Full combinatorial testing needs `3⁴=81` test cases. Testing each field's 3 values independently (one at a time against fixed baselines for the others) needs roughly `4×3=12` test cases. What is the reduction factor?

A. 6.75×
B. 27×
C. 3×
D. 4×

<details><summary>Answer</summary>

**A — 6.75×.** This contrasts full combinatorial coverage (every combination of every field's values) with "one variable at a time" testing (vary one field while holding the rest at a baseline) — the reduction factor shows how much combinatorial explosion EP-style independent testing avoids, at the cost of not exercising cross-field interactions.

Formula: `reduction factor = combinatorial test count / one-at-a-time test count`

Step 1 (combinatorial = 3⁴ = 81) → Step 2 (one-at-a-time = 4 fields × 3 values = 12) → Result: `81 / 12 = 6.75`.

Final answer: **6.75× reduction**.

</details>

**14.** A 100-element array has valid indices 0–99. Using BVA (boundary ± 1 at each end: `-1, 0, 1, 98, 99, 100`), how many test values are needed?

A. 6
B. 100
C. 99
D. 4

<details><summary>Answer</summary>

**A — 6.** Same BVA pattern again, now for array-index bounds: the two boundaries are the first valid index and the last valid index, each tested with its immediate out-of-range and in-range neighbors.

Formula: `BVA test cases = (boundary ± 1 values) × number of boundaries`

| Boundary | Test values |
|---|---|
| Lower (index 0) | -1, 0, 1 |
| Upper (index 99) | 98, 99, 100 |

3 values × 2 boundaries = 6.

Final answer: **6 BVA test values**.

</details>

**15.** A discount-percentage field accepts 0–100 inclusive. Combining EP (1 valid representative, e.g. 50, + 2 invalid representatives, e.g. -1 and 101 = 3 values: `{-1, 50, 101}`) with BVA (`{-1, 0, 1, 99, 100, 101}` = 6 values), how many *unique* test values result after removing the duplicates shared between both sets (-1 and 101 appear in both)?

A. 7
B. 9
C. 3
D. 6

<details><summary>Answer</summary>

**A — 7.** When EP and BVA are combined on the same field, some of their chosen test values coincide (both techniques often pick the value just outside the valid range as an "invalid representative"/"boundary neighbor"), so the efficient combined suite is the *union* of both sets, not their simple sum — duplicates are only counted once.

Formula: `unique test values = |EP set ∪ BVA set|`

| Source | Values |
|---|---|
| EP (1 valid + 2 invalid reps) | {-1, 50, 101} |
| BVA (boundary ± 1, both ends) | {-1, 0, 1, 99, 100, 101} |
| Shared (counted once) | -1, 101 |
| **Union (unique values)** | **{-1, 0, 1, 50, 99, 100, 101}** |

Final answer: **7 unique test values**.

*Coverage note: the qualitative distinction between black-box, white-box, and grey-box testing (what knowledge the tester has, and who performs each) is conceptual — this module's calculable content is test-case-count arithmetic for EP/BVA, as above.*

</details>

---

## Module 4: Testing Types and TDD

**16.** A 500-test regression suite (0.8 sec/test) runs after every code change; the team makes 15 changes/day. What is the total daily regression-testing time?

A. ≈1.67 hours/day
B. ≈6.67 min/day
C. ≈400 sec/day
D. ≈100 sec/day

<details><summary>Answer</summary>

**A — ≈1.67 hours/day.** Regression suites re-run on every change to catch newly-introduced defects in previously-working code; total daily cost scales with both the per-run suite time and how many times per day the team triggers a run.

Formula: `daily time = (tests × time/test) × changes/day`

Step 1 (one run: 500 × 0.8 sec = 400 sec ≈ 6.67 min) → Step 2 (× 15 runs/day: 6.67 × 15 ≈ 100 min) → Result: 100 min ≈ **1.67 hours/day**.

Final answer: **≈1.67 hours/day**.

</details>

**17.** A feature requires 12 TDD red-green-refactor cycles, each averaging 8 minutes. How long does pure TDD cycle time take for the full feature?

A. 96 min (1.6 hours)
B. 12 min
C. 8 min
D. 144 min

<details><summary>Answer</summary>

**A — 96 min (1.6 hours).** TDD's red-green-refactor loop (write a failing test, make it pass, clean up) repeats once per small increment of functionality; total cycle time is just the number of cycles times the average time per cycle.

Formula: `total time = cycles × time per cycle`

Step 1 (12 cycles) → Step 2 (8 min/cycle) → Result: `12 × 8 = 96 min`.

Final answer: **96 min = 1.6 hours**.

</details>

**18.** A test suite makes 300 calls to a real external API at 2 sec/call (network latency). Mocking the API drops each call to 2 ms. What time is saved by mocking?

A. ≈10 min saved
B. ≈5 min saved
C. ≈1 min saved
D. ≈0.6 sec saved

<details><summary>Answer</summary>

**A — ≈10 min saved.** Mocking replaces slow, flaky real dependencies (network calls) with fast in-memory stand-ins, so test-suite run time drops roughly to the compute cost alone — the savings is the difference between the real-call total and the mocked-call total.

Formula: `time = calls × time/call`; `savings = real time − mocked time`

| Mode | Calculation | Time |
|---|---|---|
| Real API | 300 × 2 sec | 600 sec = 10 min |
| Mocked | 300 × 0.002 sec | 0.6 sec (negligible) |
| **Savings** | 600 − 0.6 | **≈600 sec ≈ 10 min** |

Final answer: **≈10 minutes saved**.

</details>

**19.** A full regression suite has 500 tests; a smoke-test subset uses just 4% of them. How many smoke tests run?

A. 20
B. 50
C. 4
D. 200

<details><summary>Answer</summary>

**A — 20.** A smoke test is a small, fast subset of the full suite run to quickly confirm the build isn't fundamentally broken before investing in the full regression run — its size is just a percentage of the full suite.

Formula: `smoke tests = full suite × percentage`

Step 1 (full suite = 500) → Step 2 (smoke = 4%) → Result: `500 × 0.04 = 20`.

Final answer: **20 smoke tests**.

</details>

**20.** After a small bug fix, a sanity check runs only the 2 directly-affected test modules out of 20 total (10 tests/module average). How many tests run in the sanity check, versus the full suite's 200 tests?

A. 20 tests (10% of the full 200)
B. 200 tests (full suite)
C. 2 tests
D. 10 tests

<details><summary>Answer</summary>

**A — 20 tests (10% of the full 200).** A sanity check is narrower than a smoke test: it re-runs only the modules directly touched by a fix, trading breadth for speed — its size depends on how many modules were touched and how many tests live in each.

Formula: `sanity tests = affected modules × tests/module`; `% of full suite = sanity tests / full suite tests`

| Quantity | Calculation | Result |
|---|---|---|
| Sanity-check tests | 2 modules × 10 tests/module | 20 |
| Full suite | 20 modules × 10 tests/module | 200 |
| % of full suite | 20 / 200 | 10% |

Final answer: **20 tests, i.e. 10% of the full 200-test suite**.

</details>

**21.** Without TDD, a feature costs 3 h coding + 2 h separate testing + 1 h post-release bug-fixing `= 6 h` total. With TDD, the same feature costs 4.5 h (tests+code interleaved) + 0.25 h bug-fixing `= 4.75 h` total. How much time does TDD save?

A. 1.25 hours
B. 0.5 hours
C. 0 hours (equal)
D. TDD is slower

<details><summary>Answer</summary>

**A — 1.25 hours.** TDD front-loads testing effort into the coding phase itself, which costs more upfront but sharply cuts the expensive post-release bug-fixing phase — comparing total end-to-end cost (coding + testing + fixing) across both approaches shows the net time saved.

Formula: `savings = (no-TDD total time) − (TDD total time)`

| Approach | Coding | Testing | Bug-fixing | Total |
|---|---|---|---|---|
| Without TDD | 3 h | 2 h | 1 h | 6 h |
| With TDD | 4.5 h (interleaved) | — | 0.25 h | 4.75 h |

Savings = 6 − 4.75 = 1.25 h.

Final answer: **TDD saves 1.25 hours**.

</details>

---

## Module 5: Code Coverage and Code Quality

**22.** A function has 50 executable statements; tests execute 42 of them. What is the statement coverage?

A. 84%
B. 42%
C. 50%
D. 8%

<details><summary>Answer</summary>

**A — 84%.** Statement coverage measures the fraction of executable lines of code that were run by at least one test — it's the simplest (and weakest) coverage metric, since it says nothing about which *values* those lines ran with.

Formula: `statement coverage = statements executed / total statements`

Step 1 (executed = 42) → Step 2 (total = 50) → Result: `42/50 = 0.84`.

Final answer: **84% statement coverage**.

</details>

**23.** A function has 20 decision branches; tests exercise 16 of them. What is the branch coverage?

A. 80%
B. 16%
C. 20%
D. 4%

<details><summary>Answer</summary>

**A — 80%.** Branch coverage is stricter than statement coverage: it measures the fraction of decision outcomes (both the true and false side of each if/while/etc.) that were actually exercised, catching cases where a line ran but one of its branches never did.

Formula: `branch coverage = branches exercised / total branches`

Step 1 (exercised = 16) → Step 2 (total = 20) → Result: `16/20 = 0.80`.

Final answer: **80% branch coverage**.

</details>

**24.** A function `return a/b;` has exactly 1 executable statement. A test with `a=10, b=2` achieves what statement coverage, and does it catch the `b=0` division-by-zero bug?

A. 100% coverage; the bug is NOT caught
B. 50% coverage; the bug is caught
C. 100% coverage; the bug is caught
D. 0% coverage; the bug is NOT caught

<details><summary>Answer</summary>

**A — 100% coverage; the bug is NOT caught.** This is the canonical illustration of coverage's key limitation: coverage metrics track which *lines/branches executed*, never which *input values* were tried on them — so a function can report full coverage while a specific bad input (like `b=0`) is never exercised.

Formula: `statement coverage = statements executed / total statements` (value-independent)

Step 1 (1 executable statement, `a=10, b=2` runs it) → Step 2 (statements executed = 1 of 1) → Result: coverage = 1/1 = 100%.
Step 3 (separately, check whether `b=0` was ever passed in) → Result: it was not, so the division-by-zero defect is never triggered.

Final answer: **100% statement coverage, but the bug is NOT caught** — "100% coverage" is about code reached, not values tried.

</details>

**25.** A function has 2 independent if-statements (4 individual branches total), but their combinations create `2×2=4` distinct execution paths. Minimal branch coverage needs as few as 2 well-chosen tests (e.g. `(T,T)` and `(F,F)`) to hit all 4 branches; full path coverage needs all 4 combinations tested. How many more test cases does full path coverage need versus minimal branch coverage?

A. 2 more (path=4 total; branch=2 total)
B. 0 more (same)
C. 4 more
D. 8 more

<details><summary>Answer</summary>

**A — 2 more (path=4 total; branch=2 total).** Path coverage is stricter than branch coverage: branch coverage only requires each individual branch to be hit at least once (achievable with as few as 2 cleverly chosen tests), while path coverage requires every *combination* of branches across the statements to be exercised — with 2 independent 2-way decisions, that's `2×2=4` distinct paths.

Formula: `path coverage tests = 2ⁿ` (n independent binary decisions); `branch coverage tests (minimal) ≈ 2`

| Coverage type | Test cases needed |
|---|---|
| Minimal branch coverage | 2 — e.g. (T,T), (F,F) |
| Full path coverage | 4 — (T,T), (T,F), (F,T), (F,F) |

Difference = 4 − 2 = 2.

Final answer: **2 additional test cases** for full path coverage versus minimal branch coverage.

</details>

**26.** A module has 5,000 lines of code and 23 defects found in testing. What is its defect density (defects per KLOC)?

A. 4.6 defects/KLOC
B. 23 defects/KLOC
C. 0.0046 defects/KLOC
D. 230 defects/KLOC

<details><summary>Answer</summary>

**A — 4.6 defects/KLOC.** Defect density normalizes defect count by code size (per thousand lines of code, KLOC), making quality comparable across modules of very different sizes — raw defect counts alone can't do that.

Formula: `defect density = defects / (LOC / 1,000)`

Step 1 (LOC = 5,000 → 5 KLOC) → Step 2 (defects = 23) → Result: `23 / 5 = 4.6`.

Final answer: **4.6 defects/KLOC**.

</details>

**27.** Module A: 10,000 LOC, 15 defects (1.5/KLOC). Module B: 2,000 LOC, 8 defects (4/KLOC). Which module has the *worse* defect density, despite fewer absolute defects?

A. Module B (4 vs. 1.5 defects/KLOC — worse despite fewer absolute defects)
B. Module A (more absolute defects)
C. They are equal
D. Cannot be compared

<details><summary>Answer</summary>

**A — Module B (4 vs. 1.5 defects/KLOC — worse despite fewer absolute defects).** Same normalization as MCQ 26: defect density divides each module's defects by its own size in KLOC, so a small module with a modest absolute defect count can still turn out proportionally buggier than a much larger module with more total defects.

Formula: `defect density = defects / (LOC / 1,000)`

| Module | LOC | Defects | Density |
|---|---|---|---|
| A | 10,000 (10 KLOC) | 15 | 15/10 = 1.5/KLOC |
| B | 2,000 (2 KLOC) | 8 | 8/2 = 4.0/KLOC |

Final answer: **Module B is worse** (4.0 vs. 1.5 defects/KLOC) despite having far fewer absolute defects — proof that density, not raw count, is the meaningful comparison.

</details>

**28.** Improving coverage from 70%→80% took 20 hours (2 hrs/point). Improving from 90%→95% took 35 hours (7 hrs/point). How much more expensive is each percentage point at the higher coverage range?

A. 3.5× more expensive
B. Equally expensive
C. 2× cheaper
D. 7× more expensive

<details><summary>Answer</summary>

**A — 3.5× more expensive.** Coverage improvement shows diminishing returns: the last few percentage points near 100% are usually hard-to-reach error-handling and edge-case code, so each additional point costs far more engineering time than points gained from a lower baseline.

Formula: `cost per point = hours spent / percentage points gained`; `ratio = higher-range cost-per-point / lower-range cost-per-point`

| Range | Hours | Points gained | Cost/point |
|---|---|---|---|
| 70% → 80% | 20 h | 10 | 20/10 = 2 h/point |
| 90% → 95% | 35 h | 5 | 35/5 = 7 h/point |

Ratio = 7 / 2 = 3.5.

Final answer: **each point costs 3.5× more** in the higher coverage range.

</details>

**29.** A mutation-testing tool introduces 50 code mutants; the existing test suite catches (kills) 41 of them. What is the mutation score?

A. 82%
B. 41%
C. 50%
D. 18%

<details><summary>Answer</summary>

**A — 82%.** Mutation testing deliberately injects small code defects ("mutants") and checks whether the test suite fails (kills the mutant) — the mutation score measures whether tests actually *assert* on behavior, not merely execute the code, making it a stronger signal of test-suite effectiveness than plain coverage.

Formula: `mutation score = mutants killed / total mutants`

Step 1 (mutants introduced = 50) → Step 2 (mutants killed = 41) → Result: `41/50 = 0.82`.

Final answer: **82% mutation score**.

</details>

---

## Module 6: Defect Management and Test Automation in CI/CD

**30.** A defect spends 2 h in New, 4 h in Assigned, 6 h in In-Progress (actual fix), 1 h in Ready-For-Test, 3 h in Testing before Closed. What is the total lifecycle time, and what % was actual fix work?

A. 16 hours total; 37.5% was actual fix work
B. 16 hours total; 100% was fix work
C. 6 hours total; 100% fix work
D. 16 hours total; 6% fix work

<details><summary>Answer</summary>

**A — 16 hours total; 37.5% was actual fix work.** A defect's lifecycle includes queueing/handoff states (New, Assigned, Ready-For-Test) in addition to the actual work states (fixing, testing) — summing all stage durations gives total lifecycle time, and isolating the fix-work stage shows how much of that time was genuinely productive versus overhead.

Formula: `total time = Σ stage durations`; `fix-work % = fix stage time / total time`

| Stage | Hours |
|---|---|
| New | 2 |
| Assigned | 4 |
| In-Progress (fix) | 6 |
| Ready-For-Test | 1 |
| Testing | 3 |
| **Total** | **16** |

Fix-work % = 6/16 = 37.5%.

Final answer: **16 hours total lifecycle; 37.5% was actual fix work** — the rest is waiting/handoff overhead.

</details>

**31.** Automating a test costs 8 hours up-front + 0.02 hours/re-run; it runs 50 times over the project. Running it manually each time costs 0.5 hours/run. What is the total cost of each approach, and the savings from automating?

A. Automated=9 h; manual=25 h; savings=16 h
B. Automated=8 h; manual=25 h; savings=17 h
C. Equal cost
D. Automation is more expensive

<details><summary>Answer</summary>

**A — Automated = 9 h; manual = 25 h; savings = 16 h.** Test automation trades a fixed upfront investment (writing the automated test) for a much lower marginal cost per re-run, versus manual testing where every run costs the same — comparing total cost over a fixed number of runs shows whether that investment paid off.

Formula: `automated cost = setup + (runs × cost/run)`; `manual cost = runs × cost/run`

| Approach | Calculation | Total |
|---|---|---|
| Automated | 8 h + (50 × 0.02 h) | 8 + 1 = 9 h |
| Manual | 50 × 0.5 h | 25 h |
| **Savings** | 25 − 9 | **16 h** |

Final answer: **Automated costs 9 h, manual costs 25 h — automation saves 16 h**.

</details>

**32.** Using the same cost structure (automation: 8 h setup + 0.02 h/run; manual: 0.5 h/run), at what run count does automation become cheaper than manual?

A. 17 runs
B. 8 runs
C. 25 runs
D. 50 runs

<details><summary>Answer</summary>

**A — 17 runs.** This finds the break-even point where automation's fixed setup cost has been paid back by its lower per-run marginal cost — before that point manual testing is actually cheaper; after it, automation wins and keeps winning by a growing margin.

Formula: `set automated cost = manual cost, solve for N`: `8 + 0.02N = 0.5N → 8 = 0.48N → N = 16.67`

| Run count (N) | Automated cost | Manual cost | Cheaper |
|---|---|---|---|
| 16 | 8 + 0.32 = 8.32 h | 0.5 × 16 = 8.00 h | Manual |
| 17 | 8 + 0.34 = 8.34 h | 0.5 × 17 = 8.50 h | Automated |

Final answer: automation becomes cheaper starting at the **17th run**.

</details>

**33.** A CI pipeline has a 10-minute total budget; the build stage takes 3 min. Unit tests take 30 sec and integration tests take 4 min. How much time remains for any additional stages (e.g., linting, security scan)?

A. 2.5 min
B. 3 min
C. 7 min
D. 0.5 min

<details><summary>Answer</summary>

**A — 2.5 min.** A CI pipeline's fixed total budget must be divided across its stages; whatever isn't consumed by the required stages is the slack available for additional ones like linting or security scanning.

Formula: `remaining = total budget − Σ stage times`

| Stage | Time |
|---|---|
| Build | 3 min |
| Unit tests | 0.5 min |
| Integration tests | 4 min |
| Used so far | 7.5 min |
| Total budget | 10 min |
| **Remaining** | **10 − 7.5 = 2.5 min** |

Final answer: **2.5 minutes remain** for additional stages.

</details>

**34.** 10% of a team's 20 daily CI runs trigger a flaky-test retry cascade, each needing 2 extra full-suite reruns at 15 min each. How much extra daily CI time is wasted on these retries?

A. 1 hour/day wasted
B. 2 hours/day
C. 30 min/day
D. 3 hours/day

<details><summary>Answer</summary>

**A — 1 hour/day wasted.** Flaky tests (tests that fail intermittently without a real code defect) trigger automatic retries that consume CI capacity without producing useful signal — the daily waste scales with how many runs trigger the cascade, how many reruns each cascade needs, and how long each rerun takes.

Formula: `wasted time = (total runs × flaky%) × reruns/incident × time/rerun`

Step 1 (affected runs = 20 × 0.10 = 2) → Step 2 (× 2 reruns each = 4 reruns) → Step 3 (× 15 min/rerun) → Result: `4 × 15 = 60 min = 1 hour`.

Final answer: **1 hour/day wasted** on flaky-test retry cascades.

</details>

---

## Module 7: Non-Functional Testing

**35.** A load test simulates 500 concurrent users, each sending 2 requests/sec. What total load (RPS) must the system handle?

A. 1,000 RPS
B. 500 RPS
C. 250 RPS
D. 2 RPS

<details><summary>Answer</summary>

**A — 1,000 RPS.** Total system load under concurrent-user load testing is the number of simulated users times each user's request rate — this is the throughput the system under test must actually sustain.

Formula: `total RPS = concurrent users × requests/sec per user`

Step 1 (users = 500) → Step 2 (rate = 2 req/sec/user) → Result: `500 × 2 = 1,000`.

Final answer: **1,000 RPS**.

</details>

**36.** A load test's p95 latency is 800 ms (95% of requests complete within it). Out of 1,000 requests, how many took *longer* than 800 ms?

A. 50
B. 950
C. 5
D. 100

<details><summary>Answer</summary>

**A — 50.** By definition, the p95 latency is the value below which 95% of requests fall — so exactly 5% of requests are expected to take longer than it, regardless of the specific millisecond value.

Formula: `requests over threshold = total requests × (1 − percentile/100)`

Step 1 (percentile = 95th, so 5% exceed it) → Step 2 (total = 1,000) → Result: `1,000 × 0.05 = 50`.

Final answer: **50 requests** exceed 800 ms.

</details>

**37.** A stress test increases load by 100 RPS every 5 minutes, starting at 200 RPS. The system fails during the 7th step. What RPS level caused the failure, and how much time had elapsed at the *start* of that step?

A. 800 RPS; 30 minutes elapsed (6 completed steps)
B. 700 RPS; 30 minutes
C. 900 RPS; 40 minutes
D. 200 RPS; 5 minutes

<details><summary>Answer</summary>

**A — 800 RPS; 30 minutes elapsed (6 completed steps).** A stress test ramps load in fixed increments over fixed time intervals until the system breaks; the RPS at any given step follows an arithmetic progression, and the elapsed time at the *start* of a step equals the number of previously-completed full intervals.

Formula: `RPS at step k = starting RPS + step size × (k − 1)`; `elapsed time = (k − 1) × interval length`

| Quantity | Calculation | Result |
|---|---|---|
| RPS at step 7 | 200 + 100 × (7−1) | 200 + 600 = 800 RPS |
| Elapsed time at start of step 7 | 6 completed steps × 5 min | 30 min |

Final answer: **800 RPS caused the failure, after 30 minutes elapsed**.

</details>

**38.** A security scanner flags 200 potential vulnerabilities; manual review confirms only 35 are actually exploitable. What is the scanner's false-positive rate?

A. 82.5%
B. 17.5%
C. 35%
D. 65%

<details><summary>Answer</summary>

**A — 82.5%.** A false-positive rate measures how often a detection tool flags something that turns out not to be a real issue — critical for scanners, since a high false-positive rate drowns the real findings in noise and erodes trust in the tool.

Formula: `false-positive rate = (flagged − confirmed) / flagged`

Step 1 (flagged = 200) → Step 2 (confirmed real = 35, so false = 200−35=165) → Result: `165/200 = 0.825`.

Final answer: **82.5% false-positive rate**.

</details>

**39.** A system handles 2,000 RPS at 70% CPU utilization. Using linear extrapolation, at what RPS would the system reach 100% utilization (its theoretical max)?

A. ≈2,857 RPS
B. 2,000 RPS
C. 2,800 RPS
D. 3,500 RPS

<details><summary>Answer</summary>

**A — ≈2,857 RPS.** Linear extrapolation assumes CPU utilization scales proportionally with RPS — if a known (RPS, utilization) point is on that line, you can scale up to find the RPS where utilization would hit 100%, giving a rough estimate of theoretical maximum throughput.

Formula: `RPS at 100% ≈ current RPS / current utilization`

Step 1 (current RPS = 2,000) → Step 2 (current utilization = 70% = 0.7) → Result: `2,000 / 0.7 ≈ 2,857`.

Final answer: **≈2,857 RPS** at the theoretical 100% CPU ceiling.

</details>

**40.** A spike to 5× normal traffic degrades service for 90 seconds while auto-scaling provisions capacity. This happens 3 times/day on average. What is the total daily degraded-service time?

A. 4.5 min/day
B. 90 sec/day
C. 270 min/day
D. 3 min/day

<details><summary>Answer</summary>

**A — 4.5 min/day.** Each traffic spike degrades service for a fixed duration while auto-scaling catches up; total daily degraded time is simply that per-incident duration times how often the spike occurs per day.

Formula: `daily degraded time = incidents/day × degraded duration/incident`

Step 1 (3 spikes/day) → Step 2 (90 sec each) → Result: `3 × 90 = 270 sec = 4.5 min`.

Final answer: **4.5 minutes/day** of degraded service.

</details>

**41.** A security test plan covers 7 of the 10 OWASP Top 10 categories with dedicated test cases. What percentage coverage is this, and how many categories remain untested?

A. 70% covered; 3 uncovered
B. 30% covered; 7 uncovered
C. 70% covered; 7 uncovered
D. 100% covered; 0 uncovered

<details><summary>Answer</summary>

**A — 70% covered; 3 uncovered.** Security test coverage against a standard checklist (like the OWASP Top 10) is measured as the fraction of categories with dedicated test cases — the remainder represents known, unaddressed risk categories.

Formula: `% covered = categories tested / total categories`; `uncovered = total − tested`

Step 1 (tested = 7, total = 10) → Step 2 (% covered = 7/10 = 70%) → Step 3 (uncovered = 10 − 7 = 3) → Result.

Final answer: **70% covered; 3 categories remain untested**.

</details>

---

## Module 8: SRE Fundamentals and the Four Golden Signals

**42.** A service's p99 latency is 500 ms. Out of 1 million daily requests, approximately how many experience latency at or above the p99 threshold?

A. 10,000
B. 1,000
C. 100,000
D. 500,000

<details><summary>Answer</summary>

**A — 10,000.** The p99 latency is, by definition, the value at which 99% of requests complete faster — so exactly 1% of all requests are expected to sit at or above that threshold.

Formula: `requests at/above percentile = total requests × (1 − percentile/100)`

Step 1 (percentile = 99th, so 1% at/above it) → Step 2 (total = 1,000,000) → Result: `1,000,000 × 0.01 = 10,000`.

Final answer: **10,000 requests**.

</details>

**43.** Traffic (QPS) grows from 5,000 to 8,000 over 6 months, assumed linear. What is the average monthly growth rate?

A. 500 QPS/month
B. 3,000 QPS/month
C. 1,000 QPS/month
D. 8,000 QPS/month

<details><summary>Answer</summary>

**A — 500 QPS/month.** Average growth rate under a linear-growth assumption is simply the total change divided by the number of time periods over which it occurred — a standard capacity-planning input.

Formula: `growth rate = (end value − start value) / number of periods`

Step 1 (end = 8,000, start = 5,000, Δ = 3,000) → Step 2 (periods = 6 months) → Result: `3,000 / 6 = 500`.

Final answer: **500 QPS/month**.

</details>

**44.** Out of 1,000,000 daily requests, 2,500 return HTTP 5xx errors. What is the error rate, and how does it compare to a 0.1% SLO threshold?

A. 0.25% — exceeds the 0.1% threshold by 2.5×
B. 0.025% — under threshold
C. 2.5% — 25× over
D. 0.1% — exactly at threshold

<details><summary>Answer</summary>

**A — 0.25% — exceeds the 0.1% threshold by 2.5×.** The error rate is one of the four golden signals; it's the fraction of requests that failed (HTTP 5xx), and comparing it against an SLO threshold shows how far out of target the service currently is.

Formula: `error rate = failed requests / total requests`; `multiple over threshold = error rate / threshold`

Step 1 (failed = 2,500, total = 1,000,000 → error rate = 0.25%) → Step 2 (threshold = 0.1%) → Result: `0.25 / 0.1 = 2.5`.

Final answer: **0.25% error rate — 2.5× over the 0.1% SLO threshold**.

</details>

**45.** A service runs at 85% CPU utilization at peak, with a saturation alert threshold at 90%. How much headroom remains (percentage points), and roughly what % traffic increase (assuming linear CPU scaling) would trigger the alert?

A. 5 points headroom; ≈5.9% traffic increase triggers it
B. 10 points; 10%
C. 5 points; 15%
D. 15 points; 5%

<details><summary>Answer</summary>

**A — 5 points headroom; ≈5.9% traffic increase triggers it.** Saturation headroom is the gap between current utilization and the alert threshold; converting that gap into a *traffic* increase (assuming roughly linear CPU scaling with load) shows how little extra traffic it would take to breach the alert.

Formula: `headroom (points) = threshold − current`; `traffic increase % = (threshold / current) − 1`

| Quantity | Calculation | Result |
|---|---|---|
| Headroom | 90 − 85 | 5 points |
| Traffic increase to trigger alert | 90/85 − 1 | ≈0.0588 ≈ 5.9% |

Final answer: **5 percentage points of headroom; only ≈5.9% more traffic would trigger the saturation alert**.

</details>

**46.** During an incident, p99 latency jumps 4× while saturation rises from 80% to 98%, against a 95% capacity limit. Is the service saturation-bound, and by how much did it exceed the limit?

A. Yes — exceeded the 95% limit by 3 percentage points
B. No — still under the limit
C. Yes — exceeded by 18 points
D. Cannot be determined

<details><summary>Answer</summary>

**A — Yes — exceeded the 95% limit by 3 percentage points.** Saturation (one of the four golden signals) measures how "full" a system's constrained resource is; when it crosses the defined capacity limit, the system is saturation-bound, and latency degradation (the 4× p99 jump here) is a typical symptom of operating past that limit.

Formula: `excess = actual saturation − capacity limit`

Step 1 (actual saturation during incident = 98%) → Step 2 (capacity limit = 95%) → Result: `98 − 95 = 3` percentage points.

Final answer: **Yes, saturation-bound — exceeded the 95% limit by 3 percentage points**.

*Coverage note: what SRE is, and how it differs from traditional Ops/DevOps, is a conceptual/organizational distinction — this module's calculable content is the four golden signals' arithmetic, as above.*

</details>

---

## Module 9: SLIs, SLOs, SLAs, and Error Budgets

**47.** An SLI (measured availability) for a month is 99.95%; the SLO target is ≥99.9%. Does this meet the SLO, and by what margin?

A. Yes — meets the SLO, margin=0.05 percentage points
B. No — fails the SLO
C. Yes — margin=0.1 points
D. Exactly at threshold

<details><summary>Answer</summary>

**A — Yes — meets the SLO, margin = 0.05 percentage points.** An SLI is the actually-measured value of a signal (here, availability); it meets its SLO when it is at or above the target, and the margin is simply how much better than the minimum target it performed.

Formula: `margin = measured SLI − SLO target`

Step 1 (measured SLI = 99.95%) → Step 2 (SLO target = 99.9%) → Result: `99.95 − 99.9 = 0.05`.

Final answer: **Meets the SLO, with a 0.05-percentage-point margin**.

</details>

**48.** An SLA guarantees ≥99.5% availability over a 30-day month (43,200 min), with penalties below that. Actual availability was 99.3%. Is this an SLA breach, and by how many minutes of excess downtime?

A. Yes — ≈86.4 minutes of excess downtime
B. No — within SLA
C. Yes — ≈216 minutes excess
D. Yes — ≈302 minutes excess

<details><summary>Answer</summary>

**A — Yes — ≈86.4 minutes of excess downtime.** An SLA ties availability guarantees to penalties; to check for breach, convert both the guaranteed minimum and the actual measured availability into downtime minutes over the period, then compare — the excess is how much more unavailability occurred than was contractually allowed.

Formula: `downtime minutes = period minutes × (1 − availability)`; `excess = actual downtime − allowed downtime`

| Scenario | Calculation | Downtime |
|---|---|---|
| Allowed (99.5% SLA) | 43,200 × (1 − 0.995) = 43,200 × 0.005 | 216 min |
| Actual (99.3% measured) | 43,200 × (1 − 0.993) = 43,200 × 0.007 | 302.4 min |
| **Excess** | 302.4 − 216 | **86.4 min** |

Final answer: **Yes, SLA breach — ≈86.4 minutes of excess downtime**.

</details>

**49.** An SLO of 99.9% availability over a 30-day month (43,200 min) — what is the total error budget (allowed unavailability) in minutes?

A. 43.2 min
B. 4.32 min
C. 432 min
D. 4,320 min

<details><summary>Answer</summary>

**A — 43.2 min.** The error budget is the flip side of an SLO: it's the total amount of unreliability (downtime, in this case) the service is *allowed* to have in a period while still meeting its target — it converts a reliability percentage into a concrete, spendable time budget.

Formula: `error budget (minutes) = period minutes × (1 − SLO)`

Step 1 (period = 30 days = 43,200 min) → Step 2 (SLO = 99.9% → allowed unavailability = 1 − 0.999 = 0.001) → Result: `43,200 × 0.001 = 43.2`.

Final answer: **43.2 minutes** error budget per month.

</details>

**50.** Using the 43.2-minute budget from MCQ 49, an incident on the 10th of the month consumed 28 minutes. How much budget remains for the rest of the month?

A. 15.2 min
B. 28 min
C. 43.2 min
D. 71.2 min

<details><summary>Answer</summary>

**A — 15.2 min.** Error budgets are spent (not replenished mid-period) as incidents consume downtime — remaining budget is simply the starting budget minus whatever has already been consumed.

Formula: `remaining budget = total budget − consumed`

Step 1 (total budget = 43.2 min, from MCQ 49) → Step 2 (consumed by incident = 28 min) → Result: `43.2 − 28 = 15.2`.

Final answer: **15.2 minutes remaining**.

</details>

**51.** Using the same 43.2-minute monthly budget, if incidents consume budget at a constant rate of 2 minutes/day, how many days until the budget is fully exhausted?

A. 21.6 days
B. 30 days
C. 43.2 days
D. 15 days

<details><summary>Answer</summary>

**A — 21.6 days.** If budget is consumed at a steady daily rate, the time to full exhaustion is just the total budget divided by that daily burn rate — the same logic used to forecast when an SLO will be breached if current incident trends continue.

Formula: `days to exhaustion = total budget / daily burn rate`

Step 1 (total budget = 43.2 min) → Step 2 (burn rate = 2 min/day) → Result: `43.2 / 2 = 21.6`.

Final answer: **21.6 days** until the budget is exhausted.

</details>

**52.** A team's policy freezes new feature releases once >75% of the error budget is consumed. Using the 43.2-minute budget, at what consumed-minutes threshold does the freeze trigger?

A. 32.4 min
B. 10.8 min
C. 21.6 min
D. 43.2 min

<details><summary>Answer</summary>

**A — 32.4 min.** Release-freeze policies gate feature velocity on budget consumption — once a defined fraction of the monthly budget is spent, the team stops shipping new risk until the budget resets, protecting what little reliability headroom remains.

Formula: `freeze threshold (minutes) = total budget × freeze percentage`

Step 1 (total budget = 43.2 min) → Step 2 (freeze trigger = 75%) → Result: `43.2 × 0.75 = 32.4`.

Final answer: **32.4 minutes consumed** triggers the freeze.

</details>

**53.** A "three nines" SLO (99.9%) gives a 43.2 min/month budget (MCQ 49). A "four nines" SLO (99.99%) gives `43,200 × (1−0.9999) = 4.32` min/month. What is the budget reduction factor moving from three nines to four nines?

A. 10× smaller budget
B. 10× larger
C. Equal
D. 100× smaller

<details><summary>Answer</summary>

**A — 10× smaller budget.** Each additional "nine" of reliability target (99.9% → 99.99%) reduces allowed unavailability by roughly an order of magnitude, since the unavailability fraction itself (1 − SLO) shrinks by 10× — a key reason pushing for extra nines gets dramatically harder and more expensive each time.

Formula: `budget ratio = budget at lower SLO / budget at higher SLO`

| SLO | Unavailability | Monthly budget |
|---|---|---|
| 99.9% (three nines) | 0.001 | 43,200 × 0.001 = 43.2 min |
| 99.99% (four nines) | 0.0001 | 43,200 × 0.0001 = 4.32 min |

Ratio = 43.2 / 4.32 = 10.

Final answer: **10× smaller budget** moving from three nines to four nines.

</details>

**54.** A user-facing 99.9% SLO depends on 3 backend services in series, each independently at 99.97%. What is the combined theoretical availability of the chain, and does it meet the 99.9% target?

A. ≈99.91% — just meets the 99.9% target, with a slim margin
B. ≈99.97% — comfortably exceeds it
C. ≈99.7% — fails to meet it
D. ≈100% — perfect

<details><summary>Answer</summary>

**A — ≈99.91% — just meets the 99.9% target, with a slim margin.** When services are chained in series, the overall system is only as available as the *product* of each dependency's availability — failures compound multiplicatively, so even high-availability components combine into a noticeably lower-availability chain.

Formula: `combined availability = a₁ × a₂ × a₃ × ... × aₙ`

| Step | Calculation | Running value |
|---|---|---|
| Service 1 × Service 2 | 0.9997 × 0.9997 | 0.99940009 |
| × Service 3 | 0.99940009 × 0.9997 | ≈0.999100 |

Final answer: **≈99.91% combined availability** — it just clears the 99.9% target, but only barely, illustrating how availability degrades across a serial dependency chain.

</details>

**55.** A latency SLO states "95% of requests must complete under 300 ms" over a 30-day window with 10 million total requests. How many requests are *allowed* to exceed 300 ms while still meeting this SLO?

A. 500,000
B. 50,000
C. 9,500,000
D. 100,000

<details><summary>Answer</summary>

**A — 500,000.** A latency SLO expressed as "X% of requests must complete under a threshold" implicitly allows the remaining (100−X)% to exceed it while still meeting the SLO — multiplying that allowed fraction by total request volume gives the number of requests that may legitimately miss the target.

Formula: `allowed slow requests = total requests × (1 − SLO%)`

Step 1 (SLO = 95% under 300 ms, so 5% may exceed it) → Step 2 (total requests = 10,000,000) → Result: `10,000,000 × 0.05 = 500,000`.

Final answer: **500,000 requests** are allowed to exceed 300 ms.

</details>

**56.** A 43.2-minute budget is exhausted via 3 incidents averaging 14.4 min each (`3×14.4=43.2`) in one month, versus 6 incidents averaging 7.2 min each (`6×7.2=43.2`) in another. Is the budget consumption the same in both scenarios, despite the different incident counts?

A. Yes — identical 43.2 min consumed regardless of incident count
B. No — 6 incidents consume more
C. No — 3 incidents consume more
D. Cannot be compared

<details><summary>Answer</summary>

**A — Yes — identical 43.2 min consumed regardless of incident count.** Error budgets are measured purely in cumulative downtime, not number of incidents — a few long outages and many short ones can consume exactly the same budget, which is why incident *frequency* alone is not what the budget tracks.

Formula: `total consumed = incidents × average duration`

| Scenario | Calculation | Total consumed |
|---|---|---|
| 3 incidents | 3 × 14.4 min | 43.2 min |
| 6 incidents | 6 × 7.2 min | 43.2 min |

Final answer: **Yes — both scenarios consume the identical 43.2-minute budget**, despite the different incident counts.

</details>

---

## Module 10: Toil, On-Call, and Incident Management

**57.** An SRE spends 4 hours of an 8-hour workday on repetitive, manual, automatable work (toil). What percentage of their day is toil, relative to Google's commonly-cited "keep toil below 50%" guideline?

A. 50% — exactly at the guideline threshold
B. 25% — well under
C. 75% — clearly over
D. 100%

<details><summary>Answer</summary>

**A — 50% — exactly at the guideline threshold.** Toil is manual, repetitive, automatable operational work that scales linearly with service growth rather than being engineered away — Google's SRE guidance caps it at under 50% of an SRE's time so the rest can go to engineering work that actually improves reliability long-term.

Formula: `toil % = toil hours / total work hours`

Step 1 (toil hours = 4) → Step 2 (workday = 8 h) → Result: `4/8 = 0.50`.

Final answer: **50% toil** — exactly at the commonly-cited ceiling, not comfortably under it.

</details>

**58.** A service had 5 incidents in a quarter, resolved in 30, 45, 20, 90, and 15 minutes. What is the Mean Time To Resolve (MTTR)?

A. 40 min
B. 50 min
C. 30 min
D. 45 min

<details><summary>Answer</summary>

**A — 40 min.** MTTR (Mean Time To Resolve/Repair) is the average duration of incidents over a period — a core SRE health metric for how quickly the team restores service once something breaks.

Formula: `MTTR = Σ resolution times / number of incidents`

Step 1 (sum: 30+45+20+90+15 = 200) → Step 2 (count = 5) → Result: `200/5 = 40`.

Final answer: **MTTR = 40 minutes**.

</details>

**59.** A service ran for 2,160 hours (90 days) and experienced 6 evenly-spaced failures. What is the Mean Time Between Failures (MTBF)?

A. 360 hours
B. 2,160 hours
C. 6 hours
D. 180 hours

<details><summary>Answer</summary>

**A — 360 hours.** MTBF (Mean Time Between Failures) measures average service uptime between consecutive failures — unlike MTTR, which measures how fast you recover, MTBF measures how often things break in the first place.

Formula: `MTBF = total operating time / number of failures`

Step 1 (operating time = 2,160 hours) → Step 2 (failures = 6) → Result: `2,160/6 = 360`.

Final answer: **MTBF = 360 hours**.

</details>

**60.** A Sev-1 incident needs acknowledgment within 5 min; if the primary on-call misses it, it escalates to secondary after 5 more min (10 min total), then to the engineering manager after another 10 min (20 min total). If the full escalation chain is needed, how much time elapses before the manager is engaged?

A. 20 min
B. 10 min
C. 5 min
D. 15 min

<details><summary>Answer</summary>

**A — 20 min.** Escalation chains add response time sequentially at each tier when the prior tier doesn't acknowledge in time — total elapsed time before a given tier is engaged is the sum of every preceding tier's wait/escalation window.

Formula: `total elapsed = Σ escalation-step durations`

| Step | Duration | Cumulative |
|---|---|---|
| Primary on-call ack window | 5 min | 5 min |
| Escalates to secondary | 5 min | 10 min |
| Escalates to manager | 10 min | 20 min |

Final answer: **20 minutes elapse** before the manager is engaged.

</details>

**61.** A team logs 40 incidents in a quarter: 5 Sev-1, 15 Sev-2, 20 Sev-3. What percentage are Sev-1 or Sev-2 combined ("significant")?

A. 50%
B. 12.5%
C. 37.5%
D. 62.5%

<details><summary>Answer</summary>

**A — 50%.** Severity classification groups incidents by business impact; summing the counts of the higher-severity tiers (Sev-1 + Sev-2, "significant") and dividing by total incidents shows what fraction of the quarter's incident load was serious enough to matter most.

Formula: `significant % = (Sev-1 + Sev-2) / total incidents`

Step 1 (Sev-1 + Sev-2 = 5 + 15 = 20) → Step 2 (total = 40) → Result: `20/40 = 0.50`.

Final answer: **50%** of incidents were Sev-1 or Sev-2.

</details>

**62.** 6 engineers share on-call duty equally across 52 weeks/year. How many weeks of on-call duty does each engineer serve per year on average?

A. ≈8.67 weeks
B. ≈6 weeks
C. ≈12 weeks
D. ≈4.33 weeks

<details><summary>Answer</summary>

**A — ≈8.67 weeks.** On-call load-sharing divides total annual on-call weeks evenly across the rotation's engineers — this average weekly burden per person is a key input to sustainable on-call scheduling (and to deciding whether the rotation needs more people).

Formula: `weeks per engineer = total weeks/year / number of engineers`

Step 1 (weeks/year = 52) → Step 2 (engineers = 6) → Result: `52/6 ≈ 8.67`.

Final answer: **≈8.67 weeks/year per engineer**.

</details>

**63.** An on-call engineer receives 45 pages over a 168-hour (1-week) shift. Assuming roughly even spacing, what is the average time between pages?

A. ≈3.73 hours (≈224 min)
B. ≈1 hour
C. ≈7 hours
D. ≈24 hours

<details><summary>Answer</summary>

**A — ≈3.73 hours (≈224 min).** Average time between pages (mean inter-arrival time) is a proxy for on-call burden and sleep/interruption risk — assuming roughly even spacing, it's just the shift duration divided by the number of pages received.

Formula: `average interval = shift duration / number of pages`

Step 1 (shift = 168 hours) → Step 2 (pages = 45) → Result: `168/45 ≈ 3.73` hours ≈ 224 minutes.

Final answer: **≈3.73 hours (≈224 minutes) between pages** on average.

</details>

**64.** A postmortem generates 12 action items; 8 months later, 9 are completed. What is the completion rate?

A. 75% completed — reasonable progress, though incomplete
B. 100% completed
C. 25% completed — poor follow-through
D. 50% completed

<details><summary>Answer</summary>

**A — 75% completed — reasonable progress, though incomplete.** Postmortem action-item completion rate tracks whether a team actually follows through on the preventive/corrective work identified after an incident — a low rate signals that lessons learned aren't translating into real reliability improvements.

Formula: `completion rate = action items completed / action items generated`

Step 1 (completed = 9) → Step 2 (generated = 12) → Result: `9/12 = 0.75`.

Final answer: **75% completion rate** — reasonable progress, though incomplete.

*Coverage note: why "blameless" matters for incident culture is a qualitative/organizational point, not a calculation — this module's calculable content is MTTR/MTBF/escalation-timing arithmetic, as above.*

</details>

---

## Module 11: Capacity Planning, Load Testing, and Chaos Engineering

**65.** Current peak traffic is 10,000 RPS; the team wants 30% headroom above peak for provisioned capacity. What capacity target does this require?

A. 13,000 RPS
B. 10,000 RPS
C. 7,700 RPS
D. 3,000 RPS

<details><summary>Answer</summary>

**A — 13,000 RPS.** Capacity planning provisions above observed peak load so the system can absorb unexpected spikes without saturating — the target capacity is the peak traffic scaled up by the desired headroom percentage.

Formula: `capacity target = peak traffic × (1 + headroom%)`

Step 1 (peak = 10,000 RPS) → Step 2 (headroom = 30% → factor 1.3) → Result: `10,000 × 1.3 = 13,000`.

Final answer: **13,000 RPS** capacity target.

</details>

**66.** Traffic is expected to grow 20% over the next year. Combined with the 30% headroom target (MCQ 65) applied to that *future* peak, what total capacity is needed a year from now?

A. 15,600 RPS
B. 13,000 RPS
C. 12,000 RPS
D. 12,600 RPS

<details><summary>Answer</summary>

**A — 15,600 RPS.** Forward-looking capacity planning applies the headroom buffer to the *projected future* peak, not today's peak — this requires first growing today's peak by the expected traffic growth rate, then layering the headroom percentage on top of that future number.

Formula: `future capacity = (current peak × (1 + growth%)) × (1 + headroom%)`

| Step | Calculation | Result |
|---|---|---|
| Future peak (1-year growth) | 10,000 × 1.2 | 12,000 RPS |
| With 30% headroom | 12,000 × 1.3 | 15,600 RPS |

Final answer: **15,600 RPS** needed a year from now.

</details>

**67.** A chaos experiment targets 5% of production traffic on a fleet of 200 instances. How many instances are expected to be involved in its blast radius?

A. 10 instances
B. 5 instances
C. 20 instances
D. 100 instances

<details><summary>Answer</summary>

**A — 10 instances.** Blast radius is the scope of a system that a chaos experiment (or a real failure) could affect — deliberately limiting the targeted traffic percentage keeps that scope small and the experiment's risk contained.

Formula: `instances affected = total instances × targeted traffic%`

Step 1 (total instances = 200) → Step 2 (targeted traffic = 5%) → Result: `200 × 0.05 = 10`.

Final answer: **10 instances** expected in the blast radius.

</details>

**68.** A load test needs to sustain target load for at least 3× the average connection/cache TTL (90 seconds) to produce stable, trustworthy results. What is the minimum recommended load-test duration?

A. 4.5 min
B. 90 sec
C. 270 min
D. 9 min

<details><summary>Answer</summary>

**A — 4.5 min.** Load tests need to run long enough for caches/connections to cycle at least a few times (here, 3× the TTL) so results reflect steady-state behavior rather than an artificially "cold" or "warm" transient state — too-short tests produce misleadingly optimistic results.

Formula: `minimum duration = TTL × multiplier`

Step 1 (TTL = 90 sec) → Step 2 (multiplier = 3×) → Result: `90 × 3 = 270 sec = 4.5 min`.

Final answer: **4.5 minutes minimum** load-test duration.

</details>

**69.** Provisioning for 10,000 RPS (no headroom) costs $5,000/month but has a 5% monthly chance of a $50,000-loss outage. Provisioning with 30% headroom (13,000 RPS) costs $6,500/month and (assumed) fully prevents that outage. Which option is cheaper on average?

A. No-headroom's expected cost ($7,500/month) exceeds headroom's guaranteed $6,500 — headroom is cheaper on average
B. No-headroom ($5,000) is cheaper
C. Both are equal
D. Headroom costs $10,000, making it more expensive

<details><summary>Answer</summary>

**A — No-headroom's expected cost ($7,500/month) exceeds headroom's guaranteed $6,500 — headroom is cheaper on average.** This is an expected-value comparison: the cheaper-looking option (no headroom) carries hidden risk cost (probability × outage loss) that must be added to its base cost before a fair comparison with the guaranteed, risk-free cost of the headroom option.

Formula: `expected cost = fixed cost + (outage probability × outage loss)`

| Option | Calculation | Expected monthly cost |
|---|---|---|
| No headroom | 5,000 + (0.05 × 50,000) | 5,000 + 2,500 = $7,500 |
| With 30% headroom | flat cost, no outage risk assumed | $6,500 |

Final answer: **Headroom is cheaper on average** ($6,500 guaranteed vs. $7,500 expected).

</details>

**70.** A runbook has 8 sequential steps at 90 sec each (`=12 min` total). Automating the 4 simplest steps cuts their time to 10 sec each. What is the new total execution time?

A. ≈6.67 min
B. 12 min (no change)
C. 6 min
D. 1 min

<details><summary>Answer</summary>

**A — ≈6.67 min.** Partial runbook automation reduces total execution time by speeding up only the automated subset of steps, while the remaining manual steps still take their original time — total new time is the sum of the (now-fast) automated steps and the (unchanged) manual steps.

Formula: `new total = (automated steps × new time/step) + (manual steps × original time/step)`

| Step type | Count | Time/step | Subtotal |
|---|---|---|---|
| Automated | 4 | 10 sec | 40 sec |
| Still manual | 4 | 90 sec | 360 sec |
| **New total** | — | — | **400 sec ≈ 6.67 min** |

(Down from the original 8 × 90 sec = 720 sec = 12 min.)

Final answer: **≈6.67 minutes**, down from 12 minutes.

</details>

---

## Module 12: Progressive Delivery and the Reliability-Velocity Trade-off

**71.** A canary deployment starts at 5% traffic, doubling every 30 minutes if no errors are detected (5%→10%→20%→40%→80%→100%, capped). How many 30-minute intervals does it take to reach 100% traffic?

A. 6 intervals (≈3 hours)
B. 5 intervals (≈2.5 hours)
C. 1 interval (≈1 hour)
D. 10 intervals (≈5 hours)

<details><summary>Answer</summary>

**A — 6 intervals (≈3 hours).** Progressive/canary delivery ramps traffic to a new version gradually (geometrically, by doubling here) so problems surface on a small slice before full exposure — the number of intervals needed to reach full rollout is the count of doubling steps until the cap, counting the final capped step.

Formula: `traffic = min(starting% × 2^(step−1), 100%)`; count steps until 100% is reached

| Step | Traffic |
|---|---|
| 1 | 5% |
| 2 | 10% |
| 3 | 20% |
| 4 | 40% |
| 5 | 80% |
| 6 | 100% (capped) |

6 steps × 30 min = 180 min = 3 hours.

Final answer: **6 intervals (≈3 hours)** to reach 100%.

</details>

**72.** If a critical bug is caught at the canary stage (5% traffic) and causes 100% failure *within* that slice before rollback, what percentage of *total* production traffic was impacted?

A. 5% of total traffic (limited blast radius)
B. 100%
C. 50%
D. 10%

<details><summary>Answer</summary>

**A — 5% of total traffic (limited blast radius).** This is the core safety benefit of canarying: even a catastrophic (100% failure) bug inside the canary slice can only ever impact the fraction of total traffic that was routed to that slice — the rest of production never saw the bad version.

Formula: `impacted total traffic % = canary traffic % × failure rate within canary`

Step 1 (canary slice = 5% of total traffic) → Step 2 (failure rate within slice = 100%) → Result: `5% × 100% = 5%` of total traffic.

Final answer: **5% of total production traffic impacted** — the limited blast radius canarying is designed to achieve.

</details>

**73.** A big-bang (100%-at-once) rollout of a buggy release affects all 1,000,000 requests in a 15-minute detection window before rollback. A canary approach catches the same bug at the 5% stage within the same 15-minute window. How many requests are affected in each scenario, and what's the reduction factor?

A. Big-bang=1,000,000 affected; canary=50,000 affected; 20× fewer with canary
B. Both equal
C. Canary affects more
D. Big-bang=50,000; canary=1,000,000

<details><summary>Answer</summary>

**A — Big-bang=1,000,000 affected; canary=50,000 affected; 20× fewer with canary.** Comparing detection-window impact between the two rollout strategies at equal detection speed isolates the benefit of staged exposure itself: the affected-request count scales directly with what fraction of traffic was exposed to the buggy version during that window.

Formula: `requests affected = total requests × traffic% exposed`

| Rollout strategy | Calculation | Requests affected |
|---|---|---|
| Big-bang (100% at once) | 1,000,000 × 100% | 1,000,000 |
| Canary (5% stage) | 1,000,000 × 5% | 50,000 |

Reduction factor = 1,000,000 / 50,000 = 20×.

Final answer: **20× fewer requests affected** with the canary approach.

</details>

**74.** A canary failure affects 5% of traffic at 100% error rate for 15 minutes. Weighting by the fraction of traffic actually impacted, this consumes how much "effective" global-downtime-equivalent against the error budget, versus a big-bang failure affecting 100% of traffic for the same 15 minutes?

A. Canary≈0.75 min-equivalent vs. big-bang=15 min-equivalent — 20× less budget consumed
B. Both consume 15 min each
C. Canary consumes more
D. Neither consumes any budget

<details><summary>Answer</summary>

**A — Canary≈0.75 min-equivalent vs. big-bang=15 min-equivalent — 20× less budget consumed.** Error-budget consumption from an incident should be weighted by what fraction of *total* traffic actually experienced the failure, not just by how long the failure lasted — a short outage affecting all traffic is far more budget-expensive than the same duration affecting a small canary slice.

Formula: `effective downtime = traffic% affected × incident duration`

| Scenario | Calculation | Effective downtime |
|---|---|---|
| Canary (5% affected) | 0.05 × 15 min | 0.75 min-equivalent |
| Big-bang (100% affected) | 1.00 × 15 min | 15 min-equivalent |

Ratio = 15 / 0.75 = 20×.

Final answer: **Canary consumes ≈0.75 min-equivalent vs. big-bang's 15 min-equivalent — 20× less error budget**.

</details>

**75.** A team targets weekly releases (52/year) but freezes releases during any month the error budget is exhausted. In a year where 3 months (≈4.33 weeks each ≈13 weeks total) were frozen, how many weekly releases actually happened?

A. ≈39 releases (13 weeks skipped out of 52)
B. 52 releases (none skipped)
C. ≈9 releases
D. ≈26 releases

<details><summary>Answer</summary>

**A — ≈39 releases (13 weeks skipped out of 52).** Release-freeze policy directly trades velocity for reliability: every week within a frozen month yields no release, so the actual annual release count is the full target cadence minus the weeks lost to freezes.

Formula: `active weeks = total weeks/year − (frozen months × weeks/month)`; `releases ≈ active weeks × 1 release/week`

| Quantity | Calculation | Result |
|---|---|---|
| Frozen weeks | 3 months × 4.33 weeks/month | ≈13 weeks |
| Active weeks | 52 − 13 | 39 weeks |
| Releases | 39 × 1/week | ≈39 releases |

Final answer: **≈39 releases** actually happened — a direct, quantified illustration of how error-budget policy gates release velocity.

</details>
